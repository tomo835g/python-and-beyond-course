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

# 教材4「機械学習」第18回　モデルの中を見る

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/18_model_inspection.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 線形モデルの係数を、標準化してから比べて読める。相関の強い特徴量があると、係数が不安定になることを数で確かめられる
- 木のモデルの重要度を、2つの方法（不純度の減り方、並べ替え）で出して、偏りや「分け合い」を説明できる
- 部分依存プロットと ICE で、特徴量を動かしたときの予測の変わり方を見られる。ただし、どれも「モデルが何を使っているか」であって、「変えたら現実が変わる」ではないことを説明できる

## 先に済ませておく回

- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材4 第3回「データを眺める」
- 教材4 第4回「回帰」
- 教材4 第7回「過学習と正則化」
- 教材4 第14回「データの前処理」
- 教材4 第15回「決定木とランダムフォレスト」
- 教材4 第16回「勾配ブースティング」（例題の問4で使います）

## 点数のほかに、中身も見る

これまでの回では、モデルの良し悪しを、確かめ用の点数で見てきました。この回では、学習したモデルが、**どの特徴量を、どう使って予測しているか**を調べます。使い道は、たとえば次のとおりです。

- 予測が、意味の通らない列に頼っていないかを確かめる（データの作り方の間違いが見つかることがあります）
- 結果に関係していそうな特徴量を、さらに調べる手がかりにする

ただし、先に大事なことを1つ書いておきます。ここで調べるのは「**モデルが**何を使っているか」です。「その特徴量を変えると、**現実の結果が**変わるか」とは別の話です。この違いは、最後の節で、数を使って確かめます。

まず、準備をします（`matplotlib-fontja` は、グラフの中で日本語を使うためで、数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

from sklearn.datasets import load_diabetes
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LinearRegression
from sklearn.ensemble import RandomForestRegressor, GradientBoostingRegressor
from sklearn.inspection import permutation_importance, PartialDependenceDisplay
from sklearn.metrics import r2_score
```

使うデータは、第4回「回帰」と第7回「過学習と正則化」で使った糖尿病のデータ（`load_diabetes`、442人）です。1年後の病気の進み具合を、10個の特徴量（年齢 `age`、性別 `sex`、体格指数 `bmi`、血圧 `bp`、血液検査の値 `s1`〜`s6`）で予測します。練習用と確かめ用に分けて、線形回帰と、ランダムフォレスト（第15回「決定木とランダムフォレスト」）を学習します。

```python
diabetes = load_diabetes(as_frame=True)
features = diabetes.data
target = diabetes.target

train_features, test_features, train_target, test_target = train_test_split(
    features, target, test_size=0.25, random_state=0
)

linear_model = LinearRegression().fit(train_features, train_target)
forest_model = RandomForestRegressor(n_estimators=200, min_samples_leaf=5, random_state=0)
forest_model.fit(train_features, train_target)

print("線形回帰      確かめ用の R2", round(r2_score(test_target, linear_model.predict(test_features)), 3))
print("ランダムフォレスト 確かめ用の R2", round(r2_score(test_target, forest_model.predict(test_features)), 3))
```

確かめ用の R2（第4回「回帰」。1 に近いほど良い）は、線形回帰が `0.359`、ランダムフォレストが `0.266` です。どちらも高くはありません。**予測がよく当たらないモデルの中身を見ても、そこから読めることは限られます**。以降は、「どう読むかの練習」として見てください。

## 線形モデルの係数：標準化してから比べる

線形回帰の係数（`coef_`）は、「その特徴量が 1 増えたときの、予測の増え方」です。大きい係数ほど効いていそうですが、**特徴量の単位（ものさし）に左右されます**。たとえば体重を「kg」から「g」に変えると、数が 1000 倍になるので、係数は 1000 分の 1 になります。

試してみます。`bmi` の列を 100 倍して（単位を変えたつもりで）学習し直します。

```python
scaled_train = train_features.copy()
scaled_train["bmi"] = scaled_train["bmi"] * 100          # bmi の単位を変えたつもり

original_coef = pd.Series(linear_model.coef_, index=features.columns)
rescaled_coef = pd.Series(LinearRegression().fit(scaled_train, train_target).coef_, index=features.columns)

