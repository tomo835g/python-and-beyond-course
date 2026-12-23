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

# 教材2「Python の使い道」第13回　ホームページ

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/2_uses/13_homepage.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- Python で HTML の文字を組み立てて、ホームページ（Web ページ）を 1 枚作り、ファイルに保存できる
- CSS で、ページの見た目（色・文字・余白）を整えられる
- リストや辞書、pandas の表、グラフから、ページを自動で作れる。あわせて、公開するときの注意（個人情報・著作権）を説明できる

## 先に済ませておく回

- 教材2 第1回「この教材での AI の使い方」
- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」（`if` を使います）
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材2 第12回「Web から情報を集める」（HTML のタグを使います）

## この回で作るもの

第12回「Web から情報を集める」では、すでにある Web ページから情報を取り出しました。この回は、その反対です。**Python で、Web ページそのものを作ります**。HTML は、ただの文字なので、Python で文字を組み立てれば、ページになります。次の順に進みます。

1. 準備
2. いちばん小さなページ
3. ファイルに保存する
4. CSS で見た目を整える
5. データから、ページを自動で作る
6. pandas の表と、グラフを入れる
7. 実例：自己紹介と作品のページ
8. 公開のしかた
9. 公開するときの注意

ネットにつながっていなくても、上から順に動きます。この回に出てくる名前や作品は、すべて架空のものです。

## 準備

pandas は Colab に最初から入っていますが、グラフで日本語を使うための `matplotlib-fontja` は入っていないので、入れます（`Requirement already satisfied ...` と出たものは、入っていたということです）。自分のパソコンでは、`pip install pandas matplotlib-fontja` と同じことです。

```python
!pip install pandas matplotlib-fontja
```

読み込みます。`base64`、`html`、`io` は、Python に最初から付いてくるものです。使うときに説明します。

```python
import base64
import html
import io
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja
from IPython.display import display, HTML
```

## いちばん小さなページ

ページの正体は、第12回「Web から情報を集める」で見た通り、タグで印を付けた文字です。まず、いちばん小さなページを、文字列として書きます。

```python
page = """<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="utf-8">
  <title>はじめてのページ</title>
</head>
<body>
  <h1>はじめまして</h1>
  <p>Python で作ったページです。</p>
</body>
</html>
"""
print(page)
```

ページの決まった書き出しとして、次のものを覚えておけば足ります。

- `<!DOCTYPE html>`：「これは HTML です」という宣言
- `<meta charset="utf-8">`：文字コード（文字を、コンピュータの中の数に直す決まり）の指定。日本語が文字化けしないために書きます
- `<title>`：ブラウザのタブに出る題名
- `<body>`：画面に表示される中身

Colab の中で、ブラウザと同じ見た目を確かめるには、第12回「Web から情報を集める」で使った `display(HTML(...))` を使います。

```python
display(HTML(page))
```

文字列を、f 文字列（教材1 第1部 第3回「変数と型」で習った、`f"..."` の書き方）で組み立てれば、変数の中身をページに入れられます。

```python
name = "田中花子"
greeting = f"<h1>{name} のページ</h1>"
print(greeting)
display(HTML(greeting))
```

### やってみよう

1. `name` を自分の名前に変えて、もう一度実行してみましょう
2. `greeting` の `h1` を `h2` に変えると、見出しの大きさがどう変わるか、確かめましょう

## ファイルに保存する

ブラウザで開けるページにするには、文字列を、`.html` という名前のファイルに書き出します。ファイルの書き方は、教材1 第2部 第3回「ファイルの読み書き」で詳しく習いますが、ここでは、次の形を、そのまま使ってください。

```python
with open("hello.html", "w", encoding="utf-8") as f:
    f.write(page)
print("保存しました")
```

`open("hello.html", "w", encoding="utf-8")` は、`hello.html` という名前のファイルを、書き込み用（`"w"`）で開く、という意味です。`encoding="utf-8"` は、日本語を正しく保存するための指定で、HTML の `<meta charset="utf-8">` と、必ず合わせます。`with ... as f:` の中で `f.write(文字列)` と書くと、文字列がファイルに入り、終わると自動で閉じます。

Colab では、画面の左側のフォルダのアイコンを開くと、`hello.html` が現れます（見た目は変わることがあります）。**Colab の接続が切れると（ノートブックを閉じたときなど）、ファイルは消えます**。自分のパソコンへ持ち帰るには、次のコードを、新しいコードのセルに写して実行します（`google.colab` は Colab の中にしかないので、この教材では、実行しない形で見せています）。

