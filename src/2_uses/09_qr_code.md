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

# 教材2「Python の使い道」第9回　QR コード

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/2_uses/09_qr_code.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- `qrcode` ライブラリで、文字や URL から QR コードを作り、画面に出して、PNG ファイルに保存できる
- QR コードが「黒と白の小さな四角（モジュール）の格子」であることを、配列として取り出して確かめ、3 つの角の目印（位置検出パターン）と、まわりの余白の役目を説明できる
- 誤り訂正のレベル（L・M・Q・H）と、文字数による大きさ（版）の違いを、実験で確かめられる。Wi-Fi の設定のような、決まった書き方の中身も作れる

## 先に済ませておく回

- 教材2 第1回「この教材での AI の使い方」
- 教材2 第8回「画像で遊ぶ」（画像が数の格子であること、`plt.imshow`、Pillow を使います）
- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」

## この回で作るもの

四角い白黒の模様の **QR コード**は、お店の支払い、チケット、Web ページへの案内など、身のまわりでたくさん使われています。あの模様は、実は教材2 第8回「画像で遊ぶ」で見た「数の格子」そのものです。黒か白かの 2 通りだけの、小さな格子です。この回では、次の順に進みます。

1. 準備：ライブラリを入れる
2. 最初の QR コードを作る
3. QR コードを、数の格子として見る
4. 大きさ（版）と、文字数
5. 汚れても読める仕組み：誤り訂正
6. 決まった書き方の中身：Wi-Fi など
7. 色と、読み取れる条件
8. 実例：展示用の QR コードの一覧を作る
9. 安全のために

### QR コードについての注意

QR コードは、**中身が人の目では読めません**。印刷された QR コードを読み取ると、思ってもみない Web ページが開くことがあります（9 の「安全のために」で説明します）。また、この回では、パスワードのような秘密の情報は、**必ずダミー（本物ではない、練習用の値）**を使います。自分の本物のパスワードを、QR コードにして人に見せないでください。

## 準備

`qrcode` は、QR コードを作るライブラリで、Colab には最初から入っていません。次のセルで入れます（数十秒かかることがあります。画面に `Successfully installed ...` と出れば成功です）。自分のパソコンでは、`pip install qrcode` と同じことです。

```python
!pip install qrcode
```

必要なものを読み込みます。

```python
import numpy as np
import matplotlib.pyplot as plt
import qrcode
from PIL import Image
```

名前は `qrcode` です。`import qrcode` と書くと、QR コードを作る道具が使えます。

また、この回の後半で、作った QR コードを**読み取る**実験をします。読み取りには、画像を扱うライブラリ **OpenCV**（オープンシーヴィー、`cv2`）を使います。Colab には最初から入っています（自分のパソコンでは `pip install opencv-python` が要ることがあります）。

```python
import cv2
```

この回のグラフの文字は英語にします。日本語を出したいときは、教材1 第1部 第12回「グラフ」の日本語表示の準備が必要です。

## 最初の QR コードを作る

`qrcode.make("文字")` で、QR コードの画像ができます。中身は、好きな文字です。ここでは、Web ページの住所（URL）の形の文字を入れます。`example.com` は、説明や練習の例に使うために決められた名前で、だれかのお店や会社のページにはつながりません（開くと、`Example Domain` と書かれた短い説明のページが出るだけです）。

```python
img = qrcode.make("https://example.com/hello")
print(type(img))
print(img.size)
```

`img` は、Pillow の画像のような道具です（`size` は `(横, 高さ)` の画素数です）。画面に出すには、`plt.imshow` に渡します。そのとき、配列に直します。

```python
pic = np.array(img.convert("L"))      # "L"：白黒の画像にして、配列にする
print(pic.shape, pic.dtype, pic.min(), pic.max())

plt.figure(figsize=(3, 3))
plt.imshow(pic, cmap="gray", interpolation="nearest")
plt.axis("off")
plt.show()
```

`pic` は、`uint8` の 0〜255 の配列です（教材2 第8回「画像で遊ぶ」の「数の範囲」と同じです）。黒が 0、白が 255 です。1 枚の QR コードは、この 2 つの数だけでできています。

