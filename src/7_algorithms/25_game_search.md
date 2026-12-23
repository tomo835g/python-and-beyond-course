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

# 教材7「アルゴリズムとデータ構造」第25回　ゲームの先読み

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/25_game_search.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 2人が交互に打つゲームを「ゲームの木」で考え、ミニマックス法（自分は最大、相手は最小を選ぶ）で、最善に打ったときの結果を計算できる
- 石取りゲーム（ニム）で必勝かどうかを求め、メモ化で速くできる。三目並べを全部読んで、引き分けになることを確かめられる
- アルファベータ法で、読む局面の数を減らしても結果が同じことを確かめられる。大きなゲームでは、評価関数で途中で打ち切る考え方が分かる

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
- 教材7 第22回「動的計画法1」
- 教材7 第24回「バックトラッキング」

## 準備

この回で使う道具を、先に読み込みます。`lru_cache` は、第7回「再帰」で使った、関数の答えを自動で覚える道具です。`product` は第4回「全探索」で使った、組み合わせを全部作る道具です。`random` は乱数で、`random.Random(0)` は、最初の状態を 0 に決めた乱数の道具です（import の形は教材1 第1部 第9回「ライブラリを使う」）。表を出すときの `f"{n:>6}"` は、「6文字の幅に右寄せ」で、列をそろえる書き方です（第6回「並べ替え1」で使いました）。

```python
import random
from functools import lru_cache
from itertools import product
```

## ゲームの木

この回で扱うのは、**2人が交互に手を打ち、最後に勝ち・引き分け・負けが決まるゲーム**です（三目並べ、将棋、囲碁などの仲間です）。さいころなどの運は入らず、お互いに盤面がすべて見えているものとします。

第24回「バックトラッキング」では、全探索を、枝分かれの図（木）で見ました。ゲームにも、同じ図が描けます。今の盤面が根で、そこから打てる手が枝、打った後の盤面が次の点です。違いは、**枝を選ぶ人が、1段ごとに交代する**ことです。

```text
今の盤面（先手の番）
├─ 手A → 盤面1（後手の番）
│   ├─ 手a → 結果：先手の勝ち
│   └─ 手b → 結果：引き分け
└─ 手B → 盤面2（後手の番）
    ├─ 手c → 結果：先手の負け
    └─ 手d → 結果：先手の勝ち
```

この図の一番下（勝負がついたところ）の結果を、**先手から見た点数**で表すことにします。先手の勝ちを `+1`、引き分けを `0`、先手の負けを `-1` とします。後手から見れば、点数が小さいほどうれしい結果です。

- 先手は、点数が**大きく**なる手を選びたい
- 後手は、点数が**小さく**なる手を選びたい

## ミニマックス法

「お互いに、自分に一番よい手を選び続けたら、結果はどうなるか」は、木の下から順に決められます。

- 一番下の点（勝負がついた盤面）の値は、その結果の点数
- 先手の番の点の値は、枝の先の値の**最大**
- 後手の番の点の値は、枝の先の値の**最小**

こうして根まで決めた値が、**最善に打ち合ったときの結果**です。この考え方を、**ミニマックス法**と言います（相手が最小を選ぶので「ミニ」、自分が最大を選ぶので「マックス」です）。

まず、小さな木で試します。木は、入れ子の `list`（リストの中のリスト）で表します。`list` でない値（数）は、勝負がついたところの点数です。`isinstance(node, list)` は、`node` が `list` かどうかを調べる書き方です。`max(values)`、`min(values)` は、`values` の中の最大と最小です。

```python
tree = [[3, 5], [2, 9], [4, 6]]               # 先手の手が3つ。それぞれの後に、後手の手が2つ


def minimax_tree(node, my_turn):
    """node の値を返す。my_turn が True なら先手（最大を選ぶ）、False なら後手（最小を選ぶ）の番"""
    if not isinstance(node, list):             # 数なら、勝負がついたところ
        return node
    values = [minimax_tree(child, not my_turn) for child in node]   # 手を打った先の値（番が交代する）
    return max(values) if my_turn else min(values)


print(minimax_tree(tree, True))
```

`4` と出ます。先手が3つの手を選んだとき、後手はそれぞれ、`min(3, 5)` = 3、`min(2, 9)` = 2、`min(4, 6)` = 4 を選びます。先手は、その中の最大の 4 になる、3つ目の手を選びます。「9 が見えている 2 つ目の手」は、後手が 2 を選ぶので、先手にはうれしくありません。

関数は、第7回「再帰」と同じ形です（基本の場合は、数のとき。自分を呼ぶ場合は、list のとき）。`my_turn` を `not my_turn` にして呼ぶことで、1段ごとに、最大と最小が入れ替わります。

### やってみよう

3段の木 `tree_b = [[[7, 1], [4, 8]], [[2, 6], [9, 0]]]` を作り、`minimax_tree(tree_b, True)` と `minimax_tree(tree_b, False)` の値を、先に紙の上で予想してから動かしましょう。先手から始めるか、後手から始めるかで、値は同じでしょうか。

## 石取りゲームで、必勝かどうかを計算する

小さなゲームで、実際に計算してみます。**石取りゲーム**です。

- 石が `n` 個、1つの山にある
- 2人が交互に、1個、2個、3個のどれかを取る
- **最後の石を取った人が勝ち**

手番の人が、**最善に打てば必ず勝てる**かどうかを、`can_win(n)` で求めます。考え方はこうです。

