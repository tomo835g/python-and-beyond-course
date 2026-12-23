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

# 教材7「アルゴリズムとデータ構造」第8回　並べ替え2

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/08_sorting2.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- マージソート（半分に分けて、それぞれ並べて、合わせる）とクイックソート（基準の値で分ける）の手順を、再帰で書ける
- 比べた回数を数えて、第6回「並べ替え1」の O(n²) の方法より、O(n log n) の方法が速いことを確かめられる
- クイックソートが遅くなる場合（すでに並んだ入力）と、基準の値（ピボット）の選び方による違いが分かる
- 2つの方法が安定かどうかが分かる。Python の `sorted` との関係が分かる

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
- 教材7 第6回「並べ替え1」
- 教材7 第7回「再帰」

## 速く並べるための考え方

第6回「並べ替え1」の3つの方法（選択ソート・バブルソート・挿入ソート）は、n 個を並べるのに、手間が O(n²) でした。n を 10 倍にすると、比べる回数は約 100 倍です。

この回では、第7回「再帰」で習った「同じ手順を、もっと小さい問題に使う」考え方で、もっと速い方法を作ります。どちらも、**問題を2つに分けて、それぞれを並べる**ところまでは同じで、どこで手間をかけるかが違います。

- **マージソート**：リストを真ん中で2つに分け、それぞれを並べてから、**並んだ2つを1つに合わせる**（手間は、合わせるところにかかる）
- **クイックソート**：基準の値（**ピボット**）を1つ決め、**基準より小さい値と大きい値に分けて**、それぞれを並べる（手間は、分けるところにかかる）

どちらも、比べる回数は、平均して O(n log n) です。第3回「計算量」で見たとおり、n log n は n² よりずっと小さく、n = 1000 なら、約 1 万回と約 100 万回の違いです。

## マージソート：分けて、並べて、合わせる

まず、「**すでに並んでいる2つのリストを、1つの並んだリストに合わせる**」部分を作ります。これを**併合**（マージ）といいます。2つのリストの先頭どうしを比べて、小さいほうを取り出して、結果に足していきます。どちらかが空になったら、もう一方の残りを、そのまま続けて足します。

比べた回数を数えるために、辞書 `counter` を使います（第7回「再帰」の `fib_counted` と同じ形です）。`key` は、第6回「並べ替え1」の `sorted` の `key` と同じで、「何を見て並べるか」を決める関数です。何も渡さなければ、値そのものを比べます。

```python
counter = {"comparisons": 0}            # 比べた回数（関数の外に置いて、関数の中から増やす）

def merge(left, right, key=lambda x: x):
    merged = []                         # 合わせた結果
    i = 0                               # left の、次に見る位置
    j = 0                               # right の、次に見る位置
    while i < len(left) and j < len(right):
        counter["comparisons"] += 1
        if key(left[i]) <= key(right[j]):   # 先頭どうしを比べて、小さいほうを取る
            merged.append(left[i])
            i += 1
        else:
            merged.append(right[j])
            j += 1
    merged.extend(left[i:])             # どちらか一方に残りがあれば、そのまま足す
    merged.extend(right[j:])
    return merged

print(merge([1, 4, 7], [2, 3, 9]))
```

`[1, 2, 3, 4, 7, 9]` と出ます。`extend` は、リストの末尾に、別のリストの要素を全部足すものです。`key(left[i]) <= key(right[j])` の `<=` に注意してください。等しいときは、**左のリストの値を先に**取ります。この理由は、「安定性」の節で出てきます。

次に、これを使って、全体を並べます。リストを真ん中で2つに分け、それぞれを**再帰で**並べ（第7回「再帰」の形）、`merge` で合わせます。

```python
def merge_sort(items, key=lambda x: x):
    if len(items) <= 1:                 # 基本の場合：0個か1個なら、もう並んでいる
        return list(items)
    mid = len(items) // 2
    left = merge_sort(items[:mid], key)     # 前半を並べる
    right = merge_sort(items[mid:], key)    # 後半を並べる
    return merge(left, right, key)          # 並んだ2つを合わせる

counter["comparisons"] = 0
print(merge_sort([5, 2, 9, 1, 7, 3]))
print(counter["comparisons"])
```

