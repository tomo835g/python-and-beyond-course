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

# 教材2「Python の使い道」第6回　絵とアニメーション

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/2_uses/06_drawing_animation.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- matplotlib で、円・四角・多角形を座標で指定して描き、繰り返しで並べて模様や絵を作れる
- `cos` と `sin` で、円・渦巻き・バラの花びら・リサジュー図形などの曲線を描ける。色を名前・RGB・カラーマップで指定できる
- 「位置と向き」だけで進みながら線を引く「亀の絵」を自分で作り、`FuncAnimation` で動く絵（跳ね返るボールや時計）を作れる

## 先に済ませておく回

- 教材2 第1回「この教材での AI の使い方」
- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」

## この回で作るもの

コンピューターに、絵を描かせます。絵といっても、写真ではなく、**座標と数式で作る絵**です。「ここに半径 1 の円」「次は少し大きく」と、繰り返しで指示すると、手で描くより正確な模様が一瞬でできます。最後は、その絵を動かします。次の順に進みます。

1. 図形（円・四角・多角形）を、座標で指定して描く
2. 繰り返しで描く：同心円、花、星空
3. 数式で曲線を描く：円、渦巻き、バラ、リサジュー図形
4. 色の指定のしかた
5. 亀の絵：「進む」と「向きを変える」だけで描く
6. 絵を動かす：アニメーション、跳ね返るボール
7. 実例：動く時計

絵は、教材1 第1部 第12回「グラフ」で使った matplotlib で描きます。グラフを描く道具で、図形も描けます。乱数を使う絵は、種を固定して、毎回同じ絵が出るようにします。

## 準備

必要なものを読み込みます。

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.patches import Circle, Rectangle, Polygon, Ellipse
from matplotlib.animation import FuncAnimation
from IPython.display import HTML
```

`matplotlib.patches` は、図形の部品が入っている場所です。`from A import B` は、`A` の中から `B` だけを取り出して、そのまま `B` という名前で使えるようにする書き方です（教材1 第1部 第9回「ライブラリを使う」の `import` の仲間です）。`FuncAnimation` と `HTML` は、あとのアニメーションで使います。

この回の絵は日本語の文字を使わないので、教材1 第1部 第12回「グラフ」のような日本語表示の準備は要りません。

## 図形を座標で描く

まず、方眼のある画面（軸）に、円と四角を描きます。

```python
fig, ax = plt.subplots(figsize=(4, 4))   # 図（fig）と、絵を描く枠（ax）を作る
ax.set_xlim(0, 10)                       # 横は 0 から 10
ax.set_ylim(0, 10)                       # 縦は 0 から 10
ax.set_aspect("equal")                   # 縦と横の目盛りの長さをそろえる
ax.grid(True)                            # 座標が見えるように方眼を出す

ax.add_patch(Circle((3, 7), 2, color="tomato"))             # 中心 (3, 7)、半径 2
ax.add_patch(Rectangle((5, 1), 4, 3, color="skyblue"))      # 左下 (5, 1)、横 4、縦 3
plt.show()
```

`fig, ax = plt.subplots()` は、教材1 第1部 第12回「グラフ」で出てきた、図と枠を作る書き方です。

- `Circle((x, y), 半径)`：中心の座標 `(x, y)` と半径で、円を作る
- `Rectangle((x, y), 横, 縦)`：**左下**の角の座標と、横と縦の長さで、長方形を作る
- `ax.add_patch(図形)`：作った図形を、枠に貼り付ける

座標は、`(x, y)` の 2 つの数で、`x` は右へ、`y` は上へ行くほど大きくなります。算数のグラフと同じです（絵を描くソフトでは、上が 0 で下へ増えるものもあるので、注意してください）。`Circle(...)` のように、図形を作る呼び出しは関数に似ています。ここでは「図形を作る道具」と思ってください（教材1 第1部 第12回「グラフ」の `plt.plot` のように、使い方を覚えれば足ります）。

`ax.set_aspect("equal")` を書かないと、枠の形に合わせて円がつぶれて楕円になります。絵のときは、いつも書きます。

多角形は、頂点の座標のリストで作ります。三角形なら 3 点です。

```python
fig, ax = plt.subplots(figsize=(4, 4))
ax.set_xlim(0, 10)
ax.set_ylim(0, 10)
ax.set_aspect("equal")
ax.grid(True)

# 家の絵：四角い壁と、三角の屋根
ax.add_patch(Rectangle((2, 1), 6, 4, color="wheat"))
ax.add_patch(Polygon([(1.5, 5), (8.5, 5), (5, 8.5)], color="firebrick"))   # 3 つの頂点
plt.show()
```

`Polygon([(x1, y1), (x2, y2), …])` は、点を順に結んで閉じた図形を作ります（教材1 第1部 第4回「リストとタプル」のタプルのリストです）。

### 絵を描く枠を作る関数

毎回同じ 5 行を書くのは面倒なので、**関数**にします（教材1 第1部 第8回「関数」）。座標の目盛りと枠の線は、絵のときは邪魔なので、`axis("off")` で消します。

```python
def new_canvas(xmin=-5, xmax=5, ymin=-5, ymax=5, size=4):
    # 絵を描く枠を作って、図と枠を返す
    width = size
    height = size * (ymax - ymin) / (xmax - xmin)
    fig, ax = plt.subplots(figsize=(width, height))
    ax.set_xlim(xmin, xmax)
    ax.set_ylim(ymin, ymax)
    ax.set_aspect("equal")
    ax.axis("off")                  # 目盛りと枠の線を消す
    return fig, ax

