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

# 教材10「ネットワークとセキュリティ」第3回　Web と API

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/10_security/03_web_and_api.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）。教材1 を読んでいない人は、教材10 第1回「この教材での AI の使い方」の「AI に聞くときの基本」をそのまま使ってください。

## この回でできるようになること

- Web の通信（HTTP）が「お願い（リクエスト）」と「返事（レスポンス）」でできていて、その中身（メソッド、ステータスコード、ヘッダー）を読める
- JSON という書き方のデータを、Python の辞書やリストと行き来できる
- API の呼び方（GET と POST、API キーの渡し方）が分かり、API キーを**コードに書かない**やり方を使える

## 先に済ませておく回

なし（教材1 を読んでいない人も、この回から読めます。Python のコードは、短く、一行ずつ説明します。コードの動かし方は、教材10 第1回「この教材での AI の使い方」に書いてあります）。URL の部品（ホスト名、ポート、パス、クエリ）は、教材10 第2回「インターネットの仕組み」で見ましたが、この回でも使うときに一言で説明します

## 外のサーバーには通信しません

この回のコードは、**すべてお手元のノートブックの中で完結**します。本物の Web サイトや、他人の API には、何も送りません。仕組みを知るために、他人のサーバーに試しに通信してはいけません（相手の迷惑になりますし、Colab の環境によっては通信できないこともあります）。そこで、自分の計算機の中（`127.0.0.1`）に小さな「サーバー」を立て、そこに向けて通信します。この回に出てくる鍵も、練習用のダミーです（本物の鍵は、この回のコードに入れません）。

## Web の通信は「お願い」と「返事」

ブラウザでページを開くとき、ブラウザ（呼ぶ側。クライアントといいます）が、サーバーに「このページをください」とお願いし、サーバーが返事をします。この約束事を **HTTP** といいます。1回のやりとりは、必ず「お願い1つ」と「返事1つ」です。

お願い（リクエスト）には、次のものが入っています。

- **メソッド**：何をしたいか。`GET`（ほしい）、`POST`（送りたい）が基本です
- **パス**：どのものか（URL の `/api/books` のところ）
- **ヘッダー**：付け足しの情報（「どんな形式のデータを送るか」「私は誰か」など）
- **ボディ**：送るデータ本体（`POST` のときなど。`GET` では、ふつう空です）

返事（レスポンス）には、次のものが入っています。

- **ステータスコード**：結果を表す3けたの数
- **ヘッダー**：付け足しの情報（「返すデータはどんな形式か」など）
- **ボディ**：返すデータ本体

ステータスコードは、百の位で、だいたいの意味が分かります。

| 数 | 意味 |
| --- | --- |
| 200 | うまくいった（OK） |
| 201 | 新しく作れた |
| 400 | お願いの書き方がおかしい |
| 401 | 誰か分からない（鍵や本人確認が足りない） |
| 404 | そのものが見つからない |
| 500 | サーバーの側で失敗した |

2から始まれば成功、4から始まれば呼ぶ側のまちがい、5から始まればサーバー側の失敗、と覚えておくと便利です。

## 手元に小さなサーバーを立てる

練習用のサーバーを、Python の標準の道具 `http.server` で作ります。次のコードは少し長いので、先に全体の流れを書きます。

1. `class Handler(...)` は、「お願いが来たときの対応」をまとめたもの（クラスと呼びます。教材1 第2部 第5回「クラス」で習います。ここでは、決まった型に従って、中身を書いているのだと考えてください）。`do_GET` が `GET` のとき、`do_POST` が `POST` のときの対応です
2. 道具として、次の3つの返事を作れるようにします
    - `/hello`：ただの文字を返す
    - `/api/books`：本の一覧（JSON。後の節で説明します）を返す。`?author=…` で、著者で絞れる
    - `/api/me`：鍵（API キー）を持っている人にだけ、返事をする
3. `POST` で `/api/notes` にメモを送ると、サーバーが受け取って、番号を付けて返す
4. `HTTPServer(("127.0.0.1", 0), Handler)` で、`127.0.0.1`（自分自身）の、空いているポート（`0` は「空いている番号を選んで」）に、サーバーを作る
5. `threading.Thread(...)` で、別の流れとして、呼ばれるのを待たせる（教材10 第2回「インターネットの仕組み」でも使いました）

