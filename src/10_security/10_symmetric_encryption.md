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

# 教材10「ネットワークとセキュリティ」第10回　暗号の仕組み1：共通鍵で隠す

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/10_security/10_symmetric_encryption.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 暗号化・復号・鍵の意味を説明し、昔の暗号（シーザー暗号・換字暗号）を自分で書いて、総当たりや頻度分析で破れることを確かめられる
- XOR とワンタイムパッドの仕組みと、鍵を使い回すと破れてしまう理由を、コードで見せられる
- `cryptography` ライブラリの AES-GCM で、文章を暗号化・復号できる。鍵とナンス（使い回さない値）の役割と、改ざんすると復号が失敗することを、動かして確かめられる
- 共通鍵暗号の弱点（鍵をどう相手に渡すか）を説明できる。自作の暗号を本番で使ってはいけない理由を言える

## 先に済ませておく回

- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第12回「グラフ」（ECB の図を作る節で使います）
- 教材1 第1部 第13回「エラーの読み方と直し方」（`try` と `except` も使います）
- 教材10 第9回「ハッシュで改ざんを見つける」（HMAC と、改ざんの検出。つなげて読むと分かりやすくなります）

教材10 の第1〜7回は「基本」で、第8回「名前から IP アドレスを調べる（DNS）」からが、Python で実際に確かめる「手を動かして確かめる」です。基本の回を読んでいなくても、教材1 第1部を終えていれば進められます。

## この回では、外に通信しません

この回は、インターネットへの問い合わせを**しません**。暗号化も復号も、ノートブックの中だけで行います。使う鍵も文章も、練習用のダミーです。

## 暗号化・復号・鍵

まず、言葉を決めておきます。

- **平文**（ひらぶん）：隠す前の、そのまま読める文章やデータ
- **暗号化**：決まった手順と**鍵**を使って、平文を、読めない形に変えること
- **暗号文**：暗号化した結果
- **復号**：鍵を使って、暗号文を平文に戻すこと
- **鍵**：暗号化と復号に使う、秘密の値（数字や文字の並び）

暗号の安全さは、**手順（アルゴリズム）を秘密にすること**ではなく、**鍵を秘密にすること**で守ります。手順を秘密にしても、いつかは誰かに知られるからです。いまの暗号は、手順を全部公開していて、世界中の研究者が弱点を探したうえで、それでも破られないものが使われています。

この回で扱うのは、**共通鍵暗号**（きょうつうかぎあんごう）です。暗号化と復号に、**同じ鍵**を使う方式です。家の鍵のように、「閉める鍵」と「開ける鍵」が同じものだと考えてください。送る人と受け取る人が、同じ鍵を持っている必要があります。

次の第11回「暗号の仕組み2：公開鍵と電子署名」では、暗号化と復号で**別の鍵**を使う方式を見ます。

## 昔の暗号1：シーザー暗号

いちばん古い暗号の1つが、**シーザー暗号**です。アルファベットを、すべて、決まった数だけずらします。たとえば3つずらすと、a は d に、b は e に、x は a に（最後まで行ったら最初に戻る）なります。ずらす数が「鍵」です。

```python
letters = "abcdefghijklmnopqrstuvwxyz"

def caesar(text, shift):
    # アルファベットを shift 個ずらす（それ以外の文字はそのまま）
    result = ""
    for ch in text:
        if ch in letters:
            index = (letters.index(ch) + shift) % 26     # 26 で割った余りで、最後まで行ったら最初に戻る
            result += letters[index]
        else:
            result += ch
    return result

plain = "meet me at the library at noon"
secret = caesar(plain, 3)
print("暗号文:", secret)
print("復号  :", caesar(secret, -3))     # 逆向きにずらせば元に戻る
```

```text
暗号文: phhw ph dw wkh oleudub dw qrrq
復号  : meet me at the library at noon
```

`% 26` は「26 で割った余り」を求める計算です（教材1 第1部 第3回「変数と型」）。`caesar(secret, -3)` のように、同じ関数で、逆向きにずらして復号できます。

### やってみよう

`caesar(plain, 3)` の `3` を `13` に、`caesar(secret, -3)` の `-3` を `-13` に変えてみましょう（片方だけ変えると、元の文に戻りません）。13 だと、`caesar(caesar(plain, 13), 13)` で元に戻ります（アルファベットは26文字なので、13ずつ2回で一周するためです）。確かめたら、`3` と `-3` に戻して、もう一度動かしておきましょう（次の節で、この `secret` を使います）。

## シーザー暗号を総当たりで破る

シーザー暗号の鍵は、1〜25 の25通りしかありません。それなら、**全部試せば**よいはずです。これを**総当たり**（そうあたり）といいます。

```python
for shift in range(1, 26):
    print(f"{shift:2d}: {caesar(secret, -shift)}")
```

```text
 1: oggv og cv vjg nkdtcta cv pqqp
 2: nffu nf bu uif mjcsbsz bu oppo
 3: meet me at the library at noon
 4: ldds ld zs sgd khaqzqx zs mnnm
 5: kccr kc yr rfc jgzpypw yr lmml
 6: jbbq jb xq qeb ifyoxov xq kllk
 7: iaap ia wp pda hexnwnu wp jkkj
 8: hzzo hz vo ocz gdwmvmt vo ijji
 9: gyyn gy un nby fcvluls un hiih
10: fxxm fx tm max ebuktkr tm ghhg
11: ewwl ew sl lzw datjsjq sl fggf
12: dvvk dv rk kyv czsirip rk effe
13: cuuj cu qj jxu byrhqho qj deed
14: btti bt pi iwt axqgpgn pi cddc
15: assh as oh hvs zwpfofm oh bccb
16: zrrg zr ng gur yvoenel ng abba
17: yqqf yq mf ftq xundmdk mf zaaz
18: xppe xp le esp wtmclcj le yzzy
19: wood wo kd dro vslbkbi kd xyyx
20: vnnc vn jc cqn urkajah jc wxxw
21: ummb um ib bpm tqjzizg ib vwwv
22: tlla tl ha aol spiyhyf ha uvvu
23: skkz sk gz znk rohxgxe gz tuut
24: rjjy rj fy ymj qngwfwd fy stts
25: qiix qi ex xli pmfvevc ex rssr
```

