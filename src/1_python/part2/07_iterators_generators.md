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

# 教材1「Python」第2部 第7回　イテレータとジェネレータ（for の裏側と内包表記）

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/1_python/part2/07_iterators_generators.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- `for` 文が裏でやっていること（イテレータと `next`）が分かり、「一度使うと空になる」落とし穴を避けられる
- `yield` を使ったジェネレータ関数と、ジェネレータ式を書ける。大きなデータを、少しずつ処理できる
- 自作のクラスを `for` 文で使えるようにしたり、ジェネレータをつなげて処理の流れ（パイプライン）を作ったりできる

## 先に済ませておく回

- 第1部 第3回「変数と型」
- 第1部 第4回「リストとタプル」
- 第1部 第5回「辞書と集合」
- 第1部 第7回「繰り返し」（`for`、`range`）
- 第1部 第8回「関数」（`def`、`return`）
- 第1部 第13回「エラーの読み方と直し方」（`try` / `except`）

クラスの話（後半）は、第2部 第5回「クラス」の内容（`class`、`__init__`、`self`）が分かると読めます。第2部は、興味のある回だけを読む作りです。この回も、上の回が分かれば、単独で読めます。

## `for` 文は、裏で何をしているのか

第1部 第7回「繰り返し」で、`for` 文は、リストなどの要素を 1 つずつ取り出して繰り返す、と学びました。この「1 つずつ取り出す」を、Python がどうやっているかを見ます。

```python
for x in [10, 20, 30]:
    print(x)
```

`for` 文は、実は次の 3 つの手順をしています。

1. `iter()` で、リストから「次を取り出す係」を作る
2. `next()` で、係に「次をちょうだい」と頼む。これを繰り返す
3. もう無くなったら、係が `StopIteration`（もう無い、という合図のエラー。正確には「例外」と呼ぶ）を出す。`for` 文はこれを受け取って、静かに終わる

手で同じことをしてみます。

```python
numbers = [10, 20, 30]
it = iter(numbers)      # 「次を取り出す係」を作る
print(type(it))      # 型の名前を見る
```

```python
print(next(it))
print(next(it))
print(next(it))
```

3 回頼むと、3 つ出てきました。4 回目を頼むとどうなるでしょうか。

```python tags=["raises-exception"]
print(next(it))
```

`StopIteration` というエラーが出ます。これは、バグではなく「もう無いよ」という合図です。`for` 文は、この合図を受け取ると、繰り返しを終えます。

ここで、2 つの言葉を覚えます。

- **イテレータ**：`next()` で、次の値を 1 つずつ出してくれるもの（上の「係」）
- **イテラブル**：`iter()` に渡すと、イテレータを作れるもの。`for` 文の `in` の後ろに書けるもの（上のリスト）

リストはイテラブルですが、イテレータではありません（リストに直接 `next()` はできません）。逆に、イテレータは、イテラブルでもあります。イテレータに `iter()` を使うと、新しい係を作るのではなく、**自分自身**を返します。だから、イテレータも `for` 文で回せますが、同じ係を使い回すので、一度取り出した値はもう出てきません（このあとの「イテレータは、使い切ると空になる」で見ます）。

```python tags=["raises-exception"]
next([10, 20, 30])
```

エラー文は、`TypeError: 'list' object is not an iterator` のように出ます（言い回しは、Python の版で少し変わります）。

### やってみよう

`word = "abc"` に `iter()` を使ってイテレータを作り、`next()` を 3 回呼んで、1 文字ずつ取り出してみましょう。

## イテラブルなもの、いろいろ

リスト以外にも、`for` 文で回せるものはたくさんあります。どれも、中では同じ仕組みが動いています。

```python
# 文字列：1 文字ずつ
for ch in "abc":
    print(ch)
```

```python
# 辞書：キーを 1 つずつ（第1部 第5回「辞書と集合」）
scores = {"Aさん": 80, "Bさん": 65}
for key in scores:
    print(key)
```

```python
# range：0, 1, 2, ... を、必要になったときに作る
for i in range(3):
    print(i)
```

`range` は、全部の数を並べて持っているわけではなく、必要になったときに計算します。それでも、`range` はイテレータではなくイテラブルなので、何度でも回せます（回すたびに、新しい係が作られます）。

ファイルも、`for` で回せます。ファイルを開いて `for` で回すと、1 行ずつ取り出せます。