fig, ax = new_canvas(0, 10, 0, 10)
ax.add_patch(Circle((5, 5), 4, color="gold"))        # 顔
ax.add_patch(Circle((3.5, 6), 0.6, color="black"))   # 左目
ax.add_patch(Circle((6.5, 6), 0.6, color="black"))   # 右目
ax.add_patch(Ellipse((5, 3.2), 3, 1.2, color="firebrick"))   # 口
plt.show()
```

`new_canvas(xmin, xmax, ymin, ymax)` に、横と縦の範囲を渡すと、絵を描く準備ができた枠が返ってきます。引数を省略すると、`-5` から `5` の正方形の枠です。この回では、ずっとこの関数を使います。

### やってみよう

目の位置、顔の大きさ、色（`"gold"` を `"lightgreen"` など）を変えてみましょう。さらに、`new_canvas` の中の `ax.axis("off")` の行の先頭に `#` を付けて（コメントにして）動かし直すと、目盛りが出て、座標が分かりやすくなります。確かめたら、`#` を消して戻しておきましょう。

## 繰り返しで描く

繰り返し（教材1 第1部 第7回「繰り返し」）を使うと、同じ形を、少しずつ変えながら並べられます。

### 同心円

同じ中心で、半径が違う円を重ねたものが**同心円**です。**大きい円から先に**描くと、小さい円が上に重なります。

```python
fig, ax = new_canvas(-5, 5, -5, 5)
for i in range(5):
    radius = 5 - i                      # 5, 4, 3, 2, 1 と小さくする
    if i % 2 == 0:
        color = "navy"
    else:
        color = "white"
    ax.add_patch(Circle((0, 0), radius, color=color))
plt.show()
```

`i % 2` は、`i` を 2 で割った余りです（教材1 第1部 第3回「変数と型」で習った、割り算の余りの `%` です）。0 と 1 が交互に出るので、濃い色と白が交互になり、的（まと）のような絵になります。

### 花：回した楕円を重ねる

花びらは、細長い楕円を、**角度を変えながら**重ねると作れます。`Ellipse((x, y), 横幅, 縦幅, angle=角度)` で楕円を作り、`angle` は**度**で、反時計回りに回します。中心から外へ向かって細長い楕円を置き、角度を 45 度ずつ変えて 8 枚並べます。

```python
fig, ax = new_canvas(-5, 5, -5, 5)
petals = 8
for i in range(petals):
    angle = 360 * i / petals                       # 0, 45, 90, ... 度
    rad = np.radians(angle)                         # 度を、cos と sin 用の単位に直す（あとで説明）
    center = (1.8 * np.cos(rad), 1.8 * np.sin(rad))   # 花びらの中心を、中心から 1.8 離れた所に置く
    ax.add_patch(Ellipse(center, 3.6, 1.6, angle=angle, color="hotpink", alpha=0.5))
ax.add_patch(Circle((0, 0), 0.7, color="gold"))      # 花の中心
plt.show()
```

`alpha=0.5` は、半分透けさせる指定です（`0` で完全に透明、`1` で透けない）。重なった所が濃くなって、花らしく見えます。`np.radians`、`np.cos`、`np.sin` は、次の節で説明します。今は「花びらの中心を、角度の向きに 1.8 だけ離れた所へ置いている」と読んでください。

### やってみよう

`petals = 8` を `5` や `12` に変えてみましょう。`alpha` や `color` を変えるのも楽しいです。

### 星空：乱数で点を散らす

乱数で点を散らすと、星空になります。種を固定して、毎回同じ星空が出るようにします（`np.random.default_rng(0)` は、教材1 第1部 第10回「NumPy」で使った、固定できる乱数の道具です）。

```python
rng = np.random.default_rng(0)
count = 120
star_x = rng.uniform(0, 10, count)         # 0 から 10 までの乱数を 120 個
star_y = rng.uniform(0, 10, count)
star_size = rng.uniform(2, 40, count)      # 星の大きさもばらばらにする

fig, ax = new_canvas(0, 10, 0, 10)
ax.add_patch(Rectangle((0, 0), 10, 10, color="midnightblue"))     # 夜空の背景
ax.scatter(star_x, star_y, s=star_size, color="white", zorder=2)   # 星
ax.add_patch(Circle((8, 8), 0.9, color="lightyellow", zorder=3))   # 月
plt.show()
```

`rng.uniform(0, 10, 120)` は、0 以上 10 未満の小数の乱数を 120 個作ります。`ax.scatter` は、教材1 第1部 第12回「グラフ」の散布図（`plt.scatter`）を、枠 `ax` に描く書き方です。`s=` は点の大きさです。`zorder` は**重ねる順番**で、大きい数ほど手前に描かれます。背景の四角（何も指定しないと 1）より手前に星（2）と月（3）を置くために付けました。

### やってみよう

`default_rng(0)` を `default_rng(5)` に変えて、星空がどう変わるかを見ましょう。`count` を増やすと、天の川のようになります。

## 数式で曲線を描く

ここからは、図形のパーツでなく、**点の並びを数で作って、線で結ぶ**描き方です。教材1 第1部 第12回「グラフ」で、`np.sin` を描いたのと同じ方法です。

