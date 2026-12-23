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

# 教材10「ネットワークとセキュリティ」第7回　通してやってみる

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/10_security/07_putting_it_together.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）。教材1 を読んでいない人は、教材10 第1回「この教材での AI の使い方」の「AI に聞くときの基本」をそのまま使ってください。

## この回でできるようになること

- 自分の作ったもの（小さな Web アプリや提出物）を公開する前の点検を、「秘密や個人情報を探す」「リンクを確かめる」「パスワードをハッシュで保存する」「手元で動かして確かめる」という順に組み立てられる
- 教材10 の第1回から第6回までの道具（`re`、`urlparse`、`hashlib`、`secrets`、環境変数、`127.0.0.1` のサーバー）を、1つの課題の中で組み合わせて使える
- コードで見つかる問題と、見つからない問題の違いを説明し、人の目で見る項目を残せる

## 先に済ませておく回

教材10 の第1回「この教材での AI の使い方」から第6回「だまされないために」まで（できれば）。この回は、それまでに出てきた道具を、もう一度使います。読んでいなくても動かせるように、道具は、使うところで一言ずつ説明します。教材1 は読んでいなくても構いません。

## 外のサーバーには通信しません

この回のコードは、**すべてお手元のノートブックの中で完結**します。外のサイトには、何も送りません。通信するのは、ノートブックの中に立てた練習用のサーバーとだけで、つなぐ先は `127.0.0.1`（自分自身）です。出てくる名前、メールアドレス、電話番号、鍵、パスワード、URL は、すべて**作り物（ダミー）**です。`example.com` や `.test` で終わる名前は、練習のために用意された名前で、実在のサービスや会社ではありません。**本物の鍵やパスワードを、このノートブックに書いてはいけません**（保存したときに残ってしまいます）。

## 課題：公開する前に、点検する

この教材では、インターネットの仕組みと、パスワード・鍵・個人情報の守り方を、1回ずつ学んできました。「基本」の最後のこの回では、それらを**1つの課題の中で、通して使います**。

課題は、次のとおりです。あなたは、読書会の連絡用に、小さな Web アプリを作りました。これを、ほかの人に見える場所に公開しようとしています（実際には公開しません。ダミーのファイルで練習します）。**公開する前に、何を点検すればよいでしょうか**。

点検の順番と、使う道具は、次のとおりです。

1. 秘密と個人情報が、ファイルに入っていないか、`re` で探す（第1回「この教材での AI の使い方」、第4回「パスワードと鍵を守る」、第5回「個人情報と AI」）
2. 書いてあるリンクが、公式のものか、`urlparse` でホスト名を見て確かめる（第2回「インターネットの仕組み」、第6回「だまされないために」）
3. 見つかったものを直す。鍵は、作り直して、コードの外に置く（第3回「Web と API」、第4回）
4. パスワードを、そのまま保存せず、ソルト付きのハッシュで保存する（第4回）
5. 手元（`127.0.0.1`）でアプリを動かし、鍵がないと入れないこと、返事に秘密が混ざらないことを確かめる（第2回、第3回）
6. もう一度点検して、コードでは探せない項目を、人の目の項目として残す（第5回、第6回）

新しい道具は、ほとんどありません。**道具の数よりも、順番と、「見つからなかったから安全」とは言えない、という考え方**が、この回の中心です。

AI に相談するときは、第1回で決めたとおり、**鍵やパスワードそのものを貼りません**。点検の結果は、「どのファイルの、何行目に、どんな種類のものがあったか」だけで、AI に聞けます。

## 点検する対象を用意する

読書会アプリの、ファイル 4 つを、ダミーで用意します。`project` は、`{ファイル名: 中身の文字}` の形の辞書です（教材1 第1部 第5回「辞書と集合」で習います）。`'''…'''` は、複数行にまたがる文字を書く書き方です。

このファイルには、わざと、公開してはいけないものを入れてあります。

