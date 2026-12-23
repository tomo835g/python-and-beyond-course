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

# 教材4「機械学習」第14回　データの前処理

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/14_data_preprocessing.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 欠けた値を `SimpleImputer` で埋め、文字の列を `OneHotEncoder` で数に直し、数の列を大きさをそろえる、という前処理を、`ColumnTransformer` と `Pipeline` で1本の流れにまとめられる
- 前処理を練習用だけで `fit` する理由が、数で説明できる。`fit` を全データでやってしまう「データ漏れ」が、どんな場面で大きな見せかけの点数を生むか分かる
- 偏った数の列を、対数で直す方法と、標準化以外のそろえ方（`MinMaxScaler`、`RobustScaler`）を、使い分けられる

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

## 前処理とは

第3回「データを眺める」で、データには欠けた値や外れ値があることを見ました。第7回「過学習と正則化」と第8回「近いものの多数決（k 近傍法）」では、特徴量の大きさをそろえる**標準化**（`StandardScaler`）を、`make_pipeline` でモデルの前につなぎました。

モデルに渡す前に、データを使いやすい形に直すことを、**前処理**と言います。この回では、第7回と第8回の標準化の続きとして、次の3つを扱います。

- 欠けた値を、何かの値で埋める
- 「木造」「鉄骨」のような文字の列を、数に直す
- 偏った数の列や、外れ値のある列を、扱いやすくする

そのうえで、前処理を**どの順番で、どのデータを使って**やるか（データ漏れ）を、数で確かめます。標準化そのものの説明は、第7回と第8回に書いてあるので、ここでは繰り返しません。

まず、準備をします（`matplotlib-fontja` は、グラフの中で日本語を使うためで、数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

from sklearn.model_selection import train_test_split
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import OneHotEncoder, StandardScaler, MinMaxScaler, RobustScaler
from sklearn.compose import ColumnTransformer
from sklearn.pipeline import make_pipeline
from sklearn.linear_model import Ridge, LogisticRegression
from sklearn.feature_selection import SelectKBest, f_classif
from sklearn.metrics import mean_absolute_error
```

## 題材：賃貸の家賃データ

練習のために、300件の賃貸の部屋の、疑似データ（乱数で作った、架空のデータ）を使います。家賃（月、万円）を、広さ、駅からの徒歩（分）、築年数、構造、町の種類から予想します。広さ・徒歩・築年数は数の列、構造・町の種類は文字の列です。実際のデータらしく、徒歩と築年数には、わざと欠けた値を入れます。

```python
rng = np.random.default_rng(0)
n = 300

area = rng.normal(25, 7, n).clip(12, 60)          # 広さ（平方メートル）
walk = rng.gamma(3, 4, n).clip(1, 40)             # 駅から徒歩（分）
age = rng.uniform(0, 40, n)                       # 築年数（年）
structure = rng.choice(["木造", "鉄骨", "RC"], n, p=[0.3, 0.3, 0.4])      # 構造（RC は鉄筋コンクリート）
town = rng.choice(["駅前", "住宅街", "郊外"], n, p=[0.3, 0.4, 0.3])        # 町の種類

structure_bonus = {"木造": 0, "鉄骨": 0.6, "RC": 1.2}
town_bonus = {"駅前": 2.0, "住宅街": 0.8, "郊外": 0}
rent = (3 + 0.22 * area - 0.07 * walk - 0.05 * age
        + np.array([structure_bonus[s] for s in structure])
        + np.array([town_bonus[t] for t in town])
        + rng.normal(0, 0.5, n)).round(2)         # 家賃（万円）

rooms = pd.DataFrame({"area": area, "walk": walk, "age": age,
                      "structure": structure, "town": town, "rent": rent})

# 徒歩と築年数の、約12%を欠けた値（NaN）にする
rooms.loc[rng.random(n) < 0.12, "walk"] = np.nan
rooms.loc[rng.random(n) < 0.12, "age"] = np.nan

print(rooms.head())
print()
print(rooms.isna().sum())
```

`walk` は `37` 件、`age` は `36` 件が欠けています。`NaN` は、第3回「データを眺める」で見た、欠けた値を表す印です。

まず、分けます。第7回「過学習と正則化」でも見たとおり、**前処理より先に、練習用と確かめ用に分けます**（前処理の「やり方」を決めるのは、練習用だけにするためです）。

```python
features = rooms.drop(columns="rent")
target = rooms["rent"]

