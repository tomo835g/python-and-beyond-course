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

# 教材6「因果推論」第5回　ダミー変数と交互作用

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/6_causal/05_dummy_and_interaction.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 文字のカテゴリ（「自習」「塾」「家庭教師」など）を、ダミー変数として回帰分析に入れ、**基準のカテゴリ**を決めて、係数を「基準との差」として読める
- **交互作用**（効果が人によって違うこと）を式に入れ、「効果の差」を表す係数を読める。交互作用を入れたときの、もとの変数の係数の意味を言える
- ダミー変数や交互作用の係数も、教材6 第3回「因果のグラフ」のグラフが正しいときにだけ、因果の効果として読めることを、本当の値が分かる疑似データで確かめられる

## 先に済ませておく回

- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材6 第1回「この教材での AI の使い方」
- 教材6 第2回「相関と因果の違い」
- 教材6 第3回「因果のグラフ」
- 教材6 第4回「回帰分析の基本」

## 文字のカテゴリを回帰分析に入れる

教材6 第4回「回帰分析の基本」では、「文字のカテゴリ（「文系」「理系」など）の扱い方は、第5回「ダミー変数と交互作用」で扱います。」と書きました。この回で扱います。

回帰分析の式は足し算の式なので、数でないもの（「自習」「塾」など）は、そのままでは入れられません。そこで、**ダミー変数**という、`0` か `1` の変数に直します。「塾なら 1、そうでなければ 0」のように、あるカテゴリに当てはまるかどうかを表す変数です。

まず、準備をします（数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため
import statsmodels.formula.api as smf   # 回帰分析のライブラリ（Colab に入っています）
```

題材は、学び方と成績です。学び方（`method`）は、`"self"`（自習）、`"cram"`（塾）、`"tutor"`（家庭教師）の3つ。学習意欲（`motivation`）が高い子ほど、塾や家庭教師を選びやすい、という疑似データを作ります。本当の効果は、**自習に比べて、塾が 4 点、家庭教師が 8 点**です。

教材6 第3回「因果のグラフ」の言葉で言うと、矢印は `学習意欲 → 学び方`、`学習意欲 → 成績`、`学び方 → 成績` の3本です。

```python
rng = np.random.default_rng(0)
n = 1500

motivation = rng.normal(0, 1, size=n)                      # 学習意欲

# 学び方：意欲が高いほど、塾・家庭教師を選びやすい（自習を基準にした確率の作り方）
logits = np.column_stack([np.zeros(n), 0.5 + 1.0 * motivation, -0.5 + 1.5 * motivation])
prob = np.exp(logits)
prob = prob / prob.sum(axis=1, keepdims=True)              # 各行の合計が 1 になる確率
choice = (rng.random(n)[:, None] > prob.cumsum(axis=1)).sum(axis=1)   # 確率に従って 0, 1, 2 を選ぶ
method = np.array(["self", "cram", "tutor"])[choice]

true_effect = pd.Series(method).map({"self": 0, "cram": 4, "tutor": 8}).to_numpy()   # 本当の効果（map は、辞書で値を置き換える）
score = 60 + true_effect + 6 * motivation + rng.normal(0, 5, size=n)

d = pd.DataFrame({"score": score, "method": method, "motivation": motivation})
print(d["method"].value_counts())
d.head()
```

`logits` から `choice` までの行は、「確率に従って、3つのうち1つを選ぶ」ための書き方です。細かい仕組みを覚える必要はありません。確かめたいのは、疑似データの**答え**（塾 4 点、家庭教師 8 点）が分かっていることです。

回帰分析のために、`method` を `0` か `1` の列に直すと、次のようになります。`pandas` の `get_dummies` で見てみましょう。

```python
dummies = pd.get_dummies(d["method"], dtype=int)    # カテゴリごとに、0 か 1 の列を作る
print(pd.concat([d["method"], dummies], axis=1).head())   # pd.concat(..., axis=1) は、表を横に並べる
```

たとえば、`method` が `"cram"` の行は、`cram` の列だけが `1` で、`self` と `tutor` は `0` です。

ただし、回帰分析に入れるときは、**3つの列を全部は入れません**。どれか1つの列（基準のカテゴリ）を除いて、**残りの2つ**を入れます。「`self` でも `cram` でもなければ `tutor`」のように、2つの列から残りの1つが決まるので、2つで足ります。3つ全部を入れると、3つの列の和はいつも `1` です。これは、式に自動で入る定数（`Intercept`）の、`1` が並んだ列と同じです。同じ情報が重なるので、係数を1つに決められなくなります。除いたカテゴリが**基準**です。

`statsmodels` の式は、文字の列を入れると、この作業を自動でしてくれます。

```python
model = smf.ols("score ~ method", data=d).fit()
print(model.params.round(2))
```

`Intercept` と、`method[T.self]`、`method[T.tutor]` の3つが出ます。`T.self` は、「`self` のとき 1 になるダミー変数」という意味です。`cram` が出てこないのは、`cram` が基準になっているからです。**何も指定しないと、文字の並び順（アルファベット順）で最初のカテゴリが基準になります**（`cram`、`self`、`tutor` の順なので、`cram`）。

## 係数は「基準との差」

係数をどう読むかを、カテゴリごとの平均と比べて確かめます。

```python
means = d.groupby("method")["score"].mean()
print(means.round(2))

