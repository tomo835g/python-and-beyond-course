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

# 教材2「Python の使い道」第4回　暗号

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/2_uses/04_cipher.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 文字を数に直す `ord` と、数を文字に戻す `chr` を使って、シーザー暗号で文章を暗号にし、元に戻せる
- 鍵が分からなくても、全部の鍵を試す方法と、文字の出る回数（頻度）を数える方法で、暗号を破れる
- 換字式暗号、ヴィジュネル暗号、ひらがなの暗号、XOR、ハッシュを試し、「自分で作った暗号は本物の安全には使えない」理由が言える

## 先に済ませておく回

- 教材2 第1回「この教材での AI の使い方」
- 教材2 第2回「じゃんけん・おみくじ」
- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」

## この回で作るもの

暗号は、「決まりを知っている人だけが読める」ように、文章を別の文字の並びに変えることです。変える決まりを**鍵**（かぎ）、元の文章を**平文**（ひらぶん）、変えたあとの文章を**暗号文**といいます。

この回では、2000 年以上前から使われているといわれる**シーザー暗号**から始めて、次の順に進みます。

1. 文字と数の行き来（`ord` と `chr`）、シーザー暗号の暗号化と復号
2. 鍵を知らずに破る：全部の鍵を試す、文字の出る回数で当てる
3. 換字式暗号（鍵の数が桁違いに多い暗号）、ヴィジュネル暗号
4. ひらがなの暗号、XOR（現代の暗号につながる考え方）
5. 本物の安全は、どこから来るか。ハッシュ
6. 実例：暗号文を自動で解読する

この回で作る暗号は、遊びと勉強のためのものです。**本物の秘密を守るためには、絶対に使わないでください**（最後の「本物の安全」の節で理由を書きます）。

## 文字を数に直す：ord と chr

コンピューターの中では、文字は番号で表されています。`ord("a")` は、文字 `"a"` の番号を返します。`chr(97)` は、番号 97 の文字を返します。`ord` と `chr` は、逆の働きをする、Python に最初から入っている関数です（教材1 第1部 第8回「関数」の `len` と同じで、`import` なしで使えます）。

```python
print(ord("a"))
print(ord("b"))
print(ord("z"))
print(chr(97))
print(chr(ord("a") + 1))   # a の次の文字
```

英小文字は、`a` が 97、`b` が 98、…、`z` が 122 と、**アルファベット順に連続した番号**が付いています。そこで、`ord(文字) - ord("a")` とすると、`a` を 0、`b` を 1、…、`z` を 25 とする番号が作れます。

### やってみよう

`ord("A")`（大文字）、`ord("0")`（数字）、`ord("あ")`（ひらがな）を `print` して、番号を調べましょう。`chr(12354)` は何の文字でしょうか。

## シーザー暗号

シーザー暗号は、文章の文字を、アルファベットの順で**決まった数だけずらす**暗号です。たとえば 3 つずらすと、`a` は `d`、`b` は `e` になります。`z` の次は `a` に戻って（ぐるっと回って）、`x` は `a`、`y` は `b`、`z` は `c` になります。ずらす数が、この暗号の鍵です。

「ぐるっと回る」は、割り算の余り `%` で作れます（教材1 第1部 第3回「変数と型」）。0 から 25 の番号に、ずらす数を足して、26 で割った余りを取ると、いつも 0 から 25 に収まります。

```python
print((25 + 3) % 26)   # z (25) を 3 つずらす → 2 (c)
print((0 + 3) % 26)    # a (0) を 3 つずらす → 3 (d)
```

1 文字をずらす関数を作ります。小文字の英字だけをずらして、それ以外（空白、`.`、数字、日本語など）は、そのまま返します。

```python
def shift_char(ch, key):
    # 小文字の英字なら key 個ずらす。それ以外はそのまま返す
    if "a" <= ch <= "z":
        number = ord(ch) - ord("a")        # a を 0 とする番号
        number = (number + key) % 26       # ずらして、26 で回す
        return chr(number + ord("a"))      # 文字に戻す
    return ch

print(shift_char("a", 3))
print(shift_char("z", 3))
print(shift_char(" ", 3))
print(shift_char("!", 3))
```

`"a" <= ch <= "z"` は、「`ch` が `a` から `z` の間にある」という意味です（文字も、番号の順で比べられます）。

