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

# 教材7「アルゴリズムとデータ構造」第22回　動的計画法1

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/22_dynamic_programming1.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 同じ小さな問題を何度も解いている無駄を見つけ、メモ化（答えを覚えておく）と、表を下から埋める書き方で、なくせる
- 問題を「状態」（表の1マスが表すこと）と「遷移」（そのマスの値の決め方）で考えて、階段の上り方、格子の道の数、硬貨の最小枚数を求められる
- 第21回「貪欲法」でずれた変な硬貨の問題を、全探索と同じ答えで、正しく解ける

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
- 教材7 第20回「トポロジカルソート（作業の順番を決める）」
- 教材7 第21回「貪欲法」

## 準備

この回で使う道具を、先に読み込みます。`lru_cache` は、第7回「再帰」で使った、関数の答えを自動で覚える道具です。`Counter` は数を数える道具、`combinations` は第4回「全探索」で使った、選び方の組を全部作る道具、`comb` は「n 個から k 個を選ぶ選び方の数」を計算する関数、`random` は乱数です（import の形は教材1 第1部 第9回「ライブラリを使う」）。

```python
import random
from collections import Counter
from functools import lru_cache
from itertools import combinations
from math import comb
```

## 同じ計算を、何度もしている：階段の上り方

第21回「貪欲法」で、貪欲法ではうまくいかない問題を見ました。そのような問題を解く考え方の1つが、この回の**動的計画法**（どうてきけいかくほう。英語では dynamic programming）です。「大きい問題を、同じ形の小さい問題に分けて、小さい問題の答えから、大きい問題の答えを作る」方法で、一度解いた小さい問題の答えは、覚えておいて使い回します。名前の「動的」「計画」には、あまり深い意味はないので、気にしなくて大丈夫です。

最初の題材は、階段です。**n 段の階段を、1回に1段か2段ずつ上って、てっぺんまで行きます。上り方は何通りあるでしょうか**。たとえば 3 段なら、`1+1+1`、`1+2`、`2+1` の **3 通り**です。

考え方はこうです。n 段目に着く**直前**には、「n-1 段目から1段上った」か「n-2 段目から2段上った」かの、どちらかです。だから、

(n 段の上り方) = (n-1 段の上り方) + (n-2 段の上り方)

です。0 段（動かない）は 1 通り、1 段も 1 通りとします。再帰（第7回「再帰」）で、そのまま書きます。呼び出された回数も、数えておきます。

```python
calls = {"count": 0}                      # 関数が呼ばれた回数を数える辞書


def ways_plain(n):
    """n 段の階段の上り方（1段か2段ずつ）。答えを覚えない再帰"""
    calls["count"] += 1
    if n <= 1:
        return 1                          # 0 段と 1 段は、1 通り
    return ways_plain(n - 1) + ways_plain(n - 2)


for n in [3, 5, 10, 20, 25]:
    calls["count"] = 0
    print(n, ways_plain(n), calls["count"])
```

左から、段数、上り方、呼び出された回数です。段数が増えると、呼び出しの回数が、急に増えます（25 段で 20 万回を超えます）。なぜでしょうか。6 段で、**どの段数の答えが、何回求められたか**を数えます。

```python
seen = Counter()                          # 段数ごとの、呼び出し回数


def ways_seen(n):
    seen[n] += 1
    if n <= 1:
        return 1
    return ways_seen(n - 1) + ways_seen(n - 2)


ways_seen(6)
print(sorted(seen.items()))
```

`[(0, 5), (1, 8), (2, 5), (3, 3), (4, 2), (5, 1), (6, 1)]` と出ます。1 段の答えを 8 回、2 段の答えを 5 回も、求めています。答えは毎回同じなのに、です。第7回「再帰」で見たフィボナッチ数の**重複計算**と、同じことが起きています。実際、この問題の答えは、フィボナッチ数の並びと同じ形です。

この無駄をなくすのが、動的計画法の出発点です。「同じ小さい問題が、何度も出てくる」ことに気づけたら、使えるかもしれません。

### やってみよう

