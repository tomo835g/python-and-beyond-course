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


# 教材10「ネットワークとセキュリティ」第11回　暗号の仕組み2：公開鍵と電子署名

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/10_security/11_public_key_signature.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 公開鍵と秘密鍵の役割（暗号化は「公開鍵で閉じて、秘密鍵で開ける」、署名は「秘密鍵で署名して、公開鍵で確かめる」）を説明できる。小さな数で RSA を `pow(x, e, n)` で手計算し、仕組みの芯を体験できる
- `cryptography` ライブラリで、本物の RSA 鍵を作って RSA-OAEP で暗号化・復号し、Ed25519 で電子署名を作って検証できる。1文字変えると検証が失敗することを確かめられる
- ハッシュ・HMAC・電子署名の違いを、「誰が作れるか・誰が確かめられるか・第三者に示せるか」で比べられる
- 鍵交換（X25519）で2人が同じ共通鍵を決め、第10回の AES-GCM につなげられる。公開鍵が「本物か」という問題（なりすまし）と、証明書・認証局の考え方を説明できる

## 先に済ませておく回

- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第13回「エラーの読み方と直し方」（`try` と `except` も使います）
- 教材10 第9回「ハッシュで改ざんを見つける」（ハッシュと HMAC の限界から、この回が始まります）
- 教材10 第10回「暗号の仕組み1：共通鍵で隠す」（AES-GCM と、鍵をどう渡すかという弱点。この回はその続きです）

教材10 の第1〜7回は「基本」で、第8回「名前から IP アドレスを調べる（DNS）」からが、Python で実際に確かめる「手を動かして確かめる」です。基本の回を読んでいなくても、教材1 第1部を終えていれば進められます。

## この回では、外に通信しません

この回は、インターネットへの問い合わせを**しません**。鍵を作るのも、暗号化も、署名も、ノートブックの中だけで行います。使う鍵も文章も、練習用のダミーです。（本物のウェブサイトの証明書を見るのは、次の第12回「HTTPS と証明書を確かめる」です）

## 公開鍵と秘密鍵：南京錠のたとえ

第10回「暗号の仕組み1：共通鍵で隠す」の最後で、共通鍵暗号の弱点を見ました。**鍵を、どうやって相手に安全に渡すか**という弱点です。盗み見られる道で鍵を送ったら、その鍵で作る暗号は意味がありません。

**公開鍵暗号**は、この問題を、**鍵を2つに分ける**ことで解きます。

- **公開鍵**：誰に見せてもよい鍵。ネットに載せてもよい
- **秘密鍵**：持ち主だけが持つ鍵。誰にも渡さない

2つは数学でつながった**ペア**です。公開鍵で暗号化したものは、ペアの秘密鍵でしか復号できません。ただし、公開鍵を見ても、そこから秘密鍵を計算で割り出すことは、現実的にはできないように作られています。

イメージとしては、**南京錠**が近いです。

- 花子さんは、自分の南京錠（開いた状態）をたくさん作って、誰にでも配っておきます。これが**公開鍵**です
- 太郎さんは、花子さんへの手紙を箱に入れ、配られた南京錠で**カチャリと閉めて**送ります（閉めるだけなら、鍵はいりません）
- 箱を開けられるのは、**花子さんだけが持っている鍵**（秘密鍵）だけです。途中で箱を盗んでも、開けられません

これで、「鍵を渡す」ことが要らなくなりました。南京錠は、盗まれてもかまわないからです。

では、**電子署名**は？ こちらは向きが逆です。**秘密鍵で署名し、公開鍵で確かめる**。「花子さんだけが書ける印を押した書類を、誰でも本物かどうか確かめられる」という使い方です。

| やりたいこと | 作るとき | 戻す・確かめるとき |
|---|---|---|
| 暗号化（秘密にして送る） | 相手の**公開鍵**で暗号化 | 相手の**秘密鍵**で復号 |
| 電子署名（誰が作ったかを示す） | 自分の**秘密鍵**で署名 | 受け取った人が、署名した人の**公開鍵**で検証 |

署名を「秘密鍵で暗号化すること」と説明する本や記事もありますが、正確ではありません。RSA では計算の形が似ていますが、この回で使う Ed25519 のように、暗号化とはまったく別の計算で作る署名もあります。署名は「秘密鍵でしか作れず、公開鍵で確かめられる印」と覚えてください。

たとえの限界も、先に書いておきます。南京錠のたとえでは、**「配られた南京錠が、本当に花子さんのものか」**を、太郎さんがどうやって知るかが抜けています。もし誰かが、花子さんのふりをして自分の南京錠を配っていたら、太郎さんは、その人にだけ開けられる箱に手紙を入れてしまいます。この**「公開鍵が本物か」**という問題は、この回の後半で見て、次の第12回「HTTPS と証明書を確かめる」の主題になります。

## 小さな数で RSA を手で動かす

公開鍵暗号の代表が **RSA**（アールエスエー。発明した3人の名前の頭文字）です。仕組みの芯は、中学校くらいの計算で見えるので、小さな数で動かしてみましょう。

**これは教材のための練習用です。ここで作る小さな鍵は、一瞬で破れます。本番では絶対に使いません**（自作の暗号を本番に使わない、という第10回の決まりと同じです）。

まず、計算の道具を2つ紹介します。

- **余り**：`a % n` は、`a` を `n` で割った余り。たとえば `17 % 5` は `2`
- **`pow(x, e, n)`**：`x` の `e` 乗を、`n` で割った余りを求める。`(x ** e) % n` と同じ答えだが、桁が大きくても速い（本物の鍵の計算で必要になります）

```python
print(17 % 5)
print(pow(3, 4, 5))          # 3 の 4 乗は 81。81 を 5 で割った余り
print((3 ** 4) % 5)          # 同じ答え
print(pow(2, 10, 1000))      # 2 の 10 乗は 1024。1000 で割った余り
```

