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

# 教材4「機械学習」第4回　回帰

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/04_regression.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 直線の回帰が「誤差の2乗の和を小さくする」ことで決まると説明でき、係数と切片の読み方が分かる
- 平均絶対誤差（MAE）、RMSE、決定係数 R² の意味と注意点が分かり、確かめ用のデータで評価できる
- 複数の特徴量の回帰を動かし、残差を図で見て、多項式で曲線を当てはめるときの過学習の入り口が分かる

## 先に済ませておく回

- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材4 第2回「機械学習とは」
- 教材4 第3回「データを眺める」

## 回帰とは：数を予想する

第2回「機械学習とは」で見たとおり、答え（ラベル）が**数**のときの教師あり学習を、**回帰**と呼びます。勉強時間から点数を、広さと駅からの距離から家賃を、のように、連続した数を予想する問題です。

この回では、まず「特徴量が1つ、予想の式が直線」という、いちばん単純な回帰を、図と数で見ます。そのあと、特徴量を増やし、直線でなく曲線にします。作る、`fit`、`predict`、評価の流れは、第2回「機械学習とは」と同じです。新しく出てくる道具（`mean_squared_error`、`r2_score`、`PolynomialFeatures`、`make_pipeline` など）は、出てきたところで断ります。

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

from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_absolute_error
```

## 直線を当てはめる：最小二乗法

6人の勉強時間と、試験の点数のデータで考えます（この回のために作った小さなデータです）。

```python
hours_small = np.array([1, 2, 3, 4, 5, 6])          # 勉強時間（時間）
points_small = np.array([45, 52, 50, 63, 66, 75])   # 試験の点数

plt.figure(figsize=(5, 4))
plt.scatter(hours_small, points_small)
plt.xlabel("勉強時間（時間）")
plt.ylabel("試験の点数")
plt.show()
```

右上がりに並んでいます。ここに、直線を1本引いて、「勉強時間から点数を予想する式」にします。直線は、**傾き** `a` と **切片** `b`（`x` が 0 のときの高さ）を決めれば1本に決まり、予想の点数は `a × 勉強時間 + b` です。

では、どの直線が良いのでしょうか。直線を決めたとき、各人の本当の点数と、直線が出す予想の差を**誤差**と呼びます（図では縦の線の長さです）。誤差が全体として小さい直線ほど良い、と考えます。そこで、誤差を**2乗して、全部足した数**（誤差の2乗の和）を、直線の悪さの目安にします。2乗するのは、プラスの誤差とマイナスの誤差が打ち消し合わないようにするためと、大きな外れを重く見るためです。この和を最小にする直線を求める方法が、**最小二乗法**です。

2本の直線を、図と数で比べてみます。

```python
def sum_of_squares(slope, intercept):
    # 傾きと切片を決めたときの、誤差の2乗の和
    predicted = slope * hours_small + intercept
    return np.sum((points_small - predicted) ** 2)

# 直線A：傾き 5、切片 40（目で見て、それらしく引いた直線）
# 直線B：傾き 8、切片 35（急すぎる直線）
print(sum_of_squares(5, 40))
print(sum_of_squares(8, 35))
```

直線Aは `64`、直線Bは `247` です（`np.sum` は、配列の合計を求めます）。Aのほうが、誤差の2乗の和が小さいので、良い直線だといえます。次に、最小二乗法で決まる直線を、`LinearRegression` で求めます。`LinearRegression` の特徴量は、行が1人分、列が特徴量の、2次元の表の形で渡します。`hours_small.reshape(-1, 1)` は、6個の数を、6行1列の表に並べ直す書き方です（`reshape` は教材1 第1部 第10回「NumPy」で習いました。`-1` は「行の数は、要素の数から自動で決めて」という意味です）。

```python
line_model = LinearRegression()
line_model.fit(hours_small.reshape(-1, 1), points_small)   # 特徴量は2次元の表の形にする