25行の中に、1行だけ、読める英語が出てきます。人が見れば、すぐに分かります。鍵が25通りでは、守る力はほぼありません（コードの `{shift:2d}` は、整数を2文字分の幅で、右にそろえて表示する書き方です）。

ここから分かる大事なことは、**鍵の候補の数（鍵空間）が少ないと、総当たりで破られる**ということです。

## 昔の暗号2：換字暗号

そこで、ずらすのをやめて、アルファベットの**対応表**を、でたらめに作ってみます（a→q、b→w、…のように、26文字を1対1で入れ替える）。これが**換字暗号**（かんじあんごう）です。表が鍵です。

鍵の数は、26個の文字の並べ方の数、つまり 26 の階乗（1から26までをかけた数）です。

```python
import math

keys = math.factorial(26)
print(f"鍵の数: {keys:,}")
print(f"1秒に1兆個の鍵を試せても、約 {keys / 1e12 / 3600 / 24 / 365:.1e} 年")
```

```text
鍵の数: 403,291,461,126,605,635,584,000,000
1秒に1兆個の鍵を試せても、約 1.3e+07 年
```

総当たりでは、まず無理な数です。では、換字暗号は安全でしょうか。まず、練習用の英文を暗号にします。

```python
import random
import string
from collections import Counter

plain_text = (
    "the history of secret writing is as old as writing itself. long ago people hid their messages by shifting every letter of the alphabet "
    "by a fixed number of places. the method looks clever, but anyone who is patient can try every shift and read the result. "
    "a better idea is to replace each letter by a different letter, chosen at random, so that there are far too many keys to try one by one. "
    "even so, this method is not safe, because the letters of a language are not used equally often. in english the letter e appears more than any other, "
    "and a careful reader who counts the letters in a long message can guess the secret table without knowing the key at all. "
    "this is why modern codes do not hide the pattern of the language, but destroy it completely, and why we never invent our own code for real secrets."
)

rng = random.Random(1)                       # 種を固定（毎回同じ表ができる）
shuffled = list(string.ascii_lowercase)
rng.shuffle(shuffled)                        # 26文字をでたらめに並べ替える
table = dict(zip(string.ascii_lowercase, shuffled))      # 「元の文字 -> 暗号の文字」の対応表（鍵）

def substitute(text, mapping):
    # 対応表に従って1文字ずつ置き換える（表にない文字、たとえば空白や句読点はそのまま）
    return "".join(mapping.get(ch, ch) for ch in text)

cipher_text = substitute(plain_text, table)
print("文字数:", len(plain_text))
print(cipher_text)
```

```text
文字数: 809
ozw ztuohms hb uwlmwo imtotaf tu xu hrk xu imtotaf touwrb. rhaf xfh vwhvrw ztk ozwtm qwuuxfwu ys uztbotaf wdwms rwoowm hb ozw xrvzxywo ys x btcwk apqywm hb vrxlwu. ozw qwozhk rhhju lrwdwm, ypo xashaw izh tu vxotwao lxa oms wdwms uztbo xak mwxk ozw mwupro. x ywoowm tkwx tu oh mwvrxlw wxlz rwoowm ys x ktbbwmwao rwoowm, lzhuwa xo mxakhq, uh ozxo ozwmw xmw bxm ohh qxas jwsu oh oms haw ys haw. wdwa uh, oztu qwozhk tu aho uxbw, ywlxpuw ozw rwoowmu hb x rxafpxfw xmw aho puwk wgpxrrs hbowa. ta wafrtuz ozw rwoowm w xvvwxmu qhmw ozxa xas hozwm, xak x lxmwbpr mwxkwm izh lhpaou ozw rwoowmu ta x rhaf qwuuxfw lxa fpwuu ozw uwlmwo oxyrw itozhpo jahitaf ozw jws xo xrr. oztu tu izs qhkwma lhkwu kh aho ztkw ozw vxoowma hb ozw rxafpxfw, ypo kwuomhs to lhqvrwowrs, xak izs iw awdwm tadwao hpm hia lhkw bhm mwxr uwlmwou.
```

`Counter` は、教材1 第1部 第9回「ライブラリを使う」で見た標準ライブラリの仲間で、数え上げに使います。次の節で使います。

ここまでは、鍵（対応表）なしでは読めません。

## 換字暗号を頻度分析で破る

言語の文字は、均等には使われません。英語では、e がいちばんよく出て、次が t、a、o、i、n、…の順です。換字暗号は、文字を入れ替えるだけなので、**暗号文の中で、いちばんよく出る文字は、たぶん e**です。これを使うのが、**頻度分析**です。千年以上前から知られている破り方です。

```python
counts = Counter(ch for ch in cipher_text if ch.isalpha())     # 文字ごとの出現回数
print(counts.most_common())
```

```text
[('w', 103), ('o', 72), ('x', 50), ('h', 46), ('m', 42), ('u', 41), ('a', 41), ('z', 34), ('t', 30), ('r', 29), ('k', 20), ('s', 19), ('b', 16), ('l', 16), ('f', 15), ('p', 14), ('y', 11), ('i', 10), ('v', 10), ('q', 10), ('d', 6), ('j', 4), ('c', 1), ('g', 1)]
```

`counts.most_common()` は、文字と回数の組を、**回数の多い順**に並べて返します。この順に、英語でよく出る順（`etaoinshrdlcumwfgypbvkjxqz`）を当てはめて、**仮の対応表**を作ります。