`[1, 2, 3, 5, 7, 9]` と、比べた回数 `10` が出ます。基本の場合は、「0個か1個のリストは、もう並んでいる」です。分けていくと、いつか1個になるので、第7回「再帰」で習ったとおり、必ず基本の場合に着きます。

どう動いたかを、第7回「再帰」の追跡と同じように、字下げで表示します。

```python
def merge_sort_trace(items, depth=0):
    indent = "  " * depth
    print(f"{indent}分ける：{items}")
    if len(items) <= 1:
        return list(items)
    mid = len(items) // 2
    left = merge_sort_trace(items[:mid], depth + 1)
    right = merge_sort_trace(items[mid:], depth + 1)
    result = merge(left, right)
    print(f"{indent}合わせる：{left} と {right} → {result}")
    return result

merge_sort_trace([5, 2, 9, 1, 7, 3])
```

次のように出ます。

    分ける：[5, 2, 9, 1, 7, 3]
      分ける：[5, 2, 9]
        分ける：[5]
        分ける：[2, 9]
          分ける：[2]
          分ける：[9]
        合わせる：[2] と [9] → [2, 9]
      合わせる：[5] と [2, 9] → [2, 5, 9]
      分ける：[1, 7, 3]
        分ける：[1]
        分ける：[7, 3]
          分ける：[7]
          分ける：[3]
        合わせる：[7] と [3] → [3, 7]
      合わせる：[1] と [3, 7] → [1, 3, 7]
    合わせる：[2, 5, 9] と [1, 3, 7] → [1, 2, 3, 5, 7, 9]

上から下へ読むと、まず `[5, 2, 9, 1, 7, 3]` が、1個ずつになるまで分けられていきます。そのあと、下から上へ、小さい並んだリストが合わさって、大きくなっていきます。

### やってみよう

`merge_sort_trace([5, 2, 9, 1, 7, 3])` のリストを `[4, 3, 2, 1]` に変えましょう。まず `[4, 3]` と `[2, 1]` に分かれ、それぞれが並んでから、`[3, 4]` と `[1, 2]` が合わさるはずです。確かめたら、元のリストに戻します。

## クイックソート：基準で分ける

もう1つの方法は、最初に**基準の値（ピボット）**を1つ選び、残りを「基準より小さい値」と「基準以上の値」に分けるものです。分けたあと、基準の値は、小さい側の右、大きい側の左、つまり**最終的な位置に置ける**ことが分かります。あとは、小さい側と大きい側を、それぞれ再帰で並べれば終わりです。**クイックソート**と呼びます。

まず、ピボットを「リストの先頭の値」にした、いちばん素直な書き方です。

```python
def quick_sort_first(items):
    if len(items) <= 1:                 # 基本の場合：0個か1個なら、もう並んでいる
        return list(items)
    pivot = items[0]                    # 先頭の値を、基準にする
    rest = items[1:]                    # 基準を除いた残り
    smaller = []                        # 基準より小さい値
    larger = []                         # 基準以上の値
    for x in rest:
        counter["comparisons"] += 1
        if x < pivot:
            smaller.append(x)
        else:
            larger.append(x)
    return quick_sort_first(smaller) + [pivot] + quick_sort_first(larger)

counter["comparisons"] = 0
print(quick_sort_first([5, 2, 9, 1, 7, 3]))
print(counter["comparisons"])
```

`[1, 2, 3, 5, 7, 9]` と、比べた回数 `8` が出ます。このリストでは、マージソートの 10 回より少し少なくなりました。個数が少ないので、大きな違いはありません。分け方を、追跡して見ます。

```python
def quick_sort_trace(items, depth=0):
    indent = "  " * depth
    if len(items) <= 1:
        print(f"{indent}{items}：1個以下なので、そのまま")
        return list(items)
    pivot = items[0]
    smaller = [x for x in items[1:] if x < pivot]
    larger = [x for x in items[1:] if x >= pivot]
    print(f"{indent}{items}：基準 {pivot}、小さい側 {smaller}、大きい側 {larger}")
    return quick_sort_trace(smaller, depth + 1) + [pivot] + quick_sort_trace(larger, depth + 1)

quick_sort_trace([5, 2, 9, 1, 7, 3])
```