train_features, test_features, train_target, test_target = train_test_split(
    features, target, test_size=0.25, random_state=0
)

print(len(train_features), len(test_features))
print(train_features.isna().sum().to_dict())
print(test_features.isna().sum().to_dict())
```

練習用は `225` 件、確かめ用は `75` 件です。欠けた値は、練習用に `walk` が `25` 件・`age` が `28` 件、確かめ用に `walk` が `12` 件・`age` が `8` 件あります。

この回では、モデルを選ぶのではなく、前処理のやり方を見るのが目的なので、練習用と確かめ用の2つだけに分けます（選ぶ場面での3つの分け方は、第13回「通してやってみる」で見ました）。

## 欠けた値を扱う

欠けた値の扱い方には、大きく2つあります。

- **捨てる**：欠けた値のある行を、全部消す
- **埋める**：何か代わりの値（平均、中央値など）を入れる

捨てると、どうなるでしょうか。`dropna()` は、欠けた値のある行を捨てる操作です。

```python
print("全体：", len(rooms), "件 → 捨てたあと：", len(rooms.dropna()), "件")
print("練習用：", len(train_features), "件 → ", len(train_features.dropna()), "件")
print("確かめ用：", len(test_features), "件 → ", len(test_features.dropna()), "件")
```

300件が `231` 件に減ります（約4分の1が消えます）。練習用は `225` 件から `175` 件、確かめ用は `75` 件から `56` 件です。さらに困るのは、**使うときに**、徒歩や築年数が欠けた物件が来ても、予想できないことです。

そこで、埋めます。`SimpleImputer` は、欠けた値を、列ごとの中央値（または平均など）で埋める道具です。第7回や第8回の `StandardScaler` と同じく、`fit` で「何で埋めるか」を学び、`transform` で埋めます。

```python
number_columns = ["area", "walk", "age"]

imputer = SimpleImputer(strategy="median")
imputer.fit(train_features[number_columns])     # 練習用だけから、中央値を決める

print("埋める値：", imputer.statistics_.round(2))
print("練習用の中央値（pandas で確認）：", train_features[number_columns].median().round(2).values)

filled = imputer.transform(test_features[number_columns])   # 確かめ用を、練習用の中央値で埋める
print("確かめ用の、埋めたあとの欠けた値：", np.isnan(filled).sum())
```

埋める値は、`area` が `24.85`、`walk` が `10.84`、`age` が `19.89` です。pandas で求めた練習用の中央値と同じです。確かめ用の欠けた値も、**練習用の中央値**で埋まりました（確かめ用の中央値は使っていません）。

`strategy` には、`"mean"`（平均）、`"median"`（中央値）、`"most_frequent"`（いちばん多い値。文字の列にも使えます）などを指定します。第3回「データを眺める」で見たとおり、偏った列や外れ値のある列では、平均が外れた値に引っ張られます。そのため、埋める値には、中央値のほうが無難なことが多いです。

もう1つ、覚えておくと良いことがあります。**欠けていること自体が、手がかりになる**場合があります（たとえば、「築年数が不明」の物件は、古い物件が多い、など）。`add_indicator=True` を付けると、「欠けていたか」を表す列（欠けていたら `1`、そうでなければ `0`）が、右側に追加されます。

```python
imputer_flag = SimpleImputer(strategy="median", add_indicator=True)
filled_flag = imputer_flag.fit_transform(train_features[number_columns])

print(filled_flag.shape)        # 3列 + 「欠けていたか」の列
print(filled_flag[:3].round(2))
```

3列だった数の列が、`5` 列になりました（`walk` と `age` に、欠けた値があったので、その2列分が増えます）。この疑似データでは、欠けることと家賃は関係させていないので、効果はありません。実際のデータでは、欠け方に意味があることがあります。

### やってみよう

`SimpleImputer(strategy="median")` を `strategy="mean"` に変えて、`imputer.statistics_` が、どう変わるかを見てみましょう（`walk` は `11.93` になります）。見たら、元に戻しておきましょう。

## 文字の列を数にする

構造は「木造」「鉄骨」「RC」、町の種類は「駅前」「住宅街」「郊外」です。モデルは数しか扱えないので、数に直す必要があります。

ここで、`木造 = 0`、`鉄骨 = 1`、`RC = 2` のように、番号を付けるのは、よくない直し方です。第3回「データを眺める」で見たとおり、種類を表す番号は、**大小や平均に意味がありません**。番号を付けると、「鉄骨は、木造と RC のちょうど真ん中」のような、無い関係を、モデルに教えてしまいます。

そこで、**ワンホット表現**（one-hot encoding）を使います。種類ごとに列を作り、その種類なら `1`、そうでなければ `0` を入れる方法です。`OneHotEncoder` がそれをします。

```python
category_columns = ["structure", "town"]

