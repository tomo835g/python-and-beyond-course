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

# 教材1「Python」第2部 第12回　グラフをもっと

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/1_python/part2/12_plots_more.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- `fig, ax = plt.subplots()` の書き方（図と軸を自分で持つ書き方）で、複数のグラフを、軸をそろえて並べられる
- ヒストグラム・箱ひげ図・バイオリン図・誤差バー・色や大きさで値を表す散布図・対数目盛り・注釈を使い分けられる
- 色づかい（カラーマップ）を選び、`savefig` で画像を保存し、pandas の表から `ax=` を指定して描ける

## 先に済ませておく回

- 第1部 第9回「ライブラリを使う」（`import`、`!pip install`）
- 第1部 第10回「NumPy」（乱数、配列）
- 第1部 第11回「pandas」（表、列の取り出し、`groupby`）
- 第1部 第12回「グラフ」（`plt.plot`、`plt.scatter`、`plt.hist`、`plt.subplots` の初歩、`savefig`）

第2部は、興味のある回だけを読む作りです。この回も、上の回が分かれば、単独で読めます。第1部 第12回「グラフ」で見たことは、くり返さずに、その先を扱います。なお、「グラフでどう見せると、正直に伝わるか（だましにならないか）」は、第2部 第13回「伝わるグラフ、だますグラフ」で扱います。この回は、「いろいろなグラフの描き方」の回です。

## 準備：ライブラリと疑似データ

第1部 第12回「グラフ」と同じく、日本語を表示するための `matplotlib-fontja` を入れます（`-q` は、表示を少なくする指定です）。Colab の接続が切れたあとは、このセルから、もう一度実行します。

```python
!pip install -q matplotlib-fontja
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja
```

この回で使う疑似データを作ります。ある授業の 3 クラス（A、B、C）、各 40 人の、数学と英語の点数と、1 週間の勉強時間です。乱数は固定しているので、いつ実行しても同じデータになります。作り方の細かいところは読み飛ばして構いません（`rng.gamma` は、勉強時間らしい、0 より大きく右に裾の長い乱数を作ります。`rng.normal` は、平均と散らばりを指定して、正規分布の乱数を作ります。`min` と `max` を組み合わせた行は、点数を 0 から 100 の範囲に収めます）。

```python
rng = np.random.default_rng(0)

n_per_class = 40
class_names = ["A", "B", "C"]
class_bonus = {"A": 0, "B": 4, "C": -3}   # クラスごとの、点数の底上げ（疑似データ用）

rows = []
for name in class_names:
    hours = rng.gamma(shape=4.0, scale=2.0, size=n_per_class)       # 勉強時間（時間）
    math = 45 + 2.5 * hours + class_bonus[name] + rng.normal(0, 8, n_per_class)
    english = 50 + 1.5 * hours + rng.normal(0, 10, n_per_class)
    for h, m, e in zip(hours, math, english):
        rows.append({"クラス": name, "勉強時間": h,
                     "数学": min(max(m, 0), 100), "英語": min(max(e, 0), 100)})

scores = pd.DataFrame(rows)
print(scores.shape)
scores.head()
```

120 行の表です。クラスごとの平均を見ておきます。

```python
scores.groupby("クラス")[["勉強時間", "数学", "英語"]].mean().round(1)
```

## plt.＊ と、fig, ax の書き方

第1部 第12回「グラフ」の最初の方では、`plt.plot(…)`、`plt.title(…)` のように、`plt.` で始まる命令でグラフを描きました。この書き方は、「いま描いているグラフ」を matplotlib が覚えていて、そこに命令が効く、という仕組みです。1 枚だけなら、これで足ります。

ところが、グラフが何枚もあると、「いま、どのグラフに命令しているのか」が、見えにくくなります。そこで、**描く場所を、自分の変数で持つ**書き方があります。

- **Figure（フィギュア、図）**：画像 1 枚ぶんの、全体の枠（変数名は `fig`）
- **Axes（アクシズ、軸）**：その中の、1 つ 1 つのグラフ（目盛り・題・線などを持つ領域。変数名は `ax`）。「軸」と呼んでいますが、グラフ 1 枚ぶんのことです

`fig, ax = plt.subplots()` で、図と軸が 1 つずつできます。第1部 第12回「グラフ」の「画像として保存する」の節で、すでに使った形です。

```python
fig, ax = plt.subplots(figsize=(5, 3.5))

ax.scatter(scores["勉強時間"], scores["数学"], s=15)
ax.set_title("勉強時間と数学の点数")
ax.set_xlabel("勉強時間（時間）")
ax.set_ylabel("数学")

plt.show()
```

`plt.` の命令と、`ax.` の命令は、ほぼ対応しています。違いは、題や軸ラベルの名前に `set_` が付くことです。

