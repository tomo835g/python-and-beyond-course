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

# 教材10「ネットワークとセキュリティ」第13回　メールの送り主を確かめる

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/10_security/13_email_sender.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- メールの差出人（From）は送る人が自由に書けることを、`email` モジュールで（送らずに）メールを作って確かめられる。届いたメールのヘッダーを `email.parser` で読み、どこを見ればよいか説明できる
- SPF・DKIM・DMARC がそれぞれ何を確かめるか説明でき、`dnspython` で、公開されているドメインの設定を引いて読める
- それでも防げないこと（よく似たドメイン、表示名だけの偽装、乗っ取られた本物のアカウント）を説明できる

## 先に済ませておく回

- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第13回「エラーの読み方と直し方」（`try` と `except` も使います）
- 教材10 第8回「名前から IP アドレスを調べる（DNS）」（`dnspython` と TXT レコードの引き方。この回はその続きです）
- 教材10 第11回「暗号の仕組み2：公開鍵と電子署名」（秘密鍵で署名し、公開鍵で確かめる仕組み。DKIM はその応用です）

教材10 の第1〜7回は「基本」で、第8回「名前から IP アドレスを調べる（DNS）」からが、Python で実際に確かめる「手を動かして確かめる」です。基本の回を読んでいなくても、教材1 第1部を終えていれば進められますが、第6回「だまされないために」は、先に読んでおくと分かりやすくなります。第9回「ハッシュで改ざんを見つける」も、DKIM の「本文のハッシュ」のところで一言ふれます。

## 外への通信と、メールについて

この回で外（インターネット）に問い合わせるのは、**DNS の TXT レコードを引く**ことだけです。第8回と同じ、公開されている名前を 1 つ聞くだけの問い合わせです。引く名前は、`example.com`・`example.org` のような説明用の名前と、`gmail.com`・`google.com`・`github.com` のような、誰もが知っている大手のドメインです。大手のドメインの SPF や DMARC の設定は、**誰が引いてもよい公開の情報**で、メールを送るサーバーが世界中から引けるように置かれています。

次のことは、この回では**しません**。

- メールを**送りません**。この回で作るメールは、Python の中で文字として作って、画面に表示するだけです
- メールのサーバーに、SMTP（メールを送る決まり）でつなぎません
- ほかのコンピュータを次々に調べて回る（スキャン）ことはしません

また、**見本のメールに出てくるドメインは、作り話に使ってよいと決められている名前**（`example.com`・`example.org`・`example.net`）だけで、IP アドレスも、説明用に取ってある `192.0.2.0/24`・`198.51.100.0/24`・`203.0.113.0/24` だけです。ここに出てくる「メール」は、全部この教材の中で作った見本です。

ネットワークにつながっていない環境でも、コードが止まらないよう、問い合わせは `try` と `except` で囲み、うまくいかなかった理由を文で表示します。大手のドメインの設定は、**実行した時点で変わります**。本文に書いてある値は、書いた時点（2026年12月）の一例です。

最初に、この回で使う道具を入れます（第8回と同じです）。

```python
!pip install -q dnspython
```

## 差出人は、自由に書ける

メールの「差出人」の欄（`From`）には、**誰でも、何でも書けます**。郵便の便せんの末尾に、好きな名前を書けるのと同じです。Python の標準の `email` モジュールで、差出人を `support@example.com` にしたメールを作ってみます。**作るだけで、送りません**。

```python
from email.message import EmailMessage
from email.utils import formataddr, parseaddr

fake = EmailMessage()
fake["From"] = formataddr(("Example Bank Support", "support@example.com"))
fake["To"] = "student@example.org"
fake["Subject"] = "Your account will be suspended"
fake["Date"] = "Sun, 13 Dec 2026 09:00:00 +0900"
fake.set_content("Please confirm your password within 24 hours.\nhttps://example.com.verify-login.example.net/\n")

print(fake.as_string())
```

```text
From: Example Bank Support <support@example.com>
To: student@example.org
Subject: Your account will be suspended
Date: Sun, 13 Dec 2026 09:00:00 +0900
Content-Type: text/plain; charset="utf-8"
Content-Transfer-Encoding: 7bit
MIME-Version: 1.0

Please confirm your password within 24 hours.
https://example.com.verify-login.example.net/
```

`EmailMessage` は、1 通のメールを表す部品で、`fake["From"] = ...` のように、辞書と似た書き方で**ヘッダー**（差出人・宛先・件名などの行）を設定します。`set_content` が本文です。`as_string()` で、メールが実際に流れるときの文字の形にできます。

ここで、`example.com` の持ち主に、頼んだことは何もありません。ログインも、鍵も、要りませんでした。**差出人の欄は、メールを送る側が自分で書く文字**で、書いた内容が本当かどうかを、メールの形そのものは確かめていません。

さらに、`From` には「**表示名**」と「**アドレス**」の 2 つが入ります。表示名も自由なので、表示名の中に、別のメールアドレスを書くこともできます。

```python
tricky = EmailMessage()
tricky["From"] = formataddr(("support@example.com", "info@example.net"))
print(tricky["From"])

name, address = parseaddr(tricky["From"])
print("表示名      :", name)
print("アドレス    :", address)
print("ドメイン    :", address.rpartition("@")[2])
```

```text
"support@example.com" <info@example.net>
表示名      : support@example.com
アドレス    : info@example.net
ドメイン    : example.net
```

`parseaddr` は、`From` のような行を、表示名とアドレスに分ける関数です。`rpartition("@")` は、文字列を**最後の** `@` で 3 つに分けるので、`[2]` がドメイン（`@` の右側）になります。メールのアプリは、画面の幅が狭いと、**表示名しか出さない**ことがあります。このメールは、見た目は `support@example.com` ですが、本当の送り元のドメインは `example.net` です。第6回「だまされないために」で見た「URL の右の端を読む」のと同じで、メールも**アドレスの `@` の右側のドメインを見る**のが基本です。

### やってみよう

`fake` の `From` の表示名を、`"Example Bank"` に変えて、もう一度 `as_string()` を表示してみましょう。`From` の行だけが変わることを確かめます。上のセルの `fake["From"] = ...` の行を書き換えて、セルごと動かし直してください（新しいセルで `fake["From"] = ...` をもう一度書くと、差出人の行は 1 つしか持てないので、`ValueError` になります）。

## メールの「ヘッダー」を読む

差出人は偽れるとして、受け取った側は何を手がかりにすればよいのでしょうか。手がかりは、メールの**ヘッダー**の中にあります。ふだん見るメールのアプリは、ヘッダーのごく一部しか表示しませんが、ほとんどのアプリには、「元のメッセージを表示」のような、ヘッダー全部を見る機能があります（名前や場所は、アプリによって違います）。

次は、この教材の中で作った、**見本のメール**です（作り話で、実在のものではありません）。メールを受け取ったサーバー `mx.example.org` が、ヘッダーに記録を足していった、という想定です。

