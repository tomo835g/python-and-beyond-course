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

# 教材4「機械学習」第17回　交差検証とパラメータの調整

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/17_cross_validation.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 1回の分け方だけで点数を決めると、分け方しだいで点数が揺れることを確かめ、`KFold`・`StratifiedKFold` と `cross_val_score` で、分け方を変えながら何度も評価できる
- `Pipeline` と `GridSearchCV` を使って、前処理も含めた設定（k 近傍法の k、Ridge の alpha など）を、練習用のデータの中だけで選べる
- 選んだあとに確かめ用で1回だけ確かめる順序を守り、「選んだ設定の交差検証の点数は、少し甘くなる」ことを説明できる

## 先に済ませておく回

- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材4 第3回「データを眺める」
- 教材4 第4回「回帰」
- 教材4 第5回「分類」
- 教材4 第7回「過学習と正則化」
- 教材4 第8回「近いものの多数決（k 近傍法）」
- 教材4 第13回「通してやってみる」
- 教材4 第14回「データの前処理」

## 1回の分け方は揺れる

これまでの回では、データを練習用と確かめ用に**1回だけ**分けて、確かめ用の点数でモデルを評価してきました。ところが、第6回「分類の評価」、第8回「近いものの多数決（k 近傍法）」などで見たとおり、確かめ用の件数が少ないと、分け方を変えるだけで点数が動きます。この回では、それを実際に数えて確かめ、動きを抑える方法を学びます。

まず、準備をします（`matplotlib-fontja` は、グラフの中で日本語を使うためで、数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

from sklearn.datasets import load_breast_cancer, load_iris, load_wine, load_diabetes
from sklearn.model_selection import (
    train_test_split, KFold, StratifiedKFold, cross_val_score, GridSearchCV,
)
from sklearn.pipeline import Pipeline, make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression, LinearRegression, Ridge, Lasso
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import mean_squared_error
```

乳がんの腫瘍のデータ（第5回「分類」の `load_breast_cancer`、569件）で、標準化とロジスティック回帰をつないだモデルを、`random_state` を `0` から `19` まで変えて、20通りの分け方で評価します（`Pipeline` は、第14回「データの前処理」と同じ、処理をつなぐ道具です）。

```python
cancer = load_breast_cancer(as_frame=True)
cancer_features, cancer_labels = cancer.data, cancer.target

logistic_model = make_pipeline(StandardScaler(), LogisticRegression(max_iter=1000))

split_accuracies = []
for seed in range(20):
    # seed を変えるたびに、練習用と確かめ用の分け方が変わる
    train_features, valid_features, train_labels, valid_labels = train_test_split(
        cancer_features, cancer_labels, test_size=0.25, random_state=seed
    )
    logistic_model.fit(train_features, train_labels)
    split_accuracies.append(logistic_model.score(valid_features, valid_labels))

print(np.round(split_accuracies, 3))
print("最小", round(min(split_accuracies), 3), " 最大", round(max(split_accuracies), 3),
      " 平均", round(np.mean(split_accuracies), 3))

plt.figure(figsize=(7, 3))
plt.plot(range(20), split_accuracies, "o-")
plt.xticks(range(20))
plt.xlabel("分け方（random_state）")
plt.ylabel("確かめ用の正解率")
plt.show()
```

同じモデルなのに、確かめ用の正解率は、最小 `0.958` から最大 `0.993` まで動きました（平均は `0.975`）。確かめ用は143件なので、1件で約 `0.007` 動き、`0.958` と `0.993` の差は、5件ぶんです。「この分け方で `0.993` が出たから、このモデルは `0.993` の力がある」と言い切るのは危険だと分かります。

### やってみよう

`test_size=0.25` を `0.5` に変えて、最小と最大の差がどう変わるか見てみましょう。確かめ用が増えるので、揺れは変わるはずです（練習用が減る影響もあります）。見終わったら、`0.25` に戻しておきましょう。

## 交差検証：分け方を変えながら、全部のデータを確かめに使う

動きを抑える方法が、**交差検証**（cross validation）です。データを同じ大きさの **K 個の組**（fold、フォールド）に分け、次を K 回くり返します。

1. 1つの組を「確かめ用」にして、残りの K - 1 個の組を「練習用」にする
2. 練習用で学習し、確かめ用で点数を出す

K 個の組が、1回ずつ確かめ用になるので、**すべてのデータが、ちょうど1回ずつ確かめに使われます**。K 個の点数が手に入るので、その平均と、ばらつき（標準偏差）を見ます。

scikit-learn では、分け方を決める道具が `KFold` です。まず、10件だけの小さなデータで、どう分けるかを目で見ます。

```python
small_data = np.arange(10)     # 0 から 9 までの10件
fold_splitter = KFold(n_splits=5, shuffle=True, random_state=0)   # 5組に分ける（分ける前に並べ替える）

