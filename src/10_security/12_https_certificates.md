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

# 教材10「ネットワークとセキュリティ」第12回　HTTPS と証明書を確かめる

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/10_security/12_https_certificates.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- `ssl` と `socket` で、公開されているサイトに TLS（HTTPS の暗号化の部分）でつなぎ、`getpeercert()` で、証明書の中身（発行先・名前の一覧・発行者・有効期限）と、使われた TLS の版・暗号の組を読める
- 証明書の鎖（サイトの証明書 → 中間の認証局 → ルート証明書）と、「信用する出発点」の一覧を説明できる。期限切れ・名前が合わない・自己署名の証明書でつなぐと失敗することを確かめ、理由を読める
- 検証を切る（`verify=False`、`CERT_NONE`）ことが、なぜ危ないかを説明できる。`requests` で HTTPS のページを取れる。「鍵マークが出ている」ことと「相手が信用できる」ことが別だと説明できる

## 先に済ませておく回

- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第13回「エラーの読み方と直し方」（`try` と `except` も使います）
- 教材10 第11回「暗号の仕組み2：公開鍵と電子署名」（公開鍵・署名・鍵交換・証明書の模型。この回はその続きで、本物の証明書を見ます）

教材10 の第1〜7回は「基本」で、第8回「名前から IP アドレスを調べる（DNS）」からが、Python で実際に確かめる「手を動かして確かめる」です。基本の回を読んでいなくても、教材1 第1部を終えていれば進められますが、第3回「Web と API」と第6回「だまされないために」は、先に読んでおくと分かりやすくなります。

## 外への通信について

この回では、第8回「名前から IP アドレスを調べる（DNS）」と同じく、ノートブックの外（インターネット）につなぎます。守ることを決めておきます。

- つなぐ先は、`example.com`（説明や練習のために取っておかれている名前）と、`www.python.org`（Python の公式サイト。誰もが開くサイトです）だけにします。つなぐのは 443 番（HTTPS の窓口）だけで、ほとんどは**証明書を受け取って読むだけ**です。ページを取るのは、`requests` の節で、`example.com` と練習用のサイトのトップページを 1 枚ずつ取るときだけです。ログインはしません
- 「失敗する証明書」を見るために、**badssl.com** の練習用のサイトにもつなぎます。これは、ブラウザやプログラムが、おかしな証明書をきちんと断るかを試すために、**わざと壊れた証明書を置いて公開されている練習用のサイト**です。つなぐのは、本文と例題を合わせて、1 つのサイトに数回だけです
- ほかのコンピュータを次々に調べて回ること（スキャン）はしません

また、ネットワークにつながっていない・学校や会社の都合で外への通信が止められている、ということもあります。そのとき、コードが止まらないよう、つなぐところは `try` と `except` で囲み、**うまくいかなかった理由を文で表示する**形にします。badssl.com のサイトは、公開の練習用なので、閉じられることもあります。その場合も、表示される理由を読めば十分です。

この回の出力に出てくる**期限・発行者・TLS の版・暗号の組などは、実行した時点で変わります**。本文に書いてある値は、書いた時点（2026年12月）の一例で、同じになるとは限りません。サイトは、期限が近づくと証明書を取り替えますし、TLS の設定も変えます。

## まず、TLS でつなぐ

第3回「Web と API」では、`http` の通信は、お願いも返事も人間が読める文字のまま流れることを見ました。`https` は、その**手前に、暗号化された道を作る**ものです。その暗号化の部分を **TLS**（Transport Layer Security）と呼びます。HTTP の「お願いと返事」の形は同じで、道が暗号化されるだけです。

第11回「暗号の仕組み2：公開鍵と電子署名」で見た部品が、ここで全部出てきます。

1. サーバーが、**証明書**（名前と公開鍵に、認証局が署名したもの）を送ってくる
2. クライアント（この回では Python）が、証明書を**確かめる**（誰が署名したか、名前は合っているか、期限は切れていないか）
3. サーバーは、証明書の公開鍵と組になる**秘密鍵で、このやり取りに署名**して、自分がその証明書の本当の持ち主だと示す（証明書そのものは公開されていて、誰でも写せるためです）
4. 鍵交換（X25519 など）で、2 人だけの共通鍵を決める
5. その後の通信は、共通鍵（AES-GCM など）で暗号化する

ここでは分かりやすさのために、この順に並べました。実際の順番は TLS の版で違い、いま広く使われている TLS 1.3 では、鍵交換が先に始まり、証明書も暗号化されて届きます。

この流れを、自分で組み立てる必要はありません。Python の `ssl` が、全部やってくれます。`socket`（第8回「名前から IP アドレスを調べる（DNS）」で出てきた、通信の窓口）でつないだ道を、`ssl` で包みます。