```python
# 3 行だけのファイルを作る（ファイルの書き込みは 第2部 第3回「ファイルの読み書き」）
with open("sample.txt", "w", encoding="utf-8") as f:
    f.write("一行目\n二行目\n三行目\n")

# with open(...) as f は「ファイルを開いて、ブロックが終わったら自動で閉じる」書き方
with open("sample.txt", encoding="utf-8") as f:
    for line in f:
        print(line.strip())     # strip() は、行末の改行を取り除く
```

数が多いデータでも、ファイルなら 1 行ずつ読むので、全部を一度にメモリに載せなくて済みます。この考え方が、この回の主題です。

なお、開いたファイル（上の `f`）は、それ自体がイテレータです。同じ `with` の中で `for line in f:` を 2 回書くと、2 回目は何も出てきません（もう一度読みたいときは、ファイルを開き直します）。

## イテレータは、使い切ると空になる

リストは何度でも回せますが、イテレータは違います。`next()` で取り出した値は、もう戻ってきません。次の例で、確かめます。`map` は、「リストの全部に、同じ関数を適用する」ための組み込みの機能で、結果をイテレータとして返します。`lambda n: n * 2` は、`def` を使わずにその場で書く短い関数で、「`n` を受け取って `n * 2` を返す」という意味です（第1部 第8回「関数」の「その場で書く短い関数：lambda」）。

```python
numbers = [1, 2, 3]
doubled = map(lambda n: n * 2, numbers)     # lambda は、名前のない短い関数
print(type(doubled))
```

型は `map` で、`[2, 4, 6]` というリストではありません。まだ計算されておらず、`next()` で頼まれたときに、1 つずつ計算するイテレータだからです。`list()` を使うと、全部取り出してリストにできます。

```python
print(list(doubled))
print(list(doubled))        # 2 回目は？
```

1 回目は `[2, 4, 6]` と出ましたが、**2 回目は `[]`（空）** です。1 回目で使い切ってしまったからです。これは、初心者が必ずと言っていいほど引っかかる落とし穴です。`zip`（2 つのリストを組にして並べる機能）も、同じです。

```python
names = ["Aさん", "Bさん"]
points = [80, 65]
pairs = zip(names, points)

for name, point in pairs:
    print(name, point)

print("--- もう一度 ---")
for name, point in pairs:       # 何も出ない
    print(name, point)
```

2 回目の `for` は、何も表示せずに終わりました。エラーにならないので、気づきにくいのが怖いところです。何度も使いたいときは、最初に `list(...)` で、リストにして取っておきます。

```python
pairs = list(zip(names, points))
print(pairs)
print(pairs)        # リストなので、何度でも使える
```

### やってみよう

`squares = map(lambda n: n * n, [1, 2, 3])` を作り、`sum(squares)`（合計）を 2 回、続けて `print` してみましょう。2 回目の合計は、いくつになるでしょうか。

## 内包表記：リストを作る短い書き方

ジェネレータの話の前に、**内包表記**（ないほうひょうき）という書き方を、ふり返ります。第1部 第7回「繰り返し」の「リストを短く作る：内包表記」で習った書き方です。ここで短くふり返ってから、ジェネレータとのつながりを見ます。

次の `for` 文は、「1 から 5 の 2 乗」のリストを作ります。

```python
squares = []
for n in range(1, 6):
    squares.append(n * n)
print(squares)
```

同じことを、1 行で書けるのが、**リスト内包表記**です。

```python
squares = [n * n for n in range(1, 6)]      # [ 値 for 変数 in イテラブル ]
print(squares)
```

`[` と `]` の中に、「作る値」を先に書き、その後ろに `for` を書きます。条件を付けて、一部だけ選ぶこともできます。

```python
evens = [n for n in range(1, 11) if n % 2 == 0]     # 偶数だけ
print(evens)
```

読みやすい範囲で使えば、短くて便利です。ただし、リストを**全部作って、メモリに置く**という点は、`for` + `append` と同じです。次から、その点を変える方法を見ます。

## ジェネレータ関数：`yield` で、少しずつ作る

普通の関数は、`return` で値を 1 つ返して、終わります。`return` の代わりに `yield` を使うと、**値を 1 つ出しては、そこで一時停止し、次に頼まれたら続きから再開する**関数になります。これを**ジェネレータ関数**といいます。

