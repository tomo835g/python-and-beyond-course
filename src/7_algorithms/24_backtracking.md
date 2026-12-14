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

# 教材7「アルゴリズムとデータ構造」第24回　バックトラッキング

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/24_backtracking.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 全探索を「選ぶ → 進む → 戻す」の再帰で書き、部分集合や並べ方を、1つずつ作りながら調べられる
- 「この先は見込みがない」と分かった時点で探すのをやめる枝刈りを入れて、部分和・N クイーン・小さな数独を解ける
- 呼び出しの回数を数えて、全探索と比べられる。手間が最悪では指数のままであることも分かる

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
- 教材7 第6回「並べ替え1」
- 教材7 第7回「再帰」

## 準備

この回で使う道具を、先に読み込みます。`combinations`、`product` は第4回「全探索」で使った、選び方の組を全部作る道具です。`permutations` は、その仲間で、「いくつかのものを1列に並べる並べ方」を全部作ってくれます。この回では、自分で書いた関数の答えを、これらを使った素朴な全探索と突き合わせて確かめます。`random` は乱数です（import の形は教材1 第1部 第9回「ライブラリを使う」）。`random.Random(0)` は、最初の状態を 0 に決めた乱数の道具で、`rng.randint(a, b)` は、`a` 以上 `b` 以下の整数を1つ返します。表を出すときの `f"{n:>3}"` は、「3文字の幅に右寄せ」で、列をそろえる書き方です（第6回「並べ替え1」で使いました）。

```python
import random
from itertools import combinations, permutations, product
```

## 全探索を「木」で見る

第4回「全探索」では、「候補を全部作って、1つずつ条件を確かめる」やり方を学びました。たとえば、3つの品物 `a`、`b`、`c` を、それぞれ「入れる」か「入れない」か決めていくと、候補は 2 × 2 × 2 = 8 通りです。この決め方を、枝分かれの図で表してみます。

```text
最初（何も決めていない）
├─ a を入れる
│   ├─ b を入れる
│   │   ├─ c を入れる      → [a, b, c]
│   │   └─ c を入れない    → [a, b]
│   └─ b を入れない
│       ├─ c を入れる      → [a, c]
│       └─ c を入れない    → [a]
└─ a を入れない
    ├─ b を入れる
    │   ├─ c を入れる      → [b, c]
    │   └─ c を入れない    → [b]
    └─ b を入れない
        ├─ c を入れる      → [c]
        └─ c を入れない    → []
```

上から下へ1つずつ決めていくと、枝が分かれていきます。逆さにした木のように見えるので、**探索の木**と呼びます。いちばん下の端（**葉**）が、決め終わった1つの候補です。品物が n 個なら、葉は `2 ** n` 個です。

ここで、条件があるとします。「入れた品物の重さの合計が 5 以下」のような条件です。`a` と `b` を入れた時点で、もう重さが 5 を超えているなら、そのあとの `c` を入れるか入れないかを決めても、条件は満たせません。**その先の枝は、全部たどる必要がありません**。このように、見込みのない枝を、途中で切り落とすことを**枝刈り**（えだがり）と言います。

**バックトラッキング**（後戻り）は、この木を、再帰を使って**1つずつ決めながら**たどり、行き止まりや枝刈りのところで、1つ前の状態に戻って、別の選び方を試す方法です。全探索が「候補を全部作ってから確かめる」なら、バックトラッキングは「作りながら確かめて、だめなら途中で戻る」です。

## 部分集合を作る：選ぶ → 進む → 戻す

まず、枝刈りなしで、木をたどってみます。品物のリスト `items` から、入れる品物の選び方（部分集合）を全部作る関数です。再帰（第7回「再帰」）で、先頭から順に、「入れる」「入れない」を決めます。

```python
def make_subsets(items, i, chosen, results):
    """items[i] 以降について、入れるか入れないかを決めていく。決め終わったら results に足す"""
    if i == len(items):                            # 全部決め終わった（再帰の、基本の場合）
        results.append(list(chosen))               # chosen のコピーを保存する
        return
    chosen.append(items[i])                        # 選ぶ：items[i] を入れる
    make_subsets(items, i + 1, chosen, results)    # 進む：次の品物を決める
    chosen.pop()                                   # 戻す：入れたものを取り出して、元の状態に
    make_subsets(items, i + 1, chosen, results)    # 入れない道へ（何も足していないので、戻すものもない）


def subsets(items):
    """items の部分集合を、すべて list で返す"""
    results = []
    make_subsets(items, 0, [], results)
    return results


print(subsets(["a", "b", "c"]))
```

次のように出ます。

    [['a', 'b', 'c'], ['a', 'b'], ['a', 'c'], ['a'], ['b', 'c'], ['b'], ['c'], []]

先ほどの木を、上から順にたどった結果と、同じ並びです。3つの動きが、バックトラッキングの形です。

- **選ぶ**：`chosen.append(items[i])`。今の選び方に、1つ足す
- **進む**：`make_subsets(items, i + 1, ...)`。次を決める再帰の呼び出し
- **戻す**：`chosen.pop()`。足したものを取り除いて、**呼ぶ前と同じ状態**に戻す

「戻す」を忘れると、次の選び方に、前の選び方が残ってしまいます。`chosen` は、すべての呼び出しで**同じ1つのリスト**を使い回していて、足したら必ず戻す、という約束で成り立っています。

もう1つ、注意があります。答えを保存するところで、`list(chosen)` と、**コピー**を作っています。わざと、コピーしない版を動かしてみます。

```python
def make_subsets_bad(items, i, chosen, results):
    """わざと間違えた版：chosen そのものを保存してしまう"""
    if i == len(items):
        results.append(chosen)                     # コピーしていない
        return
    chosen.append(items[i])
    make_subsets_bad(items, i + 1, chosen, results)
    chosen.pop()
    make_subsets_bad(items, i + 1, chosen, results)


bad_results = []
make_subsets_bad(["a", "b", "c"], 0, [], bad_results)
print(bad_results)
```

