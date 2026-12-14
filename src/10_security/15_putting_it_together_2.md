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

# 教材10「ネットワークとセキュリティ」第15回　通してやってみる

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/10_security/15_putting_it_together_2.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 第8回から第14回までの道具（DNS、ハッシュ、署名、証明書、メールのヘッダー、ログ）を、1 つの「点検」の中で順に使い、結果を 1 つの表にまとめられる
- 「異常なし」「要対応」「確認できず」を分けて記録し、確認できなかったものを「安全だった」と読み違えないようにできる
- 点検の報告そのものにハッシュと署名を付けて、あとから書き換えられていないか確かめられる

## 先に済ませておく回

- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」（乱数でログの見本を作るのに少し使います）
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第13回「エラーの読み方と直し方」（`try` と `except` も使います）
- 教材10 第8回「名前から IP アドレスを調べる（DNS）」から第14回「記録から怪しいログインを見つける」まで（できれば全部。この回は、その総まとめです）

文字の形で探す `re`（正規表現）と、日時の計算（`pd.Timestamp`・`pd.Timedelta`）も使いますが、教材1 第1部では扱っていないので、この回の説明どおりに書き写して使えば十分です（くわしくは、教材1 第2部 第1回「文字列の処理と正規表現」と第2回「日付と時刻」で習います）。

教材10 の第1〜7回は「基本」で、第8回からが、Python で実際に確かめる「手を動かして確かめる」です。基本の回を読んでいなくても、教材1 第1部を終えていれば進められます。

## 外への通信について

この回で外（インターネット）に出るのは、**2 か所だけ**です。

- DNS で `example.com` の記録を引く（第8回「名前から IP アドレスを調べる（DNS）」と同じです）
- `example.com` の 443 番（HTTPS の窓口）につないで、証明書を受け取って読む（第12回「HTTPS と証明書を確かめる」と同じです）

どちらも、説明や練習のために取っておかれている名前を、1 つ聞く（1 回つなぐ）だけです。ほかのコンピュータを調べて回ること（スキャン）はしません。もう 1 つ、「存在しない」と決められている `.invalid` で終わる名前も引きますが、これは、**引けないのが正しい**名前です。

そのほかの点検（配るファイル、届いたメール、ログイン記録）は、**この教材の中で作った見本**だけを使い、外には何も送りません。見本に出てくるドメインは `example.com`・`example.net`・`example.org`、IP アドレスは文書用に取ってある `192.0.2.0/24`・`198.51.100.0/24` の中のものだけで、ユーザー名も作り話です。

ネットワークにつながっていない・学校や会社の都合で外への通信が止められている、ということもあります。そのときも、コードが止まらないよう、外に出るところは `try` と `except` で囲み、**確かめられなかった、と記録する**形にします（第8回と第12回と同じやり方です）。この回では、それを「確認できず」という結果として表に残すところまで、扱います。

DNS の答えと証明書の期限は、**実行した時点で変わります**。本文に書いてある値は、書いた時点（2026年12月）の一例です。

最初に、dnspython を入れます（第8回と同じです。入っていれば、すぐに終わります）。

```python
!pip install -q dnspython
```

## 場面：読書会サービスの、月に一度の点検

あなたは、大学の読書会のために、小さな Web サービス（会員への連絡と、読書会の資料の配布）を運営している、という**つもり**で進めます（作り話です）。月に一度、次の 5 つを点検して、報告にまとめることにしました。

| 点検 | 確かめること | 使う回 |
| --- | --- | --- |
| 1. 名前（DNS） | サービスの名前が引けるか。担当のサーバーとメールの送信元の決まり（SPF）が登録されているか | 第8回「名前から IP アドレスを調べる（DNS）」、第13回「メールの送り主を確かめる」 |
| 2. 証明書 | HTTPS の証明書が確かめられるか。期限は切れそうでないか。TLS の版は古くないか | 第12回「HTTPS と証明書を確かめる」 |
| 3. 配るファイル | 会員に届いたファイルが、配ったとおりか。一覧は、本人が作ったものか | 第9回「ハッシュで改ざんを見つける」、第11回「暗号の仕組み2：公開鍵と電子署名」 |
| 4. 届いたメール | 運営を名乗って届いたメールが、本物らしいか | 第13回「メールの送り主を確かめる」 |
| 5. ログイン記録 | 怪しいログインがないか | 第14回「記録から怪しいログインを見つける」 |

最後に、5 つの結果を 1 つの表にまとめて、報告を作ります。報告には、第9回のハッシュと、第11回の署名を付けて、あとで書き換えられても分かるようにします（第10回「暗号の仕組み1：共通鍵で隠す」の暗号は、この回では使いません。報告は隠さず、書き換えを見つけたいだけだからです）。

点検の結果は、次の 3 つのどれかで記録します。

- **異常なし**：確かめて、問題が見つからなかった
- **要対応**：確かめて、問題が見つかった（または、あるはずのものが無かった）
- **確認できず**：確かめようとしたが、ネットワークの都合などで、確かめられなかった

3 つ目を分けておくのが、大事なところです。**確かめられなかったことを、「異常なし」にしてはいけません**。

## 道具をそろえて、記録の入れ物を作る

まず、この回で使う部品を、まとめて読み込みます。どれも、第8回から第14回までに出てきたものです。

