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

# 教材2「Python の使い道」第14回　Web アプリ

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/2_uses/14_web_app.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 自分で書いた関数に、入力欄・ボタン・スライダーの画面を付けて、Web アプリにできる（Gradio を使う）
- 数、文字、画像を受け取って、文字、画像、グラフを返すアプリを作れる
- アプリを公開するときの意味と注意（だれでも開ける・一時的・個人情報を扱わない）を説明できる

## 先に済ませておく回

- 教材2 第1回「この教材での AI の使い方」
- 教材2 第2回「じゃんけん・おみくじ」（乱数の種を固定する考え方を使います）
- 教材2 第8回「画像で遊ぶ」（Pillow で画像を扱います）
- 教材2 第13回「ホームページ」（Web ページとは何かを、先に見ておくとつながります）
- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第6回「条件分岐」（`if` と `elif` を使います）
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」（戻り値、引数の初期値を使います）
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」

## この回で作るもの

これまで作ってきたものは、ノートブックの中でコードを動かして結果を見る形でした。動かせるのは、コードを読める人だけです。**Web アプリ**は、ブラウザの画面に、入力欄やボタンがあって、押すと結果が出るものです。コードを知らない人でも使えます。

作り方の考え方は、2 段階です。

1. **まず、ふつうの関数を書く**（入力を受け取って、結果を返す）
2. **その関数に、画面を付ける**（入力欄・ボタン・スライダー）

この回では、次の順に進みます。画面は Gradio（グラディオ）というライブラリで付けます。

1. 準備
2. 関数を書く：単位の換算
3. 画面を付ける
4. 入力がいくつかあるとき：成績の計算
5. 画像を受け取る：画像の加工
6. グラフを返す：貯金の増え方
7. 実例：名前でひくおみくじ
8. 公開のリンク（share）と注意
9. ほかの道具

アプリは、ノートブックの中に表示されます。この回に出てくるデータは、すべて架空のものです。

## 準備

Gradio は、Colab には最初から入っていないことがあるので、入れます（`Requirement already satisfied ...` と出たら、入っていたということです）。グラフで日本語を使うための `matplotlib-fontja` も入れます。自分のパソコンでは、`pip install gradio matplotlib-fontja pillow numpy` と同じことです。`-q` は、表示を少なくする指定です。

```python
!pip install -q gradio matplotlib-fontja
```

読み込みます。`sys` は Python に最初から付いてくるもので、「いま Colab の中で動いているか」を調べるのに使います。

```python
import random
import sys
import numpy as np
import matplotlib.pyplot as plt
import matplotlib_fontja
import gradio as gr
from PIL import Image

IN_COLAB = "google.colab" in sys.modules   # Colab の中なら True
print("Colab の中:", IN_COLAB)
```

### アプリを起動する関数

Gradio のアプリは、`launch()` で起動すると、**サーバー**（Web のアプリを動かし続けるプログラム）として、裏で動き続けます。セルが終わっても、アプリは止まりません。そこで、起動するときに、次の工夫をします。

- `share=False`：インターネットに公開しない（公開のリンクは、あとの節で説明します）。**Colab では、`share` を書かずに起動すると、自動で公開のリンクが作られる**ので、この回では、必ず `share=False` と書きます
- `prevent_thread_lock=True`：起動したら、待たずに次へ進む（ノートブックでは書かなくても進みますが、Python のファイルとして動かしたときに、そこで待ち続けないようにするためです）
- `quiet=True`：起動したときの英語の案内を出さない
- 起動したアプリを、リスト `running_apps` に覚えておき、あとでまとめて止められるようにする

起動したアプリを止めるには、`stop_all_apps()` を実行します。この回の最後のセルは、Colab の外（自分のパソコンなど）で動かしたときだけ、自動で止めます（Colab では、画面を使い続けられるように残します）。この工夫を `start_app` という関数にして、毎回使います。中の書き方を、今は分からなくても、「アプリを起動するときは、`start_app(アプリ)` と書く」と覚えれば進めます。