```text
2
1
1
24
```

RSA の鍵の作り方は、次のとおりです（理由の証明は、この教材ではしません。動かして確かめます）。

1. 素数を2つ選ぶ：`p` と `q`
2. `n = p * q` を作る
3. `phi = (p - 1) * (q - 1)` を作る
4. `phi` と、1 以外の共通の約数を持たない数 `e` を選ぶ
5. `e` と `phi` に対して、`e * d` を `phi` で割った余りが 1 になる `d` を求める（Python では `pow(e, -1, phi)`）

すると、**公開鍵は `(e, n)`、秘密鍵は `d`**（`n` もいっしょに使います）になります。暗号化と復号は、どちらも `pow` 1回です。

- 暗号化：`c = pow(m, e, n)`（`m` は `n` より小さい数）
- 復号：`m = pow(c, d, n)`

```python
p, q = 61, 53                  # 練習用の小さな素数
n = p * q
phi = (p - 1) * (q - 1)
e = 17
d = pow(e, -1, phi)            # e * d を phi で割ると余りが 1 になる d

print("n =", n, " phi =", phi, " d =", d)
print("確かめ:", (e * d) % phi)

m = 65                          # 送りたい数（"A" の文字コード）
c = pow(m, e, n)                # 公開鍵 (e, n) で暗号化
print("暗号文:", c)
print("復号  :", pow(c, d, n))  # 秘密鍵 d で復号
```

```text
n = 3233  phi = 3120  d = 2753
確かめ: 1
暗号文: 2790
復号  : 65
```

公開してよいのは `e` と `n` だけです。`d` を知るには `phi` が要り、`phi` を知るには `p` と `q`（つまり `n` を素数の積に分けること）が要ります。**大きな数を素数の積に分ける（素因数分解）のは、とても大変**、というのが、RSA の安全さの土台です。ここでは `n = 3233` と小さいので、すぐ分けられます。

```python
def factor(n):
    # 小さい数から順に割ってみる（素朴な素因数分解）
    f = 2
    while f * f <= n:
        if n % f == 0:
            return f, n // f
        f += 1
    return None

print(factor(3233))
print(factor(1000003 * 1000033))      # 12桁の n でも、パソコンなら一瞬
print("2048ビットの n の桁数:", len(str(2 ** 2048)), "桁")
```

```text
(53, 61)
(1000003, 1000033)
2048ビットの n の桁数: 617 桁
```

12桁でも一瞬です。実際の RSA の `n` は、2048ビット（約617桁）以上が使われます。同じやり方で分けようとすると、宇宙の寿命でも足りません（もっと賢い分け方も知られていますが、それでも現実的な時間では分けられない、と考えられています。書いた時点）。

### やってみよう

`m` を `65` から `100` や `3000` に変えて、復号で元に戻るか確かめてみましょう。次に、`m` を `n`（`3233`）より大きい `4000` にすると、どうなるかも見てみましょう。

### 文字を1つずつ暗号化すると、第10回の ECB と同じ問題が出る

文字コードを1つずつ暗号化してみます。

```python
text = "HELLO"
numbers = [ord(ch) for ch in text]
cipher = [pow(x, e, n) for x in numbers]
print("文字コード:", numbers)
print("暗号文    :", cipher)
print("復号      :", "".join(chr(pow(x, d, n)) for x in cipher))
print("MAMA の暗号文:", [pow(ord(ch), e, n) for ch in "MAMA"])
```

```text
文字コード: [72, 69, 76, 76, 79]
暗号文    : [3000, 28, 2726, 2726, 1307]
復号      : HELLO
MAMA の暗号文: [3123, 2790, 3123, 2790]
```

動きますが、`HELLO` の2つの `L` が、同じ数 `2726` になっています。**同じ平文は、いつも同じ暗号文になる**ので、第10回で見た ECB と同じく、模様が漏れます。また、相手が「この暗号文は、`A` から `Z` のどれかだ」と見当をつけられれば、26通りを自分で公開鍵で暗号化して、突き合わせるだけで当たります。

本物の RSA では、暗号化の前に、乱数を混ぜて形を整える**パディング**をします。同じ文章でも、毎回違う暗号文になります。その代表が、次の節で使う **OAEP** です。ここで見た「素の RSA」を、そのまま使ってはいけません。

## 本物の鍵を作る：`cryptography` で RSA

ここからは、第10回と同じ **`cryptography`** ライブラリを使います。書いた時点（2026年12月）の Colab には、最初から入っています。もし `import` で `ModuleNotFoundError` になったら、`!pip install cryptography` のセルを足してください。

まず、2048ビットの RSA の鍵ペアを作ります。

```python
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import padding, rsa
from cryptography.exceptions import InvalidSignature

private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_key = private_key.public_key()

numbers = public_key.public_numbers()
print("e:", numbers.e)
print("n のビット数:", numbers.n.bit_length())

pem = public_key.public_bytes(
    encoding=serialization.Encoding.PEM,
    format=serialization.PublicFormat.SubjectPublicKeyInfo,
).decode("ascii")
print("公開鍵の1行目:", pem.splitlines()[0])
print("公開鍵の行数  :", len(pem.splitlines()))
```

```text
e: 65537
n のビット数: 2048
公開鍵の1行目: -----BEGIN PUBLIC KEY-----
公開鍵の行数  : 9
```

さきほどの小さな RSA と同じ、`e` と `n` が出てきました。`e` には、`65537` がよく使われます。公開鍵は、**PEM**（ペム）という、文字だけの形で書き出せます。ネットに載せたり、メールで送ったりできる形です。（鍵の中身の全文を毎回見せると長いので、ここでは1行目と行数だけにしました。`pem` を `print` すれば全文が見えます）

