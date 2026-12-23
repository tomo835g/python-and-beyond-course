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

# 教材7「アルゴリズムとデータ構造」第5回　二分探索

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/05_binary_search.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 並んだデータを「半分ずつ」に絞って探す二分探索の手順が分かり、自分で書ける
- 範囲の端の扱いで起きる「1つずれ」の間違いに気づいて、直せる
- 標準ライブラリ `bisect` を使える。「答えの値」を二分探索で見つける考え方が分かる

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

## 半分ずつ絞る：数当てゲームをもう一度

第3回「計算量」で、「1 から 1000 までの数から、友だちが思い浮かべた数を当てる」ゲームを考えました。「500 より大きい？」と聞くと、候補が半分になります。第4回「全探索」でも、候補が多すぎるときの方法の1つとして、「半分に分けて探す」方法を挙げました。この回では、その方法を、リストの探索に使います。

使える条件は、1つだけです。**データが、小さい順（または大きい順）に並んでいること**です。並んでいれば、真ん中の値を1つ見るだけで、「探す値は、真ん中より前か後ろか」が分かり、半分を捨てられます。この探し方を**二分探索**（にぶんたんさく）と呼びます。

並んでいないリストには使えません。リストを並べる方法は、第6回「並べ替え1」で扱う予定です。この回では、最初から並んでいるリストだけを使います。

第3回「計算量」の `linear_search` は、先頭から順に調べるので、最悪の場合は n 回かかりました。二分探索は、どれだけ減るでしょうか。

## 二分探索のコード

探したい範囲を、**`lo`（いちばん左の位置）と `hi`（いちばん右の位置）**で表します。`lo` と `hi` は、どちらも「まだ候補に残っている範囲の、端の位置」です。範囲が空になるまで、次をくり返します。

1. 範囲の真ん中の位置 `mid` を求める（`(lo + hi) // 2`。`//` は割り算の切り捨てです）
2. `numbers[mid]` が探す値なら、見つかった
3. 探す値より小さいなら、`mid` と、それより左は捨てる（`lo = mid + 1`）
4. 探す値より大きいなら、`mid` と、それより右は捨てる（`hi = mid - 1`）

```python
def binary_search(numbers, target):
    lo = 0                          # 範囲の左端の位置
    hi = len(numbers) - 1           # 範囲の右端の位置
    steps = 0                       # 真ん中の値を見た回数
    while lo <= hi:                 # 範囲に、まだ1つ以上残っている間
        steps += 1
        mid = (lo + hi) // 2
        if numbers[mid] == target:
            return mid, steps       # 見つかった：位置と、見た回数
        elif numbers[mid] < target:
            lo = mid + 1            # 真ん中も、その左も、答えではない
        else:
            hi = mid - 1            # 真ん中も、その右も、答えではない
    return -1, steps                # 範囲が空になった：無かった

data = [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]     # 小さい順に並んでいる
print(binary_search(data, 23))
print(binary_search(data, 2))
print(binary_search(data, 91))
print(binary_search(data, 40))
```

`(5, 3)`、`(0, 3)`、`(9, 4)`、`(-1, 4)` と出ます。1つ目は「23 は位置 5 にあり、真ん中の値を 3 回見て見つかった」という意味です。4つ目は、40 がリストに無いので、`-1` が返り、それでも 4 回見て、範囲が空になったことを表します。

結果の形は、第3回「計算量」の `linear_search` と同じです（見つからないときは `-1`）。

### やってみよう

`print(binary_search(data, 40))` の `40` を `16` に変えて、答えを先に予想してから動かしましょう。最初の真ん中が `16` なので、1回で見つかり、`(4, 1)` と出るはずです。確かめたら、元の `40` に戻します。

## 手順を1つずつ追う

コードが何をしているのかは、途中の値を表示して追うと分かります。第2回「アルゴリズムとは」で見たように、手順を追って確かめるのは大切です。`data` の中の `23` を探す様子を、1回ごとに表示します。

