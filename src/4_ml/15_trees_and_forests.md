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

# 教材4「機械学習」第15回　決定木とランダムフォレスト

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/15_trees_and_forests.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 決定木（質問を重ねて分けていく方法）の考え方を、`plot_tree` で描いた木の図と、分かれ目の数字（不純度）で説明できる
- 木を深くすると過学習になる様子を、練習用と検証用の点数で確かめ、木の深さを選べる。たくさんの木の多数決（ランダムフォレスト）が、なぜ1本の木より安定しやすいかを説明できる
- 特徴量の重要度（`feature_importances_` と `permutation_importance`）を読める。ただし「結果への影響」や「原因」とは別物であること、似た特徴量や無意味な特徴量で読み違えることを、数で確かめて説明できる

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

## 決定木：質問を重ねて分ける

**決定木**は、「花びらの長さは 4.75 cm 以下か？」のような**はい／いいえの質問**を重ねて、データを分けていく方法です。質問の答えをたどっていくと、最後に「この種類」という答えにたどり着きます。人が「この質問の次はこれを聞く」と決めた手順表に似ていますが、決定木では、質問の中身を**データから自動で選びます**。

まず、準備をします（`matplotlib-fontja` は、グラフの中で日本語を使うためで、数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

from sklearn.datasets import load_iris, make_moons, load_breast_cancer
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier, DecisionTreeRegressor, plot_tree
from sklearn.ensemble import RandomForestClassifier, RandomForestRegressor
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.impute import SimpleImputer
from sklearn.inspection import DecisionBoundaryDisplay, permutation_importance
from sklearn.metrics import mean_squared_error
```

第5回「分類」と同じアヤメのデータで、`versicolor` と `virginica` の2種類を、花びらの長さと幅で分けてみます（`virginica` を 1、`versicolor` を 0 とします）。

```python
iris_table = load_iris(as_frame=True).frame
two_kinds = iris_table[iris_table["target"].isin([1, 2])]
pair_features = two_kinds[["petal length (cm)", "petal width (cm)"]].to_numpy()
pair_labels = (two_kinds["target"].to_numpy() == 2).astype(int)

pair_features_train, pair_features_test, pair_labels_train, pair_labels_test = train_test_split(
    pair_features, pair_labels, test_size=0.25, random_state=0
)

# max_depth=2 は、質問を最大2回まで重ねる、という意味
small_tree = DecisionTreeClassifier(max_depth=2, random_state=0)
small_tree.fit(pair_features_train, pair_labels_train)

print("練習用の正解率：", round(small_tree.score(pair_features_train, pair_labels_train), 3))
print("確かめ用の正解率：", round(small_tree.score(pair_features_test, pair_labels_test), 3))
```

練習用は `0.973`、確かめ用は `0.84`（25本中21本）です。第5回「分類」のロジスティック回帰（確かめ用 `0.96`）より、確かめ用の点数は低くなりました（分け方で変わります）。決定木が、いつも他の方法より良いわけではありません。

木の形を、`plot_tree` で描きます。

```python
fig, ax = plt.subplots(figsize=(9, 5))
plot_tree(
    small_tree, ax=ax, filled=True, impurity=True,
    feature_names=["長さ", "幅"], class_names=["versicolor", "virginica"],
)
plt.show()
```

四角（**ノード**）の1つ1つが、1つの質問、または最後の答えです。上の四角から順にたどります。

- 1行目：質問（`長さ <= 4.75`）。当てはまれば左へ、当てはまらなければ右へ進む
- `gini`：そのノードの**不純度**（次の節で説明する）。0 に近いほど、1種類にそろっている
- `samples`：そのノードに入った練習用のデータの数
- `value`：種類ごとの数（`[versicolor の数, virginica の数]`）
- `class`：そのノードで予想する種類（`value` の多いほう）。色も、種類を表す

質問を選ぶ基準は、**質問したあとで、データが1種類にそろいやすくなるか**です。そろい具合を数にしたものが、不純度です。

### 不純度：種類のまざり具合

2種類のとき、ある種類の割合を `p` とすると、**ジニ不純度**は `1 - p² - (1-p)²` です（`gini` と書いてあるのが、これです）。1種類だけなら 0、半々なら 0.5 で最大になります。一番上のノードを、手で計算してみます。

```python
def gini(labels):
    # ラベルの配列から、ジニ不純度を計算する（np.bincount は 0, 1 の個数を数える）
    proportions = np.bincount(labels, minlength=2) / len(labels)
    return 1 - (proportions ** 2).sum()

print("一番上のノード：", round(gini(pair_labels_train), 4), "（練習用", len(pair_labels_train), "個）")

# 質問「長さ <= 4.75」で、左右に分ける
goes_left = pair_features_train[:, 0] <= 4.75
left_labels = pair_labels_train[goes_left]
right_labels = pair_labels_train[~goes_left]
print("左（当てはまる）：", round(gini(left_labels), 4), "個数", len(left_labels))
print("右（当てはまらない）：", round(gini(right_labels), 4), "個数", len(right_labels))

