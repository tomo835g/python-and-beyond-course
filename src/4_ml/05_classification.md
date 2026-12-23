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

# 教材4「機械学習」第5回　分類

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/05_classification.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 分類が「種類を当てる」問題だと説明でき、ロジスティック回帰が「直線の値を 0 から 1 の確率に変える」しくみだと分かる
- `predict` と `predict_proba` の違い（種類と確率、0.5 のしきい値）が分かり、決定境界を図で見られる
- 3つ以上の種類の分類を動かし、正解率と混同行列を出して、結果を読める

## 先に済ませておく回

- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材4 第2回「機械学習とは」
- 教材4 第3回「データを眺める」
- 教材4 第4回「回帰」

## 分類とは：種類を当てる

第2回「機械学習とは」で見たとおり、答え（ラベル）が**種類**（グループ）のときの教師あり学習を、**分類**と呼びます。花の寸法から種類を当てる、メールが迷惑メールかどうかを当てる、検査の数値から「異常あり・なし」を当てる、のような問題です。第4回「回帰」は、答えが連続した**数**の問題でした。

分類のモデルの代表が、**ロジスティック回帰**です。名前に「回帰」と付きますが、数ではなく種類を当てるためのモデルです（第2回「機械学習とは」で予告したものを、この回で見ます）。この回では、次の順で進みます。

1. 直線の値を、確率に変える（ロジスティック回帰の考え方）
2. 種類の分かれ目を、図で見る（決定境界）
3. 確率を取り出す（`predict_proba`）
4. 3つ以上の種類を扱う
5. 正解率と、混同行列の入口

## 準備：ライブラリを入れて読み込む

グラフの中で日本語を使うので、第3回「データを眺める」と同じく、`matplotlib-fontja` を入れます（数秒から数十秒かかることがあります）。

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
```

## 直線の値を、確率に変える

まず、特徴量が1つだけの、いちばん小さな分類を考えます。8人の勉強時間と、試験に合格したか（合格は 1、不合格は 0）のデータです（この回のために作った小さなデータです）。

```python
study_hours = np.array([[1], [2], [3], [4], [5], [6], [7], [8]])   # 勉強時間（1列の表の形）
passed = np.array([0, 0, 0, 1, 0, 1, 1, 1])                       # 合格したら 1

plt.figure(figsize=(5, 3.5))
plt.scatter(study_hours[:, 0], passed)
plt.xlabel("勉強時間（時間）")
plt.ylabel("合格（1）／不合格（0）")
plt.show()
```

勉強時間が長いほど合格しやすそうですが、5時間で不合格の人もいて、きれいには分かれていません。第4回「回帰」のように、直線を当てはめて「合格かどうか」を予想すると、どうなるでしょうか。直線の値は、0 より小さくなったり 1 より大きくなったりします。「合格の割合」として読むには、困ります。

そこでロジスティック回帰では、**まず、第4回「回帰」と同じ「直線の値」を作り、それを、0 から 1 の間の数に押し込みます**。押し込む関数が**シグモイド関数**です。直線の値を `z` と書くと、シグモイドは次の式です。

1 ÷ (1 ＋ e の (−z) 乗)

（`e` は 2.718… という定数で、NumPy では `np.exp` で計算します。式を覚える必要はありません。形を図で見ます。）

```python
def sigmoid(line_value):
    # 直線の値を、0 から 1 の間の数に変える
    return 1 / (1 + np.exp(-line_value))

line_values = np.linspace(-6, 6, 200)   # -6 から 6 までを200個に区切った数

plt.figure(figsize=(5, 3.5))
plt.plot(line_values, sigmoid(line_values))
plt.axhline(0.5, color="gray", linestyle="--")   # 0.5 の線
plt.xlabel("直線の値")
plt.ylabel("シグモイドの出力")
plt.show()
```

図は、左端で 0 に近く、右端で 1 に近く、真ん中（直線の値が 0 のところ）で 0.5 になる、なめらかな S の形です。直線の値が大きいほど 1 に、小さい（マイナスに大きい）ほど 0 に近づきます。この出力を、「その種類である**確率らしい数**」として使います。

では、ロジスティック回帰を学習します。使い方は、第2回「機械学習とは」・第4回「回帰」と同じ、作る、`fit`、`predict` です。

```python
hours_model = LogisticRegression()
hours_model.fit(study_hours, passed)