### cos と sin は、円を回るときの横と縦

`cos`（コサイン）と `sin`（サイン）は、難しい数式に見えますが、絵のうえでは、こういうことです。

> 半径 1 の円の上を、右端の点から出発して、反時計回りに進みます。**角度 `t`** だけ進んだ位置の、**横の位置が `cos(t)`、縦の位置が `sin(t)`** です

角度は、度（360 で 1 周）の代わりに、**ラジアン**を使います。**1 周が `2π`**（約 6.28）です。半周が `π`、4 分の 1 周が `π/2` です。度からラジアンへは `np.radians(度)` で直せます（花の絵で使いました）。

```python
for degree in [0, 90, 180, 270, 360]:
    t = np.radians(degree)
    print(degree, "度  横 cos =", round(np.cos(t), 2) + 0.0, " 縦 sin =", round(np.sin(t), 2) + 0.0)
```

`round(…, 2)` で小数第 2 位までに丸めています。計算機の中では、ちょうど 0 になるはずの値が、ごく小さな数（`0.00000000000000006` くらい）になることがあり、丸めると `-0.0` と出ることがあります。`+ 0.0` は、それを `0.0` と表示させるための小技なので、気にしなくて構いません。

0 度（右端）では横が `1`、縦が `0`。90 度（真上）では横が `0`、縦が `1`。180 度（左端）は横が `-1`。270 度（真下）は縦が `-1`。360 度で、出発点に戻ります。

ですから、`t` を 0 から `2π` まで細かく動かして、`(cos(t), sin(t))` を結べば、円になります。

```python
t = np.linspace(0, 2 * np.pi, 200)       # 0 から 2π までを 200 個に分ける
x = np.cos(t)
y = np.sin(t)

fig, ax = new_canvas(-1.5, 1.5, -1.5, 1.5)
ax.plot(x, y, color="steelblue")
plt.show()
```

`np.linspace` は、教材1 第1部 第10回「NumPy」で見た、等間隔に並べる関数です。`np.cos(t)` は、配列 `t` の全部の要素に、まとめて `cos` をかけます（教材1 第1部 第10回「NumPy」の、配列まるごとの計算です）。

### 渦巻き：半径をだんだん大きくする

円の半径を、`t` と一緒に大きくすると、渦巻きになります。`x = 半径 × cos(t)`、`y = 半径 × sin(t)` です。

```python
t = np.linspace(0, 6 * np.pi, 500)       # 3 周ぶん
radius = 0.1 * t                           # 角度が進むほど、半径が大きくなる
x = radius * np.cos(t)
y = radius * np.sin(t)

fig, ax = new_canvas(-2.2, 2.2, -2.2, 2.2)
ax.plot(x, y, color="darkgreen")
plt.show()
```

### バラの曲線

半径のほうを、`cos` で**伸び縮み**させると、花びらの形になります。`半径 = cos(k × t)` とし、`k` を変えると花びらの数が変わります（`k` が奇数なら `k` 枚、偶数なら `2k` 枚）。

```python
fig, axes = plt.subplots(1, 4, figsize=(12, 3))
t = np.linspace(0, 2 * np.pi, 600)
for ax, k in zip(axes, [2, 3, 4, 5]):
    radius = np.cos(k * t)
    ax.plot(radius * np.cos(t), radius * np.sin(t), color="crimson")
    ax.set_aspect("equal")
    ax.axis("off")
    ax.set_title("k = " + str(k))
plt.show()
```

`zip(axes, [2, 3, 4, 5])` は、教材1 第1部 第7回「繰り返し」で習った、2 つの並びを**組にして、同時に 1 つずつ**取り出す書き方です。ここでは、4 つの枠と、4 つの `k` を、順に組にしています。教材1 第1部 第12回「グラフ」の `plt.subplots(1, 3)` と同じように、枠を並べて、それぞれに描いています。

### リサジュー図形

`x` と `y` を、別々の速さで揺らすと、リサジュー図形になります。`x = sin(a × t)`、`y = sin(b × t)` で、`a` と `b` の組み合わせで、形が変わります。オシロスコープという測定器の画面に出る形です。

```python
fig, axes = plt.subplots(1, 4, figsize=(12, 3))
t = np.linspace(0, 2 * np.pi, 800)
for ax, (a, b) in zip(axes, [(1, 2), (3, 2), (3, 4), (5, 4)]):
    ax.plot(np.sin(a * t), np.sin(b * t), color="purple")
    ax.set_aspect("equal")
    ax.axis("off")
    ax.set_title("a=" + str(a) + ", b=" + str(b))
plt.show()
```

`for ax, (a, b) in zip(...)` は、リストの中のタプル `(a, b)` を、`a` と `b` に分けて受け取る書き方です（教材1 第1部 第4回「リストとタプル」のタプルです）。

### やってみよう

バラの `k` を `[6, 7, 8, 9]` に、リサジュー図形の `(a, b)` を `(2, 3)`、`(4, 5)`、`(7, 6)` などに変えて、どんな形になるか見てみましょう。

## 色の指定のしかた

ここまで `color="tomato"` のように、色を**名前**で書いてきました。色の指定には、いくつか方法があります。

