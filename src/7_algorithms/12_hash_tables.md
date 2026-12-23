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

# 教材7「アルゴリズムとデータ構造」第12回　辞書と集合はなぜ速いか

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/12_hash_tables.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- `list` の `in` が O(n)、`set` と `dict` の `in` が「ほぼ O(1)」であることを、実測で確かめられる
- ハッシュ表（キーから場所を計算してしまう表）の仕組み（ハッシュ値、余り、衝突、チェイン法、大きくして入れ直す）を説明でき、自分で小さく作れる
- 悪い場合（全部が同じ場所に入る）に O(n) に落ちること、リストをキーにできない理由を説明できる。重複を数える・取り除く、共通部分を求める、といった使い道に、`set` と `dict` を使える

## 先に済ませておく回

- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材7 第1回「この教材での AI の使い方」
- 教材7 第3回「計算量」
- 教材7 第5回「二分探索」
- 教材7 第9回「整数のアルゴリズム」
- 教材7 第10回「配列と連結リスト」
- 教材7 第11回「スタックとキュー」

## 辞書と集合は、なぜ速いのか

教材1 第1部 第5回「辞書と集合」では、`x in 集まり` で「入っているか」を調べられること、辞書は「キー」から値を引けることを習いました。この回では、**それがなぜ速いのか**を、仕組みから見ます。

先に結果を見ます。時間を計る関数を用意します（第10回「配列と連結リスト」と同じ形です）。

```python
import time

def measure(func, *args):
    start = time.perf_counter()
    result = func(*args)
    seconds = time.perf_counter() - start     # かかった秒数
    return result, seconds
```

`*args` は、「いくつでも引数を受け取る」書き方です（第11回「スタックとキュー」でも使いました）。

0 から n - 1 までの整数を、`list`・`set`・`dict` に入れておき、「入っているか」を 200 回調べる時間を比べます。調べる値は、`list` では端から見ていくと最も遅くなるよう、後ろのほうの値にします。

```python
def count_hits(container, queries):
    hits = 0
    for q in queries:
        if q in container:           # 入っているか調べる
            hits += 1
    return hits

for n in [1000, 10000, 100000]:
    data_list = list(range(n))
    data_set = set(data_list)
    data_dict = {x: True for x in data_list}
    queries = [n - 1 - i for i in range(200)]     # 後ろのほうの 200 個の値
    times = []
    for container in (data_list, data_set, data_dict):
        _, seconds = measure(count_hits, container, queries)
        times.append(round(seconds * 1000, 3))    # ミリ秒にして小数 3 桁
    print(f"n={n}  list: {times[0]} ms  set: {times[1]} ms  dict: {times[2]} ms")
```

手元の実行では、次のようになりました（時間は環境や実行のたびに変わります）。

    n=1000  list: 1.301 ms  set: 0.005 ms  dict: 0.005 ms
    n=10000  list: 14.222 ms  set: 0.004 ms  dict: 0.005 ms
    n=100000  list: 145.576 ms  set: 0.007 ms  dict: 0.005 ms

コードの `{x: True for x in data_list}` は、リスト内包表記（教材1 第1部 第7回「繰り返し」）の辞書版で、各 `x` をキー、`True` を値にした辞書を作ります。

`list` は、個数が10倍になると、時間もおよそ10倍になります。端から1つずつ比べるので、`in` は **O(n)** です（第3回「計算量」の線形探索と同じです）。それに対して、`set` と `dict` は、個数が100倍になっても、ほとんど変わりません。「ほぼ **O(1)**」です。「ほぼ」と付ける理由は、後ろの節で見ます。

### やってみよう

`range(200)` を `range(2000)` に変えて、`queries` を 2000 個にしましょう。`list` の時間は、およそ10倍になります。確かめたら、元に戻します。

## ハッシュ表の考え方

`set` と `dict` の速さの秘密は、**ハッシュ表**（hash table）という作りです。考え方は、次のとおりです。

1. 大きさ m の、**箱**の並びを用意する（番号は 0 〜 m - 1）
2. キーから、何らかの計算で**数**を作る（この数を**ハッシュ値**と呼びます）
3. その数を m で割った**余り**を、しまう箱の番号にする（余りは 0 〜 m - 1 のどれかになるので、必ず箱の番号になります。第9回「整数のアルゴリズム」で扱った余りです）
4. 探すときも、同じ計算で箱の番号を出して、**その箱へ直接行く**

本棚で、「題名の頭文字ごとに棚を決めておく」のに似ています。全部の棚を端から見る代わりに、決まった棚だけを見れば済みます。

