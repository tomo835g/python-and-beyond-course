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

# 教材2「Python の使い道」第8回　画像で遊ぶ

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/2_uses/08_images.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 画像が「色の数の格子（配列）」だと分かり、NumPy で、グラデーション・市松模様・国旗のような図・円を作って、`plt.imshow` で表示できる。配列の形 `(高さ, 横, 3)` と、数の範囲（0〜255 と 0〜1）、座標の向き（左上が原点、下向きが `y`）を説明できる
- Pillow で、画像の拡大縮小・回転・切り抜き・保存ができ、PNG と JPEG のファイルの大きさを比べられる
- 白黒化・ネガ・明るさ・セピア・しきい値・ぼかし・輪郭・モザイクを、数の計算で作れる。ASCII アート、グリッチ、ポスター風の加工も作れる

## 先に済ませておく回

- 教材2 第1回「この教材での AI の使い方」
- 教材2 第6回「絵とアニメーション」（色を RGB の 0〜1 で指定する方法と、`sin` を使います）
- 教材2 第7回「音を作る」（音が「数の並び」だったのと同じ見方をします）
- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」

## この回で作るもの

コンピューターの中の画像は、**数の並び**です。教材2 第7回「音を作る」では、音が 1 本の数の並び（1 次元の配列）でした。画像は、それを縦と横に広げた、**数の格子**（2 次元、色を入れると 3 次元の配列）です。つまり、NumPy の計算で、画像を作ったり、加工したりできます。この回では、次の順に進みます。

1. 画像とは何か：画素（ピクセル）と配列の形
2. 数の範囲と、座標の向き
3. 数から画像を作る：グラデーション、市松模様、国旗、円
4. 練習用の風景を作る
5. Pillow：拡大縮小、回転、切り抜き、保存
6. 1 画素ずつの加工：白黒、ネガ、明るさ、しきい値、色の入れ替え、セピア
7. 明るさのヒストグラム
8. まわりの画素を使う加工：ぼかし、輪郭、モザイク
9. 遊び：ASCII アートとグリッチ
10. 実例：写真をポスター風にする

### 画像を使うときの注意

ネットで見つかる画像や写真の多くには、**著作権**があります。人の顔が写っている写真には、**肖像権**（勝手に撮られたり公開されたりしない権利）もあります。ネットで見つけた画像や他人の写真を、権利を持つ人や写っている人の許可なく公開しないでください。この回では、画像を**その場で数から作る**ので、この問題は起きません。

## 準備

必要なものを読み込みます。

```python
import os
import numpy as np
import matplotlib.pyplot as plt
from PIL import Image
```

`PIL` の `Image` は、**Pillow**（ピロー）という、画像を扱うライブラリです。Colab には入っています（自分のパソコンでは `pip install pillow` が要ることがあります）。名前は Pillow ですが、読み込むときは `PIL` と書きます。

この回のグラフの文字は英語にします。日本語を出したいときは、教材1 第1部 第12回「グラフ」の日本語表示の準備が必要です。

## 画像とは何か

画像は、小さな色の点（**画素**、ピクセル）を、縦横に並べたものです。1 つの画素の色は、赤・緑・青（**RGB**）の 3 つの数で決まります。教材2 第6回「絵とアニメーション」では、`(1.0, 0.5, 0.0)` のように、0〜1 で色を指定しました。同じものです。

まず、横 3 画素、縦 2 画素の、小さな画像を、手で作ります。

```python
tiny = np.array([
    [[1.0, 0.0, 0.0], [0.0, 1.0, 0.0], [0.0, 0.0, 1.0]],     # 上の行：赤、緑、青
    [[1.0, 1.0, 0.0], [1.0, 1.0, 1.0], [0.0, 0.0, 0.0]],     # 下の行：黄、白、黒
])
print(tiny.shape)
```

`shape` は `(2, 3, 3)` です。読み方は、**`(高さ, 横, 3)`** です。高さ 2 行、横 3 列で、各画素に 3 つの数（R, G, B）があります。表示するには、`plt.imshow`（イムショウ、image show）を使います。

```python
plt.figure(figsize=(3, 2))
plt.imshow(tiny, interpolation="nearest")     # nearest：拡大してもぼかさず、四角のまま表示する
plt.show()
```

6 つの四角が出ました。上の行が、赤・緑・青、下の行が、黄・白・黒です。

画素の色は、`tiny[行, 列]` で取り出せます。

```python
print(tiny[0, 0])      # 上の行の、左端の画素
print(tiny[1, 2])      # 下の行の、右端の画素
```

### やってみよう

`tiny[1, 2] = [1.0, 0.0, 1.0]` を実行してから、もう一度 `plt.imshow(tiny, ...)` を実行してください。右下の黒い画素が、紫（赤と青を混ぜた色）に変わります。

## 数の範囲と、座標の向き

### 0〜255 と 0〜1

画像の数の表し方は、2 通りあります。

- **整数の 0〜255**（型は `uint8`、符号なし 8 ビット整数）：写真のファイル（JPEG や PNG）が使う形。0 が真っ暗、255 が最大
- **小数の 0〜1**：計算に使いやすい形。0 が真っ暗、1 が最大。教材2 第6回「絵とアニメーション」の色の指定と同じ

`plt.imshow` は、どちらも受け取れます。ただし、**混ぜてはいけません**。

```python
as_float = tiny                                   # 0〜1 の小数
as_uint8 = (tiny * 255).astype(np.uint8)          # 0〜255 の整数
print(as_float.dtype, as_float.max())
print(as_uint8.dtype, as_uint8.max())
```

`dtype`（データタイプ）は、配列の数の型です。`astype(np.uint8)` で、型を変えられます。

では、同じ絵を 2 つの形で表示します。

```python
fig, axes = plt.subplots(1, 2, figsize=(6, 2))
axes[0].imshow(as_float, interpolation="nearest")
axes[0].set_title("float 0-1")
axes[1].imshow(as_uint8, interpolation="nearest")
axes[1].set_title("uint8 0-255")
plt.show()
```

