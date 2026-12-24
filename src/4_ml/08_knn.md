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

# 教材4「機械学習」第8回　近いものの多数決（k 近傍法）

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/08_knn.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- k 近傍法の考え（近いものの多数決。回帰なら近いものの平均）と、2点間の距離の計算が分かり、`KNeighborsClassifier` で動かせる
- k を変えたときの決定境界と、練習用・確かめ用の正解率の動きを読み、k が小さすぎる過学習と、大きすぎる未学習を説明できる
- 特徴量の大きさをそろえないと距離がおかしくなる理由が分かり、`StandardScaler` と `make_pipeline` で直せる。`KNeighborsRegressor` で回帰もでき、k 近傍法の良い所と弱い所が言える

## 先に済ませておく回

- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」
- 教材4 第2回「機械学習とは」
- 教材4 第4回「回帰」
- 教材4 第5回「分類」
- 教材4 第7回「過学習と正則化」

## 近いものの多数決：k 近傍法の考え

初めて会った人の好みを当てたいとき、「その人にいちばん近い（似ている）人たちは、何が好きか」を手がかりにするのは、自然な考え方です。**k 近傍法**（k-nearest neighbors）は、これをそのまま計算にした方法です。新しいデータが来たら、手持ちのデータから**近いものを k 個**探して、その**多数決**で種類を答えます。

- k：「近いものを何個見るか」を決める数。自分で決めます（`1`、`5` など）
- 近い：特徴量の空間で、**距離**が小さいこと。距離は次の節で説明します

第2回「機械学習とは」では、`KNeighborsClassifier(n_neighbors=1)` が、練習用のデータで全部正解（`1.0`）になる例を見ました。k が 1 のときは、練習用の点を渡すと、いちばん近い1個がその点自身になるからです。この回では、k を変えると何が起きるかを見ます。

まず、準備をします（`matplotlib-fontja` は、グラフの中で日本語を使うためで、数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

from sklearn.datasets import make_moons, load_iris, load_wine, load_breast_cancer
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier, KNeighborsRegressor
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline
from sklearn.linear_model import LinearRegression, LogisticRegression
from matplotlib.colors import ListedColormap
from sklearn.inspection import DecisionBoundaryDisplay   # 決定境界を描く道具（第5回「分類」で使いました）
```

練習用のデータは、`make_moons`（2つの三日月の形に点を散らして作る関数）でその場で作ります。点は2つの特徴量（横と縦の位置）をもち、種類は `0` と `1` の2つです。`noise` は、点のばらつきの大きさです。

```python
# 三日月形のデータを200個作る（乱数は固定）
moon_features, moon_labels = make_moons(n_samples=200, noise=0.35, random_state=0)

moon_features_train, moon_features_test, moon_labels_train, moon_labels_test = train_test_split(
    moon_features, moon_labels, test_size=0.3, random_state=0
)
print(moon_features_train.shape, moon_features_test.shape)
```

`(140, 2) (60, 2)` と出ます。練習用140個、確かめ用60個です。練習用の点を図にします。

```python
fig, ax = plt.subplots(figsize=(5.5, 4.5))
for label_value, label_name in [(0, "種類 0"), (1, "種類 1")]:
    mask = moon_labels_train == label_value   # この種類の点だけ選ぶ
    ax.scatter(moon_features_train[mask, 0], moon_features_train[mask, 1],
               edgecolor="black", label=label_name)
ax.set_xlabel("特徴量1（横）")
ax.set_ylabel("特徴量2（縦）")
ax.legend()
plt.show()
```

2つの種類は、おおまかに左上（種類 0）と右下（種類 1）に分かれていますが、境目のあたりで混ざっています。

## 距離を計算する：多数決を手で再現する

「近い」とは、2点間の**距離**が小さいことです。ふつうに使うのは、定規で測る長さと同じ**ユークリッド距離**です。2つの特徴量をもつ点 (a1, a2) と (b1, b2) の距離は、次の式です。

    距離 = √((a1 − b1)² + (a2 − b2)²)

特徴量が増えても、同じ形です。差を2乗して、全部足して、平方根をとるだけです。NumPy で書いてみます（`**2` は2乗、`np.sqrt` は平方根）。

```python
point_a = np.array([0.0, 0.0])
point_b = np.array([3.0, 4.0])