PNG ファイルにして保存するには、`save` を使います。

```python
img.save("hello_qr.png")

back = Image.open("hello_qr.png")
print(back.size)
```

Colab では、画面の左のフォルダのマークを開くと、`hello_qr.png` が見えます（見た目は変わることがあります）。ダウンロードして、スマートフォンのカメラで読み取ってみましょう。`https://example.com/hello` という URL が画面に出れば成功です（開くと、`Example Domain` の短いページが出ます）。

### やってみよう

`"https://example.com/hello"` を、自分の好きな文字に変えて、もう一度 QR コードを作って表示してください。日本語（「こんにちは」など）でも作れます。スマートフォンで読み取れるか、試してみましょう。

## QR コードを、数の格子として見る

`qrcode.make` は手軽ですが、中身の格子を調べるには、`QRCode` という道具を、自分で組み立てます。次の関数は、文字を渡すと、**黒を `True`、白を `False` にした格子**（配列）を返します。

```python
def make_matrix(text, level=qrcode.constants.ERROR_CORRECT_M, border=4, version=None):
    # 文字から、QR コードの格子（True が黒）を作る
    qr = qrcode.QRCode(
        version=version,            # 版（大きさ）。None なら、文字が入る最小のものを自動で選ぶ
        error_correction=level,     # 誤り訂正のレベル（あとで説明する）
        border=border,              # まわりの余白（モジュール何個分か）
        box_size=1,                 # 1 モジュールを何画素で描くか（格子だけ欲しいので 1）
    )
    qr.add_data(text)
    qr.make(fit=True)
    return np.array(qr.get_matrix()), qr.version

m, version = make_matrix("https://example.com/hello")
print(m.shape, m.dtype, "版:", version)
```

`m.shape` は、`(33, 33)` のような、正方形の形です。QR コードを作る黒か白の小さな四角を、**モジュール**と呼びます。`m` は、モジュールが縦横に並んだ表です。

ここで、`m` は True と False の配列なので、そのままでは `imshow` で、True が明るい色（白）になります。QR コードは、True を黒にしたいので、白と黒を反転して表示します。

```python
def show_matrix(m, title="", size=3):
    plt.figure(figsize=(size, size))
    plt.imshow(~m, cmap="gray", interpolation="nearest")     # ~m は、True と False を入れ替える
    plt.title(title)
    plt.axis("off")
    plt.show()

show_matrix(m, "33 x 33 modules")
```

`~m` は、NumPy の配列の True と False を入れ替える書き方です。

### 3 つの角の目印と、余白

表示した QR コードをよく見てください。

- **位置検出パターン**：左上・右上・左下の 3 つの角にある、入れ子の四角（回の字）。読み取る機械は、これを探して、QR コードの位置・向き・大きさを知ります。**右下には無い**ので、これで上下左右が決まります
- **余白（クワイエットゾーン）**：まわりの白い枠。機械が QR コードの端を見つけるために必要で、モジュール 4 個分が標準です（`border=4`）
- そのほかの模様：中身の文字を表す部分と、誤り訂正のための部分

位置検出パターンは、7 × 7 のモジュールでできています。左上の 7 × 7（余白の内側）だけを取り出して、数で見てみましょう。

```python
border = 4
corner = m[border:border + 7, border:border + 7]
for row in corner:
    print("".join("#" if v else "." for v in row))
```

`#` が黒、`.` が白です。回の字の形が出ます。1 行ずつ、`"#"` か `"."` を並べて、文字にしています。`"#" if v else "."` は、`v` が True なら `"#"`、そうでなければ `"."` になる、1 行で書く条件式です（教材1 第1部 第6回「条件分岐」）。`"".join(...)` は、並べた文字を、間に何も挟まずにつなげる道具です（教材2 第5回「文章を自動で作る（マルコフ連鎖）」でも使いました）。

### やってみよう

`border=4` を、`make_matrix("https://example.com/hello", border=0)` のように `0` にして、余白を無くしてから `show_matrix` で表示してください。形は `(25, 25)` になります（33 から、左右 4 つずつの 8 が減ります）。ただし、余白が無いと、機械は QR コードの端を見つけにくくなります。