# 分けたあとの不純度は、個数で重みを付けた平均
after = (len(left_labels) * gini(left_labels) + len(right_labels) * gini(right_labels)) / len(pair_labels_train)
print("分けたあとの不純度（重み付き平均）：", round(after, 4))
```

一番上のノードの不純度は `0.4999`（半々に近い）、質問で分けたあとの左は `0.054`（36個）、右は `0.0973`（39個）、個数で重みを付けた平均は `0.0765` です。質問によって、不純度が `0.4999` から `0.0765` に下がりました。これが、木の図の `gini = 0.5`、`0.054`、`0.097` と同じ数です（図は丸めて表示しています）。

決定木は、**質問の候補（どの特徴量の、どの値で分けるか）を全部試して、分けたあとの不純度の重み付き平均が一番小さくなるもの**を選びます。そのノードの中でまた同じことを繰り返し、深さの上限（`max_depth`）などの止める条件に達したら、止めます。これが、決定木の学習のすべてです。

### やってみよう

上のコードの質問の値を `4.75` から `5.0` に変えて、分けたあとの不純度がどう変わるか見てみましょう。4.75 のほうが小さければ、決定木の選んだ分け方が、確かに良いことが分かります。見終わったら、`4.75` に戻しておきます。

## 木の深さと、決定境界

質問を重ねるほど、細かく分けられます。深さを変えて、決定境界（第5回「分類」で見た、予想が切り替わる場所）がどうなるか、見てみます。ここからは、三日月が2つ重なったような形で、わざとばらつきを入れた疑似データを使います（第8回「近いものの多数決（k 近傍法）」で使ったデータと同じ種類のものです。乱数は固定します）。

```python
moon_features, moon_labels = make_moons(n_samples=400, noise=0.35, random_state=0)

# 練習用（200個）、検証用（100個）、確かめ用（100個）に分ける（第13回「通してやってみる」と同じ考え方）
moon_rest_features, moon_test_features, moon_rest_labels, moon_test_labels = train_test_split(
    moon_features, moon_labels, test_size=0.25, random_state=0, stratify=moon_labels
)
moon_train_features, moon_valid_features, moon_train_labels, moon_valid_labels = train_test_split(
    moon_rest_features, moon_rest_labels, test_size=1 / 3, random_state=0, stratify=moon_rest_labels
)
print(len(moon_train_features), len(moon_valid_features), len(moon_test_features))
```

練習用は `200` 個、検証用は `100` 個、確かめ用は `100` 個です。三日月形のデータの**確かめ用は、使いません**（木の深さなどを選ぶのは、検証用で行います。選んだあとに確かめ用で1回だけ確かめるところは、この回の最後の「実例」で、乳がんのデータを使って見ます）。深さを 1、2、4、制限なしにした4本の木を、図にします。

```python
fig, axes = plt.subplots(1, 4, figsize=(16, 4))
for ax, depth in zip(axes, [1, 2, 4, None]):     # None は、深さの制限なし
    tree = DecisionTreeClassifier(max_depth=depth, random_state=0)
    tree.fit(moon_train_features, moon_train_labels)
    DecisionBoundaryDisplay.from_estimator(tree, moon_train_features, response_method="predict", alpha=0.3, ax=ax)
    ax.scatter(moon_train_features[:, 0], moon_train_features[:, 1], c=moon_train_labels, edgecolor="black", s=15)
    title = "深さの制限なし" if depth is None else f"max_depth={depth}"
    ax.set_title(f"{title}（実際の深さ {tree.get_depth()}）")
plt.show()
```

決定木の境界は、**軸に平行な直線だけ**でできた、長方形の組み合わせになります。質問が「1つの特徴量が、ある値以下か」の形だからです。第5回「分類」のロジスティック回帰（斜めの直線）や、第8回「近いものの多数決（k 近傍法）」（なめらかな曲線）の境界とは、見た目が違います。深さを1にすると、直線が1本だけです。深さの制限をなくすと、練習用の点を1つ1つ囲むような、細かい長方形が増えます。

### やってみよう

`[1, 2, 4, None]` を `[3, 5, 8, None]` に変えて、境界の細かさがどう変わるか見てみましょう。見終わったら、元に戻しておきます。

## 深くしすぎると過学習になる

第7回「過学習と正則化」で見たとおり、練習用に合わせすぎると、初めて見るデータで点数が下がります。木の深さを変えて、練習用と検証用の正解率を並べます。

```python
depths = [1, 2, 3, 4, 5, 6, 8, 10]
train_scores = []
valid_scores = []
print("深さ  葉の数  練習用  検証用")
for depth in depths:
    tree = DecisionTreeClassifier(max_depth=depth, random_state=0)
    tree.fit(moon_train_features, moon_train_labels)
    train_scores.append(tree.score(moon_train_features, moon_train_labels))
    valid_scores.append(tree.score(moon_valid_features, moon_valid_labels))
    print(f"{depth:<5} {tree.get_n_leaves():<7} {train_scores[-1]:.3f}   {valid_scores[-1]:.3f}")