同じに見えます。もし、**小数なのに、0〜255 の数**を渡すと、1 より大きい数はすべて「最大」とみなされて、画像が真っ白に近くなります。逆に、**整数なのに 0〜1 の数**（0 と 1 だけ）を渡すと、ほとんど真っ黒になります。画像が変な色や真っ黒・真っ白になったら、まず `dtype` と最大値を確かめてください。

この回では、計算するときは **0〜1 の小数**、Pillow で保存するときは `uint8` に直す、という使い分けにします。

### 座標は、左上が原点で、下向きが y

画像の座標は、数学のグラフとは違います。

- 原点（`[0, 0]`）は、**左上**
- 行の番号（`y`）は、**下に向かって増える**
- 列の番号（`x`）は、右に向かって増える

そして、配列は `[y, x]` の順（`[行, 列]`）に書きます。確かめてみましょう。上から下に、黒から白になる縦のグラデーションを作ります。

```python
H, W = 60, 100                                       # 高さと横
y_down = np.linspace(0, 1, H).reshape(H, 1)         # 0〜1 を H 個。縦に並べた形（H 行 1 列）
gray_v = np.repeat(y_down, W, axis=1)                # 横に W 回コピーして、H × W にする
print(gray_v.shape)
print(gray_v[0, 0], gray_v[-1, 0])                   # 上の端と、下の端

plt.figure(figsize=(4, 2.4))
plt.imshow(gray_v, cmap="gray", vmin=0, vmax=1)
plt.plot(10, 5, "ro")                                # 点を打つ：x=10, y=5
plt.show()
```

上が黒、下が白です。赤い点は、`x=10, y=5` で、**左上の近く**に出ます。`plt.plot` の座標は `(x, y)`、配列は `[y, x]` と、順番が逆になる点にも注意してください。

白黒の画像は、`(H, W)` の 2 次元で、色の軸がありません。そのときは、`cmap="gray"`（カラーマップ、数を色に変える対応表）を付けます。`vmin=0, vmax=1` は、「0 を黒、1 を白にする」という指定です（付けないと、その画像の最小〜最大が自動で黒〜白になります）。

`np.linspace(0, 1, H)` は、0 から 1 までを `H` 個に等分した数の並びです。`reshape(H, 1)` は、形を変える関数です（教材1 第1部 第10回「NumPy」）。`np.repeat(a, W, axis=1)` は、横方向（`axis=1`）に `W` 回ずつ並べます。

## 数から画像を作る

画像が配列なら、計算で作れます。そのために、**各画素の `x` と `y` の座標を持つ配列**を作ります。

```python
H, W = 120, 160
y, x = np.mgrid[0:H, 0:W]
print(y.shape, x.shape)
print(x[0, :5])
print(y[:5, 0])
```

`np.mgrid[0:H, 0:W]` は、2 つの配列を返します。`y` は「その画素の行番号」、`x` は「その画素の列番号」を入れた、`(H, W)` の配列です。これで、全画素の位置を、配列の計算でまとめて扱えます。

### グラデーション

横の位置 `x` に応じて、色を変えます。

```python
t = x / (W - 1)                      # 0（左端）から 1（右端）
img = np.zeros((H, W, 3))            # 真っ黒な画像を用意する
img[:, :, 0] = t                     # 赤：左から右へ強くなる
img[:, :, 1] = y / (H - 1)           # 緑：上から下へ強くなる
img[:, :, 2] = 0.5                   # 青：一定

plt.figure(figsize=(4, 3))
plt.imshow(img)
plt.show()
```

`img[:, :, 0]` は、すべての行・すべての列の、**0 番目（赤）の数**です。左上は暗い青、右上はピンクに近い赤紫、左下は明るい緑（少し青みがかった緑）、右下は明るい黄色になります。

### 市松模様

`x` と `y` を、マスの大きさで割って整数にし、足して 2 で割った余りを見ます。偶数と奇数が、交互に並びます。

```python
size = 20                                       # 1 マスの大きさ（画素）
cell = (x // size + y // size) % 2              # 0 と 1 が、交互に並ぶ
print(cell[0, 15:25])                           # 一番上の行の、15〜24 列目（マスの境目の前後）

checker = np.zeros((H, W, 3))
checker[cell == 0] = [0.1, 0.1, 0.1]            # 条件に合う画素を、まとめて色で塗る
checker[cell == 1] = [0.9, 0.9, 0.9]

plt.figure(figsize=(4, 3))
plt.imshow(checker)
plt.show()
```

`//` は、割り算の切り捨てです（例：`45 // 20` は `2`）。表示した数は、20 列目で 0 から 1 に変わっています。ここがマスの境目です。`cell == 0` は、真偽の配列で、`checker[cell == 0] = ...` は、「`True` の画素だけ、まとめて塗る」という書き方です（教材1 第1部 第10回「NumPy」の、条件で取り出す書き方と同じです）。

### 国旗のような図

縞の旗は、列の範囲を塗るだけです。フランスの旗のような、縦に 3 色の旗です。

```python
H, W = 120, 180
flag_fr = np.zeros((H, W, 3))
third = W // 3
flag_fr[:, :third] = [0.0, 0.15, 0.6]               # 左の 3 分の 1：青
flag_fr[:, third:2 * third] = [1.0, 1.0, 1.0]       # 真ん中：白
flag_fr[:, 2 * third:] = [0.9, 0.1, 0.15]           # 右：赤
```

次は、日本の旗のような、白地に赤い円です（実際の日の丸は、縦と横が 2 対 3、円の直径が縦の 5 分の 3 です。ここでは、その比に合わせて、横 180・高さ 120・半径は高さの 3 割にしています）。**円は、中心からの距離で決まります**。中心からの距離が、半径より小さい画素を、赤にします。

