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

# 教材7「アルゴリズムとデータ構造」第7回　再帰

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/07_recursion.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 関数が自分自身を呼ぶ「再帰」の形（基本の場合と、自分を呼ぶ場合）が分かり、自分で書ける
- 呼び出しが積み重なって戻ってくる様子を追跡でき、再帰の深さに上限があること（`RecursionError`）が分かる
- フィボナッチ数で重複計算が起きる理由が分かり、メモ化（`lru_cache`）で直せる。二分探索を再帰で書ける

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

## 再帰とは：自分を呼ぶ関数

第5回「二分探索」では、「範囲を半分にして、残った範囲で同じことをする」という手順を、`while` の繰り返しで書きました。「残った範囲で同じことをする」は、「同じ手順を、もっと小さい問題に使う」と言い換えられます。このような考え方を、関数で直接書く方法があります。**関数の中で、その関数自身を呼ぶ**書き方で、**再帰**（さいき）と呼びます。

最初の例は、**階乗**です。n の階乗 `n!` は、1 から n までの整数をすべてかけた数です（5! = 5 × 4 × 3 × 2 × 1 = 120。0! は 1 と決めます）。式をよく見ると、`5! = 5 × 4!` で、`4! = 4 × 3!` です。つまり、「n の階乗は、n に、(n - 1) の階乗をかけたもの」と言えます。階乗の説明の中に、階乗が出てきました。これをそのまま関数にします。

```python
def factorial(n):
    if n == 0:                      # 基本の場合：これ以上小さくできない
        return 1
    return n * factorial(n - 1)     # 自分を呼ぶ場合：小さい問題の答えを使う

print(factorial(5))
print(factorial(0))
print(factorial(10))
```

`120`、`1`、`3628800` と出ます。再帰の関数は、必ず次の2つの部分でできています。

- **基本の場合**：もう小さくできず、答えを直接返す場合。ここでは `n == 0` のとき 1 を返す
- **自分を呼ぶ場合**：もっと小さい問題（`n - 1`）で自分を呼び、その答えを使って、今の答えを作る

基本の場合が無いと、関数は自分を呼び続けて、終わりません（この回の後半で、実際に見ます）。また、自分を呼ぶときには、基本の場合へ**近づいていく**ように、問題を小さくする必要があります。ここでは、`n` が 1 ずつ減って、いつか 0 になります。

### やってみよう

`factorial(5)` を `factorial(6)` に変えて、答えを確かめましょう（6! = 720 のはずです）。確かめたら、`factorial(5)` に戻します。

## 呼び出しの追跡：何が起きているか

`factorial(3)` を呼んだとき、中で何が起きているのかを、表示させて見てみます。次の関数は、`factorial` と同じ計算をしながら、呼ばれたときと、答えを返すときに、1行ずつ表示します。`depth`（深さ）は、何重に呼ばれているかを表す引数で、表示を右へずらす（字下げする）ために使います。`"  " * depth` は、空白2つを `depth` 回くり返した文字列です。

```python
def factorial_trace(n, depth=0):
    indent = "  " * depth
    print(f"{indent}factorial({n}) を呼んだ")
    if n == 0:
        print(f"{indent}→ 基本の場合：1 を返す")
        return 1
    result = n * factorial_trace(n - 1, depth + 1)
    print(f"{indent}→ {n} × (factorial({n - 1}) の結果) = {result} を返す")
    return result

factorial_trace(3)
```

次のように出ます。

    factorial(3) を呼んだ
      factorial(2) を呼んだ
        factorial(1) を呼んだ
          factorial(0) を呼んだ
          → 基本の場合：1 を返す
        → 1 × (factorial(0) の結果) = 1 を返す
      → 2 × (factorial(1) の結果) = 2 を返す
    → 3 × (factorial(2) の結果) = 6 を返す

次のことが読み取れます。

- `factorial(3)` は、答えを出す前に `factorial(2)` を呼び、その答えを待っている。`factorial(2)` も `factorial(1)` を、`factorial(1)` も `factorial(0)` を待っている。待っている関数が、**積み重なって**いく
- `factorial(0)` が基本の場合で、ここで初めて、答え（1）が返る
- 答えが返ると、待っていた関数が、**後から呼ばれたものから順に**（`factorial(1)`、`factorial(2)`、`factorial(3)` の順に）かけ算を終えて、答えを返す