best_slope = float(line_model.coef_[0])
best_intercept = float(line_model.intercept_)
print(round(best_slope, 2), round(best_intercept, 2))
print(round(sum_of_squares(best_slope, best_intercept), 1))
```

傾きは `5.86`、切片は `38.0`、誤差の2乗の和は `45.1` です。直線Aの `64` より小さくなりました。`LinearRegression` は、誤差の2乗の和がいちばん小さくなる傾きと切片を、計算で直接求めています（試行錯誤で探しているのではありません）。直線Aと最小二乗の直線、それぞれの誤差を図にします。

```python
fig, axes = plt.subplots(1, 2, figsize=(10, 4), sharey=True)

for ax, (slope, intercept, title) in zip(
    axes,
    [(5, 40, "直線A（傾き 5、切片 40）"),
     (best_slope, best_intercept, "最小二乗の直線")],
):
    predicted = slope * hours_small + intercept
    ax.scatter(hours_small, points_small, zorder=3)
    ax.plot([0, 7], [intercept, slope * 7 + intercept], color="tab:red")
    ax.vlines(hours_small, points_small, predicted, color="gray")   # 誤差を縦線で表す
    ax.set_title(f"{title}\n誤差の2乗の和：{np.sum((points_small - predicted) ** 2):.1f}")
    ax.set_xlabel("勉強時間（時間）")

axes[0].set_ylabel("試験の点数")
plt.show()
```

灰色の縦線が誤差です。左の直線Aと、右の最小二乗の直線では、縦線の長さの合計が少し違います。右のほうが、縦線を2乗して足した数が小さくなっています。この回は、これ以上の数式には入りません。「誤差の2乗の和を小さくする直線を、計算で求める」と覚えておけば十分です。

### やってみよう

直線Cとして、傾き `6`、切片 `38` で `sum_of_squares(6, 38)` を計算してみましょう（`47` になります）。最小二乗の直線の `45.1` に近いものの、少しだけ大きいことを確かめます。

## 係数と切片の読み方

第2回「機械学習とは」で使った、40人分の勉強時間と点数のデータを作り直します（作り方は同じです。点数は「5 × 勉強時間 + 40」に、乱数のばらつきを足したものです）。

```python
rng = np.random.default_rng(0)
study_hours = rng.uniform(1, 10, size=(40, 1))
exam_points = 5 * study_hours[:, 0] + 40 + rng.normal(0, 5, size=40)

points_model = LinearRegression()
points_model.fit(study_hours, exam_points)

print(round(float(points_model.coef_[0]), 2))    # 傾き（係数）
print(round(float(points_model.intercept_), 2))  # 切片
```

傾きは `5.26`、切片は `39.99` 付近です。第2回「機械学習とは」では、40人のうち30人だけで学習したので、少し違う数でした。ここでは40人全員で学習しています。

- **係数（傾き）**：特徴量が1増えたとき、予想が何増えるか。ここでは、勉強時間が1時間増えると、予想の点数が約 `5.3` 点上がる、という読み方になります
- **切片**：特徴量が 0 のときの予想。ここでは、勉強時間 0 時間の予想が約 `40` 点です

読むときの注意が2つあります。1つ目は、係数は「予想の式の中での違い」で、**勉強時間を増やせば点数が上がる**という因果（原因と結果）までは教えてくれないことです（第3回「データを眺める」で、相関は因果ではない、と見たのと同じ注意です）。2つ目は、切片が、データのない範囲の予想になりうることです。このデータの勉強時間は 1〜10 時間なので、0 時間の予想は、データの外へ出ています。切片は、「直線を `x = 0` まで延ばしたときの高さ」であり、意味のある数とは限りません。

### やってみよう

`points_model.predict([[0]])` を実行して、切片と同じ数になることを確かめましょう（特徴量が 0 の予想が、切片です）。

## 回帰の評価：MAE、RMSE、R²

予想がどれくらい外れているかを、1つの数にまとめる方法を整理します。第2回「機械学習とは」では、平均絶対誤差だけを使いました。ここで、仲間を増やします。以降は、第3回「データを眺める」でも使った糖尿病データを使います。特徴量のうち、まず `bmi` だけで、1年後の病気の進み具合 `target` を予想します。

```python
from sklearn.datasets import load_diabetes

diabetes_bunch = load_diabetes(as_frame=True)
diabetes_features = diabetes_bunch.data     # 特徴量の表（10列）
diabetes_target = diabetes_bunch.target     # ラベル（進み具合）