print(hours_model.coef_[0][0].round(3), hours_model.intercept_[0].round(3))   # 直線の傾きと切片
```

傾きは `0.868`、切片は `-3.905` です（`LogisticRegression` の `coef_` は、行と列のある2次元の配列なので、`[0][0]` で1つの数を取り出しています）。つまり、直線の値は「0.868 × 勉強時間 − 3.905」です（学習の仕方は、第4回「回帰」の最小二乗法とは違います。ここでは、学習で傾きと切片が決まる、と受け取ってください）。5時間の人の合格の確率を、手で計算して、`predict_proba` と比べます。`predict_proba` は、各種類の確率を返すメソッドで、次の節で詳しく見ます。

```python
line_value_5 = hours_model.coef_[0][0] * 5 + hours_model.intercept_[0]   # 5時間の直線の値
print(round(float(line_value_5), 3))
print(round(float(sigmoid(line_value_5)), 3))                           # シグモイドを通した値
print(hours_model.predict_proba([[5]]).round(3))                         # [不合格の確率, 合格の確率]
```

直線の値は `0.434`、シグモイドを通すと `0.607` です。`predict_proba` の答えは `[[0.393 0.607]]` で、合格の確率の `0.607` と一致します（不合格の確率は、`1 − 0.607 = 0.393` です）。`predict_proba` の列の並びは、モデルの `classes_`（学習したラベルを小さい順に並べたもの）の順です。`hours_model.classes_` は `[0 1]` なので、1列目が不合格（0）、2列目が合格（1）の確率です。学習したモデルの曲線を、データと重ねて描きます。

```python
hours_line = np.linspace(0, 9, 100).reshape(-1, 1)
pass_probability = hours_model.predict_proba(hours_line)[:, 1]   # 合格の確率（2列目）

plt.figure(figsize=(5, 3.5))
plt.scatter(study_hours[:, 0], passed, label="データ")
plt.plot(hours_line[:, 0], pass_probability, color="tab:red", label="合格の確率")
plt.axhline(0.5, color="gray", linestyle="--")
plt.xlabel("勉強時間（時間）")
plt.ylabel("合格（1）／不合格（0）")
plt.legend()
plt.show()
```

赤い曲線は、左では 0 に近く、右では 1 に近く、その間でなだらかに上がるS字です。曲線が 0.5 と交わるのは、勉強時間が約 `4.5` 時間のところです（直線の値が 0 になる、`3.905 ÷ 0.868`）。ここより長ければ「合格」、短ければ「不合格」と予想するのが、このモデルの規則です。

「確率」の読み方には注意が要ります。`0.607` という数は、「この人が合格する確率が、現実に 60.7% だ」と保証する数ではありません。モデルが、学習したデータと式の形のもとで出した、**自信の度合いのような数**です。データが少なかったり、モデルが合っていなかったりすると、現実の割合とずれます（このデータは8人だけなので、とくに頼りない数です）。確率として使いたいときに、どこまで信じてよいかを調べる方法もありますが、この回では扱いません。

### やってみよう

`hours_model.predict_proba([[8]])` と `hours_model.predict_proba([[1]])` を実行してみましょう。合格の確率（2列目）は、8時間では `0.954`、1時間では `0.046` で、どちらも 0 や 1 ちょうどにはなりません。

## 種類の分かれ目を、図で見る：決定境界

特徴量が2つになると、データは平面の上の点になり、種類の分かれ目は**線**になります。この線を**決定境界**と呼びます。アヤメのデータで見ます。アヤメには3種類ありますが、まず、区別がやや難しい2種類（`versicolor` と `virginica`）だけを使い、花びらの長さと幅の2つの特徴量で分けます。

```python
from sklearn.datasets import load_iris

iris_bunch = load_iris(as_frame=True)
iris_table = iris_bunch.frame   # 特徴量4列と、ラベル target の列を持つ表
print(iris_bunch.target_names)   # target の 0, 1, 2 が表す種類