文章全体は、1 文字ずつ `shift_char` に通して、結果の文字をつなげていきます。文字列の `+` は、文字をつなげます。

```python
def caesar_encrypt(text, key):
    result = ""
    for ch in text:   # 文字を 1 つずつ取り出す
        result = result + shift_char(ch, key)
    return result

plain = "hello, world. python is fun!"
cipher = caesar_encrypt(plain, 3)
print(cipher)
```

`for ch in text` は、文字列から文字を 1 つずつ取り出して繰り返します（教材1 第1部 第7回「繰り返し」）。空白や `,` `.` `!` は、そのまま残っていることを確かめましょう。

### 復号（暗号を元に戻す）

暗号を元に戻すことを**復号**（ふくごう）といいます。3 つ進めたなら、3 つ戻せば元に戻ります。「3 戻す」は「23 進める」と同じです（26 進めると 1 周して元に戻るため）。`key` を `-key` にすれば、`%` が自動で正しく回してくれます（Python の `%` は、割られる数が負でも、26 で割った余りを 0 から 25 の値で返します。たとえば `(0 - 3) % 26` は `23` です）。

```python
def caesar_decrypt(text, key):
    return caesar_encrypt(text, -key)   # 逆向きにずらす

print(caesar_decrypt(cipher, 3))
print(caesar_decrypt(cipher, 4))   # 鍵が違うと、読めない文章になる
```

### やってみよう

自分の好きな英語の文（小文字）を、鍵 `7` で暗号にして、`caesar_decrypt` で元に戻してください。鍵に `26` を使うと、暗号文はどうなるでしょうか。理由も考えてみましょう。

## 鍵を知らずに破る（1）：全部の鍵を試す

シーザー暗号の鍵は、`0` から `25` の 26 通りしかありません（`26` 以上は、1 周して同じになります）。そこで、**全部の鍵で復号してみて、読める文章を探す**だけで、破れてしまいます。これを**総当たり**（そうあたり）攻撃といいます。

```python
secret = "wkh vhfuhw sdvvzrug lv rshq vhvdph"

for key in range(26):
    print(key, caesar_decrypt(secret, key))
```

26 行のうち、1 行だけ、読める英語の文があります。鍵はいくつだったでしょうか。人の目で探せましたが、26 通りなら、コンピューターには一瞬です。

## 鍵を知らずに破る（2）：文字の出る回数で当てる

総当たりで、読める文章を「人の目」で選ぶのは、文章が何百通りもあると大変です。そこで、**コンピューターに選ばせる**方法を考えます。

英語の文章では、文字の出る回数に、はっきりした偏りがあります。いちばん多いのは `e`、次に `t`、`a`、`o`…です。シーザー暗号は、文字を 1 対 1 で入れ替えるだけなので、**偏りの形は、そのまま残ります**。たとえば鍵 3 で暗号にすると、いちばん多い文字は、`e` ではなく `h` になるはずです。

### 文字の回数を数える

文字の回数を数えるには、辞書を使います（教材1 第1部 第5回「辞書と集合」）。文字をキー、回数を値にします。

```python
def count_letters(text):
    counts = {}
    for letter in "abcdefghijklmnopqrstuvwxyz":
        counts[letter] = 0                 # 全部の文字を 0 で用意する
    for ch in text:
        if ch in counts:                   # 小文字の英字だけ数える
            counts[ch] = counts[ch] + 1
    return counts

# 練習用の英文（この教材のために書いた短い文章です）
sample = """
the sun was low over the quiet harbor, and the boats rocked gently on the water.
an old sailor sat on a wooden bench, mending a net and humming a slow tune.
children ran along the pier, laughing, while the gulls circled above them.
when the evening bell rang, the town grew calm, and the lights came on one by one.
nobody was in a hurry, because the night was long and the sea was kind.
"""

counts = count_letters(sample)
print(counts)
```

見やすいように、多い順に並べて、上位 6 つを表示します。`counts.items()` は、辞書の（キー, 値）の組を取り出します。`sorted` の `key=` で、並べ替えの基準を指定します。ここでは、組の 2 番目（回数）で並べるために、短い関数 `get_count` を渡します（`reverse=True` は多い順です。`sorted` と `reverse=True` は 教材1 第1部 第4回「リストとタプル」、`key=` に関数を渡す書き方は 教材1 第1部 第8回「関数」で習いました）。