```python
running_apps = []   # 起動したアプリを覚えておくリスト

def start_app(app):
    # 公開せず、セルを待たせずに起動する
    app.launch(share=False, prevent_thread_lock=True, quiet=True)
    running_apps.append(app)

def stop_all_apps():
    # 起動したアプリを、すべて止める
    for app in running_apps:
        app.close()
    running_apps.clear()
    print("アプリを止めました")
```

## 関数を書く：単位の換算

最初に、画面のことは忘れて、ふつうの関数を書きます。キロメートルを、マイルに直す関数です（1 キロメートルは約 0.621371 マイル）。

```python
def km_to_mile(km):
    mile = km * 0.621371
    return f"{km} km は、約 {mile:.2f} マイルです"

print(km_to_mile(10))
print(km_to_mile(42.195))
```

`{mile:.2f}` は、小数点以下 2 桁で表す書き方です（教材1 第1部 第3回「変数と型」）。入力（`km`）を受け取って、結果の文字を返す。この形の関数なら、どんなものでも、画面を付けられます。

## 画面を付ける

関数に画面を付けるのが、`gr.Interface` です。必要なのは 3 つです。

- `fn`：呼び出す関数
- `inputs`：入力の部品（入力欄など）
- `outputs`：出力の部品（結果を出す場所）

部品は `gr.Number`（数を入れる欄）、`gr.Textbox`（文字の欄）のように、`gr.` に続けて書きます。`label` は、画面に出す名前です。

```python
converter = gr.Interface(
    fn=km_to_mile,
    inputs=gr.Number(label="距離（km）", value=10),
    outputs=gr.Textbox(label="結果"),
    title="キロメートルをマイルに",
)
start_app(converter)
```

セルの下に、アプリの画面が出ます。入力欄の数を書き換えて、「Submit」（送信）のボタンを押すと、結果が出ます（ボタンの名前や見た目は、バージョンで変わることがあります）。

ここで起きていることは、次の通りです。

1. 画面（ブラウザ）で、入力欄の数を入れて、ボタンを押す
2. その数が、Colab の中で動いている Python に送られる
3. `km_to_mile` が動いて、結果の文字が返る
4. 結果が、画面に表示される

つまり、**画面は見た目だけで、計算は、いつも Python の関数がしています**。教材2 第13回「ホームページ」で作ったページは、いつ開いても同じ文字でした。Web アプリは、入力に合わせて、Python が計算し直すところが違います。

起動したセルは、すぐ終わり、アプリは動いたままです。次のセルに進んでも、さきほどの画面は、使い続けられます。

### やってみよう

1. `value=10` を `value=100` に変えて、もう一度、セルを実行してみましょう。画面が新しくなり、初めの値が変わります（前のアプリも裏で動いたままですが、困ることはありません。止めたいときは `stop_all_apps()` で止めます）
2. `title` を、好きな題名に変えてみましょう

## 入力がいくつかあるとき：成績の計算

入力が複数のときは、`inputs` を**リスト**にします。関数の引数の順に、部品を並べます。出力が複数のときは、関数が複数の値を返し（教材1 第1部 第8回「関数」のタプルを返す書き方）、`outputs` もリストにします。

次の関数は、平常点、期末試験、出席回数から、総合点と評価を出します。総合点は、平常点が 30％、期末試験が 60％、出席が 10％（出席は 15 回で満点）として計算します。評価は `if` と `elif` で決めます（教材1 第1部 第6回「条件分岐」）。

```python
def calc_grade(daily, final, attend):
    attend_score = attend / 15 * 100            # 出席を 100 点満点にする
    total = daily * 0.3 + final * 0.6 + attend_score * 0.1
    if total >= 90:
        rank = "S"
    elif total >= 80:
        rank = "A"
    elif total >= 70:
        rank = "B"
    elif total >= 60:
        rank = "C"
    else:
        rank = "D（不合格）"
    return f"{total:.1f} 点", rank

print(calc_grade(80, 70, 14))
print(calc_grade(95, 92, 15))
print(calc_grade(40, 50, 8))
```

関数を呼ぶと、総合点の文字と評価の文字の、2 つが返ってきます。`gr.Slider` は、つまみを動かして数を選ぶ部品です。`minimum`（最小）、`maximum`（最大）、`step`（刻み）、`value`（初めの値）を決めます。