この「積み重なっている呼び出し」の様子は、本を重ねるのに似ています。いちばん上の（新しい）呼び出しが終わるまで、下の呼び出しは待ちます。Python は、待っている呼び出しの記録を、内部で積み重ねて覚えています。この積み重ねの数が、この後の「再帰の深さ」です。

### やってみよう

`factorial_trace(3)` を `factorial_trace(5)` に変えましょう。字下げが深くなり、基本の場合に着くまでに、呼び出しが 6 回（5、4、3、2、1、0）あることが分かります。確かめたら、`factorial_trace(3)` に戻します。

## リストの合計を再帰で書く

階乗は数でしたが、リストにも再帰が使えます。リストの合計を、次のように考えます。

- 空のリストの合計は 0（基本の場合）
- そうでなければ、「先頭の値」＋「残り全部の合計」（自分を呼ぶ場合。残りは、先頭を除いた、1つ短いリスト）

「残り」は、スライス `numbers[1:]`（位置 1 から最後まで。教材1 第1部 第4回「リストとタプル」で習いました）で取り出せます。

```python
def total(numbers):
    if len(numbers) == 0:               # 基本の場合：空のリスト
        return 0
    return numbers[0] + total(numbers[1:])   # 先頭 + 残りの合計

print(total([3, 1, 4, 1, 5]))
print(total([]))
```

`14` と `0` が出ます。リストが 1 つずつ短くなるので、いつか空になり、基本の場合に着きます。

### 速く求めるくふう：累乗

もう1つ、`x` の `n` 乗を、再帰で求めてみます。ふつうに書くと、`x` を n 回かけることになります。ここでは、**半分ずつ**にします。たとえば `2¹⁰ = 2⁵ × 2⁵` で、`2⁵` を1回だけ求めれば、それを2乗すればすみます。n が奇数のときは、`2⁵ = 2² × 2² × 2` のように、1つ余ります。

```python
def power(x, n):
    if n == 0:                          # 基本の場合：x の 0 乗は 1
        return 1
    half = power(x, n // 2)             # 半分の指数で、1回だけ求める（// は割り算の切り捨て）
    if n % 2 == 0:                      # n が偶数
        return half * half
    return half * half * x              # n が奇数：1つ余る分の x をかける

print(power(2, 10))
print(power(3, 5))
print(power(2, 100) == 2 ** 100)        # ** は Python の累乗。同じ結果になるか
```

`1024`、`243`、`True` が出ます。指数が半分ずつになるので、100 乗でも、再帰の呼び出しは 8 回ほどですみます（100 → 50 → 25 → 12 → 6 → 3 → 1 → 0）。「問題を半分にする」考え方は、第5回「二分探索」と同じです。

### やってみよう

`power(2, 10)` を `power(2, 16)` に変えて、答え（65536）を確かめましょう。確かめたら、`power(2, 10)` に戻します。

## 再帰の深さには上限がある

呼び出しが積み重なる数には、上限があります。Python では、次のコードで、上限を見られます。

```python
import sys

print(sys.getrecursionlimit())
```

`1000` と出ます（Colab では、この値です。環境によって違うことがあります）。深さが 500 くらいの再帰なら、問題なく動きます。

```python
def count_down(n):
    if n == 0:
        return "着いた"
    return count_down(n - 1)

print(count_down(500))
```

`着いた` と出ます。では、深さが 100000 だったら、どうなるでしょうか。わざとエラーを出して、見てみます。

```python tags=["raises-exception"]
print(count_down(100000))
```

`RecursionError: maximum recursion depth exceeded`（再帰の深さが上限を超えた）というエラーが出ます。Python が、積み重ねの数を数えていて、上限を超えると、止めてくれます。

エラーが出る原因は、もう1つあります。**基本の場合を書き忘れた**ときです。

```python tags=["raises-exception"]
def bad(n):
    return bad(n - 1)           # 基本の場合が無い：永遠に自分を呼ぶ

print(bad(5))
```

こちらも `RecursionError` で止まります。第2回「アルゴリズムとは」で、`while` が終わらない例を見ました。再帰の場合は、止まらない代わりに、上限でエラーになります。

再帰の深さの上限は、再帰を使うときの注意点です。