```python
def get_count(pair):
    return pair[1]   # (文字, 回数) の、回数のほう

ranking = sorted(counts.items(), key=get_count, reverse=True)
for letter, n in ranking[:6]:
    print(letter, n)
```

`e`、`n`、`a`、`h`、`t`、`o` が上位に並びます。一般的な英語の順（`e`、`t`、`a`、`o`、…）とは少し違いますが、`e` がいちばん多いことは同じです。短い文章でも、偏りは見えます。

### 暗号文でも偏りは残る

同じ文章を、鍵 5 で暗号にして、数えてみます。

```python
cipher_sample = caesar_encrypt(sample, 5)
ranking2 = sorted(count_letters(cipher_sample).items(), key=get_count, reverse=True)
for letter, n in ranking2[:6]:
    print(letter, n)
```

上位に並ぶ文字が、`e` → `j`、`t` → `y`、`a` → `f` のように、**5 つずつずれて**います。鍵を知らなくても、いちばん多い文字が `e` だと仮定すれば、鍵が分かります。

### 「英語らしさ」を点数にする

「いちばん多い文字が `e`」だけに頼ると、短い文章では外れます。そこで、全部の文字を使って、「どれだけ英語らしくないか」を点数にします。

一般的な英語の文章での、各文字の割合（パーセント）を、辞書に入れます。英語の文字の頻度を調べた資料でよく使われる、おおよその値です（資料によって少しずつ違います）。

```python
english_percent = {
    "a": 8.2, "b": 1.5, "c": 2.8, "d": 4.3, "e": 12.7, "f": 2.2, "g": 2.0,
    "h": 6.1, "i": 7.0, "j": 0.15, "k": 0.77, "l": 4.0, "m": 2.4, "n": 6.7,
    "o": 7.5, "p": 1.9, "q": 0.1, "r": 6.0, "s": 6.3, "t": 9.1, "u": 2.8,
    "v": 1.0, "w": 2.4, "x": 0.15, "y": 2.0, "z": 0.07,
}
```

点数の付け方は、次のとおりです（統計の「カイ二乗」という考え方に近い形です）。文字ごとに、

1. その文字が、英語なら**だいたい何回出るはずか**（期待の回数 = 文章の文字数 × 割合 ÷ 100）を出す
2. 実際に出た回数と期待の回数の**差**を 2 乗する（2 乗で、多いずれも少ないずれも、正の数になる）
3. 期待の回数で割る（もともと多く出る文字の、少しのずれを、軽く見るため）

これを全部の文字で足したものが**点数**です。**小さいほど、英語の偏りに近い**ことになります。

```python
def english_score(text):
    counts = count_letters(text)
    total = 0
    for letter in counts:
        total = total + counts[letter]        # 英字の合計の数
    score = 0
    for letter in counts:
        expected = total * english_percent[letter] / 100   # 期待の回数
        diff = counts[letter] - expected
        score = score + diff * diff / expected
    return score

print(english_score(sample))          # 英語の文章：小さい
print(english_score(cipher_sample))   # 暗号文：大きい
```

### 鍵を自動で当てる

全部の鍵で復号して、点数がいちばん小さいものを選びます。

```python
def crack_caesar(cipher):
    best_key = 0
    best_score = None
    for key in range(26):
        candidate = caesar_decrypt(cipher, key)
        score = english_score(candidate)
        if best_score is None or score < best_score:   # 1 回目か、これまでで最小なら、記録する
            best_score = score
            best_key = key
    return best_key

key = crack_caesar(cipher_sample)
print("見つけた鍵：", key)
print(caesar_decrypt(cipher_sample, key)[:60])
```

`best_score is None` は「`best_score` がまだ `None`（何も入っていない、教材1 第1部 第8回「関数」）か」を調べる書き方で、1 回目の鍵の点数を必ず記録するために使っています。

鍵 5 が見つかり、元の文章の最初が読めます。人の目を使わずに、コンピューターが破りました。

### やってみよう

`english_score` に、普通の英文と、`caesar_encrypt(sample, 12)` の暗号文を渡して、点数の違いを見てみましょう。`crack_caesar` に鍵 12 の暗号文を渡すと、`12` と答えるでしょうか。

### シーザー暗号が弱い理由

- 鍵が 26 通りしかないので、全部を試せる
- 1 対 1 の入れ替えなので、文字の出る回数の偏りが、暗号文に残る