```python
import socket
import ssl

host = "example.com"
context = ssl.create_default_context()      # 「ふつうの、きちんと確かめる」設定

try:
    with socket.create_connection((host, 443), timeout=5) as raw:
        with context.wrap_socket(raw, server_hostname=host) as tls:
            print("つながりました:", host)
            print("TLS の版  :", tls.version())
            print("暗号の組  :", tls.cipher())
except (OSError, ssl.SSLError) as e:
    print("つながりませんでした:", type(e).__name__, e)
```

```text
つながりました: example.com
TLS の版  : TLSv1.3
暗号の組  : ('TLS_AES_256_GCM_SHA384', 'TLSv1.3', 256)
```

書いたことを順に見ます。

- `ssl.create_default_context()`：標準の安全な設定の「通信の設計図」を作ります。この設定では、**証明書を確かめる**ことと、**名前が合っているかを確かめる**ことが、最初から有効になっています
- `socket.create_connection((host, 443), timeout=5)`：`example.com` の 443 番（HTTPS の窓口）につなぎます。5 秒で諦めます
- `context.wrap_socket(raw, server_hostname=host)`：つないだ道を TLS で包みます。`server_hostname` は、「**この名前の相手と話したい**」という指定で、証明書の名前と照らす基準になります。省略してはいけません
- `tls.version()` は TLS の版、`tls.cipher()` は、使われた暗号の組（名前、版、鍵の長さ（ビット））を返します

表示を見ましょう。`TLSv1.3` は、書いた時点で広く使われている新しい版です（古い `TLSv1.0` や `TLSv1.1` は、いまは使わないのが一般的です）。暗号の組の `TLS_AES_256_GCM_SHA384` は、**共通鍵の暗号に AES を、GCM の使い方で（第10回「暗号の仕組み1：共通鍵で隠す」で使った AES-GCM です）、鍵の長さ 256 ビットで、ハッシュに SHA-384 を**使う、という意味です。鍵交換と署名の方式は、TLS 1.3 では、この名前の外で別に決まります。どの組が選ばれるかは、サーバーと Python の話し合いで決まるので、**実行した時点・環境で変わります**。

### やってみよう

`host` を `"www.python.org"` に変えて動かしましょう。`TLSv1.3` のまま、暗号の組が変わるかもしれません。サーバーごとに、好みの組が違うためです。

## 証明書の中身を読む

つないだ相手が送ってきた証明書は、`tls.getpeercert()` で取り出せます。`peer` は「通信の相手」という意味です。返ってくるのは、辞書です。この辞書は、**確かめに成功した証明書だけ**で中身が入ります（後で、検証を切った場合に、空になることを見ます）。

扱いやすいように、つなぐところを関数にします。

```python
import time

def fetch_cert(host, port=443, timeout=5):
    # TLS でつないで、(証明書の辞書, TLS の版, 暗号の組) を返す
    context = ssl.create_default_context()
    with socket.create_connection((host, port), timeout=timeout) as raw:
        with context.wrap_socket(raw, server_hostname=host) as tls:
            return tls.getpeercert(), tls.version(), tls.cipher()

def flatten(name_tuples):
    # subject や issuer は入れ子のタプルで返ってくるので、辞書にして読みやすくする
    result = {}
    for rdn in name_tuples:
        for key, value in rdn:
            result[key] = value
    return result

try:
    cert, version, cipher = fetch_cert("example.com")
    print("入っている項目:", sorted(cert.keys()))
except (OSError, ssl.SSLError) as e:
    print("つながりませんでした:", type(e).__name__, e)
    cert = None
```

```text
入っている項目: ['OCSP', 'caIssuers', 'crlDistributionPoints', 'issuer', 'notAfter', 'notBefore', 'serialNumber', 'subject', 'subjectAltName', 'version']
```

この回で読むのは、次の 4 つです。

- `subject`（発行先）：証明書が「誰の（どのサイトの）ものか」
- `subjectAltName`（SAN、別名）：この証明書で使ってよい**名前の一覧**。いまのブラウザや Python は、名前が合っているかを、この一覧で確かめます。`subject` の中の `commonName`（CN）も名前に見えますが、名前の確かめに使われたのは昔の話で、いまのブラウザは SAN だけを見ます（Python は、SAN の無い古い証明書に限って、CN も見ます）
- `issuer`（発行者）：署名した認証局
- `notBefore` と `notAfter`：有効期間の始まりと終わり

```python
if cert:
    subject = flatten(cert["subject"])
    issuer = flatten(cert["issuer"])
    names = [value for kind, value in cert["subjectAltName"] if kind == "DNS"]

    print("発行先 subject :", subject)
    print("名前の一覧 SAN :", names)
    print("発行者 issuer  :", issuer.get("organizationName"), "/", issuer.get("commonName"))
    print("有効期間       :", cert["notBefore"], "から", cert["notAfter"], "まで")

    start = ssl.cert_time_to_seconds(cert["notBefore"])     # 文字列を、秒の数に直す
    end = ssl.cert_time_to_seconds(cert["notAfter"])
    print("有効期間の長さ : %.0f 日" % ((end - start) / 86400))
    print("あと %.1f 日で期限" % ((end - time.time()) / 86400))
```