`[[], [], [], [], [], [], [], []]` と出ます。保存したのは、同じ1つのリスト `chosen` への「参照」で、最後には全部取り出されて空になるので、8個とも空です（教材1 第1部 第4回「リストとタプル」の、`b = a` はコピーではない、という話と同じです）。`list(chosen)` でコピーを作ると、その時点の中身が、別のリストとして残ります。

作った関数が正しいかを、第4回「全探索」の `combinations` で確かめます。`combinations(items, k)` は、`items` から `k` 個を選ぶ組を全部作るので、`k` を 0 から `len(items)` まで変えれば、全部の部分集合になります。乱数は固定します。

```python
rng = random.Random(0)                             # 乱数を固定する
for _ in range(100):
    n = rng.randint(0, 8)
    items = rng.sample(range(100), n)              # 重ならない n 個の数
    expected = [group for k in range(n + 1) for group in combinations(items, k)]
    mine = [tuple(s) for s in subsets(items)]
    assert sorted(mine) == sorted(expected)        # 並びは違ってよいので、並べ替えてから比べる
    assert len(mine) == 2 ** n
print("ランダムな 100 通りの例で、全探索と一致しました")
```

`ランダムな 100 通りの例で、全探索と一致しました` と出ます。`rng.sample(range(100), n)` は、0 〜 99 から、重ならないように n 個を選びます。`sorted` で並べ替えてから比べているのは、作る順番が違っても、同じ集まりなら一致とみなすためです。

### やってみよう

`subsets` に、4つの文字のリスト（たとえば `["w", "x", "y", "z"]`）を渡して、結果の個数を `len()` で数え、`2 ** 4` と比べましょう。5つにすると、何個になるでしょうか。

## 順列を作る：使ったかどうかの印をつける

次は、並べ方（**順列**）を全部作ります。3つの文字 `a`、`b`、`c` を1列に並べる並べ方は、3 × 2 × 1 = 6 通りです。先頭から順に、「まだ使っていないものから1つ選ぶ」を繰り返します。使ったかどうかは、`used` というリストに、`True` と `False` で印をつけて覚えます。「選ぶ → 進む → 戻す」の「戻す」では、`chosen` の `pop` に加えて、`used` の印も戻します。

また、この関数は、**呼び出しが何回あったか**も数えて返します。1回の呼び出しは、木の1つの点（途中まで決めた状態）に、ちょうど対応します。自分自身を呼ぶたびに、その回数を足していきます。

```python
def make_orders(items, chosen, used, results):
    """並べ方を全部作って results に足す。呼び出しの回数（木の点の数）を返す"""
    calls = 1                                      # 自分の呼び出し 1 回
    if len(chosen) == len(items):                  # 全員並べ終わった
        results.append(tuple(chosen))
        return calls
    for k in range(len(items)):
        if not used[k]:                            # まだ使っていないものだけ
            used[k] = True                         # 選ぶ（使った印）
            chosen.append(items[k])
            calls += make_orders(items, chosen, used, results)    # 進む
            chosen.pop()                           # 戻す
            used[k] = False                        # 印も戻す
    return calls


def all_orders(items):
    """items の並べ方を全部と、呼び出しの回数を返す"""
    results = []
    calls = make_orders(items, [], [False] * len(items), results)
    return results, calls


orders, calls = all_orders(["a", "b", "c"])
print(orders)
print(calls)
```

次のように出ます。

    [('a', 'b', 'c'), ('a', 'c', 'b'), ('b', 'a', 'c'), ('b', 'c', 'a'), ('c', 'a', 'b'), ('c', 'b', 'a')]
    16

呼び出しは 16 回です。内訳は、最初の 1 回、1 人目を決めたあとの 3 回、2 人目まで決めたあとの 6 回、3 人目まで決めたあと（葉）の 6 回で、1 + 3 + 6 + 6 = 16 です。

`permutations` で、全探索と突き合わせます。`permutations(items)` は、並べ方を、先頭から順に小さい添字を優先して作るので、この関数と並びまで同じになります。

```python
rng = random.Random(1)                             # 乱数を固定する
for _ in range(100):
    n = rng.randint(0, 6)
    items = rng.sample(range(100), n)
    orders, calls = all_orders(items)
    assert orders == list(permutations(items))
print("ランダムな 100 通りの例で、permutations と一致しました")

for n in [6, 7]:
    print(n, all_orders(list(range(n)))[1])
```

`ランダムな 100 通りの例で、permutations と一致しました` のあと、`6 1957` と `7 13700` が出ます。要素が1つ増えるだけで、呼び出しは、約 7 倍になります。並べ方は n 個で `n!`（n の階乗。`1 × 2 × … × n`）通りあり、とても速く増えます。ここまでは、枝刈りなしなので、全探索と同じ手間です。

### やってみよう

`all_orders` に4つの文字のリストを渡して、並べ方の数と呼び出しの回数を表示しましょう。並べ方の数は、`4 * 3 * 2 * 1` と合っているでしょうか。

## 枝刈り：部分和

いよいよ、枝刈りを入れます。**部分和**の問題です。正の整数のリスト `numbers` から、いくつかを選んで、**合計がちょうど `target` になる組**を、全部見つけます。たとえば、`[8, 6, 7, 5, 3, 10, 9]` から、合計 15 になる組を探します（`8 + 7` など）。選ぶ数は、リストの順に並べたまま、同じ数を2回使うことはありません。

選ぶか選ばないかを、先頭から順に決めていく木は、さっきの部分集合と同じです。そこに、2つの枝刈りを入れます。数は全部正なので、次のことが言えます。

- 今の合計が `target` を**超えたら**、これ以上足すと、もっと大きくなるので、その先は見込みがない
- 今の合計に、**残りを全部足しても** `target` に**届かない**なら、その先は見込みがない

