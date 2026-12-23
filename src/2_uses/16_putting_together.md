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

# 教材2「Python の使い道」第16回　通してやってみる

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/2_uses/16_putting_together.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 教材2 で習った道具（乱数、グラフ、HTML のページ、QR コード、Web アプリ）を組み合わせて、1 つの小さな作品を、段階を追って作れる
- 作品を「データを作る」「集計する」「グラフにする」「報告ページにする」「操作できる画面にする」と、関数ごとに分けて作る考え方を説明できる
- 自分で作品を作るときの進め方（小さく作って、動かして、広げる。AI に手伝ってもらうときの頼み方を含む）を、自分の言葉で言える

## 先に済ませておく回

- 教材2 第1回「この教材での AI の使い方」
- 教材2 第2回「じゃんけん・おみくじ」（乱数の種を固定する考え方を使います）
- 教材2 第9回「QR コード」（`qrcode` ライブラリを使います）
- 教材2 第13回「ホームページ」（HTML の組み立て、表とグラフの入れ方を使います）
- 教材2 第14回「Web アプリ」（Gradio で画面を付けます）
- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」

教材2 は、興味のある回を、好きな順に読める作りです。この回は、その**まとめ**です。使う道具には、その場で一言の説明を付け、どの回で習うかを書きます。教材2 の全部の回を読んでいなくても、読み進められます。

## この回で作るもの

作るのは、「学園祭の模擬店のアンケートを集計して、報告にまとめる」小さな作品です。段階を追って、次のように育てます。各段階の横に、使う道具を習った回を書きます。

1. 準備
2. アンケートの疑似データを作る（教材2 第2回「じゃんけん・おみくじ」の乱数の種、教材1 第1部 第11回「pandas」）
3. 集計する（教材1 第1部 第11回「pandas」、第8回「関数」）
4. グラフにする（教材1 第1部 第12回「グラフ」、教材2 第14回「Web アプリ」の、図を返す関数）
5. HTML の報告ページにする（教材2 第13回「ホームページ」、第9回「QR コード」）
6. 操作できる画面にする（教材2 第14回「Web アプリ」）
7. 自分で作品を作るときの進め方
8. 教材2 のふりかえり
9. 例題

この回に出てくる模擬店も、アンケートの回答も、すべて**架空**です（乱数で作ったので、結果に意味はありません）。上から順に動かすと、最後まで動きます。

## 準備

Gradio と、QR コードを作る `qrcode`、グラフで日本語を使うための `matplotlib-fontja` は、Colab には最初から入っていないので、入れます（`Requirement already satisfied ...` と出たら、入っていたということです）。自分のパソコンでは、`pip install gradio qrcode matplotlib-fontja pandas` と同じことです。`-q` は、表示を少なくする指定です。

```python
!pip install -q gradio qrcode matplotlib-fontja
```

読み込みます。`base64`、`html`、`io`、`sys` は、Python に最初から付いてくるものです（`base64`、`html`、`io` は、教材2 第13回「ホームページ」と同じ使い方です。`sys` は、いま Colab の中で動いているかを調べるのに使います）。

```python
import base64
import html
import io
import random
import sys
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja
import qrcode
import gradio as gr
from IPython.display import display, HTML

IN_COLAB = "google.colab" in sys.modules   # Colab の中なら True
print("Colab の中:", IN_COLAB)
```

アプリを起動して、あとで止めるための関数です。教材2 第14回「Web アプリ」で使ったものと同じです。`share=False` で、インターネットには公開しません。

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

## アンケートの疑似データを作る

まず、集計する材料を作ります。ふつうは、「アンケートの回答が、すでにある」ところです。ここでは、200 人分の回答を、乱数で作ります。`random.seed(0)` で乱数の出方を固定するので、何度動かしても同じデータになります（教材2 第2回「じゃんけん・おみくじ」）。