どちらか 1 つだけでも、破るには十分です。次に、この 2 つの弱点のうち、「鍵が少ない」ほうを直した暗号を見ます。

## 換字式暗号：鍵の数が桁違いの暗号

シーザー暗号は「全部の文字を同じ数だけずらす」ので鍵が少ないのでした。**文字ごとにばらばらの文字に入れ替える**ようにすると、鍵の数が増えます。これを**換字式**（かえじしき）暗号といいます。鍵は、「アルファベット 26 文字の並べ替え」です。

乱数で並べ替えを作ります（教材1 第1部 第9回「ライブラリを使う」の `random`。種を固定して、毎回同じ鍵にします）。

```python
import random

alphabet = "abcdefghijklmnopqrstuvwxyz"

letters = list(alphabet)   # 文字列を、1 文字ずつのリストにする
random.seed(4)
random.shuffle(letters)    # リストの順番を、ランダムに入れ替える（元のリストを直接書き換える）
key_table = {}             # 元の文字 → 入れ替えた文字
for i in range(26):
    key_table[alphabet[i]] = letters[i]

print(key_table)
```

`random.shuffle` は、リストをトランプのようにシャッフルします。結果の辞書が、鍵です。

```python
def substitute(text, table):
    result = ""
    for ch in text:
        if ch in table:
            result = result + table[ch]
        else:
            result = result + ch
    return result

plain = "hello, world. python is fun!"
cipher = substitute(plain, key_table)
print(cipher)
```

復号するには、辞書の向きを逆にした表（暗号の文字 → 元の文字）を作って、同じ関数を使います。

```python
reverse_table = {}
for plain_letter in key_table:
    reverse_table[key_table[plain_letter]] = plain_letter

print(substitute(cipher, reverse_table))
```

### 鍵は何通りあるか

26 文字の並べ替えの数は、`26 × 25 × 24 × … × 1`、つまり 26 の**階乗**（かいじょう、`26!`）です。`math` ライブラリの `factorial` で計算できます。

```python
import math

n_keys = math.factorial(26)
print(n_keys)
print(f"{n_keys:.2e}")   # 指数の形で表示
print("シーザー暗号の鍵：", 26)
```

約 4.03 × 10 の 26 乗（27 桁の数）です。1 秒に 10 億（10 の 9 乗）通り試せるコンピューターがあるとすると、全部を試すには、4.03 × 10 の 26 乗 ÷ 10 の 9 乗 = 約 4 × 10 の 17 乗 秒かかります。1 年は約 3.2 × 10 の 7 乗 秒なので、約 1.3 × 10 の 10 乗 年、つまり約 130 億年（宇宙の年齢、約 138 億年に近い長さ）です。**総当たりでは、現実には破れません**。

### それでも破れる：文字の出る回数が残る

鍵が多くても、「1 つの文字は、いつも同じ文字に入れ替わる」ことは変わりません。長めの文章で、暗号文の文字の出る回数を数えてみます。

```python
sample_cipher = substitute(sample, key_table)

print("元の文章の上位：")
for letter, n in sorted(count_letters(sample).items(), key=get_count, reverse=True)[:5]:
    print(" ", letter, n)

print("暗号文の上位：")
for letter, n in sorted(count_letters(sample_cipher).items(), key=get_count, reverse=True)[:5]:
    print(" ", letter, n)
```

元の文章の上位の文字と、暗号文の上位の文字は、**入れ替わっていますが、回数は同じ並び**です。暗号文でいちばん多い文字は、元の文章の `e` かもしれません。2 番目は `t` か `a` か…と、**偏りを手がかりに、1 文字ずつ当てていく**と、鍵が分かります。パズルのような作業で、新聞や雑誌の暗号パズル（英語ではクリプトグラム）も、この方法で解きます。この回では、ここまでの「味見」にとどめます（このあとの実例では、シーザー暗号を自動で破ります）。

## ヴィジュネル暗号：鍵を変えながらずらす

偏りを消す工夫として、**文字ごとにずらす数を変える**暗号があります。鍵に単語（たとえば `"key"`）を使い、1 文字目は `k`（10 ずらす）、2 文字目は `e`（4 ずらす）、3 文字目は `y`（24 ずらす）、4 文字目はまた `k`…と、鍵の文字を順に使います。これを**ヴィジュネル暗号**といいます。