次のように出ます。

    [5, 2, 9, 1, 7, 3]：基準 5、小さい側 [2, 1, 3]、大きい側 [9, 7]
      [2, 1, 3]：基準 2、小さい側 [1]、大きい側 [3]
        [1]：1個以下なので、そのまま
        [3]：1個以下なので、そのまま
      [9, 7]：基準 9、小さい側 [7]、大きい側 []
        [7]：1個以下なので、そのまま
        []：1個以下なので、そのまま

`[x for x in items[1:] if x < pivot]` は、条件に合う値だけを集めてリストを作る書き方です（`for` と `if` を1行にまとめたもので、`smaller` を `append` で作るのと同じ結果になります）。最初の基準 5 で、`[2, 1, 3]` と `[9, 7]` に分かれ、それぞれが同じ形で並べられています。

### やってみよう

`quick_sort_trace([5, 2, 9, 1, 7, 3])` のリストを `[3, 1, 2]` に変えましょう。基準 3 で、`[1, 2]` と `[]`（空）に分かれるはずです。確かめたら、元のリストに戻します。

## 比べた回数で、第6回の方法と比べる

3つの方法を、第6回「並べ替え1」と同じやり方で比べます。第6回「並べ替え1」の `insertion_sort`（比べた回数を数える版）を、ここでもう一度定義しておきます（上から順に動かせるようにするためです）。

```python
import random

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

def count_comparisons(sort_function, data):
    counter["comparisons"] = 0          # 回数を 0 に戻してから、並べ替える
    result = sort_function(data)
    assert result == sorted(data)       # 結果が正しいことも確かめる
    return counter["comparisons"]

rng = random.Random(0)                  # 乱数を固定する（毎回同じ結果になる）
print("n      挿入ソート  マージソート  クイックソート（先頭）")
for n in [10, 100, 1000]:
    shuffled = list(range(n))
    rng.shuffle(shuffled)               # ばらばらの並びを作る
    insertion = insertion_sort(shuffled)[1]
    merge_count = count_comparisons(merge_sort, shuffled)
    quick_count = count_comparisons(quick_sort_first, shuffled)
    print(f"{n:<7}{insertion:>10}{merge_count:>14}{quick_count:>14}")
```

結果は、次のようになります。

    n      挿入ソート  マージソート  クイックソート（先頭）
    10             32            21            22
    100          2579           541           664
    1000       254885          8705         11270

n = 1000 で、挿入ソートは約 25 万回、マージソートは約 8700 回、クイックソートは約 1 万 1000 回です。n を 10 倍にしたとき、挿入ソートは約 80〜100 倍（32 → 2579 → 254885）に増えましたが、マージソートは約 16〜26 倍（21 → 541 → 8705）です。これが、O(n log n) の増え方です（n が大きいほど、O(n²) との差は大きくなります）。

### マージソートの回数は、どれくらいか

n log₂ n と比べます。

```python
import math

rng = random.Random(0)                  # 乱数を固定し直す（このセルを動かし直しても、同じ結果になる）
for n in [10, 100, 1000, 10000]:
    shuffled = list(range(n))
    rng.shuffle(shuffled)
    merge_count = count_comparisons(merge_sort, shuffled)
    print(f"n={n:<6} マージソートの回数={merge_count:>7}  n×log2(n)={n * math.log2(n):>9.0f}")
```

次のように出ます。

    n=10     マージソートの回数=     21  n×log2(n)=       33
    n=100    マージソートの回数=    541  n×log2(n)=      664
    n=1000   マージソートの回数=   8705  n×log2(n)=     9966
    n=10000  マージソートの回数= 120488  n×log2(n)=   132877

比べた回数は、n log₂ n より少し少なく、同じくらいの大きさです。理由は、次のように考えると分かります。リストを半分ずつに分けていくと、n 個は、約 `log₂ n` 回の分け方で、1個になります（n = 1000 なら、約 10 段）。そして、どの段でも、全部の値を `merge` で合わせるので、比べる回数は、1段で、およそ n 回以下です。つまり、「約 `log₂ n` 段」×「1段で約 n 回」で、多くても約 n log₂ n 回になります。