```text
発行先 subject : {'commonName': 'example.com'}
名前の一覧 SAN : ['example.com', '*.example.com']
発行者 issuer  : SSL Corporation / Cloudflare TLS Issuing ECC CA 3
有効期間       : Nov 24 23:48:34 2026 GMT から Feb 22 23:53:08 2027 GMT まで
有効期間の長さ : 90 日
あと 72.3 日で期限
```

読み方です。

- 名前の一覧の `*.example.com` は、**ワイルドカード**です。`www.example.com` や `mail.example.com` のように、`example.com` の下の名前 1 段を、まとめて認めます（`a.b.example.com` のような 2 段は含みません）
- 発行者は、認証局です。サイトの持ち主は、認証局に「この名前の証明書をください」と頼み、**その名前を本当に管理していること**を示して、署名してもらいます
- 有効期間は、**あまり長くありません**。ここでは 90 日です。期限が短いのは、鍵が漏れたときの被害を小さくするためです。多くのサイトは、自動で取り替えています（取り替え忘れで期限が切れると、サイトが開けなくなります）
- 「あと何日」は、**実行した日で変わります**。この本の数値と、読者の画面の数値は、一致しません

### やってみよう

`fetch_cert("www.python.org")` で、同じ表示を出してみましょう。発行者も、有効期間の長さも、`example.com` とは違うかもしれません。SAN の一覧に、`python.org`（`www` なし）が含まれているかも見てみましょう。

## 証明書の鎖と、ルート証明書

第11回「暗号の仕組み2：公開鍵と電子署名」では、認証局が署名した証明書の模型を作り、最後に「実際には、認証局が別の認証局を保証する、鎖になっている」と書きました。その鎖を、実物で見ます。

サイトが送ってくる証明書は、実は 1 枚ではありません。「サイトの証明書」と、それに署名した「中間の認証局の証明書」が、いくつか並んで届きます。Python 3.13 以降では、検証がうまくいった鎖を `get_verified_chain()` で取り出せます。書いた時点（2026年12月）の Colab の Python は 3.13 なので使えますが、3.12 以前の Python には、この機能がありません。下のコードは、使えないときは、そう表示するだけにしてあります。取り出した証明書は、DER という形のバイト列です。第11回「暗号の仕組み2：公開鍵と電子署名」で使った `cryptography` で、読めるようにします。

```python
from cryptography import x509

host = "example.com"
context = ssl.create_default_context()
try:
    with socket.create_connection((host, 443), timeout=5) as raw:
        with context.wrap_socket(raw, server_hostname=host) as tls:
            if hasattr(tls, "get_verified_chain"):
                for i, der in enumerate(tls.get_verified_chain()):
                    c = x509.load_der_x509_certificate(der)
                    print(i, "持ち主:", c.subject.rfc4514_string())
                    print("  署名した人:", c.issuer.rfc4514_string())
            else:
                print("この Python には get_verified_chain がありません")
except (OSError, ssl.SSLError) as e:
    print("つながりませんでした:", type(e).__name__, e)
```

```text
0 持ち主: CN=example.com
  署名した人: CN=Cloudflare TLS Issuing ECC CA 3,O=SSL Corporation,C=US
1 持ち主: CN=Cloudflare TLS Issuing ECC CA 3,O=SSL Corporation,C=US
  署名した人: CN=SSL.com TLS Transit ECC CA R2,O=SSL Corporation,C=US
2 持ち主: CN=SSL.com TLS Transit ECC CA R2,O=SSL Corporation,C=US
  署名した人: CN=SSL.com TLS ECC Root CA 2022,O=SSL Corporation,C=US
3 持ち主: CN=SSL.com TLS ECC Root CA 2022,O=SSL Corporation,C=US
  署名した人: CN=SSL.com TLS ECC Root CA 2022,O=SSL Corporation,C=US
```

0 番の「`example.com` の証明書」は、1 番の認証局が署名し、1 番の証明書は、2 番の認証局が署名し、2 番は 3 番が署名し、**3 番は、自分で自分に署名しています**（持ち主と署名した人が同じ）。この、鎖の一番上が、**ルート証明書**です。何段になるかは、サイトによって違います。

では、3 番のルート証明書が本物だと、誰が保証するのでしょうか。**誰も保証しません**。ここが、鎖の終点です。OS やブラウザ、Python の道具（`certifi` という名前のパッケージ）が、「このルート証明書は信用する」と決めた一覧を**最初から持っていて**、鎖がその一覧のどれかにたどり着けば、信用します。第11回の模型で、「花子さんは認証局の公開鍵を最初から持っている」としたのが、これです。