```python
def vigenere(text, keyword, direction=1):
    # direction=1 で暗号化、direction=-1 で復号
    result = ""
    i = 0   # 鍵の何文字目を使うか
    for ch in text:
        if "a" <= ch <= "z":
            shift = ord(keyword[i % len(keyword)]) - ord("a")   # 鍵の文字を数にする
            result = result + shift_char(ch, shift * direction)
            i = i + 1       # 英字のときだけ、鍵を 1 つ進める
        else:
            result = result + ch
    return result

plain = "attack at dawn"
cipher = vigenere(plain, "key")
print(cipher)
print(vigenere(cipher, "key", -1))
```

`direction=1` は、引数の初期値です（教材1 第1部 第8回「関数」）。同じ文字が、場所によって違う文字になることを、`e` を並べて見てみましょう。

```python
print(vigenere("eeeeeeeee", "key"))
```

`e` を並べても、`o`、`i`、`c`、`o`、`i`、`c`、…と、鍵の長さの周期で変わります。単純な頻度の偏りは見えにくくなります。この暗号は、長い間「解読できない暗号」と呼ばれましたが、**鍵の長さを見つけて、シーザー暗号のいくつかに分ける**方法で、19 世紀に破られました。やはり、頻度の偏りが手がかりです。

## ひらがなの暗号（遊び）

日本語でも作ってみます。英語の `a`〜`z` の代わりに、ひらがなの**五十音の並び**を使って、ずらします。

ひらがなの文字コードを使って `ord` と `chr` で同じことをするのは、ややこしくなります。`あ`〜`ん` の番号の間には、小さい文字（`ぁ` `ゃ` `っ` など）や、濁点つきの文字（`が` `ぱ` など）が、全部入っていて、ずらすと変な文字に当たってしまうためです。そこで、ずらす文字だけを並べた**表**（文字列）を作り、その中での位置でずらします。

```python
kana = "あいうえおかきくけこさしすせそたちつてとなにぬねのはひふへほまみむめもやゆよらりるれろわをん"
print(len(kana))
```

「あ」から「ん」までの、濁点の付かない基本の 46 文字です（`ゐ` `ゑ` は入れていません）。これ以外の文字（濁点つきの文字、小さい文字、漢字、記号、空白）は、そのまま残します。位置を調べる `.index(文字)` は、文字列の中で、その文字が何番目にあるかを返します（0 から数えます）。

```python
def shift_kana(ch, key):
    if ch in kana:                       # 表の中の文字だけずらす
        position = kana.index(ch)        # 表の何番目か
        position = (position + key) % len(kana)   # 46 で回す
        return kana[position]
    return ch

def kana_encrypt(text, key):
    result = ""
    for ch in text:
        result = result + shift_kana(ch, key)
    return result

message = "ひらがなのあんごうで、おともだちとあそぼう。"
secret = kana_encrypt(message, 3)
print(secret)
print(kana_encrypt(secret, -3))
```

`ひ` は 3 つ後ろの `ほ` になり、`、` や `。` と、濁点つきの `ご` `ぼ` は変わりません。復号は、`-3`（逆向き）です。`ご` `ぼ` のような文字も変えたいときは、表を作り直す必要があります（`が` のような文字も表に入れる、または、濁点を外してから変えて、あとで戻す、など）。腕試しに挑戦してみてください（この回の例題には入れていません）。

### やってみよう

`kana_encrypt(message, 1)` と、`kana_encrypt(message, 46)` を比べましょう。`46` で何が起きるか、理由も考えてみてください。

## XOR：現代の暗号につながる考え方

ここからは、現代のコンピューターの暗号につながる話です。文章を、数（**バイト**）の並びとして扱います。バイトは、0 から 255 の整数 1 つぶんの情報です。文字列の `.encode("utf-8")` で、文字列をバイトの並び（`bytes`）に変えられます。

```python
data = "Hi!".encode("utf-8")
print(data)
for b in data:        # bytes から取り出すと、整数になる
    print(b)
```

`H`、`i`、`!` が、72、105、33 の 3 つの数になりました（英数字は、`ord` と同じ番号です）。

次に、**XOR**（エックスオア、排他的論理和）という計算を使います。Python では `^` と書きます。2 つの数を 2 進数（0 と 1 だけの数）にして、桁ごとに「違えば 1、同じなら 0」とする計算です。