文字列から数を作る手順を、1つ作ります。`ord(文字)` は、その文字に割り当てられた番号（**文字コード**）を返す関数です。各文字の文字コードを、31 倍しながら足していきます。

```python
def simple_hash(key):
    total = 0
    for ch in key:
        total = total * 31 + ord(ch)     # 前までの値を 31 倍して、この文字を足す
    return total

print(simple_hash("abc"))
```

`ord("a")` は 97、`ord("b")` は 98、`ord("c")` は 99 なので、`(97 × 31 + 98) × 31 + 99` で、`96354` と出ます。同じ文字列からは、いつでも同じ数ができます。

Python に最初からある `hash()` という関数は、これと同じ役目をします。ただし、文字列に対する `hash()` の値は、Python を起動し直すたびに変わります（あとの節で説明します）。そこで、この回の手作りでは、値が毎回同じになる `simple_hash` を使います。

## 手作りしてみる：チェイン法

では、ハッシュ表を作ります。**同じ箱に、別のキーが入ってしまう**ことがあります。これを**衝突**（しょうとつ）と呼びます。箱の数 m より、キーのほうが多ければ、いつかは必ず起きます。そこで、**1つの箱を、リストにして**、同じ箱に入ったものを、その中に並べます。この作り方を**チェイン法**（鎖でつなぐ、の意味）と呼びます。

クラスは、第11回「スタックとキュー」で書いた形です（クラスは、教材1 第2部 第5回「クラス」で詳しく習います）。`put` が「しまう」、`get` が「取り出す」です。

```python
class HashTable:
    def __init__(self, size=8):
        self.size = size                                   # 箱の数 m
        self.buckets = [[] for _ in range(size)]           # 箱：それぞれが空のリスト
        self.count = 0                                     # 入っている個数

    def _index(self, key):
        return simple_hash(key) % self.size                # ハッシュ値を m で割った余り

    def put(self, key, value):
        bucket = self.buckets[self._index(key)]            # しまう箱へ行く
        for pair in bucket:
            if pair[0] == key:                             # 同じキーがあれば、値を書き換える
                pair[1] = value
                return
        bucket.append([key, value])                        # なければ、箱の中に足す
        self.count += 1

    def get(self, key, default=None):
        for k, v in self.buckets[self._index(key)]:        # 同じ計算で、箱へ行って、中を調べる
            if k == key:
                return v
        return default

table = HashTable(8)
for name, price in [("apple", 120), ("banana", 80), ("cherry", 300), ("date", 250), ("elder", 90)]:
    print(name, simple_hash(name) % table.size)            # どの箱に入るか
    table.put(name, price)

for i, bucket in enumerate(table.buckets):
    print(i, bucket)

print(table.get("cherry"), table.get("fig"))
```

`_index` の先頭の `_` は、「クラスの中だけで使う」という習慣の印です。結果は、次のとおりです。

    apple 2
    banana 5
    cherry 1
    date 6
    elder 2
    0 []
    1 [['cherry', 300]]
    2 [['apple', 120], ['elder', 90]]
    3 []
    4 []
    5 [['banana', 80]]
    6 [['date', 250]]
    7 []
    300 None

`apple` と `elder` は、どちらも箱 2 に入りました。これが衝突です。箱 2 の中には、2つが並んでいます。`cherry` を探すときは、`simple_hash("cherry") % 8` で箱 1 へ行き、中の 1 個だけを調べれば済みます。ほかの箱は、見なくてよいのです。無い `fig` も、行った箱の中を調べ終えれば、「無い」と分かります。

「探す手間」は、**箱の中の長さ**で決まります。箱の中が 1 〜 2 個なら、数回の比較で済みます。これが、速さの正体です。

### やってみよう

`HashTable(8)` の `8` を `4` に変えましょう。箱が減るので、同じ箱に入るものが増えます。`16` にすると、どうなるでしょうか。確かめたら、元に戻します。

## 箱がいっぱいになったら、大きくして入れ直す

箱の数 m を一定にして、キーだけ増やしていくと、1つの箱の中が長くなり、探す手間が増えます。そこで、**入っている個数が、箱の数に対して多くなってきたら、箱の数を増やして、全部入れ直します**。

「入っている個数 ÷ 箱の数」を**負荷率**と呼びます。詰まり具合の目安です。負荷率が 0.75 を超えたら、箱を2倍にして、全部のキーを、新しい箱の数で、もう一度しまい直す、ことにします。**箱の数が変わると、余りが変わる**ので、「元の場所のままコピー」ではなく、1個ずつ計算し直す必要があります。