```python
english_order = "etaoinshrdlcumwfgypbvkjxqz"
guess = {}
for (cipher_letter, _), plain_letter in zip(counts.most_common(), english_order):
    guess[cipher_letter] = plain_letter

def decode(text, mapping):
    # 暗号文の文字を、対応表で戻す。表にない文字は「_」にする
    return "".join(mapping.get(ch, "_") if ch.isalpha() else ch for ch in text)

print(decode(cipher_text, guess)[:300])
```

```text
the hrntoic ou nemiet yirtrsw rn an odl an yirtrsw rtnedu. dosw awo peopde hrl theri bennawen gc nhrutrsw eveic dettei ou the adphaget gc a urjel sfbgei ou pdamen. the bethol dookn mdevei, gft ascose yho rn patrest mas tic eveic nhrut asl ieal the ienfdt. a gettei rlea rn to iepdame eamh dettei gc a
```

完全には当たりませんが、`the`、`is`、`as` など、読める語がいくつも出てきます。ここからは、人の目で直します。たとえば、仮の復号に出てくる `hrntoic` は、文の流れから `history` のはずです。そこで、暗号文の文字 `h` は実は `o`、`m` は実は `r`……と、読める単語になるように、対応表の1つ1つを直します。直しては読み、また直す、を繰り返します。

次のコードでは、直す箇所を3回に分けて書いてあります。1回ごとに、読める部分が増えていく様子を見てください（`update` は、辞書の一部を上書きする方法です）。

```python
fix_rounds = [
    {"t": "i", "u": "s", "h": "o", "m": "r", "s": "y"},
    {"r": "l", "y": "b", "k": "d", "l": "c", "q": "m", "v": "p"},
    {"a": "n", "b": "f", "f": "g", "p": "u", "i": "w", "c": "x", "g": "q"},
]

working = dict(guess)
for number, fixes in enumerate(fix_rounds, start=1):
    working.update(fixes)
    print(f"--- {number}回目の直しのあと ---")
    print(decode(cipher_text, working)[:200])

print("--- 元の文章と同じか ---")
print(decode(cipher_text, working) == plain_text)
```

```text
--- 1回目の直しのあと ---
the history ou semret yritisw is as odl as yritisw itsedu. dosw awo peopde hil their bessawes gy shiutisw every detter ou the adphaget gy a uijel sfbger ou pdames. the bethol dooks mdever, gft asyose 
--- 2回目の直しのあと ---
the history ou secret yritisw is as old as yritisw itselu. losw awo people hid their messawes by shiutisw every letter ou the alphabet by a uijed sfmber ou places. the method looks clever, bft asyose 
--- 3回目の直しのあと ---
the history of secret writing is as old as writing itself. long ago people hid their messages by shifting every letter of the alphabet by a fixed number of places. the method looks clever, but anyone 
--- 元の文章と同じか ---
True
```

最後は、元の文章と一致しました。鍵の数が約 4×10の26乗もあっても、**文字の使われ方の偏り**という手がかりが残っていたので、鍵を知らずに読めてしまいました。

ここから、暗号について、大事なことが2つ分かります。

- 鍵の数が多いだけでは、安全とは言えない（暗号文に、元の文章の**くせ**が残ると、破られる）
- 現代の暗号は、暗号文を**でたらめな並びと区別がつかない**ものにすることを目指す

### やってみよう

`fix_rounds` の3回目を消して、2回目までで止めてみましょう（読めない語が残ります）。また、`plain_text` を短い文（たとえば1行だけ）に変えると、頻度分析の当たりがどう変わるかを見てみましょう。文章が短いと、頻度の偏りがはっきりしないので、当たりにくくなります。

## XOR とワンタイムパッド

コンピュータの暗号では、文字をずらす代わりに、**XOR**（エックスオア、排他的論理和）という計算をよく使います。Python では `^` と書きます。ビット（0と1）ごとに、「2つが違えば1、同じなら0」とする計算です。教材10 第9回「ハッシュで改ざんを見つける」でも、違うビットの数を数えるのに使いました。

XOR の大事な性質は、**同じ値で2回XORすると、元に戻る**ことです。

```python
print(5 ^ 3)             # 5 と 3 を XOR
print((5 ^ 3) ^ 3)       # もう一度 3 で XOR すると、元の 5 に戻る
```

```text
6
5
```

文章（バイト列）の各バイトを、鍵の各バイトと XOR すれば、暗号化になります。同じ鍵でもう一度 XOR すれば、復号です。

```python
import secrets

def xor_bytes(data, key):
    # 2つのバイト列を、先頭から1バイトずつ XOR する（短いほうの長さまで）
    return bytes(d ^ k for d, k in zip(data, key))

message = "pay 1000 yen to hanako".encode("utf-8")
key = secrets.token_bytes(len(message))          # 暗号用の乱数で、文章と同じ長さの鍵を作る

encrypted = xor_bytes(message, key)
print("暗号文（16進数）:", encrypted.hex())
print("復号:", xor_bytes(encrypted, key).decode("utf-8"))
```

```text
暗号文（16進数）: d8ee1fe6e9e983e712035e5367aa3786e0066c7f14f6
復号: pay 1000 yen to hanako
```

`zip` は、2つの並びを、1つずつ組にして取り出す仕組みです（教材1 第1部 第7回「繰り返し」の `for` と合わせて使えます）。`secrets.token_bytes(n)` は、暗号に使ってよい乱数を n バイト作ります（`random` は暗号には使えません。`secrets` を使います。教材10 第4回「パスワードと鍵を守る」で出てきました）。鍵が実行のたびに違うので、暗号文も、実行するたびに違う値になります（上の出力は一例です）。

ここで、鍵が、①**文章と同じ長さ**、②**本当にでたらめ**、③**1回しか使わない**、という3つの条件を満たすなら、この暗号は、**どんなに計算が速くても、鍵なしには絶対に破れない**ことが、数学的に証明されています。これを**ワンタイムパッド**といいます。暗号文を見ても、「同じ長さのどんな文章にも、ちょうど合う鍵が1つある」ので、どの文章だったかの手がかりがないからです。