print("基準（cram）の平均        ：", round(means["cram"], 2))
print("self の平均 - cram の平均 ：", round(means["self"] - means["cram"], 2))
print("tutor の平均 - cram の平均：", round(means["tutor"] - means["cram"], 2))
```

出力と、上の係数を見比べると、次のことが分かります。

- `Intercept`（`65.34`）は、**基準のカテゴリ（`cram`）の平均**
- `method[T.self]`（`-8.48`）は、「自習の平均 - 塾の平均」。**基準との差**
- `method[T.tutor]`（`5.94`）は、「家庭教師の平均 - 塾の平均」。これも基準との差

説明する変数がカテゴリだけのときは、係数は、このとおり、平均の差です。「自習の子は、塾の子より、平均して `8.48` 点低い」と読みます。

### やってみよう

`means["tutor"] - means["cram"]` を `means["tutor"] - means["self"]` に変えて、出力を見てみましょう。`14.42` になります。これは、次の節で、基準を `self` に変えたときの係数になります。確かめたら、元の式に戻します。

## 基準を変える

「自習に比べて、塾や家庭教師はどれだけ高いか」を知りたいときは、基準を `self` にします。式の中で、`C(method, Treatment(reference="self"))` と書きます。`C()` は「この列はカテゴリとして扱う」という印で、`Treatment(reference="self")` が、「`self` を基準にする」という指定です。

```python
model_ref = smf.ols("score ~ C(method, Treatment(reference='self'))", data=d).fit()
print(model_ref.params.round(2))

# 基準を変えても、当てはまりそのものは変わらない（同じ予測を出す）
print(np.allclose(model.fittedvalues, model_ref.fittedvalues))
```

`Intercept` が自習の平均（`56.86`）、塾が `8.48`、家庭教師が `14.42` になりました。基準を変えると、**係数の意味（何との差か）が変わります**が、式が表すカテゴリごとの平均は同じで、予測も同じです（`True` と出ます）。基準は、**比べたい相手**（ここでは自習）を選びます。

係数の名前が長いのは、`C(...)` の中身がそのまま名前になるからです。数を取り出すときは、`model_ref.params` を表示して、名前を確かめます。

### やってみよう

`Treatment(reference='self')` を `Treatment(reference='tutor')` に変えて、係数がどう変わるか見てみましょう。`self` の係数は `-14.42`（自習の平均 - 家庭教師の平均）、`cram` の係数は `-5.94`（塾の平均 - 家庭教師の平均）になります。確かめたら、`'self'` に戻します。

## 係数は、因果の効果か

ここまでの係数は、「カテゴリごとの平均の差」です。教材6 第4回「回帰分析の基本」で見たとおり、**データの中の関係**であって、それだけでは因果の効果ではありません。確かめましょう。

このデータでは、意欲が高い子ほど塾・家庭教師を選びやすいので、`学習意欲` が交絡（`学び方 ← 学習意欲 → 成績`）です。学び方ごとの意欲の平均を見ます。

```python
print(d.groupby("method")["motivation"].mean().round(2))
```

自習の子の意欲の平均はマイナス（`-0.55`）、家庭教師の子はプラス（`0.52`）です。**もともと意欲の高い子が、塾や家庭教師を選んでいます**。だから、学び方ごとの成績の平均の差には、学び方の効果だけでなく、意欲の差も混ざっています。

意欲をそろえた式と比べます。自習を基準にして、本当の効果（塾 4、家庭教師 8）も並べます。

```python
ref = "C(method, Treatment(reference='self'))"
names = {f"{ref}[T.cram]": "塾", f"{ref}[T.tutor]": "家庭教師"}
truth = {"塾": 4, "家庭教師": 8}