```python
def count_up_to(n):
    i = 1
    while i <= n:
        yield i         # 値を出して、ここで一時停止
        i += 1

gen = count_up_to(3)
print(type(gen))
```

呼んだだけでは、関数の中身はまだ 1 行も動いていません。ジェネレータ（イテレータの一種）が返ってきただけです。`next()` を使うと、動き出します。

```python
print(next(gen))
print(next(gen))
print(next(gen))
```

1、2、3 と出ました。4 回目の `next(gen)` は、`while` が終わって関数が終了するので、`StopIteration` になります。`for` 文なら、それを自動で受け取ってくれます。

```python
for i in count_up_to(3):
    print(i)
```

### 一時停止の様子を、`print` で見る

どの順番で動くのか、`print` を入れて確かめます。表示される順番に注目してください。

```python
def noisy():
    print("  [関数] 開始")
    yield "A"
    print("  [関数] A の次に再開")
    yield "B"
    print("  [関数] B の次に再開")
    yield "C"
    print("  [関数] 最後まで来た")

gen = noisy()
print("ジェネレータを作った（まだ何も動いていない）")
```

```python
print("1 回目の next")
print("  受け取った値：", next(gen))
print("2 回目の next")
print("  受け取った値：", next(gen))
```

1 回目の `next` で、「開始」から最初の `yield "A"` まで進んで止まります。2 回目の `next` で、止まっていた `yield "A"` の次から再開し、次の `yield "B"` で、また止まります。関数の変数（`i` など）も、止まっている間、そのまま残っています。これが、普通の関数との違いです。

```python
print("3 回目の next")
print("  受け取った値：", next(gen))
print("4 回目の next")
try:
    next(gen)
except StopIteration:
    print("  StopIteration：もう無い")
```

4 回目は、「最後まで来た」を表示して関数が終わり、`StopIteration` になりました。

### やってみよう

`count_up_to` を改造して、`1` から `n` までの偶数だけを `yield` する関数 `evens_up_to(n)` を作り、`evens_up_to(10)` を `for` 文で回してみましょう。

## ジェネレータ式：内包表記の `[ ]` を `( )` にする

リスト内包表記の `[ ]` を `( )` に変えると、**ジェネレータ式**になります。リストを作る代わりに、「頼まれたら 1 つずつ作る」ジェネレータができます。

```python
squares_list = [n * n for n in range(1, 6)]     # リスト：全部作って持っている
squares_gen = (n * n for n in range(1, 6))      # ジェネレータ：頼まれたら作る

print(squares_list)
print(type(squares_gen))
print(list(squares_gen))
print(list(squares_gen))        # 使い切ると空
```

`sum` のような関数に、そのまま渡せます（ジェネレータ式が関数のただ 1 つの引数のときは、関数の `( )` と兼ねて、`( )` を 1 組だけ書けます）。

```python
print(sum(n * n for n in range(1, 6)))
```

ジェネレータも、イテレータなので、使い切ると空になります。

## メモリの節約：大きなデータで比べる

ジェネレータの良さは、**全部を一度に持たなくてよい**ことです。100 万個の数を例に、比べます。まず、`sys.getsizeof` で、オブジェクトの大きさ（バイト数）を調べます。

```python
import sys

big_list = [n * n for n in range(1_000_000)]
big_gen = (n * n for n in range(1_000_000))

print(sys.getsizeof(big_list) > 1_000_000)      # リストは、100 万バイトより大きい
print(sys.getsizeof(big_gen) < 1_000)           # ジェネレータは、1000 バイトより小さい
```

ただし、`getsizeof` が測るのは、**そのオブジェクト自身の大きさ**だけです。リストの場合は、「100 万個の値を指す矢印の並び」の大きさで、指している先の整数 1 つ 1 つの大きさは、含まれていません。だから、`getsizeof` の値は、リストの実際の使用量より、小さめになります。ジェネレータが小さいのは、本当ですが、`getsizeof` の数字は、そのまま「使っているメモリの量」ではない、と覚えておいてください。

実際に使われたメモリを測りたいときは、標準の `tracemalloc` が使えます。「ここからここまでの間に、Python が確保したメモリの最大値」を測ってくれます。

