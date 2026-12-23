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

# 教材4「機械学習」第2回　機械学習とは

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/02_what_is_ml.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 機械学習が「データから規則を見つけること」だと説明でき、手で規則を書くプログラムとの違いが言える
- 教師あり学習（回帰・分類）、教師なし学習、強化学習の大まかな違いと、特徴量とラベルの意味が分かる
- データを練習用と確かめ用に分ける理由が分かり、scikit-learn の基本の流れ（作る、`fit`、`predict`、評価）を1回通して動かせる

## 先に済ませておく回

- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材4 第1回「この教材での AI の使い方」

## 機械学習とは：規則をデータから見つける

ふつうのプログラムでは、**規則を人が書きます**。例えば、摂氏（℃）を華氏（℉）に直す規則は、「摂氏に 1.8 をかけて、32 を足す」です。これを関数にして、動かしてみます（関数は教材1 第1部 第8回「関数」で習いました）。

```python
def celsius_to_fahrenheit(celsius):
    # 人が規則を知っていて、そのまま書く
    return celsius * 1.8 + 32

print(celsius_to_fahrenheit(25))
```

`77.0` と出ます。規則を知っている人が書いたので、答えが合います。

では、規則を**知らない**としたらどうでしょう。手元に「摂氏と華氏の組」のデータだけがあるとします。**機械学習は、そのようなデータから、規則のほうを見つけます**。scikit-learn の `LinearRegression`（データに直線を当てはめるモデル。詳しくは第4回「回帰」）に、データを渡してみます。

```python
import numpy as np
from sklearn.linear_model import LinearRegression

# 摂氏と華氏の組のデータ（規則は教えない）
celsius_data = np.array([[0], [10], [20], [30], [40]])   # 1列の表の形にする
fahrenheit_data = np.array([32, 50, 68, 86, 104])

rule = LinearRegression()
rule.fit(celsius_data, fahrenheit_data)   # データから規則を見つける

print(round(float(rule.coef_[0]), 2))     # 見つけた傾き
print(round(float(rule.intercept_), 2))   # 見つけた切片
print(rule.predict([[25]]))               # 摂氏 25 度の予想
```

傾きは `1.8`、切片は `32.0`、予想は `77.` 付近の数になります（最後の桁は、環境でわずかに違うことがあります）。人が書いた規則と同じものを、データだけから見つけられました。

ここで、いくつかの言葉を整理します。

- **モデル**：データから見つけた規則（ここでは、傾きと切片をもつ直線）。第1回でも出てきた言葉です
- **学習**（`fit`）：データを使って、モデルの中の数（ここでは傾きと切片）を決めること
- **予想**（`predict`）：学習したモデルに、新しい入力を渡して、答えを出させること

手で規則を書く方法は、規則が分かっているときには確実です。一方、「写真に写っているのが猫か犬か」「どんな人が商品を買いやすいか」のように、規則を言葉で書き下しにくい問題があります。そのようなときに、例になるデータをたくさん集めて、規則をデータから見つけさせるのが、機械学習の出番です。

### やってみよう

`rule.predict([[100]])` で、摂氏 100 度の予想を出してみましょう。人が書いた関数 `celsius_to_fahrenheit(100)` の答えと比べます（どちらも `212` 付近になります）。

## 機械学習の大まかな種類

機械学習は、どんなデータで何を学ぶかによって、大きく3つに分けて考えることが多いです。この回では区別だけを見て、中身は各回で学びます。

| 種類 | 何をするか | 例 | この教材で扱う回 |
| --- | --- | --- | --- |
| 教師あり学習：回帰 | 答えつきのデータから、**数**を予想する | 勉強時間から点数を予想する | 第4回「回帰」 |
| 教師あり学習：分類 | 答えつきのデータから、**グループ（種類）**を予想する | 花の寸法から種類を当てる | 第5回「分類」、第6回「分類の評価」、第8回「近いものの多数決（k 近傍法）」 |
| 教師なし学習 | 答えのないデータから、まとまりや構造を見つける | 似たお客さんをグループに分ける | 第9回「似たもの同士をまとめる（クラスタリング）」、第10回「たくさんの列を少なくまとめる（次元削減）」 |
| 強化学習 | 行動して、得点（報酬）が増える行動のしかたを探す | ゲームの遊び方を試行錯誤で身につける | 第22回「強化学習の入り口」 |

