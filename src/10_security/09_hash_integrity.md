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

# 教材10「ネットワークとセキュリティ」第9回　ハッシュで改ざんを見つける

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/10_security/09_hash_integrity.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- `hashlib` で、文字列やファイルの SHA-256 ハッシュを取り、「1文字変えると、まったく別の値になる」ことを確かめ、ダウンロードしたファイルが公開されているハッシュ値と合うかを調べられる
- MD5 と SHA-1 が、いまは改ざんを防ぐ目的に使えない理由（衝突）を、言い過ぎずに説明できる
- ハッシュだけでは「誰が作ったか」が分からない理由と、HMAC・電子署名（教材10 第11回「暗号の仕組み2：公開鍵と電子署名」）が必要になる理由を説明できる。パスワードの保存に、ふつうのハッシュでなく、ソルトと遅いハッシュ（`hashlib.scrypt` など）を使う理由を言える

## 先に済ませておく回

- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材10 第4回「パスワードと鍵を守る」（ハッシュとソルトの最初の紹介。読んであると、パスワードの節が分かりやすくなります）

教材10 の第1〜7回は「基本」で、第8回「名前から IP アドレスを調べる（DNS）」からが、Python で実際に確かめる「手を動かして確かめる」です。基本の回を読んでいなくても、教材1 第1部を終えていれば進められます。教材10 第4回を読んだ人には、前半の「ハッシュを取る」ところは復習になります。この回では、その先の、改ざんの見つけ方・衝突・HMAC を中心に見ます。

## この回では、外に通信しません

この回は、インターネットへの問い合わせを**しません**。ファイルは、ノートブックの中で自分で作り、一時的なフォルダ（回が終わると消えるフォルダ）にだけ置きます。ダウンロードしたファイルの確かめも、「配る側が作ったつもりのファイル」を自分で作って、同じ手順で試します。実際に配られているファイルに使うときの手順は、途中の節で、コマンドの形だけ紹介します。

## ハッシュを取ってみる

**ハッシュ**（ハッシュ値）は、データから、決まった計算で作る、**固定の長さ**の文字列です（教材10 第4回「パスワードと鍵を守る」でも出てきました）。データが長くても短くても、同じ計算方法なら、出てくる長さは同じです。`hashlib` は、ハッシュを作る標準の道具です。

- `hashlib.sha256(データ)` は、SHA-256 という計算方法のハッシュを作る入れ物を作ります
- `.hexdigest()` で、結果を16進数の文字列（0〜9 と a〜f）で取り出します
- 文字列は、`.encode("utf-8")` で**バイト**（コンピュータ向けのデータ）にしてから渡します

```python
import hashlib

def sha256_hex(data):
    # 文字列ならバイトにしてから、SHA-256 のハッシュ（16進数の文字列）を返す
    if isinstance(data, str):
        data = data.encode("utf-8")
    return hashlib.sha256(data).hexdigest()

short = "a"
long_text = "吾輩は猫である。名前はまだ無い。" * 1000     # 長い文字列

print(sha256_hex(short))
print(sha256_hex(long_text))
print("短いほうの長さ:", len(sha256_hex(short)), "文字")
print("長いほうの長さ:", len(sha256_hex(long_text)), "文字")
print("同じデータをもう一度:", sha256_hex(short) == sha256_hex(short))
```

```text
ca978112ca1bbdcafac231b39a23dc4da786eff8147c4e72b9807785afee48bb
1c88aa07f57cdd2527323a5d86451fc5e3f53a471f6079cf43511fe29a4e9c09
短いほうの長さ: 64 文字
長いほうの長さ: 64 文字
同じデータをもう一度: True
```

SHA-256 のハッシュは、元のデータの長さにかかわらず、いつも64文字（256ビット）です。同じデータからは、いつも同じハッシュができます。

`hashlib` には、SHA-256 のほかにも、いくつもの計算方法があります。どんな名前があるかは、次のようにして見られます。

```python
print(sorted(hashlib.algorithms_guaranteed))
```

```text
['blake2b', 'blake2s', 'md5', 'sha1', 'sha224', 'sha256', 'sha384', 'sha3_224', 'sha3_256', 'sha3_384', 'sha3_512', 'sha512', 'shake_128', 'shake_256']
```

この回では、おもに `sha256` を使います。`md5` と `sha1` は、あとの節で、使ってはいけない場面を見ます。

なお、Python には `hash()` という組み込みの関数もありますが、これは辞書などの中で使うためのもので、セキュリティの目的には使いません（`hash("a")` の値は、Python を起動し直すと変わることもあります）。改ざんを見つけるには、`hashlib` の、**暗号学的ハッシュ**（次の節で見る性質を持つように作られたハッシュ）を使います。

### やってみよう

`short = "a"` を、`"b"` や、自分の名前（ローマ字）に変えて、ハッシュが変わることと、長さが64文字のままであることを確かめてみましょう。