print("元の bmi の係数      ", round(original_coef["bmi"], 1))
print("100倍した bmi の係数 ", round(rescaled_coef["bmi"], 1))
```

`593.4` が `5.9` になりました。予測そのものは変わらないのに、係数は 100 分の 1 です。そこで、比べるときは、特徴量を**標準化**（平均を 0、ばらつきを 1 にそろえる。第14回「データの前処理」）してから係数を出します。すると、係数は「その特徴量が、ばらつき1つぶん増えたときの予測の増え方」になり、同じものさしで比べられます。

```python
scaled_model = make_pipeline(StandardScaler(), LinearRegression()).fit(train_features, train_target)
standard_coef = pd.Series(scaled_model[-1].coef_, index=features.columns)   # Pipeline の最後の部品の係数

print(standard_coef.round(1).sort_values(key=abs, ascending=False))
```

絶対値の大きい順に、`s5`（`34.5`）、`bmi`（`28.9`）、`s1`（`-26.5`）、`bp`（`14.3`）、`s2`（`12.4`）です（`key=abs` は、並べ替えるときに絶対値で比べる指定です）。`bmi` や `s5` が大きいほど予測が高く、`s1` が大きいほど予測が低い、と読めます。ただし、`s1` のマイナスには、次の節の注意が要ります。

なお、この糖尿病のデータは、もともと全部の列のばらつきがそろえてあります（どの列の標準偏差も `0.048`）。そのため、標準化しなくても順位は同じですが、ふつうのデータでは、そろっていません。

### やってみよう

`scaled_train["bmi"] * 100` の `100` を `0.01` に変えて（100 分の 1 にして）、`bmi` の係数がどうなるか見てみましょう。動かす前に、いくつになるか予想してから実行します。

## 相関した特徴量があると、係数が不安定になる

`s1` と `s2` は、相関がとても強い（`0.90`）列です（相関は第3回「データを眺める」）。どちらも血液検査の値で、似た情報を持っています。先ほどの係数を見ると、`s1` は `-26.5`、`s2` は `12.4` と、**符号が逆で、どちらも大きい**値でした。「`s1` が高いと予測が下がり、`s2` が高いと上がる」と読んでよいのでしょうか。

確かめるために、**ブートストラップ**をします。練習用のデータから、重複を許して同じ件数を取り直し（これを「復元抽出」といいます）、学習し直す、という作業を 200 回くり返して、係数がどれだけ動くかを見る方法です。

```python
def bootstrap_coef(columns, repeats=200, seed=0):
    # 練習用を取り直して学習し直し、標準化した係数を repeats 回ぶん集める
    rng = np.random.default_rng(seed)
    rows = []
    for _ in range(repeats):
        picked = rng.integers(0, len(train_features), len(train_features))   # 重複を許して行番号を選ぶ
        model = make_pipeline(StandardScaler(), LinearRegression())
        model.fit(train_features.iloc[picked][columns], train_target.iloc[picked])
        rows.append(model[-1].coef_)
    return pd.DataFrame(rows, columns=columns)

all_columns = list(features.columns)
without_s2 = [name for name in all_columns if name != "s2"]       # s2 を除いた列

coef_all = bootstrap_coef(all_columns)
coef_without_s2 = bootstrap_coef(without_s2)

print("取り直しによる、係数のばらつき（標準偏差）")
print(pd.DataFrame({"全部の列": coef_all.std(), "s2 を除く": coef_without_s2.std()}).round(1))
print("s1 の係数と s2 の係数の相関（取り直し200回）", round(coef_all["s1"].corr(coef_all["s2"]), 2))
```

`s1` の係数は、全部の列で学習すると、取り直すたびに標準偏差 `21.4` ほど動きます。`s2` を除くと `5.5` に下がります（`s2` も `16.8` 動いていました）。さらに、取り直した 200 回の `s1` の係数と `s2` の係数の相関は `-0.97` で、片方が大きくなると片方が小さくなっています。**似た列があると、モデルは「どちらにどれだけ割り振るか」を決めきれず、割り振りが取り直しのたびに変わります**。

読み方の決まりは、次のとおりです。

- 相関の強い列は、係数を1つずつ読まない。2つの係数の合計や、どちらかを除いたモデルも見る
- 係数が大きい・小さいだけで「効く・効かない」は決めない。取り直しでの動き（ばらつき）も見る

## 木のモデルの重要度と、その偏り

木やランダムフォレストには係数がありません。かわりに、**重要度**という数があります。第15回「決定木とランダムフォレスト」では、分類のデータで、2つの方法を見ました。ここでは、回帰（糖尿病のデータ）で見直しながら、もう少し細かく調べます。

- 方法1：`feature_importances_`。木が分けるときに、その特徴量で、ばらつきがどれだけ減ったか（不純度の減り方）を合計したもの。**練習用だけで決まります**
- 方法2：`permutation_importance`。その列の値をシャッフルして、点数がどれだけ下がるかを見るもの。**確かめ用（検証用）のデータで計算できます**

方法1には、**値の種類が多い（細かい数値の）列を、高く出しやすい**偏りがあります。木は「どこで分けるか」を探すとき、値の種類が多い列ほど、たまたまうまく分けられる場所を見つけやすいからです。確かめるために、**正解と無関係な、乱数だけの列**を2つ足します。1つは細かい数値の列（`noise_cont`）、もう1つは 0 か 1 の2種類しかない列（`noise_bin`）です。

```python
noise_rng = np.random.default_rng(1)
noisy_features = features.copy()
noisy_features["noise_cont"] = noise_rng.normal(size=len(features))                 # 乱数の細かい数値
noisy_features["noise_bin"] = noise_rng.integers(0, 2, len(features)).astype(float)  # 乱数の 0 か 1