ただし、現実には使いにくい暗号です。文章と同じ長さの鍵を、毎回、安全に相手に渡す必要があるからです（鍵を安全に渡せるなら、文章そのものを同じ方法で渡せばよい、とも言えます）。

### 鍵を使い回すと、どうなるか

3つの条件のうち、③を破ってみます。**同じ鍵で、2つの文章を暗号化する**と、どうなるでしょうか。

```python
message1 = "pay 1000 yen to hanako".encode("utf-8")
message2 = "meet at the library 5pm".encode("utf-8")[:len(message1)]    # 長さをそろえる
key = secrets.token_bytes(len(message1))

cipher1 = xor_bytes(message1, key)
cipher2 = xor_bytes(message2, key)           # 同じ鍵を使い回した

# 2つの暗号文を XOR すると、鍵が消えて、2つの文章の XOR になる
print("暗号文1 ^ 暗号文2 == 文章1 ^ 文章2 :", xor_bytes(cipher1, cipher2) == xor_bytes(message1, message2))

# 攻撃者が、文章1の中身を知っている（または当てた）としたら、文章2が丸見えになる
recovered = xor_bytes(xor_bytes(cipher1, cipher2), message1)
print("鍵を知らずに取り出した文章2:", recovered.decode("utf-8"))
```

```text
暗号文1 ^ 暗号文2 == 文章1 ^ 文章2 : True
鍵を知らずに取り出した文章2: meet at the library 5p
```

鍵は、XOR を2回かけたところで消えてしまいます（同じ値で2回 XOR すると元に戻るので）。残るのは、2つの文章の XOR です。片方の中身（の一部）でも分かれば、もう片方が読めてしまいます。**1回しか使わない**という約束が、とても大事です。

この「鍵（に当たるもの）を使い回してはいけない」は、次に見る、いまの暗号でも、まったく同じように大事です。

## 暗号化しても、改ざんはできる

XOR の暗号には、もう1つ困ったところがあります。**暗号文を書き換えると、平文も、同じように書き換わる**のです。鍵を知らなくても、です。

```python
message = "pay 1000 yen to hanako".encode("utf-8")
key = secrets.token_bytes(len(message))
encrypted = bytearray(xor_bytes(message, key))        # 書き換えられるように bytearray にする

# 攻撃者は、「1000」の先頭の「1」の位置だけ知っている（先頭から数えて何番目か）
position = message.index(b"1")
encrypted[position] ^= ord("1") ^ ord("9")            # 暗号文のその位置を、「1 を 9 に変える」差で XOR

print("受け取った側が復号した結果:", xor_bytes(bytes(encrypted), key).decode("utf-8"))
```

```text
受け取った側が復号した結果: pay 9000 yen to hanako
```

`bytearray` は、書き換えられるバイト列です。攻撃者は、鍵を知らないまま、「1000円」を「9000円」に変えました。しかも、復号した側は、書き換えられたことに**気づけません**。これは、**ただ隠すだけの暗号は、改ざんを防げない**ことを表しています。教材10 第9回で見た、改ざんを見つける仕組みが、暗号にも要ります。

いまの暗号は、隠す働きと改ざんを見つける働きを、いっしょに持つものが主流です。これを**認証つき暗号**（にんしょうつきあんごう）といいます。

## 今の共通鍵暗号 AES と、`cryptography` ライブラリ

いま、世界中で使われている共通鍵暗号が **AES**（エーイーエス）です。2001年にアメリカの標準に選ばれた、長年の研究に耐えてきた暗号です。この回では、AES を、**自分で書くのではなく**、定評のあるライブラリ **`cryptography`** で使います。

`cryptography` は、書いた時点（2026年12月）の Colab には、最初から入っています。もし `import` でエラー（`ModuleNotFoundError`）になったら、`!pip install cryptography` のセルを足して動かしてください（自分のパソコンで動かすときは、ターミナルで `pip install cryptography`）。

使うのは、AES を安全な形で組み合わせた **AES-GCM** です。GCM は、暗号化と、改ざんの検出（認証）を、一度にしてくれる方式です。必要なものは3つです。

- **鍵**：AES の鍵は、16・24・32バイトのどれか（長いほうが、強いとされています）。ここでは32バイト（256ビット）を使う
- **ナンス**：「1回だけ使う値」。GCM では12バイト（96ビット）が標準。**同じ鍵では、二度と同じナンスを使ってはいけない**
- **平文**：暗号化したいバイト列

```python
import os
from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

key = AESGCM.generate_key(bit_length=256)       # 32バイトの鍵を、安全な乱数で作る
aesgcm = AESGCM(key)

nonce = os.urandom(12)                           # 12バイトの、毎回違うナンス
message = "meet at the library at noon".encode("utf-8")

encrypted = aesgcm.encrypt(nonce, message, None)      # 3つめは「付属情報」（あとで使う。いまは None）
print("鍵の長さ      :", len(key), "バイト")
print("ナンスの長さ  :", len(nonce), "バイト")
print("平文の長さ    :", len(message), "バイト")
print("暗号文の長さ  :", len(encrypted), "バイト")
print("暗号文の先頭  :", encrypted[:12].hex(), "…（実行のたびに違います）")

decrypted = aesgcm.decrypt(nonce, encrypted, None)
print("復号:", decrypted.decode("utf-8"))
```

```text
鍵の長さ      : 32 バイト
ナンスの長さ  : 12 バイト
平文の長さ    : 27 バイト
暗号文の長さ  : 43 バイト
暗号文の先頭  : 74329420128f79a8050b2940 …（実行のたびに違います）
復号: meet at the library at noon
```

