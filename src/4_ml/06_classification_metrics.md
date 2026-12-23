---
jupyter:
  jupytext:
    text_representation:
      extension: .md
      format_name: markdown
  kernelspec:
    display_name: Python 3
    language: python
    name: python3
---

# 教材4「機械学習」第6回　分類の評価

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/06_classification_metrics.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 正解率だけでは足りない場面があることを説明し、混同行列の4つの数（真陽性・偽陽性・偽陰性・真陰性）を、「どちらを陽性とするか」を決めて読める
- 適合率・再現率・F1 の意味を説明し、見逃しと空振りのどちらが困るかで使い分けを考えられる
- しきい値を動かしたときの適合率と再現率の入れ替わりを図で見て、ROC 曲線と AUC の読み方の入口が分かる

## 先に済ませておく回

- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材4 第2回「機械学習とは」
- 教材4 第3回「データを眺める」
- 教材4 第5回「分類」

## なぜ、正解率だけでは足りないのか

第3回「データを眺める」では、1000件の取引のうち約5%が不正、という作り話のデータで、「全部ふつう」と答えるだけで正解率が `0.953` になる、という話をしました。第5回「分類」でも、乳がんのデータで、正解率を「何も考えない答え」と比べました。この回では、その続きを、きちんと扱います。

準備として、ライブラリを入れて読み込みます（`matplotlib-fontja` は、グラフの中で日本語を使うためで、数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import (
    confusion_matrix, accuracy_score, precision_score, recall_score, f1_score,
    classification_report, roc_curve, roc_auc_score,
)
```

第3回と同じ作り方で、1000件の取引を作ります。ここでは、不正を `1`、ふつうを `0` の数で表します。そして、全部 `0` と答える「何も考えない答え」を作り、正解率を見ます。

```python
rng = np.random.default_rng(1)
is_fraud = rng.random(1000) < 0.05           # 約5%が True（不正な取引）
true_labels = is_fraud.astype(int)           # 不正を 1、ふつうを 0 にする

predicted_all_normal = np.zeros(1000, dtype=int)    # 全部 0（ふつう）と答える

print("不正の件数:", true_labels.sum())
print("正解率:", accuracy_score(true_labels, predicted_all_normal))
```

不正は47件、正解率は `0.953` です。数としては高いのですが、この答えは、**不正を1件も見つけていません**。不正を見つけたいのに、見つける力が 0 のものが、95% の「正解」と呼ばれてしまいます。正解率は、「当たった割合」を1つの数にまとめるだけなので、**どの種類を当てて、どの種類を外したか**を隠してしまうのです。

そこで、間違いを種類に分けて数えます。それが次の混同行列です。

## 混同行列の4つ：まず「陽性」を決める

2種類の分類では、片方を**陽性**（見つけたいほう）、もう一方を**陰性**と呼びます。「良い・悪い」とは関係なく、**見つけたいほうを陽性**にします。上の例なら、見つけたいのは不正なので、不正が陽性、ふつうが陰性です。どちらを陽性にするかで、これから出す数（適合率や再現率）の意味が変わるので、**最初に決めて、書いておきます**。

予想と本当の組み合わせは、4通りです。

| | 予想：陽性 | 予想：陰性 |
|---|---|---|
| **本当：陽性** | 真陽性（陽性を陽性と当てた） | 偽陰性（陽性を陰性と見逃した） |
| **本当：陰性** | 偽陽性（陰性を陽性と間違えた。空振り） | 真陰性（陰性を陰性と当てた） |

「真」は当たり、「偽」は外れで、あとの「陽性・陰性」は**予想した側**を指します。たとえば偽陰性は、「陰性」と予想して、それが外れたもの、つまり本当は陽性だったものです。

第5回「分類」で使った `confusion_matrix` で、この表を出します。ただし、`confusion_matrix` の表は、標準では**ラベルの小さい順**（0、1 の順）に並びます。陽性を先に置きたいときは、`labels=[陽性のラベル, 陰性のラベル]` と順番を指定します。そうすると、上の表と同じ並び（左上が真陽性）になります。

```python
# labels=[1, 0]：1（不正＝陽性）を先に、0（ふつう＝陰性）を後に並べる
print(confusion_matrix(true_labels, predicted_all_normal, labels=[1, 0]))
```

```text
[[  0  47]
 [  0 953]]