- 石が 0 個なら、手番の人の負け（直前の人が、最後の石を取り終えている）
- 手を打った先で、**相手が負ける**盤面にできる手が1つでもあれば、手番の人の勝ち
- どの手を打っても、相手が勝つなら、手番の人の負け

勝ち・負けの2種類だけなので、点数ではなく `True`（勝ち）と `False`（負け）を使います。まず、メモ化なしの版で、調べた局面の数も数えます。

```python
def can_win_plain(n):
    """石が n 個のとき、手番の人が必ず勝てるか（True/False）と、調べた局面の数を返す"""
    if n == 0:
        return False, 1
    count = 1
    result = False
    for k in (1, 2, 3):                        # 取る個数
        if k <= n:
            opponent_wins, c = can_win_plain(n - k)
            count += c
            if not opponent_wins:              # 相手が負ける盤面にできる手があれば、勝ち
                result = True
    return result, count


for n in range(1, 9):
    print(n, can_win_plain(n)[0])
```

次のように出ます。

    1 True
    2 True
    3 True
    4 False
    5 True
    6 True
    7 True
    8 False

石が 4 個や 8 個のとき、手番の人は負けです。たとえば 4 個のとき、1〜3 個のどれを取っても、相手は残りを全部取れます。次に、同じことを、メモ化で書きます（第22回「動的計画法1」と同じ形です）。山の石の数 `n` が同じなら、答えも同じなので、覚えておけばよいのです。`any(...)` は、中の条件が1つでも `True` なら `True` を返します。

```python
@lru_cache(maxsize=None)
def can_win(n):
    """石が n 個のとき、手番の人が必ず勝てるか"""
    return any(not can_win(n - k) for k in (1, 2, 3) if k <= n)


print(f"{'n':>3}{'plain':>10}{'memo':>8}")
for n in [5, 10, 15, 20]:
    can_win.cache_clear()                      # 覚えたものを空にしてから数える
    can_win(n)
    print(f"{n:>3}{can_win_plain(n)[1]:>10}{can_win.cache_info().misses:>8}")
```

次のように出ます。`plain` は、メモ化なしで調べた局面の数、`memo` は、メモ化ありで、実際に計算した局面の数です。

      n     plain    memo
      5        28       6
     10       600      11
     15     12640      16
     20    266079      21

メモ化なしでは、`n` が 5 増えるごとに、約 20 倍になっています。メモ化ありでは、0 から `n` までの `n + 1` 通りの局面を、1回ずつ調べるだけです。

勝つための手も、求められます。「打った先が、相手の負けになる手」を探せばよいのです。

```python
def best_move(n):
    """手番の人が勝てるなら、そのとき取る個数を返す。勝てないなら None"""
    for k in (1, 2, 3):
        if k <= n and not can_win(n - k):
            return k
    return None


print([(n, best_move(n)) for n in range(1, 13)])
```

`[(1, 1), (2, 2), (3, 3), (4, None), (5, 1), (6, 2), (7, 3), (8, None), (9, 1), (10, 2), (11, 3), (12, None)]` と出ます。4 の倍数のときだけ `None`（勝てない）です。勝てるときは、相手に渡す石を 4 の倍数にする手が勝ちの手になっています。計算した結果を、「4 の倍数のとき以外は先手の勝ち」という規則と、突き合わせてみます。

```python
for n in range(0, 60):
    assert can_win(n) == (n % 4 != 0)          # 規則：4 の倍数のときだけ負け
    if n <= 18:                                # 素朴な版とも一致するか（大きい n は時間がかかるので除く）
        assert can_win(n) == can_win_plain(n)[0]
print("n = 0 から 59 まで、規則と一致しました")
```

`n = 0 から 59 まで、規則と一致しました` と出ます（素朴な版との突き合わせは、`n` が 18 以下の場合だけです）。

### やってみよう

`best_move(100)`、`best_move(101)`、`best_move(102)`、`best_move(103)`、`best_move(104)` を、それぞれ調べましょう。石が多くなっても、先ほどの規則は続いているでしょうか。

## 山が複数あるニム

石取りゲームの、もとの形が**ニム**です。石の山が**いくつか**あり、2人が交互に、**どれか1つの山から、1個以上、好きなだけ**石を取ります。最後の石を取った人が勝ちです。山は、石の数の組（`tuple`）で表します。山の並ぶ順番を入れ替えても同じゲームなので、小さい順に並べ替えてから覚えます（`(5, 3, 4)` も `(3, 4, 5)` として覚えるので、覚える局面が少なくてすみます）。

```python
@lru_cache(maxsize=None)
def nim_win(piles):
    """piles は、小さい順に並べた、石の数の組。手番の人が必ず勝てるか"""
    for i in range(len(piles)):
        for take in range(1, piles[i] + 1):    # i 番目の山から take 個取る
            rest = list(piles)
            rest[i] -= take
            if not nim_win(tuple(sorted(rest))):   # 打った先で相手が負けるなら、勝ち
                return True
    return False                               # 打てる手が無いか、どの手でも相手が勝つ


print(nim_win((3, 4, 5)), nim_win((1, 2, 3)), nim_win((0, 0, 0)))
```

`True False False` と出ます。ニムの勝ち負けには、よく知られた規則があります。**すべての山の石の数の xor（排他的論理和）が 0 でなければ、手番の人の勝ち**です。xor は、Python の `^` で、2つの数を2進数で書いたとき、ビットごとに「違うなら 1」にする計算です（たとえば `3 ^ 5` は 6。3 は2進数で `011`、5 は `101` なので、違うのは上の2けたで `110`、つまり 6 です）。教材1 第1部 第5回「辞書と集合」では、集合どうしの `^` を「どちらか一方だけ」の意味で使いましたが、数どうしの `^` は、この xor の計算になります。下の `x ^= p` は、`x = x ^ p` と同じ意味です（`x += p` が `x = x + p` なのと同じ形です）。ここでは、中身の理屈は説明せず、計算した結果が規則と一致するかだけを確かめます。

