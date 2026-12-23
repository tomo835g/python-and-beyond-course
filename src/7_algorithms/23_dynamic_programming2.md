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

# 教材7「アルゴリズムとデータ構造」第23回　動的計画法2

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/23_dynamic_programming2.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 第21回「貪欲法」で貪欲法が外れたナップサック問題を、2次元の表で正しく解き、どの品物を選んだかも求められる
- 2つの文字列の「最長共通部分列」と「編集距離（文字の違いの数）」を、表を埋めて求められる
- 表の大きさから、動的計画法の手間を見積もれる。ナップサックの手間が、品物の数だけでなく、重さの制限の「大きさ」にも比例することが分かる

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
- 教材7 第4回「全探索」
- 教材7 第7回「再帰」
- 教材7 第21回「貪欲法」
- 教材7 第22回「動的計画法1」

## 準備

この回で使う道具を、先に読み込みます。`combinations` は、第4回「全探索」で使った、選び方の組を全部作る道具、`random` は乱数です（import の形は教材1 第1部 第9回「ライブラリを使う」）。

```python
import random
from itertools import combinations
```

## ナップサック問題を、表で解く

第21回「貪欲法」で、貪欲法が外れる問題として、**ナップサック問題**を見ました。重さの制限があるナップサックに、品物を入れます。品物は、それぞれ「重さ」と「価値」を持っていて、**1つを、そのまま入れるか、入れないか**です。入れた品物の**価値の合計を、できるだけ大きく**したいのです。第21回の例は、本（重さ 6、価値 30）、水筒（5、24）、カメラ（5、24）で、重さの制限は 10 でした。貪欲法は本を選んで価値 30 になり、全探索の答えは、水筒とカメラの 48 でした。「このような問題は、第23回『動的計画法2』で、別のやり方で解きます」と書きました。その約束を、ここで果たします。

別のやり方とは、第22回「動的計画法1」の、**状態と遷移**で考えることです。品物を、先頭から順に、1つずつ「入れるか、入れないか」決めていくと考えます。

- 状態：`table[i][w]` = **最初の i 個の品物だけを使って**、重さの合計を **w 以下**にしたときの、価値の合計の最大
- 初期値：品物が 0 個なら、価値は 0。つまり `table[0][w] = 0`
- 遷移：i 番目の品物（重さ `weight`、価値 `value`）を、「入れない」か「入れる」かの、どちらかです。
    - 入れない：最初の i-1 個だけで、重さ w 以下の最大なので、`table[i - 1][w]`
    - 入れる（`weight <= w` のときだけ）：残りの重さ `w - weight` で、最初の i-1 個から選んだ最大に、`value` を足した、`table[i - 1][w - weight] + value`
    - 大きいほうを取ります
- 順序と答え：i を 1 から順に増やして行ごとに埋め、`table[品物の数][重さの制限]` が答え

「最後の1手」を考える、という第22回の見方で言えば、「最後の品物を入れたか、入れなかったか」です。重さは、整数で表せるものとします（表の列の番号にするためです）。

```python
def knapsack_table(items, capacity):
    """items は (名前, 重さ, 価値) の list（重さは整数）。表 table[i][w] を返す"""
    n = len(items)
    table = [[0] * (capacity + 1) for _ in range(n + 1)]     # 0 行目は、品物が 0 個。全部 0
    for i in range(1, n + 1):
        name, weight, value = items[i - 1]                    # i 番目の品物
        for w in range(capacity + 1):
            table[i][w] = table[i - 1][w]                     # 入れない場合
            if weight <= w:                                   # 入る重さなら、入れる場合と比べる
                table[i][w] = max(table[i][w], table[i - 1][w - weight] + value)
    return table


items = [("本", 6, 30), ("水筒", 5, 24), ("カメラ", 5, 24)]   # (名前, 重さ, 価値)
capacity = 10

table = knapsack_table(items, capacity)
for i, row in enumerate(table):
    print(i, row)
```