1 人の回答は、辞書にします（教材1 第1部 第5回「辞書と集合」）。「学年」「メニュー」「待ち時間」（分）「満足度」（1 が低い、5 が高い）の 4 つを持たせます。待ち時間が長いほど、満足度が下がりやすくなるように作ります。`for _ in range(200):` の `_` は、繰り返しの番号を使わないときに付ける名前です（教材1 第1部 第9回「ライブラリを使う」）。

```python
random.seed(0)

menus = ["たこ焼き", "焼きそば", "かき氷", "クレープ"]
base_wait = {"たこ焼き": 12, "焼きそば": 8, "かき氷": 5, "クレープ": 15}   # メニューごとの、だいたいの待ち時間

rows = []
for _ in range(200):
    menu = random.choice(menus)
    wait = base_wait[menu] + random.randint(-4, 10)
    if wait < 1:
        wait = 1
    score = 5 - wait // 6 + random.randint(-1, 1)    # 待つほど下がり、ばらつきも入れる
    if score < 1:
        score = 1
    if score > 5:
        score = 5
    rows.append({"学年": random.randint(1, 4), "メニュー": menu, "待ち時間": wait, "満足度": score})

df = pd.DataFrame(rows)
print(df.shape)
df.head()
```

教材1 第1部 第11回「pandas」では、辞書から表を作りました。`pd.DataFrame(辞書のリスト)` のように、辞書のリストを渡しても、辞書を 1 行ずつ並べた表ができます（キーが列の名前になります）。`df.shape` は、表の（行の数、列の数）です。200 行（200 人）、4 列です。

## 集計する

次に、メニューごとの人数と、満足度と待ち時間の平均を求める関数 `summarize` を書きます。この回では、この関数を、何度も使い回します。**部品を関数にしておく**と、あとで、別の使い方に、そのまま差し込めるからです（教材1 第1部 第8回「関数」）。

メニューを 1 つずつ取り出し（`for`）、その行だけを選び（`data[data["メニュー"] == menu]`）、人数と平均を計算して、辞書にして、リストに足します。最後に、リストを表にします。選んだ行が 0 件のメニューは飛ばします（`continue` は、その回の残りを飛ばして、次の繰り返しに進む書き方です。教材1 第1部 第7回「繰り返し」）。`round(数, 2)` は、小数第 2 位までに丸めます。

```python
def summarize(data):
    result_rows = []
    for menu in menus:
        part = data[data["メニュー"] == menu]
        if len(part) == 0:
            continue                      # 回答が 1 件もないメニューは飛ばす
        result_rows.append({
            "メニュー": menu,
            "人数": len(part),
            "満足度の平均": round(part["満足度"].mean(), 2),
            "待ち時間の平均（分）": round(part["待ち時間"].mean(), 1),
        })
    return pd.DataFrame(result_rows)

table = summarize(df)
table
```

メニューごとに、人数、満足度の平均、待ち時間の平均が出ました。かき氷は、待ち時間の平均が約 7 分で、満足度の平均が約 4.03 と一番高く、クレープは、待ち時間の平均が 18 分で、満足度の平均が約 2.52 と一番低くなっています。待ち時間が短いメニューほど、満足度が高い様子が見えます。ただし、これは、そうなるように作ったデータです。本物のアンケートなら、「待ち時間が原因で満足度が下がった」とまでは、これだけでは言えません（原因と結果を調べる方法は、教材6「因果推論」で扱います）。

### やってみよう

1. `summarize(df[df["学年"] == 1])` を動かして、1 年生だけの集計を見てみましょう
2. `summarize` の中の `"満足度の平均": ...` の行をまねて、`"満足度の最大": part["満足度"].max()` の行を足してみましょう（`summarize` を直したら、そのセルをもう一度実行します）

## グラフにする

集計の表を、棒グラフにする関数 `make_graph` を書きます。教材2 第14回「Web アプリ」の「グラフを返す」で見たように、**図（`fig`）を返す関数**にしておくと、あとで、報告ページにも、アプリの画面にも、そのまま使えます。`plt.close(fig)` は、図をノートブックに二重に出さないためです。

