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

# 教材4「機械学習」第7回　過学習と正則化

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/07_overfitting.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 過学習（練習用では良いのに確かめ用で悪い）と未学習（練習用でも当てはまらない）の違いを、モデルの複雑さと、練習用・確かめ用の誤差の図で説明できる
- データを増やすと過学習が減ることがある、と図で確かめられる
- Ridge と Lasso で係数に罰を足す考え方が分かり、alpha を変えたときの係数と確かめ用の誤差の変化を読める。標準化（StandardScaler）を先に入れる理由も言える

## 先に済ませておく回

- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材4 第2回「機械学習とは」
- 教材4 第4回「回帰」
- 教材4 第5回「分類」

## 過学習と未学習：練習用に合わせすぎる、合わなさすぎる

第2回「機械学習とは」で、データを練習用と確かめ用に分ける理由を見ました。第4回「回帰」では、多項式の次数を 12 にすると、練習用の誤差は小さいのに、確かめ用の誤差が大きくなる例を見ました。そこでは、このように練習用に合わせすぎることを**過学習**と呼び、その抑え方はこの回で扱う、としていました。この回では、過学習がなぜ起きるか、どう減らすかを扱います。

まず、言葉を整理します。

- **過学習**：練習用のデータに合わせすぎて、練習用では誤差が小さいのに、初めて見るデータ（確かめ用）では誤差が大きくなること。練習用の「ばらつき（ノイズ）」まで覚えてしまった状態です
- **未学習**：モデルが単純すぎて、練習用のデータにもうまく当てはまらないこと。練習用でも確かめ用でも、誤差が大きくなります。第4回「回帰」の1次（直線）が、波の形のデータに対して、この状態でした

この回では、「練習用でどれだけ当たったか」よりも、**確かめ用でどれだけ当たったか**を見ます。まず、準備をします（`matplotlib-fontja` は、グラフの中で日本語を使うためで、数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

from sklearn.linear_model import LinearRegression, Ridge, Lasso, LogisticRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error
from sklearn.preprocessing import PolynomialFeatures, StandardScaler
from sklearn.pipeline import make_pipeline
```

第4回「回帰」と同じ作り方で、波の形のデータを作ります（30個のデータを練習用15個、確かめ用15個に分ける作り方も、第4回「回帰」と同じです）。ただし、確かめ用の15個は数が少なく、値が揺れやすいので、この回では、**同じ決まりで作った別の500個**を、確かめ用として使います。実際の問題では、確かめ用をこんなに多く用意できないことが多いのですが、ここでは、過学習の様子を安定して見るための工夫です。

```python
rng = np.random.default_rng(0)
curve_x = rng.uniform(0, 1, size=30)
curve_y = np.sin(2 * np.pi * curve_x) + rng.normal(0, 0.25, size=30)   # 波の形に、ばらつきを足す

# 練習用15個は、第4回「回帰」と同じ分け方。残りの15個は使わない
x_train, x_unused, y_train, y_unused = train_test_split(
    curve_x.reshape(-1, 1), curve_y, test_size=0.5, random_state=0
)

# 確かめ用：同じ決まり（波の形＋ばらつき）で作った別の500個
rng_test = np.random.default_rng(1)
x_test = rng_test.uniform(0, 1, size=(500, 1))
y_test = np.sin(2 * np.pi * x_test[:, 0]) + rng_test.normal(0, 0.25, size=500)

print(x_train.shape, x_test.shape)
```

`(15, 1) (500, 1)` と出ます。練習用は15個、確かめ用は500個です。

## モデルの複雑さと誤差：次数を 1 から 12 まで動かす

第4回「回帰」と同じ `make_pipeline(PolynomialFeatures(次数), LinearRegression())` で、次数を 1 から 12 まで変えて、練習用と確かめ用の RMSE（誤差の大きさの目安。第4回「回帰」で出てきた、小さいほど良い数）を並べます。次数が大きいほど、曲線が自由に曲がれるので、モデルは**複雑**になります。

```python
def rmse(true_values, predicted_values):
    # 平均二乗誤差の平方根（RMSE）
    return mean_squared_error(true_values, predicted_values) ** 0.5

results = []
for degree in range(1, 13):
    poly_model = make_pipeline(PolynomialFeatures(degree), LinearRegression())
    poly_model.fit(x_train, y_train)
    results.append({
        "次数": degree,
        "練習用 RMSE": rmse(y_train, poly_model.predict(x_train)),
        "確かめ用 RMSE": rmse(y_test, poly_model.predict(x_test)),
    })