この回の最後に、サーバーを止める操作があります。それまで、サーバーは動いたままです。

まず、使う道具と、練習用のデータ、鍵の置き場所を用意します。`os.environ` は、「環境変数」という、コードの外で決めておく設定の置き場所です。ここで使う理由は、後の節で説明します。

```python
import http.server
import json
import os
import threading
import urllib.error
import urllib.request
from urllib.parse import urlparse, parse_qs, urlencode

# 練習用のデータ（本の一覧）
BOOKS = [
    {"id": 1, "title": "はじめてのネットワーク", "author": "青木"},
    {"id": 2, "title": "暗号のひみつ", "author": "伊藤"},
    {"id": 3, "title": "Web のしくみ", "author": "青木"},
    {"id": 4, "title": "鍵と錠前の話", "author": "上田"},
]
NOTES = []   # POST で送られたメモを入れる

# 練習用のダミーの鍵を、環境変数に入れる（本物の鍵では、この行を書かない。後の節で説明）
os.environ["PRACTICE_API_KEY"] = "dummy-key-for-practice"
```

次が、サーバーの本体です。`json.dumps` と `json.loads` は、後の節で説明します（今は、Python のデータを JSON という文字にしたり、戻したりする道具だと考えてください）。

```python
class Handler(http.server.BaseHTTPRequestHandler):
    # 返事を JSON で返す共通の部品
    def send_json(self, status, obj):
        body = json.dumps(obj, ensure_ascii=False).encode("utf-8")
        self.send_response(status)                                     # ステータスコード
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)                                         # ボディ

    # GET のお願いが来たとき
    def do_GET(self):
        url = urlparse(self.path)          # パスとクエリに分ける（教材10 第2回で見た urlparse）
        if url.path == "/hello":
            body = "こんにちは。これは練習用のサーバーです。".encode("utf-8")
            self.send_response(200)
            self.send_header("Content-Type", "text/plain; charset=utf-8")
            self.send_header("Content-Length", str(len(body)))
            self.end_headers()
            self.wfile.write(body)
        elif url.path == "/api/books":
            author = parse_qs(url.query).get("author")      # ?author=青木 があれば取り出す
            books = BOOKS
            if author:
                books = [b for b in BOOKS if b["author"] == author[0]]
            self.send_json(200, books)
        elif url.path == "/api/me":
            # 鍵がヘッダーに付いていて、正しいときだけ返事をする
            expected = "Bearer " + os.environ["PRACTICE_API_KEY"]
            if self.headers.get("Authorization") == expected:
                self.send_json(200, {"user": "demo-user"})
            else:
                self.send_json(401, {"error": "鍵がないか、正しくありません"})
        else:
            self.send_json(404, {"error": "見つかりません"})

    # POST のお願いが来たとき
    def do_POST(self):
        if self.path == "/api/notes":
            length = int(self.headers["Content-Length"])
            data = json.loads(self.rfile.read(length).decode("utf-8"))   # ボディを読む
            if "text" not in data:
                self.send_json(400, {"error": "text が必要です"})
                return
            note = {"id": len(NOTES) + 1, "text": data["text"]}
            NOTES.append(note)
            self.send_json(201, note)
        else:
            self.send_json(404, {"error": "見つかりません"})

    def log_message(self, *args):
        pass    # 画面に記録を出さない
```

サーバーを作って、動かし始めます。

```python
server = http.server.HTTPServer(("127.0.0.1", 0), Handler)
port = server.server_address[1]            # 選ばれたポート番号
thread = threading.Thread(target=server.serve_forever, daemon=True)
thread.start()
print("サーバーが動き始めました。ポートの番号は、選ばれた空きの番号です")
```

```text
サーバーが動き始めました。ポートの番号は、選ばれた空きの番号です
```

このセルをもう一度動かすと、別のポート番号でもう1つ作られます。練習には支障ありませんが、前のサーバーは、ノートブックを閉じるまで動いたままになります（最後に止めるのは、新しいほうだけです）。