```text
from google.colab import files
files.download("hello.html")
```

ダウンロードした `hello.html` を、パソコンで、ダブルクリックしたり、ブラウザにドラッグしたりして開けば、自分で作ったページが見えます。

同じ形で、何度も保存することになるので、関数にしておきます（教材1 第1部 第8回「関数」）。

```python
def save_page(filename, text):
    with open(filename, "w", encoding="utf-8") as f:
        f.write(text)
    print(filename, "に保存しました")

save_page("hello2.html", page)
```

### やってみよう

`page` の中の `<p>` の文を、好きな文に書き換えて、`save_page("hello3.html", page)` で保存してみましょう。左側のフォルダのアイコンから、ファイルができたか確かめます

## CSS で見た目を整える

ここまでのページは、白い背景に黒い文字だけで、素っ気ないものです。**CSS**（シーエスエス）は、ページの見た目を決める言葉です。HTML が「何が書いてあるか」を決め、CSS が「どう見えるか」を決める、と分けて考えます。第12回「Web から情報を集める」で出てきた「CSS セレクタ」の CSS も、同じものです。

CSS は、`<style>` というタグの中に、次の形で書きます。

```text
場所の名前 {
  項目: 値;
  項目: 値;
}
```

「場所の名前」には、`body` や `h1` のようなタグの名前を書きます。`{ }` の中に、「項目: 値;」を並べます。

**注意：CSS は `{ }` をたくさん使います。f 文字列の中でも `{ }` は特別な意味を持つので、CSS は、f の付かない、ふつうの文字列に書きます。**

```python
css = """
body {
  font-family: sans-serif;
  max-width: 640px;
  margin: 2em auto;
  padding: 0 1em;
  color: #333333;
  background-color: #fafafa;
}
h1 {
  color: #1a5fb4;
  border-bottom: 3px solid #1a5fb4;
}
"""
```

主な項目を、表にします。

| 項目 | 意味 | 値の例 |
| --- | --- | --- |
| `color` | 文字の色 | `#333333`、`red` |
| `background-color` | 背景の色 | `#fafafa` |
| `font-family` | 文字の種類 | `sans-serif`（ゴシック体） |
| `font-size` | 文字の大きさ | `18px`、`1.2em` |
| `margin` | 外側の余白 | `1em` |
| `padding` | 内側の余白 | `0 1em` |
| `max-width` | 幅の上限 | `640px` |
| `border` | 枠線 | `1px solid gray` |

`#1a5fb4` のような、`#` の後に続く 6 文字は、色の表し方で、赤・緑・青の強さを、16 進数（0 から 9 と a から f）で書いたものです。覚える必要はなく、「カラーピッカー」と検索すると、色を選べるページが見つかります。`red` のような、色の名前も使えます。

CSS を、ページの `<head>` に入れて、文字列を足し合わせます。文字列は、`+` でつなげられます。

```python
body_html = "<h1>はじめまして</h1><p>CSS で見た目を整えたページです。</p>"

styled_page = (
    "<!DOCTYPE html><html lang='ja'><head><meta charset='utf-8'>"
    "<title>CSS のページ</title>"
    "<style>" + css + "</style>"
    "</head><body>" + body_html + "</body></html>"
)
display(HTML(styled_page))
```

長い式は、全体を `( )` で囲むと、何行かに分けて書けます。`( )` の中で、`"..."` の文字列を `+` なしで隣に並べて書くと、それもつながって、1 つの文字列になります。また、HTML の `lang='ja'` のような属性の値は、`"` でも `'` でも囲めます。Python の文字列を `"` で囲んでいるので、中の HTML では `'` を使っています。

見出しが青くなり、下に線が引かれました。なお、Colab の中の表示は、ノートブック自身の見た目の影響を少し受けます。本当の見た目は、ファイルに保存して、ブラウザで開いたときに確かめます。

### やってみよう

1. `css` の `#1a5fb4` を、`red` や `#e66100` に変えて、見出しの色が変わることを確かめましょう（`css` のセルを実行したあと、`styled_page` を作るセルも、もう一度実行します）
2. `h1` の `{ }` の中に、`font-size: 40px;` を足してみましょう

## データから、ページを自動で作る

Python でページを作る一番の良さは、**データから、同じ形のものを、何個でも自動で作れる**ことです。作品の一覧を、辞書のリストで持ちます（教材1 第1部 第5回「辞書と集合」）。