```python
good_mail = """\
Return-Path: <bounce@example.net>
Authentication-Results: mx.example.org;
\tspf=pass smtp.mailfrom=example.net;
\tdkim=pass header.d=example.net header.s=sel2026;
\tdmarc=pass header.from=example.net
Received: from relay.example.net (relay.example.net [203.0.113.25])
\tby mx.example.org (Postfix) with ESMTPS id 4F2A1
\tfor <student@example.org>; Sun, 13 Dec 2026 09:00:05 +0900
Received: from [192.0.2.44] (unknown [192.0.2.44])
\tby relay.example.net (Postfix) with ESMTPSA id 9C3B7;
\tSun, 13 Dec 2026 09:00:03 +0900
DKIM-Signature: v=1; a=rsa-sha256; c=simple/simple; d=example.net; s=sel2026;
\th=from:to:subject:date; bh=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX=;
\tb=YYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYY
From: Example Shop <news@example.net>
To: student@example.org
Subject: December news
Date: Sun, 13 Dec 2026 09:00:00 +0900

Hello! This month's news is here.
"""
```

見た目は長いですが、1 行 1 行に意味があります。まず、`email.parser` で、文字のメールを、ヘッダーを引ける形にします。

```python
from email.parser import Parser

msg = Parser().parsestr(good_mail)

for key, value in msg.items():
    print(key, "：", " ".join(value.split())[:70])
```

```text
Return-Path ： <bounce@example.net>
Authentication-Results ： mx.example.org; spf=pass smtp.mailfrom=example.net; dkim=pass header.d
Received ： from relay.example.net (relay.example.net [203.0.113.25]) by mx.exampl
Received ： from [192.0.2.44] (unknown [192.0.2.44]) by relay.example.net (Postfix
DKIM-Signature ： v=1; a=rsa-sha256; c=simple/simple; d=example.net; s=sel2026; h=from:t
From ： Example Shop <news@example.net>
To ： student@example.org
Subject ： December news
Date ： Sun, 13 Dec 2026 09:00:00 +0900
```

`Parser().parsestr(...)` は、メールの文字を、`EmailMessage` に近い部品（`Message`）にします。`msg.items()` で、ヘッダーの名前と値の組が、上から順に取れます。値の途中の改行とタブ（長い行の折り返し）は、`" ".join(value.split())` で 1 つの空白にそろえ、先頭の 70 文字だけを表示しています。ファイルから読むときは、`BytesParser` や `email.message_from_bytes` も使えます。

主なヘッダーの読み方は、次のとおりです。

| ヘッダー | 中身 | 誰が書くか |
| --- | --- | --- |
| `From` | 画面に出る差出人 | **送る人が自由に書く** |
| `Return-Path` | 届かなかったときの返し先（「封筒」の差出人） | 受け取ったサーバーが、送る側の申告を書き写す |
| `Received` | どのサーバーを通ってきたかの記録 | 通ったサーバーが、**1 つずつ足す** |
| `Authentication-Results` | SPF・DKIM・DMARC を確かめた結果 | 受け取ったサーバーが書く |
| `DKIM-Signature` | 送る側のサーバーが付けた署名 | 送る側のサーバー |

郵便にたとえると、**便せんに書かれた差出人**が `From`、**封筒に書かれた差出人**が `Return-Path` です。ふだん見るのは便せんだけで、封筒の差出人は、メールのアプリには出ないことが多いのですが、ここに違いが出ると、手がかりになります。

`Received` は、メールが通ったサーバーごとに、**上に足されていく**ので、**一番下が最初、一番上が最後（自分のサーバー）**です。時間の順に読むなら、下から上へ読みます。

```python
received = msg.get_all("Received")        # Received は何本もあるので、get_all で全部取る
for line in reversed(received):          # 下（最初）から上（最後）の順にする
    print("・", " ".join(line.split()))
```

```text
・ from [192.0.2.44] (unknown [192.0.2.44]) by relay.example.net (Postfix) with ESMTPSA id 9C3B7; Sun, 13 Dec 2026 09:00:03 +0900
・ from relay.example.net (relay.example.net [203.0.113.25]) by mx.example.org (Postfix) with ESMTPS id 4F2A1 for <student@example.org>; Sun, 13 Dec 2026 09:00:05 +0900
```

最初の行は、送った人のパソコン（`192.0.2.44`）から、送る側のサーバー `relay.example.net` に渡ったところ、次の行は、そこから受け取る側のサーバー `mx.example.org` に渡ったところです。`[203.0.113.25]` は、`mx.example.org` が実際に見た相手の IP アドレスです。受け取るサーバーは、この IP アドレスを逆引きして、出てきた名前を正引きで確かめる（第8回「名前から IP アドレスを調べる（DNS）」で見たやり方）ことも、手がかりの 1 つにしています。ただし、**自分のサーバーより下の `Received` は、送る側が偽って書き足すこともできる**ので、確かなのは、自分のサーバーが書いた一番上の行だけです。

次は、`Authentication-Results` の読み方です。**受け取ったサーバーが、メールを確かめた結果**を書く行です。`spf=pass` のように、確かめた仕組みの名前と、結果が並びます。この行を、Python で読みやすくします。

```python
import re

def parse_auth(value):
    # Authentication-Results から、spf・dkim・dmarc の結果を辞書にして返す
    value = " ".join(value.split())
    return dict(re.findall(r"\b(spf|dkim|dmarc)=(\w+)", value))

print(parse_auth(msg["Authentication-Results"]))
```

```text
{'spf': 'pass', 'dkim': 'pass', 'dmarc': 'pass'}
```

`re.findall` は、文字の中から、決めた形に合う部分を全部取り出す関数です。ここの `(spf|dkim|dmarc)=(\w+)` は、「`spf=` か `dkim=` か `dmarc=` の後ろに、英字や数字が続く部分」という意味です。`|` は「または」、`\w+` は「英字・数字・`_` が 1 文字以上続く」、先頭の `\b` は「単語の切れ目」（`xspf=` のような途中からは拾わない）を表し、`( )` で囲んだ 2 か所が組になって取り出されます（これは**正規表現**という、文字の形を決めて探す道具（`re` モジュール）です。教材1 第1部では扱っていないので、ここでは書き写して使えば十分です）。

結果の主な言葉は、`pass`（確かめられた）、`fail`（確かめられなかった）、`none`（その仕組みの設定が無い、または署名が無い）、`softfail`（失敗だが、強く断らない）などです。

**この行は、誰が書いたかが大事です**。この行は、自分のメールを受け取ったサーバーが書いた場合にだけ、信用できます。**送る側が、最初から偽の `Authentication-Results` を書いて送ってくる**ことも、できてしまうからです。ふつう、受け取るサーバーは、行の先頭にある**サーバーの名前**（上の例の `mx.example.org`）で、自分が書いた行かを区別し、外から来た同名の行を消します。次に、偽の行が混ざったメールで、見分け方を見ます。

