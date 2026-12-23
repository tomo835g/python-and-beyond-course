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

# 教材15「統計の基本」第13回　回帰の入り口

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/15_stats/13_regression_intro.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 散布図に引く直線を、「残差（実際の値と直線の値のずれ）の2乗の和を最小にする線」（最小二乗法）として説明できる。`np.polyfit` と `stats.linregress` で、傾きと切片を求め、単位をつけて読める。傾きの信頼区間と検定を、標準誤差から求め、第9回・第10回の考え方と結びつけられる
- 決定係数 R² を、相関係数 r の2乗として求め、「点数のばらつきのうち、直線で説明できる割合」と読める。R² が大きくても、直線が正しいとは限らないことを説明できる
- 残差を図に描いて、曲がった関係や外れ値の影響を見つけられる。データのある範囲の外へ直線をのばす（外挿）と外れる危うさと、回帰で分かるのは「関係」であって原因ではないことを、例で説明できる。説明する量が2つ以上の回帰（重回帰）の名前と見通しを言える

## 先に済ませておく回

- 教材1 第1部 第8回「関数」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」

教材15 第5回「相関（2つの量の関係）」、第8回「標本と母集団」、第9回「平均を推定する（信頼区間）」、第10回「検定の考え方」を読んでおくことを、強くすすめます。この回は、第5回「相関（2つの量の関係）」の終わりで「直線で予測する方法は第13回で」とした約束を果たし、第9回・第10回の信頼区間と検定を、直線の傾きに使う回です。

## この回でやること

第5回「相関（2つの量の関係）」では、勉強時間と点数のような2つの量について、散布図を描き、相関係数で「直線に沿って並ぶ度合い」を測りました。そのときに、「相関係数の大きさは、直線の傾きの大きさではない」とも書きました。では、**傾きそのもの**、つまり「勉強時間が1時間増えると、点数は何点くらい増えるのか」は、どうやって知るのでしょうか。散布図に直線を引いて、その式を読む方法が、**回帰**（回帰直線）です。この回は、次の順に進みます。

- 散布図に直線を引く（最小二乗法、残差）
- 傾きと切片の意味と単位
- 傾きの信頼区間と検定
- 決定係数 R² と、相関係数との関係
- 残差を図で見る（曲がった関係、外れ値）
- データの範囲の外へのあてはめ（外挿）
- 回帰で分かるのは、関係であって原因ではない
- 説明する量が2つ以上のとき（重回帰）の見通し

最初に、ライブラリを読み込みます。

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats   # 統計の計算が入ったライブラリ（第7回「正規分布など、よく出てくる分布」で使った）
```

## 散布図に直線を引く

例にするのは、大学生40人の「1週間の勉強時間（時間）」と「テストの点数（100点満点）」です。疑似データで、本当の関係は「勉強時間が1時間増えると、点数は平均で4点増える」に、人によるばらつきを足して作ってあります。

```python
rng = np.random.default_rng(0)
n = 40
hours = np.round(rng.uniform(0, 10, n), 1)                         # 勉強時間（時間）
score = np.round(45 + 4.0 * hours + rng.normal(0, 8, n), 0)         # 点数（本当の関係は 45 + 4 × 時間 にばらつきを足した）

print("勉強時間の平均：", round(float(hours.mean()), 2), "時間　点数の平均：", round(float(score.mean()), 2), "点")
print("相関係数：", round(float(np.corrcoef(hours, score)[0, 1]), 4))

plt.scatter(hours, score)
plt.xlabel("study hours per week")
plt.ylabel("score")
plt.show()
```

相関係数は約 `0.84` で、右上がりに並んでいます。ここに、直線を1本引くとしたら、どう引けばよいでしょうか。直線は、**傾き** b と**切片** a で決まります（x が 0 のときの y の値が切片です）。直線の式は、次のとおりです。

- 予想の点数 ＝ a ＋ b × 勉強時間

いくつか、手で決めた直線を引いて、比べます。ある人の**残差**とは、「実際の点数 − 直線が予想する点数」のことです。点が直線より上にあれば残差はプラス、直線より下にあればマイナス、ちょうど直線に乗っていれば 0 です。

```python
def sum_sq_residual(a, b):
    # 残差の2乗の和（残差をそのまま足すと、プラスとマイナスが打ち消し合うので、2乗する）
    residual = score - (a + b * hours)
    return float((residual ** 2).sum())

xs = np.array([0, 10])
for a, b in [(score.mean(), 0), (35, 2), (45, 4), (60, 4), (30, 6)]:
    print("a =", round(float(a), 1), " b =", b, "　残差の2乗の和：", round(sum_sq_residual(a, b)))
    plt.plot(xs, a + b * xs, label=f"a={a:.0f}, b={b}")

plt.scatter(hours, score, color="gray")
plt.xlabel("study hours per week")
plt.ylabel("score")
plt.legend()
plt.show()
```

`(45, 4)` の直線は、残差の2乗の和が `3244` で、ほかの直線（`9999`、`26546`、`9322`、`5649`）より、ずっと小さくなっています。目で見て、点によく沿っている直線ほど、残差の2乗の和が小さいことが分かります。そこで、**この和がいちばん小さくなる直線を、「いちばん合った直線」とする**、と決めます。これが**最小二乗法**（2乗の和を最小にする方法）です。

いちばん小さくなる傾きを、探して確かめましょう。傾き b を決めたとき、残差の2乗の和をいちばん小さくする切片 a は、直線が「平均の点」（勉強時間の平均、点数の平均）を通るように選んだものになります（このあとの切片の式が、そのことを表しています）。そこで、切片はそのように決めて、傾き b だけを少しずつ変えます。

```python
bs = np.arange(0, 8.01, 0.1)
sse = []
for b in bs:
    a = score.mean() - b * hours.mean()     # 平均の点を通るように、切片を決める
    sse.append(sum_sq_residual(a, b))

