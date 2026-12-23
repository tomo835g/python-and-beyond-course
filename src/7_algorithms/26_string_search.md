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

# 教材7「アルゴリズムとデータ構造」第26回　文字列の検索

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/26_string_search.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 長い文章（テキスト）の中から、短い文字列（パターン）を探す素朴な方法を書き、比べた文字の回数を数えて、最悪の場合に手間が `O(nm)` になる例を作れる
- Python の `in`・`find` で足りることが多いと知ったうえで、ローリングハッシュ（ラビン–カープ法）で探せる。ハッシュが一致しても、本当に一致するかを確かめる理由が分かる
- KMP 法の「失敗したとき、どこまで戻らなくてよいか」の考え方を、小さな表で説明できる

## 先に済ませておく回

- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第2部 第1回「文字列の処理と正規表現」
- 教材7 第3回「計算量」
- 教材7 第12回「辞書と集合はなぜ速いか」

## 準備

乱数の道具を読み込みます（import の形は教材1 第1部 第9回「ライブラリを使う」）。`random.Random(0)` は、最初の状態を 0 に決めた乱数の道具で、毎回同じ結果になります。この道具を `rng` という名前にしておくと、`rng.choice("abcd")` で、`"abcd"` の中から1文字をでたらめに選べます。

```python
import random
```

## 素朴な探し方：ずらして比べる

長さ `n` の文章 `text` の中から、長さ `m` の文字列 `pattern` を探します。いちばん素直な方法は、`pattern` を `text` の左端に合わせ、1文字ずつ比べ、合わなければ1つ右にずらして、また最初から比べる、というものです。

```text
text    : a b r a c a d a b r a
pattern : a b r a            （位置 0：4文字とも一致 → 見つかった）
pattern :   a b r a          （位置 1：1文字目で不一致 → 次へ）
...
pattern :                 a b r a   （位置 7：一致）
```

文字を比べた回数も数えます。第3回「計算量」と同じく、手間を「回数」で見るためです。

```python
def naive_search(text, pattern):
    """pattern が text に現れる位置（0 から数える）の list と、文字を比べた回数を返す"""
    n, m = len(text), len(pattern)
    positions = []
    comparisons = 0
    for start in range(n - m + 1):             # pattern を合わせる位置
        j = 0
        while j < m:
            comparisons += 1
            if text[start + j] != pattern[j]:  # 1文字でも違えば、その位置はおしまい
                break
            j += 1
        if j == m:                             # 最後まで一致した
            positions.append(start)
    return positions, comparisons


print(naive_search("abracadabra", "abra"))
```

`([0, 7], 16)` と出ます。`abra` は位置 0 と 7 にあり、文字を 16 回比べました。

比べる回数は、文章によって大きく変わります。次の2つの場合を見ます。

- ふつうの場合：`a`〜`d` の4文字をでたらめに並べた長さ 1000 の文章から、その中の8文字を切り出して探す
- 悪い場合：`a` が 1000 個並ぶ文章から、`a` が 99 個と `b` が 1 個の、長さ 100 の文字列を探す（もちろん見つからない）

```python
rng = random.Random(0)                         # 乱数を固定する
random_text = "".join(rng.choice("abcd") for _ in range(1000))
random_pattern = random_text[300:308]          # 文章の中から切り出したので、必ず1回は現れる

bad_text = "a" * 1000
bad_pattern = "a" * 99 + "b"

print(naive_search(random_text, random_pattern))
print(naive_search(bad_text, bad_pattern))
```

`"".join(rng.choice("abcd") for _ in range(1000))` は、1文字を選ぶことを 1000 回くり返し、選んだ文字を、間に何もはさまずにつないで1つの文字列にします（`join` は教材1 第2部 第1回「文字列の処理と正規表現」）。`"a" * 1000` は、`a` を 1000 回くり返した文字列です（教材1 第1部 第3回「変数と型」）。

次のように出ます。

    ([300], 1361)
    ([], 90100)

ふつうの場合は、先頭の1〜2文字で不一致になる位置がほとんどなので、`n` に近い回数ですみます。悪い場合は、どの位置でも `pattern` の最後の1文字まで一致してから不一致になるので、位置の数 `n - m + 1` に `m` をかけた `901 × 100 = 90100` 回です。一般に、最悪の場合の手間は **`O(nm)`** です（`n` と `m` がどちらも大きいと、急に重くなります）。