- 基本の場合を、必ず書く。自分を呼ぶときは、基本の場合へ近づくようにする
- 深さが、データの大きさに比例して増える書き方（さきほどの `total` は、リストの長さと同じ深さ）は、大きなデータでは上限にぶつかる
- そのような場合は、`for` や `while` で書くほうが安全。たとえば、1 から 100000 までの合計は、繰り返しなら問題なく求められる

```python
def sum_loop(n):
    result = 0
    for i in range(1, n + 1):       # 1 から n までを足していく
        result += i
    return result

print(sum_loop(100000))
```

`5000050000` と出ます。一方、第5回「二分探索」や、さきほどの `power` のように、**問題が半分ずつになる**再帰は、深さが O(log n) ですむので、上限の心配はほとんどありません（100 万個のデータでも、深さは 20 ほどです）。

### やってみよう

`count_down(500)` を `count_down(800)` に変えて、動くことを確かめましょう。次に、`count_down(2000)` に変えると、深さが上限の 1000 を超えるので、`RecursionError` が出ます（ここでエラーが出るのは、正しい動きです）。確かめたら、`count_down(500)` に戻します。

## フィボナッチ数と、重複計算

もう1つ、再帰の定番の例を見ます。**フィボナッチ数**は、次のように決まる数の列です。

- 0 番目は 0、1 番目は 1
- 2 番目以降は、「1つ前」と「2つ前」の和

0, 1, 1, 2, 3, 5, 8, 13, 21, 34, … と続きます。定義がそのまま、再帰の形です。

```python
def fib(n):
    if n <= 1:                          # 基本の場合：0 番目は 0、1 番目は 1
        return n
    return fib(n - 1) + fib(n - 2)      # 自分を2回呼ぶ

print([fib(i) for i in range(10)])
```

`[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]` と出ます。ところが、この書き方は、n が大きくなると、急に遅くなります。何回呼ばれているのかを、数えてみます。呼び出しの回数を、辞書 `counter` に数えていきます（辞書の中身を書き換えるので、関数の中から使えます）。

```python
counter = {"calls": 0}

def fib_counted(n):
    counter["calls"] += 1               # 呼ばれるたびに、1 増やす
    if n <= 1:
        return n
    return fib_counted(n - 1) + fib_counted(n - 2)

for n in [10, 20, 25, 30]:
    counter["calls"] = 0
    value = fib_counted(n)
    print(n, value, counter["calls"])
```

次のように出ます。

    10 55 177
    20 6765 21891
    25 75025 242785
    30 832040 2692537

n が 10 から 30 に増えただけで、呼び出しの回数は、177 回から約 270 万回になりました。n が 5 増えるごとに、約 11 倍になっています（n が1つ増えるごとに約 1.6 倍ずつ増える、指数の増え方です。第3回「計算量」で見た、「n が1つ増えるごとに回数が2倍になる手順」（O(2ⁿ)）と同じ仲間の、とても急な増え方です）。

なぜ、こんなに増えるのでしょうか。`fib(6)` で、どの値が何回計算されたかを数えます。

```python
from collections import Counter     # 数を数える道具（教材1 第1部 第9回「ライブラリを使う」の、import の形）

seen = Counter()

def fib_seen(n):
    seen[n] += 1                        # n で呼ばれた回数を数える
    if n <= 1:
        return n
    return fib_seen(n - 1) + fib_seen(n - 2)

fib_seen(6)
print(sorted(seen.items()))
```

`[(0, 5), (1, 8), (2, 5), (3, 3), (4, 2), (5, 1), (6, 1)]` と出ます。`fib(1)` が 8 回、`fib(2)` が 5 回も、同じ計算をくり返しています。`fib(6)` は `fib(5)` と `fib(4)` を呼び、`fib(5)` もまた `fib(4)` を呼ぶので、同じ値を何度も計算します。これを**重複計算**といいます。全部で 25 回の呼び出しのうち、必要なのは 7 回（0 から 6 まで1回ずつ）だけです。

### やってみよう

`fib_seen(6)` を `fib_seen(10)` に変えて、`fib(1)` や `fib(2)` が何回計算されているかを見ましょう。確かめたら、`fib_seen(6)` に戻します。

## メモ化：一度求めた答えを覚えておく

重複計算は、**一度求めた答えを覚えておいて、同じ値が要るときは、覚えた答えを使う**ことで、なくせます。これを**メモ化**といいます。覚えておく場所には、辞書を使います（キーが `n`、値が `fib(n)`。教材1 第1部 第5回「辞書と集合」）。