complexity_table = pd.DataFrame(results)
print(complexity_table.round(2))
```

練習用の RMSE は、次数が増えるにつれて、`0.60`（1次）から `0.10`（7次以降）まで下がっていきます。確かめ用の RMSE は、1次が `0.53`、2次が `0.54` と大きく、3次で `0.34` に下がり、5次から10次までは `0.32`〜`0.34` でほぼ横ばいです。ところが、11次で `0.57`、12次で `0.68` と、また大きくなります（値は、乱数と scikit-learn の版で変わることがあります）。図にして、並べ方を見ます。

```python
plt.figure(figsize=(7, 4))
plt.plot(complexity_table["次数"], complexity_table["練習用 RMSE"], marker="o", label="練習用")
plt.plot(complexity_table["次数"], complexity_table["確かめ用 RMSE"], marker="o", label="確かめ用")
plt.xlabel("次数（モデルの複雑さ）")
plt.ylabel("RMSE（小さいほど良い）")
plt.legend()
plt.show()
```

図は、次のように読みます。

- 左のほう（次数が小さい、単純なモデル）：練習用も確かめ用も誤差が大きい。**未学習**です
- 練習用の線は、右へいくほど下がるか、横ばいになる。モデルが複雑なほど、練習用には合わせやすくなります
- 確かめ用の線は、途中まで下がったあと（4次で一度だけ小さく上がる凸凹もあります）、右端で上がる。右のほう（次数が大きい、複雑なモデル）で、練習用との差が開くのが**過学習**です

ここで大事なのは、**練習用の誤差が小さいことは、良いモデルの証拠にならない**ことです。良いモデルかどうかは、確かめ用で見ます。なお、5次〜10次のあたりは、確かめ用の誤差がほとんど変わりません。「どの次数が最も良いか」を、小さな差で決めきれないこともあります。

第4回「回帰」では、12次の確かめ用の RMSE は `1.76` でしたが、ここでは `0.68` です。練習用の15個は同じなので、曲線も同じです。違うのは確かめ用です。第4回「回帰」の確かめ用15個には、x が `0.98` と `1.0` の点が入っていました。練習用の点が無い右端（x が約 `0.94` より右）では、12次の曲線が急に下がるので、この2点だけで大きく外れ、15個の RMSE を押し上げていました。500個の確かめ用では、右端の点の割合が小さいので、数は小さくなります。確かめ用が少ないと、どの点が入るかで数が大きく動く、という例でもあります。どちらでも、12次が過学習であることは同じです。

もう1つ、注意があります。次数が9くらいから上では、`x` の9乗、10乗、11乗…の列は、どれもよく似た動きをするようになります。すると、計算機の中の丸め誤差（小数を有限の桁で扱うための、わずかなずれ）のために、`LinearRegression` は、誤差の2乗の和を最小にする答えを、式どおりには求められなくなります。scikit-learn は、そのとき、見分けられない部分を切り捨てた答えを返すので、結果として係数が少し抑えられ、確かめ用の誤差は、式どおりの答えより小さく出ます（式どおりに計算し直すと、12次の確かめ用の RMSE は `6` を超えます）。表の9次から12次の数は、この影響を受けた数です（式どおりなら、確かめ用の RMSE は、9次で `0.38` ほど、10次で `1` を超えます）。それでも、「次数を上げすぎると、確かめ用の誤差が大きくなる」という傾向は同じです。

### やってみよう

`range(1, 13)` を `range(1, 16)` に変えて、次数を15まで増やしてみましょう。確かめ用の RMSE が、さらにどうなるかを見ます（次数が大きくなると、値が環境によって変わりやすくなります）。

## データを増やすと、過学習が減ることがある

過学習は、「少ないデータで、複雑なモデルを使った」ときに起きやすくなります。モデルを変えなくても、データが増えると、練習用に偶然入ったばらつきに引きずられにくくなります。12次の多項式のまま、練習用の数だけを増やして、確かめ用の誤差の変化を見ます。

```python
rng_pool = np.random.default_rng(2)
pool_x = rng_pool.uniform(0, 1, size=(1000, 1))
pool_y = np.sin(2 * np.pi * pool_x[:, 0]) + rng_pool.normal(0, 0.25, size=1000)

results = []
for n_train in [20, 30, 50, 100, 300, 1000]:
    # 最初の n_train 個だけを、練習用に使う
    poly12_model = make_pipeline(PolynomialFeatures(12), LinearRegression())
    poly12_model.fit(pool_x[:n_train], pool_y[:n_train])
    results.append({
        "練習用の数": n_train,
        "練習用 RMSE": rmse(pool_y[:n_train], poly12_model.predict(pool_x[:n_train])),
        "確かめ用 RMSE": rmse(y_test, poly12_model.predict(x_test)),
    })