先ほどの `HashTable` を、この動きに対応させます。確かめやすいよう、入れ直した個数の合計を数える `moved`、キーを比べた回数を数える `compares`、ハッシュ値を作る関数を選べる `hash_func` も足します。

```python
class HashTable:
    def __init__(self, size=4, hash_func=simple_hash, max_load=0.75):
        self.size = size
        self.buckets = [[] for _ in range(size)]
        self.count = 0
        self.hash_func = hash_func          # ハッシュ値を作る関数（あとで入れ替える）
        self.max_load = max_load            # この負荷率を超えたら、大きくする
        self.moved = 0                      # 入れ直した個数の合計
        self.compares = 0                   # キーを比べた回数の合計

    def _index(self, key):
        return self.hash_func(key) % self.size

    def load(self):
        return self.count / self.size       # 負荷率

    def _grow(self):
        old_buckets = self.buckets
        self.size *= 2                                      # 箱の数を 2 倍にする
        self.buckets = [[] for _ in range(self.size)]
        for bucket in old_buckets:
            for key, value in bucket:
                self.buckets[self._index(key)].append([key, value])   # 新しい余りで入れ直す
                self.moved += 1

    def put(self, key, value):
        bucket = self.buckets[self._index(key)]
        for pair in bucket:
            self.compares += 1
            if pair[0] == key:
                pair[1] = value
                return
        bucket.append([key, value])
        self.count += 1
        if self.load() > self.max_load:                     # 詰まってきたら大きくする
            self._grow()

    def get(self, key, default=None):
        for k, v in self.buckets[self._index(key)]:
            self.compares += 1
            if k == key:
                return v
        return default
```

整数のキーを 0, 1, 2, ... と入れていって、箱の数が変わるところを表示します。整数用に、「値そのものをハッシュ値にする」関数を使います。

```python
def int_hash(x):
    return x                                # 整数は、値そのものをハッシュ値にする

table = HashTable(4, int_hash)
for i in range(20):
    old_size = table.size
    table.put(i, i)
    if table.size != old_size:
        print(f"{table.count} 個目で、箱を {old_size} → {table.size} に（入れ直した合計 {table.moved} 個）")
```

    4 個目で、箱を 4 → 8 に（入れ直した合計 4 個）
    7 個目で、箱を 8 → 16 に（入れ直した合計 11 個）
    13 個目で、箱を 16 → 32 に（入れ直した合計 24 個）

箱が一杯になる前に、大きくしています。個数を増やして、入れ直した個数の合計を調べます。

```python
for n in [1000, 10000, 100000]:
    table = HashTable(4, int_hash)
    for i in range(n):
        table.put(i, i)
    print(f"n={n}  箱 {table.size}  負荷率 {round(table.load(), 2)}  入れ直し合計 {table.moved}  1個あたり {round(table.moved / n, 2)}")
```

    n=1000  箱 2048  負荷率 0.49  入れ直し合計 1542  1個あたり 1.54
    n=10000  箱 16384  負荷率 0.61  入れ直し合計 12297  1個あたり 1.23
    n=100000  箱 262144  負荷率 0.38  入れ直し合計 196621  1個あたり 1.97

入れ直しは、箱が2倍になるたびに起き、そのとき入っている全部を入れ直します。箱が2倍ずつ増えるので、入れ直す個数も、回ごとにおよそ2倍になります。最後に大きくしたときの個数を k とすると（k は n 以下）、その前の回は約 k/2 個、さらに前は約 k/4 個、… なので、合計は k + k/2 + k/4 + … で、**およそ 2k** です（1 + 1/2 + 1/4 + … は、足すほど 2 に近づきます）。ですから、入れ直しの合計は、**多くても n の 2 倍ほど**です（上の表では、1個あたり 1.23〜1.97 個）。1個を入れるのにならすと、入れ直しの手間は、2回分ほどの一定の量です。第10回「配列と連結リスト」で見た、`list` の `append` が「ならして O(1)」だった理由と、同じ考え方です。足りなくなったら大きく取り直し、そのコピーを、全体で薄く割り振ると、1回あたり一定になります。

負荷率は、大きくした直後は半分（0.75 の半分で、およそ 0.375）に減り、個数が増えると上がり、0.75 を超えるとまた半分に、と、およそ 0.375〜0.75 のあいだを行き来します（上の表の負荷率が 0.38〜0.61 なのは、そのためです）。負荷率が小さく保たれるので、箱の中は短く済みます。

### やってみよう