rows = []
for label, formula in [("何もそろえない", f"score ~ {ref}"),
                       ("意欲をそろえる", f"score ~ {ref} + motivation")]:
    fit = smf.ols(formula, data=d).fit()
    ci = fit.conf_int()
    for key, name in names.items():
        rows.append({"式": label, "カテゴリ": name, "係数": fit.params[key],
                     "下限": ci.loc[key, 0], "上限": ci.loc[key, 1], "本当の効果": truth[name]})

table = pd.DataFrame(rows)
print(table.round(2))

fig, ax = plt.subplots(figsize=(7, 3.5))
for i, (label, color) in enumerate([("何もそろえない", "gray"), ("意欲をそろえる", "tab:blue")]):
    sub = table[table["式"] == label].reset_index(drop=True)
    ypos = np.array([1.0, 0.0]) + 0.12 * (1 - 2 * i)
    ax.errorbar(sub["係数"], ypos, xerr=[sub["係数"] - sub["下限"], sub["上限"] - sub["係数"]],
                fmt="o", capsize=5, color=color, label=label)
for y, name in [(1.0, "塾"), (0.0, "家庭教師")]:
    ax.plot([truth[name]], [y], marker="D", color="red", linestyle="none",
            label="本当の効果" if y == 1.0 else None)
ax.set_yticks([1.0, 0.0])
ax.set_yticklabels(["塾（自習との差）", "家庭教師（自習との差）"])
ax.set_xlabel("自習との差（点）と、95% 信頼区間")
ax.set_title("ダミー変数の係数も、そろえ方で変わる")
ax.legend()
plt.tight_layout()
plt.show()
```

結果は次のとおりです。

- 何もそろえない式：塾が `8.48`、家庭教師が `14.42`。**どちらも、本当の効果（4 と 8）を、大きく超えています**。信頼区間（塾は `7.64` から `9.31`、家庭教師は `13.36` から `15.48`）も、本当の値を含みません
- 意欲をそろえた式：塾が `4.06`（信頼区間は `3.45` から `4.67`）、家庭教師が `7.98`（`7.19` から `8.76`）で、本当の効果が区間に入っています

ダミー変数の係数も、ふつうの係数と同じです。**基準との差が、因果の効果として読めるのは、グラフが正しく、そろえるべきもの（ここでは意欲）をそろえたときだけ**です。この疑似データでは、「意欲が交絡のすべてで、測れている」ように、自分で作ったので、意欲をそろえた式が本当の値に近くなります。実際のデータでは、本当の値は分からないので、この仮定は、データの外から（グラフを描いて）説明するしかありません。

## 交互作用：効果が人によって違う

ここまでは、「塾の効果は 4 点」のように、効果を**誰にでも同じ**としてきました。でも、現実には、効果は人によって違うことがあります。たとえば、新しい学習アプリは、基礎がまだ弱い子には効くけれど、基礎がすでに強い子には、あまり効かないかもしれません。このように、**ある変数の効果が、別の変数の値によって変わること**を、**交互作用**と呼びます。

新しい疑似データを作ります。学習アプリを使うか（`app`、使う＝1）、基礎が強いか（`strong`、強い＝1）です。意欲が高い子ほど、アプリを使いやすいとします。本当の効果は、**基礎が弱い子で 6 点、基礎が強い子で 2 点**です。

```python
rng = np.random.default_rng(0)
n = 2000

motivation = rng.normal(0, 1, size=n)                        # 学習意欲
strong = (rng.random(n) < 0.5).astype(int)                   # 基礎が強い＝1（意欲とは無関係に決める）
prob_app = 1 / (1 + np.exp(-1.2 * motivation))               # 意欲が高いほど、アプリを使いやすい
app = (rng.random(n) < prob_app).astype(int)                 # アプリを使う＝1

effect = np.where(strong == 1, 2, 6)                         # 本当の効果（基礎が強い子 2、弱い子 6）
score = 60 + 5 * strong + effect * app + 6 * motivation + rng.normal(0, 5, size=n)