noisy_train, noisy_test, noisy_train_target, noisy_test_target = train_test_split(
    noisy_features, target, test_size=0.25, random_state=0     # 先と同じ分け方（同じ人が練習用に入る）
)
noisy_forest = RandomForestRegressor(n_estimators=200, min_samples_leaf=5, random_state=0)
noisy_forest.fit(noisy_train, noisy_train_target)

impurity_importance = pd.Series(noisy_forest.feature_importances_, index=noisy_features.columns)
print(impurity_importance.sort_values(ascending=False).round(3))
```

乱数の `noise_cont` は `0.033` で、12個の列の中の6位です。`s2`（`0.031`）、`age`（`0.028`）、`s1`（`0.025`）、`s4`（`0.019`）、`sex`（`0.006`）より**高く**出ました。一方、2種類しかない `noise_bin` は `0.010` と低めです。どちらも、正解と無関係な列です。方法1の数だけでは、乱数の列が、本物の列と見分けのつかない値になることがあります。

次の節の方法2と比べてみましょう。

## 並べ替えによる重要度：確かめ用で計り、分け合いに注意

`permutation_importance` は、**確かめ用のデータ**の1つの列だけをシャッフルして、予測の点数（ここでは R2）がどれだけ下がるかを見ます。下がり方が大きいほど、モデルがその列に頼っています。シャッフルは `n_repeats` 回くり返し、平均（`importances_mean`）とばらつき（`importances_std`）が出ます。

```python
noisy_result = permutation_importance(
    noisy_forest, noisy_test, noisy_test_target, n_repeats=20, random_state=0
)
permutation_table = pd.DataFrame(
    {"平均": noisy_result.importances_mean, "標準偏差": noisy_result.importances_std},
    index=noisy_features.columns,
).sort_values("平均", ascending=False)
print(permutation_table.round(3))

fig, ax = plt.subplots(figsize=(6, 4))
ordered = permutation_table[::-1]               # 図の上から、大きい順に並べる
ax.barh(ordered.index, ordered["平均"], xerr=ordered["標準偏差"])
ax.set_xlabel("シャッフルしたときの R2 の下がり方（確かめ用）")
ax.set_title("並べ替えによる重要度（棒の先の線はばらつき）")
plt.tight_layout()
plt.show()
```

`bmi`（`0.151`）、`s5`（`0.121`）、`bp`（`0.036`）が上位で、`noise_cont` は `0.000`（標準偏差 `0.007`）です。方法1で `age` や `s1` より高かった `noise_cont` が、ここでは、ほぼ 0 になりました。ただし、`noise_bin` は `0.009` と、少し正の値が出ています。正解と無関係な列なので、本当の重要度は 0 です。確かめ用は 111 人と少ないので、この 111 人の中で、乱数の 0 と 1 が、たまたま予測の当たり外れと少し重なっていた、という偶然です（乱数の作り方を変えると、0 に近い値や、負の値になります）。表の「標準偏差」（`0.004`）は、シャッフルを 20 回くり返したときのばらつきで、**確かめ用にどの人が入ったかによる偶然は、含みません**。そのため、「標準偏差より大きいから意味がある」とは読めません。0.009 は `bmi` の 0.151 に比べるとずっと小さく、**このくらいの値は 0 と区別がつかない**と読みます。乱数の列を足しておくと、「どのくらいまでは偶然で出るか」の目安になります。

### 似た列があると、重要度が分け合われる

先の `bmi` と、ほとんど同じ値の列を足して、重要度がどう変わるかを見ます。

```python
copy_features = noisy_features.copy()
copy_features["bmi_copy"] = copy_features["bmi"] + noise_rng.normal(0, 0.005, len(features))   # bmi に小さなずれを足した列
print("bmi と bmi_copy の相関", round(copy_features["bmi"].corr(copy_features["bmi_copy"]), 3))