### やってみよう

`naive_search` を、次の3組の `text` と `pattern` で動かし、比べた回数を出しましょう。`"aaaaaaaaaa"` と `"aaa"`、`"aaaaaaaaaa"` と `"aab"`、`"ababababab"` と `"abc"`。`n` と `m` から、回数を自分で予想してから動かすと、どこで不一致になるかが分かります。

## Python の in と find を使う

実際には、探すだけなら、Python に最初からある `in` や `find` を使えば足ります。`text.find(pattern)` は最初に見つかった位置（無ければ `-1`）、`text.find(pattern, start)` は、`start` 番目から先を探します。これらは Python の内部で、高速に作られています（使う方法は版によって違うことがありますが、使う側は気にしなくてかまいません）。自分で書くのは、仕組みを知るためと、**この後のように、少し違う探し方が要る場面**のためです。

全部の位置を出したいときは、`find` を繰り返します。見つかった位置の次から探し直すと、重なって現れるものも見つかります。

```python
def find_all(text, pattern):
    """pattern が text に現れる位置を、全部 list で返す（重なってもよい）"""
    result = []
    start = text.find(pattern)
    while start != -1:
        result.append(start)
        start = text.find(pattern, start + 1)   # 見つかった位置の、1つ先から探し直す
    return result


print(find_all("aaaa", "aa"))
print("aaaa".count("aa"))
```

`[0, 1, 2]` と `2` と出ます。`count` は、重ならないように数えるので、`aa` を 2 回と数えます。重なりも数えたいときは、`find_all` のようにします。

正規表現（文字列の「型」で探す書き方）は、教材1 第2部 第1回「文字列の処理と正規表現」で扱いました。この回は、決まった文字列をそのまま探す場合だけを扱います。

### やってみよう

`"abracadabra"` から、`find_all` で `"a"`、`"abra"`、`"ra"`、`"xyz"` を探しましょう。`"abra"` の2つの位置は、本文の `naive_search` と同じでしょうか。`"xyz"` のときは何が返るでしょうか。

## ローリングハッシュ：窓をずらしながら、数で比べる

素朴な方法が重いのは、ずらすたびに文字を1つずつ比べ直すからです。そこで、第12回「辞書と集合はなぜ速いか」のハッシュを使います。**長さ `m` の文字列を、1つの数（ハッシュ値）に直し、数どうしを比べる**のです。数の比べは1回ですみます。

困るのは、`text` のすべての位置で、長さ `m` の切り出しのハッシュ値を作ることです。毎回作り直すと、結局 `O(nm)` です。そこで、**窓を1つずらすとき、ハッシュ値を作り直さず、少しの計算で更新する**ようにします。これを **ローリングハッシュ**といいます。

第12回の `simple_hash` と同じく、文字コードを、`base` 倍しながら足して作ります。`m` 文字 `c0 c1 ... c(m-1)` のハッシュ値は次の式です。`mod` は大きな数で、計算結果を、いつも `mod` で割った余りにしておきます（数が大きくなりすぎないようにするためです）。

    h = (c0 × base^(m-1) + c1 × base^(m-2) + ... + c(m-1)) % mod

窓を1つ右へずらすと、先頭の文字 `c0` が出ていき、右に新しい文字 `new` が入ります。

    新しい h = ((h − c0 × base^(m-1)) × base + new) % mod

古い `h` から先頭の文字の分を引き、`base` 倍して（全体が1桁ずれる）、新しい文字を足せば、作り直さずに更新できます。

**大事な注意**：違う文字列でも、ハッシュ値がたまたま同じになる（衝突、第12回）ことがあります。つまり、**ハッシュ値が一致しても、本当に文字列が一致するとは限りません**。ハッシュ値が一致した位置は、**実際に文字列を比べて確かめる**必要があります。ハッシュ値が違うなら、文字列は必ず違うので、確かめずに飛ばせます。この方法を、**ラビン–カープ法**といいます。

