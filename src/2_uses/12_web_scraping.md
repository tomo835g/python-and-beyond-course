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

# 教材2「Python の使い道」第12回　Web から情報を集める

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/2_uses/12_web_scraping.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- Web ページが、HTML という「タグで印を付けた文章」であることが分かり、BeautifulSoup で見出し・リンク・表を取り出せる
- 表の形の HTML を `pandas.read_html` で DataFrame にし、JSON という形式のデータ（API の返事）を Python のリストや辞書として読める
- 集めたデータをグラフや CSV にできる。あわせて、Web から情報を集めるときに守ること（利用規約・`robots.txt`・アクセスの間隔・個人情報・著作権）を説明できる

## 先に済ませておく回

- 教材2 第1回「この教材での AI の使い方」
- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」（`timeout=10` のような `名前=値` の渡し方（キーワード引数）を使います）
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材1 第1部 第13回「エラーの読み方と直し方」（`try` / `except` を使います）

## この回で作るもの

ニュースの一覧、天気の表、お店の商品一覧。Web ページには、役に立つ情報がたくさん載っています。それを 1 件ずつ手で写すのは大変ですが、Python なら、決まった形の情報を、まとめて取り出せます。この回では、次の順に進みます。

1. 準備
2. Web ページは、HTML という文字
3. BeautifulSoup で、見出しとリンクを取り出す
4. 表を取り出す
5. JSON：プログラム向けのデータ
6. 実例：気温の表を集めて、グラフと CSV にする
7. 守ること
8. 注意すること

練習に使う HTML や JSON は、すべて**ノートの中に文字列として書いた架空のもの**です。インターネットにつながっていなくても、上から順に動きます。本物のサイトにつなぐ例は、`example.com` だけです（動かなくても、先へ進めるように書いてあります）。

## 準備

必要なライブラリを入れます。Colab には、最初から入っているものもあります（`Requirement already satisfied ...` と出れば、入っていたということです）。自分のパソコンでは、`pip install beautifulsoup4 lxml requests matplotlib-fontja` と同じことです。

- `beautifulsoup4`：HTML から、欲しい部分を取り出す（`import` するときの名前は `bs4`）
- `lxml`：HTML を読み取る道具（`pandas.read_html` が中で使う）
- `requests`：Web ページを取ってくる
- `matplotlib-fontja`：グラフで日本語を使う

```python
!pip install beautifulsoup4 lxml requests matplotlib-fontja
```

読み込みます。`json` と `io` は、Python に最初から付いてくるものです。

```python
import io
import json
import requests
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja
from bs4 import BeautifulSoup
```

## Web ページは、HTML という文字

ブラウザで見ているページの正体は、**HTML**（エイチティーエムエル）という、ただの文字の並びです。ブラウザが、その文字を読んで、見出しを大きくしたり、リンクを青くしたりして、見やすい形に直して表示しています。

HTML では、**タグ**という印で、文字のまとまりが何なのかを示します。`<h1>` から `</h1>` までが「大見出し」、`<p>` から `</p>` までが「段落」、というように、開始のタグと終了のタグ（`/` が付く）で、中身を挟みます。タグには、`href="..."` のような、**属性**（追加の情報）が付くことがあります。

小さな HTML を、文字列として書いてみます。3 つのクォート（`"""`）で囲むと、何行にもわたる文字列が書けます。

```python
html = """
<html>
  <head><title>学内ニュース（練習用）</title></head>
  <body>
    <h1>学内ニュース</h1>
    <p class="lead">今週のお知らせです。</p>
    <ul>
      <li><a href="/news/1">図書館の開館時間が変わります</a></li>
      <li><a href="/news/2">学食の新メニュー</a></li>
      <li><a href="https://example.com/event">公開講座のご案内</a></li>
    </ul>
  </body>
</html>
"""
print(html)
```

ブラウザなら、見出しや箇条書きの形で表示される内容が、実際にはこのような文字です。Colab でも、次のようにすれば、ブラウザと同じ見た目で確かめられます（`display` と `HTML` は、ノートブックで使える表示の道具です）。

```python
from IPython.display import display, HTML
display(HTML(html))
```