## 大きさ（版）と、文字数

QR コードの大きさは、**版**（バージョン）で決まります。版 1 は 21 × 21 モジュールで、版が 1 つ上がるごとに、縦横が 4 モジュールずつ増えます。いちばん大きい版 40 は、177 × 177 です。入れる文字が長いほど、大きな版が必要になります。

文字数を変えて、版と大きさを確かめてみましょう。`make_matrix` は、文字が入る最小の版を、自動で選びます。`border=0` で、余白を除いた大きさを見ます。

```python
for n in [5, 20, 50, 100, 200, 400]:
    text = "a" * n                      # "a" を n 個つなげた文字
    mm, v = make_matrix(text, border=0)
    print("文字数", n, " 版", v, " 大きさ", mm.shape)
```

文字数が増えると、版が上がり、格子が細かくなります。細かい格子は、小さく印刷すると、1 つのモジュールが小さくなって、読み取りにくくなります。**QR コードに入れる文字は、短いほうが読み取りやすい**ので、長い URL は、短くしてから使うことがよくあります。

2 つ並べて、見た目の違いを確かめましょう。

```python
short_m, short_v = make_matrix("hi")
long_m, long_v = make_matrix("The quick brown fox jumps over the lazy dog. " * 3)

fig, axes = plt.subplots(1, 2, figsize=(6, 3))
for ax, mm, v in zip(axes, [short_m, long_m], [short_v, long_v]):
    ax.imshow(~mm, cmap="gray", interpolation="nearest")
    ax.set_title("version " + str(v))
    ax.axis("off")
plt.show()
```

`zip` は、複数のリストから、1 つずつ順に取り出して、組にして繰り返す道具です（教材1 第1部 第7回「繰り返し」）。

### やってみよう

`"hi"` を、自分の名前や、少し長い文に変えて、版がどう変わるか見てください。

## 汚れても読める仕組み：誤り訂正

QR コードは、少し汚れたり、破れたり、ロゴが重なったりしても、読み取れることがあります。その理由は、**誤り訂正**という仕組みです。中身の文字に加えて、**元に戻すための追加の情報**を、一緒に入れておきます。そのため、一部が読めなくても、残りと追加の情報から、元の文字を計算で復元できます。

誤り訂正には、4 つのレベルがあります。

| レベル | 名前 | どれくらい壊れても直せるか（目安） |
|---|---|---|
| L | Low | 約 7% |
| M | Medium | 約 15% |
| Q | Quartile | 約 25% |
| H | High | 約 30% |

レベルが高いほど、強いですが、追加の情報が増えるので、同じ文字でも、大きな版が必要になります。同じ文字で、4 つのレベルを作って、大きさを比べます。

```python
levels = {
    "L": qrcode.constants.ERROR_CORRECT_L,
    "M": qrcode.constants.ERROR_CORRECT_M,
    "Q": qrcode.constants.ERROR_CORRECT_Q,
    "H": qrcode.constants.ERROR_CORRECT_H,
}
text = "https://example.com/this/is/a/slightly/longer/address"

fig, axes = plt.subplots(1, 4, figsize=(10, 2.8))
for ax, name in zip(axes, levels):
    mm, v = make_matrix(text, level=levels[name])
    ax.imshow(~mm, cmap="gray", interpolation="nearest")
    ax.set_title("level " + name + " (v" + str(v) + ")")
    ax.axis("off")
plt.show()
```

`levels` は、**辞書**（名前と値の組み合わせ、教材1 第1部 第5回「辞書と集合」）です。`for name in levels` で、`"L"`、`"M"`、… の名前を順に取り出せます。レベルが高いほど、細かい（版が大きい）模様になっているはずです（同じ版に収まる場合もあります）。

### わざと壊して、読み取ってみる

本当に壊れても読めるか、実験します。まず、格子から画像を作って、OpenCV で読み取る関数を作ります。