distance = np.sqrt(np.sum((point_a - point_b) ** 2))
print(distance)
```

`5.0` と出ます（3 と 4 と 5 の直角三角形です）。

では、確かめ用の最初の1個（`moon_features_test[0]`）の種類を、**手で**多数決して当ててみます。手順は3つです。

1. 練習用の全部の点との距離を計算する
2. 距離が小さい順に並べて、上から k 個を選ぶ
3. その k 個の種類で多数決をとる

```python
n_neighbors = 5
new_point = moon_features_test[0]   # 種類を当てたい点

# 1. 練習用の140個すべてとの距離（行ごとに計算する。axis=1 は「横に足す」）
distances = np.sqrt(np.sum((moon_features_train - new_point) ** 2, axis=1))

# 2. 距離が小さい順の番号を出して、上から5個を選ぶ
nearest_index = np.argsort(distances)[:n_neighbors]
print(nearest_index)
print(distances[nearest_index].round(3))   # 近い5個の距離
print(moon_labels_train[nearest_index])    # 近い5個の種類

# 3. 多数決（np.bincount は 0, 1, ... が何個ずつあるかを数える）
votes = np.bincount(moon_labels_train[nearest_index])
print(votes)
print("手で出した予想：", np.argmax(votes))   # np.argmax は、いちばん大きい値（票）の番号
print("本当の種類：", moon_labels_test[0])
```

近い5個の番号は `[4 103 119 16 19]`、距離は `0.122` から `0.244` まで、種類は `[0 0 1 0 1]` です。多数決は、種類 0 が3票、種類 1 が2票なので、予想は `0`、本当の種類も `0` で、当たりました。

票が同じ数になる（同点の）ときは、どうするのでしょうか。`np.argmax` は、いちばん大きい値が複数あると、前にあるもの（番号の小さい種類）を選びます。scikit-learn の `KNeighborsClassifier` も、同じように番号の小さい種類を選びます。種類が2つのときは、k を奇数（`1`、`5`、`15` など）にしておくと、同点になりません。

同じことを、scikit-learn にまかせます。`fit` は、ほとんど何もせず、練習用のデータを**覚える**だけです。`predict` で、いま手でやった手順（距離を測る、上から k 個、多数決）を行います。

```python
knn_model = KNeighborsClassifier(n_neighbors=5)
knn_model.fit(moon_features_train, moon_labels_train)

print(knn_model.predict(moon_features_test[:1]))                    # 予想（1個だけ渡す。2次元の形のまま）
print(knn_model.kneighbors(moon_features_test[:1], return_distance=False))   # 近い5個の番号
print(knn_model.score(moon_features_train, moon_labels_train))      # 練習用の正解率
print(knn_model.score(moon_features_test, moon_labels_test))        # 確かめ用の正解率
```

予想は `[0]`、近い5個の番号は `[[4 103 119 16 19]]`、正解率は、練習用が `0.886`、確かめ用が `0.883` です（60個中53個正解）。

手で出した近い5個の番号と、`kneighbors` の番号が一致します（並びは距離の小さい順です）。

### やってみよう

`n_neighbors` を `1` と `15` に変えて、近い点の種類の並びと、確かめ用の正解率がどう変わるかを見てみましょう。`1` のときは、いちばん近い1個の種類がそのまま予想になります。

## k を変えると、決定境界はどう変わるか

第5回「分類」で、種類の分かれ目の線を**決定境界**と呼びました。ロジスティック回帰では直線でしたが、k 近傍法の決定境界は、データの散らばりに合わせて**曲がります**。k を `1`、`15`、`105` にして、3つの決定境界を並べます。背景の色が、その場所でのモデルの予想、丸が練習用、四角が確かめ用です。

```python
fig, axes = plt.subplots(1, 3, figsize=(13, 4.2))
for ax, n_neighbors in zip(axes, [1, 15, 105]):
    model = KNeighborsClassifier(n_neighbors=n_neighbors).fit(moon_features_train, moon_labels_train)
    DecisionBoundaryDisplay.from_estimator(
        model, moon_features, response_method="predict",   # 各場所で予想した種類で塗り分ける
        cmap=ListedColormap(["tab:blue", "tab:orange"]),   # 背景の色を、点の色と同じにする
        alpha=0.3, ax=ax, xlabel="特徴量1（横）", ylabel="特徴量2（縦）",
    )
    for label_value, color in [(0, "tab:blue"), (1, "tab:orange")]:
        train_mask = moon_labels_train == label_value
        test_mask = moon_labels_test == label_value
        ax.scatter(moon_features_train[train_mask, 0], moon_features_train[train_mask, 1],
                   color=color, edgecolor="black", label=f"練習用（種類 {label_value}）")
        ax.scatter(moon_features_test[test_mask, 0], moon_features_test[test_mask, 1],
                   color=color, edgecolor="black", marker="s", label=f"確かめ用（種類 {label_value}）")
    train_score = model.score(moon_features_train, moon_labels_train)
    test_score = model.score(moon_features_test, moon_labels_test)
    ax.set_title(f"k = {n_neighbors}（練習用 {train_score:.2f}、確かめ用 {test_score:.2f}）")
