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

# 教材4「機械学習」第16回　勾配ブースティング

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/16_gradient_boosting.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- ブースティング（前の木の「残り」を、次の木が直していく）の考え方を、小さな木を手で数本作って説明できる
- scikit-learn の `HistGradientBoostingRegressor` と `HistGradientBoostingClassifier` を使い、学習率（`learning_rate`）と木の数（`max_iter`）の関係を、検証用の点数で確かめられる
- 検証用の点数が良くならなくなったところで学習を止める「早めに止める」を使える。選ぶ作業はすべて検証用で行い、確かめ用は最後に1回だけ使う、という順序を守れる

## 先に済ませておく回

- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材4 第3回「データを眺める」
- 教材4 第4回「回帰」
- 教材4 第5回「分類」
- 教材4 第7回「過学習と正則化」
- 教材4 第13回「通してやってみる」
- 教材4 第14回「データの前処理」
- 教材4 第15回「決定木とランダムフォレスト」

## 考え方：前の木の「残り」を、次の木が直す

第15回「決定木とランダムフォレスト」のランダムフォレストは、たくさんの木を**別々に**作って、多数決（回帰なら平均）を取る方法でした。この回の**ブースティング**は、木を**1本ずつ順に**作ります。作り方は、次のとおりです。

1. まず、練習用のデータの平均を、予想にする（木は、まだ0本）
2. 予想と本当の値の差（**残り**。専門用語では**残差**）を、データごとに計算する
3. 「残りを予想する小さな木」を1本作り、その予想を、いまの予想に足す
4. 新しい予想で、また残りを計算して、3 に戻る

つまり、新しい木は、**前までの木が間違えた分だけ**を担当します。木を足すたびに、残りが少しずつ小さくなっていきます。こうして作った1つのモデルを**勾配ブースティング**と呼びます（名前の「勾配」は、残りを小さくする向きを、数学の「勾配」で決める、という意味です。この回では、残りを直す、と理解しておけば十分です）。

まず、準備をします（`matplotlib-fontja` は、グラフの中で日本語を使うためで、数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

from sklearn.datasets import make_friedman1, load_breast_cancer, load_wine
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeRegressor
from sklearn.ensemble import (
    RandomForestRegressor, HistGradientBoostingRegressor, HistGradientBoostingClassifier,
)
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error
```

## 手で作ってみる：残りを直す木を、1本ずつ足す

第15回「決定木とランダムフォレスト」と同じ作り方の疑似データ（本当の形は `sin`、ばらつきの大きさは 0.3）で、手で作ります。ここでは、データを**練習用と検証用**に分けます（確かめ用は、この節では使いません。確かめ用を使うのは、この回の最後の「実例」です）。

```python
rng_wave = np.random.default_rng(0)
wave_x = rng_wave.uniform(0, 6, 120)
wave_y = np.sin(wave_x) + rng_wave.normal(0, 0.3, 120)     # 本当の形は sin、ばらつきの大きさは 0.3

wave_x_train, wave_x_valid, wave_y_train, wave_y_valid = train_test_split(
    wave_x.reshape(-1, 1), wave_y, test_size=0.25, random_state=0
)
print(len(wave_y_train), len(wave_y_valid))

def rmse(true_values, predictions):
    # 予想のずれの大きさ（第4回「回帰」の RMSE）
    return np.sqrt(mean_squared_error(true_values, predictions))
```

練習用は `90` 個、検証用は `30` 個です。まず、0本のとき（練習用の平均だけを、全部の予想にしたとき）の点数を見ます。

```python
start_value = wave_y_train.mean()
print("0本のとき  練習用", round(rmse(wave_y_train, np.full(len(wave_y_train), start_value)), 3),
      " 検証用", round(rmse(wave_y_valid, np.full(len(wave_y_valid), start_value)), 3))
```

0本のときの RMSE は、練習用 `0.82`、検証用 `0.673` です。

次に、「残りを予想する木」を、3本まで作って、図にします。木は、深さ2の小さなものです（1本だけでは、粗い階段にしかなりません）。まず、残りをそのまま全部直す（学習率 1.0）場合を見ます。

```python
learning_rate = 1.0                      # 新しい木の予想を、そのまま足す（あとで 0.3 などにして試す）
grid = np.linspace(0, 6, 300).reshape(-1, 1)

prediction_train = np.full(len(wave_y_train), wave_y_train.mean())   # いまの予想（練習用）
prediction_grid = np.full(len(grid), wave_y_train.mean())            # いまの予想（図に描く線）
prediction_valid = np.full(len(wave_y_valid), wave_y_train.mean())   # いまの予想（検証用）