fold_table = np.zeros((5, 10))   # 行：何回目、列：データの番号（0＝練習用、1＝確かめ用）
for fold_number, (train_index, valid_index) in enumerate(fold_splitter.split(small_data)):
    fold_table[fold_number, valid_index] = 1
    print(f"{fold_number + 1}回目  練習用 {train_index}  確かめ用 {valid_index}")

plt.figure(figsize=(7, 2.6))
plt.imshow(fold_table, cmap="Blues", aspect="auto")
plt.xticks(range(10)); plt.yticks(range(5), [f"{i}回目" for i in range(1, 6)])
plt.xlabel("データの番号（濃い四角が、その回の確かめ用）")
plt.show()
```

5回のそれぞれで、2件が確かめ用になり、10件が、ちょうど1回ずつ確かめ用に入っています。引数の意味は、次のとおりです。

- `n_splits`：組の数 K（よく使うのは 5 か 10）
- `shuffle=True`：分ける前に、データを並べ替える（理由は、あとの「並び順に気をつける」で見ます）
- `random_state`：並べ替えの乱数を固定する（毎回同じ分け方にするため）

実際の評価は、`cross_val_score` が、この分け、学習、点数の計算を、まとめてやってくれます。上の20通りで使ったものと同じモデルで、5組に分けて評価します。

```python
five_folds = KFold(n_splits=5, shuffle=True, random_state=0)
logistic_scores = cross_val_score(logistic_model, cancer_features, cancer_labels, cv=five_folds)

print(np.round(logistic_scores, 3))
print("平均", round(logistic_scores.mean(), 3), " 標準偏差", round(logistic_scores.std(), 3))
```

5個の点数は `0.965、0.982、0.956、0.956、1.0` で、平均は `0.972`、標準偏差は `0.017` です。1つの分け方の `0.993` より、全体を使った `0.972` のほうが、このモデルの力を表す数として落ち着いています。

ここで大事なのは、`cross_val_score` に渡したのが、**`Pipeline`（標準化とロジスティック回帰）** であることです。`cross_val_score` は、5回のそれぞれで、`Pipeline` を**練習用だけで `fit`** します。標準化の平均と標準偏差も、練習用だけから計算されるので、確かめ用の情報は漏れません（第14回「データの前処理」で見た、データの漏れを防ぐ書き方です）。もし、`cross_val_score` の前に、全データを標準化してしまうと、確かめ用の情報が、練習用の標準化に混ざります。前処理は、必ず `Pipeline` の中に入れます。

### やってみよう

`n_splits=5` を `10` に変えて、平均と標準偏差がどう変わるか見てみましょう。見終わったら、`5` に戻しておきましょう。

## 同じ分け方で、2つのモデルを比べる

k 近傍法（第8回「近いものの多数決（k 近傍法）」）と、ロジスティック回帰を、**同じ分け方**で比べます。分け方をそろえると、「モデルの違い」だけを比べられます。

```python
knn_model = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=5))
knn_scores = cross_val_score(knn_model, cancer_features, cancer_labels, cv=five_folds)   # five_folds は同じもの

compare_table = pd.DataFrame({"ロジスティック回帰": logistic_scores, "k 近傍法（k=5）": knn_scores})
compare_table.index = [f"{i}組目" for i in range(1, 6)]
print(compare_table.round(3))
print(compare_table.mean().round(3))
print(compare_table.std(ddof=0).round(3))     # ばらつき（標準偏差）
```

平均は、ロジスティック回帰が `0.972`、k 近傍法が `0.965` です。差は `0.007` で、5組のそれぞれの差は、`+0.009、+0.026、0、-0.026、+0.027` と、プラスにもマイナスにも動きます。標準偏差（ロジスティック回帰が `0.017`、k 近傍法が `0.011`）と比べると、差は小さく、**どちらが良いとは、このデータだけでは言い切れません**。第4回「回帰」、第8回「近いものの多数決（k 近傍法）」で、1回の分け方では順位が入れ替わるかもしれないと書いた理由が、これです。

## 並び順に気をつける：StratifiedKFold

`KFold(shuffle=False)`（並べ替えない）は、データの並びが偏っていると、困ったことになります。あやめのデータ（第5回「分類」の `load_iris`、150件）は、最初の50件が1種類目、次の50件が2種類目、最後の50件が3種類目、と**種類ごとに並んでいます**。3組に分けると、どうなるでしょうか。

```python
iris_features, iris_labels = load_iris(return_X_y=True)
iris_model = make_pipeline(StandardScaler(), LogisticRegression(max_iter=1000))