```python
import certifi

print("certifi の一覧の場所の例:", certifi.where().split("/")[-1])
trust = ssl.create_default_context(cafile=certifi.where())
roots = trust.get_ca_certs()                      # 信用するルート証明書の一覧（辞書のリスト）
print("信用するルート証明書の数:", len(roots))

root_names = sorted(flatten(r["subject"]).get("commonName", "（名前欄なし）") for r in roots)
for wanted in ["ISRG Root X1", "GlobalSign Root R46", "DigiCert Global Root G2"]:
    print(wanted, "は一覧に", "ある" if wanted in root_names else "ない")
```

```text
certifi の一覧の場所の例: cacert.pem
信用するルート証明書の数: 113
ISRG Root X1 は一覧に ある
GlobalSign Root R46 は一覧に ある
DigiCert Global Root G2 は一覧に ある
```

数や中身は、`certifi` の版と、実行する環境で変わります（認証局が増えたり、信用されなくなって外されたりします）。ふつうの `ssl.create_default_context()` は、`certifi` ではなく、**OS が持っている一覧**を使うことが多いです（Colab や Linux では、OS の決まった場所にある一覧。Windows では、OS の証明書の仕組みから読みます。どこを見るかは、OS や Python の入れ方で変わります）。`requests` は、`certifi` の一覧を使います。どの一覧でも、基本の考え方は同じで、**信用の出発点が、あらかじめ入っている一覧**です。

ここで、2 つ大事なことがあります。

- 一覧に載っている認証局は、**どれも、どの名前の証明書でも**出せます。誰かが、うその証明書を出せば、一覧にある限り、信用されてしまいます。そうした認証局は、一覧から外されてきました（外すのは、OS やブラウザを作る会社です）
- 自分で作った証明書は、この一覧に載っていません。だから、次の節のように、**ふつうの設定では、つながりません**

## 失敗するのが、正しい：期限切れ・名前違い・自己署名

証明書の確かめは、**おかしなものを断る**ためにあります。きちんと断るかどうかを、badssl.com の練習用サイトで確かめます。次の 3 つです。

- `expired.badssl.com`：**期限が切れた**証明書
- `wrong.host.badssl.com`：証明書の名前が、サイトの名前と**合っていない**
- `self-signed.badssl.com`：認証局ではなく、**自分で自分に署名した**（自己署名）証明書

```python
def try_connect(host):
    # きちんと確かめる設定でつなぎ、結果を1行で返す
    context = ssl.create_default_context()
    try:
        with socket.create_connection((host, 443), timeout=5) as raw:
            with context.wrap_socket(raw, server_hostname=host) as tls:
                return "つながった（" + tls.version() + "）"
    except ssl.SSLCertVerificationError as e:
        return "証明書を断った：" + e.verify_message + "（コード " + str(e.verify_code) + "）"
    except (OSError, ssl.SSLError) as e:
        return "つながらなかった：" + type(e).__name__ + " " + str(e)

for host in ["example.com", "expired.badssl.com", "wrong.host.badssl.com", "self-signed.badssl.com"]:
    print(host, "→", try_connect(host))
```

```text
example.com → つながった（TLSv1.3）
expired.badssl.com → 証明書を断った：certificate has expired（コード 10）
wrong.host.badssl.com → 証明書を断った：Hostname mismatch, certificate is not valid for 'wrong.host.badssl.com'.（コード 62）
self-signed.badssl.com → 証明書を断った：self-signed certificate（コード 18）
```

`ssl.SSLCertVerificationError` は、証明書の確かめに失敗したときのエラーで、断った理由が `verify_message`（文）と `verify_code`（番号）に入っています。番号は、OpenSSL という、`ssl` の中で使われている部品が決めたものです。

- 期限切れ（コード 10）：`notAfter` を過ぎた証明書です。取り替え忘れのサイトで、よく起きます。期限は、**使う側の時計**で調べます。自分の PC の日付が大きくずれていると、正しい証明書でも断られます
- 名前違い（コード 62）：訪ねた名前が、証明書の名前の一覧（SAN）に無い場合です。**本物の証明書を、別のサイトに使い回しても**、これで断られます
- 自己署名（コード 18、鎖の途中なら 19）：鎖をたどっても、信用する一覧のどれにも着きません。誰でも自分で作れる証明書なので、うっかり信用すると、第11回「暗号の仕組み2：公開鍵と電子署名」の Mallory（マロリー）の自称の認証局と同じになります

ネットワークにつながっていないときは、4 つとも、「つながらなかった：…」と表示されます。理由の文（`gaierror` など）を読めば、名前が引けなかった（第8回「名前から IP アドレスを調べる（DNS）」）、のように、原因が分かります。

ネットワークにつながっていても、badssl.com のサイトだけが、`ConnectionResetError`（相手の側から接続が切られた）や `TimeoutError`（時間内に返事が無い）で「つながらなかった」になることがあります。証明書を確かめる前に切れただけなので、少し待ってから、セルを動かし直してみてください。

### やってみよう