```python
import tracemalloc

def peak_memory(func):
    """func を実行している間の、メモリ使用量の最大値（バイト）を返す"""
    tracemalloc.start()
    func()
    _, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    return peak

def sum_with_list():
    return sum([n * n for n in range(1_000_000)])   # リストを全部作ってから足す

def sum_with_gen():
    return sum(n * n for n in range(1_000_000))     # 1 つずつ作って、足していく

print(peak_memory(sum_with_list) > 1_000_000)       # 数十 MB を使う（数字は Python の版で変わる）
print(peak_memory(sum_with_gen) < 100_000)          # ほとんど使わない
```

`peak_memory(sum_with_list)` のように `()` を付けずに書くと、関数そのものを渡せます。受け取った側は、`func()` と書いて、それを動かします。`get_traced_memory()` は、「今の使用量」と「最大値」の 2 つを返します。`_` は、使わない値を受け取るときの、習慣的な変数名です。`def` のすぐ下の `"""…"""` は、関数の説明を書いておく文字列で、動きには影響しません。

どちらも、答えは同じ合計です。しかし、リスト版は、100 万個の値を全部メモリに置いたのに対し、ジェネレータ版は、1 つ作って足したら捨てる、を繰り返しました。データが、メモリに入りきらないほど大きいとき、この差が決め手になります。

ただし、ジェネレータが常に良いわけではありません。何度も使う、`len()` や `[3]` のように途中を見たい、といったときは、リストのほうが向いています。

## 終わりのないジェネレータ：`itertools.count` と `islice`

「ずっと値を出し続ける」ジェネレータも、作れます。出す分は、頼まれたときにだけ作るからです。標準ライブラリの `itertools.count` は、`0, 1, 2, …` と、終わりなく数を出します。

```python
from itertools import count

c = count()
print(next(c))
print(next(c))
print(next(c))
```

これを `for` 文で回すと、永遠に終わらないので、注意してください。途中の何個かだけ取り出したいときは、`itertools.islice(イテレータ, 個数)` を使います。

```python
from itertools import islice

print(list(islice(count(), 5)))             # 最初の 5 個
print(list(islice(count(10, 5), 4)))        # 10 から 5 ずつ、4 個
```

自分で、終わりのないジェネレータを書くこともできます。次は、フィボナッチ数列（前の 2 つを足していく数列）です。

```python
def fibonacci():
    a, b = 0, 1
    while True:             # 終わらない繰り返し
        yield a
        a, b = b, a + b

print(list(islice(fibonacci(), 10)))
```

`while True` で終わらない関数でも、`islice` で必要な分だけ取り出せば、止まります。

### やってみよう

`islice` を使って、`fibonacci()` の最初の 15 個を、リストにして表示してみましょう。

## `enumerate` と `zip` は、イテレータ

第1部 第7回「繰り返し」で使った `enumerate`（番号を付ける）や `zip`（組にする）も、実はイテレータです。ここまでの話が、そのまま当てはまります。

```python
fruits = ["りんご", "みかん", "ぶどう"]
e = enumerate(fruits, start=1)
print(type(e))
print(next(e))
print(list(e))      # 残りを取り出す
print(list(e))      # 使い切った
```

`zip` に、長さの違うものを渡すと、短いほうに合わせて止まります（第1部 第7回「繰り返し」）。これも、「1 組取り出すたびに、全部のイテラブルから 1 つずつ取り、どれか 1 つでも無くなったら止まる」という動きの結果です。

```python
print(list(zip([1, 2, 3], "ab")))
```

## 自分のクラスを、`for` 文で使えるようにする：`__iter__`

第2部 第6回「クラスをもっと（継承など）」で、`__len__` などの特殊メソッドを使うと、自作のクラスが組み込みの型のように動く、と学びました（読み飛ばした人へ：名前の前後に `_` が 2 本ずつ付いたメソッドを書くと、Python が、決まった場面で自動で呼んでくれる、という仕組みです）。`for` 文で回せるようにするには、**`__iter__` メソッド**を書きます。`for` 文は、最初に、その `__iter__` を呼んで、イテレータをもらいます。

一番簡単なのは、`__iter__` を、ジェネレータ関数として書くことです。

```python
class Playlist:
    def __init__(self, title):
        self.title = title
        self.songs = []

    def add(self, song):
        self.songs.append(song)

    def __iter__(self):
        for song in self.songs:
            yield song      # 1 曲ずつ出す

pl = Playlist("作業用")
pl.add("曲 A")
pl.add("曲 B")
pl.add("曲 C")

for song in pl:
    print(song)
```