for fold_number, (train_index, valid_index) in enumerate(KFold(n_splits=3).split(iris_features)):
    print(f"{fold_number + 1}回目の確かめ用の、種類ごとの件数", np.bincount(iris_labels[valid_index], minlength=3))

print("並べ替えない KFold  ", cross_val_score(iris_model, iris_features, iris_labels, cv=KFold(n_splits=3)))
```

確かめ用は、1回目が `[50, 0, 0]`、2回目が `[0, 50, 0]`、3回目が `[0, 0, 50]` で、**確かめ用が1種類だけ**になります。しかも、練習用には、その種類が1件も入らないので、点数は `0.0、0.0、0.0` です。モデルが悪いのではなく、**分け方が悪い**のです。

直し方は2つあります。

- `shuffle=True`（並べ替えてから分ける）にする
- **`StratifiedKFold`** を使う。どの組でも、種類ごとの割合が、全体とほぼ同じになるように分ける

```python
print("並べ替える KFold    ", cross_val_score(iris_model, iris_features, iris_labels,
                                             cv=KFold(n_splits=3, shuffle=True, random_state=0)))
print("StratifiedKFold     ", cross_val_score(iris_model, iris_features, iris_labels,
                                             cv=StratifiedKFold(n_splits=3)))

# 乳がんのデータで、確かめ用に入る「悪性（0）」「良性（1）」の件数
for fold_number, (train_index, valid_index) in enumerate(
        StratifiedKFold(n_splits=5, shuffle=True, random_state=0).split(cancer_features, cancer_labels)):
    print(f"{fold_number + 1}回目の確かめ用  悪性・良性", np.bincount(cancer_labels.iloc[valid_index]))
```

どちらも、まともな点数になります（並べ替える `KFold` は `0.94、0.96、0.96`、`StratifiedKFold` は `0.98、0.96、0.96`）。乳がんのデータでは、5つの確かめ用の悪性・良性の件数が、`[43, 71]`、`[43, 71]`、`[42, 72]`、`[42, 72]`、`[42, 71]` と、全体の割合（悪性212件、良性357件）に近くそろいます。

分類では、**`StratifiedKFold` を使うのが基本**です。なお、`cross_val_score` の `cv` に、`cv=5` のように整数を渡し、モデルが分類器のときは、自動で `StratifiedKFold`（並べ替えなし）が使われます。ただし、並べ替えなしなので、データの並び順に気をつける点は、同じです。回帰では、種類がないので `KFold` を使います。

### やってみよう

上の `StratifiedKFold(n_splits=3)` を、`StratifiedKFold(n_splits=3, shuffle=True, random_state=0)` に変えて、点数が変わるか見てみましょう。見終わったら、元に戻しておきましょう。

## GridSearchCV：設定を、交差検証で選ぶ

k 近傍法の k や、Ridge の alpha のような、**学習の前に人が決める設定**を、**ハイパーパラメータ**と呼びます。第7回「過学習と正則化」の alpha と `C`、第8回「近いものの多数決（k 近傍法）」の k、第15回「決定木とランダムフォレスト」の木の深さ、第16回「勾配ブースティング」の木の数と学習率など、これまでの回で「選び方は第17回で扱う」と書いてきたものは、どれもハイパーパラメータです。候補を並べて、交差検証の点数がいちばん良いものを選ぶ道具が、`GridSearchCV` です。

まず、**確かめ用を先に取り分けて、しまっておきます**。選ぶ作業はすべて、練習用の中だけで行います。

```python
train_features, test_features, train_labels, test_labels = train_test_split(
    cancer_features, cancer_labels, test_size=0.25, random_state=0, stratify=cancer_labels
)
print(len(train_labels), len(test_labels))
```

練習用は `426` 件、確かめ用は `143` 件です。

次に、標準化と k 近傍法をつないだ `Pipeline` に、名前を付けます。`GridSearchCV` に候補を渡すとき、「どの部品の、どの設定か」を、**`部品の名前__設定の名前`**（アンダースコア2つ）で書くためです。

```python
knn_pipeline = Pipeline([
    ("scale", StandardScaler()),               # 部品の名前は "scale"
    ("knn", KNeighborsClassifier()),           # 部品の名前は "knn"
])