axes[0].legend(fontsize=7)
plt.show()
```

3つの図は、次のように読めます（青と橙の背景が、予想する種類です。点の色は、本当の種類です）。

- **k = 1**：境界が、点のまわりで入り組んでいます。すぐ近くの1個だけを見るので、相手の種類の中にまぎれ込んだ点（ノイズ）の周りに、その点専用の小さな島や出っ張りができます。練習用は `1.00` ですが、確かめ用は `0.83` に下がります。第7回「過学習と正則化」の**過学習**と同じ形です
- **k = 15**：境界がなめらかになり、確かめ用も `0.92` と、最も高い側にあります
- **k = 105**：練習用140個のうち、105個もの多数決をとるので、境界がほとんど1本のなめらかな線になり、混ざっている所を見分けられなくなります。練習用は `0.77`、確かめ用も `0.77` に下がります。**未学習**の形です

k を `1` から大きくしていくと、境界が細かい形からなめらかな形に変わっていきます。もう少し細かく、k を変えながら、練習用と確かめ用の正解率を並べます。

```python
print("k    練習用  確かめ用")   # 下の :<4 は、4文字分の幅で左に寄せて表示する指定
for n_neighbors in [1, 3, 5, 9, 15, 25, 45, 75, 105, 140]:
    model = KNeighborsClassifier(n_neighbors=n_neighbors).fit(moon_features_train, moon_labels_train)
    print(f"{n_neighbors:<4} {model.score(moon_features_train, moon_labels_train):.3f}   {model.score(moon_features_test, moon_labels_test):.3f}")
```

確かめ用の正解率は、k が `1` で `0.833`、`9` で `0.933`、`15` で `0.917`、`45` で `0.833`、`105` で `0.767` です。練習用は、`1.000`（k=1）から `0.771`（k=105）まで下がります。

練習用の正解率は、k が `1` のとき最も高く（自分自身が最も近いため）、k を大きくすると、おおむね下がります。確かめ用は、途中で高くなり、そのあとまた下がります。第7回「過学習と正則化」の「複雑さと誤差」の図と同じ形です。この場合、**k が小さいほどモデルは複雑で、k が大きいほど単純**です。

最後の `k = 140` は、練習用の全部（140個）で多数決をとるので、どの点にも同じ答え（練習用で多いほうの種類）を返します。そのため、正解率は、当てずっぽうに近い値になります。

ただし、確かめ用は60個しかないので、1個で約 `0.017` 動き、`k = 9` が最も良い、とは言い切れません。分け方を変えると、順位は変わるかもしれません。**どの k が良いかを選ぶ方法**は、第17回「交差検証とパラメータの調整」で扱います。この回では、k を変えたときの**傾向**を見ることが目的です。

### やってみよう

`make_moons` の `noise` を `0.1` に変えて（データの作り直しから）、k を `1` と `15` にして、確かめ用の正解率を比べてみましょう。点のばらつきが小さいと、k が `1` でも、あまり困らないかもしれません。

## 特徴量の大きさをそろえる

k 近傍法は、**距離だけ**で決めます。そのため、特徴量の大きさ（単位）がそろっていないと、困ったことが起きます。ワインのデータ（`load_wine`、イタリアのワイン178本の成分の測定値）で見ます。特徴量は13個で、ラベルはワインの品種（3種類）です。

```python
wine_data = load_wine()
wine_features = wine_data.data
wine_labels = wine_data.target

print(wine_features.shape)
# 特徴量ごとの、ばらつき（標準偏差）の大きさ
for name, spread in zip(wine_data.feature_names, wine_features.std(axis=0)):
    print(f"{name:<30} {spread:.2f}")
```

`(178, 13)` に続いて、13個の特徴量のばらつきが並びます。`magnesium` が `14.24`、`proline` が `314.02` で、ほかはどれも `3.33` 以下です。

`proline`（アミノ酸の一種の量）のばらつきは `314` ほどで、ほかの特徴量（`1` 前後、大きくても `14` ほど）より桁違いに大きいです。距離を測るとき、差を2乗して足すので、`proline` の差が距離のほとんどを決めてしまい、ほかの12個の特徴量は、ほぼ無視されます。

実際に、確かめ用の最初のワインと、練習用で最も近いワインを見て、どの特徴量の差が距離に効いているかを見ます。

```python
wine_features_train, wine_features_test, wine_labels_train, wine_labels_test = train_test_split(
    wine_features, wine_labels, test_size=0.3, random_state=0, stratify=wine_labels
)   # stratify=wine_labels は、品種の割合を練習用と確かめ用でそろえる指定