秘密鍵は、同じように書き出せますが、**ファイルに保存したら、人に見せない・共有しない・Git に入れない**のが鉄則です（第4回「パスワードと鍵を守る」で見た、鍵の扱いと同じです）。

## RSA-OAEP で暗号化・復号する

公開鍵で暗号化して、秘密鍵で復号します。パディングには **OAEP**（オーイーエーピー）を使います。

```python
oaep = padding.OAEP(
    mgf=padding.MGF1(algorithm=hashes.SHA256()),
    algorithm=hashes.SHA256(),
    label=None,
)

message = "meet at the library at noon".encode("utf-8")

encrypted = public_key.encrypt(message, oaep)          # 公開鍵で暗号化
print("暗号文の長さ:", len(encrypted), "バイト")
print("復号:", private_key.decrypt(encrypted, oaep).decode("utf-8"))    # 秘密鍵で復号

# 同じ文章を、もう一度暗号化すると？
print("同じ結果になるか:", public_key.encrypt(message, oaep) == encrypted)
```

```text
暗号文の長さ: 256 バイト
復号: meet at the library at noon
同じ結果になるか: False
```

さきほどの「素の RSA」と違い、OAEP は乱数を混ぜるので、**同じ文章でも、暗号化のたびに結果が変わります**。暗号文の長さは、鍵の大きさ（2048ビット＝256バイト）になります。

別の鍵ペアで復号しようとすると、失敗します。

```python
other_private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)

try:
    other_private_key.decrypt(encrypted, oaep)
except ValueError as error:
    print("別の秘密鍵では開けません:", error)
```

```text
別の秘密鍵では開けません: Decryption failed
```

もう1つ、RSA には、**長い文章は直接暗号化できない**という制約があります。この鍵と設定では、190バイトまでです。

```python
public_key.encrypt(b"x" * 190, oaep)
print("190バイトは暗号化できた")

try:
    public_key.encrypt(b"x" * 191, oaep)
except ValueError as error:
    print("191バイトはだめ:", error)
```

```text
190バイトは暗号化できた
191バイトはだめ: Encryption failed
```

そのうえ、RSA は、AES に比べて、ずっと遅い計算です。では、長い文章を送りたいときは？ **RSA では、短い値（AES の鍵）だけを暗号化して送り、長い本文は、その AES 鍵で第10回の AES-GCM で暗号化する**、という分担にします。これを**ハイブリッド暗号**と呼びます。例題の問4で、実際に書きます。

## 電子署名：Ed25519 で署名して、検証する

次は、電子署名です。ここでは、新しくて速い署名方式 **Ed25519**（イーディー・にーごーごーいちきゅう）を使います。鍵が短く（32バイト）、署名も短い（64バイト）のが特徴です。

署名の流れは、次の3つです。

1. 署名する人が、**秘密鍵**で、メッセージに署名する（`sign`）
2. メッセージと署名を、いっしょに送る（公開鍵は、先に渡してある）
3. 受け取った人が、**公開鍵**で確かめる（`verify`）。合っていれば何も起きず、**合っていなければ `InvalidSignature` というエラー**になる

```python
from cryptography.hazmat.primitives.asymmetric import ed25519

signing_key = ed25519.Ed25519PrivateKey.generate()       # 秘密鍵（署名する人だけが持つ）
verify_key = signing_key.public_key()                    # 公開鍵（誰に見せてもよい）

document = "I will pay 1000 yen to hanako.".encode("utf-8")
signature = signing_key.sign(document)
print("署名の長さ:", len(signature), "バイト")
print("公開鍵の長さ:", len(verify_key.public_bytes(
    encoding=serialization.Encoding.Raw, format=serialization.PublicFormat.Raw)), "バイト")

def is_valid(verify_key, document, signature):
    # 署名が正しいかを True / False で返す
    try:
        verify_key.verify(signature, document)
        return True
    except InvalidSignature:
        return False

print("そのまま           :", is_valid(verify_key, document, signature))
print("1文字だけ変えた文書:", is_valid(verify_key, b"I will pay 9000 yen to hanako.", signature))
```

```text
署名の長さ: 64 バイト
公開鍵の長さ: 32 バイト
そのまま           : True
1文字だけ変えた文書: False
```

`1000` を `9000` に1文字変えただけで、検証は失敗しました。署名は、文書のバイト列全体と結びついているので、どこを変えても合わなくなります。**署名そのものを1ビット変えても**、失敗します。

```python
broken = bytearray(signature)
broken[0] ^= 1                                    # 署名の最初の1バイトの、最後の1ビットを反転
print("署名を1ビット変えた:", is_valid(verify_key, document, bytes(broken)))

another_key = ed25519.Ed25519PrivateKey.generate()   # 別人の鍵ペア
print("別人の公開鍵で確かめた:", is_valid(another_key.public_key(), document, signature))
```

```text
署名を1ビット変えた: False
別人の公開鍵で確かめた: False
```

署名が検証に通ると、次の2つが分かります。

- 文書は、署名したときから**変わっていない**
- 署名したのは、**この公開鍵とペアの秘密鍵を持つ人**だ

なお、Ed25519 の署名は、同じ秘密鍵と文書なら、毎回**同じ**になります（`signing_key.sign(document) == signature` は `True` です）。OAEP のように乱数を混ぜない方式ですが、危険ではありません。署名の方式ごとに、設計が違うだけです。

### RSA の鍵で署名する（RSA-PSS）

さきほどの RSA の鍵ペアでも、署名ができます。パディングは **PSS** を使い、ハッシュは SHA-256 にします。

```python
pss = padding.PSS(mgf=padding.MGF1(hashes.SHA256()), salt_length=padding.PSS.MAX_LENGTH)

rsa_signature = private_key.sign(message, pss, hashes.SHA256())
print("RSA 署名の長さ:", len(rsa_signature), "バイト")

try:
    public_key.verify(rsa_signature, message, pss, hashes.SHA256())
    print("そのまま: 検証 OK")
except InvalidSignature:
    print("そのまま: 検証に失敗")

try:
    public_key.verify(rsa_signature, b"meet at the library at noom", pss, hashes.SHA256())
    print("1文字変えた: 検証 OK")
except InvalidSignature:
    print("1文字変えた: 検証に失敗")
```