a = pd.DataFrame({"score": score, "app": app, "strong": strong, "motivation": motivation})
print(a.groupby(["strong", "app"])["score"].agg(["mean", "size"]).round(2))
```

`app` も `strong` も、もとから `0` か `1` の変数（ダミー変数）なので、そのまま式に入れられます。

まず、交互作用を入れずに、意欲と基礎をそろえた式を作ります。

```python
m0 = smf.ols("score ~ app + strong + motivation", data=a).fit()
print(m0.params.round(2))
print(m0.conf_int().loc["app"].round(2).tolist())
```

`app` の係数は `3.61`（信頼区間は `3.09` から `4.13`）です。**全員に同じ効果がある**という式で求めたので、基礎が弱い子の 6 点と、強い子の 2 点の、中間あたりの数になっています。2つの効果を混ぜた数ですが、混ぜ方（重み）は回帰分析が決めるので、全員の効果の単純な平均と同じになるとは限りません。そして、「基礎が弱い子には 6 点、強い子には 2 点」という違いは、見えません。

違いを式に入れるには、**2つの変数の積**を、新しい変数として足します。`app × strong` は、「アプリを使い、かつ基礎が強い」ときだけ `1` になる変数です。式では、`app * strong` と書くと、`app + strong + app:strong` と同じ意味になります（`app:strong` が、積の変数です）。

```python
m1 = smf.ols("score ~ app * strong + motivation", data=a).fit()
# rename は、列の名前を付け直す。pd.concat(..., axis=1) で、係数と信頼区間を横に並べる
print(pd.concat([m1.params.rename("係数"), m1.conf_int().rename(columns={0: "下限", 1: "上限"})], axis=1).round(2))
```

結果の読み方は、次のとおりです。

- `app`（`6.04`、信頼区間は `5.36` から `6.73`）：`strong` が `0` のとき（**基礎が弱い子**）の、アプリの効果。本当の効果（6）に近い
- `strong`（`5.87`、信頼区間は `5.24` から `6.50`）：アプリを使わない子（`app` が `0`）で、基礎が強い子が、弱い子より高い点。本当の差は 5 で、この区間は 5 を含みません。95% 信頼区間でも、20 回に1回くらいは、本当の値を外します（教材6 第4回「回帰分析の基本」で見た、標本のゆれです）
- `app:strong`（`-4.68`、信頼区間は `-5.57` から `-3.79`）：**効果の差**。基礎が強い子では、アプリの効果が、弱い子より `4.68` 点小さい。本当の差は 2 - 6 = `-4`
- 基礎が強い子の効果は、`app` と `app:strong` の和で、`6.04 - 4.68 = 1.36` 点

ここで、**交互作用を入れたときの `app` の係数は、「全員の平均的な効果」ではありません**。「`strong` が `0` の子の効果」です。ふつうの係数は「ほかの変数をそろえたときの効果」と読みましたが、交互作用があるときは、「相手の変数が `0` のときの効果」と読みます。

「基礎が強い子の効果」は、2つの係数の和なので、2つの区間を足すだけでは、信頼区間になりません。`statsmodels` の `t_test` で出します。`"app + app:strong = 0"` は、「`app` と `app:strong` の係数の和」を調べる、という指定です。表の `coef` が和、`Conf. Int. Low` と `Conf. Int. Upp.` が、95% 信頼区間の下限と上限です。

```python
print(m1.t_test("app + app:strong = 0").summary_frame().round(3))
```

係数 `1.362`、信頼区間は `0.702` から `2.022` で、本当の効果（2）が入っています。

結果を、図でも見ます。意欲を平均（`0`）にそろえたときの、予測の成績を、基礎が弱い子と強い子で線にします。

```python
grid = pd.DataFrame({"app": [0, 1, 0, 1], "strong": [0, 0, 1, 1], "motivation": 0.0})
grid["pred"] = m1.predict(grid)

fig, ax = plt.subplots(figsize=(6, 4))
for s, label, color in [(0, "基礎が弱い", "tab:orange"), (1, "基礎が強い", "tab:blue")]:
    sub = grid[grid["strong"] == s]
    ax.plot(sub["app"], sub["pred"], marker="o", color=color, label=label)