2つ目のために、「`i` 番目以降の合計」を、あらかじめ `rest[i]` に計算しておきます。比べるために、枝刈りなしの版（葉まで行ってから確かめる）も作ります。

```python
def sum_plain(numbers, i, chosen, total, target, results):
    """枝刈りなし。葉まで行ってから、合計を確かめる。呼び出しの回数を返す"""
    calls = 1
    if i == len(numbers):
        if total == target:
            results.append(tuple(chosen))
        return calls
    chosen.append(numbers[i])                                                       # 選ぶ
    calls += sum_plain(numbers, i + 1, chosen, total + numbers[i], target, results) # 進む
    chosen.pop()                                                                    # 戻す
    calls += sum_plain(numbers, i + 1, chosen, total, target, results)              # 選ばない道
    return calls


def sum_pruned(numbers, rest, i, chosen, total, target, results):
    """枝刈りあり。呼び出しの回数を返す"""
    calls = 1
    if total == target:                            # ちょうどになった（正の数なので、これ以上足せない）
        results.append(tuple(chosen))
        return calls
    if total > target or i == len(numbers) or total + rest[i] < target:   # 見込みなし：ここで戻る
        return calls
    chosen.append(numbers[i])
    calls += sum_pruned(numbers, rest, i + 1, chosen, total + numbers[i], target, results)
    chosen.pop()
    calls += sum_pruned(numbers, rest, i + 1, chosen, total, target, results)
    return calls


def find_sums(numbers, target, prune=True):
    """合計が target になる組を全部と、呼び出しの回数を返す（numbers は正の整数）"""
    results = []
    if prune:
        rest = [sum(numbers[i:]) for i in range(len(numbers) + 1)]   # rest[i]：i 番目以降の合計
        calls = sum_pruned(numbers, rest, 0, [], 0, target, results)
    else:
        calls = sum_plain(numbers, 0, [], 0, target, results)
    return results, calls


numbers = [8, 6, 7, 5, 3, 10, 9]
found, calls_pruned = find_sums(numbers, 15)
_, calls_plain = find_sums(numbers, 15, prune=False)
print(sorted(found))
print("枝刈りあり：", calls_pruned, "回、なし：", calls_plain, "回")
```

次のように出ます。

    [(5, 10), (6, 9), (7, 5, 3), (8, 7)]
    枝刈りあり： 109 回、なし： 255 回

組は4つ見つかりました。枝刈りなしの呼び出しは、7個の数に対して、`2 ** 8 - 1 = 255` 回で、木の全部の点です。枝刈りありは 109 回で、半分以下です。

全探索（`combinations`）と突き合わせます。

```python
def sums_brute(numbers, target):
    """全探索：選び方を全部作って、合計を調べる"""
    results = []
    for k in range(len(numbers) + 1):
        for group in combinations(numbers, k):
            if sum(group) == target:
                results.append(group)
    return results


rng = random.Random(2)                             # 乱数を固定する
for _ in range(200):
    n = rng.randint(0, 10)
    numbers = [rng.randint(1, 9) for _ in range(n)]
    target = rng.randint(1, 30)
    expected = sorted(sums_brute(numbers, target))
    assert sorted(find_sums(numbers, target)[0]) == expected
    assert sorted(find_sums(numbers, target, prune=False)[0]) == expected
print("ランダムな 200 通りの例で、全探索と一致しました")
```

`ランダムな 200 通りの例で、全探索と一致しました` と出ます（数が重なっていてもよい例で、選ぶ位置が違えば別の組として数えます）。

数が増えると、差は大きくなります。呼び出しの回数を比べてみます。

```python
print(f"{'n':>3}{'target':>8}{'solutions':>11}{'plain':>10}{'pruned':>9}")
for n in [10, 16, 20]:
    rng = random.Random(1)                         # 乱数を固定する
    numbers = [rng.randint(1, 30) for _ in range(n)]
    target = sum(numbers) // 4
    plain_found, plain_calls = find_sums(numbers, target, prune=False)
    pruned_found, pruned_calls = find_sums(numbers, target)
    assert sorted(plain_found) == sorted(pruned_found)
    print(f"{n:>3}{target:>8}{len(pruned_found):>11}{plain_calls:>10}{pruned_calls:>9}")
```

次のように出ます。列は、数の個数 `n`、合計の目標 `target`、見つかった組の数 `solutions`、枝刈りなしの呼び出し回数 `plain`、枝刈りありの呼び出し回数 `pruned` です。

      n  target  solutions     plain   pruned
     10      40          5      2047      433
     16      64        146    131071     8917
     20      77       1739   2097151   111201

20 個の数で、枝刈りなしは約 210 万回、枝刈りありは約 11 万回で、およそ 19 分の 1 です。同じ答えが、少ない呼び出しで得られました。

### やってみよう

上の `numbers = [8, 6, 7, 5, 3, 10, 9]` を、別の変数名（たとえば `my_numbers`）に、自分で選んだ数で作り、`find_sums(my_numbers, 目標)` を動かしましょう。目標の値を変えると、見つかる組の数と、枝刈りありの呼び出しの回数が、どう変わるでしょうか（`target` に、合計より大きな数を入れると、どうなるかも試してください）。

## N クイーン：行ごとに駒を置く

次は、有名なパズルです。**N クイーン**は、`N × N` のチェス盤に、N 個の**クイーン**を置く問題です。クイーンは、チェスで、縦・横・斜めに、何マスでも動ける駒です。どのクイーンも、ほかのクイーンと**同じ縦・横・斜めの線の上にない**ように、N 個置けるか、また、その置き方は何通りあるか、を求めます。

考え方は、次の通りです。

- 1行に必ず1個のクイーンが入るので、**1行目から順に、どの列に置くか**を決めていく
- 置く前に、すでに置いたクイーンと、**同じ列か、同じ斜めではないか**を調べる（同じ行には、そもそも置かない）。ぶつかるなら、そこには置かない（枝刈り）
- N 行すべてに置けたら、1つの解