```python
import socket
import ssl
import time
import hashlib
import re
import ipaddress

import dns.resolver
import numpy as np
import pandas as pd
from email.parser import Parser
from email.utils import parseaddr
from cryptography.hazmat.primitives.asymmetric import ed25519
from cryptography.exceptions import InvalidSignature
```

次に、点検の結果をためておく入れ物です。`findings`（見つかったこと）という名前のリストを用意し、1 件ずつ辞書にして足していく関数 `note` を作ります。足すと同時に、画面にも表示します。

```python
findings = []   # 点検の結果を、1 件ずつ辞書にして入れる

def note(step, item, status, detail):
    # 点検の結果を 1 件、記録して表示する
    findings.append({"step": step, "item": item, "status": status, "detail": detail})
    print(f"[{status}] {item}：{detail}")

note("練習", "記録の入れ物", "異常なし", "ここに結果を足していきます")
findings.clear()     # 練習の 1 件は、消しておく
```

```text
[異常なし] 記録の入れ物：ここに結果を足していきます
```

`findings.clear()` は、リストを空にします。以降の点検で、結果が足されていきます。

## 点検1：名前（DNS）

第8回の `dns.resolver.resolve` で、サービスの名前の A（IPv4 アドレス）、NS（担当のサーバー）、TXT を引きます。TXT のうち `v=spf1` で始まるものは、第13回で見た、「メールを送ってよいサーバーの一覧」（SPF）です。サービスがメールを出すなら、これが無いと、なりすましを防ぎにくくなります（DKIM・DMARC と組み合わせて使います。第13回）。

引くときの失敗は、2 種類に分けます。

- 名前が無い、その種類の記録が無い：**確かめた結果として、無かった**（要対応になる）
- 返事が来ない、つながらない：**確かめられなかった**（確認できず）

```python
SITE = "example.com"     # 自分のサービスの名前、のつもり

def dns_records(name, rtype):
    # (記録の文字のリスト, 理由) を返す。確かめられなかったときは、リストの代わりに None
    try:
        answer = dns.resolver.resolve(name, rtype, lifetime=5)
    except dns.resolver.NXDOMAIN:
        return [], "その名前は存在しません"
    except dns.resolver.NoAnswer:
        return [], rtype + " のレコードがありません"
    except Exception as e:
        return None, "引けませんでした（" + type(e).__name__ + "）"
    return [rd.to_text() for rd in answer], ""

def check_dns(name):
    for rtype, label in [("A", "IPv4 アドレス"), ("NS", "担当サーバー"),
                         ("TXT", "メールの送信元の決まり（SPF）")]:
        records, why = dns_records(name, rtype)
        item = name + " の " + label
        if records is None:
            note("DNS", item, "確認できず", why)
        elif rtype == "TXT":
            spf = [r for r in records if "v=spf1" in r]
            if spf:
                note("DNS", item, "異常なし", spf[0])
            else:
                note("DNS", item, "要対応", "v=spf1 で始まる TXT がありません")
        elif not records:
            note("DNS", item, "要対応", why)
        else:
            note("DNS", item, "異常なし", str(len(records)) + " 件（" + records[0] + " など）")

for name in [SITE, "preview.no-such-name.invalid"]:    # 後者は、登録し忘れた名前、のつもり
    check_dns(name)
```

```text
[異常なし] example.com の IPv4 アドレス：2 件（172.66.147.243 など）
[異常なし] example.com の 担当サーバー：2 件（hera.ns.cloudflare.com. など）
[異常なし] example.com の メールの送信元の決まり（SPF）："v=spf1 -all"
[要対応] preview.no-such-name.invalid の IPv4 アドレス：その名前は存在しません
[要対応] preview.no-such-name.invalid の 担当サーバー：その名前は存在しません
[要対応] preview.no-such-name.invalid の メールの送信元の決まり（SPF）：v=spf1 で始まる TXT がありません
```

引いた値は、実行した時点のものです。`.invalid` の名前は、「サービスの新しい名前を、DNS に登録し忘れた」場面の見立てで、引けないのが当然ですが、点検の動きを見るために入れました。ネットワークにつながっていない環境では、どの行も「確認できず」になります。**「要対応」と「確認できず」は、別のもの**です。

この点検で見ているのは、SPF が**登録されているか**だけです。`example.com` の `v=spf1 -all` は、「この名前でメールを送るサーバーは 1 つもない」という意味でした（第8回）。本当にメールを出すサービスなら、中身に自分の送信サーバーが入っているかまで、確かめます（第13回）。

### やってみよう

`SITE` を `"example.org"` に変えて、`check_dns(SITE)` を動かしましょう。`example.com` と、結果の文字が違うところはありますか（結果は `findings` に足されていきますが、あとの報告で数が増えるだけなので、気にしなくてかまいません）。

## 点検2：HTTPS の証明書

第12回の `ssl.create_default_context()` で、証明書を**きちんと確かめる**つなぎ方をします。確かめに失敗する（期限切れ、名前違い、発行者が信用できない）と、`ssl.SSLCertVerificationError` が起きます。これは「確かめた結果、だめだった」ので、要対応です。それ以外の通信の失敗（つながらない、時間切れ）は、確認できずです。