features_train, features_test, target_train, target_test = train_test_split(
    diabetes_features, diabetes_target, test_size=0.25, random_state=0
)
print(features_train.shape, features_test.shape)
```

`(331, 10) (111, 10)` と出ます。練習用が331人、確かめ用が111人です。`bmi` の1列だけで学習して、確かめ用で予想します。

```python
bmi_model = LinearRegression()
bmi_model.fit(features_train[["bmi"]], target_train)   # 二重の [[ ]] で、1列の表として取り出す
target_predicted = bmi_model.predict(features_test[["bmi"]])
```

確かめ用での、予想と本当の値を、いくつかの数で評価します。

- **平均絶対誤差（MAE）**：誤差の大きさ（絶対値）の平均。ラベルと同じ単位で読めます
- **平均二乗誤差（MSE）**：誤差の2乗の平均。最小二乗法で小さくしている数と同じ種類です。単位が2乗になるので、読みにくくなります
- **RMSE**：MSE の平方根。単位がラベルと同じに戻ります。RMSE は MAE より小さくなることはなく、大きな外れがあるほど、MAE より大きく出ます
- **決定係数 R²**：「ラベルの平均だけを予想し続ける」予想に比べて、誤差の2乗の和がどれだけ減ったかを表す数です。1 に近いほど、平均だけの予想より良く、0 は平均だけの予想と同じ程度です

```python
from sklearn.metrics import mean_squared_error, r2_score

mae_value = mean_absolute_error(target_test, target_predicted)
mse_value = mean_squared_error(target_test, target_predicted)
rmse_value = mse_value ** 0.5   # 0.5乗は、平方根と同じ
r2_value = r2_score(target_test, target_predicted)

print("MAE ", round(float(mae_value), 1))
print("MSE ", round(float(mse_value), 1))
print("RMSE", round(float(rmse_value), 1))
print("R2  ", round(float(r2_value), 3))
```

MAE は `53.3`、MSE は `4181.4`、RMSE は `64.7`、R² は `0.158` です（分け方や scikit-learn の版で、値が変わることがあります）。ラベルの範囲は 25〜346 ほどなので、予想は平均して 50 あまり外れる、と読めます。R² の意味を確かめるため、R² の定義どおりに手で計算してみます。

```python
# 「確かめ用の平均だけを予想する」ときの、誤差の2乗の和
sum_baseline = np.sum((target_test - target_test.mean()) ** 2)
# モデルの、誤差の2乗の和
sum_model = np.sum((target_test - target_predicted) ** 2)

print(round(float(1 - sum_model / sum_baseline), 3))
```

`0.158` と出て、`r2_score` と一致します。つまり、`bmi` だけの直線を使うと、平均だけを予想するときに比べて、誤差の2乗の和が約 16% 減った、ということです。

R² を読むときの注意があります。

- R² は、練習用と確かめ用で値が変わります。評価は**確かめ用**で行います
- R² は、確かめ用のデータの散らばり方にも左右されます。別のデータの R² と、単純には比べられません
- モデルが平均だけの予想より悪いと、R² は**マイナス**になることがあります（確かめ用では起こります）
- R² が高くても、予想が実用に足りるとは限りません。何点の誤差まで許せるかは、MAE や RMSE を、ラベルの単位で見て決めます
- R² が高いことは、因果があることを意味しません

### やってみよう

練習用のほうでも評価してみましょう。`r2_score(target_train, bmi_model.predict(features_train[["bmi"]]))` です。確かめ用の `0.158` より高い `0.391` 付近になります。練習用での点数は、学習に使ったデータなので、確かめ用より良く出やすい、と第2回「機械学習とは」で見ました。ただし、`bmi` だけの直線は、練習用を覚えるほど複雑ではありません。ここでの差の多くは、どの人が確かめ用に入ったかという、分け方の偶然によるものです（`random_state` を変えると、差は小さくなったり、逆に確かめ用のほうが高くなったりします）。

## 複数の特徴量で回帰する

特徴量が複数あるときも、予想の式は、特徴量ごとに係数をかけて足す形です。

予想 ＝ 係数1 × 特徴量1 ＋ 係数2 × 特徴量2 ＋ … ＋ 切片

`LinearRegression` は、特徴量の列を増やして渡すだけで使えます。糖尿病データの10個の特徴量を、全部使ってみます。

```python
full_model = LinearRegression()
full_model.fit(features_train, target_train)
full_predicted = full_model.predict(features_test)