`AESGCM.generate_key` と `os.urandom` は、どちらも暗号用の乱数を作ります。暗号文は、平文より**16バイト長い**ことに気づいたでしょうか。この16バイトが、**認証タグ**（改ざんを見つけるための印。教材10 第9回の HMAC の tag に似た役目）です。

ナンスは、**秘密にしなくてよい**ものです。暗号文といっしょに、そのまま相手に送ってかまいません。守るのは、「同じ鍵で、同じナンスを、二度使わない」ことです。

### やってみよう

`message` の中身を、別の文章に替えて、暗号文の長さが「平文の長さ＋16」になることを確かめてみましょう。同じ文章でも、`nonce` を作り直して暗号化し直すと、暗号文が変わることも見てみましょう。

## 鍵が違う・改ざんされると、復号が失敗する

AES-GCM は、復号のときに、認証タグを確かめます。鍵が違うとき、暗号文が1ビットでも書き換わっているとき、復号は**エラー**（`InvalidTag`）になって、壊れた平文は返しません。

```python
def try_decrypt(label, aesgcm, nonce, data, aad=None):
    # 復号を試して、成功か失敗かを表示する
    try:
        text = aesgcm.decrypt(nonce, data, aad).decode("utf-8")
        print(f"{label}：成功 → {text}")
    except InvalidTag:
        print(f"{label}：失敗（InvalidTag）")

try_decrypt("正しい鍵・そのまま", aesgcm, nonce, encrypted)

# 1. 違う鍵で復号する
other = AESGCM(AESGCM.generate_key(bit_length=256))
try_decrypt("違う鍵", other, nonce, encrypted)

# 2. 暗号文の1ビットだけ書き換える（XOR の暗号で「1を9に」変えたのと同じ攻撃）
tampered = bytearray(encrypted)
tampered[0] ^= 1
try_decrypt("1ビット書き換え", aesgcm, nonce, bytes(tampered))

# 3. ナンスが違う
try_decrypt("違うナンス", aesgcm, os.urandom(12), encrypted)

# 4. 暗号文を途中で切る
try_decrypt("途中で切れた暗号文", aesgcm, nonce, encrypted[:-1])
```

```text
正しい鍵・そのまま：成功 → meet at the library at noon
違う鍵：失敗（InvalidTag）
1ビット書き換え：失敗（InvalidTag）
違うナンス：失敗（InvalidTag）
途中で切れた暗号文：失敗（InvalidTag）
```

`try` と `except` は、教材1 第1部 第13回「エラーの読み方と直し方」で見た、エラーが起きても止まらずに処理を続ける書き方です。

先ほどの XOR の暗号では、書き換えられても気づけませんでしたが、AES-GCM では、**鍵が合わない・書き換えられた・欠けた**、どの場合も、復号が失敗します。教材10 第9回「ハッシュで改ざんを見つける」で、ハッシュが合わなければ「変わった」と分かったのと、同じ考え方を、暗号が自分で持っているわけです。

### 付属情報（AAD）も守れる

暗号化したいわけではないが、**書き換えられたくない**情報（たとえば、「誰宛てか」「何番目のメッセージか」）があるときは、3つめの引数に、**付属情報**（AAD）として渡します。AAD は暗号化されず、そのまま読めますが、認証タグの計算に含まれるので、書き換えると復号が失敗します。

```python
nonce2 = os.urandom(12)
header = b"to=hanako;no=1"                               # 隠さないが、書き換えられたくない情報
encrypted2 = aesgcm.encrypt(nonce2, "transfer 1000 yen".encode("utf-8"), header)

try_decrypt("付属情報がそのまま", aesgcm, nonce2, encrypted2, header)
try_decrypt("付属情報を書き換え", aesgcm, nonce2, encrypted2, b"to=taro;no=1")
```

```text
付属情報がそのまま：成功 → transfer 1000 yen
付属情報を書き換え：失敗（InvalidTag）
```

### ナンスを使い回すと、どうなるか

さきほどの XOR の暗号で見た「鍵の使い回しの失敗」は、AES-GCM でも、**ナンスを使い回す**と、形を変えて起こります。GCM は、中でナンスと鍵から作った「鍵の流れ」を平文に XOR して暗号化しているので、同じ鍵とナンスを2回使うと、同じ流れで XOR してしまうからです。

```python
reused_nonce = os.urandom(12)
m1 = "pay 1000 yen to hanako".encode("utf-8")
m2 = "meet at the library 5pm".encode("utf-8")[:len(m1)]

c1 = aesgcm.encrypt(reused_nonce, m1, None)
c2 = aesgcm.encrypt(reused_nonce, m2, None)       # ナンスを使い回した（してはいけない）

# 最後の16バイトは認証タグなので外して、暗号文の本体どうしを XOR する
body1, body2 = c1[:-16], c2[:-16]
print("暗号文1 ^ 暗号文2 == 文章1 ^ 文章2 :", xor_bytes(body1, body2) == xor_bytes(m1, m2))
print("鍵を知らずに取り出した文章2:", xor_bytes(xor_bytes(body1, body2), m1).decode("utf-8"))
```

```text
暗号文1 ^ 暗号文2 == 文章1 ^ 文章2 : True
鍵を知らずに取り出した文章2: meet at the library 5p
```

鍵を知らないまま、文章2が読めました。

GCM では、困ることがもう1つあります。同じナンスで作った2つの暗号文とタグから、改ざんの検出に使っている秘密の値（認証用の鍵）を、計算で割り出せることが知られています。そうなると、攻撃者は、鍵を知らないまま、**正しいタグの付いた偽の暗号文**を作れてしまいます（ここでは試しません）。ナンスの使い回しは、「隠す」働きと「改ざんを見つける」働きの、両方を壊すのです。

AES そのものは破られていませんが、**使い方を間違えると、安全が崩れます**。ですから、ナンスは、毎回、新しく `os.urandom(12)` で作ります（GCM のナンスは12バイトあるので、でたらめに作って重なる確率は、ふつうの使い方では十分に小さいです。ただし、1つの鍵で、非常に多くの回数を暗号化するときは、鍵を取り替えます）。