best = bs[int(np.argmin(sse))]
print("残差の2乗の和が最小になる傾き（0.1 きざみ）：", round(float(best), 1))

plt.plot(bs, sse)
plt.xlabel("slope b")
plt.ylabel("sum of squared residuals")
plt.show()
```

傾きが `4.4` のあたりで、和が最小になります。グラフは、谷の形です。実は、この最小の傾きは、探さなくても、式で求まります。

- 傾き b ＝ （勉強時間と点数の、平均からのずれの積の和）÷（勉強時間の、平均からのずれの2乗の和）
- 切片 a ＝ 点数の平均 − b × 勉強時間の平均

NumPy には、これを1行でやる `np.polyfit(x, y, 1)`（最後の `1` は、1次式、つまり直線）があります。`scipy` の `stats.linregress` は、傾きと切片に加えて、相関係数や p 値なども返します。3つの結果を、比べます。

```python
# 式で計算する
sxy = ((hours - hours.mean()) * (score - score.mean())).sum()
sxx = ((hours - hours.mean()) ** 2).sum()
b_manual = sxy / sxx
a_manual = score.mean() - b_manual * hours.mean()
print("式で計算：", round(float(b_manual), 4), round(float(a_manual), 4))

# np.polyfit（先に傾き、あとに切片が返る）
slope_np, intercept_np = np.polyfit(hours, score, 1)
print("np.polyfit：", round(float(slope_np), 4), round(float(intercept_np), 4))

# stats.linregress
result = stats.linregress(hours, score)
print("linregress：", round(float(result.slope), 4), round(float(result.intercept), 4))
```

どれも、傾きが約 `4.412`、切片が約 `45.222` で、一致します。残差の様子を、図で見ます。

```python
predicted = result.intercept + result.slope * hours
xs = np.array([0, 10])

plt.scatter(hours, score, color="gray")
plt.plot(xs, result.intercept + result.slope * xs, color="C1")
for i in range(n):
    plt.plot([hours[i], hours[i]], [score[i], predicted[i]], color="C0", linewidth=0.8)   # 残差を、縦の線で描く
plt.xlabel("study hours per week")
plt.ylabel("score")
plt.show()
```

縦の線の長さが、残差です。直線は、この縦の線の長さの2乗の和が、最小になるように引かれています。

### やってみよう

`rng.normal(0, 8, n)` の `8` を `20` に変えて、データを作るセル（`rng = np.random.default_rng(0)` のセル）から、この節の最後のセルまで、順に実行し直しましょう。点が広がり、相関係数が下がります。`linregress` の傾きは、この実行では約 5.0 で、本当の値 4 からのずれが大きくなります（ばらつきが大きいほど、傾きは標本ごとに大きく揺れます。揺れの大きさは、「傾きの信頼区間と検定」の節で測ります）。確かめたら、`8` に戻して、実行し直します。

## 傾きと切片の意味と単位

先ほどの直線は、「予想の点数 ＝ 約 45.2 ＋ 約 4.41 × 勉強時間」です。傾きと切片は、次のように、**単位をつけて**読みます。

- 傾き 約 `4.41`：勉強時間が1時間（x の単位）増えると、点数（y の単位）は、平均で約 4.4 点増える（直線の上では）
- 切片 約 `45.2`：勉強時間が 0 時間の人の、予想の点数は約 45.2 点

傾きの単位は、「y の単位 ÷ x の単位」（ここでは、点 ÷ 時間）です。x を「分」にすれば、傾きは 60 分の1になります（1分あたりの増え方になるため）。傾きの大きさは、**単位の取り方で変わる**ので、「傾きが大きいから、強い関係だ」とは言えません。強さを見るのは、単位に左右されない相関係数や、のちほどの R² です。

切片は、x が 0 のときの値なので、**x が 0 のあたりにデータが無いと、意味を持たない**ことがあります。たとえば、「身長から体重を予想する」直線の切片は、身長が 0 cm のときの体重で、意味がありません。そのときは、x から平均を引いてから回帰すれば、切片が「x が平均のときの予想」になります。

```python
# 勉強時間から、平均を引いて回帰する
result_c = stats.linregress(hours - hours.mean(), score)
print("傾き：", round(float(result_c.slope), 4), "　切片：", round(float(result_c.intercept), 4))
print("点数の平均：", round(float(score.mean()), 4))
```

傾きは同じ `4.412` で、切片は `68.925` と、点数の平均に一致します（勉強時間が平均の人の予想は、点数の平均、という意味です）。

傾きと相関係数の間には、次の関係があります。

- 傾き b ＝ 相関係数 r × （y の標準偏差 ÷ x の標準偏差）

```python
r = result.rvalue
print("r × （y の標準偏差 ÷ x の標準偏差）：", round(float(r * score.std(ddof=1) / hours.std(ddof=1)), 4))
```

結果は `4.412` で、傾きと一致します。第5回「相関（2つの量の関係）」の「相関係数の大きさは、直線の傾きの大きさではない」とは、「r は傾きから、2つの標準偏差の比を取り除いたもの」ということです。

## 傾きの信頼区間と検定

ここまでの傾き `4.41` は、40人の標本から求めた値です。標本が違えば、傾きも少し違います。平均が標本ごとに揺れたのと同じで（第8回「標本と母集団」）、傾きの揺れの大きさを、**標準誤差**で表せます。`linregress` の結果の `stderr` が、傾きの標準誤差です。

```python
print("傾き：", round(float(result.slope), 3))
print("傾きの標準誤差（stderr）：", round(float(result.stderr), 3))
print("切片の標準誤差（intercept_stderr）：", round(float(result.intercept_stderr), 3))
```

傾きの標準誤差は、約 `0.462` です（切片の標準誤差は約 `2.85` です。ふつう、注目するのは傾きのほうです）。「標本を取り直したら、傾きは 0.46 点/時間くらいの揺れ方をする」という見積もりです。本当にそうなっているか、本当の傾きが 4 の母集団から、40人の標本を、2000回取って確かめます。

```python
rng = np.random.default_rng(1)
slopes = []
for i in range(2000):
    x = np.round(rng.uniform(0, 10, n), 1)
    y = 45 + 4.0 * x + rng.normal(0, 8, n)
    slopes.append(stats.linregress(x, y).slope)