copy_train, copy_test, copy_train_target, copy_test_target = train_test_split(
    copy_features, target, test_size=0.25, random_state=0
)
copy_forest = RandomForestRegressor(n_estimators=200, min_samples_leaf=5, random_state=0)
copy_forest.fit(copy_train, copy_train_target)

copy_result = permutation_importance(copy_forest, copy_test, copy_test_target, n_repeats=20, random_state=0)
copy_series = pd.Series(copy_result.importances_mean, index=copy_features.columns)
print("確かめ用の R2", round(r2_score(copy_test_target, copy_forest.predict(copy_test)), 3))
print(copy_series[["bmi", "bmi_copy", "s5"]].round(3))
```

`bmi` と `bmi_copy` の相関は `0.994` です。重要度は、`bmi` が `-0.019`、`bmi_copy` が `0.076`、`s5` が `0.116` でした。元は `bmi` だけで `0.151` だったのに、**2つに分かれて、どちらも小さくなりました**（2つを足しても `0.057` です。このとき、確かめ用の R2 は `0.278` で、ほとんど変わっていません）。1つの列をシャッフルしても、もう1つの列が代わりをするので、点数があまり下がらないのです。どちらの列に多く頼るかは、木の作られ方による偶然です。

`bmi` の `-0.019` のような**負の値**は、「シャッフルしたほうが、確かめ用の点数がわずかに上がった」という意味です。この森は `bmi` より `bmi_copy` に多く頼っているので、`bmi` をシャッフルしても点数はほとんど変わらず、偶然の上がり下がりが表に出ます。負の値は「マイナスに効く」という意味ではなく、0 に近い（モデルがほとんど頼っていない）と読みます。第15回「決定木とランダムフォレスト」でも、似た列で重要度が分散することを見ました。ここでは、それが確かめ用の点数でも起き、負の値まで出ることを確かめました。

つまり、**重要度が小さい列は、「役に立たない列」とは限りません**。似た列は、まとめて（1つのグループとして）考える必要があります。

### 重要度のまとめ

- 方法1（`feature_importances_`）：練習用だけで決まる。値の種類が多い列を高く出しやすい。乱数の列にも値が付く
- 方法2（`permutation_importance`）：確かめ用で計れる。偏りは小さいが、似た列があると分け合われる。ばらつきも見る

### やってみよう

`permutation_importance(noisy_forest, noisy_test, ...)` の `n_repeats=20` を `n_repeats=5` に変えると、`importances_std` がどうなるか見てみましょう。

## 部分依存プロットと ICE：特徴量を変えると、予測はどう変わるか

重要度は「その列が大事か」を1つの数で表すだけで、「**大きくなると予測が上がるのか、下がるのか**」は分かりません。それを見るのが、**部分依存プロット**（partial dependence plot、PDP）と **ICE**（individual conditional expectation）です。

作り方は、次のとおりです。ある特徴量（たとえば `bmi`）を、練習用の**全員**で、同じ値に置き換えます。その状態で、予測を出して平均を取ります。置き換える値を少しずつ動かして、予測の平均を線でつなぐと、PDP になります。一方、**平均を取る前の、1人ずつの線**が ICE です。

まず、ここでは手で計算してみます。

```python
bmi_values = np.quantile(train_features["bmi"], [0.05, 0.25, 0.5, 0.75, 0.95])   # bmi の小さい方から大きい方まで

for value in bmi_values:
    replaced = train_features.copy()
    replaced["bmi"] = value                                  # 全員の bmi を、この値に置き換える
    predictions = forest_model.predict(replaced)
    print(round(value, 3), " 予測の平均", round(predictions.mean(), 1),
          " 1人ずつの最小〜最大", round(predictions.min()), "〜", round(predictions.max()))