### やってみよう

上のコードの `for n in [10, 100, 1000, 10000]:` を `for n in [1000, 2000, 4000]:` に変えて、n を2倍にしたとき、マージソートの回数が、約2倍よりも少しだけ多く増えることを確かめましょう。確かめたら、元に戻します。

## クイックソートが遅くなるとき

クイックソートは、いつも速いわけではありません。**すでに小さい順に並んでいるリスト**で、ピボットを先頭にすると、どうなるでしょうか。先頭の値が最小なので、「小さい側」は空で、「大きい側」に、残り全部が入ります。次も同じです。これが、最後まで続きます。

```python
for n in [10, 50, 100]:
    ascending = list(range(n))          # すでに小さい順に並んでいる
    print(n, count_comparisons(quick_sort_first, ascending), n * (n - 1) // 2)
```

次のように出ます。

    10 45 45
    50 1225 1225
    100 4950 4950

比べた回数は、n(n-1)/2 と同じです。第6回「並べ替え1」の、選択ソートや、降順の挿入ソートと同じ、O(n²) です。**すでに並んでいる入力**は、ふだんのデータによくあるので、これは大きな問題です。降順に並んだリストでも、先頭が最大になるので、同じことが起こります。

しかも、第7回「再帰」で見た、再帰の深さの問題も出てきます。分けるたびに、1個しか減らないので、再帰の深さが n になります。

```python tags=["raises-exception"]
print(quick_sort_first(list(range(2000))))
```

深さが、上限の約 1000 を超えるので、`RecursionError` が出ます。マージソートは、いつも半分に分けるので、深さは O(log n) で、このような心配はありません。

### ピボットの選び方で、回数が変わる

悪い場合は、「ピボットが、いつも最小か最大になってしまう」ことから起こります。ピボットが、**真ん中あたりの値**になれば、リストは、だいたい半分ずつに分かれます。ピボットの選び方には、次のようなものがあります。

- **先頭**：さきほどの方法。並んだ入力に弱い
- **真ん中の位置**：並んだ入力でも、真ん中は中央値（小さい順に並べたときの真ん中の値）なので、きれいに分かれる（ただし、これに弱い並びを作ることもできます）
- **3つの中央値**：先頭・真ん中・最後の3つの値のうち、真ん中の大きさのもの
- **ランダム**：位置を、乱数で選ぶ。どんな入力でも、悪い並びに当たる確率は低い

ピボットを選ぶ部分を、関数として引数に渡せるようにします。`choose` は、リストを受け取って、ピボットの**位置**を返す関数です。

```python
def quick_sort(items, choose, key=lambda x: x):
    if len(items) <= 1:
        return list(items)
    p = choose(items)                   # ピボットの位置を決める
    pivot = items[p]
    rest = items[:p] + items[p + 1:]    # ピボットを除いた残り
    smaller = []
    larger = []
    for x in rest:
        counter["comparisons"] += 1
        if key(x) < key(pivot):
            smaller.append(x)
        else:
            larger.append(x)
    return quick_sort(smaller, choose, key) + [pivot] + quick_sort(larger, choose, key)

pivot_rng = random.Random(1)            # ランダムなピボット用の乱数（固定）

def choose_first(items):
    return 0

def choose_middle(items):
    return len(items) // 2

def choose_median3(items):              # 先頭・真ん中・最後の、真ん中の大きさのものの位置
    positions = [0, len(items) // 2, len(items) - 1]
    positions.sort(key=lambda p: items[p])
    return positions[1]

def choose_random(items):
    return pivot_rng.randrange(len(items))

methods = [("先頭", choose_first), ("真ん中", choose_middle),
           ("3つの中央値", choose_median3), ("ランダム", choose_random)]
```

`positions.sort(key=lambda p: items[p])` は、位置 0・真ん中・最後を、その位置の値の小さい順に並べ、2番目（`positions[1]`）を取ります。

並べ方を3通り（昇順・ばらばら・降順）、ピボットの選び方を4通りにして、比べた回数を表にします。