fig, axes = plt.subplots(2, 3, figsize=(14, 7), sharex=True)
for round_number in range(1, 4):
    residual = wave_y_train - prediction_train                         # 残り＝本当の値 - いまの予想
    small_tree = DecisionTreeRegressor(max_depth=2, random_state=0)
    small_tree.fit(wave_x_train, residual)                             # 木は「残り」を予想するように学習する

    # 上の段：残り（灰色の点）と、それを予想する新しい木（赤い線）
    axes[0, round_number - 1].scatter(wave_x_train[:, 0], residual, s=12, color="gray")
    axes[0, round_number - 1].plot(grid[:, 0], small_tree.predict(grid), color="red")
    axes[0, round_number - 1].set_title(f"{round_number}本目が直す「残り」")

    # いまの予想に、新しい木の予想を足す
    prediction_train += learning_rate * small_tree.predict(wave_x_train)
    prediction_grid += learning_rate * small_tree.predict(grid)
    prediction_valid += learning_rate * small_tree.predict(wave_x_valid)

    # 下の段：本当の値（灰色の点）と、足したあとの予想（赤い線）
    axes[1, round_number - 1].scatter(wave_x_train[:, 0], wave_y_train, s=12, color="gray")
    axes[1, round_number - 1].plot(grid[:, 0], prediction_grid, color="red")
    axes[1, round_number - 1].set_title(f"{round_number}本足したあとの予想")
    print(f"{round_number}本足したあと  練習用 {rmse(wave_y_train, prediction_train):.3f}  "
          f"検証用 {rmse(wave_y_valid, prediction_valid):.3f}")
plt.tight_layout()
plt.show()
```

1本足したあとの RMSE は、練習用 `0.405`、検証用 `0.388`、2本で `0.327` と `0.332`、3本で `0.295` と `0.332` です。0本のときの `0.82`、`0.673` から、大きく下がりました。

図は、上の段が「その回に直す残り」で、下の段が「直したあとの予想」です。1本目の上の段の灰色の点は、平均との差なので、`sin` の形がそのまま残っています。赤い線（木）は、その形を粗い階段で追いかけ、下の段で、予想が階段の形になります。2本目の上の段の灰色の点は、1本目で直しきれなかった分だけで、ばらつきが小さくなっています。3本目は、残りがさらに小さくなっています。**木を足すたびに、予想が本当の形に近づく**のが分かります。

### やってみよう

`learning_rate = 1.0` を `0.3` に変えて、もう一度実行してみましょう。1本ずつの直し方が控えめになり、3本足したあとの RMSE が、`1.0` のときより大きく（悪く）なります。見終わったら、`1.0` に戻しておきます。

## 学習率と木の数：たくさん足すと、過学習する

木を足し続けると、残りは、ばらつき（本当は予想できない部分）まで追いかけます。第7回「過学習と正則化」で見た、過学習です。足す量を控えめにする**学習率**（上のコードの `learning_rate`。1回に直す割合）と、足す木の数の関係を、確かめます。同じ手順を、関数にまとめます。

```python
def boost_by_hand(learning_rate, n_rounds):
    # 手作りのブースティングを n_rounds 本まで進め、練習用と検証用の RMSE を、本数ごとに返す
    prediction_train = np.full(len(wave_y_train), wave_y_train.mean())
    prediction_valid = np.full(len(wave_y_valid), wave_y_train.mean())
    train_curve = []
    valid_curve = []
    for _ in range(n_rounds):
        residual = wave_y_train - prediction_train
        tree = DecisionTreeRegressor(max_depth=2, random_state=0).fit(wave_x_train, residual)
        prediction_train += learning_rate * tree.predict(wave_x_train)
        prediction_valid += learning_rate * tree.predict(wave_x_valid)
        train_curve.append(rmse(wave_y_train, prediction_train))
        valid_curve.append(rmse(wave_y_valid, prediction_valid))
    return np.array(train_curve), np.array(valid_curve)

fig, axes = plt.subplots(1, 2, figsize=(12, 4), sharey=True)
for learning_rate in [1.0, 0.3, 0.1]:
    train_curve, valid_curve = boost_by_hand(learning_rate, 100)
    axes[0].plot(range(1, 101), train_curve, label=f"学習率 {learning_rate}")
    axes[1].plot(range(1, 101), valid_curve, label=f"学習率 {learning_rate}")
    best_round = int(np.argmin(valid_curve)) + 1
    print(f"学習率 {learning_rate}  検証用が一番良いのは {best_round} 本目（{valid_curve.min():.3f}）、"
          f"100本目では 練習用 {train_curve[-1]:.3f}  検証用 {valid_curve[-1]:.3f}")