new_wine = wine_features_test[0]
squared_diff = (wine_features_train - new_wine) ** 2          # 練習用の全部との、特徴量ごとの差の2乗
nearest_wine = np.argmin(squared_diff.sum(axis=1))             # 距離がいちばん小さい練習用のワイン
share = squared_diff[nearest_wine] / squared_diff[nearest_wine].sum()   # 距離の2乗に占める割合

for name, value in zip(wine_data.feature_names, share):
    print(f"{name:<30} {value:.3f}")
```

最も近い練習用のワインとの距離の2乗のうち、`proline` の差が `0.998`、つまり99.8%を占めます。ほかの12個の特徴量は、合わせても0.2%です。距離が、ほぼ `proline` だけで決まっています。

そこで、各特徴量を**標準化**（平均が 0、ばらつきが 1 になるように変える）してから距離を測ります。第7回「過学習と正則化」で、Ridge の前に入れた `StandardScaler` と同じものを、同じように `make_pipeline` でつなぎます。標準化の平均とばらつきは、練習用だけから決まります。そのため、確かめ用の情報が練習のほうに混ざる事故（データの漏れ）が起きません。標準化以外のそろえ方は、第14回「データの前処理」で扱います。

```python
for n_neighbors in [1, 5, 15]:
    raw_model = KNeighborsClassifier(n_neighbors=n_neighbors)
    raw_model.fit(wine_features_train, wine_labels_train)

    scaled_model = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=n_neighbors))
    scaled_model.fit(wine_features_train, wine_labels_train)

    print(f"k={n_neighbors:<3} そのまま {raw_model.score(wine_features_test, wine_labels_test):.3f}   "
          f"標準化あり {scaled_model.score(wine_features_test, wine_labels_test):.3f}")
```

`k=1` は、そのままだと `0.722`、標準化ありで `1.000`、`k=5` は `0.722` と `0.963`、`k=15` は `0.667` と `0.981` です。

標準化をするだけで、確かめ用の正解率が大きく上がります（確かめ用は54本なので、1本で約 `0.019` 動きます。細かい差は、偶然かもしれません）。k 近傍法では、**標準化は、ほぼ必須の手順**と考えておくと安全です。ただし、すべての特徴量を同じ重みで見ることが正しいとは限りません。単位に意味があって、あえて大きさをそのまま使いたい場合もあります。

### やってみよう

標準化ありのモデルで、`scaled_model.predict(wine_features_test)` と `wine_labels_test` を並べて表示し、間違えた本数を数えてみましょう（`np.sum(予想 != 本当の種類)` で数えられます）。

## k 近傍法の回帰：近いものの平均

k 近傍法は、回帰にも使えます。種類を多数決する代わりに、近い k 個の**答えの平均**を予想にします（第4回「回帰」の、数を予想する問題です）。scikit-learn では `KNeighborsRegressor` です。

波の形（sin）に、ばらつきを加えたデータを、その場で作ります。特徴量は1つ（横の位置）、答えは波の高さです。

```python
rng = np.random.default_rng(0)
wave_position_train = rng.uniform(0, 6, 80)
wave_height_train = np.sin(wave_position_train) + rng.normal(0, 0.3, 80)   # 本当の波に、ばらつきを足す
wave_position_test = rng.uniform(0, 6, 40)
wave_height_test = np.sin(wave_position_test) + rng.normal(0, 0.3, 40)

# 特徴量は「1列の表」の形にする（reshape(-1, 1) は第4回「回帰」で使った書き方）
wave_features_train = wave_position_train.reshape(-1, 1)
wave_features_test = wave_position_test.reshape(-1, 1)
grid = np.linspace(0, 6, 300).reshape(-1, 1)   # 曲線を描くための、横の位置

fig, axes = plt.subplots(1, 3, figsize=(13, 3.8), sharey=True)
for ax, n_neighbors in zip(axes, [1, 10, 60]):
    reg_model = KNeighborsRegressor(n_neighbors=n_neighbors).fit(wave_features_train, wave_height_train)
    ax.scatter(wave_position_train, wave_height_train, color="gray", label="練習用")
    ax.plot(grid, np.sin(grid), color="tab:green", linestyle="--", label="本当の波")
    ax.plot(grid, reg_model.predict(grid), color="tab:red", label="予想")
    ax.set_title(f"k = {n_neighbors}")
    ax.set_xlabel("横の位置")