```python
y, x = np.mgrid[0:H, 0:W]
dist = np.hypot(x - W / 2, y - H / 2)               # 中心からの距離
flag_jp = np.ones((H, W, 3))                        # 真っ白
flag_jp[dist < H * 0.3] = [0.85, 0.0, 0.2]          # 半径 = 高さの 3 割

fig, axes = plt.subplots(1, 2, figsize=(7, 2.5))
axes[0].imshow(flag_fr)
axes[1].imshow(flag_jp)
for ax in axes:
    ax.set_xticks([])                               # 目盛りを消す（白地が背景にとけないよう、枠は残す）
    ax.set_yticks([])
plt.show()
```

`np.hypot(a, b)` は、`sqrt(a**2 + b**2)`、つまり直角三角形の斜めの長さ（ピタゴラスの定理）です。画素の位置と中心との距離になります。「距離が半径より小さい」が円の内側です。

距離を使うと、同心円や、ぼやけた光の玉も作れます。距離に `sin` を使うと、波紋のような模様になります（教材2 第6回「絵とアニメーション」の `sin` です）。

```python
y, x = np.mgrid[0:H, 0:W]
dist = np.hypot(x - W / 2, y - H / 2)
ring = (np.sin(dist / 4) + 1) / 2                   # -1〜1 を、0〜1 に直す
glow = np.clip(1 - dist / 70, 0, 1)                 # 中心が 1、距離 70 で 0 になる

fig, axes = plt.subplots(1, 2, figsize=(7, 2.5))
axes[0].imshow(ring, cmap="gray", vmin=0, vmax=1)
axes[1].imshow(glow, cmap="magma", vmin=0, vmax=1)
for ax in axes:
    ax.axis("off")
plt.show()
```

`np.clip(a, 0, 1)` は、`a` の 0 より小さい数を 0 に、1 より大きい数を 1 に、そろえる関数です。`cmap="magma"` は、数を黒→紫→オレンジ→黄色の色に変える対応表です（カラーマップの 1 つです）。

### やってみよう

市松模様の `size = 20` を `10` や `40` に変えてみましょう。`checker[cell == 0] = [0.1, 0.1, 0.1]` の色を、`[0.0, 0.2, 0.6]` のような色に変えるのも面白いです。国旗の円の半径 `H * 0.3` を変えて、円の大きさが変わることも確かめましょう。

## 練習用の風景を作る

写真を加工して遊びたいところですが、この回では、写真のファイルが無くても、最後まで動くようにします。そこで、**夕方の風景を、計算で作る関数**を用意します。空のグラデーション、太陽、遠い山、近い丘を重ねて、細かい砂のようなノイズ（ざらつき）を足します。中身は分からなくても構いません（読んで、数を変えてみるのも楽しいです）。

```python
def make_scene(h=240, w=320):
    # 夕方の風景を作って、(h, w, 3) の 0〜1 の配列で返す
    rng = np.random.default_rng(0)               # 乱数の種を固定する（毎回同じ絵になる）
    y, x = np.mgrid[0:h, 0:w]
    horizon = int(h * 0.6)                       # 地平線の高さ

    # 空：上は青、地平線に近づくとオレンジ
    t = np.clip(y / horizon, 0, 1)[:, :, np.newaxis]
    top = np.array([0.15, 0.30, 0.70])
    bottom = np.array([1.00, 0.65, 0.35])
    img = top * (1 - t) + bottom * t

    # 太陽
    sun_dist = np.hypot(x - 0.7 * w, y - 0.5 * h)
    img[sun_dist < 0.12 * h] = [1.0, 0.95, 0.7]

    # 遠くの山（青っぽい）と、近くの丘（緑）
    far = horizon - 0.10 * h - 0.06 * h * np.sin(x / 40)
    img[y > far] = [0.25, 0.30, 0.45]
    near = horizon + 0.02 * h + 0.06 * h * np.sin(x / 30 + 2)
    shade = 1 - 0.5 * (y / h)                    # 下ほど少し暗くする
    mask = y > near
    img[mask] = np.array([0.15, 0.45, 0.25]) * shade[mask][:, np.newaxis]

    img = img + rng.normal(0, 0.02, img.shape)   # ざらつきを足す
    return np.clip(img, 0, 1)

scene = make_scene()
print(scene.shape, scene.dtype, scene.min().round(2), scene.max().round(2))

plt.figure(figsize=(5, 3.8))
plt.imshow(scene)
plt.axis("off")
plt.show()
```

`(240, 320, 3)`、つまり高さ 240、横 320 の画像です。この回では、画像を 512 画素以下の小さなものにして、ノートブックを軽くしています。

自分の写真を使うときは、Colab の左のファイルのアイコン（見た目は変わることがあります）から画像をアップロードして、`np.array(Image.open("名前.jpg")) / 255` と書くと、同じ形（`(高さ, 横, 3)`、0〜1）の配列になります（スマホの写真などは、`.convert("RGB")` を付けると、確実に RGB の 3 色になります）。写真は大きいので、先に `Image.open("名前.jpg").resize((320, 240))` で小さくするのがお勧めです（`resize` は、次の節で説明します）。

### 画像を並べて見る道具

この回では、何度も画像を並べて見ます。そのための関数を、先に作っておきます。

```python
def show(images, titles=None, size=3):
    # 画像（配列）のリストを、横に並べて表示する。2 次元の配列は白黒で出す
    n = len(images)
    fig, axes = plt.subplots(1, n, figsize=(size * n, size), squeeze=False)
    for i in range(n):
        ax = axes[0][i]
        if images[i].ndim == 2:
            ax.imshow(images[i], cmap="gray", vmin=0, vmax=1)
        else:
            ax.imshow(images[i])
        ax.axis("off")
        if titles is not None:
            ax.set_title(titles[i])
    plt.show()

show([scene, scene[:, :, 0], scene[:, :, 2]], ["RGB", "red only", "blue only"])
```