```python
def read_qr(m, scale=10):
    # 格子（True が黒）を画像にして、OpenCV で読み取る。読めなければ空の文字を返す
    pic = np.where(m, 0, 255).astype(np.uint8)                      # 黒を 0、白を 255 に
    pic = np.kron(pic, np.ones((scale, scale), dtype=np.uint8))     # 1 モジュールを scale x scale 画素にする
    text, points, _ = cv2.QRCodeDetector().detectAndDecode(pic)
    return text

m, v = make_matrix("https://example.com/hello")
print(read_qr(m))
```

元の文字が、そのまま出ました。`detectAndDecode` は、読み取った文字、QR コードの位置、まっすぐに直した画像の 3 つを返します。ここで使うのは最初の文字だけです（`_` は、「使わない」という印の変数名です）。`np.kron(a, b)` は、`a` の 1 つの数を、`b` の形に広げる計算で、ここでは 1 モジュールを `10 × 10` 画素に拡大するために使っています（細かい仕組みは、今は気にしなくて構いません）。

では、同じ文字を、4 つのレベルで、同じ大きさ（版 5）に作って、中央のあたりから右下に向かって、**正方形に白く塗りつぶして壊し**ます。版 5 は、余白を除いて 37 × 37 モジュールです。塗りつぶす正方形を大きくしていって、どこまで読めるか見ます。

```python
msg = "https://example.com/hello"
sizes = [4, 8, 12, 16, 20]            # 壊す正方形の一辺（モジュールの数）

print("壊す大きさ:", sizes)
for name in levels:
    result = []
    for n in sizes:
        mm, v = make_matrix(msg, level=levels[name], version=5)     # 版を 5 に固定して、大きさをそろえる
        top = 4 + 14                                                # 余白 4 の内側の、14 行目あたりから
        mm[top:top + n, top:top + n] = False                        # 正方形を白にする（壊す）
        result.append("OK" if read_qr(mm) == msg else "--")
    print("level", name, result)
```

`OK` は読めた、`--` は読めなかった、です。レベルが高いほど、大きく壊しても読める傾向があります（同じ結果になることや、OpenCV の読み取りの得意・不得意で、きれいに並ばないこともあります）。

表の「約 30%」などと比べると、H でも、一辺 16（面積で 37 × 37 の約 19%）で読めなくなっていて、表より弱く見えます。これは、表の割合が、QR コードの面積ではなく、中身を 8 モジュールずつまとめた「かたまり」（コードワード）の数で数えた割合だからです。四角く壊すと、少しだけ欠けたかたまりも 1 つの誤りに数えられるので、壊れたかたまりの割合は、面積の割合より大きくなります。また、結果は、読み取る道具（ここでは OpenCV）にも左右されます。表の割合は、「この程度までなら直せる」という目安です。誤り訂正は、このように、**壊れてもよい量を、情報の量と引き換えに買っている**仕組みです。

### やってみよう

`sizes` の数を変えたり、壊す場所（`top` の 14）を変えたりして、結果がどう変わるか見てください。位置検出パターン（左上の 7 × 7 の角のあたり）を壊すと、どうなるでしょう。

## 決まった書き方の中身：Wi-Fi など

QR コードの中身は、ただの文字です。ただ、**決まった書き方**の文字を入れると、スマートフォンが「これは Wi-Fi の設定だ」「これは電話番号だ」と判断して、自動で動いてくれます。たとえば、Wi-Fi の接続情報は、次の書き方です。

```text
WIFI:T:WPA;S:ネットワーク名;P:パスワード;;
```

`T` は暗号の種類（WPA など）、`S` はネットワーク名、`P` はパスワードです。ダミーの値で作ってみましょう。

```python
wifi_text = "WIFI:T:WPA;S:practice-net;P:dummy-password-123;;"
m, v = make_matrix(wifi_text)
show_matrix(m, "Wi-Fi (dummy)")
print(read_qr(m))
```

ほかにも、よく使われる書き方があります。

| 中身 | 書き方の例 |
|---|---|
| Web ページ | `https://example.com/` |
| 電話をかける | `tel:0312345678` |
| メールを書く | `mailto:someone@example.com` |
| 文字そのもの | `こんにちは` |

日本語も入れられます。確かめましょう。