`cols[r]` を、「`r` 行目のクイーンがいる列」とします。新しいクイーンを `row` 行目の `col` 列に置くとき、すでに置いた `r` 行目の列 `c` とぶつかるのは、同じ列（`c == col`）か、斜め、つまり行の差 `row - r` と、列の差 `abs(c - col)` が等しいときです（`abs` は、符号を取った**絶対値**を返す関数です。`abs(-3)` は 3 です）。

```python
def is_safe(cols, col):
    """今 len(cols) 行目に、col 列へ置いてよいか（すでに置いたクイーンとぶつからないか）"""
    row = len(cols)
    for r, c in enumerate(cols):                   # r 行目のクイーンは、c 列
        if c == col or abs(c - col) == row - r:    # 同じ列か、同じ斜め
            return False
    return True


def place(n, cols, results, prune=True):
    """cols の続きを、行ごとに決める。呼び出しの回数を返す。prune=False なら、ぶつかっても置く"""
    calls = 1
    if len(cols) == n:                             # N 行すべてに置いた
        results.append(tuple(cols))
        return calls
    for col in range(n):
        if (not prune) or is_safe(cols, col):      # 枝刈り：ぶつかるところには置かない
            cols.append(col)                       # 選ぶ
            calls += place(n, cols, results, prune)   # 進む
            cols.pop()                             # 戻す
    return calls


def queens(n, prune=True):
    """N クイーンの解を全部と、呼び出しの回数を返す"""
    results = []
    calls = place(n, [], results, prune)
    if not prune:                                  # 枝刈りなしでは、最後にまとめて確かめる
        results = [p for p in results if all(is_safe(list(p[:i]), p[i]) for i in range(n))]
    return results, calls


solutions, calls = queens(6)
print(len(solutions), "通り、呼び出し", calls, "回")
print(solutions[0])
for col in solutions[0]:
    print("".join("Q" if k == col else "." for k in range(6)))
```

次のように出ます。

    4 通り、呼び出し 153 回
    (1, 3, 5, 0, 2, 4)
    .Q....
    ...Q..
    .....Q
    Q.....
    ..Q...
    ....Q.

6 × 6 の盤では、解は4通りです。`(1, 3, 5, 0, 2, 4)` は、行も列も 0 から数えて、0 行目（いちばん上）のクイーンは 1 列目、1 行目は 3 列目、…という意味で、下に盤の形で出しました（`Q` がクイーン）。

枝刈りなし（`prune=False`）の版は、ぶつかるかどうかを調べず、各行にどの列でも置いて、N 行そろってから、まとめて確かめます。これは、本当に全部を試す全探索です。突き合わせは、さらに別の方法でも行います。「どの列も1回ずつ使う」置き方を、`permutations` で全部作り、斜めを確かめる方法です（`all(条件 for ...)` は、すべての場合で条件が成り立つときだけ `True` を返します）。

```python
def queens_count_brute(n):
    """全探索：どの列も1回ずつ使う置き方を全部作り、斜めにぶつかるものを除いて数える"""
    count = 0
    for p in permutations(range(n)):               # p[i]：i 行目のクイーンの列
        if all(abs(p[i] - p[j]) != j - i for i in range(n) for j in range(i + 1, n)):
            count += 1
    return count


print(f"{'n':>3}{'solutions':>11}{'full':>12}{'backtrack':>11}")
for n in range(4, 9):
    solutions, calls_backtrack = queens(n)
    assert len(solutions) == queens_count_brute(n)
    calls_full = sum(n ** k for k in range(n + 1))   # 枝刈りなしの、木の点の数（行ごとに n 通り）
    if n <= 6:                                       # 小さいうちは、実際に全部たどって確かめる
        plain_solutions, plain_calls = queens(n, prune=False)
        assert plain_calls == calls_full and sorted(plain_solutions) == sorted(solutions)
    print(f"{n:>3}{len(solutions):>11}{calls_full:>12}{calls_backtrack:>11}")
```

次のように出ます。列は、盤の大きさ `n`、解の数 `solutions`、枝刈りなしの呼び出しの回数 `full`、枝刈りありの呼び出しの回数 `backtrack` です。

      n  solutions        full  backtrack
      4          2         341         17
      5         10        3906         54
      6          4       55987        153
      7         40      960800        552
      8         92    19173961       2057

`full` の列は、`n` が 6 までは、実際に枝刈りなしで全部たどった回数と一致することを確かめた上で、7 と 8 は、同じ式で計算した値です（8 まで実際に回すと、長くかかります）。8 × 8 の盤では、全部たどると約 1900 万回の呼び出しですが、枝刈りありは 2057 回で、約 9300 分の 1 です。枝刈りありのほうは、1回の呼び出しの中で、ぶつかるかどうかを調べる手間（多くて N × N くらい）が余分にかかりますが、呼び出しの回数の桁の差に比べれば、小さな差です。

ちなみに、8 × 8 の盤の 64 マスから、クイーンを置く 8 マスを選ぶ選び方は、何通りあるでしょうか。`math.comb(64, 8)` は、「64 個から 8 個を選ぶ選び方の数」を返します。

```python
from math import comb

print(comb(64, 8))
```

`4426165368` と出ます。約 44 億通りです。クイーンの置き方を、何も考えずに全部試すのは、現実的ではありません。上の `full` の約 1900 万は、「1行に1個」と決めたことで、ここからすでに大きく減った数です。枝刈りは、そこからさらに減らしています。

もう少し大きな盤でも、動かしてみます。

```python
for n in [10, 12]:
    solutions, calls = queens(n)
    print(n, len(solutions), calls)
```

`10 724 35539` と、`12 14200 856189` が出ます。枝刈りがあっても、n が大きくなると、呼び出しの回数も、解の数も、増えていきます。

### やってみよう