| `plt.` の書き方 | `ax.` の書き方 |
|---|---|
| `plt.plot(x, y)` | `ax.plot(x, y)` |
| `plt.scatter(x, y)` | `ax.scatter(x, y)` |
| `plt.title("題")` | `ax.set_title("題")` |
| `plt.xlabel("名前")` | `ax.set_xlabel("名前")` |
| `plt.ylabel("名前")` | `ax.set_ylabel("名前")` |
| `plt.xlim(0, 10)` | `ax.set_xlim(0, 10)` |
| `plt.legend()` | `ax.legend()` |

`ax.` の書き方なら、2 枚目の軸 `ax2` を作っても、`ax.` で始まる命令は、最初の軸にだけ効きます。**どのグラフへの命令かが、コードを読むだけで分かります。** これが、複数のグラフを描くときに、この書き方を使う理由です。

### やってみよう

`s=15` を `s=40` に変えて、点の大きさが変わることを確かめましょう（`s` は、点の大きさです）。

## 複数のグラフを並べる：nrows、ncols、sharex、sharey

`plt.subplots(行の数, 列の数)` で、格子状に軸を並べます。第1部 第12回「グラフ」では、`tight_layout` を使いましたが、ここでは、もう少し新しい書き方の `layout="constrained"` を使います（グラフどうしが重ならないよう、間隔を自動で整えます）。

3 クラスの英語の点数を、並べて比べます。`sharex=True`、`sharey=True` は、**目盛りの範囲を、並べた軸でそろえる**指定です。そろえないと、軸ごとに目盛りが自動で決まって、見かけだけで比べてしまうことがあります。

```python
fig, axes = plt.subplots(nrows=1, ncols=3, figsize=(10, 3), sharex=True, sharey=True,
                         layout="constrained")

for ax, name in zip(axes, class_names):
    one_class = scores[scores["クラス"] == name]
    ax.hist(one_class["英語"], bins=10, range=(0, 100))
    ax.set_title(f"クラス {name}")
    ax.set_xlabel("英語")

axes[0].set_ylabel("人数")
plt.show()
```

`nrows` が行の数、`ncols` が列の数です。`axes` は、1 行だけ（または 1 列だけ）なら 1 次元（`axes[0]`、`axes[1]`、…）、行も列も 2 以上なら 2 次元（`axes[0, 1]` のように、行と列）になります。`zip(axes, class_names)` は、軸と名前を 1 つずつ組にして、`for` で順に取り出す書き方です（第1部 第7回「繰り返し」の `for` と同じ形です）。`range=(0, 100)` は、ヒストグラムで数える範囲です。

3 枚とも、横軸は 0 から 100、縦軸（人数）も、同じ目盛りになっています。左端の軸にだけ、縦軸のラベルを付けました。`sharey=True` だと、右 2 枚の縦軸の数字は、省かれます。

### やってみよう

`sharey=True` を `sharey=False` に変えて、縦軸の目盛りが、軸ごとに別々になることを確かめましょう。

## 2 つの量を、1 つのグラフに：twin 軸

単位の違う 2 つの量（たとえば、気温と降水量）を、横軸をそろえて 1 つのグラフに重ねたいときは、**`ax.twinx()`**（ツイン・エックス）で、縦軸だけが別の、双子の軸を作ります。ここでは、勉強時間の区間ごとの、数学の平均点（線）と、人数（棒）を重ねてみます。

```python
scores["時間の区間"] = pd.cut(scores["勉強時間"], bins=[0, 5, 10, 15, 40],
                              labels=["〜5", "5〜10", "10〜15", "15〜"])
by_hours = scores.groupby("時間の区間", observed=True)["数学"].agg(["mean", "count"])
print(by_hours.round(1))

fig, ax = plt.subplots(figsize=(6, 3.5))
ax.bar(by_hours.index.astype(str), by_hours["count"], color="lightgray")
ax.set_xlabel("勉強時間の区間（時間）")
ax.set_ylabel("人数")

ax2 = ax.twinx()                       # 横軸は同じで、縦軸だけ右側に別に持つ軸
ax2.plot(by_hours.index.astype(str), by_hours["mean"], marker="o", color="tab:red")
ax2.set_ylabel("数学の平均点", color="tab:red")

plt.show()
```

`pd.cut` は、数値を区間に分けて、区間の名前を付ける pandas の命令です（`bins` に区間の境目を並べます。`0` と `5` なら「0 より大きく 5 以下」の区間です）。`observed=True` は、人が 1 人もいない区間を、結果に入れない指定です（付けないと、pandas のバージョンによっては注意の表示が出ます）。`agg(["mean", "count"])` は、第1部 第11回「pandas」で見た、平均と人数をまとめて求める書き方です。灰色の棒が人数（左の軸）、赤い線が数学の平均点（右の軸）です。勉強時間が長い区間ほど、平均点が高くなっています。