```python
m, v = make_matrix("こんにちは、QR コード")
print("版:", v)
print(read_qr(m))
```

### やってみよう

`"tel:0312345678"` や `"mailto:someone@example.com"` で QR コードを作って、`read_qr` で読み取り、元の文字が出るか確かめてください（電話番号やメールアドレスは、必ずダミーを使います）。

## 色と、読み取れる条件

`QRCode` を組み立てて、`make_image` で画像にするとき、黒と白以外の色も使えます。

```python
qr = qrcode.QRCode(error_correction=qrcode.constants.ERROR_CORRECT_M, box_size=10, border=4)
qr.add_data("https://example.com/hello")
qr.make(fit=True)

colors = [("black", "white"), ("navy", "lightyellow"), ("white", "black")]
fig, axes = plt.subplots(1, 3, figsize=(9, 3))
for ax, (fg, bg) in zip(axes, colors):
    img = qr.make_image(fill_color=fg, back_color=bg).convert("RGB")
    ax.imshow(np.array(img))
    ax.set_title(fg + " on " + bg)
    ax.axis("off")
plt.show()
```

`fill_color` は、模様の色、`back_color` は、背景の色です。3 つ目は、**白い模様を黒い地に**した、色を反転した QR コードです。

OpenCV で、3 つとも読めるか試します。

```python
for fg, bg in colors:
    img = qr.make_image(fill_color=fg, back_color=bg).convert("L")
    pic = np.array(img)
    text = cv2.QRCodeDetector().detectAndDecode(pic)[0]
    print(fg, "on", bg, "->", repr(text))
```

`detectAndDecode(pic)[0]` は、返ってきた 3 つのうちの最初、つまり読み取った文字です。`repr(text)` は、文字を `'` で囲んだ形にする関数で、空の文字でも `''` と見えるようになります。結果の `''` は、空の文字、つまり読めなかったという意味です。ここで使った OpenCV では、3 つ目（白い模様を黒い地に）は読めませんでした（OpenCV の版によって、結果が変わることがあります）。

読み取りには、模様と背景の**明るさの差（コントラスト）**が大切です。明るさが近い色（たとえば、薄い黄色の地に、薄い水色の模様）にすると、読み取れなくなります。また、**白い模様を黒い地にした反転の QR コード**は、上の OpenCV のように、読めない機械やアプリがあります（スマートフォンのカメラなど、読めるものもあります）。迷ったら、「濃い色の模様を、明るい色の地に」にするのが、安全です。

### やってみよう

`colors` の組み合わせを、自分で選んだ色（`"red"`、`"green"`、`"gray"` など）に変えて、見た目と、読み取りの結果を見てください。明るさの近い 2 色だと、どうなるでしょう。

## 実例：展示用の QR コードの一覧を作る

学園祭の展示や、研究室のポスターで、作品ごとに、説明のページへの QR コードを並べることを考えます。作品の名前と URL の組（リストの中のタプル、教材1 第1部 第4回「リストとタプル」）から、**名前付きの QR コードの一覧**を、1 枚の図にします。URL は、練習用のダミーです。

```python
works = [
    ("Robot", "https://example.com/robot"),
    ("Poster", "https://example.com/poster"),
    ("Music", "https://example.com/music"),
    ("Garden", "https://example.com/garden"),
    ("Cooking", "https://example.com/cooking"),
    ("Photo", "https://example.com/photo"),
]

fig, axes = plt.subplots(2, 3, figsize=(8, 5.6))
for ax, (title, url) in zip(axes.ravel(), works):
    mm, v = make_matrix(url, level=qrcode.constants.ERROR_CORRECT_Q)
    ax.imshow(~mm, cmap="gray", interpolation="nearest")
    ax.set_title(title)
    ax.axis("off")
plt.tight_layout()
plt.savefig("qr_sheet.png", dpi=150)
plt.show()
```

`axes.ravel()` は、2 行 3 列の表を、1 列に並べ直す道具です。`for ax, (title, url) in zip(...)` で、図の枠と、作品の組を、一緒に取り出しています。ポスターに貼るなら、**汚れやすいのでレベルを Q か H に**して、**読み取れるか、貼る前に必ず確かめる**ようにします。最後に、全部読めるか、確かめましょう。