encoder = OneHotEncoder(sparse_output=False)
encoder.fit(train_features[category_columns])      # 練習用で、どんな種類があるかを覚える

print(encoder.categories_)
encoded = encoder.transform(train_features[category_columns])

encoded_table = pd.DataFrame(encoded, columns=encoder.get_feature_names_out())
print(encoded_table.head())
print(encoded_table.sum(axis=1).unique())      # 1行につき、構造で1つ、町で1つの `1` があるので、合計は 2
```

2つの列が、構造の3種類と町の3種類で、合わせて `6` 列になりました。1行の合計は、どの行も `2.0`（構造で1つ、町で1つ）です。`sparse_output=False` は、結果を、ふつうの表の形で返す指定です（指定しないと、`0` を省いた、省スペースの形で返ります）。

もう1つ大事なのが、`handle_unknown="ignore"` です。**練習用に無かった種類**が、あとで来たらどうなるでしょうか。

```python
new_room = pd.DataFrame({"structure": ["木造"], "town": ["離島"]})   # 「離島」は練習用に無い

lenient_encoder = OneHotEncoder(sparse_output=False, handle_unknown="ignore")
lenient_encoder.fit(train_features[category_columns])
print(lenient_encoder.transform(new_room))
```

`"ignore"` を付けると、知らない種類は、町の3つの列がすべて `0` になるだけで、エラーになりません（付けないと、エラーで止まります）。実際に使うときは、新しい種類が来ることがあるので、付けておくと安全です。

## 数の列：標準化以外のそろえ方、偏りの直し方

数の列のそろえ方は、標準化だけではありません。外れ値が1つあるだけの、小さな例で、3つを比べます。

```python
values = np.array([10, 12, 11, 13, 9, 200.]).reshape(-1, 1)    # 最後の 200 が外れ値

for scaler in [StandardScaler(), MinMaxScaler(), RobustScaler()]:
    print(type(scaler).__name__, scaler.fit_transform(values).ravel().round(2))
```

- `StandardScaler`（標準化）：平均を引いて、ばらつきで割る。外れ値の `200` が平均とばらつきを大きく動かすので、ふつうの5つが `-0.48` から `-0.42` あたりに、ほとんど同じ値になってしまいます
- `MinMaxScaler`：最小を `0`、最大を `1` にする。ふつうの5つが、`0` から `0.02` の間に押しつぶされます
- `RobustScaler`：中央値を引いて、4分の1と4分の3の位置の差（第3回の箱ひげ図の「箱」の幅）で割る。ふつうの5つが `-1` から `0.6` に広がり、外れ値は `75.4` と大きいまま、はっきり目立ちます

外れ値があるときは、`RobustScaler` が、ふつうの値の違いを残しやすいです。外れ値が無いときは、どれを使っても、大きな違いは出ないことが多いです。「`MinMaxScaler` は 0 から 1 に収まる」ことが大事な場面（値の範囲が決まっていてほしいとき）もあります。

次は、**偏った列**です。第3回「データを眺める」では、購入額のように、右に長く尾を引く偏りを見ました。このような列は、**対数**（値が10倍になるごとに、同じ幅ずつ増える数。第6回「分類の評価」の対数の目盛りと同じ考え方）を取ると、大きな値ほど強く縮むので、偏りが和らぎます。`np.log1p(x)` は、`log(1 + x)` を計算します（`x` が `0` でも使えます）。

```python
rng_skew = np.random.default_rng(0)
purchase = rng_skew.lognormal(3, 1, 500) * 100     # 購入額（円）の疑似データ。右に長く尾を引く

print("平均：", round(purchase.mean()), " 中央値：", round(np.median(purchase)))
print("偏り（歪度）：", round(pd.Series(purchase).skew(), 2), "→ 対数を取ったあと：", round(pd.Series(np.log1p(purchase)).skew(), 2))