`HashTable(4, int_hash)` の `max_load` を、`HashTable(4, int_hash, 2.0)` のように 2.0 に変えて、`n=1000` で動かしましょう。大きくする回数が減るので、入れ直しの合計も減りますが、負荷率が上がるので、箱の中が長くなります。確かめたら、元に戻します。

## 悪い場合：全部が同じ箱に入ったら

ここまでの速さは、**キーが箱にまんべんなく散らばる**ことを当てにしていました。もし、**全部のキーが同じ箱に入ったら**、どうなるでしょうか。わざと悪いハッシュ関数（何を入れても 0 を返す）を作って、確かめます。比べた回数も数えます（回数は、環境によらず毎回同じです）。コードの `max(len(bucket) for bucket in table.buckets)` は、箱を1つずつ見て長さを取り出し、その最大を求める書き方です。

```python
def bad_hash(x):
    return 0                                 # 何を入れても 0（全部が箱 0 に入る）

def put_all(table, n):
    for i in range(n):
        table.put(i, i)

def get_all(table, n):
    for i in range(n):
        table.get(i)

for n in [500, 1000, 2000]:
    for label, func in (("良い", int_hash), ("悪い", bad_hash)):
        table = HashTable(4, func)
        _, put_seconds = measure(put_all, table, n)
        table.compares = 0                   # 探すときの比較だけを数え直す
        _, get_seconds = measure(get_all, table, n)
        longest = max(len(bucket) for bucket in table.buckets)
        print(f"n={n} {label}  いちばん長い箱 {longest}  探す比較 {table.compares}  入れる {round(put_seconds * 1000, 1)} ms  探す {round(get_seconds * 1000, 1)} ms")
```

手元の実行では、次のようになりました（時間は環境で変わりますが、比べた回数は毎回同じです）。

    n=500 良い  いちばん長い箱 1  探す比較 500  入れる 0.3 ms  探す 0.1 ms
    n=500 悪い  いちばん長い箱 500  探す比較 125250  入れる 2.8 ms  探す 2.6 ms
    n=1000 良い  いちばん長い箱 1  探す比較 1000  入れる 0.5 ms  探す 0.1 ms
    n=1000 悪い  いちばん長い箱 1000  探す比較 500500  入れる 10.7 ms  探す 10.4 ms
    n=2000 良い  いちばん長い箱 1  探す比較 2000  入れる 1.2 ms  探す 0.2 ms
    n=2000 悪い  いちばん長い箱 2000  探す比較 2001000  入れる 42.4 ms  探す 41.9 ms

悪い場合は、1つの箱の中に n 個が入れた順に並び、探すのは、端から調べる線形探索と同じになります。1個目のキーは1回、2個目は2回、…、n 個目は n 回比べて見つかるので、n 個を全部探すと、比べた回数は 1 + 2 + … + n ＝ n × (n + 1) ÷ 2 回です（n = 500 なら 125250 回）。n が2倍になると、およそ4倍です。1回あたりでは **O(n)** です。

ですから、辞書や集合の `in` は、正確には「**平均して O(1)**、最悪は O(n)」です。「ほぼ O(1)」と書いたのは、このためです。Python の `dict` と `set` は、普通のキーでは箱にばらけるように作られているので、ふつうに使っていて悪い場合に出会うことは、まずありません。ただし、自分で作ったクラスで、ハッシュ値の作り方（`__hash__` というメソッド）を自分で書き、その値がかたよっていると、起こりえます。

散らばり方も見ておきます。文字列 `"key0"` 〜 `"key999"` を `simple_hash` で入れて、箱の中の長さの分布を数えます。

```python
from collections import Counter                 # 数を数える道具（教材1 第1部 第9回「ライブラリを使う」の、import の形）

table = HashTable(4, simple_hash)
for i in range(1000):
    table.put(f"key{i}", i)

lengths = Counter(len(bucket) for bucket in table.buckets)
print(table.size, table.count, round(table.load(), 3))
print(sorted(lengths.items()))                  # （箱の中の長さ, その箱の数）
```

    2048 1000 0.488
    [(0, 1416), (1, 327), (2, 242), (3, 63)]

箱 2048 個に 1000 個を入れて、空の箱が 1416 個、いちばん長い箱で 3 個です。似た名前が並ぶので、`simple_hash` はやや偏っていますが（空の箱が多め）、箱の中は短く、探す手間は数回の比較で済みます。

### やってみよう

`bad_hash` を、`def bad_hash(x): return x % 2` に変えましょう（箱が実質 2 つしか使われません）。「いちばん長い箱」と「探す比較」は、`bad_hash` が 0 のときと比べて、どう変わるでしょうか。確かめたら、元に戻します。