- `app.py`：鍵とパスワードが、コードに直接書いてある
- `README.md`：個人のメールアドレスと電話番号が書いてある。リンクの 1 つは、公式に見せかけた別の場所
- `users.csv`：利用者のパスワードが、そのまま保存してある
- `notes.txt`：読書会のお知らせ（これは問題なし）

```python
project = {
    "app.py": '''import os

API_KEY = "sk-DUMMY1234567890abcd"      # 外の API を呼ぶ鍵
ADMIN_PASSWORD = "sunshine1"            # 管理用

def notes():
    return ["第3回の読書会は、水曜日です"]
''',
    "README.md": '''# 読書会の連絡ページ

質問は tanaka@example.com か、090-0000-0000（田中）まで。
使い方は https://www.example.com/guide を見てください。
申し込みは https://www.example.com.fake-site.test/form からです。
問い合わせは https://example-login.test/contact へ。
''',
    "users.csv": '''user,password
hanako,sunshine1
taro,Kx9#mQ2v
ken,ho3Qv7zXn1Ls
''',
    "notes.txt": '''第3回の読書会は、水曜日の 18 時からです。
本は、各自で用意します。
''',
}

for name, text in project.items():
    print(name, "：", len(text.split("\n")) - 1, "行")
```

```text
app.py ： 7 行
README.md ： 6 行
users.csv ： 4 行
notes.txt ： 2 行
```

## 点検1：秘密と個人情報を探す

第1回「この教材での AI の使い方」では、文章の中から、メールアドレス、電話番号、鍵らしい文字列を、`re`（文字の「形」で探す道具）で探しました。同じ道具を、**ファイルごと、行ごと**に使います。`re.search(形, 行)` は、その行に、形に合う部分があるかを調べます。`enumerate(…, start=1)` は、行に 1 から番号を付けながら取り出す書き方です。

探す形は、第1回の 3 つに、「パスワードをコードに直接書いている行」と、`.csv` のパスワードの列を足します。第3回「Web と API」で見た「鍵をコードに書かない」と同じ理由で、パスワードもコードに書きません。

- `r"(?i)\w*password\w*\s*=\s*[\"'][^\"']+[\"']"` は、`password` を含む名前に、`"…"` の文字を直接入れている行です（`(?i)` は、大文字と小文字を区別しない印です）
- `users.csv` のような表では、1 行目の見出しに `password` があれば、パスワードがそのまま入っている、とみなします

見つかった行は、そのまま表示せず、見つけたところを `【…】` に置き換えて表示します（第1回と同じ形です）。点検の結果を表示するときに、鍵そのものが画面に残らないようにするためです。

```python
import re

patterns = {
    "メールアドレス": r"[\w.+-]+@[\w-]+\.[\w.-]+",
    "電話番号": r"0\d{1,4}-\d{1,4}-\d{4}",
    "鍵らしい文字列": r"sk-[A-Za-z0-9]{10,}",
    "パスワードの直書き": r"(?i)\w*password\w*\s*=\s*[\"'][^\"']+[\"']",
}

def scan(files):
    # ファイルごと、行ごとに探して、(ファイル名, 行番号, 種類) の一覧を返す
    found = []
    for fname, text in files.items():
        lines = text.split("\n")
        if fname.endswith(".csv") and "password" in lines[0]:
            found.append((fname, 1, "パスワードをそのまま保存"))
        for no, line in enumerate(lines, start=1):
            for label, form in patterns.items():
                if re.search(form, line):
                    found.append((fname, no, label))
    return found

def mask(line):
    # 見つかった部分を【種類】に置き換える
    for label, form in patterns.items():
        line = re.sub(form, "【" + label + "】", line)
    return line

def show(files, found):
    for fname, no, label in found:
        line = files[fname].split("\n")[no - 1]
        print(f"{fname} の {no} 行目（{label}）：{mask(line)}")

found = scan(project)
show(project, found)
print("見つかった数：", len(found))
```