```python
print(5 ^ 3)       # 2 進数で 101 と 011 → 110 (6)
print(bin(5), bin(3), bin(5 ^ 3))   # 2 進数の見た目
```

XOR には、大事な性質があります。**同じ数で 2 回 XOR すると、元に戻る**ことです。

```python
x = 72
key = 90
y = x ^ key
print(y)
print(y ^ key)   # もう一度 XOR すると、元の 72
```

暗号化も復号も、同じ計算になります。鍵を `b"key"` のようなバイトの並びにして、1 バイトずつ順に XOR してみます（鍵が短いときは、くり返して使います）。

```python
def xor_bytes(data, key):
    result = []
    for i in range(len(data)):
        result.append(data[i] ^ key[i % len(key)])   # 鍵をくり返して使う
    return bytes(result)   # 整数のリストを、バイトの並びに戻す

data = "Python is fun!".encode("utf-8")
key = b"key"                       # b"…" は、バイトの並びを直接書く書き方
encrypted = xor_bytes(data, key)
print(encrypted.hex())             # バイトを 16 進数で表示（読める文字とは限らないため）
print(xor_bytes(encrypted, key).decode("utf-8"))   # もう一度 XOR して、文字列に戻す
```

`.hex()` は、バイトを 16 進数（0〜9 と a〜f）の文字で表示します。`.decode("utf-8")` は、`.encode` の逆で、バイトを文字列に戻します。日本語も同じ形で扱えます。

```python
text = "こんにちは"
enc = xor_bytes(text.encode("utf-8"), b"secret")
print(enc.hex())
print(xor_bytes(enc, b"secret").decode("utf-8"))
```

実は、この XOR を、「文章と同じ長さ（以上）の、本当にでたらめな（真の乱数で作った）鍵」で、「1 回だけ」使うと、暗号文からは文章の長さ以外の何も分からず、**理論上、破れない**ことが知られています（ワンタイムパッドといいます）。ただし、この条件が 1 つでも欠けると、安全ではなくなります。鍵を 2 回使えば破れますし、鍵が `random` のような予測できる乱数でもいけません。さらに、文章と同じ長さの鍵を、相手に前もって安全に渡す方法が別に必要なので、ふだんの通信には向きません。ここで作った、短い鍵をくり返す XOR は、ヴィジュネル暗号と同じ弱点を持っています。

## 本物の安全は、どこから来るか

ここまでの暗号は、どれも**勉強用のおもちゃ**です。本物の安全のためには、次のことを守ってください。

- **自分で暗号を作って使わない。** 暗号は、世界中の専門家が何年も攻撃して、破れなかったものだけが信用されます。自分で作った暗号は、作った本人が気づかない穴が、ほぼ必ずあります（この回でも、自作の暗号の破り方をいくつも見ました）
- **広く使われ、検証された道具（ライブラリ）を使う。** Python では `cryptography` というライブラリが、よく使われます
- 暗号の安全は「方法を秘密にすること」ではなく、「鍵を秘密にすること」で守る（方法が全部知られても、鍵が分からなければ破れない、というのが現代の考え方です）

`cryptography` の `Fernet` を使うと、たとえば次のように書けます（この回では実行しません。入っていない環境では、`!pip install cryptography` で入れます）。

```text
from cryptography.fernet import Fernet

key = Fernet.generate_key()          # 安全な鍵を作る
f = Fernet(key)
token = f.encrypt("秘密のメモ".encode("utf-8"))
print(f.decrypt(token).decode("utf-8"))
```

鍵の作り方も、暗号の計算も、道具に任せます。この回の暗号と比べて、書く量はむしろ少ないことに注目してください。

## ハッシュ：元に戻せない「指紋」

最後に、暗号と並んでよく使われる**ハッシュ**を、少しだけ見ます。ハッシュは、どんな長さの文章からも、決まった長さの「指紋」のような文字列を作る計算です。

- 同じ文章からは、いつも同じ指紋ができる
- 1 文字でも違うと、まったく違う指紋になる
- 指紋から元の文章を逆算する方法は、知られていない（復号という考え方がありません。調べるには、候補の文章を片っ端からハッシュにして、指紋が一致するか比べるしかありません）

Python の `hashlib` で、SHA-256 というハッシュが使えます（`hashlib` は Python に最初から付いています）。