## 偽装メールのヘッダーを読む

次の見本は、**差出人を `example.com` の銀行に見せかけた偽のメール**です。ヘッダーには、受け取ったサーバー（`mx.example.org`）が書いた `Authentication-Results` と、**送った側が書き足した偽の**1 行が入っています。

```python
spoof_mail = """\
Return-Path: <mailer@example.net>
Authentication-Results: mx.example.org;
\tspf=pass smtp.mailfrom=example.net;
\tdkim=none;
\tdmarc=fail (p=reject) header.from=example.com
Received: from bulk.example.net (bulk.example.net [198.51.100.7])
\tby mx.example.org (Postfix) with ESMTP id 71D0C
\tfor <student@example.org>; Sun, 13 Dec 2026 09:10:20 +0900
Authentication-Results: trusted.example.com; spf=pass; dkim=pass; dmarc=pass
From: Example Bank <support@example.com>
To: student@example.org
Subject: Your account will be suspended
Date: Sun, 13 Dec 2026 09:10:00 +0900

Please confirm your password within 24 hours.
"""

spoof = Parser().parsestr(spoof_mail)

def my_auth_results(message, my_server):
    # 自分のサーバー（my_server）が書いた Authentication-Results だけを取り出す
    for value in message.get_all("Authentication-Results", []):
        server_name = value.split(";")[0].strip()      # 先頭の「サーバーの名前」
        if server_name == my_server:
            return parse_auth(value)
    return None

print("全部の行        :", [parse_auth(v) for v in spoof.get_all("Authentication-Results")])
print("自分のサーバーの行:", my_auth_results(spoof, "mx.example.org"))
```

```text
全部の行        : [{'spf': 'pass', 'dkim': 'none', 'dmarc': 'fail'}, {'spf': 'pass', 'dkim': 'pass', 'dmarc': 'pass'}]
自分のサーバーの行: {'spf': 'pass', 'dkim': 'none', 'dmarc': 'fail'}
```

`get_all` は、同じ名前のヘッダーが何本あっても、全部のリストで返します（上から順です。自分のサーバーの行は、受け取ったときに一番上の近くに足されるので、`my_auth_results` は、上から見て最初に見つかった行を使います）。2 本目は、`trusted.example.com`（受け取ったサーバーとは別の名前）が書いたことになっていて、`pass` が並んでいますが、**自分のサーバーの名前の行ではない**ので、読みません。自分のサーバーの行を読むと、次のことが分かります。

- `spf=pass`：送ってきたサーバーは、`example.net` の**送ってよい一覧**に入っていた（`Return-Path` の `example.net` について、です）
- `dkim=none`：署名が、付いていなかった
- `dmarc=fail`：**`From` のドメイン（`example.com`）と、SPF が確かめた `example.net` が、そろっていなかった**

SPF は `pass` でも、全体としては、`dmarc=fail` です。これが、次の節からの話の中心です。それぞれの仕組みが何を確かめるのかを、順に見ていきます。

## 3 つの仕組み：SPF・DKIM・DMARC

差出人の偽装を防ぐために、メールには、3 つの仕組みが組み合わせて使われます。どれも、**確かめる材料を DNS の TXT レコードに置く**のが共通の特徴です（第8回「名前から IP アドレスを調べる（DNS）」で見ました）。

| 仕組み | 確かめること | どのドメインについて | DNS の置き場所 |
| --- | --- | --- | --- |
| SPF | 送ってきたサーバーの IP アドレスが、**送ってよい一覧**に入っているか | `Return-Path`（封筒）のドメイン | そのドメイン自身の TXT |
| DKIM | **署名**が、公開鍵で確かめられるか（本文や一部のヘッダーが、途中で変わっていないか） | `DKIM-Signature` の `d=` のドメイン | `選択子._domainkey.ドメイン` の TXT |
| DMARC | SPF か DKIM が通り、そのドメインが **`From` のドメインとそろっている**か。だめなとき、どうするか | `From` のドメイン | `_dmarc.ドメイン` の TXT |

TXT レコードを引いて、**読みやすい文字のリスト**にする関数を、まず作ります。第8回の `lookup` と同じ考え方で、失敗しても止まらないようにします。

```python
import dns.resolver
import dns.exception

def txt_records(name):
    # name の TXT レコードを引いて、(文字のリスト, うまくいかなかった理由の文) を返す
    try:
        answer = dns.resolver.resolve(name, "TXT", lifetime=5)
    except dns.resolver.NXDOMAIN:
        return [], "その名前は存在しません"
    except dns.resolver.NoAnswer:
        return [], "名前はあるが、TXT のレコードはありません"
    except dns.exception.Timeout:
        return [], "返事が来ませんでした（ネットワークを確かめてください）"
    except Exception as e:
        return [], "引けませんでした（" + type(e).__name__ + "）"
    # 長い TXT は 255 文字ごとに区切られて入っているので、つなぎ直す
    texts = [b"".join(rd.strings).decode("utf-8", "replace") for rd in answer]
    return texts, ""
```

TXT レコードは、1 つが 255 バイトまでの文字を、いくつか並べた形をしています。`rd.strings` は、その区切りごとの `bytes` のタプルで、`b"".join(...)` でつなぎ直して、文字にしています（`bytes` は、第11回「暗号の仕組み2：公開鍵と電子署名」で出てきた、バイトの並びです）。

また、「`名前=値; 名前=値; ...`」の形で書かれた設定（DKIM や DMARC で使います）を、辞書にする関数も作っておきます。

```python
def parse_tags(text):
    # "v=DMARC1; p=reject; ..." のような文字を、{"v": "DMARC1", "p": "reject", ...} にする
    tags = {}
    for part in text.split(";"):
        if "=" in part:
            key, value = part.split("=", 1)
            tags[key.strip()] = value.strip()
    return tags

print(parse_tags("v=DMARC1; p=reject; rua=mailto:report@example.com"))
```

```text
{'v': 'DMARC1', 'p': 'reject', 'rua': 'mailto:report@example.com'}
```

`split("=", 1)` は、**最初の `=` だけ**で 2 つに分けます（値の中に `=` があっても、そこでは分けません。たとえば、DKIM の公開鍵の文字は、`=` で終わることがあります）。

## SPF：送ってよいサーバーの一覧

SPF（Sender Policy Framework）は、ドメインの持ち主が、「**うちの名前でメールを送ってよいのは、このサーバーたちだけ**」という一覧を、TXT レコードに置いておく仕組みです。受け取るサーバーは、メールを渡してきたサーバーの IP アドレスが、`Return-Path` のドメインの一覧に入っているかを見ます。

まず、`example.com` を引いて、読んでみます（第8回で、1 度見ました）。