```text
RSA 署名の長さ: 256 バイト
そのまま: 検証 OK
1文字変えた: 検証に失敗
```

RSA の署名は、鍵と同じ256バイトで、Ed25519 より長くなります。どちらも、使い方の形は同じです。

### やってみよう

`signing_key.sign(document) == signature` を実行して、同じ鍵・同じ文書なら同じ署名になることを確かめてみましょう。次に、`another_key.sign(document) == signature` で、別の鍵なら署名が変わることも見てみましょう。

## ハッシュ・HMAC・電子署名を比べる

第9回で、ハッシュと HMAC には限りがあることを見ました。ここで、3つを並べて比べます。

| | ハッシュ | HMAC | 電子署名 |
|---|---|---|---|
| 使う鍵 | なし | 共通の秘密鍵（2人が同じものを持つ） | 秘密鍵（署名）と公開鍵（検証）のペア |
| 作れる人 | 誰でも | 鍵を持つ人（送る側も受け取る側も） | **秘密鍵を持つ人だけ** |
| 確かめられる人 | 誰でも | 鍵を持つ人だけ | **公開鍵を知る誰でも** |
| 第三者に示せるか | 示せない（誰でも作れるので、証拠にならない） | 示せない（受け取った人も作れるので、どちらが作ったか分からない） | **示せる**（秘密鍵が漏れていなければ、持ち主だけが作れる） |
| 分かること | データが変わったか | 鍵を持つ誰かが作り、変わっていない | 秘密鍵の持ち主が署名し、変わっていない |
| 速さ | 速い | 速い | 比べると遅い |

「第三者に示せるか」の違いを、コードで確かめます。花子さんが、太郎さんに文書を送ります。太郎さんは、悪い人だと思ってください（花子さんが「この文書は送っていない」と言うのに対し、太郎さんが「いや、送ってきた」と言い張りたい場面です）。

```python
import hashlib
import hmac

letter = "I will pay 1000 yen to taro.".encode("utf-8")

# --- HMAC の場合：花子さんと太郎さんが、同じ鍵を持っている ---
shared_key = b"hanako-and-taro-shared-key"             # 練習用のダミー
tag_by_hanako = hmac.new(shared_key, letter, hashlib.sha256).digest()

fake_letter = "I will pay 9000 yen to taro.".encode("utf-8")
tag_by_taro = hmac.new(shared_key, fake_letter, hashlib.sha256).digest()   # 太郎さんにも作れる
print("太郎さんが作った偽の tag を、花子さん側の確認は受け入れる:",
      hmac.compare_digest(tag_by_taro, hmac.new(shared_key, fake_letter, hashlib.sha256).digest()))

# --- 電子署名の場合：太郎さんが持っているのは、花子さんの「公開鍵」だけ ---
hanako_private = ed25519.Ed25519PrivateKey.generate()
hanako_public = hanako_private.public_key()
signature_by_hanako = hanako_private.sign(letter)

taro_private = ed25519.Ed25519PrivateKey.generate()          # 太郎さんが自分の鍵で署名してみる
fake_signature = taro_private.sign(fake_letter)
print("花子さんの署名（本物）                  :", is_valid(hanako_public, letter, signature_by_hanako))
print("太郎さんが、偽の文書に、自分の鍵で署名   :", is_valid(hanako_public, fake_letter, fake_signature))
print("太郎さんが、本物の署名を偽の文書に付ける :", is_valid(hanako_public, fake_letter, signature_by_hanako))
```

```text
太郎さんが作った偽の tag を、花子さん側の確認は受け入れる: True
花子さんの署名（本物）                  : True
太郎さんが、偽の文書に、自分の鍵で署名   : False
太郎さんが、本物の署名を偽の文書に付ける : False
```

HMAC では、鍵を持つ太郎さんは、花子さん名義の偽の tag を、いくらでも作れます。電子署名では、太郎さんは**公開鍵しか持たない**ので、花子さんの署名を作れません。だから、署名は「花子さんが確かに署名した」という、第三者に見せられる証拠になります。

ただし、署名で分かるのは、「その**公開鍵**とペアの秘密鍵を持つ人が署名した」ことまでです。その公開鍵が、**本当に花子さんのものか**は、署名だけでは分かりません。あとで見ます。

## 実例：署名つきの配布ファイル

第9回「ハッシュで改ざんを見つける」では、配布ファイルと一覧ファイル（`SHA256SUMS`）を**両方**書き換えられると、ハッシュの確認をすり抜けてしまうことを見ました。そこで、**一覧ファイルに署名を付ける**ようにします。

- 配布する人：ファイルの SHA-256 の一覧を作り、その一覧に、秘密鍵で署名する
- 受け取る人：先に**信用できる経路で**手に入れた公開鍵で、一覧の署名を確かめる。通ったら、一覧のハッシュと、ファイルを突き合わせる