`ways_seen(6)` の行の前に `seen.clear()`（`seen` の中身を空にする）を足してから、`6` を `8` に変えて、実行してみましょう。空にしないと、前の結果と混ざります。段数によって、各段の答えが求められる回数が、どう変わるか見てみましょう。

## メモ化：求めた答えを覚えておく

第7回「再帰」で習った**メモ化**を、この問題に使います。関数の前に `@lru_cache(maxsize=None)` を付けると、一度求めた答えを自動で覚えて、同じ値で呼ばれたら、覚えた答えを返します（辞書に覚えるのと同じ働きです）。関数の中身が**実際に動いた回数**を数えると、覚えている効果が分かります。

```python
computed = {"count": 0}                   # 関数の中身が、実際に動いた回数


@lru_cache(maxsize=None)                  # 答えを自動で覚える
def ways_memo(n):
    computed["count"] += 1
    if n <= 1:
        return 1
    return ways_memo(n - 1) + ways_memo(n - 2)


for n in [10, 20, 30]:
    ways_memo.cache_clear()               # 比べるために、毎回、覚えたものを空にする
    computed["count"] = 0
    print(n, ways_memo(n), computed["count"])
```

次のように出ます。

    10 89 11
    20 10946 21
    30 1346269 31

n 段の答えを求めるのに、中身が動いたのは、0 から n までの **n+1 回だけ**です。1 つの答えは1回求めたら、覚えているからです。覚えていない版では、n=25 で 242785 回でした。

動いた回数が少ない理由を、まとめます。求めるべき小さい問題は、「0 段、1 段、…、n 段の上り方」の n+1 個しかありません。メモ化すると、それぞれを1回ずつ、足し算1回で求めるので、全体の手間は、おおよそ n に比例します（**O(n)**）。

### やってみよう

上の `for n in [10, 20, 30]:` の段数を、`[10, 20, 30, 100]` に変えて、`ways_memo(100)` が一瞬で求まるか、確かめましょう。覚えていない `ways_plain(100)` を呼ぶと、おそらく、終わるまで待てないので、呼ばないでください。

## 表を下から埋める

メモ化は、「大きい問題から、必要な小さい問題へ、**上から下へ**」向かう書き方でした。もう1つの書き方は、**小さい問題から順に、表を下から埋めていく**やり方です。階段の場合、`table[i]` を「i 段の上り方」として、`table[0]`、`table[1]`、`table[2]`、…の順に、決めていきます。

```python
def ways_table(n):
    """n 段の階段の上り方（1段か2段ずつ）。表を下から埋める"""
    table = [1] * (n + 1)                 # table[i] が、i 段の上り方。まず全部 1 にしておく
    for i in range(2, n + 1):             # 2 段から順に、埋める
        table[i] = table[i - 1] + table[i - 2]
    return table[n]


print(ways_table(8))
```

`34` と出ます。表の中身は `[1, 1, 2, 3, 5, 8, 13, 21, 34]` です。`table[i]` を決めるとき、`table[i - 1]` と `table[i - 2]` は、すでに決まっています。**前から順に埋めれば、必要な値がいつも先に揃っている**のが、この書き方のポイントです。

正しいかどうかを、答えを覚えない `ways_plain` と、小さい n で突き合わせます。`assert 条件` は、条件が成り立たないとエラーで止まる文です（第1回「この教材での AI の使い方」）。

```python
for n in range(0, 21):
    assert ways_table(n) == ways_plain(n) == ways_memo(n)
print("n = 0 から 20 まで、3つの書き方が一致しました")
print(len(str(ways_table(1000))))          # 1000 段の答えは、何桁か
```

`n = 0 から 20 まで、3つの書き方が一致しました` のあと、`209` と出ます（1000 段の上り方は、209 桁の数です）。表を埋める書き方は、再帰を使わないので、メモ化の再帰で起きる、深さの上限（第7回「再帰」）を、気にしなくて済みます。

メモ化と表の、どちらで書いてもかまいません。この回の後半は、表の書き方を中心にします。

### やってみよう

`ways_table(8)` の `8` を変えて、`table` の中身を見たくなったら、関数の最後の `return` の前に `print(table)` を足してみましょう。`table` の並びに、どんな規則があるか、見つけられるでしょうか。