## 1文字変えると、まったく変わる（なだれ効果）

ハッシュの大事な性質が、データを**少し**変えると、ハッシュが**まったく別のもの**になることです。山の雪崩のように、小さな変化が全体に広がるので、**なだれ効果**とよばれます。

```python
a = "送金額：1000円　宛先：hanako"
b = "送金額：9000円　宛先：hanako"      # 数字を1文字だけ変えた

ha = sha256_hex(a)
hb = sha256_hex(b)
print(ha)
print(hb)

# どれくらい違うかを、ビット（0と1）の数で数える。
# 2つの値を整数にして、違う位置が1になる「排他的論理和（^）」を取り、1の数を数える
diff_bits = bin(int(ha, 16) ^ int(hb, 16)).count("1")
print("256ビットのうち、違うビット:", diff_bits)
```

```text
f043ed1138796aee39d5aed73e53abbd02f1bfb332435111639bd381004970b0
cd34c88f2fe31cb4ee913202bb0fee6e21dda69068de22c2c9a3a9921eaf6add
256ビットのうち、違うビット: 131
```

元のデータは1文字しか違わないのに、ハッシュは、256ビットのうち、約半分が違います。ハッシュの「似ているか」を見ても、元のデータが似ているかは分かりません。何が変わったかのヒントにもなりません。

この性質のおかげで、**データがほんの少しでも書き換えられたら、ハッシュが合わなくなる**ので、気づけます。これが「改ざんの検出」の基本の考え方です。

暗号学的ハッシュには、「こういうことが、現実的な時間ではできない」という強さが、3つ求められます。あとの節で、どれの話かを区別するために、名前だけ見ておきます。

- **原像への強さ**（一方向）：ハッシュの値だけから、その値になるデータを見つけられない
- **第二原像への強さ**：あるデータが決まっているとき、それと同じハッシュになる**別の**データを見つけられない
- **衝突への強さ**：同じハッシュになる2つのデータの組を、**何でもよいから1組**見つけることもできない

3つめが、いちばん厳しい条件です。1つめと2つめは「相手が決めた値やデータ」に合わせる必要がありますが、3つめは、2つとも自分で好きに選べるからです。

### やってみよう

`b` の終わりに空白を1つ足すなど、ほかの小さな変え方に替えて、違うビットの数を見てみましょう。たいてい、128前後（半分くらい）になります。

## ファイルのハッシュを取る

ファイルのハッシュも、同じように取れます。ファイルは大きいことがあるので、**少しずつ（たとえば1MBずつ）読んで**、ハッシュに足していきます。`.update(データ)` で、データを足せます。

まず、練習用のファイルを、一時的なフォルダに作ります。中身は、乱数で作った3MBほどのデータです（種を固定しているので、動かすたびに同じ中身になります）。

```python
import random
import tempfile
from pathlib import Path

# 回が終わると消える、一時的なフォルダ
tmp = tempfile.TemporaryDirectory()
workdir = Path(tmp.name)

rng = random.Random(0)                          # 種を固定
sample_path = workdir / "sample.bin"
sample_path.write_bytes(rng.randbytes(3_000_000))
print("作ったファイル:", sample_path.name, "／ サイズ:", sample_path.stat().st_size, "バイト")
```

```text
作ったファイル: sample.bin ／ サイズ: 3000000 バイト
```

次の関数が、ファイルのハッシュを取ります。

```python
def file_sha256(path, chunk_size=1024 * 1024):
    # ファイルを chunk_size バイトずつ読んで、SHA-256 を取る
    h = hashlib.sha256()
    with open(path, "rb") as f:                 # "rb" は、バイトのまま読むモード
        while True:
            chunk = f.read(chunk_size)
            if not chunk:                        # 読み終わったら、からっぽが返る
                break
            h.update(chunk)
    return h.hexdigest()

h1 = file_sha256(sample_path)
h2 = hashlib.sha256(sample_path.read_bytes()).hexdigest()    # 全部まとめて読んで取る
print(h1)
print("まとめて読んだ結果と同じか:", h1 == h2)
```

```text
cd11a05e264cc91dc4ab0264330762a8ae63a7185e7c980dfbfbb297f579ec16
まとめて読んだ結果と同じか: True
```

少しずつ読んでも、まとめて読んでも、結果は同じです。大きなファイルでも、メモリを使いすぎずに済みます。

次に、ファイルの中の**1ビットだけ**を書き換えて、ハッシュがどうなるかを見ます。

```python
data = bytearray(sample_path.read_bytes())    # bytearray は、中身を書き換えられるバイト列
data[1_000_000] ^= 1                          # 100万バイト目の、いちばん右のビットを反転
tampered_path = workdir / "sample_tampered.bin"
tampered_path.write_bytes(data)

print("元        :", file_sha256(sample_path))
print("1ビット変更:", file_sha256(tampered_path))
```