```text
app.py の 3 行目（鍵らしい文字列）：API_KEY = "【鍵らしい文字列】"      # 外の API を呼ぶ鍵
app.py の 4 行目（パスワードの直書き）：【パスワードの直書き】            # 管理用
README.md の 3 行目（メールアドレス）：質問は 【メールアドレス】 か、【電話番号】（田中）まで。
README.md の 3 行目（電話番号）：質問は 【メールアドレス】 か、【電話番号】（田中）まで。
users.csv の 1 行目（パスワードをそのまま保存）：user,password
見つかった数： 5
```

見つかったものは、次のとおりです。

- `app.py` の鍵と、直接書かれたパスワード
- `README.md` のメールアドレスと電話番号（同じ行に 2 つあるので、2 回表示されています）
- `users.csv` のパスワードの列

`notes.txt` は、何も見つからず、一覧に出ていません。

**この点検には限界があります**。`README.md` の「田中」という名前は、形で探せないので、置き換えられずに残っています（第5回「個人情報と AI」で見たとおりです）。形の違う鍵や、形で書き表せない秘密は、すり抜けます。「何も見つからなかった」は、「何も入っていない」の証拠ではありません。

### やってみよう

次のセルで、`trial` という、`project` のコピーを作り、`app.py` の鍵を短い `sk-ab` に書き換えて、もう一度点検します。`文字.replace(古い, 新しい)` は、文字の中の `古い` を `新しい` に置き換えたものを返します。鍵の形に合わなくなるので、鍵が見つからなくなります。確かめたら、このセルを消して（または、中身を消して）、元に戻しておきましょう。`project` そのものは、変えていません。

```python
trial = dict(project)           # project のコピー（project は変わりません）
trial["app.py"] = trial["app.py"].replace("sk-DUMMY1234567890abcd", "sk-ab")
print(len(scan(project)), "件 →", len(scan(trial)), "件")
```

```text
5 件 → 4 件
```

鍵は、ほんとうは公開されているのに、点検は、1 件減りました。短い鍵や、形の変わった鍵は、すり抜けます。形を足すだけでは追いつかないので、**鍵は、コードに書かない**ことが、一番確かな備えです。

## 点検2：リンクを確かめる

次は、`README.md` に書かれているリンクです。第6回「だまされないために」で作った、2 つの道具を、もう一度使います。

- `urlparse(URL).hostname` は、URL からホスト名を取り出します（通信はしません）
- `is_official` は、ホスト名が、公式の名前そのもの、または公式の「下」の名前なら `True` にします。「公式の名前が入っているか」ではなく、**右の端が一致するか**を見ます

文章からリンクを探すには、`re` を使います。`https://` から始まって、URL に使える文字が続く部分を探します。`re.findall(形, 文章)` は、合うところを全部、リストにして返します。

ここでは、公式のホスト名は `example.com` だと仮定します。

```python
from urllib.parse import urlparse

official = "example.com"       # 公式のホスト名（ここでは、そう仮定します）

def host_of(url):
    return urlparse(url).hostname

def is_official(url, official):
    # ホスト名が、公式そのもの、または公式の「下」の名前なら True
    host = host_of(url)
    if host is None:
        return False
    return host == official or host.endswith("." + official)

def extract_links(text):
    # 文章から、http:// や https:// で始まるリンクを探す
    return re.findall(r"https?://[A-Za-z0-9._~:/?#@!$&=+%-]+", text)

def link_problems(files, official):
    # 公式ではないホスト名のリンクを、(ファイル名, リンク) の一覧にする
    bad = []
    for fname, text in files.items():
        for link in extract_links(text):
            if not is_official(link, official):
                bad.append((fname, link))
    return bad

for fname, text in project.items():
    for link in extract_links(text):
        print(fname, host_of(link), is_official(link, official))
```

```text
README.md www.example.com True
README.md www.example.com.fake-site.test False
README.md example-login.test False
```

1 つ目の `https://www.example.com/guide` だけが、公式です。2 つ目は、`www.example.com` で始まって見えますが、ホスト名は `www.example.com.fake-site.test` 全体で、右の端は `fake-site.test` です。3 つ目は、`example` を含みますが、別のホスト名です。この 2 つは、**公式を装ったリンク**で、申し込みや問い合わせを、別の場所に送ってしまいます。