縦軸が 2 本あるグラフは、どちらの軸の線かを、色などで分かるようにしないと、読み間違えます。また、2 本の軸の範囲の取り方しだいで、見かけが変わるので、使いすぎないほうが安全です（この点は、第2部 第13回「伝わるグラフ、だますグラフ」でも触れます）。

## ヒストグラムを使いこなす：bins と density

ヒストグラムの `bins`（区間の数）は、小さすぎると大まかすぎて、大きすぎると、ぎざぎざで形が分かりません。いくつか並べて、見え方を確かめます。

```python
fig, axes = plt.subplots(1, 3, figsize=(10, 3), layout="constrained")

for ax, bins in zip(axes, [4, 10, 30]):
    ax.hist(scores["数学"], bins=bins)
    ax.set_title(f"bins={bins}")
    ax.set_xlabel("数学")
    ax.set_ylabel("人数")

plt.show()
```

ここでは、縦軸をそろえていません（`sharey` を付けていません）。`bins` が違うと、1 つの区間の幅が違うので、1 つの棒に入る人数も、もともと違うからです。

`bins=4` では、区間が粗すぎて、山の形が分かりにくく、`bins=30` では、区間ごとの人数が少なくて、ぎざぎざになっています。`bins=10` あたりが、全体の形が見える程度です。「正解の bins」はなく、データの数に応じて、いくつか試して決めます。

もう 1 つ大事なのが、`density=True` です。これを付けると、縦軸が「人数」ではなく、**全体の面積が 1 になるように割った高さ（密度）**になります。人数の違うグループの形を比べるときに便利です。たとえば、クラス A の英語（40 人）と、そこから 13 人だけを取り出したもの（人数をわざと約 3 分の 1 にしたもの）を、重ねて描いてみます。`iloc[:13]` は、表の上から 13 行を取り出す pandas の書き方です。

```python
class_a = scores[scores["クラス"] == "A"]["英語"]
class_a_small = class_a.iloc[:13]              # 同じクラスから、13 人だけ取り出したもの

fig, (left, right) = plt.subplots(1, 2, figsize=(9, 3.2), sharex=True, layout="constrained")

for data, label in [(class_a, "40 人"), (class_a_small, "13 人")]:
    left.hist(data, bins=8, range=(0, 100), alpha=0.5, label=label)
    right.hist(data, bins=8, range=(0, 100), alpha=0.5, label=label, density=True)

left.set_title("人数のまま")
right.set_title("density=True")
left.set_ylabel("人数")
right.set_ylabel("密度")
left.legend()
plt.show()
```

`alpha=0.5` は、透明度です（0 から 1。小さいほど透けます）。左は、人数がちがうので、13 人のほうが全体に低く見えます。右は、どちらも棒の面積の合計が 1 になるようにそろえているので、人数の違いに引きずられずに、「形」を比べやすくなります。ただし、13 人は少ないので、形そのものが、あまり当てになりません。

### やってみよう

`bins=8` を `bins=20` に変えて、形がどう変わるか確かめましょう。

## 箱ひげ図とバイオリン図：グループごとの分布を比べる

クラスごとの分布を比べるとき、ヒストグラムを何枚も並べる代わりに、**箱ひげ図**（`boxplot`）を使えます。1 つのグループを、箱とひげで表します。

- 箱の中の線：中央値（真ん中の値）
- 箱の上下の端：データを小さい順に並べたときの、4 分の 1 の位置と、4 分の 3 の位置（箱の中に、真ん中あたりの半分のデータが入ります）
- ひげ：箱から伸びる線。matplotlib の決まった設定では、箱の端から「箱の長さの 1.5 倍」までの範囲にあるデータのうち、一番遠いデータまで伸びます
- 点：ひげの外にあるデータ（外れ値の候補）

**バイオリン図**（`violinplot`）は、分布の形（ヒストグラムをなめらかにした曲線を、左右対称に描いた形）を表します。膨らんでいるところに、データが多くあります。matplotlib の `violinplot` では、縦の線が最小から最大まで、`showmedians=True` を付けると、真ん中の横線が中央値です。

```python
data_by_class = [scores[scores["クラス"] == name]["英語"] for name in class_names]

fig, (left, right) = plt.subplots(1, 2, figsize=(9, 3.5), sharey=True, layout="constrained")

left.boxplot(data_by_class, tick_labels=class_names)
left.set_title("箱ひげ図")

right.violinplot(data_by_class, showmedians=True)
right.set_xticks([1, 2, 3], labels=class_names)
right.set_title("バイオリン図")

left.set_ylabel("英語")
for ax in (left, right):
    ax.set_xlabel("クラス")
plt.show()
```