```python
import hashlib

def sha256_hex(text):
    return hashlib.sha256(text.encode("utf-8")).hexdigest()

print(sha256_hex("password"))
print(sha256_hex("password"))    # 同じ
print(sha256_hex("Password"))    # 1 文字違うだけで、まったく別物
```

ファイルが書き換えられていないかの確認や、ウェブサービスがパスワードを（元の文字列のままではなく）ハッシュにして保存する、といった場面で使われます。ただし、パスワードの保存には、**ただの SHA-256 では足りません**。SHA-256 はとても速く計算できるので、よくあるパスワードを片っ端からハッシュにして比べたり、前もってハッシュを計算しておいた一覧（辞書）と照らし合わせたりすると、すぐ見つけられてしまうためです。実際には、**パスワードごとに違う乱数（ソルト）を混ぜて**（前もって作った一覧を使えなくする）、**わざと計算を遅くした専用のハッシュ**（bcrypt、scrypt、Argon2 など。1 つずつ試すのにも時間がかかるようにする）を使います。ここでも「自分で作らず、検証された道具を使う」が原則です。

### やってみよう

`sha256_hex("hello")` と `sha256_hex("hello!")` を比べましょう。出力の長さを `len` で数えると、入力の長さに関係するでしょうか。長い文章を入れても試してみてください。

## 実例：暗号文を自動で解読する

次の暗号文は、ある英文を、シーザー暗号（鍵は、ここでは書きません）で暗号にしたものです。鍵が分からない状態から、頻度の分析（英語らしさの点数）で、解読してみましょう。

```python
mystery = """esp ecpldfcp td stoopy fyopc esp zwo mctorp yplc esp ctgpc. xppe le esp deletzy hspy esp nwznv dectvpd yzzy, lyo mctyr esp xla htes jzf. epww yz zyp lmzfe estd awly, mpnlfdp esp dpncpe td dlqp zywj hstwp esp qph hsz vyzh te vppa esptc dtwpynp."""

# 1. 文字の出る回数の上位を見る
for letter, n in sorted(count_letters(mystery).items(), key=get_count, reverse=True)[:5]:
    print(letter, n)
```

いちばん多い文字は `p` です。`e` が `p` になったとすると、`e` (4) から `p` (15) で、11 ずれています。点数でも確かめます。

```python
# 2. 英語らしさの点数で、鍵を当てる
found = crack_caesar(mystery)
print("見つけた鍵：", found)
print(caesar_decrypt(mystery, found))
```

鍵 11 が見つかり、英語の文章が読めました。念のため、点数が小さい順に、上位 3 つの鍵も見てみます。

```python
scores = []
for key in range(26):
    scores.append((english_score(caesar_decrypt(mystery, key)), key))
scores.sort()          # (点数, 鍵) の組を、1 番目の点数の小さい順に並べる
for score, key in scores[:3]:
    print(key, round(score, 1))
```

1 位と 2 位の点数の差が大きいほど、「この鍵で間違いない」と言えます。この方法は、文章が短すぎると、当たらないことがあります。`mystery` は、最初の 1 文だけでも鍵 11 が当たりますが、どのくらい短くすると外れるかは、文章によって違います（問4で、自分の文章で試します）。

## 例題

### 問1（コードを少し変える）

`caesar_encrypt` を使って、自分の名前（ローマ字、小文字）と挨拶の文を、鍵 `8` で暗号にしてください。そのあと、`caesar_decrypt` で元に戻して、一致するか確かめます。大文字を使うと、暗号文はどうなるでしょうか。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。ord と chr を使ったシーザー暗号の関数があります。答えは言わずに、大文字も一緒にずらすには、どこを考えればよいか、ヒントを 1 つだけください。」

### 問2（コードを少し変える）

ひらがなの暗号 `kana_encrypt` で、「おはようございます」を鍵 `5` で暗号にし、鍵 `-5` で元に戻してください。濁点のついた文字（`ご`、`ざ`）がどうなるかも、確かめます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。ひらがなの暗号化の関数を、鍵を変えて動かしたいです。答えは言わずに、使い方のヒントを 1 つだけください。」

### 問3（自分で書く）