```

`bmi` を `-0.067`（小さい）にそろえると、予測の平均は `125.8`、`0.087`（大きい）にそろえると `200.2` です。`bmi` が大きいほど、予測が上がっています（`-0.067` は、`bmi` のデータの中で小さい方から 5% の値です）。1人ずつの最小〜最大は、`62`〜`211` から `132`〜`293` までと、人によって幅があります。

次に、`PartialDependenceDisplay` で、PDP と ICE をまとめて描きます。`kind="both"` は、ICE の線と、その平均（PDP）の両方を描く指定です。ICE の線は、見やすくするため、40人ぶんだけ描きます（`subsample`。平均の線は、練習用の全員で計算します）。

```python
fig, axes = plt.subplots(1, 2, figsize=(10, 4), sharey=True)
PartialDependenceDisplay.from_estimator(
    forest_model, train_features, ["bmi", "s5"], kind="both",
    subsample=40, random_state=0, ax=axes,
)
axes[0].set_ylabel("予測（1年後の病気の進み具合）")
plt.tight_layout()
plt.show()
```

薄い細い線が ICE（1人ずつ）、点線（図の中の説明で `average`）が PDP（全員の平均）です（色や線の形は、ライブラリの版で変わることがあります）。`bmi` も `s5` も、大きくなると予測が上がっていく線が多いです。ICE の線が、平均の線とほぼ平行なら、「全員が同じように反応している」と読めます。線の形がばらばらなら、平均の線は、人による違いを隠しています。

### 部分依存プロットの注意：現実にない組み合わせも平均している

PDP は、「全員の `bmi` を、同じ値に置き換える」ので、**現実にはほとんどない組み合わせの人**も、平均に入ります。相関の強い `s1` と `s2` で確かめます。練習用の中で、`s1` が上位 10% で、かつ `s2` が下位 25% の人が、何人いるかを数えます。

```python
high_s1 = train_features["s1"] > train_features["s1"].quantile(0.9)     # s1 が上位 10%
low_s2 = train_features["s2"] < train_features["s2"].quantile(0.25)     # s2 が下位 25%

print("実際にいる人数", int((high_s1 & low_s2).sum()), "人（練習用", len(train_features), "人のうち）")
print("s1 と s2 が無関係なら、およそ", round(high_s1.sum() * low_s2.mean(), 1), "人")
```

実際は `0` 人で、無関係なら `8.3` 人くらいのはずです。`s1` の PDP を描くと、「`s1` が高いのに `s2` は低い」ような**データに無い人**の予測も、平均に入ります。そこでの予測は、データが無い所のモデルの外挿（学んでいない範囲の予測）なので、あまり信用できません。相関の強い特徴量の PDP は、慎重に読みます。

### やってみよう

`["bmi", "s5"]` を `["bp", "s3"]` に変えて、PDP と ICE を描いてみましょう。上がる線ですか、下がる線ですか。

## 1件ずつの説明：SHAP という方法

ここまでの方法は、モデル**全体**で、どの特徴量が効いているかを見るものでした。「この人の予測は、なぜ高く出たのか」を1件ずつ説明する方法に、**SHAP**（シャップ）があります。考え方は、次のとおりです。

- 予測値は、「全員の平均的な予測」から出発して、特徴量ごとに「このぶん上げた・下げた」を足し合わせた結果だ、と考える
- 各特徴量の「上げ下げ」は、その特徴量を入れる順番による差が出ないよう、あらゆる入れ方で平均して決める（協力ゲームの「シャープレイ値」という考え方を、特徴量に当てはめたもの）

使うには、ライブラリ `shap` を使います（Colab に入っていないときは、`!pip install shap`）。データの件数や特徴量が多いと、計算に時間がかかることがあります。この教材では動かしません。名前と考え方だけ知っておけば十分です。「必要になったら AI に聞く」ところです。SHAP も、PDP と同じく**モデルが何を使っているか**の説明で、現実の因果ではありません。似た列があると、上げ下げが2つの列に分け合われることも、並べ替えの重要度と同じです。

## 大事な注意：「モデルが使っている」と「変えれば変わる」は別

ここまでの方法はすべて、「**モデルが**どの特徴量を使って予測しているか」を調べます。「その特徴量を**変えれば、現実の結果が変わる**」（因果）ではありません。

疑似データで、答えが分かっている場合に確かめます。次の世界を作ります。

- `a`：結果を上げる原因。結果 = `3 × a` に効く
- `b`：結果に **U 字（2乗）** で効く。結果 = `b の2乗` を足す（`b` が 0 から離れるほど上がる）
- `c`：`a` とほとんど同じ値（`a` に小さな乱数を足したもの）。結果には**効かない**
- `z`：乱数。結果には効かない

つまり、結果 = `3 × a + b の2乗 + 誤差` です。

```python
rng = np.random.default_rng(0)
size = 600
col_a = rng.normal(size=size)
col_b = rng.normal(size=size)
col_c = col_a + rng.normal(0, 0.1, size)       # a のほぼコピー（結果には効かない）
col_z = rng.normal(size=size)                  # 乱数
outcome = 3 * col_a + col_b ** 2 + rng.normal(0, 0.5, size)