```text
元        : cd11a05e264cc91dc4ab0264330762a8ae63a7185e7c980dfbfbb297f579ec16
1ビット変更: 97d8f9630a3ada274b3244307a7a79040fa7668408681e017ccbafd1e8504868
```

3MB（2400万ビット）のうち、たった1ビットを変えただけで、ハッシュは、まったく別の値になりました。

## ダウンロードしたファイルを確かめる

ソフトウェアの配布ページには、ファイルと一緒に、**ハッシュ値が公開されている**ことがあります。ダウンロードしたファイルのハッシュを自分で取り、公開されている値と**同じなら**、次のどちらも起きていないと分かります（公開されている値が正しいことが前提です。この点は、あとの節で見ます）。

- 通信の途中や、保存のときに、**壊れた**（一部が欠けた・化けた）
- 配る途中の場所（ミラーサイトなど）で、**書き換えられた**

配る側は、`SHA256SUMS` のような一覧ファイルに、「ハッシュ値、空白2つ、ファイル名」を1行ずつ書いて公開するのが、よくある形です。この形を、Python で作って確かめます。まず、**配る側**として、ファイルと一覧を作ります。

```python
release_dir = workdir / "release"
release_dir.mkdir(exist_ok=True)               # exist_ok=True は、もうあってもエラーにしない指定

# 配るファイルを3つ作る（中身は、ただの文字）
(release_dir / "app.py").write_text("print('Hello, release!')\n", encoding="utf-8")
(release_dir / "README.txt").write_text("このソフトの使い方です。\n", encoding="utf-8")
(release_dir / "data.csv").write_text("id,score\n1,80\n2,92\n", encoding="utf-8")

def make_sums(folder):
    # フォルダの中の全ファイルについて、「ハッシュ値  ファイル名」の行を作る
    lines = []
    for p in sorted(folder.iterdir()):
        if p.is_file() and p.name != "SHA256SUMS":
            lines.append(f"{file_sha256(p)}  {p.name}")
    return "\n".join(lines) + "\n"

sums_text = make_sums(release_dir)
(release_dir / "SHA256SUMS").write_text(sums_text, encoding="utf-8")
print(sums_text)
```

```text
cbaaf5fa35bfa51c2e21fdb423ebeec8bc199c21609d9337f5ebb52afa82a4c6  README.txt
aedf8960f63527a0b0634b24ad998e953d256222406fcb492f5dbd38e221be42  app.py
0c7106984596b73ec61f8095535322e1c88486604ee351ad2c356c0b1d717e19  data.csv
```

次に、**受け取る側**として、一覧と、実際のファイルを突き合わせる関数を作ります。

```python
def verify_sums(folder, sums_text):
    # 一覧の各行について、実際のファイルのハッシュと比べて、結果の辞書を返す
    result = {}
    for line in sums_text.splitlines():
        if not line.strip():
            continue
        expected, name = line.split("  ", 1)       # 空白2つで、ハッシュとファイル名に分ける
        path = folder / name
        if not path.exists():
            result[name] = "ファイルがありません"
        elif file_sha256(path) == expected:
            result[name] = "OK"
        else:
            result[name] = "ハッシュが違います（壊れたか、書き換えられた）"
    return result

for name, status in verify_sums(release_dir, sums_text).items():
    print(f"{name:12s} {status}")
```

```text
README.txt   OK
app.py       OK
data.csv     OK
```

配ったとおりなので、全部 OK です（`{name:12s}` は、縦の位置がそろうように、12文字分の幅を取って表示する書き方です）。次は、途中で `app.py` が書き換えられた、という場面を作ります。

```python
# 途中で、何者かが app.py の中身を差し替えた、というつもり
(release_dir / "app.py").write_text("print('Hello, release!')  # 怪しい1行\n", encoding="utf-8")

for name, status in verify_sums(release_dir, sums_text).items():
    print(f"{name:12s} {status}")
```

```text
README.txt   OK
app.py       ハッシュが違います（壊れたか、書き換えられた）
data.csv     OK
```

見た目では気づきにくい変更でも、`app.py` のハッシュが合わなくなったので、見つかりました。

### 自分のパソコンにダウンロードしたファイルを確かめるとき

実際にダウンロードしたファイルは、パソコンの標準のコマンドでも、ハッシュを取れます（Colab のセルでは、先頭に `!` を付けて動かせます）。

```text
macOS     :  shasum -a 256 ファイル名
Linux     :  sha256sum ファイル名
Windows   :  Get-FileHash ファイル名 -Algorithm SHA256   （PowerShell）
```

出てきた値を、配布元が公開している値と、**目で全部**、または文字列の比較で、見比べます。最初と最後の数文字だけを見て済ませるのは、避けましょう。

ただし、ここには落とし穴があります。その話の前に、ハッシュの種類について見ておきます。