次は、呼ぶ側の道具です。`urllib.request` は、HTTP のお願いを送る、Python の標準の道具です。`def call(...)` は、ひとまとまりの仕事に名前を付ける書き方です（関数。教材1 第1部 第8回「関数」で習います）。`f"…{port}…"` は、`{ }` の中に値を埋め込んだ文字を作る書き方です。`with … as res:` は、使い終わったら自動で後片付けをする書き方です。`try: … except …:` は、エラーが起きたときの対応を書く書き方で、ここでは、ステータスコードが 400 や 404 などのときにエラーとして扱われるので、それも「返事」として受け取るために使います（エラーの扱いは、教材1 第1部 第13回「エラーの読み方と直し方」でも出てきます）。

もう1つ、`build_opener(ProxyHandler({}))` は、「中継の計算機（プロキシ）を通さず、直接つなぐ」という指定です。大学や会社のネットワークでは、通信がいったん中継の計算機を通るように設定されていることがあり、そのままだと、`127.0.0.1` 宛てのお願いまで外の中継へ送られてしまうためです。

```python
# 中継（プロキシ）を通さず、直接つなぐ呼び出し役
opener = urllib.request.build_opener(urllib.request.ProxyHandler({}))

def call(path, method="GET", data=None, headers=None):
    url = f"http://127.0.0.1:{port}{path}"
    headers = dict(headers or {})
    body = None
    if data is not None:                      # 送るデータがあれば JSON にして、ボディにする
        body = json.dumps(data, ensure_ascii=False).encode("utf-8")
        headers["Content-Type"] = "application/json"
    req = urllib.request.Request(url, data=body, headers=headers, method=method)
    try:
        with opener.open(req) as res:
            return res.status, res.headers["Content-Type"], res.read().decode("utf-8")
    except urllib.error.HTTPError as e:       # 4xx、5xx も「返事」として返す
        return e.code, e.headers["Content-Type"], e.read().decode("utf-8")
```

## 呼んでみる（GET）

`/hello` を `GET` で呼びます。返事は、ステータスコード、ヘッダーの1つ（`Content-Type`、データの形式）、ボディの3つ組で返ってきます。

```python
status, ctype, text = call("/hello")
print("ステータス:", status)
print("形式      :", ctype)
print("ボディ    :", text)
```

```text
ステータス: 200
形式      : text/plain; charset=utf-8
ボディ    : こんにちは。これは練習用のサーバーです。
```

200 は「うまくいった」、`text/plain` は「ただの文字」という意味です。

存在しないパスを呼ぶと、どうなるでしょうか。

```python
print(call("/nothing"))
```

```text
(404, 'application/json; charset=utf-8', '{"error": "見つかりません"}')
```

404 は「見つからない」です。サーバーが落ちたのではなく、「そんなものはありません」という、ちゃんとした返事です。

### やってみよう

`call("/hello")` を `call("/hellO")`（最後の文字が大文字の O）に変えて動かし、ステータスが 404 になることを確かめましょう。パスは、大文字と小文字を区別します。確かめたら、`call("/hello")` に戻しておきましょう。

## 通信の中身を、そのまま見てみる

`urllib` は、お願いや返事を、裏で文字に直して送っています。その、**文字そのもの**を見てみましょう。教材10 第2回「インターネットの仕組み」の `socket` を使い、自分で HTTP のお願いを1行ずつ書いて送ります（本来は、ブラウザや `urllib` が自動でやってくれることです）。

```python
import socket

# HTTP のお願いは、ただの文字。1行目：メソッド、パス、バージョン。続いてヘッダー。空行で終わり
request_text = (
    "GET /hello HTTP/1.1\r\n"
    "Host: 127.0.0.1\r\n"
    "Connection: close\r\n"
    "\r\n"
)
print(request_text)

with socket.create_connection(("127.0.0.1", port)) as s:
    s.sendall(request_text.encode("utf-8"))
    raw = b""
    while True:                 # 返事が終わるまで、少しずつ受け取ってつなげる
        chunk = s.recv(4096)
        if not chunk:           # 空なら、返事はもう終わり
            break
        raw += chunk

head, body = raw.decode("utf-8").split("\r\n\r\n", 1)   # 空行より前がヘッダー、後がボディ
lines = head.split("\r\n")
print("返事の1行目 :", lines[0])
print("ボディ      :", body)
```