```

行が本当の種類、列が予想した種類で、並びは「陽性（不正）、陰性（ふつう）」です。1行目は、本当は不正の47件が、47件とも「ふつう」と予想された（偽陰性が47件で、真陽性は 0 件）、という意味です。2行目は、ふつうの953件が、953件とも「ふつう」と予想された（偽陽性が 0 件で、真陰性は953件）、という意味です。正解率の `0.953` は、真陰性だけで稼いだものだったと分かります。

### やってみよう

`confusion_matrix` の `labels=[1, 0]` を `labels=[0, 1]` に変えて、表がどう変わるかを見てみましょう。陰性が先に来て、表の並びが入れ替わります。**表を読む前に、どちらが先の行・列か**を確かめる習慣を付けましょう。

## 適合率・再現率・F1

次は、陽性をある程度見つけられるモデルで、適合率などを見ます。第5回「分類」の乳がんのデータを使います。腫瘍が悪性か良性かを当てる問題で、**悪性を陽性**にします（見つけたいのは悪性のほうなので）。このデータでは、ラベルは悪性が `0`、良性が `1` です（第5回「分類」と同じです）。学習用のデータで作ったモデルなので、実際の診断には使えません。

```python
from sklearn.datasets import load_breast_cancer

cancer_bunch = load_breast_cancer(as_frame=True)
cancer_columns = ["mean radius", "mean texture"]
cancer_features_train, cancer_features_test, cancer_labels_train, cancer_labels_test = train_test_split(
    cancer_bunch.data[cancer_columns], cancer_bunch.target, test_size=0.25, random_state=0
)

cancer_model = LogisticRegression(max_iter=1000)
cancer_model.fit(cancer_features_train, cancer_labels_train)
cancer_predicted = cancer_model.predict(cancer_features_test)

print(cancer_model.classes_)                 # ラベルの順。0 が悪性、1 が良性
# labels=[0, 1]：0（悪性＝陽性）を先に並べる
print(confusion_matrix(cancer_labels_test, cancer_predicted, labels=[0, 1]))
```

```text
[[46  7]
 [ 7 83]]
```

陽性は悪性（`0`）なので、1行目が本当は悪性の53件、2行目が本当は良性の90件です。左上から、真陽性46件、偽陰性7件、偽陽性7件、真陰性83件です。確かめ用のデータは143件で、`46 + 83 = 129` 件が当たりなので、正解率は `129 / 143` で、約 `0.902` です。

この4つの数から、正解率以外の測り方が作れます。

- **適合率**（precision）：陽性と予想したもののうち、本当に陽性だった割合。`真陽性 / (真陽性 + 偽陽性)`。「陽性と言ったとき、どれくらい信用できるか」を表す
- **再現率**（recall）：本当の陽性のうち、陽性と当てられた割合。`真陽性 / (真陽性 + 偽陰性)`。「陽性を、どれくらい見逃さずに拾えたか」を表す
- **F1**：適合率と再現率の**調和平均**（`2 × 適合率 × 再現率 / (適合率 + 再現率)`。ふつうの平均より、小さいほうの数に近くなる平均）。両方がそろって高いときだけ高くなる、1つにまとめた数

まず、4つの数から手で計算します。

```python
true_positive = 46     # 悪性を悪性と当てた
false_negative = 7     # 悪性を良性と見逃した
false_positive = 7     # 良性を悪性と間違えた
true_negative = 83     # 良性を良性と当てた

precision = true_positive / (true_positive + false_positive)
recall = true_positive / (true_positive + false_negative)
f1 = 2 * precision * recall / (precision + recall)