print("MAE ", round(float(mean_absolute_error(target_test, full_predicted)), 1))
print("RMSE", round(float(mean_squared_error(target_test, full_predicted) ** 0.5), 1))
print("R2  ", round(float(r2_score(target_test, full_predicted)), 3))
```

MAE は `45.1`、RMSE は `56.4`、R² は `0.359` です。`bmi` だけのとき（MAE `53.3`、RMSE `64.7`、R² `0.158`）より、誤差が小さくなりました。確かめ用で評価した数なので、特徴量を増やして、予想が良くなったと見てよいでしょう。係数を見ます。

```python
coef_table = pd.Series(full_model.coef_, index=features_train.columns)
print(coef_table.round(1))
print(round(float(full_model.intercept_), 1))   # 切片
```

`bmi` は `593.4`、`s5` は `703.2` で、プラスの大きな係数です。`s1` は `-560.2` で、マイナスの大きな係数です。

特徴量が複数あるときの係数は、「**ほかの特徴量を同じ値に固定したまま**、その特徴量だけを1増やしたとき、予想がどれだけ変わるか」と読みます。`bmi` の係数 `593.4` は、`bmi` だけで学習したときの係数（次のコードで見る `1016.9`）とは違います。ほかの特徴量を一緒に入れると、`bmi` と一緒に動く特徴量の分が、そちらの係数に分かれるからです。なお、実際のデータでは、1つの特徴量だけが変わってほかが変わらない、ということが起こりにくい場合もあります。

係数を比べるときの注意が2つあります。

**1つ目は、単位です。** 係数は、「その特徴量が1増えたときの予想の変化」なので、特徴量の単位（桁）に左右されます。たとえば、`bmi` を100倍した列で学習すると、係数は100分の1になります。

```python
bmi_x100_model = LinearRegression()
bmi_x100_model.fit(features_train[["bmi"]] * 100, target_train)

print(round(float(bmi_model.coef_[0]), 1))        # 元の bmi の係数
print(round(float(bmi_x100_model.coef_[0]), 1))   # 100倍した bmi の係数
print(bmi_x100_model.predict(features_test[["bmi"]] * 100)[:3].round(1))   # 予想（最初の3人）
print(bmi_model.predict(features_test[["bmi"]])[:3].round(1))
```

係数は `1016.9` と `10.2` で、100分の1になります。予想は、どちらも `[259.8 214.9 162.3]` で同じです。同じモデルなのに、係数の見かけの大きさは変わります。ですので、**単位がばらばらの特徴量の係数を、大きさでそのまま比べてはいけません**（身長 cm と体重 kg の係数など）。今回の糖尿病データは、第3回「データを眺める」で見たとおり、特徴量が平均 0 で、ばらつきの大きさがそろえてあるので、単位の問題はありません（ただし、次の2つ目の注意は残ります）。単位の違う特徴量では、先に、平均 0・ばらつき 1 にそろえる（標準化する）ことがよく行われます（第14回「データの前処理」で扱います）。

**2つ目は、特徴量どうしの相関です。** `s1` と `s2` は、相関が強い特徴量（相関係数は `0.90` ほど）です。

```python
print(round(float(diabetes_features["s1"].corr(diabetes_features["s2"])), 2))
```

このように、似た動きをする特徴量が混ざっていると、係数が「`s1` は大きなマイナス、`s2` は大きなプラス」のように、お互いを打ち消すように大きく出ることがあります。係数の符号と大きさを、「その特徴量の効き目」として、そのまま読むのは危険です。使う特徴量を入れ替えたり、データを少し変えたりしたときに、係数が大きく動くこともあります。

### やってみよう

`full_model.coef_` の代わりに、`np.abs(full_model.coef_)` を使って、係数の大きさが大きい特徴量を、順に並べてみましょう（`pd.Series(np.abs(full_model.coef_), index=features_train.columns).sort_values(ascending=False)`）。そのうえで、上の2つの注意を踏まえると、この並び順をどこまで信用してよいか、考えてみましょう。

## 残差を見る

予想と本当の値の差を、**残差**と呼びます（残差 ＝ 本当の値 － 予想）。MAE や R² は1つの数にまとめてしまうので、どんな外れ方をしているのかは分かりません。残差を図にすると、モデルの弱点が見えることがあります。

次の図は、横軸を予想、縦軸を残差にした散布図（**残差プロット**）と、残差のヒストグラムです。

```python
residual = target_test - full_predicted   # 残差（確かめ用）