```python
fig, ax = new_canvas(0, 8, 0, 2, size=8)
ax.add_patch(Rectangle((0, 0), 2, 2, color="tomato"))               # 名前
ax.add_patch(Rectangle((2, 0), 2, 2, color=(0.2, 0.6, 0.9)))        # RGB（赤・緑・青の割合、0 から 1）
ax.add_patch(Rectangle((4, 0), 2, 2, color="#2ca02c"))              # 16 進数のコード
ax.add_patch(Rectangle((6, 0), 2, 2, color=(1.0, 0.8, 0.0, 0.4)))   # RGB に透明度（alpha）を足した 4 つ組
plt.show()
```

- **名前**：`"red"`、`"skyblue"`、`"gold"` など。matplotlib が覚えている色の名前を使う。`"tab:blue"` のような名前もある
- **RGB の 3 つ組**：`(赤, 緑, 青)` の強さを、それぞれ 0 から 1 で書く。`(1, 0, 0)` は赤、`(1, 1, 1)` は白、`(0, 0, 0)` は黒、`(1, 1, 0)` は黄色（赤と緑を混ぜる）。タプルで書く（教材1 第1部 第4回「リストとタプル」）
- **16 進数のコード**：`"#2ca02c"` のように、`#` に続けて、赤・緑・青を 2 桁ずつ書く。Web の色指定と同じ書き方で、色を選ぶソフトからコピーして使える
- **4 つ組**：RGB の後ろに、透明度を足す

ほかのソフトや Web では、RGB を **0 から 255** の整数で書くことが多いです（`(51, 153, 230)` など）。matplotlib の 3 つ組は 0 から 1 なので、255 で割って `(51 / 255, 153 / 255, 230 / 255)` のように直して使います。`(51, 153, 230)` をそのまま渡すと、エラーになります。

### カラーマップ：数から色を作る

数を渡すと、色を返してくれる仕組みが**カラーマップ**です。0 から 1 までの数を、決まった色の並びに対応させます。

```python
cmap = plt.get_cmap("viridis")      # viridis（ビリディス）という名前のカラーマップを取り出す
print(np.round(cmap(0.0), 2))       # 一番小さいときの色（見やすいように小数第 2 位まで）
print(np.round(cmap(0.5), 2))       # 真ん中の色
print(np.round(cmap(1.0), 2))       # 一番大きいときの色
```

`cmap(数)` は、`(赤, 緑, 青, 透明度)` の 4 つ組を返します。そのまま `color=` に渡せます。繰り返しの中で、`i / (全体の数 - 1)` を渡すと、虹のように色が少しずつ変わります。

```python
fig, ax = new_canvas(-5, 5, -5, 5)
count = 20
for i in range(count):
    radius = 5 - 5 * i / count                   # 5 から 0 に近づく
    ax.add_patch(Circle((0, 0), radius, color=cmap(i / (count - 1))))
plt.show()
```

ほかの名前も試せます。`"plasma"`、`"magma"`、`"hsv"`（色合いが 1 周して虹色になる）、`"coolwarm"`（青から赤）などです。名前の一覧は、`plt.colormaps()` で出せます（数が多いので、`print` で出すと長くなります）。

### やってみよう

`cmap = plt.get_cmap("viridis")` を `"hsv"` や `"plasma"` に変えて、そのセルと、同心円を描くセルを、順にもう一度動かしてみましょう。

## 亀の絵：進む、向きを変える

プログラミングの入門で昔から使われるのが、**亀（タートル）の絵**です。画面の上に亀（ペン）がいて、「前へ 3 進め」「左へ 90 度向きを変えろ」と**命令を出すと、通った跡に線が引かれる**、という考え方です。これを自分で作ってみます。

Python には標準の `turtle` という部品がありますが、Colab では使えません。`turtle` は、自分の PC の画面に新しい窓を開いて（Tk という仕組みを使います）、その中に描きます。Colab のコードは、遠くにあるコンピューターの上で動いていて、窓を出す先の画面が無いためです（自分の PC の Python なら動きます）。Colab 用に亀を再現したライブラリ（ColabTurtle など）もありますが、環境によって動かないことがあるので、この教材では頼りません。**必要なのは、位置と向きだけ**なので、自分で作れます。

- **位置** `(x, y)` と、**向き**（角度）を覚えておく
- 「進む」：向きの方向へ長さ `length` だけ動く。動いた先までの線を引く
- 「向きを変える」：角度を足す

向きを `angle` 度とすると、向きの方向へ長さ `length` 進んだとき、横に `length × cos(angle)`、縦に `length × sin(angle)` 動きます。円を回る話と同じです。

```python
def new_pen(x=0, y=0, angle=90):
    # ペンの状態（位置と向き）を、辞書にして返す。angle=90 は真上向き
    return {"x": x, "y": y, "angle": angle}

def forward(pen, ax, length, color="black"):
    # 向きの方向に length だけ進んで、線を引く
    rad = np.radians(pen["angle"])
    new_x = pen["x"] + length * np.cos(rad)
    new_y = pen["y"] + length * np.sin(rad)
    ax.plot([pen["x"], new_x], [pen["y"], new_y], color=color)
    pen["x"] = new_x                    # ペンの位置を、進んだ先に更新する
    pen["y"] = new_y

def turn(pen, degrees):
    # 左（反時計回り）に degrees 度、向きを変える
    pen["angle"] = pen["angle"] + degrees
```