```python
def binary_search_trace(numbers, target):
    lo = 0
    hi = len(numbers) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        print(f"範囲は 位置{lo}〜{hi}、真ん中は 位置{mid}（値 {numbers[mid]}）")
        if numbers[mid] == target:
            print("見つかりました")
            return mid
        elif numbers[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    print("ありませんでした")
    return -1

binary_search_trace(data, 23)
print("---")
binary_search_trace(data, 40)
```

`23` のときは、次の 3 行と「見つかりました」が出ます。

    範囲は 位置0〜9、真ん中は 位置4（値 16）
    範囲は 位置5〜9、真ん中は 位置7（値 56）
    範囲は 位置5〜6、真ん中は 位置5（値 23）

1回目は、真ん中の値が 16 で、探す 23 より小さいので、位置 4 までを捨てます。2回目は、56 が 23 より大きいので、位置 7 から右を捨てます。3回目で見つかります。10個の候補が、5個、2個と減っています。

`40` のときは、同じ最初の 3 行に、`範囲は 位置6〜6、真ん中は 位置6（値 38）` が続き、`ありませんでした` と出ます。範囲が1個になっても、その1個を調べるところまでが手順です。この点は、次の節で大切になります。

### やってみよう

`binary_search_trace(data, 23)` の `23` を `91` に変えましょう。右端の値を探すので、範囲が右へ右へと絞られ、4 行表示されます。確かめたら、元の `23` に戻します。

## どれだけ速いか

二分探索では、1回見るごとに、候補が（およそ）半分になります。第3回「計算量」で見たとおり、n 個を半分にし続けて 1 個になるまでの回数は、およそ log₂ n です。ですから、二分探索の手間は **O(log n)** です。

線形探索と、見た回数を比べます。0 から 1999998 までの偶数 100 万個を、小さい順に並べたリストで、最悪に近い場合を試します。

```python
def linear_search(numbers, target):
    steps = 0
    for i in range(len(numbers)):
        steps += 1
        if numbers[i] == target:
            return i, steps
    return -1, steps

big = list(range(0, 2000000, 2))        # 0, 2, 4, ... 1999998（100万個、小さい順）
print(len(big))
print(linear_search(big, 1999998))      # 最後の値を探す
print(binary_search(big, 1999998))
print(binary_search(big, 1999999))      # 無い値（奇数）を探す
```

`1000000`、`(999999, 1000000)`、`(999999, 20)`、`(-1, 20)` と出ます。同じ値を探して、線形探索は 100万回、二分探索は 20 回です。無い値でも、20 回で「無い」と分かります。

第3回「計算量」で、「1 から 1000 なら、多いときは 10 回聞くことになる」と書きました。それが正しいか、確かめます。1 から n までの並びで、あらゆる値（と、範囲の外の値）を探して、見た回数の最大を求めます。

```python
for n in [10, 100, 1000, 1000000]:
    numbers = list(range(1, n + 1))
    worst = 0
    for target in range(0, n + 2):                     # 範囲の外の 0 と n + 1 も含める
        index, steps = binary_search(numbers, target)
        worst = max(worst, steps)
    print(n, worst)
```

`10 4`、`100 7`、`1000 10`、`1000000 20` と出ます。1000 個で 10 回になり、第3回「計算量」の説明と合っています。n が 1000 倍になっても、回数は 10 回から 20 回にしか増えません。

### やってみよう

先頭に `import math` を足し、最後の `print(n, worst)` を `print(n, worst, math.log2(n))` に変えて動かしましょう。`worst` は、`math.log2(n)` の小数を切り上げた数（例：`n = 10` なら 3.32 を切り上げて 4）と合います。ただし、`n` が 8 や 1024 のような 2 のべき乗のときは、`math.log2(n)` がちょうど整数になり、`worst` はそれより 1 多くなります（例：`n = 8` なら 3 に対して 4）。正確には「`math.log2(n)` の小数を切り捨てて 1 を足した数」です。確かめたら、元の `print(n, worst)` に戻します。