1 行目の `[… for name in class_names]` は、`for` で取り出した名前ごとに、`…` の部分の値を作って、リストに並べる書き方です（**リスト内包表記**と言います。第1部 第7回「繰り返し」の「リストを短く作る：内包表記」で習いました。`for` で `append` してリストを作るのと、同じ結果になります）。ここでは、クラスごとの英語の点数の列が、3 つ並んだリストになります。

`boxplot` は、このように、グループごとのデータを、リストに並べて渡します。`tick_labels=` は、横軸の名前です（matplotlib 3.9 で、`labels=` から名前が変わりました。古い matplotlib で `tick_labels` が使えないときは、`labels=` にします）。`violinplot` は、横軸の位置が 1、2、3 になるので、`set_xticks` で、位置にクラスの名前を付けています。どちらも、3 クラスの中心（中央値）や、散らばりの大きさを、1 枚で比べられます。このデータでは、3 クラスの中央値はどれも 60 点くらいで、どのクラスにも、ひげの外の低い点（外れ値の候補）があります。箱ひげ図は、中央値や外れ値が分かりやすく、バイオリン図は、「山が 2 つある」といった、箱ひげ図では見えない分布の形も分かります。

## 散布図：色と大きさで、3 つ目・4 つ目の量を表す

散布図は、点の**色**（`c=`）と**大きさ**（`s=`）に、別の量を割り当てると、横軸と縦軸のほかに、もう 2 つの量を載せられます。色に量を割り当てたときは、**カラーバー**（色と値の対応表）を、`fig.colorbar` で付けないと、色が何を表すのか分かりません。

```python
fig, ax = plt.subplots(figsize=(6.5, 4.5), layout="constrained")

points = ax.scatter(scores["数学"], scores["英語"],
                    c=scores["勉強時間"],            # 色：勉強時間
                    s=scores["勉強時間"] * 6,        # 大きさ：勉強時間（比例）
                    cmap="viridis", alpha=0.7)
fig.colorbar(points, ax=ax, label="勉強時間（時間）")

ax.set_xlabel("数学")
ax.set_ylabel("英語")
ax.set_title("数学と英語の点数（色と大きさ：勉強時間）")
plt.show()
```

`ax.scatter` が返す値（ここでは `points`）を `fig.colorbar` に渡すと、その点の色の割り当てを使って、カラーバーが作られます。`cmap="viridis"` は、色の並びの名前（カラーマップ）です。数学と英語は、ゆるやかな右上がりに並び、勉強時間の長い点（明るい色で、大きい点）は、右上に多く集まっています。

ここでは、色と大きさに同じ量（勉強時間）を割り当てました。別々の量を割り当てると、1 枚に載る情報は増えますが、読みにくくもなります。

## 誤差バー：ばらつきも一緒に見せる

平均だけを棒や点で見せると、「その平均のまわりに、データがどれくらい散らばっているのか」が分かりません。**誤差バー**（`errorbar`）は、平均に、「ばらつきの幅」を線で足して見せます。ここでは、クラスごとの数学の平均と、標準偏差（ばらつきの大きさを表す数。第1部 第10回「NumPy」の `std`）を使います。なお、pandas の `std` は、第1部 第10回「NumPy」の `np.std` と違い、`n - 1` で割る形（標本の標準偏差）です。

```python
stats = scores.groupby("クラス")["数学"].agg(["mean", "std"])
print(stats.round(1))

fig, ax = plt.subplots(figsize=(5, 3.5))
ax.errorbar(stats.index, stats["mean"], yerr=stats["std"],
            fmt="o", capsize=6)
ax.set_title("数学の平均点（線は ± 標準偏差）")
ax.set_xlabel("クラス")
ax.set_ylabel("数学の平均点")
ax.set_ylim(0, 100)
plt.show()
```

`yerr=` に、上下に伸ばす長さを渡します。`fmt="o"` は、点の印、`capsize=6` は、線の端の横棒の長さです。点が平均（A は約 65.5、B は約 68.4、C は約 64.7）、線が「平均 ± 標準偏差」で、3 クラスの線が、大きく重なっているのが見えます。平均に差があるように見えても、一人ひとりの散らばりと比べると、差は小さい、ということがあります。

誤差バーの線の長さは、何を使うかで意味が変わります。標準偏差なら「一人ひとりの点数の散らばり」、標準誤差（標準偏差を、人数の平方根で割ったもの）なら「平均の値そのものの、確かさ」で、標準誤差のほうがずっと短くなります。どちらかは、グラフを見ただけでは分からないので、上のように題や説明に**書き添えます**。

## 対数目盛り：桁が大きく違うデータ

増え方が「何倍」で決まるデータ（アプリの利用者数など）は、数が桁ごとに違います。普通の目盛りでは、小さい値のところが、つぶれて見えません。縦軸を**対数目盛り**（`ax.set_yscale("log")`）にすると、「10 倍ごとに同じ間隔」の目盛りになり、「毎月 1.4 倍」のように、同じ倍率で増え続ける増え方は、直線になります。

