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

# 教材7「アルゴリズムとデータ構造」第10回　配列と連結リスト

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/10_array_and_linked_list.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 配列（メモリーに並べて置く入れ物）と連結リスト（次への参照でつなぐ入れ物）の違いを、「番号で取り出す」「先頭や途中に入れる」の手間で説明できる
- Python の `list` が中身では「伸び縮みする配列」であることを、実測で確かめられる
- 連結リストをクラスで手作りし、先頭に足す、途中に入れる、消す、といった操作を書ける
- `collections.deque` の使いどころが分かり、`list` と `deque` を場面に応じて選べる

## 先に済ませておく回

- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材7 第1回「この教材での AI の使い方」
- 教材7 第2回「アルゴリズムとは」
- 教材7 第3回「計算量」

## データ構造とは

第9回までは、「どういう手順で解くか」（アルゴリズム）を中心に見てきました。この回からの6回は、「データをどういう形で入れておくか」（**データ構造**）の話です。同じデータでも、入れ物の形によって、「番号で取り出す」「先頭に足す」「途中から消す」といった操作の速さが変わります。操作ごとの手間は、第3回「計算量」の書き方（O(1)、O(n) など）で表します。

この回は、最も基本の2つを比べます。

- **配列**：データを、メモリー（コンピューターの記憶場所）の中に、**隣り合わせに並べて**置く
- **連結リスト**：データを**バラバラの場所**に置き、「次はあそこ」という参照（置き場所を指す印）でつなぐ

時間を計る関数を用意します。第9回「整数のアルゴリズム」と同じ形です。

```python
import time

def measure(func, *args):
    start = time.perf_counter()
    result = func(*args)
    seconds = time.perf_counter() - start     # かかった秒数
    return result, seconds
```

`*args` は、「いくつでも引数を受け取る」書き方です。`measure(関数, 引数1, 引数2)` のように書くと、その関数を呼び出して、結果と秒数の組を返します。この回では、結果は使わず秒数だけを見る場面が多いので、`_, seconds = measure(...)` のように受け取ります。`_` は「使わない値」を入れておく変数名の習慣で、組の1つ目を捨てて、2つ目だけを `seconds` に入れる、という意味です。`for _ in range(100):` の `_` も同じで、番号を使わずに「100回くり返す」という意味になります。実行時間は、使っている環境（パソコンや Colab の状態）で変わります。この回の秒数は、**およその大きさ**として読んでください。

## 配列：番号で取り出すのは速い

配列は、同じ大きさの箱を、メモリーの中に1列に並べたものです。先頭の箱の場所と、箱の大きさが分かっていれば、i 番目の箱の場所は「先頭の場所 ＋ 箱の大きさ × i」の計算で、**すぐに**求まります。だから、「何番目」と指定して取り出す手間は、並んでいる個数 n に関係なく同じです。つまり **O(1)** です。

Python の `list` は、教材1 第1部 第4回「リストとタプル」で習ったとおり、`x[3]` のように番号で取り出せます。中身は、この配列の仕組みです（くわしくは後の節「伸び縮みする配列」で見ます）。ただし、`list` の箱に入っているのは値そのものではなく、「値の置き場所を指す参照」です。参照はどれも同じ大きさなので、中身が数でも文字列でも、箱の大きさはそろっています。個数が違うリストで、真ん中の1個を10万回取り出す時間を計ります。

```python
def get_middle(data, times):
    middle = len(data) // 2
    for _ in range(times):
        data[middle]            # 真ん中の1個を取り出す

for n in [100_000, 1_000_000, 10_000_000]:
    data = list(range(n))
    _, seconds = measure(get_middle, data, 100_000)
    print(n, "個のリスト：", round(seconds, 4), "秒")
```

個数が 100 倍になっても、時間はほとんど変わりません。手元の実行では、どれも 0.001〜0.003 秒ほどでした（環境で変わります。最初の1回だけ少し遅く出ることもあります）。

### やってみよう

`for n in [100_000, 1_000_000, 10_000_000]:` の数を `[10, 1_000, 100_000]` に変えて動かしましょう。小さいリストでも、時間はほぼ同じになります。

## 配列の弱点：先頭や途中に入れると、後ろをずらす

配列は、隙間なく並んでいます。だから、**先頭に1個入れる**には、すでに入っている n 個を、全部1つずつ後ろにずらして、空きを作らなければなりません。ずらす回数は n に比例するので、**O(n)** です。途中に入れる、途中から消す場合も、その後ろをずらすので O(n) です（途中なら平均で n/2 個ずらしますが、O(n) の書き方では、半分や2倍は気にしません）。