`ndim` は、配列の次元の数（2 なら白黒、3 ならカラー）です。右の 2 枚は、赤だけ、青だけの数を、白黒で表示したものです。空の上のほうは青が強いので、青のほうでは白く、赤のほうでは暗く見えます。

## Pillow：拡大縮小・回転・切り抜き・保存

NumPy の配列を、Pillow の画像にするには `Image.fromarray` を使います。Pillow は `uint8`（0〜255）を受け取るので、先に直します。

```python
def to_pil(img):
    # 0〜1 の配列を、Pillow の画像にする
    return Image.fromarray((np.clip(img, 0, 1) * 255).round().astype(np.uint8))

pil = to_pil(scene)
print(pil.size)          # (横, 高さ) の順！
print(pil.mode)          # RGB
pil
```

セルの最後に Pillow の画像だけを書くと、画像がそのまま表示されます。**`pil.size` は `(横, 高さ)`** の順で、配列の `shape` の `(高さ, 横, 3)` と、順番が逆です。まちがえやすいので、気をつけてください。

画像から配列に戻すには、`np.array(pil)` です。

```python
back = np.array(pil) / 255          # 0〜255 を、0〜1 の小数に戻す
print(back.shape, np.abs(back - scene).max().round(4))
```

最大のずれは 0.002 以下です。`uint8` にしたとき、整数に丸めたためです（1 段階は 1/255、つまり約 0.004 で、丸めのずれは、その半分以下です）。

### 拡大縮小・回転・切り抜き

```python
small = pil.resize((80, 60))                                # 新しい大きさ（横, 高さ）
rotated = pil.rotate(20)                                    # 反時計回りに 20 度回す
cropped = pil.crop((160, 40, 300, 160))                     # 切り抜く範囲（左, 上, 右, 下）
flipped = pil.transpose(Image.Transpose.FLIP_LEFT_RIGHT)    # 左右反転

for name, im in [("small", small), ("rotated", rotated), ("cropped", cropped), ("flipped", flipped)]:
    print(name, im.size)
```

`crop` の範囲は、`(左, 上, 右, 下)` の**画素の位置**で、`(横, 縦)` の順の座標です。`rotate` は、回した後、はみ出した部分が切れて、すき間が黒になります。並べて見てみましょう。

```python
show([np.array(im) / 255 for im in [small, rotated, cropped, flipped]],
     ["small 80x60", "rotated 20", "cropped", "flipped"])
```

`[... for im in [...]]` は、リストの画像を順に配列に直して、新しいリストを作る書き方です（この教材では、読み方だけ分かれば十分です。同じことを、`for` 文で `append` しても書けます）。`small` は 80×60 しかないので、同じ大きさの枠に拡大されて、ぼやけて見えます。配列のままでも、`scene[40:160, 160:300]`（行の範囲、列の範囲）で切り抜けます。`crop` との違いは、**配列の切り抜きは `[行, 列]` の順**という点です。

### 保存して、ファイルの大きさを比べる

保存は `save` です。拡張子（`.png` や `.jpg`）で、形式が決まります。

- **PNG**：劣化しない（元の画素を、そのまま保存する）。図や文字、イラスト向き
- **JPEG**：**少し劣化させて**、小さくする。写真向き。`quality`（Pillow では、ふつう 1〜95 で指定し、大きいほど高画質で大きくなる。指定しないと 75）で、画質と大きさを決める

```python
pil.save("scene.png")
for q in [95, 50, 10]:
    pil.save("scene_q" + str(q) + ".jpg", quality=q)

for name in ["scene.png", "scene_q95.jpg", "scene_q50.jpg", "scene_q10.jpg"]:
    print(name, os.path.getsize(name), "バイト")
```

`os.path.getsize(ファイル名)` は、ファイルの大きさ（バイト数）を返します。値は、Pillow などの版で少し違うことがあります。この絵では、**PNG が一番大きく、JPEG は `quality` を下げるほど小さく**なります（写真のような絵では、たいていこうなります。ただし、色の数が少ない図やイラストでは、PNG のほうが小さいこともあります）。この絵は、わざとざらつきを足しているので、PNG は特に大きくなります（細かい点の並びは、PNG の圧縮が苦手です）。見た目を比べましょう。

```python
show([np.array(Image.open(f)) / 255 for f in ["scene.png", "scene_q50.jpg", "scene_q10.jpg"]],
     ["PNG", "JPEG q=50", "JPEG q=10"], size=3.6)
```

`Image.open(ファイル名)` は、画像ファイルを読み込みます。q=10 では、ブロックのような四角いノイズが出ます。保存した画像を `np.array` で読むと、PNG も JPEG も、0〜255 の `uint8`、形は `(高さ, 横, 3)` の配列になります。この節で見た決まりは、ファイルでも同じです。

### やってみよう

`rotate(20)` を `rotate(90)`、`rotate(45, expand=True)` に変えてみましょう（`expand=True` は、はみ出さないように、画像を大きくします）。`resize((80, 60))` を `resize((640, 480))` にして、大きくしたときの様子も見てみましょう。

## 1 画素ずつの加工

ここからは、NumPy の計算で、画像を加工します。**画素ごとに、独立に、同じ計算をする**加工です。計算には、0〜1 の小数の `scene` を使います。

### 白黒（グレースケール）

カラーを白黒にするには、R, G, B を平均すればよさそうですが、人の目は、緑を明るく、青を暗く感じます。そこで、**重みを付けた足し算**を使います。

```python
r, g, b = scene[:, :, 0], scene[:, :, 1], scene[:, :, 2]
gray = 0.299 * r + 0.587 * g + 0.114 * b        # 重み付きの合計：(H, W) の 2 次元になる
print(gray.shape)
show([scene, gray], ["color", "gray"], size=4)
```