```python
def make_graph(summary, title="メニューごとの満足度（架空のデータ）"):
    fig, ax = plt.subplots(figsize=(5, 3))
    ax.bar(summary["メニュー"], summary["満足度の平均"])
    ax.set_ylim(0, 5)                       # 棒グラフは、0 から始める
    ax.set_ylabel("満足度の平均（1〜5）")
    ax.set_title(title)
    plt.close(fig)
    return fig

fig = make_graph(table)
fig
```

`ax.set_ylim(0, 5)` で、縦軸を 0 から 5（満足度の一番上）までにしています。棒グラフの縦軸が途中から始まると、差が実際より大きく見えてしまうからです。

### やってみよう

1. `ax.bar(...)` の `summary["満足度の平均"]` を、`summary["待ち時間の平均（分）"]` に変えて、待ち時間のグラフにしてみましょう（縦軸の範囲 `set_ylim(0, 5)` は、待ち時間では合わないので、消すか、`ax.set_ylim(0, 20)` にします。縦軸の名前の `set_ylabel` も直します）。`make_graph` は、このあとの報告ページと画面でも使うので、試したら、元に戻して、もう一度実行しておきます
2. `ax.bar(..., color="orange")` と書いて、棒の色を変えてみましょう

## HTML の報告ページにする

集計の表とグラフを、1 枚のページにまとめます。教材2 第13回「ホームページ」で見た方法の組み合わせです。

- 表は、`to_html` で HTML の `<table>` にします
- グラフは、画像を文字（base64）に直して、`<img>` に直接書きます。1 つのファイルで済みます
- 人が書く文字は、`html.escape` を通します
- 見た目は、`<style>` に書いた CSS で整えます

さらに、教材2 第9回「QR コード」の道具で、**ページの住所（架空）の QR コード**を、ページの最後に付けます。報告を紙に印刷しても、QR コードから、ページを開けるようにする、という想定です。住所は、`example.com`（説明のために使うことが決められている名前で、だれのページにもつながりません）の形にします。

まず、図と QR コードを、`<img>` のタグにする関数です。どちらも、画像をメモリの中に PNG で保存して、文字に直しています。

```python
def image_tag(image_bytes, alt):
    text = base64.b64encode(image_bytes).decode("ascii")
    return "<img alt='" + html.escape(alt) + "' src='data:image/png;base64," + text + "'>"

def fig_to_tag(fig, alt):
    buffer = io.BytesIO()
    fig.savefig(buffer, format="png", dpi=100, bbox_inches="tight")
    return image_tag(buffer.getvalue(), alt)

def qr_to_tag(text, alt):
    img = qrcode.make(text)
    buffer = io.BytesIO()
    img.save(buffer, format="PNG")
    return image_tag(buffer.getvalue(), alt)

test_tag = qr_to_tag("https://example.com/survey", "テスト用の QR コード")
print(test_tag[:60], "...")
```

`<img>` のタグの中に、`data:image/png;base64,` が見えていれば、成功です。

次に、ページ全体を作る関数です。表、グラフ、QR コードを、順に足します。

```python
report_css = """
body { font-family: sans-serif; max-width: 680px; margin: 2em auto; padding: 0 1em; color: #333333; }
h1 { color: #1a5fb4; border-bottom: 3px solid #1a5fb4; }
h2 { color: #1a5fb4; margin-top: 1.5em; }
table { border-collapse: collapse; }
th, td { border: 1px solid #cccccc; padding: 0.3em 0.8em; }
th { background-color: #e8eefc; }
img { max-width: 100%; }
footer { margin-top: 3em; font-size: 0.85em; color: #777777; }
"""

def make_report(data, title):
    summary = summarize(data)
    body = "<h1>" + html.escape(title) + "</h1>"
    body += "<p>回答は " + str(len(data)) + " 人分です。</p>"
    body += "<h2>メニューごとの集計</h2>" + summary.to_html(index=False, border=0)
    body += "<h2>グラフ</h2>" + fig_to_tag(make_graph(summary), "メニューごとの満足度の棒グラフ")
    body += "<h2>このページの住所</h2>" + qr_to_tag("https://example.com/survey", "このページの住所の QR コード")
    body += "<footer>データは、すべて架空のものです。</footer>"
    return (
        "<!DOCTYPE html><html lang='ja'><head><meta charset='utf-8'>"
        "<meta name='viewport' content='width=device-width, initial-scale=1'>"
        "<title>" + html.escape(title) + "</title>"
        "<style>" + report_css + "</style></head><body>" + body + "</body></html>"
    )

report = make_report(df, "学園祭の模擬店アンケート（架空）")
print(len(report), "文字のページができました")
```

