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

# 教材7「アルゴリズムとデータ構造」第6回　並べ替え1

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/06_sorting1.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 選択ソート・バブルソート・挿入ソートの手順が分かり、自分で書ける
- 比べた回数を数えて、3つの方法の手間（O(n²)）と、並び方による違いを確かめられる
- 「安定」な並べ替えとは何かが分かる。`sorted` と `key` を使って、目的に合わせた並べ替えができる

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
- 教材7 第4回「全探索」
- 教材7 第5回「二分探索」

## 並べ替えとは

第5回「二分探索」では、データが小さい順に並んでいることが、二分探索を使う条件でした。この回では、並んでいないリストを、小さい順（**昇順**）に並べる方法を扱います。大きい順は**降順**といいます。

Python には、並べ替えのための `sorted` が、はじめから用意されています（第1回「この教材での AI の使い方」でも名前だけ出てきました）。

```python
scores = [5, 2, 9, 1, 7, 3]
print(sorted(scores))      # 小さい順に並べた、新しいリストを返す
print(scores)              # もとのリストは変わらない
```

`[1, 2, 3, 5, 7, 9]` と、`[5, 2, 9, 1, 7, 3]` が出ます。

`sorted` を呼べば並ぶのに、なぜ自分で書くのでしょうか。理由は3つあります。

- 手順を知ると、`sorted` が何をしているのか、どんなときに遅いのかが分かる
- 「何回比べるか」を数えて、第3回「計算量」で習った O(n²) を、自分の目で確かめられる
- 並べ替えの手順は、ほかのアルゴリズムの部品として何度も出てくる

この回では、まず、考え方が単純な3つの方法を作ります。この3つは、どれも手間が O(n²) です。もっと速い方法は、第8回「並べ替え2」で扱う予定です（その前に、第7回「再帰」があります）。

## 選択ソート：最小のものを先頭へ

トランプを手札で並べるときのように、最初に思いつく方法があります。「残っている中でいちばん小さいものを選んで、先頭に置く」を、くり返す方法です。これを**選択ソート**と呼びます。

1. 位置 0 から最後までの中で、いちばん小さい値の位置を探す
2. その値を、位置 0 の値と入れ替える（これで、位置 0 は確定）
3. 位置 1 から最後までで、同じことをする。位置 2、位置 3、… と進める

値の入れ替えは、`a[i], a[m] = a[m], a[i]` と書きます。右辺のタプル（教材1 第1部 第4回「リストとタプル」）を作ってから、左辺の2つに入れる書き方で、一時的な変数が要りません。

```python
def selection_sort(numbers):
    a = list(numbers)                   # コピーを作る（もとのリストを変えないため）
    n = len(a)
    for i in range(n - 1):              # 位置 i に入れる値を決める
        m = i                           # 今までで、いちばん小さい値の位置
        for j in range(i + 1, n):       # 位置 i+1 から最後まで調べる
            if a[j] < a[m]:
                m = j
        a[i], a[m] = a[m], a[i]         # 位置 i と、最小の位置を入れ替える
    return a

print(selection_sort([5, 2, 9, 1, 7, 3]))
```

`[1, 2, 3, 5, 7, 9]` と出ます。`list(numbers)` はリストのコピーを作ります。コピーしないと、渡したリストそのものが並べ替わってしまいます。

1回ごとの様子を、表示して追います。

```python
def selection_sort_trace(numbers):
    a = list(numbers)
    n = len(a)
    for i in range(n - 1):
        m = i
        for j in range(i + 1, n):
            if a[j] < a[m]:
                m = j
        a[i], a[m] = a[m], a[i]
        print(f"{i + 1}回目：位置{i}に最小の {a[i]} を置いた → {a}")
    return a

selection_sort_trace([5, 2, 9, 1, 7, 3])
```

次のように出ます。

    1回目：位置0に最小の 1 を置いた → [1, 2, 9, 5, 7, 3]
    2回目：位置1に最小の 2 を置いた → [1, 2, 9, 5, 7, 3]
    3回目：位置2に最小の 3 を置いた → [1, 2, 3, 5, 7, 9]
    4回目：位置3に最小の 5 を置いた → [1, 2, 3, 5, 7, 9]
    5回目：位置4に最小の 7 を置いた → [1, 2, 3, 5, 7, 9]