slopes = np.array(slopes)
print("2000回の傾きの平均：", round(float(slopes.mean()), 3), "　標準偏差：", round(float(slopes.std()), 3))
```

傾きの平均は約 `3.98` で、本当の値 4 に近く、標準偏差は約 `0.436` です。1回の標本から見積もった標準誤差 `0.462` と、近い値です。

標準誤差が分かれば、第9回「平均を推定する（信頼区間）」と同じ形で、信頼区間を作れます。傾きの推定値 ± t 分布の値 × 標準誤差です。t 分布の自由度は、直線を決めるのに傾きと切片の2つを使うので、**人数 − 2** です（平均のときは、人数 − 1 でした）。

```python
t_value = stats.t.ppf(0.975, n - 2)
low = result.slope - t_value * result.stderr
up = result.slope + t_value * result.stderr
print("t 分布の値（自由度", n - 2, "）：", round(float(t_value), 3))
print("傾きの95%信頼区間：", round(float(low), 3), "〜", round(float(up), 3))
```

95% 信頼区間は、約 `3.48` 〜 `5.35` 点/時間です。作った本当の傾き 4 は、区間の中にあります。「勉強時間が1時間増えると、点数は、平均で3.5〜5.3点くらい増える関係が、この標本から読み取れる」と言えます。

検定も、第10回「検定の考え方」と同じ形です。「本当の傾きは 0（勉強時間と点数に、直線の関係は無い）」を帰無仮説として、「推定値 ÷ 標準誤差」が、t 分布でどれくらい珍しいかを見ます。`linregress` の `pvalue` が、これです。

```python
t_stat = result.slope / result.stderr
p_value = 2 * stats.t.sf(abs(t_stat), n - 2)    # 両側検定の p 値
print("t 値：", round(float(t_stat), 2))
print("p 値（自分で計算）：", float(f"{p_value:.3g}"))
print("p 値（linregress）：", float(f"{result.pvalue:.3g}"))
```

t 値は約 `9.54` で、p 値は約 `1.24e-11`（`0.0000000000124`）です。「傾きが 0 の世界では、こんな傾きは、まず出ない」と読めます。この p 値は、「本当の相関係数は 0」を帰無仮説にした検定（`stats.pearsonr(hours, score)` が返す p 値）と、同じものです。第10回「検定の考え方」と第11回「2つのグループを比べる」で見たとおり、p 値が小さいだけでは、「傾きがどれくらい大きいか」は分かりません。傾きは、**信頼区間と一緒に**報告します。

### やってみよう

データを作るセルの人数 `n = 40` を `400` に変えて、そのセルから、この節の最後のセルまで、順に実行し直しましょう。傾きの標準誤差と、信頼区間の幅が、およそ3分の1（√10 分の1）になります。確かめたら、`40` に戻して、実行し直します。

## 決定係数 R²：直線で説明できる割合

直線が、点数のばらつきを、どれくらい説明しているかを表す数が、**決定係数 R²**（アールにじょう）です。次の式で求めます。

- R² ＝ 1 − （残差の2乗の和）÷（点数の、平均からのずれの2乗の和）

分母は、「直線を使わず、平均だけで予想したとき」の、ずれの2乗の和です。分子は、直線を使ったときの、残差の2乗の和です。直線を使って、ずれが小さくなった分の割合が、R² です。

```python
residual = score - (result.intercept + result.slope * hours)
ss_res = (residual ** 2).sum()
ss_tot = ((score - score.mean()) ** 2).sum()

print("残差の2乗の和：", round(float(ss_res)), "　平均からのずれの2乗の和：", round(float(ss_tot)))
print("R²（式で計算）：", round(float(1 - ss_res / ss_tot), 4))
print("相関係数 r の2乗：", round(float(result.rvalue ** 2), 4))
```

R² は約 `0.705` で、**相関係数 r（`0.8399`）の2乗と一致**します。「点数のばらつきの約70%は、勉強時間の直線で説明できる」と読みます。（R² ＝ r² になるのは、説明する量が1つの、直線1本の回帰のときです。説明する量が2つ以上になると、R² は、どれか1つの量との r の2乗ではなくなります。）

R² の読み方で、気をつけることが2つあります。

1つ目は、**R² が大きいことは、直線が正しい（関係が本当に直線だ）という意味ではない**ことです。次の節で、R² が大きいのに、直線が合っていない例を見ます。

2つ目は、**R² が小さいことは、傾きが無い（関係が無い）という意味ではない**ことです。同じ傾き 4 でも、ばらつきが大きければ、R² は小さくなります。

```python
rng = np.random.default_rng(2)
x = np.round(rng.uniform(0, 10, 400), 1)
for noise in [8, 30]:
    y = 45 + 4.0 * x + rng.normal(0, noise, 400)
    fit = stats.linregress(x, y)
    print("ばらつき", noise, "　傾き", round(float(fit.slope), 2), "　R²", round(float(fit.rvalue ** 2), 3))