```python
def char_hash(s, base, mod):
    """文字列 s のハッシュ値"""
    h = 0
    for ch in s:
        h = (h * base + ord(ch)) % mod
    return h


def rabin_karp(text, pattern, base=256, mod=1_000_000_007):
    """pattern の位置の list、ハッシュ値が一致した位置の数、そのうち偽物だった数を返す"""
    n, m = len(text), len(pattern)
    if m > n:
        return [], 0, 0
    top = pow(base, m - 1, mod)                # base の (m-1) 乗を mod で割った余り
    pattern_hash = char_hash(pattern, base, mod)
    h = char_hash(text[:m], base, mod)         # 最初の窓のハッシュ値
    positions = []
    hits = 0
    false_hits = 0
    for start in range(n - m + 1):
        if h == pattern_hash:                  # ハッシュ値が同じ：本当に同じか、確かめる
            hits += 1
            if text[start:start + m] == pattern:
                positions.append(start)
            else:
                false_hits += 1                # ハッシュ値だけが同じだった（偽物）
        if start + m < n:                      # 窓を1つ右へずらして、ハッシュ値を更新
            h = ((h - ord(text[start]) * top) * base + ord(text[start + m])) % mod
    return positions, hits, false_hits


print(rabin_karp("abracadabra", "abra"))
```

`pow(base, m - 1, mod)` は、`base` の `m - 1` 乗を `mod` で割った余りを求める Python の関数です（第9回「整数のアルゴリズム」）。`1_000_000_007` は 1000000007 のことで、`_` は桁を読みやすくするための区切りです。更新の式で、引き算の結果が負の数になることがありますが、Python の `%` は、負の数を割っても 0 以上の余りを返すので、そのままで大丈夫です。`([0, 7], 2, 0)` と出ます。位置 0 と 7 でハッシュ値が一致し、確かめたら、どちらも本物でした。

偽物がどれくらい出るかは、`mod` の大きさで変わります。わざと小さい `mod` を使って、同じ文章と文字列で比べます。`f"{mod:>14}"` の `:>14` は「14文字の幅に右寄せ」で、表の列をそろえる書き方です（`:<18` は左寄せ。第6回「並べ替え1」でも使いました）。

```python
print(f"{'mod':>14}{'hash matches':>14}{'false matches':>15}")
for mod in (101, 1009, 1_000_000_007):
    found, hits, false_hits = rabin_karp(random_text, random_pattern, 256, mod)
    print(f"{mod:>14}{hits:>14}{false_hits:>15}")
    assert found == find_all(random_text, random_pattern)   # どの mod でも、答えは同じ
```

次のように出ます。

               mod  hash matches  false matches
               101             9              8
              1009             2              1
        1000000007             1              0

`mod` が小さいと、偽物の一致がたくさん出ますが、**確かめているので、答えはいつも正しい**ままです。偽物が増えると、確かめる手間が増えるだけです。

計算量は、次のように言えます。

- 窓のハッシュ値の更新は、1位置あたり一定の手間です。最初のハッシュ値と合わせて、ハッシュを作る手間は `O(n + m)` です
- **平均**：ハッシュ値が、偏りなく散らばる（偽物が、ほとんど出ない）と考えられ、本物の一致も数えるほどしかないときは、確かめる手間はわずかで、全体でおよそ `O(n + m)` です。これは仮定を置いた見積もりで、保証ではありません
- **最悪**：偽物の一致がたくさん出ると、確かめるたびに `O(m)` かかり、全体で `O(nm)` になります。また、`aaaa...` のような文章から `aaa` を探すと、本物の一致が全部の位置に出て、確かめる手間がそのまま `O(nm)` に近づきます

`base` や `mod` を、実行のたびに乱数で選ぶと、ある特定の入力で、いつも偽物が多く出る、という事態を避けやすくなります。

ラビン–カープ法の強みは、**同じ長さの文字列を、たくさん同時に探せる**ことです。ハッシュ値を `set` に入れておけば、各位置のハッシュ値が `set` にあるかを、1回調べるだけですみます。

### やってみよう

`rabin_karp(random_text, random_pattern, 256, mod)` の `mod` を、`7` と `31` にして、一致の数と偽物の数を出しましょう。`mod` が小さいと、偽物の一致が増えるのに、返ってくる位置の list は、変わらないでしょうか。