1回目は、最小の 1（位置 3）と、先頭の 5 が入れ替わっています。2回目は、位置 1 がすでに最小の 2 なので、入れ替えても変わりません。n 個のリストなら、n - 1 回で、全体が並びます（最後の1個は、残り1個なので、確かめなくてよいからです）。

### やってみよう

`selection_sort_trace([5, 2, 9, 1, 7, 3])` のリストを `[4, 3, 2, 1]` に変えましょう。1回目に、位置 0 の 4 と、最小の 1 が入れ替わるはずです。確かめたら、元のリストに戻します。

## バブルソート：となりどうしを入れ替える

次は、「となりあう2つを比べて、左のほうが大きければ入れ替える」を、くり返す方法です。左から右へ1回通すと、いちばん大きい値が、泡（バブル）のように右端へ運ばれます。これを**バブルソート**と呼びます。

1. 位置 0 から順に、となり（位置 j と j+1）を比べ、左が大きければ入れ替える。これを右端まで進める（右端に、最大の値が着く）
2. 右端を1つ手前にして、同じことをする
3. 範囲が1個になったら終わり

```python
def bubble_sort(numbers):
    a = list(numbers)
    n = len(a)
    for end in range(n - 1, 0, -1):     # end は、今回調べる範囲の右端の位置（n-1, n-2, ..., 1）
        for j in range(end):            # 位置 0 から end まで、となりどうしを比べる
            if a[j] > a[j + 1]:
                a[j], a[j + 1] = a[j + 1], a[j]
    return a

print(bubble_sort([5, 2, 9, 1, 7, 3]))
```

`range(n - 1, 0, -1)` は、`n - 1` から 1 まで、1ずつ減らして並べる書き方です（教材1 第1部 第7回「繰り返し」の `range` の、3つ目の数が「増やす幅」で、ここでは `-1`）。結果は `[1, 2, 3, 5, 7, 9]` です。

1回通すごとの様子を表示します。

```python
def bubble_sort_trace(numbers):
    a = list(numbers)
    n = len(a)
    for end in range(n - 1, 0, -1):
        for j in range(end):
            if a[j] > a[j + 1]:
                a[j], a[j + 1] = a[j + 1], a[j]
        print(f"{n - end}回目：位置{end}に最大の {a[end]} が着いた → {a}")
    return a

bubble_sort_trace([5, 2, 9, 1, 7, 3])
```

次のように出ます。

    1回目：位置5に最大の 9 が着いた → [2, 5, 1, 7, 3, 9]
    2回目：位置4に最大の 7 が着いた → [2, 1, 5, 3, 7, 9]
    3回目：位置3に最大の 5 が着いた → [1, 2, 3, 5, 7, 9]
    4回目：位置2に最大の 3 が着いた → [1, 2, 3, 5, 7, 9]
    5回目：位置1に最大の 2 が着いた → [1, 2, 3, 5, 7, 9]

3回目で、リスト全体がもう並んでいます。ですが、このコードは、並んだ後も 4回目と 5回目をやっています。この無駄は、後の「比べた回数を数える」の節で直します。

### やってみよう

`bubble_sort_trace([5, 2, 9, 1, 7, 3])` のリストを、最初から並んでいる `[1, 2, 3, 4, 5]` に変えましょう。入れ替えは1回も起きませんが、4回分の表示が出ます。確かめたら、元のリストに戻します。

## 挿入ソート：すでに並んだ部分に入れる

3つ目は、トランプを1枚ずつ手札に入れていくときの方法です。左から、すでに並んでいる部分があり、そこへ次の1つを、ちょうどよい位置に**挿入**（入れる）します。これを**挿入ソート**と呼びます。

1. 位置 0 の1個は、並んでいるとみなす
2. 位置 1 の値を取り出し、それより大きい値を右へ1つずつずらして、空いた所に入れる
3. 位置 2、位置 3、… と、同じことをする

```python
def insertion_sort(numbers):
    a = list(numbers)
    for i in range(1, len(a)):          # 位置 i の値を、左の並んだ部分に入れる
        value = a[i]                    # 取り出した値
        j = i - 1
        while j >= 0 and a[j] > value:  # 左に、value より大きい値がある間
            a[j + 1] = a[j]             # その値を右へ1つずらす
            j -= 1
        a[j + 1] = value                # 空いた所に入れる
    return a

print(insertion_sort([5, 2, 9, 1, 7, 3]))
```