```python
def check_cert(host, warn_days=14):
    context = ssl.create_default_context()
    try:
        with socket.create_connection((host, 443), timeout=5) as raw:
            with context.wrap_socket(raw, server_hostname=host) as tls:
                cert, version = tls.getpeercert(), tls.version()
    except ssl.SSLCertVerificationError as e:
        note("証明書", host + " の検証", "要対応", e.verify_message)
        return
    except (OSError, ssl.SSLError) as e:
        note("証明書", host + " への接続", "確認できず", type(e).__name__)
        return
    issuer = {k: v for rdn in cert["issuer"] for k, v in rdn}
    note("証明書", host + " の検証", "異常なし",
         "発行者 " + issuer.get("organizationName", "不明") + "、名前も一致")
    left = (ssl.cert_time_to_seconds(cert["notAfter"]) - time.time()) / 86400
    if left < warn_days:
        note("証明書", host + " の期限", "要対応", f"あと {left:.0f} 日。取り替えが近いです")
    else:
        note("証明書", host + " の期限", "異常なし", f"あと {left:.0f} 日")
    if version in ("TLSv1.2", "TLSv1.3"):
        note("証明書", host + " の TLS の版", "異常なし", version)
    else:
        note("証明書", host + " の TLS の版", "要対応", version + "（古い版です）")

check_cert(SITE)
```

```text
[異常なし] example.com の検証：発行者 SSL Corporation、名前も一致
[異常なし] example.com の期限：あと 72 日
[異常なし] example.com の TLS の版：TLSv1.3
```

`{k: v for rdn in cert["issuer"] for k, v in rdn}` は、第12回で見た入れ子のタプルを、辞書にする書き方です（発行者の名前を取り出すために使っています）。発行者・期限・TLS の版は、実行した時点で変わります。

`ssl.create_default_context()` は、**名前が合っているかも確かめます**。`wrap_socket` の `server_hostname=host` が、その名前です。「HTTPS でつながった」だけでは足りず、**確かめが通った**ことが、「異常なし」の中身です。

なお、いまの Python の `ssl.create_default_context()` は、TLS 1.2 より古い版では、はじめからつなぎません。古い版しか使えないサーバーは、ここでは「接続」の `ssl.SSLError` になり、「確認できず」として残ります。その理由（`detail` の文字）を見て、人が調べます。TLS の版の行は、念のための 2 つ目の確かめです。

### やってみよう

`check_cert(SITE, warn_days=90)` に変えて動かしましょう。「期限」の行は、どうなりますか。しきい値を決めるのは、人です。90 日前から知らせるようにすると、取り替えを忘れにくくなりますが、知らせが増えます。

## 点検3：配るファイルと署名つきの一覧

読書会の資料（3 ファイル）を会員に配ります。第9回で見たとおり、ファイルのハッシュの一覧（`SHA256SUMS` の形）を一緒に配れば、**書き換わったファイル**は見つかります。でも、一覧ごと作り直されると、すり抜けてしまいます。そこで、第11回のとおり、**一覧に署名**を付けます。

まず、配る側の作業です。ファイルは、バイト（コンピュータ向けのデータ）で持ちます。`.encode("utf-8")` は、文字をバイトにします。署名の鍵（Ed25519）は、この回のために、その場で作ります。

```python
release = {
    "app.py": "print('hello')\n".encode("utf-8"),
    "README.txt": "This is a practice release.\n".encode("utf-8"),
    "data.csv": "id,score\n1,80\n2,92\n".encode("utf-8"),
}

def make_sums(files):
    # 「ハッシュ  ファイル名」の一覧を、バイト列で返す
    lines = [f"{hashlib.sha256(data).hexdigest()}  {name}" for name, data in sorted(files.items())]
    return ("\n".join(lines) + "\n").encode("utf-8")

publisher_private = ed25519.Ed25519PrivateKey.generate()   # 配る人だけが持つ
publisher_public = publisher_private.public_key()          # 会員に、先に渡しておく
sums = make_sums(release)
sums_signature = publisher_private.sign(sums)

print(sums.decode("utf-8"))
print("署名の長さ：", len(sums_signature), "バイト")
```

```text
bdf86941906e2283ffb2b1b801b9d74ea6a8f1357c91bbfc5be4d668b70245de  README.txt
03e693d9f2f687e0f40e36a8df7fcb4d1c22974012b7c2a55c000eb30f305824  app.py
0c7106984596b73ec61f8095535322e1c88486604ee351ad2c356c0b1d717e19  data.csv

署名の長さ： 64 バイト
```

次は、受け取る側です。**先に、一覧の署名を確かめ**（通らなければ、一覧そのものを信用しない）、そのあとで、ファイルを一覧と突き合わせます。問題は、文のリストで返します。

```python
def verify_release(files, sums, signature, public_key):
    # 問題の文のリストを返す（空なら問題なし）
    try:
        public_key.verify(signature, sums)
    except InvalidSignature:
        return ["一覧の署名が合いません（一覧が書き換えられたか、別人が作った）"]
    listed = {}
    for line in sums.decode("utf-8").splitlines():
        digest, name = line.split("  ", 1)
        listed[name] = digest
    problems = []
    for name, digest in listed.items():
        if name not in files:
            problems.append(name + "：ファイルがありません")
        elif hashlib.sha256(files[name]).hexdigest() != digest:
            problems.append(name + "：ハッシュが違います（壊れたか、書き換えられた）")
    for name in files:
        if name not in listed:
            problems.append(name + "：一覧にないファイルです")
    return problems

print("配ったとおりのファイル：", verify_release(release, sums, sums_signature, publisher_public) or "問題なし")
```

```text
配ったとおりのファイル： 問題なし
```

次に、会員の手元に届いたファイルが、途中で書き換えられていた、という場面を作ります。`app.py` の中身が変わり、知らないファイルも 1 つ増えました（ダミーの文字で、実行できるものではありません）。