## 境界の間違い：1つずれ

二分探索は、考え方は簡単ですが、**正しく書くのが意外に難しい**手順として知られています。間違いは、ほとんどが範囲の端（`lo`、`hi`、`<`、`<=`、`+ 1`、`- 1`）の扱いで起きます。リストの範囲が、1つ多い、1つ少ないといった間違いを、**1つずれの間違い**と呼びます（第1回「この教材での AI の使い方」で、AI も間違えやすいところとして挙げました）。

よくある間違いを3つ、わざと書いて、何が起きるか見ます。

### 間違い1：`<=` を `<` にしてしまう

```python
def binary_search_wrong1(numbers, target):
    lo = 0
    hi = len(numbers) - 1
    while lo < hi:                  # 正しくは lo <= hi
        mid = (lo + hi) // 2
        if numbers[mid] == target:
            return mid
        elif numbers[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1

print(binary_search_wrong1(data, 23))     # 見つかる
print(binary_search_wrong1(data, 91))     # あるのに見つからない
```

`5` と `-1` が出ます。91 はリストにあるのに、`-1`（無い）と返ります。範囲が1個になった（`lo == hi`）とき、その1個を調べずに、ループを終えてしまうからです。しかも、見つかる値もあるので、少し試しただけでは気づけません。そこで、全部の値で、結果を確かめます。

```python
wrong = []
for target in data:
    if binary_search_wrong1(data, target) != data.index(target):     # data.index は、値の位置を返す
        wrong.append(target)
print(wrong)
```

`[2, 12, 38, 91]` と出ます。10個のうち、4個が見つかりません。

### 間違い2：`lo = mid + 1` を `lo = mid` にしてしまう

```python
def binary_search_wrong2(numbers, target, limit=20):
    lo = 0
    hi = len(numbers) - 1
    steps = 0
    while lo <= hi and steps < limit:     # 終わらなくなるので、回数に上限を付けてある
        steps += 1
        mid = (lo + hi) // 2
        if numbers[mid] == target:
            return mid, steps
        elif numbers[mid] < target:
            lo = mid                      # 正しくは mid + 1
        else:
            hi = mid - 1
    return "止まらなかった", steps

print(binary_search_wrong2(data, 56))
print(binary_search_wrong2(data, 91))
```

`(7, 3)` と `('止まらなかった', 20)` が出ます。91 を探すと、`lo` が 8 になったあとで `mid` が 8 のまま変わらず、同じ所を何度も調べて、終わりません。`mid` はもう調べて、答えではなかったので、**`mid` を残してはいけません**。範囲は、毎回かならず、狭まる必要があります。

終わらない手順は、第1回「この教材での AI の使い方」でも注意した「終わらない」間違いです。上のコードのように、回数の上限を付けておくと、止まらない場合も気づけます。

### 間違い3：`hi` の初めの値が 1 つ大きい

```python
def binary_search_wrong3(numbers, target):
    lo = 0
    hi = len(numbers)               # 正しくは len(numbers) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if numbers[mid] == target:
            return mid
        elif numbers[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1

print(binary_search_wrong3(data, 23))
try:
    print(binary_search_wrong3(data, 100))     # リストの最後より大きい値を探す
except IndexError as e:
    print("エラー：", e)
```

`5` と `エラー： list index out of range` が出ます。`hi` が、リストの外の位置（長さ 10 のリストの位置 10）を指しているので、右端より大きい値を探すと、存在しない位置を見ようとします。リストの位置は 0 から `len(numbers) - 1` までです。`try:` と `except IndexError as e:` は、`try:` の中で `IndexError` が起きたら、止まらずに `except` の中へ進む書き方です（`e` にはエラーの説明が入ります。教材1 第1部 第13回「エラーの読み方と直し方」で扱います）。

### 正しく書くための考え方