size_table = pd.DataFrame(results)
print(size_table.round(2))
```

確かめ用の RMSE は、練習用が20個のとき `0.98`、30個で `0.41`、50個で `0.34`、100個で `0.28`、300個で `0.27`、1000個で `0.26` です。練習用の RMSE は、`0.16`、`0.19`、`0.22`、`0.22`、`0.24`、`0.24` と、少しずつ上がります。データが多いと、12次の曲線でも、練習用の点を1つずつ追いかけきれなくなるので、練習用の誤差は上がり、確かめ用の誤差は下がって、2つの数が近づきます。データを作るときに足したばらつきの大きさが `0.25` なので、確かめ用の RMSE は、`0.25` 付近より下がらないのが目安です（ばらつきは、どんなモデルでも当てられないためです）。練習用の RMSE は、データが少ないときは、ばらつきまで覚えて `0.25` より小さくなりますが、データが増えると `0.25` に近づきます。

```python
plt.figure(figsize=(7, 4))
plt.plot(size_table["練習用の数"], size_table["練習用 RMSE"], marker="o", label="練習用")
plt.plot(size_table["練習用の数"], size_table["確かめ用 RMSE"], marker="o", label="確かめ用")
plt.xscale("log")   # 横軸を、10倍ずつ等間隔になる目盛り（対数の目盛り）にする
plt.xlabel("練習用のデータの数（12次の多項式）")
plt.ylabel("RMSE（小さいほど良い）")
plt.legend()
plt.show()
```

横軸は、20、100、1000 のように桁が違うので、10倍ずつ等間隔になる目盛り（対数の目盛り）にしてあります。`10²` は 100、`10³` は 1000 のことです。右へいくほど、確かめ用（橙）の線が下がり、練習用（青）の線に近づいていきます。

注意が3つあります。

- データを増やせば、**必ず**過学習が治るわけではありません。ここでは、ばらつきの大きさが変わらない、波の形のデータだったので、はっきり減りました。実際には、データを増やせない場面が多いです
- 練習用が20個のような小さいときの確かめ用の数（`0.98`）は、乱数や計算の環境で大きく変わりえます（20個の点に13個の数（係数12個と切片）を合わせるので、どの点が入ったかの偶然に大きく左右され、さらに、前の節で見た丸め誤差の影響も受けるためです）。**大きく悪い**ことは確かですが、小数の細かい数には意味がありません
- 練習用に混ぜる別のデータが、同じ決まりで作られているから減るのです。性質の違うデータを足すと、別の問題が起きることがあります

### やってみよう

`for n_train in [20, 30, ...]` の中の `PolynomialFeatures(12)` を `PolynomialFeatures(3)` に変えて、同じ表を作ってみましょう。3次のような単純なモデルは、データが少なくても、もともと過学習が軽いので、確かめ用の RMSE は、20個で `0.33`、1000個で `0.27` ほどと、下がり方が小さくなります（実行して確かめましょう）。12次と比べて、どこが違うかを見ます。

## 正則化の考え方：係数に罰を足す

データを増やせないときは、どうすればよいでしょうか。1つの方法は、モデルを単純にすることです（次数を下げる）。もう1つが、モデルの複雑さは残したまま、**係数が大きくなりすぎないように罰を足す**方法で、**正則化**と呼びます。

過学習した曲線を思い出してください。練習用の点を1つずつ追いかけるために、曲線は急に上下します。式でいえば、**係数が極端に大きくなる**ことで、急な上下を作っています。そこで、モデルを決めるときに、「誤差を小さくする」だけでなく、「係数の大きさも小さくする」ことを、同時に求めます。

- 最小二乗法：誤差の2乗の和だけを小さくする
- 正則化つき：（誤差の2乗の和）＋ **alpha ×（係数の大きさを表す数）** を小さくする

**alpha**（アルファ）は、罰の強さを決める数で、自分で決めます。alpha が 0 に近いと、罰がほとんど無く、最小二乗法と同じです。alpha を大きくするほど、係数を小さくする力が強くなり、曲線はなめらかに（単純に）なります。大きくしすぎると、係数が小さくなりすぎて、今度は**未学習**になります。

「係数の大きさを表す数」の作り方で、2つの有名な方法に分かれます。

- **Ridge**（リッジ、**L2 正則化**）：係数の**2乗の和**。係数全体を、まんべんなく小さくします。ほとんどの係数は、小さくなっても、**ちょうど 0 にはなりません**
- **Lasso**（ラッソ、**L1 正則化**）：係数の**絶対値の和**。予想にあまり役立たない特徴量の係数を、**ちょうど 0** にすることがあります。ちょうど 0 になった特徴量は、予想に使われなくなります

なぜ Lasso だけ、ちょうど 0 になるのでしょうか。係数を少し小さくしたときに、罰がどれだけ減るかを考えます。2乗の罰では、係数が 0 に近いほど、罰の減り方が小さくなります（0.1 の2乗は 0.01 で、もうほとんど罰になりません）。そのため、係数を 0 まで押し切る力は働かず、小さな値で止まります。絶対値の罰では、係数が 0 の近くでも、係数を小さくした分だけ、同じ割合で罰が減り続けます。そのため、誤差を減らす働きが小さい特徴量は、その押す力に負けて、ちょうど 0 まで押し切られます。

scikit-learn では、`Ridge(alpha=...)`、`Lasso(alpha=...)` で使います。使い方は `LinearRegression` と同じ（作る、`fit`、`predict`）です。なお、切片は罰の対象になりません。また、Lasso の式は、誤差の2乗の和を、データの件数の2倍で割る形になっているので、同じ alpha の値でも、Ridge と Lasso で罰の強さは同じになりません。alpha の数を、Ridge と Lasso の間で比べないようにしてください。

罰をかける前に、1つ、準備が要ります。次に見ます。

## 正則化の前に、特徴量の大きさをそろえる

正則化は、**係数の大きさ**に罰をかけます。ところが、係数の大きさは、特徴量の単位（桁）で変わります（第4回「回帰」で、`bmi` を100倍すると係数が100分の1になる例を見ました）。特徴量の単位がばらばらだと、罰が、特徴量によって不公平にかかります。

例を作ります。特徴量 `a`（0〜1 の範囲）と、特徴量 `b`（0〜1000 の範囲。たとえば、`a` をメートル、`b` をミリメートルで測ったような違い）があり、予想する数は `10 × a ＋ 0.01 × b` に、小さなばらつきを足したものです。`a` も `b` も、ばらつきの大きさに係数をかけた「予想への効き方」は、ほぼ同じになるように作ってあります。

```python
rng = np.random.default_rng(0)
feature_a = rng.uniform(0, 1, size=50)
feature_b = rng.uniform(0, 1000, size=50)
scale_features = np.column_stack([feature_a, feature_b])
scale_target = 10 * feature_a + 0.01 * feature_b + rng.normal(0, 0.5, size=50)

print("標準偏差:", scale_features.std(axis=0).round(2).tolist())   # 標準偏差は、ばらつきの大きさ（第3回「データを眺める」）

plain_model = LinearRegression().fit(scale_features, scale_target)
print("罰なしの係数:", plain_model.coef_.round(3))

ridge_raw = Ridge(alpha=10).fit(scale_features, scale_target)
print("Ridge の係数:", ridge_raw.coef_.round(3))
print("罰なしの 係数 × 標準偏差:", (plain_model.coef_ * scale_features.std(axis=0)).round(2))
print("Ridge の 係数 × 標準偏差:", (ridge_raw.coef_ * scale_features.std(axis=0)).round(2))
```

`np.column_stack` は、同じ長さの配列を、列として横に並べて、1つの表（2次元の配列）にする書き方です。`.tolist()` は、配列を普通のリストにして、`0.29` のような見慣れた形で表示するためです。特徴量 `b` のばらつき（標準偏差）は `312.84`、`a` は `0.29` です。罰なしの係数は、`a` が `9.751`、`b` が `0.01` です。Ridge（alpha=10）をかけると、係数は `a` が `2.904`、`b` が `0.01` になりました。`a` の係数は大きく縮められ（`9.751` から `2.904` へ）、`b` の係数は、ほとんど変わりません。

「係数 × 標準偏差」は、その特徴量が、予想をどれだけ動かすかの目安です。罰なしでは、`a` が `2.84`、`b` が `3.07` で、ほぼ同じ効き方でした。ところが、Ridge をかけると、`a` の効き方は `0.85` まで縮み、`b` は `2.99` のままです。2つの特徴量は同じくらい効いているのに、**`b` だけが罰を受けにくい**のです。`b` は数値の桁が大きいので、係数は `0.01` のような小さな数で足ります。罰は係数の大きさにかかるので、もともと小さい `b` の係数には、ほとんどかかりません。単位の取り方で、結果が変わってしまいます。

そこで、罰をかける前に、特徴量を**標準化**します。標準化は、各特徴量から平均を引き、ばらつき（標準偏差）で割って、平均が 0、ばらつきが 1 になるように変えることで、`StandardScaler` で行います（標準化以外のそろえ方は、第14回「データの前処理」で扱います）。標準化と Ridge を、第4回「回帰」の `make_pipeline` でつなげて、1つのモデルにします。

```python
scaled_ridge = make_pipeline(StandardScaler(), Ridge(alpha=10))
scaled_ridge.fit(scale_features, scale_target)