fake_features = pd.DataFrame({"a": col_a, "b": col_b, "c": col_c, "z": col_z})
fake_train, fake_test, fake_train_outcome, fake_test_outcome = train_test_split(
    fake_features, outcome, test_size=0.3, random_state=0
)

fake_forest = RandomForestRegressor(n_estimators=200, min_samples_leaf=5, random_state=0)
fake_forest.fit(fake_train, fake_train_outcome)
fake_linear = LinearRegression().fit(fake_train, fake_train_outcome)
print("確かめ用の R2  森", round(r2_score(fake_test_outcome, fake_forest.predict(fake_test)), 3),
      " 線形", round(fake_linear.score(fake_test, fake_test_outcome), 3))

fake_result = permutation_importance(fake_forest, fake_test, fake_test_outcome, n_repeats=20, random_state=0)
print(pd.DataFrame({
    "森：不純度": fake_forest.feature_importances_,
    "森：並べ替え": fake_result.importances_mean,
    "線形の係数": fake_linear.coef_,
}, index=fake_features.columns).round(2))
```

確かめ用の R2 は、森が `0.895`、線形が `0.793` です。重要度と係数は、次のようになります。

- **`c`**：結果には効かないのに、森の不純度の重要度は `0.21`、並べ替えは `0.11` と、どちらも**小さくない**。`a` の代わりをしているからです。`a` の並べ替えが `0.92` と大きいのは、`c` が代わりをしても、まだ足りないためです。線形の係数でも、`c` に `0.33` が付き、`a`（`2.59`）と足すと、ほぼ本当の `3` になります。どのモデルも `c` を「使っている」けれど、`c` を変えても、現実の結果は変わりません
- **`b`**：結果への効き方は、2乗の U 字です。線形の係数は `-0.00`（ほぼ0）で、「効かない」と読みたくなりますが、並べ替えでは `0.16` と、ちゃんと出ます。線形の係数は、直線の傾きしか表せません。U 字では、`b` がマイナスの側では下がり、プラスの側では上がるので、1本の直線を引くと、傾きはほぼ 0 になります。なお、不純度では `0.10` で、`c`（`0.21`）より小さく出ています
- **`z`**：乱数の列は、どの方法でもほぼ 0 です

`b` の PDP も描きます。`b` を決まった値にそろえたときの、予測の平均です。

```python
for value in [-2, -1, 0, 1, 2]:
    replaced = fake_train.copy()
    replaced["b"] = value
    print("b =", value, " 予測の平均", round(fake_forest.predict(replaced).mean(), 2))
```

`b = 0` で `0.23` と最小になり、`b = -2` で `2.32`、`b = 2` で `2.56` と、両側で上がります。本当の式の `b の2乗`（`4`、`1`、`0`、`1`、`4`）に近い、U 字です。両端が `4` より小さいのは、`b` が ±2 のあたりはデータがまばらで、木のモデルは、データの端では予測が平らになりやすいためだと考えられます。

この疑似データでは、「結果を決めているのは `a` と `b`、`c` は何もしていない」と、私たちは知っています。でも、実際のデータでは、**それを知りません**。重要度や PDP を見ただけでは、「`c` が結果を動かしている」のか「`c` は `a` の代わりをしているだけ」なのかを区別できません。

守る決まりは、次のとおりです。

- 重要度・PDP・SHAP の結果から、「この特徴量を変えれば、結果が変わる」とは言えない。言えるのは、「このモデルは、この特徴量を使って予測している」まで
- 「変えると結果が変わるか」を調べるには、別の考え方（ランダム化した実験や、因果推論の方法）が要る。教材6「因果推論」の第2回「相関と因果の違い」から読める
- 点数が低いモデルや、確かめ用で当たらないモデルの重要度は、あまり信用しない

## 実例：予測の根拠を、3つの方法でそろえて見る

最後に、糖尿病のデータで、これまでの方法を並べます。ランダムフォレストの確かめ用の並べ替え重要度の上位と、線形回帰の標準化した係数の上位が、どれくらい重なるかを見ます。

```python
forest_permutation = permutation_importance(forest_model, test_features, test_target, n_repeats=20, random_state=0)
summary = pd.DataFrame({
    "森：並べ替え": forest_permutation.importances_mean,
    "森：不純度": forest_model.feature_importances_,
    "線形：標準化した係数": standard_coef,
}, index=features.columns)