print("適合率:", round(precision, 3))
print("再現率:", round(recall, 3))
print("F1:", round(f1, 3))
```

3つとも `0.868` になります（この場合は、偽陽性と偽陰性がどちらも7件で同じだからです）。同じ値は、scikit-learn の関数でも出せます。**どちらを陽性にするかは、`pos_label=` で指定します**。`pos_label=0` は、「ラベル 0 を陽性として数える」という意味です。

```python
print(precision_score(cancer_labels_test, cancer_predicted, pos_label=0))
print(recall_score(cancer_labels_test, cancer_predicted, pos_label=0))
print(f1_score(cancer_labels_test, cancer_predicted, pos_label=0))
```

`pos_label` を付けないと、標準では**ラベル 1 が陽性**として計算されます。このデータでは、1 は良性なので、**付け忘れると、良性についての数が出てしまい、悪性の数だと思い込む**ことになります。実際、`pos_label=1` にすると、3つとも `0.922` と、別の値になります。

### やってみよう

上の3行の `pos_label=0` を `pos_label=1` に変えて、動かしてみましょう。「良性を見つけたい」と考えたときの、適合率・再現率・F1 になります。

### 使い分け：見逃しと空振りのどちらが困るか

適合率と再現率は、**どちらの間違いが困るか**で、重みを変えて見ます。

- 偽陰性（見逃し）が困るとき（例：病気の検査、不正の検出）：**再現率**を重く見る。多少の空振りがあっても、見逃したくない
- 偽陽性（空振り）が困るとき（例：迷惑メールの振り分けで、大事なメールを迷惑メールに入れてしまう）：**適合率**を重く見る。陽性と言ったからには、当たっていてほしい
- 両方を見たいとき：**F1** を見る

どちらが大事かは、データではなく、**場面の事情**で決まります。F1 は便利ですが、適合率と再現率を同じ重さで混ぜるので、「見逃しのほうがずっと困る」といった事情は、F1 には入っていません。

### まとめて出す：classification_report

陽性と陰性の両方について、適合率・再現率・F1 を一度に出す関数が、`classification_report` です。`labels=` で行の順を、`target_names=` で行の名前を指定します（順番が合っていないと、名前が違う行に付いてしまうので、`labels` と `target_names` は同じ順で書きます）。

```python
print(classification_report(
    cancer_labels_test, cancer_predicted,
    labels=[0, 1], target_names=["悪性", "良性"], digits=3,
))
```

```text
              precision    recall  f1-score   support

          悪性      0.868     0.868     0.868        53
          良性      0.922     0.922     0.922        90

    accuracy                          0.902       143
   macro avg      0.895     0.895     0.895       143
weighted avg      0.902     0.902     0.902       143
```

「悪性」の行が、悪性を陽性にしたときの数、「良性」の行が、良性を陽性にしたときの数です。`support` は、その種類の本当の件数です。一番下の2行（`macro avg`、`weighted avg`）は、種類ごとの数の平均で、あとで3種類以上のところで説明します。

## しきい値を動かすと、適合率と再現率は入れ替わる

第5回「分類」では、`predict_proba` の確率にしきい値を決めて、種類を決めました。ここで、**確率の列の向き**に注意します。`cancer_model.classes_` は `[0 1]` なので、`predict_proba` の1列目（`[:, 0]`）が、ラベル 0 ＝**悪性の確率**です。いま、悪性が陽性なので、1列目を使います（第5回「分類」では、良性の確率の2列目を使いました）。

「悪性の確率が、しきい値以上なら、悪性と予想する」として、しきい値を変えながら、適合率と再現率を出します。

```python
probability_malignant = cancer_model.predict_proba(cancer_features_test)[:, 0]   # 悪性（ラベル 0）の確率

for threshold in [0.2, 0.5, 0.8]:
    predicted = np.where(probability_malignant >= threshold, 0, 1)    # 確率がしきい値以上なら 0（悪性）、そうでなければ 1（良性）
    print("しきい値", threshold)
    print(confusion_matrix(cancer_labels_test, predicted, labels=[0, 1]))
    print("  適合率", round(precision_score(cancer_labels_test, predicted, pos_label=0), 3),
          "再現率", round(recall_score(cancer_labels_test, predicted, pos_label=0), 3))
```

`np.where(条件, 0, 1)` は、条件が `True` の場所を 0、`False` の場所を 1 にして返す、NumPy の関数です。結果は、次のようになります。

| しきい値 | 混同行列（悪性が陽性） | 適合率 | 再現率 |
|---|---|---|---|
| 0.2 | `[[52 1] [21 69]]` | 0.712 | 0.981 |
| 0.5 | `[[46 7] [7 83]]` | 0.868 | 0.868 |
| 0.8 | `[[39 14] [1 89]]` | 0.975 | 0.736 |

しきい値を下げると（悪性と言いやすくすると）、悪性の見逃しが減って**再現率が上がり**ます。そのかわり、良性を悪性と言ってしまう空振りが増えて、**適合率が下がります**。しきい値を上げると、逆です。この入れ替わりを、しきい値を細かく動かして、図にします。

```python
thresholds = np.linspace(0.05, 0.95, 91)
precision_values = []
recall_values = []
for threshold in thresholds:
    predicted = np.where(probability_malignant >= threshold, 0, 1)
    # zero_division=0：悪性と予想した数が 0 件で、適合率の分母が 0 になったときは 0 とする
    precision_values.append(precision_score(cancer_labels_test, predicted, pos_label=0, zero_division=0))
    recall_values.append(recall_score(cancer_labels_test, predicted, pos_label=0))