axes[0].set_ylabel("波の高さ")
axes[0].legend()
plt.show()
```

予想（赤い線）は、次のように読めます。

- **k = 1**：練習用の点のところを通る、階段のようにがたがたした線です。ばらつきまで追いかけています（過学習）
- **k = 10**：本当の波（緑の破線）に近い線です。ばらつきには振り回されていません
- **k = 60**：練習用80個のうち60個の平均をとるので、波の山と谷がつぶれてしまい、平らに近い線になります（未学習）

分類と同じ形です。誤差（RMSE。第4回「回帰」で出てきた、小さいほど良い数）を、練習用と確かめ用で並べます。

```python
def rmse(true_values, predicted_values):
    # RMSE：誤差の2乗の平均の平方根（小さいほど良い）
    return np.sqrt(np.mean((true_values - predicted_values) ** 2))

print("k     練習用  確かめ用")
for n_neighbors in [1, 3, 5, 10, 20, 40, 60]:
    reg_model = KNeighborsRegressor(n_neighbors=n_neighbors).fit(wave_features_train, wave_height_train)
    train_error = rmse(wave_height_train, reg_model.predict(wave_features_train))
    test_error = rmse(wave_height_test, reg_model.predict(wave_features_test))
    print(f"{n_neighbors:<5} {train_error:.3f}   {test_error:.3f}")
```

確かめ用の RMSE は、k が `1` で `0.376`、`10` で `0.334`、`20` で `0.333`、`40` で `0.390`、`60` で `0.632` です。

k が `1` のときの練習用の RMSE は `0.000` で、自分自身を答えにしているからです。確かめ用は、k が `10`〜`20` 付近で最も小さくなり、大きくなると増えます。

もう1つ、k 近傍法の回帰には、癖があります。**練習用のデータのある範囲の外側では、端の値のまま、横ばいになる**ことです。横の位置 `8`（練習用は `0` から `6` まで）の予想を、直線を当てはめる `LinearRegression`（第4回「回帰」）と比べます。

```python
reg_model = KNeighborsRegressor(n_neighbors=10).fit(wave_features_train, wave_height_train)
line_model = LinearRegression().fit(wave_features_train, wave_height_train)

print("横の位置 8 での予想（k 近傍法）：", reg_model.predict([[8.0]]).round(3))
print("横の位置 12 での予想（k 近傍法）：", reg_model.predict([[12.0]]).round(3))
print("横の位置 8 での予想（直線）　　：", line_model.predict([[8.0]]).round(3))
print("横の位置 12 での予想（直線）　　：", line_model.predict([[12.0]]).round(3))
```

k 近傍法は、`8` でも `12` でも `-0.505` で、同じ値です。直線は、`8` で `-1.657`、`12` で `-2.983` と、傾きを延ばしています。

k 近傍法は、範囲の外では端の近くの値をそのまま返すので、`8` でも `12` でも同じ値です。直線のほうは、範囲の外でも傾きを延ばしていきます。どちらが良いかは、データの性質で決まります。この波の例では、本当は `sin` なので、位置 8 で約 `0.989`、位置 12 で約 `-0.537` ですが、どちらの方法も、範囲の外ではあてになりません（位置 12 の `-0.505` は、たまたま近いだけです）。範囲の外の予想は、どの方法でも、慎重に扱います。

### やってみよう

`KNeighborsRegressor(n_neighbors=10, weights="distance")` に変えて、確かめ用の RMSE を出してみましょう。`weights="distance"` は、近い点ほど重く、遠い点ほど軽く扱って平均をとる指定です（ふつうの平均より、近い点を重視します）。

## 良い所と弱い所

ここまでのことを、整理します。k 近傍法の良い所は、次のとおりです。

- **考え方が単純**で、説明しやすい。「近い人たちの多数決」と言える
- **学習がほぼ要らない**。`fit` は、練習用のデータを覚えるだけで、速い
- 決定境界が曲がっていても、複雑な形でも、k や距離の測り方さえ合っていれば、扱える

一方で、弱い所もあります（どれも、場合によります。「いつもそうなる」とは限りません）。

- **予想が遅いことがある**：予想のたびに、練習用のデータとの距離を測るので、データが増えるほど、1回の予想にかかる時間が長くなりやすい
- **特徴量の大きさに左右される**：前の節のとおり、標準化が要る
- **特徴量が多いと、「近い」が意味を持ちにくくなる**：役に立たない特徴量が混ざると、距離がそれらの差に引きずられ、本当に似ている点が近くに来なくなる
- **k や距離の測り方を決める必要がある**：k は、大きすぎても小さすぎても良くない（前の節のとおり）

予想の時間は、データの数を増やして測ると見えます。データ10万件で、`fit` と、1000件の `predict` にかかる時間を測ります（`time` は Python に初めから入っている時間のライブラリで、`time.perf_counter()` は、いまの時刻を秒で返します。前後の差が、かかった秒数です）。

```python
import time