## Python の hash() と、キーにできるもの

ここからは、Python の本物の `hash()` の話です。

```python
print(hash(10))                          # 小さい整数は、ほぼ値そのもの
print(hash(1) == hash(1.0), hash(1) == hash(True))   # 等しいものは、同じハッシュ値
print(hash("abc") == hash("abc"))        # 同じ文字列は、同じ実行の中では、同じハッシュ値
print(hash((1, 2)) == hash((1, 2)))      # tuple も同じ
```

`10`、`True True`、`True`、`True` と出ます。大事な決まりは、「**等しいものは、同じハッシュ値を持たなければならない**」です。`1` と `1.0` は `==` で等しいので、どちらをキーにしても、同じ箱に行きます。（そうでないと、同じキーのはずなのに、別の箱を探して、見つからなくなります。）

整数の `hash()` は、小さい値なら値そのものですが、これは Python の今の作りで、例外もあります（たとえば `hash(-1)` は `-2` です）。値を当てにしないでください。

**文字列の `hash()` は、Python を起動し直すたびに値が変わります**。同じ文字列でも、別の実行では別の値になります。これは、悪意のあるキーを大量に送って、わざと衝突させる攻撃を防ぐための仕組みです（環境変数、つまり Python を起動する前に外から渡しておく設定の `PYTHONHASHSEED` で、固定することもできます）。そのため、この回では、`hash("abc")` の値そのものは表示せず、「同じ実行の中で等しいか」だけを確かめました。値が毎回変わるので、`hash()` の値を、ファイルに保存して後で使うようなことは、してはいけません。

次に、**キーにできるもの・できないもの**を見ます。`list` を `set` に入れたり、`dict` のキーにしようとしたりすると、エラーになります。

```python tags=["raises-exception"]
print(hash((1, 2)))           # tuple は大丈夫（数が出ます）
hash([1, 2])                  # list は、hash を作れない
```

`TypeError: unhashable type: 'list'` と出ます（細かい文言は、Python の版で変わります）。`unhashable` は「ハッシュ値を作れない」の意味です。

```python tags=["raises-exception"]
visited = {(0, 0), (0, 1)}    # tuple の集合は大丈夫
print((0, 1) in visited)
bad = {[0, 0], [0, 1]}        # list の集合は、作れない
```

理由は、`list` が**あとから中身を変えられる**ことにあります。もし、`[1, 2]` をキーにしてしまった後で、中身を `[1, 2, 3]` に書き換えられたら、ハッシュ値が変わるので、しまった箱と、探しに行く箱がずれて、見つからなくなります。そこで Python は、中身を変えられる `list`（や `dict`、`set`）には、**ハッシュ値を作る仕組みを持たせていません**。ハッシュ値が無いので、キーにも集合の要素にもできない、というわけです。中身を変えられない `tuple`（教材1 第1部 第4回「リストとタプル」）、文字列、数は、ハッシュ値を作れるので、キーにできます。座標のように「いくつかの値の組」をキーにしたいときは、`list` ではなく `tuple` にします。ただし、`tuple` がハッシュ値を作れるのは、中身が全部ハッシュ値を作れるときだけです。`(1, [2, 3])` のように、中に `list` が入っていると、やはりキーにできません。

## 実際の Python の dict は、少し違う

ここまでは、考え方を分かりやすくするために、チェイン法で作りました。実際の Python の `dict` と `set` は、細部が違います。

- 衝突したときは、箱の中のリストに足すのではなく、**別の空き箱を探して入れる**作りです（**開番地法**と呼びます）。箱ごとに別のリストを作らないので、その分のメモリー（第10回「配列と連結リスト」）を節約でき、速くもなります
- `dict` は、**入れた順番を覚えています**（Python 3.7 から、決まりになっています）。`set` は、順番を当てにしてはいけません
- 箱を大きくするタイミングや、大きさの増やし方は、**Python の版で変わります**。この回で作ったものとは、数字が合いません

中身は版で変わるので、細部は覚えなくてかまいません。覚えておくのは、「**キーから場所を計算して、直接行く**」「**詰まってきたら大きくして入れ直す**」「**最悪は O(n) だが、普通は O(1)**」の3つです。

入れた順番の例です。

```python
d = {}
for key in ["banana", "apple", "cherry"]:
    d[key] = len(key)
print(list(d))                  # 入れた順番に並ぶ

del d["banana"]                 # 消して、
d["banana"] = 6                 # 入れ直すと、最後に来る
print(list(d))
```

    ['banana', 'apple', 'cherry']
    ['apple', 'cherry', 'banana']