axes[0].set_title("練習用")
axes[1].set_title("検証用")
for ax in axes:
    ax.set_xlabel("木の数")
axes[0].set_ylabel("RMSE（小さいほど良い）")
axes[1].legend()
plt.tight_layout()
plt.show()
```

学習率 `1.0` は、検証用が一番良いのが `3` 本目（`0.332`）で、100本目には `0.432`、練習用は `0.0` です（練習用をすべて覚えてしまった、ということです）。学習率 `0.3` は `7` 本目の `0.266`（100本目は `0.381`）、学習率 `0.1` は、`27` 本目の `0.274`（100本目は `0.335`）が最小になります。

図では、練習用の線は、木が増えるほど下がり続けます。検証用の線は、一度下がったあと、上がります（過学習）。次のことが分かります。

- 学習率が**大きい**と、少ない木で一気に近づくが、すぐ底に着いて、そのあとの過学習も早い（`0.3` は 7 本目で底、100本目には `0.381`）
- 学習率が**小さい**と、ゆっくり近づくので、必要な木の数が増える。そのかわり、底を過ぎたあとの上がり方もゆるやか（`0.1` は 27 本目で底、100本目でも `0.335`）
- 学習率が `1.0` のように大きすぎると、底そのものが高い（`0.332`）。`0.3` と `0.1` の底（`0.266` と `0.274`）の差は、偶然の範囲
- どの学習率でも、**木を足しすぎると、検証用は悪くなる**

「木の数は、多いほど良い」ではないことに注意します（第15回「決定木とランダムフォレスト」のランダムフォレストは、木を増やしても過学習がひどくならない、という点で、ここと違います）。ここでは、検証用が30個しかないので、最小の位置や `0.266`、`0.274` の差は、偶然で動く範囲です。

### やってみよう

`for learning_rate in [1.0, 0.3, 0.1]:` を `[0.03, 0.01]` に変えて、`0.01` では、100本目でも検証用が下がり続けて（最小が100本目）、まだ底に届かないことを確かめてみましょう（`0.03` は `88` 本目が最小です）。見終わったら、元に戻しておきます。

## scikit-learn で使う：HistGradientBoosting

手で作ると仕組みはよく分かりますが、実際に使うときは、scikit-learn の `HistGradientBoostingRegressor`（回帰）と `HistGradientBoostingClassifier`（分類）を使います。名前の `Hist` は、**ヒストグラム**です。数の列を、あらかじめ最大 255 個の区間に区切ってから、質問の候補を探すので、データが多くても速く学習できます。第14回「データの前処理」の `SimpleImputer` を使わなくても、欠けた値（`NaN`）を、そのまま扱えます（あとで確かめます）。Colab に最初から入っているので、`!pip install` は要りません。

次の2つも、よく使われる勾配ブースティングの道具です。ただし、この回では動かしません。

- **XGBoost**（`xgboost` ライブラリ）
- **LightGBM**（`lightgbm` ライブラリ）

どちらも、Colab に最初から入っていることが多く、使い方は `HistGradientBoosting` と似ています。この回で学ぶ、学習率、木の数、早めに止める、は、そのまま通じます。

ここからは、特徴量が10個ある、もう少し大きな疑似データ（`make_friedman1`）を使います。10個のうち、本当に効くのは最初の5個で、残りの5個は無関係です。式は複雑で、`10 sin(π × x0 × x1) + 20 (x2 - 0.5)² + 10 x3 + 5 x4`（`x0`〜`x4` は特徴量の1〜5個目）に、ばらつき（大きさ 1.0）を足したものです。練習用 600 個、検証用 200 個、確かめ用 200 個に分けます。

```python
friedman_x, friedman_y = make_friedman1(n_samples=1000, noise=1.0, random_state=0)

friedman_x_rest, friedman_x_test, friedman_y_rest, friedman_y_test = train_test_split(
    friedman_x, friedman_y, test_size=0.2, random_state=0
)
friedman_x_train, friedman_x_valid, friedman_y_train, friedman_y_valid = train_test_split(
    friedman_x_rest, friedman_y_rest, test_size=0.25, random_state=0
)
print(len(friedman_y_train), len(friedman_y_valid), len(friedman_y_test))
```

練習用は `600` 個、検証用は `200` 個、確かめ用は `200` 個です。**確かめ用（`friedman_x_test`、`friedman_y_test`）は、最後の「実例」まで使いません**。線形回帰、ランダムフォレスト、勾配ブースティングを、検証用で比べます。

```python
models = {
    "線形回帰": LinearRegression(),
    "ランダムフォレスト（200本）": RandomForestRegressor(n_estimators=200, random_state=0),
    "勾配ブースティング（初期設定）": HistGradientBoostingRegressor(random_state=0),
}
print("モデル                           練習用  検証用")
for name, model in models.items():
    model.fit(friedman_x_train, friedman_y_train)
    print(f"{name:<22} {rmse(friedman_y_train, model.predict(friedman_x_train)):.3f}   "
          f"{rmse(friedman_y_valid, model.predict(friedman_x_valid)):.3f}")
