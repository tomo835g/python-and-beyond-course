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

# 教材10「ネットワークとセキュリティ」第8回　名前から IP アドレスを調べる（DNS）

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/10_security/08_dns_lookup.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- Python で、名前（`example.com` など）から IP アドレス（IPv4 と IPv6）を調べ、逆に、IP アドレスから名前を調べて、うまくいかない場合も説明つきで扱える
- DNS が「リゾルバ → ルート → TLD → 権威サーバー」の順にたどること、答えが一定時間（TTL）だけ覚えられること（キャッシュ）を、手元のコードで確かめられる
- A・AAAA・CNAME・MX・TXT・NS といったレコードの種類を、`dnspython` で引いて読める。`/etc/hosts` や、似た名前を使ったごまかし（教材10 第6回「だまされないために」）が、DNS のどこに関わるかを説明できる

## 先に済ませておく回

- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第13回「エラーの読み方と直し方」（`try` と `except` も使います）
- 教材10 第2回「インターネットの仕組み」（IP アドレスと、DNS の最初の紹介）
- 教材10 第6回「だまされないために」（URL のホスト名の読み方）

教材10 の第1〜7回は「基本」で、この回からが、Python で実際に確かめる「手を動かして確かめる」です。基本の回を読んでいなくても、教材1 第1部を終えていれば進められますが、第2回と第6回は、先に読んでおくと分かりやすくなります。

## 外への通信について

この回では、はじめて、**ノートブックの外（インターネット）に問い合わせ**ます。ただし、守ることを決めておきます。

- 調べる名前は、`example.com`・`example.org` のように**説明や練習のために取っておかれている名前**、その名前を管理する団体（IANA）のサイト `www.iana.org`、公開の DNS サービスの名前と、`.invalid` のように**存在しないと決められている名前**だけにします
- 1 回の問い合わせは、名前を 1 つ聞くだけです。ほかのコンピュータを次々に調べて回る（スキャン）ことはしません
- 逆引きで調べる IP アドレスは、`8.8.8.8`（誰でも使える公開の DNS サービスのアドレス）などに限ります

また、ネットワークにつながっていない・会社や学校の都合で外への問い合わせが止められている、という場合もあります。そのとき、コードがエラーで止まってしまわないよう、問い合わせは `try` と `except` で囲み、**うまくいかなかった理由を文で表示する**形にします。`try:` の中を実行して、エラーが起きたら、`except ...:` の中を実行する書き方です（教材1 第1部 第13回「エラーの読み方と直し方」でも出てきます）。

この回の出力に出てくる IP アドレスや数値（TTL など）は、**実行した時点・実行した場所によって変わります**。本文に書いてある値は、書いたときの一例で、同じになるとは限りません。

最初に、この回で使う道具を入れます。`dnspython` は、DNS の問い合わせを細かく扱える、Python のライブラリです。Colab に入っていないことがあるので、`!pip install` で入れておきます（`!` で始まる行は、Python ではなく、Colab の端末の命令です。入っていれば、すぐに終わります）。

```python
!pip install -q dnspython
```

## 名前から IPv4 を調べる

教材10 第2回「インターネットの仕組み」では、`localhost` だけを調べました。今度は、`example.com` を調べます。`socket.gethostbyname("名前")` は、名前から **IPv4 の IP アドレス 1 つ**を返します。名前が引けなかったときは、`socket.gaierror` というエラーが起きます。`gaierror` は、通信まわりのエラーをまとめた `OSError` の仲間なので、下のコードでは、広い `OSError` で受け止めています。

```python
import socket

name = "example.com"
try:
    print(name, "の IPv4：", socket.gethostbyname(name))
except OSError as e:
    print("名前を引けませんでした：", e)
```

```text
example.com の IPv4： 104.20.23.154
```

この表示の数字は、書いたときの一例です。`example.com` のように大きなサービスが使っている名前は、**引くたびに、別の IP アドレスが返る**こともあります（何台ものサーバーで分担しているため）。

存在しない名前を引くと、どうなるでしょうか。`.invalid` で終わる名前は、「存在しない」と決められています。

```python
name = "no-such-name.invalid"
try:
    print(name, "の IPv4：", socket.gethostbyname(name))
except OSError as e:
    print("名前を引けませんでした：", e)
```

```text
名前を引けませんでした： [Errno 8] nodename nor servname provided, or not known
```

メッセージの文は、実行する環境（Windows・Mac・Colab など）で変わります。ここで大事なのは、**「名前が無い」ときも「ネットワークにつながっていない」ときも、同じ種類のエラーになりうる**ことです。エラーの文だけでは、どちらか分からないことがあります。

### やってみよう

`name` を `"example.org"` に変えて、上のセルを動かしましょう。そのあと、`"localhost"` や `"dns.google"` も試してみましょう。綴りを間違えた名前（`"exmaple.org"` など）は、試さないでおきます。実在する名前の綴り違いは、誰かが登録していることがあり（後の「似た名前と DNS」で扱います）、引けてしまうと、知らない相手に問い合わせることになるからです。間違えた名前で試したいときは、`"exmaple.invalid"` のように `.invalid` で終わらせます。