## 使い道

### 重複を数える・取り除く

`dict` に「数」を持たせると、数え上げができます。1回ごとの出し入れが平均して O(1) なので、全体は平均して O(n) です。

```python
words = "to be or not to be that is the question to be".split()   # 空白で区切って、単語のリストにする

counts = {}
for word in words:
    counts[word] = counts.get(word, 0) + 1      # 無ければ 0 から数え始める
print(counts)
print(max(counts, key=counts.get))              # いちばん多い単語（key=counts.get は、数で比べる指定）
```

    {'to': 3, 'be': 3, 'or': 1, 'not': 1, 'that': 1, 'is': 1, 'the': 1, 'question': 1}
    to

`counts.get(word, 0)` は、「`word` が無ければ 0 を返す」呼び方です。重複を取り除くには、`set` が使えます。ただし、`set` は順番を覚えないので、元の順番を残したいときは、`dict.fromkeys` を使います。`dict.fromkeys(words)` は、`words` の各単語をキーにした辞書を作ります（値はすべて `None` で、使いません）。辞書のキーは重ならず、入れた順番を覚えているので、`list(...)` でキーを取り出すと、最初に出た順の、重複のない並びになります。

```python
unique_set = set(words)                          # 順番は当てにできない
unique_ordered = list(dict.fromkeys(words))      # 最初に出た順で、重複なし
print(len(words), len(unique_set))
print(unique_ordered)
```

    12 8
    ['to', 'be', 'or', 'not', 'that', 'is', 'the', 'question']

### 2つの集まりの共通部分

2つの `set` から、共通部分を `&`、合わせた部分を `|`、片方にだけあるものを `-` で求められます。

```python
mon = {"apple", "banana", "cherry", "date"}      # 月曜に買ったもの
tue = {"banana", "date", "elder", "fig"}         # 火曜に買ったもの
print(sorted(mon & tue))                         # 両方の日に買ったもの
print(sorted(mon | tue))                         # どちらかの日に買ったもの
print(sorted(mon - tue))                         # 月曜だけに買ったもの
```

    ['banana', 'date']
    ['apple', 'banana', 'cherry', 'date', 'elder', 'fig']
    ['apple', 'cherry']

（`set` の中身を表示すると順番が実行ごとに変わることがあるので、`sorted` で並べて表示しています。）共通部分は、片方の各要素が、もう片方に入っているかを、平均 O(1) の `in` で調べることになるので、長さが n と m なら、`list` から `set` を作る分を含めても、およそ O(n + m) です。`list` どうしで同じことを `in` で書くと、O(n × m) になります。

## 実例：重複した ID を見つける

名簿に、同じ ID が2回以上入っていないか、調べる場面を考えます。ID は 0〜99999 の乱数で、5000 件、乱数の種は固定します。

`list` に「見た ID」をためていき、`in` で調べる方法と、`set` に変えた方法を比べます。

```python
import random

rng = random.Random(0)                                   # 種を固定した乱数
ids = [rng.randrange(100000) for _ in range(5000)]       # 0〜99999 の乱数を 5000 個

def duplicates_with_list(ids):
    seen = []
    found = set()
    for x in ids:
        if x in seen:                # list の in：O(n)
            found.add(x)
        else:
            seen.append(x)
    return found

def duplicates_with_set(ids):
    seen = set()
    found = set()
    for x in ids:
        if x in seen:                # set の in：ほぼ O(1)
            found.add(x)
        else:
            seen.add(x)
    return found

result_list, seconds_list = measure(duplicates_with_list, ids)
result_set, seconds_set = measure(duplicates_with_set, ids)
print(len(result_list), result_list == result_set)
print(f"list：{round(seconds_list * 1000, 1)} ms   set：{round(seconds_set * 1000, 1)} ms")
```

    101 True
    list：88.9 ms   set：0.2 ms

2回以上出た ID は 101 種類で、どちらの方法でも同じ答えが出ますが、時間は大きく違います。`list` の版は、1件ごとに最大 n 回比べるので、全体で **O(n²)**、`set` の版は平均して **O(n)** です。件数が 5000 から 10 万に増えると、`list` の版は 400 倍、`set` の版は 20 倍の時間になります（計算量からの見積もりで、実測ではありません）。

### 二分探索との使い分け

第5回「二分探索」では、**小さい順に並べた `list`** で、O(log n) で探しました。`set` の平均 O(1) のほうが速いので、「入っているか」だけを知りたいなら、`set` が向いています。ただし、並べた `list` と二分探索のほうが向く場面もあります。