**教師あり**の「教師」は、データに付いている**正しい答え**のことです。答えつきのデータで練習して、答えのないデータに対する答えを予想します。**教師なし**は、そのような答えがないデータを使います。**強化学習**は、データの表があるのではなく、行動の結果として得られる得点を手がかりにする点が違います。

この教材の前半は、おもに教師あり学習（第4回、第5回など）から入ります。

## 特徴量とラベル

教師ありの機械学習では、データを2つの役割に分けます。

- **特徴量**：予想の手がかりにする数（入力）。摂氏と華氏の例では摂氏、上の表の回帰の例では勉強時間
- **ラベル**：予想したい答え（出力）。摂氏と華氏の例では華氏、上の表の回帰の例では点数

scikit-learn に入っている小さなデータセット「アヤメ」（花の種類のデータ）で、実際に見てみます。`load_iris` は、そのデータを読み込む関数です（ネットからは取らず、ライブラリに入っているものを使います）。

```python
from sklearn.datasets import load_iris

iris_data = load_iris()
features = iris_data.data     # 特徴量（花の寸法）
labels = iris_data.target     # ラベル（花の種類を 0, 1, 2 で表したもの）

print(features.shape)             # 150 行（花150本分）、4 列（寸法4つ）
print(iris_data.feature_names)    # 4つの寸法の名前
print(iris_data.target_names)      # ラベルの 0, 1, 2 が表す種類
print(features[:3])               # 最初の3本分の寸法
print(labels[:3])                 # その3本の種類
```

`(150, 4)` と出ます。花が150本あり、1本につき寸法が4つ（がくの長さと幅、花びらの長さと幅）です。この4つが特徴量で、種類を表す `labels` がラベルです。特徴量は2次元の表（行が1件のデータ、列が特徴量）、ラベルは1列の並びにする、というのが scikit-learn の約束です。第3回「データを眺める」で、データの中身を詳しく見ていきます。

### やってみよう

`labels` の中に、`0`、`1`、`2` がそれぞれ何個あるかを、`np.bincount(labels)` で数えてみましょう（各50個になります）。

## 練習用と確かめ用に分ける理由

学習したモデルが良いかどうかは、**学習に使っていないデータ**で確かめます。理由を、小さな実験で見てみましょう。

先に、「全部覚えてしまう」モデルを考えます。`KNeighborsClassifier(n_neighbors=1)` は、新しい花が来たら、手持ちのデータでいちばん似ている1本を探して、その種類をそのまま答えるモデルです（第8回「近いものの多数決（k 近傍法）」で扱います）。

```python
from sklearn.neighbors import KNeighborsClassifier

memorizer = KNeighborsClassifier(n_neighbors=1)
memorizer.fit(features, labels)           # 150本全部を使って学習

print(memorizer.score(features, labels))  # 同じ150本で確かめる（正解率）
```

`1.0`、つまり全部正解です。ところが、これは当たり前です。学習に使った花を渡されたら、いちばん似ているのは**その花自身**だからです。この点数は、「見たことのない花にも当たるか」を教えてくれません。

そこで、データを2つに分けます。

- **練習用**（訓練用データ）：`fit` で学習に使う
- **確かめ用**（テスト用データ）：学習には使わず、あとで点数をつけるのに使う

分けるのは `train_test_split` です。第1回で見たとおり、`random_state` を固定すると、毎回同じ分け方になります。

```python
from sklearn.model_selection import train_test_split

features_train, features_test, labels_train, labels_test = train_test_split(
    features, labels, test_size=0.25, random_state=0
)

print(features_train.shape)   # 練習用の特徴量
print(features_test.shape)    # 確かめ用の特徴量
```

`train_test_split` に特徴量とラベルを渡すと、練習用の特徴量、確かめ用の特徴量、練習用のラベル、確かめ用のラベルの4つが、この順に返ってきます。`test_size=0.25` は、確かめ用の割合です。150本の 25% は 37.5 本なので、切り上げた `38` 本が確かめ用、残りの `112` 本が練習用になります。練習用だけで学習して、確かめ用で点数をつけます。