```

どちらも、傾きは本当の値 4 の近く（`4.02` と `3.74`）に出ていますが、R² は、ばらつきが 8 のとき約 `0.68`、30 のとき約 `0.11` と、大きく違います。（400人のデータなので、ばらつきが 30 でも、傾きは本当の値の近くに出ています。）R² は、「予想がどれだけ当たるか」を表し、傾きの大きさ（1時間あたりの効果）とは、別の話です。

## 残差を図で見る

直線が合っているかどうかは、R² の数だけでは分かりません。**残差を、x に対して図に描く**と、直線で取り切れなかった形が見えます。直線がよく合っていれば、残差は、0 のまわりに、形のない雲のように散らばります。

まず、曲がった関係の例です。「x が増えるほど、y が加速して増える」データ（本当の関係は、2 ＋ 0.3 × x² にばらつきを足したもの）に、直線を当てはめます。

```python
rng = np.random.default_rng(2)
x = np.round(rng.uniform(0, 10, 40), 1)
y = np.round(2 + 0.3 * x ** 2 + rng.normal(0, 2, 40), 1)

fit = stats.linregress(x, y)
resid = y - (fit.intercept + fit.slope * x)
print("傾き：", round(float(fit.slope), 3), "　R²：", round(float(fit.rvalue ** 2), 3), "　p 値：", float(f"{fit.pvalue:.2g}"))

fig, axes = plt.subplots(1, 2, figsize=(10, 3.5))
axes[0].scatter(x, y)
xs = np.array([0, 10])
axes[0].plot(xs, fit.intercept + fit.slope * xs, color="C1")
axes[0].set_title("data and fitted line")
axes[0].set_xlabel("x")
axes[0].set_ylabel("y")
axes[1].scatter(x, resid)
axes[1].axhline(0, color="gray")
axes[1].set_title("residuals")
axes[1].set_xlabel("x")
axes[1].set_ylabel("residual")
plt.tight_layout()
plt.show()
```

R² は約 `0.874` と大きく、p 値も極端に小さく（約 `1.1e-18`）、数だけ見れば「よく合った直線」です。ところが、残差の図は、**U 字の形**になっています。x が小さいところと大きいところで、残差がプラス（点が直線より上）、真ん中で、マイナス（点が直線より下）です。直線では取り切れない、曲がりが残っています。第5回「相関（2つの量の関係）」で、相関係数が測るのは直線の関係だけ、と見たのと、同じ話です。

こういうときは、直線にこだわらず、曲線で当てはめる（教材4 第4回「回帰」で、多項式を使います）か、x を変換（たとえば2乗）してから、回帰します。

次に、**外れ値**の影響です。最初の勉強時間のデータに、「勉強時間は 9.5 時間なのに、点数は 10 点」という人を1人足します。

```python
hours2 = np.append(hours, 9.5)
score2 = np.append(score, 10)
fit0 = stats.linregress(hours, score)
fit1 = stats.linregress(hours2, score2)
print("40人　　　：傾き", round(float(fit0.slope), 3), "　切片", round(float(fit0.intercept), 2), "　R²", round(float(fit0.rvalue ** 2), 3))
print("41人目つき：傾き", round(float(fit1.slope), 3), "　切片", round(float(fit1.intercept), 2), "　R²", round(float(fit1.rvalue ** 2), 3))

plt.scatter(hours, score, color="gray")
plt.scatter([9.5], [10], color="red")                                                       # 足した1人
plt.plot(xs, fit0.intercept + fit0.slope * xs, color="C0", label="40 people")
plt.plot(xs, fit1.intercept + fit1.slope * xs, color="C1", linestyle="--", label="with 41st")
plt.xlabel("study hours per week")
plt.ylabel("score")
plt.legend()
plt.show()
```

1人足しただけで、傾きは `4.412` から `3.592` に下がり、R² は `0.705` から `0.365` へ、半分近くになります。最小二乗法は、**残差を2乗する**ので、大きく外れた点の影響を、強く受けます。しかも、この点のように、x が端のほうにあると、直線を引っ張る力が強くなります（第5回「相関（2つの量の関係）」の、外れ値1点で相関が大きく変わる話の、回帰版です）。外れ値は、消すのではなく、なぜ外れたかを調べ、入れたときと除いたときの両方を見ます。

最後に、第5回「相関（2つの量の関係）」で見た、アンスコムの3組のデータに、直線を当てはめます（この回だけで動くように、同じ数を、ここでも書いておきます）。第5回では散布図の形を見ましたが、ここで見るのは、回帰の数と、下段の残差の図です。

```python
ans_x = np.array([10, 8, 13, 9, 11, 14, 6, 4, 12, 7, 5])
ay1 = np.array([8.04, 6.95, 7.58, 8.81, 8.33, 9.96, 7.24, 4.26, 10.84, 4.82, 5.68])
ay2 = np.array([9.14, 8.14, 8.74, 8.77, 9.26, 8.10, 6.13, 3.10, 9.13, 7.26, 4.74])
ay3 = np.array([7.46, 6.77, 12.74, 7.11, 7.81, 8.84, 6.08, 5.39, 8.15, 6.42, 5.73])