```python
months = np.arange(1, 25)
users = 100 * 1.4 ** months * rng.uniform(0.8, 1.2, size=months.size)   # 毎月約 1.4 倍の疑似データ（uniform で 0.8〜1.2 倍のゆらぎを付ける）

fig, (left, right) = plt.subplots(1, 2, figsize=(9, 3.2), layout="constrained")

left.plot(months, users, marker="o")
left.set_title("普通の目盛り")

right.plot(months, users, marker="o")
right.set_yscale("log")
right.set_title("縦軸が対数目盛り")

for ax in (left, right):
    ax.set_xlabel("月")
    ax.set_ylabel("利用者数（人）")
plt.show()
```

左は、後ろの方で急に立ち上がり、前半の変化が見えません。右は、ほぼ右上がりの直線になっていて（縦軸の `10^2`、`10^3` は、100、1000 のことです）、「同じ割合で増え続けている」ことが分かります。対数目盛りでは、0 や、マイナスの値を、描けません（対数が決まらないため）。また、見慣れない人には、読み方が分かりにくいので、「縦軸は対数目盛り」と書き添えます。

## 注釈：ax.text と ax.annotate

グラフの中に、文字を足せます。`ax.text(x, y, "文字")` は、グラフの座標 `(x, y)` に文字を置きます。`ax.annotate("文字", xy=指す点, xytext=文字の位置, arrowprops=…)` は、矢印つきで、ある点を指します。

数学の点数が一番高い人を、矢印で示してみます。

```python
best = scores.loc[scores["数学"].idxmax()]    # 数学が最高点の行
print(best["クラス"], round(best["勉強時間"], 1), round(best["数学"], 1))

fig, ax = plt.subplots(figsize=(6, 4), layout="constrained")
ax.scatter(scores["勉強時間"], scores["数学"], s=15)

ax.annotate(f"最高点 {best['数学']:.0f} 点",
            xy=(best["勉強時間"], best["数学"]),                  # 指す点
            xytext=(best["勉強時間"] - 12, best["数学"] - 12),   # 文字の位置
            arrowprops={"arrowstyle": "->"})
ax.text(1, 5, "疑似データ", color="gray")

ax.set_xlabel("勉強時間（時間）")
ax.set_ylabel("数学")
ax.set_ylim(0, 105)
plt.show()
```

`idxmax()` は、最大の値のある行の番号を返す pandas の命令で、`scores.loc[番号]` で、その行を取り出します。この疑似データでは、100 点（100 点を超えた分を 100 に収めたもの）が 2 人いて、`idxmax()` は、表で先にある 1 人（クラス B、勉強時間 15.6 時間）を返します。グラフの右端の、もう 1 つの 100 点の点は、指していません。`arrowprops` は、矢印の見た目を指定する辞書です（第1部 第5回「辞書と集合」）。注釈は、「見てほしい点」だけに、少なく使うのがコツです。

## 色づかい：スタイルとカラーマップ

色の選び方は、読みやすさに、大きく影響します。

- **カテゴリ（クラス A、B、C のような区別）には、`tab10`**：10 色の、はっきり区別できる色の組です。グラフの色を、何も指定しなければ、この色が順に使われます
- **量の大小には、`viridis`**：暗い紫から、明るい黄色へ、明るさが一方向に、なめらかに変わります。色の見分けにくい人にも読みやすく、白黒で印刷しても大小が分かるように、作られています。赤から緑へ変わる虹のような色づかいは、色の見分けにくい人に読みにくいので、避けたほうが無難です
- **0 を中心に、プラスとマイナスを分けたいときには、`coolwarm`**：青から赤へ変わる、「2 方向」のカラーマップです

`plt.style.use("スタイル名")` で、グラフ全体の見た目（背景、グリッド線、色の組など）を、まとめて切り替えられます。`plt.style.use` は、そのあとの全部のグラフに効きます。1 つのグラフだけに使うなら、`with plt.style.context("スタイル名"):` を使います（`with` の中に字下げして書いた部分にだけ効きます）。

```python
cmap_viridis = plt.get_cmap("viridis")
tab10 = plt.get_cmap("tab10")

fig, axes = plt.subplots(1, 2, figsize=(9, 3), layout="constrained")

for name in class_names:
    one_class = scores[scores["クラス"] == name]
    axes[0].scatter(one_class["数学"], one_class["英語"], s=18,
                    color=tab10(class_names.index(name)), label=f"クラス {name}")
axes[0].legend()
axes[0].set_title("tab10：カテゴリの区別")

gradient = np.linspace(0, 1, 256).reshape(1, -1)
axes[1].imshow(gradient, aspect="auto", cmap=cmap_viridis)
axes[1].set_title("viridis：量の大小")
axes[1].set_yticks([])
axes[1].set_xticks([])
plt.show()
```