```python
rng = random.Random(0)                  # ばらばらの並びを作る乱数を、固定し直す
pivot_rng = random.Random(1)            # ランダムなピボットの乱数も、固定し直す
print("n    並び方     マージ  先頭   真ん中  3中央  ランダム")
for n in [100, 200, 400]:
    ascending = list(range(n))
    descending = ascending[::-1]
    shuffled = ascending[:]
    rng.shuffle(shuffled)
    for label, data in [("昇順", ascending), ("ばらばら", shuffled), ("降順", descending)]:
        counts = [count_comparisons(merge_sort, data)]
        for name, choose in methods:
            counts.append(count_comparisons(lambda d: quick_sort(d, choose), data))
        print(f"{n:<5}{label:<6}" + "".join(f"{c:>8}" for c in counts))
```

結果は、次のようになります（`lambda d: quick_sort(d, choose)` は、`choose` を決めた、1つの引数だけの関数を作っています。ばらばらの並びとランダムのピボットは、乱数を使いますが、セルの最初で乱数を固定し直しているので、このセルを動かし直しても、同じ結果になります）。「3中央」は、「3つの中央値」のことです。3つの値からピボットを選ぶときにも値を比べますが、その分は、この表の回数に入れていません。

    n    並び方     マージ  先頭   真ん中  3中央  ランダム
    100  昇順         316    4950     480     480     765
    100  ばらばら       546     621     668     563     631
    100  降順         356    4950     480     480     723
    200  昇順         732   19900    1153    1153    1745
    200  ばらばら      1279    1568    1652    1309    1612
    200  降順         812   19900    1153    1153    1755
    400  昇順        1664   79800    2698    2698    3658
    400  ばらばら      2960    3513    3834    2959    3501
    400  降順        1824   79800    2698    2698    3544

ここから、次のことが読み取れます。

- **先頭をピボットにすると、昇順・降順では n(n-1)/2 回**（n = 400 で 79800 回）で、とても多い。ばらばらのときは、n = 400 で 3513 回で、マージソートの 2960 回より少し多い程度
- **真ん中・3つの中央値・ランダムは、昇順・降順でも、遅くならない**。この表では、n = 400 で、約 2700〜3700 回
- **ばらばらのとき**は、どの選び方でも、n = 400 で約 3000〜3800 回で、79800 回よりずっと少ない。選び方による違いは、この1回の結果だけでは、はっきり言えない
- 昇順・降順でも、マージソートは、n = 400 で約 1700〜1800 回で、並んだ入力でも悪くならない

ばらばらのときの回数は、乱数の種を変えると、変わります。また、「真ん中」でも、わざと悪い並びを作ることはできます。**どんな入力でも、いつも速い**ことを保証したいなら、マージソートのほうが確実です。クイックソートは、平均で速く、ピボットの選び方に気をつけて使う方法です。

### やってみよう

`methods` の中の `("先頭", choose_first)` を、最後の値をピボットにする関数に変えたら、どうなるでしょうか。`choose_last` という関数（`return len(items) - 1`）を作って、昇順のときの回数を調べてみましょう（ヒント：昇順では、最後が最大なので、先頭の場合と同じことが起こります）。確かめたら、`("先頭", choose_first)` に戻します。

## 安定かどうか

第6回「並べ替え1」で、同じ値の順番が保たれる並べ替えを、**安定**と呼びました。マージソートとクイックソートは、どうでしょうか。第6回「並べ替え1」と同じ、「（名前, 個数）」の組を、個数だけを見て並べます。今回は、個数が 2 のものを3つにします。

```python
fruits = [("りんご", 2), ("みかん", 2), ("ぶどう", 1), ("もも", 2), ("なし", 1)]
get_count = lambda item: item[1]        # 組の2番目（個数）を取り出す関数

print(merge_sort(fruits, key=get_count))
print(quick_sort(fruits, choose_first, key=get_count))
print(quick_sort(fruits, choose_middle, key=get_count))
```

次のように出ます。

    [('ぶどう', 1), ('なし', 1), ('りんご', 2), ('みかん', 2), ('もも', 2)]
    [('ぶどう', 1), ('なし', 1), ('りんご', 2), ('みかん', 2), ('もも', 2)]
    [('ぶどう', 1), ('なし', 1), ('もも', 2), ('みかん', 2), ('りんご', 2)]