ax.set_xticks([0, 1])
ax.set_xticklabels(["アプリを使わない", "アプリを使う"])
ax.set_ylabel("予測の成績（意欲が平均のとき）")
ax.set_title("線の傾きが、効果。2本の傾きが違う＝交互作用")
ax.legend()
plt.tight_layout()
plt.show()
```

オレンジの線（基礎が弱い）は大きく右上がり、青い線（基礎が強い）は、ゆるい右上がりです。**線の傾きが、アプリの効果**で、2本の傾きが違うことが、交互作用です。交互作用が無ければ、2本は平行になります。

連続の変数（意欲など）との交互作用も、同じ書き方です。`app * motivation` と書くと、`app:motivation` の係数は、「意欲が 1 大きいと、アプリの効果がどれだけ変わるか」を表します。

```python
m2 = smf.ols("score ~ app * strong + app * motivation", data=a).fit()
print(m2.params[["app:strong", "app:motivation"]].round(3))
print(m2.conf_int().loc["app:motivation"].round(3).tolist())
```

`app:motivation` の係数は `0.117` で、信頼区間は `-0.386` から `0.620` と、0 を含みます。この疑似データでは、効果は意欲によっては変わらない（基礎の強さだけで変わる）ように作ったので、**交互作用は、あるとは言えません**。

### やってみよう

`m1` の式 `"score ~ app * strong + motivation"` を、`"score ~ app + strong + app:strong + motivation"` に変えて、係数が同じになることを確かめましょう。`*` は、この書き方の短縮です。確かめたら、元に戻します。

## 交互作用の係数も、グラフが正しいときだけ

交互作用の係数も、ふつうの係数と同じで、因果の効果として読めるのは、グラフが正しいときだけです。意欲をそろえずに、同じ式を当てはめてみます。

```python
for label, formula in [("何もそろえない", "score ~ app * strong"),
                       ("意欲をそろえる", "score ~ app * strong + motivation")]:
    fit = smf.ols(formula, data=a).fit()
    low, high = fit.conf_int().loc["app:strong"]
    print(f"{label}：app {fit.params['app']:.2f}、app:strong {fit.params['app:strong']:.2f}"
          f"（信頼区間 [{low:.2f}, {high:.2f}]）")
print("本当の値：app 6、app:strong -4")
```

意欲をそろえないと、`app` は `11.88` で、本当の値（6）から大きくずれます。裏口の道（`アプリ ← 意欲 → 成績`）が開いているからです。意欲をそろえると、`6.04` になります。

一方、`app:strong` は、意欲をそろえなくても `-5.28`（信頼区間は `-6.57` から `-3.99`）で、本当の値（-4）は、ぎりぎり区間に入っています。この疑似データでは、基礎の強さを、意欲ともアプリの選びやすさとも無関係に決めました。そのため、意欲によるずれは、基礎が弱い子にも強い子にも、同じくらい加わります。`app:strong` は2つの効果の**差**なので、同じ大きさのずれは、引き算で消えます。`-5.28` と `-4` の違いは、標本のゆれです。

ただし、いつも消えるわけではありません。今度は、「基礎が弱い子だけ、意欲の高い子がアプリを選びやすい」というデータを作ります。基礎が強い子は、意欲に関係なく、半々でアプリを使います。変えるのはアプリの選び方だけで、本当の効果（弱い子 6 点、強い子 2 点）は同じです。

```python
rng = np.random.default_rng(0)
motivation2 = rng.normal(0, 1, size=n)
strong2 = (rng.random(n) < 0.5).astype(int)
slope = np.where(strong2 == 1, 0, 1.2)                       # 意欲の効き方：基礎が強い子 0、弱い子 1.2
prob_app2 = 1 / (1 + np.exp(-slope * motivation2))
app2 = (rng.random(n) < prob_app2).astype(int)
score2 = 60 + 5 * strong2 + np.where(strong2 == 1, 2, 6) * app2 + 6 * motivation2 + rng.normal(0, 5, size=n)
b = pd.DataFrame({"score": score2, "app": app2, "strong": strong2, "motivation": motivation2})

for label, formula in [("何もそろえない", "score ~ app * strong"),
                       ("意欲をそろえる", "score ~ app * strong + motivation")]:
    fit = smf.ols(formula, data=b).fit()
    low, high = fit.conf_int().loc["app:strong"]
    print(f"{label}：app {fit.params['app']:.2f}、app:strong {fit.params['app:strong']:.2f}"
          f"（信頼区間 [{low:.2f}, {high:.2f}]）")