`queens(5)` で、5 × 5 の盤の解を作り、そのうち2つを、上の `Q` と `.` の形で表示してみましょう。見た目は、どう違うでしょうか。

## 数独を解く：小さな版で

**数独**は、マスに数字を入れるパズルです。ここでは、小さな **4 × 4 の数独**を使います。ルールは、次の通りです。

- 1 〜 4 の数字を、空いているマスに入れる
- **どの行にも、どの列にも、2 × 2 の太枠（左上、右上、左下、右下）の中にも、1 〜 4 が1回ずつ**入る

盤は、16個の数字を並べた1本のリスト `grid` で表し、0 を空欄とします。`pos` 番目のマスは、`pos // 4` 行目、`pos % 4` 列目です（`//` は割り算の商、`%` は余りです）。

解き方は、バックトラッキングそのものです。

- 空欄を、先頭から1つ見つける
- そこに入れてよい数字（同じ行・列・太枠にまだない数字）を、**候補**として調べる
- 候補を1つずつ入れて（選ぶ）、次の空欄へ進み（進む）、戻ってきたら空欄に戻す（戻す）
- 空欄がなくなったら、1つの解

候補が1つもない空欄が出たら、そこで行き止まりです。1つ前に戻って、別の数字を試します。これが、枝刈りです。

```python
def candidates(grid, pos):
    """pos 番目のマスに入れてよい数字（同じ行・列・太枠にまだ無い数字）を、小さい順に返す"""
    r, c = pos // 4, pos % 4
    used = set()                                   # すでに使われている数字
    for k in range(4):
        used.add(grid[r * 4 + k])                  # 同じ行
        used.add(grid[k * 4 + c])                  # 同じ列
    top, left = r // 2 * 2, c // 2 * 2             # 太枠の左上のマスの、行と列
    for dr in range(2):
        for dc in range(2):
            used.add(grid[(top + dr) * 4 + left + dc])
    return [d for d in range(1, 5) if d not in used]    # 0（空欄）は 1 〜 4 に含まれないので、気にしなくてよい


def fill(grid, results):
    """空欄を埋めていく。解を results に足し、呼び出しの回数を返す。grid は、終わると元に戻る"""
    calls = 1
    if 0 not in grid:                              # 空欄が無い：解
        results.append(tuple(grid))
        return calls
    pos = grid.index(0)                            # 先頭の空欄
    for d in candidates(grid, pos):
        grid[pos] = d                              # 選ぶ
        calls += fill(grid, results)               # 進む
        grid[pos] = 0                              # 戻す（空欄に戻す）
    return calls


def solve(puzzle):
    """4 × 4 数独の解を、全部と呼び出しの回数で返す（puzzle は書き換えない）"""
    results = []
    calls = fill(list(puzzle), results)            # コピーを作って渡す
    return results, calls


def show(grid):
    for r in range(4):
        print(" ".join(str(x) if x else "." for x in grid[r * 4:r * 4 + 4]))


puzzle = [1, 0, 0, 4,
          0, 4, 1, 0,
          0, 1, 0, 3,
          4, 0, 0, 1]
show(puzzle)
answers, calls = solve(puzzle)
print("解の数：", len(answers), "　呼び出し：", calls, "回")
show(answers[0])
```

次のように出ます。

    1 . . 4
    . 4 1 .
    . 1 . 3
    4 . . 1
    解の数： 1 　呼び出し： 12 回
    1 2 3 4
    3 4 1 2
    2 1 4 3
    4 3 2 1

空欄は8個で、解は1通りです。呼び出しは、12 回で解けました。

全探索と、突き合わせます。全探索は、空欄に 1 〜 4 を入れる全部の組（`product` で作る）を試し、盤が完成しているかを、行・列・太枠のすべてで確かめます。この盤の空欄は 8 個なので、`4 ** 8 = 65536` 通りです。

```python
def is_complete(grid):
    """16個の数字が、4 × 4 数独のルールを満たしているか"""
    groups = []
    for k in range(4):
        groups.append([grid[k * 4 + j] for j in range(4)])         # k 行目
        groups.append([grid[j * 4 + k] for j in range(4)])         # k 列目
    for top in (0, 2):
        for left in (0, 2):
            groups.append([grid[(top + a) * 4 + left + b] for a in range(2) for b in range(2)])   # 太枠
    return all(sorted(g) == [1, 2, 3, 4] for g in groups)


def solve_brute(puzzle):
    """全探索：空欄に 1 〜 4 を入れる全部の組を試す"""
    blanks = [i for i, v in enumerate(puzzle) if v == 0]
    results = []
    for digits in product(range(1, 5), repeat=len(blanks)):
        grid = list(puzzle)
        for pos, d in zip(blanks, digits):
            grid[pos] = d
        if is_complete(grid):
            results.append(tuple(grid))
    return results


print(len(solve_brute(puzzle)), solve_brute(puzzle) == answers)

# ランダムな問題で、突き合わせる（正しい盤から、数字をいくつか消して作る）
base = [1, 2, 3, 4,
        3, 4, 1, 2,
        2, 1, 4, 3,
        4, 3, 2, 1]
rng = random.Random(3)                             # 乱数を固定する
for _ in range(40):
    perm = [0] + rng.sample([1, 2, 3, 4], 4)       # 数字をランダムに入れ替える対応表（0 は 0 のまま）
    grid = [perm[x] for x in base]
    for pos in rng.sample(range(16), rng.randint(2, 7)):   # 2 〜 7 個のマスを空欄にする
        grid[pos] = 0
    assert sorted(solve(grid)[0]) == sorted(solve_brute(grid))
print("ランダムな 40 問で、全探索と一致しました")
```

`1 True` と、`ランダムな 40 問で、全探索と一致しました` が出ます。`rng.sample([1, 2, 3, 4], 4)` は、4つの数字を並べ替えたものです。数字を入れ替えても、数独のルールを満たす盤のままなので、そこから消して問題にしています（空欄が多いと、解が複数になる問題も混ざりますが、解の数も、全部一致しています）。