一方、**末尾に足す**のは、ずらす必要がありません。空きがあれば、末尾の隣に置くだけです。

`list.insert(0, 値)` は、「0 番目に値を入れる」（先頭に足す）操作です。`list.append(値)` は末尾に足す操作です。n 個を足し終えるまでの時間を比べます。

```python
def fill_by_append(n):
    data = []
    for i in range(n):
        data.append(i)            # 末尾に足す
    return data

def fill_by_insert_front(n):
    data = []
    for i in range(n):
        data.insert(0, i)         # 先頭に足す（毎回、後ろをずらす）
    return data

print("個数    append    insert(0)")
for n in [10_000, 20_000, 40_000]:
    _, t_append = measure(fill_by_append, n)
    _, t_front = measure(fill_by_insert_front, n)
    print(n, round(t_append, 4), round(t_front, 4))
```

手元の実行では、次のようになりました（環境で変わります）。

    個数    append    insert(0)
    10000 0.0001 0.0214
    20000 0.0003 0.0901
    40000 0.0005 0.3511

`append` は、個数が2倍になると時間もおよそ2倍です。n 個を足すので、1回あたりは一定の手間、ということです。`insert(0, …)` は、個数が2倍になると、時間はおよそ **4倍**になりました。1回の手間が n に比例し、それを n 回くり返すので、全体は O(n²) です（第3回「計算量」で見た、2重のくり返しと同じ関係です）。

### やってみよう

`for n in [10_000, 20_000, 40_000]:` を `[10_000, 20_000, 40_000, 80_000]` に変えましょう。`insert(0)` の時間が、また約4倍になる様子を確かめられます（1秒を超えることがあるので、それ以上は大きくしないでください）。

## 伸び縮みする配列：足りなくなったら取り直す

配列は、最初に「何個分」と決めて、メモリーを確保します。では、Python の `list` は、なぜ `append` でいくらでも伸ばせるのでしょうか。

仕組みはこうです。`list` は、**使っている個数より多めの空き**（容量）を持っておきます。`append` で空きがあるうちは、末尾の隣に置くだけです。容量がいっぱいになったら、**もっと大きな場所を新しく取り直し**、中身を全部コピーして、古い場所を捨てます。コピーには O(n) かかりますが、取り直すたびに容量を大きく増やすので、コピーが起きる回数は少なくて済みます。

`sys.getsizeof(x)` は、オブジェクト `x` がメモリーで何バイト使っているかを返します。リストの場合に数えるのは、**入れ物の分**（決まった大きさの見出しと、参照を並べた場所）だけで、中に入っている値そのものの大きさは入りません。参照1個は、ふつうの 64 ビットのパソコンや Colab では 8 バイトです。そこで、空のリストとの差を 8 で割ると、確保している容量（参照を何個分並べられるか）が分かります。これは、Colab などで使われている CPython（いちばん広く使われている Python の本体）の作りに頼った読み方なので、別の Python や版では合わないことがあります。`append` を1個ずつしながら、**容量が変わった**ところだけを出します。

```python
import sys

empty_size = sys.getsizeof([])
data = []
last_capacity = 0
print("個数  容量")
for i in range(100):
    data.append(i)
    capacity = (sys.getsizeof(data) - empty_size) // 8
    if capacity != last_capacity:        # 容量が変わったときだけ出す
        print(len(data), capacity)
        last_capacity = capacity
```

手元の実行では、次のように出ました（版で変わります）。

    個数  容量
    1 4
    5 8
    9 16
    17 24
    25 32
    33 40
    41 52
    ...

1個目を足した時点で 4 個分を確保し、5 個目で足りなくなって 8 個分に、9 個目で 16 個分に、と**段々に**増えています。100 個を足すまでに、容量が変わったのは 11 回だけです。つまり、ほとんどの `append` は、ただ置くだけで済んでいます。

増やし方は、おおまかには「いまの個数に、その一定の割合（手元の版では約8分の1）と少しを足す」形で、個数が大きくなるほど、1回の増え方も大きくなります。**細かい増やし方は、Python の版（CPython の版）で変わる**ので、上の数字は手元の版での例です。

このおかげで、`append` の手間は、たまにコピーが起きる分も平均すると、1回あたり一定になります。これを「**ならして O(1)**」と書きます（「ならす」は、たまにある大きな手間を、全体に薄く割り振って平均すること）。