次のように出ます。

    0 [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
    1 [0, 0, 0, 0, 0, 0, 30, 30, 30, 30, 30]
    2 [0, 0, 0, 0, 0, 24, 30, 30, 30, 30, 30]
    3 [0, 0, 0, 0, 0, 24, 30, 30, 30, 30, 48]

左の数が、「最初の何個の品物を使うか」、右の並びが、重さの制限が 0, 1, 2, …, 10 のときの、価値の最大です。いちばん下の行の右端、`table[3][10]` が **48** で、全探索の答えと同じです。

表を、行ごとに読んでみましょう。1 行目（本だけ）は、重さの制限が 6 以上で、はじめて 30 になります。2 行目で水筒が加わると、制限 5 で 24 になります。3 行目で、制限 10 のとき、水筒とカメラの 24 + 24 = 48 が、本だけの 30 を上回って、入れ替わります。貪欲法は、重さあたりの価値がいちばん高い本を入れたら、取り消しませんでしたが、この表は、**重さの制限ごとに、入れる・入れないの両方を比べている**ので、本を選ばない道も、見落としません。

### やってみよう

上の `items` と `capacity` は書き換えずに、新しい変数で試します。次のセルを動かして、表を1行ずつ見てみましょう。右下のマスの値が、どの品物の組で作られているかを、手で考えて確かめてください。そのあと、品物の重さや価値を自分で変えて、表がどう変わるか見てみましょう。

```python
my_items = [("地図", 3, 5), ("ノート", 4, 6), ("傘", 5, 9)]
for i, row in enumerate(knapsack_table(my_items, 8)):
    print(i, row)
```

## 選んだ品物を、復元する

価値の最大だけでなく、**どの品物を入れればよいか**も知りたくなります。表を作り終えたあと、答えのマスから、**逆にたどる**と分かります。第22回「動的計画法1」の硬貨で、最後に使った硬貨を覚えて、たどったのと同じ考え方です。ここでは、新しく何かを覚えなくても、表そのものから分かります。

`table[i][w]` が、`table[i - 1][w]` と**同じ値**なら、i 番目の品物は、入れなくても同じ価値になるので、入れていません。**違う値**なら、入れたことで価値が増えたはずなので、入れています。入れたなら、重さを `weight` だけ引いて、i-1 番目に進みます。

```python
def knapsack_choose(items, capacity):
    """価値の合計が最大になる入れ方（名前の list）と、その価値を返す"""
    table = knapsack_table(items, capacity)
    chosen = []
    w = capacity
    for i in range(len(items), 0, -1):                        # 最後の品物から、逆にたどる
        if table[i][w] != table[i - 1][w]:                    # 値が変わった：i 番目を入れた
            name, weight, value = items[i - 1]
            chosen.append(name)
            w -= weight                                       # 残りの重さの制限
    chosen.reverse()                                          # 逆にたどったので、並びを戻す
    return chosen, table[len(items)][capacity]


print(knapsack_choose(items, capacity))
```

`(['水筒', 'カメラ'], 48)` と出ます。

正しいかどうかを、全探索と突き合わせます。全探索は、品物の入れ方を全部（`combinations` で）作って、重さが制限以内のものから、価値の最大を探します。乱数で作った小さい例で、価値の最大が一致するか、さらに、選んだ品物が本当に制限以内で、価値の合計が合っているかも、確かめます。乱数は、固定します。`random.Random(0)` は、最初の状態を決めた乱数の道具で、`rng.randint(a, b)` は、`a` 以上 `b` 以下の整数を1つ返します（第22回「動的計画法1」でも使いました）。

```python
def knapsack_brute(items, capacity):
    """全探索で、価値の合計の最大を返す"""
    best = 0
    for k in range(len(items) + 1):
        for group in combinations(items, k):
            if sum(it[1] for it in group) <= capacity:        # 重さが、制限以内
                best = max(best, sum(it[2] for it in group))
    return best


rng = random.Random(0)                                        # 乱数を固定する
for _ in range(300):
    n = rng.randint(0, 7)
    random_items = [("x" + str(k), rng.randint(1, 8), rng.randint(1, 20)) for k in range(n)]
    cap = rng.randint(0, 20)
    names, value = knapsack_choose(random_items, cap)
    assert value == knapsack_brute(random_items, cap)
    info = {name: (weight, val) for name, weight, val in random_items}   # 名前から (重さ, 価値) を引く辞書
    assert sum(info[x][0] for x in names) <= cap              # 選んだものは、制限以内
    assert sum(info[x][1] for x in names) == value            # 価値の合計も、合っている
print("ランダムな 300 通りの例で、表と全探索が一致しました")
```

`ランダムな 300 通りの例で、表と全探索が一致しました` と出ます。

### やってみよう

`knapsack_choose(my_items, 8)` と、`knapsack_choose(my_items, 12)` を表示して、重さの制限を変えると、選ぶ品物がどう変わるか、見てみましょう（`my_items` は、前の「やってみよう」のセルで作ったものです。動かしていなければ、先にそのセルを動かしてください）。

## 表を、1次元にする：場所を減らす工夫

ナップサックの表は、`(品物の数 + 1) × (重さの制限 + 1)` のマスがあります。ところが、`table[i]` の行を決めるのに使うのは、**1つ前の行 `table[i - 1]` だけ**です。そこで、行を1本だけ用意して、品物ごとに**上書き**していけば、場所が節約できます。価値の最大だけが知りたいときに、使えます（選んだ品物の復元には、表全体が要るので、そのままは使えません）。

ただし、1つだけ、注意があります。`best[w]` を上書きするとき、`best[w - weight]` は、**まだ上書きされていない（1つ前の行の）値**でなければなりません。`best[w - weight]` は、`best[w]` より左（番号が小さい側）にあります。そこで、`w` を**大きいほうから小さいほうへ**、順に更新します。こうすれば、`best[w]` を更新する時点で、それより左は、まだ上書きされていません。

```python
def knapsack_1d(items, capacity, descending=True):
    """価値の最大だけを、1本の list で求める。descending=False は、わざと逆の順で更新する（比べるため）"""
    best = [0] * (capacity + 1)                                    # best[w]：重さ w 以下の最大
    for name, weight, value in items:
        if descending:
            order = range(capacity, weight - 1, -1)                # 大きいほうから
        else:
            order = range(weight, capacity + 1)                    # 小さいほうから（逆）
        for w in order:
            best[w] = max(best[w], best[w - weight] + value)
    return best[capacity]


print(knapsack_1d(items, capacity))

# わざと、更新の順を逆にして、比べる
charm = [("お守り", 3, 10)]                                        # 品物は 1 つだけ（重さ 3、価値 10）
print(knapsack_1d(charm, 9), knapsack_1d(charm, 9, descending=False))
```

`48` のあと、`10 30` と出ます。品物が1つだけなら、価値の最大は 10 のはずです。小さいほうから更新すると、**更新した値を、同じ品物で、もう一度使ってしまう**ので、3 個入れて 30 になります（「同じ品物を、何個でも入れてよい」問題の答えになってしまいます）。大きいほうから更新すると、1つ前の行の値を使うことになり、1 個までに保たれます。

正しさは、さっきと同じように、ランダムな小さい例で確かめます。

```python
rng = random.Random(1)                                        # 乱数を固定する
for _ in range(300):
    n = rng.randint(0, 7)
    random_items = [("x" + str(k), rng.randint(1, 8), rng.randint(1, 20)) for k in range(n)]
    cap = rng.randint(0, 20)
    assert knapsack_1d(random_items, cap) == knapsack_brute(random_items, cap)
print("1次元の版も、全探索と一致しました")
```

`1次元の版も、全探索と一致しました` と出ます。品物が多く、重さの制限が大きい問題で、場所を気にするときの工夫です。まずは、2次元の表を、しっかり使えるようになることを優先してください。

## 最長共通部分列：2つの文字列の、似ている部分

次は、**文字列が2つ**ある問題です。**部分列**とは、文字列から、いくつかの文字を取り出して、**元の順番のまま**並べたものです（連続していなくてもかまいません）。たとえば、`ABCBDAB` から、2番目の `B`、3番目の `C`、4番目の `B`、7番目の `B` を取り出した `BCBB` は、部分列です。順番を入れ替えた `BBBC` は、部分列ではありません。**2つの文字列に共通する部分列のうち、いちばん長いもの**が、**最長共通部分列**（LCS。Longest Common Subsequence）です。

`ABCBDAB` と `BDCABA` の、最長共通部分列は、どれくらいの長さでしょうか。全部の部分列を調べると、文字列の長さ n に対して、部分列は `2 ** n` 個もあるので、長くなると大変です。そこで、表を使います。

文字列 `a` と `b` について、

- 状態：`table[i][j]` = `a` の**先頭から i 文字**と、`b` の**先頭から j 文字**の、最長共通部分列の長さ
- 初期値：どちらかが 0 文字なら、共通部分列は空なので、`0`
- 遷移：`a[i - 1]` と `b[j - 1]`（それぞれの、i 文字目と j 文字目）を見ます。
    - **同じ文字**なら、その文字を共通部分列の最後に使えるので、`table[i - 1][j - 1] + 1`
    - **違う文字**なら、`a` の i 文字目を使わない `table[i - 1][j]` か、`b` の j 文字目を使わない `table[i][j - 1]` の、大きいほう
- 順序と答え：`i` を小さい順、その中で `j` を小さい順に埋めて、`table[len(a)][len(b)]` が答え

文字が同じとき、`table[i - 1][j - 1] + 1` だけでよい（上や左のマスと比べなくてよい）のは、文字列に 1 文字足しても、共通部分列は高々 1 文字しか長くならないからです。上のマス `table[i - 1][j]` も、左のマス `table[i][j - 1]` も、斜め左上のマスに 1 文字足した場合なので、斜め左上 + 1 より大きくはなりません。念のため、あとで、全探索との突き合わせでも確かめます。

```python
def lcs_table(a, b):
    """文字列 a, b の最長共通部分列の長さの表 table[i][j] を返す"""
    table = [[0] * (len(b) + 1) for _ in range(len(a) + 1)]      # 0 行目と 0 列目は 0（初期値）
    for i in range(1, len(a) + 1):
        for j in range(1, len(b) + 1):
            if a[i - 1] == b[j - 1]:
                table[i][j] = table[i - 1][j - 1] + 1             # 同じ文字：斜め左上 + 1
            else:
                table[i][j] = max(table[i - 1][j], table[i][j - 1])   # 違う文字：上か左の、大きいほう
    return table


a, b = "ABCBDAB", "BDCABA"
table = lcs_table(a, b)
print("      " + "  ".join(b))                                    # 見出し：b の文字を、間を空けて並べる
for i, row in enumerate(table):
    label = a[i - 1] if i > 0 else " "                            # 行の見出し：a の文字
    print(label, row)
print("長さ：", table[len(a)][len(b)])
```

次のように出ます。

          B  D  C  A  B  A
      [0, 0, 0, 0, 0, 0, 0]
    A [0, 0, 0, 0, 1, 1, 1]
    B [0, 1, 1, 1, 1, 2, 2]
    C [0, 1, 1, 2, 2, 2, 2]
    B [0, 1, 1, 2, 2, 3, 3]
    D [0, 1, 2, 2, 2, 3, 3]
    A [0, 1, 2, 2, 3, 3, 4]
    B [0, 1, 2, 2, 3, 4, 4]
    長さ： 4

見出しの行の `"  ".join(b)` は、`b` の文字を、空白 2 つをはさんでつなげた文字列を作ります（`"".join(...)` なら、何もはさまずにつなげます）。右下の `4` が答えです。行は `a` の先頭からの文字数、列は `b` の先頭からの文字数に対応しています（先頭の行と列は、0 文字の場合です）。

長さだけでなく、**共通部分列そのもの**も、復元できます。ナップサックと同じく、答えのマス `table[len(a)][len(b)]` から逆にたどります。

- `a[i - 1]` と `b[j - 1]` が同じ文字なら、その文字を使って、斜め左上へ（`i` も `j` も 1 減らす）
- 違うなら、値が大きいほうの隣（上か左）へ。同じなら、どちらでもかまいません（ここでは上へ）

```python
def lcs_string(a, b):
    """最長共通部分列の 1 つを、文字列で返す"""
    table = lcs_table(a, b)
    i, j = len(a), len(b)
    chars = []
    while i > 0 and j > 0:
        if a[i - 1] == b[j - 1]:
            chars.append(a[i - 1])                                # 共通の文字として使う
            i -= 1
            j -= 1
        elif table[i - 1][j] >= table[i][j - 1]:
            i -= 1                                                # 上へ
        else:
            j -= 1                                                # 左へ
    chars.reverse()                                               # 逆にたどったので、並びを戻す
    return "".join(chars)                                         # 文字の list を、1 つの文字列にする


print(lcs_string(a, b))
```

`BCBA` と出ます（最長共通部分列は、1 つに決まるとは限りません。どれを返すかは、同じ値のときの選び方で変わります）。

全探索と突き合わせます。`a` の文字の位置の選び方を、`combinations` で全部作り、できた文字列が `b` の部分列かどうかを調べます。長い順に試して、最初に見つかったものが、最長です。

```python
def is_subsequence(s, text):
    """文字列 s が、text の部分列（順番を保って取り出せる）かどうか"""
    pos = 0                                                       # text の、どこまで見たか
    for ch in s:
        pos = text.find(ch, pos)                                  # ch が見つかる位置を、pos 以降で探す（無ければ -1）
        if pos == -1:
            return False
        pos += 1                                                  # 次は、見つかった位置の後ろから
    return True


def lcs_brute(a, b):
    """全探索で、最長共通部分列の長さを返す"""
    for k in range(len(a), -1, -1):                               # 長いほうから試す
        for positions in combinations(range(len(a)), k):
            s = "".join(a[p] for p in positions)
            if is_subsequence(s, b):
                return k
    return 0


rng = random.Random(2)                                            # 乱数を固定する
for _ in range(300):
    x = "".join(rng.choice("ABC") for _ in range(rng.randint(0, 8)))
    y = "".join(rng.choice("ABC") for _ in range(rng.randint(0, 8)))
    length = lcs_table(x, y)[len(x)][len(y)]
    assert length == lcs_brute(x, y)
    s = lcs_string(x, y)
    assert len(s) == length and is_subsequence(s, x) and is_subsequence(s, y)
print("ランダムな 300 組の文字列で、表と全探索が一致しました")
```

`ランダムな 300 組の文字列で、表と全探索が一致しました` と出ます。`rng.choice("ABC")` は、文字列から 1 文字をランダムに選びます。復元した文字列が、`x` と `y` の両方の部分列になっていて、長さも合っていることも、確かめています。

### やってみよう

`lcs_string` に、`"HELLO WORLD"` と `"WORLD HELLO"` のような、自分で選んだ 2 つの文字列を渡して、共通部分列がどうなるか、見てみましょう。日本語の文字列も、そのまま使えます。

## 編集距離：文字の違いは、いくつあるか

2つの文字列が**どれくらい違うか**を、数で表したいことがあります。**編集距離**は、ある文字列を別の文字列にするのに、次の3つの操作を、**最も少ない回数**で行ったときの、操作の回数です。

- **挿入**：文字を 1 つ、好きな位置に足す
- **削除**：文字を 1 つ、取り除く
- **置換**：文字を 1 つ、別の文字に変える

たとえば、`kitten`（子猫）を `sitting` にするには、`k` を `s` に置換、`e` を `i` に置換、最後に `g` を挿入の、**3 回**です（これより少なくはできません）。

最長共通部分列と同じ形の表で、求められます。`a` から `b` へ変える、と考えます。

- 状態：`table[i][j]` = `a` の先頭から i 文字を、`b` の先頭から j 文字に変える、最小の操作の回数
- 初期値：`table[i][0] = i`（i 文字を全部削除）、`table[0][j] = j`（j 文字を全部挿入）
- 遷移：最後の1手を考えます。
    - `a` の i 文字目を**削除**した：`table[i - 1][j] + 1`
    - `b` の j 文字目を**挿入**した：`table[i][j - 1] + 1`
    - 最後の文字を**そろえた**：`table[i - 1][j - 1]` に、文字が同じなら 0、違えば（置換 1 回）1 を足す
    - 3つのうち、最小のもの
- 順序と答え：`i`、`j` を小さい順に埋めて、`table[len(a)][len(b)]` が答え

```python
def edit_distance(a, b):
    """文字列 a を b にする、挿入・削除・置換の最小回数"""
    table = [[0] * (len(b) + 1) for _ in range(len(a) + 1)]
    for i in range(len(a) + 1):
        table[i][0] = i                                           # 初期値：全部削除
    for j in range(len(b) + 1):
        table[0][j] = j                                           # 初期値：全部挿入
    for i in range(1, len(a) + 1):
        for j in range(1, len(b) + 1):
            cost = 0 if a[i - 1] == b[j - 1] else 1               # 同じ文字なら 0、違えば置換で 1
            table[i][j] = min(table[i - 1][j] + 1,                # 削除
                              table[i][j - 1] + 1,                # 挿入
                              table[i - 1][j - 1] + cost)         # そろえる（置換か、そのまま）
    return table[len(a)][len(b)]


print(edit_distance("kitten", "sitting"))
print(edit_distance("python", "python"))
print(edit_distance("", "abc"))
```

`3`、`0`、`3` と出ます（同じ文字列は 0、空の文字列から `abc` にするには、3 文字の挿入で 3 です）。

突き合わせます。ここでは、再帰（第7回「再帰」）で、`a` と `b` の**先頭の文字**をどうするか（削除、挿入、そろえる）を場合分けして、全部の場合を試します。表と同じ考え方を、後ろからではなく先頭から、答えを覚えずに計算するものなので、考え方そのものの確かめというより、表の埋め方の書き間違いを見つけるための突き合わせです。答えを覚えないので、文字列が長いと遅くなります。短い文字列だけで試します。

```python
def edit_brute(a, b):
    """全探索（答えを覚えない再帰）：先頭の文字を、削除・挿入・そろえる、のどれにするかを全部試す"""
    if not a:
        return len(b)                                             # 残りを、全部挿入
    if not b:
        return len(a)                                             # 残りを、全部削除
    cost = 0 if a[0] == b[0] else 1
    return min(edit_brute(a[1:], b) + 1,                          # a の先頭を削除
               edit_brute(a, b[1:]) + 1,                          # b の先頭を挿入
               edit_brute(a[1:], b[1:]) + cost)                   # 先頭どうしをそろえる


rng = random.Random(3)                                            # 乱数を固定する
for _ in range(200):
    x = "".join(rng.choice("ABC") for _ in range(rng.randint(0, 6)))
    y = "".join(rng.choice("ABC") for _ in range(rng.randint(0, 6)))
    assert edit_distance(x, y) == edit_brute(x, y)
print("ランダムな 200 組の文字列で、表と全探索が一致しました")
```

`ランダムな 200 組の文字列で、表と全探索が一致しました` と出ます。

### やってみよう

`edit_distance` に、`"flaw"` と `"lawn"`、`"sunday"` と `"saturday"` のような、自分で選んだ 2 つの単語を渡して、距離を見てみましょう。操作が 3 つの中のどれになるかを、手で数えた結果と比べると、表の使い方が身に付きます。

## 表の大きさで、手間を見積もる

動的計画法は、**表のマスの数 × 1マスを決める手間**で、見積もれます。この回の3つで、確かめます。

| 問題 | 表のマスの数 | 1マスの手間 | 全体の手間 |
| --- | --- | --- | --- |
| ナップサック | 品物の数 n × 重さの制限 W | 比べるのは 2 通り | おおよそ n × W に比例 |
| 最長共通部分列 | 文字列の長さの積（m × n） | 比べるのは高々 2 通り | おおよそ m × n に比例 |
| 編集距離 | 文字列の長さの積（m × n） | 比べるのは 3 通り | おおよそ m × n に比例 |

全探索は、ナップサックなら品物の入れ方の `2 ** n` 通りを調べます。最長共通部分列も、片方の文字列の部分列の `2 ** n` 通りを調べるので、同じように、急に増えます。それに比べて、表を埋める手間は、ずっと穏やかに増えます。マスの数を、実際に計算してみます。

```python
for n, capacity_limit in [(30, 1000), (60, 5000), (100, 10000)]:
    print("品物", n, "個、重さの制限", capacity_limit,
          "：表のマス", n * (capacity_limit + 1), "個、全探索の入れ方", 2 ** n, "通り")
```

次のように出ます。

    品物 30 個、重さの制限 1000 ：表のマス 30030 個、全探索の入れ方 1073741824 通り
    品物 60 個、重さの制限 5000 ：表のマス 300060 個、全探索の入れ方 1152921504606846976 通り
    品物 100 個、重さの制限 10000 ：表のマス 1000100 個、全探索の入れ方 1267650600228229401496703205376 通り

品物が 30 個で、全探索は 10 億通りを超えますが、表のマスは 3 万個ほどです。品物が 100 個になると、全探索はまったく現実的ではありませんが、表なら、マスの数は 100 万個ほどで済みます。

ただし、ここで**言い過ぎないように**、気をつけることがあります。ナップサックの表の手間 n × W は、品物の数 n だけでなく、**重さの制限 W の「値の大きさ」**に比例します。W を書く桁数が 1 つ増える（W が 10 倍になる）たびに、表も 10 倍になります。入力を、紙に書く長さ（桁数）で測ると、桁数が 1 つ増えるごとに手間が 10 倍ずつ、急に増えていくのです。そのため、重さの制限が `10 ** 12`（1 兆）のような、とても大きな数になる問題では、この表は作れません。

このように、手間が、入力の数の**桁数**ではなく、数の**値の大きさ**に応じて増えるものを、**擬似多項式**（ぎじたこうしき）の手間と言います。「多項式」は、n や n² や n³ のような「入力の大きさの何乗か」の形のことで、第3回「計算量」の O(n)、O(n²) がその仲間です。値の大きさで測ると多項式に見えても、桁数で測るとそうではないので、「擬似」と呼びます。重さが、あまり大きくない整数なら、表が使えて速い、ということです。重さの単位を、グラムからキログラムにして、数を小さくできるときは、表も小さくなります（ただし、端数を切り捨てると、答えが正確でなくなることがあります）。

では、品物の数と、数の桁数の両方に対して、多項式の手間で、いつも正しく解く方法はあるのでしょうか。これは、見つかっていません。多くの研究者は「無いだろう」と考えていますが、無いと証明されたわけでもなく、計算機科学の有名な未解決問題（「P≠NP 予想」と呼ばれます）につながっています。興味があれば、AI に「ナップサック問題が NP 困難と言われるのはどういう意味か、大学1年生向けに説明してください」と聞いてみてください。最長共通部分列と編集距離のほうは、表の大きさが文字列の**長さ**（入力の長さそのもの）で決まるので、この心配はありません。

もう1つ、表の**場所**も見積もります。最長共通部分列で、長さ 1000 の文字列2つなら、表は 100 万マスです。使う場所も、時間と同じくらい、増えます。長さが 10 万の文字列どうしでは、表は 100 億マスになり、そのままでは、場所が足りません。そのため、実際には、1つ前の行だけを覚えて、場所を減らす工夫（ナップサックの 1 次元化と同じ考え方）などを使います。

## 実例：「もしかして」の候補を出す

検索窓やスマートフォンの入力で、打ち間違えると、「もしかして、〇〇ですか」と、正しそうな言葉の候補が出ることがあります。似た考え方（文字列の、似ている度合いを測る）が使われています。ここでは、**単語のリストから、入力に近い単語を、編集距離で選ぶ**ことを、やってみます。

```python
words = ["apple", "apply", "ample", "maple", "angle", "apricot", "banana", "grape", "paper", "pear"]


def suggest(typed, words, limit=3):
    """typed に編集距離が近い単語を、近い順に、limit 個まで返す"""
    scored = [(edit_distance(typed, word), word) for word in words]   # (距離, 単語) の list
    scored.sort()                                                     # 距離が小さい順（同じなら、単語の順）
    return scored[:limit]


print(suggest("appel", words))
print(suggest("bananna", words))
print(suggest("pepar", words))
```

次のように出ます。

    [(2, 'apple'), (2, 'apply'), (3, 'ample')]
    [(1, 'banana'), (5, 'angle'), (6, 'ample')]
    [(1, 'pear'), (2, 'paper'), (4, 'ample')]

`appel`（`apple` の打ち間違い）には、距離 2 の `apple` と `apply` が、近い候補として出ます（`bananna` は 1 文字違いの `banana`、`pepar` は 1 文字違いの `pear` が、先頭に来ます）。距離が同じ候補は、単語の並び（アルファベット順）で並びます。実際のサービスでは、単語が何十万もあるので、全部と比べずに、候補を絞る工夫が加わります。

## 例題

### 問1：重さの制限ごとの、価値の最大（やさしい）

ナップサックの表を使って、**重さの制限を 0, 1, 2, …, `max_capacity` と変えたときの、価値の合計の最大**を、順に並べた `list` を返す関数 `best_by_capacity(items, max_capacity)` を書いてください。`items` は、本文と同じ `(名前, 重さ, 価値)` の `list` です。

たとえば、`items` が `[("地図", 2, 3), ("傘", 3, 4), ("本", 4, 6)]`、`max_capacity` が 8 なら、`[0, 0, 3, 4, 6, 7, 9, 10, 10]` です。重さの制限が 5 なら 7（地図と傘）、制限が 8 なら 10（傘と本）です。

```python
# ここに書いてみよう
def best_by_capacity(items, max_capacity):
    pass


print(best_by_capacity([("地図", 2, 3), ("傘", 3, 4), ("本", 4, 6)], 8))
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。ナップサック問題の表（品物の数 + 1 行、重さの制限 + 1 列）を作る関数があります。重さの制限を変えたときの答えを、全部並べたいです。答えは言わずに、表のどこを見ればよいか、ヒントを1つだけください。」

### 問2：挿入と削除だけの距離（やや易しい）

編集距離から、「置換」をなくします。**挿入と削除だけ**で、文字列 `a` を `b` にする最小の回数を返す関数 `indel_distance(a, b)` を書いてください（文字を1つ変えるには、削除して、挿入するので、2 回かかります）。

たとえば、`indel_distance("ABC", "AXC")` は **2** （`B` を削除して、`X` を挿入）、`indel_distance("kitten", "sitting")` は **5** です。同じ文字列は 0 です。

```python
# ここに書いてみよう
def indel_distance(a, b):
    pass


print(indel_distance("ABC", "AXC"))
print(indel_distance("kitten", "sitting"))
print(indel_distance("same", "same"))
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。編集距離を表で求める関数があります。置換ができなくなると、表の1マスを決める3つの候補のうち、何が変わるか考えたいです。答えは言わずに、見直す場所のヒントを1つだけください。」

### 問3：2つの組に分けて、合計の差を最小にする（やや難しい）

正の整数が並んだ `list` `values` を、**2つの組に分けます**（全部の数を、どちらかの組に入れます。片方の組が空でもかまいません）。2つの組の合計の**差（絶対値）を、できるだけ小さく**したいのです。その最小の差を返す関数 `min_difference(values)` を書いてください。`values` が空なら 0 です。

たとえば、`[7, 3, 2, 5, 8]` は、合計が 25 で、`7 + 5 = 12` と `3 + 2 + 8 = 13` に分けて、差は **1** です。`[1, 2, 7]` は、`1 + 2 = 3` と `7` で、差は **4** です。

```python
# ここに書いてみよう
def min_difference(values):
    pass


print(min_difference([7, 3, 2, 5, 8]))
print(min_difference([1, 2, 7]))
print(min_difference([]))
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。数の list を 2 つの組に分けて、合計の差を最小にしたいです。ナップサックの表の考え方が使えるか考えています。答えは言わずに、表の1マスに何を持たせるとよいか、手がかりを1つだけください。」

## この回のポイント

- ナップサック問題は、「最初の i 個の品物から、重さ w 以下で選んだ価値の最大」を表にして、入れる・入れないを比べて埋めると、貪欲法が外れる例でも正しく解ける。選んだ品物は、答えのマスから逆にたどって復元できる
- 文字列2つの問題（最長共通部分列、編集距離）は、「a の先頭 i 文字と、b の先頭 j 文字」を状態にした2次元の表で解ける。手間は、表のマスの数でおおよそ見積もれる
- ナップサックの手間 n × W は、重さの制限 W の「値の大きさ」に比例する（擬似多項式）。W がとても大きい問題には、この表は向かない。小さな例で、全探索と突き合わせて確かめるのは、この回でも大事

## 解答

### 問1の解答

```python
def best_by_capacity(items, max_capacity):
    """重さの制限 0 〜 max_capacity での、価値の合計の最大を、list で返す"""
    table = knapsack_table(items, max_capacity)
    return table[len(items)]                                      # 最後の行が、制限ごとの答え


print(best_by_capacity([("地図", 2, 3), ("傘", 3, 4), ("本", 4, 6)], 8))

rng = random.Random(4)                                            # 乱数を固定する
for _ in range(100):
    n = rng.randint(0, 6)
    random_items = [("x" + str(k), rng.randint(1, 6), rng.randint(1, 15)) for k in range(n)]
    result = best_by_capacity(random_items, 12)
    assert result == [knapsack_brute(random_items, cap) for cap in range(13)]
```

`[0, 0, 3, 4, 6, 7, 9, 10, 10]` と出ます。表の最後の行 `table[len(items)]` は、「すべての品物を使ってよいとき、重さの制限が 0, 1, 2, … のときの、価値の最大」です。1 つの表から、すべての制限の答えが、同時に分かります。全探索の `knapsack_brute` を、制限ごとに呼んだ結果と、一致します。

### 問2の解答

```python
def indel_distance(a, b):
    """挿入と削除だけで、a を b にする最小回数"""
    table = [[0] * (len(b) + 1) for _ in range(len(a) + 1)]
    for i in range(len(a) + 1):
        table[i][0] = i
    for j in range(len(b) + 1):
        table[0][j] = j
    for i in range(1, len(a) + 1):
        for j in range(1, len(b) + 1):
            if a[i - 1] == b[j - 1]:
                table[i][j] = table[i - 1][j - 1]                 # 同じ文字：そのまま（0 回）
            else:
                table[i][j] = min(table[i - 1][j], table[i][j - 1]) + 1   # 置換は無いので、削除か挿入
    return table[len(a)][len(b)]


print(indel_distance("ABC", "AXC"))
print(indel_distance("kitten", "sitting"))
print(indel_distance("same", "same"))

# 最長共通部分列の長さとの関係で、確かめる：削除 (len(a) - L) 回 + 挿入 (len(b) - L) 回
rng = random.Random(5)                                            # 乱数を固定する
for _ in range(200):
    x = "".join(rng.choice("ABC") for _ in range(rng.randint(0, 7)))
    y = "".join(rng.choice("ABC") for _ in range(rng.randint(0, 7)))
    longest = lcs_brute(x, y)
    assert indel_distance(x, y) == len(x) + len(y) - 2 * longest
```

`2`、`5`、`0` と出ます。置換が無いので、文字が違うときの候補は、「削除」か「挿入」の 2 つだけです。文字が同じときは、最長共通部分列と同じ理由で、斜め左上をそのまま使えば十分です（`edit_distance` の `cost` を「違えば 2」に変えるだけでも、置換が「削除して挿入」の 2 回と同じになるので、同じ答えになります）。確かめには、全探索の `lcs_brute` を使いました。共通部分列 L 文字を残し、残りの `len(a) - L` 文字を削除して、`len(b) - L` 文字を挿入すれば、`a` から `b` になる、と考えられるからです。それより少ない操作でできる方法が無いことも、ランダムな 200 組の例で、一致しています。

### 問3の解答

```python
def min_difference(values):
    """2 つの組に分けたときの、合計の差の最小"""
    total = sum(values)
    reachable = [False] * (total + 1)                             # reachable[s]：合計がちょうど s になる選び方があるか
    reachable[0] = True                                           # 何も選ばなければ、合計 0
    for v in values:
        for s in range(total, v - 1, -1):                         # 大きいほうから（1 次元の工夫と同じ理由）
            if reachable[s - v]:
                reachable[s] = True
    # 片方の組の合計が s なら、もう片方は total - s。差は |total - 2s|
    return min(abs(total - 2 * s) for s in range(total + 1) if reachable[s])


def min_difference_brute(values):
    """全探索：どの数を片方の組に入れるか、全部試す"""
    total = sum(values)
    best = total
    for k in range(len(values) + 1):
        for group in combinations(values, k):
            best = min(best, abs(total - 2 * sum(group)))
    return best


print(min_difference([7, 3, 2, 5, 8]))
print(min_difference([1, 2, 7]))
print(min_difference([]))

rng = random.Random(6)                                            # 乱数を固定する
for _ in range(200):
    values = [rng.randint(1, 15) for _ in range(rng.randint(0, 8))]
    assert min_difference(values) == min_difference_brute(values)
```

`1`、`4`、`0` と出ます。状態は「合計がちょうど s になるように、数を選べるか（`True` か `False`）」で、ナップサックの 1 次元の表と同じ形です。数 `v` を使うと、`s - v` を作れたとき、`s` も作れます。更新は、大きいほうから行います（小さいほうからだと、同じ数を何度も使ってしまいます）。片方の組の合計が s なら、差は `total - 2s` の絶対値（`abs` は、絶対値を返す関数です）なので、作れる s のうち、差が最小のものを選びます。表の大きさは、数の合計に比例するので、ナップサックと同じく、数が大きくなると、手間も増えます。全探索の `min_difference_brute` と、ランダムな 200 通りで一致します。

次の回：第24回「バックトラッキング」