# target が 1（versicolor）か 2（virginica）の行だけ取り出す（isin は「この中のどれか」の意味）
# to_numpy() は、pandas の表や列を、NumPy の配列に直す
two_kinds = iris_table[iris_table["target"].isin([1, 2])]
pair_features = two_kinds[["petal length (cm)", "petal width (cm)"]].to_numpy()   # 花びらの長さと幅
pair_labels = (two_kinds["target"].to_numpy() == 2).astype(int)                   # virginica なら 1、versicolor なら 0

pair_features_train, pair_features_test, pair_labels_train, pair_labels_test = train_test_split(
    pair_features, pair_labels, test_size=0.25, random_state=0
)
print(pair_features_train.shape, pair_features_test.shape)
```

`['setosa' 'versicolor' 'virginica']` に続いて、`(75, 2) (25, 2)` と出ます。練習用75本、確かめ用25本です。学習して、正解率を見ます。

```python
pair_model = LogisticRegression()
pair_model.fit(pair_features_train, pair_labels_train)

print(pair_model.coef_.round(2), pair_model.intercept_.round(2))
print(pair_model.score(pair_features_train, pair_labels_train))   # 練習用の正解率
print(pair_model.score(pair_features_test, pair_labels_test))     # 確かめ用の正解率
```

係数は `[[2.73 1.89]]`、切片は `[-16.35]` で、直線の値は「2.73 × 花びらの長さ ＋ 1.89 × 花びらの幅 − 16.35」です。正解率は、練習用が `0.96`、確かめ用も `0.96`（25本中24本正解）です（分け方で変わります）。「直線の値が 0」になる場所、つまり「長さと幅の組で、確率がちょうど 0.5 になる場所」が、決定境界です。図にします。

```python
from sklearn.inspection import DecisionBoundaryDisplay   # 決定境界を描く道具

fig, ax = plt.subplots(figsize=(5.5, 4.5))
DecisionBoundaryDisplay.from_estimator(
    pair_model, pair_features, response_method="predict",   # 各場所で、予想した種類で塗り分ける
    alpha=0.3, ax=ax,
    xlabel="花びらの長さ（cm）", ylabel="花びらの幅（cm）",
)
ax.scatter(pair_features_train[:, 0], pair_features_train[:, 1], c=pair_labels_train, edgecolor="black", label="練習用")
ax.scatter(pair_features_test[:, 0], pair_features_test[:, 1], c=pair_labels_test, marker="s", edgecolor="black", label="確かめ用")
ax.legend()
plt.show()
```

背景の色が、モデルがその場所で出す予想です。色の境目が、決定境界です。ロジスティック回帰の決定境界は、**直線**になります。直線の値が 0 になる場所が、境界だからです。丸は練習用、四角は確かめ用で、点の色は本当の種類です（紫が `versicolor`、黄色が `virginica`。`c=` に種類の配列を渡すと、種類ごとに色が変わります）。境界の直線から見て反対側に入っている点が、予想を外した点です。

背景を、予想した種類ではなく、**確率**で塗ることもできます。

```python
fig, ax = plt.subplots(figsize=(6.5, 4.5))
display = DecisionBoundaryDisplay.from_estimator(
    pair_model, pair_features, response_method="predict_proba",   # virginica の確率で塗る
    alpha=0.8, ax=ax,
    xlabel="花びらの長さ（cm）", ylabel="花びらの幅（cm）",
)
ax.scatter(pair_features_test[:, 0], pair_features_test[:, 1], c=pair_labels_test, marker="s", edgecolor="black")
fig.colorbar(display.surface_, ax=ax, label="virginica の確率")   # 色と確率の対応を示す帯
plt.show()
```

境界から離れるほど、確率は 0 か 1 に近く、境界の近くは 0.5 付近のぼんやりした色になります。境界のすぐそばの点は、予想の自信が低い点です。なお、右の帯の目盛りが 1 を少し超えることがありますが、色を同じ幅で区切った都合で、確率が 1 を超えるわけではありません。

### やってみよう

特徴量を、花びらでなく、がくの長さ・幅（`"sepal length (cm)"` と `"sepal width (cm)"`）に変えて、同じように学習し、確かめ用の正解率を見てみましょう。この2つの種類を見分けるのに、がくの寸法は花びらの寸法より役に立たず、正解率が下がります（この分け方では、確かめ用が `0.72` です）。

## 種類と確率：predict と predict_proba

ここまでの `predict` は、種類そのものを返します。`predict_proba` は、各種類の確率を返します。確かめ用の最初の5本で、両方を見ます。

```python
print(pair_model.predict(pair_features_test[:5]))                # 予想した種類
print(pair_model.predict_proba(pair_features_test[:5]).round(3))   # 各種類の確率
print(pair_labels_test[:5])                                       # 本当の種類
```

予想は `[0 1 0 1 1]`、本当の種類も `[0 1 0 1 1]` です。`predict_proba` の答えは、行が1本分、列が種類の表です。列の並びは `classes_` の順（ここでは `[0 1]`）なので、1列目が 0（`versicolor`）、2列目が 1（`virginica`）の確率です。先頭の行は `[0.644 0.356]` です。1行の2つの数は、足すと 1 になります。1本目は、種類 0（`versicolor`）の確率が `0.644` なので、`predict` は 0 を返しています。

`predict` と `predict_proba` の関係は、**確率が 0.5 以上の種類を選ぶ**、です（種類が2つのとき）。手で確かめます。

```python
probability_virginica = pair_model.predict_proba(pair_features_test)[:, 1]   # 種類 1 の確率だけ取り出す
predicted_by_hand = (probability_virginica >= 0.5).astype(int)               # 0.5 以上なら 1