print("標準化してからの Ridge の係数:", scaled_ridge[-1].coef_.round(2))
```

`scaled_ridge[-1]` は、つないだ流れの最後（`Ridge`）を取り出す書き方です。係数は `2.35` と `2.54` で、`a` と `b` が同じように縮められました。標準化したあとの特徴量は、単位がそろっているので、係数どうしを比べることもできます。

学習のとき、`StandardScaler` は、練習用のデータだけから平均とばらつきを決めます。`make_pipeline` でつないでおくと、`fit` のときは練習用だけで、`predict` のときは、その平均とばらつきを使って、確かめ用のデータを変えてくれます。確かめ用の情報が、練習の側に混ざる事故（データの漏れ。第1回「この教材での AI の使い方」の注意で触れ、第14回「データの前処理」で詳しく扱います）を、防げます。逆に、分ける前の全部のデータで `StandardScaler` の `fit` をしてしまうと、確かめ用の平均とばらつきが、練習の側に入り込みます。

### やってみよう

`Ridge(alpha=10)` の `alpha` を `1` や `100` に変えて、標準化なしと、標準化ありの係数がどう変わるかを見てみましょう。alpha が小さいと、`a` の係数も、あまり縮みません。大きいと、標準化したほうは、`a` も `b` も、さらに小さくなります。

## Ridge で、過学習した曲線を抑える

波の形のデータ（練習用15個）に戻ります。12次の多項式を、標準化をはさんで、`LinearRegression`（罰なし）と `Ridge`（罰あり）で当てはめます。`PolynomialFeatures` の `include_bias=False` は、全部 1 の定数の列を作らない指定です（定数の列は、切片が代わりを務めるので要りません）。

```python
def fit_poly_reg(regressor):
    # 12次まで増やす → 標準化 → 回帰（罰なし、または罰あり）の流れを作り、練習用で学習する
    poly_model = make_pipeline(PolynomialFeatures(12, include_bias=False), StandardScaler(), regressor)
    poly_model.fit(x_train, y_train)
    return poly_model

no_penalty_model = fit_poly_reg(LinearRegression())
coefs = no_penalty_model[-1].coef_
print("罰なし 練習用", round(rmse(y_train, no_penalty_model.predict(x_train)), 2),
      "確かめ用", round(rmse(y_test, no_penalty_model.predict(x_test)), 2),
      "係数の絶対値の最大", round(float(np.abs(coefs).max()), 1))

ridge_model = fit_poly_reg(Ridge(alpha=0.01))
coefs = ridge_model[-1].coef_
print("Ridge  練習用", round(rmse(y_train, ridge_model.predict(x_train)), 2),
      "確かめ用", round(rmse(y_test, ridge_model.predict(x_test)), 2),
      "係数の絶対値の最大", round(float(np.abs(coefs).max()), 1))
```

罰なしは、練習用が `0.10`、確かめ用が `0.71`、係数の絶対値の最大が `982.5` です（前の節の12次の `0.68` と少し違うのは、標準化を入れたためです。式の上では同じモデルですが、前の節で見た丸め誤差の出方が変わります。どちらも過学習です）。`alpha=0.01` の Ridge は、練習用が `0.16` と少し上がり、確かめ用は `0.31` まで下がり、係数の最大は `2.5` まで縮みました。係数が1000近くから 2.5 に縮み、過学習が抑えられた、といえます。

曲線の形も、図で見ます。罰なし、alpha が小さい Ridge、alpha が大きい Ridge を並べます。

```python
x_line = np.linspace(0, 1, 200).reshape(-1, 1)

fig, axes = plt.subplots(1, 3, figsize=(13, 4), sharey=True)
for ax, (regressor, title) in zip(
    axes,
    [(LinearRegression(), "罰なし"), (Ridge(alpha=0.01), "Ridge（alpha=0.01）"), (Ridge(alpha=100), "Ridge（alpha=100）")],
):
    model = fit_poly_reg(regressor)
    ax.scatter(x_train, y_train, label="練習用")
    ax.plot(x_line, np.sin(2 * np.pi * x_line[:, 0]), color="gray", linestyle="--", label="もとの波")
    ax.plot(x_line, model.predict(x_line), color="tab:red", label="予想の曲線")
    ax.set_title(f"{title}\n確かめ用 RMSE {rmse(y_test, model.predict(x_test)):.2f}")
    ax.set_ylim(-2, 2)
    ax.set_xlabel("x")
axes[0].set_ylabel("y")
axes[0].legend()
plt.show()
```

左（罰なし）の曲線は、練習用の点に合わせて、右端で大きく下がっています。中（alpha=0.01）は、練習用の点の近くを通りながら、波の形（灰色の点線）に近い、なめらかな曲線です（練習用の点が無い右端では、少し下がりすぎています）。右（alpha=100）は、ゆるく下がるだけの、平らに近い線で、波の形を表せていません（確かめ用の RMSE は `0.64` で、**未学習**です）。alpha が小さすぎても大きすぎても良くなく、その間に、ちょうど良い alpha があります。

### やってみよう

`Ridge(alpha=0.01)` を `Ridge(alpha=1)` に変えて、中の図の曲線がどう変わるかを見てみましょう。alpha を大きくすると、曲線が平らに近づいていきます。

## alpha を変えると、何が起きるか

alpha を、小さい値から大きい値まで動かして、練習用・確かめ用の誤差と、係数の大きさを、表と図で見ます。罰なしの結果（`LinearRegression`）は、alpha が 0 の場合として、先頭に置きます。

```python
results = []
for alpha_value in [0, 0.0001, 0.001, 0.01, 0.1, 1, 10, 100, 1000]:
    # alpha が 0 のときは、罰なし（LinearRegression）にする
    regressor = LinearRegression() if alpha_value == 0 else Ridge(alpha=alpha_value)
    poly_model = fit_poly_reg(regressor)
    results.append({
        "alpha": alpha_value,
        "練習用 RMSE": rmse(y_train, poly_model.predict(x_train)),
        "確かめ用 RMSE": rmse(y_test, poly_model.predict(x_test)),
        "係数の絶対値の最大": float(np.abs(poly_model[-1].coef_).max()),
    })