```python
memo = {}                               # 求めた答えを覚えておく辞書
calls_memo = {"calls": 0}

def fib_memo(n):
    calls_memo["calls"] += 1
    if n in memo:                       # 覚えていれば、それを返す
        return memo[n]
    if n <= 1:
        result = n
    else:
        result = fib_memo(n - 1) + fib_memo(n - 2)
    memo[n] = result                    # 求めた答えを覚えておく
    return result

for n in [10, 20, 30]:
    memo.clear()                        # 比べるために、毎回、覚えたものを空にする
    calls_memo["calls"] = 0
    print(n, fib_memo(n), calls_memo["calls"])
```

次のように出ます。

    10 55 19
    20 6765 39
    30 832040 59

`fib(30)` の呼び出しが、約 270 万回から 59 回になりました。n が 10 増えるごとに、回数が 20 回ずつ増えるだけ（約 2n 回）です。各 `n` の答えを1回ずつしか計算しないので、手間は O(n) です。

メモ化は、よく使われる方法なので、Python には、それを自動でやる道具が、標準ライブラリの `functools` に入っています。**`lru_cache`** です。関数の定義の直前に `@lru_cache(maxsize=None)` と1行書くだけで、その関数の答えを自動で覚えてくれます（`@` で始まる行は**デコレータ**といい、関数に機能を付け足す書き方です。ここでは「おまじない」として使えば十分です）。

```python
from functools import lru_cache

@lru_cache(maxsize=None)                # この関数の答えを、自動で覚える
def fib_cached(n):
    if n <= 1:
        return n
    return fib_cached(n - 1) + fib_cached(n - 2)

print(fib_cached(90))
print(fib_cached.cache_info())          # 覚えた答えの、使われた回数など
```

次のように出ます。

    2880067194370816120
    CacheInfo(hits=88, misses=91, maxsize=None, currsize=91)

`fib(90)` が、一瞬で求まりました。最初の書き方では、とても終わらない回数の呼び出しになります。`misses=91` は、覚えていなくて、本当に計算した回数（0 から 90 までの 91 個）、`hits=88` は、覚えた答えを使えた回数です。

`lru_cache` を付けても、再帰であることは変わらないので、深さの上限は残ります。n が大きいと、再帰の上限でエラーになります。

```python tags=["raises-exception"]
fib_cached.cache_clear()                # 覚えた答えを空にする
print(fib_cached(5000))
```

深さが 5000 になるので、`RecursionError` になります。このような場合は、`for` で書き直す方法があります（`a, b = b, a + b` の形で、1つずつ進めます）。

```python
def fib_loop(n):
    a, b = 0, 1                         # a が n 番目、b が n+1 番目
    for _ in range(n):                  # _ は「使わない変数」の習慣的な名前
        a, b = b, a + b
    return a

print(fib_loop(90))
```

`2880067194370816120` と出ます。`fib_cached(90)` と同じです。

メモ化は、「同じ小さい問題を何度も解く」ような問題で、よく効きます。この考え方を、もっと広く使う方法は、第22回「動的計画法1」で扱う予定です。

### やってみよう

`fib_cached(90)` を `fib_cached(100)` に変えて、`cache_info()` の `misses` と `hits` を見ましょう（`misses` は 101（0 から 100 までの 101 個）、`hits` は 98 になるはずです。セルを動かし直すと、関数が定義し直されて、覚えた答えも空から始まります。確かめたら、`fib_cached(90)` に戻します）。

## 二分探索を再帰で書く

第5回「二分探索」の `binary_search` は、`while` で書きました。これを再帰で書き直します。「範囲 `lo` から `hi` の中で、`target` を探す」問題を、次のように考えます。

- 範囲が空（`lo > hi`）なら、見つからない（基本の場合）
- 真ん中が探す値なら、見つかった（基本の場合）
- 真ん中が探す値より小さければ、右半分で探す（自分を呼ぶ場合）
- 真ん中が探す値より大きければ、左半分で探す（自分を呼ぶ場合）

「右半分で探す」「左半分で探す」は、範囲が半分になった、同じ形の問題です。