```python
received = dict(release)        # 配ったものの写しを作って、
received["app.py"] = "print('hello')  # 怪しい1行\n".encode("utf-8")   # 1 つ書き換え、
received["extra.exe"] = b"not a real program"                       # 1 つ足した

def check_release(files, label):
    problems = verify_release(files, sums, sums_signature, publisher_public)
    if problems:
        for p in problems:
            note("配るファイル", label, "要対応", p)
    else:
        note("配るファイル", label, "異常なし", str(len(files)) + " 個とも一覧のとおり")

check_release(release, "手元の控え")
check_release(received, "会員に届いたもの")
```

```text
[異常なし] 手元の控え：3 個とも一覧のとおり
[要対応] 会員に届いたもの：app.py：ハッシュが違います（壊れたか、書き換えられた）
[要対応] 会員に届いたもの：extra.exe：一覧にないファイルです
```

見た目では気づきにくい 1 行の追加も、増えたファイルも、見つかりました。次に、**一覧も作り直された**場合です。第9回では、これが通り抜けてしまいました。

```python
forged_sums = make_sums(received)       # 書き換えたあとのファイルで、一覧を作り直した
print(verify_release(received, forged_sums, sums_signature, publisher_public))
```

```text
['一覧の署名が合いません（一覧が書き換えられたか、別人が作った）']
```

一覧を作り直しても、**合う署名は作れません**。作れるのは、秘密鍵を持つ人だけだからです。ただし、会員の手元にある公開鍵（`publisher_public`）が本物であることが、前提です（第11回で見た、公開鍵のすり替えです）。公開鍵は、サービスの Web ページとは**別の道**（読書会の場で渡すなど）で、先に渡しておくのが安全です。

### やってみよう

`received` の `README.txt` を 1 文字だけ書き換えて、`check_release(received, "もう一度")` を動かしましょう。`README.txt` の行も、要対応に出ますか。

## 点検4：届いたメール

会員から、「運営から、こんなメールが来たのですが」と、2 通のメールが転送されてきました。運営の正しいドメインは、`example.com` です。第13回のとおり、**自分のサーバーが書いた `Authentication-Results`** だけを信用し、`From` のドメインと、`Return-Path`（封筒の差出人）のドメインのずれを見ます。

メールは、この教材の中で作った見本です（実際には送りません）。受け取ったサーバーは、`mx.example.org` という名前のつもりです。

```python
mail_ok = """\
Return-Path: <news@example.com>
Authentication-Results: mx.example.org;
\tspf=pass smtp.mailfrom=example.com;
\tdkim=pass header.d=example.com;
\tdmarc=pass header.from=example.com
From: Reading Club <news@example.com>
To: member@example.org
Subject: Next meeting
Date: Sun, 13 Dec 2026 09:00:00 +0900

The next meeting is on Saturday.
"""

mail_fake = """\
Return-Path: <mailer@example.net>
Authentication-Results: mx.example.org;
\tspf=pass smtp.mailfrom=example.net;
\tdkim=none;
\tdmarc=fail (p=reject) header.from=example.com
Received: from bulk.example.net (bulk.example.net [198.51.100.7])
\tby mx.example.org (Postfix) with ESMTP id 71D0C
\tfor <member@example.org>; Sun, 13 Dec 2026 09:10:20 +0900
Authentication-Results: trusted.example.com; spf=pass; dkim=pass; dmarc=pass
From: Reading Club <news@example.com>
To: member@example.org
Subject: Your account will be suspended
Date: Sun, 13 Dec 2026 09:10:00 +0900

Please confirm your password within 24 hours.
"""
```

2 通目には、送った側が足した、偽の `Authentication-Results`（`trusted.example.com` が書いたことになっている行）が混ざっています（自分のサーバーの `Received` より下にあるので、届く前から書かれていた行です）。見分け方は、第13回のとおり、**自分のサーバーの名前の行だけを読む**ことです。

```python
def parse_auth(value):
    # Authentication-Results から、spf・dkim・dmarc の結果を辞書にして返す
    value = " ".join(value.split())
    return dict(re.findall(r"\b(spf|dkim|dmarc)=(\w+)", value))

def my_auth_results(message, my_server):
    # 自分のサーバー（my_server）が書いた行だけを読む
    for value in message.get_all("Authentication-Results", []):
        if value.split(";")[0].strip() == my_server:
            return parse_auth(value)
    return None

def domain_of(address):
    return address.rpartition("@")[2].lower()      # @ の右側

def mail_problems(raw, my_server, expected):
    # 気になる点の文のリストを返す
    message = Parser().parsestr(raw)
    from_domain = domain_of(parseaddr(message["From"])[1])
    problems = []
    if not (from_domain == expected or from_domain.endswith("." + expected)):
        problems.append("From のドメイン（" + from_domain + "）が " + expected + " ではありません")
    results = my_auth_results(message, my_server)
    if results is None:
        problems.append("自分のサーバーが書いた Authentication-Results がありません")
    elif results.get("dmarc") != "pass":
        problems.append("DMARC が pass ではありません " + str(results))
    return_domain = domain_of(parseaddr(message["Return-Path"] or "")[1])
    if return_domain and return_domain != from_domain:
        problems.append("Return-Path（" + return_domain + "）と From のドメインが違います")
    return problems

for label, raw in [("届いたメール1", mail_ok), ("届いたメール2", mail_fake)]:
    problems = mail_problems(raw, "mx.example.org", "example.com")
    if problems:
        for p in problems:
            note("メール", label, "要対応", p)
    else:
        note("メール", label, "異常なし", "気になる点は見つかりませんでした")
```