## IPv4 も IPv6 も、まとめて調べる

名前には、IPv4 と IPv6 の両方のアドレスが付いていることがあります（IPv4 と IPv6 は、教材10 第2回「インターネットの仕組み」で見ました）。`socket.getaddrinfo(名前, ポート番号)` は、つなぐための候補を**全部**返します。返ってくるのは、組（タプル）のリストで、1 組が 1 つの候補です。ここでは、アドレスの種類（`AF_INET` が IPv4、`AF_INET6` が IPv6）と、アドレスだけを取り出します。ポート番号（その計算機のどの窓口か。教材10 第2回）の 443 は、HTTPS がふつう使う窓口です。`proto=socket.IPPROTO_TCP` は、「TCP という通信の方法でつなぐ候補だけ」という指定で、付けないと、同じアドレスが方法違いで何度も出てきます。

```python
name = "example.com"
try:
    infos = socket.getaddrinfo(name, 443, proto=socket.IPPROTO_TCP)
    for family, _, _, _, sockaddr in infos:
        print(family.name, sockaddr[0])
except OSError as e:
    print("名前を引けませんでした：", e)
```

```text
AF_INET6 2606:4700:10::6814:179a
AF_INET6 2606:4700:10::ac42:93f3
AF_INET 104.20.23.154
AF_INET 172.66.147.243
```

行の数も、順番も、実行する環境によって変わります。IPv6 でつながらない環境では、`AF_INET6` の行が出ないこともあります。`for family, _, _, _, sockaddr in infos:` は、5 つの部品でできた組を、使う 2 つだけ名前を付けて取り出す書き方で、`_` は「使わないので、捨てる」という印です。

`ipaddress` を使うと、返ってきたアドレスの中身を調べられます（教材10 第2回）。公開されたアドレスなのか、自分の家や学校の中だけのアドレスなのかも、分かります。

```python
import ipaddress

try:
    for family, _, _, _, sockaddr in socket.getaddrinfo("example.com", 443, proto=socket.IPPROTO_TCP):
        addr = ipaddress.ip_address(sockaddr[0])
        print("IPv" + str(addr.version), addr, "プライベート？", addr.is_private)
except OSError as e:
    print("名前を引けませんでした：", e)
```

```text
IPv6 2606:4700:10::6814:179a プライベート？ False
IPv6 2606:4700:10::ac42:93f3 プライベート？ False
IPv4 104.20.23.154 プライベート？ False
IPv4 172.66.147.243 プライベート？ False
```

### やってみよう

`getaddrinfo` の `443` を `80` に変えて、動かしましょう。アドレスは変わるでしょうか、変わらないでしょうか。確かめたら、予想とくらべてみましょう（名前から IP アドレスを引くのは、窓口の番号とは関係なくできます。ポート番号は、そのあと「どの窓口へつなぐか」で使われます）。

## IP アドレスから名前を調べる（逆引き）

名前から番号を調べるのが DNS の「正引き」です。反対に、**番号から名前を調べる**のが**逆引き**です。逆引きも DNS の問い合わせで、PTR という種類のレコードを、`8.8.8.8` なら `8.8.8.8.in-addr.arpa` という特別な名前（数字を逆に並べたもの）で引きます。`socket.gethostbyaddr("IP アドレス")` は、名前、別名のリスト、アドレスのリストの 3 つを組で返します。

```python
ip = "8.8.8.8"
try:
    host, aliases, addrs = socket.gethostbyaddr(ip)
    print(ip, "の名前：", host)
except OSError as e:
    print("逆引きできませんでした：", e)
```

```text
8.8.8.8 の名前： dns.google
```

逆引きは、正引きより、**失敗することがずっと多い**です。逆引きの名前は、その IP アドレスを持っている側（サービスの運営者や、通信会社）が、自分で設定するものだからです。設定されていなければ、答えはありません。また、IP アドレスが変わったあとも、古い名前が残っていることがあります。次は、説明用に取っておかれているアドレス（`192.0.2.1`。実際のサービスには使われません）を逆引きします。

```python
ip = "192.0.2.1"
try:
    host, aliases, addrs = socket.gethostbyaddr(ip)
    print(ip, "の名前：", host)
except socket.herror as e:
    print(ip, "には逆引きの名前がありませんでした：", e)
except OSError as e:
    print("逆引きできませんでした（つながらない、など）：", e)
```

```text
192.0.2.1 には逆引きの名前がありませんでした： [Errno 1] Unknown host
```

`except` は、上から順に調べられます。`socket.herror` は、逆引きなど、アドレスについての問い合わせのエラーで、多くは「逆引きの名前が無い」場合です（環境によっては、つながらないときにも出ます）。`OSError` はもっと広い、通信まわりのエラーです（`herror` も `OSError` の仲間です）。**細かいほうを先に書く**のが決まりです。先に `OSError` を書くと、`herror` もそこで受け止められてしまい、下の `except` には届きません。