## もっと簡単に：Fernet

AES-GCM の「ナンスを作って、いっしょに持ち歩いて……」が面倒なら、`cryptography` には、**Fernet**（フェルネット）という、もっと簡単な道具もあります。ナンスに当たる値（IV）は Fernet が毎回作って暗号文に入れるので、自分で扱わなくてよく、暗号化した日時も入ります。内部では、AES（鍵の長さ128ビット、CBC というモード）で隠し、HMAC-SHA256（教材10 第9回で見た HMAC）で改ざんを見つける、という組み合わせを使っています。

```python
from cryptography.fernet import Fernet, InvalidToken

fernet_key = Fernet.generate_key()          # 鍵を作る（32バイト＝HMAC 用16＋暗号用16 を、文字の形にしたもの）
f = Fernet(fernet_key)

token = f.encrypt("meet at the library at noon".encode("utf-8"))      # 暗号文（トークンとよびます）
print("復号:", f.decrypt(token).decode("utf-8"))

broken = bytearray(token)
broken[20] = ord("A") if broken[20] != ord("A") else ord("B")         # 1文字だけ書き換える
try:
    f.decrypt(bytes(broken))
except InvalidToken:
    print("書き換えると、復号に失敗します（InvalidToken）")
```

```text
復号: meet at the library at noon
書き換えると、復号に失敗します（InvalidToken）
```

鍵とナンスの扱いを間違えにくいので、「まず簡単に使いたい」ときは Fernet が向いています。細かい指定が要る場面や、ほかのシステムと暗号文をやり取りする場面では、AES-GCM のような、より基本の形を使います。

どちらも、**自分で暗号の手順を組み立てない**ことが大事です。この回の前半で書いた暗号（シーザー暗号・換字暗号・XOR）は、仕組みを理解するための練習用です。

## ECB モードと、ペンギンの模様

AES は、データを**16バイトずつのブロック**に区切って暗号化します。区切ったブロックを、どうつなげるかを決めたものが**モード**で、GCM もその1つです。ところが、いちばん単純なモード、**ECB**（イーシービー）は、**同じ16バイトの平文のかたまりが、いつも同じ暗号文のかたまりになる**ので、同じものがたくさん並ぶデータでは、模様が残ってしまいます。画像で確かめてみましょう。

まず、白黒の簡単な絵（ペンギン風の形）を、数字の並びとして作ります。1つのピクセルを1バイトで表すので、横に並んだ16ピクセルが、ちょうど1ブロックになります。

```python
import numpy as np
import matplotlib.pyplot as plt

size = 192
yy, xx = np.mgrid[0:size, 0:size]          # 各ピクセルの縦・横の座標

def ellipse(cx, cy, rx, ry):
    # 中心 (cx, cy)、横の半径 rx、縦の半径 ry の楕円の中が True の配列
    return ((xx - cx) / rx) ** 2 + ((yy - cy) / ry) ** 2 <= 1

picture = np.full((size, size), 255, dtype=np.uint8)      # まず全体を白（255）にする
picture[ellipse(96, 112, 56, 76)] = 30                    # 体（黒っぽい）
picture[ellipse(96, 128, 36, 52)] = 255                   # おなか（白）
picture[ellipse(96, 44, 28, 28)] = 30                     # 頭
picture[ellipse(108, 50, 14, 5)] = 150                    # くちばし（灰色）
picture[ellipse(88, 40, 4, 4)] = 255                      # 目

plt.figure(figsize=(3, 3))
plt.imshow(picture, cmap="gray", vmin=0, vmax=255)
plt.axis("off")
plt.title("original")
plt.show()
```

この絵を、同じ AES の鍵で、**ECB** と **GCM** の2通りで暗号化して、結果を、また絵として表示します。暗号文は、ただの数字の並びですが、「ピクセルの明るさ」だと思って並べ直すと、どう見えるかを見られます。

```python
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

pixels = picture.tobytes()                                   # 192×192 = 36864 バイト（16 の倍数）
demo_key = os.urandom(32)

# ECB：ブロックごとに、同じ鍵で別々に暗号化する（デモ用。本番では使わない）
ecb = Cipher(algorithms.AES(demo_key), modes.ECB()).encryptor()
ecb_bytes = ecb.update(pixels) + ecb.finalize()

# GCM：ナンスを使って暗号化する（最後の16バイトは認証タグなので外す）
gcm_bytes = AESGCM(demo_key).encrypt(os.urandom(12), pixels, None)[:-16]

fig, axes = plt.subplots(1, 3, figsize=(9, 3))
shown = [("original", picture),
         ("AES-ECB", np.frombuffer(ecb_bytes, dtype=np.uint8).reshape(size, size)),
         ("AES-GCM", np.frombuffer(gcm_bytes, dtype=np.uint8).reshape(size, size))]
for ax, (title, image) in zip(axes, shown):
    ax.imshow(image, cmap="gray", vmin=0, vmax=255)
    ax.set_title(title)
    ax.axis("off")
plt.show()
```

ECB の絵は、明るさこそでたらめですが、同じ色が続く部分（白い背景など）が縦じまの繰り返しになり、**ペンギンの輪郭が、そのまま見えます**。同じ色が続く部分は、同じ16バイトのかたまりの繰り返しなので、暗号文も、同じかたまりの繰り返しになるからです。GCM の絵は、全体が砂嵐のようで、元の形のヒントがまったくありません。

鍵を知らなくても、「どこかに同じ並びがある」ことが分かる暗号は、安全とは言えません。この実験は、**同じ AES でも、使い方（モード）次第で、安全さが大きく変わる**ことを示しています。ですから、**認証つきのモード（GCM）か Fernet を使い、ECB は使わない**のが決まりです。

## 共通鍵暗号の弱点：鍵をどう渡すか