## KMP 法：失敗したとき、どこまで戻らなくてよいか

素朴な方法は、不一致になるたびに、それまで比べた結果を全部捨てて、`text` を 1 つ先から比べ直していました。でも、不一致になった時点で、`text` のその前の部分は、`pattern` の前の部分と**一致していると分かっています**。その情報を使えば、比べ直さなくてよい部分があります。

たとえば、`pattern` が `ababaca`、`text` が `abababaca` のとき、`pattern` の5文字目（`a`）まで一致して、6文字目で不一致になったとします（`text` は `b`、`pattern` は `c`）。

```text
text    : a b a b a b a c a
pattern : a b a b a c a          （5文字一致して、6文字目で不一致）
pattern :     a b a b a c a      （2つずらすと、先頭の "aba" は、すでに一致している）
```

ここまでに一致した `ababa` の末尾 `aba` は、`pattern` の先頭 `aba` と同じです。だから、`pattern` を2つずらせば、先頭の3文字は比べ直さなくてよく、**`text` を戻さずに**、不一致になった `text` の `b` と、`pattern` の4文字目（`b`）から比べ続けられます。

そこで、`pattern` について、次の表を先に作っておきます（この回では**失敗表**と呼びます）。`fail[i]` は、`pattern` の先頭の `i + 1` 文字（`pattern[0]` から `pattern[i]` まで）を取り出したとき、その**先頭の何文字かと末尾の何文字かが同じになる、いちばん長い長さ**です（取り出した部分の全体そのものは除きます）。

```python
def failure_table(pattern):
    """fail[i]：pattern[:i+1] の、先頭と末尾で同じになる最長の部分（全体は除く）の長さ"""
    fail = [0] * len(pattern)
    k = 0                                      # いま、一致している長さ
    for i in range(1, len(pattern)):
        while k > 0 and pattern[i] != pattern[k]:
            k = fail[k - 1]                    # 合わなければ、短い候補に切り替える
        if pattern[i] == pattern[k]:
            k += 1
        fail[i] = k
    return fail


pattern = "ababaca"
fail = failure_table(pattern)
print("i    :", " ".join(f"{i:>2}" for i in range(len(pattern))))
print("char :", " ".join(f"{ch:>2}" for ch in pattern))
print("fail :", " ".join(f"{v:>2}" for v in fail))
```

次のように出ます。

    i    :  0  1  2  3  4  5  6
    char :  a  b  a  b  a  c  a
    fail :  0  0  1  2  3  0  1

たとえば `i = 4`（`ababa`）は、先頭の `aba` と末尾の `aba` が同じなので、`fail[4] = 3` です。`i = 5`（`ababac`）は、先頭と末尾で同じになる部分がないので 0 です。

`failure_table` の中身は、次で見る探し方と同じ考え方で、`pattern` を自分自身の中で探しています。`k` は「末尾が先頭の `k` 文字と一致している長さ」で、次の文字が合えば1つ伸ばし、合わなければ、すでに作った表で、もっと短い候補に切り替えます。仕組みの細部が分からなくても、表の意味（先頭と末尾で同じになる最長の長さ）が分かっていれば、この先は読めます。

探すときは、`k`（いま `pattern` の何文字目まで一致しているか）を持ち歩きます。`text` の1文字を見て、`pattern[k]` と同じなら `k` を 1 増やします。違えば、`text` は戻さず、`k` を `fail[k - 1]` に**切り替えて**、また比べます（`k` が 0 になったら、その文字は先頭とも合わないので、次の文字へ進みます）。`k` が `pattern` の長さになったら、見つかったので、`k` を `fail[k - 1]` に切り替えて続けます（重なって現れるものも見つけるためです）。

```python
def kmp_search(text, pattern):
    """pattern が text に現れる位置の list と、文字を比べた回数を返す"""
    fail = failure_table(pattern)
    positions = []
    comparisons = 0
    k = 0
    for i, ch in enumerate(text):              # text は、先頭から 1 回通すだけ
        while True:
            comparisons += 1
            if ch == pattern[k]:
                k += 1
                break
            if k == 0:                         # 先頭とも合わない：次の文字へ
                break
            k = fail[k - 1]                    # 戻らずに、k だけ切り替えて比べ直す
        if k == len(pattern):                  # 最後まで一致した
            positions.append(i - k + 1)
            k = fail[k - 1]
    return positions, comparisons


print(kmp_search("abracadabra", "abra"))
print(kmp_search("abababaca", "ababaca"))
```