`[1, 2, 3, 5, 7, 9]` と出ます。`while j >= 0 and a[j] > value` は、「左端に着くか、`value` 以下の値に出会うまで」ずらし続ける、という意味です。

1回ごとの様子を表示します。

```python
def insertion_sort_trace(numbers):
    a = list(numbers)
    for i in range(1, len(a)):
        before = a[:i]                  # 入れる前の、並んでいる部分（コピー）
        value = a[i]
        j = i - 1
        while j >= 0 and a[j] > value:
            a[j + 1] = a[j]
            j -= 1
        a[j + 1] = value
        print(f"{i}回目：{value} を {before} の中に入れた → {a}")
    return a

insertion_sort_trace([5, 2, 9, 1, 7, 3])
```

次のように出ます。

    1回目：2 を [5] の中に入れた → [2, 5, 9, 1, 7, 3]
    2回目：9 を [2, 5] の中に入れた → [2, 5, 9, 1, 7, 3]
    3回目：1 を [2, 5, 9] の中に入れた → [1, 2, 5, 9, 7, 3]
    4回目：7 を [1, 2, 5, 9] の中に入れた → [1, 2, 5, 7, 9, 3]
    5回目：3 を [1, 2, 5, 7, 9] の中に入れた → [1, 2, 3, 5, 7, 9]

2回目の 9 は、左の [2, 5] より大きいので、動かずにそのまま入ります。選択ソートと違って、左の部分は「並んではいるが、まだ最終の位置ではない」（後から小さい値が入ってくると、右へずれる）ことに注意します。

### やってみよう

`insertion_sort_trace([5, 2, 9, 1, 7, 3])` のリストを `[1, 2, 3, 4, 5]` に変えましょう。どの回も、値はずらされず、そのまま入ります。確かめたら、元のリストに戻します。

## 比べた回数を数える

第3回「計算量」で、手間は「何回の作業をするか」で数えました。並べ替えでは、「2つの値を比べた回数」を数えるのが、よく使われます。3つの関数に、比べた回数を数える変数 `comparisons` を足します（並べ替えの結果と一緒に返します）。

また、バブルソートには、さきほどの無駄（並んだ後も、左から右へ通し続ける）を直す工夫も入れます。1回通す間に、入れ替えが1回も起きなかったら、もう並んでいるので、そこで終わりにします。

```python
def selection_sort(numbers):
    a = list(numbers)
    n = len(a)
    comparisons = 0
    for i in range(n - 1):
        m = i
        for j in range(i + 1, n):
            comparisons += 1
            if a[j] < a[m]:
                m = j
        a[i], a[m] = a[m], a[i]
    return a, comparisons

def bubble_sort(numbers):
    a = list(numbers)
    n = len(a)
    comparisons = 0
    for end in range(n - 1, 0, -1):
        swapped = False                 # 今回通す間に、入れ替えが起きたか
        for j in range(end):
            comparisons += 1
            if a[j] > a[j + 1]:
                a[j], a[j + 1] = a[j + 1], a[j]
                swapped = True
        if not swapped:                 # 1回も入れ替えなかった：もう並んでいる
            break
    return a, comparisons

def insertion_sort(numbers):
    a = list(numbers)
    comparisons = 0
    for i in range(1, len(a)):
        value = a[i]
        j = i - 1
        while j >= 0:
            comparisons += 1
            if a[j] > value:
                a[j + 1] = a[j]
                j -= 1
            else:
                break                   # value 以下の値に出会った：ここで止める
        a[j + 1] = value
    return a, comparisons

for sort in [selection_sort, bubble_sort, insertion_sort]:
    print(sort.__name__, sort([5, 2, 9, 1, 7, 3]))
```

`selection_sort ([1, 2, 3, 5, 7, 9], 15)`、`bubble_sort ([1, 2, 3, 5, 7, 9], 14)`、`insertion_sort ([1, 2, 3, 5, 7, 9], 11)` と出ます（`sort.__name__` は、関数の名前の文字列です）。選択ソートの 15 回は、5 + 4 + 3 + 2 + 1 です。バブルソートは、4回目に通したとき、入れ替えが1回も起きないので、そこで止まり、5 + 4 + 3 + 2 = 14 回です。