ペンの状態を**辞書**に入れた（教材1 第1部 第5回「辞書と集合」）のは、関数の中で `pen["x"] = …` と書き換えると、**呼び出した側の辞書も書き換わる**からです。そのため、`forward` を呼ぶたびに、ペンの位置が進んでいきます。

### 正方形

「4 回、5 進んで、90 度向きを変える」と、正方形になります。

```python
fig, ax = new_canvas(-1, 6, -1, 6)
pen = new_pen(0, 0, 0)                  # 原点から、右向きに出発
for i in range(4):
    forward(pen, ax, 5)
    turn(pen, 90)
plt.show()
```

### 星

星は、**144 度**ずつ向きを変えると、5 回で出発点に戻って閉じます（5 回で 720 度、つまり向きが 2 周ぶん回るので、ひと筆書きの星になります）。

```python
fig, ax = new_canvas(-1, 6, -1, 6)
pen = new_pen(0.2, 1.5, 0)
for i in range(5):
    forward(pen, ax, 5, color="goldenrod")
    turn(pen, 144)
plt.show()
```

### 渦巻き

進む長さを少しずつ長くしながら、少しずつ向きを変えると、渦巻きになります。

```python
fig, ax = new_canvas(-8, 8, -8, 8)
pen = new_pen(0, 0, 90)
for i in range(80):
    forward(pen, ax, 0.1 + 0.03 * i, color="teal")    # 少しずつ長くする
    turn(pen, 20)
plt.show()
```

### やってみよう

星の `144` を `72` に変えると、五角形になります（進む長さの `5` も `2.5` に縮めます。`5` のままだと、枠からはみ出して切れます）。次に、進む長さを `5` に戻して、`144` を `150` や `160` に、回数を `5` から `12` や `18` に変えてみましょう。渦巻きの `20` を `90`（四角い渦巻き）や `121` に変えると、全く違う模様になります。

### 発展：木を描く（読みたい人向け）

関数が**自分自身を呼ぶ**（再帰）と、枝分かれする木が描けます（再帰は、教材2 第5回「文章を自動で作る（マルコフ連鎖）」でも出てきました）。「幹を引く → 左へ曲がって、同じ木を小さく描く → 右へ曲がって、小さい木を描く → 元の位置へ戻る」です。難しければ、動かして眺めるだけで構いません。

```python
def tree(pen, ax, length, depth):
    if depth == 0:                       # 深さ 0 なら、何も描かずに終わる
        return
    forward(pen, ax, length, color="saddlebrown")
    turn(pen, 25)                        # 左の枝
    tree(pen, ax, length * 0.7, depth - 1)
    turn(pen, -50)                       # 右の枝
    tree(pen, ax, length * 0.7, depth - 1)
    turn(pen, 25)                        # 向きを元に戻す
    forward(pen, ax, -length, color="saddlebrown")   # 幹の根元まで戻る（負の長さは後ろへ進む）

fig, ax = new_canvas(-4, 4, -0.5, 7.5, size=4)
pen = new_pen(0, 0, 90)
tree(pen, ax, 2, 7)
plt.show()
```

`depth` が 1 つ減るたびに、枝が 2 本に分かれるので、最後は 2 の 6 乗＝64 本の先端ができます。

## 絵を動かす：アニメーション

アニメーションは、**少しずつ違う絵を、パラパラ漫画のように次々に見せる**ものです。matplotlib では、`FuncAnimation` を使います。

- **1 コマ（フレーム）を作る関数** `update(frame)` を自分で書く。`frame` は、0, 1, 2, … と増えていく、コマの番号
- `FuncAnimation(fig, update, frames=コマ数, interval=間隔)` で、コマを作って並べる。`interval` は、次のコマまでの時間（ミリ秒、1000 で 1 秒）

まず、円が横へ動くだけの、一番小さい例です。

```python
fig, ax = new_canvas(0, 10, 0, 4, size=5)
ball = Circle((0.5, 2), 0.5, color="tomato")
ax.add_patch(ball)

def update(frame):
    ball.center = (0.5 + frame * 0.15, 2)     # コマごとに、中心の x を 0.15 ずつ右へずらす

anim = FuncAnimation(fig, update, frames=60, interval=50)
plt.close(fig)                                # 動かない 1 枚目の絵が、重ねて表示されないようにする
HTML(anim.to_jshtml())
```

`anim.to_jshtml()` は、アニメーションを、ブラウザで動く再生ボタン付きの部品（HTML）にします。`HTML(...)` で包んで、セルの最後に置くと、Colab の画面に、動画のように再生する部品が出ます。画面の下の再生ボタン（見た目は変わることがあります）を押すと動きます。

- `plt.close(fig)` を書かないと、セルを実行したときに、アニメーションの前に、**動かない 1 枚目の絵**が余計に出ます
- コマ数 `frames=60` は、このくらいに**少なめ**にします。コマ数を増やすと、それだけ画像が増えて、ノートブックが重くなります
- `ball.center = (…)` のように、**図形の持ち物（ここでは中心）を書き換える**と、絵が動きます。毎回、新しい図形を作り直すより軽いです

### GIF ファイルとして保存する