`0.299`、`0.587`、`0.114` は、目の感じ方に合わせた、広く使われる重みです（もとはテレビの規格 ITU-R BT.601 の値で、足すと 1 になります。Pillow の `convert("L")` も、この重みで白黒にします）。`r, g, b = ...` は、3 つの値を、まとめて 3 つの変数に入れる書き方です。

### ネガ（色の反転）

明るさを逆にします。0〜1 の画像なら、`1 - img` です。

```python
negative = 1 - scene
```

### 明るさとコントラスト

明るさは、**足し算**です。コントラスト（明暗の差）は、**真ん中（0.5）を軸にして、広げる掛け算**です。0〜1 を出ないように、`np.clip` で切ります。

```python
brighter = np.clip(scene + 0.2, 0, 1)                   # 全体に 0.2 足す：明るくなる
contrast = np.clip((scene - 0.5) * 1.6 + 0.5, 0, 1)     # 0.5 を中心に、1.6 倍に広げる
show([scene, brighter, contrast, negative], ["original", "brighter", "contrast", "negative"], size=2.8)
```

ここで 0〜1 の小数を使っているのには、理由があります。`uint8`（0〜255 の整数）のまま足し算をすると、255 を超えた分が 0 に**回り込んで**しまいます（256 で割った余りになります）。確かめてみましょう。

```python
pixels = np.array([100, 200, 250], dtype=np.uint8)
print(pixels + 10)                                    # 250 + 10 が 260 ではなく 4 になる
print(np.clip(pixels.astype(int) + 10, 0, 255))       # 先に普通の整数にしてから clip すれば安全
```

明るい画素ほど真っ暗に変わってしまう、という困った結果になります。`uint8` の画像を計算するときは、先に `/ 255` で小数にする（この回のやり方）か、`astype(int)` で普通の整数にしてから計算し、`np.clip` で 0〜255 に収めてから、`astype(np.uint8)` で戻します。

### しきい値（白と黒の 2 色にする）

「ある明るさ（**しきい値**）より明るければ白、暗ければ黒」にします。条件の式の結果（`True`/`False`）を、そのまま画像にできます。

```python
bw = (gray > 0.5).astype(float)              # True を 1.0、False を 0.0 にする
bw_low = (gray > 0.3).astype(float)
show([gray, bw, bw_low], ["gray", "threshold 0.5", "threshold 0.3"], size=3.2)
```

しきい値を下げると、白い部分が増えます。

### 色の入れ替え

R, G, B の順番を入れ替えると、不思議な色になります。

```python
swapped = scene[:, :, [2, 1, 0]]             # 青・緑・赤の順に並べ替える（R と B の入れ替え）
```

`[2, 1, 0]` のように、番号のリストで並べ替えて取り出せます。空の上のほうは赤茶色、地平線の近くは青っぽくなります。

### セピア

古い写真のような茶色っぽい色にするには、新しい R, G, B を、元の R, G, B の**重み付きの合計**で作ります。

```python
new_r = 0.393 * r + 0.769 * g + 0.189 * b
new_g = 0.349 * r + 0.686 * g + 0.168 * b
new_b = 0.272 * r + 0.534 * g + 0.131 * b
sepia = np.stack([new_r, new_g, new_b], axis=2)     # 3 枚の 2 次元を、重ねて (H, W, 3) にする
sepia = np.clip(sepia, 0, 1)                        # 1 を超えた分を切る

show([swapped, sepia], ["R and B swapped", "sepia"], size=4)
```

`np.stack([...], axis=2)` は、同じ形の配列を、新しい軸（ここでは 3 番目の軸）に重ねる関数です。白黒と同じ「重み付きの合計」ですが、こちらは、R, G, B のそれぞれに別の重みを使います（重みの数は、セピアの加工でよく使われる値です。決まった規格ではないので、好みで変えて構いません）。

### やってみよう

明るさの `+ 0.2` を `- 0.2`（暗く）にしたり、コントラストの `1.6` を `0.5`（コントラストを下げる）にしたりしてみましょう。しきい値の `0.5` を、いろいろ変えて、一番「それらしい」白黒の絵になる値を探してみましょう。

## 明るさのヒストグラム

**ヒストグラム**は、「どの明るさの画素が、何個あるか」を数えた棒グラフです。画像の明るさの偏りが分かります。2 次元の配列を、1 列に並べ直す `ravel()` を使います。

```python
dark = gray * 0.5                                            # 暗くした画像
stretched = (gray - gray.min()) / (gray.max() - gray.min())  # 最小を 0、最大を 1 に広げる

fig, axes = plt.subplots(1, 3, figsize=(10, 2.6), sharey=True)
for ax, data, name in [(axes[0], gray, "gray"), (axes[1], dark, "dark"), (axes[2], stretched, "stretched")]:
    ax.hist(data.ravel(), bins=32, range=(0, 1))
    ax.set_title(name)
    ax.set_xlabel("brightness")
axes[0].set_ylabel("pixels")
plt.show()
```

横軸が明るさ（0 が黒、1 が白）、縦軸が画素の数です。`dark` は、全体が左（暗いほう）に寄っています。`stretched` は、**最小を 0、最大を 1 に引き伸ばした**もので、明るさの範囲を、いっぱいに使います。実際の画像を見ると、効果が分かります。

```python
show([gray, dark, stretched], ["gray", "dark", "stretched"], size=3.2)
```

暗い写真の見やすさを直すときは、ヒストグラムを見て、明るさの範囲を広げるのが基本です。

## まわりの画素を使う加工

次は、**となりの画素**も使う加工です。となりの画素を使うには、画像を 1 画素ずらした配列を、足したり引いたりします。

### ぼかし：まわりの平均

ぼかしは、**まわりの画素との平均**です。`np.roll(配列, ずらす量, axis=...)` は、配列を、決まった数だけずらします（はみ出した分は、反対側から出てきます）。ずらした画像を全部足して、枚数で割ります。