```text
GET /hello HTTP/1.1
Host: 127.0.0.1
Connection: close


返事の1行目 : HTTP/1.0 200 OK
ボディ      : こんにちは。これは練習用のサーバーです。
```

返事の1行目は、「バージョン、ステータスコード、その短い説明」です（この練習用サーバーは、古い版の `HTTP/1.0` で返事をします）。`\r\n` は、行の終わりを表す特別な文字です。お願いも返事も、**人間が読める文字**でできています。これが、ここで使った `http`（暗号化しない通信）です。途中の計算機が、通信を横から取り出せたら、中身が読めてしまいます。第2回「インターネットの仕組み」で見た `https` は、この文字を暗号化して送ります（中身を暗号化するだけで、HTTP の「お願いと返事」の形は同じです）。

ここまでの練習用サーバーは自分の計算機の中だけで動いているので、暗号化は要りません。**本物のログインや鍵のやりとりを、`http` でしてはいけません。**

### やってみよう

`request_text` の `/hello` を `/api/books` に変えて動かし、ボディに本の一覧が出ることを確かめましょう（`Host` の行はそのままで構いません）。確かめたら、`/hello` に戻しておきましょう。

## JSON：データの書き方

API でやりとりするデータは、たいてい **JSON**（ジェイソン）という書き方です。Python の辞書とリストによく似た、文字の形式です。

- `{ "名前": 値, … }`：名前と値の組（Python の辞書。教材1 第1部 第5回「辞書と集合」で習います）
- `[ 値, 値, … ]`：値の並び（Python のリスト。教材1 第1部 第4回「リストとタプル」で習います）
- 値は、文字（`"…"`）、数、`true`/`false`、`null`（Python の `True`/`False`/`None` にあたる）、または、さらにその中に `{ }` や `[ ]`

Python の `json` という道具で、Python のデータと JSON の文字を、行き来できます。

- `json.dumps(データ)`：Python のデータ → JSON の文字
- `json.loads(文字)`：JSON の文字 → Python のデータ

```python
book = {"id": 1, "title": "はじめてのネットワーク", "available": True, "tags": ["入門", "通信"]}

as_text = json.dumps(book, ensure_ascii=False)   # 日本語をそのまま残す指定
print(as_text)
print(type(as_text))

back = json.loads(as_text)
print(back["title"])
print(type(back))
print(back == book)
```

```text
{"id": 1, "title": "はじめてのネットワーク", "available": true, "tags": ["入門", "通信"]}
<class 'str'>
はじめてのネットワーク
<class 'dict'>
True
```

`True` が `true` になっています。`dumps` の結果は、ただの文字（`str`）で、`loads` すると辞書（`dict`）に戻ります。

では、サーバーから本の一覧を取って、JSON を Python のデータにします。

```python
status, ctype, text = call("/api/books")
print(status, ctype)
books = json.loads(text)
print(len(books), "冊")
for b in books:
    print(b["id"], b["title"], "（", b["author"], "）")
```

```text
200 application/json; charset=utf-8
4 冊
1 はじめてのネットワーク （ 青木 ）
2 暗号のひみつ （ 伊藤 ）
3 Web のしくみ （ 青木 ）
4 鍵と錠前の話 （ 上田 ）
```

`Content-Type` が `application/json` なので、「このボディは JSON です」と分かります。

### やってみよう

`print(b["id"], b["title"], …)` の `( )` の中を `b["author"]` だけにして、著者だけを表示しましょう。確かめたら、元に戻しておきましょう。

## クエリで絞り込む

URL の `?` の後ろ（クエリ）で、「追加の注文」を付けられます（第2回「インターネットの仕組み」で見ました）。`urlencode` は、名前と値の組から、クエリの文字を作ります。日本語は、`%E9…` のような、通信で安全な文字に直されます。

```python
query = urlencode({"author": "青木"})
print(query)

status, ctype, text = call("/api/books?" + query)
for b in json.loads(text):
    print(b["title"])
```