`untrusted-root.badssl.com` も試してみましょう（これも badssl.com の練習用サイトです）。どの理由で、何番のコードで断られるでしょうか。`self-signed.badssl.com` の理由の文と番号と、比べてみましょう。

## 検証を切ると、何が起きるか

「証明書のエラーが出るので、検証を切ったらつながった」という書き込みを、ネットで見かけることがあります。実際に、切ってみます。`self-signed.badssl.com` に、検証を切ってつなぎます。

```python
def connect_without_checking(host):
    # 危ない例：名前も、証明書も、確かめない設定でつなぐ（練習用のサイトにだけ使う）
    context = ssl.create_default_context()
    context.check_hostname = False           # 名前を確かめない（先に切る）
    context.verify_mode = ssl.CERT_NONE      # 証明書を確かめない
    with socket.create_connection((host, 443), timeout=5) as raw:
        with context.wrap_socket(raw, server_hostname=host) as tls:
            return tls.version(), tls.getpeercert(), len(tls.getpeercert(binary_form=True))

try:
    version, parsed, der_size = connect_without_checking("self-signed.badssl.com")
    print("つながった:", version)
    print("getpeercert() の中身:", parsed)
    print("証明書そのもの（バイト列）の大きさ:", der_size, "バイト")
except (OSError, ssl.SSLError) as e:
    print("つながりませんでした:", type(e).__name__, e)
```

```text
つながった: TLSv1.2
getpeercert() の中身: {}
証明書そのもの（バイト列）の大きさ: 893 バイト
```

つながりました。通信も、暗号化されています。しかし、**誰と**話しているかを、まったく確かめていません。`getpeercert()` の辞書が空なのは、確かめていない証明書の中身を、`ssl` が「読まない」ためです。

これは、第11回「暗号の仕組み2：公開鍵と電子署名」の中間者攻撃の話そのものです。検証を切ると、途中にいる Mallory が、自分の証明書を出して、自分の公開鍵で鍵交換をしても、**気づけません**。花子さんと太郎さんが、それぞれ Mallory と暗号で話していたのと同じです。暗号化はされているので、一見、安全そうに見えますが、**暗号化の相手が、本物かどうか分からない**のです。

だから、次のことが言えます。

- `ssl` の `CERT_NONE` や `check_hostname = False`、`requests` の `verify=False`、`curl` の `-k` などは、**練習用のサイトを相手に、仕組みを確かめるとき以外は、使いません**。エラーが出たときは、切って隠すのではなく、**なぜ断られたのか**（期限切れか、名前違いか、自己署名か）を読みます
- 自分のサイトを作っていて、自己署名の証明書でテストしたいときも、検証を切るのではなく、**その証明書を、信用する一覧として渡す**（`create_default_context(cafile="自分の証明書.pem")`）やり方をとります（こう書くと、OS の一覧は使われず、渡したファイルの証明書だけを信用します）。切ると、そのコードが、そのまま本番に残る事故が起きます
- 検証を切ったコードを見つけたら、AI の出した例でも、ネットの記事でも、そのまま使わないでください。AI が、エラーを消すために、`verify=False` を足してくることがあります（AI が示したコードの扱い方は、教材10 第1回「この教材での AI の使い方」）

## requests で HTTPS を取る

ふだん、HTTPS のページや API を取るときは、`ssl` を直接使わず、`requests`（第3回「Web と API」の API でも使える、定番のライブラリ）を使います。`requests` は、中で、いま見た確かめを、全部やってくれます。

```python
import requests

try:
    res = requests.get("https://example.com", timeout=5)
    print("ステータスコード:", res.status_code)
    print("ページの先頭   :", res.text[:60].replace("\n", " "))
    print("信用の一覧     :", requests.certs.where().split("/")[-1], "（certifi のもの）")
except requests.exceptions.RequestException as e:
    print("取れませんでした:", type(e).__name__)
```

```text
ステータスコード: 200
ページの先頭   : <!doctype html><html lang=en><head><meta charset=utf-8><link
信用の一覧     : cacert.pem （certifi のもの）
```

証明書におかしいところがあると、`requests` は、`requests.exceptions.SSLError` で止まります。

```python
for host in ["expired.badssl.com", "wrong.host.badssl.com"]:
    try:
        requests.get("https://" + host, timeout=5)
        print(host, "→ 取れた")
    except requests.exceptions.SSLError as e:
        print(host, "→ 証明書のエラー")
    except requests.exceptions.RequestException as e:
        print(host, "→ つながらなかった：", type(e).__name__)
```

```text
expired.badssl.com → 証明書のエラー
wrong.host.badssl.com → 証明書のエラー
```

ここで、`requests.get(..., verify=False)` と書けば、取れてしまいます。ただし、`requests` は、**警告を出して**、危ないことを知らせます。