なぜそうなるかを、**コピーする個数の合計**で考えます。分かりやすく、容量がいっぱいになるたびに 2 倍にするとします。n 個を足し終えるまでのコピーを、最後の取り直しから逆にたどると、最後のコピーは多くても n 個、その前はその半分、さらに前はそのまた半分、……と半分ずつ減っていくので、全部足しても 2n 個を超えません。増やす割合が 2 倍より小さくても（たとえば 1.125 倍でも）、前の取り直しほど小さくなる点は同じで、合計は n の決まった倍数（1.125 倍なら約 9 倍）に収まります。つまり、n 回の `append` のコピーの合計は O(n) で、1回あたりにならすと O(1) です。1回ごとに見ると、コピーが起きた回だけ重くなります。

大事なのは、「いまの大きさに**比例して**増やす」ことです。もし容量を毎回「100 個ずつ」のように**決まった個数**だけ増やすと、取り直しは 100 回に1回で済みますが、コピーする個数は 100、200、300、……と増えていき、合計はおよそ n² / 200 で、O(n²) になってしまいます。取り直しの回数が少ないだけでは足りない、ということです。

### やってみよう

`for i in range(100):` を `for i in range(1000):` に変えて動かしましょう。容量が変わった回数が、個数の割に少ないことが分かります。

## ここまでのまとめ：list の操作の手間

Python の `list` は「伸び縮みする配列」です。主な操作の手間は、次のとおりです。

| 操作 | 手間 |
| --- | --- |
| `x[i]`（番号で取り出す、書き換える） | O(1) |
| `x.append(値)`（末尾に足す） | ならして O(1) |
| `x.pop()`（末尾から取り出す） | O(1) |
| `x.insert(0, 値)`、`x.pop(0)`（先頭に足す、取り出す） | O(n) |
| `x.insert(i, 値)`、`del x[i]`（途中に入れる、消す） | O(n) |
| `値 in x`（探す） | O(n) |

「先頭や途中をいじると遅い」ことが、配列の弱点です。これを避ける別の作りが、次の連結リストです。

## 連結リスト：次への参照でつなぐ

**連結リスト**は、データを入れた**ノード**（節）を、1列につないだものです。各ノードは、2つのものを持ちます。

- 値
- 次のノードへの参照（最後のノードは「次は無い」を表す `None`）

最初のノードは **先頭**（head）と呼び、リスト全体は「先頭のノードへの参照」1つで持ちます。ノードはメモリーのどこにあってもよく、隣り合わせに並べる必要がありません。

```text
head → [10 | ●]→ [20 | ●]→ [30 | None]
```

Python では、ノードを**クラス**で作るのが自然です。クラスは、「データと、それを扱う関数（メソッド）をまとめた、自分用の型」を作る仕組みで、教材1 第2部 第5回「クラス」で習います。まだ習っていなくても、この回では次の4つだけ分かれば足ります。

- `class Node:` で、`Node` という型を作る。`Node(10)` のように呼ぶと、その型の1個（インスタンス）ができる
- `def __init__(self, ...)` は、できたときに最初に動く関数。`self` は「いま作っている、そのもの自身」で、`self.value = 値` と書くと、そのものに値をしまえる
- しまった値は、`node.value` のように、ドットで取り出せる
- クラスの中に `def` で書いた関数（メソッド）は、`linked.push_front(30)` のように、ドットを付けて呼ぶ。このとき `self` には `linked` 自身が自動で入るので、括弧の中には `self` を除いた残りの引数だけを書く

```python
class Node:
    def __init__(self, value, next_node=None):   # next_node=None は引数の初期値（省けば None）
        self.value = value          # 入れるデータ
        self.next = next_node       # 次のノードへの参照（無ければ None）

# 3つのノードを手でつなぐ
c = Node(30)
b = Node(20, c)
a = Node(10, b)

node = a                            # 先頭から辿る
while node is not None:
    print(node.value)
    node = node.next
```

`10`、`20`、`30` と出ます。先頭の `a` から、`next` をたどって `None` に着くまで進みました。これが連結リストの基本の動きです。

次に、連結リスト全体を表すクラス `LinkedList` を作ります。ここでは、この回の操作を全部入れておきます。