次のように出ます。

    ([0, 7], 13)
    ([2], 10)

`text` の位置は、決して戻りません。比べた回数は、次のように数えられます。`text` の1文字ごとに、「一致して `k` を増やす」か「`k` が 0 で次の文字へ進む」比べが、ちょうど1回あります（合わせて `n` 回）。それ以外の比べは、不一致で `k` を小さくするときです。`k` は1文字ごとに高々1しか増えず、0 より小さくはならないので、小さくする回数の合計は、増やした回数の合計（`n` 以下）を超えません。だから、`text` が長さ `n` のとき、**文字を比べる回数は `2n` 回以下**です。表を作る手間は `O(m)` なので、全体で `O(n + m)` です。ラビン–カープ法と違って、**最悪の場合も** `O(n + m)` が保証されます。

素朴な方法と、比べた回数を並べます。

```python
cases = [("random text", random_text, random_pattern),
         ("worst for naive", bad_text, bad_pattern)]
print(f"{'case':<18}{'naive':>8}{'KMP':>8}")
for name, text, pat in cases:
    naive_found, naive_count = naive_search(text, pat)
    kmp_found, kmp_count = kmp_search(text, pat)
    assert naive_found == kmp_found
    print(f"{name:<18}{naive_count:>8}{kmp_count:>8}")
```

次のように出ます。

    case                 naive     KMP
    random text           1361    1260
    worst for naive      90100    1901

素朴な方法が 90100 回かかる悪い場合でも、KMP 法は 1901 回（`n = 1000` の2倍以内）ですみました。

### やってみよう

`"abcabd"`、`"aaaa"`、`"abcd"` の失敗表を、まず紙の上で予想してから、`failure_table` で確かめましょう（`fail[i]` が、先頭と末尾で同じになる最長の部分の長さだと思って考えます）。`"aaaa"` の表は、どんな形になるでしょうか。

## 複数の文字列を、同時に探す

探したい文字列が何百個もあるとき、1つずつ `find` で探すと、文字列の数だけ `text` を通ることになります。同じ長さのものなら、上のようにハッシュ値の `set` を使う手があります。長さがばらばらでも、全部をまとめて1回の通過で探す **エイホ–コラシック法**（Aho–Corasick）という方法が知られています（この回では扱いません。名前だけ覚えておけば十分です）。

## 実例：文章の中の語を探して、数える

短い英文を200回つないだ文章の中で、語を探して数えます。文章は乱数で作ります。

```python
sentences = ["Machine learning finds patterns in data.",
             "A learner studies the data every day.",
             "Other methods predict the weather.",
             "Then we clean the data and learn again."]
rng = random.Random(0)                         # 乱数を固定する
article = " ".join(rng.choice(sentences) for _ in range(200)).lower()   # 小文字にそろえる
print(len(article), "文字")
print(article[:80])
```

次のように出ます。

    7717 文字
    then we clean the data and learn again. then we clean the data and learn again. 

3つの方法で、`the` の数を数えて、答えが同じか確かめます。

```python
for method in (find_all, lambda t, p: kmp_search(t, p)[0], lambda t, p: rabin_karp(t, p)[0]):
    print(len(method(article, "the")))
```

`lambda t, p: ...` は、名前を付けずに書く短い関数です（`t` と `p` を受け取って、`...` を返します）。

次のように出ます。

    288
    288
    288

どの方法でも同じ数です。ところが、`the` は、`other`・`then`・`weather` の中にも入っています。**語として**数えたいときは、文章を空白で区切った語の list（`article.replace(".", "").split()`）の中から、`the` と一致する語を数えます。

```python
words = article.replace(".", "").split()       # ピリオドを消して、空白で区切る
print(f"{'pattern':<10}{'as substring':>14}{'as whole word':>15}")
for pat in ("the", "data", "learn"):
    print(f"{pat:<10}{len(find_all(article, pat)):>14}{words.count(pat):>15}")
```