逆引きの名前は、アドレスを持っている側が好きに設定できるので、それだけで相手を信じてはいけません。たとえば、自分のアドレスの逆引きを、他人の名前の `www.example.com` にすることも、できてしまいます。そこで、**逆引きで出た名前を、もう一度正引きして、元の IP アドレスに戻るか**を確かめる方法があります。戻らなければ、名前は怪しい、ということです。

```python
def reverse_confirmed(ip):
    # 逆引き → 正引きで、元の IP に戻るかを調べる（結果を文で返す）
    try:
        host = socket.gethostbyaddr(ip)[0]
    except OSError as e:
        return "逆引きの名前なし（" + str(e) + "）"
    try:
        back = {info[4][0] for info in socket.getaddrinfo(host, None)}
    except OSError as e:
        return host + "（この名前を、正引きできない：" + str(e) + "）"
    if ip in back:
        return host + "（正引きで、元の IP に戻った）"
    return host + "（正引きしても、元の IP に戻らない。名前は信用できない）"

print(reverse_confirmed("8.8.8.8"))
print(reverse_confirmed("192.0.2.1"))
```

```text
dns.google（正引きで、元の IP に戻った）
逆引きの名前なし（[Errno 1] Unknown host）
```

`{ ... for info in ... }` は、結果を集合（教材1 第1部 第5回「辞書と集合」）にまとめる書き方で、同じアドレスが重なっても 1 つにしてくれます。この「逆引きして、正引きで確かめる」やり方は、メールの送り元を調べるときなどにも使われます（教材10 第13回「メールの送り主を確かめる」でも出てきます）。

## DNS の仕組み：誰に聞いて、誰が答えるのか

ここまでは、`socket` に「調べて」と頼むだけでした。その裏で、何が起きているのでしょうか。

自分のパソコンやスマートフォンは、ふつう、**リゾルバ**（キャッシュ DNS サーバー）という、DNS の問い合わせを代わりにやってくれる相手に聞きます。家のルーターや、学校・会社が用意したもの、あるいは `8.8.8.8` のような公開のものです。リゾルバは、知らない名前なら、次の順にたどって調べます。

```text
自分のパソコン
   │ 「example.com の IP は？」
   ▼
リゾルバ（代わりに調べてくれる）
   │ ① ルートサーバー　　　　：「.com のことは、この TLD サーバーに聞いて」
   │ ② TLD サーバー（.com）　：「example.com のことは、この権威サーバーに聞いて」
   │ ③ 権威サーバー　　　　　：「example.com の IP は、これです」（持ち主が管理する、正式な答え）
   ▼
答えをパソコンに返す（そして、しばらく覚えておく）
```

- **ルートサーバー**：名前の一番右（`.com`、`.jp` など）の担当を知っています。`a.root-servers.net` から `m.root-servers.net` までの 13 の名前があり、それぞれ、世界中にたくさんの複製が置かれています
- **TLD サーバー**：`.com` や `.jp` のような**トップレベルドメイン**（TLD）の中の、各名前の担当を知っています
- **権威サーバー**：その名前の持ち主が管理する、正式な答えを持つサーバーです

名前は、右から順に絞り込まれていきます（教材10 第6回「だまされないために」で、ホスト名を右から読んだのと同じ向きです）。

この「①②③」を、`dnspython` で、**自分の手で 1 つずつたどって**みます。ルートサーバー（`198.41.0.4`、`a.root-servers.net` のアドレスで、公開されています）に聞くところから始めます。**聞くのは `example.com` の名前 1 つだけ**で、3 回ほどの問い合わせです。UDP という、短い問い合わせに向いた通信の方法を使います（`dns.query.udp`）。

コードは少し長いので、中身を 1 行ずつ追わなくてかまいません。動かして、出てくる数行を上の図と見比べてください。

```python
import dns.message
import dns.query
import dns.rdatatype

def trace(name, first_server="198.41.0.4", max_steps=5):
    # ルートから順に、名前を持つ権威サーバーまでたどる（「どこへ聞き直せ」と言われたら、そこへ聞く）
    query = dns.message.make_query(name, "A")
    server = first_server
    for step in range(1, max_steps + 1):
        try:
            reply = dns.query.udp(query, server, timeout=5)
        except Exception as e:
            print(step, "回目：", server, "に聞けませんでした：", type(e).__name__)
            return
        if reply.answer:
            for rrset in reply.answer:
                print(step, "回目：", server, "が答えた →", rrset.to_text().replace("\n", " / "))
            return
        # 答えが無いとき、「次はここに聞いて」という案内（authority）に、担当のサーバーの名前（NS）が入っている
        next_names = []
        for rrset in reply.authority:
            if rrset.rdtype == dns.rdatatype.NS:
                for rd in rrset:
                    next_names.append(rd.to_text())
        if not next_names:
            print(step, "回目：", server, "から、答えも案内も来ませんでした")
            return
        zone = reply.authority[0].name
        print(step, "回目：", server, "は答えを持たず、「" + str(zone) + "」の担当を教えてくれた →", next_names[:2], "…")
        # 案内のサーバーの IPv4 アドレス（A）が、おまけ（additional）に付いていれば、それを使う
        glue = []
        for rrset in reply.additional:
            if rrset.rdtype == dns.rdatatype.A:
                for rd in rrset:
                    glue.append(rd.to_text())
        if glue:
            server = glue[0]
        else:
            try:
                server = socket.gethostbyname(next_names[0].rstrip("."))
            except OSError as e:
                print("次の相手のアドレスを引けませんでした：", e)
                return

trace("example.com")
```