### 並び方で、回数がどう変わるか

n = 10、100、1000 のとき、**すでに小さい順に並んでいるリスト**、**ばらばらのリスト**（乱数で並べたもの。乱数を固定してあるので、毎回同じです）、**大きい順に並んだリスト**で、比べた回数を数えます。`random.Random(0)` は、種 0 で固定した乱数の作り手で、`rng.shuffle(リスト)` はリストの中身をばらばらに並べかえます。`f"{n:<5}"` の `:<5` は「5文字の幅に左寄せ」、`:>8` は「8文字の幅に右寄せ」で、表の列をそろえるための書き方です。

```python
import random

rng = random.Random(0)                  # 乱数の種を固定する

print("n    並び方     選択    バブル  挿入")
for n in [10, 100, 1000]:
    ascending = list(range(n))          # 小さい順
    descending = ascending[::-1]        # 大きい順（[::-1] は、逆の順にしたコピー）
    shuffled = ascending[:]
    rng.shuffle(shuffled)               # ばらばら
    for label, data in [("昇順", ascending), ("ばらばら", shuffled), ("降順", descending)]:
        counts = [sort(data)[1] for sort in [selection_sort, bubble_sort, insertion_sort]]
        print(f"{n:<5}{label:<6}{counts[0]:>8}{counts[1]:>8}{counts[2]:>8}")
```

結果は、次のようになります。

    n    並び方     選択    バブル  挿入
    10   昇順          45       9       9
    10   ばらばら        45      44      32
    10   降順          45      45      45
    100  昇順        4950      99      99
    100  ばらばら      4950    4779    2579
    100  降順        4950    4950    4950
    1000 昇順      499500     999     999
    1000 ばらばら    499500  498905  254885
    1000 降順      499500  499500  499500

ここから、次のことが読み取れます。

- **選択ソートは、並び方に関係なく、いつも同じ回数**です。n = 1000 なら、499500 回です（1 + 2 + ... + 999 = n(n-1)/2）。最後まで調べないと、最小が分からないからです
- **バブルソートと挿入ソートは、すでに並んでいると、n - 1 回**（999 回）ですみます。並んでいるかどうかを確かめるだけだからです
- **降順（いちばん悪い並び）では、3つとも n(n-1)/2 回**です
- **ばらばらのとき、挿入ソートは、およそ半分**（降順の約 1/2）です。入れる値は、平均すると、左の並んだ部分の真ん中あたりまでずらせば止まるからです

n を 10 倍にすると、回数は約 100 倍です（45 → 4950 → 499500）。これが、第3回「計算量」で習った **O(n²)** の増え方です。

### やってみよう

上の表を出すコードの `for n in [10, 100, 1000]:` を `for n in [10, 20, 40]:` に変えて、n を2倍にすると、選択ソートの回数が約4倍になることを確かめましょう（45、190、780）。確かめたら、元の `[10, 100, 1000]` に戻します。

## 安定な並べ替えと、そうでない並べ替え

ここまでは数だけを並べました。次に、「名前と点数」のように、**組になったデータを、点数だけを見て並べる**ことを考えます。点数が同じ人が2人いるとき、その2人の順番はどうなるでしょうか。

並べ替えの前に先に並んでいた順（たとえば、名簿の順）が、同じ点数のあいだで**保たれる**並べ替えを、**安定**（stable）な並べ替えといいます。保たれないことがある並べ替えは、安定ではありません。

次の関数は、組（名前, 点数）を、**点数だけ**を比べて並べます。比べる値を取り出す部分を、`key` という引数で渡せるようにしました。`key=lambda item: item[1]` の `lambda` は、名前のない短い関数を作る書き方で、`item` を受け取って `item[1]` を返します（教材1 第1部 第8回「関数」で習います）。ここでは「組の2番目（点数）を取り出す関数」の意味です。`sorted` の節で、もう一度使います。