plt.figure(figsize=(6, 4))
plt.plot(thresholds, precision_values, color="tab:blue", label="適合率")
plt.plot(thresholds, recall_values, color="tab:orange", label="再現率")
plt.xlabel("しきい値（悪性の確率がこれ以上なら悪性と予想）")
plt.ylabel("値")
plt.legend()
plt.show()
```

青い線が適合率、オレンジの線が再現率です。しきい値が小さいところでは、再現率が 1 に近く、適合率は低めです。しきい値を大きくしていくと、再現率は下がっていき、適合率は上がる傾向があります（線は、確かめ用の件数が少ないため、ところどころ階段状に動き、適合率は一直線には上がりません）。

どのしきい値が良いかは、**見逃しと空振りのどちらが困るか**で決めます。病気の検査で、見逃しを減らしたいなら、再現率が高いしきい値（0.2 など）を選びますが、そのかわり、空振り（良性を悪性と言ってしまう）による追加の検査が増えます。「見逃しを減らすかわりに、空振りがどれくらい増えるまで許すか」は、モデルでは決まらず、使う場面の事情で決まります。

### やってみよう

`for threshold in [0.2, 0.5, 0.8]:` の `[0.2, 0.5, 0.8]` を、`[0.3, 0.7]` に変えてみましょう。しきい値が `0.3` のときは、適合率が約 `0.766`、再現率が約 `0.925` で、`0.7` のときは、適合率が約 `0.894`、再現率が約 `0.792` になります。

## ROC 曲線と AUC の入口

しきい値を動かすと、モデルの「当て方」が変わります。しきい値を1つに決める前に、**しきい値をすべて動かしたときの様子をまとめて見る**道具が、ROC 曲線です。

しきい値を動かすたびに、次の2つの数を出して、点を打ちます。

- 真陽性率：本当の陽性のうち、陽性と当てた割合（**再現率と同じ数**）
- 偽陽性率：本当の陰性のうち、陽性と間違えた割合（`偽陽性 / (偽陽性 + 真陰性)`）

横軸を偽陽性率、縦軸を真陽性率にして、しきい値を動かしてできる点をつないだ線が、**ROC 曲線**です。左上に寄るほど、「陽性をよく拾い、間違いが少ない」ことになります。

```python
# roc_curve：しきい値を動かしたときの、偽陽性率と真陽性率を返す。
# pos_label=0 で悪性を陽性にし、陽性らしさの数として悪性の確率を渡す
false_positive_rate, true_positive_rate, roc_thresholds = roc_curve(
    cancer_labels_test, probability_malignant, pos_label=0
)

plt.figure(figsize=(4.5, 4.5))
plt.plot(false_positive_rate, true_positive_rate, color="tab:blue", label="ROC 曲線")
plt.plot([0, 1], [0, 1], color="gray", linestyle="--", label="でたらめに答えたとき")

# しきい値 0.2、0.5、0.8 のときの点を、赤い点で打つ
for threshold in [0.2, 0.5, 0.8]:
    predicted = np.where(probability_malignant >= threshold, 0, 1)
    point_x = ((predicted == 0) & (cancer_labels_test == 1)).sum() / (cancer_labels_test == 1).sum()   # 偽陽性率
    point_y = recall_score(cancer_labels_test, predicted, pos_label=0)                                  # 真陽性率
    plt.scatter(point_x, point_y, color="tab:red", zorder=3)
    # annotate：点のそばに文字を書く（xytext は、点からどれだけずらすか）
    plt.annotate(f"しきい値 {threshold}", (point_x, point_y), textcoords="offset points", xytext=(8, -12))