## 状態と遷移：動的計画法の考え方

ここまでの形を、整理します。動的計画法の問題は、次の4つを決めると、書けます。

1. **状態**：表の1マスが、**何を表すか**（階段では、「i 段の上り方」）
2. **初期値**：問題を分けても、これ以上分けられない、いちばん小さい状態の答え（階段では、0 段と 1 段は 1 通り）
3. **遷移**（せんい）：ある状態の答えを、**すでに決まった別の状態の答えから**作る関係式（階段では、`table[i - 1] + table[i - 2]`）
4. **順序と答えの場所**：どの順に埋めるか、最後にどのマスを答えとして読むか（階段では、小さい順に埋めて、`table[n]` が答え）

「状態」の決め方が、いちばん大事です。階段の「i 段の上り方」は、うまく決めた例です。**小さい状態の答えがあれば、大きい状態の答えが作れる**ように、状態を決めます。

もう1つ、ここで考えておくことがあります。状態を点、遷移を矢印（`table[i - 1]` と `table[i - 2]` から、`table[i]` へ）と見ると、第20回「トポロジカルソート（作業の順番を決める）」の、輪の無い有向グラフ（DAG）になります。表を埋める順は、矢印の向きに沿った並べ方、つまり、トポロジカル順序にあたります。

## 硬貨の最小枚数：貪欲法で外れた問題を、解く

第21回「貪欲法」では、**1 円、3 円、4 円**の硬貨で 6 円を作ると、貪欲法は `4+1+1` の 3 枚、本当の最小は `3+3` の 2 枚でした。この問題を、動的計画法で解きます。

4つを決めます。

- 状態：`table[a]` = 金額 a 円を作る**最小の枚数**
- 初期値：`table[0] = 0`（0 円は、硬貨が 0 枚）
- 遷移：最後に使う硬貨を、硬貨の種類 c のどれかとすると、残りは a-c 円です。だから、`table[a]` は、`table[a - c] + 1` の、**全部の c についての最小**です（`a - c` が 0 以上のときだけ）
- 順序と答え：a を 1 円から順に増やして埋め、`table[金額]` が答え

作れない金額（たとえば、4 円と 3 円の硬貨だけで 5 円）は、枚数を「無限大」とします。`float("inf")` は、どんな数より大きい数として使える値です（第21回「貪欲法」で使いました）。

```python
INF = float("inf")                        # 無限大（作れない）を表す値


def min_coins_table(amount, coins):
    """0 〜 amount 円を作る最小の硬貨の枚数の表を返す（作れなければ INF）"""
    table = [INF] * (amount + 1)
    table[0] = 0                          # 初期値：0 円は 0 枚
    for a in range(1, amount + 1):
        for c in coins:
            if c <= a and table[a - c] + 1 < table[a]:
                table[a] = table[a - c] + 1
    return table


odd_coins = [4, 3, 1]
print(min_coins_table(12, odd_coins))
print(min_coins_table(5, [4, 3]))
```

次のように出ます。

    [0, 1, 2, 1, 1, 2, 2, 2, 2, 3, 3, 3, 3]
    [0, inf, inf, 1, 1, inf]

1 つ目で、`table[6]` が `2` です（`3+3`）。2 つ目で、`table[5]` が `inf` で、5 円は作れないと分かります。

次に、貪欲法の枚数と比べて、ずれる金額を探します。貪欲法は、第21回「貪欲法」と同じ考え方で、大きい硬貨から順に使います（枚数だけ数えます）。

```python
def greedy_count(amount, coins):
    """貪欲法で使う硬貨の枚数（coins は大きい順）"""
    count = 0
    for c in coins:
        count += amount // c              # この硬貨を、使えるだけ使う
        amount %= c                       # 残りの金額
    return count


table = min_coins_table(40, odd_coins)
mismatch = [a for a in range(41) if greedy_count(a, odd_coins) != table[a]]
print(mismatch)
```

`[6, 10, 14, 18, 22, 26, 30, 34, 38]` と出ます（`[a for a in ... if ...]` は、条件に合うものを集めて `list` を作る書き方で、第4回「全探索」で出ました）。動的計画法の表は、これらの金額でも、正しい枚数を出します。