```python
def selection_sort_by(items, key):
    a = list(items)
    n = len(a)
    for i in range(n - 1):
        m = i
        for j in range(i + 1, n):
            if key(a[j]) < key(a[m]):
                m = j
        a[i], a[m] = a[m], a[i]
    return a

def bubble_sort_by(items, key):
    a = list(items)
    n = len(a)
    for end in range(n - 1, 0, -1):
        for j in range(end):
            if key(a[j]) > key(a[j + 1]):
                a[j], a[j + 1] = a[j + 1], a[j]
    return a

def insertion_sort_by(items, key):
    a = list(items)
    for i in range(1, len(a)):
        value = a[i]
        j = i - 1
        while j >= 0 and key(a[j]) > key(value):
            a[j + 1] = a[j]
            j -= 1
        a[j + 1] = value
    return a

fruits = [("りんご", 2), ("みかん", 2), ("ぶどう", 1)]     # （名前, 個数）。りんごが先、みかんが後
get_count = lambda item: item[1]                          # 組の2番目を取り出す関数

print(selection_sort_by(fruits, get_count))
print(bubble_sort_by(fruits, get_count))
print(insertion_sort_by(fruits, get_count))
```

次のように出ます。

    [('ぶどう', 1), ('みかん', 2), ('りんご', 2)]
    [('ぶどう', 1), ('りんご', 2), ('みかん', 2)]
    [('ぶどう', 1), ('りんご', 2), ('みかん', 2)]

個数が同じ 2 のりんごとみかんは、もとの順では、りんごが先でした。バブルソートと挿入ソートでは、りんごが先のままです。ところが、**選択ソートでは、みかんが先になりました**。

理由は、選択ソートの入れ替えにあります。1回目に、最小の ぶどう（位置 2）が先頭（位置 0）に入るとき、先頭にいた りんご は、みかんを飛びこえて、位置 2 へ移されます。その結果、みかんより後ろに回ってしまいました。

- **バブルソートは安定**：となりどうしを入れ替えるのは、「左が右より**大きい**」ときだけです。等しいときは入れ替えないので、同じ値の順番が変わりません（`>` を `>=` にすると、安定ではなくなります）
- **挿入ソートは安定**：右へずらすのは、「より**大きい**」値だけです。等しい値は、ずらさずに、その右へ入ります
- **選択ソートは、ふつうの書き方では、安定ではない**：遠くの値と入れ替えるからです

安定かどうかが大切になる場面は、次の節以降で見ます。

### やってみよう

`fruits` の `("りんご", 2), ("みかん", 2)` の順を、`("みかん", 2), ("りんご", 2)` に入れ替えて動かしましょう。バブルソートと挿入ソートでは、今度はみかんが先のまま残るはずです。確かめたら、元の順に戻します。

## sorted と key：実際に使う並べ替え

ふだんは、自分で並べ替えを書かずに、組み込みの `sorted` を使います。`sorted` は、これまでと同じ `key` という引数を持っています。「何を見て並べるか」を、関数で渡します。

```python
words = ["banana", "fig", "apple", "kiwi", "cherry"]

print(sorted(words))                           # 文字の並び（辞書の順）で並べる
print(sorted(words, key=len))                  # 長さの短い順（len は文字数を返す組み込み関数）
print(sorted(words, key=len, reverse=True))    # reverse=True は、降順
print(sorted(words, key=lambda w: w[-1]))      # 最後の1文字の順
```

次のように出ます。

    ['apple', 'banana', 'cherry', 'fig', 'kiwi']
    ['fig', 'kiwi', 'apple', 'banana', 'cherry']
    ['banana', 'cherry', 'apple', 'kiwi', 'fig']
    ['banana', 'apple', 'fig', 'kiwi', 'cherry']

2行目は、`fig`（3文字）、`kiwi`（4文字）と、短い順です。長さ 5 の `apple`、長さ 6 の `banana` と `cherry` では、もとのリストの順（banana、cherry）が保たれています。**`sorted` は安定**だからです。3行目は、`reverse=True` でも、長さが同じ `banana` と `cherry` の、もとの順が保たれています（単に逆順にしているのではありません）。

並べ替えには、`sorted` のほかに、リストそのものを並べ替える `list.sort()` があります。

```python
numbers = [5, 2, 9, 1, 7, 3]
result = numbers.sort()        # numbers そのものが並べ替わる。返す値は None
print(numbers)
print(result)
```

`[1, 2, 3, 5, 7, 9]` と `None` が出ます。`sorted` は新しいリストを返し、`sort()` はリストそのものを変えて、何も返しません。`numbers = numbers.sort()` と書くと、`numbers` が `None` になってしまうので、注意します。