```python
def xor_all(piles):
    x = 0
    for p in piles:
        x ^= p
    return x


checked = 0
for piles in list(product(range(6), repeat=3)) + list(product(range(5), repeat=4)):
    assert nim_win(tuple(sorted(piles))) == (xor_all(piles) != 0)
    checked += 1
print(checked, "通りの山の組で、規則と一致しました")
print(nim_win.cache_info().currsize, "個の局面を覚えました")
```

次のように出ます。

    841 通りの山の組で、規則と一致しました
    126 個の局面を覚えました

山が3つで 0 〜 5 個、山が4つで 0 〜 4 個の、すべての組で、全部読んだ結果と規則が一致しました（規則が正しいことの証明ではありませんが、この範囲では確かめられました）。山が増えると、局面の数は急に増えますが、メモ化のおかげで、同じ局面は1回しか調べません。

勝ちの手も、同じように求められます。

```python
def winning_moves(piles):
    """打った先で、相手が負ける手を、(山の番号, 取る個数) の list で返す"""
    moves = []
    for i in range(len(piles)):
        for take in range(1, piles[i] + 1):
            rest = list(piles)
            rest[i] -= take
            if not nim_win(tuple(sorted(rest))):
                moves.append((i, take))
    return moves


print(winning_moves((3, 4, 5)))
print(winning_moves((1, 2, 3)))
```

`[(0, 2)]` と `[]` が出ます。`(3, 4, 5)` では、0 番目の山（3 個）から 2 個取って `(1, 4, 5)` にするのが、ただ1つの勝ちの手です。`(1, 2, 3)` は、どう打っても負けるので、勝ちの手がありません。

### やってみよう

`nim_win` と `xor_all` を使って、`(1, 2, 4)`、`(5, 5)`、`(2, 7, 9)` の勝ち負けと、xor の値を、それぞれ出してみましょう。xor が 0 かどうかと、勝ち負けの関係は、規則どおりでしょうか。

## 三目並べを全部読む

次は、三目並べ（3 × 3 の盤に、先手 `X` と後手 `O` が交互に印を書き、縦・横・斜めのどれかを3つ並べたら勝ち）です。盤面は、9文字の文字列で表します。左上から右へ、次の行へと数えて、空いているマスは `.` です。

```python
LINES = [(0, 1, 2), (3, 4, 5), (6, 7, 8),      # 横
         (0, 3, 6), (1, 4, 7), (2, 5, 8),      # 縦
         (0, 4, 8), (2, 4, 6)]                 # 斜め


def winner(board):
    """3つそろっている印（"X" か "O"）を返す。誰もそろっていなければ None"""
    for a, b, c in LINES:
        if board[a] != "." and board[a] == board[b] == board[c]:
            return board[a]
    return None


def next_player(board):
    """次に打つ人。X が先手なので、X と O の数が同じなら X の番"""
    return "X" if board.count("X") == board.count("O") else "O"


def show(board):
    for r in range(3):
        print(" ".join(board[3 * r: 3 * r + 3]))


board = "XOX.O...X"
show(board)
print(winner(board), next_player(board))
```

次のように出ます。

    X O X
    . O .
    . . X
    None O

誰もそろっておらず、次は O の番です（X が 3 つ、O が 2 つなので）。下で使う `"." * 9` は、`.` を 9 個つないだ文字列（空の盤面）です。ミニマックス法で、**勝負がつくまで全部読んだ**ときの値（X から見た点数）と、読んだ局面の数を求めます。`board[:i] + turn + board[i + 1:]` は、`i` 番目のマスだけ `turn` にした、新しい文字列です（文字列は書き換えられないので、新しく作ります）。

```python
def minimax_ttt(board):
    """X から見た値（+1：X の勝ち、0：引き分け、-1：O の勝ち）と、読んだ局面の数を返す"""
    w = winner(board)
    if w is not None:
        return (1 if w == "X" else -1), 1
    if "." not in board:                       # 盤が埋まって、誰もそろっていない：引き分け
        return 0, 1
    turn = next_player(board)
    count = 1
    values = []
    for i in range(9):
        if board[i] == ".":
            value, c = minimax_ttt(board[:i] + turn + board[i + 1:])
            values.append(value)
            count += c
    return (max(values) if turn == "X" else min(values)), count


empty = "." * 9
print(minimax_ttt(empty))
print(minimax_ttt(board))
```

次のように出ます。

    (0, 549946)
    (-1, 34)

この盤面は、O が次に、真ん中の列の下のマス（0 から数えて番号 7 のマス）に打てば、縦に3つそろって勝ちなので、値は `-1`（O の勝ち）です。空の盤面から全部読むと、値は `0` です。**お互いに最善に打てば、三目並べは引き分けになる**と、計算で確かめられました。読んだ局面は 549946 個です。この数は、同じ盤面に別の手順でたどり着く分を、別々に数えた、木の点の数です（第22回「動的計画法1」の、重複計算と同じ事情です）。メモ化すれば、実際に出てくる**異なる盤面**の数だけ、読めばすみます。