fig, ax = plt.subplots(figsize=(6, 4))
ax.plot(depths, train_scores, marker="o", label="練習用")
ax.plot(depths, valid_scores, marker="s", label="検証用")
ax.set_xlabel("木の深さ（max_depth）")
ax.set_ylabel("正解率")
ax.legend()
plt.show()
```

深さ 1 から 10 まで、葉の数は `2` から `32` に増え、練習用の正解率は `0.785` から `1.000` に上がります。検証用は、深さ 2 と 3 で `0.910` が最高で、深さ 10 では `0.740` まで下がります。図でも、練習用の線は上がり続け、検証用の線は山の形になります。

「葉」は、木の一番下の、最後の答えを出すノードです。練習用の正解率は、深くするほど上がり、深さ 10 で `1.000`（全部正解）になります。一方、検証用は、深さ 2〜3 で一番高く、それより深くすると下がります。**深くするほど、練習用のばらつきまで覚えてしまう**ためです。

検証用が 100 個しかないので、1個で `0.01` 動きます。深さ 2、3（`0.910`）と深さ 4（`0.900`）の差は、偶然の範囲に入ります。深さを決めるときは、**検証用**を使い、確かめ用は使いません（確かめ用で深さを選ぶと、確かめ用に合わせて選んだことになり、本当の力より良く見えます。第13回「通してやってみる」）。分け方を変えながら、もっと確かに選ぶ方法は、第17回「交差検証とパラメータの調整」で扱います。

深さのほかにも、木を止める設定があります。

- `min_samples_leaf`：葉に最低でも何個のデータを残すか。大きくすると、小さな葉ができず、過学習が減る
- `min_samples_split`：何個以上あるノードだけ、さらに分けるか

### やってみよう

`depths` を `[1, 2, 3, 4, 5, 6, 8, 10]` から `[2, 3, 4, 12, 20]` に変えて、深さ 12 や 20 で、葉の数が増えなくなることを確かめてみましょう（これ以上分けられない、ということです）。確かめたら、元に戻しておきます。

## 1本の木は不安定：ランダムフォレスト

1本の木は、データが少し変わるだけで、質問の選び方が変わってしまうことがあります。そこで、**たくさんの木を作って、多数決を取る**方法が使われます。これを**アンサンブル**（合奏、という意味）と呼びます。**ランダムフォレスト**は、そのうち、次の2つの「ばらつき」を木ごとに入れて、**木同士が似すぎないようにした**ものです。

1. 練習用のデータを、**重複を許して選び直す**（**ブートストラップ**）。元の個数と同じ数を選ぶので、同じデータが2回入ったり、1回も入らなかったりする
2. 質問を選ぶとき、**特徴量の一部（ランダムに選んだもの）だけ**を候補にする

作った木ごとに、予想を出します。分類なら多数決、回帰なら平均を、最終的な予想にします。仕組みを、手で再現してみます（ただし、ブートストラップと多数決の部分だけです）。

```python
rng = np.random.default_rng(0)
n_trees = 25
votes = []   # 木ごとの、検証用への予想を入れる
for tree_number in range(n_trees):
    # 練習用から、重複を許して、同じ個数を選び直す
    chosen = rng.integers(0, len(moon_train_features), len(moon_train_features))
    # max_features=1 は、質問の候補を、1つの特徴量だけに絞る（ランダムに選ばれる）
    tree = DecisionTreeClassifier(max_features=1, random_state=tree_number)
    tree.fit(moon_train_features[chosen], moon_train_labels[chosen])
    votes.append(tree.predict(moon_valid_features))

votes = np.array(votes)                          # 形は (木の数, 検証用の個数)
majority = (votes.mean(axis=0) >= 0.5).astype(int)   # 1 と答えた木が半分以上なら 1

single_scores = [(one_vote == moon_valid_labels).mean() for one_vote in votes]
print("1本ずつの検証用の正解率：平均", round(np.mean(single_scores), 3),
      "最小", round(min(single_scores), 3), "最大", round(max(single_scores), 3))
print("25本の多数決の検証用の正解率：", round((majority == moon_valid_labels).mean(), 3))
```

1本ずつの正解率は、平均 `0.77`（最小 `0.65`、最大 `0.83`）、25本の多数決は `0.80` です。

1本ずつは、深さの制限が無い木なので、点数が低くて、バラバラです。多数決にすると、平均（`0.77`）より上がります（一番良かった1本の `0.83` には届きませんが、どの木が良いかは、前もっては分かりません）。1本ずつのまちがいが、木ごとに違うので、**多数決で打ち消し合う**からです。

scikit-learn には、これを1行でやってくれる `RandomForestClassifier` があります。木の本数は `n_estimators` で決めます。

```python
for n_estimators in [1, 5, 25, 100, 300]:
    forest = RandomForestClassifier(n_estimators=n_estimators, random_state=0)
    forest.fit(moon_train_features, moon_train_labels)
    print(f"木{n_estimators:>4}本  練習用 {forest.score(moon_train_features, moon_train_labels):.3f}  "
          f"検証用 {forest.score(moon_valid_features, moon_valid_labels):.3f}")
```

検証用は、1本で `0.780`、5本で `0.850`、25本以上では `0.820` で、そのあとは変わりません。練習用は `0.925` から `1.000` に上がります。

本数を1本から増やすと、検証用の点数は上がり、25本以上では変わらなくなります（5本の `0.850` が少し高いのは、検証用が100個なので、偶然の範囲です）。**本数を増やしすぎても、過学習がひどくなるわけではありません**（時間とメモリがかかるだけです）。ただし、1本ずつの木は、深さの制限が無いので、練習用の正解率は `1.000` 近くになります。

次の図は、深さの制限が無い1本の木と、100本の森の境界を、並べたものです。

```python
fig, axes = plt.subplots(1, 2, figsize=(9, 4))
models = [
    ("1本の木（深さの制限なし）", DecisionTreeClassifier(random_state=0)),
    ("ランダムフォレスト（100本）", RandomForestClassifier(n_estimators=100, random_state=0)),
]
for ax, (name, model) in zip(axes, models):
    model.fit(moon_train_features, moon_train_labels)
    DecisionBoundaryDisplay.from_estimator(model, moon_train_features, response_method="predict", alpha=0.3, ax=ax)
    ax.scatter(moon_train_features[:, 0], moon_train_features[:, 1], c=moon_train_labels, edgecolor="black", s=15)
    ax.set_title(f"{name}\n検証用 {model.score(moon_valid_features, moon_valid_labels):.2f}")
plt.show()
```

森の境界は、1本の木より、少しなめらかです。多数決の結果なので、細かい長方形が重なって、角が目立たなくなります。ただし、点数を見ると、この題材では、`max_depth=3` の浅い1本の木（検証用 `0.91`）のほうが、森（`0.82`）より高くなっています。

森の中の木にも、浅くする設定（`max_depth`、`min_samples_leaf`）が使えます。

```python
for leaf_size in [1, 5, 10, 20]:
    forest = RandomForestClassifier(n_estimators=100, min_samples_leaf=leaf_size, random_state=0)
    forest.fit(moon_train_features, moon_train_labels)
    print(f"min_samples_leaf={leaf_size:<3}  練習用 {forest.score(moon_train_features, moon_train_labels):.3f}  "
          f"検証用 {forest.score(moon_valid_features, moon_valid_labels):.3f}")