```python
def box_blur(img, k=1):
    # 上下左右に k 画素までの、(2k+1) × (2k+1) の四角の平均を取る
    total = np.zeros_like(img)
    count = 0
    for dy in range(-k, k + 1):
        for dx in range(-k, k + 1):
            total = total + np.roll(img, (dy, dx), axis=(0, 1))     # 縦に dy、横に dx ずらす
            count = count + 1
    return total / count

blur1 = box_blur(scene, 1)         # 3 × 3 の平均
blur4 = box_blur(scene, 4)         # 9 × 9 の平均
show([scene, blur1, blur4], ["original", "blur k=1", "blur k=4"], size=3.2)
```

`np.zeros_like(img)` は、`img` と同じ形で、中身が 0 の配列を作ります。`k` が大きいほど、広い範囲を平均するので、強くぼけます。注意：`np.roll` は、はみ出した分が反対側から出てくるので、画像の**上下左右の端**では、反対側の端の画素が混ざります。`blur k=4` の上の端に丘の緑が、下の端に空の青が、細い帯として少し出ているのが、それです。本格的な画像処理の道具では、端の画素をくり返して使うなど、別の扱い方をします。

### 輪郭：となりとの差

**輪郭（エッジ）**は、明るさが急に変わる場所です。つまり、「となりの画素との差」が大きい場所です。

```python
def edge_strength(gray):
    # となりの画素との明るさの差（横と縦）を足す
    dx = np.zeros_like(gray)
    dy = np.zeros_like(gray)
    dx[:, :-1] = np.abs(gray[:, 1:] - gray[:, :-1])      # 右のとなりとの差
    dy[:-1, :] = np.abs(gray[1:, :] - gray[:-1, :])      # 下のとなりとの差
    return dx + dy

edge_raw = edge_strength(gray)
edge_blur = edge_strength(box_blur(gray, 2))            # 先にぼかしてから、輪郭を取る
show([gray, np.clip(edge_raw * 3, 0, 1), np.clip(edge_blur * 3, 0, 1)],
     ["gray", "edge", "edge after blur"], size=3.2)
```

`gray[:, 1:] - gray[:, :-1]` は、**1 列ずらした自分自身との引き算**です（`[:, 1:]` は 1 列目から最後まで、`[:, :-1]` は最後の 1 列を除いた全部です）。`* 3` は、薄い線を見やすくするための倍率です。

そのまま取った輪郭（左から 2 つ目）は、ざらつき（ノイズ）の細かい点まで拾ってしまいます。先にぼかす（右）と、ざらつきが消えて、本当の輪郭（空と山、山と丘の境目、太陽の縁）が主に残ります（山と丘の境目は明るさの差が小さいので、薄い線です）。このように、**ぼかしてから輪郭を取る**のは、画像処理でよく使われる順番です。

### モザイク：ブロックごとの平均

モザイクは、画像を四角（ブロック）に区切って、**ブロックの中を、平均の 1 色で塗る**加工です。

```python
def mosaic(img, block=16):
    # block × block の四角ごとに、平均の色で塗る
    out = img.copy()                       # 元を壊さないように、コピーを作る
    h, w = img.shape[0], img.shape[1]
    for y in range(0, h, block):
        for x in range(0, w, block):
            part = img[y:y + block, x:x + block]
            out[y:y + block, x:x + block] = part.mean(axis=(0, 1))     # 四角の中の平均の色
    return out

show([scene, mosaic(scene, 8), mosaic(scene, 24)], ["original", "block 8", "block 24"], size=3.2)
```

`range(0, h, block)` は、`0, block, 2*block, ...` と進む数です。`part.mean(axis=(0, 1))` は、縦と横の方向の平均で、`(3,)`、つまり平均の R, G, B が出ます。それを、四角の中全部に代入しています。

### やってみよう

`box_blur(scene, 4)` の `4` を `10` にすると、どうなるでしょう。`mosaic(scene, 8)` を `mosaic(scene, 40)` にして、何の絵か分かる限界を探しましょう。ぼかしを、`box_blur(box_blur(scene, 1), 1)` のように 2 回かけると、中心に近い画素ほど重く平均する、なめらかなぼかしになります。

## 遊び：ASCII アートとグリッチ

### ASCII アート

画像を、**文字**で表してみます。明るさに応じて、文字を変えます。暗いところには、画数の多い「濃い」文字、明るいところには、`.` や空白を使います。

```python
CHARS = "@%#*+=-:. "           # 左が一番濃い（暗い画素用）、右が一番薄い（明るい画素用）

def to_ascii(gray, cols=64):
    # 白黒の配列を、cols 文字の幅の文字の絵にする
    h, w = gray.shape
    cell_w = w // cols                    # 1 文字が受け持つ幅（画素）
    cell_h = cell_w * 2                   # 文字は縦に細長いので、高さは 2 倍にする
    lines = []
    for y in range(0, h - cell_h + 1, cell_h):
        line = ""
        for x in range(0, w - cell_w + 1, cell_w):
            brightness = gray[y:y + cell_h, x:x + cell_w].mean()      # 四角の平均の明るさ
            index = int(brightness * (len(CHARS) - 1))                # 0 〜 文字数-1 の番号にする
            line = line + CHARS[index]
        lines.append(line)
    return "\n".join(lines)

print(to_ascii(gray))
```

明るさ 0〜1 を、文字の番号 0〜9 にして、`CHARS[番号]` で文字を選んでいます。`"\n".join(lines)` は、文字列のリスト `lines` を、改行（`\n`）でつなげて、1 つの文字列にする書き方です。明るい太陽は `.` や `:` の円として、暗い丘は `%` のような濃い文字で出ます（`int(...)` は切り捨てなので、真っ白に近い画素でないと、一番右の空白にはなりません）。

ノートブックの色の設定（ダークモードなど）によって、明るい・暗いが逆に見えることがあります。そのときは、`CHARS` の文字の並びを逆にします。