```python
def binary_search_rec(numbers, target, lo, hi):
    if lo > hi:                                     # 基本の場合：範囲が空
        return -1
    mid = (lo + hi) // 2
    if numbers[mid] == target:                      # 基本の場合：見つかった
        return mid
    if numbers[mid] < target:                       # 右半分で探す
        return binary_search_rec(numbers, target, mid + 1, hi)
    return binary_search_rec(numbers, target, lo, mid - 1)     # 左半分で探す

numbers = [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]
print(binary_search_rec(numbers, 23, 0, len(numbers) - 1))
print(binary_search_rec(numbers, 10, 0, len(numbers) - 1))
```

`5` と `-1` が出ます（見つからないときは `-1`。第5回「二分探索」と同じ約束です）。`lo` と `hi` を引数にして、毎回、新しい範囲で自分を呼ぶのが、`while` の中で `lo` と `hi` を書き換えていたことの代わりです。呼び出しの様子を、追跡してみます。

```python
def binary_search_trace(numbers, target, lo, hi, depth=0):
    indent = "  " * depth
    print(f"{indent}範囲 {lo}〜{hi}")
    if lo > hi:
        print(f"{indent}→ 基本の場合：範囲が空。見つからない")
        return -1
    mid = (lo + hi) // 2
    print(f"{indent}真ん中 numbers[{mid}] = {numbers[mid]}")
    if numbers[mid] == target:
        print(f"{indent}→ 基本の場合：見つかった")
        return mid
    if numbers[mid] < target:
        return binary_search_trace(numbers, target, mid + 1, hi, depth + 1)
    return binary_search_trace(numbers, target, lo, mid - 1, depth + 1)

print(binary_search_trace(numbers, 23, 0, len(numbers) - 1))
print(binary_search_trace(numbers, 10, 0, len(numbers) - 1))
```

次のように出ます。

    範囲 0〜9
    真ん中 numbers[4] = 16
      範囲 5〜9
      真ん中 numbers[7] = 56
        範囲 5〜6
        真ん中 numbers[5] = 23
        → 基本の場合：見つかった
    5
    範囲 0〜9
    真ん中 numbers[4] = 16
      範囲 0〜3
      真ん中 numbers[1] = 5
        範囲 2〜3
        真ん中 numbers[2] = 8
          範囲 3〜3
          真ん中 numbers[3] = 12
            範囲 3〜2
            → 基本の場合：範囲が空。見つからない
    -1

範囲が、10 個から 5 個、2 個と、半分ずつ小さくなって、基本の場合に着きます。2回目の探索（10）では、最後に範囲が `3〜2` となり、`lo > hi` で、空になります。第5回「二分探索」で見た、「範囲が空になったら、見つからない」と同じです。

100 万個のリストでも、深さの上限は気になりません。

```python
big = list(range(0, 2_000_000, 2))      # 0, 2, 4, ..., 1999998（100万個の偶数。2_000_000 は 2000000 と同じで、_ は桁の区切り）
print(binary_search_rec(big, 1_999_998, 0, len(big) - 1))
print(binary_search_rec(big, 7, 0, len(big) - 1))
```

`999999` と `-1` が出ます。100 万個のリストでも、深さは約 20 ですむので、再帰の上限にはぶつかりません。

### やってみよう

`binary_search_trace(numbers, 23, ...)` の `23` を、いちばん左の `2` に変えて、呼び出しの深さを見ましょう（範囲が左へ左へと狭まります）。確かめたら、`23` に戻します。

## 実例：フォルダの大きさを求める

パソコンのフォルダは、**フォルダの中にフォルダが入る**入れ子（ネスト）になっています。ここでは、フォルダやファイルを、辞書で表します。それぞれに、名前 `name`、ファイル自身の大きさ `size`（KB）、中に入っているものの一覧 `children` を持たせます（ファイルの `children` は空のリスト）。

```python
tree = {"name": "project", "size": 0, "children": [
    {"name": "readme.txt", "size": 2, "children": []},
    {"name": "src", "size": 0, "children": [
        {"name": "main.py", "size": 15, "children": []},
        {"name": "util.py", "size": 8, "children": []},
    ]},
    {"name": "data", "size": 0, "children": [
        {"name": "raw", "size": 0, "children": [
            {"name": "a.csv", "size": 40, "children": []},
        ]},
    ]},
]}
```

フォルダの大きさは、「自分の大きさ」＋「中に入っているもの全部の大きさ」です。中のフォルダの大きさは、同じ方法で求められます。フォルダの深さが何段あっても、**同じ関数で**求められるのが、再帰の強みです。`for` だけで素直に書こうとすると、段数ごとに繰り返しを重ねることになり、段数が決まっていないデータでは書けません（再帰を使わない書き方もありますが、工夫が要ります）。