```python
grade_app = gr.Interface(
    fn=calc_grade,
    inputs=[
        gr.Slider(minimum=0, maximum=100, step=1, value=70, label="平常点"),
        gr.Slider(minimum=0, maximum=100, step=1, value=70, label="期末試験"),
        gr.Slider(minimum=0, maximum=15, step=1, value=15, label="出席回数"),
    ],
    outputs=[gr.Textbox(label="総合点"), gr.Textbox(label="評価")],
    title="成績の計算",
)
start_app(grade_app)
```

スライダーを、平常点 80、期末試験 70、出席回数 14 に合わせてボタンを押すと、`print` で確かめたのと同じ「75.3 点」「B」が出ます。

### やってみよう

1. 評価の境目（`90`、`80` など）を変えて、画面の結果がどう変わるか確かめましょう（関数を直したら、`grade_app` のセルも、もう一度実行します）
2. `gr.Slider` の `maximum=15` を `maximum=10` に変えると、画面はどうなるでしょうか。関数のほうの `/ 15` も、それに合わせて直す必要があります

## 画像を受け取る：画像の加工

画像を受け取るには、`gr.Image` を使います。`type="pil"` と書くと、関数には、Pillow の画像（教材2 第8回「画像で遊ぶ」）が渡されます。関数が Pillow の画像を返せば、画面に表示されます。

まず、試す画像を作ります。教材2 第8回「画像で遊ぶ」と同じように、NumPy の配列から作ります。

```python
def make_sample():
    # 色が変わっていく背景に、白と黒の四角を置いた画像
    h, w = 160, 240
    y, x = np.mgrid[0:h, 0:w]
    img = np.zeros((h, w, 3))
    img[:, :, 0] = x / w            # 右へ行くほど赤が強い
    img[:, :, 1] = y / h            # 下へ行くほど緑が強い
    img[:, :, 2] = 0.5
    img[30:70, 40:100] = 1.0        # 白い四角
    img[90:130, 140:200] = 0.0      # 黒い四角
    return Image.fromarray((img * 255).astype(np.uint8))

sample = make_sample()
sample.save("sample.png")
print(sample.size, sample.mode)
sample
```

`sample.png` は、アプリに入れてみるための画像です。次の関数は、受け取った画像を、白黒にするか、モザイクにして返します。モザイクは、画像を小さくしてから、元の大きさに戻すと作れます。`Image.NEAREST` は、拡大するときに、色を混ぜずに、四角いまま大きくする指定です。

```python
def process_image(img, mode, block):
    img = img.convert("RGB")                       # 色の形式をそろえる
    if mode == "白黒":
        return img.convert("L")                    # L は、白黒（明るさだけ）の画像
    small = img.resize((max(1, img.width // block), max(1, img.height // block)))
    return small.resize(img.size, Image.NEAREST)   # 元の大きさに戻す

mosaic_test = process_image(sample, "モザイク", 20)
print(mosaic_test.size)
mosaic_test
```

`img.width // block` は、割り算の答えの整数部分です。`max(1, ...)` は、小さくしすぎて大きさが 0 にならないように、最低でも 1 にします。

画面を付けます。`gr.Dropdown` は、選択肢から 1 つを選ぶ部品です。`examples` に、入力の例を書くと、画面の下に、クリックで入れられる例が出ます。

```python
image_app = gr.Interface(
    fn=process_image,
    inputs=[
        gr.Image(type="pil", label="元の画像"),
        gr.Dropdown(choices=["白黒", "モザイク"], value="モザイク", label="加工"),
        gr.Slider(minimum=2, maximum=40, step=1, value=10, label="モザイクの大きさ"),
    ],
    outputs=gr.Image(label="加工した画像"),
    examples=[["sample.png", "モザイク", 20]],
    title="画像の加工",
)
start_app(image_app)
```

画面の下の例（`sample.png`）をクリックして、ボタンを押すと、モザイクの画像が出ます。自分の画像をドラッグして入れることもできます。**人の顔や、他人が作った画像を使うときは、教材2 第8回「画像で遊ぶ」の著作権と肖像権の注意を思い出してください**。公開のリンクを作ったときは、`examples` に入れた画像が、アプリを開いただれにでも見えます。