### グリッチ

グリッチは、デジタルの映像が、壊れたように乱れる効果です。わざと、**行の帯を横にずらし**、**赤と青の色を左右にずらす**ことで、作れます。

```python
def glitch(img, seed=0):
    rng = np.random.default_rng(seed)
    out = img.copy()
    h = img.shape[0]
    for _ in range(8):                                     # 帯を 8 本ずらす
        y0 = rng.integers(0, h - 20)                       # 帯の始まりの行
        band = rng.integers(5, 20)                         # 帯の太さ
        shift = rng.integers(-30, 30)                      # 横にずらす量
        out[y0:y0 + band] = np.roll(out[y0:y0 + band], shift, axis=1)
    out[:, :, 0] = np.roll(out[:, :, 0], 4, axis=1)        # 赤だけ、右に 4 画素ずらす
    out[:, :, 2] = np.roll(out[:, :, 2], -4, axis=1)       # 青だけ、左に 4 画素ずらす
    return out

show([scene, glitch(scene, 0), glitch(scene, 1)], ["original", "glitch seed 0", "glitch seed 1"], size=3.2)
```

`_` は、「この変数は使わない」という印の変数名です。`seed`（種）を変えると、乱れ方が変わります。

### やってみよう

`to_ascii(gray, 64)` の `64` を `32` や `100` にして、細かさを変えてみましょう（`cols` を大きくすると、`cell_w` が小さくなり、行が長くなります）。`CHARS = "@%#*+=-:. "` を `" .:-=+*#%@"` にひっくり返すと、明暗が反転します。グリッチの `range(8)` を `range(20)` にして、帯の数も変えてみましょう。

## 実例：写真をポスター風にする

ここまでの道具を組み合わせて、**写真をポスターのような絵にする関数**を作ります。ポスター風の絵の特徴は、色の数が少なく（べた塗り）、輪郭が黒い線で縁取られていることです。手順は次の通りです。

1. ぼかして、細かいざらつきを消す（`box_blur`）
2. 色の段階を減らす（各色を `levels` 段階にする）
3. 輪郭（ぼかした白黒から取る）を、黒い線にする

```python
def poster(img, levels=4, blur=2, line=0.06):
    # 画像（0〜1 の配列）を、ポスター風にして返す
    smooth = box_blur(img, blur)                                        # 1. ぼかす
    steps = np.floor(smooth * levels).clip(0, levels - 1)               # 2. 0〜levels-1 の整数にする
    flat = (steps + 0.5) / levels                                       #    各段階の真ん中の値に戻す
    gray_smooth = 0.299 * smooth[:, :, 0] + 0.587 * smooth[:, :, 1] + 0.114 * smooth[:, :, 2]
    edge = edge_strength(gray_smooth)                                   # 3. 輪郭を取る
    flat[edge > line] = [0.05, 0.05, 0.1]                               #    輪郭の画素を、黒っぽく塗る
    return flat

show([scene, poster(scene), poster(scene, levels=3, blur=3, line=0.04)],
     ["original", "poster", "poster (3 levels)"], size=3.4)
```

`np.floor(x)` は、小数点以下の切り捨て、`.clip(0, levels - 1)` は、範囲をそろえます。たとえば `levels=4` なら、0〜1 の数が、0, 1, 2, 3 のどれかになり、`(steps + 0.5) / levels` で、`0.125, 0.375, 0.625, 0.875` の 4 通りになります。各色（R, G, B）で 4 段階なので、輪郭の黒い線を除くと、最大 `4 ** 3 = 64` 色です。

引数 `levels`（色の段階）、`blur`（ぼかしの強さ）、`line`（輪郭の判定のしきい値）を変えて、好みの絵を探してください。保存するのは、`to_pil(...)` で Pillow の画像にして、`save` です。

```python
to_pil(poster(scene)).save("poster.png")
print(os.path.getsize("poster.png"), "バイト")
```

色の数が少なく、べた塗りの部分が多いので、同じ大きさでも、ざらつきのある元の絵より、**PNG のファイルが小さくなります**。

自分の写真でやるときは、`scene` の代わりに、`np.array(Image.open("名前.jpg").convert("RGB").resize((320, 240))) / 255` を渡します。写真に写っている人や、著作権のある画像の扱いには、この回の最初の注意を思い出してください。

### やってみよう

`levels` を 2、6、8 に変えてみましょう。`blur=0` にすると、ざらつきの点が、輪郭として拾われて、画面が点だらけになります。`flat[edge > line] = [...]` の色を、赤など別の色にするのも面白いです。

## 例題

### 問1（コードを少し変える）

「数から画像を作る」の市松模様を、**青（`[0.0, 0.2, 0.6]`）と白**の、**1 マス 30 画素**の模様に変えて、表示してください。大きさは、高さ 120、横 180 にします。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。NumPy で、x と y の座標から市松模様の画像を作るプログラムを書いています。答えは言わずに、マスの大きさと色を変えるとき、どの行を変えればよいか、ヒントを 1 つだけください。」

### 問2（コードを少し変える）

練習用の風景 `scene` の白黒 `gray` を、**3 通りの明るさ**（`gray ** 0.5`、`gray`、`gray ** 2`）で並べて表示し、それぞれのヒストグラムも、3 つ並べて描いてください。`gray ** 0.5` は明るくなり、`gray ** 2` は暗くなります（0〜1 の数は、2 乗すると小さくなり、0.5 乗すると、大きくなります）。ヒストグラムの山が、どちらへ動くかも、コメントに書いてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。0 から 1 の値の白黒画像の配列 gray があり、べき乗で明るさを変え、plt.hist でヒストグラムを描きたいです。答えは言わずに、画像とヒストグラムを 3 つずつ並べるときのヒントを 1 つだけください。」

### 問3（自分で書く）