```

検証用の RMSE は、線形回帰が `2.63`、ランダムフォレストが `2.016`、勾配ブースティングが `1.543` です（小さいほど良い）。

ばらつきの大きさが `1.0` なので、どのモデルも、これより小さくはできません。このデータでは、線形回帰は、式の曲がった部分を表せず、ランダムフォレストより勾配ブースティングのほうが、検証用の RMSE が小さくなりました。ただし、勾配ブースティングが、いつも勝つわけではありません（第15回「決定木とランダムフォレスト」の乳がんのデータでは、ロジスティック回帰が上でした）。

`HistGradientBoostingRegressor` の、主な設定は次のとおりです（`HistGradientBoostingClassifier` も同じです）。

- `learning_rate`：学習率。初期値は `0.1`
- `max_iter`：木の数（足す回数）の上限。初期値は `100`
- `max_depth`、`max_leaf_nodes`：1本の木の大きさ。初期値は、深さの制限なしで、葉は最大 31 枚
- `min_samples_leaf`：葉に残すデータの最小の数。初期値は `20`
- `early_stopping`：早めに止めるか。初期値の `"auto"` は、データが 10000 件より多いときだけ使う（この回のデータは、それより少ない）
- `l2_regularization`：予想の値が大きくなりすぎないように抑える強さ（第7回「過学習と正則化」の考え方と同じ種類）

初期値の学習率 `0.1`、木の数 `100` で、すでにランダムフォレストを上回りましたが、これで十分とは限りません。次に、学習率と木の数の関係を、検証用で見ます。

### やってみよう

`HistGradientBoostingRegressor(random_state=0)` を `HistGradientBoostingRegressor(max_iter=20, random_state=0)` に変えて、木の数を 20 に減らすと、検証用がどうなるか見てみましょう（まだ直しきれず、悪くなります）。見終わったら、元に戻しておきます。

## 検証用の点数で、木の数を選ぶ

手作りのときは、本数ごとの点数を自分で計算しました。scikit-learn のモデルには、**木を1本ずつ足したときの予想**を順に返す `staged_predict` があります。これを使うと、木をたくさん足したモデルを**1回だけ**学習すれば、「何本目が一番良いか」を検証用で調べられます。

```python
fig, ax = plt.subplots(figsize=(7, 4))
for learning_rate in [0.01, 0.05, 0.1, 0.3, 1.0]:
    boosting = HistGradientBoostingRegressor(
        learning_rate=learning_rate, max_iter=500, early_stopping=False, random_state=0
    )
    boosting.fit(friedman_x_train, friedman_y_train)
    valid_curve = [rmse(friedman_y_valid, predictions) for predictions in boosting.staged_predict(friedman_x_valid)]
    ax.plot(range(1, 501), valid_curve, label=f"学習率 {learning_rate}")
    print(f"学習率 {learning_rate:<5} 検証用が一番良いのは {int(np.argmin(valid_curve)) + 1:>3} 本目（{min(valid_curve):.3f}）、"
          f"500本目では {valid_curve[-1]:.3f}")