print((predicted_by_hand == pair_model.predict(pair_features_test)).all())   # all() は、全部 True なら True
```

`True` と出ます。`predict` の中身は、「確率が 0.5 以上なら種類 1」と決めた結果です。この **0.5** を、**しきい値**と呼びます。しきい値は、変えられます。しきい値を 0.8 にすると、「かなり自信があるときだけ、virginica と答える」ことになります。

```python
for threshold in [0.2, 0.5, 0.8]:
    predicted = (probability_virginica >= threshold).astype(int)
    print(threshold, "virginica と答えた数：", predicted.sum(), "正解率：", (predicted == pair_labels_test).mean())
```

しきい値 `0.2`、`0.5`、`0.8` で、virginica と答えた数は `19`、`13`、`9` 本、正解率は `0.72`、`0.96`、`0.88` です（確かめ用の中の virginica は12本です）。しきい値を下げると、virginica と答える数が増え、上げると減ります。どの値が良いかは、「どちらの間違いを減らしたいか」で決まります。この話は、第6回「分類の評価」で扱います。

### やってみよう

`probability_virginica` が `0.3` 以上 `0.7` 未満の確かめ用の本数を数えてみましょう（`((probability_virginica >= 0.3) & (probability_virginica < 0.7)).sum()` です。`&` は「かつ」です）。境界の近くにある、自信の低い花が、`6` 本あります。

## 3つ以上の種類

ここまでは、種類が2つ（合格か不合格か、versicolor か virginica か）でした。アヤメは3種類（`setosa`、`versicolor`、`virginica`）です。`LogisticRegression` は、種類が3つ以上でも、**同じ書き方**で使えます。2つの種類のときは、確率が2つ（足して 1）でしたが、3つ以上では、種類の数だけ確率が出て、全部足すと 1 になります（その作り方の細かい式は、ここでは扱いません）。4つの特徴量をすべて使います。

```python
iris_features = iris_bunch.data.to_numpy()     # 4つの寸法
iris_labels = iris_bunch.target.to_numpy()     # 0, 1, 2（種類）

iris_features_train, iris_features_test, iris_labels_train, iris_labels_test = train_test_split(
    iris_features, iris_labels, test_size=0.25, random_state=0
)

iris_model = LogisticRegression(max_iter=1000)   # max_iter は、学習の繰り返しの上限
iris_model.fit(iris_features_train, iris_labels_train)