```

練習用は `1.000` から `0.865` まで下がり、検証用は `0.820` から `0.890` まで上がります（`min_samples_leaf` が 10 と 20 では、どちらも `0.890`）。

葉を小さくしすぎない設定にすると、練習用は下がり、検証用が上がります。ただし、森の `0.890` は、浅い1本の木の `0.910` を上回っていません。特徴量が2つしかなく、ばらつきの大きいデータなので、**森が必ず勝つわけではありません**。森が力を出しやすいのは、特徴量が多く、木が1本では不安定になる場面です。

### 袋の外のデータで確かめる：OOB

ブートストラップでは、1本の木に1回も選ばれなかったデータが、約3分の1ずつ残ります。このデータを、その木にとっての「初めて見るデータ」として使うと、検証用を別に取らなくても、点数を見積もれます。`oob_score=True` を付けます（OOB は、袋の外、という意味の英語の略です）。

```python
forest = RandomForestClassifier(n_estimators=100, oob_score=True, random_state=0)
forest.fit(moon_train_features, moon_train_labels)
print("OOB の正解率：", round(forest.oob_score_, 3))
print("検証用の正解率：", round(forest.score(moon_valid_features, moon_valid_labels), 3))
```

OOB の正解率は `0.85`、検証用は `0.82` です。

OOB の正解率は、練習用の中の、木が見ていないデータだけで出した数です。この値は、検証用の値と近くなることが多い（ここでは `0.85` と `0.82`）ので、検証用を別に取れないほどデータが少ないときに役立ちます。ただし、OOB で設定（深さなど）を選び続けると、選んだ分だけ見かけの点数が良くなるので、最後は確かめ用で1回だけ確かめます。

## 回帰にも使える

決定木とランダムフォレストは、数を予想する回帰にも使えます。分類のときの不純度のかわりに、分けたあとの**予想値と実際の値のずれ（2乗の平均）**が小さくなる質問を選びます。葉では、そこに入った練習用のデータの**平均**を予想にします。第7回「過学習と正則化」と同じような、波の形にばらつきを足した疑似データで見ます。

```python
rng_wave = np.random.default_rng(0)
wave_x = rng_wave.uniform(0, 6, 120)
wave_y = np.sin(wave_x) + rng_wave.normal(0, 0.3, 120)     # 本当の形は sin、ばらつきの大きさは 0.3

wave_x_train, wave_x_test, wave_y_train, wave_y_test = train_test_split(
    wave_x.reshape(-1, 1), wave_y, test_size=0.25, random_state=0
)

wave_models = [
    ("深さ3の木", DecisionTreeRegressor(max_depth=3, random_state=0)),
    ("深さの制限なしの木", DecisionTreeRegressor(random_state=0)),
    ("ランダムフォレスト", RandomForestRegressor(n_estimators=100, random_state=0)),
]
grid = np.linspace(-1, 7, 300).reshape(-1, 1)     # 学習したデータの範囲（0〜6）より、少し外まで描く

fig, axes = plt.subplots(1, 3, figsize=(14, 4), sharey=True)
for ax, (name, model) in zip(axes, wave_models):
    model.fit(wave_x_train, wave_y_train)
    rmse_train = np.sqrt(mean_squared_error(wave_y_train, model.predict(wave_x_train)))
    rmse_test = np.sqrt(mean_squared_error(wave_y_test, model.predict(wave_x_test)))
    ax.scatter(wave_x_train[:, 0], wave_y_train, s=12, color="gray")
    ax.plot(grid[:, 0], model.predict(grid), color="red")
    ax.set_title(f"{name}\n練習用 {rmse_train:.2f}  確かめ用 {rmse_test:.2f}")
    print(name, "練習用", round(rmse_train, 3), "確かめ用", round(rmse_test, 3))
plt.show()
```

深さ3の木は、練習用 `0.322`、確かめ用 `0.386`、制限なしの木は、練習用 `0.0`、確かめ用 `0.432`、ランダムフォレストは、練習用 `0.145`、確かめ用 `0.34` です。

数は、予想のずれの大きさ（RMSE。第4回「回帰」の評価指標）です。小さいほど良い予想です。本当のばらつきは `0.3` なので、これより小さい練習用の値は、ばらつきまで覚えている印です。

回帰の木の予想は、**階段のような折れ線**になります。深さ3の木は粗い階段、制限なしの木は、点ごとに段がついた、ぎざぎざの線です。森は、たくさんの階段を平均するので、制限なしの木より、なめらかになります。

### 決定木と森の、ほかの特徴

- 特徴量の大きさをそろえる必要が**ありません**。質問は「ある値以下か」で、大きさの順番しか使わないからです。第7回「過学習と正則化」や第8回「近いものの多数決（k 近傍法）」で必要だった標準化は、木では不要です（次のコードで確かめます）
- 文字の列は、第14回「データの前処理」の `OneHotEncoder` で数にしてから使う
- 学習したデータの範囲の外には、予想を広げられません。範囲の外では、一番端の葉の値のままです（上の図は、0〜6 のデータで学習し、−1 から 7 まで描いています。0 より左と 6 より右で、線が水平になっているのが、その印です）

```python
# 標準化の有無で、予想が変わるか確かめる
tree_raw = DecisionTreeClassifier(max_depth=3, random_state=0).fit(moon_train_features, moon_train_labels)
tree_scaled = make_pipeline(StandardScaler(), DecisionTreeClassifier(max_depth=3, random_state=0))
tree_scaled.fit(moon_train_features, moon_train_labels)

print("検証用の予想が、全部同じか：", (tree_raw.predict(moon_valid_features) == tree_scaled.predict(moon_valid_features)).all())
```

出力は `True` で、木は、標準化してもしなくても、検証用への予想が全部同じです。

## 特徴量の重要度：読み方と、言い過ぎないこと

木や森は、どの特徴量がよく使われたかを数にできます。乳がんのデータ（`load_breast_cancer`、第5回「分類」と第8回「近いものの多数決（k 近傍法）」で使ったデータ。569件、特徴量は細胞の大きさや形に関する30個の測定値、ラベルは悪性が 0、良性が 1）で見ます。ここでも、練習用、検証用、確かめ用の3つに分けます。

```python
cancer_bunch = load_breast_cancer(as_frame=True)
cancer_features = cancer_bunch.data
cancer_labels = cancer_bunch.target