```python
for fname, link in link_problems(project, official):
    print(fname, "→", link)
```

```text
README.md → https://www.example.com.fake-site.test/form
README.md → https://example-login.test/contact
```

`True` は、「ホスト名が公式の中にある」という意味だけです。リンク先のページが安全かどうかは、この点検では分かりません。

### やってみよう

`official = "example.com"` の行を、`official = "fake-site.test"` に変えて、その行のあるセルと、すぐ下の `link_problems` を使うセルを、もう一度動かしましょう。どのリンクが問題になるか、変わります。確かめたら、`official = "example.com"` に戻しておきましょう。

## 直す1：鍵をコードの外に出す

点検で見つかったものを、直します。

まず、`app.py` の鍵です。**コードに一度書いた鍵は、漏れたかもしれないもの、と考えます**（コードは、人に見せたり、写しや履歴が残ったりするためです。第4回「パスワードと鍵を守る」の「漏れたとき」です）。だから、鍵は、**作り直して**、コードの外（環境変数）に置きます。`secrets.token_urlsafe(24)` は、予想できない乱数から鍵を作ります。`os.environ` は、コードの外で決めておく設定を入れる場所です。

本物では、環境変数は、コードを動かす場所の設定（サービスの管理画面や Colab のシークレット）で決めます。ここでは練習なので、同じセルの中で入れます。鍵は、**表示しません**。長さだけを見ます。

```python
import os
import secrets

os.environ["CLUB_API_KEY"] = secrets.token_urlsafe(24)       # 新しく作った鍵（練習用）
print("新しい鍵の長さ：", len(os.environ["CLUB_API_KEY"]), "文字")
```

```text
新しい鍵の長さ： 32 文字
```

次に、ファイルを直します。`fixed` は、直したあとのファイルを入れる辞書です。`project`（元のファイル）は、そのまま残して、比べられるようにします。

- `app.py`：鍵と管理用のパスワードを、環境変数から読む形にする（鍵そのものは、コードに出てきません）
- `README.md`：個人のメールと電話は、公開用の窓口に差し替える。公式でないリンクは、公式のリンクに直す

```python
fixed = dict(project)

fixed["app.py"] = '''import os

API_KEY = os.environ.get("CLUB_API_KEY")                       # 鍵はコードの外に置く
ADMIN_PASSWORD_HASH = os.environ.get("CLUB_ADMIN_PASSWORD_HASH")

def notes():
    return ["第3回の読書会は、水曜日です"]
'''

readme = project["README.md"]
readme = readme.replace("質問は tanaka@example.com か、090-0000-0000（田中）まで。",
                        "質問は、公開用の問い合わせ窓口から受け付けます。")
readme = readme.replace("https://www.example.com.fake-site.test/form", "https://www.example.com/form")
readme = readme.replace("https://example-login.test/contact", "https://www.example.com/contact")
fixed["README.md"] = readme

print(fixed["README.md"])
show(fixed, scan(fixed))
```

```text
# 読書会の連絡ページ

質問は、公開用の問い合わせ窓口から受け付けます。
使い方は https://www.example.com/guide を見てください。
申し込みは https://www.example.com/form からです。
問い合わせは https://www.example.com/contact へ。

users.csv の 1 行目（パスワードをそのまま保存）：user,password
```

残った 1 件は、`users.csv` のパスワードです。次の節で直します。

## 直す2：パスワードを、ハッシュで保存する

`users.csv` には、利用者のパスワードが、そのまま入っています。このファイルが漏れたり、公開されたりすれば、全員のパスワードが分かってしまいます。第4回「パスワードと鍵を守る」で見たとおり、**パスワードそのものは保存せず、ソルト付きのハッシュで保存します**。