```python
class LinkedList:
    def __init__(self):
        self.head = None            # 先頭のノード（空のときは None）
        self.size = 0               # 入っている個数

    def push_front(self, value):
        # 先頭に足す：新しいノードの next を、いまの先頭にして、先頭を入れ替える
        self.head = Node(value, self.head)
        self.size += 1

    def node_at(self, i):
        # i 番目のノードを返す：先頭から i 回、next をたどる
        if i < 0 or i >= self.size:
            return None             # 範囲外の番号なら、ノードは無いので None を返す
        node = self.head
        for _ in range(i):
            node = node.next
        return node

    def insert_after(self, node, value):
        # node の後ろに入れる：新しいノードに、node の次を持たせてから、node の次を新しいノードにする
        # （node が最後のノードなら、node.next は None なので、新しいノードが最後になる）
        node.next = Node(value, node.next)
        self.size += 1

    def delete_after(self, node):
        # node の後ろのノードを消す：node の次を、1つ飛ばして、その次にする
        target = node.next
        if target is None:
            return None             # node が最後のノードなら、消すものが無い
        node.next = target.next
        self.size -= 1
        return target.value

    def to_list(self):
        # 中身を、普通のリストにして返す（確認用）
        result = []
        node = self.head
        while node is not None:
            result.append(node.value)
            node = node.next
        return result
```

使ってみます。

```python
linked = LinkedList()
linked.push_front(30)
linked.push_front(20)
linked.push_front(10)               # 先頭に足すので、あとから足したものが前に来る
print(linked.to_list())

node = linked.node_at(1)            # 1 番目（20 のノード）
linked.insert_after(node, 25)       # 20 の後ろに 25 を入れる
print(linked.to_list())

print(linked.delete_after(node))    # 20 の後ろ（25）を消す
print(linked.to_list())
```

次のように出ます。

    [10, 20, 30]
    [10, 20, 25, 30]
    25
    [10, 20, 30]

端の場合も確かめておきます。空のリストでは `to_list()` は `[]` を返し、範囲外の番号の `node_at` は `None` を返します。最後のノードの後ろを `delete_after` しても、消すものが無いので `None` が返るだけです。なお、`insert_after` と `delete_after` は「あるノードの後ろ」を扱うので、先頭そのものに入れるときは `push_front` を使います（先頭を消す操作は、この回では作っていません）。

```python
empty = LinkedList()
print(empty.to_list(), empty.node_at(0))   # 空のリスト
print(linked.node_at(5))                   # 3 個しかないので、5 番目は無い
last = linked.node_at(2)                   # 最後のノード（30）
print(linked.delete_after(last))           # 後ろが無いので None
print(linked.to_list())                    # 中身は変わらない
```

次のように出ます。

    [] None
    None
    None
    [10, 20, 30]

### 連結リストの操作の手間

各操作で、参照を何回つなぎ替えるか、`next` を何回たどるかを数えます。

- `push_front`：新しいノードを1個作って、先頭を入れ替えるだけ。n に関係なく **O(1)**。配列の `insert(0, …)` が O(n) だったのと対照的
- `insert_after`、`delete_after`：**ノードが分かっていれば**、そのノードの `next` を付け替えるだけ。**O(1)**。後ろをずらす必要がありません
- `node_at(i)`：i 番目に着くまで、先頭から `next` を i 回たどるしかない。**O(i)**、最悪で **O(n)**。配列の `x[i]` が O(1) だったのと対照的

注意してほしいのは、「途中に入れる」「途中を消す」が O(1) なのは、**入れる場所のノードがすでに手元にあるとき**だけ、ということです。「何番目に入れたい」から始めると、そのノードまで辿る O(n) が先に必要です。

### やってみよう

先ほどのセルの `linked.push_front(10)` の行を、`linked.push_front(5)` に変えて、全体を動かしましょう。先頭の値が 5 に変わります。`linked.node_at(1)` の `1` を `0` に変えると、何が変わるかも確かめてください。

## 実測：連結リストは、先頭に足すのが速い

配列の弱点だった「先頭に足す」を、連結リストと比べます。同じ n 個を、先頭に足し続けるときの時間です。

```python
def fill_linked_front(n):
    linked = LinkedList()
    for i in range(n):
        linked.push_front(i)
    return linked

print("個数    list.insert(0)    連結リスト push_front")
for n in [10_000, 20_000, 40_000]:
    _, t_list = measure(fill_by_insert_front, n)
    _, t_linked = measure(fill_linked_front, n)
    print(n, round(t_list, 4), round(t_linked, 4))
```

手元の実行では、次のようになりました（環境で変わります）。

    個数    list.insert(0)    連結リスト push_front
    10000 0.0214 0.0015
    20000 0.0893 0.0032
    40000 0.3488 0.0061

連結リストのほうは、個数が2倍になると時間も約2倍です（1回あたり一定の手間です）。`list.insert(0, …)` は約4倍になっていきます。個数がもっと増えれば、差はさらに開きます。