alpha_table = pd.DataFrame(results)
print(alpha_table.to_string(float_format=lambda v: f"{v:.4g}"))   # alpha の小さい値が 0 に見えないよう、表示の形を指定する
```

最後の行は、表の数を、有効数字4桁ほどで表示する指定です（`round(2)` では、`0.0001` が `0.0` に見えてしまうためです。`lambda` は、教材1 第1部 第8回「関数」で習った、小さな関数をその場で作る書き方です）。

練習用の RMSE は、alpha が大きくなるほど、`0.10`、`0.12`、`0.14`、`0.16`、`0.28`、`0.43`、`0.53`、`0.70`、`0.78` と、単調に上がっていきます。罰が強いほど、練習用の点には合わせにくくなるからです。係数の絶対値の最大も、`982.5` から、`13.64`、`4.8`、`2.54`、`1.44`、`0.47`、`0.19`、`0.05`、`0.01` と縮みます。

一方、確かめ用の RMSE は、`0.71`、`0.32`、`0.36`、`0.31`、`0.37`、`0.49`、`0.47`、`0.64`、`0.73` です。alpha が 0.0001〜0.1 のあたりで、`0.31`〜`0.37` と低く、alpha が 1 以上では、`0.47`〜`0.73` と、未学習のために高くなります（確かめ用を別の乱数で作り直すと、`0.0001`〜`0.1` の中での順番は変わることがあります。ここで大事なのは、「ちょうど良い範囲がある」ことです）。

```python
fig, axes = plt.subplots(1, 2, figsize=(11, 4))

plot_table = alpha_table[alpha_table["alpha"] > 0]   # 対数の目盛りでは 0 を描けないので、alpha=0 は除く
axes[0].plot(plot_table["alpha"], plot_table["練習用 RMSE"], marker="o", label="練習用")
axes[0].plot(plot_table["alpha"], plot_table["確かめ用 RMSE"], marker="o", label="確かめ用")
axes[0].axhline(alpha_table.loc[0, "確かめ用 RMSE"], color="gray", linestyle="--", label="罰なしの確かめ用")
axes[0].set_xscale("log")
axes[0].set_xlabel("alpha（右ほど罰が強い）")
axes[0].set_ylabel("RMSE（小さいほど良い）")
axes[0].legend()

axes[1].plot(plot_table["alpha"], plot_table["係数の絶対値の最大"], marker="o", color="tab:green")
axes[1].set_xscale("log")
axes[1].set_yscale("log")
axes[1].set_xlabel("alpha（右ほど罰が強い）")
axes[1].set_ylabel("係数の絶対値の最大")

plt.tight_layout()
plt.show()
```

左の図では、練習用（青）が右上がりになります。確かめ用（橙）は、左のほうで低く、右へいくと高くなります。灰色の点線は、罰なしの確かめ用（`0.71`）で、alpha が 100 までは、確かめ用の線がそれより下にあります。右の図では、alpha を大きくするほど、係数が小さくなっていきます。横軸の `10⁻⁴` は `0.0001`、`10⁰` は `1`、`10³` は `1000` のことで、10倍ずつ等間隔に並べてあります（右の図の縦軸も同じです）。

**alpha をどう決めるか**は、この回では扱いません。確かめ用の誤差を見て、1回で決めてしまうと、確かめ用に合わせて決めたことになり、確かめ用の誤差が実際より良く見えてしまいます。分け方を変えながら選ぶ方法は、第17回「交差検証とパラメータの調整」で扱います。この回では、alpha を変えたときの**傾向**を見ることが目的です。

### やってみよう

`for alpha_value in [...]` の `Ridge(alpha=alpha_value)` を `Lasso(alpha=alpha_value, max_iter=100000)` に変えて、表を作ってみましょう（`max_iter` は、計算を繰り返す回数の上限です。足りないと警告が出ます）。Lasso の alpha は、Ridge と同じ大きさでは効きません。Lasso では、どのあたりの alpha から確かめ用の誤差が上がるかを見てみましょう。

## Ridge と Lasso を比べる：係数の図

Lasso の特徴は、**係数がちょうど 0 になる**ことでした。確かめるため、特徴量が20個あるのに、本当に予想に効くのは3個だけ、というデータを作ります。特徴量は、どれも平均 0・ばらつき 1 の乱数なので、標準化は要りません。練習用は25個しか作らず、特徴量の数（20）に近い、過学習しやすい状況にします。

```python
true_coef = np.zeros(20)
true_coef[:3] = [4, -3, 2]    # 効くのは、最初の3個の特徴量だけ。残りの17個は、予想に関係ない

def make_syn(n_samples, seed):
    # 特徴量20個の乱数と、予想する数（効く3個の特徴量の合計に、ばらつきを足したもの）を作る
    local_rng = np.random.default_rng(seed)
    features = local_rng.normal(size=(n_samples, 20))
    target = features @ true_coef + local_rng.normal(0, 3, size=n_samples)
    return features, target

syn_features_train, syn_target_train = make_syn(25, seed=0)    # 練習用：25個
syn_features_test, syn_target_test = make_syn(500, seed=1)      # 確かめ用：500個
print(syn_features_train.shape, syn_features_test.shape)
```

`features @ true_coef` は、各行について、特徴量と係数をかけて足した数を出す書き方です（行列の積です）。`(25, 20) (500, 20)` と出ます。罰なしの回帰、Ridge、Lasso を比べます。

```python
syn_models = {
    "罰なし": LinearRegression(),
    "Ridge（alpha=3）": Ridge(alpha=3),
    "Lasso（alpha=0.3）": Lasso(alpha=0.3),
}

results = []
for name, syn_model in syn_models.items():
    syn_model.fit(syn_features_train, syn_target_train)
    results.append({
        "モデル": name,
        "練習用 RMSE": rmse(syn_target_train, syn_model.predict(syn_features_train)),
        "確かめ用 RMSE": rmse(syn_target_test, syn_model.predict(syn_features_test)),
        "係数が 0 の数": int((syn_model.coef_ == 0).sum()),
    })
print(pd.DataFrame(results).round(2))