ax.set_xlabel("木の数")
ax.set_ylabel("検証用の RMSE（小さいほど良い）")
ax.set_ylim(1.4, 3.5)       # 縦軸は、見やすい範囲に切ってある
ax.legend()
plt.show()
```

（`early_stopping=False` は、早めに止める仕組みを使わない、という指定です。次の節で説明します。）

検証用の RMSE が最小になる木の数と値は、学習率 `0.01` が `500` 本目の `1.633`（まだ下がっている途中）、`0.05` が `403` 本目の `1.543`、`0.1` が `111` 本目の `1.537`、`0.3` が `41` 本目の `1.617`、`1.0` が `4` 本目の `2.714` です。

次のことが分かります。

- 学習率を小さくすると、同じ底に着くまでに必要な木の数が増える（`0.1` で約 110 本、`0.05` で約 400 本、`0.01` は 500 本でもまだ）
- 学習率 `0.05` と `0.1` の最小値は、ほぼ同じ（`1.543` と `1.537`）。差は偶然の範囲です。**木を増やして、そのぶん時間をかければ、学習率は小さいほうが良い**とは限りません
- 学習率が `1.0` だと、最小でも `2.714` で、とても悪い。大きすぎる学習率は、うまく近づけない

**木の数と学習率は、セットで決めます**。多くの場合、学習率を `0.05`〜`0.1` くらいに決めて、木の数を検証用で選ぶ、という順に進めます（より確かな選び方は、第17回「交差検証とパラメータの調整」で扱います）。

## 早めに止める：点数が良くならなくなったら止める

上の図のように、木を足し続けても、ある本数から先は検証用の点数が良くならず、学習率によっては悪くなります（手作りの例では、はっきり悪くなりました）。そこで、**学習の途中で、点数が良くならなくなったら（RMSE なら、下がらなくなったら）、そこで止める**方法があります。**早めに止める**（early stopping）と呼びます。`HistGradientBoosting` では、`early_stopping=True` と書くだけで使えます。

```python
early_model = HistGradientBoostingRegressor(
    learning_rate=0.1,
    max_iter=1000,             # 上限は大きくしておく（止めるのは、点数の様子で決める）
    early_stopping=True,       # 早めに止める仕組みを使う
    validation_fraction=0.2,   # 練習用の 20% を、止めるかどうかの判定だけに使う（学習には使わない）
    n_iter_no_change=10,       # 点数が、10 本続けて良くならなければ止める
    random_state=0,
)
early_model.fit(friedman_x_train, friedman_y_train)
print("実際に作られた木の数：", early_model.n_iter_)
print("検証用の RMSE：", round(rmse(friedman_y_valid, early_model.predict(friedman_x_valid)), 3))
```

上限を `1000` 本にしましたが、`98` 本で止まりました。検証用の RMSE は `1.632` です。

ここで、2つの「検証用」を区別します。

- `validation_fraction` で取り分ける部分は、**練習用の中から**、モデルが自分で切り出すもの。止める時期を決めるためだけに使われ、その部分は学習に使われない
- この回の `friedman_x_valid` は、私たちが最初から分けておいた検証用。モデルは、一度も見ていない

早めに止める仕組みを使うと、「止める時期」を決めるのに、**練習用の一部が使われる**ので、練習用で学習できるデータが 20% 減ります。結果は、先の `staged_predict` で選んだ `1.537` より、少し悪くなりました。ただし、`1.537` は、同じ検証用で一番良い本数を選んだ値なので、その分、良く見えています。検証用は200個なので、この差を、そのまま早めに止める仕組みの弱さとは言えません。一方、検証用を自分で分けておけば、モデルの選択は、そちらでできます（上の `staged_predict` のように）。どちらも、**確かめ用では行いません**。確かめ用で止める時期を選ぶと、第13回「通してやってみる」で見たとおり、確かめ用に合わせて選んだことになり、本当の力より良く見えます。

判定に使うデータ（練習用から取り分ける 20%）が同じでも、`n_iter_no_change` を変えると、止まる時期が変わります。

```python
for patience in [3, 10, 30]:
    model = HistGradientBoostingRegressor(
        learning_rate=0.1, max_iter=1000, early_stopping=True,
        validation_fraction=0.2, n_iter_no_change=patience, random_state=0,
    ).fit(friedman_x_train, friedman_y_train)
    print(f"n_iter_no_change={patience:<3} 木の数 {model.n_iter_:<4} 検証用 {rmse(friedman_y_valid, model.predict(friedman_x_valid)):.3f}")
```

`3` では木が `64` 本、`10` では `98` 本、`30` では `131` 本で止まり、検証用の RMSE は `1.657`、`1.632`、`1.632` です。

小さい値だと、たまたま数本続けて点数が良くならなかっただけで、止まってしまいます。大きい値は、ゆっくり粘ります。止まる位置は、練習用から取り分ける 20%（ここでは 120 個）の、偶然の動きでも変わります。

### やってみよう

`for patience in [3, 10, 30]:` を `[1, 5, 50]` に変えて、止まる木の数がどう変わるか見てみましょう。見終わったら、元に戻しておきます。

## 欠けた値を、そのまま扱える

`HistGradientBoosting` は、欠けた値（`NaN`）があっても、そのまま学習できます。木は、欠けた値を、左右どちらのグループに入れるかも、学習の中で決めます。第14回「データの前処理」で見た `SimpleImputer` を使わなくても動く、ということです。練習用と検証用の約10%を欠けた値にして、確かめます（確かめ用は使いません）。

```python
rng_missing = np.random.default_rng(0)
missing_x_train = friedman_x_train.copy()
missing_x_train[rng_missing.random(missing_x_train.shape) < 0.1] = np.nan
missing_x_valid = friedman_x_valid.copy()
missing_x_valid[rng_missing.random(missing_x_valid.shape) < 0.1] = np.nan
print("練習用に欠けた値が入った数：", int(np.isnan(missing_x_train).sum()))