```python
@lru_cache(maxsize=None)
def value_ttt(board):
    """minimax_ttt と同じ値だけを返す（読んだ盤面を覚えておく）"""
    w = winner(board)
    if w is not None:
        return 1 if w == "X" else -1
    if "." not in board:
        return 0
    turn = next_player(board)
    values = [value_ttt(board[:i] + turn + board[i + 1:]) for i in range(9) if board[i] == "."]
    return max(values) if turn == "X" else min(values)


print(value_ttt(empty), value_ttt.cache_info().misses)
```

`0 5478` と出ます。異なる盤面は 5478 個（勝負がついた盤面も含めます）で、全部読んだ 549946 個の、約 100 分の 1 です。

先手が、最初にどこへ打っても引き分けでしょうか。9つのマスに打った後の値を、盤のように並べます。

```python
for r in range(3):
    row = []
    for c in range(3):
        i = 3 * r + c
        row.append(value_ttt(empty[:i] + "X" + empty[i + 1:]))
    print(row)
```

次のように出ます。

    [0, 0, 0]
    [0, 0, 0]
    [0, 0, 0]

どこに打っても、最善に打ち返されれば引き分けです。では、後手の側はどうでしょうか。先手が左上の角に打ったとき、後手が打てる8通り（X が打ったマスは除く）の、打った後の値を見ます。値は X から見た点数なので、後手にとっては、小さいほどよい手です。

```python
first = "X........"
for r in range(3):
    row = []
    for c in range(3):
        i = 3 * r + c
        if first[i] != ".":
            row.append("X")
        else:
            row.append(value_ttt(first[:i] + "O" + first[i + 1:]))
    print(row)
```

次のように出ます。

    ['X', 1, 1]
    [1, 0, 1]
    [1, 1, 1]

引き分け（`0`）にできる後手の手は、真ん中のマスだけです。それ以外の手を打つと、先手が最善に打って勝つ（`1`）ことが分かります。

### やってみよう

`"XO......."` のように、9文字の文字列で盤面を自分で作り、`next_player` で次の人を、`value_ttt` で、最善に打ち合ったときの結果を調べましょう。X が2つで O が1つ、のような盤面も作ってみましょう（X が先手なので、X の数は、O の数と同じか、1つ多いかのどちらかです。それ以外の組み合わせは、実際には出てこない盤面です）。

## アルファベータ法：読まなくていい枝を切る

ミニマックス法は、木の点を、全部読んでいます。でも、読まなくても、結果が変わらないところがあります。最初の小さな木 `[[3, 5], [2, 9], [4, 6]]` で考えます。

- 1つ目の手の先で、後手は 3 か 5 の小さいほう、つまり 3 を選ぶ。先手は、**少なくとも 3 を取れる**ことが分かる
- 2つ目の手の先で、後手の最初の選択肢が 2。後手は、2 **以下**にできる。先手は、すでに 3 を取れるので、この手は選ばない。**9 は、読まなくてよい**

このように、「もう結果に影響しない」と分かった枝を読まずに切るのが、**アルファベータ法**です（第24回「バックトラッキング」の枝刈りと同じ発想です）。そのために、2つの値を持ち回ります。

- `alpha`：先手が、ここまでの読みで、**少なくとも取れる**と分かっている値
- `beta`：後手が、ここまでの読みで、**この値以下に抑えられる**と分かっている値

`alpha >= beta` になったら、その点へ進む道は、先手か後手のどちらかが選ばない（その人には、もっとよい道がほかにある）と分かるので、残りの枝を読むのをやめます。最初の `alpha` と `beta` の `float("-inf")` と `float("inf")` は、どんな数より小さい値と、どんな数より大きい値（無限大）です（第18回「最短経路」でも使いました）。まず、先ほどの木で、読んだ葉（数）の個数を数える版を書きます。

```python
def alphabeta_tree(node, my_turn, alpha=float("-inf"), beta=float("inf")):
    """値と、読んだ葉（勝負がついたところ）の数を返す"""
    if not isinstance(node, list):
        return node, 1
    leaves = 0
    if my_turn:
        best = float("-inf")
        for child in node:
            value, c = alphabeta_tree(child, False, alpha, beta)
            leaves += c
            best = max(best, value)
            alpha = max(alpha, best)           # 先手が取れると分かった値を更新
            if alpha >= beta:                  # 後手は、ここへ来させない：残りは読まない
                break
    else:
        best = float("inf")
        for child in node:
            value, c = alphabeta_tree(child, True, alpha, beta)
            leaves += c
            best = min(best, value)
            beta = min(beta, best)             # 後手が抑えられると分かった値を更新
            if alpha >= beta:                  # 先手は、ここへ来ない：残りは読まない
                break
    return best, leaves


print(alphabeta_tree(tree, True))
```

`(4, 5)` と出ます。値は、ミニマックス法と同じ 4 で、読んだ葉は 6 枚中 5 枚です（9 を読まずにすみました）。

値が同じかどうかを、ランダムな木で確かめます。深さ 4、各点から 3 本ずつ枝が出る木（葉は 81 枚）を、乱数で 500 本作ります。

```python
def make_random_tree(rng, depth, branching=3):
    """葉に -9 〜 9 の乱数を持つ木を作る"""
    if depth == 0:
        return rng.randint(-9, 9)
    return [make_random_tree(rng, depth - 1, branching) for _ in range(branching)]


rng = random.Random(0)                         # 乱数を固定する
total_leaves = 0
for _ in range(500):
    t = make_random_tree(rng, 4)
    value_ab, leaves = alphabeta_tree(t, True)
    assert value_ab == minimax_tree(t, True)   # ミニマックス法と同じ値のはず
    total_leaves += leaves
print("500 本の木で、値が一致しました。読んだ葉は 1 本あたり平均", total_leaves / 500, "枚（全部で 81 枚）")
```