次は逆に、「i 番目を取り出す」です。配列は O(1)、連結リストは O(n) のはずです。

```python
def get_by_list(data, times):
    middle = len(data) // 2
    for _ in range(times):
        data[middle]

def get_by_linked(linked, times):
    middle = linked.size // 2
    for _ in range(times):
        linked.node_at(middle)

n = 100_000
data = list(range(n))
linked = fill_linked_front(n)
_, t_list = measure(get_by_list, data, 100)
_, t_linked = measure(get_by_linked, linked, 100)
print("list の x[i]            ：", round(t_list, 6), "秒")
print("連結リストの node_at(i) ：", round(t_linked, 6), "秒")
```

真ん中の要素を 100 回取り出す時間は、手元の実行では、`list` が 0.000003 秒ほど、連結リストが 0.05 秒ほどでした（環境で変わります）。とても小さい数は、`3e-06` のような形で出ることがあります。これは 3 × 10⁻⁶、つまり 0.000003 のことです（`e-06` は「小数点を左に 6 けた動かす」という意味）。10万個の真ん中まで、毎回 5万回 `next` をたどるためです。**1万倍ほどの差**になります。

最後に、「途中に入れる」を比べます。連結リストは、入れる場所のノードを**先に1回だけ**見つけておき、その後ろに 1000 回入れます。`list` は、同じ位置（真ん中）に 1000 回 `insert` します。

```python
def insert_middle_list(data, times):
    middle = len(data) // 2
    for i in range(times):
        data.insert(middle, i)

def insert_after_linked(linked, node, times):
    for i in range(times):
        linked.insert_after(node, i)

n = 100_000
data = list(range(n))
linked = fill_linked_front(n)
node = linked.node_at(n // 2)       # 場所のノードを、先に見つけておく（ここは O(n)）

_, t_list = measure(insert_middle_list, data, 1000)
_, t_linked = measure(insert_after_linked, linked, node, 1000)
print("list.insert(真ん中)  ：", round(t_list, 5), "秒")
print("連結リスト insert_after：", round(t_linked, 5), "秒")
```

手元の実行では、`list` が 0.02 秒ほど、連結リストが 0.0001 秒ほどでした（環境で変わります）。ノードが分かっていれば、連結リストの挿入は速く、個数が増えても変わりません。ただし、そのノードを見つけるのに O(n) かかる場面なら、全体では連結リストが有利とは限りません。

### やってみよう

直前のセル（真ん中に入れる比較）と、その前のセル（真ん中の取り出しの比較）の両方で、`n = 100_000` を `n = 200_000` に変えて動かしましょう。`list.insert(真ん中)` の時間は約2倍に、連結リストの `insert_after` はほとんど変わらないことを確かめます。取り出しの比較では、`list` の `x[i]` はほとんど変わらず、連結リストの `node_at` は約2倍になります。

## 双方向の連結リストと deque

先ほどの連結リストは、`next` しか持たないので、一方向にしかたどれません。たとえば「このノードを消したい」ときも、**1つ前のノード**が分からないと、`delete_after` が使えません。

そこで、**前のノードへの参照 `prev`** も持たせたものが、**双方向の連結リスト**です。

```text
[None | 10 | ●]⇄[● | 20 | ●]⇄[● | 30 | None]
```

箱の左が `prev`、真ん中が値、右が `next` です。先頭のノードの `prev` と、最後のノードの `next` は `None` です。

ノードの前後の両方を持つので、「このノードを消す」が、**そのノードだけ分かれば O(1)** でできます。前のノードの `next` と、次のノードの `prev` を付け替えるだけです。

```python
class DNode:
    def __init__(self, value):
        self.value = value
        self.prev = None            # 前のノードへの参照
        self.next = None            # 次のノードへの参照

def remove_node(node):
    # node を、前後のつながりから外す（前後が無い端のときも動く）
    if node.prev is not None:
        node.prev.next = node.next
    if node.next is not None:
        node.next.prev = node.prev

# 10 ⇄ 20 ⇄ 30 を手でつなぎ、真ん中の 20 を外す
a, b, c = DNode(10), DNode(20), DNode(30)
a.next, b.prev = b, a
b.next, c.prev = c, b

remove_node(b)
print(a.next.value, c.prev.value)   # 10 の次と、30 の前
```