間違いを防ぐには、**`lo` と `hi` が何を表すか**を、最初に決めて、最後まで守ります。この回の `binary_search` では、「`lo` から `hi` までの両端を含む範囲に、答えがあるかもしれない」と決めました。この決め方なら、

- 最初は、リスト全体：`lo = 0`、`hi = len(numbers) - 1`
- 範囲が残っている間：`lo <= hi`（`lo == hi` なら、1個残っている）
- 真ん中を調べて、答えでなければ、真ん中を捨てる：`lo = mid + 1`、`hi = mid - 1`

となります。別の決め方（`hi` を「範囲の外の、1つ右」とする）もあり、そのときは `hi = len(numbers)`、`lo < hi`、`hi = mid` と、全部が決め方に合わせて変わります。2つを混ぜると、間違いになります。

書いたら、**線形探索と結果を比べる**確認をします。小さいリストを、いくつも作り、あらゆる値（無い値も）で試します。

```python
for n in range(0, 9):                                  # 長さ 0 から 8 まで
    numbers = list(range(0, 2 * n, 2))                 # 0, 2, 4, ...（小さい順。値は重ならない）
    for target in range(-1, 2 * n + 1):                # 範囲の外や、間の値も試す
        assert binary_search(numbers, target)[0] == linear_search(numbers, target)[0]
print("どの場合も、線形探索と同じ答えでした")
```

どの `assert` も成り立つので、最後の表示だけが出ます。ここでは、わざと同じ値が重ならないリストにしています。同じ値が複数あると、`linear_search` はいちばん左の位置を返しますが、`binary_search` は、同じ値のうちのどれか1つ（最初に真ん中で当たったもの）の位置を返すので、答えが合わないことがあるからです（次の節で見ます）。長さ 0（空のリスト）、長さ 1、2、…と、端の場合を全部含めるのがコツです。AI に二分探索を書いてもらったときも、この確かめ方をすれば、1つずれの間違いに気づけます。

### やってみよう

上の確認のコードの `binary_search(numbers, target)[0]` を、`binary_search_wrong1(numbers, target)` に入れ替えて動かしましょう（`binary_search_wrong1` は位置だけを返すので、`[0]` も消します）。`assert` が成り立たず、`AssertionError` で止まるはずです。止まるときの `n` と `target` を `print` で見ると、どの場合で間違うか分かります。確かめたら、元の `binary_search(numbers, target)[0]` に戻します。

## `bisect`：標準ライブラリの二分探索

二分探索は、よく使うので、Python の標準ライブラリ `bisect` に入っています（ライブラリは、教材1 第1部 第9回「ライブラリを使う」で習いました）。自分で書くより、まず `bisect` を使うほうが、間違いが少なくなります。

`bisect.bisect_left(numbers, x)` は、小さい順に並んだ `numbers` の中で、**`x` を入れる位置**を返します。同じ値が既にあるときは、その**いちばん左**の位置です。`bisect.bisect_right(numbers, x)` は、同じ値が既にあるときは、その**いちばん右の、さらに1つ右**の位置を返します。

```python
import bisect

scores = [10, 20, 20, 20, 30, 40]           # 小さい順（同じ値が3つある）
print(bisect.bisect_left(scores, 20))       # 20 の、いちばん左の位置
print(bisect.bisect_right(scores, 20))      # 20 の、いちばん右の、1つ右の位置
print(bisect.bisect_left(scores, 25))       # 無い値：入れるとしたらここ
print(bisect.bisect_left(scores, 99))       # 全部より大きい：最後の、1つ右
print(bisect.bisect_left(scores, 5))        # 全部より小さい：先頭
```

`1`、`4`、`4`、`6`、`0` と出ます。`20` は位置 1 から 3 に並んでいるので、`bisect_left` は 1、`bisect_right` は 4 です。この 2 つの差 `4 - 1 = 3` が、`20` の個数です。`25` のようにリストに無い値では、`bisect_left` と `bisect_right` は同じ位置を返します。