k_candidates = list(range(1, 30, 2))           # 1, 3, 5, ..., 29
search_cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=0)

knn_search = GridSearchCV(knn_pipeline, param_grid={"knn__n_neighbors": k_candidates}, cv=search_cv)
knn_search.fit(train_features, train_labels)     # 練習用だけを渡す。確かめ用は渡さない

print("選ばれた設定", knn_search.best_params_)
print("そのときの、交差検証の平均", round(knn_search.best_score_, 3))
```

`GridSearchCV` は、候補のそれぞれ（15個）について、練習用の中で5組の交差検証をして、平均がいちばん高い設定を選びます。選ばれたのは `k = 7` で、平均は `0.972` でした。さらに、選んだ設定で**練習用の全部を使って、学習し直したモデル**が、`knn_search` の中に入っていて、そのまま `predict` や `score` に使えます。

候補ごとの点数の表と、図も見ましょう。

```python
search_table = pd.DataFrame(knn_search.cv_results_)[["param_knn__n_neighbors", "mean_test_score", "std_test_score"]]
search_table.columns = ["k", "平均", "標準偏差"]
print(search_table.round(3).to_string(index=False))

plt.figure(figsize=(7, 3.5))
plt.errorbar(search_table["k"], search_table["平均"], yerr=search_table["標準偏差"], fmt="o-", capsize=3)
plt.xlabel("k（近くの何件を見るか）")
plt.ylabel("交差検証の正解率（平均と、標準偏差の幅）")
plt.show()
```

平均は、`k = 7` の `0.972` が最高で、`k = 13` までは `0.96` 前後を保ち、k が大きくなるほど `0.95` 近くまで下がります。ただし、標準偏差は `0.02` 前後あり、**`k = 7` と `k = 5`（`0.967`）や `k = 13`（`0.967`）の差は、標準偏差よりずっと小さい**ので、「`k = 7` が本当に一番良い」とは言い切れません。「k が小さめから中くらいなら、どれも同じくらい良く、大きすぎると少し下がる」と読むのが、点数に見合った言い方です。

### やってみよう

`k_candidates` を、`list(range(1, 60, 2))` に変えて、図の右側がどうなるか見てみましょう（k が大きすぎると、どうなるでしょうか）。見終わったら、元に戻しておきましょう。

## 選んだあとに、確かめ用で1回だけ

ここで初めて、しまっておいた確かめ用を使います。**選び終わったモデルを、確かめ用で、1回だけ**確かめます。

```python
print("交差検証の平均（選ぶときに見た値）", round(knn_search.best_score_, 3))
print("確かめ用の正解率                  ", round(knn_search.score(test_features, test_labels), 3))
```

交差検証の平均は `0.972`、確かめ用は `0.958` です（確かめ用は143件で、1件の違いが約 `0.007` なので、`0.014` の差は2件ぶんです）。これだけでは偶然かもしれませんが、次に、**選んだ設定の交差検証の点数は、少し甘くなる**ことを、はっきり見えるデータで確かめます。

### 選んだ点数は、楽観的になる

**答えが偶然でしか決まらないデータ**を作ります。特徴量は、正規分布の乱数で、正解ラベル（0 か 1）も、**コイン投げのように乱数で決めます**。どんなモデルを使っても、本当の正解率は `0.5` のはずです。学習用60件、確かめ用2000件を作り、k や重みなど、80通りの設定を `GridSearchCV` で選びます。

```python
rng = np.random.default_rng(0)
noise_train_features = rng.normal(size=(60, 10))
noise_train_labels = rng.integers(0, 2, 60)          # 特徴量とは無関係な、乱数のラベル
noise_test_features = rng.normal(size=(2000, 10))
noise_test_labels = rng.integers(0, 2, 2000)

noise_search = GridSearchCV(
    KNeighborsClassifier(),
    param_grid={"n_neighbors": list(range(1, 40, 2)), "weights": ["uniform", "distance"], "p": [1, 2]},
    cv=StratifiedKFold(n_splits=5, shuffle=True, random_state=0),
)
noise_search.fit(noise_train_features, noise_train_labels)