- ソルト：利用者ごとに作る乱数（`secrets.token_bytes(16)`）
- ハッシュ：`hashlib.pbkdf2_hmac("sha256", パスワード, ソルト, 回数)`。わざと遅く計算するので、攻撃者が何度も試すのを、難しくします
- `.hex()` は、バイト列を、読める文字（16進数）にします
- `[line.split(",") for line in … if line]` は、空でない行だけを、`,` で区切った `[ユーザー名, パスワード]` にして集める、リストを作る短い書き方（リスト内包表記）です。`"\n".join(並び)` は、並びを改行でつないで 1 つの文字にします

`users.csv` を 1 行ずつ読み、パスワードをハッシュにして、`users_db` に入れ、ファイルの中身も作り直します。また、**短いパスワードや、よくある形のパスワード**の人は、次のログインで変えてもらう人として、書き出します（第4回の考え方です）。

```python
import hashlib

ITERATIONS = 600_000
common = ["password", "12345678", "qwerty123", "iloveyou", "sunshine1", "letmein99", "abc12345"]

def make_record(pw):
    salt = secrets.token_bytes(16)
    h = hashlib.pbkdf2_hmac("sha256", pw.encode("utf-8"), salt, ITERATIONS)
    return {"salt": salt.hex(), "iterations": ITERATIONS, "hash": h.hex()}

rows = [line.split(",") for line in project["users.csv"].split("\n")[1:] if line]

users_db = {}
weak_users = []
for user, pw in rows:
    users_db[user] = make_record(pw)           # パスワードそのものは、保存しない
    if len(pw) < 12 or pw.lower() in common:
        weak_users.append(user)

new_lines = ["user,salt,iterations,hash"]
for user, rec in users_db.items():
    new_lines.append(f"{user},{rec['salt']},{rec['iterations']},{rec['hash']}")
fixed["users.csv"] = "\n".join(new_lines) + "\n"

print("ハッシュにした人：", list(users_db))
print("パスワードを変えてもらう人：", weak_users)
print("見出し：", fixed["users.csv"].split("\n")[0])
print("元のパスワードが残っているか：", "sunshine1" in fixed["users.csv"])
```

```text
ハッシュにした人： ['hanako', 'taro', 'ken']
パスワードを変えてもらう人： ['hanako', 'taro']
見出し： user,salt,iterations,hash
元のパスワードが残っているか： False
```

見出しは、`password` から `salt,iterations,hash` に変わり、元のパスワードは、ファイルのどこにもありません。`hanako` と `taro` は、短い、またはよくある形なので、変えてもらう人です。**ハッシュにしても、弱いパスワードが強くなるわけではありません**。

ここで、もう一度、点検してみます。

```python
found = scan(fixed)
show(fixed, found)
print("見つかった数：", len(found))
```

```text
見つかった数： 0
```

コードで探せるものは、なくなりました。

### やってみよう

`weak_users` を作るセルの `len(pw) < 12` を `len(pw) < 8` に変えて、もう一度動かしましょう。変えてもらう人が、1 人減ります（`taro` の `Kx9#mQ2v` は 8 文字で、`hanako` は一覧にある形のままです）。減った人は、安全になったのでしょうか。考えてから、`len(pw) < 12` に戻しておきましょう。

## 手元で動かして、確かめる

最後に、直したアプリを、**手元の `127.0.0.1` だけ**で動かして、確かめます。第3回「Web と API」で作ったのと同じ形の、小さなサーバーです（`class Handler(...)` は、「お願いが来たときの対応」をまとめたものです。クラスは、教材1 第2部 第5回「クラス」で習います）。

- `GET /api/notes`：お知らせの一覧。`Authorization: Bearer 鍵` の鍵が正しいときだけ返事をする。鍵の比べ方は、第4回で見た `hmac.compare_digest`
- `POST /login`：ユーザー名とパスワードを受け取り、`users_db` のハッシュと比べる。**ユーザーがいないときと、パスワードが違うときは、同じ返事**にする（どちらが違うのかを、教えないためです）

つなぐ先は `127.0.0.1` だけです。`0.0.0.0` にすると、同じネットワークの別の計算機からも見えてしまうので、使いません。