`30 10` と出ます。10 の次が 30 に、30 の前が 10 になりました。ここではノードを手でつないだだけなので、`remove_node` は前後のつながりを直すだけです。リスト全体として先頭や末尾のノードを覚えておく作りにしたときは、端のノードを外したら、その先頭や末尾も直す必要があります。

さらに、先頭と末尾の**両方**への参照を持たせると、両端に足す、両端から取る、がどちらも O(1) になります。

Python には、これに当たる道具が標準で入っています。`collections` モジュール（教材1 第1部 第9回「ライブラリを使う」で習った `import` で呼び出せる、標準ライブラリの1つ）の **`deque`**（「デック」と読みます。double-ended queue、両端キューの略）です。

```python
from collections import deque

d = deque([10, 20, 30])
d.append(40)            # 右端（末尾）に足す
d.appendleft(5)         # 左端（先頭）に足す
print(d)

print(d.pop())          # 右端から取り出す
print(d.popleft())      # 左端から取り出す
print(d)
```

次のように出ます。

    deque([5, 10, 20, 30, 40])
    40
    5
    deque([10, 20, 30])

`append`、`appendleft`、`pop`、`popleft` は、**どれも O(1)** です。`list` で先頭を出し入れする（`insert(0, …)`、`pop(0)`）と O(n) だったのと違い、両端なら速く出し入れできます。

`deque` の中身は、ブロック（小さな配列）を、双方向につないだ形、と説明されることが多いです。1個ずつをつなぐ連結リストより、まとめて持つ分、メモリーの使い方でも速さでも有利になります。ただし、Python の説明書が約束しているのは「両端の出し入れが速い」といった性質で、**細かい作りは、Python の版で変わりうる**ものです。この回では、その性質のほうを覚えてください。

先頭から取り出すだけの時間を、`list.pop(0)` と `deque.popleft()` で比べます。

```python
def drain_list(n):
    data = list(range(n))
    while data:                     # 空になるまで（空のリストは「偽」として扱われる）
        data.pop(0)                 # 先頭から取り出す（残りを毎回ずらす）

def drain_deque(n):
    d = deque(range(n))
    while d:                        # 空になるまで
        d.popleft()                 # 先頭から取り出す

print("個数    list.pop(0)    deque.popleft")
for n in [20_000, 40_000, 80_000]:
    _, t_list = measure(drain_list, n)
    _, t_deque = measure(drain_deque, n)
    print(n, round(t_list, 4), round(t_deque, 4))
```

手元の実行では、`list.pop(0)` は 20000 個で 0.02 秒ほど、80000 個で 0.4 秒ほどと、個数が2倍になるごとに約4倍に増えました。`deque.popleft` は、どれも 0.01 秒未満でした（環境で変わります）。

ただし、`deque` にも弱点があります。`d[i]` のような番号指定は、両端に近いところなら速いのですが、**真ん中に近いほど遅くなり**、O(n) です（Python の説明書にもそう書かれています）。`list` の `x[i]` のように、どこでも O(1) とはいきません。「両端の出し入れ」に特化した入れ物、と考えてください。

### やってみよう

`d = deque([10, 20, 30])` を `d = deque([10, 20, 30], maxlen=3)` に変えて動かしましょう。`maxlen` は、入れられる最大の個数です。いっぱいのときに足すと、**反対側の端から自動で押し出されます**。結果がどう変わるか、観察してください（`append(40)` で左端の 10 が、`appendleft(5)` で右端が押し出されます）。

## 実例：「直近の5件」を覚えておく

ウェブサイトの「最近見たページ」や、チャットの「直近のメッセージ」のように、**最新のいくつかだけ**を覚えておき、古いものから捨てたい場面があります。`deque` の `maxlen` を使うと、自分で捨てる処理を書かずに作れます。

```python
history = deque(maxlen=5)           # 最新の 5 件だけ覚える

pages = ["トップ", "検索", "商品A", "商品B", "カート", "注文", "完了"]
for page in pages:
    history.append(page)            # 6 件目以降は、左端（一番古いもの）が自動で消える
    print(list(history))
```

5 件までは増えていき、6 件目の「注文」を足した時点で、いちばん古い「トップ」が消えます。「完了」を足すと、次に古い「検索」も消えます。最後は `['商品A', '商品B', 'カート', '注文', '完了']` です。

## どちらを使うか

ここまでの比べ方をまとめます。