fig, axes = plt.subplots(1, 2, figsize=(10, 4))

axes[0].scatter(full_predicted, residual, alpha=0.6)
axes[0].axhline(0, color="tab:red")   # 残差が 0 の線
axes[0].set_xlabel("予想")
axes[0].set_ylabel("残差（本当の値 − 予想）")
axes[0].set_title("残差プロット")

axes[1].hist(residual, bins=15)
axes[1].set_xlabel("残差")
axes[1].set_ylabel("人数")
axes[1].set_title("残差の分布")

plt.tight_layout()
plt.show()
```

残差プロットで見るのは、次の点です。

- 点が、0 の線の上下に、偏りなく散らばっているか。残差が曲線のような形に並んでいたら、直線では表せない関係が残っている、というしるしです
- 予想が大きいところで、残差の散らばりが広がっていないか。広がっていたら、予想が大きいところほど、外れやすいということです
- 飛び抜けて大きな残差の点が、少数ないか。そのような点は、外れ値かもしれません

実際の図を見ると、残差は 0 のまわりに散らばっていて、はっきりした曲線の形は見えません。ただ、散らばりは小さくありません（MAE が `45` 付近だったことと合っています）。残差が `-100` より下の点が4つあり（ヒストグラムでは、左に離れた棒です）、どれも予想が 200 付近以上のところにあります。予想が高い人の中に、本当の値が予想よりかなり低かった人がいる、ということです。この図だけで、直線のモデルがこのデータに最適だとまでは言えません。

### やってみよう

`np.abs(residual).sort_values(ascending=False).head()` で、残差の大きさが大きい人を5人見てみましょう。`residual` は pandas の Series なので、元の表の番号（行の名前）が付いています。その番号を使って、`diabetes_features.loc[番号]` で、その人の特徴量を見られます。

## 多項式で、曲線を当てはめる

ここまでは、特徴量の1次の式（直線）だけを使ってきました。データが曲線のように並んでいるときは、直線ではうまく当てはまりません。そこで、特徴量の2乗、3乗…の列を作って足す、という方法があります。たとえば、`x` が1つの特徴量のとき、`x`、`x²`、`x³` の3列を作って回帰すると、予想は3次の式（`a1 × x + a2 × x² + a3 × x³ + 切片`）になり、曲線を描けます。係数を決める部分は、これまでと同じ `LinearRegression` です。

特徴量を2乗・3乗した列を作る道具が、`PolynomialFeatures` です（`degree=3` なら、3乗まで）。作った列を `LinearRegression` に渡す、という2段の処理を1つにまとめるのが `make_pipeline` です（pipeline は、処理をつなげた流れ、という意味です）。まず、曲線を描くデータを作ります。

```python
from sklearn.preprocessing import PolynomialFeatures
from sklearn.pipeline import make_pipeline

rng = np.random.default_rng(0)
curve_x = rng.uniform(0, 1, size=30)
curve_y = np.sin(2 * np.pi * curve_x) + rng.normal(0, 0.25, size=30)   # 波の形に、ばらつきを足す

x_train, x_test, y_train, y_test = train_test_split(
    curve_x.reshape(-1, 1), curve_y, test_size=0.5, random_state=0
)
print(x_train.shape, x_test.shape)
```

30個のデータを、練習用15個、確かめ用15個に分けました（`(15, 1) (15, 1)`）。次数（何乗まで使うか）を 1、3、12 にして、学習します。

```python
def fit_poly(degree):
    # 特徴量を degree 乗まで増やして、直線の回帰に渡す流れを作り、学習する
    poly_model = make_pipeline(PolynomialFeatures(degree), LinearRegression())
    poly_model.fit(x_train, y_train)
    return poly_model