もとの順で、個数 2 のものは、りんご、みかん、もも、の順でした。

- **マージソートは、もとの順のまま**（りんご、みかん、もも）。`merge` の中で、`<=` と書いたので、等しいときは、左のリスト（もとの順で先のほう）を先に取るからです。`<` と書くと、等しいときに右が先になり、安定ではなくなります
- **ピボットを先頭にしたクイックソートも、この例では、もとの順のまま**
- **ピボットを真ん中にしたクイックソートは、順が入れ替わった**（もも、みかん、りんご）。ピボットと等しい値は、もとの順でピボットより前にあっても、「大きい側」に入れられて、ピボットの後ろに回ります。ここでは、最初のピボットは ぶどう で、このときは りんご、みかん、もも の順は変わりません。次に もも がピボットになって、りんごとみかんが後ろに回り、その次に みかん がピボットになって、りんごが後ろに回りました

クイックソートは、ピボットの選び方などで、同じ値の順が変わることがあります。ここで書いた形に限らず、クイックソートは、ふつうは**安定ではない**とされています（特に、リストの中で値を入れ替えながら並べる書き方では、入れ替えによって、同じ値の順が変わりやすくなります）。安定な並べ替えが必要なら、マージソートのほうが、安心です。

ただし、マージソートには、欠点もあります。`merge` が、結果を入れる新しいリストを作るので、n に比例した、余分な場所が必要です。クイックソートは、（リストの中で入れ替える書き方なら）余分な場所が少なくてすみます。ここで書いたクイックソートは、新しいリストを作る書き方なので、この利点は使っていません。

### やってみよう

`merge` の中の `<=` を `<` に変えて、上のコードをもう一度動かしましょう（`merge` を定義したセルから動かし直します）。マージソートの結果で、個数 2 の3つの順が、どうなるかを見ます。確かめたら、`<=` に戻します。

## sorted との関係

第6回「並べ替え1」の後半で、Python の `sorted` は、Timsort という方法を使っていて、「マージソートに、挿入ソートなどの工夫を組み合わせたもの」と書きました。今回作ったマージソートと、`sorted` の、比べた回数を比べます。`Counted` は、第6回「並べ替え1」と同じ、比べた回数を数える入れ物です（`<` で比べたときだけ、数えます）。

```python
class Counted:
    count = 0                           # 比べた回数（全部で共通）
    def __init__(self, value):
        self.value = value
    def __lt__(self, other):            # a < b で呼ばれる
        Counted.count += 1
        return self.value < other.value

def sorted_comparisons(data):
    Counted.count = 0
    sorted([Counted(x) for x in data])
    return Counted.count

rng = random.Random(0)                  # 乱数を固定し直す
print("n       並び方     sorted  自作マージソート")
for n in [1000, 10000]:
    shuffled = list(range(n))
    rng.shuffle(shuffled)
    ascending = list(range(n))
    for label, data in [("ばらばら", shuffled), ("昇順", ascending)]:
        print(f"{n:<8}{label:<6}{sorted_comparisons(data):>8}{count_comparisons(merge_sort, data):>14}")
```

次のように出ます。

    n       並び方     sorted  自作マージソート
    1000    ばらばら      8650          8703
    1000    昇順         999          4932
    10000   ばらばら    120162        120465
    10000   昇順        9999         64608

ここから、次のことが分かります。

- ばらばらのとき、`sorted` の回数は、自作のマージソートとほぼ同じ（n = 10000 で、どちらも約 12 万回）。同じ O(n log n) の仲間だからです
- **昇順のとき、`sorted` は n - 1 回**（n = 10000 で 9999 回）ですみますが、自作のマージソートは、約 6.5 万回かかります。Timsort は、すでに並んでいる部分を見つけて、それを利用するからです。ふだんのデータには、一部だけ並んでいることが、よくあります
- `sorted` は、安定です（第6回「並べ替え1」）。マージソートの `merge` で、等しいとき左を先に取るのと、同じ性質です