```python
release_files = {
    "README.txt": "This is a practice release.\n".encode("utf-8"),
    "app.py": "print('hello')\n".encode("utf-8"),
}

def make_sums(files):
    # 「ハッシュ  ファイル名」の一覧を、バイト列で返す
    lines = [f"{hashlib.sha256(data).hexdigest()}  {name}" for name, data in sorted(files.items())]
    return ("\n".join(lines) + "\n").encode("utf-8")

def check_release(files, sums, sums_signature, publisher_public_key):
    # 1. 一覧の署名を確かめる  2. 一覧のとおりのハッシュか確かめる
    if not is_valid(publisher_public_key, sums, sums_signature):
        return "一覧の署名が合わない（一覧が書き換えられたか、別人が作った）"
    if make_sums(files) != sums:
        return "ファイルが一覧と合わない（ファイルが書き換えられた）"
    return "OK"

publisher_private = ed25519.Ed25519PrivateKey.generate()
publisher_public = publisher_private.public_key()

sums = make_sums(release_files)
sums_signature = publisher_private.sign(sums)

print("1. そのまま                         :", check_release(release_files, sums, sums_signature, publisher_public))

# 2. app.py だけ書き換えられた
tampered = dict(release_files)
tampered["app.py"] = "print('hacked')\n".encode("utf-8")
print("2. app.py だけ書き換え               :", check_release(tampered, sums, sums_signature, publisher_public))

# 3. app.py を書き換え、一覧も作り直された（第9回で、すり抜けた場合）
forged_sums = make_sums(tampered)
print("3. app.py も一覧も書き換え           :", check_release(tampered, forged_sums, sums_signature, publisher_public))

# 4. 改ざんした人が、自分の鍵で一覧に署名し直した
attacker_private = ed25519.Ed25519PrivateKey.generate()
print("4. 自分の鍵で署名し直した            :", check_release(tampered, forged_sums, attacker_private.sign(forged_sums), publisher_public))
```

```text
1. そのまま                         : OK
2. app.py だけ書き換え               : ファイルが一覧と合わない（ファイルが書き換えられた）
3. app.py も一覧も書き換え           : 一覧の署名が合わない（一覧が書き換えられたか、別人が作った）
4. 自分の鍵で署名し直した            : 一覧の署名が合わない（一覧が書き換えられたか、別人が作った）
```

第9回では全部 `OK` になってしまった3番が、署名の確認で止まりました。改ざんした人は、一覧を作り直せても、**公開鍵とペアの秘密鍵を持っていない**ので、合う署名を作れないからです。ただし、4番で見たように、「公開鍵が本物であること」が前提です。受け取る人の手元の `publisher_public` が、改ざんした人の公開鍵にすり替えられていたら、4番もすり抜けます。

## 鍵交換：会ったことのない2人が、共通鍵を決める

公開鍵暗号には、もう1つの大事な使い方があります。**鍵交換**です。2人が、盗み聞きされるかもしれない道で、**公開してよい値だけをやり取りして**、同じ秘密の値（共通鍵のもと）を、それぞれ自分で計算します。

仕組みの芯を、小さな数で見ましょう。**Diffie–Hellman**（ディフィー・ヘルマン）鍵交換です。

1. 2人は、公開の数 `P`（素数）と `g` を決める。盗み聞きされてもよい
2. 花子さんは、秘密の数 `a` を決め、`A = pow(g, a, P)` を相手に送る。太郎さんは、秘密の数 `b` を決め、`B = pow(g, b, P)` を送る
3. 花子さんは `pow(B, a, P)`、太郎さんは `pow(A, b, P)` を計算する。**同じ数になる**

```python
P, g = 23, 5                      # 公開の数（練習用の小さな数）
a = 6                             # 花子さんの秘密
b = 15                            # 太郎さんの秘密

A = pow(g, a, P)                  # 花子さんが送る値
B = pow(g, b, P)                  # 太郎さんが送る値
print("道を流れる値:", A, B)

print("花子さんの計算:", pow(B, a, P))
print("太郎さんの計算:", pow(A, b, P))
```

```text
道を流れる値: 8 19
花子さんの計算: 2
太郎さんの計算: 2
```

盗み聞きしている人が知っているのは、`P`, `g`, `A`, `B` です。`a` か `b` が分かれば計算できますが、`pow(g, a, P) == A` となる `a` を探すのは、`P` が大きいと非常に大変です（RSA の素因数分解と同じく、「逆向きは大変」という性質を使っています）。ここでは `P = 23` と小さいので、すぐ見つかります。

```python
found = [x for x in range(1, P) if pow(g, x, P) == A]
print("A になる a の候補:", found)
```

```text
A になる a の候補: [6]
```

`a = 6` が、すぐ見つかりました。見つかれば、`pow(B, 6, P)` で、花子さんと同じ `2` を計算できます。小さい `P` だと、盗み聞きする人も、共通の秘密にたどり着けます。本物は、もっと巨大な数（または、次に使う楕円曲線）を使います。

### X25519 で、本物の鍵交換をする

`cryptography` には、現在よく使われる鍵交換 **X25519**（エックス・にーごーごーいちきゅう）があります。Diffie–Hellman を、楕円曲線という別の数学の上で行うもので、鍵が短く、速いのが特徴です。得られた「共通の秘密」は、そのまま鍵にせず、**HKDF**（鍵を作るための、決まった手順）を通して、AES-GCM 用の32バイトの鍵にします。

```python
import os
from cryptography.hazmat.primitives.asymmetric import x25519
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

def raw_bytes(public_key):
    # 公開鍵を、道に流すためのバイト列にする
    return public_key.public_bytes(encoding=serialization.Encoding.Raw,
                                   format=serialization.PublicFormat.Raw)

def make_key(secret):
    # 「共通の秘密」から、AES-GCM 用の32バイトの鍵を作る
    return HKDF(algorithm=hashes.SHA256(), length=32, salt=None, info=b"practice session").derive(secret)

hanako_secret = x25519.X25519PrivateKey.generate()
taro_secret = x25519.X25519PrivateKey.generate()

# 道を流れるのは、公開鍵（32バイト）だけ
hanako_sends = raw_bytes(hanako_secret.public_key())
taro_sends = raw_bytes(taro_secret.public_key())
print("道を流れるバイト数:", len(hanako_sends), len(taro_sends))

# それぞれ、相手の公開鍵と、自分の秘密鍵から、同じ値を計算する
shared_by_hanako = hanako_secret.exchange(x25519.X25519PublicKey.from_public_bytes(taro_sends))
shared_by_taro = taro_secret.exchange(x25519.X25519PublicKey.from_public_bytes(hanako_sends))
print("同じ値になったか:", shared_by_hanako == shared_by_taro)

# 第10回の AES-GCM につなぐ
key_hanako = make_key(shared_by_hanako)
key_taro = make_key(shared_by_taro)

nonce = os.urandom(12)
sealed = AESGCM(key_hanako).encrypt(nonce, "see you at the station".encode("utf-8"), None)
print("太郎さんが復号:", AESGCM(key_taro).decrypt(nonce, sealed, None).decode("utf-8"))
```