`500 本の木で、値が一致しました。読んだ葉は 1 本あたり平均 42.844 枚（全部で 81 枚）` と出ます。値は同じで、読む枚数は減りました。

三目並べでも、同じことをします。X の番は `alpha` を更新し、O の番は `beta` を更新します。値の範囲は -1 〜 +1 なので、最初の `alpha` と `beta` は、その外の `-2` と `2` にします。`reverse_order` は、手を試す順番を逆にするための引数で、あとで使います。

```python
def alphabeta_ttt(board, alpha=-2, beta=2, reverse_order=False):
    """X から見た値と、読んだ局面の数を返す"""
    w = winner(board)
    if w is not None:
        return (1 if w == "X" else -1), 1
    if "." not in board:
        return 0, 1
    turn = next_player(board)
    squares = [i for i in range(9) if board[i] == "."]
    if reverse_order:
        squares.reverse()                      # 手を試す順番を逆にする
    count = 1
    if turn == "X":
        best = -2
        for i in squares:
            value, c = alphabeta_ttt(board[:i] + turn + board[i + 1:], alpha, beta, reverse_order)
            count += c
            best = max(best, value)
            alpha = max(alpha, best)
            if alpha >= beta:
                break
    else:
        best = 2
        for i in squares:
            value, c = alphabeta_ttt(board[:i] + turn + board[i + 1:], alpha, beta, reverse_order)
            count += c
            best = min(best, value)
            beta = min(beta, best)
            if alpha >= beta:
                break
    return best, count


print(minimax_ttt(empty))
print(alphabeta_ttt(empty))
```

次のように出ます。

    (0, 549946)
    (0, 18297)

値は同じ `0` で、読んだ局面は 549946 個から 18297 個に減りました（約 30 分の 1）。いろいろな盤面で、ミニマックス法と値が同じかを確かめます。空の盤面から、ランダムに3〜6手打った盤面を、100 個作ります。

```python
rng = random.Random(1)                         # 乱数を固定する
checked = 0
while checked < 100:
    b = empty
    for _ in range(rng.randint(3, 6)):
        if winner(b) is not None:
            break
        i = rng.choice([j for j in range(9) if b[j] == "."])
        b = b[:i] + next_player(b) + b[i + 1:]
    assert alphabeta_ttt(b)[0] == minimax_ttt(b)[0]
    checked += 1
print("ランダムな 100 個の盤面で、アルファベータ法とミニマックス法の値が一致しました")
```

`ランダムな 100 個の盤面で、アルファベータ法とミニマックス法の値が一致しました` と出ます。

どれだけ減るかは、**手を試す順番**で変わります。切れる枝が早く見つかるほど、多く減るからです。盤面 `"XO......."` で、順番を変えて比べます。

```python
print(minimax_ttt("XO.......")[1])
print(alphabeta_ttt("XO.......")[0:2])
print(alphabeta_ttt("XO.......", reverse_order=True)[0:2])
```

次のように出ます。

    8232
    (1, 749)
    (1, 573)

値は同じ `1` ですが、読んだ局面は、順番によって 749 個と 573 個でした。いつも、うまく減るとは限りません。いちばん悪い並びでは、1本も切れず、ミニマックス法と同じ数を読むこともあります。どの点からも枝が b 本ずつ出て、深さが d の木では、ミニマックス法が読む葉は b の d 乗の枚数です。いちばんうまい並びなら、アルファベータ法が読む葉は、およそ b の (d/2) 乗の枚数、つまり、およそ平方根の枚数まで減ることが知られています。深さを半分にしてミニマックス法で読むのと同じくらいの手間なので、同じ手間で、およそ2倍の深さまで読めることになります（これは、うまい並びの場合の話です）。実際のプログラムでは、よさそうな手から先に試す工夫をします。

もう1つ注意があります。アルファベータ法の途中の値は、「この値以上」「この値以下」という範囲だけを表すことがあり、正確な値とは限りません。根の値は、ミニマックス法と同じになります。

### やってみよう

`alphabeta_ttt` を、盤面 `"X........"`、`"....X...."`、`"X...O...X"` で、`reverse_order` を `False` と `True` にして動かし、読んだ局面の数を比べましょう。順番で数が変わる盤面と、変わらない盤面があるでしょうか。

## 大きなゲームでは、途中で打ち切る

三目並べは、全部読んでも 55 万個ほどでした。でも、将棋や囲碁、チェスのような大きなゲームは、手の数も長さも、三目並べとは比べものにならず、**勝負がつくところまで全部読むことはできません**。アルファベータ法で減らしても、足りません。

そこで、**途中で読むのをやめて、その時点の盤面を、点数で見積もる**ことをします。この見積もりの関数を、**評価関数**といいます。たとえば将棋なら、駒の価値の合計の差など、盤面を見て「どちらがどれくらい有利そうか」を数にします。評価関数は、人間が考えた見立てで、**正しいとは限りません**。

三目並べで試します。見立ては、「X がまだそろえられる列の数 − O がまだそろえられる列の数」です（O の印が1つもない列は、X がまだそろえられます）。決めた手数（`depth`）だけ読み、そこで評価関数を使います。勝負がついていれば、本当の結果なので、見立てより大きい点数（±100）にします。