ノートブックの中で、ページを表示して確かめます。

```python
display(HTML(report))
```

最後に、ファイルに保存します。ダウンロードして、ブラウザで開けば、ネットにつながっていなくても、ページが表示されます。

```python
with open("survey_report.html", "w", encoding="utf-8") as f:
    f.write(report)
print("survey_report.html に保存しました")
```

`make_report` は、集計の関数 `summarize` と、グラフの関数 `make_graph` を、呼び出しているだけです。データが変わっても、たとえば、1 年生だけの表にしても、`make_report(1 年生だけの表, "1 年生の報告")` と書くだけで、別の報告ページができます。

### やってみよう

1. `make_report(df[df["学年"] == 1], "1 年生だけの報告")` で、1 年生だけの報告ページを作って、`display(HTML(...))` で表示してみましょう
2. `report_css` の `#1a5fb4` を、別の色（たとえば `#b45f1a`）に変えて、ページを作り直してみましょう（`report_css` を直したら、そのセルと、その下の `display(HTML(report))` のセルを、順にもう一度実行します）

## 操作できる画面にする

報告ページは、「できあがったもの」を見せる形でした。今度は、**見る人が、条件を変えながら、自分で確かめられる**形にします。教材2 第14回「Web アプリ」の Gradio で、画面を付けます。

「メニュー」を選ぶ欄（`gr.Dropdown`）と、「待ち時間の上限」を選ぶスライダー（`gr.Slider`）を付けます。上限以下の待ち時間の人だけを集計します。

画面に付ける関数 `explore` は、ここまでに作った `summarize` と `make_graph` を呼ぶだけです。注意点が 2 つあります。

- スライダーの値は、`30.0` のような**小数で届く**ことがあります。待ち時間は整数として比べたいので、`int()` で整数にします
- 条件に合う回答が 0 件のこともあります。そのときは、グラフを作らずに、メッセージだけを返します（`gr.Plot` は、`None` を返すと、何も表示しません）

```python
def explore(menu, max_wait):
    max_wait = int(max_wait)                 # スライダーの値は小数で届くことがあるので、整数にする
    part = df[df["待ち時間"] <= max_wait]
    if menu != "全部":
        part = part[part["メニュー"] == menu]
    if len(part) == 0:
        return "<p>条件に合う回答がありません。</p>", None
    summary = summarize(part)
    message = "<p>" + str(len(part)) + " 人の回答です。</p>"
    return message + summary.to_html(index=False, border=0), make_graph(summary)

# 画面を使わずに、関数だけで確かめる
text, graph = explore("全部", 30)
print(text[:60])
text, graph = explore("クレープ", 5)
print(text, graph)
```

2 つ目の `explore("クレープ", 5)` は、待ち時間が 5 分以下のクレープの回答が無いので、メッセージと `None` が返ります。関数だけで動くことを確かめてから、画面を付けます。出力は、HTML の表を出す `gr.HTML` と、グラフを出す `gr.Plot` の 2 つで、関数が返す 2 つの値と、順に対応します。

```python
explore_app = gr.Interface(
    fn=explore,
    inputs=[
        gr.Dropdown(choices=["全部"] + menus, value="全部", label="メニュー"),
        gr.Slider(minimum=1, maximum=30, step=1, value=30, label="待ち時間の上限（分）"),
    ],
    outputs=[gr.HTML(label="集計"), gr.Plot(label="グラフ")],
    title="模擬店アンケートを見る（架空のデータ）",
)
start_app(explore_app)
```