cancer_rest_features, cancer_test_features, cancer_rest_labels, cancer_test_labels = train_test_split(
    cancer_features, cancer_labels, test_size=0.2, random_state=0, stratify=cancer_labels
)
cancer_train_features, cancer_valid_features, cancer_train_labels, cancer_valid_labels = train_test_split(
    cancer_rest_features, cancer_rest_labels, test_size=0.25, random_state=0, stratify=cancer_rest_labels
)
print(len(cancer_train_features), len(cancer_valid_features), len(cancer_test_features))

cancer_forest = RandomForestClassifier(n_estimators=300, random_state=0)
cancer_forest.fit(cancer_train_features, cancer_train_labels)
print("練習用", round(cancer_forest.score(cancer_train_features, cancer_train_labels), 3),
      "検証用", round(cancer_forest.score(cancer_valid_features, cancer_valid_labels), 3))
```

練習用は `341` 件、検証用は `114` 件、確かめ用は `114` 件です。練習用の正解率は `1.0`、検証用は `0.956` です。練習用が `1.0` なのは、森の中の木が、深さの制限なしで、練習用を覚えているためです。

### 方法1：森が質問に使った度合い（`feature_importances_`）

`feature_importances_` は、その特徴量で分けたときに、不純度がどれだけ下がったか（ノードに入ったデータの数で重みを付ける）を、木ごとに合計して全体を 1 にそろえ、森の全部の木で平均したものです。

```python
impurity_importance = pd.Series(cancer_forest.feature_importances_, index=cancer_features.columns)
print(impurity_importance.sort_values(ascending=False).head(8).round(3))
```

上位は、`mean concave points`（くぼみの数）、`worst radius`、`worst concave points`、`worst area`、`worst perimeter` などで、値は `0.1` 前後です。上位の列が、半径、周、面積と、大きさを表す似た列に分かれていることに注意します（下の「読み違えやすい点」で見ます）。

### 方法2：その列をシャッフルすると、点数がどれだけ下がるか（`permutation_importance`）

もう1つの方法は、**検証用の、ある1列だけの並びをでたらめに入れ替えて**（その列と正解の関係を壊して）、点数がどれだけ下がるかを見ます。大きく下がる列ほど、モデルがその列に頼っている、ということです。練習用ではなく、検証用で計算します（練習用の値は、過学習した分が混じるためです）。

```python
permutation_result = permutation_importance(
    cancer_forest, cancer_valid_features, cancer_valid_labels,
    n_repeats=20, random_state=0,      # 20回シャッフルして、平均を取る
)
permutation_series = pd.Series(permutation_result.importances_mean, index=cancer_features.columns)
print(permutation_series.sort_values(ascending=False).head(8).round(3))

fig, axes = plt.subplots(1, 2, figsize=(12, 4))
top_impurity = impurity_importance.sort_values(ascending=False).head(8)[::-1]   # 上の表と同じ8つ（[::-1] で、図の上から大きい順にする）
axes[0].barh(top_impurity.index, top_impurity.values)
axes[0].set_title("森が質問に使った度合い")
top_permutation = permutation_series.sort_values(ascending=False).head(8)[::-1]
axes[1].barh(top_permutation.index, top_permutation.values)
axes[1].set_title("シャッフルで下がった正解率")
axes[1].locator_params(axis="x", nbins=4)   # 目盛りの数字が重ならないように、目盛りを減らす
plt.tight_layout()
plt.show()
```

方法2の値は、最大でも `0.004`（検証用114件のうち、0.5件分の動き）と、とても小さくなりました。シャッフルしても、ほとんど点数が下がらない、ということです。理由の1つは、似た特徴量（次で見ます）が、たくさんあって、1列を壊しても別の列が補うためです。もう1つは、検証用が小さく、値が偶然に動くためです。方法1は、上位に `mean concave points` が入り、方法2は `mean texture` が2位に入るなど、**上位の顔ぶれが違います**（方法2の下の3つは、どれも `0.000` です）。

値の大きさも違います。値は、方法1は全体が 1 になる割合、方法2は検証用の正解率の下がり方で、**単位が違う**ので、値そのものは比べられません。

### 読み違えやすい点を、数で確かめる

**1. 似た特徴量があると、重要度が分散する**。このデータでは、`mean radius`（平均の半径）、`mean perimeter`（周の長さ）、`mean area`（面積）は、どれも細胞核の大きさを表すので、強く関係しています。

```python
print(cancer_features[["mean radius", "mean perimeter", "mean area"]].corr().round(3))
```

相関は `0.987` から `0.998` で、とても強いです（相関は、第3回「データを眺める」で見ました）。1つの列をシャッフルしても、似た別の列が代わりをするので、方法2の値は小さくなります。方法1でも、3つの列に重要度が分かれやすくなります。**重要度が小さい列は、役に立たない列とは限りません**。

**2. 意味のない列にも、重要度が付く**。乱数だけで作った、正解と無関係な列を足して、確かめます。

```python
rng_noise = np.random.default_rng(0)
noisy_train_features = cancer_train_features.copy()
noisy_train_features["noise"] = rng_noise.normal(size=len(noisy_train_features))   # 無関係な列
noisy_valid_features = cancer_valid_features.copy()
noisy_valid_features["noise"] = rng_noise.normal(size=len(noisy_valid_features))

noisy_forest = RandomForestClassifier(n_estimators=300, random_state=0)
noisy_forest.fit(noisy_train_features, cancer_train_labels)