`__iter__` の中に `yield` があるので、`__iter__` はジェネレータ関数です。呼ばれるたびに新しいジェネレータ（イテレータ）を返すので、このクラスは何度でも回せます。

```python
print(list(pl))
print(list(pl))
```

`Playlist` は、`next()` を直接は受け付けません（これは、イテラブルであって、イテレータではないからです）。`for` 文や `list()` は、内部で `iter()` を呼ぶので、そのまま使えます。

（参考）`__iter__` で `self` を返し、`__next__` というメソッドも書いて、クラス自身をイテレータにするやり方もあります。ただしそうすると、`map` と同じく一度回すと使い切りになるので、何度も回したいクラスでは、上のようにジェネレータを返すほうが簡単で安全です。

## `yield from`：別のイテラブルを、そのまま出す

ジェネレータの中で、別のイテラブルの値を、全部出したいことがあります。`for` で 1 つずつ `yield` するかわりに、`yield from` と書けます。

```python
def chain_two(a, b):
    yield from a        # a の要素を、全部出す
    yield from b        # 続けて、b の要素を、全部出す

print(list(chain_two([1, 2], "xy")))
```

この例では、`for x in a: yield x` と書くのと同じ結果で、短く書けます。先ほどの `Playlist` も、`yield from self.songs` の 1 行で書けます。

## 実例：大きなログを、少しずつ処理する

あるウェブサイトの、アクセス記録（ログ）を調べる場面を考えます。実際のログは、何百万行にもなり、全部をメモリに載せるのは大変です。そこで、ジェネレータを、**ベルトコンベアのようにつなげて**処理します。1 行ずつ、「読む → 分解する → 絞り込む → 数える」と流します。

まず、練習用の疑似ログを作ります（規則的に作るので、毎回同じ結果になります）。

```python
levels = ["INFO", "INFO", "INFO", "WARN", "ERROR"]
paths = ["/home", "/login", "/search", "/cart"]

with open("access.log", "w", encoding="utf-8") as f:
    for i in range(1000):
        level = levels[i % 5]
        path = paths[i % 4]
        sec = i % 60
        # {sec:02d} は「2 桁にそろえ、足りなければ前を 0 で埋める」書式（5 → 05）
        f.write(f"2026-04-01 12:{(i // 60) % 60:02d}:{sec:02d} {level} {path}\n")

# 最初の 3 行を見てみる
with open("access.log", encoding="utf-8") as f:
    for i, line in enumerate(f):
        if i == 3:
            break
        print(line.strip())
```

1 行は、`日付 時刻 レベル パス` の形です。次の 3 つのジェネレータ関数を作ります。それぞれ、「1 つ受け取って、1 つ出す」ことだけをします。

```python
def read_lines(filename):
    """ファイルを 1 行ずつ出す"""
    with open(filename, encoding="utf-8") as f:
        for line in f:
            yield line.strip()

def parse(lines):
    """各行を、辞書に分解して出す"""
    for line in lines:
        date, time, level, path = line.split()      # split() は、文字列を空白で区切ってリストにする。ここでは 4 つに分ける
        yield {"time": time, "level": level, "path": path}

def only_level(records, level):
    """指定したレベルの記録だけを出す"""
    for rec in records:
        if rec["level"] == level:
            yield rec
```

これらを、つなげます。

```python
lines = read_lines("access.log")
records = parse(lines)
errors = only_level(records, "ERROR")

print(type(errors))     # ジェネレータを作っただけで、まだ何も読んでいない
```

ここまでは、ファイルを 1 行も読んでいません。`errors` から取り出し始めたときに、初めて、全体が動きます。

```python
error_count = 0     # 名前を count にすると、上で import した count を上書きしてしまうので避ける
paths_seen = {}
for rec in errors:
    error_count += 1
    paths_seen[rec["path"]] = paths_seen.get(rec["path"], 0) + 1

print("エラーの数：", error_count)
print("パスごとの数：", paths_seen)
```

取り出された 1 件ごとに、「ファイルから 1 行読む → 分解する → ERROR かどうか調べる」が流れ、途中の結果は、リストとして溜まりません。1000 行でも 1 億行でも、一度にメモリに置くのは数行分なので、メモリの使い方は、ほとんど増えません（数を数える辞書 `paths_seen` は、パスの種類の数だけの大きさです）。各段が 1 つのことだけをするので、後から「WARN だけ数える」「パスで絞る」といった段を足すのも簡単です。