次のように出ます。

    pattern     as substring  as whole word
    the                  288            143
    data                 151            151
    learn                151             47

`learn` は、`learning`・`learner`・`learn` の中に入っているので、文字列として探すと数が増えます。文字列の検索は、「そこに並びがあるか」を調べるもので、**語の区切り**までは見ません。語として数えたいか、並びとして数えたいかで、使う道具が変わります（語の区切りを考えた探し方は、正規表現で書けます）。

## 例題

### 問1：最初の1つで止める（やさしい）

本文の `naive_search` は、全部の位置を調べます。**最初に見つかった位置で止める**ように変えた関数 `naive_first(text, pattern)` を書いてください。返すのは、最初の位置（無ければ `-1`）と、文字を比べた回数の組です。

たとえば、`naive_first("abracadabra", "abra")` は `(0, 4)`、`naive_first("abracadabra", "cad")` は `(4, 7)`、`naive_first("abc", "d")` は `(-1, 3)` です。

```python
# ここに書いてみよう
def naive_first(text, pattern):
    pass


print(naive_first("abracadabra", "abra"))
print(naive_first("abracadabra", "cad"))
print(naive_first("abc", "d"))
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。文字列を素朴な方法で探す関数があり、全部の位置を調べて、位置の list を返します。最初に見つかったところで止めたいです。答えは言わずに、関数をどこで終わらせるとよいか、ヒントを 1 つだけください。」

### 問2：長さが同じ語を、まとめて探す（やや易しい）

長さがすべて同じ語の集合 `words` のどれかが、`text` に現れる位置を、小さい順の `list` で返す関数 `find_any(text, words)` を書いてください。`words` の語の長さは、すべて同じとし、空ではありません。

たとえば、`find_any("abracadabra", {"abr", "cad"})` は `[0, 4, 7]`、`find_any("aaaa", {"aa"})` は `[0, 1, 2]`、`find_any("hello", {"xyz", "abc"})` は `[]` です。

```python
# ここに書いてみよう
def find_any(text, words):
    pass


print(find_any("abracadabra", {"abr", "cad"}))
print(find_any("aaaa", {"aa"}))
print(find_any("hello", {"xyz", "abc"}))
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。長さが同じ語がたくさんあり、文章のどこに出てくるかを調べたいです。語の数が多くても速く調べたいです。語の集まりは set に入っています。答えは言わずに、文章の各位置で何を作って調べればよいか、ヒントを 1 つだけください。」

### 問3：繰り返しの最小の単位（やや難しい）

文字列 `s` が、ある文字列を何回か繰り返したものになっているとき、その**最小の単位の長さ**を返す関数 `smallest_period(s)` を書いてください。繰り返しになっていなければ、`s` 全体の長さを返します（`s` は空ではありません）。本文の `failure_table` を使ってかまいません。

たとえば、`"abcabcabc"` は `3`、`"abab"` は `2`、`"aaaa"` は `1`、`"abcab"` は `5` です（`"abcab"` は、`abc` を繰り返しても、最後が足りません）。

```python
# ここに書いてみよう
def smallest_period(s):
    pass


print(smallest_period("abcabcabc"))
print(smallest_period("abab"))
print(smallest_period("aaaa"))
print(smallest_period("abcab"))
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。KMP 法の失敗表（先頭と末尾で同じになる最長の部分の長さの表）を作る関数があります。この表の最後の値から、文字列の繰り返しの単位の長さを求めたいです。答えは言わずに、最後の値と文字列の長さをどう組み合わせて考えるか、ヒントを 1 つだけください。」

## この回のポイント

- 素朴な探し方は、ずらして先頭から比べる。最悪は `O(nm)` になる。ただし、ふつうの文章では `n` に近い回数ですむことが多い。決まった文字列を探すだけなら、Python の `in`・`find` を使えばよい
- ローリングハッシュ（ラビン–カープ法）は、窓をずらすたびにハッシュ値を少しの計算で更新して、数で比べる。ハッシュ値が一致しても本物とは限らないので、必ず確かめる。平均はおよそ `O(n + m)` だが、最悪は `O(nm)`
- KMP 法は、不一致のとき、`text` を戻さずに、失敗表で `pattern` の側だけ切り替える。最悪でも `O(n + m)`

## 解答

### 問1の解答

```python
def naive_first(text, pattern):
    n, m = len(text), len(pattern)
    comparisons = 0
    for start in range(n - m + 1):
        j = 0
        while j < m:
            comparisons += 1
            if text[start + j] != pattern[j]:
                break
            j += 1
        if j == m:
            return start, comparisons          # 最初に見つかったところで、すぐ返す
    return -1, comparisons