missing_model = HistGradientBoostingRegressor(random_state=0)
missing_model.fit(missing_x_train, friedman_y_train)
print("欠けた値のあるデータでの検証用の RMSE：", round(rmse(friedman_y_valid, missing_model.predict(missing_x_valid)), 3))
```

練習用には `627` 個の欠けた値が入り、検証用の RMSE は `2.453` です（欠けていないときの `1.543` より、大きく悪くなりました）。エラーにならず学習できましたが、欠けた分だけ情報が減るので、点数は下がります。欠けた理由によっては、`SimpleImputer` で埋めたほうが良い場合や、「欠けていたかどうか」自体が情報になる場合もあります。どちらが良いかは、第14回「データの前処理」と同じく、検証用で比べます。

## 分類でも使える

分類は、`HistGradientBoostingClassifier` を使います。第15回「決定木とランダムフォレスト」と同じ乳がんのデータと同じ分け方（練習用 341 件、検証用 114 件、確かめ用 114 件）で、検証用の正解率を見ます。**確かめ用は使いません**。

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

cancer_boosting = HistGradientBoostingClassifier(
    max_iter=500, early_stopping=True, n_iter_no_change=10, random_state=0
)
cancer_boosting.fit(cancer_train_features, cancer_train_labels)
print("木の数：", cancer_boosting.n_iter_)
print("練習用", round(cancer_boosting.score(cancer_train_features, cancer_train_labels), 3),
      "検証用", round(cancer_boosting.score(cancer_valid_features, cancer_valid_labels), 3))
```

木は `59` 本で止まり、正解率は、練習用 `0.994`、検証用 `0.956` です。

第15回「決定木とランダムフォレスト」では、同じ検証用で、ランダムフォレストが `0.956`、標準化したロジスティック回帰が `0.991` でした。検証用が114件で、1件が約 `0.009` なので、この差で優劣は決められません。

## 実例：モデルを検証用で選び、確かめ用で1回だけ確かめる

ここまでの道具を、第13回「通してやってみる」と同じ順で使います。**検証用で候補を比べ、選んだ1つだけを、確かめ用で1回だけ確かめます**。データは、`make_friedman1` の疑似データです（実際の問題ではないので、このモデルを、何かに使うわけではありません）。

候補は、線形回帰、ランダムフォレスト、勾配ブースティング（学習率 `0.1` で、木の数を検証用で選んだもの）の3つです。

```python
# 勾配ブースティング：学習率 0.1 で、木の数を検証用で選ぶ
big_model = HistGradientBoostingRegressor(
    learning_rate=0.1, max_iter=500, early_stopping=False, random_state=0
).fit(friedman_x_train, friedman_y_train)
valid_curve = [rmse(friedman_y_valid, predictions) for predictions in big_model.staged_predict(friedman_x_valid)]
best_n_trees = int(np.argmin(valid_curve)) + 1
print("検証用で選んだ木の数：", best_n_trees)

candidates = {
    "線形回帰": LinearRegression(),
    "ランダムフォレスト（200本）": RandomForestRegressor(n_estimators=200, random_state=0),
    f"勾配ブースティング（{best_n_trees}本）": HistGradientBoostingRegressor(
        learning_rate=0.1, max_iter=best_n_trees, early_stopping=False, random_state=0
    ),
}
valid_scores = {}
print("モデル                           練習用  検証用")
for name, model in candidates.items():
    model.fit(friedman_x_train, friedman_y_train)
    valid_scores[name] = rmse(friedman_y_valid, model.predict(friedman_x_valid))
    print(f"{name:<22} {rmse(friedman_y_train, model.predict(friedman_x_train)):.3f}   {valid_scores[name]:.3f}")
```

選んだ木の数は `111` 本です。検証用の RMSE は、線形回帰 `2.63`、ランダムフォレスト `2.016`、勾配ブースティング `1.537` です。検証用で一番小さい（良い）ものを選び、**確かめ用で1回だけ**確かめます。

```python
chosen_name = min(valid_scores, key=valid_scores.get)     # 検証用の RMSE が一番小さいモデルの名前
chosen_model = candidates[chosen_name]

print("選んだモデル：", chosen_name)
print("確かめ用の RMSE（1回だけ）：", round(rmse(friedman_y_test, chosen_model.predict(friedman_x_test)), 3))

# 参考：何も学習しない答え（練習用の平均だけ）の、確かめ用の RMSE
print("平均だけで答えたときの RMSE：", round(rmse(friedman_y_test, np.full(len(friedman_y_test), friedman_y_train.mean())), 3))
```