```python
import hmac
import http.server
import json
import threading
import urllib.error
import urllib.request

NOTES = ["第3回の読書会は、水曜日の 18 時からです。", "本は、各自で用意します。"]

def login(user, pw):
    rec = users_db.get(user)
    if rec is None:
        return False
    h = hashlib.pbkdf2_hmac("sha256", pw.encode("utf-8"),
                            bytes.fromhex(rec["salt"]), rec["iterations"])
    return hmac.compare_digest(h.hex(), rec["hash"])

class Handler(http.server.BaseHTTPRequestHandler):
    def send_json(self, status, obj):
        body = json.dumps(obj, ensure_ascii=False).encode("utf-8")
        self.send_response(status)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        if self.path == "/api/notes":
            sent = self.headers.get("Authorization") or ""
            expected = "Bearer " + os.environ["CLUB_API_KEY"]
            if hmac.compare_digest(sent, expected):
                self.send_json(200, NOTES)
            else:
                self.send_json(401, {"error": "鍵がないか、正しくありません"})
        else:
            self.send_json(404, {"error": "見つかりません"})

    def do_POST(self):
        if self.path == "/login":
            length = int(self.headers["Content-Length"])
            data = json.loads(self.rfile.read(length).decode("utf-8"))
            if login(data.get("user", ""), data.get("password", "")):
                self.send_json(200, {"ok": True})
            else:
                self.send_json(401, {"error": "ユーザー名かパスワードが違います"})
        else:
            self.send_json(404, {"error": "見つかりません"})

    def log_message(self, *args):
        pass    # 画面に記録を出さない

server = http.server.HTTPServer(("127.0.0.1", 0), Handler)
port = server.server_address[1]
threading.Thread(target=server.serve_forever, daemon=True).start()
print("つないでいる先：", server.server_address[0])
```

```text
つないでいる先： 127.0.0.1
```

呼ぶ側の道具は、第3回と同じ形です。`build_opener(ProxyHandler({}))` は、「中継の計算機（プロキシ）を通さず、直接つなぐ」という指定です。返事は、`(ステータスコード, 中身の文字)` で返します。

```python
opener = urllib.request.build_opener(urllib.request.ProxyHandler({}))

def call(path, method="GET", data=None, headers=None):
    url = f"http://127.0.0.1:{port}{path}"
    headers = dict(headers or {})
    body = None
    if data is not None:
        body = json.dumps(data, ensure_ascii=False).encode("utf-8")
        headers["Content-Type"] = "application/json"
    req = urllib.request.Request(url, data=body, headers=headers, method=method)
    try:
        with opener.open(req) as res:
            return res.status, res.read().decode("utf-8")
    except urllib.error.HTTPError as e:
        return e.code, e.read().decode("utf-8")

good_headers = {"Authorization": "Bearer " + os.environ["CLUB_API_KEY"]}

responses = []
responses.append(call("/api/notes"))                              # 鍵なし
responses.append(call("/api/notes", headers=good_headers))        # 正しい鍵
responses.append(call("/login", "POST", {"user": "ken", "password": "ho3Qv7zXn1Ls"}))   # 正しい
responses.append(call("/login", "POST", {"user": "ken", "password": "ho3Qv7zXn1Lt"}))   # 違うパスワード
responses.append(call("/login", "POST", {"user": "nobody", "password": "ho3Qv7zXn1Ls"}))  # いない人

for r in responses:
    print(r)
print("違うパスワードと、いない人の返事は同じか：", responses[3] == responses[4])
```

```text
(401, '{"error": "鍵がないか、正しくありません"}')
(200, '["第3回の読書会は、水曜日の 18 時からです。", "本は、各自で用意します。"]')
(200, '{"ok": true}')
(401, '{"error": "ユーザー名かパスワードが違います"}')
(401, '{"error": "ユーザー名かパスワードが違います"}')
違うパスワードと、いない人の返事は同じか： True
```

確かめられたことは、次のとおりです。