### 複数の基準で並べる

「点数の高い順に、同じ点数なら名前の順に」のように、基準が2つあるときは、`key` に**タプル**を返します。タプルは、先頭から順に比べられます。点数を高い順にしたいので、点数に `-` を付けて、符号を変えます。

```python
students = [("Tanaka", 80), ("Suzuki", 90), ("Sato", 80), ("Takahashi", 90), ("Ito", 70)]

by_score_then_name = sorted(students, key=lambda s: (-s[1], s[0]))
for name, score in by_score_then_name:
    print(name, score)
```

次のように出ます。

    Suzuki 90
    Takahashi 90
    Sato 80
    Tanaka 80
    Ito 70

`-s[1]` は、点数の符号を変えるので、点数が高いほど小さい値になり、先に来ます。同じ点数のあいだは、名前（`s[0]`）の順です。文字列は、`a`、`b`、`c`、… の順（文字コードの順）で比べられます。大文字は小文字より先に来る（`sorted(["b", "a", "B"])` は `['B', 'a', 'b']`）ので、名前の頭文字の大小をそろえておくと安心です。日本語の漢字は、読みの順ではなく文字コードの順になるので、この例では、ローマ字の名前にしています。

### 安定を使って、2段階で並べる

`key` にタプルを使う方法のほかに、**安定な並べ替えを2回かける**方法もあります。順番は、「**弱い基準（同点のときの基準）を先に**、強い基準を後に」です。

```python
step1 = sorted(students, key=lambda s: s[0])                    # 先に、名前の順
step2 = sorted(step1, key=lambda s: s[1], reverse=True)         # 次に、点数の高い順（安定なので、同点では名前の順が残る）
print(step2)
print(step2 == by_score_then_name)                              # タプルの key と同じ結果か
```

`[('Suzuki', 90), ('Takahashi', 90), ('Sato', 80), ('Tanaka', 80), ('Ito', 70)]` と `True` が出ます。2回目の並べ替えが安定でなければ、同点の2人の名前の順が崩れてしまいます。これが、安定であることの価値です。

### やってみよう

上のコードの2行目（`step2 = …` の行）の `reverse=True` を消して、動かしましょう。点数の低い順になりますが、同点の人（Sato と Tanaka、Suzuki と Takahashi）の名前の順は、そのまま保たれているはずです（最後の行は、点数の高い順の結果と比べているので、`False` に変わります）。確かめたら、`reverse=True` を戻します。

### sorted は、どれくらい速いか

`sorted` は、先ほどの3つよりずっと速いはずです。どれくらい速いかを、比べた回数で確かめます。次の `Counted` は、値を包んで、`<` で比べられたときに回数を数えるための入れ物です（`class` は、新しい種類の値を自分で作る書き方で、`__lt__` は、`<` で比べたときに呼ばれる特別な名前の関数です。`sorted` は、`<` だけを使って比べます。ここは、中身が分からなくても、結果だけ見れば大丈夫です）。

```python
import math
import random

class Counted:
    count = 0                           # 比べた回数（全部で共通）
    def __init__(self, value):
        self.value = value
    def __lt__(self, other):            # a < b で呼ばれる
        Counted.count += 1
        return self.value < other.value

rng = random.Random(0)
print("n       sorted の比べた回数   n×log2(n)")
for n in [10, 100, 1000, 10000]:
    data = list(range(n))
    rng.shuffle(data)
    Counted.count = 0
    sorted([Counted(x) for x in data])
    print(f"{n:<8}{Counted.count:>14}{n * math.log2(n):>16.0f}")
```

次のように出ます（乱数を固定してあるので、同じ値になります）。

    n       sorted の比べた回数   n×log2(n)
    10                25              33
    100              537             664
    1000            8664            9966
    10000         120077          132877

n = 1000 で、`sorted` は約 8700 回です。挿入ソートは、ばらばらのリストで約 255000 回でした。n = 10000 でも、約 12 万回ですみます。選択ソートなら 5000 万回ほどです。比べた回数は、n × log₂ n より少し少なく、増え方は第3回「計算量」で出てきた O(n log n) です。Python の `sorted` は、Timsort（ティムソート）という方法を使っています。マージソートという方法に、挿入ソートなどの工夫を組み合わせたもので、比べる回数は、いちばん悪い並びでも O(n log n) です（すでに並んでいるリストなら、n - 1 回ですみます）。O(n log n) の並べ替えは、第8回「並べ替え2」で扱う予定です。