fig, axes = plt.subplots(2, 3, figsize=(12, 6), sharex=True)
xs2 = np.array([3, 15])
for col, (ay, name) in enumerate(zip([ay1, ay2, ay3], ["1", "2", "3"])):
    fit = stats.linregress(ans_x, ay)
    print("組", name, "　傾き", round(float(fit.slope), 3), "　切片", round(float(fit.intercept), 3), "　R²", round(float(fit.rvalue ** 2), 3))
    axes[0, col].scatter(ans_x, ay)
    axes[0, col].plot(xs2, fit.intercept + fit.slope * xs2, color="C1")
    axes[0, col].set_title("set " + name)
    axes[1, col].scatter(ans_x, ay - (fit.intercept + fit.slope * ans_x))
    axes[1, col].axhline(0, color="gray")
    axes[1, col].set_xlabel("x")
axes[0, 0].set_ylabel("y")
axes[1, 0].set_ylabel("residual")
plt.tight_layout()
plt.show()
```

3組とも、傾きは `0.5`、切片は約 `3.0`、R² は約 `0.67` と、回帰の数がそっくり同じです。それでも、残差の図（下段）は、1組目は形のない雲、2組目は山の形（曲がりが残っている）、3組目は1点だけ大きく外れる、と分かれます。回帰でも、**数だけでなく、残差の図を見る**ことが大事です。

3組目から、外れた1点を除くと、傾きは約 `0.345`、R² は約 `1.00`（ほぼ1）になります（`keep = ay3 < 12` として、`ans_x[keep]` と `ay3[keep]` で回帰すると、その1点を除けます）。残りの10点は、ほぼ完全な直線の上にあり、外れた1点が、直線を引っ張っていたことが分かります。

## データの範囲の外へ当てはめない（外挿）

回帰直線は、予想にも使えます。勉強時間 `x` の人の予想の点数は、`intercept + slope * x` です。ただし、**直線が当てはまると確かめられているのは、データのある範囲の中だけ**です。範囲の外へ直線をのばして予想することを**外挿**（がいそう）と言い、外れることがよくあります。

例で見ます。ある小テストの、「1週間の勉強時間（0〜8時間）」と点数のデータです。本当の関係は、点数が 100 点で頭打ちになる曲線にしてあります。

```python
def true_curve(t):
    # 本当の関係（100点で頭打ちになる曲線。分析する人には分からない）
    return 100 / (1 + np.exp(-(t - 4) / 2.2))

rng = np.random.default_rng(3)
h = np.round(rng.uniform(0, 8, 30), 1)
s = np.round(true_curve(h) + rng.normal(0, 4, 30), 0)

fit_ext = stats.linregress(h, s)
print("傾き：", round(float(fit_ext.slope), 2), "　切片：", round(float(fit_ext.intercept), 2), "　R²：", round(float(fit_ext.rvalue ** 2), 3))
for t in [4, 8, 12, 16, 20]:
    pred = fit_ext.intercept + fit_ext.slope * t
    print("勉強時間", t, "時間　直線の予想", round(float(pred), 1), "点　（本当の関係では", round(float(true_curve(t)), 1), "点）")

plt.scatter(h, s)
ts = np.array([0, 20])
plt.plot(ts, fit_ext.intercept + fit_ext.slope * ts, color="C1")
plt.plot(np.linspace(0, 20, 100), true_curve(np.linspace(0, 20, 100)), color="gray", linestyle="--")
plt.axhline(100, color="lightgray")
plt.axvline(8, color="lightgray")
plt.xlabel("study hours per week")
plt.ylabel("score")
plt.show()
```

0〜8時間のデータだけを見ると、R² は約 `0.966` と高く、直線がよく合っています。4 時間と 8 時間の予想（約 `49.7` 点と `87.7` 点）も、本当の関係（`50.0` 点と `86.0` 点）に近いです。ところが、範囲の外の 12 時間では、直線は約 `125.7` 点を予想します。100点満点で、ありえない点数です。16 時間、20 時間では、さらに外れます。本当の関係は、100点に近づいて頭打ちになっているからです。

データの範囲の外では、関係が直線のままかどうかを、そのデータは何も教えてくれません。外挿をするときは、範囲の外でも直線が続くと考える理由を、データの外から（その分野の知識から）持ってくる必要があります。

## 回帰で分かるのは、関係であって、原因ではない

回帰で求めた傾きは、「x が1増えると、y は平均で b 増える、**という関係がデータにある**」ことを表します。「x を1増やすと、y が b 増える」（原因と結果）は、別の話です。第5回「相関（2つの量の関係）」と第11回「2つのグループを比べる」で見た、交絡の話は、回帰でも同じです。

例で見ます。授業の「出席回数（15回中）」と「期末の点数」を、300人について調べたとします。疑似データで、わざと次の仕組みを入れてあります。「学習意欲が高い人は、よく出席し、点数も高い」。出席回数そのものは、点数に効かないように作ってあります（出席しても、点数は上がらない世界です）。

```python
rng = np.random.default_rng(4)
m = 300
motivated = rng.random(m) < 0.5                                              # 学習意欲が高い人（約半分）
attend = np.clip(np.round(rng.normal(np.where(motivated, 12, 8), 2.5)), 0, 15)    # 出席回数
final = np.round(rng.normal(np.where(motivated, 75, 60), 8))                 # 点数は、意欲だけで決まる（出席は効かない）

fit_all = stats.linregress(attend, final)
print("全員：傾き", round(float(fit_all.slope), 3), "　95%信頼区間（標準誤差 × 1.96 で近似）",
      round(float(fit_all.slope - 1.96 * fit_all.stderr), 2), "〜", round(float(fit_all.slope + 1.96 * fit_all.stderr), 2),
      "　p 値", float(f"{fit_all.pvalue:.2g}"), "　R²", round(float(fit_all.rvalue ** 2), 3))