fig, axes = plt.subplots(1, 2, figsize=(9, 3.2))
axes[0].hist(purchase, bins=40)
axes[0].set_title("そのまま")
axes[0].set_xlabel("購入額（円）")
axes[1].hist(np.log1p(purchase), bins=40)
axes[1].set_title("対数を取ったあと")
axes[1].set_xlabel("log(1 + 購入額)")
for ax in axes:
    ax.set_ylabel("件数")
plt.tight_layout()
plt.show()
```

平均 `3210` 円に対して、中央値は `1910` 円で、平均が大きく引っ張られています。**歪度**（わいど。左右の偏りの大きさを表す数。`0` に近いほど左右対称、大きな正の数なら右に尾を引く）は `4.22` から `-0.16` になり、`0` に近づき、図の形も、左右に近い山になりました。

注意が2つあります。対数は、**`0` や負の数があるとそのままは使えません**（`log1p` は `0` までは使えます）。また、対数を取ると、数の意味が変わるので、結果を読むときは、元の単位に戻して考える必要があります（`np.expm1` で戻せます）。偏りを直すかどうかは、使うモデルと目的で決めます。

### やってみよう

`values` の `200.` を `20.` に変えて、3つのそろえ方の結果を比べてみましょう。外れ値が小さくなると、`StandardScaler` と `MinMaxScaler` でも、ふつうの5つが押しつぶされにくくなります（`MinMaxScaler` では `0` から `0.36` に広がります）。見たら、元に戻しておきましょう。

## 前処理を1本の流れにまとめる

ここまでの前処理（欠けた値を埋める、数の列をそろえる、文字の列を数にする）を、列の種類ごとに違う処理をする形で、1つにまとめます。使うのは、次の2つです。

- `ColumnTransformer`：列ごとに、別々の前処理を割り当てる。「この列には、この処理」を並べて書く
- `make_pipeline`（`Pipeline`）：処理を、順番につなぐ。第7回「過学習と正則化」で `StandardScaler` と `Ridge` をつないだのと同じ

数の列には「中央値で埋める → 標準化」を、文字の列には「ワンホット」を割り当て、最後に `Ridge`（第7回）をつなぎます。

```python
number_steps = make_pipeline(SimpleImputer(strategy="median"), StandardScaler())

preprocess = ColumnTransformer([
    ("number", number_steps, number_columns),
    ("category", OneHotEncoder(handle_unknown="ignore"), category_columns),
])

model = make_pipeline(preprocess, Ridge(alpha=1.0))
model.fit(train_features, train_target)      # 前処理も、モデルも、練習用だけで学習する

pred = model.predict(test_features)
print("確かめ用の平均絶対誤差（万円）：", round(mean_absolute_error(test_target, pred), 3))
print("確かめ用の決定係数：", round(model.score(test_features, test_target), 3))
```

`ColumnTransformer` の中の `("number", ..., number_columns)` は、「`number` という名前で、`number_columns` の列に、この処理を割り当てる」という意味です。平均絶対誤差は `0.486`（万円、約4900円）、決定係数は `0.92` です。

`model.fit(train_features, train_target)` を1回呼ぶだけで、練習用だけから、中央値、標準化の平均とばらつき、種類の一覧、`Ridge` の係数が、全部決まります。`model.predict(test_features)` では、決まったものを使って、確かめ用が自動で変えられます。欠けた値が混ざった表を、そのまま渡せます。

前処理が、どんな列を作ったかも、見られます。

```python
print(model[0].get_feature_names_out())    # model[0] は、つないだ流れの最初（前処理）
print(model[-1].coef_.round(2))            # model[-1] は、最後（Ridge）
```

数の3列と、ワンホットの6列で、`9` 列です。`area` の係数が `1.45` で、広いほど家賃が高く、`walk`（`-0.42`）と `age`（`-0.5`）は、大きいほど安くなります。町の種類では、`town_駅前` が `1.0` で最も高く、`town_郊外` が `-0.75` で最も低くなっています。数の列は標準化してあるので、数の列どうしの係数は、大きさを比べられます。

前処理を、捨てる方法と比べます。欠けた行を捨てて学習した場合と、埋めて学習した場合を、**欠けた値の無い確かめ用の56件**で、同じ条件で比べます。

```python
complete_train = train_features.dropna()          # 欠けた値のある行を捨てる
complete_test = test_features.dropna()