```python
import warnings

with warnings.catch_warnings(record=True) as caught:
    warnings.simplefilter("always")
    try:
        res = requests.get("https://self-signed.badssl.com", timeout=5, verify=False)
        print("取れた（検証なし）:", res.status_code)
    except requests.exceptions.RequestException as e:
        print("つながらなかった：", type(e).__name__)
    for w in caught:
        print("警告:", w.category.__name__)
```

```text
取れた（検証なし）: 200
警告: InsecureRequestWarning
```

この警告は、「危ないことをしている」という目印です。消さずに、**消さなくて済む書き方に直す**のが、正しい対処です。

## ブラウザの鍵マークで、同じものを見る

ブラウザでも、いま Python で読んだものと同じ証明書を見られます。**画面の細かい作りは、ブラウザや版で変わります**。一般的には、次のようにします。

1. ブラウザで `https://example.com` を開く
2. アドレス欄の左（名前の前）の、鍵やスライダーの形のマークを押す（見た目は、ブラウザや版で変わります）
3. 「接続は保護されています」のような表示から、「証明書」を見る項目に進む

出てくる項目は、`subject`（発行先）、`issuer`（発行者）、有効期間、名前の一覧（SAN）、そして、**鎖**（上から、ルート → 中間 → サイトの順に並ぶことが多い）です。Python で出した表示と、見比べてみましょう。

ブラウザは、検証に失敗すると、**「この接続ではプライバシーが保護されません」といった警告の画面**を出して、先に進むのを止めます。この画面の理由（期限切れ、名前が合わない、自己署名など）は、この回の Python が出したものと同じです。警告の画面で「そのまま進む」ことは、コードで言えば `verify=False` と同じです。**練習用のサイト以外では、進まないでください**。

## HTTPS でも、相手が信用できるとは限らない

ここで、第11回「暗号の仕組み2：公開鍵と電子署名」の最後で書いたことを、もう一度、はっきりさせます。証明書が保証するのは、**この名前と、この公開鍵が結びついている**、ここまでです。

- 認証局が確かめるのは、おもに「その名前を、申し込んだ人が管理していること」です。**そのサイトの持ち主が、信用できる人か**は、確かめません
- 第6回「だまされないために」で見た、本物そっくりの名前の偽サイト（`examp1e.com` のような名前）も、**自分でその名前を取れば、その名前の、正しい証明書**を、ふつうに持てます。鍵マークは、出ます
- したがって、**鍵マークは、「通信が暗号化されていて、いまのアドレスの名前の持ち主と話している」しか意味しません**。アドレスの名前が、**本当に会いたい相手の名前なのか**は、自分で見る必要があります（第6回「だまされないために」の、URL の読み方です）

名前が合うかどうかの考え方（SAN の一覧に、訪ねた名前があるか）を、短い関数で書いてみます。`example.com` の証明書の名前の一覧に、似せた名前を照らします。通信はせず、**手元で名前を照らすだけ**です（Python の `ssl` は、つなぐときに同じ確かめを自動でしています）。

```python
def name_matches(host, san_names):
    # 訪ねた名前が、証明書の名前の一覧に合うか（ワイルドカードは1段だけ）
    host = host.lower()
    for pattern in san_names:
        pattern = pattern.lower()
        if pattern == host:
            return True
        if pattern.startswith("*.") and "." in host:
            if host.split(".", 1)[1] == pattern[2:]:
                return True
    return False

san_names = ["example.com", "*.example.com"]
for visited in ["example.com", "www.example.com", "login-example.com", "www.example.com.fake-site.test"]:
    print(visited, "→", name_matches(visited, san_names))
```

```text
example.com → True
www.example.com → True
login-example.com → False
www.example.com.fake-site.test → False
```

`login-example.com` が `False` なのは、**この証明書では**、その名前を名乗れないからです。しかし、`login-example.com` を取った人は、**その名前の証明書を、別に取れます**。名前が合うことと、信用できることは、別の話です。

## Certificate Transparency を一言

認証局が、うその証明書を出したら、どうやって気づくのでしょうか。公開のサイト向けの証明書は、出されると、誰でも見られる公開の記録（**Certificate Transparency**、略して CT。「証明書の透明性」）に載せられます。Chrome や Safari などの主なブラウザは、CT に載った証拠の無い証明書を、受け付けません（書いた時点）。なお、この回の Python の `ssl` は、CT を確かめていません。持ち主は、自分のドメイン名の証明書が、**身に覚えなく出されていないか**を、公開の記録から探して、見張れます。この回では、CT の中身は読みません。「証明書は、発行の記録が公開されることで、不正に気づきやすくなっている」と覚えておけば十分です。

## 実例：証明書の期限の見張り

サイトを運営している人にとって、一番ありがちな事故は、**証明書の期限切れ**です。ここまでの道具で、「あと何日か」を調べる関数を作り、決めた日数より短ければ知らせる、小さな見張りを作ります。調べるのは、公開サイトの 2 つだけです。