```text
1 回目： 198.41.0.4 は答えを持たず、「com.」の担当を教えてくれた → ['l.gtld-servers.net.', 'j.gtld-servers.net.'] …
2 回目： 192.41.162.30 は答えを持たず、「example.com.」の担当を教えてくれた → ['hera.ns.cloudflare.com.', 'elliott.ns.cloudflare.com.'] …
3 回目： 108.162.192.162 が答えた → example.com. 300 IN A 104.20.23.154 / example.com. 300 IN A 172.66.147.243
```

流れが、上の図のとおりです。1 回目はルート、2 回目は `.com` の TLD サーバー、3 回目は `example.com` の権威サーバーです。サーバーの名前、アドレス、数字は、実行した時点で変わることがあります。つながらない環境では、「聞けませんでした」と出ます。

ふだんは、この作業をリゾルバがやってくれるので、自分のプログラムが、ルートまで聞きに行くことは、ありません。

### 覚えておく仕組み：キャッシュと TTL

毎回ルートから聞いていたら遅いので、リゾルバは**答えを一定時間だけ覚えておきます**（キャッシュ）。その時間が **TTL**（Time To Live、生きている時間。単位は秒）です。上の答えに付いていた `300` も、TTL です。権威サーバーの管理者が、「この答えは 300 秒、覚えていてよい」と決めて、答えに付けています。

覚えている間は、聞き直さずに、覚えている答えを返します。時間が過ぎたら忘れて、聞き直します。この仕組みを、**時刻を自分で決められる**小さな模型で確かめます。本物の DNS には問い合わせず、手元の辞書だけで動きます。

```python
records = {"www.example.test": ("192.0.2.10", 300)}  # 本物の権威サーバーの代わり：{名前: (IP, TTL)}
cache = {}        # リゾルバが覚えている答え：{名前: (IP, 忘れる時刻)}
asked = []        # 権威サーバーに聞いた時刻の記録

def resolve(name, now):
    # now 秒の時点で name を引く。覚えていて、まだ忘れる時刻の前なら、それを返す
    if name in cache and now < cache[name][1]:
        return cache[name][0] + "（覚えていた答え）"
    ip, ttl = records[name]
    asked.append(now)
    cache[name] = (ip, now + ttl)
    return ip + "（権威サーバーに聞いた）"

for now in [0, 100, 299, 301]:
    print(now, "秒：", resolve("www.example.test", now))
print("権威サーバーに聞いた回数：", len(asked))
```

```text
0 秒： 192.0.2.10（権威サーバーに聞いた）
100 秒： 192.0.2.10（覚えていた答え）
299 秒： 192.0.2.10（覚えていた答え）
301 秒： 192.0.2.10（権威サーバーに聞いた）
権威サーバーに聞いた回数： 2
```

TTL が長いと、権威サーバーへの問い合わせが減って速くなります。一方、サーバーを引っ越して IP アドレスを変えても、**古い答えが TTL の間は残る**ので、全員に新しい答えが届くまで時間がかかります。引っ越しの前に、TTL を短くしておく、という工夫もあります。

### やってみよう

`for` の行の時刻の並びを `[0, 100, 299, 301]` から `[0, 301, 400, 700]` に変えて、権威サーバーに聞いた回数を予想してから、動かしましょう。そのあと、`("192.0.2.10", 300)` の `300` を `60` に変えると、回数がどう変わるかも見ましょう。

## レコードの種類を引く

DNS に登録されている 1 件 1 件の情報を、**レコード**といいます。名前から IP アドレスを引くのは、レコードの種類の 1 つ（A や AAAA）にすぎません。ほかにも、次のような種類があります。

| 種類 | 中身 | 使い道 |
| --- | --- | --- |
| A | IPv4 アドレス | 名前から IPv4 を引く |
| AAAA | IPv6 アドレス | 名前から IPv6 を引く |
| CNAME | 別の名前（正式な名前） | 「この名前は、あの名前の別名」と案内する |
| MX | メールを受け取るサーバーの名前 | メールの宛先を探す |
| TXT | 文字の情報 | 持ち主の確認や、メールの送り元の決まり（教材10 第13回「メールの送り主を確かめる」）に使う |
| NS | その名前の権威サーバー | 担当のサーバーを案内する |
| PTR | 名前 | IP アドレスから名前を引く（逆引き） |

`dns.resolver.resolve("名前", "種類")` で、この種類のレコードを引けます。リゾルバは、この環境が使っているもの（自動で選ばれます）に聞きます。問い合わせが失敗する理由は、1 つではないので、`dnspython` の、よくあるエラーを分けて書きます。

- `dns.resolver.NXDOMAIN`：その名前が存在しない
- `dns.resolver.NoAnswer`：名前はあるが、その種類のレコードが無い
- `dns.exception.Timeout`：返事が来ない（つながらない、時間切れ）
- `dns.resolver.NoNameservers`：どのリゾルバも、答えられなかった