print(summary.sort_values("森：並べ替え", ascending=False).round(3))
```

森の並べ替えでは、上位が `bmi`、`s5`、`bp` です。線形の標準化した係数でも、`s5`、`bmi` は上位2つで、`bp` も4位に入ります（`s1` と `s2` は、先の節のとおり、割り振りが不安定です）。**方法やモデルが違っても上位に来る列は、どのモデルも予測に頼っている**と、少し自信を持って読めます。ただし、ここまでの注意のとおり、これは「予測に役立つ列」であって、`bmi` を下げれば病気の進み具合が下がる、という意味ではありません。

## 例題

### 問1（コードを少し変える）

本文の、`bmi` を 100 倍する例を、`s5` を 1000 倍する例に変えてください。`s5` の元の係数（`703.2`）と、1000 倍した後の係数を表示します。さらに、1000 倍したデータで、本文と同じように標準化してから学習し（`make_pipeline(StandardScaler(), LinearRegression())`）、`s5` の係数を表示して、元のデータで標準化したときの係数（`standard_coef["s5"]`）と比べます。

```python
# 例：本文の bmi を 100 倍するとき
example_train = train_features.copy()
example_train["bmi"] = example_train["bmi"] * 100
example_coef = pd.Series(LinearRegression().fit(example_train, train_target).coef_, index=features.columns)
print(round(example_coef["bmi"], 1))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。LinearRegression の係数が、特徴量の単位を変えるとどう変わるかを、`s5` の列を 1000 倍して確かめたいです。答えは言わずに、ヒントを 1 つだけください。」

### 問2（コードを少し変える）

本文の `noisy_forest` の並べ替え重要度を、**確かめ用ではなく、練習用**（`noisy_train`、`noisy_train_target`）で計算してください。`noise_cont` と `noise_bin` の重要度（平均）を、確かめ用で計算した値（`0.000` と `0.009`）と比べます。

```python
# 例：本文の確かめ用での計算
example_result = permutation_importance(noisy_forest, noisy_test, noisy_test_target, n_repeats=20, random_state=0)
print(pd.Series(example_result.importances_mean, index=noisy_features.columns)[["noise_cont", "noise_bin"]].round(3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。permutation_importance を、練習用のデータで計算して、確かめ用で計算したときと比べたいです。どの引数を変えればよいか、答えは言わずに、ヒントを 1 つだけください。」

### 問3（自分で書く）

糖尿病の `forest_model` で、`bp`（血圧）の部分依存を、本文の手計算の方法で出してください。`bp` を、練習用の `bp` の 5%、25%、50%、75%、95% 点の5つの値にそろえて、予測の平均を表示します。値が大きくなると、予測の平均は上がりますか、下がりますか。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。学習済みのモデルで、ある特徴量を全員同じ値に置き換えて、予測の平均を出すことを、いくつかの値で繰り返したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問4（自分で書く）

糖尿病のデータで、`GradientBoostingRegressor(n_estimators=200, max_depth=2, random_state=0)` を練習用で学習してください。これは、第16回「勾配ブースティング」で使った `HistGradientBoostingRegressor` と同じ考え方の、scikit-learn の別の道具です（数の列を区間に区切らずに、分ける場所を探します。木の数は、`max_iter` ではなく `n_estimators` で決めます）。確かめ用の R2 を表示し、確かめ用で `permutation_importance`（`n_repeats=20`、`random_state=0`）を計算して、重要度の大きい上位3つを表示します。本文のランダムフォレストの上位（`bmi`、`s5`、`bp`）と、同じでしょうか。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。GradientBoostingRegressor を学習して、確かめ用の R2 と、permutation_importance の上位3つの列名を表示したいです。答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- 線形モデルの係数は、標準化してから比べる（単位で変わるため）。相関の強い列があると、係数の割り振りが不安定になる（取り直しで動く）。1つずつ読まない
- 木の重要度は、不純度の減り方（練習用だけ。値の種類が多い列や乱数の列を高く出しやすい）と、並べ替え（確かめ用で計れる。似た列があると分け合われる）がある。ばらつきも見る。部分依存プロットと ICE は、特徴量を動かしたときの予測の変わり方を見る道具で、現実にない組み合わせも平均に入る
- 重要度・部分依存・SHAP は、「モデルが何を使っているか」であって、「変えれば現実の結果が変わる」ではない。それを調べるには、教材6「因果推論」の考え方が要る

## 解答

### 問1の解答

```python
scaled_s5_train = train_features.copy()
scaled_s5_train["s5"] = scaled_s5_train["s5"] * 1000
s5_coef = pd.Series(LinearRegression().fit(scaled_s5_train, train_target).coef_, index=features.columns)