自分が普段見ているページの HTML を見るには、ブラウザでページを右クリックして「ページのソースを表示」（名前は、ブラウザによって違います）を選びます。

### Web ページを取ってくる：requests

本物の Web ページの HTML は、`requests.get(アドレス)` で取ってきます。次のコードは、`example.com`（説明の例に使うために用意されている、だれでもつないでよいサイト）につなぎます。インターネットにつながっていないと失敗するので、教材1 第1部 第13回「エラーの読み方と直し方」の `try` / `except` で、失敗しても先へ進める形にしてあります。

```python
try:
    response = requests.get("https://example.com", timeout=10)
    print("状態コード:", response.status_code)
    print(response.text[:100])
except requests.RequestException:
    print("つながりませんでした。この先は、ノートの中の文字列で進めるので、困りません。")
```

`timeout=10` は、「10 秒待っても返事がなければ諦める」という指定です。`status_code`（状態コード）は、サーバーからの返事の種類を表す数で、`200` は「うまくいった」、`404` は「そのページは無い」という意味です。つながったときは、`<!doctype html>` で始まる HTML が見えるはずです。

## BeautifulSoup で、見出しとリンクを取り出す

HTML は、文字列として見ると、ただ長いだけです。`BeautifulSoup` に渡すと、タグの構造を理解して、「`h1` はどれ」「リンクを全部」といった問い合わせに答えてくれます。

```python
soup = BeautifulSoup(html, "html.parser")
print(soup.title.get_text())
print(soup.h1.get_text())
```

`"html.parser"` は、HTML を読み取る方法の指定で、Python に付いてくる道具の名前です。`soup.h1` は、最初の `<h1>` タグです。`.get_text()` で、タグの中の文字だけを取り出します。

複数あるタグは、`find_all` で全部、リストとして取り出します。

```python
links = soup.find_all("a")
print(len(links), "個のリンク")
for link in links:
    print(link.get_text(), "→", link["href"])
```

リンク先のアドレスは、属性なので、辞書のように `link["href"]` で取り出します（教材1 第1部 第5回「辞書と集合」の書き方と同じです）。属性がないタグに `["href"]` と書くとエラーになります。ないかもしれないときは、`link.get("href")` と書くと、ないときは `None` が返ります。

`class` のような属性で絞ることもできます。もっと細かく指定したいときは、`select` を使います。`select` には、Web ページの見た目を決める CSS という言葉で、場所を指す書き方（CSS セレクタ）を書きます。`"ul li a"` は、「`ul` の中の `li` の中の `a`」という意味です。

```python
print(soup.find("p", class_="lead").get_text())

for link in soup.select("ul li a"):
    print(link.get_text())
```

`class` は、Python では、クラス（教材1 第2部 第5回「クラス」）を作るための特別な言葉で、名前としては使えないので、`class_` と、最後に `_` を付けます。

リンクの先が `/news/1` のように `/` で始まっているものは、「同じサイトの中のページ」を表す、短い書き方です。完全なアドレスにするには、サイトの名前を前に付けます。`urljoin` という道具が、これをやってくれます。

```python
from urllib.parse import urljoin

base = "https://example.com"
for link in links:
    print(urljoin(base, link["href"]))
```

`https://` で始まるものは、そのまま返ります。

### やってみよう

1. `soup.find_all("li")` で、`li` を全部取り出して、`get_text()` を表示してみましょう
2. `html` の中の、お知らせを 1 つ増やして（`<li><a href="/news/3">...</a></li>` を足す）、リンクの数が変わることを確かめましょう

## 表を取り出す

Web ページの表は、`<table>` というタグで書かれています。1 行が `<tr>`、見出しのマスが `<th>`、ふつうのマスが `<td>` です。架空の気温の表を使います。