まず、1 つ引く関数を作ります。

```python
import dns.resolver
import dns.exception

def lookup(name, rtype):
    # name の rtype のレコードを引いて、見やすい文字のリストで返す（失敗したら、理由を文で返す）
    try:
        answer = dns.resolver.resolve(name, rtype, lifetime=5)
    except dns.resolver.NXDOMAIN:
        return ["（その名前は、存在しません）"]
    except dns.resolver.NoAnswer:
        return ["（名前はあるが、" + rtype + " のレコードは、ありません）"]
    except dns.exception.Timeout:
        return ["（返事が来ませんでした。ネットワークを確かめてください）"]
    except Exception as e:
        return ["（引けませんでした：" + type(e).__name__ + "）"]
    ttl = answer.rrset.ttl
    return [rd.to_text() + "　[TTL " + str(ttl) + "]" for rd in answer]

for rtype in ["A", "AAAA", "NS", "MX", "TXT"]:
    print(rtype)
    for line in lookup("example.com", rtype):
        print("   ", line)
```

```text
A
    104.20.23.154　[TTL 100]
    172.66.147.243　[TTL 100]
AAAA
    2606:4700:10::6814:179a　[TTL 251]
    2606:4700:10::ac42:93f3　[TTL 251]
NS
    elliott.ns.cloudflare.com.　[TTL 86153]
    hera.ns.cloudflare.com.　[TTL 86153]
MX
    0 .　[TTL 53]
TXT
    "v=spf1 -all"　[TTL 53]
```

実行した時点の `example.com` の様子の一例です（値や、TXT の行数は変わります）。ここから、いくつか読み取れます。

- TTL が、権威サーバーが付けた 300 より小さく、実行するたびに違うことがあります。リゾルバが**覚えていた答え**を返すときは、「あと何秒覚えていてよいか」という残りの時間を付けるからです。キャッシュが働いている様子が、ここで見えます
- A と AAAA は、`getaddrinfo` で見た IPv4 と IPv6 と、同じ種類の情報です
- NS が、権威サーバーの名前です。さっきの 3 回目の問い合わせ先は、この中のどれかでした
- MX の `0 .` は、「メールを受け取るサーバーはありません」という、特別な書き方（Null MX）で、`example.com` のように、メールを使わない名前に付けることがあります。数字（0）は、優先順位で、数が小さいほうが先に使われます
- TXT に出てくる `v=spf1 ...` は、「この名前を送り元に使ってよい、メールのサーバーの一覧」を書く決まり（SPF）です。教材10 第13回「メールの送り主を確かめる」で扱います

次に、**存在しない名前**と、**あるけれど、その種類が無い名前**を引いて、エラーの分けかたを確かめます。

```python
print(lookup("no-such-name.invalid", "A"))
print(lookup("example.com", "CNAME"))
```

```text
['（その名前は、存在しません）']
['（名前はあるが、CNAME のレコードは、ありません）']
```

### CNAME：別名をたどる

CNAME は、「この名前の正式な名前は、あれです」という案内です。A を引くと、リゾルバが CNAME を自動でたどって、最後の A を返します。たどった先の名前は、`answer.canonical_name` に入っています。

```python
def show_canonical(name):
    try:
        answer = dns.resolver.resolve(name, "A", lifetime=5)
    except Exception as e:
        print(name, "を引けませんでした：", type(e).__name__)
        return
    print("聞いた名前：", name)
    print("正式な名前：", answer.canonical_name)
    print("別名をたどった？", str(answer.canonical_name).rstrip(".") != name)

show_canonical("www.iana.org")
```

```text
聞いた名前： www.iana.org
正式な名前： www.iana.org.cdn.cloudflare.net.
別名をたどった？ True
```

名前によって、CNAME があるかどうかは違い、**同じ名前でも、あとで変わることがあります**。この結果は、実行した時点のものです。「聞いた名前」と「正式な名前」が違えば、CNAME をたどったということです。大きなサイトでは、自分の名前から、配信を担当する別の会社の名前へ、CNAME でつないでいることがあります。

### やってみよう

「レコードの種類を引く」の最初のセルの `lookup("example.com", rtype)` の `"example.com"` を `"example.org"` に変えて動かし、`example.com` とくらべてみましょう。次に、そのセルをもう一度動かして、TTL の数字がどう変わるかも見ましょう。最後に、`show_canonical("www.iana.org")` の名前を `"example.com"` に変えると、「別名をたどった？」がどうなるかを確かめましょう（どれも実行した時点の登録で、変わることがあります）。

## 手元の「電話帳」：hosts ファイル

DNS に聞く前に、**自分のパソコンの中のメモ**を先に見る仕組みがあります。それが、**hosts ファイル**です（Mac・Linux・Colab では `/etc/hosts`、Windows では `C:\Windows\System32\drivers\etc\hosts`）。「この名前は、この IP アドレス」と 1 行ずつ書いてあり、**ふつうは、DNS より先に使われます**（`socket` の関数は、この順で調べます。`dnspython` は DNS にだけ聞くので、hosts は見ません）。`localhost` が `127.0.0.1` になるのも、ここに書いてあるからです。