選ばれたのは勾配ブースティング（`111` 本）で、確かめ用の RMSE は `1.527`、平均だけで答えたときは `5.01` です。確かめ用の `1.527` は、検証用の `1.537` とほぼ同じです（今回は、確かめ用のほうがわずかに小さくなりました。検証用・確かめ用とも200個なので、この差は偶然の範囲です）。一般には、検証用で一番良いものを選んだ分、検証用の点数は良く見えやすいので、確かめ用のほうが悪くなりがちです。

ここまでで、確かめ用を使ったのは、この1回だけです（このあとの例題でも、確かめ用は使いません）。この結果を見て「やはり別のモデルにしよう」と選び直すと、確かめ用に合わせて選んだことになり、確かめ用は、初めて見るデータでは無くなります。

この題材では、勾配ブースティングが一番良い結果でした。ただし、ブースティングは、木を順に作るので並列にしにくく、設定（学習率と木の数など）も、ランダムフォレストより繊細です。データや目的で、選ぶものは変わります。**候補を並べて、検証用で比べます**。

## 例題

### 問1（コードを少し変える）

本文の `boost_by_hand` は、手作りのブースティングを、本数ごとの点数にして返します。学習率 `0.05` で 200 本まで進め、検証用が一番良いのは何本目か、そのときの RMSE はいくつかを、表示してください（`0.1` のときの `27` 本目、`0.274` と比べます）。