比べると、この回の `binary_search(scores, 20)` は `(2, 1)` を返します。最初の真ん中（位置 2）が `20` なので、そこで止まるからです。同じ値が複数あるとき、自作の `binary_search` は「どれか1つ」の位置しか分からず、いちばん左とは限りません。いちばん左や個数が知りたいときは、`bisect_left` と `bisect_right` を使います。

`bisect_left` は「見つけた」とは返さず、位置だけを返します。「ある」かどうかは、その位置の値が `x` かを見て決めます。位置がリストの外（`len(numbers)` と同じ）になることもあるので、先に長さを確かめます。

```python
def contains(numbers, x):
    i = bisect.bisect_left(numbers, x)
    return i < len(numbers) and numbers[i] == x      # 位置が範囲内で、値が一致

print(contains(scores, 30))
print(contains(scores, 25))
print(contains(scores, 99))
print(bisect.bisect_right(scores, 20) - bisect.bisect_left(scores, 20))     # 20 の個数
```

`True`、`False`、`False`、`3` と出ます。`and` は、左が `False` なら右を調べないので、`i` が範囲の外のときに、`numbers[i]` でエラーにならずにすみます。

もう1つ、`bisect.insort(numbers, x)` は、並びを崩さずに、`x` を正しい位置に入れます。

```python
a = [10, 30, 50]
bisect.insort(a, 40)
print(a)
```

`[10, 30, 40, 50]` と出ます。

### やってみよう

`bisect.bisect_left(scores, 25)` の `25` を `20` に変えて動かしましょう。`1` と出るはずです。次に、`bisect_left` を `bisect_right` に変えると `4` になります。同じ値があるとき、2つの違いが出ます。確かめたら、元に戻します。

## 答えの値を、二分探索で見つける

二分探索は、リストの中を探すだけの手順ではありません。**候補の値を小さい順に並べたとき、条件が「ある境目までずっと成り立ち、そこから先はずっと成り立たない」（または、その逆）となっている問題**なら、答えの値そのものを、二分探索で探せます。この性質を**単調性**（たんちょうせい）と呼びます。単調性があるので、真ん中の1つを調べるだけで、その片側の結果が全部分かり、半分を捨てられます。単調性が無い（成り立つ所と成り立たない所が何度も入れかわる）条件では、二分探索は正しい答えを返しません。

例として、**整数の平方根の切り捨て**、つまり「`x * x <= n` になる、最大の整数 `x`」を求めます。`x` が 0 以上なら、`x` が大きいほど `x * x` も大きくなるので、`x` が小さいうちは条件が成り立ち、ある所から成り立たなくなり、その後はずっと成り立ちません（境目が1つ）。

| x | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| x * x | 0 | 1 | 4 | 9 | 16 | 25 |
| x * x <= 10 か | 成り立つ | 成り立つ | 成り立つ | 成り立つ | 成り立たない | 成り立たない |

n = 10 なら、成り立つ最後が 3 です。リストはありませんが、`x` の範囲 `0` から `n` を「並んだ候補」と考えて、真ん中の `x` で条件を確かめれば、半分を捨てられます。

```python
def integer_sqrt(n):
    lo = 0                                  # 答えは lo 以上（lo は、条件を満たす）
    hi = n                                  # 答えは hi 以下
    steps = 0
    while lo < hi:
        steps += 1
        mid = (lo + hi + 1) // 2            # 切り上げにする（理由は下に書きます）
        if mid * mid <= n:
            lo = mid                        # mid は条件を満たす。答えは mid 以上
        else:
            hi = mid - 1                    # mid は満たさない。答えは mid 未満
    return lo, steps

print(integer_sqrt(10))
print(integer_sqrt(16))
print(integer_sqrt(1000000))
print(integer_sqrt(10 ** 12))
```