print("設定の数", len(noise_search.cv_results_["params"]))
print("80通りの、交差検証の平均の平均", round(noise_search.cv_results_["mean_test_score"].mean(), 3))
print("選ばれた設定", noise_search.best_params_)
print("交差検証の平均（選んだ点数）", round(noise_search.best_score_, 3))
print("確かめ用（2000件）の正解率  ", round(noise_search.score(noise_test_features, noise_test_labels), 3))
```

設定は80通りあり、選ばれた設定（`n_neighbors=35`、`p=1`、`weights="uniform"`）の交差検証の平均は `0.75` ですが、確かめ用2000件の正解率は `0.499` で、ほぼ `0.5` です。

80通り全部の平均は `0.633` です。これも `0.5` より高いのは、学習用が60件しかなく、この60件が、たまたま規則があるように見える並びになっていたためです（乱数の種を変えると、この値は `0.5` の上にも下にも動きます）。そこから、いちばん良い1つを選ぶと、`0.75` まで上がります。当たるはずがないデータでも、たくさんの設定から、点数がいちばん良いものを選ぶと、「運よく高く出た設定」が選ばれやすく、**選んだ設定の交差検証の点数は、実際より楽観的（甘い）** になります。

この回の乳がんのデータでは、設定が15個だけで、データにも本物の規則があるので、甘さは小さいはずです。それでも、`best_score_`（選んだ点数）は、**「初めて見るデータでの点数の見込み」としては使わず**、確かめ用の、1回だけの点数を、見込みとして使います。確かめ用を、選ぶ作業に使ってしまうと、確かめ用の点数も同じように甘くなるので、確かめ用は、最後まで取っておくのです（第13回「通してやってみる」、第16回「勾配ブースティング」と同じ決まりです）。

第12回「画像を数として扱う」で、確率のしきい値（`0.9`）を手で選び、「選び方は第17回で扱う」と書きました。しきい値も、学習の前ではなく後に決めるものですが、考え方は同じです。いくつかの候補を、練習用の中の交差検証（または、練習用から取り分けた検証用）で比べて決め、確かめ用は、決めたしきい値を最後に1回確かめるだけに使います。

**入れ子の交差検証**（nested cross validation）という方法もあります。「設定を選ぶ作業」まで含めて、外側の交差検証の中に入れます。外側の5回のそれぞれで、外側の練習用（4組ぶん）の中だけで `GridSearchCV` が k を選び直し、選ばれたモデルを、選ぶ作業に一度も使っていない外側の確かめ用（残りの1組）で評価します。こうして出た点数は、「この選び方で作ったモデルが、初めて見るデータでどのくらい当たるか」の見込みで、選んだ点数のようには甘くなりません。確かめ用を1つ取り分ける代わりの方法なので、ここでは全569件を使います。この回では、触れるだけにして、コードの一例だけ見ます。

```python
outer_scores = cross_val_score(
    GridSearchCV(knn_pipeline, {"knn__n_neighbors": k_candidates}, cv=search_cv),   # 選ぶ作業ごと、渡す
    cancer_features, cancer_labels,
    cv=StratifiedKFold(n_splits=5, shuffle=True, random_state=1),   # 外側の分け方
)
print(np.round(outer_scores, 3), round(outer_scores.mean(), 3))
```

外側の5組の点数は `0.956、0.991、0.965、0.956、0.965` で、平均は `0.967` です。先ほどの `best_score_` の `0.972`（練習用426件の中で、選んだ k の点数）と比べると、少し低くなっています。ただし、使ったデータも違い、差も小さいので、この1回の結果から「入れ子にすると必ずこれだけ下がる」とまでは言えません。外側の5回のそれぞれで設定を選び直すので、時間は、`GridSearchCV` を1回するときの約5倍かかります。

## 時系列のデータは、ランダムに分けない

`KFold(shuffle=True)` は、データを並べ替えてから分けます。**時間の順に並んだデータ**（毎日の売り上げなど）で、これをすると、**未来のデータで学習して、過去を当てる**ことになります。実際には、未来のデータは、予想する時点では手に入りません。

次の図で、12か月のデータを、並べ替えて5組に分けたときに、どの月が確かめ用に入るかを見ます。

```python
month_numbers = np.arange(1, 13)       # 1月から12月
month_table = np.zeros((5, 12))
for fold_number, (train_index, valid_index) in enumerate(
        KFold(n_splits=5, shuffle=True, random_state=0).split(month_numbers)):
    month_table[fold_number, valid_index] = 1
    print(f"{fold_number + 1}回目  確かめ用の月 {month_numbers[valid_index]}  練習用の月 {month_numbers[train_index]}")