# 参考：効く3個の特徴量が分かっている、本当の式を使ったときの確かめ用の誤差
print("本当の式での RMSE:", round(rmse(syn_target_test, syn_features_test @ true_coef), 2))
```

結果は次のとおりです。

| モデル | 練習用 RMSE | 確かめ用 RMSE | 係数が 0 の数 |
|---|---|---|---|
| 罰なし | 0.91 | 10.72 | 0 |
| Ridge（alpha=3） | 1.73 | 4.41 | 0 |
| Lasso（alpha=0.3） | 2.03 | 3.76 | 9 |

罰なしは、練習用の誤差が `0.91` と小さいのに、確かめ用が `10.72` と大きく、過学習しています（特徴量が20個で、練習用が25個では、練習用のばらつきに合わせる余地が大きいためです）。Ridge は、確かめ用が `4.41` まで下がりました。Lasso は `3.76` で、係数が 9 個ちょうど 0 になっています。参考として、効く3個の特徴量を知っている「本当の式」で予想した RMSE は `3.03` で（ばらつきが `3` なので）、これ以上は下がりません。

係数を図で比べます。上から、本当の係数、罰なし、Ridge、Lasso です。

```python
coef_list = [
    ("本当の係数", true_coef),
    ("罰なし", syn_models["罰なし"].coef_),
    ("Ridge（alpha=3）", syn_models["Ridge（alpha=3）"].coef_),
    ("Lasso（alpha=0.3）", syn_models["Lasso（alpha=0.3）"].coef_),
]

fig, axes = plt.subplots(4, 1, figsize=(9, 9), sharex=True, sharey=True)
for ax, (title, coef_values) in zip(axes, coef_list):
    ax.bar(range(20), coef_values)
    ax.axhline(0, color="black", linewidth=0.8)
    ax.set_title(title, loc="left")
    ax.set_ylabel("係数")
axes[-1].set_xticks(range(20))   # 横軸の目盛りを、0 から 19 の整数にする
axes[-1].set_xlabel("特徴量の番号（0 から 19。効くのは 0、1、2 の3個）")
plt.tight_layout()
plt.show()
```

読み方は次のとおりです。

- 本当の係数は、最初の3個だけが 4、−3、2 で、残りは 0 です
- 罰なしは、最初の3個の係数が、`7.74`、`-2.34`、`3.07` と、本当の値からかなりずれています。残りの17個にも、効かないはずなのに、最大で `4.47` の大きな係数が付いています。25個のデータでは、偶然の並びを、特徴量の効果と取り違えているのです
- Ridge は、全体が小さくなり、残りの17個の係数も、最大で `1.01` まで縮みます。ただし、17個のどれも、ちょうど 0 にはなりません
- Lasso は、残りの17個のうち9個が、ちょうど 0 です。ほかの8個は、0 ではないものの、小さい値（最大で `0.63`）です。最初の3個の係数は、`4.46`、`-3.04`、`0.53` です。本当の `4`、`-3` には近いものの、3個目の本当の `2` は `0.53` まで縮みすぎていて、効かない特徴量の最大（`0.63`）より小さくなっています。罰は、本当に効く特徴量の係数も縮めてしまいます

Lasso は、「効きそうな特徴量だけを残す」ように働くので、**どの特徴量が予想に使われたかを見る**ときにも使えます。ただし、次の注意があります。

- 係数が 0 になったからといって、その特徴量が**予想に関係ない**とは言い切れません。似た動きをする特徴量（相関が強い特徴量）が2つあると、片方だけが残り、どちらが残るかは、データの偶然で決まることがあります
- alpha を上げると、0 になる係数が増えます（`Lasso(alpha=1.0)` なら、この例では17個が 0 になります。ただし、その中には、本当に効く3個目の特徴量も入っていて、逆に、効かない特徴量が1個だけ残ります）。上げすぎると、効く特徴量まで消えて、未学習になります

### やってみよう

Lasso の `alpha=0.3` を、`0.05` や `1.0` に変えて、係数が 0 の数と、確かめ用の RMSE がどう変わるかを見てみましょう（`1.0` のとき、0 の数は 17、確かめ用の RMSE は `3.83` になります）。

## 分類にも正則化がかかっている：LogisticRegression の C

第5回「分類」で使った `LogisticRegression` は、実は、**何も指定しなくても、Ridge と同じ L2 の罰が、初めからかかっています**。罰の強さを決めるのが、引数 `C` です。注意したいのは、`C` は alpha と**向きが逆**で、`C` が**小さいほど、罰が強い**（`C` は、罰の強さの逆数に近い数です）ことです。何も指定しないときの値は `C=1.0` です。

乳がんのデータ（第5回「分類」で、2つの特徴量だけを使ったデータ）の、30個全部の特徴量で、`C` を変えて見ます。30個の特徴量は単位がばらばらなので、標準化を先に入れます。

```python
from sklearn.datasets import load_breast_cancer

cancer_bunch = load_breast_cancer()
cancer_features_train, cancer_features_test, cancer_labels_train, cancer_labels_test = train_test_split(
    cancer_bunch.data, cancer_bunch.target, test_size=0.25, random_state=0
)

results = []
for c_value in [0.001, 0.01, 0.1, 1, 10, 100, 10000]:
    logistic_model = make_pipeline(StandardScaler(), LogisticRegression(C=c_value, max_iter=10000))
    logistic_model.fit(cancer_features_train, cancer_labels_train)
    results.append({
        "C": c_value,
        "練習用の正解率": logistic_model.score(cancer_features_train, cancer_labels_train),
        "確かめ用の正解率": logistic_model.score(cancer_features_test, cancer_labels_test),
        "係数の絶対値の最大": float(np.abs(logistic_model[-1].coef_).max()),
    })