```python
memorizer = KNeighborsClassifier(n_neighbors=1)
memorizer.fit(features_train, labels_train)   # 練習用だけで学習

print(memorizer.score(features_train, labels_train))   # 練習用での正解率
print(memorizer.score(features_test, labels_test))     # 確かめ用での正解率
```

練習用での正解率は `1.0` のままですが、確かめ用では `0.97` 付近（38本中37本正解）になります（分け方や scikit-learn の版で変わることがあります）。**確かめ用の点数のほうが、「初めて見るデータにどれだけ当たるか」の目安になります**。練習用では高い点数なのに確かめ用では点数が下がるモデルは、練習用のデータを覚えているだけかもしれません。この問題は、第7回「過学習と正則化」で詳しく扱います。

### やってみよう

`random_state=0` を `random_state=1` に変えて、分けて、学習して、確かめ用の正解率を見てみましょう。分け方で、点数が少し変わることが分かります。見終わったら `random_state=0` に戻して、分けるセルと学習のセルをもう一度動かしておきます（この後の実例と例題で、同じ分け方を使うためです）。

## scikit-learn の基本の流れ

scikit-learn のモデルは、種類が違っても、使い方の流れがほぼ同じです。

1. **作る**：モデルを作る（例：`LinearRegression()`）
2. **`fit`**：練習用データで学習する
3. **`predict`**：確かめ用の特徴量で、予想を出す
4. **評価**：予想を、確かめ用の本当の答えと比べて、点数にする

小さな例で、1回通します。勉強時間（特徴量）から試験の点数（ラベル）を予想します。データは、ここで作ります（乱数は固定します）。点数は「5 × 勉強時間 + 40」に、少しのばらつきを足したものです。

```python
rng = np.random.default_rng(0)
study_hours = rng.uniform(1, 10, size=(40, 1))   # 勉強時間（40人分、1列の表）
exam_points = 5 * study_hours[:, 0] + 40 + rng.normal(0, 5, size=40)   # ばらつき付きの点数

# 練習用と確かめ用に分ける
hours_train, hours_test, points_train, points_test = train_test_split(
    study_hours, exam_points, test_size=0.25, random_state=0
)
print(hours_train.shape, hours_test.shape)
```

`(30, 1) (10, 1)` と出ます。練習用が30人、確かめ用が10人です。次に、4つの手順を順に行います。

```python
# 1. 作る
points_model = LinearRegression()

# 2. fit：練習用で学習する
points_model.fit(hours_train, points_train)

# 3. predict：確かめ用の勉強時間から、点数を予想する
points_predicted = points_model.predict(hours_test)

# 4. 評価：予想と本当の点数の差を見る
print(np.round(points_predicted[:3], 1))   # 予想（最初の3人）
print(np.round(points_test[:3], 1))        # 本当の点数（最初の3人）
```

最初の3人の予想は `[77.5 48.6 64.6]`、本当の点数は `[83.9 44.1 61.]` です（乱数の使い方が変わる版では、数が違うことがあります）。予想は、本当の点数に近いものの、ぴったりではありません。データに、ばらつきを足してあるからです。

予想がどれくらい外れたかを、1つの数にまとめます。**平均絶対誤差**は、「予想と本当の点数の差（の大きさ）の、平均」です。小さいほど、予想が近いことを表します。

```python
from sklearn.metrics import mean_absolute_error

error_test = mean_absolute_error(points_test, points_predicted)
print(round(float(error_test), 1))
```

`4.7` 付近の数が出ます。確かめ用では、予想が平均して 5 点近く外れる、という意味です。データを作るときに足したばらつき（標準偏差 5 の乱数）は、勉強時間からは予想できないので、どんなに良い直線を見つけても、この程度の外れは残ります。

学習した直線の傾きと切片も、見てみましょう。

```python
print(round(float(points_model.coef_[0]), 1))     # 傾き
print(round(float(points_model.intercept_), 1))    # 切片
print(points_model.predict([[6]]))                 # 勉強時間 6 時間の予想
```

傾きは `5.0`、切片は `42.3` 付近で、データを作ったときの「5 × 勉強時間 + 40」に近い値です（切片は、ばらつきの影響で、40 から少しずれます）。勉強時間 6 時間の予想は `72.3` 付近です。