## 例題

### 問1

`for` 文を使わずに、`iter()` と `next()` だけで、`["春", "夏", "秋", "冬"]` を 1 つずつ取り出して、2 つ目まで表示してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、リストから iter() でイテレータを作り、next() で 1 つずつ取り出したいです。答えのコードは書かずに、書く手順だけを、短く教えてください。」

### 問2

`gen = (n for n in range(1, 4))` を作ります。`sum(gen)` を `print` したあと、もう一度 `sum(gen)` を `print` してください。2 つの結果が違う理由を、コメントに 1 行で書いてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python のジェネレータで、sum を 2 回呼ぶと、2 回目が 0 になるのはなぜですか。答えは言わずに、ヒントを 1 つだけください。」

### 問3

`countdown(n)` というジェネレータ関数を作ってください。`n` から `1` まで、1 つずつ減らしながら `yield` します。`list(countdown(5))` が、`[5, 4, 3, 2, 1]` になることを確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、n から 1 まで減らしながら値を出すジェネレータ関数を書きたいです。答えのコードは書かずに、return と yield の違いを、例を使って短く教えてください。」

### 問4

この回の実例のログ（`access.log`）を使って、`only_level` を使わずに、`/cart` へのアクセスだけを出すジェネレータ関数 `only_path(records, path)` を作ってください。`read_lines` と `parse` とつなげて、`/cart` へのアクセスが何件あるかを表示してください（`parse` までの関数は、この回の本文で定義済みです）。件数を数えるには、`cart_count = 0` を用意して、`for` 文の中で `cart_count += 1` を使います。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、ジェネレータ関数を 3 つつなげて、ファイルを 1 行ずつ処理するパイプラインを作っています。答えのコードは書かずに、3 つ目の関数が、2 つ目の関数の出力をどう受け取るかを、短く説明してください。」

## この回のポイント

- `for` 文は、`iter()` でイテレータを作り、`next()` で 1 つずつ取り出し、`StopIteration` で終わる。イテレータは、使い切ると空になる（`map`、`zip`、`enumerate`、開いたファイル、ジェネレータが、これに当たる。リストや `range` は何度でも回せる）。何度も使うなら、`list()` で取っておく
- `yield` を使う関数がジェネレータ関数で、値を出すたびに一時停止し、頼まれたら続きから再開する。内包表記の `[ ]` を `( )` にすると、ジェネレータ式になる。全部を一度に持たないので、大きなデータや、終わりのないデータ（`itertools.count` と `islice`）に向く。`getsizeof` が測るのは、オブジェクト自身の大きさだけ
- 自作のクラスは、`__iter__` を書くと、`for` 文で回せる。ジェネレータをつなげると、「1 つのことだけをする段」を重ねた、メモリに優しい処理の流れが作れる

## 解答

### 問1の解答

```python
seasons = ["春", "夏", "秋", "冬"]
it = iter(seasons)
print(next(it))
print(next(it))
```

`春`、`夏` と出ます。

### 問2の解答

```python
gen = (n for n in range(1, 4))
print(sum(gen))
print(sum(gen))
# 1 回目の sum で、ジェネレータを使い切ったから
```

`6` と、`0` が出ます。1 回目で、ジェネレータから全部取り出してしまい、2 回目は、取り出すものが残っていないので、合計は `0` になります。エラーにならない点にも、注意してください。

### 問3の解答

```python
def countdown(n):
    while n >= 1:
        yield n
        n -= 1

print(list(countdown(5)))
```

`[5, 4, 3, 2, 1]` と出ます。`for i in range(n, 0, -1): yield i` と書いても、同じ結果です。

### 問4の解答

```python
def only_path(records, path):
    for rec in records:
        if rec["path"] == path:
            yield rec

carts = only_path(parse(read_lines("access.log")), "/cart")
cart_count = 0
for rec in carts:
    cart_count += 1
print(cart_count)
```

`250` と出ます。1000 行を、4 つのパスが順番に繰り返すので、`/cart` は、4 分の 1 の 250 件です。ジェネレータは使い切りなので、もう一度数えたいときは、`only_path(...)` を、作り直します。

次の回：第8回「デコレータ（@ で関数に機能を足す）」