```python
texts, note = txt_records("example.com")
for t in texts:
    print(t)
if note:
    print(note)
```

```text
_k2n1y4vw3qtb4skdx9e7dxt97qrmmq9
v=spf1 -all
```

`v=spf1 -all` と書かれた行が SPF です（ほかの行は、持ち主の確認などに使う、別の文字です。行の並ぶ順番は、引くたびに変わることがあります）。読み方は次のとおりです。

| 書き方 | 意味 |
| --- | --- |
| `v=spf1` | これは SPF の設定、という印（必ず最初） |
| `ip4:203.0.113.0/24` | この IPv4 の範囲のサーバーは送ってよい（`ip6:` は IPv6） |
| `include:ドメイン` | そのドメインの一覧も、ここに含める（メールの業者に頼んでいるとき） |
| `redirect=ドメイン` | 一覧は、そのドメインのものを使う |
| `a`・`mx` | そのドメインの A レコードや MX レコードのサーバーも送ってよい |
| `-all` | 上のどれでもなければ、**断る**（`fail`）。最後に置く |
| `~all` | 上のどれでもなければ、**怪しいが断りはしない**（`softfail`） |
| `?all` | 何も言わない（`neutral`） |

`example.com` の `v=spf1 -all` は、「送ってよいサーバーは**1 つも無い**」という意味です。メールを使わない名前が、自分の名前でのなりすましを防ぐための書き方で、第8回で見た MX の `0 .`（メールを受け取るサーバーが無い）と同じ考え方です。

では、読んだ一覧で、あるサーバーの IP アドレスが「送ってよい」かどうかを、自分で確かめてみます。標準ライブラリの `ipaddress` で、IP アドレスが範囲に入っているかを調べられます。実際の SPF の判定には、もっと細かい決まりがありますが、ここでは、`ip4`・`ip6`・`all` だけを扱う、小さな判定にします。

```python
import ipaddress

QUALIFIER = {"+": "pass", "-": "fail", "~": "softfail", "?": "neutral"}

def spf_simple(spf, ip):
    # SPF の文字 spf を上から順に見て、IP アドレス ip の判定（pass や fail）を返す
    addr = ipaddress.ip_address(ip)
    for term in spf.split()[1:]:                 # 最初の v=spf1 は飛ばす
        qualifier = "+"                          # 何も付いていなければ + （通す）
        if term[0] in "+-~?":
            qualifier, term = term[0], term[1:]
        if term.startswith(("ip4:", "ip6:")):
            network = ipaddress.ip_network(term[4:], strict=False)
            if addr.version == network.version and addr in network:
                return QUALIFIER[qualifier]
        elif term == "all":
            return QUALIFIER[qualifier]
        # include・a・mx などは、ここでは扱わずに飛ばす
    return "neutral"

my_spf = "v=spf1 ip4:203.0.113.0/24 ip4:198.51.100.7 -all"
for ip in ["203.0.113.25", "198.51.100.7", "198.51.100.8", "192.0.2.44"]:
    print(ip, "→", spf_simple(my_spf, ip))
```

```text
203.0.113.25 → pass
198.51.100.7 → pass
198.51.100.8 → fail
192.0.2.44 → fail
```

一覧は**上から順に**見て、**最初に当てはまった項目で決まる**ところが、ポイントです。`ip4:203.0.113.0/24` は、`203.0.113.0` から `203.0.113.255` までの範囲です。どれにも当てはまらなければ、最後の `-all` で `fail` になります。

次は、実際のドメインです。`gmail.com` の SPF を引いてみます。

```python
texts, note = txt_records("gmail.com")
gmail_spf = [t for t in texts if t.startswith("v=spf1")]
print("gmail.com       :", gmail_spf[0] if gmail_spf else note)
```

```text
gmail.com       : v=spf1 redirect=_spf.google.com
```

`gmail.com` の一覧は、`redirect=` で、別の名前（`_spf.google.com`）に置かれた一覧を使う、と書いてあります（書いた時点）。大手のドメインは、このように、一覧を別の名前に置いたり、`include:` で、メールの業者の一覧を呼び込んだりすることがよくあります。その先も引いて、さきほどの `spf_simple` で判定してみます。

```python
texts, note = txt_records("_spf.google.com")
google_spf = [t for t in texts if t.startswith("v=spf1")]
if google_spf:
    print("_spf.google.com :", google_spf[0][:70], "...")
    for ip in ["74.125.0.1", "203.0.113.9"]:
        print(ip, "→", spf_simple(google_spf[0], ip))
else:
    print("_spf.google.com :", note)
```

```text
_spf.google.com : v=spf1 ip4:74.125.0.0/16 ip4:192.178.47.0/24 ip4:192.179.92.0/22 ip4:2 ...
74.125.0.1 → pass
203.0.113.9 → softfail
```

`74.125.0.1` は、書いた時点で一覧の最初にあった範囲（`74.125.0.0/16`）に入るので `pass` です。`203.0.113.9` は、説明用に取ってある IP アドレスで、実在のサーバーのものではないので、一覧に無く、最後の `~all` で `softfail` になりました。一覧の中身は、実行した時点で変わります。ネットワークにつながらない環境では、理由の文だけが表示されます。

本物の SPF の判定では、`include:` や `redirect=` の先を、さらにその先まで、順にたどります。このとき、**DNS を引く必要がある項目（`include`・`redirect`・`a`・`mx` など）は、1 回の判定で合わせて 10 個まで**、という決まりがあります。超えると、SPF は「判定できない」（`permerror`、設定の誤り）になります。1 通のメールを確かめるために、DNS への問い合わせが際限なく増えないようにするための上限です。

SPF が見るのは、`From`（便せん）ではなく、**`Return-Path`（封筒）のドメイン**です。だから、偽装する人が、**自分で持っているドメイン**を `Return-Path` にして、自分のサーバーから送れば、SPF は `pass` になります。さきほどの偽装メールが、`spf=pass` だったのは、このためです。`From` とのつながりを見るのが、DMARC の役目です。

### やってみよう

`my_spf` の文字を `"v=spf1 ip4:192.0.2.0/24 ~all"` に変えて、`192.0.2.44` と `203.0.113.25` の結果を表示してみましょう。`softfail` と `pass` が、どちらに出るか考えてから動かします。

## DKIM：署名で、本文が変わっていないことを確かめる

SPF は「どのサーバーから来たか」を見ましたが、DKIM（DomainKeys Identified Mail）は、メールそのものに**電子署名**を付けます。第11回「暗号の仕組み2：公開鍵と電子署名」で見た、「**秘密鍵で署名し、公開鍵で確かめる**」仕組みが、そのまま使われています。

- 送る側のドメインのサーバーが、メールの本文と主なヘッダーから署名を作り、`DKIM-Signature` というヘッダーに入れる。**秘密鍵は、そのサーバーだけが持つ**
- 受け取る側は、`DKIM-Signature` に書かれた**ドメイン（`d=`）と選択子（`s=`）**から、DNS の `選択子._domainkey.ドメイン` を引き、そこに TXT で置かれた**公開鍵**を取り出して、署名を確かめる