```text
道を流れるバイト数: 32 32
同じ値になったか: True
太郎さんが復号: see you at the station
```

鍵そのものは、一度も道を流れていません。流れたのは公開鍵だけです。2人は、これで同じ AES の鍵を持てたので、あとは第10回の AES-GCM で、速く、改ざんも見つけながら、やり取りできます。**公開鍵で鍵を決め、そのあとの本文は共通鍵で暗号化する**。これが、ウェブサイトを HTTPS で開くときの、土台になっている流れです（HTTPS の細かい手順は、第12回「HTTPS と証明書を確かめる」で扱います）。

## 公開鍵が本物か：なりすましと、証明書・認証局

ここまでの鍵交換は、1つの前提の上に立っていました。**受け取った公開鍵が、本当に相手のものであること**です。この前提が崩れると、どうなるでしょうか。

悪い人 Mallory（マロリー）が、2人の間の道の途中にいて、流れる公開鍵を、**自分の公開鍵にすり替える**としましょう（**中間者攻撃**と呼ばれます）。

```python
hanako_secret = x25519.X25519PrivateKey.generate()
taro_secret = x25519.X25519PrivateKey.generate()
mallory_secret = x25519.X25519PrivateKey.generate()        # 途中にいる悪い人

def to_public(raw):
    return x25519.X25519PublicKey.from_public_bytes(raw)

# 花子さんの公開鍵を、Mallory が受け取り、自分の公開鍵を太郎さんに渡す（逆向きも同じ）
shared_hanako = hanako_secret.exchange(to_public(raw_bytes(mallory_secret.public_key())))   # 花子さんは、太郎さんの鍵だと思っている
shared_taro = taro_secret.exchange(to_public(raw_bytes(mallory_secret.public_key())))       # 太郎さんは、花子さんの鍵だと思っている

mallory_with_hanako = mallory_secret.exchange(hanako_secret.public_key())
mallory_with_taro = mallory_secret.exchange(taro_secret.public_key())

print("花子さんと太郎さんの鍵は同じか:", shared_hanako == shared_taro)
print("Mallory は花子さんの鍵を知っている:", mallory_with_hanako == shared_hanako)
print("Mallory は太郎さんの鍵を知っている:", mallory_with_taro == shared_taro)
```

```text
花子さんと太郎さんの鍵は同じか: False
Mallory は花子さんの鍵を知っている: True
Mallory は太郎さんの鍵を知っている: True
```

花子さんと太郎さんは、どちらも「暗号が使えている」と思っていますが、実際は**それぞれ Mallory と暗号でやり取りしていて**、Mallory は、中身を読んで、必要なら書き換えて、転送できます。暗号の計算に、間違いはありません。**相手を取り違えている**のが問題です。

対策は、「**この公開鍵は、本当にこの人のものだ**」と、**信用できる第三者に保証してもらう**ことです。その保証書が**証明書**で、保証する第三者が**認証局**（CA、Certificate Authority）です。仕組みを、電子署名で作れます。

- 認証局が、「名前」と「その人の公開鍵」を並べたデータに、**自分の秘密鍵で署名**する。これが、証明書の芯
- 受け取る人は、認証局の**公開鍵**だけを、あらかじめ信用して持っておく（ブラウザや OS に、最初から入っています）
- 受け取る人は、証明書の署名を、認証局の公開鍵で確かめる

```python
ca_private = ed25519.Ed25519PrivateKey.generate()      # 認証局の秘密鍵（認証局だけが持つ）
ca_public = ca_private.public_key()                    # 認証局の公開鍵（花子さんは、最初から持っている）

def make_certificate(name, public_key_bytes, signer_private):
    # 「名前」と「公開鍵」を並べたデータに、署名する（証明書のごく簡単な模型）
    body = name.encode("utf-8") + b"|" + public_key_bytes
    return body, signer_private.sign(body)

def check_certificate(body, cert_signature, ca_public_key, expected_name):
    # 署名が認証局のものか、名前が期待どおりかを確かめ、合っていれば公開鍵を返す
    if not is_valid(ca_public_key, body, cert_signature):
        return None
    name, _, key_bytes = body.partition(b"|")
    if name.decode("utf-8") != expected_name:
        return None
    return key_bytes

# 太郎さんが、認証局に証明書を作ってもらう
taro_body, taro_cert_signature = make_certificate("taro.example", taro_sends, ca_private)

# 花子さんが確かめる：本物
print("本物の証明書       :", check_certificate(taro_body, taro_cert_signature, ca_public, "taro.example") == taro_sends)

# Mallory が、自分の公開鍵に差し替えた証明書を出してきた（署名は太郎さんのものを流用）
mallory_body = b"taro.example|" + raw_bytes(mallory_secret.public_key())
print("鍵を差し替えた証明書:", check_certificate(mallory_body, taro_cert_signature, ca_public, "taro.example"))

# Mallory が、自分の鍵で証明書に署名した（認証局ではない）
mallory_ca = ed25519.Ed25519PrivateKey.generate()
fake_body, fake_signature = make_certificate("taro.example", raw_bytes(mallory_secret.public_key()), mallory_ca)
print("自称の認証局の署名  :", check_certificate(fake_body, fake_signature, ca_public, "taro.example"))
```