```python
for title, url in works:
    mm, v = make_matrix(url, level=qrcode.constants.ERROR_CORRECT_Q)
    ok = (read_qr(mm) == url)
    print(title.ljust(8), "読めた" if ok else "読めない")
```

`ljust(8)` は、文字を 8 文字の幅に左詰めして、表の形をそろえます（教材2 第2回「じゃんけん・おみくじ」で使いました）。

## 安全のために

QR コードは便利ですが、**中身が見えない**ことを悪用されることがあります。

- 貼られているシールの QR コードの上に、**偽物のシールが重ねて貼られている**ことがあります。読み取ると、本物にそっくりな、偽のページに連れて行かれ、パスワードやカードの番号を盗まれることがあります
- 読み取ったあと、**表示された URL の名前（ドメイン）を、よく見てから**開きます。知っているお店や会社の名前と、少しでも違えば、開きません
- 読み取ったページで、パスワードやカードの番号を、急いで入力しません。入力が要るときは、QR コードからではなく、自分で公式のアプリや、ブックマークから開きます
- 自分で QR コードを作るときも、パスワードのような**秘密の情報は入れません**。QR コードは、見た人なら誰でも読めます（Wi-Fi のパスワードを入れるのは、見せてよい相手の場所だけにします）

詳しくは、教材10「ネットワークとセキュリティ」第6回「だまされないために」で扱います。

## 例題

### 問1（コードを少し変える）

「最初の QR コードを作る」の `qrcode.make` を使って、**自分のニックネーム**（ローマ字でも日本語でもよい）の QR コードを作り、表示してください。`"nickname_qr.png"` の名前で、ファイルにも保存してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。qrcode ライブラリの make で QR コードを作って、matplotlib の imshow で表示し、save でファイルにしたいです。答えは言わずに、表示と保存の、それぞれのヒントを 1 つだけください。」

### 問2（コードを少し変える）

「大きさ（版）と、文字数」の実験を使って、`"a" * n` の文字数 `n` を、`[10, 30, 60, 120, 240]` にして、**文字数と、版と、1 辺のモジュール数**を表示してください。さらに、誤り訂正のレベルを `H` にすると、同じ文字数で、版がどう変わるかも、見比べてください（`make_matrix` の `level=` を使います）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。make_matrix という関数で、文字の数を変えながら QR コードの版を調べています。答えは言わずに、標準のレベル M と、レベル H の 2 つを並べて表示するための、ヒントを 1 つだけください。」

### 問3（自分で書く）

`make_matrix("https://example.com/hello")` で作った格子 `m` を使って、**左上の位置検出パターンを、白く塗りつぶして壊し**、`read_qr` で、読めなくなることを確かめてください。同じ文字で、右下の同じ大きさ（7 × 7）の場所を白く塗りつぶすと、読めるかどうかも調べて、**どちらが大事な場所か**、コメントに書いてください。`m` は、壊す前に `m.copy()` で、写しを作っておきます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。QR コードの格子の配列 m があり、左上の 7 × 7 のモジュールを False にして壊したいです。答えは言わずに、余白（border=4）を考えた、スライスの範囲の決め方のヒントを 1 つだけください。」

### 問4（自分で書く）

Wi-Fi の QR コードを作る関数 `wifi_text(name, password)` を作ってください。`"WIFI:T:WPA;S:" + name + ";P:" + password + ";;"` の文字を返します。ダミーの名前とパスワード（`"my-room"` と `"dummy-pass-456"` など）で呼び出して、QR コードを表示し、`read_qr` で、元の文字が読み取れるか、確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。文字をつなげて、Wi-Fi の QR コード用の文字を返す関数を作りたいです。答えは言わずに、関数の書き方と、文字のつなげ方の、ヒントを 1 つだけください。」

## この回のポイント