```python
works = [
    {"title": "学内ニュース集計", "summary": "ニュースの見出しを集めて数える", "url": "https://example.com/news"},
    {"title": "気温グラフ", "summary": "気温の表からグラフを作る", "url": ""},
    {"title": "おみくじ", "summary": "ボタンを押すと運勢が出る"},
]
```

1 件分の HTML を作る関数を書きます。`<div class="card">` は、「ひとまとまりの枠」を作るタグです（`class` は、CSS で見た目を指定するときの目印です）。リンクがあるときだけ `<a>` を付けるので、`if` を使います（教材1 第1部 第6回「条件分岐」）。`.get("url")` は、キーがないときに `None` を返します（教材1 第1部 第5回「辞書と集合」）。`None` や空の文字列 `""` は、`if` の中では、「ない」として扱われます。

```python
def make_card(work):
    card = "<div class='card'>"
    card += "<h3>" + html.escape(work["title"]) + "</h3>"
    card += "<p>" + html.escape(work["summary"]) + "</p>"
    if work.get("url"):
        card += "<p><a href='" + html.escape(work["url"]) + "'>見てみる</a></p>"
    card += "</div>"
    return card

print(make_card(works[0]))
print(make_card(works[1]))
```

`card += ...` は、文字列の後ろに、文字を足していく書き方です（教材1 第1部 第3回「変数と型」で習った `+=` は、文字列にも使えます）。`html.escape` は、`<` や `&` のような、HTML で特別な意味を持つ文字を、無害な形に直す関数です。データの中に、たまたま `<` が入っていても、ページが崩れません。リンク先のアドレスも、`'` や `&` が入っていることがあるので、同じように通しておきます。人から集めた文章を、ページに載せるときには、特に大事です。

結果を見ると、1 件目には `<a>` のリンクがあり、2 件目（`url` が空の文字列）には、ありません。3 件目は、`url` のキー自体がありませんが、`.get` のおかげで、エラーにならずに動きます。

全部の作品を、`for` で順に処理して、1 つの文字列にまとめます（教材1 第1部 第7回「繰り返し」）。

```python
cards = ""
for work in works:
    cards += make_card(work)

card_css = """
.card { border: 1px solid #cccccc; border-radius: 8px; padding: 0.5em 1em; margin: 1em 0; background-color: white; }
.card h3 { margin: 0.3em 0; }
"""
works_page = "<style>" + card_css + "</style><h2>作品一覧</h2>" + cards
display(HTML(works_page))
```

`.card { ... }` のように、名前の前に `.` を付けると、「`class="card"` が付いたタグ」だけに、見た目を指定できます。

データを 1 件増やせば、ページの作品も 1 つ増えます。**ページの形（関数）とデータを分けておく**と、更新が楽になります。

### やってみよう

1. `works` に、自分の作品（なんでもよい）の辞書を 1 つ足して、`works` のセルを実行してから、`cards` を作るセルを、もう一度実行しましょう
2. `make_card` の中で、`<h3>` を `<h4>` に変えると、どう変わるか確かめましょう（`make_card` のセルのあと、`cards` を作るセルも、もう一度実行します）

## pandas の表と、グラフを入れる

pandas の表（DataFrame、教材1 第1部 第11回「pandas」）は、`to_html` というメソッドで、そのまま HTML の `<table>` にできます。第12回「Web から情報を集める」で、HTML の表を pandas にしたのと、逆の向きです。

```python
scores = pd.DataFrame({
    "名前": ["佐藤", "鈴木", "高橋"],
    "国語": [70, 85, 90],
    "数学": [80, 65, 95],
})
table_html = scores.to_html(index=False, border=0)
print(table_html[:200])
display(HTML(table_html))
```

`index=False` は、行の番号を出さない指定です。`border=0` は、枠線を付けない指定で、表の見た目は、CSS で整えるつもりのときに使います。

グラフも、ページに入れられます。グラフを画像のファイルとして保存して、ページから呼び出す方法もありますが、そうすると、画像のファイルも一緒に持ち歩かなければなりません。そこで、**画像を、文字に直して、HTML の中に直接書く**方法を使います。1 つのファイルで済みます。

```python
fig, ax = plt.subplots(figsize=(5, 3))
ax.bar(scores["名前"], scores["数学"])
ax.set_title("数学の点数（架空のデータ）")
ax.set_ylabel("点")

buffer = io.BytesIO()
fig.savefig(buffer, format="png", dpi=100, bbox_inches="tight")
plt.close(fig)

image_text = base64.b64encode(buffer.getvalue()).decode("ascii")
print(len(image_text), "文字")
print(image_text[:40], "...")
```