| 知りたいこと | 並べた list ＋ 二分探索（`bisect`） | `set`・`dict` |
| --- | --- | --- |
| 入っているか | O(log n) | ほぼ O(1) |
| 「x 以上で最小の値」（近い値、順番での位置） | `bisect` で O(log n) | できない（全部を調べる O(n)） |
| 小さい順に取り出す | すでに並んでいる | 並べ直しが要る（O(n log n)） |
| 「ある範囲の値」を取り出す | 範囲の端を探して切り出せる | できない（全部を調べる O(n)） |
| 追加 | 並びを保って入れると O(n) | ほぼ O(1) |
| メモリー | 値だけ | 空き箱の分、余分にいる |

要点は、**ハッシュ表は、「等しいか」だけを使う**ので、大小の順番や、「近い値」を扱えない、ということです。「入っているか」「数を数える」「重複をなくす」なら `set` と `dict`、「順番」や「範囲」が要るなら、並べた `list` や、第13回「木と二分探索木」で扱う木、を使います。

## 例題

### 問1

次の `SmallTable`（キーだけをしまう、小さなハッシュ表）と `show` は、箱の数を変えて、箱の中の様子を見る道具です。最後の行の `show(8)` の `8` を `4`、`16` に変えて、**2個以上入った箱がいくつあるか**を、`show` の最後の行で確かめましょう（果物の名前は、5個のままで構いません）。

```python
class SmallTable:
    def __init__(self, size):
        self.size = size
        self.buckets = [[] for _ in range(size)]

    def put(self, key):
        self.buckets[simple_hash(key) % self.size].append(key)

def show(size):
    table = SmallTable(size)
    for name in ["apple", "banana", "cherry", "date", "elder"]:
        table.put(name)
    crowded = sum(1 for bucket in table.buckets if len(bucket) >= 2)
    print(f"箱 {size} 個：2個以上入った箱は {crowded} 個")

show(8)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。ハッシュ表で、箱の数を変えると、同じ箱に入るキーの数が変わる理由を知りたいです。答えは言わずに、5個のキーを4個の箱に入れるとき、必ず同じ箱に入るものが出る理由のヒントを1つだけください。」

### 問2

次の文章の、単語を数える関数 `count_words` を動かして、いちばん多い単語と、その回数を出しましょう。次に、`words` を、自分で好きな文章に変えて、動かしましょう（英語の単語を、空白で区切ります）。

```python
def count_words(words):
    counts = {}
    for word in words:
        counts[word] = counts.get(word, 0) + 1
    return counts

words = "the cat and the dog and the bird".split()
counts = count_words(words)
top = max(counts, key=counts.get)
print(top, counts[top])
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。辞書で単語を数えるとき、`counts.get(word, 0) + 1` と書く理由が分かりません。答えは言わずに、その単語が初めて出たときに何が起きるかを、考えるためのヒントを1つだけください。」

### 問3

2つのリスト `a`、`b` に共通して入っている値を、小さい順のリストで返す関数 `common(a, b)` を、`set` を使って書いてください。同じ値が何回入っていても、結果には1回だけ入れます。

次のような形で書き始めます（これは実行しない見本です。下の空のセルに写してから、続きを書いてください）。

```text
def common(a, b):
    # ここに書いてみよう
    pass

print(common([3, 1, 4, 1, 5], [9, 2, 6, 5, 3, 5]))    # [3, 5] と出るはず
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。2つのリストの共通部分を、set を使って求めたいです。答えは言わずに、list を set に変える方法と、2つの set から共通部分を取り出す書き方のヒントを1つだけください。」

### 問4

この回で作った、チェイン法の `HashTable`（箱の数を増やす版）に、キーを取り除く `remove(key)` を足しましょう。キーが入っていれば取り除いて `True` を、無ければ何もせず `False` を返します。取り除いたら、`count` を 1 減らします（箱を小さくする処理は要りません）。

次のような形で書き始めます（これは実行しない見本です。この回の `class HashTable` の定義のセルを下の空のセルに写してから、`remove` を足してください）。

```text
    def remove(self, key):
        bucket = self.buckets[self._index(key)]
        # ここに書いてみよう：bucket の中から key を探して、見つかったら取り除く
        return False
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。リストの中から、条件に合う要素の位置を探して、その要素を取り除きたいです。答えは言わずに、enumerate を使って位置と要素を同時に取り出し、del で取り除く書き方のヒントを1つだけください。」

## この回のポイント