```python
table_html = """
<table id="temperature">
  <tr><th>日付</th><th>最高気温</th><th>最低気温</th><th>降水量</th></tr>
  <tr><td>12/1</td><td>14.2</td><td>6.1</td><td>0.0</td></tr>
  <tr><td>12/2</td><td>12.8</td><td>5.4</td><td>3.5</td></tr>
  <tr><td>12/3</td><td>9.6</td><td>4.0</td><td>12.0</td></tr>
  <tr><td>12/4</td><td>11.3</td><td>3.2</td><td>0.0</td></tr>
  <tr><td>12/5</td><td>15.0</td><td>7.7</td><td>0.0</td></tr>
  <tr><td>12/6</td><td>13.5</td><td>8.3</td><td>1.5</td></tr>
</table>
"""
```

まず、BeautifulSoup で、行ごとにたどってみます。1 行の中のマスを、リストにして、それを行の数だけ集めます。

```python
soup = BeautifulSoup(table_html, "html.parser")

rows = []
for tr in soup.find_all("tr"):
    cells = []
    for cell in tr.find_all(["th", "td"]):
        cells.append(cell.get_text())
    rows.append(cells)

print(rows[0])
print(rows[1])
print(len(rows), "行")
```

`find_all(["th", "td"])` のように、リストで渡すと、どちらかに当てはまるタグを全部取り出します。最初の行は見出し、残りがデータです。これを、pandas の DataFrame にします（教材1 第1部 第11回「pandas」）。

```python
df = pd.DataFrame(rows[1:], columns=rows[0])
print(df)
print(df.dtypes)
```

`rows[1:]` は、先頭を除いた残りです（教材1 第1部 第4回「リストとタプル」のスライス）。`dtypes` を見ると、全部、文字の型です（pandas のバージョンにより、`object` または `str` と表示されます）。HTML から取り出したものは、数字に見えても文字なので、計算するときは、数に直す必要があります。

```python
df["最高気温"] = df["最高気温"].astype(float)
df["最低気温"] = df["最低気温"].astype(float)
df["降水量"] = df["降水量"].astype(float)
print(df["最高気温"].mean())
```

`.astype(float)` は、列の中身を、まとめて float（小数）に変えるメソッドです。教材1 第1部 第3回「変数と型」の `float()` を、列の全部にするものです。

表の形の HTML なら、もっと簡単な方法があります。`pandas.read_html` は、HTML の中の `<table>` を全部探して、DataFrame のリストにして返します。HTML の文字列は、`io.StringIO` で包んでから渡します（`io.StringIO` は、文字列をファイルのように見せる道具です。今の pandas では、そう書くよう決められています）。数字は、最初から数として読み取ってくれます。

```python
tables = pd.read_html(io.StringIO(table_html))
print(len(tables), "個の表")
df2 = tables[0]
print(df2)
print(df2.dtypes)
```

BeautifulSoup で組み立てたものと、同じ表になっています。ページに表がたくさんあるときは、リストの何番目かを選びます。本物のページでは、`pd.read_html("https://...")` と、アドレスを直接渡すこともできます。これも、そのサイトにアクセスすることになるので、あとの「守ること」が当てはまります。

### やってみよう

1. `df2["降水量"].sum()` で、降水量の合計を調べましょう
2. `df2[df2["降水量"] > 0]` で、雨が降った日だけを取り出しましょう（条件で絞る書き方は、教材1 第1部 第11回「pandas」）

## JSON：プログラム向けのデータ

Web には、人が読むページの他に、**プログラムが読むためのデータ**を返してくれる入り口があります。これを **API**（エーピーアイ）といいます。天気、地図、ニュース、図書館の蔵書など、多くのサービスが提供しています。API の返事は、よく **JSON**（ジェイソン）という形式で書かれています。

JSON は、Python のリストと辞書とほとんど同じ書き方の文字列です。架空の、図書館の蔵書検索の返事を書いてみます。

```python
json_text = """
{
  "query": "python",
  "total": 3,
  "items": [
    {"title": "Python 入門", "year": 2021, "available": true},
    {"title": "データ分析の基本", "year": 2019, "available": false},
    {"title": "ゼロからのプログラミング", "year": 2023, "available": true}
  ]
}
"""
```

`json.loads` で、文字列から、Python の辞書やリストに直します（`loads` は「文字列を読み込む」、の意味です）。

```python
data = json.loads(json_text)
print(type(data))
print(data["query"], data["total"])
print(data["items"][0])
```