x_line = np.linspace(0, 1, 200).reshape(-1, 1)   # 曲線を描くための、横軸の点

fig, axes = plt.subplots(1, 3, figsize=(13, 4), sharey=True)
for ax, degree in zip(axes, [1, 3, 12]):
    poly_model = fit_poly(degree)
    rmse_train = mean_squared_error(y_train, poly_model.predict(x_train)) ** 0.5
    rmse_test = mean_squared_error(y_test, poly_model.predict(x_test)) ** 0.5
    ax.scatter(x_train, y_train, label="練習用")
    ax.scatter(x_test, y_test, marker="x", color="black", label="確かめ用")
    ax.plot(x_line, poly_model.predict(x_line), color="tab:red")
    ax.set_title(f"{degree}次\n練習用 RMSE {rmse_train:.2f}／確かめ用 RMSE {rmse_test:.2f}")
    ax.set_ylim(-2, 2)
    ax.set_xlabel("x")
axes[0].set_ylabel("y")
axes[0].legend()
plt.show()
```

1次（直線）は、波の形を表せず、練習用でも確かめ用でも、誤差が大きいままです（RMSE は `0.60` と `0.59`）。3次は、波に沿った曲線になり、誤差がだいぶ小さくなります（`0.25` と `0.39`）。12次は、練習用の点にはよく合って、RMSE は `0.10` まで下がります。ところが、確かめ用の RMSE は `1.76` と、1次より大きくなりました（値は、乱数と分け方で変わります）。12次の曲線は、練習用の点にぴったり沿おうとして、右端で急に下がっています（図の縦軸は見やすさのために切ってあるので、曲線が枠の外へ出ている部分もあります）。確かめ用の点（×）は、その右端の近くにもあります。

次数を増やすと、練習用の誤差は小さくなっていきます（使える列が増えるだけなので、大きくはなりません）。ところが、確かめ用の誤差は、あるところから逆に大きくなることがよくあります。次数ごとに並べて見てみます。

```python
results = []
for degree in [1, 3, 5, 9, 12]:
    poly_model = fit_poly(degree)
    results.append({
        "次数": degree,
        "練習用 RMSE": mean_squared_error(y_train, poly_model.predict(x_train)) ** 0.5,
        "確かめ用 RMSE": mean_squared_error(y_test, poly_model.predict(x_test)) ** 0.5,
    })
print(pd.DataFrame(results).round(2))
```

練習用の RMSE は、次数が増えるにつれて `0.60`、`0.25`、`0.11`、`0.10`、`0.10` と下がっていきます。確かめ用は `0.59`、`0.39`、`0.25`、`0.33`、`1.76` で、この分け方では5次が最小です。このように、**練習用のデータに合わせすぎて、初めて見るデータで当たらなくなる**ことを、**過学習**と呼びます。曲線の複雑さ（ここでは次数）を、どう決めるか、そして過学習をどう抑えるかは、第7回「過学習と正則化」で扱います。

ただし、表の高い次数の数には、注意があります。次数が高くなると、`x` の高い乗の列は、どれもよく似た動きをするようになり、計算機の中の丸め誤差（小数を有限の桁で扱うための、わずかなずれ）のために、`LinearRegression` は、誤差の2乗の和を最小にする答えを、式どおりには求められなくなります。表の9次と12次の数は、この影響を受けた数です。式どおりに計算し直すと、確かめ用の RMSE は、9次で `0.71` ほど、12次で `18` を超えます。それでも、「次数を上げすぎると、確かめ用の誤差が大きくなる」という傾向は同じです。詳しくは、第7回「過学習と正則化」で見ます。

なお、残差プロットの見方を、ここでも使えます。1次の直線では、残差が波の形に並ぶはずです。直線では表せない関係が残っているしるしです。

### やってみよう

`fit_poly(1)` で作ったモデルの、練習用の残差プロットを描いてみましょう。横軸を `x_train[:, 0]`（特徴量）、縦軸を `y_train - fit_poly(1).predict(x_train)`（残差）にして、`plt.scatter` で描きます。残差が、波のような形に並ぶことが見えます。

## 実例：特徴量を増やすと、予想はどう変わるか

糖尿病データで、使う特徴量を段階的に増やして、確かめ用の誤差を比べます。第3回「データを眺める」で、`target` との相関が高かった `bmi` と `s5` から始め、`bp`（血圧）、最後は10個全部を使います。

```python
feature_sets = {
    "bmi": ["bmi"],
    "bmi, s5": ["bmi", "s5"],
    "bmi, s5, bp": ["bmi", "s5", "bp"],
    "10個全部": list(diabetes_features.columns),
}