drop_model = make_pipeline(
    ColumnTransformer([
        ("number", StandardScaler(), number_columns),
        ("category", OneHotEncoder(handle_unknown="ignore"), category_columns),
    ]),
    Ridge(alpha=1.0),
)
drop_model.fit(complete_train, train_target[complete_train.index])

print("捨てて学習（練習用", len(complete_train), "件）：",
      round(mean_absolute_error(test_target[complete_test.index], drop_model.predict(complete_test)), 3))
print("埋めて学習（練習用", len(train_features), "件）：",
      round(mean_absolute_error(test_target[complete_test.index], model.predict(complete_test)), 3))
```

誤差は、捨てた場合が `0.442`、埋めた場合が `0.434` で、ほとんど変わりません。確かめ用が56件と少ないので、この差は、偶然かもしれません。捨てる方法は、**欠けた値のある物件を予想できない**（確かめ用の75件のうち、予想できたのは56件）という、はっきりした弱点があります。埋める方法は、75件全部を予想できます。

## データ漏れ：前処理を、どのデータで学ぶか

ここが、この回の中心です。**前処理の `fit` は、練習用だけでやる**、というのが原則でした。破ると、何が起きるでしょうか。2つの例で、数で確かめます。

### 例1：標準化と欠けた値の埋め方を、全データでやる

まず、家賃のデータで、前処理を**全データで `fit`** してしまう、悪い手順を作ります。

```python
# 悪い手順：確かめ用も含めた全データで、前処理の fit をしてしまう
leaky_preprocess = ColumnTransformer([
    ("number", make_pipeline(SimpleImputer(strategy="median"), StandardScaler()), number_columns),
    ("category", OneHotEncoder(handle_unknown="ignore"), category_columns),
])
leaky_preprocess.fit(features)                              # features には確かめ用も入っている

leaky_train = leaky_preprocess.transform(train_features)
leaky_test = leaky_preprocess.transform(test_features)

leaky_ridge = Ridge(alpha=1.0).fit(leaky_train, train_target)
print("悪い手順（全データで前処理）：", round(mean_absolute_error(test_target, leaky_ridge.predict(leaky_test)), 4))
print("正しい手順（練習用だけで前処理）：", round(mean_absolute_error(test_target, model.predict(test_features)), 4))
```

悪い手順は `0.488`、正しい手順は `0.4855` です。ほとんど同じで、悪い手順のほうが良く見える、ということもありません。この題材では、練習用と確かめ用が同じ作り方の乱数で、確かめ用の情報は、中央値・平均・ばらつきを少し動かすだけなので、差がほとんど出ません。正解を見ない前処理（埋める、そろえる）では、このように差が小さいことがよくあります。

「差が出ないなら、全データでやっても良いのでは」と思うかもしれません。そう考えないでください。**この例で差が小さかったことは、「漏れても大丈夫」という意味ではありません**。外れ値が確かめ用にだけ入っている場合などは、差が出ることがあります。そして、差が出るかどうかは、前もっては分かりません。さらに、この手順だと、**確かめ用が「初めて見るデータ」ではなくなり、「確かめ用の点数が、本当に使うときの点数に近い」という保証が無くなります**。使うときは、新しいデータの情報を、前処理に使えないからです。練習用だけで `fit` しておけば、この心配はいりません。

### 例2：ラベルを使う前処理を、全データでやる

前処理が、**正解（ラベル）を見る**ものだと、漏れは、はっきり現れます。`SelectKBest` は、正解との関係が強い列を、上から `k` 個だけ選ぶ道具です（`f_classif` は、関係の強さを測る方法の名前です）。次の疑似データで試します。100行で、特徴量は1000列、すべて**乱数だけ**で作り、正解（`0` か `1`）も乱数です。つまり、**本当は、何も予想できないデータ**です。

```python
rng_noise = np.random.default_rng(0)
noise_features = rng_noise.normal(size=(100, 1000))
noise_labels = rng_noise.integers(0, 2, 100)

# 悪い手順：全データで、正解と関係が強そうな10列を選んでから、分ける
selector = SelectKBest(f_classif, k=10).fit(noise_features, noise_labels)
selected = selector.transform(noise_features)