### やってみよう

1. `choices` に `"左右反転"` を足して、`process_image` に `elif mode == "左右反転":` の枝を書きましょう（`img.transpose(Image.FLIP_LEFT_RIGHT)` で左右が反転します）。`image_app` のセルを、もう一度実行します
2. `block` の初めの値（`value=10`）を変えてみましょう

## グラフを返す：貯金の増え方

グラフは、`matplotlib` の図（教材1 第1部 第12回「グラフ」の `fig`）を返せば、`gr.Plot` が表示します。毎月、決まった額を、年に決まった利率で貯めたときの、貯金の増え方をグラフにします。

```python
def savings_graph(monthly, years, rate):
    months = int(years) * 12                    # 年数を整数にしてから、月数にする
    monthly_rate = rate / 100 / 12              # 年利を、月の利率にする
    balance = 0
    balances = []
    for month in range(months):
        balance = balance * (1 + monthly_rate) + monthly   # 利息が付いて、月の分を足す
        balances.append(balance)

    fig, ax = plt.subplots(figsize=(6, 3.5))
    ax.plot(range(1, months + 1), balances)
    ax.set_xlabel("月数")
    ax.set_ylabel("貯金の額（円）")
    ax.set_title(f"毎月 {int(monthly)} 円を、{int(years)} 年")
    plt.close(fig)                              # ノートブックに二重に出ないようにする
    return fig

fig = savings_graph(10000, 5, 2)
fig
```

返すのは、`fig`（図）です。`plt.close(fig)` は、図を、ノートブックに自動で出さないようにするためのものです（アプリには、返した `fig` が表示されます）。`int(years)` や `int(monthly)` は、数を整数にする書き方です。スライダーの値は、`5.0` のような小数で渡されることがあり、`range` には整数を渡す必要があるためです。

```python
graph_app = gr.Interface(
    fn=savings_graph,
    inputs=[
        gr.Slider(minimum=1000, maximum=50000, step=1000, value=10000, label="毎月の額（円）"),
        gr.Slider(minimum=1, maximum=30, step=1, value=5, label="年数"),
        gr.Slider(minimum=0, maximum=10, step=0.5, value=2, label="年利（％）"),
    ],
    outputs=gr.Plot(label="貯金の増え方"),
    title="貯金の増え方",
)
start_app(graph_app)
```

スライダーを動かして、ボタンを押すと、グラフが描き直されます。年利を 0 にすると、貯金は、ただの足し算の直線になります。

### やってみよう

1. グラフの線の色を変えましょう（`ax.plot(..., color="red")`）
2. 年数を 30 にして、ボタンを押しましょう。利息が付く分だけ、線が上へ曲がります

## 実例：名前でひくおみくじ

ボタンを自分で置いて、押したときの動きを決めたいときは、`gr.Blocks` を使います。部品を、画面に並べる順に書いて、ボタンの `click` に、「どの関数を、どの入力で呼んで、どこに出すか」を書きます。

まず、関数です。名前を乱数の種にすると、同じ名前なら、いつでも同じ結果になります（教材2 第2回「じゃんけん・おみくじ」で、日付を種にしたのと同じ考え方です）。

```python
fortunes = ["大吉", "中吉", "小吉", "末吉", "凶"]
advices = ["今日は、新しいことを始めてみよう", "ゆっくり休むのが吉", "友達に連絡してみよう", "コードを 1 行だけ書いてみよう"]

def draw_omikuji(name):
    if name == "":
        return "名前を入れてください"
    random.seed(name)                          # 名前が同じなら、同じ結果になる
    fortune = random.choice(fortunes)
    advice = random.choice(advices)
    return f"{name} さんの運勢は「{fortune}」です。{advice}"

print(draw_omikuji("花子"))
print(draw_omikuji("花子"))
print(draw_omikuji("太郎"))
print(draw_omikuji(""))
```

同じ名前（花子）は、2 回とも同じ結果になりました。`random.seed(name)` のように、文字列も、種に使えます。