```text
本物の証明書       : True
鍵を差し替えた証明書: None
自称の認証局の署名  : None
```

Mallory は、自分の公開鍵を、「太郎さんの鍵」として花子さんに信じさせることができません。認証局の署名を作れないからです。

これで、問題が「太郎さんの公開鍵が本物か」から、「**認証局の公開鍵が本物か**」に、置き換わりました。認証局の公開鍵は、ブラウザや OS に、最初から入っています。実際には、認証局が別の認証局を保証する、**鎖**になっています。ここで書いたのは、ごく簡単な模型で、実際の証明書には、有効期限や、使える範囲など、たくさんの情報が入っています。

なお、証明書が保証するのは「この名前と、この公開鍵が結びついている」ことで、その相手が信用できる人かどうかではありません。だましのサイトでも、自分で取った名前の証明書は持てます（第6回「だまされないために」）。

本物のウェブサイトの証明書を取り出して、発行した認証局や有効期限を見るのは、次の第12回「HTTPS と証明書を確かめる」で行います。

## メールの送り主を確かめるにも、署名が使われる

電子署名は、ウェブだけでなく、メールの送り主の確かめにも使われます。メールの送り主の欄は、簡単に偽れます。そこで、送る側のドメイン（`example.com` のような名前）のサーバーが、メールに**署名**を付け、その公開鍵を、DNS（第8回「名前から IP アドレスを調べる（DNS）」）に載せておき、受け取る側が確かめる仕組みがあります（DKIM と呼ばれます。分かるのは「そのドメインのサーバーが署名した」ことで、ほかの仕組みと組み合わせて使います）。この回で見た「秘密鍵で署名し、公開鍵で確かめる」「公開鍵をどう信用するか（ここでは DNS が使われる）」が、そのまま使われています。第13回「メールの送り主を確かめる」で、実際に確かめます。

## 量子計算機について、一言

RSA も、X25519・Ed25519 も、「逆向きの計算が大変」であること（素因数分解や、離散対数）を、安全さの土台にしています。十分に大きな**量子計算機**ができれば、これらを短い時間で解けてしまうと、理論上は考えられています。そのため、量子計算機でも破れにくいとされる、**耐量子暗号**（post-quantum cryptography）への移行が進んでいます。アメリカの標準を作る機関 NIST は、2024年に、鍵を決めるための ML-KEM と、署名のための ML-DSA などを、標準として定めました。ただし、書いた時点（2026年12月）で、RSA などを実際に破れる大きさの量子計算機があるわけではありません。いつごろ現実になるかは、専門家でも見方が分かれています。この教材では、現在広く使われている方式を扱い、耐量子暗号の詳しい仕組みには触れません。

## 例題

### 問1（コードを少し変える）

小さな RSA を、`p = 11`、`q = 13`、`e = 7` で作ってください。`n`、`phi`、`d` を求め、`m = 42` を暗号化して、復号して元に戻ることを確かめます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。Python で、RSA の練習用に、素数 `p`、`q` から `n`、`phi`、`d` を求めて、`pow` で暗号化と復号をするには、どう書けばよいですか。（`d` は `pow(e, -1, phi)` で求められると聞きました）」

### 問2（コードを少し変える）

Ed25519 で、`"I agree to pay 500 yen."` に署名してください。そのあと、(a) そのまま、(b) 文の最後の `.` を `!` に変えた文書、(c) 文の最後に空白を1つ足した文書、の3つを、`is_valid` で確かめて、結果を表示します。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。`cryptography` の Ed25519 で、署名を作る `sign` と、検証する `verify` の使い方を知りたいです。`verify` が失敗したときに出るエラーを `try` と `except` で受けるには、どう書けばよいですか。」

### 問3（自分で書く）

中間者攻撃を、電子署名で防ぎます。太郎さんは、鍵交換用の X25519 の鍵ペアとは別に、署名用の Ed25519 の鍵ペアを持っています。花子さんは、太郎さんの Ed25519 の公開鍵を、前もって信用できる経路で受け取っています。太郎さんは、自分の X25519 の公開鍵（`raw_bytes` で作った32バイト）に、Ed25519 で署名して、いっしょに送ります。

関数 `accept_key(verify_key, key_bytes, signature)` を書いてください。署名が合えば `x25519.X25519PublicKey.from_public_bytes(key_bytes)` を返し、合わなければ `None` を返します。(a) 太郎さんの本物の公開鍵と署名、(b) Mallory が公開鍵だけを自分のものにすり替えた場合（署名は太郎さんのものをそのまま）の2つで試し、受け入れられたか（`None` でないか）を表示します。本文の `is_valid`・`raw_bytes` は、そのまま使ってかまいません。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。`cryptography` で、X25519 の公開鍵のバイト列に Ed25519 で署名して、受け取る側が確かめてから使うようにしたいです。署名する対象と、確かめる順番は、どうすればよいですか。」

### 問4（自分で書く）

RSA の鍵ペア（本文の `private_key` と `public_key`）で、**300バイトより長い文章**を送る関数を書いてください（RSA-OAEP だけでは、190バイトまでしか暗号化できません）。

- `seal(public_key, text)`：`AESGCM.generate_key(bit_length=256)` で、その場かぎりの AES 鍵を作り、本文を AES-GCM で暗号化する。AES 鍵は RSA-OAEP で暗号化する。**暗号化した AES 鍵・ナンス・本文の暗号文**の3つを、辞書で返す
- `unseal(private_key, box)`：秘密鍵で AES 鍵を取り出し、本文を復号して文字列を返す

`"abc " * 100`（400文字）で試して、元の文章に戻ることを確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。長い文章を、RSA で直接ではなく、AES の鍵を RSA で暗号化して送るやり方（ハイブリッド暗号）を、`cryptography` で書きたいです。AES の鍵は何バイトで、どこで RSA を使い、どこで AES-GCM を使うのかを、順番に教えてください。」