```text
[異常なし] 届いたメール1：気になる点は見つかりませんでした
[要対応] 届いたメール2：DMARC が pass ではありません {'spf': 'pass', 'dkim': 'none', 'dmarc': 'fail'}
[要対応] 届いたメール2：Return-Path（example.net）と From のドメインが違います
```

2 通目は、`From` だけ `example.com` に見せかけた、なりすましです。偽の `Authentication-Results` に惑わされず、自分のサーバーの `dmarc=fail` が拾えました。1 通目の「異常なし」は、「見つからなかった」だけで、本物だと決まったわけではありません（乗っ取られた本物のアカウントからのメールは、ここでは見つかりません。第13回）。

この点検は、**点検1の SPF とつながっています**。メールを出すサービスのドメインに SPF の登録が無ければ、受け取る側は、なりすましを見分けにくくなります。DNS の点検（第8回）と、メールの点検（第13回）は、同じ問題を、送る側と受ける側から見ているのです。

### やってみよう

`mail_ok` の `Return-Path: <news@example.com>` の `example.com` を `example.net` に書き換えたメールを作って、`mail_problems` に渡してみましょう（`mail_ok.replace("Return-Path: <news@example.com>", "Return-Path: <news@example.net>")` と書くと、その行だけ書き換えられます）。どの気になる点が出ますか。

## 点検5：ログイン記録

最後は、サービスのサーバーの認証ログです（第14回）。ここでは、**半日分の、小さな見本**を、乱数で作ります（種を固定してあるので、いつも同じ見本になります）。ふだんのログインに、2 つの怪しい動きを混ぜました。何が混ざっているかは、点検で見つけるので、読み飛ばしてかまいません。

```python
rng = np.random.default_rng(1)
base = pd.Timestamp("2026-12-12")
events = []     # (時刻, 結果, ユーザー名, IP アドレス)

# ふだん：2 人が、決まった場所から、昼間に入る
home = {"hanako": "192.0.2.10", "taro": "192.0.2.11"}
for user, ip in home.items():
    for _ in range(4):
        t = base + pd.Timedelta(hours=int(rng.integers(9, 18)), minutes=int(rng.integers(0, 60)),
                                seconds=int(rng.integers(0, 60)))
        events.append((t, "Accepted", user, ip))

# 総当たり：午前 2 時台に、4 分間で 120 回
for i, sec in enumerate(sorted(rng.integers(0, 240, size=120))):
    t = base + pd.Timedelta(hours=2, minutes=14, seconds=int(sec))
    events.append((t, "Failed", ["root", "admin", "ubuntu"][i % 3], "198.51.100.23"))

# 失敗の山のあとの成功：午前 3 時台に、taro さんのパスワードを当てた
for k in range(20):
    events.append((base + pd.Timedelta(hours=3, minutes=5, seconds=15 * k), "Failed", "taro", "198.51.100.99"))
events.append((base + pd.Timedelta(hours=3, minutes=12), "Accepted", "taro", "198.51.100.99"))

# ログの文字にする（sshd が書くのと同じ形）
valid_users = {"root", "hanako", "taro"}
lines = []
for ts, result, user, ip in sorted(events):
    port = int(rng.integers(30000, 60000))
    if result == "Accepted":
        msg = f"Accepted password for {user} from {ip} port {port} ssh2"
    elif user in valid_users:
        msg = f"Failed password for {user} from {ip} port {port} ssh2"
    else:
        msg = f"Failed password for invalid user {user} from {ip} port {port} ssh2"
    lines.append(f"{ts:%b %d %H:%M:%S} server1 sshd[{int(rng.integers(1000, 9000))}]: {msg}")
log_text = "\n".join(lines)

print(len(lines), "行")
print(lines[0])
print(lines[-1])
```

```text
149 行
Dec 12 02:14:01 server1 sshd[8157]: Failed password for root from 198.51.100.23 port 40350 ssh2
Dec 12 17:02:08 server1 sshd[2268]: Accepted password for hanako from 192.0.2.10 port 47672 ssh2
```

ここから先は、`log_text`（ログの文字）だけを手がかりにします。第14回の `str.extract` で、時刻・結果・ユーザー名・IP アドレスの 4 つの欄に分け、表にします（ログに年はないので、2026 年と補います）。

```python
pattern = (r"^(\w{3} \d{2} \d{2}:\d{2}:\d{2}) \S+ sshd\[\d+\]: "
           r"(Accepted|Failed) password for (?:invalid user )?(\S+) from (\S+) port")

def load_log(text, year=2026):
    # ログの文字を、表にする
    table = pd.Series(text.split("\n")).str.extract(pattern)
    table.columns = ["time", "result", "user", "ip"]
    table = table.dropna().copy()
    table["time"] = pd.to_datetime(str(year) + " " + table["time"], format="%Y %b %d %H:%M:%S")
    return table.reset_index(drop=True)

login = load_log(log_text)
print(login["result"].value_counts())
```

```text
result
Failed      140
Accepted      9
Name: count, dtype: int64
```

続けて、第14回の見方（5 分の区切りの中の失敗の数、成功の直前の失敗、ふだんの場所と時間）を、1 つの関数にして、結果を `note` で記録します。ふだんの場所は `192.0.2.0/24`、ふだんの時間は朝 8 時から夜 8 時前、としました。