辞書の中に、リストがあり、そのリストの中に、また辞書がある、という入れ子になっています。教材1 第1部 第5回「辞書と集合」の書き方で、1 段ずつたどれます。JSON の `true` と `false` は、Python では `True` と `False` に、`null` は `None` になります。

```python
for item in data["items"]:
    if item["available"]:
        print(f"{item['title']}（{item['year']} 年）は貸出できます")
```

f 文字列（教材1 第1部 第3回「変数と型」）の `{}` の中でキーを書くときは、外側の `"` と区別するために、`'` を使います。辞書のリストは、そのまま DataFrame にできます。

```python
books = pd.DataFrame(data["items"])
print(books)
print(books["year"].max())
```

本物の API につなぐときは、`requests.get(アドレス)` の返事に、`.json()` を付けると、`json.loads` した結果が、直接手に入ります（例：`data = requests.get(アドレス).json()`）。API ごとに、使い方（アドレスの作り方、登録が要るか、1 日に何回まで使えるか）が決まっているので、必ず、そのサービスの説明書を読みます。

### やってみよう

1. `json_text` の `items` に、本をもう 1 冊足して（`,` を忘れずに）、`books` の行数が増えることを確かめましょう
2. `books[books["available"]]` で、貸出できる本だけを取り出しましょう

## 実例：気温の表を集めて、グラフと CSV にする

ここまでの道具を、つなげてみます。ある気象の記録のページに、日ごとの気温の表があるとします（ここでは、ノートの中に書いた、架空の 10 日分です）。表を取り出して、グラフにして、CSV に保存します。

```python
weather_html = """
<html><body>
<h2>観測記録（架空・12 月上旬）</h2>
<table>
  <tr><th>日付</th><th>最高気温</th><th>最低気温</th><th>降水量</th></tr>
  <tr><td>12/1</td><td>14.2</td><td>6.1</td><td>0.0</td></tr>
  <tr><td>12/2</td><td>12.8</td><td>5.4</td><td>3.5</td></tr>
  <tr><td>12/3</td><td>9.6</td><td>4.0</td><td>12.0</td></tr>
  <tr><td>12/4</td><td>11.3</td><td>3.2</td><td>0.0</td></tr>
  <tr><td>12/5</td><td>15.0</td><td>7.7</td><td>0.0</td></tr>
  <tr><td>12/6</td><td>13.5</td><td>8.3</td><td>1.5</td></tr>
  <tr><td>12/7</td><td>8.4</td><td>2.1</td><td>6.0</td></tr>
  <tr><td>12/8</td><td>7.2</td><td>0.5</td><td>0.0</td></tr>
  <tr><td>12/9</td><td>10.1</td><td>1.8</td><td>0.0</td></tr>
  <tr><td>12/10</td><td>12.6</td><td>4.9</td><td>0.0</td></tr>
</table>
</body></html>
"""

weather = pd.read_html(io.StringIO(weather_html))[0]
weather["気温差"] = weather["最高気温"] - weather["最低気温"]
print(weather)
```

新しい列を足して、1 日の中の気温の差も出しました。グラフにします。

```python
plt.plot(weather["日付"], weather["最高気温"], marker="o", label="最高気温")
plt.plot(weather["日付"], weather["最低気温"], marker="o", label="最低気温")
plt.title("日ごとの気温（架空のデータ）")
plt.xlabel("日付")
plt.ylabel("気温（℃）")
plt.legend()
plt.grid(True)
plt.show()
```

日付は文字なので、横軸には、並べた順に並びます。次に、いちばん寒かった日、雨が降った日の数を調べて、CSV に保存します。

```python
coldest = weather.loc[weather["最低気温"].idxmin()]
print("いちばん寒かった日:", coldest["日付"], coldest["最低気温"], "℃")
print("雨が降った日の数:", (weather["降水量"] > 0).sum(), "日")

weather.to_csv("weather_sample.csv", index=False)
print(pd.read_csv("weather_sample.csv").head(3))
```