セルの下に、画面が出ます（見た目や、ボタンの名前は、バージョンで変わることがあります）。メニューを選んだり、スライダーを動かしたりして、ボタンを押すと、表とグラフが変わります。待ち時間の上限を短くすると、満足度の平均が、どう変わるでしょうか。

ここまでで、1 つの作品が、**データ → 集計 → グラフ → ページ → 画面**と、段階ごとの関数でできました。後ろの段階は、前の段階の関数を呼んでいるだけなので、1 つの段階を直しても、ほかは、そのまま使えます。

### やってみよう

1. 画面のスライダーを動かして、「待ち時間の上限」を 10 分にしたときと、30 分にしたときで、メニューごとの人数がどう変わるかを見てみましょう（10 分にすると、表からクレープが消えます。なぜでしょうか）
2. `explore` の `part = df[df["待ち時間"] <= max_wait]` の `<=` を `>=` に変えて、「待ち時間の下限」の画面にするには、ほかにどこを直せばよいでしょうか。考えてから、AI にも聞いてみましょう

## 自分で作品を作るときの進め方

この回の作り方は、自分の作品を作るときにも、そのまま使えます。

- **作るものを、1 行で決める**：「アンケートを集計して、報告にまとめる」のように、入るもの（データ）と、出てくるもの（表、グラフ、ページ）を言葉にします
- **疑似データから始める**：本物のデータは、集めるのに手間がかかり、個人情報の心配もあります。まず、乱数で作った疑似データで、全体の流れを作ります（乱数の種は固定します）
- **小さく作って、毎回、動かす**：一度に全部を書かずに、「データ → 集計」までを作って動かし、次に「グラフ」を足して動かします。おかしくなったら、直前に足した部分だけを疑えばよいからです
- **段階ごとに、関数にする**：入るものと出てくるものを決めた関数にしておくと、あとで、報告ページにも画面にも、そのまま差し込めます
- **まず、画面なしで確かめる**：関数に値を渡して、`print` で確かめてから、画面を付けます。画面が動かないときに、関数の誤りか、画面の付け方の誤りかを、切り分けられます
- **公開する前に、確かめる**：個人情報が入っていないか、人の文章や画像を勝手に使っていないかを確かめます（教材2 第13回「ホームページ」、第14回「Web アプリ」の注意）

### AI に手伝ってもらうとき

AI に頼むときも、同じ考え方です。**一度に全部を頼まずに、段階ごとに頼みます**。頼み方は、教材2 第1回「この教材での AI の使い方」と、教材1 第1部 第14回「AI を先生として使いこなす」、第15回「AI と一緒に書く」で、詳しく扱っています。

頼み方の例を、1 つ見ます。次の文は、実行しません。最後の行の「リスト内包表記」は、`[x * 2 for x in numbers]` のような、リストを作る短い書き方です（教材1 第1部 第7回「繰り返し」で習いました）。1 行に詰めた書き方は、慣れないうちは読みにくいので、ここでは `for` と `append` で書いてもらうように頼んでいます。

```text
Python の初心者です。次の段階だけを作ってください。
- 作りたいもの：学園祭の模擬店アンケートの集計
- 今の状態：pandas の表 df（列は 学年・メニュー・待ち時間・満足度）が、すでにあります
- 今回やりたいこと：メニューごとに、人数と満足度の平均を求める関数
- 条件：for と if を使った、初心者向けの書き方で。コメントは日本語で。リスト内包表記は使わないでください
```

次の点を、心がけます。

- 目的、今あるもの、今回やりたいことを、分けて書く。条件（「習った書き方で」など）も付ける
- 返ってきたコードは、**そのまま貼らずに、読む**。分からない行は、「この行は何をしていますか」と聞く
- **小さく動かして、確かめる**。AI の答えは、もっともらしくまちがうことがある（教材2 第1回「この教材での AI の使い方」）
- エラーが出たら、エラーの文を、**そのまま**伝える
- 個人情報、パスワード、API キーは、AI に貼らない