`io.BytesIO()` は、メモリの中に、ファイルのようなものを作る道具です。`fig.savefig` に、ファイルの名前の代わりに渡すと、画像がそこに入ります（教材1 第1部 第12回「グラフ」の `savefig` の、保存先を変えたものです）。`bbox_inches="tight"` は、グラフのまわりの余分な余白を切り詰める指定です。`base64.b64encode` は、画像のデータを、英数字と `+`、`/`、`=` の 65 種類の文字だけを使った文字の並び（base64）に直す関数で、`.decode("ascii")` で、ふつうの文字列にします。`plt.close(fig)` は、このグラフを閉じて、ノートブックの画面に出さないようにする指定です。

この文字を、`<img>` タグの `src` に、`data:image/png;base64,` に続けて書くと、画像として表示されます。

```python
img_tag = "<img alt='数学の点数の棒グラフ' src='data:image/png;base64," + image_text + "'>"
display(HTML(table_html + img_tag))
```

`alt` は、画像が見えない人（画面を読み上げるソフトを使う人など）や、画像が表示されないときのための、画像の説明です。**画像には、必ず `alt` を書きます。**

### やってみよう

1. `scores` の `数学` を、`国語` に変えて、グラフを作り直してみましょう
2. `scores.to_html(index=False, border=0)` の `index=False` を消して、表がどう変わるか確かめましょう

## 実例：自己紹介と作品のページ

ここまでの道具を、つなげます。自己紹介と、作品の一覧、成績の表とグラフを載せた、1 枚のページを、データから作ります。まず、ページに載せるデータを、ひとまとめにします。

```python
profile = {
    "name": "田中花子",
    "message": "データを使った調べものが好きです。このページは、Python で作りました。",
    "hobbies": ["散歩", "読書", "写真"],
}
```

ページ全体の CSS を、決めます。

```python
page_css = """
body { font-family: sans-serif; max-width: 680px; margin: 2em auto; padding: 0 1em; color: #333333; background-color: #fafafa; }
h1 { color: #1a5fb4; border-bottom: 3px solid #1a5fb4; }
h2 { color: #1a5fb4; margin-top: 1.5em; }
.card { border: 1px solid #cccccc; border-radius: 8px; padding: 0.5em 1em; margin: 1em 0; background-color: white; }
.card h3 { margin: 0.3em 0; }
table { border-collapse: collapse; }
th, td { border: 1px solid #cccccc; padding: 0.3em 0.8em; }
th { background-color: #e8eefc; }
img { max-width: 100%; }
footer { margin-top: 3em; font-size: 0.85em; color: #777777; }
"""
```

ページ全体を作る関数を書きます。自己紹介、趣味のリスト、作品の一覧、表、グラフを、順に足していきます。

```python
def make_homepage(profile, works, table_html, img_tag):
    body = "<h1>" + html.escape(profile["name"]) + " のホームページ</h1>"
    body += "<p>" + html.escape(profile["message"]) + "</p>"

    body += "<h2>趣味</h2><ul>"
    for hobby in profile["hobbies"]:
        body += "<li>" + html.escape(hobby) + "</li>"
    body += "</ul>"

    body += "<h2>作品一覧</h2>"
    for work in works:
        body += make_card(work)

    body += "<h2>成績の記録</h2>" + table_html + img_tag
    body += "<footer>データは、すべて架空のものです。</footer>"

    title = html.escape(profile["name"]) + " のホームページ"
    return (
        "<!DOCTYPE html><html lang='ja'><head><meta charset='utf-8'>"
        "<meta name='viewport' content='width=device-width, initial-scale=1'>"
        "<title>" + title + "</title>"
        "<style>" + page_css + "</style></head><body>" + body + "</body></html>"
    )

homepage = make_homepage(profile, works, table_html, img_tag)
print(len(homepage), "文字のページができました")
display(HTML(homepage))
```

`<meta name='viewport' ...>` は、スマートフォンの画面でも、見やすい大きさで表示するための指定です。`<footer>` は、ページの一番下に置く、補足のための場所を表すタグです。

最後に、ファイルに保存します。

```python
save_page("homepage.html", homepage)
```