print(iris_features_train.shape, iris_features_test.shape)
print(iris_model.score(iris_features_train, iris_labels_train))
print(iris_model.score(iris_features_test, iris_labels_test))
```

`(112, 4) (38, 4)` と出ます。練習用の正解率は `0.98`、確かめ用の正解率は `0.97`（38本中37本正解）です（版で変わることがあります）。第2回「機械学習とは」の例と同じ分け方・同じ結果です。確かめ用の最初の3本の確率を見ます。

```python
print(iris_model.classes_)                                  # 列の並びが表す種類（0, 1, 2）
print(iris_model.predict_proba(iris_features_test[:3]).round(3))
print(iris_model.predict(iris_features_test[:3]))
print(iris_labels_test[:3])
```

列は、`classes_` の `[0 1 2]` の順に、種類 0、1、2 の確率です。1本目の行は `[0. 0.056 0.944]` で、種類 2（`virginica`）の確率が最大で、`predict` は 2 を返しています。2本目は `[0.013 0.96 0.027]` で種類 1、3本目は `[0.984 0.016 0.]` で種類 0 です。3本とも、予想は本当の種類（`[2 1 0]`）と一致しています。**3つ以上のときの `predict` は、確率がいちばん大きい種類を返します。**

3つの種類のときの決定境界も見ます。花びらの2つの特徴量だけにして学習し、背景を予想した種類で塗ります。

```python
petal_model = LogisticRegression(max_iter=1000)
petal_model.fit(iris_features_train[:, 2:], iris_labels_train)   # 3列目と4列目（花びらの長さと幅）だけ使う

fig, ax = plt.subplots(figsize=(5.5, 4.5))
DecisionBoundaryDisplay.from_estimator(
    petal_model, iris_features[:, 2:], response_method="predict",
    alpha=0.3, ax=ax,
    xlabel="花びらの長さ（cm）", ylabel="花びらの幅（cm）",
)
for kind, kind_name in enumerate(iris_bunch.target_names):   # 種類ごとに、点を描いて名前を付ける
    chosen = iris_labels_test == kind                            # その種類の本だけ True
    ax.scatter(iris_features_test[chosen, 2], iris_features_test[chosen, 3], marker="s", edgecolor="black", label=kind_name)
ax.legend()
plt.show()

print(petal_model.score(iris_features_test[:, 2:], iris_labels_test))
```

図の背景は、予想した種類で3つの領域に分かれ、境界は2本の直線になります（境界のぎざぎざは、細かい格子の上で予想して塗っているためです）。四角は確かめ用で、どの種類かは凡例で見ます（背景の色と点の色は別々に決まるので、同じ色とは限りません）。左の領域に `setosa` が集まり、真ん中が `versicolor`、右上が `virginica` の領域です。`versicolor` と `virginica` の領域が接する境界の近くに、点が重なる場所があります。確かめ用の正解率は、花びらの2つだけでも `0.97` です。4つ使ったときと同じ（38本中37本正解）です。

### やってみよう

`iris_model.predict_proba(iris_features_test[:3]).sum(axis=1)` を実行してみましょう。各行の確率の合計が、`[1. 1. 1.]` と出ます（`sum(axis=1)` は、行ごとの合計です）。

## 正解率と混同行列の入口

ここまで使った**正解率**は、「予想が当たった割合」です。ただ、正解率は1つの数なので、**どの種類をどの種類と間違えたか**は分かりません。それを見る表が、**混同行列**です。

```python
from sklearn.metrics import confusion_matrix

iris_predicted = iris_model.predict(iris_features_test)
print(confusion_matrix(iris_labels_test, iris_predicted))
```

次の表が出ます。

```text
[[13  0  0]
 [ 0 15  1]
 [ 0  0  9]]