「正しい枚数」かどうかは、全探索で確かめます。第21回「貪欲法」と同じ形の、全部の使い方を試す関数です。最初の硬貨を 0 枚、1 枚、…と使う場合を全部試し、残りは残りの硬貨で同じことをします。

```python
def brute_min_coins(amount, coins):
    """全探索で、金額 amount を作る最小の枚数（作れなければ INF）"""
    if not coins:
        return 0 if amount == 0 else INF
    best = INF
    for k in range(amount // coins[0] + 1):         # 最初の硬貨を、0 枚、1 枚、…
        best = min(best, k + brute_min_coins(amount - k * coins[0], coins[1:]))
    return best


coin_sets = [[4, 3, 1], [10, 6, 1], [500, 100, 50, 10, 5, 1], [7, 5, 2], [4, 3]]
for coins in coin_sets:
    table = min_coins_table(60, coins)
    for a in range(61):
        assert table[a] == brute_min_coins(a, coins), (coins, a)
print("5 つの硬貨の組で、0 〜 60 円が、全探索と一致しました")
```

`5 つの硬貨の組で、0 〜 60 円が、全探索と一致しました` と出ます。`[7, 5, 2]` や `[4, 3]` のような、作れない金額がある組も、含めています。確かめたのは、この範囲の金額だけですが、貪欲法が外れた金額も、動的計画法は外さないことが、見えました。

手間の見積りです。表は `amount + 1` 個で、1マスごとに、硬貨の種類の数だけ試すので、手間は、おおよそ「金額 × 硬貨の種類の数」に比例します。全探索のように、使い方の組み合わせを全部は調べません。

最後に、**どの硬貨を使うか**も、知りたくなります。各金額で、最後に使った硬貨を覚えておけば、答えから、逆にたどれます。

```python
def min_coins_used(amount, coins):
    """最小の枚数になる硬貨の使い方（list）を返す。作れなければ None"""
    table = [INF] * (amount + 1)
    table[0] = 0
    last = [0] * (amount + 1)             # last[a]：a 円の最小枚数のとき、最後に使った硬貨
    for a in range(1, amount + 1):
        for c in coins:
            if c <= a and table[a - c] + 1 < table[a]:
                table[a] = table[a - c] + 1
                last[a] = c
    if table[amount] == INF:
        return None
    used = []
    a = amount
    while a > 0:                          # 最後に使った硬貨を引いて、0 円まで戻る
        used.append(last[a])
        a -= last[a]
    return used


print(min_coins_used(6, odd_coins))
print(min_coins_used(5, [4, 3]))
print(min_coins_used(10, odd_coins))
```

`[3, 3]`、`None`、`[4, 3, 3]` と出ます（10 円は 3 枚です。最後に使った硬貨から順にたどるので、`list` の並びは、使った順の逆になります）。

### やってみよう

上のセルの最後の行を、`print(min_coins_used(21, [7, 5, 2]))` のように、別の金額と硬貨の組に変えて、何を返すか見てみましょう。硬貨は、`min_coins_table` の中でどの順に試しても、答えの枚数は変わらないので、大きい順でなくてかまいません。確かめたければ、`[1, 3, 4]` で、`min_coins_table(12, [1, 3, 4])` が、`odd_coins` のときと同じになるか、見てみましょう。

## 格子の道の数

もう1つ、状態を表の2次元に広げる例です。**縦 h マス、横 w マスの、碁盤の目の地図**があります。左上から、右下まで、**右か下にだけ**進みます。道は何通りあるでしょうか。

4つを決めます。

- 状態：`table[r][c]` = 左上から、r 行目 c 列目のマスまでの、道の数（行も列も 0 から数えます）
- 初期値：一番上の行と一番左の列は、まっすぐ進む道が1本だけなので、`1`
- 遷移：マスに着く直前は、「上のマスから下に進んだ」か「左のマスから右に進んだ」かのどちらかです。`table[r][c] = table[r - 1][c] + table[r][c - 1]`
- 順序と答え：上の行から順に、左から右へ埋めて、右下のマスが答え