rng = np.random.default_rng(0)
big_features = rng.normal(size=(100000, 10))      # 10万件、特徴量10個
big_labels = (big_features[:, 0] > 0).astype(int)  # 最初の特徴量が正かどうか、を種類とする
queries = rng.normal(size=(1000, 10))              # 予想したい1000件

big_model = KNeighborsClassifier(n_neighbors=5)

start = time.perf_counter()
big_model.fit(big_features, big_labels)
print("fit にかかった秒数：", round(time.perf_counter() - start, 3))

start = time.perf_counter()
big_model.predict(queries)
print("predict（1000件）にかかった秒数：", round(time.perf_counter() - start, 3))
```

1回の実行の例では、`fit` が `0.03` 秒ほど、`predict` が `0.15` 秒ほどでした。

秒数は、環境によって変わります（上の数は、1回の実行の例です）。`fit` のほうが短く、`predict` のほうが長くなりやすいのは、学習に時間がかかるモデルが多いのと逆の形です。scikit-learn は、近い点を速く探すしくみ（`fit` で作る索引）も使うので、特徴量が少ないときは、この例のように速く動くことが多いですが、特徴量が増えるほど、その効果は弱くなります。

次に、「役に立たない特徴量が混ざる」影響を見ます。アヤメ（花びらとがくの4つの特徴量）に、**意味のないでたらめな列**を足して、k 近傍法の確かめ用の正解率を比べます。

```python
iris_data = load_iris()
iris_features = iris_data.data    # 4列
iris_labels = iris_data.target

print("でたらめな列の数  確かめ用の正解率")
for n_extra in [0, 5, 20, 50, 200]:
    noise_rng = np.random.default_rng(1)
    extra_columns = noise_rng.normal(0, 1, size=(150, n_extra))   # 種類と関係のない列
    features_with_noise = np.hstack([iris_features, extra_columns])   # 横につなぐ：4列 + でたらめな列
    f_train, f_test, l_train, l_test = train_test_split(
        features_with_noise, iris_labels, test_size=0.3, random_state=0, stratify=iris_labels
    )
    model = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=5))
    model.fit(f_train, l_train)
    print(f"{n_extra:<16} {model.score(f_test, l_test):.3f}")
```

でたらめな列が `0` 個のとき `0.978`、`5` 個で `0.822`、`20` 個で `0.756`、`50` 個で `0.689`、`200` 個で `0.489` です。

でたらめな列が増えるほど、正解率が下がります。役に立つ4列の差が、役に立たない列の差に埋もれて、近いものが近くに来なくなるためです（でたらめな列の作り方や分け方で、値は変わります。傾向を見る例です）。特徴量が多いときは、役に立つ特徴量を選んだり、特徴量の数を減らしたりすることが、助けになることがあります（関係する話題は、第10回「たくさんの列を少なくまとめる（次元削減）」や第14回「データの前処理」で扱います）。

## 実例：乳がんの検査データを、k 近傍法で分類する

実例として、乳がんの検査データ（`load_breast_cancer`、569件、特徴量は細胞の大きさや形に関する30個の測定値、ラベルは良性か悪性か）を、k 近傍法で分類します。第6回「分類の評価」でも使ったデータです。この回の復習として、標準化を入れて、k を変えます。

```python
cancer_data = load_breast_cancer()
cancer_features_train, cancer_features_test, cancer_labels_train, cancer_labels_test = train_test_split(
    cancer_data.data, cancer_data.target, test_size=0.25, random_state=0, stratify=cancer_data.target
)
print(cancer_features_train.shape, cancer_features_test.shape)