- QR コードは、黒と白の小さな四角（モジュール）の格子。`qrcode.make("文字")` で作れて、`save` でファイルにできる。`QRCode` を自分で組み立てて `get_matrix()` を使うと、True と False の配列として取り出せる。3 つの角の位置検出パターンと、まわりの余白（標準で 4 モジュール）が、機械が読み取るための目印になる
- 大きさは版（1〜40）で決まり、文字が長いほど大きな版になる。誤り訂正は L・M・Q・H の 4 レベルで、高いほど壊れても読めるが、版が大きくなる。わざと壊して読み取る実験で、読める限界が確かめられる
- 中身は、ただの文字。Wi-Fi の `WIFI:T:WPA;S:名前;P:パスワード;;` のような決まった書き方を入れると、スマートフォンが自動で動く。濃い模様と明るい地で作り、貼る前に必ず読み取れるか確かめる。中身は人の目に見えないので、読み取った後の URL をよく見る。秘密の情報は入れない

## 解答

### 問1の解答

```python
img = qrcode.make("tomo")                       # 自分のニックネームに変える
pic = np.array(img.convert("L"))

plt.figure(figsize=(3, 3))
plt.imshow(pic, cmap="gray", interpolation="nearest")
plt.axis("off")
plt.show()

img.save("nickname_qr.png")
```

`qrcode.make` の結果は、`save("名前.png")` で、そのままファイルにできます。表示のためには、「最初の QR コードを作る」と同じように、`convert("L")` と `np.array` で、配列に直してから `plt.imshow` に渡しています。

### 問2の解答

```python
for n in [10, 30, 60, 120, 240]:
    text = "a" * n
    m_default, v_default = make_matrix(text, border=0)
    m_high, v_high = make_matrix(text, level=qrcode.constants.ERROR_CORRECT_H, border=0)
    print("文字数", n, "| 標準(M): 版", v_default, m_default.shape[0], "| H: 版", v_high, m_high.shape[0])
```

`make_matrix` の標準のレベルは M です。同じ文字数でも、H のほうが、版が大きくなります（誤り訂正のための追加の情報が増えるため）。文字数が少ないうちは、同じ版に収まることもあります。1 辺のモジュール数は、`m.shape[0]`（または `shape[1]`）で分かります。

### 問3の解答

```python
m, v = make_matrix("https://example.com/hello")
border = 4

broken_tl = m.copy()
broken_tl[border:border + 7, border:border + 7] = False         # 左上の 7 x 7 を白にする
print("左上を壊した:", repr(read_qr(broken_tl)))

broken_br = m.copy()
end = m.shape[0] - border                                       # 余白の内側の、右下の端
broken_br[end - 7:end, end - 7:end] = False                     # 右下の 7 x 7 を白にする
print("右下を壊した:", repr(read_qr(broken_br)))
# 左上の位置検出パターンを壊すと、読めなくなった（3 つの目印のうち 1 つが無くなるため）
# 右下には位置検出パターンが無く、主に中身と誤り訂正の部分なので、壊れても読めることがある
```

位置検出パターンは、3 つの角の 1 つが欠けるだけで、機械が QR コードの位置と向きを決めにくくなります。ここで使った OpenCV では、読めなくなりました（読み取る道具によっては、2 つの目印から推測して読めるものもあります）。右下の 7 × 7 は、主に中身の文字と誤り訂正が入っている場所なので、壊した量が誤り訂正の範囲に収まれば、読めます（版 2 以上では、右下の近くに、小さな目印の「位置合わせパターン」もあり、その一部も壊れます。それでも、ここでは読めました）。このように、**場所によって、大事さが違います**。

### 問4の解答

```python
def wifi_text(name, password):
    # Wi-Fi の QR コード用の文字を作る
    return "WIFI:T:WPA;S:" + name + ";P:" + password + ";;"

text = wifi_text("my-room", "dummy-pass-456")
print(text)

m, v = make_matrix(text)
show_matrix(m, "Wi-Fi (dummy)")
print(read_qr(m) == text)
```

文字は、`+` でつなげられます。最後の行は、読み取った文字が、元の文字と同じなら `True` になります。名前やパスワードに、`;` や `:` のような記号が入る場合は、特別な書き方（頭に `\` を付ける）が要りますが、この回では、ふつうの文字だけで試しました。

次の回：第10回「地図」