```

**行が本当の種類、列が予想した種類**です。行と列の並びは、どちらも種類 0、1、2 の順です。1行目は、本当は種類 0 の13本が、13本とも種類 0 と予想された、という意味です。2行目は、本当は種類 1 の16本のうち、15本は種類 1 と予想されましたが、1本は種類 2 と予想されました。**対角線の数（13、15、9）が、当たった数**で、その合計 `37` が、正解の本数です。対角線の外の数が、間違いです。

間違えた1本は、`versicolor`（1）を `virginica`（2）と答えたものでした。確率を見てみます。

```python
wrong_index = np.where(iris_predicted != iris_labels_test)[0]    # 予想が外れた本の番号（np.where(条件)[0] は、条件が True の場所の番号）
print(wrong_index)
print(iris_model.predict_proba(iris_features_test[wrong_index]).round(3))
```

番号は `[37]`、確率は `[0.001 0.312 0.687]` で、virginica の確率が `0.687` と、versicolor の `0.312` よりやや高かったため、外れました。間違いでも、確率を見ると、自信のなさが分かることがあります。

混同行列の読み方の続き（2つの種類のときの4つの数の呼び方、正解率以外の測り方）は、第6回「分類の評価」で扱います。

### やってみよう

2種類のモデル `pair_model` の、確かめ用の混同行列を出してみましょう（`confusion_matrix(pair_labels_test, pair_model.predict(pair_features_test))` です）。`[[12 1] [0 12]]` と出て、versicolor を virginica と間違えたのが1本、という読み方ができます（分け方で変わります）。

## ほかの分類の方法と、特徴量の大きさ

ロジスティック回帰は、決定境界が直線の、シンプルな分類モデルです。ほかにも、分類の方法はたくさんあります。近くのデータの種類で決める**k 近傍法**は第8回「近いものの多数決（k 近傍法）」、条件を分岐でたどって決める**決定木**とその仲間は、第15回「決定木とランダムフォレスト」で扱います。これらの決定境界は、曲がったり、階段のような形になったりします。どの方法でも、作る、`fit`、`predict`、評価の流れは同じです。

もう1つ、この回では触れなかった話があります。特徴量の**大きさ（単位）がばらばら**なとき、ロジスティック回帰は、学習がうまく進まなかったり、係数が読みにくくなったりすることがあります。そのため、先に特徴量の大きさをそろえることがよく行われます。これは第14回「データの前処理」で扱います。この回のデータは、アヤメも、次の実例も、そろえなくても動くものを選んであります。

## 実例：検査の数値から、腫瘍の種類を予想する

scikit-learn に入っている乳がんのデータ（`load_breast_cancer`）で、分類を通して試します。1件ごとに、腫瘍から取った細胞を顕微鏡で撮った画像から、細胞の核の大きさなどを測った数値（特徴量）と、腫瘍が良性か悪性か（ラベル）が入っています。この回では、特徴量は、核の大きさの `mean radius`（平均の半径）と、画像の濃淡のばらつきの `mean texture` の2つだけにします。学習の練習用のデータなので、ここで作るモデルは実際の診断には使えません。

```python
from sklearn.datasets import load_breast_cancer

cancer_bunch = load_breast_cancer(as_frame=True)
print(cancer_bunch.target_names)                 # ラベル 0, 1 が表す種類
print(cancer_bunch.target.value_counts())        # 各ラベルの件数

cancer_columns = ["mean radius", "mean texture"]
cancer_features_train, cancer_features_test, cancer_labels_train, cancer_labels_test = train_test_split(
    cancer_bunch.data[cancer_columns], cancer_bunch.target, test_size=0.25, random_state=0
)
print(cancer_features_test.shape)
```

`['malignant' 'benign']`（`malignant` が悪性、`benign` が良性）と出ます。ラベルは、悪性が 0（212件）、良性が 1（357件）です。確かめ用は143件になります（`(143, 2)`）。学習して、正解率を見ます。

```python
cancer_model = LogisticRegression(max_iter=1000)
cancer_model.fit(cancer_features_train, cancer_labels_train)

accuracy = cancer_model.score(cancer_features_test, cancer_labels_test)
print(round(float(accuracy), 3))

# 「全部、良性と答える」ときの正解率（確かめ用の中の、良性の割合）
print(round(float((cancer_labels_test == 1).mean()), 3))
```

正解率は `0.902` です。何も考えずに「全部良性」と答えたときの正解率は `0.629` なので、それよりはずっと良い、と分かります。第3回「データを眺める」で見たように、正解率は、種類の割合が偏っていると甘くなるので、こうして**何も考えない答えと比べる**と、読みやすくなります。混同行列も見ます。

```python
cancer_predicted = cancer_model.predict(cancer_features_test)
print(confusion_matrix(cancer_labels_test, cancer_predicted))
```

```text
[[46  7]
 [ 7 83]]