```

意欲をそろえないと、`app:strong` は `-10.35`（信頼区間は `-11.68` から `-9.03`）で、本当の値（-4）から大きくずれました。意欲によるずれが、基礎が弱い子にだけ加わるので、引き算をしても消えないのです。意欲をそろえると `-4.76`（信頼区間は `-5.68` から `-3.85`）で、本当の値が区間に入ります。実際のデータでは、ずれが消えるかどうかは分からないので、交互作用を調べるときも、交絡をそろえます。

もう1つ、交互作用でよくある言い過ぎがあります。

- 「交互作用の p 値が小さいから、基礎の強さが、効果を**変えている**」：式が示すのは、「基礎が強い子と弱い子で、効果の大きさが**違う**」ことだけです。基礎の強さが原因かどうかは、別の問題です（たとえば、基礎が強い子と弱い子で、ほかにも違う点があるかもしれません）
- 「交互作用が見つからなかったから、効果は誰でも同じだ」：人数が少ないと、本当に違いがあっても、見つかりません（`app:motivation` のように、「違いがあるとは言えない」と、「違いは無い」は別です）

## 実例：朝食の効果は、寝不足の子で大きい

教材6 第3回「因果のグラフ」の実例と同じように、朝食と成績の疑似データで、効果が人によって違う場合を見ます。規則正しい生活（`regular`）が、朝食と成績の両方に影響します。さらに、寝不足か（`sleepy`、寝不足＝1）を考えます。寝不足は、規則正しい生活の子ほど少ないとします。**朝食の本当の効果は、寝不足でない子で 1 点、寝不足の子で 4 点**です。

```python
rng = np.random.default_rng(0)
n = 3000

regular = rng.normal(0, 1, size=n)                              # 規則正しい生活の度合い
sleepy = (rng.random(n) < 1 / (1 + np.exp(regular))).astype(int)   # 寝不足（規則正しいほど少ない）
prob_eat = 1 / (1 + np.exp(-2 * regular))                       # 規則正しいほど、朝食を食べやすい
breakfast = (rng.random(n) < prob_eat).astype(int)              # 朝食を食べたか（食べた＝1）

effect = np.where(sleepy == 1, 4, 1)                            # 本当の効果（寝不足 4、そうでない 1）
grade = 60 + effect * breakfast - 3 * sleepy + 6 * regular + rng.normal(0, 5, size=n)

b = pd.DataFrame({"grade": grade, "breakfast": breakfast, "sleepy": sleepy, "regular": regular})

for label, formula in [("何もそろえない（交互作用なし）", "grade ~ breakfast"),
                       ("規則正しい生活をそろえる（交互作用なし）", "grade ~ breakfast + sleepy + regular")]:
    fit = smf.ols(formula, data=b).fit()
    print(f"{label}：朝食の係数 {fit.params['breakfast']:.2f}")