x_train, x_test, y_train, y_test = train_test_split(selected, noise_labels, test_size=0.3, random_state=0)
bad_model = LogisticRegression().fit(x_train, y_train)
print("悪い手順の確かめ用の正解率：", round(bad_model.score(x_test, y_test), 3))
```

確かめ用の正解率は `0.8` です。乱数だけのデータで、80% 当たるように見えます。でも、これは**錯覚**です。

列を選ぶときに、確かめ用の正解を見てしまっているので、確かめ用でも「当たりやすい列」を選んでしまっています。1000列もあれば、**偶然、正解と関係がありそうに見える列**が、いくつもあります。それを、確かめ用も含めて選ぶと、確かめ用にも効く列が選ばれます。

正しい手順では、`make_pipeline` でつなぎます。列を選ぶ `fit` も、練習用だけで行われます。

```python
x_train, x_test, y_train, y_test = train_test_split(noise_features, noise_labels, test_size=0.3, random_state=0)

good_model = make_pipeline(SelectKBest(f_classif, k=10), LogisticRegression())
good_model.fit(x_train, y_train)
print("正しい手順の確かめ用の正解率：", round(good_model.score(x_test, y_test), 3))
```

確かめ用の正解率は `0.633` です。それでも `0.5` より高いのは、確かめ用が30件しかなく、偶然に大きく振れるためです。分け方を20通りに変えて、平均を取ってみます。

```python
bad_scores = []
good_scores = []
for seed in range(20):
    x_train, x_test, y_train, y_test = train_test_split(selected, noise_labels, test_size=0.3, random_state=seed)
    bad_scores.append(LogisticRegression().fit(x_train, y_train).score(x_test, y_test))

    x_train, x_test, y_train, y_test = train_test_split(noise_features, noise_labels, test_size=0.3, random_state=seed)
    good_scores.append(make_pipeline(SelectKBest(f_classif, k=10), LogisticRegression()).fit(x_train, y_train).score(x_test, y_test))

print("悪い手順の平均：", round(np.mean(bad_scores), 3))
print("正しい手順の平均：", round(np.mean(good_scores), 3))
print("正しい手順の20回の最小と最大：", round(min(good_scores), 3), round(max(good_scores), 3))
```

平均は、悪い手順が `0.772`、正しい手順が `0.572` です。乱数だけのデータなので、本当の力は `0.5`（当てずっぽう）のはずです。正しい手順は `0.5` に近づきました（同じ100行の分け方を変えただけで、確かめ用も30件と小さく、20回の値は `0.4` から `0.767` まで散らばるので、`0.572` が `0.5` より少し高いのは、偶然で説明できる程度です）。悪い手順は、**予想できないデータで、予想できるように見える**、という、誤った結論を作ります。

### 漏れを防ぐ決まり

- 前処理の `fit`（欠けた値を埋める値、標準化の平均、種類の一覧、選ぶ列、など）は、練習用だけでやる
- 分けるのは、前処理より先
- `Pipeline` でつなぐと、`fit` は練習用だけ、`predict` では、決まったものを確かめ用に当てるだけ、になる。意識しなくても漏れない
- 確かめ用で、前処理やモデルを選び直さない（第13回「通してやってみる」）

なお、前処理の `fit` を練習用だけでやるという決まりは、**練習用と確かめ用が、同じ分布から来ている**という前提の上に立っています。使うときのデータが、練習用と大きく違う場合は、前処理（や、モデル）が合わなくなります。その見分け方は、この回では扱いません。

## 実例：新しい物件の家賃を予想する

完成した流れ（`model`）を、実際に使う場面で試します。不動産の担当者が、新しく入ってきた3件の物件の家賃を、予想したいとします。3件目には、築年数が書かれておらず、町の種類も、練習用に無いものです。

```python
new_rooms = pd.DataFrame({
    "area": [30.0, 22.0, 40.0],
    "walk": [5.0, np.nan, 12.0],
    "age": [3.0, 25.0, np.nan],
    "structure": ["RC", "木造", "鉄骨"],
    "town": ["駅前", "郊外", "離島"],
})