| 操作 | 配列（Python の `list`） | 連結リスト（手作り） | `deque` |
| --- | --- | --- | --- |
| 番号で取り出す | O(1) | O(n) | O(n)（端に近ければ速い） |
| 末尾に足す | ならして O(1) | O(n)（末尾を持たない作りの場合） | O(1) |
| 先頭に足す | O(n) | O(1) | O(1) |
| 末尾から取る | O(1) | O(n)（一方向の場合） | O(1) |
| 先頭から取る | O(n) | O(1) | O(1) |
| ノードが分かっていて、その後ろに入れる・消す | （そもそもノードが無い） | O(1) | （使えない） |

選ぶときの目安です。

- **たいていは `list` で十分です。** 番号で取り出せて、末尾に足す・取るのも速く、Python のあらゆる場面で使えます
- **先頭（左端）の出し入れが多いなら `deque`** を使います。順番待ちの行列のように、「後ろに足して、前から取る」使い方に合います（次の第11回「スタックとキュー」で使います）
- **手作りの連結リストは、仕組みを知るためのもの**です。Python では、1個ずつ `Node` というオブジェクトを作るのでメモリーを多く使い、1つ1つの操作も Python のコードで動くので、Python の中で速く動くように作られている `list` や `deque` より遅くなることが多いです。実際に連結リストを書くのは、仕組みを学ぶときや、「ノードを手にしたまま、途中に入れる・消す」を O(1) でやりたい特別な場面（それを内部で使うデータ構造を自作するときなど）に限られます

「どれが一番速いか」は、何を何回するかで変わります。まず自分のやりたい操作を、第3回「計算量」の書き方で書き出して、その操作が多いほうに合う入れ物を選びます。

## 例題

### 問1（コードを少し変える）

「伸び縮みする配列」の節のコードを使って、`append` を **1000 回**したときに、容量が**何回**変わるかを数えてください。先に、「100 回までで 11 回だったので、1000 回なら、〇回くらい」と予想してから動かします。

```python
empty_size = sys.getsizeof([])
data = []
last_capacity = 0
changes = 0                         # 容量が変わった回数
for i in range(100):
    data.append(i)
    capacity = (sys.getsizeof(data) - empty_size) // 8
    if capacity != last_capacity:
        changes += 1
        last_capacity = capacity
print(changes)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。Python の list に append を何回もしたとき、容量が増える回数が、個数よりずっと少ない理由が腑に落ちません。答えは言わずに、容量が毎回 1 ずつ増える場合と比べて考えるヒントを 1 つだけください。」

### 問2（コードを少し変える）

`deque.appendleft` と `list.insert(0, …)` で、先頭に n 個を足し終えるまでの時間を、`n = 20_000` と `n = 40_000` で比べてください。先に、それぞれの時間が、n が2倍になると何倍になりそうか、予想してから動かします。

```python
def fill_deque_front(n):
    d = deque()
    for i in range(n):
        d.appendleft(i)
    return d

for n in [20_000]:
    _, t_list = measure(fill_by_insert_front, n)
    _, t_deque = measure(fill_deque_front, n)
    print(n, round(t_list, 4), round(t_deque, 4))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。list.insert(0, x) と deque.appendleft で、先頭に足す個数を2倍にしたとき、時間の増え方が何倍になるかを予想したいです。答えは言わずに、『1回の手間』と『回数』に分けて考えるヒントを 1 つだけください。」

### 問3（自分で書く）

連結リスト `linked` の中で、「値 `value` が最初に見つかったノードを返す（無ければ `None` を返す）」関数 `find(linked, value)` を書いてください。`LinkedList` クラスは書き直さず、クラスの外の関数として書きます。手間は、O(1) と O(n) のどちらになるでしょうか。

次のような形で書き始めます（これは実行しない見本です。下の空のセルに写してから、続きを書いてください）。

```text
def find(linked, value):
    # ここに書いてみよう
    pass

test = LinkedList()
for v in [30, 20, 10]:
    test.push_front(v)              # 10 → 20 → 30
print(find(test, 20).value)         # 20 と出るはず
print(find(test, 99))               # None と出るはず
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。連結リストで、先頭から順に next をたどって、条件に合うノードを探す関数を書きたいです。答えは言わずに、while 文で何を条件にするか、ヒントを 1 つだけください。」

### 問4（自分で書く）

連結リストの並びを**逆にする**関数 `reverse(linked)` を書いてください。ノードの値は動かさず、**各ノードの `next` を付け替えて**逆にします。たとえば 10 → 20 → 30 が、30 → 20 → 10 になります。新しいノードは作りません。手間は何になるでしょうか。

次のような形で書き始めます（これは実行しない見本です。下の空のセルに写してから、続きを書いてください）。

```text
def reverse(linked):
    # ここに書いてみよう
    pass