```

行は本当の種類、列は予想した種類（どちらも、悪性 0、良性 1 の順）です。悪性53件のうち、46件を悪性と当て、7件を良性と見逃しました。良性90件のうち、83件を良性と当て、7件を悪性と間違えました。

ここで、しきい値を動かしてみます。このモデルの `classes_` は `[0 1]` で、良性がラベル 1 なので、`predict_proba` の2列目は「良性の確率」です（悪性の確率ではないことに注意します）。しきい値を 0.8 にすると、「かなり自信があるときだけ良性と答える」ことになります。

```python
probability_benign = cancer_model.predict_proba(cancer_features_test)[:, 1]   # 良性（ラベル 1）の確率

for threshold in [0.5, 0.8]:
    predicted = (probability_benign >= threshold).astype(int)
    print("しきい値", threshold, "正解率", round(float((predicted == cancer_labels_test).mean()), 3))
    print(confusion_matrix(cancer_labels_test, predicted))
```

しきい値 `0.5` は上と同じ結果で、`0.8` では正解率が `0.846` に下がり、混同行列は `[[52 1] [21 69]]` になります。悪性の見逃し（悪性を良性と答えた数）は 7 件から 1 件に減りました。そのかわり、良性を悪性と間違える数が、7 件から 21 件に増えました。しきい値を動かすと、2種類の間違いの数が、片方を減らせば片方が増える形で動きます。見逃しのほうが重大な場面なら、正解率が少し下がっても、（良性の確率に当てる）しきい値を上げるほうが良いこともあります。どの間違いをどれだけ避けたいかを、どう数で表し、どう選ぶかは、第6回「分類の評価」で扱います。

## 例題

### 問1（コードを少し変える）

次のコードは、本文の合否のデータで、3時間・5時間・7時間の人の、予想した種類を表示します。動かしたあと、下の空のセルで、3人の**合格の確率**を表示し、さらに、「合格の確率が 0.7 以上のときだけ合格と予想する」とした結果（`True` か `False` の配列）を表示してください（確率は `[0.214 0.607 0.897]` 付近、結果は `[False False True]` になります）。

```python
hours_new = np.array([[3], [5], [7]])
print(hours_model.predict(hours_new))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。scikit-learn の LogisticRegression で、predict ではなく合格の確率を取り出し、0.7 以上かどうかで判定したいです。答えは言わずに、使うメソッドと、列の選び方のヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、本文の2種類のアヤメ（`pair_features_train` など）で、特徴量を**花びらの長さの1つだけ**にして学習し、確かめ用の正解率を表示します。動かしたあと、下の空のセルで、練習用の正解率も表示して、確かめ用と比べてください（確かめ用は `0.88`、練習用は `0.95` 付近です）。1つだけにすると、花びらの長さと幅の2つを使ったとき（どちらも `0.96`）より、正解率が下がります。