rows = []
for name, columns in feature_sets.items():
    step_model = LinearRegression()
    step_model.fit(features_train[columns], target_train)
    step_predicted = step_model.predict(features_test[columns])
    rows.append({
        "使う特徴量": name,
        "MAE": mean_absolute_error(target_test, step_predicted),
        "RMSE": mean_squared_error(target_test, step_predicted) ** 0.5,
        "R2": r2_score(target_test, step_predicted),
    })
print(pd.DataFrame(rows).round(2))
```

RMSE は `64.66`、`59.96`、`58.02`、`56.39` と下がっていき、R² は `0.16`、`0.28`、`0.32`、`0.36` と上がります。特徴量を増やすと、予想は少しずつ良くなりました。ただし、10個全部を使っても、R² は `0.36` ほどで、残りの散らばりは説明できていません。このデータでは、ここまでの特徴量の直線の式だけで、進み具合をぴったり当てるのは難しい、といえます。

また、この比べ方は、1回の分け方での結果です。差が小さいところ（`58.02` と `56.39` など）は、分け方を変えると、順位が変わるかもしれません。分け方に左右されにくい評価のしかたは、第17回「交差検証とパラメータの調整」で扱います。

## 例題

### 問1（コードを少し変える）

次のコードは、5人の勉強時間と点数のデータで直線を当てはめ、傾きと切片を表示します。動かしたあと、下の空のセルで、点数のデータを `[30, 40, 50, 60, 70]` に変えて学習し直し、傾きと切片と、勉強時間 6 時間の予想を表示してください（傾きは `10`、切片は `20`、予想は `80` 付近になります）。

```python
hours_a = np.array([[1], [2], [3], [4], [5]])
points_a = np.array([48, 52, 51, 58, 61])

model_a = LinearRegression()
model_a.fit(hours_a, points_a)
print(model_a.coef_[0], model_a.intercept_)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。scikit-learn の LinearRegression で、データを入れ替えて学習し直し、新しい入力の予想を出したいです。答えは言わずに、変える場所のヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、本当の値と予想の、平均絶対誤差を表示します。動かしたあと、下の空のセルで、同じ2つの配列から、RMSE（平均二乗誤差の平方根）を求めて表示してください（`1.66` 付近になります）。そのあと、RMSE が MAE より大きく出る理由を、コメントで1行書いてください。

```python
values_true = np.array([3, 5, 7, 9])
values_predicted = np.array([2, 5, 8, 12])

print(mean_absolute_error(values_true, values_predicted))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。scikit-learn で RMSE を求めたいです。答えは言わずに、使う関数と、あと一手間のヒントを 1 つだけください。」

### 問3（自分で書く）

糖尿病データで、特徴量を `bmi` と `bp` の2つだけにした回帰を行ってください。本文の `features_train` などをそのまま使い、新しく `LinearRegression` を作って学習し、確かめ用の RMSE と R² を表示します（RMSE は `61.2`、R² は `0.246` 付近になります）。そのあと、本文の `bmi` だけのとき（RMSE `64.7`）と比べて、コメントで1行、分かることを書いてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。pandas の表から2つの列だけを選んで、scikit-learn の LinearRegression で学習したいです。答えは言わずに、列の選び方のヒントを 1 つだけください。」

### 問4（自分で書く）

本文の多項式のデータ（`x_train`、`x_test` など）で、**5次**の多項式の回帰を学習し、練習用と確かめ用の RMSE を表示してください（練習用は `0.11`、確かめ用は `0.25` 付近になります）。そのあと、12次のとき（練習用 `0.10`、確かめ用 `1.76`）と比べて、コメントで、5次と12次のどちらを選びたいか、その理由を書いてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。PolynomialFeatures と make_pipeline で、次数を決めた多項式の回帰を作って、練習用と確かめ用の誤差を出したいです。答えは言わずに、手順のヒントを 1 つだけください。」

## この回のポイント

- 回帰は、数を予想する教師あり学習。直線の回帰は、誤差の2乗の和を最小にする傾きと切片を、最小二乗法で求める
- 係数は「特徴量が1増えたときの予想の変化」（特徴量が複数なら、ほかを固定したとき）、切片は「特徴量が 0 のときの予想」。因果を表すとは限らず、切片はデータの外の予想のことがある
- 評価は確かめ用で行う。MAE と RMSE はラベルと同じ単位、R² は平均だけの予想と比べた良さで、マイナスになることもある
- 複数の特徴量では、単位が違うと係数を大きさで比べられず、相関の強い特徴量があると係数が不安定になる。残差を図で見ると、数にまとめて見えなくなった外れ方が分かる
- 多項式で曲線を当てはめられるが、次数を上げすぎると練習用に合わせすぎる（過学習）。確かめ用の誤差で見張る

## 解答

### 問1の解答

```python
points_b = np.array([30, 40, 50, 60, 70])