アニメーションを、ほかの人に見せたり、スライドに貼ったりしたいときは、**GIF**（ジフ、パラパラ漫画の画像形式）のファイルにします。`anim.save("名前.gif", writer="pillow")` です。`pillow`（ピロー）は、画像を扱うライブラリで、Colab には入っています（自分の PC では `pip install pillow` が要ることがあります）。ファイルが重くならないように、図を小さくして、コマ数を減らします。

```python
import os

fig, ax = new_canvas(0, 10, 0, 4, size=3)
ball = Circle((0.5, 2), 0.5, color="tomato")
ax.add_patch(ball)

def update(frame):
    ball.center = (0.5 + frame * 0.3, 2)

small_anim = FuncAnimation(fig, update, frames=30, interval=50)
small_anim.save("small_ball.gif", writer="pillow", fps=20, dpi=50)   # fps は、1 秒あたりのコマ数
plt.close(fig)

print("ファイルができた：", os.path.exists("small_ball.gif"))
print("0 バイトより大きい：", os.path.getsize("small_ball.gif") > 0)
```

`os.path.exists("名前")` は、そのファイルがあるかを `True` か `False` で返します。`os.path.getsize("名前")` は、ファイルの大きさ（バイト）です。Colab では、画面の左のフォルダのアイコン（見た目は変わることがあります）から、`small_ball.gif` を見つけて、ダウンロードできます。ノートブックの中で見るには、次のようにします。

```python
from IPython.display import Image
Image(filename="small_ball.gif")
```

### 跳ね返るボール

次は、**物理の計算**を入れて、ボールを跳ね返らせます。ボールの動きは、次の 4 つの数で決まります。

- 位置 `(x, y)`：ボールの今いる場所
- 速度 `(vx, vy)`：1 秒あたりに動く量。`vx` は横、`vy` は縦

1 コマ（短い時間 `dt` 秒）ごとに、次のように更新します。

1. 重力で、下向きの速度が増える：`vy = vy + gravity * dt`（`gravity` は負の数）
2. 位置が、速度のぶんだけ動く：`x = x + vx * dt`、`y = y + vy * dt`
3. 壁や床にぶつかったら、ボールを壁や床の位置に戻して、速度の向きを逆にする：`vx = -vx`、`vy = -vy`

床では、跳ね返るたびに少し弱くなる（`vy = -vy * 0.9`）ほうが、本物らしくなります。まず、**全コマの位置を、先に計算して、リストに入れて**おきます。

```python
def simulate(steps, dt=0.08):
    # ボールの位置を、steps コマぶん計算して、(x, y) のリストで返す
    x, y = 1.0, 8.0          # 最初の位置
    vx, vy = 3.0, 0.0        # 最初の速度（右へ動き出す）
    gravity = -9.8           # 重力（下向き）
    radius = 0.5
    size = 10                # 箱の大きさ（0 から 10）
    path = []
    for i in range(steps):
        vy = vy + gravity * dt
        x = x + vx * dt
        y = y + vy * dt
        if x < radius:                 # 左の壁
            x = radius
            vx = -vx
        if x > size - radius:          # 右の壁
            x = size - radius
            vx = -vx
        if y < radius:                 # 床
            y = radius
            vy = -vy * 0.9             # 向きを逆にして、少し弱める
        path.append((x, y))
    return path

path = simulate(60)
print("最初の 3 コマ：", [(round(px, 2), round(py, 2)) for px, py in path[:3]])
```

`[(…) for px, py in path[:3]]` は、結果を見やすく丸めるためだけの書き方（リスト内包表記。教材1 第1部 第7回「繰り返し」で習った書き方）です。読み飛ばして構いません。

次に、この位置を、コマごとに取り出して、ボールを動かします。通った跡の線（軌跡）も引きます。

```python
fig, ax = new_canvas(0, 10, 0, 10, size=4)
ax.add_patch(Rectangle((0, 0), 10, 10, fill=False, edgecolor="gray"))     # 箱の枠
ball = Circle(path[0], 0.5, color="tomato")
ax.add_patch(ball)
trail, = ax.plot([], [], color="lightgray", zorder=0)      # 軌跡の線（最初は空）

def update(frame):
    ball.center = path[frame]                                  # このコマの位置へ
    xs = [p[0] for p in path[:frame + 1]]                      # ここまでの x と y を取り出して
    ys = [p[1] for p in path[:frame + 1]]
    trail.set_data(xs, ys)                                     # 軌跡を伸ばす

anim = FuncAnimation(fig, update, frames=len(path), interval=50)
plt.close(fig)
HTML(anim.to_jshtml())
```

`trail, = ax.plot(...)` の `trail,` のカンマは、`ax.plot` が返す「線のリスト」から、**最初の 1 本だけを取り出す**ための書き方です（`ax.plot` は、いつもリストを返します）。軌跡の取り出しも、リスト内包表記で書きました。読み飛ばして、**「ボールを `path` の位置に動かしている」** ところだけ読み取れれば十分です。

動かして、床で 2 回跳ねて、右の壁で折り返す様子を見てください。跳ね返るたびに、高さが低くなっていきます。

### やってみよう

`simulate` の `vx, vy = 3.0, 0.0` を `vx, vy = 5.0, 6.0`（斜め上に投げる）に、`0.9` を `0.6`（弾みにくい）や `1.0`（跳ね返りで弱めない）に変えてみましょう。`1.0` でも、跳ねる高さは少しずつ低くなります。これは物理の間違いではなく、0.08 秒ごとの粗い計算で、床にめり込んだボールを床の上に戻すときに、少しずつずれが出るためです（`dt` を小さくすると、ずれは小さくなります）。変えたら、`path = simulate(60)` と、動かすセルを、もう一度実行します。