plt.figure(figsize=(8, 2.6))
plt.imshow(month_table, cmap="Blues", aspect="auto")
plt.xticks(range(12), month_numbers); plt.yticks(range(5), [f"{i}回目" for i in range(1, 6)])
plt.xlabel("月（濃い四角が、その回の確かめ用）")
plt.show()
```

たとえば1回目の確かめ用は `5、7、12` 月ですが、練習用に `6`、`8`〜`11` 月が入っています。5月を当てるのに、6月以降のデータで学習していることになり、**確かめ用より未来の月が、練習用に混ざっています**。これは、データの漏れの一種で、点数が、実際より良く出てしまいます。時系列では、「過去で学習し、そのあとの時期で確かめる」順に分けます。その分け方や、時系列の予想の方法は、第19回「時系列の予測」で扱う予定です。

## 実例：糖尿病のデータで、Ridge の alpha を選ぶ

通して、やってみます。糖尿病の進み具合のデータ（第4回「回帰」で使った `load_diabetes`、442人、特徴量10個）で、第7回「過学習と正則化」の Ridge の alpha を、選びます。手順は、次のとおりです。

1. 確かめ用を取り分けて、しまう
2. 練習用の中で、alpha を、`GridSearchCV` で選ぶ（標準化は `Pipeline` の中）
3. 選んだモデルを、確かめ用で、1回だけ確かめる

回帰なので、点数には RMSE（第4回「回帰」。小さいほど良い）を使います。`GridSearchCV` や `cross_val_score` は「**大きいほど良い**」という決まりで動くので、RMSE には、**マイナスをつけた** `neg_root_mean_squared_error` を `scoring` に渡します（マイナスの値が、0 に近いほど良い）。

```python
diabetes = load_diabetes(as_frame=True)
diabetes_train_features, diabetes_test_features, diabetes_train_target, diabetes_test_target = train_test_split(
    diabetes.data, diabetes.target, test_size=0.25, random_state=0
)
print(diabetes_train_features.shape, diabetes_test_features.shape)

ridge_pipeline = Pipeline([("scale", StandardScaler()), ("ridge", Ridge())])
alpha_candidates = [0.01, 0.1, 1, 3, 10, 30, 100, 300]
ridge_cv = KFold(n_splits=5, shuffle=True, random_state=0)       # 回帰なので KFold

ridge_search = GridSearchCV(
    ridge_pipeline, param_grid={"ridge__alpha": alpha_candidates}, cv=ridge_cv,
    scoring="neg_root_mean_squared_error",
)
ridge_search.fit(diabetes_train_features, diabetes_train_target)

alpha_table = pd.DataFrame(ridge_search.cv_results_)[["param_ridge__alpha", "mean_test_score", "std_test_score"]]
alpha_table.columns = ["alpha", "RMSE の平均", "標準偏差"]
alpha_table["RMSE の平均"] = -alpha_table["RMSE の平均"]            # マイナスを外して、RMSE にする
print(alpha_table.round(2).to_string(index=False))
print("選ばれた alpha", ridge_search.best_params_["ridge__alpha"])
```

練習用は `331` 件、確かめ用は `111` 件です。RMSE の平均は、alpha が `0.01` から `30` までは `54.04`〜`54.09` でほとんど変わらず、`10` が最小（`54.03`）で選ばれましたが、`100` で `54.82`、`300` で `57.92` と悪くなります。標準偏差は `3.9` 前後あり、**`alpha` が `0.01` と `10` の差（`0.06`）は、標準偏差よりはるかに小さい**ので、この範囲は、「どれでも同じ」です。罰を強くしすぎると（`300`）、悪くなる、ということだけが、はっきり言えます。

alpha を選んだモデルと、罰のない線形回帰を、確かめ用で、1回だけ比べます。

```python
def rmse(true_values, predictions):
    # 予想のずれの大きさ（第4回「回帰」の RMSE）
    return np.sqrt(mean_squared_error(true_values, predictions))

plain_model = make_pipeline(StandardScaler(), LinearRegression()).fit(diabetes_train_features, diabetes_train_target)
plain_scores = cross_val_score(plain_model, diabetes_train_features, diabetes_train_target, cv=ridge_cv,
                               scoring="neg_root_mean_squared_error")

print("罰なし  交差検証 RMSE", round(-plain_scores.mean(), 2),
      " 確かめ用 RMSE", round(rmse(diabetes_test_target, plain_model.predict(diabetes_test_features)), 2))
print("Ridge   交差検証 RMSE", round(-ridge_search.best_score_, 2),
      " 確かめ用 RMSE", round(rmse(diabetes_test_target, ridge_search.predict(diabetes_test_features)), 2))