model_b = LinearRegression()
model_b.fit(hours_a, points_b)
print(model_b.coef_[0], model_b.intercept_)
print(model_b.predict([[6]]))
```

傾きは `10.0`、切片は `20.0`、予想は `80.` 付近です（最後の桁がわずかにずれることがあります）。点数が「勉強時間が1増えるごとに 10 増える」の形に、ぴったり乗っているので、誤差の2乗の和が 0 になる直線が見つかります。データを入れ替えるだけで、学習し直せました。

### 問2の解答

```python
mse_a = mean_squared_error(values_true, values_predicted)
print(mse_a ** 0.5)

# 誤差は -1、0、1、3 で、3 のように大きな誤差は、2乗すると 9 になって重く扱われる。
# RMSE は大きな外れに引っ張られるので、MAE より大きく出る。
```

RMSE は `1.658` 付近です。MAE は `1.25` でした。誤差が全部同じ大きさなら、RMSE と MAE は一致します。誤差の大きさにばらつきがあるほど、RMSE は MAE より大きくなります。

### 問3の解答

```python
two_columns = ["bmi", "bp"]

two_model = LinearRegression()
two_model.fit(features_train[two_columns], target_train)
two_predicted = two_model.predict(features_test[two_columns])

print(round(float(mean_squared_error(target_test, two_predicted) ** 0.5), 1))
print(round(float(r2_score(target_test, two_predicted)), 3))

# bmi だけのとき（RMSE 64.7）より、bp を足すと誤差が小さくなった。
# 確かめ用で評価した数なので、bp は予想の手がかりを足したと考えてよい。
```

RMSE は `61.2`、R² は `0.246` 付近です。`bmi` だけのとき（RMSE `64.7`、R² `0.158`）より、予想が良くなっています。`features_train[two_columns]` のように、列の名前のリストを渡すと、複数の列を表として取り出せます。

### 問4の解答

```python
poly5 = fit_poly(5)

rmse_train_5 = mean_squared_error(y_train, poly5.predict(x_train)) ** 0.5
rmse_test_5 = mean_squared_error(y_test, poly5.predict(x_test)) ** 0.5
print(round(float(rmse_train_5), 2))
print(round(float(rmse_test_5), 2))

# 5次を選びたい。練習用の誤差は12次とほぼ同じ（0.11 と 0.10）なのに、
# 確かめ用の誤差は 5次（0.25）のほうがずっと小さい（12次は 1.76）。
# 12次は、練習用に合わせすぎている（過学習）。
```

練習用は `0.11`、確かめ用は `0.25` 付近です。練習用の誤差だけを見ると、12次のほうがわずかに良く見えますが、確かめ用の誤差は5次のほうがずっと小さく、初めて見るデータには5次のほうが当たります。モデルを選ぶときは、確かめ用の誤差を見ます（ただし、確かめ用を何度も見て選び続けると、確かめ用にも合わせてしまうので、その防ぎ方は第17回「交差検証とパラメータの調整」で扱います）。

次の回：第5回「分類」