```python
known_net = ipaddress.ip_network("192.0.2.0/24")

def check_log(table, burst_limit=10):
    # 総当たりの疑いと、要確認の成功を、記録する
    fails = table[table["result"] == "Failed"].copy()
    fails["window"] = fails["time"].dt.floor("5min")           # 5 分ごとの区切り
    counts = fails.groupby(["ip", "window"]).size()
    burst = counts[counts >= burst_limit].groupby("ip").sum()   # 当てはまった区切りの失敗の数を、IP ごとに足す
    for ip, n in burst.items():
        note("ログ", "総当たりの疑い", "要対応", f"{ip} が、5 分の区切りで {burst_limit} 回以上失敗したものの合計 {n} 回")
    for _, row in table[table["result"] == "Accepted"].iterrows():
        start = row["time"] - pd.Timedelta(minutes=30)
        prior = ((table["result"] == "Failed") & (table["ip"] == row["ip"]) &
                 (table["user"] == row["user"]) &
                 (table["time"] >= start) & (table["time"] < row["time"])).sum()
        reasons = []
        if prior >= 5:
            reasons.append(f"直前 30 分に {prior} 回失敗")
        if ipaddress.ip_address(row["ip"]) not in known_net:
            reasons.append("ふだんの場所の外")
        if not 8 <= row["time"].hour < 20:
            reasons.append("ふだんの時間の外")
        if reasons:
            note("ログ", "要確認の成功", "要対応",
                 f"{row['time']:%m/%d %H:%M} {row['user']} ({row['ip']})：" + "、".join(reasons))

check_log(login)
```

```text
[要対応] 総当たりの疑い：198.51.100.23 が、5 分の区切りで 10 回以上失敗したものの合計 120 回
[要対応] 総当たりの疑い：198.51.100.99 が、5 分の区切りで 10 回以上失敗したものの合計 20 回
[要対応] 要確認の成功：12/12 03:12 taro (198.51.100.99)：直前 30 分に 20 回失敗、ふだんの場所の外、ふだんの時間の外
```

見つかったのは、午前 2 時台の総当たり（`root`・`admin`・`ubuntu` を片っ端から試している）と、午前 3 時台の、`taro` さんへの 20 回の失敗と、そのあとの成功です。後者は、**パスワードを当てられた可能性が高い**ものです。ここで見つかっているのは「疑い」で、本人か攻撃者かは、記録だけでは決まりません。第14回のとおり、別の連絡手段で、本人に確かめます。

### やってみよう

`check_log(login, burst_limit=30)` と、しきい値を上げて動かしてみましょう（結果は、あとの報告にも足されます）。`198.51.100.99` の行は、まだ出ますか。しきい値しだいで、見逃しが出ることが分かります。

## 5 つの結果を、1 つの報告にまとめる

ここまでで、`findings` に、点検の結果が全部たまりました。pandas の表にして、**点検ごと・結果ごとの数**を見ましょう。「やってみよう」で、同じ点検を何度か動かしている場合、数は本文の値より増えます。そのときは、先頭の `findings = []` のセルから、上から順に動かし直してください。

```python
table = pd.DataFrame(findings)
print(len(table), "件")
print(table.groupby(["step", "status"]).size())
```

```text
18 件
step    status
DNS     異常なし      3
        要対応       3
メール     異常なし      1
        要対応       2
ログ      要対応       3
証明書     異常なし      3
配るファイル  異常なし      1
        要対応       2
dtype: int64
```

ネットワークにつながっていない環境では、`DNS` と `証明書` が、全部「確認できず」になります。ほかの 3 つは、外に出ないので、同じ結果になります。

この表から、**要対応だけを取り出して**、報告の文を作ります。「確認できず」があれば、それも書きます。**確かめられなかった点検は、「やり直す」という宿題**として報告に残すためです。

```python
def make_report(table):
    todo = table[table["status"] == "要対応"]
    unknown = table[table["status"] == "確認できず"]
    n_ok = (table["status"] == "異常なし").sum()
    lines = ["読書会サービス 点検報告",
             f"点検した項目 {len(table)} 件：異常なし {n_ok} 件、要対応 {len(todo)} 件、確認できず {len(unknown)} 件",
             "", "【要対応】"]
    for _, r in todo.iterrows():
        lines.append(f"・[{r['step']}] {r['item']}：{r['detail']}")
    if len(unknown) > 0:
        lines += ["", "【確認できず（ネットワークがつながる場所で、やり直す）】"]
        for _, r in unknown.iterrows():
            lines.append(f"・[{r['step']}] {r['item']}：{r['detail']}")
    return "\n".join(lines) + "\n"

report_text = make_report(table)
print(report_text)
```

```text
読書会サービス 点検報告
点検した項目 18 件：異常なし 8 件、要対応 10 件、確認できず 0 件

【要対応】
・[DNS] preview.no-such-name.invalid の IPv4 アドレス：その名前は存在しません
・[DNS] preview.no-such-name.invalid の 担当サーバー：その名前は存在しません
・[DNS] preview.no-such-name.invalid の メールの送信元の決まり（SPF）：v=spf1 で始まる TXT がありません
・[配るファイル] 会員に届いたもの：app.py：ハッシュが違います（壊れたか、書き換えられた）
・[配るファイル] 会員に届いたもの：extra.exe：一覧にないファイルです
・[メール] 届いたメール2：DMARC が pass ではありません {'spf': 'pass', 'dkim': 'none', 'dmarc': 'fail'}
・[メール] 届いたメール2：Return-Path（example.net）と From のドメインが違います
・[ログ] 総当たりの疑い：198.51.100.23 が、5 分の区切りで 10 回以上失敗したものの合計 120 回
・[ログ] 総当たりの疑い：198.51.100.99 が、5 分の区切りで 10 回以上失敗したものの合計 20 回
・[ログ] 要確認の成功：12/12 03:12 taro (198.51.100.99)：直前 30 分に 20 回失敗、ふだんの場所の外、ふだんの時間の外
```