print("元の s5 の係数      ", round(original_coef["s5"], 1))
print("1000倍した s5 の係数", round(s5_coef["s5"], 3))

scaled_s5_model = make_pipeline(StandardScaler(), LinearRegression()).fit(scaled_s5_train, train_target)
scaled_s5_coef = pd.Series(scaled_s5_model[-1].coef_, index=features.columns)
print("1000倍してから標準化した s5 の係数", round(scaled_s5_coef["s5"], 1))
print("元のデータで標準化した s5 の係数  ", round(standard_coef["s5"], 1))
```

出力は、`703.2`、`0.703`、`34.5`、`34.5` です。1000 倍すると、係数は 1000 分の 1 になります。標準化すると、1000 倍した列も、平均 0、ばらつき 1 にそろえ直されるので、単位の違いが打ち消され、係数は `34.5` のままです。

### 問2の解答

```python
train_result = permutation_importance(noisy_forest, noisy_train, noisy_train_target, n_repeats=20, random_state=0)
print(pd.Series(train_result.importances_mean, index=noisy_features.columns)[["noise_cont", "noise_bin"]].round(3))
```

出力は、`noise_cont` が `0.030`、`noise_bin` が `0.011` です。確かめ用では `noise_cont` が `0.000` でしたから、練習用で計ると、乱数の細かい数値の列が、**高く**出ました（`noise_bin` は、ほぼ同じです）。木は練習用の乱数に合わせて学習しているので、練習用で計った重要度には、「練習用を覚えるのに使った度合い」も混ざります。重要度は、学習に使っていない確かめ用で計ります。

### 問3の解答

```python
bp_values = np.quantile(train_features["bp"], [0.05, 0.25, 0.5, 0.75, 0.95])
for value in bp_values:
    replaced = train_features.copy()
    replaced["bp"] = value
    print(round(value, 3), round(forest_model.predict(replaced).mean(), 1))
```

出力は、5つの値（`-0.073`、`-0.037`、`-0.006`、`0.032`、`0.082`）に対して、予測の平均が `143.0`、`145.8`、`147.2`、`157.6`、`168.4` です。`bp` が大きくなるほど、予測の平均は上がります。ただし、上がり方は `bmi`（`125.8` から `200.2`）より小さく、実例の節の、この森の並べ替えの重要度（`bmi` が `0.155`、`bp` が `0.031`）の大小と合っています。

### 問4の解答

```python
boosting_model = GradientBoostingRegressor(n_estimators=200, max_depth=2, random_state=0)
boosting_model.fit(train_features, train_target)
print("確かめ用の R2", round(r2_score(test_target, boosting_model.predict(test_features)), 3))

boosting_result = permutation_importance(boosting_model, test_features, test_target, n_repeats=20, random_state=0)
boosting_series = pd.Series(boosting_result.importances_mean, index=features.columns)
print(boosting_series.sort_values(ascending=False).head(3).round(3))
```

確かめ用の R2 は `0.247`、上位3つは `s5`（`0.155`）、`bmi`（`0.151`）、`sex`（`0.043`）です。`s5` と `bmi` が上位なのは森と同じですが、3位は、森では `bp`、ここでは `sex` です。3位以下は値が小さく（`0.04` 前後）、ばらつきも大きいので、順位は入れ替わりやすいと読みます。R2 も、森（`0.266`）と同じく低いので、どちらの重要度も、あまり強くは信用できません。

次の回：第19回「時系列の予測」