AES-GCM は、強い暗号です。鍵が分からなければ、現実の計算では破れません。それでも、共通鍵暗号には、避けられない弱点があります。

- **鍵を、どうやって相手に渡すか**：送る人と受け取る人が、同じ鍵を持つ必要があります。その鍵を、盗み見られる道で送ってしまったら、暗号は意味がありません。「鍵を安全に渡す方法」がなければ、最初の一歩が踏み出せません
- **相手の数だけ、鍵が要る**：n 人が、誰とでも秘密のやり取りをしたいなら、「2人の組」の数だけ、別々の鍵が要ります。人数の2乗に近い速さで増えます
- **誰が作ったかを、第三者に示せない**：鍵を2人が持っているので、暗号文（や HMAC の tag）を作れるのは、どちらでも同じです（教材10 第9回「ハッシュで改ざんを見つける」の HMAC の節で見たのと同じ限りです）

ウェブサイトを開くたびに、見ず知らずのサーバーと、どうやって安全に鍵を決めているのでしょうか。その答えが、**公開鍵暗号**です。暗号化に使う鍵（公開鍵）は誰に見せてもよく、復号に使う鍵（秘密鍵）は自分だけが持つ、という仕組みです。鍵を、盗み見られうる道で相手に渡さなくても、安全にやり取りを始められます。実際の HTTPS では、公開鍵の仕組みを使って、その場かぎりの共通鍵を2人で決め、そのあとのたくさんのデータは、AES-GCM などの共通鍵暗号で暗号化します（共通鍵暗号のほうが、ずっと速いからです）。次の第11回「暗号の仕組み2：公開鍵と電子署名」で、動かして確かめます。

## 実例：パスフレーズで守る、小さなメモ

最後に、ここまでの部品を組み合わせて、**パスフレーズ**（パスワードより長い、文章のような合言葉）でメモを暗号化・復号する小さな仕組みを作ります。

- 鍵は、パスフレーズから、`hashlib.scrypt`（わざと遅いハッシュ。教材10 第9回「ハッシュで改ざんを見つける」）で作ります（パスフレーズそのままは、鍵の長さと形が合わないうえ、総当たりに弱いからです）
- そのとき、毎回違う**ソルト**を使います
- 暗号化は AES-GCM で、ソルトとナンスは、暗号文の頭にくっつけて、ひとまとまりのデータにします

```python
import hashlib

def key_from_passphrase(passphrase, salt):
    # パスフレーズとソルトから、32バイトの鍵を作る（遅いハッシュ）
    return hashlib.scrypt(passphrase.encode("utf-8"), salt=salt, n=2**14, r=8, p=1, dklen=32)

def lock_memo(passphrase, text):
    # ソルト(16) + ナンス(12) + 暗号文 を、ひとつのバイト列にして返す
    salt = os.urandom(16)
    nonce = os.urandom(12)
    box = AESGCM(key_from_passphrase(passphrase, salt)).encrypt(nonce, text.encode("utf-8"), None)
    return salt + nonce + box

def unlock_memo(passphrase, data):
    # lock_memo で作ったデータを、パスフレーズで開く。違えば InvalidTag
    salt, nonce, box = data[:16], data[16:28], data[28:]
    return AESGCM(key_from_passphrase(passphrase, salt)).decrypt(nonce, box, None).decode("utf-8")

passphrase = "blue-river-and-seven-lamps"       # 練習用のダミー。本物は使わない
locked = lock_memo(passphrase, "メモ：次の面談は水曜日の3限")
print("できたデータの長さ:", len(locked), "バイト")
print("開く:", unlock_memo(passphrase, locked))

try:
    unlock_memo("blue-river-and-six-lamps", locked)       # 1語だけ違うパスフレーズ
except InvalidTag:
    print("違うパスフレーズでは開けません")

# 同じメモ・同じパスフレーズでも、毎回、ソルトとナンスが違うので、別のデータになる
print("毎回違うか:", lock_memo(passphrase, "メモ：次の面談は水曜日の3限") != locked)
```

```text
できたデータの長さ: 84 バイト
開く: メモ：次の面談は水曜日の3限
違うパスフレーズでは開けません
毎回違うか: True
```

文字列は、日本語でも、`encode("utf-8")` でバイトにすれば、暗号化できます。復号のあとは、`decode("utf-8")` で文字に戻します。

この実例には、実際の道具にも共通する考え方が入っています。「パスフレーズ → 遅いハッシュ → 鍵 → 認証つき暗号」の流れで、パスフレーズが長いほど、総当たりに強くなります。ただし、これはあくまで、仕組みを学ぶための練習用です。**実際の秘密を守るときは、定評のある、既存の道具**（パスワード管理ソフト、ディスクやファイルの暗号化機能など）を使ってください。

## 例題

### 問1（コードを少し変える）

シーザー暗号の `caesar` を使って、`"see you at the station"` を、ずらす数 `7` で暗号化し、その暗号文を、**総当たり**で破って、元の文章が出てくる行を見つけてください（25行を表示して、目で探します）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。Python の `caesar(text, shift)` という関数を使って、ずらす数を 1 から 25 まで変えながら、全部表示するには、どう書けばよいですか。」

### 問2（コードを少し変える）

XOR の暗号の「改ざん」の節の攻撃を変えて、`"pay 1000 yen to hanako"` の **宛先** `hanako` の `h` を `t` に変えて、`"tanako"` に見えるようにしてください。復号した結果を表示します。鍵は `secrets.token_bytes` で作り、攻撃者は鍵を使わないこと（暗号文だけを書き換えること）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。Python のバイト列 `b"pay 1000 yen to hanako"` の中で、`hanako` が先頭から何バイト目に始まるかを調べるには、どう書けばよいですか。」

### 問3（自分で書く）