## 報告に、ハッシュと署名を付ける

報告は、渡された人が、**途中で書き換えられていないか**を確かめられると安心です。第9回のハッシュと、第11回の署名の出番です。

- ハッシュ：報告の指紋。1 文字でも変われば、別の値になる
- 署名：点検した人の秘密鍵で報告に署名しておけば、**点検した人が作ったものか**まで確かめられる（ハッシュだけでは、書き換えた人が、ハッシュも付け直せてしまう。第9回）

```python
checker_private = ed25519.Ed25519PrivateKey.generate()      # 点検する人の秘密鍵
checker_public = checker_private.public_key()               # 報告を受け取る人に、先に渡しておく

report_bytes = report_text.encode("utf-8")
report_digest = hashlib.sha256(report_bytes).hexdigest()
report_signature = checker_private.sign(report_bytes)
print("報告の SHA-256：", report_digest[:32], "…")

def report_is_genuine(text, signature, public_key):
    # 署名が合えば True
    try:
        public_key.verify(signature, text.encode("utf-8"))
        return True
    except InvalidSignature:
        return False

print("そのまま            ：", report_is_genuine(report_text, report_signature, checker_public))
changed = report_text.replace("DMARC が pass ではありません", "問題ありません")   # 1 か所を書き換える
print("1 か所を書き換え    ：", report_is_genuine(changed, report_signature, checker_public))
```

```text
報告の SHA-256： 70567176fd19cbbd35a9e83e390ed7b1 …
そのまま            ： True
1 か所を書き換え    ： False
```

書き換えが見つかりました。SHA-256 の値は、報告の文字が 1 文字でも違えば変わります（「確認できず」が入ったときや、「やってみよう」で結果が足されたときは、本文と違う値になります）。**公開鍵を、報告とは別の道で渡しておく**こと（第11回）は、ここでも同じです。

## 点検で、できること・できないこと

この回の点検は、5 つとも「コードで確かめられること」でした。

- 点検は、**ある時点の、ある見方での結果**です。DNS の答えも、証明書の期限も、ログも、時間とともに変わります。月に一度、同じ点検を繰り返す（定期的に動かす）ことで、価値が出ます
- 「異常なし」は、「見つからなかった」です。「安全だ」ではありません（第7回「通してやってみる」でも見たとおりです）。点検に入れていない問題（たとえば、パスワードの弱い会員のアカウント）は、何も言えません
- 「確認できず」を、「異常なし」に混ぜてはいけません。確かめられなかったことは、確かめられなかったこととして、残します
- 見つかった「要対応」は、**自分（または自分の組織）が守っているもの**への対応につなげます。パスワードを変える、本人に確かめる、担当者に知らせる、ファイルを配り直す、といったことです（第14回）。見つけた相手に仕返しをしたり、ほかのコンピュータを調べたりはしません
- 報告には、鍵やパスワードそのものを、書かないようにします（AI に相談するときも、第1回「この教材での AI の使い方」のとおりです）。「どの点検で、何が見つかったか」だけを書けば、報告になります

## 例題

### 問1（コードを少し変える）

`table` から、**「要対応」の行だけ**を取り出し、`step`（点検の名前）ごとに、何件あるかを数えて表示してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。pandas の表から、`status` 列が特定の文字の行だけを取り出して、`step` 列ごとの行数を数えるには、どの順で何を書けばよいですか。」

### 問2（コードを少し変える）

`mail_ok` の `example.com` を、すべて `example.com.verify-login.example.net` に書き換えたメール（`From` のドメインが、よく似た別のドメインになったメール）を作って、`mail_problems(..., "mx.example.org", "example.com")` に渡してください。認証の結果は全部 `pass` のままですが、気になる点は出るでしょうか。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。Python の文字列の `replace` で、文字列の中の同じ文字を、全部別の文字に置き換えるには、どう書けばよいですか。」

### 問3（自分で書く）

点検の表を受け取り、**全体の結論を 1 つの文字で返す**関数 `overall(findings_table)` を書いてください。「要対応」が 1 件でもあれば `"要対応あり"`、要対応が無く「確認できず」が 1 件でもあれば `"やり直しが必要"`、どちらも無ければ `"見つからず"` を返します（「安全」とは返しません）。`table` と、ネットワークにつながらなかったつもりの、次の表 `offline` で試します。