noisy_importance = pd.Series(noisy_forest.feature_importances_, index=noisy_train_features.columns)
print("noise の重要度（方法1）：", round(noisy_importance["noise"], 4),
      "（31列中", int(noisy_importance.rank(ascending=False)["noise"]), "位）")

noisy_permutation = permutation_importance(
    noisy_forest, noisy_valid_features, cancer_valid_labels, n_repeats=20, random_state=0
)
noisy_permutation_series = pd.Series(noisy_permutation.importances_mean, index=noisy_train_features.columns)
print("noise の重要度（方法2）：", round(noisy_permutation_series["noise"], 4))
```

`noise` の方法1の重要度は `0.0032`（31列中26位）、方法2の値は `0.0` です。

意味のない列でも、方法1では `0` になりません（上位の列より小さいだけで、森が、その列で質問を作っています）。練習用の中で、たまたま正解と関係があるように見える質問ができてしまうためです（第14回「データの前処理」で見た、偶然の関係と同じ種類の話です）。方法2は、検証用でシャッフルするので、無関係な列では `0.0`、つまり点数が下がりませんでした（ただし、この回の方法2は、本当に役立つ列の値も小さかったので、小さい値を、すぐに「無意味」と決めるのも言い過ぎです）。

**3. 重要度は「原因」ではない**。重要度が大きいことは、「その列が、結果を**予想するのに役立っている**」ことを表すだけです。その列を変えると結果が変わる、という意味ではありません。疑似データで確かめます。気温が、アイスの売り上げと、熱中症で運ばれた人の数の**両方**を動かす世界を作ります。アイスは、熱中症に何も影響しません。

```python
rng_ice = np.random.default_rng(0)
n_days = 300
temperature = rng_ice.normal(28, 4, n_days)                                   # 気温
ice_sales = 50 + 10 * (temperature - 28) + rng_ice.normal(0, 15, n_days)       # アイスの売り上げ（気温で増える）
patients = 5 + 1.5 * (temperature - 28) + rng_ice.normal(0, 2.5, n_days)       # 熱中症の人数（気温だけで決まる）

days = pd.DataFrame({"temperature": temperature, "ice_sales": ice_sales})
ice_train, ice_test, patients_train, patients_test = train_test_split(days, patients, test_size=0.3, random_state=0)

ice_forest = RandomForestRegressor(n_estimators=200, random_state=0).fit(ice_train, patients_train)
print("重要度（方法1）：", {name: round(float(value), 3) for name, value in zip(days.columns, ice_forest.feature_importances_)})

# アイスだけで予想したモデルの点数（R2。1 に近いほど良い。第4回「回帰」）
ice_only_forest = RandomForestRegressor(n_estimators=200, random_state=0).fit(ice_train[["ice_sales"]], patients_train)
print("アイスだけで予想した検証用の R2：", round(ice_only_forest.score(ice_test[["ice_sales"]], patients_test), 3))

# アイスと人数の相関：全部の日と、気温がほぼ同じ日（27〜29度）だけ
print("相関（全部の日）：", round(np.corrcoef(ice_sales, patients)[0, 1], 3))
same_temperature = (temperature > 27) & (temperature < 29)
print("相関（気温が27〜29度の", int(same_temperature.sum()), "日だけ）：", round(np.corrcoef(ice_sales[same_temperature], patients[same_temperature])[0, 1], 3))
```

`temperature` の重要度は `0.899`、`ice_sales` は `0.101` です。アイスだけで予想した R2 は `0.771`、アイスと人数の相関は、全部の日で `0.89`、気温が 27〜29 度の `54` 日だけでは `0.073` です。

アイスの売り上げと人数の相関は大きく（`0.89`）、アイスだけでも、人数をかなり予想できます（R2 は `0.77`）。モデルは、アイスにも、少し重要度（`0.101`）を付けました。アイスの売り上げは、気温の**かわり**になる情報だからです。ところが、気温がほぼ同じ日だけを集めると、相関は `0.07` まで下がります。人数を動かしているのは気温で、アイスではない、という見え方です（このデータを作った式で、人数はアイスを使っていません）。**重要度が大きいことから、「アイスを止めれば人が減る」とは言えません**。原因を調べるには、別の考え方が必要です（教材6「因果推論」で扱います）。

### 重要度を読むときの決まり

- 方法1は、練習用だけで決まる。意味のない列にも値が付く。方法2は、検証用などの、練習で使わなかったデータで計算する
- 似た特徴量があるときは、重要度が分散したり、小さく見えたりする
- 重要度は、「予想に役立っているか」であって、「結果の原因か」「変えれば結果が変わるか」ではない
- 重要度を見て列を選び、同じ検証用や確かめ用でまた確かめると、データ漏れになる。列を選ぶ作業は、練習用だけで行う（第14回「データの前処理」の `SelectKBest` と同じ）

## 実例：乳がんの検査データで、モデルを比べて、確かめ用で1回だけ確かめる

ここまでの道具を、実際の流れで使います。第13回「通してやってみる」と同じ順で、**検証用で候補を比べ、選んだ1つだけを確かめ用で1回確かめます**。候補は、標準化付きのロジスティック回帰（第5回「分類」）、深さを選んだ決定木、ランダムフォレストです。学習の練習用のデータなので、ここで作るモデルは、実際の診断には使えません。

```python
# 決定木の深さを、検証用で選ぶ
best_depth = None
best_valid_score = 0
for depth in [1, 2, 3, 4, 5, 6, 8, None]:
    tree = DecisionTreeClassifier(max_depth=depth, random_state=0)
    tree.fit(cancer_train_features, cancer_train_labels)
    valid_score = tree.score(cancer_valid_features, cancer_valid_labels)
    if valid_score > best_valid_score:     # 同じ点数なら、浅いほう（先に出たほう）を残す
        best_depth, best_valid_score = depth, valid_score