署名の鍵の種類は、RSA が多く、Ed25519 の署名（第11回で動かしたものです）も使えます。DKIM の鍵を配る方法に、第12回「HTTPS と証明書を確かめる」の認証局は出てきません。**DNS が、公開鍵の置き場所**です。

見本のメールの `DKIM-Signature` を読んでみます。

```python
dkim_value = "".join(msg["DKIM-Signature"].split())      # 空白と改行を全部取る
dkim = parse_tags(dkim_value)

print("署名したドメイン d :", dkim["d"])
print("選択子 s           :", dkim["s"])
print("方式 a             :", dkim["a"])
print("署名に入れたヘッダー h:", dkim["h"])
print("公開鍵を引く名前   :", dkim["s"] + "._domainkey." + dkim["d"])
print("本文のハッシュ bh  :", dkim["bh"][:20] + "...")
print("署名 b             :", dkim["b"][:20] + "...")
```

```text
署名したドメイン d : example.net
選択子 s           : sel2026
方式 a             : rsa-sha256
署名に入れたヘッダー h: from:to:subject:date
公開鍵を引く名前   : sel2026._domainkey.example.net
本文のハッシュ bh  : XXXXXXXXXXXXXXXXXXXX...
署名 b             : YYYYYYYYYYYYYYYYYYYY...
```

- `d=`：署名したドメイン。DMARC は、この `d=` が `From` のドメインとそろっているかを見ます
- `s=`：**選択子**。1 つのドメインが、複数の鍵を使い分けられるように、鍵に付ける名前です（古い鍵を新しい鍵に取り替えるときなどに使います）。**選択子は、メールのヘッダーを見ないと分かりません**。DNS から、鍵の一覧を取ることは、できません
- `a=`：署名の方式。`rsa-sha256` は、SHA-256 でハッシュを作り、RSA で署名する、という意味です
- `h=`：署名に含めたヘッダーの名前。`from` が入っていることが、大事です
- `bh=`：**本文のハッシュ**（SHA-256 の結果を、文字にしたもの）
- `b=`：署名そのもの

`bh=` は、本文を、第9回「ハッシュで改ざんを見つける」で見た SHA-256 にかけ、その 32 バイトを `base64`（バイトを英字・数字・記号の文字にする決まり）で文字にしたものです（この見本の `bh=` は、仮の文字です）。本文が 1 文字でも変わると、ハッシュが変わり、`bh=` と合わなくなります。`c=simple/simple` は、ハッシュや署名を作る前に、ヘッダーと本文の空白や改行をどうそろえるかの決まりで、`simple` は「ほとんどそのまま使う」です。

実際の DKIM は、この本文のハッシュに加え、`h=` に挙げたヘッダー（と、`DKIM-Signature` 自身）を決まった形に並べたものに、**秘密鍵で署名**し、その結果が `b=` に入ります。受け取る側は、同じ手順で並べたものと公開鍵で、署名を確かめます。

署名の**検証を、自分で書く**のは、ヘッダーの並べ方や空白の扱いの細かい決まりがあって、大変なので、この回では書きません。ふつうのメールの受け取り側のサーバーや、`dkimpy` のようなライブラリが、その役をします。ここでは、「**秘密鍵で署名し、公開鍵（DNS の TXT）で確かめる**」という、第11回の仕組みと、**1 対 1 に対応している**ことを押さえてください。

| 第11回 | DKIM |
| --- | --- |
| 署名する人 | 送る側のドメインのメールサーバー |
| 秘密鍵 | そのサーバーだけが持つ |
| 署名 | `DKIM-Signature` の `b=` |
| 署名されるもの | 本文のハッシュ（`bh=`）と、`h=` のヘッダー |
| 公開鍵 | DNS の `選択子._domainkey.ドメイン` の TXT の `p=` |
| 公開鍵が本物かの根拠 | 証明書ではなく、**その DNS を管理している人が置いたこと** |

最後の行が違うところです。DNS の中身は、そのドメインの DNS を管理している人しか、書き換えられません。ただし、DNS の管理のアカウントが乗っ取られたり、DNS の答えがすり替えられたり（第8回でふれた、ファーミングの手口）すると、信用の根拠も崩れます。

では、実際に公開されている DKIM の公開鍵を引いてみます。選択子は、メールのヘッダーから知るものなので、ここでは、書いた時点で使われていた例として、`github.com` の選択子 `s1` と、`google.com` の選択子 `20230601` を試します（選択子は、鍵の取り替えで、変わります）。

```python
import base64
from cryptography.hazmat.primitives.serialization import load_der_public_key

def show_dkim_key(selector, domain):
    name = selector + "._domainkey." + domain
    texts, note = txt_records(name)
    print(name)
    if not texts:
        print("   引けませんでした：", note)
        return
    tags = parse_tags(texts[0])
    print("   種類 k:", tags.get("k", "rsa（書いていなければ rsa）"))
    key_text = tags.get("p", "")
    if key_text == "":
        print("   p= が空です。この鍵は、使うのをやめた（取り下げた）ことを表します")
        return
    if tags.get("k", "rsa") != "rsa":
        print("   RSA 以外の鍵です（ここでは中身を読みません）")
        return
    try:
        public_key = load_der_public_key(base64.b64decode(key_text))
    except Exception as e:
        print("   鍵の形を読めませんでした（" + type(e).__name__ + "）")
        return
    print("   公開鍵の大きさ:", public_key.key_size, "ビット（RSA の n の大きさ）")
    print("   e:", public_key.public_numbers().e)

show_dkim_key("s1", "github.com")
show_dkim_key("20230601", "google.com")
show_dkim_key("no-such-selector", "github.com")
```

```text
s1._domainkey.github.com
   種類 k: rsa
   公開鍵の大きさ: 2048 ビット（RSA の n の大きさ）
   e: 65537
20230601._domainkey.google.com
   種類 k: rsa
   p= が空です。この鍵は、使うのをやめた（取り下げた）ことを表します
no-such-selector._domainkey.github.com
   引けませんでした： その名前は存在しません
```

`p=` は、**公開鍵を `base64` の文字にしたもの**です。第11回「暗号の仕組み2：公開鍵と電子署名」で、`cryptography` で作った RSA の公開鍵の `e` と `n` を見ましたが、同じ形の鍵が、ここに置かれています。`load_der_public_key` は、`base64` から戻したバイトを、公開鍵の部品にします。`p=` が**空**のときは、「この選択子の鍵は、もう使わない」という、取り下げの印です。取り下げた鍵で署名されたメールは、確かめに失敗します。

実行した時点の設定で、結果は変わります（鍵の取り替えで、選択子ごと無くなることもあります）。3 つ目は、存在しない選択子なので、引けません。選択子を知らなければ、鍵は引けない、という点も、ここで確かめられます。