```text
offline = pd.DataFrame([
    {"step": "DNS", "item": "example.com の IPv4 アドレス", "status": "確認できず", "detail": "引けませんでした（LifetimeTimeout）"},
    {"step": "配るファイル", "item": "手元の控え", "status": "異常なし", "detail": "3 個とも一覧のとおり"},
])
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。pandas の表の `status` 列に、ある文字が 1 つでも入っているかを調べるには、どう書けばよいですか。調べる順番に意味があるとき、`if` をどう並べればよいですか。」

### 問4（自分で書く）

ログの表（この回では `login`）と、このサーバーにいるユーザーの集合 `valid_users` を受け取り、**このサーバーにいないユーザー名で失敗した回数を、IP アドレスごとに数えて返す**関数 `invalid_user_counts(log_table, valid_users)` を書いてください。`invalid_user_counts(login, valid_users)` で試して、多い順に表示します（0 件の IP アドレスは、出さなくてかまいません）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。pandas の表から、`result` が `Failed` で、`user` が集合 `valid_users` に入っていない行だけを取り出すには、`isin` と `~` をどう使えばよいですか。」

## この回のポイント

- 第8回から第14回までの道具は、ばらばらに使うより、**1 つの点検の中で、順に使う**ほうが、役に立つ。名前（DNS）、証明書、配るファイル（ハッシュと署名）、メール（ヘッダー）、ログ（pandas）を、同じ形（点検・項目・結果・内容）で記録すれば、1 つの表にまとめられる
- 結果は「異常なし」「要対応」「**確認できず**」の 3 つに分ける。ネットワークの都合で確かめられなかったことを、「異常なし」に混ぜない。外に出る点検は `try` と `except` で囲み、止まらずに「確認できず」と残す
- 「異常なし」は、「見つからなかった」にすぎない。コードで探せない問題が残ることを、報告に書く。見つかった問題は、自分（自分の組織）が守るものへの対応（パスワード変更、本人への確認、担当者への連絡）につなぎ、仕返しや、ほかのコンピュータを調べることはしない
- 報告そのものにも、ハッシュと署名を付けると、書き換えが見つかる。ただし、公開鍵を別の道で渡しておくことが前提

## 解答

### 問1の解答

```python
todo = table[table["status"] == "要対応"]
print(todo.groupby("step").size())
```

```text
step
DNS       3
メール       2
ログ        3
配るファイル    2
dtype: int64
```

`table["status"] == "要対応"` で、行ごとに `True` か `False` の列を作り、それで行を絞っています（教材1 第1部 第11回「pandas」）。数は、ネットワークにつながっている場合の一例です（つながっていないと、`DNS` の行は、「確認できず」になり、ここには出ません）。

### 問2の解答

```python
mail_lookalike = mail_ok.replace("example.com", "example.com.verify-login.example.net")
for p in mail_problems(mail_lookalike, "mx.example.org", "example.com"):
    print("・", p)
```

```text
・ From のドメイン（example.com.verify-login.example.net）が example.com ではありません
```

認証の結果は全部 `pass` でも、`From` のドメインが、正しいドメインの**右の端**で終わっていない（実際は `example.net` のもの）ので、1 つ目の確かめに引っかかりました。`Return-Path` も同じ書き換えが入っているので、ずれは出ません。これは、第13回の「よく似たドメイン」の見分け方です。

### 問3の解答

```python
def overall(findings_table):
    statuses = set(findings_table["status"])     # 出てきた結果の種類を、集合にする
    if "要対応" in statuses:
        return "要対応あり"
    if "確認できず" in statuses:
        return "やり直しが必要"
    return "見つからず"

offline = pd.DataFrame([
    {"step": "DNS", "item": "example.com の IPv4 アドレス", "status": "確認できず", "detail": "引けませんでした（LifetimeTimeout）"},
    {"step": "配るファイル", "item": "手元の控え", "status": "異常なし", "detail": "3 個とも一覧のとおり"},
])
print("table  ：", overall(table))
print("offline：", overall(offline))
print("異常なしだけ：", overall(offline[offline["status"] == "異常なし"]))
```

```text
table  ： 要対応あり
offline： やり直しが必要
異常なしだけ： 見つからず
```

`if` の順番が、大事です。「確認できず」を先に見ると、要対応があっても「やり直しが必要」になり、急ぐ問題が後回しになります。逆に、「確認できず」を見ないと、`offline` は「見つからず」になり、確かめていない DNS を、問題なしと読み違えます。「要対応あり」のときも、「確認できず」の項目のやり直しは残ります（報告には、両方を書きます）。最後の行の結論を「安全」ではなく「見つからず」にしているのは、「異常なし」が「見つからなかった」にすぎないからです。

### 問4の解答

```python
def invalid_user_counts(log_table, valid_users):
    fails = log_table[(log_table["result"] == "Failed") & ~log_table["user"].isin(valid_users)]
    return fails.groupby("ip").size().sort_values(ascending=False)

print(invalid_user_counts(login, valid_users))
```

```text
ip
198.51.100.23    80
dtype: int64
```

`isin(valid_users)` は、「集合に入っているか」を行ごとに調べ、`~` で反対にしています。総当たりの 120 回のうち、`root`（このサーバーにいる）を除いた、`admin` と `ubuntu` の 80 回が、「いない名前」への失敗として数えられました。いない名前への失敗が多い IP アドレスは、総当たりやスプレーの手がかりになります（第14回）。

教材10「ネットワークとセキュリティ」は、この回で終わりです。インターネットの仕組みから、パスワードや鍵の守り方、そして DNS・ハッシュ・暗号・署名・証明書・メール・ログまでを、手を動かして確かめてきました。道具は、使いながら少しずつ身につきます。自分（や自分の組織）が守っているものを、決まった間隔で点検して、確かめられなかったことは「確認できず」と残す、という習慣を、続けてみてください。次に進むなら、ほかの教材から、興味のあるものを選んでください。