## MD5 と SHA-1 は、改ざん防止には使えない

昔の配布ページには、**MD5** や **SHA-1** というハッシュ値が載っていました。いまは、改ざんを防ぐ目的に、この2つは使ってはいけない、とされています。理由は**衝突**です。

**衝突**とは、**違う2つのデータなのに、ハッシュが同じになる**ことです。ハッシュは、どんな長さのデータも固定の長さにするので、データの種類は無限にあるのに、ハッシュの種類は有限です。ですから、衝突は、**理屈の上では、必ず存在します**（SHA-256 でも同じです）。問題は、**衝突するデータを、現実的な時間で見つけられるか**です。

SHA-256 の衝突は、書いた時点（2026年12月）で、1組も見つかっておらず、現実的な時間で見つける方法も知られていません。一方、MD5 は2004年に、SHA-1 は2017年に、**実際に衝突する2つのデータが作られました**。MD5 は、中国の王小雲（Xiaoyun Wang）らの研究チームが2004年8月の学会で発表しました。SHA-1 は、オランダの研究所 CWI と Google のチームが2017年2月に、中身の違う2つの PDF ファイルで、同じ SHA-1 になるものを公開しました（SHAttered とよばれます）。どちらも、設計の弱点を突いて、「ハッシュの長さから期待される計算量」より、ずっと少ない計算で見つけています。ここでは、衝突するデータそのものは作りません。

破られたのは、3つの強さのうち「衝突への強さ」です。すでに公開されているファイルに合わせて、同じ MD5 の別のファイルを作ること（第二原像）は、書いた時点では、MD5 でも現実的にはできないとされています。それでも、次の節で見るとおり、衝突だけでも悪用できる場面があり、弱点が見つかったハッシュは、さらに弱くなっていくことが多いので、改ざんを防ぐ目的には、もう使いません。

### 「ハッシュを短くすると、衝突は簡単」を体験する

衝突の見つけやすさは、ハッシュの長さで決まります。SHA-256 のハッシュを、**わざと最初の数文字だけに短くして**、衝突を探してみます。

```python
def find_collision(hex_chars):
    # ハッシュの最初の hex_chars 文字（1文字=4ビット）が同じになる、違う2つのデータを探す
    seen = {}                                  # 短くしたハッシュ -> 元のデータ
    n = 0
    while True:
        data = f"message-{n}"
        short_hash = sha256_hex(data)[:hex_chars]
        if short_hash in seen:
            return seen[short_hash], data, short_hash, n + 1
        seen[short_hash] = data
        n += 1

for hex_chars in (4, 6, 8, 10):
    x, y, hs, tries = find_collision(hex_chars)
    print(f"{hex_chars * 4:2d}ビット: {x!r} と {y!r} が、同じ「{hs}」  （試した数: {tries:,}）")
```

```text
16ビット: 'message-126' と 'message-133' が、同じ「6620」  （試した数: 134）
24ビット: 'message-42' と 'message-2698' が、同じ「a0f23d」  （試した数: 2,699）
32ビット: 'message-1120' と 'message-6262' が、同じ「7c8f167a」  （試した数: 6,263）
40ビット: 'message-610993' と 'message-1571396' が、同じ「e0ffb0a846」  （試した数: 1,571,397）
```

短いハッシュなら、ごく少ない回数で衝突が見つかりました。ビットが増えるほど、必要な回数は増えます（表示の `{x!r}` は、文字列を `'…'` の引用符付きで出す書き方、`{tries:,}` は、数を3桁ごとに `,` で区切る書き方です）。

32ビットのハッシュの値は、2の32乗（約43億）通りあります。それなのに、数千〜数万回で衝突が見つかるのは、意外に思えるかもしれません。これは「**誕生日のパラドックス**」とよばれる確率の話と同じです。誕生日は365通りあるのに、23人集まれば、同じ誕生日の2人がいる確率が、半分を超えます。比べられる「組」の数は、人数の2乗くらいの速さで増えるからです。同じように、n ビットのハッシュの衝突は、だいたい **2の（n÷2）乗** 回くらい試すと見つかります。この考え方で衝突を探すことを、**誕生日攻撃**といいます。

1回だけの探し方では、運によって回数が大きくぶれます。上の32ビットの 6,263 回は、かなり運が良かった回です。そこで、データの名前の付け方を変えて20回ずつ探し、平均を取ってみます（数秒かかります）。

```python
def count_tries(hex_chars, prefix):
    # find_collision と同じ探し方で、データの名前の頭だけ変えて、試した数を返す
    seen = set()
    n = 0
    while True:
        short_hash = sha256_hex(f"{prefix}-{n}")[:hex_chars]
        if short_hash in seen:
            return n + 1
        seen.add(short_hash)
        n += 1

for hex_chars in (4, 6, 8):
    tries = [count_tries(hex_chars, f"run{k}") for k in range(20)]
    average = sum(tries) / len(tries)
    print(f"{hex_chars * 4:2d}ビット: 20回の平均 {average:,.0f} 回  （2の{hex_chars * 2}乗 = {2 ** (hex_chars * 2):,}）")
```