### やってみよう

練習用のほうでも平均絶対誤差を出してみましょう。`mean_absolute_error(points_train, points_model.predict(hours_train))` です。確かめ用と近い値（`4.5` 付近）になります。この直線は、練習用を覚えるほど複雑なモデルではないので、2つがあまり違わないのです。

## 実例：アヤメの種類を予想する（分類）

同じ4つの手順は、答えが「数」ではなく「種類」のとき（分類）にも使えます。アヤメのデータは、すでに練習用と確かめ用に分けてあります（`features_train` など）。モデルは `LogisticRegression` を使います（名前に「回帰」と付きますが、分類のためのモデルです。中の仕組みは第5回「分類」で扱うので、ここでは使い方の流れだけを見ます）。

```python
from sklearn.linear_model import LogisticRegression

# 1. 作る
flower_model = LogisticRegression(max_iter=1000)   # max_iter は、学習の繰り返しの上限

# 2. fit：練習用で学習する
flower_model.fit(features_train, labels_train)

# 3. predict：確かめ用の花の種類を予想する
labels_predicted = flower_model.predict(features_test)

# 4. 評価：正解率（予想が当たった割合）
print(labels_predicted[:5])    # 予想（最初の5本）
print(labels_test[:5])         # 本当の種類（最初の5本）
print(flower_model.score(features_test, labels_test))
```

`score` は、受け取った特徴量から自分で予想を出し、それを本当の種類と比べて、正解率を返します。そのため、渡すのは予想の `labels_predicted` ではなく、特徴量の `features_test` です。

最初の5本は、予想も本当の種類も `[2 1 0 2 0]` で一致し、正解率は `0.97` 付近（38本中37本正解）になります（分け方や scikit-learn の版で変わることがあります）。使うモデルを変えても、`fit` と `predict` と `score` の使い方が同じことに注目してください。**モデルを入れ替えやすい**のが、scikit-learn の特長です。

ただし、この点数は確かめ用の38本での結果です。確かめ用が少ないと、点数は分け方で変わりやすく、1本の違いで点数が動きます。どの測り方が良いかは、第6回「分類の評価」で学びます。

## 例題

### 問1（コードを少し変える）

本文の摂氏と華氏の例を、**ほかの規則**に変えます。次のコードは、長さを m（メートル）から cm（センチメートル）に直す規則を、データから見つけさせます。動かしたあと、下の空のセルで、データを `0.5 m`、`1.5 m`、`2.5 m`、`3.5 m` の4点（cm のほうも、それぞれ 100 倍の値）に変えて同じように学習し、2 m の予想を表示してください（`200` 付近になります）。

```python
meter_a = np.array([[1], [2], [3], [4]])
centimeter_a = np.array([100, 200, 300, 400])

length_a = LinearRegression()
length_a.fit(meter_a, centimeter_a)
print(length_a.predict([[2]]))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。scikit-learn の LinearRegression に別のデータを渡して、学習し直したいです。答えは言わずに、変える場所のヒントを 1 つだけください。」

### 問2（コードを少し変える）

本文のアヤメの分類で、確かめ用の割合を変えます。次のコードは、`test_size=0.25` で分けた結果の件数を表示します。動かしたあと、下の空のセルで、`test_size=0.2` に変えて分け、練習用と確かめ用の件数（特徴量の `shape`）を表示してください。`split_a` には、分けた4つが順に入っていて、`split_a[0]` が練習用の特徴量、`split_a[1]` が確かめ用の特徴量です（答えは `(120, 4)` と `(30, 4)` になります）。

```python
split_a = train_test_split(features, labels, test_size=0.25, random_state=0)
print(split_a[0].shape, split_a[1].shape)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。train_test_split で、確かめ用の割合を 20% にしたいです。答えは言わずに、どの引数を変えればよいかのヒントを 1 つだけください。」

### 問3（自分で書く）