`/etc/hosts` の中身を、読むだけで表示します（変更はしません）。`open("…")` でファイルを開き、1 行ずつ読みます。`#` で始まる行はメモなので、飛ばします。

```python
try:
    with open("/etc/hosts", encoding="utf-8") as f:
        for line in f:
            line = line.strip()
            if line and not line.startswith("#"):
                print(line)
except OSError as e:
    print("このパソコンには、/etc/hosts がないようです：", e)
```

```text
127.0.0.1	localhost
::1	localhost ip6-localhost ip6-loopback
```

表示される行は、環境によって違います。自分のパソコンで動かしているときは、ほかの行が出ることもあります。

hosts ファイルは、開発のときに便利ですが、悪用もされます。**悪意のあるプログラムが hosts ファイルを書き換えて、銀行の名前を、偽のサイトの IP アドレスに向ける**ことができます。URL が本物の名前のままでも、偽のサイトが開いてしまう手口です（DNS の答えをすり替える手口とまとめて、ファーミングと呼ばれます）。手元で、この動きを模型にします（本物の hosts ファイルは書き換えません）。

```python
def parse_hosts(text):
    # hosts ファイルの文字を読んで、{名前: IP} の辞書にする
    table = {}
    for line in text.splitlines():
        line = line.split("#")[0].strip()      # # から後ろはメモ
        if not line:
            continue
        parts = line.split()                   # 空白で区切る：最初が IP、残りが名前
        ip = parts[0]
        names = parts[1:]
        for n in names:
            table[n] = ip
    return table

def resolve_like_os(name, hosts_text):
    # まず hosts を見て、無ければ DNS に聞く、という順番の模型
    table = parse_hosts(hosts_text)
    if name in table:
        return table[name] + "（hosts に書いてあった）"
    try:
        return socket.gethostbyname(name) + "（DNS に聞いた）"
    except OSError as e:
        return "引けませんでした：" + str(e)

normal_hosts = """
127.0.0.1  localhost
"""
tampered_hosts = """
127.0.0.1  localhost
192.0.2.99  example.com   # 偽のサイトの住所（模型。実在しない）
"""

print("ふだん：      ", resolve_like_os("example.com", normal_hosts))
print("書き換えられた：", resolve_like_os("example.com", tampered_hosts))
```

```text
ふだん：       104.20.23.154（DNS に聞いた）
書き換えられた： 192.0.2.99（hosts に書いてあった）
```

2 つ目では、`example.com` という**正しい名前のまま**なのに、行き先が変わっています。教材10 第6回「だまされないために」のように、URL を点検しても、見抜けません。この種の手口への備えは、パソコンをウイルスに感染させないこと、OS やセキュリティソフトを新しくしておくこと、そして、次の回以降で学ぶ **HTTPS の証明書の確認**（教材10 第12回「HTTPS と証明書を確かめる」）です。

## 似た名前と DNS

教材10 第6回「だまされないために」では、`examp1e.com`（`l` を `1` にする）のように、**本物に似せた名前**を見分ける方法を見ました。DNS から見ると、偽サイトを作る側の仕事は、簡単です。

1. 本物に似た名前を、**安い値段で登録**する（名前は、誰でも、空いていれば登録できます）
2. 自分のサーバーの IP アドレスを、その名前の A レコードに書く
3. 本物そっくりのページを置いて、リンクを送りつける

つまり、DNS で名前が引けて、IP アドレスが返ってきたということは、**「誰かがその名前を登録した」ことしか意味しません。安全の証拠ではありません**。見分けるときの手がかりは、名前そのものです。ここでは、本物の名前の一覧に対して、**どのくらい似ているか**を `difflib`（Python に入っている、文字列を比べる道具）で数字にします。`SequenceMatcher(None, a, b).ratio()` は、2 つの文字が似ているほど 1 に近い数を返します。

```python
from difflib import SequenceMatcher

official_names = ["example.com", "example.org"]

def most_similar(name):
    # 本物の名前の中で、いちばん似ているものと、その似ている度合いを返す
    scored = [(SequenceMatcher(None, name, o).ratio(), o) for o in official_names]
    return max(scored)

for candidate in ["example.com", "examp1e.com", "exarnple.com", "example-login.com", "wikipedia.org"]:
    score, official = most_similar(candidate)
    mark = "同じ" if candidate in official_names else ("似ている" if score >= 0.85 else "似ていない")
    print(f"{candidate:20} いちばん近いのは {official}（{score:.2f}）→ {mark}")
```

```text
example.com          いちばん近いのは example.com（1.00）→ 同じ
examp1e.com          いちばん近いのは example.com（0.91）→ 似ている
exarnple.com         いちばん近いのは example.com（0.87）→ 似ている
example-login.com    いちばん近いのは example.com（0.79）→ 似ていない
wikipedia.org        いちばん近いのは example.org（0.50）→ 似ていない
```