plt.xlabel("偽陽性率（良性を悪性と間違えた割合）")
plt.ylabel("真陽性率（悪性を当てた割合）")
plt.legend(loc="lower right")
plt.show()
```

青い実線が ROC 曲線、灰色の破線は、でたらめに答えたとき（確率の高い低いに意味がないとき）の目安の対角線です。赤い点は、しきい値 0.2、0.5、0.8 のときの位置です。しきい値を下げると、右上のほうへ動きます（再現率が上がるかわりに、空振りの割合も上がります）。

ROC 曲線の下の面積が **AUC** です。1 に近いほど、陽性のほうに高い確率を付けられている、と読みます。

```python
# 第1引数は「陽性かどうか」の True/False、第2引数は陽性らしさの数（ここでは悪性の確率）
auc = roc_auc_score(cancer_labels_test == 0, probability_malignant)
print(round(auc, 3))
```

`0.965` です。AUC は、悪性1件と良性1件の組をランダムに選んだとき、モデルの出す「悪性の確率」が、良性の件より悪性の件のほうで高くなっている割合にあたります。しきい値を1つに決めなくても出せます。ただし、**AUC が高い、というだけでは、実際に使うしきい値で見逃しや空振りがどれくらいか、までは分かりません**。また、陽性がとても少ないデータでは、AUC が高くても、適合率が低いままのことがあります。ここでは入口として、「しきい値を決める前の、モデルの並べ方の良さを見る数」と覚えておいてください。

### やってみよう

ROC 曲線のコードで、`threshold in [0.2, 0.5, 0.8]` を `[0.9]` に変えてみましょう。しきい値を上げると、点が左下に動きます。

## 3種類以上のときは、平均の取り方を決める

適合率・再現率・F1 は、「陽性」を1つ決めて計算するので、3種類以上のときは、**種類ごとに**（その種類を陽性、ほかを陰性として）数を出します。全体で1つの数にしたいときは、平均します。代表的な平均の取り方は、次の3つです。

- `macro`：種類ごとの数を、**同じ重さ**で平均する。件数の少ない種類も、同じ重さで効く
- `weighted`：種類ごとの数を、**件数に比例した重さ**で平均する
- `micro`：種類に分けずに、全部の件数をまとめて数える（1件に種類を1つだけ当てる、この回のような分類では、正解率と同じ値になります。そのため `classification_report` では、`micro avg` の行の代わりに `accuracy` の行が出ます）

第5回「分類」の3種類のアヤメで見ます。

```python
from sklearn.datasets import load_iris

iris_bunch = load_iris()
iris_features_train, iris_features_test, iris_labels_train, iris_labels_test = train_test_split(
    iris_bunch.data, iris_bunch.target, test_size=0.25, random_state=0
)
iris_model = LogisticRegression(max_iter=1000)
iris_model.fit(iris_features_train, iris_labels_train)
iris_predicted = iris_model.predict(iris_features_test)

print(classification_report(
    iris_labels_test, iris_predicted,
    labels=[0, 1, 2], target_names=iris_bunch.target_names, digits=3,
))
```

種類ごとの行を見ると、versicolor の再現率が `0.938`（16本のうち1本を見逃し）、virginica の適合率が `0.900`（virginica と予想した10本のうち1本が間違い）で、ほかは 1 です。`macro avg` の F1 は `0.972`、`weighted avg` の F1 は `0.974` です。種類の件数があまり偏っていないので、2つはほとんど変わりません。件数が大きく偏っているときは、`macro` は少ない種類の出来が効きやすく、`weighted` は多い種類の出来が効きやすくなります。どれを使うかも、場面の事情で決めます。

```python
print(f1_score(iris_labels_test, iris_predicted, average="macro"))
print(f1_score(iris_labels_test, iris_predicted, average="weighted"))
```

## 確かめ用のデータで評価する

第2回「機械学習とは」で、**練習用で学習し、確かめ用で評価する**理由を見ました。適合率や再現率も同じで、**確かめ用のデータで出した数を見ます**。練習用のデータは、モデルが一度見ているので、そこでの数は、甘くなることがあるからです。

悪性を陽性として、練習用と確かめ用の数を並べてみます。

```python
cancer_predicted_train = cancer_model.predict(cancer_features_train)

print("練習用  適合率", round(precision_score(cancer_labels_train, cancer_predicted_train, pos_label=0), 3),
      "再現率", round(recall_score(cancer_labels_train, cancer_predicted_train, pos_label=0), 3))
print("確かめ用 適合率", round(precision_score(cancer_labels_test, cancer_predicted, pos_label=0), 3),
      "再現率", round(recall_score(cancer_labels_test, cancer_predicted, pos_label=0), 3))