本文の `LogisticRegression` の例を参考に、アヤメの分類を、`KNeighborsClassifier(n_neighbors=3)` で行ってください。分け方は本文の `features_train` などをそのまま使い、「作る、`fit`、`predict`、評価」の4つの手順を書いて、確かめ用の正解率を表示します。使うモデルを変えても、流れが同じことを確かめましょう。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。scikit-learn で KNeighborsClassifier を作って、練習用で fit し、確かめ用で正解率を出したいです。答えは言わずに、手順のヒントを 1 つだけください。」

### 問4（自分で書く）

本文の勉強時間と点数の例で、**学習したモデルを確かめ用で評価した数**と、**練習用で評価した数**を比べます。本文の `hours_train` などの分け方をそのまま使い、新しく `LinearRegression` を作って練習用で学習し、練習用と確かめ用の、それぞれの平均絶対誤差を表示してください。そのあと、コメントで、2つの数が近いか離れているか、それは何を意味するかを、自分の言葉で1〜2行書いてください（本文のデータでは、近い値になります）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。練習用と確かめ用で、予想の外れ具合を比べたいです。答えは言わずに、何と何を比べればよいかのヒントを 1 つだけください。」

## この回のポイント

- 機械学習は、データから規則（モデル）を見つけること。手で規則を書くプログラムは、規則を人が知っているときに向く
- 教師あり学習は、答え（ラベル）つきのデータから学ぶ。答えが数なら回帰、種類なら分類。答えがないデータを使うのが教師なし学習。得点を手がかりに行動を学ぶのが強化学習
- 予想の手がかりが特徴量、予想したい答えがラベル。特徴量は2次元の表、ラベルは1列にする
- 学習に使っていないデータ（確かめ用）で点数をつける。練習用での点数は、覚えただけでも高くなる
- scikit-learn の基本の流れは、作る、`fit`、`predict`、評価。モデルを変えても、流れは同じ

## 解答

### 問1の解答

```python
meter_b = np.array([[0.5], [1.5], [2.5], [3.5]])
centimeter_b = np.array([50, 150, 250, 350])

length_b = LinearRegression()
length_b.fit(meter_b, centimeter_b)
print(length_b.predict([[2]]))
```

`200.` 付近の数が出ます（最後の桁がわずかにずれることがあります）。データは「cm = 100 × m」にぴったり乗っているので、規則（傾き 100、切片 0）が、データから見つかります。規則は教えていないのに、データの組から見つけられることが、手で書くプログラムとの違いです。

### 問2の解答

```python
split_b = train_test_split(features, labels, test_size=0.2, random_state=0)
print(split_b[0].shape, split_b[1].shape)
```

`(120, 4) (30, 4)` と出ます。150本の 20% の30本が確かめ用、残りの120本が練習用です。`train_test_split` の戻り値は、練習用の特徴量、確かめ用の特徴量、練習用のラベル、確かめ用のラベルの順に並ぶので、`[0]` と `[1]` が特徴量です。

### 問3の解答

```python
# 1. 作る
knn_model = KNeighborsClassifier(n_neighbors=3)

# 2. fit
knn_model.fit(features_train, labels_train)

# 3. predict
knn_predicted = knn_model.predict(features_test)

# 4. 評価
print(knn_model.score(features_test, labels_test))
```

`0.97` 付近（38本中37本正解）になります（版で変わることがあります）。`LogisticRegression` のときと、`fit`、`predict`、`score` の使い方がそっくり同じです。使うモデルを入れ替えるだけで、いろいろな方法を比べられます。

### 問4の解答

```python
hours_model = LinearRegression()
hours_model.fit(hours_train, points_train)

error_train = mean_absolute_error(points_train, hours_model.predict(hours_train))
error_test = mean_absolute_error(points_test, hours_model.predict(hours_test))

print(round(float(error_train), 1))   # 4.5 付近
print(round(float(error_test), 1))    # 4.7 付近

# 2つの数は近い。直線のような単純なモデルは、練習用を覚えすぎないので、
# 練習用と確かめ用で、外れ方があまり変わらない。
```

練習用が `4.5` 付近、確かめ用が `4.7` 付近で、近い値です。単純な直線は、練習用のデータを覚えるほど柔軟ではないからです。もし、練習用の誤差がとても小さいのに確かめ用が大きく離れていたら、練習用を覚えすぎている疑いがあります（第7回「過学習と正則化」）。

次の回：第3回「データを眺める」