print(naive_first("abracadabra", "abra"))
print(naive_first("abracadabra", "cad"))
print(naive_first("abc", "d"))

rng = random.Random(2)                         # 乱数を固定する
for _ in range(500):
    t = "".join(rng.choice("ab") for _ in range(rng.randint(0, 20)))
    p = "".join(rng.choice("ab") for _ in range(rng.randint(1, 4)))
    assert naive_first(t, p)[0] == t.find(p)   # str.find と突き合わせる
print("確かめました")
```

`(0, 4)`、`(4, 7)`、`(-1, 3)` と出ます。`naive_search` の `positions.append(start)` を、その場で `return` に変えただけです。位置を調べ終えても見つからなければ、最後に `-1` を返します。`str.find` とも、ランダムな 500 組で一致しました。

### 問2の解答

```python
def find_any(text, words):
    m = len(next(iter(words)))                 # 語の長さ（どれも同じ）
    result = []
    for start in range(len(text) - m + 1):
        if text[start:start + m] in words:     # 集合の中にあるかは、ハッシュで速く調べられる
            result.append(start)
    return result


print(find_any("abracadabra", {"abr", "cad"}))
print(find_any("aaaa", {"aa"}))
print(find_any("hello", {"xyz", "abc"}))

rng = random.Random(3)                         # 乱数を固定する
for _ in range(500):
    t = "".join(rng.choice("abc") for _ in range(rng.randint(0, 25)))
    ws = {"".join(rng.choice("abc") for _ in range(3)) for _ in range(rng.randint(1, 4))}
    expected = sorted({i for w in ws for i in find_all(t, w)})   # 語ごとに find_all して、まとめる
    assert find_any(t, ws) == expected
print("確かめました")
```

`[0, 4, 7]`、`[0, 1, 2]`、`[]` と出ます。`next(iter(words))` は、集合から要素を1つ取り出す書き方で、語の長さ `m` を知るために使いました。各位置で長さ `m` の切り出しを作り、それが `words` に入っているかを調べます。`set` の `in` は、第12回「辞書と集合はなぜ速いか」で見たとおり、語の数によらず速く調べられます。ただし、切り出しを作る手間が `m` に比例するので、全体は `O(nm)` です。ローリングハッシュで、切り出しを作らずに数だけで調べると、ここも減らせます。語ごとの `find_all` を合わせた答えとも、ランダムな 500 組で一致しました。

### 問3の解答

```python
def smallest_period(s):
    n = len(s)
    p = n - failure_table(s)[-1]               # 長さ n から、先頭と末尾で同じ部分を引いた長さ
    return p if n % p == 0 else n              # n を割り切れなければ、繰り返しではない


print(smallest_period("abcabcabc"))
print(smallest_period("abab"))
print(smallest_period("aaaa"))
print(smallest_period("abcab"))


def smallest_period_brute(s):
    n = len(s)
    for p in range(1, n + 1):
        if n % p == 0 and s == s[:p] * (n // p):
            return p


rng = random.Random(4)                         # 乱数を固定する
for _ in range(1000):
    s = "".join(rng.choice("ab") for _ in range(rng.randint(1, 12)))
    assert smallest_period(s) == smallest_period_brute(s)
print("確かめました")
```

`3`、`2`、`1`、`5` と出ます。失敗表の最後の値 `fail[-1]` は、文字列全体の「先頭と末尾で同じ最長の部分」の長さです。たとえば `abcabcabc` は `abcabc`（6）なので、`9 - 6 = 3` ずれたものが重なっていることになり、3 が繰り返しの単位です。`n` が単位の長さで割り切れなければ、最後が途中で終わっているので、繰り返しとは言えません。全部の長さを順に試す方法とも、ランダムな 1000 個の文字列で一致しました。

次の回：第27回「通してやってみる」