ふだんは、自分で並べ替えを書く必要はなく、`sorted` や `list.sort()` を使います。この回の目的は、`sorted` の中で何が起きているかを、知ることです。「大きなデータでも O(n log n) で並ぶ」「同点の順が保たれる」といった性質を、数字で確かめられるようになりました。

## 実例：成績を、点数の高い順に並べる

第6回「並べ替え1」の `students` を、自作のマージソートで、点数の高い順に並べます。同点のときは、名簿の順を保ちたいので、安定なマージソートが使えます。点数が高い順にするため、`key` で、点数の符号を変えます。

```python
students = [("Tanaka", 80), ("Suzuki", 90), ("Sato", 80), ("Takahashi", 90), ("Ito", 70)]

ranked = merge_sort(students, key=lambda s: -s[1])      # 点数が高いほど、key が小さくなる
for name, score in ranked:
    print(name, score)
print(ranked == sorted(students, key=lambda s: -s[1]))  # sorted と同じ結果か
```

次のように出ます。

    Suzuki 90
    Takahashi 90
    Tanaka 80
    Sato 80
    Ito 70
    True

同点の Suzuki と Takahashi、Tanaka と Sato は、`students` に並んでいた順のままです。`sorted` と同じ結果になりました。

### やってみよう

`students` の `("Sato", 80)` を `("Sato", 95)` に変えて動かしましょう。Sato が先頭に来て、そのあとが Suzuki、Takahashi、Tanaka、Ito の順になるはずです。確かめたら、`80` に戻します。

## 例題

### 問1（コードを少し変える）

`merge` で、`[1, 2, 3, 4]` と `[5, 6, 7, 8]` を合わせたとき、比べた回数は何回でしょうか。また、`[1, 3, 5, 7]` と `[2, 4, 6, 8]` を合わせたときは、何回でしょうか。先に、どちらも予想してから、`counter` を使って確かめてください（ヒント：どちらかのリストが空になるまで、比べます）。

```python
counter["comparisons"] = 0
print(merge([1, 2, 3, 4], [5, 6, 7, 8]))
print(counter["comparisons"])
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。2つの並んだリストを合わせるとき、比べる回数が何回になるか知りたいです。答えは言わずに、数え方のヒントを 1 つだけください。」

### 問2（コードを少し変える）

`quick_sort_first` で、20個の昇順のリスト `list(range(20))` を並べ替えたとき、比べた回数は何回でしょうか。n(n-1)/2 の式で予想してから動かします。次に、`quick_sort(list(range(20)), choose_middle)` では、何回になるでしょうか。

```python
data = list(range(20))
print(count_comparisons(quick_sort_first, data))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。クイックソートで、並んだリストの真ん中をピボットにしたとき、比べる回数が減る理由を知りたいです。答えは言わずに、考え方のヒントを 1 つだけください。」

### 問3（自分で書く）

最後の値をピボットにする関数 `choose_last` を書いて、`quick_sort` に渡してください。100個の昇順のリスト `list(range(100))` と、100個のばらばらのリスト（`random.Random(5)` で `shuffle` したもの）で、比べた回数を調べ、昇順のときが、n(n-1)/2 = 4950 回になることを、`assert` で確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。クイックソートに渡す、リストの最後の位置を返す関数を書きたいです。答えは言わずに、書き方のヒントを 1 つだけください。」

### 問4（自分で書く）

`students` を、自作の `merge_sort` で、「**点数の低い順**に、同点のときは名簿の順（もとの順）のまま」に並べてください。結果が、`sorted(students, key=lambda s: s[1])` と同じになることを、`assert` で確かめてください。次に、`merge` の `<=` を `<` にした版を作って、同点の順がどうなるかを、`students` に同点の組が含まれる例で確かめてください（`merge` の版を2つ書き分けるのが大変なら、`merge_less` という名前の別の関数を作ってもよいです）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。自分で書いたマージソートが、同点の順を保つかどうか確かめたいです。答えは言わずに、確かめ方のヒントを 1 つだけください。」

## この回のポイント