`[[0] * w for _ in range(h)]` は、`h` 行 `w` 列の表（`list` の `list`）を作る書き方です（`[0] * w` が1行分で、それを `h` 個並べます。`_` は、使わない変数につける名前です）。

```python
def count_paths_table(h, w):
    """h 行 w 列のマス目で、左上から右下までの道の数（右か下にだけ進む）の表を返す"""
    table = [[0] * w for _ in range(h)]
    for r in range(h):
        for c in range(w):
            if r == 0 or c == 0:
                table[r][c] = 1           # 初期値：一番上の行と、一番左の列
            else:
                table[r][c] = table[r - 1][c] + table[r][c - 1]
    return table


for row in count_paths_table(4, 5):
    print(row)
```

次のように出ます。

    [1, 1, 1, 1, 1]
    [1, 2, 3, 4, 5]
    [1, 3, 6, 10, 15]
    [1, 4, 10, 20, 35]

右下の `35` が、4 行 5 列のときの、道の数です。

全探索と比べます。道は、「右に (w-1) 回、下に (h-1) 回」進む並べ方なので、全部で `(h-1)+(w-1)` 回の進み方のうち、どの回で「下」を選ぶかの**選び方**と同じです。`combinations` で、選び方を全部作って、数えます。

```python
def count_paths_brute(h, w):
    """全探索：全部で (h-1)+(w-1) 回の進み方のうち、「下」を選ぶ回の選び方を、数える"""
    moves = (h - 1) + (w - 1)
    return sum(1 for _ in combinations(range(moves), h - 1))


for h in range(1, 8):
    for w in range(1, 8):
        assert count_paths_table(h, w)[h - 1][w - 1] == count_paths_brute(h, w)
print("1 〜 7 行、1 〜 7 列で、表と全探索が一致しました")
print(count_paths_table(18, 18)[17][17], comb(34, 17))
```

`1 〜 7 行、1 〜 7 列で、表と全探索が一致しました` のあと、`2333606220 2333606220` と出ます。`comb(34, 17)` は、「34 回のうち、下を選ぶ 17 回の選び方の数」です。表の答えと、同じになりました。

表を埋める手間は、マスの数に比例して、`h × w` ぐらいです。全探索は、道を1本ずつ数えるので、道の数が多い 18 行 18 列では、現実的ではありません。

### やってみよう

`count_paths_table(3, 3)` を表示して、右下の値を確かめてみましょう。次に、正方形でない `(2, 6)` に変えて、右下の値を見ます。この値は、`comb` でも求められます。`comb` に渡す 2 つの値は何でしょうか。`count_paths_brute` の `moves` と `h - 1` を手がかりに考えて、同じ値になるか、確かめましょう。

## 状態と遷移を、3つの問題で並べる

ここまでの3つを、並べます。

| 問題 | 状態 | 初期値 | 遷移 |
| --- | --- | --- | --- |
| 階段 | `table[i]`：i 段の上り方 | `table[0] = table[1] = 1` | 直前の 2 つの和 |
| 硬貨の最小枚数 | `table[a]`：a 円の最小の枚数 | `table[0] = 0` | 全部の硬貨 c で `table[a - c] + 1` の最小 |
| 格子の道 | `table[r][c]`：そのマスまでの道の数 | 一番上の行と一番左の列は 1 | 上のマスと左のマスの和 |

遷移が、「**足す**」ときも、「**最小を選ぶ**」ときもあります。何をどう組み立てるかは、問題ごとに決めます。大事なのは、「状態が何を表すか」を、はっきり言葉にすることです。それが決まれば、遷移は、「最後の1手」を考えると、見えてきます。階段なら「最後は1段か2段」、硬貨なら「最後はどの硬貨」、格子なら「最後は上から来たか、左から来たか」です。

動的計画法は、どんな問題にでも使える万能の方法ではありません。小さい問題の答えを使い回せる（同じ小さい問題が何度も出てくる）ことと、小さい問題の答えがあれば大きい問題の答えが作れることが、必要です。第21回「貪欲法」で貪欲法が外れたナップサックの問題など、もう少し複雑な問題は、第23回「動的計画法2」で扱います。