```

罰なしは、交差検証 `54.09`、確かめ用 `56.39`、Ridge（`alpha = 10`）は、交差検証 `54.03`、確かめ用 `56.45` です。**Ridge のほうが良いとは言えません**（確かめ用では、わずかに悪くなりました）。このデータは、件数に対して特徴量が少ない（10個）ので、罰をつけても、あまり変わらないのです。「手間をかけて alpha を選んだのに、効果がなかった」という結果も、正直に書きます。また、確かめ用の `56.4` 前後は、交差検証の `54` 前後より、少し悪い値ですが、確かめ用は111人だけなので、この差の大きさを、偶然かどうかまでは、言い切れません。

### やってみよう

`alpha_candidates` の最後に `1000` と `3000` を足して、RMSE がどこまで悪くなるか見てみましょう。見終わったら、元に戻しておきましょう。

## 例題

### 問1（コードを少し変える）

本文の `cross_val_score(logistic_model, ...)` を、`KFold(n_splits=10, shuffle=True, random_state=0)` に変えて、10個の点数の平均と標準偏差を、表示してください。`5` 組のとき（平均 `0.972`、標準偏差 `0.017`）と比べます。

```python
# 例：本文の5組（平均と標準偏差を表示）
example_scores = cross_val_score(logistic_model, cancer_features, cancer_labels, cv=five_folds)
print(round(example_scores.mean(), 3), round(example_scores.std(), 3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。cross_val_score で、KFold の分割数を 10 にして、点数の平均と標準偏差を表示したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問2（コードを少し変える）

ワインのデータ（`load_wine`、3種類のワイン、178件、成分の13個の数値）で、k 近傍法（`n_neighbors=5`）を、**標準化なし**と**標準化あり**（`make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=5))`）で、同じ `StratifiedKFold(n_splits=5, shuffle=True, random_state=0)` で評価し、それぞれの5個の点数の平均を表示してください。

```python
wine_features, wine_labels = load_wine(return_X_y=True)
wine_cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=0)

# 例：標準化なし
plain_knn_scores = cross_val_score(KNeighborsClassifier(n_neighbors=5), wine_features, wine_labels, cv=wine_cv)
print(round(plain_knn_scores.mean(), 3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。同じ StratifiedKFold で、標準化なしの k 近傍法と、make_pipeline で標準化をつないだ k 近傍法の、cross_val_score の平均を比べたいです。答えは言わずに、ヒントを 1 つだけください。」

### 問3（自分で書く）

問2のワインのデータを、練習用と確かめ用に分けてあります（確かめ用は30%、`stratify` あり）。標準化と k 近傍法の `Pipeline` を、`GridSearchCV`（`k` の候補は `1, 3, ..., 15`、`wine_cv` を使う）で、練習用の中だけで選び、選ばれた k と、交差検証の平均を表示してください。そのあと、確かめ用で**1回だけ**正解率を出します。

```python
wine_train_features, wine_test_features, wine_train_labels, wine_test_labels = train_test_split(
    wine_features, wine_labels, test_size=0.3, random_state=0, stratify=wine_labels
)
print(wine_train_features.shape, wine_test_features.shape)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。Pipeline に名前を付けて GridSearchCV で k 近傍法の k を選び、選んだあとに確かめ用で1回だけ正解率を出したいです。パラメータ名の書き方（部品の名前と設定の名前のつなぎ方）が分かりません。答えは言わずに、ヒントを 1 つだけください。」

### 問4（自分で書く）

本文の糖尿病のデータ（`diabetes_train_features` など）で、Ridge の代わりに、**Lasso**（第7回「過学習と正則化」。`Lasso(max_iter=10000)`）の alpha を、`[0.01, 0.03, 0.1, 0.3, 1, 3, 10]` から、`ridge_cv` と `scoring="neg_root_mean_squared_error"` で選んでください。選ばれた alpha と、そのときの交差検証の RMSE、確かめ用の RMSE（1回だけ）を表示します。最後に、本文の罰なし（確かめ用 `56.39`）、Ridge（`56.45`）と比べて、「Lasso のほうが良い」と言えるかどうかを、1行で書いてみましょう。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。標準化と Lasso をつないだ Pipeline で、alpha を GridSearchCV と RMSE で選び、確かめ用の RMSE を1回だけ出したいです。答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- 1回の分け方の点数は、分け方で揺れる（乳がんのデータで、同じモデルが `0.958`〜`0.993`）。交差検証は、データを K 組に分け、1組ずつ確かめ用にして K 回評価し、平均と標準偏差で見る
- 前処理は、`Pipeline` の中に入れて、`cross_val_score` や `GridSearchCV` に渡す（練習用だけで学習するので、漏れない）。分類では `StratifiedKFold`、回帰では `KFold`。並び順に偏りがあるデータは、並べ替える（`shuffle=True`）
- `GridSearchCV` は、設定の候補を、練習用の中の交差検証で選ぶ。差が標準偏差より小さければ、「どれでも同じ」と読む。選んだあとに、確かめ用で1回だけ確かめる。選んだ設定の交差検証の点数は、楽観的になる（入れ子の交差検証は、選ぶ作業まで含めて評価する方法）。確率のしきい値も、同じように確かめ用以外で決める
- 時間の順に並んだデータは、ランダムに分けない（未来が練習用に混ざる）。時系列の分け方は、第19回「時系列の予測」で扱う予定

## 解答

### 問1の解答

```python
ten_folds = KFold(n_splits=10, shuffle=True, random_state=0)
ten_scores = cross_val_score(logistic_model, cancer_features, cancer_labels, cv=ten_folds)
print(round(ten_scores.mean(), 3), round(ten_scores.std(), 3))
```

出力は `0.979 0.02` です。5組のとき（`0.972`、`0.017`）より、平均は少し高くなりました。10組のほうが、練習用が多くなる（約 `512` 件で、5組は約 `455` 件）ので、点数が少し上がりやすくなります。標準偏差は、確かめ用が小さくなる（57件前後）ので、少し大きくなっています。

### 問2の解答

```python
scaled_knn = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=5))
scaled_knn_scores = cross_val_score(scaled_knn, wine_features, wine_labels, cv=wine_cv)
print("標準化なし", round(plain_knn_scores.mean(), 3), " 標準化あり", round(scaled_knn_scores.mean(), 3))
```

出力は、標準化なしが `0.663`、標準化ありが `0.961` です。ワインの成分は、数の大きさが大きく違う（たとえば、プロリンは約 `280` から約 `1700`、マグネシウムは `70` から `160` 前後、ほかの多くは `30` 以下）ので、標準化なしでは、大きな数の列に、距離が引きずられます（第8回「近いものの多数決（k 近傍法）」で見たことと同じです）。1つの分け方でなく、5組の平均で見ても、この差は、はっきり出ます。

### 問3の解答

```python
wine_pipeline = Pipeline([("scale", StandardScaler()), ("knn", KNeighborsClassifier())])
wine_search = GridSearchCV(wine_pipeline, {"knn__n_neighbors": list(range(1, 16, 2))}, cv=wine_cv)
wine_search.fit(wine_train_features, wine_train_labels)

print(wine_search.best_params_, round(wine_search.best_score_, 3))
print(round(wine_search.score(wine_test_features, wine_test_labels), 3))
```

選ばれた k は `11`、交差検証の平均は `0.959`、確かめ用（54件）の正解率は `0.963` です。候補の平均は `0.92`〜`0.96` に収まっていて、`k = 5`（`0.951`）や `k = 11`（`0.959`）の差は小さいので、「`11` が特別に良い」とまでは言えません。確かめ用が交差検証より少し高くなりましたが、54件では、1件で `0.019` 動くので、偶然の範囲です。

### 問4の解答

```python
lasso_pipeline = Pipeline([("scale", StandardScaler()), ("lasso", Lasso(max_iter=10000))])
lasso_search = GridSearchCV(
    lasso_pipeline, {"lasso__alpha": [0.01, 0.03, 0.1, 0.3, 1, 3, 10]}, cv=ridge_cv,
    scoring="neg_root_mean_squared_error",
)
lasso_search.fit(diabetes_train_features, diabetes_train_target)

print(lasso_search.best_params_, round(-lasso_search.best_score_, 2))
print(round(rmse(diabetes_test_target, lasso_search.predict(diabetes_test_features)), 2))
```

選ばれた alpha は `1`、交差検証の RMSE は `53.9`、確かめ用の RMSE は `56.56` です。確かめ用では、罰なし（`56.39`）、Ridge（`56.45`）より、わずかに悪くなりました。差は `0.2` 以下で、標準偏差（`3.9` 前後）より、ずっと小さいので、「Lasso のほうが良い」とは言えません。交差検証では、alpha を選ぶぶんだけ、少し良く見えていますが、確かめ用では、その良さが再現しなかった、と読みます。

次の回：第18回「モデルの中を見る」