## 実例：動く時計

最後に、これまでの道具を総動員して、**動く時計**を作ります。時計の針の先の位置は、「円を回る」話そのものです。

ただし、時計は**上（12 時）から時計回り**に進みます。数学の角度は**右から反時計回り**でした。そのため、今回は `cos` と `sin` の役割が入れ替わります。12 時から時計回りに `t` だけ進んだ位置は、**横が `sin(t)`、縦が `cos(t)`** です（12 時では `t = 0` で、横が 0、縦が 1 で、真上です）。

針の角度は、次のように決まります。

- 秒針：60 秒で 1 周なので、1 秒で 6 度
- 分針：60 分で 1 周なので、1 分で 6 度（秒のぶんも少し進む）
- 時針：12 時間で 1 周なので、1 時間で 30 度（分と秒のぶんも少し進む）

```python
def hand_end(degrees, length):
    # 12 時から時計回りに degrees 度のところにある、針の先の座標を返す
    t = np.radians(degrees)
    return (length * np.sin(t), length * np.cos(t))

def hand_angles(hour, minute, second):
    # 時・分・秒から、時針、分針、秒針の角度（度）を返す
    second_angle = 6 * second
    minute_angle = 6 * (minute + second / 60)
    hour_angle = 30 * ((hour % 12) + minute / 60 + second / 3600)
    return hour_angle, minute_angle, second_angle

print(hand_angles(3, 0, 0))     # 3 時ちょうど：時針は 90 度（真横）、分針と秒針は 0 度（真上）
print(hand_angles(10, 8, 30))
```

3 時ちょうどでは、時針が右向き（90 度）、分針と秒針が真上（0 度）になります。

時計の文字盤を作って、針を動かします。針は、先に空の線を作っておいて、`update` で位置を変えます。時刻は、本物の時計から読み取らず、**10 時 8 分 0 秒から 60 秒ぶん**を、1 コマ 1 秒で動かします（毎回同じ結果になります）。

```python
fig, ax = new_canvas(-1.2, 1.2, -1.2, 1.2, size=4)
ax.add_patch(Circle((0, 0), 1.0, facecolor="ivory", edgecolor="black", linewidth=3))

for hour_mark in range(12):                  # 12 個の目盛り
    inner = hand_end(hour_mark * 30, 0.88)
    outer = hand_end(hour_mark * 30, 0.97)
    ax.plot([inner[0], outer[0]], [inner[1], outer[1]], color="black", linewidth=2)

hour_hand, = ax.plot([0, 0], [0, 0], color="black", linewidth=5, solid_capstyle="round")
minute_hand, = ax.plot([0, 0], [0, 0], color="black", linewidth=3, solid_capstyle="round")
second_hand, = ax.plot([0, 0], [0, 0], color="crimson", linewidth=1.5)
ax.add_patch(Circle((0, 0), 0.04, color="black", zorder=5))     # 針の中心の丸

def update(frame):
    h_angle, m_angle, s_angle = hand_angles(10, 8, frame)       # 10 時 8 分 frame 秒
    for hand, angle, length in [(hour_hand, h_angle, 0.5), (minute_hand, m_angle, 0.75), (second_hand, s_angle, 0.85)]:
        end = hand_end(angle, length)
        hand.set_data([0, end[0]], [0, end[1]])                 # 中心から針の先まで

anim = FuncAnimation(fig, update, frames=60, interval=100)
plt.close(fig)
HTML(anim.to_jshtml())
```

秒針が 1 周する間に、分針が少しだけ進むのを確かめてください（分針が 8 分から 9 分に向かって 6 度動きます。時針は 0.5 度しか動かないので、目ではほとんど分かりません）。`interval=100` で、1 秒を 0.1 秒に縮めて、早送りで動かしています。本物の速さにするなら `interval=1000` です。

### やってみよう

`hand_angles(10, 8, frame)` を `hand_angles(11, 59, 30 + frame)` に変えると、11 時 59 分 30 秒から動き出して、12 時を回る瞬間が見られます（秒が 60 を超えても、角度の計算はそのまま続くので、針は正しく進みます）。`frames=60` を `30` にしたり、秒針の色を変えたりもしてみましょう。

## 例題

### 問1（コードを少し変える）

「色の指定のしかた」の同心円（カラーマップで 20 枚の円を重ねた絵）を、**カラーマップ `"plasma"`、円の数 30** に変えてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。matplotlib で、同心円を 20 個、カラーマップで色を変えながら描いています。答えは言わずに、円の数とカラーマップの名前を変えるときに、どこを書き換えればよいか、ヒントを 1 つだけください。」

### 問2（コードを少し変える）

バラの曲線で、`k` を `[5, 6, 7, 8]` にして、4 つ並べてください。さらに、`k = 5` と `k = 6` で、花びらの数がどうなるか、数えて、コメントに書きましょう。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。バラの曲線（半径 = cos(k × t)）を、k を変えて 4 つ並べて描いています。答えは言わずに、k のリストを変えるときのヒントを 1 つだけください。花びらの数の数え方も、答えは言わずにヒントだけお願いします。」

### 問3（自分で書く）