```python
def total_size(node):
    result = node["size"]                       # 自分の大きさ
    for child in node["children"]:              # 中に入っているもの1つずつについて
        result += total_size(child)             # その大きさを、再帰で求めて足す
    return result                               # children が空なら、自分の大きさだけが返る（基本の場合）

print(total_size(tree))
```

`65` と出ます（2 + 15 + 8 + 40）。ここでは、基本の場合は、`children` が空のとき（`for` が1回も回らない）です。フォルダごとの大きさと、字下げでの表示もやってみます。

```python
def show(node, depth=0):
    print("  " * depth + f"{node['name']}（{total_size(node)} KB）")
    for child in node["children"]:
        show(child, depth + 1)

show(tree)
```

次のように出ます。

    project（65 KB）
      readme.txt（2 KB）
      src（23 KB）
        main.py（15 KB）
        util.py（8 KB）
      data（40 KB）
        raw（40 KB）
          a.csv（40 KB）

このように、入れ子の形のデータは、再帰で書くと、データの形と、関数の形が、そろいます。

### やってみよう

`tree` の `"main.py"` の `"size"` を、15 から 100 に変えて動かしましょう。`project` の大きさが 150、`src` の大きさが 108 になるはずです。確かめたら、15 に戻します。

## 例題

### 問1（コードを少し変える）

`factorial` を参考にして、「1 から n までの整数の合計」を返す関数 `sum_to(n)` を、再帰で書いてください。`sum_to(0)` は 0、`sum_to(10)` は 55 になります。基本の場合と、自分を呼ぶ場合を、それぞれ決めてから書きます。

```python
def factorial(n):
    if n == 0:
        return 1
    return n * factorial(n - 1)

print(factorial(5))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。1 から n までの合計を、関数が自分を呼ぶ書き方（再帰）で書きたいです。答えは言わずに、基本の場合は何にすればよいか、ヒントを 1 つだけください。」

### 問2（コードを少し変える）

「フィボナッチ数と、重複計算」の節の `fib_counted` と、「メモ化」の節の `fib_memo` を使って、`n = 15` のときの、呼び出しの回数を、それぞれ求めてください。先に、増え方から、どちらが大きく、どちらが小さいかを予想してから動かします。`fib_memo` は、前に求めた答えが `memo` に残っていると、それを使ってしまい、回数が正しく数えられません。呼ぶ前に、`memo.clear()` で空にして、`calls_memo["calls"]` も 0 に戻します。

```python
counter = {"calls": 0}

def fib_counted(n):
    counter["calls"] += 1
    if n <= 1:
        return n
    return fib_counted(n - 1) + fib_counted(n - 2)

counter["calls"] = 0
print(fib_counted(10), counter["calls"])
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。メモ化したフィボナッチ数の関数が呼ばれた回数を、数えて表示したいです。答えは言わずに、数えるための変数をどこに置けばよいか、ヒントを 1 つだけください。」

### 問3（自分で書く）

文字列が**回文**（前から読んでも後ろから読んでも同じ。`level` など）かどうかを調べる関数 `is_palindrome(s)` を、再帰で書いてください。考え方は、「長さが 0 か 1 なら回文（基本の場合）」「最初と最後の文字が違えば回文ではない（基本の場合）」「そうでなければ、最初と最後を除いた真ん中の文字列が回文か、を調べる（自分を呼ぶ場合）」です。`is_palindrome("level")` が `True`、`is_palindrome("abca")` が `False`、`is_palindrome("")` が `True` になることを、`assert` で確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。文字列の最初と最後の 1 文字を除いた、真ん中の部分を取り出す書き方を知りたいです。答えは言わずに、スライスのヒントを 1 つだけください。」

### 問4（自分で書く）

「二分探索を再帰で書く」の節の `binary_search_rec` を参考にして、「真ん中の値を見た回数」を返す関数 `count_steps(numbers, target, lo, hi)` を、再帰で書いてください。見つかっても、見つからなくても、見た回数を返します（範囲が空のときは 0 回、真ん中を見るたびに 1 回）。`numbers = [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]` で、`23` を探すと 3、`10` を探すと 4 になることを、`assert` で確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。再帰の二分探索で、真ん中を見た回数を数えたいです。答えは言わずに、基本の場合で何を返すか、ヒントを 1 つだけください。」