```text
16ビット: 20回の平均 310 回  （2の8乗 = 256）
24ビット: 20回の平均 6,229 回  （2の12乗 = 4,096）
32ビット: 20回の平均 82,436 回  （2の16乗 = 65,536）
```

平均を取ると、ビットが8つ増えるごとに、だいたい16倍（2の4乗）になっています。平均は、2の（n÷2）乗の、1.2〜1.5倍くらいです（理屈の上での平均は、約1.25倍です）。

では、SHA-256 の256ビット全部なら、どうでしょうか。理想の計算量は、2の128乗ほどです。

```python
print(f"2の128乗 = {2**128:,}")
print(f"1秒に1兆回試せても、約 {2**128 / 1e12 / 3600 / 24 / 365:.2e} 年")
```

```text
2の128乗 = 340,282,366,920,938,463,463,374,607,431,768,211,456
1秒に1兆回試せても、約 1.08e+19 年
```

現実には届かない大きさです。MD5 は128ビット、SHA-1 は160ビットで、理想の計算量が、もともと2の64乗・2の80乗と、SHA-256 よりずっと小さいうえに、弱点が見つかってさらに減りました。MD5 は、ふつうのパソコンで、すぐに衝突が見つかるほどになりました。SHA-1 は、2017年の発表では、のべで CPU 6,500年分と GPU 110年分という大がかりな計算が必要でしたが、現実に実行できる範囲に入りました。

- 目的が、**うっかり壊れたか**を見つけること（ネットワークの途中の化けなど）なら、MD5 や SHA-1 でも、働きます。昔のファイルに MD5 が付いているのは、そのためです
- 目的が、**悪意のある人による改ざん**を見つけることなら、SHA-256 以上（SHA-2、SHA-3 の仲間）を使います

なお、衝突があると困る理由は、たとえば、悪意のある人が、**中身の違う2つのファイル**（安全な見た目のものと、悪いもの）を、同じハッシュになるように作れてしまうからです。「安全なほう」を見せて信用させ、あとで「悪いほう」にすり替えても、ハッシュは同じなので、確かめても気づけません。（ここで説明したのは、一例です。実際にどういう攻撃が成り立つかは、使う場面の細かい条件によります。）

## ハッシュだけでは「誰が作ったか」が分からない

さきほどの「ダウンロードを確かめる」手順には、落とし穴がありました。それは、**ハッシュ値そのものが、書き換えられたら？** ということです。

`app.py` を書き換えた人が、同じ場所にある `SHA256SUMS` も、書き換えたらどうなるでしょうか。

```python
# 改ざんした人が、一覧ファイルも、自分で作り直した、というつもり
forged_sums = make_sums(release_dir)
(release_dir / "SHA256SUMS").write_text(forged_sums, encoding="utf-8")

for name, status in verify_sums(release_dir, forged_sums).items():
    print(f"{name:12s} {status}")
```

```text
README.txt   OK
app.py       OK
data.csv     OK
```

全部 OK になってしまいました。ハッシュは、**データが変わったか**は教えてくれますが、**そのハッシュを作ったのが誰か**や、**ハッシュ自身が信用できるか**は、教えてくれないためです。誰でもハッシュは計算できるので、改ざんした人は、**ハッシュも、自分で作り直せます**。

ですから、ダウンロードの確かめでは、次のことが大切です。

- ハッシュ値は、**ファイルとは別の、信用できる経路**で受け取る（たとえば、配布元の公式サイトのページを、HTTPS で開いて見る。ファイルを置いた場所と、同じ場所に置いてあるだけの値は、いっしょに書き換えられるおそれがある）
- さらに安全にするには、**電子署名**を付ける（誰が作ったかを、数学の仕組みで確かめる。この節の終わりと、教材10 第11回「暗号の仕組み2：公開鍵と電子署名」）

### 秘密の鍵を使う：HMAC

「ハッシュを作れるのは、**秘密を知っている人だけ**」にすればよいのでは、という工夫が、**HMAC**です。データと**秘密の鍵**を混ぜてハッシュを作ります。鍵を知らない人は、データを書き換えても、**正しい値を計算できません**。教材10 第4回「パスワードと鍵を守る」で、二段階認証の数字を作るときに使った `hmac` が、これです。