fit_i = smf.ols("grade ~ breakfast * sleepy + regular", data=b).fit()
print(pd.concat([fit_i.params.rename("係数"), fit_i.conf_int().rename(columns={0: "下限", 1: "上限"})], axis=1).round(2))
print(fit_i.t_test("breakfast + breakfast:sleepy = 0").summary_frame().round(2))
```

結果は次のとおりです。

- 何もそろえない式：朝食の係数は `10.14`。本当の効果（1 と 4）から、大きくずれています
- そろえて、交互作用を入れない式：`2.18`。寝不足でない子の効果（1）と、寝不足の子の効果（4）を混ぜた数ですが、混ぜ方は回帰分析が決めるので、全員の効果の単純な平均とは限りません。寝不足かどうかで効果が違うことも見えません
- 交互作用を入れた式：`breakfast` が `0.74`（信頼区間は `0.14` から `1.33`）で、**寝不足でない子**の効果。`breakfast:sleepy` が `2.81`（`2.07` から `3.54`）で、**効果の差**。**寝不足の子**の効果は、`0.74 + 2.81 = 3.54` で、`t_test` の信頼区間は `2.96` から `4.12`。本当の効果（1 と 4）が、どちらも区間に入っています

「寝不足の子ほど、朝食の効果が大きい」という読み方ができるのは、**「規則正しい生活が交絡のすべてで、測れている」「寝不足は朝食の結果ではない」といった、グラフの仮定が正しいとき**です。この疑似データは、そう作ったので、本当の値に近くなりました。実際のデータで、同じ結果が出ても、「測っていない交絡が無いか」「寝不足が、朝食の結果として決まっていないか」を、グラフで確かめる必要があります。

## 例題

### 問1（コードを少し変える）

本文の学び方のデータ（`d`）で、基準を家庭教師（`'tutor'`）にして、意欲をそろえた式（`score ~ C(method, Treatment(reference='tutor')) + motivation`）を当てはめてください。塾と自習の係数は、それぞれ何を表していますか。また、「塾 - 自習」の差は、基準が自習のときの塾の係数（`4.06`）と、同じになりますか。

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。基準を変えたとき、2つのカテゴリの係数の差が、どうなるかを、自分で考えたいです。」

```python
# ここに書いてみよう
```

### 問2（コードを少し変える）

本文の2つ目の疑似データ（アプリのデータ）を作るコードで、`effect = np.where(strong == 1, 2, 6)` の行を `effect = 6`（誰でも効果は 6）に変えて、データを作り直し、`"score ~ app * strong + motivation"` の `app:strong` の係数と、95% 信頼区間を表示してください。本当の差は 0 です。信頼区間は 0 を含みますか。

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。効果が誰でも同じなら、交互作用の係数は本当はいくつか、自分で考えてから確かめたいです。」

```python
# ここに書いてみよう
```

### 問3（自分で書く）

実例の朝食のデータ `b` で、朝食の効果が、規則正しい生活（`regular`）の度合いによって変わるかを調べます。`"grade ~ breakfast * sleepy + breakfast * regular"` の式で回帰分析をして、`breakfast:regular` の係数と 95% 信頼区間を表示してください。この疑似データでは、効果は `regular` によっては変わらないように作ってあります。結果は、それと合っていますか。

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。`breakfast * sleepy + breakfast * regular` という式の係数の名前を `params` で確かめる方法を、自分で書きたいです。」

```python
# ここに書いてみよう
```

### 問4（自分で書く）

実例のデータ `b` で、次の2つの式の、寝不足でない子と寝不足の子の、朝食の効果を、信頼区間とあわせて表示してください（寝不足の子は、`t_test` で和を出します）。

- 式A：`"grade ~ breakfast * sleepy"`（規則正しい生活をそろえない）
- 式B：`"grade ~ breakfast * sleepy + regular"`（そろえる）

そのうえで、次の3つの文のうち、言えるものはどれか、答えてください。

1. 「式Aでも、寝不足の子のほうが効果が大きいという向きは式Bと同じだから、規則正しい生活はそろえなくてよい」
2. 「式Bで、寝不足の子の効果が約 3.5 点と出たのは、規則正しい生活が交絡のすべてで、グラフが正しいなら、朝食の効果と読める」
3. 「交互作用の p 値が小さいので、寝不足が、朝食の効果を大きくしている原因だと言える」

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。2つの係数の和の信頼区間を、`t_test` で出す書き方を、自分で書きたいです。」

```python
# ここに書いてみよう
```

## この回のポイント

- 文字のカテゴリは、ダミー変数（0 か 1）にして入れる。1つのカテゴリを**基準**にして、ほかの係数は「基準との差」。何も指定しないと、アルファベット順で最初のカテゴリが基準。`C(列, Treatment(reference="…"))` で変える。基準を変えても、予測は同じ
- 交互作用は、2つの変数の積を式に足したもの（`a * b`）。積の係数は「効果の差」で、交互作用があるとき、ふつうの係数は「相手の変数が 0 のときの効果」。ほかの人の効果は、係数の和（`t_test` で区間も出せる）
- ダミー変数の係数も、交互作用の係数も、因果の効果として読めるのは、教材6 第3回「因果のグラフ」のグラフが正しく、そろえるべきものをそろえたときだけ。そろえないと、大きさがずれることがある（向きまで変わることもある）

## 解答

### 問1の解答

```python
fit = smf.ols("score ~ C(method, Treatment(reference='tutor')) + motivation", data=d).fit()
print(fit.params.round(2))