## 実例：切符を乗り継いで、運賃を安くする

ある路線に、0 番から 7 番までの駅があります。切符は、「どの駅からどの駅まで、いくら」で売られていて、**長く乗る切符が、短い切符を足したものより安いとは限りません**（高いこともあります）。0 番駅から 7 番駅まで、切符を乗り継いで、**いちばん安く**行きたいのです。

切符は、`(乗る駅, 降りる駅, 値段)` の `tuple`（教材1 第1部 第4回「リストとタプル」）で、`list` に入れます。乗る駅の番号は、降りる駅より小さいので、駅は、番号の小さい順に決めていけます。

- 状態：`best[s]` = 0 番駅から s 番駅までの、最も安い運賃
- 初期値：`best[0] = 0`
- 遷移：s 番駅に着く最後の切符を、`(乗る駅 a, 降りる駅 s, 値段 p)` とすると、`best[a] + p`。それらの最小

どの切符で来たかも覚えておけば、安い乗り継ぎの経路も分かります。

```python
tickets = [
    (0, 1, 300), (1, 2, 200), (0, 2, 450), (2, 3, 150), (0, 3, 500),
    (3, 4, 200), (2, 4, 500), (1, 4, 650), (4, 5, 100), (5, 6, 250),
    (4, 7, 600), (6, 7, 100), (5, 7, 400),
]


def cheapest_fares(n, tickets):
    """0 〜 n 番駅までの最安の運賃の表と、直前に乗っていた駅の表を返す"""
    best = [INF] * (n + 1)
    best[0] = 0
    prev = [None] * (n + 1)               # prev[s]：最安のとき、s 番駅に着く直前の駅
    for s in range(1, n + 1):             # 駅を、番号の小さい順に決める
        for a, b, price in tickets:
            if b == s and best[a] + price < best[s]:
                best[s] = best[a] + price
                prev[s] = a
    return best, prev


best, prev = cheapest_fares(7, tickets)
print(best)
route = [7]
while route[-1] != 0:                     # 直前の駅を、0 番駅までたどる
    route.append(prev[route[-1]])
print(route[::-1], "運賃", best[7], "円")
```

`[0, 300, 450, 500, 700, 800, 1050, 1150]` と、`[0, 3, 4, 5, 6, 7] 運賃 1150 円` と出ます。0 番駅から 7 番駅までは、`0→3` の切符、`3→4`、`4→5`、`5→6`、`6→7` の順に乗り継ぐと、1150 円です。

全探索と突き合わせます。0 番駅から出発して、乗れる切符を全部試し、7 番駅に着くまでの運賃の最小を探す関数を書きます。乱数で作った小さい路線でも、答えが一致するか、確かめます（乱数は固定します）。

```python
def brute_cheapest(n, tickets, station=0):
    """全探索：station 番駅から n 番駅まで、乗れる切符を全部試した、運賃の最小（着けなければ INF）"""
    if station == n:
        return 0
    options = [price + brute_cheapest(n, tickets, b) for a, b, price in tickets if a == station]
    return min(options, default=INF)      # 乗れる切符が無ければ INF


assert brute_cheapest(7, tickets) == best[7]

rng = random.Random(0)                    # 乱数を固定する
for _ in range(300):
    n = rng.randint(1, 8)
    random_tickets = []
    for _ in range(rng.randint(0, 14)):
        a = rng.randint(0, n - 1)
        b = rng.randint(a + 1, n)
        random_tickets.append((a, b, rng.randint(1, 9) * 100))
    assert cheapest_fares(n, random_tickets)[0][n] == brute_cheapest(n, random_tickets)
print("ランダムな 300 通りの路線で、動的計画法と全探索が一致しました")
```

`ランダムな 300 通りの路線で、動的計画法と全探索が一致しました` と出ます（着けない路線も含みます）。`min(options, default=INF)` の `default` は、`options` が空のときに返す値です。

駅を番号の小さい順に決められるのは、切符が必ず、番号の小さい駅から大きい駅へ向かうからです。第20回「トポロジカルソート（作業の順番を決める）」の考え方を、思い出してください。「決める順序」が、遷移の向きに合っているから、表が前から埋まります。