## DMARC：From のドメインと、そろっているか

ここまで、SPF は「封筒（`Return-Path`）のドメイン」、DKIM は「署名したドメイン（`d=`）」について確かめました。でも、読む人が見るのは `From` です。**`From` のドメインについて確かめていない**と、さきほどの偽装メールのように、偽装する人が自分のドメインで SPF や DKIM を通して、`From` だけ偽ることができます。

そこで DMARC（ディーマーク）が、次の 2 つを見ます。

1. SPF か DKIM の、**少なくとも 1 つが `pass`**
2. その `pass` したドメイン（SPF なら `Return-Path`、DKIM なら `d=`）が、**`From` のドメインと「そろっている」**（これをアラインメントといいます）

どちらも満たしたときだけ、DMARC が `pass` です。満たさなかったとき、受け取るサーバーが**どうするか**（`p=` の方針）は、`From` のドメインの持ち主が、DNS の `_dmarc.ドメイン` の TXT に書いておきます。

| `p=` | 意味 |
| --- | --- |
| `none` | 何もしない（結果の報告を集めるだけ。導入の最初に使う） |
| `quarantine` | 隔離する（迷惑メールの箱に入れる、など） |
| `reject` | 受け取りを断る |

そのほかの主な項目は、`sp=`（サブドメインの方針）、`rua=`（集計の報告を送る先）、`adkim=`・`aspf=`（そろっている、の厳しさ。`s` なら完全に同じ、`r` なら同じ組織なら可）です。

実際のドメインの DMARC を引いて読む関数を作ります。

```python
def dmarc_record(domain):
    # domain の DMARC の設定を、辞書で返す（見つからなければ None と理由の文）
    texts, note = txt_records("_dmarc." + domain)
    records = [t for t in texts if t.lower().startswith("v=dmarc1")]
    if not records:
        return None, (note or "DMARC の行が見つかりません")
    return parse_tags(records[0]), ""

for domain in ["gmail.com", "google.com", "example.com", "no-such-name.invalid"]:
    tags, note = dmarc_record(domain)
    if tags is None:
        print(domain, "：", note)
    else:
        print(domain, "：方針 p =", tags.get("p"), "／ サブドメイン sp =", tags.get("sp", "（p と同じ）"),
              "／ そろえ方 adkim =", tags.get("adkim", "r"), "aspf =", tags.get("aspf", "r"))
```

```text
gmail.com ：方針 p = none ／ サブドメイン sp = quarantine ／ そろえ方 adkim = r aspf = r
google.com ：方針 p = reject ／ サブドメイン sp = （p と同じ） ／ そろえ方 adkim = r aspf = r
example.com ：方針 p = reject ／ サブドメイン sp = reject ／ そろえ方 adkim = s aspf = s
no-such-name.invalid ： その名前は存在しません
```

`example.com` は、書いた時点で `p=reject` と、そろえ方を厳しく（`s`）した設定でした。第8回の MX（受け取るサーバーが無い）と、さきほどの SPF `-all` と合わせて、「この名前は、メールを使わない。名乗るメールは、全部偽物」とはっきり書いてあることになります。`gmail.com` と `google.com` の方針は、書いた時点では違っていて、**ドメインごとに、持ち主が方針を決めている**ことが分かります。実行した時点で変わっている可能性もあります。

`adkim`・`aspf` が書かれていないときは、`r`（relaxed、ゆるい）です。ゆるいそろえ方では、`mail.example.net` と `example.net` のように、**同じ組織のドメイン**どうしなら、そろっているとみなします。

次に、「そろっているか」と、DMARC の判定を、Python で書いてみます。

```python
def org_domain(domain):
    # 同じ組織かを見るために、ドメインの右の 2 つの部分だけにする（簡単なやり方）
    return ".".join(domain.lower().split(".")[-2:])

def aligned(from_domain, other_domain, strict=False):
    # From のドメインと、SPF・DKIM のドメインが、そろっているか
    if strict:
        return from_domain.lower() == other_domain.lower()
    return org_domain(from_domain) == org_domain(other_domain)

def dmarc_pass(from_domain, spf_result, spf_domain, dkim_result, dkim_domain):
    # SPF か DKIM のどちらかが pass で、From とそろっていれば True
    spf_ok = spf_result == "pass" and aligned(from_domain, spf_domain)
    dkim_ok = dkim_result == "pass" and aligned(from_domain, dkim_domain)
    return spf_ok or dkim_ok

cases = [
    ("example.net", "pass", "example.net", "pass", "example.net"),   # 全部そろっている
    ("example.com", "pass", "example.net", "none", ""),             # さきほどの偽装メール
    ("example.net", "fail", "example.net", "pass", "mail.example.net"),  # DKIM だけ通り、同じ組織
]
for case in cases:
    print(case[0], "→ DMARC", "pass" if dmarc_pass(*case) else "fail")

print("ゆるい（r）:", aligned("example.net", "mail.example.net"))
print("厳しい（s）:", aligned("example.net", "mail.example.net", strict=True))
```

```text
example.net → DMARC pass
example.com → DMARC fail
example.net → DMARC pass
ゆるい（r）: True
厳しい（s）: False
```

`org_domain` は、ドメインの右の 2 つの部分を取る**簡単な近道**です。`example.co.jp` のように、右の 3 つで 1 つの組織になる名前では、正しく動きません。本当の DMARC は、組織の境目を決める一覧（Public Suffix List）を使います。

3 つ目は、`d=mail.example.net` と `From` の `example.net` が、ゆるいそろえ方（`r`）なら同じ組織としてそろっている、とみなされる例です。最後の 2 行のように、厳しいそろえ方（`s`、`adkim=s` のとき）では、完全に同じでないとそろっていないことになります（`dmarc_pass` は、ゆるいほうだけを使っています）。

2 つ目は、`spf=pass` なのに、`example.com` と `example.net` で**そろっていない**ので、DMARC は `fail` です。`example.com` が `p=reject` を置いていれば、受け取るサーバーは、このメールを断れます（方針は、ドメインの持ち主から受け取る側への「お願い」で、最後にどう扱うかは、受け取る側が決めます）。これが、**差出人の偽装に、ドメインの持ち主が自分で対抗できる**、DMARC の働きです。

なお、本物のメールでも、転送されたり、メーリングリストが本文に一言足したりすると、SPF や DKIM が通らなくなって、DMARC が `fail` になることがあります。`fail` は「偽物」の証明ではなく、**怪しいという手がかり**です。

## それでも防げないこと

SPF・DKIM・DMARC がそろい、DMARC の方針が `quarantine` か `reject` になっていれば、**「`From` のドメインを、そのドメインの持ち主ではない人が名乗る」ことは、かなり防げます**（`p=none` のドメインは、名乗られても、受け取る側に「断って」とは頼んでいません）。でも、次のものは防げません。3 つとも、`pass` になります。