左側のフォルダのアイコンに、`homepage.html` ができているはずです。ダウンロードして、ブラウザで開けば、1 つのファイルだけで、ページが表示されます。ネットにつながっていなくても、開けます。

プロフィールや作品のデータを書き換えて、もう一度、実行するだけで、別のページになります。授業の発表、サークルの紹介、旅行の記録など、同じ形で作れます。

## 公開のしかた

ファイルを作っただけでは、自分のパソコンの中にあるだけで、ほかの人は見られません。ほかの人に見てもらうには、**公開**（Web のサーバーに置く）が必要です。公開の方法は、いろいろあり、サービスの名前や画面、無料の範囲は、よく変わります。ここでは、**どんな種類があるか**だけを紹介します。具体的な手順は、そのときの公式の説明か、AI に聞いてください。

- **GitHub Pages**（ギットハブ・ページズ）：GitHub に、ページのファイルを置くと、Web ページとして公開できるサービス。この教材の置き場所の GitHub も、同じ仲間です。Git と GitHub は、教材13「Git と GitHub」で扱い、公開のしかたは、その第6回「ゲームやページを公開する」で扱います
- **ほかの、静的なページを置けるサービス**：ファイルを置くだけで公開できるものが、いくつもあります（「静的サイト　無料　公開」などで検索）
- **大学や学校のサービス**：学生が使える公開の場所を、用意している場合があります。使えるか、決まりがあるかは、所属先の案内で確かめます

どの方法でも、大まかな流れは、同じです。

1. 公開するファイルを、ひとまとめにする（`index.html` という名前が、最初に開かれるページの名前として、よく使われます）
2. サービスに、ファイルを置く（アップロードする）
3. 発行されたアドレス（URL）を開いて、自分の目で確かめる
4. 直したくなったら、ファイルを置き直す

**公開すると、世界中の誰でも、そのページを見られます。**手順を覚えるより前に、次の「公開するときの注意」を、必ず読んでください。

## 公開するときの注意

公開したものは、いったん広まると、あとから消すのが、とても難しくなります。**公開する前に**、次のことを確かめます。

- **個人情報を載せない**：自分や、ほかの人の、本名、住所、電話番号、メールアドレス、学籍番号、顔が分かる写真、所属が分かる情報などは、公開しません。写真に、背景の看板や制服が写っていて、場所が分かってしまうこともあります。ほかの人が写っているなら、その人の許しが必要です。載せるかどうか迷う情報は、載せないのが、安全です
- **ひみつの情報を載せない**：パスワード、API の鍵、ログインの情報は、ページにも、コードにも、書きません。ノートブックを共有するときも、同じです
- **著作権を守る**：他人が作った文章、写真、イラスト、グラフ、音楽を、勝手に載せません。ネットで見つけた画像は、「誰でも使える」わけではありません。自分で作ったものを使うか、使ってよいと書かれたもの（利用の条件が書かれたもの）を、条件を守って使います。条件には、「出典を書く」「作者の名前を書く」といったものがよくあります。AI が作った文章や画像も、元になったものの権利や、サービスの利用規約に、注意が必要です
- **ほかの人の作品や発言を、勝手に載せない**：友達の作品、授業の資料、先生の話は、本人や先生に確かめてから、載せます。授業の課題や、成績の情報も、むやみに公開しません
- **公開したくなくなったときのことを考える**：ページを消しても、検索サービスや、ほかの人の保存に、残ることがあります
- **公開してよいか迷ったら、先生や、大学の相談窓口に聞く**：大学や仕事の名前で公開するページは、所属先の決まりがあることがあります

この回に出てくるページは、架空のデータと、自分で作ったグラフだけでできているので、個人情報や著作権の心配は、ほとんどありません。自分のページを作るときは、このリストを、1 つずつ確かめてから、公開してください。AI に、「このページを公開する前に、確かめるべきことを教えて」と聞くのも、役に立ちます。ただし、AI も間違えます。最終的に判断するのは、自分です。

## 例題

### 問1（コードを少し変える）

次の `page_q1` を、`display(HTML(...))` で表示し、`<h1>` の文字を自分の名前に、`<p>` の文を、好きな文に変えましょう。そのあと、`save_page("q1.html", page_q1)` で保存しましょう。