## 例題

### 問1：階段を、3段まで上れるようにする（やさしい）

階段の問題を、少し変えます。**1回に、1段、2段、3段のどれかを上れる**ことにします。`ways_table` を参考に、`ways_123(n)`（n 段の上り方の数）を書いてください。0 段は 1 通りとします。

たとえば、3 段は `1+1+1`、`1+2`、`2+1`、`3` の 4 通り、4 段は 7 通りです。

```python
# ここに書いてみよう
def ways_123(n):
    pass


print(ways_123(3), ways_123(4))
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。n 段の階段の上り方を、表で数える関数があります。1回に上れる段数が増えたとき、表の i 番目の値を、前の値からどう作るか考えたいです。答えは言わずに、何に注目すればよいか、ヒントを1つだけください。」

### 問2：通れないマスのある格子（やや易しい）

格子の道の数で、**通れないマス（壁）**がある場合を考えます。関数 `count_paths_blocked(h, w, blocked)` を書いてください。`blocked` は、壁のマスの `(行, 列)` を集めた `set`（教材1 第1部 第5回「辞書と集合」）です。左上から、右か下にだけ進んで、右下まで行く道の数を返します。壁のマスには入れません。

たとえば、3 行 3 列で、真ん中のマス `(1, 1)` が壁なら、道は **2 通り**です。左上や右下が壁のときは、道は 0 通りです。

```python
# ここに書いてみよう
def count_paths_blocked(h, w, blocked):
    pass


print(count_paths_blocked(3, 3, {(1, 1)}))
print(count_paths_blocked(3, 3, {(0, 0)}))
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。格子の道の数を表で数えるとき、壁のマスがあると、表の1マスが表す意味を、決め直す必要があるか考えたいです。答えは言わずに、決め直すときに確かめる点を、ヒントを1つだけください。」

### 問3：隣り合わない数を選んで、合計を最大にする（やや難しい）

正の整数が並んだ `list` から、いくつか選んで、合計をできるだけ大きくします。ただし、**隣り合った 2 つは、両方は選べません**。関数 `best_sum(values)` を書いてください。何も選ばなくてもよい（`values` が空なら 0）とします。

たとえば、`[3, 2, 7, 10]` なら、`3` と `10` を選んで **13**、`[3, 2, 5, 10, 7]` なら、`3`、`5`、`7` を選んで **15** です。

```python
# ここに書いてみよう
def best_sum(values):
    pass


print(best_sum([3, 2, 7, 10]))
print(best_sum([3, 2, 5, 10, 7]))
print(best_sum([]))
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。数の list から、隣り合わない要素を選んで合計を最大にしたいです。動的計画法の、表の1つの値が何を表すとよいか、自分で決める手がかりがほしいです。答えは言わずに、手がかりを1つだけください。」

## この回のポイント

- 同じ小さい問題を何度も解いているときは、答えを覚える（メモ化）か、小さい問題から表を埋める。どちらも、手間を大きく減らせることがある
- 「状態（表の1マスが表すこと）、初期値、遷移（他のマスからの作り方）、埋める順序」を決める。「最後の1手」を考えると、遷移が見える
- 硬貨の最小枚数は、貪欲法が外れる組でも、動的計画法で正しく解けた（確かめた範囲の金額で、全探索と一致）。小さい例で、全探索と突き合わせて確かめるのが大事

## 解答

### 問1の解答

```python
def ways_123(n):
    """n 段の階段の上り方（1回に 1、2、3 段のどれか）"""
    table = [1] + [0] * n                 # table[0] = 1。残りは、これから足していく
    for i in range(1, n + 1):
        for k in (1, 2, 3):               # 最後に上った段数が、k
            if i >= k:
                table[i] += table[i - k]
    return table[n]


def ways_123_brute(n):
    """全探索：最初に上る段数を、1、2、3 から選ぶ再帰"""
    if n == 0:
        return 1
    return sum(ways_123_brute(n - k) for k in (1, 2, 3) if n >= k)