```

練習用は適合率 `0.891`、再現率 `0.824`、確かめ用は適合率 `0.868`、再現率 `0.868` です。このモデルは単純な直線のモデルなので、2つはあまり離れていません。確かめ用の悪性は53件だけなので、**1件見逃しが変わるだけで、再現率が約 `0.019` 動きます**。数が小さいほど、こうした揺れが大きくなるので、1つの分け方の結果だけで、モデルの良し悪しを言い切らないようにします（`random_state` を変えて分け直すと、値は変わります）。練習用で高く、確かめ用で大きく下がる場合に何が起きているかは、第7回「過学習と正則化」で扱います。また、分け方による揺れを減らすために、分け方を何度も変えて平均する方法を、第17回「交差検証とパラメータの調整」で扱います。

## 実例：不正な取引を見つける

最後に、不正の検出を、作り話のデータで通して見ます。4000件の取引で、約5%が不正です。特徴量は、金額（対数の目盛りの値）と、夜間の利用の多さの2つです。対数の目盛りとは、金額が10倍になるごとに、同じ幅ずつ増えるように直した数のことで、桁の違う金額を扱いやすくするために使います。不正のほうが、どちらも少し大きくなるように作ってあります（実際の不正検出のデータではありません）。

```python
rng = np.random.default_rng(2)
n_samples = 4000
fraud_labels = (rng.random(n_samples) < 0.05).astype(int)            # 不正が 1、ふつうが 0
amount = rng.normal(loc=5.0 + 1.2 * fraud_labels, scale=1.0)         # 金額（対数の目盛り）。不正は平均が高め
night_use = rng.normal(loc=1.0 + 1.0 * fraud_labels, scale=1.0)      # 夜間の利用の多さ。不正は平均が高め
fraud_features = np.column_stack([amount, night_use])                # 2つの配列を列として並べ、2列の表にする

# stratify：不正の割合を、練習用と確かめ用で同じくらいにそろえて分ける
fraud_features_train, fraud_features_test, fraud_labels_train, fraud_labels_test = train_test_split(
    fraud_features, fraud_labels, test_size=0.25, random_state=0, stratify=fraud_labels
)
print("確かめ用の件数:", len(fraud_labels_test), "うち不正:", fraud_labels_test.sum())
```

`stratify=fraud_labels` は、分けたあとの練習用と確かめ用で、不正の割合が、もとのデータとほぼ同じになるようにする指定です（新しい道具です）。件数が整数なので、ぴったり同じにはならないことがあります。確かめ用は1000件で、不正は46件です。陽性は**不正（ラベル 1）**です。学習して、正解率と混同行列を見ます。

```python
fraud_model = LogisticRegression()
fraud_model.fit(fraud_features_train, fraud_labels_train)
fraud_predicted = fraud_model.predict(fraud_features_test)

print(fraud_model.classes_)     # [0 1]。1 が不正
print("正解率:", accuracy_score(fraud_labels_test, fraud_predicted))
print(confusion_matrix(fraud_labels_test, fraud_predicted, labels=[1, 0]))     # 不正（陽性）を先に並べる
print("適合率:", round(precision_score(fraud_labels_test, fraud_predicted, pos_label=1), 3))
print("再現率:", round(recall_score(fraud_labels_test, fraud_predicted, pos_label=1), 3))
```

正解率は `0.958` で、「全部ふつう」と答えたときの `0.954` と、ほとんど変わりません。混同行列は `[[5 41] [1 953]]` です。不正46件のうち、見つけられたのは5件で、**41件を見逃しています**。再現率は `0.109` で、適合率は `0.833`（不正と言った6件のうち5件が当たり）です。「言ったことは当たるが、ほとんど見逃す」モデルです。正解率だけを見ていたら、気づけませんでした。

不正を見逃したくないなら、しきい値を下げます。ここで、`predict_proba` の `classes_` は `[0 1]` なので、**不正の確率は2列目**（`[:, 1]`）です。

```python
probability_fraud = fraud_model.predict_proba(fraud_features_test)[:, 1]   # 不正（ラベル 1）の確率

for threshold in [0.5, 0.2, 0.1]:
    predicted = (probability_fraud >= threshold).astype(int)     # 確率がしきい値以上なら 1（不正）と予想する
    print("しきい値", threshold,
          "適合率", round(precision_score(fraud_labels_test, predicted, pos_label=1, zero_division=0), 3),
          "再現率", round(recall_score(fraud_labels_test, predicted, pos_label=1), 3),
          "F1", round(f1_score(fraud_labels_test, predicted, pos_label=1), 3))