- `list` の `in` は O(n)、`set` と `dict` の `in` は平均して O(1)（最悪は O(n)）。ハッシュ表は、「キーからハッシュ値を作り、箱の数で割った余りで場所を決めて、直接行く」作りで、同じ箱に入ったとき（衝突）は、箱の中のリストに並べる（チェイン法）
- 詰まってきたら（負荷率が大きくなったら）、箱を2倍にして入れ直す。入れ直しは、ならして O(1)（第10回の `append` と同じ考え方）。全部が同じ箱に入ると、O(n) に落ちる
- 等しいものは同じハッシュ値を持たなければならないので、中身を変えられる `list` はキーにできない（`tuple`、文字列、数はできる）。文字列の `hash()` の値は、実行のたびに変わる。順番や範囲が要るときは、並べた `list` と二分探索（第5回）や木（第13回）を使う

## 解答

### 問1の解答

```python
for size in [4, 8, 16]:
    show(size)
```

    箱 4 個：2個以上入った箱は 2 個
    箱 8 個：2個以上入った箱は 1 個
    箱 16 個：2個以上入った箱は 1 個

箱が少ないと、同じ箱に入るものが増えます。5個のキーを4個の箱に入れると、必ずどこかの箱が2個以上になります（箱の数より、キーのほうが多いからです）。8個から16個に増やしても、2個以上入った箱は1個のままです。`apple` と `elder` は、8 で割っても 16 で割っても、余りが同じ（2 と 10）になるためです。箱を増やすと衝突は減りやすくなりますが、余りがたまたま同じになれば、衝突は起きます。

### 問2の解答

```python
words = "to be or not to be that is the question".split()
counts = count_words(words)
top = max(counts, key=counts.get)
print(top, counts[top])
```

    to 2

`counts.get(word, 0)` は、初めて出た単語では `0` を返すので、`0 + 1` で数え始められます。2回目からは、前の回数に 1 を足します。`max(counts, key=counts.get)` は、回数がいちばん多いキーを返します（同じ回数が複数あるときは、先に入ったほうです）。1語ごとに O(1) なので、全体は O(n) です。

### 問3の解答

```python
def common(a, b):
    return sorted(set(a) & set(b))      # どちらも set にして、共通部分を取り、小さい順に並べる

print(common([3, 1, 4, 1, 5], [9, 2, 6, 5, 3, 5]))
assert common([3, 1, 4, 1, 5], [9, 2, 6, 5, 3, 5]) == [3, 5]
```

    [3, 5]

`set` にすると、同じ値が何回あっても1個になります。共通部分の計算は、長さが n と m なら、およそ O(n + m)、最後の `sorted` は、共通部分の個数を k として O(k log k) です。2つの `list` を二重のくり返しで比べると O(n × m) なので、大きなリストでは、`set` のほうがずっと向いています。

### 問4の解答

```python
class HashTable:
    def __init__(self, size=4, hash_func=simple_hash, max_load=0.75):
        self.size = size
        self.buckets = [[] for _ in range(size)]
        self.count = 0
        self.hash_func = hash_func
        self.max_load = max_load
        self.moved = 0
        self.compares = 0

    def _index(self, key):
        return self.hash_func(key) % self.size

    def load(self):
        return self.count / self.size

    def _grow(self):
        old_buckets = self.buckets
        self.size *= 2
        self.buckets = [[] for _ in range(self.size)]
        for bucket in old_buckets:
            for key, value in bucket:
                self.buckets[self._index(key)].append([key, value])
                self.moved += 1

    def put(self, key, value):
        bucket = self.buckets[self._index(key)]
        for pair in bucket:
            self.compares += 1
            if pair[0] == key:
                pair[1] = value
                return
        bucket.append([key, value])
        self.count += 1
        if self.load() > self.max_load:
            self._grow()

    def get(self, key, default=None):
        for k, v in self.buckets[self._index(key)]:
            self.compares += 1
            if k == key:
                return v
        return default

    def remove(self, key):
        bucket = self.buckets[self._index(key)]
        for i, pair in enumerate(bucket):         # 位置 i と、組を同時に取り出す
            if pair[0] == key:
                del bucket[i]                     # 見つけた位置の組を取り除く
                self.count -= 1
                return True
        return False

table = HashTable()
table.put("apple", 120)
table.put("banana", 80)
print(table.remove("apple"), table.remove("fig"))
print(table.get("apple"), table.get("banana"), table.count)
```

    True False
    None 80 1

`remove` は、`get` と同じ計算で箱へ行き、その中だけを調べます。箱の中は短いので、平均して O(1) です。`for` の途中で `del` したあと、すぐ `return` しているので、位置がずれる心配はありません。

次の回：第13回「木と二分探索木」