```python
def evaluate(board):
    """見立ての点数：X がまだそろえられる列の数 − O がまだそろえられる列の数"""
    x_lines = sum(1 for line in LINES if all(board[i] != "O" for i in line))
    o_lines = sum(1 for line in LINES if all(board[i] != "X" for i in line))
    return x_lines - o_lines


def limited_ttt(board, depth):
    """depth 手だけ先を読み、そこからは evaluate で見積もる。値と、読んだ局面の数を返す"""
    w = winner(board)
    if w is not None:
        return (100 if w == "X" else -100), 1
    if "." not in board:
        return 0, 1
    if depth == 0:
        return evaluate(board), 1
    turn = next_player(board)
    count = 1
    values = []
    for i in range(9):
        if board[i] == ".":
            value, c = limited_ttt(board[:i] + turn + board[i + 1:], depth - 1)
            values.append(value)
            count += c
    return (max(values) if turn == "X" else min(values)), count


print(f"{'depth':>5}{'value':>7}{'nodes':>8}")
for depth in range(1, 6):
    value, nodes = limited_ttt(empty, depth)
    print(f"{depth:>5}{value:>7}{nodes:>8}")
```

次のように出ます。列は、先を読む手数 `depth`、値 `value`、読んだ局面の数 `nodes` です。

    depth  value   nodes
        1      4      10
        2      1      82
        3      3     586
        4      1    3610
        5      3   18730

全部読んだときの本当の値は `0`（引き分け）でした。途中で打ち切った値は、評価関数の目盛り（列の数の差）なので、`0` と大きさをそのまま比べることはできません。でも、どの深さでも「X が有利そう」という見立てになり、本当は引き分けだということは分かりません。また、値は、読む深さによって 4、1、3、1、3 と上下しています。深さが奇数のときは X が打った直後、偶数のときは O が打った直後の盤面を見積もるので、最後に打った側が有利に見えやすいのです。その代わり、読む局面の数は、深さ 1 の 10 個から、深さ 5 の 18730 個までで、全部読む 549946 個よりずっと少なくすみます。

深く読むほど、評価関数の見立ての誤りの影響が減って、よい手を選びやすくなることが期待できます（いつも、とは限りません）。チェスや将棋の強いプログラムの多くは、評価関数の工夫や、読む順番の工夫、アルファベータ法などを組み合わせて作られてきました（囲碁などでは、別の方法も使われています）。

### やってみよう

`limited_ttt(empty, 6)` と `limited_ttt(empty, 7)` を動かし、`nodes` の増え方を、深さ 1 〜 5 の表と比べましょう。深さが 1 増えると、およそ何倍になっているでしょうか。

## 実例：コンピュータどうしを対戦させる

ここまでの道具で、三目並べを打つ「プレイヤー」を作ります。人と対戦する形（`input()` で手を入力する）は、この教材では上から順に自動で動かして確かめるために使わないので、**コンピュータどうし**を対戦させます（人と対戦する三目並べを作ってみたい人は、教材2「Python の使い道」第3回「三目並べ」へ）。プレイヤーは、盤面と乱数の道具を受け取って、打つマスの番号を返す関数にします。

- `perfect_player`：最善に打つ（`value_ttt` で値を見て、最もよい手の中から、乱数で1つ選ぶ）
- `shallow_player`：2手だけ読み、評価関数で見積もる（`limited_ttt`）
- `random_player`：空いているマスから、でたらめに選ぶ

```python
def choose(board, rng, value_of):
    """各手を打った後の値を value_of で調べて、一番よい手（同じ値なら乱数で選ぶ）のマスの番号を返す"""
    turn = next_player(board)
    squares = [i for i in range(9) if board[i] == "."]
    scores = {i: value_of(board[:i] + turn + board[i + 1:]) for i in squares}
    best = max(scores.values()) if turn == "X" else min(scores.values())
    return rng.choice([i for i in squares if scores[i] == best])


def perfect_player(board, rng):
    return choose(board, rng, value_ttt)


def shallow_player(board, rng):
    return choose(board, rng, lambda b: limited_ttt(b, 1)[0])   # 打った後から1手読むので、全体で 2 手


def random_player(board, rng):
    return rng.choice([i for i in range(9) if board[i] == "."])


def play(x_player, o_player, rng):
    """1局打って、勝った印（"X"、"O"）か、引き分けなら "draw" を返す"""
    board = empty
    while winner(board) is None and "." in board:
        player = x_player if next_player(board) == "X" else o_player
        i = player(board, rng)
        board = board[:i] + next_player(board) + board[i + 1:]
    return winner(board) or "draw"
```

`lambda b: ...` は、名前を付けずに書く、短い関数です（教材1 第1部 第8回「関数」で習います。ここでは、`b` を受け取って `limited_ttt(b, 1)[0]` を返す関数、という意味です。`[0]` は、組の1つ目、つまり値です）。`play` の最後の `winner(board) or "draw"` は、`winner(board)` が `None`（誰もそろっていない）なら `"draw"`、そうでなければ勝った印になる書き方です。

対戦の組み合わせごとに、200 局ずつ打たせます。

```python
players = {"perfect": perfect_player, "shallow": shallow_player, "random": random_player}
matches = [("perfect", "perfect"), ("perfect", "random"), ("random", "perfect"),
           ("perfect", "shallow"), ("shallow", "perfect"),
           ("shallow", "random"), ("random", "shallow"), ("random", "random")]

rng = random.Random(0)                         # 乱数を固定する
print(f"{'X (first)':<12}{'O (second)':<12}{'X wins':>8}{'draws':>8}{'O wins':>8}")
for x_name, o_name in matches:
    results = [play(players[x_name], players[o_name], rng) for _ in range(200)]
    x_wins, draws, o_wins = results.count("X"), results.count("draw"), results.count("O")
    print(f"{x_name:<12}{o_name:<12}{x_wins:>8}{draws:>8}{o_wins:>8}")
    if x_name == "perfect":
        assert o_wins == 0                     # 最善に打つ先手は、負けない
    if o_name == "perfect":
        assert x_wins == 0                     # 最善に打つ後手も、負けない
```