test = LinkedList()
for v in [30, 20, 10]:
    test.push_front(v)              # 10 → 20 → 30
reverse(test)
print(test.to_list())               # [30, 20, 10] と出るはず
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。連結リストの向きを逆にするには、各ノードの next を前のノードに向け直せばよいと聞きました。答えは言わずに、next を書き換える前に、次のノードを別の変数に取っておく必要がある理由を、考えるヒントを 1 つだけください。」

## この回のポイント

- 配列は、番号で取り出すのが O(1)。先頭や途中への挿入と削除は、後ろをずらすので O(n)。Python の `list` は「伸び縮みする配列」で、足りなくなると、いまの大きさに比例して大きく取り直すので、末尾に足すのは、ならして O(1)
- 連結リストは、ノードを参照でつなぐ。先頭に足す、ノードが分かっていればその後ろに入れる・消すは O(1) だが、i 番目に着くには O(n)。`deque` は両端の出し入れが O(1) で、真ん中の番号指定は O(n)
- Python では、たいていは `list` で十分。先頭の出し入れが多いなら `deque`。手作りの連結リストは、仕組みを知るためのもの。どれを使うかは、「何の操作を何回するか」で決める

## 解答

### 問1の解答

```python
empty_size = sys.getsizeof([])
data = []
last_capacity = 0
changes = 0
for i in range(1000):
    data.append(i)
    capacity = (sys.getsizeof(data) - empty_size) // 8
    if capacity != last_capacity:
        changes += 1
        last_capacity = capacity
print(changes)
```

`range(100)` を `range(1000)` に変えるだけです。結果は版によって変わりますが、手元では、100 回までは 11 回、1000 回までは 28 回でした。個数は 10 倍になっても、取り直しの回数は、3倍にもなっていません。取り直すたびに、容量を「いまの大きさに比例して」増やすので、個数が大きくなるほど、次の取り直しまでの間が長くなるからです。毎回 1 ずつ増やす作りなら、1000 回の `append` で 1000 回取り直し、そのたびに中身をコピーすることになります（コピーの合計は O(n²) です）。

### 問2の解答

```python
def fill_deque_front(n):
    d = deque()
    for i in range(n):
        d.appendleft(i)
    return d

for n in [20_000, 40_000]:
    _, t_list = measure(fill_by_insert_front, n)
    _, t_deque = measure(fill_deque_front, n)
    print(n, round(t_list, 4), round(t_deque, 4))
```

手元では、`list.insert(0, …)` が 0.09 秒ほどから 0.35 秒ほどへ、約4倍になりました。`deque.appendleft` は、0.0003 秒ほどから 0.0006 秒ほどへ、約2倍です（環境で変わります。とても短い時間は、ぶれが大きくなります）。`insert(0, …)` は、1回の手間が n に比例し、それを n 回くり返すので、全体は O(n²) で、n が2倍なら約4倍です。`appendleft` は、1回の手間が一定で、全体は O(n) なので、n が2倍なら約2倍です。

### 問3の解答

```python
def find(linked, value):
    node = linked.head
    while node is not None:
        if node.value == value:
            return node             # 最初に見つかったノードを返す
        node = node.next
    return None                     # 最後まで見つからなかった

test = LinkedList()
for v in [30, 20, 10]:
    test.push_front(v)
print(find(test, 20).value)
print(find(test, 99))
```

    20
    None

先頭から順にたどり、値が一致したノードを返します。見つからなければ、`None` に着いて、ループが終わります。最悪で全部のノードを見るので、手間は **O(n)** です（`list` で `値 in x` や `x.index(値)` が O(n) なのと同じです）。

### 問4の解答

```python
def reverse(linked):
    previous = None                 # 逆にした部分の先頭（最初は無し）
    node = linked.head
    while node is not None:
        following = node.next       # 付け替える前に、次のノードを取っておく
        node.next = previous        # 向きを逆にする
        previous = node
        node = following
    linked.head = previous          # 新しい先頭は、もとの最後のノード

test = LinkedList()
for v in [30, 20, 10]:
    test.push_front(v)
reverse(test)
print(test.to_list())
assert test.to_list() == [30, 20, 10]
```

    [30, 20, 10]

ノードを1個ずつ見て、`next` を1つ前のノードに向け直します。向き直す前に `following` に次のノードを取っておかないと、つながりが切れて、先が分からなくなります。各ノードを1回ずつ見るだけなので、手間は **O(n)** です。

次の回：第11回「スタックとキュー」