for label, mask in [("意欲が高い人だけ", motivated), ("そうでない人だけ", ~motivated)]:
    fit = stats.linregress(attend[mask], final[mask])
    print(label, mask.sum(), "人：傾き", round(float(fit.slope), 3), "　標準誤差", round(float(fit.stderr), 3), "　p 値", round(float(fit.pvalue), 3))

plt.scatter(attend[~motivated], final[~motivated], color="gray", label="others")
plt.scatter(attend[motivated], final[motivated], color="C0", label="motivated")
xs3 = np.array([0, 15])
plt.plot(xs3, fit_all.intercept + fit_all.slope * xs3, color="C1")
plt.xlabel("attendance (out of 15)")
plt.ylabel("final score")
plt.legend()
plt.show()
```

この実行では、全員で見ると、傾きは約 `1.60` 点/回、95% 信頼区間は約 `1.2` 〜 `2.0`、p 値は約 `3.6e-16`、R² は約 `0.200` です。「出席が1回多いと、点数は約1.6点高い」という、はっきりした関係が見えます。ところが、意欲で2つに分けると、意欲が高い人の傾きは約 `-0.13`（p 値 約 `0.64`）、そうでない人は約 `0.53`（p 値 約 `0.036`）で、どちらも、全員の `1.60` より、ずっと小さくなっています。

そうでない人の p 値は、0.05 を下回りました。でも、このデータでは、出席は点数に効かないように作ってあります（本当の傾きは 0）。本当の傾きが 0 でも、検定は 5% くらいの確率で「有意」になります（第10回「検定の考え方」の、第一種の誤り）。1回の結果だけでは分からないので、同じ作り方で、データを1000回作り直して、確かめます。

```python
rng = np.random.default_rng(6)
slopes_all, slopes_others = [], []
sig_all, sig_others = 0, 0          # p 値が 0.05 より小さかった回数
for i in range(1000):
    mot = rng.random(m) < 0.5
    att = np.clip(np.round(rng.normal(np.where(mot, 12, 8), 2.5)), 0, 15)
    fin = np.round(rng.normal(np.where(mot, 75, 60), 8))
    f_all = stats.linregress(att, fin)                     # 全員
    f_oth = stats.linregress(att[~mot], fin[~mot])         # 意欲が高くない人だけ
    slopes_all.append(f_all.slope)
    slopes_others.append(f_oth.slope)
    sig_all += f_all.pvalue < 0.05
    sig_others += f_oth.pvalue < 0.05

print("全員　　　　：傾きの平均", round(float(np.mean(slopes_all)), 3), "　p < 0.05 になった割合", sig_all / 1000)
print("そうでない人：傾きの平均", round(float(np.mean(slopes_others)), 3), "　p < 0.05 になった割合", sig_others / 1000)
```

全員で見た傾きは、平均で約 `1.53` で、1000回とも p 値が 0.05 を下回りました（割合 `1.0`）。意欲が高くない人だけで見た傾きは、平均で約 `0.00` で、p 値が 0.05 を下回ったのは、約 `4.7%` です。さきほどの `0.036` は、この5% くらいの「偶然の有意」の1回だった、と考えられます。全員で見たときの関係は、毎回、はっきり出ますが、それは、出席の効果ではありません。

全員で見た「出席と点数の関係」は、ほとんどが、「意欲が高い人は、出席も点数も高い」という、第3の量（**交絡**）によるものでした。傾き `1.6` を、「出席を増やせば、点数が1.6点ずつ上がる」と読むのは、間違いです。

意欲のように、「両方に効く量」を、データに入れて回帰するのが、**重回帰**です。説明する量（x）を2つ以上にして、「ほかの量が同じ人の中で、この量が1増えたときの違い」を見ます。NumPy の `np.linalg.lstsq` で、出席回数と意欲の両方を入れて、計算してみます。

```python
# 列：定数（切片）、出席回数、意欲（高い=1、そうでない=0）
X = np.column_stack([np.ones(m), attend, motivated.astype(float)])
coef = np.linalg.lstsq(X, final, rcond=None)[0]
print("切片：", round(float(coef[0]), 2))
print("出席回数の係数：", round(float(coef[1]), 3))
print("意欲の係数：", round(float(coef[2]), 2))
```

この実行では、意欲を入れると、出席回数の係数は約 `0.25` に下がり、意欲の係数は約 `14.2` と大きく出ます（作ったときの出席の効果は 0、意欲の差は 15 点です）。重回帰で、意欲の差をそろえて見ると、全員の傾き `1.60` は、ほとんど消えました。`0.25` がぴったり 0 にならないのは、標本の揺れです（重回帰の係数にも標準誤差があり、下で触れる `statsmodels` で求められます）。

ただし、これは、「意欲」を測ったデータが手元にあったから、できたことです。現実には、測れていない交絡が、ほかにもあるかもしれません。重回帰も、因果を保証するものではありません。この話は、教材6「因果推論」の第2回「相関と因果の違い」と、第4回「回帰分析の基本」で、くわしく扱います。

重回帰の係数に標準誤差や信頼区間をつけて読む、ダミー変数で種類の列を入れる、といった道具は、`statsmodels` というライブラリが得意です（教材6 第4回と、教材11 第9回「回帰で要因を見る」で使います）。この回では、考え方だけにとどめます。

## 実例：気温とホットドリンクの売れ行き

ある売店の、1日の最高気温（℃）と、ホットドリンクの売れた杯数を、60日分調べたとします。疑似データです（本当の関係は、「気温が1℃下がると、約3杯増える」に、日ごとのばらつきを足したものです）。

```python
rng = np.random.default_rng(5)
days = 60
temp = np.round(rng.uniform(0, 25, days), 1)                           # 最高気温（℃）
cups = np.round(95 - 3.0 * temp + rng.normal(0, 10, days))             # 売れた杯数