文字の出る回数が分かる `count_letters` を使って、**文章の中で、いちばん多く出る文字**を返す関数 `most_common_letter(text)` を書いてください。`sample` と `cipher_sample`（鍵 5）で試して、暗号文のいちばん多い文字から、鍵を推測してみます（`e` が、いちばん多い文字になったと仮定すると、鍵は `ord(多い文字) - ord("e")` を 26 で割った余りです）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。辞書に文字と回数が入っていて、いちばん回数が多い文字を取り出したいです。答えは言わずに、辞書の中から最大を探す考え方のヒントを 1 つだけください。」

### 問4（自分で書く）

自分で英文（100 文字以上、小文字）を書いて、鍵 `9` のシーザー暗号にし、`crack_caesar` で自動解読してください。うまく解読できたか確かめます。そのあと、文章を短くしていって、どのくらいの長さから失敗するか、試してみましょう。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。シーザー暗号の暗号文を、文字の頻度で自動解読する関数 crack_caesar があります。答えは言わずに、短い文章で失敗する理由のヒントを 1 つだけください。」

## この回のポイント

- 文字は番号で、`ord` が文字から番号、`chr` が番号から文字。シーザー暗号は、番号をずらして `% 26` で回すだけで作れるが、鍵が 26 通りしかなく、文字の出る回数の偏りも残るので、総当たりでも、頻度の分析でも、すぐ破れる
- 換字式暗号は鍵が 26!（約 4 × 10 の 26 乗）通りあり、総当たりは無理だが、頻度の偏りで破れる。ヴィジュネル暗号や XOR も、鍵を短くくり返すと、同じ種類の弱点が残る
- 本物の安全には、自作の暗号を使わず、`cryptography` のような検証された道具を使う。パスワードの保存にハッシュを使うときも、ソルトと、遅い専用のハッシュを使う

## 解答

### 問1の解答

```python
message = "my name is taro. nice to meet you!"
secret = caesar_encrypt(message, 8)
print(secret)
print(caesar_decrypt(secret, 8))
print(caesar_decrypt(secret, 8) == message)   # 元と一致するか

print(caesar_encrypt("Hello", 8))   # 大文字
```

大文字の `H` は、`shift_char` の `"a" <= ch <= "z"` に当てはまらないので、**ずらされずに、そのまま**残ります（`Hello` の `H` だけが見えたまま）。大文字も扱うなら、`"A" <= ch <= "Z"` の場合の分岐を足して、`ord("A")` を基準にします。

### 問2の解答

```python
secret = kana_encrypt("おはようございます", 5)
print(secret)
print(kana_encrypt(secret, -5))
```

`ご` と `ざ` は、表の中にない（濁点つきの）文字なので、そのまま残ります。暗号文でも、そこだけ元の文字が見えているので、ヒントになってしまいます。表を濁点つきの文字まで広げると、改善できます。

### 問3の解答

```python
def most_common_letter(text):
    counts = count_letters(text)
    best_letter = "a"
    for letter in counts:
        if counts[letter] > counts[best_letter]:
            best_letter = letter
    return best_letter

print(most_common_letter(sample))
top = most_common_letter(cipher_sample)
print(top)
print("推測した鍵：", (ord(top) - ord("e")) % 26)
```

`sample` のいちばん多い文字は `e` です。鍵 5 の暗号文では `j` が多く、`(ord("j") - ord("e")) % 26` で、鍵 5 と推測できます。ただし、この方法は、元の文章でいちばん多い文字が `e` でないと外れます。それで、全部の文字を使う英語らしさの点数のほうが、頑丈です。

### 問4の解答

```python
my_text = ("i like to walk along the river in the morning, because the air is cool "
           "and the town is quiet. after the walk i drink a cup of tea and read a book.")
secret = caesar_encrypt(my_text, 9)
found = crack_caesar(secret)
print(found)
print(caesar_decrypt(secret, found))

# 短くして試す
for length in [80, 40, 20, 10]:
    short = secret[:length]
    print(length, crack_caesar(short))
```

文章が長いうちは、鍵 9 が見つかります。短くなると、文字の出る回数が偏りきらないので、外れることがあります（結果は、書いた文章によって変わります）。頻度の分析は、**ある程度の長さの文章**があって、はじめて当たる方法です。

もっと知りたい人は、教材10「ネットワークとセキュリティ」第10回「暗号の仕組み1：共通鍵で隠す」と第11回「暗号の仕組み2：公開鍵と電子署名」で、いまインターネットで使われている暗号の仕組みを扱います。

次の回：第5回「文章を自動で作る（マルコフ連鎖）」