## 教材2 のふりかえり

教材2 では、Python の使い道を、いろいろ試しました。この回で使ったのは、その一部です。

| 回 | 題材 | この回で使ったこと |
| --- | --- | --- |
| 第2回 | じゃんけん・おみくじ | 乱数の種を固定する |
| 第9回 | QR コード | ページの住所の QR コード |
| 第13回 | ホームページ | HTML の組み立て、表とグラフの入れ方 |
| 第14回 | Web アプリ | 関数に画面を付ける |

使わなかった回も、同じ形で、組み合わせられます。たとえば、次のような広げ方があります。

- 教材2 第5回「文章を自動で作る（マルコフ連鎖）」：集計の結果から、「満足度が一番高いのは、◯◯でした」のような文を、自動で作る
- 教材2 第10回「地図」：アンケートに出身地の質問を足して、回答した人の出身地を、地図の上に置く
- 教材2 第12回「Web から情報を集める」：集めた表を、`pandas` で整えて、集計する
- 教材2 第15回「チャットボット」：「満足度が一番高いメニューは？」に答える、案内のボットにする

作品の基本の形は、いつも同じです。**「材料を用意する → 加工する → 見せる」を、関数に分けて、小さく作って動かし、少しずつ広げる**。この形を覚えておけば、新しい題材でも、迷いにくくなります。

この先は、次の教材に進めます（どれも、教材1 第1部が済んでいれば読めます）。

- 教材3「AI と作る」：コーディングの AI に頼んで、自分のゲームを作って公開する
- 教材11「アンケートを分析する」：この回の題材を、きちんとした方法で分析する
- 教材4「機械学習」、教材8「データベースと SQL」など：興味のあるものを選ぶ

## 例題

この回で作った `df`、`summarize`、`make_graph`、`make_report`、`explore` を使います。上から順に動かしたあとで取り組んでください。

### 問1（コードを少し変える）

3 年生だけの回答に絞って（`df[df["学年"] == 3]`）、`summarize` で集計し、`make_graph` で、題名を「3 年生の満足度（架空のデータ）」にしたグラフを作って、表示してください。

詰まったら AI にこう聞いてみよう：「pandas の表から、ある列が特定の値の行だけを取り出す書き方を、短い例で教えてください。答えは言わずに、ヒントを 1 つだけください。」

```python
# ここに書いてみよう
```

### 問2（自分で書く）

`summarize` の結果の表から、**満足度の平均が一番高いメニューの名前**を返す関数 `best_menu(summary)` を作ってください。`best_menu(table)` を動かして、名前を確かめます。表の列は、`list(summary["メニュー"])` のようにすると、リストにできます。メニューの名前のリストと、満足度の平均のリストを `zip` で組にして、最大を探してください（教材1 第1部 第7回「繰り返し」の「変数を更新しながら繰り返す」と `zip` です）。

詰まったら AI にこう聞いてみよう：「名前のリストと点数のリストから、for 文と zip で、点数が最大の名前を探す書き方を、短い例で教えてください。答えは言わずに、ヒントを 1 つだけください。」

```python
# ここに書いてみよう
```

### 問3（自分で書く）

`explore` に、「学年」を選ぶ欄を足した関数 `explore2(menu, max_wait, grade)` と、それに画面を付けたアプリを作ってください。`grade` は、`"全部"`、`"1年"`、`"2年"`、`"3年"`、`"4年"` の文字で届くものとします。`"3年"` を数の `3` に直すには、辞書 `{"1年": 1, "2年": 2, "3年": 3, "4年": 4}` を使うと簡単です。画面の `inputs` には、リストの最後に `gr.Dropdown` を 1 つ足します。アプリを入れる変数は、`explore_app` とは別の名前（たとえば `explore2_app`）にします。