```text
author=%E9%9D%92%E6%9C%A8
はじめてのネットワーク
Web のしくみ
```

「青木」さんの本だけが返ってきました。

### やってみよう

`"青木"` を `"上田"` に変えて動かしましょう（1冊になります）。確かめたら、`"青木"` に戻しておきましょう。

## POST でデータを送る

`GET` は「ください」でしたが、`POST` は「これを送ります」です。送るデータは、ボディに入れます。ここでは、メモを JSON で送ります。`call` の `data=` に Python の辞書を渡すと、JSON にして、ボディに入れてくれます。

```python
status, ctype, text = call("/api/notes", method="POST", data={"text": "第3回を読んだ"})
print(status, text)

# 送るべきデータが足りないとき
status, ctype, text = call("/api/notes", method="POST", data={"memo": "keyが違う"})
print(status, text)
```

```text
201 {"id": 1, "text": "第3回を読んだ"}
400 {"error": "text が必要です"}
```

1つ目は、新しく作れたので 201 です。2つ目は、`text` という名前が無いので、サーバーが 400（お願いの書き方がおかしい）を返しました。

### やってみよう

1つ目の `"第3回を読んだ"` を、好きなメモの文に変えて動かしましょう。番号が1つ進みます（同じセルを動かすたびに、サーバーの中にメモが増えます）。確かめたら、`"第3回を読んだ"` に戻しておきましょう。

## API と、API キー

**API**（エーピーアイ）は、「プログラムから、他のプログラムの機能やデータを使うための窓口」です。さきほどの `/api/books` も、人間がブラウザで見るためのページではなく、**プログラムが読むための窓口**でした。世の中の多くのサービス（天気、地図、翻訳、AI など）が、API を用意しています。

API の多くは、「誰が使っているか」を区別するため、**API キー**（鍵）を求めます。API キーは、持っていれば本人として振る舞える文字列で、パスワードの仲間です（教材10 第1回「この教材での AI の使い方」でも出てきました。守り方は、第4回「パスワードと鍵を守る」で扱います）。使いすぎれば、お金がかかる API もあります。他人に知られると、他人があなたの名前で使えて、請求があなたに来ることもあります。

キーは、ふつう、リクエストの**ヘッダー**に入れて送ります。練習用サーバーの `/api/me` は、`Authorization: Bearer 鍵` というヘッダーが正しいときだけ、返事をします。まず、鍵なしで呼びます。

```python
print(call("/api/me"))
```

```text
(401, 'application/json; charset=utf-8', '{"error": "鍵がないか、正しくありません"}')
```

401 は、「誰か分からない」です。次に、鍵を付けて呼びます。

```python
key = os.environ["PRACTICE_API_KEY"]
print(call("/api/me", headers={"Authorization": "Bearer " + key}))
```

```text
(200, 'application/json; charset=utf-8', '{"user": "demo-user"}')
```

鍵が正しいと、200 で返事が来ました。

### やってみよう

`"Bearer " + key` を `"Bearer " + key + "x"`（鍵を1文字まちがえる）に変えて動かし、401 になることを確かめましょう。確かめたら、元に戻しておきましょう。

## API キーをコードに書かない

ここからが、この回で一番大事なところです。次のような書き方は、**してはいけません**（動かさない例です）。

```text
API_KEY = "sk-live-実際の鍵がここに入っている"      # ← 悪い例
```

なぜでしょうか。

- コードは、人に見せたり、共有したり、GitHub などに公開したりします。そのとき、**鍵も一緒に公開されて**しまいます。公開された鍵は、自動で探し回るプログラムに、すぐ見つけられます
- 一度公開したものは、あとで消しても、すでに誰かの手元にあるかもしれません。「消せば大丈夫」ではなく、**鍵を無効にして、新しく作り直す**のが基本です（手順は、第4回「パスワードと鍵を守る」で扱います）
- 鍵を**URL の中**に書くやり方の API もありますが、URL は記録に残りやすく、見られやすいので、できれば避けます。第2回「インターネットの仕組み」で見たとおり、URL のクエリ（`?` の後ろ）は、記録に残ったり、人に見せたりしがちです。下で確かめます