`(3, 4)`、`(4, 4)`、`(1000, 20)`、`(1000000, 40)` と出ます。`n` が 1 兆でも、40 回で求まります。`x` を 0 から順に試すと、100 万回かかるところです。

ここで `mid` を、切り上げ（`(lo + hi + 1) // 2`）にしているのは、`lo = mid` と書いているからです。切り捨てにすると、`lo + 1 == hi` のとき `mid == lo` になり、`lo = mid` では範囲が狭まらず、前の節の「間違い2」と同じく終わらなくなります。**範囲の更新の仕方と、`mid` の求め方は、セットで考えます。**

この関数が正しいことを、標準ライブラリの `math.isqrt`（整数の平方根の切り捨て）と比べて確かめます。

```python
import math

for n in range(0, 2000):
    assert integer_sqrt(n)[0] == math.isqrt(n)
print("0 から 1999 まで、math.isqrt と一致しました")
```

もう1つ、荷物を運ぶ問題で見ます。「条件を満たす最小の値」を求めるときは、次の考え方が基本の形です。

1. 条件に単調性があること（ある値で満たすなら、それより大きい値でもずっと満たすこと）を確かめる
2. 答えの候補の範囲 `lo` 〜 `hi` を決める（`hi` は、条件を満たすと分かっている値にする）
3. 真ん中の `mid` が「条件を満たすか」を調べる関数を作る
4. 満たすなら答えは `mid` 以下、満たさないなら `mid` より大きい、として範囲を絞る

## 実例：荷物を運ぶトラックの積載量

8個の荷物（重さが `[4, 8, 3, 7, 5, 6, 2, 9]`）を、**この順に**、同じトラックで運びます。1日に運べる重さの上限（積載量）を決め、上限を超えない範囲で、順に積んでいきます（次の荷物を積むと上限を超えるなら、その日は終わりにして、次の日に回します）。**3日以内に全部を運べる、最小の積載量**はいくつでしょうか。

まず、積載量を決めたとき、何日かかるかを数える関数を作ります。

```python
weights = [4, 8, 3, 7, 5, 6, 2, 9]

def days_needed(weights, capacity):
    days = 1                      # 1日目から始める
    loaded = 0                    # その日に積んだ重さ
    for w in weights:
        if loaded + w > capacity: # 積むと上限を超えるなら、次の日にする
            days += 1
            loaded = 0
        loaded += w
    return days

print(sum(weights), max(weights))
for capacity in [9, 12, 18, 24, 44]:
    print(capacity, days_needed(weights, capacity))
```

`44 9` が出て、続けて `9 7`、`12 4`、`18 3`、`24 2`、`44 1` と出ます。重さの合計は 44、いちばん重い荷物は 9 です。積載量が 9 なら 7 日、12 なら 4 日、18 なら 3 日、24 なら 2 日、44（全部）なら 1 日です。積載量が大きいほど、日数は、減るか同じで、増えることはありません。ここが、二分探索を使える理由です（「日数が3日以内」という条件は、積載量が小さいうちは成り立たず、ある所から成り立ち、その後はずっと成り立つ）。

積載量の候補は、いちばん重い荷物（これより小さいと、その荷物が運べない）から、重さの合計（1日で全部運べる）までです。真ん中の積載量で、日数が `days` 以内なら、もっと小さくできるかもしれないので `hi = mid`、超えるなら、`lo = mid + 1` とします。

```python
def min_capacity(weights, days):
    lo = max(weights)               # 答えは lo 以上
    hi = sum(weights)               # 答えは hi 以下（hi は、条件を満たす）
    steps = 0
    while lo < hi:
        steps += 1
        mid = (lo + hi) // 2
        if days_needed(weights, mid) <= days:
            hi = mid                # mid で足りる。もっと小さい値も試す
        else:
            lo = mid + 1            # mid では足りない。答えは mid より大きい
    return lo, steps

for days in [1, 2, 3, 4, 5]:
    print(days, min_capacity(weights, days))
```