空欄を、全部（16マス）にして、解の数を数えてみます。

```python
answers, calls = solve([0] * 16)
print(len(answers), calls)
```

`288 2753` と出ます。4 × 4 の数独の完成形は、全部で 288 通りで、すべて数え上げるのに、呼び出し 2753 回です。

本物の数独（9 × 9）も、数字が 9 個、盤が 81 マスになるだけで、同じ作りで解けます。ただし、マスも候補も多いので、問題によっては時間がかかります。ここでは、4 × 4 の小さな版で、動きを見るだけにしておきます。

### やってみよう

上の `puzzle` は書き換えず、新しい変数 `my_puzzle` に、空欄を増やした盤（たとえば、`puzzle` をコピーして、数字を2〜3個 `0` に変えたもの）を作りましょう。`solve(my_puzzle)` で、解の数と呼び出しの回数が、どう変わるか見てください。

## 手間は、最悪では指数のまま

枝刈りで、呼び出しは、ずいぶん減りました。では、バックトラッキングは、全探索より、いつも速いのでしょうか。**減り方は、問題や、並べ方によって変わります**。最悪の場合は、回数が数分の1になるだけで、増え方は全探索と変わらないこともあります。

部分和で、枝刈りが効かない例を作ってみます。数が、すべて偶数 `2` で、目標が**奇数**だと、どう組み合わせても、合計は偶数なので、**解は1つもありません**。それでも、「合計が超えた」「残りを足しても届かない」というだけでは、途中で、見込みなしと分かりません。

```python
print(f"{'n':>3}{'target':>8}{'pruned':>10}{'plain':>10}")
for n in [10, 14, 18, 20]:
    numbers = [2] * n
    target = n - 1 if n % 2 == 0 else n          # n が偶数なら n - 1、奇数なら n（どちらも奇数）
    found, pruned_calls = find_sums(numbers, target)
    assert found == []                            # 解は無い
    print(f"{n:>3}{target:>8}{pruned_calls:>10}{2 ** (n + 1) - 1:>10}")
```

次のように出ます。`plain` の列は、枝刈りなしの呼び出しの回数 `2 ** (n + 1) - 1` です（この列は、式で計算した値です）。

      n  target    pruned     plain
     10       9       923      2047
     14      13     12869     32767
     18      17    184755    524287
     20      19    705431   2097151

`n` が 2 増えるごとに、枝刈りありの呼び出しも、およそ 4 倍近くになっています。枝刈りで、半分から 3 分の 1 ほどにはなっていますが、**増え方そのものは、枝刈りなしと同じように、速い**ままです（第3回「計算量」で見た、`2 ** n` のような増え方です）。

もう1つ、**枝刈りの効きやすさは、決める順番でも変わります**。同じ数を、小さい順に並べた場合と、大きい順に並べた場合で、呼び出しの回数を比べてみます。

```python
rng = random.Random(3)                             # 乱数を固定する
numbers = [rng.randint(1, 30) for _ in range(20)]
target = sum(numbers) // 4
ascending = find_sums(sorted(numbers), target)
descending = find_sums(sorted(numbers, reverse=True), target)
print(len(ascending[0]), len(descending[0]))      # 解の数（同じになるはず）
print("小さい順：", ascending[1], "回、大きい順：", descending[1], "回")
```

次のように出ます。

    1545 1545
    小さい順： 193547 回、大きい順： 18115 回

この例では、大きい数から決めたほうが、約 10 分の 1 の呼び出しですみました。大きい数を先に足すと、合計が目標を超えるのが早く、早いうちに枝を切れるからです（いつも大きい順がよい、とは限りません）。

まとめると、こうです。

- バックトラッキングは、**たいていは、全探索よりずっと少ない手間**で、同じ答えを出せる
- ただし、**最悪の場合の増え方は、全探索と変わらない**ことがある。枝刈りは、手間を保証して減らす魔法ではなく、「うまく効けば減る」工夫である
- 解の数が多い問題（N クイーンの解の数、部分和の組の数）では、**全部の解を挙げる**だけで、少なくとも解の数に比例した手間がかかる。どんなにうまく枝を切っても、それより速くはならない
- 「合計がちょうどになる組があるか、**ないか**だけ」を知りたいなら、第23回「動的計画法2」のナップサックと同じ形の表のほうが、速く求められる場合がある（数が大きすぎなければ）。目的に合わせて、道具を選ぶ

## 実例：席順を決める

身近な例です。A さんから F さんまでの 6 人を、1列に並んだ席に座らせます。ただし、仲があまり良くない組は、**隣同士にしたくない**ことにします。

- A さんと B さん
- B さんと C さん
- D さんと E さん
- A さんと F さん
- C さんと E さん

この条件を守る座り方は、何通りあるでしょうか。順列を作る関数に、「すぐ前に座っている人と、隣にしたくない組でないか」という枝刈りを足せば、解けます。1人ずつ座らせて、隣にしたくない組なら、その人は座らせずに、別の人を試します。

```python
def seat(people, bad_pairs, chosen, used, results):
    """席順を、左から1人ずつ決める。呼び出しの回数を返す"""
    calls = 1
    if len(chosen) == len(people):
        results.append(tuple(chosen))
        return calls
    for k in range(len(people)):
        if used[k]:
            continue
        person = people[k]
        if chosen:                                 # すでに座っている人がいれば、一番右の人と比べる
            left = chosen[-1]
            if (left, person) in bad_pairs or (person, left) in bad_pairs:
                continue                           # 隣にしたくない組：この人はここに置かない
        used[k] = True                             # 選ぶ
        chosen.append(person)
        calls += seat(people, bad_pairs, chosen, used, results)   # 進む
        chosen.pop()                               # 戻す
        used[k] = False
    return calls


people = ["A", "B", "C", "D", "E", "F"]
bad_pairs = [("A", "B"), ("B", "C"), ("D", "E"), ("A", "F"), ("C", "E")]

arrangements = []
calls = seat(people, bad_pairs, [], [False] * len(people), arrangements)
print(len(arrangements), "通り、呼び出し", calls, "回")
print("枝刈りなしの呼び出し：", all_orders(people)[1], "回")
print(arrangements[0])
```