print("選んだ深さ：", best_depth, "検証用", round(best_valid_score, 3))

candidates = {
    "ロジスティック回帰（標準化付き）": make_pipeline(StandardScaler(), LogisticRegression(max_iter=1000)),
    f"決定木（深さ {best_depth}）": DecisionTreeClassifier(max_depth=best_depth, random_state=0),
    "ランダムフォレスト（300本）": RandomForestClassifier(n_estimators=300, random_state=0),
}
print("モデル                         練習用  検証用")
for name, model in candidates.items():
    model.fit(cancer_train_features, cancer_train_labels)
    print(f"{name:<24} {model.score(cancer_train_features, cancer_train_labels):.3f}   "
          f"{model.score(cancer_valid_features, cancer_valid_labels):.3f}")
```

選んだ深さは `5`（検証用 `0.965`）です。表は、ロジスティック回帰が練習用 `0.982`・検証用 `0.991`、決定木（深さ5）が `0.997`・`0.965`、ランダムフォレストが `1.000`・`0.956` です。

検証用が114件なので、1件で約 `0.009` 動きます。差が小さいので、この1回の分け方だけで優劣を決めるのは危険です（分け方を変えて確かめる方法を、第17回「交差検証とパラメータの調整」で扱います）。ここでは、検証用の点数が一番高かったものを、1つだけ選びます。選んだモデルを、**確かめ用で1回だけ**確かめます。

```python
# 検証用で一番高かったモデルの名前
chosen_name = max(candidates, key=lambda name: candidates[name].score(cancer_valid_features, cancer_valid_labels))
chosen_model = candidates[chosen_name]

print("選んだモデル：", chosen_name)
print("確かめ用の正解率（1回だけ）：", round(chosen_model.score(cancer_test_features, cancer_test_labels), 3))

# 参考：何も学習しない答え（いつも良性）の、確かめ用の正解率
print("いつも良性と答えたときの正解率：", round((cancer_test_labels == 1).mean(), 3))
```

選んだのはロジスティック回帰で、確かめ用の正解率は `0.974`（114件中111件）、いつも良性と答えたときは `0.632` です。確かめ用は、検証用の `0.991` より少し低くなりました。検証用で一番高いものを選んだので、検証用の点数は、選んだ分だけ良く見えやすいからです（114件では1件で約 `0.009` 動くので、偶然の分も混じっています）。

この題材では、標準化したロジスティック回帰のほうが、ランダムフォレストよりよく当たりました。**決定木や森が、いつも線形のモデルより良いわけではありません**。データの形（特徴量の数、関係の複雑さ、ばらつき）で変わるので、候補を並べて、検証用で比べます。

最後に、欠けた値のあるデータで森を使う流れを見ます。最近の版の scikit-learn の決定木とランダムフォレストは、欠けた値があっても、そのまま学習できます。ただし、ロジスティック回帰のように、欠けた値があるとエラーで止まるモデルも多くあります。ここでは、どのモデルにも使える、**前処理で埋める方法**（第14回「データの前処理」）でやってみます。埋める値の `fit` は、`make_pipeline` でつなぐと、練習用だけで行われます。

```python
# 練習用と検証用の、約10%を欠けた値（NaN）にする（確かめ用は使わない）
rng_missing = np.random.default_rng(0)
missing_train = cancer_train_features.mask(rng_missing.random(cancer_train_features.shape) < 0.1)
missing_valid = cancer_valid_features.mask(rng_missing.random(cancer_valid_features.shape) < 0.1)