```python
# 例：学習率 0.1 で 100 本進めたとき
example_train_curve, example_valid_curve = boost_by_hand(0.1, 100)
print(int(np.argmin(example_valid_curve)) + 1, round(example_valid_curve.min(), 3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。boost_by_hand(0.05, 200) の返す valid_curve から、一番小さい値の位置（何本目か）と値を表示したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問2（コードを少し変える）

本文の「早めに止める」のコードで、`learning_rate=0.1` を `0.3` に変えて、止まったときの木の数と、検証用の RMSE（`friedman_x_valid`、`friedman_y_valid`）を表示してください。`0.1` のとき（`98` 本、`1.632`）と比べます。

```python
# 例：本文のコード（学習率 0.1）
example_model = HistGradientBoostingRegressor(
    learning_rate=0.1, max_iter=1000, early_stopping=True,
    validation_fraction=0.2, n_iter_no_change=10, random_state=0,
).fit(friedman_x_train, friedman_y_train)
print(example_model.n_iter_, round(rmse(friedman_y_valid, example_model.predict(friedman_x_valid)), 3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。HistGradientBoostingRegressor の learning_rate を 0.3 に変えて、n_iter_ と検証用の RMSE を表示したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問3（自分で書く）

ワインのデータ（`load_wine`、3種類のワインを、成分の13個の数値で分ける）を、練習用と検証用に分けてあります。`HistGradientBoostingClassifier`（`max_iter=300`、`early_stopping=False`、`random_state=0`）を練習用で学習し、`staged_predict` を使って、木の数ごとの検証用の正解率を計算してください。正解率が最高になる木の数（一番小さい数）と、その正解率を表示します。

```python
wine_bunch = load_wine(as_frame=True)
wine_train_features, wine_valid_features, wine_train_labels, wine_valid_labels = train_test_split(
    wine_bunch.data, wine_bunch.target, test_size=0.3, random_state=0, stratify=wine_bunch.target
)
print(wine_train_features.shape, wine_valid_features.shape)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。HistGradientBoostingClassifier の staged_predict で、木の数ごとの検証用の正解率を計算し、最高になる木の数を表示したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問4（自分で書く）

本文の `friedman_x_train` などを使って、`HistGradientBoostingRegressor` の `learning_rate` を `[0.05, 0.1, 0.3]` から選んでください。それぞれ `max_iter=500`、`early_stopping=False`、`random_state=0` で学習し、`staged_predict` で検証用の RMSE が一番小さくなる木の数を調べます。検証用の RMSE が一番小さい学習率を選び、選んだ学習率と木の数を表示してください。**確かめ用は、本文の「実例」で1回使ったので、ここでは使いません**。選ばれた設定が、「実例」で確かめ用を使ったモデルと同じかどうかも見てください。そのあと、「学習率を選ぶのに確かめ用を使ってはいけない」理由を、1行で書いてみましょう。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。学習率の候補ごとに、staged_predict で検証用の RMSE が一番小さい木の数を調べ、一番良い学習率と木の数を、確かめ用を使わずに選びたいです。答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- ブースティングは、木を1本ずつ順に作る。新しい木は、前までの予想の「残り」を予想して、予想に足す。木を足すたびに、練習用の点数は良くなる
- 学習率は、1回に直す割合。小さいと、必要な木の数が増えるが、底を過ぎたあとの変化がゆるやか。大きすぎると、底そのものが高い。木を足しすぎると、検証用の点数が悪くなる（過学習）ので、木の数は検証用で選ぶ（学習率と、セットで考える）
- `HistGradientBoosting` は、`staged_predict` で、木の数ごとの予想が分かる。`early_stopping=True` なら、点数が良くならなくなったところで止まる。欠けた値は、そのまま扱える。`xgboost` や `lightgbm` も、考え方は同じ
- 設定や候補の選択は検証用で行い、確かめ用は、選んだ1つに最後に1回だけ使う（確かめ用で止める時期や学習率を選ぶと、データ漏れになる）。確かな選び方は、第17回「交差検証とパラメータの調整」で扱う

## 解答

### 問1の解答

```python
train_curve_005, valid_curve_005 = boost_by_hand(0.05, 200)
print(int(np.argmin(valid_curve_005)) + 1, round(valid_curve_005.min(), 3))
```

出力は `52 0.276` です。学習率 `0.1` のとき（`27` 本目、`0.274`）より、本数が増えました。直す割合が小さいので、同じところに着くまで、多くの木が必要です。最小の値の差は小さく、30個の検証用では、偶然の範囲です。

### 問2の解答

```python
fast_model = HistGradientBoostingRegressor(
    learning_rate=0.3, max_iter=1000, early_stopping=True,
    validation_fraction=0.2, n_iter_no_change=10, random_state=0,
).fit(friedman_x_train, friedman_y_train)
print(fast_model.n_iter_, round(rmse(friedman_y_valid, fast_model.predict(friedman_x_valid)), 3))
```

出力は `53 1.722` です。学習率が大きいので、`98` 本より少ない `53` 本で止まりましたが、検証用の RMSE は、`0.1` のとき（`1.632`）より悪くなりました。

### 問3の解答

```python
wine_boosting = HistGradientBoostingClassifier(max_iter=300, early_stopping=False, random_state=0)
wine_boosting.fit(wine_train_features, wine_train_labels)
wine_accuracy = [
    (predictions == wine_valid_labels).mean() for predictions in wine_boosting.staged_predict(wine_valid_features)
]
best_wine_trees = int(np.argmax(wine_accuracy)) + 1       # argmax は、最高の値が最初に出た位置を返す
print(best_wine_trees, round(wine_accuracy[best_wine_trees - 1], 3))
```

出力は `12 1.0` です（54件、全部正解）。木が12本で、検証用の正解率は最高になりました。ほとんど当たっているデータなので、「12本が最適」とまでは言えません。

### 問4の解答

```python
best_by_rate = {}
for rate in [0.05, 0.1, 0.3]:
    model = HistGradientBoostingRegressor(learning_rate=rate, max_iter=500, early_stopping=False, random_state=0)
    model.fit(friedman_x_train, friedman_y_train)
    curve = [rmse(friedman_y_valid, predictions) for predictions in model.staged_predict(friedman_x_valid)]
    best_by_rate[rate] = (min(curve), int(np.argmin(curve)) + 1)
    print(rate, "検証用が一番良いのは", best_by_rate[rate][1], "本目", round(best_by_rate[rate][0], 3))

chosen_rate = min(best_by_rate, key=lambda rate: best_by_rate[rate][0])
chosen_trees = best_by_rate[chosen_rate][1]
print("選んだ学習率", chosen_rate, "木の数", chosen_trees)
```

出力は、学習率 `0.05` が `403` 本目の `1.543`、`0.1` が `111` 本目の `1.537`、`0.3` が `41` 本目の `1.617` で、選ばれるのは学習率 `0.1`（木 `111` 本）です。これは、「実例」で確かめ用を1回だけ使ったモデルと同じ設定なので、その確かめ用の結果（`1.527`）が、そのままこのモデルの結果です。もし違う設定が選ばれても、確かめ用で、もう一度確かめることはしません。確かめ用を2回見ると、良いほうを選べてしまうからです。

確かめ用で選ぶと、「確かめ用に一番合う設定」を選んだことになり、確かめ用の点数は、初めて見るデータでの点数より、良く見えます。確かめ用は、使う前に決めた1つのモデルを、1回だけ確かめるために取っておきます。

次の回：第17回「交差検証とパラメータの調整」