## この回のポイント

- 再帰は、関数が自分自身を呼ぶ書き方。「基本の場合」（答えを直接返す）と、「自分を呼ぶ場合」（もっと小さい問題で自分を呼ぶ）の、2つが必要
- 呼び出しは積み重なり、基本の場合から順に答えが戻ってくる。深さには上限（Colab では約 1000）があり、基本の場合を忘れたり、深すぎたりすると `RecursionError` になる
- フィボナッチ数の素直な再帰は、同じ値を何度も計算する（`fib(30)` で約 270 万回）。答えを覚えておく「メモ化」（`lru_cache`）で、回数が約 2n 回に減る
- 二分探索や累乗のように、問題が半分になる再帰は、深さが O(log n) ですむ。入れ子のデータ（フォルダなど）も、再帰で書くと自然に書ける

## 解答

### 問1の解答

```python
def sum_to(n):
    if n == 0:                      # 基本の場合：0 までの合計は 0
        return 0
    return n + sum_to(n - 1)        # n + (n - 1 までの合計)

print(sum_to(0))
print(sum_to(10))
assert sum_to(0) == 0
assert sum_to(10) == 55
```

`0` と `55` が出ます。`factorial` の `1` を `0` に、かけ算 `*` を足し算 `+` に変えた形です。基本の場合を 0 にするのは、「何も足さない」ときの合計が 0 だからです（かけ算では、「何もかけない」ときの積が 1）。

### 問2の解答

```python
counter = {"calls": 0}

def fib_counted(n):
    counter["calls"] += 1
    if n <= 1:
        return n
    return fib_counted(n - 1) + fib_counted(n - 2)

memo = {}
calls_memo = {"calls": 0}

def fib_memo(n):
    calls_memo["calls"] += 1
    if n in memo:
        return memo[n]
    if n <= 1:
        result = n
    else:
        result = fib_memo(n - 1) + fib_memo(n - 2)
    memo[n] = result
    return result

counter["calls"] = 0
print(fib_counted(15), counter["calls"])
print(fib_memo(15), calls_memo["calls"])
```

`610 1973` と `610 29` が出ます。同じ答え（610）を出すのに、覚えておく書き方は、呼び出しが約 70 分の 1 ですみます。`n = 15` では、メモ化なしの 1973 回に対して、メモ化ありは 29 回（約 2n 回）です。

### 問3の解答

```python
def is_palindrome(s):
    if len(s) <= 1:                     # 基本の場合：0 文字か 1 文字は回文
        return True
    if s[0] != s[-1]:                   # 基本の場合：最初と最後が違う
        return False
    return is_palindrome(s[1:-1])       # 最初と最後を除いた真ん中を調べる

assert is_palindrome("level") == True
assert is_palindrome("abca") == False
assert is_palindrome("") == True
print(is_palindrome("level"), is_palindrome("abca"), is_palindrome(""))
```

`True False True` が出ます。`s[1:-1]` は、位置 1 から、最後の1つ手前までのスライスで、最初と最後を除いた文字列です。呼ぶたびに 2 文字ずつ短くなり、いつか長さが 0 か 1 になるので、基本の場合に着きます。

### 問4の解答

```python
def count_steps(numbers, target, lo, hi):
    if lo > hi:                                     # 基本の場合：範囲が空。1回も見ない
        return 0
    mid = (lo + hi) // 2
    if numbers[mid] == target:                      # 基本の場合：今の1回で見つかった
        return 1
    if numbers[mid] < target:
        return 1 + count_steps(numbers, target, mid + 1, hi)
    return 1 + count_steps(numbers, target, lo, mid - 1)

numbers = [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]
assert count_steps(numbers, 23, 0, len(numbers) - 1) == 3
assert count_steps(numbers, 10, 0, len(numbers) - 1) == 4
print(count_steps(numbers, 23, 0, len(numbers) - 1), count_steps(numbers, 10, 0, len(numbers) - 1))
```

`3 4` が出ます。「今の1回」と「残りの範囲での回数」を足す形（`1 + count_steps(…)`）にするのがコツです。追跡の出力で、真ん中を見たのは、23 で 3 回（16、56、23）、10 で 4 回（16、5、8、12）でした。

次の回：第8回「並べ替え2」