`idxmin()` は、最小の値がある行の番号（表の左端に出ている 0、1、2、… の番号）を返します。`weather.loc[番号]` は、その番号の行を取り出す書き方です。`.sum()` は、`True` を 1、`False` を 0 として数えるので、条件に合う行の数が出ます。`index=False` は、行の番号を保存しないという指定です。CSV に保存すれば、Excel などの別の道具でも、あとから開けます（Colab では、画面の左側のファイルの一覧に、`weather_sample.csv` が現れます。見た目は変わることがあります）。

ここでは、1 つのページを、1 回だけ取り込みました。実際には、毎日ページを取りに行って、足し続けるなど、使い道が広がります。そのときは、次の「守ること」が、大事になります。

## 守ること

Web から情報を集めるプログラムは、書くのは簡単ですが、**相手のサイトに迷惑をかけたり、決まりを破ったりしやすい**ものです。本物のサイトに使う前に、次のことを必ず確認します。

- **利用規約を読む**：サイトによっては、プログラムでの自動の取得を禁止しています。禁止されていたら、やりません。API が用意されているなら、そちらを使います
- **`robots.txt` を見る**：多くのサイトは、`https://サイトの名前/robots.txt` に、「ここは自動で集めないでください」という案内を置いています。ブラウザでアドレスを開けば読めます。`robots.txt` は法律そのものではなく、サイトからのお願いですが、守るのが当たり前の決まりごとになっています。案内に従います。また、`robots.txt` で禁止されていなくても、利用規約で禁止されていれば、やりません
- **アクセスの間隔をあける**：プログラムは、人間より、はるかに速く、何度でもアクセスできます。短い間に何百回も取りにいくと、相手のサーバーに負担がかかり、仕事の邪魔になります（相手によっては、業務を妨げたとして、問題になることもあります）。1 回ごとに `time.sleep(秒数)`（使い方は、すぐ下で見ます）で数秒以上待ち、必要なものだけを、少ない回数で取ります。同じページを何度も取りなおさず、1 回取ったら、手元に保存して使います
- **個人情報を集めない・広めない**：名前、顔写真、連絡先、住所など、個人が分かる情報は、公開されていても、集めて並べると、本人の迷惑になることがあります。集める必要があるか、まず考えます
- **著作権を守る**：Web ページの文章、写真、グラフは、書いた人のものです。勉強のために、集めたものを自分で分析することは、日本の著作権法では、多くの場合認められています。しかし、集めた文章や写真を、そのまま公開したり、配ったりするのは別の話で、ふつうは許されません。出典を書く、ルールを確かめる、など、きちんと扱います
- **ログインが必要なページ・有料のものは、勝手に集めない**：見られる人が決まっているものは、決まりに従います

次のコードは、実行しないでください（実行しない例として、`text` で書いています）。アクセスの間隔をあける、典型的な書き方です。

```text
import time

for page in range(1, 4):
    response = requests.get(f"https://example.com/list?page={page}", timeout=10)
    # ここで、ページから必要な情報を取り出す
    time.sleep(3)   # 3 秒待ってから、次のページへ
```

`time` は、Python に付いてくるライブラリで、`time.sleep(3)` は、3 秒、止まります。迷ったら、AI にも「この使い方は、利用規約や `robots.txt` の点で大丈夫か、確認すべきことを教えて」と聞いてみましょう。ただし、AI も間違えます。最終的に確かめるのは、サイトの利用規約です。

## 注意すること

- ページの作りが変わると、動かなくなります。タグの名前や順番は、サイトの運営者が、予告なく変えることがあります。取り出した結果が、空だったり、思った形でなかったりしたら、`print` で確かめます
- 取り出した文字には、余分な空白や改行が混ざることがあります。`.get_text(strip=True)` や、文字列の `.strip()` で取り除けます
- ページの中身が、ブラウザで開いたあとに、プログラムで書き足されるサイトでは、`requests` で取った HTML に、欲しい情報が入っていません。その場合は、API が別にないか、調べます
- 集めたデータの正しさは、元のサイトの正しさ次第です。出どころが分からない情報を、そのまま使わないようにします
- ここに出てきたデータは、すべて架空のものです

## 例題

### 問1（コードを少し変える）