## 実例：試験の成績に順位を付ける

試験の点数が同じ人には、同じ順位を付けます（90、90、80、80、70 なら、1位、1位、3位、3位、5位）。先ほどの `students` を、点数の高い順に並べ、同点の人は、もとの順のまま（名簿の順）にします。`sorted` が安定なので、点数だけを `key` にすれば、同点のあいだは、もとの順のままです。

```python
students = [("Tanaka", 80), ("Suzuki", 90), ("Sato", 80), ("Takahashi", 90), ("Ito", 70)]

ranked = sorted(students, key=lambda s: s[1], reverse=True)    # 点数の高い順（同点は、名簿の順）
rank = 0                  # 今の順位
previous = None           # 1つ前の人の点数
for position, (name, score) in enumerate(ranked, start=1):     # position は 1, 2, 3, ...
    if score != previous:        # 点数が変わったら、順位は「何番目か」に更新する
        rank = position
        previous = score
    print(f"{rank}位  {name}  {score}点")
```

`enumerate(ranked, start=1)` は、リストの要素を、1 から始まる番号と一緒に取り出す書き方です。`for position, (name, score) in …` は、番号と、組（名前, 点数）をそれぞれ別の変数に入れます。結果は、次のとおりです。

    1位  Suzuki  90点
    1位  Takahashi  90点
    3位  Tanaka  80点
    3位  Sato  80点
    5位  Ito  70点

同点の Suzuki と Takahashi、Tanaka と Sato は、`students` に並んでいた順のままです。安定でない並べ替えを使うと、同点の人の順が、名簿の順と入れ替わることがあり、名簿の順を保ちたいときに困ります。

### やってみよう

`students` の `("Sato", 80)` の点数を `90` に変えて、動かしましょう。90 点が3人になり、1位が3人、4位が1人（Ito は 5位）になるはずです。確かめたら、`80` に戻します。

## 例題

### 問1（コードを少し変える）

選択ソートの、比べた回数の版（`selection_sort`、「比べた回数を数える」の節で定義したもの）で、8個のリスト `[8, 7, 6, 5, 4, 3, 2, 1]` を並べ替え、比べた回数を求めてください。先に、n(n-1)/2 の式で予想してから動かします。

```python
def selection_sort(numbers):
    a = list(numbers)
    n = len(a)
    comparisons = 0
    for i in range(n - 1):
        m = i
        for j in range(i + 1, n):
            comparisons += 1
            if a[j] < a[m]:
                m = j
        a[i], a[m] = a[m], a[i]
    return a, comparisons

print(selection_sort([5, 2, 9, 1, 7, 3]))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。選択ソートで、リストの個数が 8 個のとき、比べる回数が何回になるかを知りたいです。答えは言わずに、数え方のヒントを 1 つだけください。」

### 問2（コードを少し変える）

挿入ソートの、比べた回数の版（`insertion_sort`）で、20個の**昇順**のリスト `list(range(20))` と、**降順**のリスト（`list(range(20))[::-1]`）の、比べた回数を求めてください。先に、どちらも予想してから動かします（ヒント：昇順は n - 1 回、降順は n(n-1)/2 回）。

```python
def insertion_sort(numbers):
    a = list(numbers)
    comparisons = 0
    for i in range(1, len(a)):
        value = a[i]
        j = i - 1
        while j >= 0:
            comparisons += 1
            if a[j] > value:
                a[j + 1] = a[j]
                j -= 1
            else:
                break
        a[j + 1] = value
    return a, comparisons

ascending = list(range(5))
print(insertion_sort(ascending)[1])
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。リスト `list(range(20))` を逆の順にしたものを作りたいです。答えは言わずに、作り方のヒントを 1 つだけください。」

### 問3（自分で書く）