`max(scored)` は、組の 1 つ目（似ている度合い）がいちばん大きい組を選びます。`{candidate:20}` は、行の頭がそろうように、20 文字分の幅を取って表示する書き方です。「似ている」とする境目の `0.85` は、この回で決めた目安で、正しい値が決まっているわけではありません。

数字だけでは見逃すものがあります（4 つ目の `example-login.com` は、本物の名前をそのまま含んでいて、だましに使われやすい形なのに、0.85 に届いていません）。境目を下げれば拾えますが、今度は、関係のない名前まで「似ている」に入りやすくなります。数字は手がかりの 1 つで、教材10 第6回「だまされないために」の、ホスト名を部品に分けて読む方法と、組み合わせて使います。完全に見分けるコードは、ありません。

`.invalid` や `.test` で終わる名前は、インターネットの DNS には登録されないと決められています。名前の点検の練習には、こうした名前を使うと、安全です。

```python
print(lookup("examp1e.test", "A"))
```

```text
['（その名前は、存在しません）']
```

## DNS の問い合わせは、道の途中で見える

ふつうの DNS の問い合わせは、**暗号化されません**。UDP の 53 番の窓口に、名前がそのまま書かれた短い文が飛びます。問い合わせの中身（そのままの文）を、通信せずに、手元で作って見てみます。`dns.message.make_query` は問い合わせの文を作り、`.to_wire()` は、実際に送られるバイト列にします。

```python
import dns.message

q = dns.message.make_query("example.com", "A")
wire = q.to_wire()
print(wire)
print("16 進数で：", wire.hex(" "))
```

```text
b'\x18\\\x01\x00\x00\x01\x00\x00\x00\x00\x00\x00\x07example\x03com\x00\x00\x01\x00\x01'
16 進数で： 18 5c 01 00 00 01 00 00 00 00 00 00 07 65 78 61 6d 70 6c 65 03 63 6f 6d 00 00 01 00 01
```

先頭の 2 バイト（`18 5c`）は、問い合わせごとにランダムな番号です。そのあとに、`example` と `com` という名前が、**そのまま読める文字**で入っています（`07` と `03` は、そのあとの文字数）。暗号化されていない通信は、同じネットワークにいる人（無料の Wi-Fi の持ち主など）や、途中の通信業者に、見えてしまいます。**どのサイトの名前を調べたか**、つまり、どのサイトを見ようとしているかが、分かるのです。ページの中身（HTTPS で暗号化された部分）が見えなくても、です。

この問題への対策が、DNS の問い合わせ自体を暗号化する仕組みです。代表的なものが **DoH**（DNS over HTTPS。HTTPS の中に問い合わせを入れる）と **DoT**（DNS over TLS。HTTPS と同じ暗号の仕組みで、DNS 専用の窓口 853 番を使う）で、ブラウザや OS の設定で、使えることがあります。公開の DNS サービスの中には、DoH の窓口を持つものがあります。次は、その 1 つ（Google の公開 DNS）が用意している、HTTPS で聞いて **JSON という書き方で**答えをもらう窓口に問い合わせるコードです（正式な DoH は、上で見たバイト列そのものを HTTPS で送りますが、HTTPS で包むという考え方は同じです。HTTPS で送るので、途中の人には、どの名前を聞いたかは見えません。JSON は、教材10 第3回「Web と API」で見ました）。

```python
import json
import urllib.request

url = "https://dns.google/resolve?name=example.com&type=A"
try:
    with urllib.request.urlopen(url, timeout=10) as res:
        data = json.load(res)
    for ans in data.get("Answer", []):
        print(ans["name"], "TTL", ans["TTL"], ans["data"])
except Exception as e:
    print("DoH の窓口に聞けませんでした：", type(e).__name__, e)
```

```text
example.com. TTL 300 104.20.23.154
example.com. TTL 300 172.66.147.243
```

ただし、DoH は万能ではありません。

- 暗号化されるのは、**自分と、DoH を提供する相手の間**です。**相手（リゾルバの運営者）には、何を調べたかが見えます**。信頼できる相手を選ぶ、ということです
- そのあとに、そのサイトへつなぐ通信の中には、サイトの名前が見える部分が残ることがあります
- 学校や会社が DNS で、危険なサイトをふさいでいる場合、DoH を使うと、その仕組みを通らなくなります。決まりのある場所では、設定を勝手に変えないでください

## 実例：名前の「健康診断」

ここまでの道具を合わせて、ある名前について、次の 3 つを 1 度に調べる関数を作ります。

- IP アドレス（IPv4 と IPv6）が引けるか
- 権威サーバー（NS）はどこか
- メールを受け取る設定（MX）があるか

ふだんの運用で、「自分のサイトの名前が、ちゃんと引けるか」を確かめるときの、考え方と同じです。**調べるのは、公開されている、自分の名前か、`example.com` のような練習用の名前**に限ります。

```python
def dns_report(name):
    # 名前について、引けること・担当サーバー・メールの設定を、まとめて表示する
    print("==", name, "==")
    for rtype in ["A", "AAAA", "NS", "MX"]:
        lines = lookup(name, rtype)
        if lines[0].startswith("（"):
            print(" ", rtype, "：", lines[0])      # 引けなかった理由
        else:
            print(" ", rtype, "：", len(lines), "件")

for n in ["example.com", "example.org", "no-such-name.invalid"]:
    dns_report(n)
```