**1. よく似たドメイン**

偽装する人が、自分でドメインを取って、SPF・DKIM・DMARC を**正しく**設定すれば、すべて `pass` になります。ドメインの持ち主は、その人だからです。第6回「だまされないために」で見た、URL の右の端の読み方と同じで、**ドメインそのものが違う**ことを、人が読んで気づく必要があります。見本のメールを作ります。

```python
lookalike_mail = """\
Return-Path: <bounce@example.com.verify-login.example.net>
Authentication-Results: mx.example.org;
\tspf=pass smtp.mailfrom=example.com.verify-login.example.net;
\tdkim=pass header.d=example.com.verify-login.example.net header.s=k1;
\tdmarc=pass header.from=example.com.verify-login.example.net
From: Example Bank <support@example.com.verify-login.example.net>
To: student@example.org
Subject: Please verify your account
Date: Sun, 13 Dec 2026 09:20:00 +0900

Please sign in at the link below.
"""

lookalike = Parser().parsestr(lookalike_mail)
print(my_auth_results(lookalike, "mx.example.org"))
print("From のドメイン:", parseaddr(lookalike["From"])[1].rpartition("@")[2])
```

```text
{'spf': 'pass', 'dkim': 'pass', 'dmarc': 'pass'}
From のドメイン: example.com.verify-login.example.net
```

結果は、すべて `pass` です。でも、`From` のドメインは `example.com` ではなく、**`example.net` の下の長い名前**（`verify-login.example.net` の、さらに下）です。`@` の右から**右の端**へ読むと、持ち主は `example.net` と分かります。

**2. 表示名だけの偽装**

さきほどの `tricky` のように、`From` の**表示名**に、本物のアドレスや組織名を入れる手口です。アドレスは、偽装する人が持っているドメインのものなので、SPF・DKIM・DMARC は、すべて通ります。検証する仕組みは、**表示名を見ていません**。

**3. 乗っ取られた、本物のアカウント**

本物の持ち主のアカウントが、パスワードの使い回しなどで乗っ取られ、**本物のサーバーから**送られたメールは、SPF も DKIM も DMARC も、**本当に `pass`** です。ドメインは本物で、サーバーも本物だからです。仕組みは「どのドメインから来たか」を確かめるもので、「**そのドメインの中の誰が、何のために書いたか**」は確かめません。第4回「パスワードと鍵を守る」の、使い回しを避ける話は、ここにつながります。

3 つに共通するのは、**認証が `pass` でも、「内容を信用してよい」ことにはならない**ということです。`pass` は、「名乗ったドメインから来た」という、1 つの手がかりにすぎません。第6回「だまされないために」で、急がせる・不安にさせる・何かを入力させる、という文面の手がかりと、「怪しいリンクは、そもそも開かない」「別の道（公式のアプリや、控えてある電話番号）で確かめる」という備えを見ました。メールでも、同じです。

## 実例：届いたメールを点検する

ここまでを合わせて、メールの文字を渡すと、**確かめたことと、気になる点を書き出す関数**を作ります。「このメールは、`example.com` から来たはず」という、**自分が知っている正しいドメイン**を、`expected` として渡します。

```python
def inspect_mail(raw, my_server, expected):
    # メールの文字 raw を点検して、気になる点のリストを返す
    message = Parser().parsestr(raw)
    name, address = parseaddr(message["From"])
    from_domain = address.rpartition("@")[2].lower()
    results = my_auth_results(message, my_server)
    problems = []

    # 1. From のドメインは、自分が知っている正しいドメインか（右の端で比べる）
    if not (from_domain == expected or from_domain.endswith("." + expected)):
        problems.append("From のドメイン（" + from_domain + "）が、" + expected + " ではありません")

    # 2. 表示名に、別のアドレスが入っていないか
    if "@" in name and name.lower() != address.lower():
        problems.append("表示名にアドレス（" + name + "）が入っていますが、実際のアドレスと違います")

    # 3. 自分のサーバーが書いた、SPF・DKIM・DMARC の結果
    if results is None:
        problems.append("自分のサーバーが書いた Authentication-Results がありません")
    elif results.get("dmarc") != "pass":
        problems.append("DMARC が pass ではありません（" + str(results) + "）")

    # 4. 封筒の差出人（Return-Path）と、From のドメインが違う
    return_domain = parseaddr(message["Return-Path"] or "")[1].rpartition("@")[2].lower()
    if return_domain and org_domain(return_domain) != org_domain(from_domain):
        problems.append("Return-Path（" + return_domain + "）と From のドメインが違います")
    return problems

samples = {
    "good_mail": good_mail.replace("example.net", "example.com"),
    "spoof_mail": spoof_mail,
    "lookalike_mail": lookalike_mail,
}
for label, raw in samples.items():
    print("==", label, "==")
    problems = inspect_mail(raw, "mx.example.org", "example.com")
    if problems:
        for p in problems:
            print("  ・", p)
    else:
        print("  気になる点は見つかりませんでした（それでも、内容は、自分の目で）")
```

```text
== good_mail ==
  気になる点は見つかりませんでした（それでも、内容は、自分の目で）
== spoof_mail ==
  ・ DMARC が pass ではありません（{'spf': 'pass', 'dkim': 'none', 'dmarc': 'fail'}）
  ・ Return-Path（example.net）と From のドメインが違います
== lookalike_mail ==
  ・ From のドメイン（example.com.verify-login.example.net）が、example.com ではありません
```

1 つ目は、`good_mail` の `example.net` を全部 `example.com` に書き換えて、「本物の `example.com` からのメール」にした見本です。2 つ目は偽装メールで、DMARC が `fail` なことが拾われます。3 つ目の「よく似たドメイン」は、認証が全部 `pass` ですが、1. の**自分が知っている正しいドメインとの比べ**で、気づけます。

この関数が見つけられるのは、**手がかり**です。「気になる点がない」ことは、安全の証拠ではありません（乗っ取られたアカウントからのメールは、ここでは見つかりません）。

### メールを見分けるための、まとめ

メールが届いたときの、確かめる順番を、まとめます。

1. **ドメインを見る**：表示名ではなく、アドレスの `@` の右側を見る。右の端が、自分の知っている正しいドメインか（`example.com.verify-login.example.net` は、`example.net` のもの）
2. **急がせる文面・何かを入力させる文面・お金を求める文面**ではないか（第6回「だまされないために」）
3. メールの中のリンクは**開かない**。公式のアプリや、自分で入れたブックマーク、控えてある電話番号など、**別の道**で確かめる
4. ヘッダーに、`dmarc=fail` や、`Return-Path` と `From` のずれがあれば、**怪しい手がかり**として扱う。ただし、`pass` でも安心しない
5. 添付ファイルは、安易に開かない。見覚えのある相手でも、いつもと違う頼みなら、別の道で本人に確かめる