# AUC：陽性（不正）がラベル 1 なので、ラベルをそのまま渡し、陽性らしさの数として不正の確率を渡す
print("AUC:", round(roc_auc_score(fraud_labels_test, probability_fraud), 3))
```

| しきい値 | 適合率 | 再現率 | F1 |
|---|---|---|---|
| 0.5 | 0.833 | 0.109 | 0.192 |
| 0.2 | 0.415 | 0.478 | 0.444 |
| 0.1 | 0.213 | 0.630 | 0.319 |

しきい値を 0.2 にすると、再現率が `0.478` に上がり、F1 も上がります。0.1 にすると、再現率はさらに上がりますが、適合率は `0.213` まで下がります（不正と言った136件のうち、本当の不正は29件だけです）。ここで、「どこで止めるか」は、F1 が最大だからではなく、**空振り1件のコスト（調べる手間）と、見逃し1件のコスト（被害）の比べ方**で決めます。最後の行の AUC は `0.861` で、確率の並べ方としては、悪くないモデルです。それでも、どのしきい値でも適合率と再現率は両方高くはならず、上の「陽性がとても少ないデータでは、AUC が高くても、適合率が低いままのことがある」の例になっています。また、数の値は、確かめ用の不正が46件しかないため、分け方で大きく動くことがあります。

## 例題

### 問1（コードを少し変える）

次のコードは、第5回「分類」の乳がんのモデルで、**悪性を陽性**にしたときの再現率を表示します。動かしたあと、下の空のセルで、**良性を陽性**にしたときの、適合率と再現率を表示してください（どちらも `0.922` になります）。

```python
print(recall_score(cancer_labels_test, cancer_predicted, pos_label=0))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。scikit-learn の precision_score と recall_score で、ラベル 1 を陽性として数えたいです。答えは言わずに、どの引数を変えればよいかのヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、本文のしきい値 0.5 の混同行列から、**偽陽性率**を計算します（偽陽性率は、本当の陰性のうち、陽性と間違えた割合です）。動かしたあと、下の空のセルで、**しきい値 0.8** のとき（本文の表の `[[39 14] [1 89]]`。真陽性 39、偽陰性 14、偽陽性 1、真陰性 89）の偽陽性率を、同じように計算して表示してください（約 `0.011` です）。