詰まったら AI にこう聞いてみよう：「Gradio の Interface で、入力の部品を 1 つ足すときに、関数の引数と inputs のリストを、どう対応させればよいですか。答えは言わずに、ヒントを 1 つだけください。」

```python
# ここに書いてみよう
```

## この回のポイント

- 作品は、「データ → 集計 → グラフ → ページ → 画面」のように、入るものと出てくるものを決めた関数に分けて作る。後ろの段階は、前の関数を呼ぶだけなので、1 つを直しても、ほかはそのまま使える
- 疑似データで流れを作り、小さく作って毎回動かす。画面は、関数だけで動くことを確かめてから付ける。スライダーの値は小数で届くことがあるので、`int()` で整数にする
- AI には、段階ごとに、目的と今あるものと条件を分けて頼む。返ってきたコードは読んで、小さく動かして確かめる。個人情報や API キーは貼らない

## 解答

### 問1の解答

```python
third = df[df["学年"] == 3]
summary_third = summarize(third)
print(len(third), "人")
make_graph(summary_third, "3 年生の満足度（架空のデータ）")
```

`df["学年"] == 3` は、各行が 3 年生かどうかを、`True` / `False` で並べたものです。それを `df[...]` に入れると、`True` の行だけが選ばれます（教材1 第1部 第11回「pandas」）。`make_graph` の 2 つ目の引数が、グラフの題名です。

### 問2の解答

```python
def best_menu(summary):
    names = list(summary["メニュー"])
    scores = list(summary["満足度の平均"])
    best_name = None
    best_score = 0
    for name, score in zip(names, scores):
        if score > best_score:
            best_score = score
            best_name = name
    return best_name

print(best_menu(table))
```

満足度の平均が一番高いメニューの名前が出ます。`best_score` を、見つけるたびに更新していく、最大を探す書き方です。この関数を、`make_report` の中で呼べば、ページに「満足度が一番高いのは、◯◯です」と書き足せます。

### 問3の解答

```python
grade_numbers = {"1年": 1, "2年": 2, "3年": 3, "4年": 4}

def explore2(menu, max_wait, grade):
    max_wait = int(max_wait)
    part = df[df["待ち時間"] <= max_wait]
    if menu != "全部":
        part = part[part["メニュー"] == menu]
    if grade != "全部":
        part = part[part["学年"] == grade_numbers[grade]]    # "3年" を 3 に直して比べる
    if len(part) == 0:
        return "<p>条件に合う回答がありません。</p>", None
    summary = summarize(part)
    message = "<p>" + str(len(part)) + " 人の回答です。</p>"
    return message + summary.to_html(index=False, border=0), make_graph(summary)

text, graph = explore2("全部", 30, "3年")
print(text[:30])

explore2_app = gr.Interface(
    fn=explore2,
    inputs=[
        gr.Dropdown(choices=["全部"] + menus, value="全部", label="メニュー"),
        gr.Slider(minimum=1, maximum=30, step=1, value=30, label="待ち時間の上限（分）"),
        gr.Dropdown(choices=["全部", "1年", "2年", "3年", "4年"], value="全部", label="学年"),
    ],
    outputs=[gr.HTML(label="集計"), gr.Plot(label="グラフ")],
    title="模擬店アンケートを見る（学年つき）",
)
start_app(explore2_app)
```

`inputs` のリストの部品は、関数の引数の順（`menu`、`max_wait`、`grade`）に並べます。順が違うと、値が別の引数に入ってしまいます。

## 後片づけ

起動したアプリを止めます。Colab の中では、画面を使い続けられるように、止めずに残します（Colab の接続が切れれば、アプリも終わります）。Colab 以外（自分のパソコンなど）では、動いたままにならないように、ここで止めます。Colab でも、止めたいときは、`stop_all_apps()` を実行します。

```python
if not IN_COLAB:
    stop_all_apps()
```

次の回：なし（教材2 はこれで終わりです。ほかの教材は、どれも 教材1 第1部 まで済んでいれば読めます。たとえば 教材3「AI と作る」や 教材11「アンケートを分析する」へ）