次のように出ます。

    90 通り、呼び出し 379 回
    枝刈りなしの呼び出し： 1957 回
    ('A', 'C', 'D', 'B', 'E', 'F')

条件を守る座り方は 90 通りで、全部で 720 通りの並べ方の、ちょうど 8 分の 1 です。呼び出しは 379 回ですんでいます。枝刈りなしの 1957 回は、`all_orders` が数えた、木の全部の点の数です。

全探索と、突き合わせます。6 人の並べ方（720 通り）を `permutations` で全部作り、隣り合う5組を、すべて確かめます。

```python
def seatings_brute(people, bad_pairs):
    results = []
    for order in permutations(people):
        ok = True
        for left, right in zip(order, order[1:]):  # 隣り合う2人の組
            if (left, right) in bad_pairs or (right, left) in bad_pairs:
                ok = False
        if ok:
            results.append(order)
    return results


print(seatings_brute(people, bad_pairs) == arrangements)
```

`True` と出ます（どちらも、先頭から順に小さい番号を優先して作るので、並びまで同じです）。

席替えや、時間割、割り当てなど、「条件を守る組み合わせを、全部（あるいは1つ）見つけたい」問題は、この形で書けることが多いです。

## 例題

### 問1：個数の上限つきの部分和（やさしい）

本文の部分和に、「**使う数の個数に、上限がある**」という条件を足します。正の整数の `list` `numbers`、目標の合計 `target`、使ってよい個数の上限 `max_size` を受け取り、**合計が `target` になる組が、何通りあるか**を返す関数 `count_sums_limited(numbers, target, max_size)` を書いてください。数は、選ぶ位置が違えば、別の組として数えます。`max_size` が 0 なら、0 個しか選べません（`target` は正なので、答えは 0 です）。

たとえば、`numbers` が `[3, 5, 7, 2, 8, 1]`、`target` が 10 のとき、`max_size` が 2 なら **2** 通り（`3 + 7` と `2 + 8`）、`max_size` が 3 なら **4** 通りです。

```python
# ここに書いてみよう
def count_sums_limited(numbers, target, max_size):
    pass


print(count_sums_limited([3, 5, 7, 2, 8, 1], 10, 2))
print(count_sums_limited([3, 5, 7, 2, 8, 1], 10, 3))
print(count_sums_limited([3, 5, 7, 2, 8, 1], 10, 0))
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。部分和を、選ぶ・進む・戻すの再帰で解く関数があります。使う個数に上限を付けたいです。答えは言わずに、再帰の引数に何を足せばよいか、ヒントを1つだけください。」

### 問2：1 が続かない 0 と 1 の列（やや易しい）

長さ `n` の、**0 と 1 だけ**でできた文字列のうち、**1 が2つ続かない**ものを、全部作る関数 `no_adjacent_ones(n)` を書いてください。結果は、文字列の `list` で、**辞書順**（`"000"`、`"001"`、`"010"` のように、小さいほうから）に並べます。`n` が 0 なら、空の文字列 1 つだけの `list`（`[""]`）です。

たとえば、`no_adjacent_ones(3)` は `["000", "001", "010", "100", "101"]` です（`"011"`、`"110"`、`"111"` は、1 が続くので入りません）。

```python
# ここに書いてみよう
def no_adjacent_ones(n):
    pass


print(no_adjacent_ones(3))
print(no_adjacent_ones(4))
print(no_adjacent_ones(0))
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。長さ n の 0 と 1 の列を、1 文字ずつ決めながら再帰で作りたいです。1 が続くものは作りたくありません。答えは言わずに、どの時点で何を確かめるとよいか、ヒントを1つだけください。」

### 問3：同じマスを通らない道の数（やや難しい）

`rows` 行 `cols` 列の格子があります。**左上のマスから、右下のマスまで**、上下左右に1マスずつ動いて進みます。**同じマスは、2回通れません**。このような道が、何通りあるかを返す関数 `count_paths(rows, cols)` を書いてください。引き返す（左や上に動く）のも、かまいません。

たとえば、`count_paths(2, 2)` は **2**（右 → 下、または 下 → 右）、`count_paths(3, 3)` は **12** です。`rows` も `cols` も 1 のとき（左上と右下が同じマス）は、動かずに着いているので 1 です。

```python
# ここに書いてみよう
def count_paths(rows, cols):
    pass


print(count_paths(2, 2))
print(count_paths(3, 3))
print(count_paths(1, 1))
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。格子の上を、同じマスを2回通らずに進む道を数えたいです。再帰で、1マスずつ進む方向を試します。答えは言わずに、すでに通ったマスをどう覚えて、どう戻すか、ヒントを1つだけください。」

## この回のポイント

- バックトラッキングは、全探索を、「選ぶ → 進む → 戻す」の再帰で書いたもの。作りながら条件を確かめて、見込みのない枝を途中で切る（枝刈り）。足したものは、必ず戻す。答えを保存するときは、コピーを作る
- 枝刈りで、呼び出しの回数は、たいてい大きく減る（部分和、N クイーン、数独）。呼び出しを数えて全探索と比べ、小さな例で、全部試す方法と答えが一致することを確かめると、安心できる
- ただし、最悪の場合の増え方は、全探索と同じままのことがある。減り方は、問題や決める順番で変わる。次の第25回「ゲームの先読み」では、同じ「木をたどる」考え方を、2人が交互に打つゲームに使います

## 解答

### 問1の解答

```python
def count_sums_limited(numbers, target, max_size, i=0, total=0, size=0):
    """numbers[i:] から選んで、合計を target にする組の数。size は、今までに選んだ個数"""
    if total == target:                            # ちょうどになった（正の数なので、これ以上足せない）
        return 1
    if total > target or i == len(numbers) or size == max_size:   # 超えた、数が尽きた、個数の上限
        return 0
    take = count_sums_limited(numbers, target, max_size, i + 1, total + numbers[i], size + 1)   # 選ぶ
    skip = count_sums_limited(numbers, target, max_size, i + 1, total, size)                    # 選ばない
    return take + skip