## 例題

### 問1（コードを少し変える）

差出人の表示名を `"billing@example.com"`、実際のアドレスを `"pay@example.org"` にした `EmailMessage` を作り（宛先・件名は自由）、`parseaddr` で**表示名・アドレス・アドレスのドメイン**を 3 行で表示してください。送ってはいけません。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。Python の `email.utils` の `formataddr` と `parseaddr` を使って、表示名とアドレスを別々に取り出すには、どう書けばよいですか。」

### 問2（コードを少し変える）

本文の `spf_simple` を使って、SPF の文字 `"v=spf1 ip4:192.0.2.0/24 ip6:2001:db8::/32 ~all"` に対する、次の 4 つの IP アドレスの結果を表示してください。`192.0.2.10`、`192.0.3.10`、`2001:db8::1`、`2001:db9::1`。結果を、動かす前に予想してみましょう。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。SPF の `ip4:192.0.2.0/24` が、どこからどこまでの IP アドレスを表すか、`/24` の意味から考えたいです。」

### 問3（自分で書く）

メールの文字 `raw` を受け取り、DKIM の公開鍵を引く**DNS の名前**（`選択子._domainkey.ドメイン`）を返す関数 `dkim_key_name(raw)` を書いてください。`DKIM-Signature` が無いメールでは `None` を返します。本文の `parse_tags` を使ってかまいません。`good_mail` と、`spoof_mail` で試します。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。`email.parser` で読んだメールから、`DKIM-Signature` の値を取り出し、空白や改行を取り除いて、`d` と `s` を取り出すには、どの順番で何をすればよいですか。」

### 問4（自分で書く）

ドメインを渡すと、**DMARC の方針を 1 つの日本語の文で返す**関数 `dmarc_summary(domain)` を書いてください。本文の `dmarc_record` を使ってかまいません。

- DMARC の設定が無い（または引けなかった）：`"DMARC の設定がありません"`
- `p=none`：`"方針：何もしない（見るだけ）"`
- `p=quarantine`：`"方針：隔離する"`
- `p=reject`：`"方針：断る"`

`gmail.com`、`google.com`、`example.com`、`no-such-name.invalid` で試します。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。辞書の `get` を使って、`p` の値ごとに返す文を切り替えるには、辞書を使うのと、`if` を並べるのと、どちらが書きやすいですか。順番に考えたいです。」

## この回のポイント

- メールの `From`（便せんの差出人）は、送る人が自由に書ける。`email` モジュールで、送らずに偽のメールを作って確かめられる。表示名も自由で、画面には表示名しか出ないことがあるので、**アドレスの `@` の右側のドメイン**を見る
- ヘッダーは `email.parser` で読める。`Received` は下が最初、上が最後。`Return-Path` は封筒の差出人。`Authentication-Results` は、**自分のサーバーが書いた行**だけを信用する（送る側も偽の行を書ける）
- SPF は「送ってよいサーバーの一覧」（TXT）、DKIM は「署名。公開鍵は `選択子._domainkey.ドメイン` の TXT」（第11回の署名と対応）、DMARC は「SPF か DKIM が通り、`From` のドメインとそろっているか。だめなときの方針（`none`・`quarantine`・`reject`）」。どれも、公開の DNS の TXT に置かれていて、`dnspython` で引ける。値は、実行した時点で変わる
- DMARC でも、**よく似たドメイン**、**表示名だけの偽装**、**乗っ取られた本物のアカウント**は防げない。`pass` は「名乗ったドメインから来た」という手がかり 1 つにすぎない。見分けは、ドメイン・文面・リンクを開かず別の道で確かめる、の組み合わせ（第6回「だまされないために」）

## 解答

### 問1の解答

```python
q1 = EmailMessage()
q1["From"] = formataddr(("billing@example.com", "pay@example.org"))
q1["To"] = "student@example.org"
q1["Subject"] = "Invoice"

name, address = parseaddr(q1["From"])
print("表示名:", name)
print("アドレス:", address)
print("ドメイン:", address.rpartition("@")[2])
```

```text
表示名: billing@example.com
アドレス: pay@example.org
ドメイン: example.org
```

`formataddr` は、表示名とアドレスから、`From` の行の文字を作り、`parseaddr` は、その逆です。表示名が `billing@example.com` でも、本当の送り元のドメインは `example.org` です。

### 問2の解答

```python
q2_spf = "v=spf1 ip4:192.0.2.0/24 ip6:2001:db8::/32 ~all"
for ip in ["192.0.2.10", "192.0.3.10", "2001:db8::1", "2001:db9::1"]:
    print(ip, "→", spf_simple(q2_spf, ip))
```

```text
192.0.2.10 → pass
192.0.3.10 → softfail
2001:db8::1 → pass
2001:db9::1 → softfail
```

`192.0.2.0/24` は `192.0.2.0` から `192.0.2.255` なので、`192.0.3.10` は範囲の外です。`2001:db8::/32` は、IPv6 の範囲で、`2001:db8::1` は中、`2001:db9::1` は外です。外のものは、最後の `~all` で `softfail`（怪しいが、断りはしない）になります。

### 問3の解答

```python
def dkim_key_name(raw):
    message = Parser().parsestr(raw)
    value = message["DKIM-Signature"]
    if value is None:
        return None
    tags = parse_tags("".join(value.split()))
    return tags["s"] + "._domainkey." + tags["d"]

print(dkim_key_name(good_mail))
print(dkim_key_name(spoof_mail))
```

```text
sel2026._domainkey.example.net
None
```

`DKIM-Signature` が無いときは、`message["DKIM-Signature"]` が `None` になります。署名の値は、折り返しの改行や空白が入っているので、`"".join(value.split())` で全部取り除いてから、`parse_tags` に渡しています（DKIM では、値の中の空白は意味を持ちません）。

### 問4の解答

```python
def dmarc_summary(domain):
    tags, note = dmarc_record(domain)
    if tags is None:
        return "DMARC の設定がありません"
    policies = {"none": "方針：何もしない（見るだけ）",
                "quarantine": "方針：隔離する",
                "reject": "方針：断る"}
    return policies.get(tags.get("p"), "方針が読み取れません")

for d in ["gmail.com", "google.com", "example.com", "no-such-name.invalid"]:
    print(d, "→", dmarc_summary(d))
```

```text
gmail.com → 方針：何もしない（見るだけ）
google.com → 方針：断る
example.com → 方針：断る
no-such-name.invalid → DMARC の設定がありません
```

辞書の `get` の第 2 引数は、キーが無いときに返す値で、`p=` が想定外の値だったときの備えです。大手のドメインの方針は、実行した時点で変わることがあります。ネットワークにつながらない環境では、どれも「DMARC の設定がありません」になりますが、コードは最後まで動きます。

次の回：第14回「記録から怪しいログインを見つける」