- マージソートは、半分に分けて並べ、並んだ2つを合わせる（`merge`）。クイックソートは、ピボットで小さい側と大きい側に分ける。どちらも再帰で書け、比べる回数は、平均で O(n log n)。n = 1000 で、約 1 万回（第6回「並べ替え1」の方法は約 25 万回）
- クイックソートは、すでに並んだ入力で、ピボットを先頭にすると、O(n²) になり、再帰も深くなる。ピボットは、真ん中・3つの中央値・ランダムなどで選ぶ。マージソートは、どんな入力でも O(n log n)
- マージソートは安定（等しいときは、左を先に取る）。クイックソートは、ふつうは安定ではない。マージソートは、余分なリストが要る
- `sorted` は、Timsort（マージソートに、挿入ソートなどを組み合わせたもの）で、O(n log n) で安定。すでに並んだ部分があれば、さらに速い。ふだんは `sorted` を使う

## 解答

### 問1の解答

```python
counter["comparisons"] = 0
merge([1, 2, 3, 4], [5, 6, 7, 8])
print(counter["comparisons"])

counter["comparisons"] = 0
merge([1, 3, 5, 7], [2, 4, 6, 8])
print(counter["comparisons"])
```

`4` と `7` が出ます。1つ目は、左の 1、2、3、4 が、右の 5 より小さいので、4 回比べると左が空になり、右の残りは、比べずに足されます。2つ目は、左右が交互に取り出されるので、7 回比べて、左の 7 が出たところで、左が空になります（残りの 8 は、比べずに足されます）。合わせるときの比べる回数は、最大で `len(left) + len(right) - 1` 回です。

### 問2の解答

```python
data = list(range(20))
print(count_comparisons(quick_sort_first, data), 20 * 19 // 2)
print(count_comparisons(lambda d: quick_sort(d, choose_middle), data))
```

    190 190
    54

先頭をピボットにすると、昇順では 190 回で、n(n-1)/2 と同じです。真ん中をピボットにすると、並んだリストが、ちょうど真ん中で分かれるので、回数が 54 回と、ずっと少なくなります。

### 問3の解答

```python
def choose_last(items):
    return len(items) - 1

ascending = list(range(100))
shuffled = ascending[:]
random.Random(5).shuffle(shuffled)

ascending_count = count_comparisons(lambda d: quick_sort(d, choose_last), ascending)
shuffled_count = count_comparisons(lambda d: quick_sort(d, choose_last), shuffled)
assert ascending_count == 100 * 99 // 2
print(ascending_count, shuffled_count)
```

    4950 617

昇順では、最後が最大なので、「小さい側」に残り全部が入ります。先頭をピボットにしたときの、降順と同じことが起こるので、n(n-1)/2 = 4950 回です。ばらばらのときは、それよりずっと少なくなります。

### 問4の解答

```python
students = [("Tanaka", 80), ("Suzuki", 90), ("Sato", 80), ("Takahashi", 90), ("Ito", 70)]

by_merge = merge_sort(students, key=lambda s: s[1])
assert by_merge == sorted(students, key=lambda s: s[1])
print(by_merge)

def merge_less(left, right, key):        # <= を < にした版（等しいとき、右を先に取る）
    merged = []
    i = 0
    j = 0
    while i < len(left) and j < len(right):
        if key(left[i]) < key(right[j]):
            merged.append(left[i])
            i += 1
        else:
            merged.append(right[j])
            j += 1
    merged.extend(left[i:])
    merged.extend(right[j:])
    return merged

def merge_sort_less(items, key):
    if len(items) <= 1:
        return list(items)
    mid = len(items) // 2
    return merge_less(merge_sort_less(items[:mid], key), merge_sort_less(items[mid:], key), key)

print(merge_sort_less(students, key=lambda s: s[1]))
```

    [('Ito', 70), ('Tanaka', 80), ('Sato', 80), ('Suzuki', 90), ('Takahashi', 90)]
    [('Ito', 70), ('Sato', 80), ('Tanaka', 80), ('Takahashi', 90), ('Suzuki', 90)]

1つ目は、`sorted` と同じ結果で、同点の Tanaka と Sato、Suzuki と Takahashi が、`students` の順のままです。2つ目は、`<` にしたので、同点のとき、右（もとの順で後のほう）が先に出て、Sato が Tanaka より先に、Takahashi が Suzuki より先になり、安定ではなくなりました。

次の回：第9回「整数のアルゴリズム」