中心からの距離を使って、**的（まと）**のような絵を作ってください。大きさは高さ・横とも 200 で、**中心から 20 画素ごとに、赤と白が交互に**並ぶ、同心円にします（中心が赤、その外側が白、さらに外が赤…）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。NumPy の mgrid と hypot で、画素ごとに中心からの距離を求めた配列 dist があります。答えは言わずに、距離を 20 ごとに区切って、偶数と奇数で色を分けるためのヒントを 1 つだけください。」

### 問4（自分で書く）

画像を**鉛筆のスケッチ風**にする関数 `sketch(img)` を作ってください。手順は、次の通りです。(1) 白黒にする、(2) ぼかす（`box_blur(gray, 2)`）、(3) `edge_strength` で輪郭を取る、(4) 白い紙に、輪郭が黒い線で出る、つまり「`1 - 輪郭の値 × 8`」にして、`np.clip` で 0〜1 に切る。`scene` に使って、元の絵と並べて表示してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。白黒にして、ぼかして、となりとの差で輪郭を取り、白地に黒い線の絵にしたいです。答えは言わずに、輪郭の値を、白地に黒い線に反転するための考え方を、ヒントとして 1 つだけください。」

## この回のポイント

- 画像は数の格子で、カラーなら形は `(高さ, 横, 3)`。数は、整数の 0〜255（`uint8`、ファイルの形）か、小数の 0〜1（計算の形）で、混ぜない。座標は、左上が原点で、`y` は下向きに増え、配列は `[y, x]` の順。`plt.imshow` で表示し、白黒は `cmap="gray"`。`np.mgrid` と `np.hypot` で、座標と中心からの距離を作ると、模様や円が作れる
- Pillow は `Image.fromarray`（配列から画像）、`resize`、`rotate`、`crop`、`save` で、ファイルにする。`size` は `(横, 高さ)` と、`shape` と逆。PNG は劣化せず、JPEG は少し劣化して小さくなる。画像は、著作権と肖像権に気をつける
- 白黒（`0.299 R + 0.587 G + 0.114 B`）、ネガ（`1 - img`）、明るさ（足し算）、しきい値（比較）などは、画素ごとの計算。ぼかし（まわりの平均）、輪郭（となりとの差）、モザイク（ブロックの平均）は、となりの画素を使う計算。ヒストグラムで明るさの偏りが分かり、これらを組み合わせると、ポスター風などの加工が作れる

## 解答

### 問1の解答

```python
H, W = 120, 180
y, x = np.mgrid[0:H, 0:W]
size = 30
cell = (x // size + y // size) % 2

checker = np.zeros((H, W, 3))
checker[cell == 0] = [0.0, 0.2, 0.6]       # 青
checker[cell == 1] = [1.0, 1.0, 1.0]       # 白

plt.figure(figsize=(4.5, 3))
plt.imshow(checker)
plt.show()
```

`size` を変えて、マスの大きさが変わること、2 つの色を入れ替えると、青と白が逆になることを確かめましょう。

### 問2の解答

```python
variants = [gray ** 0.5, gray, gray ** 2]
names = ["gray ** 0.5 (brighter)", "gray", "gray ** 2 (darker)"]
show(variants, names, size=3.4)

fig, axes = plt.subplots(1, 3, figsize=(10, 2.6), sharey=True)
for i in range(3):
    axes[i].hist(variants[i].ravel(), bins=32, range=(0, 1))
    axes[i].set_title(names[i])
plt.show()
# gray ** 0.5 は、山が右（明るいほう）へ動く
# gray ** 2 は、山が左（暗いほう）へ動く
```

0〜1 の数は、0.5 乗すると大きくなり（`0.25 ** 0.5` は `0.5`）、2 乗すると小さくなります（`0.5 ** 2` は `0.25`）。0 と 1 は、どちらも変わらないので、白と黒の端は動かず、**中間の明るさだけ**が動きます。このような変え方は、**ガンマ補正**と呼ばれます。

### 問3の解答

```python
H, W = 200, 200
y, x = np.mgrid[0:H, 0:W]
dist = np.hypot(x - W / 2, y - H / 2)
ring_no = (dist // 20).astype(int)             # 中心から 20 画素ごとに、0, 1, 2, ... の番号を付ける

target = np.ones((H, W, 3))                    # 全体を白にしておく
target[ring_no % 2 == 0] = [0.85, 0.1, 0.1]    # 番号が偶数のリングを、赤にする

plt.figure(figsize=(3.5, 3.5))
plt.imshow(target)
plt.axis("off")
plt.show()
```

`dist // 20` で、距離を 20 ずつに区切って、番号にしています（0〜19 は 0、20〜39 は 1、…）。その番号が偶数なら赤、奇数なら白（初めに白で塗ってあります）にしています。四隅は、中心からの距離が 140 を超えるので、番号が 7 までのリングが見えます。

### 問4の解答

```python
def sketch(img):
    # 画像を、鉛筆のスケッチ風にする
    g = 0.299 * img[:, :, 0] + 0.587 * img[:, :, 1] + 0.114 * img[:, :, 2]     # (1) 白黒
    g = box_blur(g, 2)                                                       # (2) ぼかす
    edge = edge_strength(g)                                                  # (3) 輪郭
    return np.clip(1 - edge * 8, 0, 1)                                       # (4) 白地に黒い線

show([scene, sketch(scene)], ["original", "sketch"], size=4)
```

輪郭の値は、ほとんどが 0 に近い小さな数なので、`* 8` で強調してから、`1 - ...` で白と黒を反転しています。`8` を大きくすると線が濃くなり、小さくすると薄くなります（`np.clip` で 0〜1 に収めます）。上と下の端に出る薄い横線は、`box_blur` の `np.roll` で、反対側の端の画素が混ざったためです（ぼかしの節の注意）。`box_blur(g, 2)` の `2` を変えて、線の細かさを調整してみましょう。

次の回：第9回「QR コード」