円が、**半径 3 の円周を、1 周する**アニメーションを作ってください。小さな円（半径 0.4）が、中心 `(0, 0)` を中心にして、反時計回りに回ります。コマ数は 60 で、60 コマで 1 周します（最後のコマは出発点の 1 つ手前で、くり返し再生すると、なめらかにつながります）。`frame` から角度 `t = 2 * np.pi * frame / 60` を作り、`cos` と `sin` で位置を決めます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。matplotlib の FuncAnimation で、小さな円が、原点を中心にした半径 3 の円周を 1 周するアニメーションを作りたいです。答えは言わずに、update 関数の中で何を計算して、円の何を書き換えるのか、ヒントを 1 つだけください。」

### 問4（自分で書く）

亀の絵の道具（`new_pen`、`forward`、`turn`）を使って、「`sides` 角形を描く関数 `polygon(pen, ax, sides, length)`」を作り、**六角形を、30 度ずつ向きを変えながら 12 個重ねた**花のような模様を描いてください。1 つの六角形は、`sides = 6`、`length = 2` で、1 回の向きの変え方は `360 / sides` 度です。1 つ描き終えたら、`turn(pen, 30)` を呼んで向きを変え、次の六角形を描きます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。位置と向きを持つペンを、forward と turn という関数で動かして、図形を描いています。答えは言わずに、n 角形を描く関数の中の繰り返しで、何を何回やればよいか、ヒントを 1 つだけください。」

## この回のポイント

- 図形は、`Circle`、`Rectangle`、`Polygon` を `ax.add_patch` で貼る。絵では `set_aspect("equal")` と `axis("off")` を付けた枠を使い、同じ形を並べるときは繰り返しを使う
- `cos` は円を回るときの横、`sin` は縦。`(cos t, sin t)` で円、半径を変えれば渦巻きやバラになる。位置と向きだけ覚えて「進む」「向きを変える」をつくれば、亀の絵ができる。色は、名前・RGB・カラーマップで指定する
- アニメーションは、1 コマを作る関数 `update(frame)` を `FuncAnimation` に渡し、`HTML(anim.to_jshtml())` で表示する。コマ数は少なめにして、`plt.close(fig)` を忘れない。ボールのような動きは、位置と速度を少しずつ更新して作る

## 解答

### 問1の解答

```python
cmap = plt.get_cmap("plasma")
fig, ax = new_canvas(-5, 5, -5, 5)
count = 30
for i in range(count):
    radius = 5 - 5 * i / count
    ax.add_patch(Circle((0, 0), radius, color=cmap(i / (count - 1))))
plt.show()
```

変えるのは、`get_cmap` の名前と、`count` の 1 か所だけです。`i / (count - 1)` は、0 から 1 までを `count` 個に分ける割り算なので、円の数が変わっても、色は端から端まで使われます。

### 問2の解答

```python
fig, axes = plt.subplots(1, 4, figsize=(12, 3))
t = np.linspace(0, 2 * np.pi, 600)
for ax, k in zip(axes, [5, 6, 7, 8]):
    radius = np.cos(k * t)
    ax.plot(radius * np.cos(t), radius * np.sin(t), color="crimson")
    ax.set_aspect("equal")
    ax.axis("off")
    ax.set_title("k = " + str(k))
plt.show()

# k = 5 は花びらが 5 枚、k = 6 は 12 枚（偶数は 2k 枚）
```

`k` が奇数のときは `k` 枚、偶数のときは `2k` 枚です。図の中の花びらを、実際に数えて確かめてください。

### 問3の解答

```python
fig, ax = new_canvas(-4, 4, -4, 4, size=4)
orbit = Circle((0, 0), 3, fill=False, edgecolor="lightgray")      # 通り道の円
ax.add_patch(orbit)
planet = Circle((3, 0), 0.4, color="tomato")
ax.add_patch(planet)

def update(frame):
    t = 2 * np.pi * frame / 60                       # 60 コマで 1 周（2π）
    planet.center = (3 * np.cos(t), 3 * np.sin(t))   # 半径 3 の円周の上

anim = FuncAnimation(fig, update, frames=60, interval=50)
plt.close(fig)
HTML(anim.to_jshtml())
```

円周の上の位置は、「半径 × `(cos t, sin t)`」です。`frame` が 0 から 59 まで増えるので、`t` は 0 から `2π` の手前まで増え、次に最初に戻ると、ちょうどつながって見えます。

### 問4の解答

```python
def polygon(pen, ax, sides, length, color="black"):
    # sides 角形を描いて、もとの向きに戻る
    for i in range(sides):
        forward(pen, ax, length, color=color)
        turn(pen, 360 / sides)

fig, ax = new_canvas(-5, 5, -5, 5)
pen = new_pen(0, 0, 0)
cmap = plt.get_cmap("hsv")
for i in range(12):
    polygon(pen, ax, 6, 2, color=cmap(i / 12))
    turn(pen, 30)
plt.show()
```

1 つの `n` 角形は、「進んで、`360 / n` 度曲がる」を `n` 回繰り返すと、元の位置と向きに戻ります。そのため、六角形を描くたびに `turn(pen, 30)` で向きだけを変えると、出発点（原点。六角形の 1 つの頂点）を軸にして、少しずつ回した六角形が重なります。色を `cmap(i / 12)` で変えると、虹色になります。

次の回：第7回「音を作る」