```python
false_positive = 7
true_negative = 83
print(false_positive / (false_positive + true_negative))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。混同行列の偽陽性と真陰性の数から、偽陽性率を計算したいです。答えは言わずに、分母と分子を何にするかのヒントを 1 つだけください。」

### 問3（自分で書く）

ある病気の検査で、本当の患者40人のうち、30人を「陽性」と予想し、10人を見逃しました。患者でない60人のうち、5人を「陽性」と予想し、55人を「陰性」と予想しました。**患者を陽性**として、真陽性・偽陰性・偽陽性・真陰性の数を変数に入れ、適合率・再現率・F1 を計算して表示してください（約 `0.857`、`0.75`、`0.8` になります）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。真陽性・偽陽性・偽陰性の数から、適合率・再現率・F1 を Python で計算したいです。答えは言わずに、3つの式の考え方のヒントを 1 つだけください。」

### 問4（自分で書く）

本文の乳がんのモデルで、**悪性の確率が 0.7 以上なら悪性と予想する**ときの、混同行列（悪性が陽性）と、適合率・再現率を表示してください（混同行列は `[[42 11] [5 85]]`、適合率は約 `0.894`、再現率は約 `0.792` です）。そのあと、しきい値 0.5 のとき（適合率 `0.868`、再現率 `0.868`）と比べて、見逃しと空振りがどう変わったかを、コメントで1行書いてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。predict_proba の1列目の確率を、しきい値 0.7 で 0 と 1 に直して、混同行列と適合率・再現率を出したいです。答えは言わずに、手順のヒントを 1 つだけください。」

## この回のポイント

- 正解率は、種類の件数が偏っていると、何も見つけていないモデルでも高く出る。混同行列で、間違いを4つに分けて見る
- 混同行列を読む前に、どちらを陽性にするかを決める。`confusion_matrix` の `labels=` と、`precision_score` などの `pos_label=` で、順番と陽性を指定する
- 適合率は「陽性と言ったときの信用度」、再現率は「陽性の拾い漏れの少なさ」、F1 はその2つをまとめた数。どちらを重く見るかは、見逃しと空振りのどちらが困るかで決める
- しきい値を下げると再現率が上がり、適合率は下がる傾向がある。ROC 曲線と AUC は、しきい値を決める前の並べ方の良さを見る道具で、AUC が高くても、実際のしきい値での見逃しや空振りは別に確かめる
- 評価は、確かめ用のデータで出した数を見る。件数が少ないと、数は揺れる。分け方の揺れは、第17回「交差検証とパラメータの調整」で扱う

## 解答

### 問1の解答

```python
print(precision_score(cancer_labels_test, cancer_predicted, pos_label=1))
print(recall_score(cancer_labels_test, cancer_predicted, pos_label=1))
```

どちらも約 `0.922` です。`pos_label=1` で、ラベル 1（良性）を陽性として数えます。悪性を陽性にしたときは、どちらも `0.868` でした。陽性を変えると、適合率も再現率も変わります。ここで2つが同じ値になるのは、偽陽性と偽陰性が、どちらも7件で同じだからです（陽性が悪性のときの偽陰性7件は、陽性が良性のときの偽陽性になります）。

### 問2の解答

```python
false_positive = 1
true_negative = 89
print(false_positive / (false_positive + true_negative))
```

約 `0.011` です。本当の良性90件のうち、悪性と間違えたのは1件だけです。しきい値 0.5 のときは `7 / 90`、約 `0.078` だったので、しきい値を上げると偽陽性率が下がります。ただし、そのとき再現率（真陽性率）も `0.868` から `0.736` に下がっています。ROC 曲線で、しきい値 0.8 の点が、0.5 の点より左下にあったことと合っています。

### 問3の解答

```python
true_positive = 30     # 患者を陽性と予想した
false_negative = 10    # 患者を見逃した
false_positive = 5     # 患者でない人を陽性と予想した
true_negative = 55     # 患者でない人を陰性と予想した

precision = true_positive / (true_positive + false_positive)
recall = true_positive / (true_positive + false_negative)
f1 = 2 * precision * recall / (precision + recall)

print(round(precision, 3), round(recall, 3), round(f1, 3))
```

適合率は `30 / 35` で約 `0.857`、再現率は `30 / 40` で `0.75`、F1 は `0.8` です。このコードでは、真陰性（`true_negative`）は、3つの式のどれにも使いません。適合率・再現率・F1 は、真陰性が多くても少なくても変わらない、という性質があります。そのため、陰性が大多数のデータで、正解率の代わりに見る数として向いています。

### 問4の解答

```python
predicted_07 = np.where(probability_malignant >= 0.7, 0, 1)    # 悪性の確率が 0.7 以上なら 0（悪性）と予想する

print(confusion_matrix(cancer_labels_test, predicted_07, labels=[0, 1]))
print(round(precision_score(cancer_labels_test, predicted_07, pos_label=0), 3))
print(round(recall_score(cancer_labels_test, predicted_07, pos_label=0), 3))

# しきい値を 0.5 から 0.7 に上げたので、悪性と言う条件が厳しくなった。
# 空振り（良性を悪性と間違えた）は 7 件から 5 件に減り、見逃し（悪性を良性と見逃した）は 7 件から 11 件に増えた。
```

混同行列は `[[42 11] [5 85]]` です。1行目は、本当は悪性の53件のうち、42件を悪性と当て、11件を見逃したことを表します。2行目は、良性90件のうち、5件を悪性と間違え、85件を良性と当てたことを表します。適合率は `0.894`（`42 / 47`）、再現率は `0.792`（`42 / 53`）です。しきい値を上げたので、適合率は上がり、再現率は下がりました。この混同行列は、第5回「分類」の問4（良性の確率の2列目に、しきい値 0.3 を使った）と同じです。2種類なので、悪性の確率は `1 − 良性の確率` です。そのため、「悪性の確率が 0.7 以上」は「良性の確率が 0.3 以下」と同じことで、同じ腫瘍を悪性と予想するからです（良性の確率がちょうど 0.3 の件があると1件ずれますが、このデータにはありません）。同じように、本文のしきい値 0.2 の表は、第5回「分類」で良性の確率に 0.8 を使ったときの `[[52 1] [21 69]]` と同じです。

次の回：第7回「過学習と正則化」