fit = stats.linregress(temp, cups)
t_value = stats.t.ppf(0.975, days - 2)
ci_low = fit.slope - t_value * fit.stderr
ci_up = fit.slope + t_value * fit.stderr

print("傾き：", round(float(fit.slope), 2), "杯/℃　95%信頼区間", round(float(ci_low), 2), "〜", round(float(ci_up), 2))
print("切片：", round(float(fit.intercept), 1), "杯　R²：", round(float(fit.rvalue ** 2), 3), "　p 値：", float(f"{fit.pvalue:.2g}"))

resid = cups - (fit.intercept + fit.slope * temp)
print("残差の標準偏差：", round(float(resid.std(ddof=2)), 1), "杯")
for t in [5, 15, 35]:
    print("気温", t, "℃の予想：", round(float(fit.intercept + fit.slope * t), 1), "杯")

fig, axes = plt.subplots(1, 2, figsize=(10, 3.5))
axes[0].scatter(temp, cups)
xs4 = np.array([0, 25])
axes[0].plot(xs4, fit.intercept + fit.slope * xs4, color="C1")
axes[0].set_xlabel("max temperature (C)")
axes[0].set_ylabel("cups sold")
axes[1].scatter(temp, resid)
axes[1].axhline(0, color="gray")
axes[1].set_xlabel("max temperature (C)")
axes[1].set_ylabel("residual")
plt.tight_layout()
plt.show()
```

結果を読みます。この実行では、傾きは約 `-3.0` 杯/℃で、95% 信頼区間は約 `-3.28` 〜 `-2.71` です。作った本当の傾きは -3 で、区間の中に入っています。切片は約 `93.5` 杯、R² は約 `0.882`、p 値は約 `1.2e-28` で、残差の標準偏差は約 `8.4` 杯です。残差の図は、0 のまわりに形のない雲のように散らばり、曲がりや、飛び抜けた点は、目立ちません。

報告は、たとえば次のように書けます。「最高気温が1℃下がると、ホットドリンクは、平均で約 3.0 杯多く売れる関係があった（傾き -3.0 杯/℃、95% 信頼区間 -3.3〜-2.7、R² = 0.88、60日分）。ただし、データは最高気温 0〜25℃の範囲で、その外は分からない」。

予想の値を見ると、5℃で約 `78.5` 杯、15℃で約 `48.5` 杯と、もっともらしい値です。ところが、データの範囲の外の 35℃では、約 `-11.4` 杯と、**マイナスの杯数**になります。売れる杯数が0より少なくなることは無いので、この直線を当てにできるのは、データの範囲（0〜25℃）の中だけです。また、「気温が原因で売れ行きが変わる」と言いたくなる例ですが、たとえば、寒い時期は大学の授業のある日が多く、人通りが増える、といった、気温と売れ行きの両方に関わる量が、ほかにあるかもしれません。回帰の傾きだけでは、それは分かりません。

## この考え方を使う場面

この回の考え方は、ほかの教材でも使います。

- 教材4「機械学習」第4回「回帰」：この回と同じ直線を、新しいデータの値を予想する道具として使う。最小二乗法、係数と切片の読み方のあと、データを練習用と確かめ用に分け、確かめ用で、予想の当たり具合を MAE・RMSE・決定係数 R² で評価する。特徴量を増やした回帰、残差の図、多項式で曲線を当てはめるときの過学習の入り口まで進む。この回が、1つの標本から傾きの信頼区間と検定を作ったのに対し、そちらは、新しいデータで予想が当たるかを見る
- 教材6「因果推論」第4回「回帰分析の基本」：`statsmodels` の `OLS` で、係数・標準誤差・信頼区間・p 値を出して読む。この回の「傾きの信頼区間と検定」を、複数の説明変数の回帰に広げ、回帰の係数が、因果の効果として読めるのはどんなときかを、数で確かめる。この回の最後の、出席と点数の例と同じ、「交絡」の話の続きになる
- 教材11「アンケートを分析する」第9回「回帰で要因を見る」：アンケートの「全体の満足度」に、何が関係しているかを、重回帰で調べる。種類の列のダミー変数、標準化した係数、要因どうしが強く関係するときの注意（多重共線性）を扱い、結果が「関係」であって、「この要因を上げれば上がる」とは限らないことを確かめる

## 例題

### 問1（コードを少し変える）

次のデータは、5人の「通学時間（分）」と「1日の睡眠時間（時間）」です。`stats.linregress` で、傾きと切片を求め、「傾きは、通学時間が1分増えると、睡眠時間が何時間変わることを表すか」を、単位をつけて、コメントに1行で書いてください。

```python
commute = np.array([10, 25, 30, 45, 60])
sleep = np.array([7.5, 7.2, 7.0, 6.6, 6.1])
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、stats.linregress の結果から、傾きと切片を取り出す書き方を、ヒントとして1つだけください。」

### 問2（コードを少し変える）

本文の勉強時間と点数のデータ（`hours`、`score`）で、「勉強時間が 6 時間の人」の、予想の点数を求めてください。さらに、同じ 6 時間でも、実際の点数は、予想からずれます。残差の標準偏差（自由度 n − 2 の `std(ddof=2)`）を求め、「予想の点数 ± 残差の標準偏差の2個分に、点数の多くが入る」として、おおよその幅を、コメントに書いてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、回帰直線の式から予想の値を計算する書き方と、残差を求める流れを、ヒントとして教えてください。」