## この回のポイント

- 公開鍵暗号は、鍵を**公開鍵（誰に見せてもよい）と秘密鍵（持ち主だけ）**に分ける。暗号化は「公開鍵で閉じて秘密鍵で開ける」、署名は「秘密鍵で署名して公開鍵で確かめる」。RSA は「素因数分解が大変」を土台にする（小さい数の自作 RSA は練習用で、本番では使わない）。素の RSA は同じ文章が同じ暗号文になるので、本番ではパディング（RSA-OAEP）が要る。RSA は長い文章を直接暗号化できず遅いので、AES の鍵だけを運ぶ
- 電子署名は、秘密鍵の持ち主しか作れず、公開鍵を知る誰でも確かめられるので、**第三者に示せる**（ハッシュは誰でも作れる、HMAC は鍵を持つ両方が作れる）。1文字変えると検証が失敗する。ただし、分かるのは「この公開鍵とペアの秘密鍵を持つ人が署名した」ことまで
- 鍵交換（Diffie–Hellman、X25519）で、鍵を流さずに共通の秘密を決め、HKDF で AES-GCM の鍵にする。HTTPS の土台の流れ。ただし、**公開鍵が本物か**が崩れると、中間者攻撃で、なりすまされる
- その問題の答えが、認証局が「名前と公開鍵」に署名した**証明書**。ブラウザや OS に入っている認証局の公開鍵を信用の出発点にする。本物は第12回「HTTPS と証明書を確かめる」で見る。量子計算機への備えとして、耐量子暗号（NIST が2024年に標準にした ML-KEM・ML-DSA など）への移行が進んでいる。書いた時点（2026年12月）で、RSA などを実際に破れる量子計算機はない

## 解答

### 問1の解答

```python
p, q, e = 11, 13, 7
n = p * q
phi = (p - 1) * (q - 1)
d = pow(e, -1, phi)
print("n =", n, " phi =", phi, " d =", d)

m = 42
c = pow(m, e, n)
print("暗号文:", c)
print("復号  :", pow(c, d, n))
```

```text
n = 143  phi = 120  d = 103
暗号文: 81
復号  : 42
```

`e` と `phi` に、1 以外の共通の約数がない（`7` と `120`）ので、`d` が求まります。`m` は `n` より小さい数にしないと、元に戻りません。

### 問2の解答

```python
text = "I agree to pay 500 yen.".encode("utf-8")
sk = ed25519.Ed25519PrivateKey.generate()
pk = sk.public_key()
sig = sk.sign(text)

print("(a) そのまま    :", is_valid(pk, text, sig))
print("(b) . を ! に   :", is_valid(pk, "I agree to pay 500 yen!".encode("utf-8"), sig))
print("(c) 空白を足した:", is_valid(pk, "I agree to pay 500 yen. ".encode("utf-8"), sig))
```

```text
(a) そのまま    : True
(b) . を ! に   : False
(c) 空白を足した: False
```

目に見えにくい空白1つでも、署名は合わなくなります。署名は、見た目ではなく、バイト列に対してかけられているからです。

### 問3の解答

```python
taro_sign = ed25519.Ed25519PrivateKey.generate()      # 太郎さんの署名用の鍵
taro_verify = taro_sign.public_key()                   # 花子さんが前もって受け取っている
taro_dh = x25519.X25519PrivateKey.generate()           # 太郎さんの鍵交換用の鍵
mallory_dh = x25519.X25519PrivateKey.generate()

def accept_key(verify_key, key_bytes, signature):
    # 署名が合ったときだけ、鍵交換に使う公開鍵として受け入れる
    if not is_valid(verify_key, key_bytes, signature):
        return None
    return x25519.X25519PublicKey.from_public_bytes(key_bytes)

taro_key_bytes = raw_bytes(taro_dh.public_key())
taro_key_signature = taro_sign.sign(taro_key_bytes)

print("(a) 本物の鍵    :", accept_key(taro_verify, taro_key_bytes, taro_key_signature) is not None)
print("(b) すり替えた鍵:", accept_key(taro_verify, raw_bytes(mallory_dh.public_key()), taro_key_signature) is not None)
```

```text
(a) 本物の鍵    : True
(b) すり替えた鍵: False
```

Mallory は、自分の公開鍵に合う太郎さんの署名を作れないので、すり替えは断られます。HTTPS でも、サーバーは、証明書の鍵で、鍵交換の値を含むやり取りに署名して、本物であることを示します（第12回「HTTPS と証明書を確かめる」）。ただし、ここでも「太郎さんの Ed25519 の公開鍵が本物か」が前提で、それを保証するのが証明書です。

### 問4の解答

```python
def seal(public_key, text):
    aes_key = AESGCM.generate_key(bit_length=256)             # その場かぎりの AES 鍵
    nonce = os.urandom(12)
    return {
        "wrapped_key": public_key.encrypt(aes_key, oaep),     # AES 鍵を RSA-OAEP で暗号化（32バイトなので入る）
        "nonce": nonce,
        "body": AESGCM(aes_key).encrypt(nonce, text.encode("utf-8"), None),
    }

def unseal(private_key, box):
    aes_key = private_key.decrypt(box["wrapped_key"], oaep)
    return AESGCM(aes_key).decrypt(box["nonce"], box["body"], None).decode("utf-8")

long_text = "abc " * 100
box = seal(public_key, long_text)
print("本文の暗号文の長さ:", len(box["body"]), "バイト")
print("元に戻ったか:", unseal(private_key, box) == long_text)
```

```text
本文の暗号文の長さ: 416 バイト
元に戻ったか: True
```

RSA で暗号化したのは、32バイトの AES 鍵だけです（190バイト以内）。400バイトの本文は、AES-GCM が暗号化します。

次の回：第12回「HTTPS と証明書を確かめる」