```python
url_with_key = "https://api.example.test/data?key=dummy-key-for-practice&q=python"
print(urlparse(url_with_key).query)
```

```text
key=dummy-key-for-practice&q=python
```

クエリを見ると、鍵が丸見えです。この URL を、メールやチャットに貼っただけで、鍵が漏れます。ヘッダーに入れるやり方のほうが安全です。

### 鍵はコードの外に置く

では、鍵をどこに置けばよいでしょうか。代表的なやり方は、次のとおりです。

- **環境変数**：コードの外（パソコンの設定やサービスの設定）で決めておき、コードからは、名前で読むだけにする。Python では `os.environ.get("名前")` で読む
- **設定ファイル**（`.env` など）に書き、そのファイルを、公開しないようにする（GitHub に載せるときに使う Git という道具では、`.gitignore` というファイルに、そのファイル名を書くと、載せるものから外せます。`.gitignore` の書き方は、教材13「Git と GitHub」第3回「最初のリポジトリを作る」で、トークンをノートブックに書かない方法は、同じ教材13 第4回「Colab から GitHub に保存する」で扱います）
- **Colab の「シークレット」**：Colab の画面の左側にある、鍵のマークの機能（見た目は変わることがあります）。ここに保存した鍵は、ノートブックのコードには残らず、`from google.colab import userdata` の `userdata.get("名前")` で読み出せます（Colab の上でだけ動きます）

コードの側は、次のように書きます。

```python
def get_key():
    key = os.environ.get("PRACTICE_API_KEY")       # 無ければ None になる
    if key is None:
        raise RuntimeError("環境変数 PRACTICE_API_KEY が設定されていません")
    return key

print(call("/api/me", headers={"Authorization": "Bearer " + get_key()}))
```

```text
(200, 'application/json; charset=utf-8', '{"user": "demo-user"}')
```

コードの中に、鍵そのものは出てきません。`"PRACTICE_API_KEY"` は、鍵を置いてある場所の**名前**です。そして、鍵がないときは、「鍵がない」と分かるエラーを出して、止まります（鍵なしで先に進むと、原因が分かりにくくなるためです）。

ここで一つ、お断りがあります。この回の最初に、`os.environ["PRACTICE_API_KEY"] = "dummy-key-for-practice"` という行を書きました。あれは、練習のために、ダミーの鍵を環境変数に入れる行です。**本物の鍵では、あの行をコードに書いてはいけません**（書いた時点で、コードの中に鍵があることになります）。本物の鍵は、コードの外で設定します。

もう1つ、大事なことがあります。鍵を、AI に貼り付けて「このコードを直して」と頼んではいけません（教材10 第1回「この教材での AI の使い方」の決まりです）。鍵の部分は `"（鍵）"` のように書き換えて、聞きましょう。

### やってみよう

`get_key()` の `"PRACTICE_API_KEY"`（2か所のうち、`os.environ.get` の中）を `"OTHER_KEY"` に変えて動かし、エラーの文を読みましょう（鍵が置いていないので、止まります）。確かめたら、`"PRACTICE_API_KEY"` に戻して、もう一度動かしておきましょう（`get_key()` は、この後の実例と例題でも使います）。

## 実例：蔵書の検索を、鍵つきで呼ぶ

最後に、ここまでの道具を組み合わせた場面を見ます。蔵書の API を、鍵つきで使う、というつもりで、(1) 鍵をコードの外（環境変数）から読み、(2) ヘッダーに入れて、本人であることを示し、(3) 著者で絞った結果を JSON から読み取って表示します。

```python
def search_books(author):
    # 鍵をコードの外（環境変数）から読んで、本人であることを確かめる
    headers = {"Authorization": "Bearer " + get_key()}
    status, ctype, text = call("/api/me", headers=headers)
    if status != 200:
        print("鍵が受け付けられませんでした:", status)
        return
    user = json.loads(text)["user"]

    # 著者で絞った本の一覧を取る
    status, ctype, text = call("/api/books?" + urlencode({"author": author}))
    titles = [b["title"] for b in json.loads(text)]
    print(user, "さんの検索：", author, "→", titles)

search_books("青木")
search_books("伊藤")
```