- 鍵がないと、お知らせは見られません（401）
- 正しい鍵なら、お知らせが返ります
- ログインは、正しいパスワードのときだけ通り、ユーザーがいないときと、パスワードが違うときの返事は、同じです

もう 1 つ、**返事の中に、秘密が混ざっていないか**も、点検します。上の点検で使った `scan` を、そのまま、返事の文字にも使えます。`scan` はファイルの辞書を受け取るので、`{名前: 中身 for … in …}` という辞書を作る短い書き方で、返事を `{"返事1": 中身, …}` の形にしてから渡します。

```python
as_files = {f"返事{i + 1}": text for i, (status, text) in enumerate(responses)}
found = scan(as_files)
print("返事の中で見つかった数：", len(found))
```

```text
返事の中で見つかった数： 0
```

### やってみよう

次のセルを動かし、鍵が違うとどうなるか、見ましょう。`"wrong-key"` をほかの半角の英数字に変えても試せます（日本語などの全角の文字は、この形では送れず、エラーになります）。確かめたら、このセルを消して（または、中身を消して）、元に戻しておきましょう。

```python
print(call("/api/notes", headers={"Authorization": "Bearer wrong-key"}))
```

```text
(401, '{"error": "鍵がないか、正しくありません"}')
```

## もう一度、まとめて点検する

直す前と、直したあとを、同じ点検で比べます。

```python
for label, files in [("直す前", project), ("直したあと", fixed)]:
    n1 = len(scan(files))
    n2 = len(link_problems(files, official))
    print(f"{label}：秘密・個人情報 {n1} 件、公式でないリンク {n2} 件")
```

```text
直す前：秘密・個人情報 5 件、公式でないリンク 2 件
直したあと：秘密・個人情報 0 件、公式でないリンク 0 件
```

コードで探せるものは、0 件になりました。でも、**これで「安全」と言えるわけではありません**。コードでは探せないもの、探しても見落とすものが残っています。公開する前に、**人の目で**、次の項目を見ます。

```python
human_checks = [
    "名前や、組み合わせで人を指せる情報（形では探せない。第5回）",
    "写真に入っている位置情報（第5回）",
    "形の変わった鍵や、短い鍵（形で探せない。この回の点検1）",
    "リンク先のページの中身（ホスト名だけでは分からない。第6回）",
    "公開した後で、漏れていたと分かったときの動き方（鍵を無効にして作り直す。第4回）",
]
for item in human_checks:
    print("□", item)
```

```text
□ 名前や、組み合わせで人を指せる情報（形では探せない。第5回）
□ 写真に入っている位置情報（第5回）
□ 形の変わった鍵や、短い鍵（形で探せない。この回の点検1）
□ リンク先のページの中身（ホスト名だけでは分からない。第6回）
□ 公開した後で、漏れていたと分かったときの動き方（鍵を無効にして作り直す。第4回）
```

最後に、練習用のサーバーを止めます。

```python
server.shutdown()
server.server_close()
print("サーバーを止めました")
```

```text
サーバーを止めました
```

## 点検のコツ

- 点検は、**公開する前**にやる。公開したあとで見つかった鍵は、公開されていた、と考える
- 「コードで探す」点検は、**見つけるきっかけ**にすぎない。見つからないことは、安全の証拠ではない
- 直すときは、**元に戻せる形で**直す（この回では、`project` と `fixed` を分けました）
- 鍵、パスワード、個人情報は、点検の結果にも、AI への質問にも、**そのまま出さない**

## 例題

ここまでに作った `patterns`、`scan`、`extract_links`、`is_official`、`link_problems`、`project`、`fixed`、`official` を使います。上から順に、すべてのセルを動かしてから、取り組んでください（サーバーは止めてあります）。

### 問1（コードを少し変える）

`patterns` に、形の違う鍵（`ghp_` で始まる、英数字 10 文字以上）の形を `"別の鍵"` という名前で足し、次のダミーのファイルを `scan` で点検して、結果を表示してください。