```python
length_model = LogisticRegression()
length_model.fit(pair_features_train[:, [0]], pair_labels_train)   # 1列目だけ使う（[[0]] の形で、表のまま取り出す）

print(length_model.score(pair_features_test[:, [0]], pair_labels_test))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。scikit-learn の score で、練習用データの正解率も出したいです。答えは言わずに、どの引数を渡せばよいかのヒントを 1 つだけください。」

### 問3（自分で書く）

本文の3種類のアヤメのモデル（`iris_model`）で、確かめ用の**最初の10本**について、`predict_proba` で出した確率のうち、いちばん大きい確率を表示してください（`.max(axis=1)` が使えます）。そのあと、10本の中で、いちばん大きい確率が 0.9 未満の本が何本あるかを数えて、表示してください（`2` 本です）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。NumPy の 2次元配列で、各行の最大値を取り出し、ある値より小さい行の数を数えたいです。答えは言わずに、使う書き方のヒントを 1 つだけください。」

### 問4（自分で書く）

本文の乳がんのデータ（`cancer_features_test`、`cancer_model` など）で、しきい値を `0.3` にしたときの、混同行列と正解率を表示してください（混同行列は `[[42 11] [5 85]]`、正解率は `0.888` 付近です）。そのあと、しきい値 `0.5` のとき（悪性の見逃し 7 件、良性を悪性と間違えた数 7 件）と比べて、悪性の見逃し（悪性を良性と答えた数）がどう変わったかを、コメントで1行書いてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。predict_proba の確率を、自分で決めたしきい値で 0 と 1 に直して、混同行列を作りたいです。答えは言わずに、手順のヒントを 1 つだけください。」

## この回のポイント

- 分類は、種類を当てる教師あり学習。ロジスティック回帰は、直線の値をシグモイド関数で 0 から 1 の数に変え、それを確率として使う。ただし、その数が現実の割合と合っている保証はない
- 決定境界は、種類の分かれ目の線。ロジスティック回帰では直線になる。2つの種類では、確率が 0.5 の場所が境界
- `predict` は種類、`predict_proba` は各種類の確率を返す。2つの種類では 0.5 以上で選ぶのが基本で、しきい値を動かすと、2種類の間違いの数が動く。3つ以上では、確率がいちばん大きい種類を選ぶ
- 正解率は、種類の割合が偏っていると甘くなる。混同行列は、行が本当の種類、列が予想した種類で、対角線の外が間違い
- 詳しい評価は第6回「分類の評価」、特徴量の大きさをそろえる話は第14回「データの前処理」で扱う。k 近傍法や決定木は、第8回「近いものの多数決（k 近傍法）」、第15回「決定木とランダムフォレスト」で見る

## 解答

### 問1の解答

```python
hours_probability = hours_model.predict_proba(hours_new)[:, 1]   # 2列目（合格の確率）だけ取り出す
print(hours_probability.round(3))
print(hours_probability >= 0.7)
```

確率は `[0.214 0.607 0.897]`、結果は `[False False True]` です。`predict` は、0.5 を境に `[0 1 1]` を返していましたが、しきい値を 0.7 にすると、5時間の人（確率 `0.607`）は、合格と予想されなくなりました。しきい値を変えると、同じモデルから、別の判定が作れます。

### 問2の解答

```python
print(length_model.score(pair_features_train[:, [0]], pair_labels_train))
```

練習用は `0.947`、確かめ用は `0.88` です。1つの特徴量だけだと、2つの種類が重なる部分が増えて、間違いが増えます。また、練習用のほうが確かめ用より高く出ていますが、確かめ用は25本だけなので、1本の違いで正解率が `0.04` 動きます。この差が、モデルの問題なのか、分け方の偶然なのかは、これだけでは言い切れません。

### 問3の解答

```python
probability_top10 = iris_model.predict_proba(iris_features_test[:10])
largest = probability_top10.max(axis=1)   # 各行の最大値（いちばん大きい確率）

print(largest.round(3))
print((largest < 0.9).sum())
```

最大の確率は `[0.944 0.96 0.984 0.977 0.97 0.994 0.982 0.747 0.738 0.936]` で、`0.9` 未満のものが `2` 本あります（8本目と9本目です。予想した種類は決まっていますが、自信は高くありません）。`max(axis=1)` は、行ごとの最大値を取ります。`(largest < 0.9)` は `True` と `False` の配列で、`sum()` で `True` の数を数えられます。

### 問4の解答

```python
predicted_03 = (probability_benign >= 0.3).astype(int)

print(confusion_matrix(cancer_labels_test, predicted_03))
print(round(float((predicted_03 == cancer_labels_test).mean()), 3))

# しきい値を 0.5 から 0.3 に下げたので、良性と答える条件が緩くなった。
# 悪性の見逃し（悪性を良性と答えた数）は 7 件から 11 件に増えた。
```

混同行列は `[[42 11] [5 85]]`、正解率は `0.888` です。行は本当の種類、列は予想です。1行目の `[42 11]` は、悪性53件のうち 42 件を悪性と当て、11 件を良性と見逃したことを表します。2行目の `[5 85]` は、良性90件のうち 5 件を悪性と間違え、85 件を良性と当てたことを表します。このモデルの確率は**良性の確率**なので、しきい値を下げると、良性と答える数が増え、悪性の見逃しが増えます（7 件から 11 件）。かわりに、良性を悪性と間違える数は 7 件から 5 件に減りました。しきい値を上げたとき（0.8）の、逆の動きです。正解率は `0.902` から `0.888` に少し下がりました。

次の回：第6回「分類の評価」