AES-GCM で、あなたの好きな短い文章を暗号化する関数 `encrypt_text(aesgcm, text)` と、復号する関数 `decrypt_text(aesgcm, data)` を書いてください。`encrypt_text` は、ナンス（12バイト）を毎回新しく作って、**ナンス + 暗号文**をひとつのバイト列にして返します。`decrypt_text` は、その先頭12バイトをナンスとして取り出して復号し、文字列を返します。次の `box` で試して、(a) 元の文章に戻ること、(b) 同じ文章を2回暗号化すると、結果が違うことを確かめてください。

```python
box = AESGCM(AESGCM.generate_key(bit_length=256))
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。Python の bytes を、先頭の12バイトと、残りに分けるには、どう書けばよいですか。（スライスを使うのだと思います）」

### 問4（自分で書く）

問3の `encrypt_text` で作ったデータの、**ちょうど最後の1バイト**を書き換えて（`^ 1` で XOR する）、`decrypt_text` で復号してください。復号が失敗することを、`try` と `except InvalidTag` で受けて、「改ざんを見つけた」と表示します。続けて、書き換えなかったデータは、復号できることも示してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。bytes は書き換えられないので、`bytearray` に直してから、最後の要素を書き換えるには、どう書けばよいですか。」

## この回のポイント

- 暗号の安全さは、手順を隠すことではなく、**鍵を秘密にすること**で守る。昔の暗号（シーザー暗号は総当たり、換字暗号は頻度分析）は、鍵の数や文字のくせから破れる。**自作の暗号は、本番で使わない**
- XOR で、鍵が「文章と同じ長さ・でたらめ・1回だけ」なら破れない（ワンタイムパッド）が、**鍵を使い回すと破れる**。ただ隠すだけの暗号は、改ざんされても気づけない
- いまの共通鍵暗号は AES。`cryptography` の **AES-GCM** か **Fernet** のように、**認証つき**で使う。ナンスは同じ鍵で使い回さず、毎回新しく作る（秘密にはしなくてよい）。鍵が違う・改ざんされると、復号が失敗する。ECB は模様が残るので使わない
- 共通鍵暗号の弱点は、**鍵をどう安全に渡すか**。その答えが公開鍵暗号で、次の第11回「暗号の仕組み2：公開鍵と電子署名」で見る

## 解答

### 問1の解答

```python
secret7 = caesar("see you at the station", 7)
print("暗号文:", secret7)
for shift in range(1, 26):
    print(f"{shift:2d}: {caesar(secret7, -shift)}")
```

```text
暗号文: zll fvb ha aol zahapvu
 1: ykk eua gz znk yzgzout
 2: xjj dtz fy ymj xyfynts
 3: wii csy ex xli wxexmsr
 4: vhh brx dw wkh vwdwlrq
 5: ugg aqw cv vjg uvcvkqp
 6: tff zpv bu uif tubujpo
 7: see you at the station
 8: rdd xnt zs sgd rszshnm
 9: qcc wms yr rfc qryrgml
10: pbb vlr xq qeb pqxqflk
11: oaa ukq wp pda opwpekj
12: nzz tjp vo ocz novodji
13: myy sio un nby mnuncih
14: lxx rhn tm max lmtmbhg
15: kww qgm sl lzw klslagf
16: jvv pfl rk kyv jkrkzfe
17: iuu oek qj jxu ijqjyed
18: htt ndj pi iwt hipixdc
19: gss mci oh hvs ghohwcb
20: frr lbh ng gur fgngvba
21: eqq kag mf ftq efmfuaz
22: dpp jzf le esp deletzy
23: coo iye kd dro cdkdsyx
24: bnn hxd jc cqn bcjcrxw
25: amm gwc ib bpm abibqwv
```

7 のところで、`see you at the station` が出てきます。鍵が7だったので、逆向きに7ずらしたときに元に戻ります。25通りしかないので、すぐに見つかります。

### 問2の解答

```python
message = "pay 1000 yen to hanako".encode("utf-8")
key = secrets.token_bytes(len(message))
encrypted = bytearray(xor_bytes(message, key))

position = message.index(b"hanako")                 # 「hanako」の先頭の位置（h の位置）
encrypted[position] ^= ord("h") ^ ord("t")           # 鍵は使わずに、暗号文だけ書き換える

print(xor_bytes(bytes(encrypted), key).decode("utf-8"))
```

```text
pay 1000 yen to tanako
```

宛先が `tanako` になりました。攻撃者は、`h` が先頭から何バイト目にあるかを知っていれば、鍵なしで書き換えられます。

### 問3の解答

```python
def encrypt_text(aesgcm, text):
    nonce = os.urandom(12)
    return nonce + aesgcm.encrypt(nonce, text.encode("utf-8"), None)

def decrypt_text(aesgcm, data):
    nonce, body = data[:12], data[12:]
    return aesgcm.decrypt(nonce, body, None).decode("utf-8")

data1 = encrypt_text(box, "see you at the station")
data2 = encrypt_text(box, "see you at the station")
print("復号:", decrypt_text(box, data1))
print("同じ文章でも結果が同じか:", data1 == data2)
```

```text
復号: see you at the station
同じ文章でも結果が同じか: False
```

ナンスをデータの先頭にくっつけておけば、復号する側が、そこから取り出せます（ナンスは秘密でなくてよいので、そのまま置けます）。

### 問4の解答

```python
def check_data(data):
    try:
        print("復号できた:", decrypt_text(box, data))
    except InvalidTag:
        print("改ざんを見つけた（復号に失敗）")

broken = bytearray(data1)
broken[-1] ^= 1                    # 最後の1バイト（認証タグの最後）を書き換える

check_data(bytes(broken))
check_data(data1)
```

```text
改ざんを見つけた（復号に失敗）
復号できた: see you at the station
```

最後の1バイトは、認証タグの一部です。タグが合わなくなるので、復号は失敗します。書き換えていないデータは、そのまま復号できます。

次の回：第11回「暗号の仕組み2：公開鍵と電子署名」