```python
memo = {"memo.txt": 'TOKEN = "ghp_DUMMYabcdefghij1234"'}
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。Python の辞書 `patterns` に、新しい項目を足す書き方と、足したあとの `scan` が動く理由を、答えは言わずに、ヒントを 1 つだけください。」

### 問2（自分で書く）

文章と公式のホスト名を受け取って、**公式ではないリンクだけ**のリストを返す関数 `bad_links(text, official)` を書いてください。次の文章で、2 つ見つかることを確かめます。

```python
text_q2 = "手順は https://www.example.com/howto 、申込は https://example.com.apply-test.test/form 、連絡は https://www.exarnple.com/ まで。"
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。Python で、リストの要素のうち条件に合わないものだけを新しいリストに集める書き方を、答えは言わずに、ヒントを 1 つだけください。」

### 問3（自分で書く）

`scan` と `link_problems` を使って、公開前の点検をひとまとめにした関数 `precheck(files, official="example.com")` を書いてください。見つかった数を表示し、**0 件なら True、1 件以上なら False** を返します。0 件のときも、「人の目の項目も見てください」と一言表示します。`project` と `fixed` で、動かしてみましょう。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。Python で、2 つのリストの長さの合計を数えて、0 かどうかで `True` か `False` を返す関数の作り方を、答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- 公開前の点検は、「秘密と個人情報を探す」「リンクを確かめる」「直す（鍵は作り直してコードの外へ、パスワードはハッシュで）」「手元で動かして確かめる」の順に、1 つずつやる。第1回から第6回の道具の組み合わせで、できる
- コードで探せるのは、形のあるものだけ。**見つからなかったことは、安全の証拠ではない**。人の目で見る項目を、残しておく
- 通信を試すときは、`127.0.0.1` の、自分の中だけで。鍵がないと入れないこと、返事に秘密が混ざらないことも、確かめられる

## 解答

### 問1の解答

```python
patterns["別の鍵"] = r"ghp_[A-Za-z0-9]{10,}"
memo = {"memo.txt": 'TOKEN = "ghp_DUMMYabcdefghij1234"'}
print(scan(memo))
```

```text
[('memo.txt', 1, '別の鍵')]
```

辞書に項目を足すだけで、`scan` は、足した形も探します（`scan` は、`patterns` の中身を、1 つずつ使うためです）。ただし、足した形に合わない鍵は、やはり見つかりません。

### 問2の解答

```python
def bad_links(text, official):
    result = []
    for link in extract_links(text):
        if not is_official(link, official):
            result.append(link)
    return result

text_q2 = "手順は https://www.example.com/howto 、申込は https://example.com.apply-test.test/form 、連絡は https://www.exarnple.com/ まで。"
print(bad_links(text_q2, "example.com"))
```

```text
['https://example.com.apply-test.test/form', 'https://www.exarnple.com/']
```

1 つ目は公式で、残りの 2 つが見つかります。`example.com.apply-test.test` は、右の端が `apply-test.test` で、`exarnple.com` は、`m` が `r` と `n` の 2 文字に置き換えられています。

### 問3の解答

```python
def precheck(files, official="example.com"):
    n = len(scan(files)) + len(link_problems(files, official))
    print("見つかった数：", n)
    if n == 0:
        print("コードで探せるものは、ありませんでした。人の目の項目も、見てください")
    return n == 0

print(precheck(project))
print(precheck(fixed))
```

```text
見つかった数： 7
False
見つかった数： 0
コードで探せるものは、ありませんでした。人の目の項目も、見てください
True
```

`precheck` が `True` を返しても、「公開してよい」という意味にはなりません。コードで探せる範囲では、見つからなかった、という意味だけです。

教材10「ネットワークとセキュリティ」の「基本」は、この回で終わりです。守る道具は、使いながら、少しずつ身につけていきましょう。

続きの「手を動かして確かめる」（第8回から）は、Python で実際に名前を引いたり暗号を動かしたりして、ここまでに読んだことを確かめる回です。教材1 第1部を終えてから進んでください。

次の回：第8回「名前から IP アドレスを調べる（DNS）」