```python
page_q1 = "<h1>私のページ</h1><p>ここに文を書きます。</p>"
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、Python の文字列で作った HTML を、Colab の中で表示する方法のヒントを 1 つだけください。」

```python
# ここに書いてみよう
```

### 問2（コードを少し変える）

次の CSS を使って、見出しの文字の色を緑に、背景の色を薄い黄色にしましょう。`h1` の `color` と、`body` の `background-color` を書き換えます。

```python
css_q2 = """
body { background-color: white; }
h1 { color: black; }
"""
body_q2 = "<h1>CSS の練習</h1><p>色が変わるか、確かめます。</p>"
display(HTML("<style>" + css_q2 + "</style>" + body_q2))
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、CSS で、文字の色と背景の色を指定する書き方のヒントを 1 つだけください。」

```python
# ここに書いてみよう
```

### 問3（自分で書く）

次のリスト `books` から、`<ul>` と `<li>` で、本の題名の箇条書きを作って、表示しましょう。題名は、`html.escape` を通してから使います。

```python
books = ["Python 入門", "データ分析の基本", "ゼロからのプログラミング"]
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、for の中で、文字列に `<li>` を足していく書き方のヒントを、1 つだけください。」

```python
# ここに書いてみよう
```

### 問4（自分で書く）

次の DataFrame `sales` から、表（`to_html`）と、売上の棒グラフを、1 つの HTML にして表示し、`sales.html` として保存しましょう。グラフは、`base64` で、HTML に直接入れます。`alt` を付けるのを、忘れないでください。

```python
sales = pd.DataFrame({
    "店": ["駅前", "大学前", "公園前"],
    "売上": [120, 95, 70],
})
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、matplotlib のグラフを、base64 の文字にして、HTML の img タグに入れる手順を、ヒントとして 1 つだけください。」

```python
# ここに書いてみよう
```

## この回のポイント

- ページは、タグで印を付けた文字なので、Python で文字列を組み立てて、`open(..., encoding="utf-8")` で `.html` に保存すれば作れる。見た目は CSS（`<style>`）で整える。CSS の `{ }` は、f 文字列の中に書かない
- データ（辞書のリスト、pandas の表、グラフ）と、ページの形（関数）を分けると、データを増やすだけで、ページが自動で増える。`html.escape` で、特別な文字を無害にする
- 公開する前に、個人情報・ひみつの情報・著作権を、1 つずつ確かめる。公開サービスの手順は変わるので、そのときの説明か AI で調べる

## 解答

### 問1の解答

```python
page_q1 = "<h1>田中花子のページ</h1><p>Python でページを作りました。</p>"
display(HTML(page_q1))
save_page("q1.html", page_q1)
```

文字列の中の、タグの間の文字を書き換えれば、表示も変わります。`save_page` は、この回の前の方で作った関数です。

### 問2の解答

```python
css_q2 = """
body { background-color: #fffbe0; }
h1 { color: green; }
"""
body_q2 = "<h1>CSS の練習</h1><p>色が変わるか、確かめます。</p>"
display(HTML("<style>" + css_q2 + "</style>" + body_q2))
```

背景は `#fffbe0` のような薄い黄色、文字は `green` にしました。色は、好みで選んで構いません。

### 問3の解答

```python
list_html = "<ul>"
for book in books:
    list_html += "<li>" + html.escape(book) + "</li>"
list_html += "</ul>"
print(list_html)
display(HTML(list_html))
```

`"<ul>"` で始めて、`for` で `<li>` を足し、最後に `"</ul>"` で閉じます。`print` では、`<ul><li>Python 入門</li><li>データ分析の基本</li><li>ゼロからのプログラミング</li></ul>` と表示されます。

### 問4の解答

```python
sales_table = sales.to_html(index=False, border=0)

fig, ax = plt.subplots(figsize=(5, 3))
ax.bar(sales["店"], sales["売上"])
ax.set_title("店ごとの売上（架空のデータ）")
buffer = io.BytesIO()
fig.savefig(buffer, format="png", dpi=100, bbox_inches="tight")
plt.close(fig)

sales_image = base64.b64encode(buffer.getvalue()).decode("ascii")
sales_img_tag = "<img alt='店ごとの売上の棒グラフ' src='data:image/png;base64," + sales_image + "'>"

sales_page = (
    "<!DOCTYPE html><html lang='ja'><head><meta charset='utf-8'>"
    "<title>売上</title></head><body><h1>売上</h1>"
    + sales_table + sales_img_tag + "</body></html>"
)
display(HTML(sales_page))
save_page("sales.html", sales_page)
```

「表の HTML」「画像のタグ」「ページ全体」と、順に作ります。実例のときと、同じ流れです。

次の回：第14回「Web アプリ」