```python
def days_left(host):
    # 証明書の期限まであと何日か。調べられなかったときは、理由の文を返す
    try:
        cert, _, _ = fetch_cert(host)
    except (OSError, ssl.SSLError) as e:
        return "調べられません（" + type(e).__name__ + "）"
    end = ssl.cert_time_to_seconds(cert["notAfter"])
    return round((end - time.time()) / 86400, 1)

WARN_DAYS = 14        # この日数より短くなったら知らせる

for host in ["example.com", "www.python.org"]:
    left = days_left(host)
    if isinstance(left, str):
        print(host, "：", left)
    elif left < WARN_DAYS:
        print(host, "：あと", left, "日。取り替えが近いです")
    else:
        print(host, "：あと", left, "日。まだ大丈夫です")
```

```text
example.com ：あと 72.3 日。まだ大丈夫です
www.python.org ：あと 63.8 日。まだ大丈夫です
```

日数は、実行した日で変わります。値が、文字列か数かで分けているのは、「調べられなかった」ときの文を、そのまま表示するためです。

## 例題

### 問1（コードを少し変える）

`www.python.org` に TLS でつなぎ、**発行先の名前（`commonName`）、名前の一覧（SAN）、発行者の名前（`organizationName`）、TLS の版**を表示してください。つながらなかったときは、理由を表示します。本文の `fetch_cert` と `flatten` を、そのまま使ってかまいません。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。Python の `ssl` の `getpeercert()` が返す辞書から、`subjectAltName` の名前だけを取り出して、リストにするには、どう書けばよいですか。（`('DNS', 'example.com')` のようなタプルが並んでいます）」

### 問2（コードを少し変える）

`expired.badssl.com`（期限切れの練習用サイト）に、(a) きちんと確かめる設定、(b) 検証を切った設定、の 2 通りでつなぎ、それぞれ「つながったか、断られたか」を 1 行で表示してください。本文の `try_connect` と `connect_without_checking` を使ってかまいません。(b) は、**練習用のサイトにだけ**使うこと。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。Python で、同じサイトに、2 つの関数で順につないで、片方が例外（`ssl.SSLCertVerificationError`）で失敗してもプログラムを止めずに、結果を表示するには、どう書けばよいですか。」

### 問3（自分で書く）

本文の `name_matches` と似た、`covers(host, san_names)` を、自分で書いてください。`host` が、`san_names`（名前のリスト）のどれかに合えば `True` を返します。`*.` で始まる名前は、**1 段だけ**を認めます。次の 5 つで、`True` / `False` を確かめます。通信は要りません。

- `covers("example.com", ["example.com", "*.example.com"])` → `True`
- `covers("www.example.com", ["example.com", "*.example.com"])` → `True`
- `covers("a.b.example.com", ["example.com", "*.example.com"])` → `False`
- `covers("example.com", ["*.example.com"])` → `False`（ワイルドカードは、`example.com` 自身を含みません）
- `covers("WWW.Example.COM", ["www.example.com"])` → `True`（大文字・小文字は区別しません）

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。`www.example.com` を `.` で 1 回だけ分けて、前と後ろに分けるには、Python の文字列で、どう書けばよいですか。`*.example.com` との比べ方も、順番に考えたいです。」

### 問4（自分で書く）

サイトの名前を渡すと、**状態を 1 つの日本語の文で返す**関数 `check_site(host)` を書いてください。`ssl.create_default_context()` でつなぎ、次のように返します。

- つながった：`"問題なし"`
- 証明書のコードが 10：`"期限切れ"`
- コードが 62：`"名前が合わない"`
- コードが 18 か 19：`"自己署名（信用できない）"`
- 上のどれでもない証明書のエラー：`"証明書のエラー"`
- そもそもつながらなかった：`"つながらなかった（" + エラーの種類の名前 + "）"`

`example.com`、`expired.badssl.com`、`wrong.host.badssl.com`、`self-signed.badssl.com`、`no-such-name.invalid` を試します。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。`ssl.SSLCertVerificationError` の `verify_code` を見て、番号ごとに返す文を変えるには、辞書と `get` を使うのと、`if` を並べるのと、どちらが書きやすいですか。順番に考えたいです。」

## この回のポイント

- HTTPS は、HTTP の前に、暗号化された道（TLS）を作るもの。サーバーが**証明書**を送り、クライアントが確かめ、サーバーは秘密鍵の署名で持ち主だと示し、鍵交換で共通鍵を決め、以後は共通鍵で暗号化する。Python では `ssl.create_default_context()` と `wrap_socket(..., server_hostname=...)` で、確かめを有効にしてつなぐ。TLS の版や暗号の組は `version()`・`cipher()` で見られ、実行した時点・環境で変わる
- `getpeercert()` で、発行先（subject）、名前の一覧（SAN）、発行者（issuer）、有効期間を読める。名前が合うかは SAN で確かめる。期限は短く（この回の例では 90 日）、自動で取り替えるサイトが多い
- 証明書は鎖になっていて、**ルート証明書**は、OS・ブラウザ・`certifi` が最初から持つ「信用する一覧」にあるかで決まる。期限切れ・名前違い・自己署名の証明書は、ふつうの設定では**断られるのが正しい**。断られた理由は `verify_message` と `verify_code` で読める
- 検証を切る（`CERT_NONE`・`verify=False`）と、つながるが、相手が本物かは分からない（第11回の中間者攻撃と同じ）。エラーは、切って隠さずに、理由を読む
- 鍵マークは、「暗号化されていて、そのアドレスの名前の持ち主と話している」ことしか意味しない。偽サイトも、自分で取った名前の証明書を持てる（第6回「だまされないために」）。Certificate Transparency で、発行の記録が公開され、不正な発行に気づきやすくなっている