`plt.get_cmap("名前")` で、カラーマップを取り出し、`tab10(0)`、`tab10(1)` のように、番号で色を 1 つずつ取り出せます。右は、`viridis` の色が、左から右へ、どう変わるかの見本です（`imshow` は、数の並びを、色で表す命令です）。

スタイルを実際に切り替えてみます。

```python
with plt.style.context("ggplot"):
    fig, ax = plt.subplots(figsize=(5, 3))
    ax.hist(scores["数学"], bins=10)
    ax.set_title("ggplot スタイル")
    plt.show()
```

背景やグリッドの見た目が、これまでのグラフと変わっています。使えるスタイルの名前は `plt.style.available` で見られます（matplotlib のバージョンで、増減することがあります）。

### やってみよう

`"ggplot"` を `"bmh"` に変えて、見た目が変わることを確かめましょう。

## 画像として保存する：savefig の指定

第1部 第12回「グラフ」で、`savefig` を使いました。ここでは、よく使う指定を足します。

```python
fig, ax = plt.subplots(figsize=(5, 3.5))
ax.scatter(scores["勉強時間"], scores["数学"], s=15)
ax.set_xlabel("勉強時間（時間）")
ax.set_ylabel("数学")
ax.set_title("勉強時間と数学")

fig.savefig("math_hours.png", dpi=150, bbox_inches="tight")
plt.show()
```

`dpi` は、画像の細かさです（印刷や、スライドに貼るなら 150〜300 くらい。大きいほど、ファイルも大きくなります）。`bbox_inches="tight"` は、題や軸のラベルが、画像からはみ出して切れないよう、余白を調整して保存する指定です。保存したファイルは、いまのフォルダ（Colab では、左のファイルの一覧）に、できています。確かめましょう。

```python
import os

print(os.path.exists("math_hours.png"), os.path.getsize("math_hours.png") > 0)
```

`True True` なら、ファイルがあり、中身が空ではありません。ファイルの名前の最後を `.pdf` や `.svg` にすると、拡大しても粗くならない形式でも保存できます。

## pandas の表から描く：.plot(ax=ax)

第1部 第12回「グラフ」で、pandas の表から `.plot.bar()` で描きました。その回の実例では、`ax=left` のように、**どの軸に描くか**を指定していました。この `ax=` を使うと、pandas のグラフを、自分で作った格子の、好きな場所に置けます。

```python
fig, (left, right) = plt.subplots(1, 2, figsize=(9, 3.5), layout="constrained")

class_means = scores.groupby("クラス")[["数学", "英語"]].mean()
class_means.plot.bar(ax=left, rot=0)                 # rot=0 は、横軸の文字を横向きにする
left.set_title("クラスごとの平均点")
left.set_ylabel("点")
left.set_ylim(0, 85)                                # 凡例が棒に重ならないよう、上に余白を作る

scores.plot.scatter(x="勉強時間", y="数学", ax=right, s=15)
right.set_title("勉強時間と数学")

plt.show()
```

pandas の `.plot` は、中で matplotlib を使っていて、`ax=` を渡すと、その軸に描きます。描いたあとで、`left.set_title(…)` のように、軸の命令で整えられます。これが、`fig, ax` の書き方の利点です。

## 余談：seaborn（読み飛ばしても構いません）

**seaborn**（シーボーン）は、matplotlib の上に作られたライブラリで、統計向けのグラフを、少ない行数で、見栄えよく描けます。Colab には、最初から入っています（入っていなければ、`!pip install seaborn`）。この教材では、ここで見るだけです。

```python
import seaborn as sns

fig, (left, right) = plt.subplots(1, 2, figsize=(9, 3.5), layout="constrained")

sns.boxplot(data=scores, x="クラス", y="英語", ax=left)
sns.scatterplot(data=scores, x="数学", y="英語", hue="クラス", ax=right)

plt.show()
```

`data=scores` に表を渡して、`x=`、`y=` に列の名前を書くだけで、グループごとの箱ひげ図や、クラスで色分けした散布図が描けます。`ax=` も、pandas と同じように使えます。seaborn のグラフも、軸が手に入るので、これまでの `ax.set_title(…)` や `savefig` が、そのまま使えます。seaborn を読み込むだけでは、日本語の表示は変わりません。ただし、seaborn の見た目をまとめて変える `sns.set_theme()` を使うと、フォントの設定も変わって、文字が「□」になることがあります。そのときは、`sns.set_theme(font="IPAexGothic")` のように、フォントの名前を指定します（`matplotlib_fontja` が入れるフォントの名前です）。