```python
import hmac

key = b"our-shared-secret"      # 送る人と受け取る人だけが知っている鍵（練習用のダミー）

def make_tag(key, message):
    # 鍵とメッセージから、HMAC（認証用のハッシュ）を作る
    return hmac.new(key, message.encode("utf-8"), hashlib.sha256).hexdigest()

def verify_tag(key, message, tag):
    # 受け取った tag が、正しいかを確かめる
    return hmac.compare_digest(make_tag(key, message), tag)

message = "送金額：1000円　宛先：hanako"
tag = make_tag(key, message)
print("正しい組み合わせ      :", verify_tag(key, message, tag))

# 攻撃者が、メッセージを書き換えて、ふつうのハッシュを付け直した
forged_message = "送金額：9000円　宛先：hanako"
print("ふつうのハッシュを付け直し:", verify_tag(key, forged_message, sha256_hex(forged_message)))

# 攻撃者が、鍵を知らないまま、鍵を当て推量して作った
print("違う鍵で作った tag     :", verify_tag(key, forged_message, make_tag(b"guess", forged_message)))
```

```text
正しい組み合わせ      : True
ふつうのハッシュを付け直し: False
違う鍵で作った tag     : False
```

鍵を知らない人は、メッセージを書き換えると、合う tag を作れません。比べるときに `hmac.compare_digest` を使う理由は、教材10 第4回で見たとおりです（比べる時間の差から、情報が漏れるのを避けるため）。

ただし、HMAC にも、限りがあります。

- 鍵を、**送る人と受け取る人の両方が持つ**ので、**受け取る側も、同じ tag を作れます**。受け取った本人は「自分は作っていないので、相手が作った」と分かりますが、ほかの人（第三者）から見ると、2人のどちらが作ったかを区別できません。ですから、「送る人が確かに作った」と、第三者に示す証拠にはなりません
- そもそも、鍵を**安全に相手に届ける**方法が、別に要ります

そこで、「作る人しか持たない鍵（秘密鍵）で署名し、誰でも持てる別の鍵（公開鍵）で確かめる」という仕組みが使われます。これが電子署名で、教材10 第11回「暗号の仕組み2：公開鍵と電子署名」で動かします。その前の第10回「暗号の仕組み1：共通鍵で隠す」では、秘密を知る人だけが読める、という方向の話をします。

## パスワードの保存：ふつうのハッシュではいけない理由

ハッシュは、パスワードの保存にも使います（教材10 第4回「パスワードと鍵を守る」）。ここで、同じ「ハッシュ」でも、**目的によって、望ましい性質が反対になる**ことを整理します。

| 目的 | 例 | 望ましいハッシュ |
| --- | --- | --- |
| データが変わっていないかの確認 | ダウンロードの確かめ、重複ファイルの発見 | **衝突に強く、速い**ハッシュ（SHA-256 など）。大きなファイルを、すぐ確かめたい |
| パスワードの保存 | ログインの確認 | **ソルト付きで、わざと遅い**ハッシュ（`scrypt`・`pbkdf2_hmac`・Argon2id など） |

パスワードのほうで遅くする理由は、漏れたハッシュを使って、攻撃者が**候補を1つずつ試す**ことが、速いハッシュだと、とても速くなるからです。**ソルト**（利用者ごとに変える、ランダムな値）は、同じパスワードを同じハッシュにしないために付けます（教材10 第4回で見ました）。

`hashlib.scrypt` も、遅いハッシュの1つです。計算に**時間とメモリ**を使うので、専用の装置で大量に試す攻撃も、しにくくなります。（`hashlib.scrypt` は、Python が中で使っている OpenSSL という部品が対応しているときだけ使えます。書いた時点の Colab では使えます。もし `AttributeError` になったら、教材10 第4回の `hashlib.pbkdf2_hmac` に置き換えて試してください。）

```python
import secrets
import time

password = b"ho3Qv7zXn1Ls"          # ダミーのパスワード
salt = secrets.token_bytes(16)

def scrypt_hash(password, salt):
    # n（計算とメモリの量）、r（1回に扱う大きさ）、p（並べて計算する数）で、遅さとメモリの量が決まる
    # 使うメモリは、およそ 128 × n × r バイト（ここでは 16MB）
    return hashlib.scrypt(password, salt=salt, n=2**14, r=8, p=1, dklen=32)

t0 = time.perf_counter()
for _ in range(1000):
    hashlib.sha256(password).digest()
t_sha = (time.perf_counter() - t0) / 1000

t0 = time.perf_counter()
h_a = scrypt_hash(password, salt)
t_scrypt = time.perf_counter() - t0

h_b = scrypt_hash(password, secrets.token_bytes(16))        # 別のソルトで、同じパスワード

print(f"SHA-256 1回 : {t_sha * 1e6:.1f} マイクロ秒")
print(f"scrypt  1回 : {t_scrypt * 1000:.1f} ミリ秒")
print(f"scrypt は SHA-256 の約 {t_scrypt / t_sha:,.0f} 倍")
print("ソルトが違うと、同じパスワードでもハッシュは同じか:", h_a == h_b)
```