次の HTML から、`<h2>` の見出しを、全部取り出して、1 行ずつ表示してください。

```python
q1_html = """
<h2>はじめに</h2>
<p>ここは説明です。</p>
<h2>使い方</h2>
<p>ここも説明です。</p>
<h2>おわりに</h2>
"""
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、BeautifulSoup で、同じ名前のタグを全部取り出す方法のヒントを 1 つだけください。」

```python
# ここに書いてみよう
```

### 問2（コードを少し変える）

次の表の HTML を、`pd.read_html` で DataFrame にして、「点数」の平均を出してください。

```python
q2_html = """
<table>
  <tr><th>名前</th><th>点数</th></tr>
  <tr><td>あ</td><td>70</td></tr>
  <tr><td>い</td><td>85</td></tr>
  <tr><td>う</td><td>90</td></tr>
</table>
"""
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、`pd.read_html` に HTML の文字列を渡すときの注意を、ヒントとして 1 つだけください。」

```python
# ここに書いてみよう
```

### 問3（自分で書く）

次の HTML から、リンクの「文字」と「アドレス」の組を取り出して、辞書（文字がキー、アドレスが値）に入れてください。

```python
q3_html = """
<p><a href="https://example.com/a">Aのページ</a></p>
<p><a href="https://example.com/b">Bのページ</a></p>
<p><a href="https://example.com/c">Cのページ</a></p>
"""
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、空の辞書を作って、for の中で 1 つずつ足していく書き方のヒントを、1 つだけください。」

```python
# ここに書いてみよう
```

### 問4（自分で書く）

次の JSON の文字列から、「price」が 300 以上の商品の「name」だけを、リストに集めて表示してください。

```python
q4_json = """
{"shop": "練習用の店", "products": [
  {"name": "ノート", "price": 250},
  {"name": "辞書", "price": 1800},
  {"name": "ペン", "price": 120},
  {"name": "電卓", "price": 980}
]}
"""
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、`json.loads` した後で、リストの中の辞書を 1 つずつ調べる方法のヒントを、1 つだけください。」

```python
# ここに書いてみよう
```

## この回のポイント

- Web ページの正体は HTML という文字で、タグで構造が示されている。BeautifulSoup の `find_all` や `select` で、欲しい部分を取り出せる
- 表は `pd.read_html`、API の返事（JSON）は `json.loads` で、すぐに DataFrame や辞書にできる
- 本物のサイトに使う前に、利用規約と `robots.txt` を確かめ、アクセスの間隔をあけ、個人情報と著作権に気をつける

## 解答

### 問1の解答

```python
soup = BeautifulSoup(q1_html, "html.parser")
for h2 in soup.find_all("h2"):
    print(h2.get_text())
```

3 つの見出し（はじめに、使い方、おわりに）が、1 行ずつ表示されます。`<p>` は、`find_all("h2")` の対象ではないので、出ません。

### 問2の解答

```python
q2 = pd.read_html(io.StringIO(q2_html))[0]
print(q2["点数"].mean())
```

`read_html` は、表のリストを返すので、`[0]` で最初の表を取り出します。平均は、`(70 + 85 + 90) ÷ 3` で、81.66… になります。

### 問3の解答

```python
soup = BeautifulSoup(q3_html, "html.parser")
link_dict = {}
for a in soup.find_all("a"):
    link_dict[a.get_text()] = a["href"]
print(link_dict)
```

空の辞書を作って、リンクを 1 つずつ見ながら、「文字 → アドレス」を足していきます。結果は、`{'Aのページ': 'https://example.com/a', ...}` の形になります。

### 問4の解答

```python
data = json.loads(q4_json)
names = []
for product in data["products"]:
    if product["price"] >= 300:
        names.append(product["name"])
print(names)
```

`['辞書', '電卓']` と表示されます。`json.loads` で、辞書にしてから、`products` のリストを 1 つずつ見て、条件に合うものの `name` を `append` で足しています。

もっと知りたい人は、教材10「ネットワークとセキュリティ」第3回「Web と API」で、Web のページや API がどうやってやり取りされているかを扱います。

次の回：第13回「ホームページ」