`1 (44, 5)`、`2 (22, 5)`、`3 (17, 5)`、`4 (12, 5)`、`5 (11, 5)` と出ます。3日以内なら、最小の積載量は 17 です。どの場合も、積載量の候補（9 から 44 までの 36 個）を、5 回の判定で絞り込めています。

結果が正しいか、すべての積載量を順に試す全探索（第4回「全探索」の考え方）と比べます。

```python
for days in range(1, 9):
    brute = next(c for c in range(max(weights), sum(weights) + 1)
                 if days_needed(weights, c) <= days)       # 条件を満たす、最初の積載量
    assert brute == min_capacity(weights, days)[0]
print("全探索と同じ答えでした")
```

`(c for c in … if …)` は、条件に合う `c` を、小さい順に1つずつ作り出す書き方（ジェネレーター式）で、`next(…)` は、その最初の1つを取り出します。どの `assert` も成り立つので、最後の表示だけが出ます。

荷物が 100 万個、重さの合計が 10 億でも、候補は約 10 億個ですから、二分探索なら 30 回の判定ですみます。判定の1回は荷物を全部見るので、手間は、おおよそ「荷物の数 × 30」です。

## 例題

### 問1（コードを少し変える）

本文の `binary_search(data, 40)` の `40` を `72` に変えます。何回で、どの位置に見つかるか、先に予想してから動かしてください。`binary_search_trace` でも、同じ値で、手順を確かめてください。

```python
data = [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]
print(binary_search(data, 40))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。二分探索のコードで、lo、hi、mid が 1 回ごとにどう変わるかを、紙で追いたいです。答えは言わずに、追い方のヒントを 1 つだけください。」

### 問2（コードを少し変える）

1 から 5000 までの数が小さい順に並んだリスト `list(range(1, 5001))` で、`binary_search` が見る回数は、最悪で何回になるでしょうか。本文の「見た回数の最大」を求めるコードを、5000 用に変えて動かし、`math.log2(5000)` の値と見比べてください。

```python
numbers = list(range(1, 1001))
worst = 0
for target in range(0, 1002):
    index, steps = binary_search(numbers, target)
    worst = max(worst, steps)
print(worst)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。リストの長さを変えたときに、for の範囲もあわせて変えたいです。答えは言わずに、どこを変えればよいかのヒントを 1 つだけください。」

### 問3（自分で書く）

小さい順に並んだリスト `numbers` の中で、**`low` 以上 `high` 以下の値が、いくつあるか**を返す関数 `count_in_range(numbers, low, high)` を `bisect` を使って書いてください。同じ値が複数あってもよいものとします。`count_in_range([10, 20, 20, 20, 30, 40], 20, 30)` は `4`、`count_in_range([10, 20, 20, 20, 30, 40], 25, 35)` は `1`、`count_in_range([10, 20, 20, 20, 30, 40], 41, 50)` は `0` になることを、`assert` で確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。並んだリストで、ある範囲に入る値の個数を、bisect_left と bisect_right で数えたいです。答えは言わずに、どちらをどの値に使うかのヒントを 1 つだけください。」

### 問4（自分で書く）

0 以上の整数 `n` に対して、**`x * x * x >= n` になる、最小の整数 `x`** を返す関数 `smallest_cube_root(n)` を、二分探索で書いてください。`smallest_cube_root(27)` は `3`、`smallest_cube_root(28)` は `4`、`smallest_cube_root(0)` は `0`、`smallest_cube_root(1000000)` は `100` になることを、`assert` で確かめてください。ヒントは、候補の範囲を `0` から `n` にして、本文の `min_capacity` と同じ形（条件を満たすなら `hi = mid`、満たさないなら `lo = mid + 1`）にすることです。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。『条件を満たす最小の整数』を、二分探索で求めたいです。lo と hi の更新の仕方を、答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- 二分探索は、小さい順に並んだデータで、真ん中を見て半分を捨てる。手間は O(log n) で、100万個でも 20 回ほどですむ。並んでいないデータには使えない
- 間違いは、範囲の端（`<` と `<=`、`+ 1` と `- 1`）に集まる。`lo` と `hi` が何を表すかを決めて守り、線形探索と結果を比べて確かめる
- 標準ライブラリの `bisect` では、`bisect_left` と `bisect_right` が、並びを保つ位置を返す。まず `bisect` を使うとよい
- 条件に単調性がある（境目が1つだけで、その前後でずっと同じ）問題なら、答えの値を二分探索で探せる