```text
SHA-256 1回 : 0.3 マイクロ秒
scrypt  1回 : 31.5 ミリ秒
scrypt は SHA-256 の約 106,440 倍
ソルトが違うと、同じパスワードでもハッシュは同じか: False
```

（時間は、動かす環境で変わります。上の数値は、このノートブックを作ったときの一例です。）

遅さは、利用者1人のログインには気にならない程度（このくらいなら1回あたり数十ミリ秒）ですが、攻撃者が何億回も試すときには、大きな壁になります。

ここの `n=2**14` は、Colab ですぐ動くように選んだ、**練習用の小さめの値**です。OWASP（Web のセキュリティを扱う団体）は、書いた時点（2026年12月）で、scrypt なら `n=2**17, r=8, p=1`（メモリ128MB）を最低限の目安の1つとして挙げています。この大きさにすると、`hashlib.scrypt` が使ってよいメモリの上限（引数 `maxmem`）も、増やす必要があります。値の選び方は、計算機の性能が上がるにつれて変わるので、本物のサービスを作るときは、最新の推奨を確かめましょう。そして、**ハッシュやログインの仕組みは、自分で一から作らず、実績のある部品を使う**のが、教材10 第4回と同じ、基本です。

## 実例：配布フォルダの「点検係」

ここまでの道具を合わせて、**フォルダの中のファイルが、一覧のとおりか**を点検する関数を作ります。`verify_sums` に、「一覧に載っていないファイル」の検出を足します。

```python
def check_folder(folder, sums_text):
    # 一覧に載っているファイルを点検し、載っていないファイルも見つける
    result = verify_sums(folder, sums_text)
    listed = {line.split("  ", 1)[1] for line in sums_text.splitlines() if line.strip()}
    for p in sorted(folder.iterdir()):
        if p.is_file() and p.name not in listed and p.name != "SHA256SUMS":
            result[p.name] = "一覧にないファイルです（足された？）"
    return result

# いったん、元どおりの状態に作り直す
trusted_sums = sums_text                                       # 配る側が最初に公開した一覧
(release_dir / "app.py").write_text("print('Hello, release!')\n", encoding="utf-8")

print("--- 何も変わっていない ---")
for name, status in check_folder(release_dir, trusted_sums).items():
    print(f"{name:12s} {status}")

# 3つの出来事：書き換え・削除・追加
(release_dir / "data.csv").write_text("id,score\n1,80\n2,99\n", encoding="utf-8")   # 92 -> 99
(release_dir / "README.txt").unlink()                                                # 削除
(release_dir / "extra.exe").write_bytes(b"not a real program")                     # 追加（ただのダミー）

print("--- 3つの出来事のあと ---")
for name, status in check_folder(release_dir, trusted_sums).items():
    print(f"{name:12s} {status}")
```

```text
--- 何も変わっていない ---
README.txt   OK
app.py       OK
data.csv     OK
--- 3つの出来事のあと ---
README.txt   ファイルがありません
app.py       OK
data.csv     ハッシュが違います（壊れたか、書き換えられた）
extra.exe    一覧にないファイルです（足された？）
```

「書き換え」「削除」「追加」の3つを、全部見つけられました。**最初の一覧（`trusted_sums`）を、別の安全な場所に取っておく**ことが、点検の大前提です。同じフォルダの `SHA256SUMS` を信じるだけでは、さきほど見たとおり、一覧ごと作り直されたときに、気づけません。

## 例題

### 問1（コードを少し変える）

「1文字変えると、まったく変わる」の節の `a` と `b` で、`b` の変え方を、「宛先」の名前の1文字を変えるものにして、違うビットの数を表示してください（256ビットのうち、128前後になるはずです）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。Python で、2つの16進数の文字列のハッシュが、何ビット違うかを数えるには、どう考えればよいですか。」

### 問2（コードを少し変える）

HMAC の節の `verify_tag` で、**メッセージも tag も正しいのに、確かめる側が違う鍵を使った**場合、結果がどうなるかを動かして確かめてください。`key` の代わりに `b"wrong-key"` を渡します。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。Python で、自分が作った関数 `verify_tag(key, message, tag)` を、鍵だけ変えて呼ぶには、どうすればよいですか。」

### 問3（自分で書く）

2つのファイルのパスを受け取り、**中身が同じか**を、ハッシュで比べて `True` か `False` を返す関数 `same_content(path1, path2)` を作ってください。次のファイルで試します。`x.txt` と `y.txt` は同じ中身、`z.txt` は1文字だけ違います。