次のように出ます。

    X (first)   O (second)    X wins   draws  O wins
    perfect     perfect            0     200       0
    perfect     random           194       6       0
    random      perfect            0      36     164
    perfect     shallow           75     125       0
    shallow     perfect            0     200       0
    shallow     random           189      11       0
    random      shallow            4      32     164
    random      random           119      31      50

最善に打つプレイヤーは、でたらめな相手に、**200 局とも負けません**（先手でも後手でも）。最善どうしでは、**200 局とも引き分け**です。ミニマックス法で確かめたとおりです。でたらめな相手には勝てることもありますが、全部勝てるわけではありません。相手が、たまたま引き分けになる手を選べば、最善に打っても、引き分けにしかできないからです。2手しか読まない `shallow` は、でたらめな相手には、先手では負けず、後手では 200 局中 4 局だけ負けました。最善に打つ相手には、1局も勝てません。`shallow` が先手のときは 200 局とも引き分けでしたが、後手に回ると、先手の `perfect` に 200 局中 75 局負けています。

### やってみよう

`rng = random.Random(0)` の `0` を `1` に変えて、同じ表を出してみましょう。数は変わっても、変わらないことがあります。それは、どの数でしょうか（確かめたら、`0` に戻しておきます）。

## 例題

### 問1：取れる個数を変える（やさしい）

本文の石取りゲームは、1、2、3 個のどれかを取れました。**取れる個数を、引数で決められる**ようにします。取れる個数の `tuple` を `moves`、石の個数の上限を `limit` として、`0` 個から `limit` 個までのうち、**手番の人が必ず負ける**石の個数を、小さい順の `list` で返す関数 `losing_counts(moves, limit)` を書いてください。`0` 個のときは、手番の人の負けです（最後の石を取った人が勝ちのルールは、同じです）。

たとえば、`moves` が `(1, 2)`、`limit` が 12 のとき `[0, 3, 6, 9, 12]`、`moves` が `(1, 3, 4)`、`limit` が 12 のとき `[0, 2, 7, 9]` です。

```python
# ここに書いてみよう
def losing_counts(moves, limit):
    pass


print(losing_counts((1, 2), 12))
print(losing_counts((1, 3, 4), 12))
print(losing_counts((2, 3), 12))
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。石取りゲームで、手番の人が必ず勝てるかを、メモ化した再帰の関数で求めています。取れる個数が (1, 2, 3) と決まっているのを、引数で変えられるようにしたいです。答えは言わずに、関数の引数と lru_cache をどう組み合わせるか、ヒントを 1 つだけください。」

### 問2：先手が選ぶ手（やや易しい）

本文の `minimax_tree` は、根の値だけを返しました。**先手が、最初に選ぶ手**（根のどの枝か）を返す関数 `best_branch(tree)` を書いてください（本文の `minimax_tree` を使ってかまいません）。`tree` は、`list` の入れ子で、根の番は先手（最大を選ぶ）です。返すのは、根の枝の番号（0 から数えます）で、同じ値の手が複数あれば、番号の小さいほうです。枝は、2つ以上あるものとします。

たとえば、`[[3, 5], [2, 9], [4, 6]]` は `2`、`[[[1, 8], [2, 2]], [[5, 5], [7, 0]], [[4, 3], [3, 9]]]` は `1`、`[[3, 5], [3, 9]]` は `0` です。

```python
# ここに書いてみよう
def best_branch(tree):
    pass


print(best_branch([[3, 5], [2, 9], [4, 6]]))
print(best_branch([[[1, 8], [2, 2]], [[5, 5], [7, 0]], [[4, 3], [3, 9]]]))
print(best_branch([[3, 5], [3, 9]]))
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。入れ子のリストで表したゲームの木があり、根の手ごとの値を求める関数はあります。値が最大の手の『番号』を返したいです。答えは言わずに、番号と値をどう組にして扱うとよいか、ヒントを 1 つだけください。」

### 問3：端から取るゲーム（やや難しい）

数が1列に並んでいます。2人が交互に、**左端か右端のどちらかの数を1つ**取ります。取った数は、取った人の得点になり、全部取ったらゲームは終わりです。2人とも、**自分の得点 − 相手の得点**を、できるだけ大きくしようとします。2人とも最善に打ったときの、**先手の得点 − 後手の得点**を返す関数 `best_diff(values)` を書いてください。`values` は、数の `list` です。

たとえば、`[3, 9, 1, 2]` は `7`、`[5]` は `5`、`[4, 4]` は `0` です。素朴な再帰では、数が増えると、手間が急に増えます。メモ化して、`list` が 30 個の数でも、すぐ答えが出るようにしてください。