print(ways_123(3), ways_123(4))
for n in range(0, 16):
    assert ways_123(n) == ways_123_brute(n)
```

`4 7` と出ます。状態は「i 段の上り方」、遷移は「最後に k 段上った（k は 1、2、3）場合の、`table[i - k]` を足す」です。最後の 1 回が 3 段なら、その前は i-3 段です。全探索の `ways_123_brute` と、0 〜 15 段で一致します。

### 問2の解答

```python
def count_paths_blocked(h, w, blocked):
    """壁のマスを通らずに、左上から右下まで、右か下にだけ進む道の数"""
    table = [[0] * w for _ in range(h)]
    for r in range(h):
        for c in range(w):
            if (r, c) in blocked:
                continue                  # 壁のマスは、道が 0 通りのまま
            if r == 0 and c == 0:
                table[r][c] = 1           # 出発点
            else:
                from_above = table[r - 1][c] if r > 0 else 0
                from_left = table[r][c - 1] if c > 0 else 0
                table[r][c] = from_above + from_left
    return table[h - 1][w - 1]


def count_paths_blocked_brute(h, w, blocked):
    """全探索：右か下に進む全部の動きを、再帰でたどる"""
    def walk(r, c):
        if r >= h or c >= w or (r, c) in blocked:
            return 0
        if (r, c) == (h - 1, w - 1):
            return 1
        return walk(r + 1, c) + walk(r, c + 1)
    return walk(0, 0)


print(count_paths_blocked(3, 3, {(1, 1)}))
print(count_paths_blocked(3, 3, {(0, 0)}))

rng = random.Random(1)                    # 乱数を固定する
for _ in range(200):
    h, w = rng.randint(1, 5), rng.randint(1, 5)
    blocked = {(rng.randint(0, h - 1), rng.randint(0, w - 1)) for _ in range(rng.randint(0, 4))}
    assert count_paths_blocked(h, w, blocked) == count_paths_blocked_brute(h, w, blocked)
```

`2`、`0` と出ます。「壁のマスには、道が 0 通り」と決めて、そのマスの値を `0` のままにすれば、隣のマスの計算に、自然に反映されます（壁を通る道が、数えられません）。一番上の行と左の列は、本文のように「1」にすると、壁の向こう側にも 1 が入ってしまうので、使えません。上や左が無いときは、`0` として足す形に変えています。全探索の `count_paths_blocked_brute` と、ランダムな 200 通りで一致します。

### 問3の解答

```python
def best_sum(values):
    """隣り合わない要素を選んだときの、合計の最大"""
    # table[i]：先頭から i 個だけを見たときの、答え
    table = [0] * (len(values) + 1)
    if values:
        table[1] = values[0]
    for i in range(2, len(values) + 1):
        # i 個目を選ばない：table[i - 1]。選ぶ：その前の要素は選べないので table[i - 2] + values[i - 1]
        table[i] = max(table[i - 1], table[i - 2] + values[i - 1])
    return table[len(values)]


def best_sum_brute(values):
    """全探索：隣り合わない選び方を、全部試す"""
    best = 0
    n = len(values)
    for k in range(n + 1):
        for chosen in combinations(range(n), k):
            if all(b - a >= 2 for a, b in zip(chosen, chosen[1:])):
                best = max(best, sum(values[i] for i in chosen))
    return best


print(best_sum([3, 2, 7, 10]))
print(best_sum([3, 2, 5, 10, 7]))
print(best_sum([]))

rng = random.Random(2)                    # 乱数を固定する
for _ in range(200):
    values = [rng.randint(1, 20) for _ in range(rng.randint(0, 10))]
    assert best_sum(values) == best_sum_brute(values)
```

`13`、`15`、`0` と出ます。状態は「先頭から i 個だけを見たときの、合計の最大」です。遷移は、`i` 個目を選ぶか選ばないかの 2 通りです。選ばなければ `table[i - 1]`、選ぶなら、隣の `i - 1` 個目は選べないので、`table[i - 2]` に `values[i - 1]` を足したものです。大きいほうを取ります。全探索の `best_sum_brute` と、ランダムな 200 通りで一致します。

次の回：第23回「動的計画法2」