print(count_sums_limited([3, 5, 7, 2, 8, 1], 10, 2))
print(count_sums_limited([3, 5, 7, 2, 8, 1], 10, 3))
print(count_sums_limited([3, 5, 7, 2, 8, 1], 10, 0))


def count_brute(numbers, target, max_size):
    """全探索：個数が max_size 以下の選び方を全部作って数える"""
    count = 0
    for k in range(min(max_size, len(numbers)) + 1):
        for group in combinations(numbers, k):
            if sum(group) == target:
                count += 1
    return count


rng = random.Random(4)                             # 乱数を固定する
for _ in range(200):
    numbers = [rng.randint(1, 9) for _ in range(rng.randint(0, 9))]
    target = rng.randint(1, 20)
    max_size = rng.randint(0, 5)
    assert count_sums_limited(numbers, target, max_size) == count_brute(numbers, target, max_size)
```

`2`、`4`、`0` と出ます。この解答は、選んだ数を貯めずに、数えるだけなので、「選ぶ」「選ばない」の2つの再帰の答えを足しています（合計や個数は、引数として渡しているので、元に戻す作業は要りません）。枝刈りは、3つです。合計が `target` を超えたら 0、数が尽きたら 0、そして、**個数が上限に達したら 0** です。先に「ちょうどになったか」を調べるので、上限ちょうどの個数で `target` になる組も、数えられます。全探索の `count_brute` と、一致します。

### 問2の解答

```python
def make_strings(n, current, results):
    """current に、1 文字ずつ足して、長さ n の文字列を作る"""
    if len(current) == n:
        results.append(current)
        return
    make_strings(n, current + "0", results)        # 0 は、いつでも足せる
    if not current.endswith("1"):                  # 1 は、直前が 1 でないときだけ足せる（枝刈り）
        make_strings(n, current + "1", results)


def no_adjacent_ones(n):
    results = []
    make_strings(n, "", results)
    return results


print(no_adjacent_ones(3))
print(len(no_adjacent_ones(4)))
print(no_adjacent_ones(0))

for n in range(8):                                 # 全探索と突き合わせる
    expected = ["".join(s) for s in product("01", repeat=n) if "11" not in "".join(s)]
    assert no_adjacent_ones(n) == expected
```

`['000', '001', '010', '100', '101']`、`8`、`['']` と出ます。この解答は、文字列を、毎回「新しい文字列」として作って渡す書き方です。文字列は変更できないので、`current + "0"` は、元の `current` を壊しません。だから、「戻す」作業は要りません（リストを使い回す本文の書き方なら、`append` と `pop` を使います）。`current.endswith("1")` は、文字列の最後が `"1"` かどうかを調べます。`0` を先に試すので、結果は辞書順に並びます。`itertools.product` で全部作って、`"11"` を含むものを除いた全探索と、`n` が 7 まで一致しました。

### 問3の解答

```python
def walk(rows, cols, r, c, visited):
    """(r, c) にいる。右下まで、同じマスを通らずに行く道の数を返す"""
    if (r, c) == (rows - 1, cols - 1):             # 右下に着いた
        return 1
    visited[r][c] = True                           # 選ぶ：このマスを通った印
    total = 0
    for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):         # 下、上、右、左
        nr, nc = r + dr, c + dc
        if 0 <= nr < rows and 0 <= nc < cols and not visited[nr][nc]:   # 格子の中で、まだ通っていない
            total += walk(rows, cols, nr, nc, visited)         # 進む
    visited[r][c] = False                          # 戻す：印を消す
    return total


def count_paths(rows, cols):
    visited = [[False] * cols for _ in range(rows)]
    return walk(rows, cols, 0, 0, visited)


print(count_paths(2, 2))
print(count_paths(3, 3))
print(count_paths(1, 1))


def count_paths_brute(rows, cols):
    """全探索：途中で通るマスを、順序つきで全部選んで、道になっているか確かめる"""
    start, goal = (0, 0), (rows - 1, cols - 1)
    if start == goal:
        return 1
    others = [(r, c) for r in range(rows) for c in range(cols) if (r, c) not in (start, goal)]
    count = 0
    for k in range(len(others) + 1):
        for middle in permutations(others, k):     # others から k 個を、順番つきで選ぶ
            path = [start] + list(middle) + [goal]
            if all(abs(a[0] - b[0]) + abs(a[1] - b[1]) == 1 for a, b in zip(path, path[1:])):
                count += 1
    return count


for rows, cols in [(1, 1), (1, 3), (2, 2), (2, 3), (3, 2), (2, 4), (3, 3)]:
    assert count_paths(rows, cols) == count_paths_brute(rows, cols)
print(count_paths(4, 4), count_paths(5, 5))
```

`2`、`12`、`1` のあと、`184 8512` と出ます。「選ぶ」は、今いるマスに通った印（`visited`）をつけること、「進む」は、上下左右のうち、行ける隣のマスで、同じ関数を呼ぶこと、「戻す」は、印を消すことです。戻さないと、別の道を試すときに、前の道のマスが「通った」ままになってしまいます。右下に着いたら、そこで 1 と数えて戻ります。全探索の `count_paths_brute` は、通るマスを、順番つきで全部選んで、隣り合っているかを確かめる方法で、小さな格子（最大 3 × 3）で、一致することを確かめました。4 × 4 は 184 通り、5 × 5 は 8512 通りで、格子が大きくなると、道の数は、とても速く増えます。

次の回：第25回「ゲームの先読み」