print("k    練習用  確かめ用（標準化あり）  確かめ用（標準化なし）")
for n_neighbors in [1, 3, 5, 9, 15, 25, 45]:
    scaled_model = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=n_neighbors))
    scaled_model.fit(cancer_features_train, cancer_labels_train)
    raw_model = KNeighborsClassifier(n_neighbors=n_neighbors).fit(cancer_features_train, cancer_labels_train)
    print(f"{n_neighbors:<4} {scaled_model.score(cancer_features_train, cancer_labels_train):.3f}   "
          f"{scaled_model.score(cancer_features_test, cancer_labels_test):.3f}                 "
          f"{raw_model.score(cancer_features_test, cancer_labels_test):.3f}")
```

`(426, 30) (143, 30)` に続いて表が出ます。標準化ありの確かめ用は、k が `1` から `45` までどれも `0.951` です。標準化なしは `0.902` から `0.923` までで、すべての k で低くなっています。練習用は、`1.000`（k=1）から `0.953`（k=45）まで、おおむね下がります。

読み取れることは、次のとおりです。

- 標準化あり（確かめ用は143件で、1件で約 `0.007` 動きます）は、どの k でも、確かめ用が `0.951` で、変わりません。標準化なしより、全部の k で高くなっています。練習用は、k が大きくなるとおおむね下がります（k が `1` の `1.000` は、自分自身を見つけるためです）
- この分け方では、確かめ用が、k によってほとんど動きません。差が小さいときに、1つの分け方で k を決めるのは危険なので、選び方は第17回「交差検証とパラメータの調整」で扱います

比較のために、同じ分け方で、ロジスティック回帰（標準化あり）の確かめ用の正解率を見ます。

```python
logistic_model = make_pipeline(StandardScaler(), LogisticRegression(max_iter=1000))
logistic_model.fit(cancer_features_train, cancer_labels_train)
print(round(logistic_model.score(cancer_features_test, cancer_labels_test), 3))
```

`0.958` と出ます。

この1回の分け方では、ロジスティック回帰（`0.958`）のほうが、k 近傍法（`0.951`）より、1件だけ多く当てています。どちらが良いと言うには、分け方を変えて何度も比べる必要があります（第17回「交差検証とパラメータの調整」）。「単純な方法で、十分に良い結果が出ることがある」ことと、「標準化を忘れると、結果が大きく変わる」ことが、この実例の要点です。

## 例題

### 問1（コードを少し変える）

次のコードは、アヤメの花びらの長さと幅の2つの特徴量で、k=5 の k 近傍法を学習し、練習用と確かめ用の正解率を表示します。動かしたあと、下の空のセルで、**k を 1 と 30 に変えた**ときの正解率を表示してください（k=5 では、練習用 `0.952`、確かめ用 `1.0` です。k=1 は練習用 `0.99`、確かめ用 `0.978`、k=30 は練習用 `0.943`、確かめ用 `0.978` になります）。

```python
iris_pair_features = load_iris().data[:, 2:]   # 花びらの長さと幅の2列
iris_pair_labels = load_iris().target
pair_f_train, pair_f_test, pair_l_train, pair_l_test = train_test_split(
    iris_pair_features, iris_pair_labels, test_size=0.3, random_state=0, stratify=iris_pair_labels
)