new_pred = model.predict(new_rooms)
print(pd.DataFrame({"予想した家賃（万円）": new_pred.round(2)}, index=["1件目", "2件目", "3件目"]))
```

3件とも、エラーなく予想が出ます。`2件目` の徒歩の欠けた値は、練習用の中央値で埋められ、`3件目` の築年数の欠けた値も、同じです。`3件目` の「離島」は、ワンホットの町の3つの列が、すべて `0` になるだけで、予想は続きます。

ただし、言い過ぎないようにします。`3件目` の予想は、**練習用に無かった種類を、「町の種類についての情報が無い」物件として予想**したものです。この予想は、信頼できる程度が低く、本当に使うなら、「練習用に無い種類が来た」ことを、別に知らせる仕組みが要ります。前処理を1本の流れにしておくと、このような予想も、止まらずに出てしまうので、**出た数を、そのまま信じない**ことが大事です。

## 例題

### 問1（コードを少し変える）

次のコードは、欠けた値を中央値で埋めたモデルの、確かめ用の平均絶対誤差を表示します（`0.486` です）。動かしたあと、下の空のセルで、`strategy="mean"`（平均で埋める）に変えて、同じ誤差を表示し、2つを比べてみましょう。

```python
median_model = make_pipeline(
    ColumnTransformer([
        ("number", make_pipeline(SimpleImputer(strategy="median"), StandardScaler()), number_columns),
        ("category", OneHotEncoder(handle_unknown="ignore"), category_columns),
    ]),
    Ridge(alpha=1.0),
)
median_model.fit(train_features, train_target)
print(round(mean_absolute_error(test_target, median_model.predict(test_features)), 3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。SimpleImputer の strategy を median から mean に変えたモデルを作り、確かめ用の平均絶対誤差を出して、元と比べたいです。答えは言わずに、ヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、数の列を `StandardScaler` だけでそろえます（欠けた値は、先に中央値で埋めています）。動かしたあと、下の空のセルで、`StandardScaler()` を `RobustScaler()` に変えて、変換後の最初の3行を表示し、2つを比べてみましょう。

```python
filled_numbers = SimpleImputer(strategy="median").fit(train_features[number_columns]).transform(train_features[number_columns])
standard_numbers = StandardScaler().fit_transform(filled_numbers)
print(standard_numbers[:3].round(2))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。StandardScaler を RobustScaler に変えて、同じ数の列の最初の3行を表示したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問3（自分で書く）

次のコードは、乱数だけのデータ（100行、500列。正解も乱数）で、**列を選んでから分ける**悪い手順をしています。動かすと、確かめ用の正解率が、`0.7` と、当てずっぽう（`0.5`）より高く見えます。下の空のセルで、**分けてから、`make_pipeline` で列を選ぶ**正しい手順に書き直し、確かめ用の正解率を表示してください。

```python
rng_q = np.random.default_rng(1)
q_features = rng_q.normal(size=(100, 500))
q_labels = rng_q.integers(0, 2, 100)

q_selected = SelectKBest(f_classif, k=10).fit_transform(q_features, q_labels)     # 悪い手順
q_x_train, q_x_test, q_y_train, q_y_test = train_test_split(q_selected, q_labels, test_size=0.3, random_state=0)
print(round(LogisticRegression().fit(q_x_train, q_y_train).score(q_x_test, q_y_test), 3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。SelectKBest で列を選んでから train_test_split で分けるコードを、先に分けて、make_pipeline で SelectKBest と LogisticRegression をつなぐ形に直したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問4（自分で書く）

次の小さな表で、数の列（`size`、`distance`）を `MinMaxScaler` でそろえ、文字の列（`type`）を `OneHotEncoder` で数にして、`ColumnTransformer` で1つにまとめてください。変換後の表の形（行数と列数）と、列の名前（`get_feature_names_out()`）を表示してください。

```python
small_table = pd.DataFrame({
    "size": [20, 35, 28, 50, 15],
    "distance": [5, 12, 3, 20, 8],
    "type": ["A", "B", "A", "C", "B"],
})
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。ColumnTransformer で、数の列に MinMaxScaler、文字の列に OneHotEncoder を割り当てて、変換後の形と列の名前を表示したいです。答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- 前処理は、欠けた値を埋める（`SimpleImputer`）、文字の列を数にする（`OneHotEncoder`。番号を付けるのではなく、種類ごとの列にする）、数の大きさをそろえる（`StandardScaler`、`MinMaxScaler`、`RobustScaler`）、偏りを直す（対数）、の組み合わせ。外れ値があるときは、中央値や `RobustScaler` が無難
- `ColumnTransformer` で列ごとに別の処理を割り当て、`make_pipeline` でモデルまでつなぐと、`fit` は練習用だけ、確かめ用や新しいデータには、決まった処理を当てるだけになる
- 前処理の `fit` を全データでやるのは、データ漏れ。特に、正解を見る前処理（列を選ぶなど）を全データでやると、予想できないデータでも、予想できたように見える
- 分けるのは前処理より先。前処理も、練習用だけで学ぶ。Pipeline でつなげば、意識しなくても守れる。新しいデータの予想が、エラーなく出ても、そのまま信じない

## 解答

### 問1の解答

```python
mean_model = make_pipeline(
    ColumnTransformer([
        ("number", make_pipeline(SimpleImputer(strategy="mean"), StandardScaler()), number_columns),
        ("category", OneHotEncoder(handle_unknown="ignore"), category_columns),
    ]),
    Ridge(alpha=1.0),
)
mean_model.fit(train_features, train_target)
print(round(mean_absolute_error(test_target, mean_model.predict(test_features)), 3))
```

出力は `0.484` で、中央値のとき（`0.486`）と、ほとんど変わりません。埋める値が、あまり違わないためです。`age` は、平均（`19.34`）と中央値（`19.89`）が近い値です。`walk` は右に少し偏っていて、平均（`11.93`）が中央値（`10.84`）より大きいですが、違いは約1分です。このデータの家賃は、徒歩1分で約 0.07 万円しか変わらず、`walk` を埋めるのも、確かめ用75件のうち12件だけです。偏りがもっと大きい列では、差が出ることがあります。

### 問2の解答

```python
robust_numbers = RobustScaler().fit_transform(filled_numbers)
print(robust_numbers[:3].round(2))
```

最初の3行は、`StandardScaler` では `[[ 2.47  0.44 -1.23] [-0.14 -0.59  0.69] [-0.62 -0.84  1.6 ]]`、`RobustScaler` では `[[ 1.7  0.53 -0.81] [-0.08 -0.38  0.41] [-0.4  -0.59  0.98]]` です。列の中での大小の順は同じで、値の大きさが違います。違うのは、引く数と割る数です。`StandardScaler` は、平均を引いて標準偏差で割ります。`RobustScaler` は、中央値を引いて、4分の1と4分の3の位置の差で割ります。この題材では、割る数は `RobustScaler` のほうが大きいので、多くの値が `0` に近くなりました（1行目の `walk` が `0.44` から `0.53` に増えたのは、引く数の中央値が、平均より小さいためです）。極端な外れ値の無い題材なので、どちらを使っても、モデルの結果は大きくは変わりません。

### 問3の解答

```python
q_x_train, q_x_test, q_y_train, q_y_test = train_test_split(q_features, q_labels, test_size=0.3, random_state=0)

q_model = make_pipeline(SelectKBest(f_classif, k=10), LogisticRegression())
q_model.fit(q_x_train, q_y_train)
print(round(q_model.score(q_x_test, q_y_test), 3))
```

出力は `0.633` です。悪い手順の `0.7` から下がりました。本当は、予想できないデータなので、どちらも、本当の力は `0.5` 付近です。確かめ用が30件なので、1件で約 `0.033` 動き、1回の値は大きく揺れます。大事なのは、値の高い低いではなく、**列を選ぶ `fit` を、練習用だけでやる**ことです。

### 問4の解答

```python
small_transformer = ColumnTransformer([
    ("number", MinMaxScaler(), ["size", "distance"]),
    ("category", OneHotEncoder(), ["type"]),
])
small_result = small_transformer.fit_transform(small_table)

print(small_result.shape)
print(small_transformer.get_feature_names_out())
print(small_result.round(2))
```

形は `(5, 5)` です。数の2列と、`type` の3種類（`A`、`B`、`C`）の列で、`5` 列になります。列の名前は `number__size`、`number__distance`、`category__type_A`、`category__type_B`、`category__type_C` です。`size` は、最小の `15` が `0`、最大の `50` が `1` になります。（ここでは、動きを見るために、表全体で `fit_transform` をしました。実際に、モデルの学習に使うときは、練習用だけで `fit` します。）

次の回：第15回「決定木とランダムフォレスト」