forest_with_imputer = make_pipeline(
    SimpleImputer(strategy="median"),        # 欠けた値を、練習用の中央値で埋める
    RandomForestClassifier(n_estimators=300, random_state=0),
)
forest_with_imputer.fit(missing_train, cancer_train_labels)
print("欠けた値のあるデータでの検証用の正解率：", round(forest_with_imputer.score(missing_valid, cancer_valid_labels), 3))
```

欠けた値のあるデータでの検証用の正解率は `0.965` で、欠けていないときの `0.956` と、ほとんど変わりません（114件で、1件は約 `0.009`）。

## 例題

### 問1（コードを少し変える）

次のコードは、アヤメの2種類の分類で、深さ 2 の木の、練習用と確かめ用の正解率を表示します。`max_depth` を 3 に変えて、葉の数（`get_n_leaves()`）も表示し、深さ 2 のときと比べてみましょう。

```python
question_tree = DecisionTreeClassifier(max_depth=2, random_state=0)
question_tree.fit(pair_features_train, pair_labels_train)
print(round(question_tree.score(pair_features_train, pair_labels_train), 3),
      round(question_tree.score(pair_features_test, pair_labels_test), 3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。DecisionTreeClassifier の max_depth を 3 に変えて、get_n_leaves() で葉の数も表示したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問2（コードを少し変える）

三日月形のデータ（`moon_train_features` など）で、深さの制限が無い木に、`min_samples_leaf=10` を付けて学習し、練習用と検証用の正解率を表示してください。深さの制限が無いだけの木（練習用 `1.0`、検証用 `0.74`）と比べて、検証用がどうなるか見ます。

```python
plain_tree = DecisionTreeClassifier(random_state=0).fit(moon_train_features, moon_train_labels)
print(round(plain_tree.score(moon_train_features, moon_train_labels), 3),
      round(plain_tree.score(moon_valid_features, moon_valid_labels), 3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。DecisionTreeClassifier に min_samples_leaf=10 を付けて、練習用と検証用の正解率を表示したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問3（自分で書く）

ワインのデータ（`load_wine`、3種類のワインを、成分の13個の数値で分ける）を、練習用、検証用に分けてあります。ランダムフォレスト（100本）を練習用で学習し、検証用の正解率を表示してください。さらに、検証用で `permutation_importance`（`n_repeats=20`、`random_state=0`）を計算し、重要度の大きい上位3つの列の名前を表示してください。

```python
from sklearn.datasets import load_wine

wine_bunch = load_wine(as_frame=True)
wine_train_features, wine_valid_features, wine_train_labels, wine_valid_labels = train_test_split(
    wine_bunch.data, wine_bunch.target, test_size=0.3, random_state=0, stratify=wine_bunch.target
)
print(wine_train_features.shape, wine_valid_features.shape)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。RandomForestClassifier を学習して、permutation_importance の importances_mean から、大きい順に上位3つの列の名前を表示したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問4（自分で書く）

次のコードは、問3のワインのデータに、欠けた値を作ります。`SimpleImputer`（中央値）と `RandomForestClassifier`（100本）を `make_pipeline` でつなぎ、練習用で学習して、検証用の正解率を表示してください。そのあと、「全データ（練習用と検証用）で `SimpleImputer` を `fit` してから分ける」のが、どうして良くないかを、1行で書いてみましょう（第14回「データの前処理」）。

```python
rng_wine = np.random.default_rng(0)
wine_missing_train = wine_train_features.mask(rng_wine.random(wine_train_features.shape) < 0.1)
wine_missing_valid = wine_valid_features.mask(rng_wine.random(wine_valid_features.shape) < 0.1)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。SimpleImputer と RandomForestClassifier を make_pipeline でつなぎ、欠けた値のあるデータで学習して、検証用の正解率を表示したいです。答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- 決定木は、はい／いいえの質問を重ねて分ける。質問は、分けたあとの不純度（種類のまざり具合）が下がるものを、データから選ぶ。境界は、軸に平行な直線の組み合わせになる。深くすると、練習用のばらつきまで覚えて過学習になるので、深さなどは検証用で選ぶ。標準化は不要
- ランダムフォレストは、ブートストラップと、質問の候補のランダムな絞り込みで、似すぎない木をたくさん作り、多数決（回帰は平均）を取る。1本の木より安定しやすいが、いつも一番良いわけではない（この回の乳がんのデータでは、標準化したロジスティック回帰のほうが、検証用で高かった）
- 重要度には、森が質問に使った度合い（練習用だけで決まる。意味のない列にも値が付く）と、シャッフルで点数がどれだけ下がるか（検証用で計算できる）がある。似た特徴量があると分散する。重要度は「予想に役立つか」で、原因や、変えたときの影響ではない
- 候補は検証用で比べ、確かめ用は選んだ1つに最後に1回だけ使う。欠けた値の穴埋めなどの前処理は、`make_pipeline` でつないで、練習用だけで `fit` する

## 解答

### 問1の解答

```python
question_tree = DecisionTreeClassifier(max_depth=3, random_state=0)
question_tree.fit(pair_features_train, pair_labels_train)
print(round(question_tree.score(pair_features_train, pair_labels_train), 3),
      round(question_tree.score(pair_features_test, pair_labels_test), 3))
print(question_tree.get_n_leaves())
```

出力は `0.973 0.84` と `5` です。深さ 2 のときと、点数は同じで、葉の数は `4` から `5` に増えました。深さ 3 にしても、ほとんどのノードが、すでに1種類にそろっていて、これ以上分ける必要がないためです（葉の数の上限は、深さ 3 で `8` ですが、そこまで増えません）。確かめ用25本のうち、間違えたのは、どちらの木も4本です。ここでは比べて見ただけです。深さを選ぶときは、確かめ用ではなく検証用を使います（本文の「深くしすぎると過学習になる」）。

### 問2の解答

```python
leaf_tree = DecisionTreeClassifier(min_samples_leaf=10, random_state=0)
leaf_tree.fit(moon_train_features, moon_train_labels)
print(round(leaf_tree.score(moon_train_features, moon_train_labels), 3),
      round(leaf_tree.score(moon_valid_features, moon_valid_labels), 3))
```

出力は `0.865 0.84` です。制限なしの木（`1.0` と `0.74`）より、練習用は下がり、検証用は上がりました。葉に10個以上を残すので、小さな葉（ばらつきを覚えた部分）ができにくくなったためです。

### 問3の解答

```python
wine_forest = RandomForestClassifier(n_estimators=100, random_state=0)
wine_forest.fit(wine_train_features, wine_train_labels)
print("検証用の正解率：", round(wine_forest.score(wine_valid_features, wine_valid_labels), 3))

wine_permutation = permutation_importance(
    wine_forest, wine_valid_features, wine_valid_labels, n_repeats=20, random_state=0
)
wine_importance = pd.Series(wine_permutation.importances_mean, index=wine_bunch.data.columns)
print(wine_importance.sort_values(ascending=False).head(3).round(3))
```

検証用の正解率は `1.0`（54件、全部正解）です。重要度の上位3つは、`color_intensity`（`0.112`）、`proline`（`0.102`）、`flavanoids`（`0.045`）です。検証用が小さく、ほとんど当たっているので、重要度も、偶然で入れ替わりやすい値です。「この3つが原因」とは言えません。「この森が、この3つの列に頼っている」というだけです。

### 問4の解答

```python
wine_pipeline = make_pipeline(
    SimpleImputer(strategy="median"),
    RandomForestClassifier(n_estimators=100, random_state=0),
)
wine_pipeline.fit(wine_missing_train, wine_train_labels)
print(round(wine_pipeline.score(wine_missing_valid, wine_valid_labels), 3))
```

出力は `0.907` です。欠けた値を埋めると、欠けていないときの検証用の `1.0` より下がりました（検証用が54件で、1件で約 `0.019` 動きます）。

全データで `fit` してから分けると、検証用の情報（中央値など）が、練習用の穴埋めに入り込みます。検証用が「初めて見るデータ」ではなくなり、点数が、使うときの点数より良く見える可能性があります（データ漏れ）。`make_pipeline` でつなげば、`fit` は練習用だけで行われます。

次の回：第16回「勾配ブースティング」