## 実例：クラスの成績ダッシュボードを、1 枚の画像に

ここまでの道具で、3 クラスの成績を、2 行 2 列の「ダッシュボード」（いくつかのグラフを、1 枚にまとめたもの）にします。

- 左上：英語の点数の箱ひげ図（クラスごと）
- 右上：数学のヒストグラム（クラスで重ねて）
- 左下：勉強時間と数学の散布図（クラスで色分け）、最高点に注釈
- 右下：クラスごとの平均点と、標準偏差の誤差バー（数学と英語）

```python
tab10 = plt.get_cmap("tab10")
class_colors = {name: tab10(i) for i, name in enumerate(class_names)}   # クラスごとの色（辞書）

fig, axes = plt.subplots(2, 2, figsize=(11, 8), layout="constrained")
fig.suptitle("クラスの成績ダッシュボード（疑似データ）", fontsize=14)

# 左上：箱ひげ図
ax = axes[0, 0]
english_by_class = [scores[scores["クラス"] == name]["英語"] for name in class_names]
box = ax.boxplot(english_by_class, tick_labels=class_names, patch_artist=True,
                 medianprops={"color": "black"})   # 中央値の線を黒に（箱の色と重ならないよう）
for patch, name in zip(box["boxes"], class_names):
    patch.set_facecolor(class_colors[name])
ax.set_title("英語の点数")
ax.set_xlabel("クラス")
ax.set_ylabel("点")

# 右上：ヒストグラム
ax = axes[0, 1]
for name in class_names:
    ax.hist(scores[scores["クラス"] == name]["数学"], bins=10, range=(0, 100),
            alpha=0.5, color=class_colors[name], label=f"クラス {name}")
ax.set_title("数学の点数の分布")
ax.set_xlabel("点")
ax.set_ylabel("人数")
ax.legend()

# 左下：散布図と注釈
ax = axes[1, 0]
for name in class_names:
    one_class = scores[scores["クラス"] == name]
    ax.scatter(one_class["勉強時間"], one_class["数学"], s=15,
               color=class_colors[name], label=f"クラス {name}")
best = scores.loc[scores["数学"].idxmax()]
ax.annotate(f"最高点 {best['数学']:.0f} 点",
            xy=(best["勉強時間"], best["数学"]),
            xytext=(best["勉強時間"] - 14, best["数学"] - 14),
            arrowprops={"arrowstyle": "->"})
ax.set_title("勉強時間と数学")
ax.set_xlabel("勉強時間（時間）")
ax.set_ylabel("数学")
ax.legend(loc="lower right")

# 右下：平均と標準偏差の誤差バー
ax = axes[1, 1]
for shift, subject, color in [(-0.08, "数学", "black"), (0.08, "英語", "gray")]:
    stats = scores.groupby("クラス")[subject].agg(["mean", "std"])
    positions = np.arange(len(class_names)) + shift
    ax.errorbar(positions, stats["mean"], yerr=stats["std"], fmt="o", capsize=5,
                color=color, label=subject)
ax.set_xticks(np.arange(len(class_names)), labels=class_names)
ax.set_title("平均点（線は ± 標準偏差）")
ax.set_xlabel("クラス")
ax.set_ylabel("点")
ax.set_ylim(0, 100)
ax.legend()

fig.savefig("dashboard.png", dpi=120, bbox_inches="tight")
plt.show()
```

```python
print(os.path.exists("dashboard.png"), os.path.getsize("dashboard.png") > 0)
```

`dashboard.png` が、できました。2 行目の `{name: tab10(i) for i, name in enumerate(class_names)}` は、リスト内包表記の辞書版で、`{"A": 1 番目の色, "B": 2 番目の色, "C": 3 番目の色}` という辞書を作ります（`enumerate` は、第1部 第7回「繰り返し」）。箱ひげ図の `patch_artist=True` は箱を色で塗れるようにする指定で、`box["boxes"]` の箱を 1 つずつ塗っています。`axes[0, 0]` のように、2 次元の番号で、各グラフの場所を指定し、変数 `ax` に入れ直して、それぞれ描いています（描き終わるたびに `ax` を入れ直すと、「どのグラフに描いているか」を、1 つの変数で追えます）。`suptitle` は、図全体の題です。クラスごとの色を、`class_colors` の辞書にまとめたので、右下を除く 3 枚で、同じクラスが同じ色になります。右下は、色で教科を分けるグラフなので、クラスの色と取り違えないよう、黒と灰色にしています。**同じものを、同じ色で表す**のは、複数のグラフを 1 枚にまとめるときの、大事な決まりです。

グラフから分かるのは、このデータでは、数学の平均点はクラス B がやや高いものの、3 クラスの違いは小さく、誤差バーの長さ（クラス内の散らばり）のほうが、クラス間の差よりずっと大きい、ということです。

## 例題