ref = "C(method, Treatment(reference='tutor'))"
print(fit.params[f"{ref}[T.cram]"] - fit.params[f"{ref}[T.self]"])
```

基準が家庭教師なので、塾の係数は `-3.91`（塾 - 家庭教師）、自習の係数は `-7.98`（自習 - 家庭教師）です。「塾 - 自習」は、`-3.91 - (-7.98)` で、`4.06` になり、基準が自習のときの塾の係数（`4.06`）と同じです。基準を変えても、カテゴリどうしの差は変わりません。

### 問2の解答

```python
rng = np.random.default_rng(0)
n = 2000

motivation = rng.normal(0, 1, size=n)
strong = (rng.random(n) < 0.5).astype(int)
prob_app = 1 / (1 + np.exp(-1.2 * motivation))
app = (rng.random(n) < prob_app).astype(int)

effect = 6                                                   # 誰でも効果は 6
score = 60 + 5 * strong + effect * app + 6 * motivation + rng.normal(0, 5, size=n)
a0 = pd.DataFrame({"score": score, "app": app, "strong": strong, "motivation": motivation})

fit = smf.ols("score ~ app * strong + motivation", data=a0).fit()
print(fit.params["app:strong"], fit.conf_int().loc["app:strong"].tolist())
```

`app:strong` の係数は `-0.68`、信頼区間は `-1.57` から `0.21` で、0 を含みます。本当の差は 0 なので、合っています。ただし、係数そのものは `-0.68` と、0 ではありません。標本のゆれで、本当は無い差が、少し出ることがあります。信頼区間が 0 を含むので、「違いがあるとは言えない」と読みます（区間は `-1.57` から `0.21` までを含むので、「違いは無い」とまでは言い切れません）。

### 問3の解答

```python
fit = smf.ols("grade ~ breakfast * sleepy + breakfast * regular", data=b).fit()
print(fit.params.round(3))
print(fit.conf_int().loc["breakfast:regular"].round(3).tolist())
```

`breakfast:regular` の係数は `0.041`、信頼区間は `-0.446` から `0.528` で、0 を含みます。この疑似データでは、効果は `regular` によって変わらないように作ってあるので、合っています（`breakfast:sleepy` は `2.83` で、こちらは 0 から離れています）。ただし、区間は、`-0.4` から `0.5` くらいまでを含むので、「変わらない」と言い切るのではなく、「変わるとは言えない」と読みます。

### 問4の解答

```python
for label, formula in [("式A", "grade ~ breakfast * sleepy"),
                       ("式B", "grade ~ breakfast * sleepy + regular")]:
    fit = smf.ols(formula, data=b).fit()
    ci = fit.conf_int().loc["breakfast"]
    print(f"{label}：寝不足でない子 {fit.params['breakfast']:.2f} [{ci[0]:.2f}, {ci[1]:.2f}]")
    t = fit.t_test("breakfast + breakfast:sleepy = 0").summary_frame().iloc[0]
    print(f"{label}：寝不足の子 {t['coef']:.2f} [{t['Conf. Int. Low']:.2f}, {t['Conf. Int. Upp.']:.2f}]")
```

式Aは、寝不足でない子が `7.66`（`6.96` から `8.37`）、寝不足の子が `10.11`（`9.42` から `10.80`）です。式Bは、寝不足でない子が `0.74`（`0.14` から `1.33`）、寝不足の子が `3.54`（`2.96` から `4.12`）です。本当の効果は 1 と 4 です。式Aは、どちらも大きくずれ、本当の値は区間の外です。

言えるのは、2 です。

1. 言えません。式Aの「寝不足の子のほうが大きい」という向きは、式Bと同じですが、数は、`7.66` と `10.11` で、本当の 1 と 4 から大きくずれています。裏口の道（`朝食 ← 規則正しい生活 → 成績`）が開いているからです。向きが同じなのは、この疑似データでは、ずれが2つのグループで同じくらい（どちらも 6 点あまり）だからです。ずれの大きさがグループで違うデータでは、向きが変わることもあります
2. 言えます。ただし、「規則正しい生活が交絡のすべてで、測れている」「寝不足は朝食の結果ではない」という、グラフの仮定が正しいときです。この疑似データでは、そう作ったので、本当の効果（4）が区間に入っています
3. 言えません。交互作用の p 値が小さいことが示すのは、「寝不足の子と、そうでない子で、効果の大きさが違う」ことだけです。寝不足が原因かどうかは、グラフと、集め方の問題です

次の回：第6回「ランダム化比較試験」