```text
== example.com ==
  A ： 2 件
  AAAA ： 2 件
  NS ： 2 件
  MX ： 1 件
== example.org ==
  A ： 2 件
  AAAA ： 2 件
  NS ： 2 件
  MX ： 1 件
== no-such-name.invalid ==
  A ： （その名前は、存在しません）
  AAAA ： （その名前は、存在しません）
  NS ： （その名前は、存在しません）
  MX ： （その名前は、存在しません）
```

件数は、実行した時点の登録で、変わることがあります。ネットワークにつながっていない環境では、どの行も「返事が来ませんでした」などになります。それでも、コードは最後まで動きます。

## 例題

### 問1（コードを少し変える）

`reverse_confirmed("8.8.8.8")` の `"8.8.8.8"` を、`"8.8.4.4"`（これも公開の DNS サービスのアドレスです）に変えて、動かしてください。何と表示されるかを、見てみましょう。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。Python の `socket.gethostbyaddr` が何を返すのか、答えのコードは書かずに、返ってくる 3 つのものを 1 つずつ説明してください。」

### 問2（コードを少し変える）

`lookup` を使って、`example.org` の `TXT` レコードを引いてください。その中に、`v=spf1` で始まる行があるかも、目で確かめましょう。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。Python で、自分が作った関数 `lookup(name, rtype)` を、名前と種類を変えて呼ぶには、どうすればよいですか。」

### 問3（自分で書く）

名前を 1 つ受け取り、DNS で IPv4 が引ければ `True`、引けなければ `False` を返す関数 `is_resolvable(name)` を作ってください。`socket.gethostbyname` と `try`・`except` を使います。`"example.com"` と `"no-such-name.invalid"` で試しましょう。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。Python で、エラーが起きたら `False` を返し、起きなければ `True` を返す関数は、どう書けばよいですか。」

### 問4（自分で書く）

次の hosts ファイルの文字（模型）を `parse_hosts` で読んで、`"intranet.test"` の IP アドレスを取り出してください。そのうえで、hosts に**書かれていない**名前 `"missing.test"` を引いたときも、エラーにならず「hosts には、ありません」と表示するようにしてください（辞書の `in` や `.get` を使います）。

```python
sample = """
127.0.0.1   localhost
10.0.0.5    intranet.test files.test   # 社内の模型
"""
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。Python の辞書で、キーが無いときにエラーにならずに、代わりの値を返すには、どうすればよいですか。」

## この回のポイント

- 名前から IP アドレスは `socket.gethostbyname`（IPv4 を 1 つ）と `socket.getaddrinfo`（IPv4 と IPv6 の全部）で調べる。逆引きは `gethostbyaddr` で、**失敗することも多く、名前は持ち主が決める**ので、それだけで信じない。外への問い合わせは、必ず `try` と `except` で囲み、理由を文で出す
- DNS は、リゾルバが、ルート → TLD → 権威サーバーとたどって調べる。答えは TTL の間だけ覚えられる（キャッシュ）ので、変更が行き渡るには時間がかかる
- レコードには A・AAAA・CNAME・MX・TXT・NS などがあり、`dnspython` で引ける。名前が引けることは、安全の証拠ではない。hosts ファイルの書き換えや、似た名前の登録で、だまされることがある
- 暗号化されていない DNS の問い合わせは、途中で見える。DoH や DoT は問い合わせを暗号化するが、相手には見える

## 解答

### 問1の解答

```python
print(reverse_confirmed("8.8.4.4"))
```

```text
dns.google（正引きで、元の IP に戻った）
```

`8.8.8.8` と `8.8.4.4` は、同じ公開 DNS サービスの、別のアドレスなので、同じ名前が返ります。環境によっては、逆引きできないと出ることもあります。

### 問2の解答

```python
for line in lookup("example.org", "TXT"):
    print(line)
```

```text
"v=spf1 -all"　[TTL 300]
```

（ほかの行が並ぶこともあります。）`v=spf1 -all` は、「この名前から、メールを送るサーバーは、1 つもない」という意味です（教材10 第13回「メールの送り主を確かめる」で詳しく扱います）。行の数や中身は、実行した時点で変わることがあります。

### 問3の解答

```python
def is_resolvable(name):
    try:
        socket.gethostbyname(name)
        return True
    except OSError:
        return False

print(is_resolvable("example.com"))
print(is_resolvable("no-such-name.invalid"))
```

```text
True
False
```

ネットワークにつながっていないと、`example.com` も `False` になります。`False` は「名前が無い」とは限らず、「引けなかった」という意味です。

### 問4の解答

```python
table = parse_hosts(sample)
print(table["intranet.test"])
print(table.get("missing.test", "hosts には、ありません"))
```

```text
10.0.0.5
hosts には、ありません
```

`table["missing.test"]` と書くと `KeyError` になります。`.get(キー, 代わりの値)` を使うと、キーが無いときも、エラーにならず、代わりの値が返ります。

次の回：第9回「ハッシュで改ざんを見つける」