## 解答

### 問1の解答

```python
data = [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]
print(binary_search(data, 72))
binary_search_trace(data, 72)
```

`(8, 3)` が出て、続けて次の 3 行と「見つかりました」が出ます。

    範囲は 位置0〜9、真ん中は 位置4（値 16）
    範囲は 位置5〜9、真ん中は 位置7（値 56）
    範囲は 位置8〜9、真ん中は 位置8（値 72）

16 も 56 も 72 より小さいので、左を捨てていき、3 回目で位置 8 に見つかります。

### 問2の解答

```python
import math

numbers = list(range(1, 5001))
worst = 0
for target in range(0, 5002):                 # 範囲の外の 0 と 5001 も含める
    index, steps = binary_search(numbers, target)
    worst = max(worst, steps)
print(worst, math.log2(5000))
```

`13 12.287712379549449` と出ます。5000 個でも、最悪で 13 回です。`log₂ 5000` は約 12.3 で、小数を切り上げると 13 になり、見た回数の最大と合っています。

### 問3の解答

```python
import bisect

def count_in_range(numbers, low, high):
    left = bisect.bisect_left(numbers, low)          # low 以上が始まる位置
    right = bisect.bisect_right(numbers, high)       # high より大きいのが始まる位置
    return right - left

scores = [10, 20, 20, 20, 30, 40]
assert count_in_range(scores, 20, 30) == 4
assert count_in_range(scores, 25, 35) == 1
assert count_in_range(scores, 41, 50) == 0
print("全部成り立ちました")
```

どの `assert` も成り立つので、最後の表示だけが出ます。`low` 以上のものが始まる位置は `bisect_left`、`high` **以下**のものが終わる位置（の次）は `bisect_right` で求まります。`high` と同じ値も数えたいので、`bisect_left` ではなく `bisect_right` を使うのがポイントです。`20` から `30` なら、位置 1 から 4 まで（`20, 20, 20, 30`）で、`5 - 1 = 4` 個です。

### 問4の解答

```python
def smallest_cube_root(n):
    lo = 0                           # 答えは lo 以上
    hi = n                           # 答えは hi 以下（n 自身は、条件を満たす）
    while lo < hi:
        mid = (lo + hi) // 2
        if mid * mid * mid >= n:
            hi = mid                 # mid で条件を満たす。もっと小さい値も試す
        else:
            lo = mid + 1             # mid では足りない
    return lo

assert smallest_cube_root(27) == 3
assert smallest_cube_root(28) == 4
assert smallest_cube_root(0) == 0
assert smallest_cube_root(1000000) == 100
for n in range(0, 500):              # 全探索の答えと比べる
    brute = next(x for x in range(0, n + 1) if x * x * x >= n)
    assert smallest_cube_root(n) == brute
print("全部成り立ちました")
```

どの `assert` も成り立つので、最後の表示だけが出ます。`n = 28` のときは、`3 * 3 * 3 = 27` は 28 に足りず、`4 * 4 * 4 = 64` で初めて 28 以上になるので、答えは 4 です。`x * x * x >= n` は、`x` が小さいうちは成り立たず、ある所から成り立ち続けるので、二分探索が使えます。`hi = n` は、`n = 0` のとき `x = 0`、`n >= 1` のとき `n * n * n >= n` で、どちらも条件を満たします。

次の回：第6回「並べ替え1」