print(pd.DataFrame(results).round(3))
```

`max_iter=10000` は、計算を繰り返す回数の上限を増やす指定です。結果は次のとおりです（値は、分け方や scikit-learn の版で変わることがあります）。

| C | 練習用の正解率 | 確かめ用の正解率 | 係数の絶対値の最大 |
|---|---|---|---|
| 0.001 | 0.892 | 0.916 | 0.08 |
| 0.01 | 0.955 | 0.951 | 0.24 |
| 0.1 | 0.986 | 0.965 | 0.51 |
| 1（何も指定しないとき） | 0.991 | 0.958 | 1.38 |
| 10 | 0.991 | 0.944 | 3.47 |
| 100 | 0.998 | 0.937 | 10.17 |
| 10000 | 1.0 | 0.944 | 55.45 |

`C` が大きく（罰が弱く）なるほど、係数が大きくなり、練習用の正解率は `1.0` に近づきます。確かめ用は、`C=0.1` の `0.965` が最高で、`C` をさらに大きくすると下がります（確かめ用は143件で、1件で約 `0.007` 動くので、小さな違いは、偶然かもしれません）。`C` が小さすぎる `0.001` は、練習用も `0.892` に下がって、未学習です。回帰の Ridge と、同じ形です。`C` の選び方も、第17回「交差検証とパラメータの調整」で扱います。

## 実例：糖尿病データで、特徴量を増やしすぎる

第4回「回帰」の糖尿病データ（1年後の病気の進み具合を、10個の検査値から予想する）で、特徴量を**わざと増やして**、過学習と正則化を見ます。`PolynomialFeatures(2)` は、特徴量の2乗と、2つの特徴量の積を足して、10個の特徴量を **65個**にします（定数の列を除きます）。練習用は331人なので、特徴量が多すぎるモデルです。

```python
from sklearn.datasets import load_diabetes

diabetes_bunch = load_diabetes(as_frame=True)
diabetes_features_train, diabetes_features_test, diabetes_target_train, diabetes_target_test = train_test_split(
    diabetes_bunch.data, diabetes_bunch.target, test_size=0.25, random_state=0
)

def fit_diabetes(regressor):
    # 特徴量を2乗の項まで増やす → 標準化 → 回帰、の流れを作り、練習用で学習する
    diabetes_model = make_pipeline(PolynomialFeatures(2, include_bias=False), StandardScaler(), regressor)
    diabetes_model.fit(diabetes_features_train, diabetes_target_train)
    return diabetes_model

# 比べる相手：増やさない10個の特徴量での、罰なしの回帰
plain_diabetes = LinearRegression().fit(diabetes_features_train, diabetes_target_train)
print("10個の特徴量、罰なし   練習用", round(rmse(diabetes_target_train, plain_diabetes.predict(diabetes_features_train)), 1),
      "確かめ用", round(rmse(diabetes_target_test, plain_diabetes.predict(diabetes_features_test)), 1))

for name, regressor in [("罰なし", LinearRegression()), ("Ridge（alpha=30）", Ridge(alpha=30)),
                        ("Lasso（alpha=3）", Lasso(alpha=3, max_iter=100000))]:
    diabetes_model = fit_diabetes(regressor)
    n_zero = int((diabetes_model[-1].coef_ == 0).sum())
    print("65個の特徴量、" + name, " 練習用", round(rmse(diabetes_target_train, diabetes_model.predict(diabetes_features_train)), 1),
          "確かめ用", round(rmse(diabetes_target_test, diabetes_model.predict(diabetes_features_test)), 1),
          "係数が 0 の数", n_zero)
```

結果は次のとおりです（値は、分け方や scikit-learn の版で変わることがあります）。

| モデル | 練習用 RMSE | 確かめ用 RMSE | 係数が 0 の数 |
|---|---|---|---|
| 10個の特徴量、罰なし | 52.7 | 56.4 | 0（10個中） |
| 65個の特徴量、罰なし | 47.0 | 61.3 | 0 |
| 65個の特徴量、Ridge（alpha=30） | 48.3 | 58.8 | 0 |
| 65個の特徴量、Lasso（alpha=3） | 51.2 | 56.9 | 46 |

特徴量を65個に増やして罰なしで学習すると、練習用の RMSE は `52.7` から `47.0` に下がりますが、確かめ用は `56.4` から `61.3` に上がりました。過学習です。Ridge では確かめ用が `58.8`、Lasso では `56.9` まで下がり、Lasso は65個のうち46個の係数を 0 にして、19個の特徴量だけで予想しています。

ただし、見落としてはいけない点が2つあります。1つ目は、Lasso でも、**増やさない10個の特徴量だけの罰なしモデル**（確かめ用 `56.4`）を、上回ってはいないことです。特徴量を増やして、罰で抑えれば必ず良くなる、というわけではありません。2つ目は、alpha（`30` や `3`）は、例として1つずつ試しただけの値で、良い値を選んだわけではないことです。かといって、確かめ用の結果を見ながら、いくつも試して選ぶと、確かめ用の数が甘く出てしまいます（第17回「交差検証とパラメータの調整」で、正しい選び方を扱います）。

## 例題

### 問1（コードを少し変える）

次のコードは、本文の特徴量20個のデータで、Ridge（alpha=3）の確かめ用の RMSE を表示します。動かしたあと、下の空のセルで、**alpha を 30 に変えた**ときの確かめ用の RMSE を表示してください。alpha=3 のとき（`4.41`）と比べて、確かめ用の RMSE がどう動くかを見てみましょう（`5.13` になります）。

```python
ridge_check = Ridge(alpha=3).fit(syn_features_train, syn_target_train)
print(round(rmse(syn_target_test, ridge_check.predict(syn_features_test)), 2))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。scikit-learn の Ridge で、alpha を変えて、確かめ用データの誤差を比べたいです。答えは言わずに、コードのどこを変えればよいかのヒントを 1 つだけください。」

### 問2（コードを少し変える）

本文の、波の形のデータ（練習用15個）で、多項式の次数を **8** にして、`LinearRegression` と `Ridge(alpha=0.01)` の確かめ用の RMSE を、それぞれ表示してください。本文の `fit_poly_reg` は次数が 12 に決まっているので、次数を引数で変えられる関数を、自分で作り直します。そして、12次のときと比べて、Ridge の効き目がどう違うかを、コメントで1行書いてください（8次では、どちらも `0.3` 台です）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。make_pipeline(PolynomialFeatures(...), StandardScaler(), ...) の PolynomialFeatures の次数を、関数の引数で変えられるようにしたいです。答えは言わずに、関数の書き方のヒントを 1 つだけください。」

### 問3（自分で書く）