画面を作ります。`with gr.Blocks() as omikuji_app:` の下に、字下げして、部品を上から順に書きます。字下げした部分に書いた部品が、`omikuji_app` の画面に入ります（`with` は、教材2 第13回「ホームページ」でファイルに書き込むときにも使った書き方で、「この字下げの間は、これを使う」という意味です）。

```python
with gr.Blocks() as omikuji_app:
    gr.Markdown("## おみくじ")                      # 見出しなどの文字を出す
    name_box = gr.Textbox(label="名前")
    draw_button = gr.Button("ひく")
    result_box = gr.Textbox(label="結果")
    draw_button.click(fn=draw_omikuji, inputs=name_box, outputs=result_box)

start_app(omikuji_app)
```

名前を入れて「ひく」を押すと、結果の欄に、おみくじが出ます。`draw_button.click(...)` は、「ボタンが押されたら、`draw_omikuji` を、`name_box` の中身で呼んで、`result_box` に出す」という意味です。`gr.Interface` は、これを自動でやってくれる、手軽な形でした。

### やってみよう

1. `fortunes` に、好きな運勢を足してみましょう（関数のセルを直して、もう一度、アプリのセルも実行します）
2. 「ひく」の下に、もう 1 つ `gr.Button("消す")` を置いて、押すと名前の欄が空になるようにするには、どうすればよいか、AI に聞いてみましょう

## 公開のリンク（share）と注意

ここまでのアプリは、`share=False` で起動したので、あなたの画面でしか見られません。`launch` に `share=True` を付けると、`https://....gradio.live` のような**公開のリンク**ができます。そのリンクを知っている人は、世界中のだれでも、あなたのアプリを、自分のブラウザで開けます（Gradio を作っている会社の中継のサーバーを通って、あなたの Colab につながります）。

使うときは、次のように書きます。この回では、公開しないので、実行しない形で見せています。

```text
app.launch(share=True)
```

**Colab では、`app.launch()` のように `share` を書かずに起動しても、自動で `share=True` になり、公開のリンクができます**（Gradio 6 の場合。版によって変わることがあります）。公開するつもりがないときは、この回の `start_app` のように、必ず `share=False` と書きます。

使う前に、次のことを覚えておいてください。

- **リンクを知っている人は、だれでも開ける**：そのままでは、パスワードはありません。リンクを SNS などに載せると、知らない人も使えます
- **関数は、あなたの Colab の中で動く**：アプリを使う人が増えると、あなたの Colab が計算します。関数の中で、自分のファイルや、パスワード、API の鍵などを扱っていると、見られたり使われたりするおそれがあります。公開するアプリの関数には、そうしたものを入れません
- **一時的なもの**：リンクは、長くても 1 週間ほどで使えなくなります（Gradio 6 の場合。版によって変わります）。それより前でも、アプリを止めたり、Colab との接続が切れたりすると、使えなくなります。ずっと公開しておく仕組みではありません
- **個人情報を扱わない**：名前、住所、顔写真などを入れるアプリを公開しません。使う人が入れた情報が、あなたの Colab に届きます。画像のアプリなら、人が入れた画像が、あなたに見えます
- **試す相手を決める**：友達に見せるなど、限られた場面で、短い間だけ使います。使い終わったら、`stop_all_apps()` などでアプリを止めます

ずっと公開したいときは、アプリの置き場所を貸してくれるサービス（Hugging Face の Spaces など）があります。手順やお金の決まりは、変わりやすいので、そのときの公式の説明か AI で調べてください。教材2 第13回「ホームページ」の「公開するときの注意」も、そのまま当てはまります。

## ほかの道具

この回では Gradio を使いましたが、Web アプリを作る道具は、ほかにもあります。名前だけ、紹介します。

- **Streamlit**（ストリームリット）：Python のコードを書いて、ボタンやグラフを並べる、よく使われるライブラリ。データの見せ方に強く、自分のパソコンで、`streamlit run` という命令で動かすのが基本の使い方です。Colab の中で動かすには、少し工夫が要ります
- **Flask**（フラスク）などの、Web の枠組み：画面の作り方から自分で決めるので、手間がかかりますが、自由に作れます。画面の HTML も、教材2 第13回「ホームページ」のように、自分で書きます
- **Hugging Face Spaces**（ハギング フェイス スペース）：Gradio のアプリなどを、置いて公開できる場所（ライブラリではなく、アプリの置き場所を貸してくれるサービスです）