## 解答

### 問1の解答

```python
host = "www.python.org"
try:
    cert, version, cipher = fetch_cert(host)
    subject = flatten(cert["subject"])
    issuer = flatten(cert["issuer"])
    print("発行先    :", subject.get("commonName"))
    print("名前の一覧:", [v for k, v in cert["subjectAltName"] if k == "DNS"])
    print("発行者    :", issuer.get("organizationName"))
    print("TLS の版  :", version)
except (OSError, ssl.SSLError) as e:
    print("つながりませんでした:", type(e).__name__, e)
```

```text
発行先    : www.python.org
名前の一覧: ['www.python.org', '*.python.org', 'python.org']
発行者    : GlobalSign nv-sa
TLS の版  : TLSv1.3
```

SAN に `*.python.org` と `python.org` の両方があるのは、ワイルドカードが `python.org` 自身を含まないためです。発行者や名前の一覧は、実行した時点で変わることがあります。

### 問2の解答

```python
host = "expired.badssl.com"
print("(a) 確かめる設定:", try_connect(host))
try:
    version, _, _ = connect_without_checking(host)
    print("(b) 検証を切る  : つながった（" + version + "）。でも、相手が本物かは分からない")
except (OSError, ssl.SSLError) as e:
    print("(b) 検証を切る  : つながらなかった（" + type(e).__name__ + "）")
```

```text
(a) 確かめる設定: 証明書を断った：certificate has expired（コード 10）
(b) 検証を切る  : つながった（TLSv1.2）。でも、相手が本物かは分からない
```

(b) は、期限が切れていることも、名前も、見逃してつながります。つながったのは、「話す相手を確かめない」設定にしたからで、安全になったわけではありません。(a) のように断るのが、ふつうの正しい動きです。

### 問3の解答

```python
def covers(host, san_names):
    host = host.lower()
    for pattern in san_names:
        pattern = pattern.lower()
        if pattern == host:
            return True
        if pattern.startswith("*."):
            parts = host.split(".", 1)                # 先頭の1段と、残りに分ける
            if len(parts) == 2 and parts[1] == pattern[2:]:
                return True
    return False

sans = ["example.com", "*.example.com"]
print(covers("example.com", sans))
print(covers("www.example.com", sans))
print(covers("a.b.example.com", sans))
print(covers("example.com", ["*.example.com"]))
print(covers("WWW.Example.COM", ["www.example.com"]))
```

```text
True
True
False
False
True
```

`a.b.example.com` は、先頭の 1 段（`a`）を外すと `b.example.com` が残り、`example.com` と合いません。`example.com` 自身は、1 段を外すと `com` になり、`example.com` と合わないため、`*.example.com` だけでは認められません。大文字・小文字は、先に `lower()` でそろえています。

### 問4の解答

```python
def check_site(host):
    messages = {10: "期限切れ", 62: "名前が合わない", 18: "自己署名（信用できない）", 19: "自己署名（信用できない）"}
    context = ssl.create_default_context()
    try:
        with socket.create_connection((host, 443), timeout=5) as raw:
            with context.wrap_socket(raw, server_hostname=host):
                return "問題なし"
    except ssl.SSLCertVerificationError as e:
        return messages.get(e.verify_code, "証明書のエラー")
    except (OSError, ssl.SSLError) as e:
        return "つながらなかった（" + type(e).__name__ + "）"

for host in ["example.com", "expired.badssl.com", "wrong.host.badssl.com",
             "self-signed.badssl.com", "no-such-name.invalid"]:
    print(host, "→", check_site(host))
```

```text
example.com → 問題なし
expired.badssl.com → 期限切れ
wrong.host.badssl.com → 名前が合わない
self-signed.badssl.com → 自己署名（信用できない）
no-such-name.invalid → つながらなかった（gaierror）
```

`except` は、**上から順に**合うものが選ばれます。`SSLCertVerificationError` は `SSLError` の仲間なので、先に書いておかないと、下の広い `except` に取られてしまいます。コードの番号は OpenSSL の決めたもので、Python や OpenSSL の版によって、同じ理由に別の番号が付くことがあるため、ここに書いたのは、書いた時点のものです。

次の回：第13回「メールの送り主を確かめる」