### 問3（自分で書く）

次のように、x と y のデータを作ります。`stats.linregress` で直線を当てはめて、R² と p 値を出してください。そのうえで、残差を x に対して散布図にして、直線がこのデータに合っているかを、コメントに1〜2行で書いてください。

```python
rng = np.random.default_rng(10)
x = np.round(rng.uniform(1, 9, 50), 1)
y = np.round(30 * np.sin(x / 2.5) + rng.normal(0, 3, 50), 1)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、残差の図で、直線が合っていないことが分かるときの見え方を、ヒントとして教えてください。」

### 問4（自分で書く）

本文の外挿の例（`h`、`s`、`fit_ext`）で、勉強時間 `10` 時間の人の、直線の予想の点数を求めてください。それが、100点満点のテストの点数として、ありえるかを確かめ、データの範囲（0〜8時間）との関係で、この予想を信じてよいかを、コメントに1〜2行で書いてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、データの範囲の外への予想を、信じてよいかを考えるときの見方を、ヒントとして教えてください。」

## この回のポイント

- 回帰直線は、残差（実際の値 − 直線の値）の2乗の和を最小にする線（最小二乗法）。`np.polyfit(x, y, 1)` や `stats.linregress(x, y)` で、傾きと切片が求まり、傾きの単位は「y の単位 ÷ x の単位」。傾きの標準誤差（`stderr`）から、第9回・第10回と同じ形で、信頼区間（t 分布、自由度は人数 − 2）と、傾きが 0 かどうかの検定ができる。傾きは、p 値だけでなく、信頼区間と一緒に報告する
- 決定係数 R² は、直線が説明するばらつきの割合で、直線1本の回帰では相関係数 r の2乗。R² が大きくても、直線が正しいとは限らない。残差を x に対して図に描いて、曲がりや外れ値を見る。外れ値は、2乗されるぶん、直線を強く引っ張る。データの範囲の外への当てはめ（外挿）は、外れやすい
- 回帰で分かるのは、「関係」であって、原因ではない。第3の量（交絡）で、傾きが大きく出ることがあり、説明する量を増やした重回帰で、その量をそろえて見られるが、測っていない交絡は、残る。因果として読めるかは、教材6「因果推論」で扱う

## 解答

### 問1の解答

```python
commute = np.array([10, 25, 30, 45, 60])
sleep = np.array([7.5, 7.2, 7.0, 6.6, 6.1])
fit = stats.linregress(commute, sleep)
print("傾き：", fit.slope, "　切片：", fit.intercept)

# 傾きは、通学時間が1分増えると、睡眠時間が約 0.028 時間（約1.7分）減る、という関係を表す
```

傾きは約 `-0.0283`、切片は約 `7.84` です。通学時間が1分増えると、睡眠時間は約 0.028 時間（約1.7分）短くなる、という関係です。5人の点がほぼ一直線に並んでいるので、傾きの95% 信頼区間（自由度 3）は約 `-0.033` 〜 `-0.023` と、狭めに出ます。それでも、5人だけでは、ほかの人にも同じ関係があるか、直線の形でよいかは、確かめにくいです。また、通学時間が睡眠を減らす原因だとまでは、このデータからは言えません。

### 問2の解答

```python
pred6 = result.intercept + result.slope * 6
resid = score - (result.intercept + result.slope * hours)
sd = resid.std(ddof=2)
print("6時間の予想：", pred6, "　残差の標準偏差：", sd)
print("おおよその幅：", pred6 - 2 * sd, "〜", pred6 + 2 * sd)

# 予想は約 71.7 点で、多くの人は、その ± 約 17.6 点（54〜89 点）のあたりに入る
```

6時間の人の予想は約 `71.7` 点です。残差の標準偏差は約 `8.80` 点なので、おおよその幅は約 `54.1` 〜 `89.3` 点です。直線が予想するのは「平均的な点数」で、1人ひとりの点数は、そこから 9 点前後ずれます。予想の「平均」は、標本が増えれば、かなり正確に決まりますが、個人の点数のばらつきは、標本を増やしても、残ります。（この幅は、残差が正規分布に近いことを仮定した、おおよその目安です。）

### 問3の解答

```python
fit = stats.linregress(x, y)
print("R²：", fit.rvalue ** 2, "　p 値：", fit.pvalue)

resid = y - (fit.intercept + fit.slope * x)
plt.scatter(x, resid)
plt.axhline(0, color="gray")
plt.xlabel("x")
plt.ylabel("residual")
plt.show()

# 残差が山の形（曲線の形）になっていて、直線は合っていない
```

R² は約 `0.694`、p 値は約 `6e-14` で、数だけ見ると、「よく合った直線」です。ところが、残差の図は、山の形（真ん中がプラス、両端がマイナス）になり、直線では取り切れない曲がりが残っています。R² や p 値だけで判断せず、残差の図を見ることが大事、という例です。

### 問4の解答

```python
pred10 = fit_ext.intercept + fit_ext.slope * 10
print("10時間の予想：", pred10)

# 100点を超えていて、ありえない。データの範囲（0〜8時間）の外なので、信じない
```

予想は約 `106.7` 点で、100点満点のテストでは、ありえません。10時間は、データの範囲（0〜8時間）の外で、この範囲の外の関係を、データは教えてくれません。データの範囲の外の予想は、信じないほうがよいです。

次の回：第14回「統計のうそを見抜く（グラフ・集め方の偏り・検定の落とし穴）」