本文の `make_syn` を使って、**練習用のデータの数**を `25`、`50`、`100`、`200` と変えたときの、`LinearRegression`（罰なし）の確かめ用の RMSE を、それぞれ表示してください。確かめ用は、本文の `syn_features_test`、`syn_target_test` を使います。練習用は、`make_syn(n_samples, seed=10 + n_samples)` で作ります。データを増やすと、過学習が減るかどうかを、コメントで1行書いてください（`7.96`、`3.63`、`3.38`、`3.21` になります）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。for 文で、練習用のデータの数を変えながら、LinearRegression を学習して、確かめ用の RMSE を表示したいです。答えは言わずに、手順のヒントを 1 つだけください。」

### 問4（自分で書く）

本文の糖尿病データ（特徴量は増やさない、10個のまま）で、`make_pipeline(StandardScaler(), Ridge(alpha=...))` を、alpha を `0.1`、`1`、`10`、`100` と変えて学習し、練習用と確かめ用の RMSE を、それぞれ表示してください。練習用・確かめ用のデータは、本文の `diabetes_features_train` などを使います（確かめ用は、`56.4`、`56.5`、`56.5`、`55.5` になります）。そのあと、特徴量を増やしたときの本文の結果と比べて、alpha による差が小さい理由を、コメントで1〜2行書いてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。標準化と Ridge をつないだモデルを、alpha を変えながら学習し、練習用と確かめ用の RMSE を表にしたいです。答えは言わずに、手順のヒントを 1 つだけください。」

## この回のポイント

- 過学習は、練習用では誤差が小さいのに、確かめ用で大きいこと。未学習は、練習用でも誤差が大きいこと。良し悪しは確かめ用の誤差で見る
- モデルが複雑になるほど、練習用の誤差は下がるが、確かめ用の誤差は途中から上がることがある。データを増やすと、過学習が減ることがある
- 正則化は、係数が大きくなりすぎないように罰を足す方法。Ridge（L2）は係数全体を小さくし、Lasso（L1）は一部の係数をちょうど 0 にする。alpha を大きくすると罰が強くなり、大きすぎると未学習になる
- 罰は係数の大きさにかかるので、先に特徴量の大きさをそろえる（StandardScaler と `make_pipeline`）。`LogisticRegression` にも初めから L2 の罰がかかっていて、`C` が小さいほど強い
- alpha や `C` を確かめ用を見て選ぶと、確かめ用の数が甘くなる。選び方は第17回「交差検証とパラメータの調整」で扱う

## 解答

### 問1の解答

```python
ridge_check = Ridge(alpha=30).fit(syn_features_train, syn_target_train)
print(round(rmse(syn_target_test, ridge_check.predict(syn_features_test)), 2))
```

`5.13` です。罰なし（`10.72`）よりはずっと小さいものの、alpha=3 のとき（`4.41`）よりは大きくなりました。alpha を上げて罰を強めると、効かない特徴量の係数が縮んで過学習は減りますが、強くしすぎると、効く特徴量の係数まで縮み、未学習の側に寄るためです（この alpha=30 は、ちょうど良い範囲を過ぎている、と読めます）。

### 問2の解答

```python
def fit_poly_reg_degree(degree, regressor):
    # 次数を引数にした版。degree 乗まで増やす → 標準化 → 回帰の流れを作り、練習用で学習する
    poly_model = make_pipeline(PolynomialFeatures(degree, include_bias=False), StandardScaler(), regressor)
    poly_model.fit(x_train, y_train)
    return poly_model

for regressor in [LinearRegression(), Ridge(alpha=0.01)]:
    poly_model = fit_poly_reg_degree(8, regressor)
    print(type(regressor).__name__, round(rmse(y_test, poly_model.predict(x_test)), 2))

# 8次は過学習が軽いので、Ridge をかけても、確かめ用の誤差はあまり変わらない（12次では 0.71 から 0.31 に下がった）
```

`type(regressor).__name__` は、モデルの種類の名前（`LinearRegression` など）を、文字として取り出す書き方です。罰なしは `0.32`、Ridge は `0.35` です。8次は、確かめ用の誤差が、すでに `0.32` と低く、過学習が軽いので、Ridge をかけても、良くなりません（わずかに悪くなっています）。正則化の効き目は、過学習が強いときほど大きく、軽いときは小さい、といえます。

### 問3の解答

```python
for n_samples in [25, 50, 100, 200]:
    train_features, train_target = make_syn(n_samples, seed=10 + n_samples)
    sized_model = LinearRegression().fit(train_features, train_target)
    print(n_samples, round(rmse(syn_target_test, sized_model.predict(syn_features_test)), 2))

# 練習用のデータが増えると、確かめ用の誤差は下がる。過学習が減る（本当の式の 3.03 に近づく）
```

`7.96`、`3.63`、`3.38`、`3.21` と下がります。本当の式でも、ばらつきのために、RMSE は `3.03` より下がらないので、200個のときの `3.21` は、ほぼ下限に近い値です。特徴量が20個のデータで、練習用が25個から200個になると、練習用の偶然の並びに引きずられにくくなります。

### 問4の解答

```python
for alpha_value in [0.1, 1, 10, 100]:
    ridge_diabetes = make_pipeline(StandardScaler(), Ridge(alpha=alpha_value))
    ridge_diabetes.fit(diabetes_features_train, diabetes_target_train)
    print(alpha_value,
          "練習用", round(rmse(diabetes_target_train, ridge_diabetes.predict(diabetes_features_train)), 1),
          "確かめ用", round(rmse(diabetes_target_test, ridge_diabetes.predict(diabetes_features_test)), 1))

# 特徴量が10個で、練習用が331人と多いので、もともと過学習が小さく、罰をかけても、あまり変わらない
```

練習用は `52.7`、`52.7`、`52.8`、`53.7`、確かめ用は `56.4`、`56.5`、`56.5`、`55.5` です。差は、どれも小さい範囲にあります。特徴量が10個で、練習用が331人と、特徴量の数に比べて十分に多いため、もともと過学習が小さく、罰が効く余地が小さいからです（特徴量を65個に増やした本文の例では、罰なしの `61.3` から、Ridge で `58.8`、Lasso で `56.9` まで動きました）。`alpha=100` で確かめ用が `55.5` と少し良いですが、確かめ用を見て選んだ数なので、そのまま良い設定とは言えません。

次の回：第8回「近いものの多数決（k 近傍法）」