まず手早く動くものを作るなら Gradio や Streamlit、細かく作り込むなら Flask のような枠組み、と考えておけば足ります。どれを使っても、「計算する部分」と「画面」を分けて考えるところは、同じです。

## 例題

### 問1（コードを少し変える）

次は、摂氏の温度を華氏に直すアプリです（華氏 = 摂氏 × 9 / 5 + 32）。これを、**キログラムをポンドに直すアプリ**に変えましょう（1 キログラムは約 2.20462 ポンド）。関数の名前、計算、返す文、`label`、`title` を、書き換えます。

```python
def celsius_to_f(celsius):
    fahrenheit = celsius * 9 / 5 + 32
    return f"摂氏 {celsius} 度は、華氏 {fahrenheit:.1f} 度です"

q1_app = gr.Interface(
    fn=celsius_to_f,
    inputs=gr.Number(label="摂氏（度）", value=20),
    outputs=gr.Textbox(label="結果"),
    title="摂氏を華氏に",
)
start_app(q1_app)
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、Gradio のアプリの関数と label を、別の単位の換算に書き換えるときに、どこを直せばよいか、ヒントを 1 つだけください。」

```python
# ここに書いてみよう
```

### 問2（コードを少し変える）

本文の成績の計算（`calc_grade`）に、「課題の点」（0〜100）の入力を足して、総合点を、平常点 20％、課題 10％、期末試験 60％、出席 10％にしましょう。関数の引数、計算、`inputs` の 3 か所を直します。

詰まったら AI にこう聞いてみよう：「答えは言わずに、Gradio の Interface で、入力を 1 つ増やすときに、関数と inputs のどこを揃えて直すか、ヒントを 1 つだけください。」

```python
# ここに書いてみよう
```

### 問3（自分で書く）

文章を入れると、「文字数」と「行数」を返すアプリを作りましょう。入力は `gr.Textbox(lines=5, label="文章")` にします（`lines=5` で、5 行分の広い欄になります）。出力は、`gr.Textbox` を 2 つ並べます。行数は、`len(text.split("\n"))` で数えられます（`split("\n")` は、改行の位置で、文字を分けてリストにします）。

詰まったら AI にこう聞いてみよう：「答えは言わずに、2 つの値を返す関数を、Gradio の outputs に 2 つ並べる書き方のヒントを、1 つだけください。」

```python
# ここに書いてみよう
```

### 問4（自分で書く）

「何回か、サイコロを振ったときの、目の出方」をグラフにするアプリを作りましょう。サイコロを振る回数を、スライダー（10〜1000）で選びます。関数の中で、`random.seed(0)` を書いてから、1 から 6 の目を、その回数だけ `random.randint(1, 6)` で出し、目ごとの回数を数えて、棒グラフ（`ax.bar`）にして、`fig` を返します。数えるには、長さ 6 のリスト `counts = [0, 0, 0, 0, 0, 0]` を作り、`counts[目 - 1] += 1` と書きます。

詰まったら AI にこう聞いてみよう：「答えは言わずに、サイコロを振った回数を目ごとに数えて、棒グラフを作って fig を返す関数の組み立てを、ヒントとして 3 つの手順だけで教えてください。」

```python
# ここに書いてみよう
```

## この回のポイント

- Web アプリは、「関数を書く」→「画面を付ける」の順に作る。Gradio では、`gr.Interface(fn=関数, inputs=入力の部品, outputs=出力の部品)` で付けられる。入力や出力が複数のときは、リストにする。ボタンを自分で置くときは `gr.Blocks` を使う
- 計算は、いつも Python の関数がしていて、画面は入力と表示だけをしている。数、文字、画像を受け取り、文字、画像、グラフ（`gr.Plot`）を返せる
- `share=True` の公開のリンクは、知っている人はだれでも開けて、一時的で、関数はあなたの Colab で動く。個人情報や、ひみつの情報を扱うアプリは、公開しない

## 解答

### 問1の解答

```python
def kg_to_pound(kg):
    pound = kg * 2.20462
    return f"{kg} kg は、約 {pound:.2f} ポンドです"