```python
q3_dir = workdir / "q3"
q3_dir.mkdir(exist_ok=True)        # もうあってもエラーにしない（セルを何度動かしてもよい）
(q3_dir / "x.txt").write_text("report v1\n", encoding="utf-8")
(q3_dir / "y.txt").write_text("report v1\n", encoding="utf-8")
(q3_dir / "z.txt").write_text("report v2\n", encoding="utf-8")
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。Python で、2つのファイルの中身が同じかを、ハッシュを使って調べる関数は、どう組み立てればよいですか。」

### 問4（自分で書く）

`hashlib.scrypt` を使って、パスワードを保存・確認する2つの関数を書いてください。

- `make_record(pw)`：ソルト（16バイト）を作り、scrypt のハッシュを求めて、`(ソルトの16進数, ハッシュの16進数)` を返す。`scrypt` の引数は、本文と同じ（`n=2**14, r=8, p=1, dklen=32`）
- `check_record(pw, salt_hex, hash_hex)`：入力のパスワードから、同じ方法でハッシュを作り、`hmac.compare_digest` で比べて、合っていれば `True`

同じパスワード `"ho3Qv7zXn1Ls"` で `make_record` を2回呼んで、(a) ハッシュが同じか、(b) 2つとも `check_record` で合うか、そして、違うパスワードを入れたときの結果を表示してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。Python の `hashlib.scrypt` と `secrets.token_bytes` で、ソルトつきのパスワードの保存と確認の関数を書きたいです。答えは言わずに、ヒントを 1 つだけください。パスワードは本物ではなく、ダミーです。」

## この回のポイント

- ハッシュは、データから作る、固定の長さの値。**1文字（1ビット）変えると、まったく別の値**になるので、ファイルが変わったかを見つけられる（ダウンロードの確かめ）
- MD5 と SHA-1 は、衝突（違うデータで同じハッシュ）が実際に作られたので、改ざん防止には使わない。SHA-256 以上を使う。n ビットのハッシュの衝突は、弱点が無くても、2の（n÷2）乗回くらい試せば見つかる（誕生日攻撃）。ハッシュだけでは、**誰が作ったか**は分からず、改ざんした人はハッシュも作り直せる。秘密の鍵を使う HMAC や、電子署名（第11回）が必要になる
- パスワードの保存には、速いハッシュではなく、**ソルトと、わざと遅いハッシュ**（`scrypt`、`pbkdf2_hmac` など）を使う。確認用のハッシュとは、目的が反対

## 解答

### 問1の解答

```python
a = "送金額：1000円　宛先：hanako"
b = "送金額：1000円　宛先：hanakp"      # 宛先の最後の1文字だけ変えた

diff_bits = bin(int(sha256_hex(a), 16) ^ int(sha256_hex(b), 16)).count("1")
print("256ビットのうち、違うビット:", diff_bits)
```

```text
256ビットのうち、違うビット: 129
```

16進数の文字列を `int(..., 16)` で整数にして、`^` で違う位置を1にし、`bin(...).count("1")` で数えます。変え方を替えても、128前後になります（ぴったり128になるとは限りません）。

### 問2の解答

```python
print(verify_tag(b"wrong-key", message, tag))
```

```text
False
```

メッセージも tag も正しくても、鍵が違えば、`False` になります。HMAC は、**同じ鍵を持つ人どうしだけ**が、正しさを確かめられます。

### 問3の解答

```python
def same_content(path1, path2):
    return file_sha256(path1) == file_sha256(path2)

print(same_content(q3_dir / "x.txt", q3_dir / "y.txt"))
print(same_content(q3_dir / "x.txt", q3_dir / "z.txt"))
```

```text
True
False
```

ファイル名が違っても、中身が同じなら、ハッシュは同じです。大きなファイルを、中身を全部見比べずに調べたいとき、また、重複したファイルを見つけたいときにも使えます。

### 問4の解答

```python
def make_record(pw):
    salt = secrets.token_bytes(16)
    h = hashlib.scrypt(pw.encode("utf-8"), salt=salt, n=2**14, r=8, p=1, dklen=32)
    return salt.hex(), h.hex()

def check_record(pw, salt_hex, hash_hex):
    salt = bytes.fromhex(salt_hex)
    h = hashlib.scrypt(pw.encode("utf-8"), salt=salt, n=2**14, r=8, p=1, dklen=32)
    return hmac.compare_digest(h.hex(), hash_hex)

salt_a, hash_a = make_record("ho3Qv7zXn1Ls")
salt_b, hash_b = make_record("ho3Qv7zXn1Ls")

print("ハッシュは同じか:", hash_a == hash_b)
print("1つ目が合うか   :", check_record("ho3Qv7zXn1Ls", salt_a, hash_a))
print("2つ目が合うか   :", check_record("ho3Qv7zXn1Ls", salt_b, hash_b))
print("違うパスワード  :", check_record("wrong-password", salt_a, hash_a))
```

```text
ハッシュは同じか: False
1つ目が合うか   : True
2つ目が合うか   : True
違うパスワード  : False
```

ソルトが毎回違うので、同じパスワードでもハッシュは別物になります。確認のときは、保存してあるソルトを使って、同じ計算をやり直します。

次の回：第10回「暗号の仕組み1：共通鍵で隠す」