```text
demo-user さんの検索： 青木 → ['はじめてのネットワーク', 'Web のしくみ']
demo-user さんの検索： 伊藤 → ['暗号のひみつ']
```

コードのどこにも、鍵の文字は出てきません。このコードは、人に見せても、公開しても、鍵が漏れません。

## 例題

### 問1（コードを少し変える）

次のコードは、本の一覧から、題名だけを表示します。題名ではなく、**著者の名前**を表示するように変えて、動かしてください。

```python
for b in json.loads(call("/api/books")[2]):
    print(b["title"])
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。Python で、辞書のリストから、ある名前の値だけを取り出して表示しています。答えは言わずに、変える場所のヒントを 1 つだけください。」

### 問2（コードを少し変える）

`/api/books` を、著者が「伊藤」のものだけに絞って呼び、題名と、ステータスコードを表示してください（`urlencode` を使います）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。Python で、URL に ?author=名前 のクエリを付けて API を呼びたいです。答えは言わずに、クエリの作り方のヒントを 1 つだけください。」

### 問3（自分で書く）

`/api/notes` に、`{"text": "鍵はコードに書かない"}` を `POST` で送り、返ってきたメモの `id` と `text` を表示してください。続けて、もう1つメモを送って、`id` が1つ増えることを確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。Python の urllib で、JSON を POST で送りたいです。答えは言わずに、ヒントを 1 つだけください。」

### 問4（自分で書く）

`/api/me` を、(a) 鍵なしで、(b) 正しい鍵つきで呼び、それぞれのステータスコードを表示してください。鍵は、**コードに直接書かず**、`get_key()` を使って取り出してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。Python で、API を、鍵なしと鍵つきで呼び比べたいです。鍵はコードに書きたくありません。答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- HTTP は、「お願い（メソッド、パス、ヘッダー、ボディ）」と「返事（ステータスコード、ヘッダー、ボディ）」の組。ステータスコードは、2xx が成功、4xx が呼ぶ側のまちがい、5xx がサーバー側の失敗。`http` は文字がそのまま流れるので、大事なやりとりは `https`
- API は、プログラムが使う窓口で、データはたいてい JSON。`json.dumps` と `json.loads` で、Python のデータと行き来できる
- API キーは、パスワードの仲間。**コードに書かない**（公開すると、漏れる）。コードの外（環境変数、Colab のシークレットなど）に置き、URL ではなくヘッダーで送る。AI にも貼らない

## 解答

### 問1の解答

```python
for b in json.loads(call("/api/books")[2]):
    print(b["author"])
```

`青木`、`伊藤`、`青木`、`上田` と、4行表示されます。`call(...)` の結果は、（ステータス, 形式, ボディ）の3つ組で、`[2]` で3番目（ボディ）を取り出しています。

### 問2の解答

```python
status2, ctype2, text2 = call("/api/books?" + urlencode({"author": "伊藤"}))
print(status2)
for b in json.loads(text2):
    print(b["title"])
```

`200` と `暗号のひみつ` が表示されます。

### 問3の解答

```python
status3, ctype3, text3 = call("/api/notes", method="POST", data={"text": "鍵はコードに書かない"})
note3 = json.loads(text3)
print(note3["id"], note3["text"])

status3b, ctype3b, text3b = call("/api/notes", method="POST", data={"text": "もう1つ"})
print(json.loads(text3b)["id"])
```

1つ目の番号は、ここまでにこのノートブックで送ったメモの数によって変わります（上から順に1回ずつ動かしていれば、本文のメモが1つあるので、`2 鍵はコードに書かない` と `3` になります）。2つ目は、1つ目より1大きい番号です。

### 問4の解答

```python
print(call("/api/me")[0])
print(call("/api/me", headers={"Authorization": "Bearer " + get_key()})[0])
```

`401` と `200` が表示されます。鍵は `get_key()` で、コードの外（環境変数）から取り出しているので、このコードに鍵の文字は入っていません。

最後に、練習用のサーバーを止めます（止めないと、このノートブックを閉じるまで動いたままです）。

```python
server.shutdown()
server.server_close()
print("サーバーを止めました")
```

```text
サーバーを止めました
```

次の回：第4回「パスワードと鍵を守る」