print(kg_to_pound(60))

a1_app = gr.Interface(
    fn=kg_to_pound,
    inputs=gr.Number(label="重さ（kg）", value=60),
    outputs=gr.Textbox(label="結果"),
    title="キログラムをポンドに",
)
start_app(a1_app)
```

直したのは、関数の名前と計算、返す文、`label`、`title` です。入力が 1 つで、結果が文字、という形は変わりません。

### 問2の解答

```python
def calc_grade2(daily, report, final, attend):
    attend_score = attend / 15 * 100
    total = daily * 0.2 + report * 0.1 + final * 0.6 + attend_score * 0.1
    if total >= 90:
        rank = "S"
    elif total >= 80:
        rank = "A"
    elif total >= 70:
        rank = "B"
    elif total >= 60:
        rank = "C"
    else:
        rank = "D（不合格）"
    return f"{total:.1f} 点", rank

print(calc_grade2(80, 90, 70, 14))

a2_app = gr.Interface(
    fn=calc_grade2,
    inputs=[
        gr.Slider(minimum=0, maximum=100, step=1, value=70, label="平常点"),
        gr.Slider(minimum=0, maximum=100, step=1, value=70, label="課題"),
        gr.Slider(minimum=0, maximum=100, step=1, value=70, label="期末試験"),
        gr.Slider(minimum=0, maximum=15, step=1, value=15, label="出席回数"),
    ],
    outputs=[gr.Textbox(label="総合点"), gr.Textbox(label="評価")],
    title="成績の計算（課題つき）",
)
start_app(a2_app)
```

`inputs` の部品の順番と、関数の引数の順番が、同じになるようにします。割合の合計は、20％ + 10％ + 60％ + 10％ = 100％ です。

### 問3の解答

```python
def count_text(text):
    chars = len(text)
    lines = len(text.split("\n"))
    return f"{chars} 文字", f"{lines} 行"

print(count_text("こんにちは\nPython"))

a3_app = gr.Interface(
    fn=count_text,
    inputs=gr.Textbox(lines=5, label="文章"),
    outputs=[gr.Textbox(label="文字数"), gr.Textbox(label="行数")],
    title="文字数を数える",
)
start_app(a3_app)
```

関数が 2 つの値を返し、`outputs` に部品が 2 つ並んでいます。数は、順に対応します。改行も 1 文字として数えられます。

### 問4の解答

```python
def dice_graph(n):
    random.seed(0)
    counts = [0, 0, 0, 0, 0, 0]
    for i in range(int(n)):
        face = random.randint(1, 6)
        counts[face - 1] += 1
    fig, ax = plt.subplots(figsize=(5, 3))
    ax.bar([1, 2, 3, 4, 5, 6], counts)
    ax.set_xlabel("サイコロの目")
    ax.set_ylabel("出た回数")
    ax.set_title(f"{int(n)} 回振った結果")
    plt.close(fig)
    return fig

dice_graph(600)   # まず、関数だけで、グラフが出るか確かめる
```

```python
a4_app = gr.Interface(
    fn=dice_graph,
    inputs=gr.Slider(minimum=10, maximum=1000, step=10, value=100, label="振る回数"),
    outputs=gr.Plot(label="目の出方"),
    title="サイコロの目の出方",
)
start_app(a4_app)
```

`int(n)` は、スライダーの値を、整数にするためです（スライダーの値は小数で渡されることがあり、`range` には、整数を渡します）。回数を増やすと、6 本の棒の高さが、そろってきます。

## 後片づけ

起動したアプリを止めます。Colab の中では、画面を使い続けられるように、止めずに残します（Colab の接続が切れれば、アプリも終わります）。Colab 以外（自分のパソコンなど）では、動いたままにならないように、ここで止めます。Colab でも、止めたいときは、`stop_all_apps()` を実行します。

```python
if not IN_COLAB:
    stop_all_apps()
```

次の回：第15回「チャットボット」