```python
# ここに書いてみよう
def best_diff(values):
    pass


print(best_diff([3, 9, 1, 2]))
print(best_diff([5]))
print(best_diff([4, 4]))
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。左端か右端から取るゲームで、先手の得点と後手の得点の差を、最善に打ったときで求めたいです。素朴な再帰は、数が増えると遅くなります。答えは言わずに、メモ化するには、局面を何で表すとよいか、ヒントを 1 つだけください。」

## この回のポイント

- 2人が交互に打つゲームは、木で表せる。ミニマックス法は、自分の番では最大、相手の番では最小を選んで、木の下から値を決める。お互いに最善に打ったときの結果が分かる
- 石取りゲームや三目並べのような小さなゲームは、全部読める。同じ局面は、メモ化で1回だけ調べればよい。三目並べは、全部読むと引き分けになる
- アルファベータ法は、結果に影響しない枝を読まずに切る。ミニマックス法と同じ値を、少ない局面の読みで出せるが、減り方は、手を試す順番で変わる。大きなゲームでは、全部読めないので、途中で評価関数で見積もる。見積もりは、正しいとは限らない

## 解答

### 問1の解答

```python
def losing_counts(moves, limit):
    @lru_cache(maxsize=None)
    def can_win_moves(n):
        """石が n 個のとき、手番の人が必ず勝てるか"""
        return any(not can_win_moves(n - k) for k in moves if k <= n)

    return [n for n in range(limit + 1) if not can_win_moves(n)]


print(losing_counts((1, 2), 12))
print(losing_counts((1, 3, 4), 12))
print(losing_counts((2, 3), 12))


def losing_counts_plain(moves, limit):
    """メモ化なしの再帰：突き合わせ用"""
    def wins(n):
        return any(not wins(n - k) for k in moves if k <= n)
    return [n for n in range(limit + 1) if not wins(n)]


for moves in [(1,), (1, 2), (2, 3), (1, 3, 4), (1, 2, 5), (3, 4)]:
    assert losing_counts(moves, 20) == losing_counts_plain(moves, 20)
assert losing_counts((1, 2, 3), 40) == [n for n in range(41) if n % 4 == 0]   # 本文の規則とも一致
```

`[0, 3, 6, 9, 12]`、`[0, 2, 7, 9]`、`[0, 1, 5, 6, 10, 11]` と出ます。

本文の `can_win` との違いは、取れる個数 `(1, 2, 3)` を、引数 `moves` に変えただけです。`moves` を使う関数を、`losing_counts` の中で定義して、そこに `lru_cache` を付けています。こうすると、`losing_counts` を呼ぶたびに、覚えたものが空から始まるので、`moves` が変わっても、前の答えが混ざりません。`moves` が `(2, 3)` のとき、石が 1 個だと、取れる手がなく、手番の人は負けです（`any` の中身が空なので `False` になります）。メモ化なしの版と、いくつかの `moves` で一致することも確かめました。

### 問2の解答

```python
def best_branch(tree):
    values = [minimax_tree(child, False) for child in tree]   # 根の各枝の値（次は後手の番）
    best = max(values)
    return values.index(best)                  # 最大の値が最初に出てくる番号


print(best_branch([[3, 5], [2, 9], [4, 6]]))
print(best_branch([[[1, 8], [2, 2]], [[5, 5], [7, 0]], [[4, 3], [3, 9]]]))
print(best_branch([[3, 5], [3, 9]]))


rng = random.Random(5)
for _ in range(200):
    t = make_random_tree(rng, 3)
    b = best_branch(t)
    assert minimax_tree(t[b], False) == minimax_tree(t, True)   # 選んだ手の値が、根の値と同じ
print("確かめました")
```

根の各枝の先は後手の番なので、`minimax_tree(child, False)` で値を求めます。`values.index(best)` は、`best` が最初に出てくる番号なので、同じ値のときは、小さい番号になります。選んだ手の値が、根の値（`minimax_tree(t, True)`）と一致することも、確かめました。

### 問3の解答

```python
def best_diff(values):
    n = len(values)

    @lru_cache(maxsize=None)
    def diff(left, right):
        """values[left:right + 1] が残っているとき、手番の人の（得点 − 相手の得点）の最大"""
        if left > right:
            return 0
        take_left = values[left] - diff(left + 1, right)     # 左端を取ると、次は相手の番
        take_right = values[right] - diff(left, right - 1)   # 右端を取る
        return max(take_left, take_right)

    return diff(0, n - 1)


print(best_diff([3, 9, 1, 2]))
print(best_diff([5]))
print(best_diff([4, 4]))
print(best_diff(list(range(1, 31))))


def best_diff_brute(values):
    """メモ化なし。先手の得点と後手の得点を、別々に持ち回る（突き合わせ用）"""
    def go(vals, my_turn):
        if not vals:
            return 0
        a = go(vals[1:], not my_turn)
        b = go(vals[:-1], not my_turn)
        if my_turn:
            return max(vals[0] + a, vals[-1] + b)    # 先手の得点 − 後手の得点を、大きくしたい
        return min(-vals[0] + a, -vals[-1] + b)      # 後手が取ると、差が減る。先手から見て小さくしたい
    return go(list(values), True)


rng = random.Random(7)
for _ in range(200):
    vs = [rng.randint(0, 9) for _ in range(rng.randint(1, 9))]
    assert best_diff(vs) == best_diff_brute(vs)
print("確かめました")
```

`7`、`5`、`0`、`15` と出ます（1 から 30 までの数でも、すぐに答えが出ます）。

局面は、「何番目から何番目までの数が残っているか」で決まるので、`(left, right)` の組が、覚える局面になります。数が `n` 個なら、局面は高々 `n²` 通りで、30 個でもすぐに終わります。手番の人から見た「得点の差」は、左端を取ると `values[left] − 相手から見た差` になります。相手から見た差を引くのが、手番が交代したときの符号の扱い方です（ミニマックス法の、最大と最小を、1つの式にまとめた形です）。全部読む `best_diff_brute` とも、ランダムな 200 個の例で一致しました。

次の回：第26回「文字列の検索」