文字列のリスト `["pear", "fig", "banana", "kiwi", "apple", "plum"]` を、**文字数の少ない順に、同じ文字数のときは辞書の順（`a`、`b`、`c`、…）に**並べる処理を、`sorted` と `key` で書いてください。結果が `['fig', 'kiwi', 'pear', 'plum', 'apple', 'banana']` になることを、`assert` で確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。sorted の key に、文字数と、文字そのものの 2 つを渡して並べたいです。答えは言わずに、書き方のヒントを 1 つだけください。」

### 問4（自分で書く）

`students = [("Tanaka", 80), ("Suzuki", 90), ("Sato", 80), ("Takahashi", 90), ("Ito", 70)]` を、「**点数の低い順に、同じ点数なら名前の順**」に並べます。`key` にタプルを使う方法と、安定性を使って `sorted` を2回かける方法で、2通りに書き、結果が同じになることを `assert` で確かめてください。2回かけるときは、どちらの基準を先にするかに注意します。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。sorted を 2 回かけて、2 つの基準で並べたいです。答えは言わずに、どちらの基準を先にするかのヒントを 1 つだけください。」

## この回のポイント

- 選択ソート（最小を選んで先頭へ）、バブルソート（となりを入れ替える）、挿入ソート（並んだ部分に入れる）は、どれも手間が O(n²)。n を 10 倍にすると、比べた回数は約 100 倍になる
- 選択ソートは並び方に関係なく同じ回数。バブルソート（入れ替えが無ければ止める工夫つき）と挿入ソートは、すでに並んでいれば n - 1 回ですむ
- 同じ値の順番が保たれる並べ替えが「安定」。バブルソートと挿入ソートは安定、選択ソートは（ふつうの書き方では）安定ではない
- ふだんは `sorted`（新しいリスト）や `list.sort()`（そのリストを変える）を使う。`key` で並べる基準を決め、`reverse=True` で降順にする。`sorted` は安定で、比べる回数は O(n log n)

## 解答

### 問1の解答

```python
print(selection_sort([8, 7, 6, 5, 4, 3, 2, 1]))
print(8 * 7 // 2)                   # n(n-1)/2 の式
```

`([1, 2, 3, 4, 5, 6, 7, 8], 28)` と `28` が出ます。1 回目は 7 回、2 回目は 6 回、…、7 回目は 1 回比べるので、7 + 6 + 5 + 4 + 3 + 2 + 1 = 28 です。選択ソートは、並び方に関係なく、n(n-1)/2 回です。

### 問2の解答

```python
n = 20
ascending = list(range(n))
descending = ascending[::-1]
print(insertion_sort(ascending)[1], n - 1)
print(insertion_sort(descending)[1], n * (n - 1) // 2)
```

`19 19` と `190 190` が出ます。昇順では、どの値も、左の値と1回比べるだけで止まるので、19 回です。降順では、どの値も、左の値すべてと比べ（さらに左端まで着く）、1 + 2 + … + 19 = 190 回です。

### 問3の解答

```python
words = ["pear", "fig", "banana", "kiwi", "apple", "plum"]
result = sorted(words, key=lambda w: (len(w), w))
assert result == ['fig', 'kiwi', 'pear', 'plum', 'apple', 'banana']
print(result)
```

最後の `print` で、`['fig', 'kiwi', 'pear', 'plum', 'apple', 'banana']` が出ます。`key` に `(文字数, 文字列)` のタプルを返すと、まず文字数で、同じなら文字列で、比べられます。4文字の `kiwi`、`pear`、`plum` が、辞書の順に並びます。

### 問4の解答

```python
students = [("Tanaka", 80), ("Suzuki", 90), ("Sato", 80), ("Takahashi", 90), ("Ito", 70)]

by_tuple = sorted(students, key=lambda s: (s[1], s[0]))        # 点数、同点なら名前
step1 = sorted(students, key=lambda s: s[0])                   # 先に、弱い基準（名前）
step2 = sorted(step1, key=lambda s: s[1])                      # 後で、強い基準（点数）
assert step2 == by_tuple
print(step2)
```

最後の `print` で、`[('Ito', 70), ('Sato', 80), ('Tanaka', 80), ('Suzuki', 90), ('Takahashi', 90)]` が出ます。`sorted` は安定なので、2回目に点数で並べても、同点の人は、1回目の名前の順のままです。順番を逆にして、先に点数、後で名前で並べると、名前の順が優先されてしまい、点数の順になりません。

次の回：第7回「再帰」