pair_model = KNeighborsClassifier(n_neighbors=5).fit(pair_f_train, pair_l_train)
print(round(pair_model.score(pair_f_train, pair_l_train), 3), round(pair_model.score(pair_f_test, pair_l_test), 3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。KNeighborsClassifier の n_neighbors を変えて、練習用と確かめ用の正解率を比べたいです。答えは言わずに、for 文でどう書けばよいかのヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、乳がんのデータで、**標準化をしない** k 近傍法（k=5）の確かめ用の正解率を表示します（`0.916` です）。下の空のセルで、`StandardScaler` と `make_pipeline` を使って、標準化を入れたときの確かめ用の正解率を表示してください（`0.951` になります）。練習用と確かめ用は、本文の `cancer_features_train` などを使います。

```python
plain_model = KNeighborsClassifier(n_neighbors=5).fit(cancer_features_train, cancer_labels_train)
print(round(plain_model.score(cancer_features_test, cancer_labels_test), 3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。make_pipeline で StandardScaler と KNeighborsClassifier をつないで、確かめ用の正解率を出したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問3（自分で書く）

本文の波のデータ（`wave_features_train`、`wave_height_train`、`wave_features_test`、`wave_height_test`）で、`KNeighborsRegressor` の k を `1`、`5`、`10`、`20` と変えて、確かめ用の RMSE を、それぞれ表示してください（本文の `rmse` を使います）。そのあと、最も小さくなった k を、コメントで1行書いてください（`0.376`、`0.349`、`0.334`、`0.333` になります）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。KNeighborsRegressor の k を変えながら、確かめ用の誤差を for 文で表示したいです。答えは言わずに、手順のヒントを 1 つだけください。」

### 問4（自分で書く）

本文の「距離を計算する」の手順を、関数にしてください。`knn_predict(train_features, train_labels, new_point, n_neighbors)` が、`new_point` の種類を、多数決で返す関数です。作ったら、本文の三日月データ（`moon_features_train` など）で、確かめ用の60個すべてに対して、k=5 の予想を出し、正解率を表示してください。`KNeighborsClassifier(n_neighbors=5)` の正解率（`0.883`）と、同じ値になるはずです。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。NumPy で、新しい点と練習用の全部の点との距離を測り、近い k 個の種類の多数決をとる関数を書きたいです。答えは言わずに、手順のヒントを 1 つだけください。」

## この回のポイント

- k 近傍法は、新しいデータの近くにある k 個の多数決（回帰なら平均）で予想する。`fit` は、練習用のデータを覚えるだけで、予想のたびに距離を測る
- k が小さいと、境界が入り組んで過学習になり、大きすぎると、境界がなめらかすぎて未学習になる。良い k の選び方は第17回「交差検証とパラメータの調整」で扱う
- 距離だけで決めるので、特徴量の大きさをそろえる（`StandardScaler` と `make_pipeline`）。そろえないと、数値の大きい特徴量だけで決まってしまう
- 学習は速いが、予想はデータが多いと遅くなりやすい。特徴量が多い、または役に立たない特徴量が混ざると、「近い」が意味を持ちにくくなることがある

## 解答

### 問1の解答

```python
for n_neighbors in [1, 30]:
    pair_model = KNeighborsClassifier(n_neighbors=n_neighbors).fit(pair_f_train, pair_l_train)
    print(n_neighbors, round(pair_model.score(pair_f_train, pair_l_train), 3), round(pair_model.score(pair_f_test, pair_l_test), 3))
```

出力は、`1 0.99 0.978` と `30 0.943 0.978` です。

k を大きくすると、練習用の正解率は下がる傾向です。確かめ用は、k=5 のとき `1.0` と最も高く、`1` や `30` では少し下がっていますが、確かめ用が45個で、1個で約 `0.022` 動くので、小さな差は偶然かもしれません。

### 問2の解答

```python
scaled_model = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=5))
scaled_model.fit(cancer_features_train, cancer_labels_train)
print(round(scaled_model.score(cancer_features_test, cancer_labels_test), 3))
```

確かめ用は `0.951` になり、標準化なしの `0.916` より上がります。乳がんのデータは、特徴量ごとに大きさが大きく違う（数百の列と、`0.1` 前後の列がある）ので、標準化が効きます（143件で、1件の差が約 `0.007` です）。

### 問3の解答

```python
for n_neighbors in [1, 5, 10, 20]:
    reg_model = KNeighborsRegressor(n_neighbors=n_neighbors).fit(wave_features_train, wave_height_train)
    print(n_neighbors, round(rmse(wave_height_test, reg_model.predict(wave_features_test)), 3))

# 確かめ用の RMSE が最も小さいのは k=20（k=10 とほぼ同じ）。k=1 はばらつきまで追いかけて大きい
```

確かめ用の RMSE は、`0.376`、`0.349`、`0.334`、`0.333` です。k=10 と k=20 は、ほとんど同じです。

### 問4の解答

```python
def knn_predict(train_features, train_labels, new_point, n_neighbors):
    # 練習用の全部との距離
    distances = np.sqrt(np.sum((train_features - new_point) ** 2, axis=1))
    # 近い順に上から k 個の番号
    nearest_index = np.argsort(distances)[:n_neighbors]
    # 多数決（いちばん多い種類を返す）
    votes = np.bincount(train_labels[nearest_index])
    return np.argmax(votes)

my_predictions = np.array([
    knn_predict(moon_features_train, moon_labels_train, point, 5) for point in moon_features_test
])
print(np.mean(my_predictions == moon_labels_test))   # 予想と本当の種類が一致した割合
```

`0.8833333333333333` と出ます。

`KNeighborsClassifier(n_neighbors=5)` の確かめ用の正解率と同じ値になります。`[… for point in moon_features_test]` は、確かめ用の点を1個ずつ取り出して予想し、結果をリストにする書き方です（教材1 第1部 第9回「ライブラリを使う」で見た `[… for _ in range(10)]` と同じ形です）。`np.mean(一致した True / False の並び)` は、一致した割合になります。

次の回：第9回「似たもの同士をまとめる（クラスタリング）」