### 問1

次のコードは、数学の点数のヒストグラムを、クラス A とクラス B で並べます。`bins` を `20` に変え、2 枚の縦軸（`sharey`）をそろえない設定にして、実行してください。

```python
fig, axes = plt.subplots(1, 2, figsize=(8, 3), sharey=True, layout="constrained")

for ax, name in zip(axes, ["A", "B"]):
    ax.hist(scores[scores["クラス"] == name]["数学"], bins=10)
    ax.set_title(f"クラス {name}")

plt.show()
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「matplotlib の plt.subplots の sharey は、何をする指定ですか。True と False で、グラフの縦軸の見え方はどう変わりますか。答えのコードは書かないでください。」

### 問2

英語の点数（横軸）と数学の点数（縦軸）の散布図を、`fig, ax = plt.subplots()` の形で描いてください。点の色は「勉強時間」で表し（`cmap="viridis"`）、カラーバーを付け、ラベルを「勉強時間（時間）」にしてください。題と軸のラベルも付けてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「matplotlib の散布図で、点の色を別の列の値で決めて、カラーバーを付けるには、何を使えばよいですか。fig.colorbar に何を渡すのかも教えてください。答えのコードは書かないでください。」

### 問3

1 行 2 列の図を作り、左にクラスごとの数学の箱ひげ図、右にクラスごとの数学の平均を誤差バー（標準偏差）で描いてください。両方で、縦軸の範囲をそろえて（`sharey=True`）ください。そして、図を `quiz_math.png` という名前で、`dpi=100`、`bbox_inches="tight"` で保存し、`os.path.exists` で、ファイルができたことを確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「matplotlib で、箱ひげ図と誤差バーを、1 つの図の左右に並べて、縦軸をそろえて、PNG に保存する手順を、ヒントだけ教えてください。答えのコードは書かないでください。」

## この回のポイント

- グラフが複数あるときは、`fig, ax = plt.subplots(…)` で軸を変数に持ち、`ax.` の命令で描く。`sharex` や `sharey` で目盛りをそろえ、`layout="constrained"` で間隔を整える
- 分布は `hist`（`bins`、`density`）・`boxplot`・`violinplot`、ばらつきは `errorbar`、桁が違うデータは `set_yscale("log")`、色や大きさで量を表すときはカラーバーを付ける。色は、カテゴリには `tab10`、量の大小には `viridis`
- 保存は `fig.savefig("名前.png", dpi=…, bbox_inches="tight")`。pandas の `.plot(ax=ax)` や seaborn も、軸を渡して、同じ図の中に描ける

## 解答

### 問1の解答

```python
fig, axes = plt.subplots(1, 2, figsize=(8, 3), sharey=False, layout="constrained")

for ax, name in zip(axes, ["A", "B"]):
    ax.hist(scores[scores["クラス"] == name]["数学"], bins=20)
    ax.set_title(f"クラス {name}")

plt.show()
```

`bins` を 20 にすると、区間が細かくなり、ぎざぎざした形になります。`sharey=False` にすると、2 枚の縦軸の目盛りが、別々に決まります。

### 問2の解答

```python
fig, ax = plt.subplots(figsize=(6, 4.5), layout="constrained")

points = ax.scatter(scores["英語"], scores["数学"], c=scores["勉強時間"], cmap="viridis", s=20)
fig.colorbar(points, ax=ax, label="勉強時間（時間）")

ax.set_title("英語と数学（色：勉強時間）")
ax.set_xlabel("英語")
ax.set_ylabel("数学")
plt.show()
```

`ax.scatter` の返り値を変数（`points`）に取っておき、`fig.colorbar` に渡します。点は、ゆるやかな右上がりに並び、色の明るい（勉強時間の長い）点が、右上に多くなります。

### 問3の解答

```python
math_by_class = [scores[scores["クラス"] == name]["数学"] for name in class_names]
math_stats = scores.groupby("クラス")["数学"].agg(["mean", "std"])

fig, (left, right) = plt.subplots(1, 2, figsize=(8, 3.5), sharey=True, layout="constrained")

left.boxplot(math_by_class, tick_labels=class_names)
left.set_title("箱ひげ図")
left.set_ylabel("数学")

right.errorbar(math_stats.index, math_stats["mean"], yerr=math_stats["std"], fmt="o", capsize=6)
right.set_title("平均（線は ± 標準偏差）")

fig.savefig("quiz_math.png", dpi=100, bbox_inches="tight")
plt.show()

print(os.path.exists("quiz_math.png"))
```

`savefig` を `plt.show()` の前に書くのが、第1部 第12回「グラフ」からの決まりです。`sharey=True` なので、左右の縦軸の範囲が、そろっています。`True` と出れば、保存できています。

次の回：第13回「伝わるグラフ、だますグラフ」
