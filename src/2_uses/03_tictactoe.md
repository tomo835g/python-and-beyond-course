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

# 教材2「Python の使い道」第3回　三目並べ

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/2_uses/03_tictactoe.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 三目並べの盤を「9 個の並び（リスト）」で表し、表示、手を打つ、勝ちの判定、引き分けの判定を関数で作れる
- 「ランダムに打つ人」と「ルールで打つ人」を、盤を受け取って手を返す関数として作り、自動で何千回も対戦させて結果を数えられる
- （発展）関数が自分自身を呼ぶ「再帰」と、全部の手を読み切る「ミニマックス法」で、負けない完全な打ち手を作れる

## 先に済ませておく回

- 教材2 第1回「この教材での AI の使い方」
- 教材2 第2回「じゃんけん・おみくじ」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」

## この回で作るもの

三目並べ（○×ゲーム）は、3 × 3 のマスに、2 人が交互に「X」と「O」を置き、縦・横・斜めのどれかに自分の印を 3 つ並べたら勝ち、というゲームです。盤が全部うまって、どちらも並べられなかったら引き分けです。

この回では、盤の表し方から始めて、次の順に作ります。

1. 盤を作り、表示し、手を打つ（打てない手は断る）
2. 勝ちと引き分けを判定する
3. 手を選ぶ「打ち手」を関数として作り、2 つの打ち手を自動で対戦させる
4. ルールで打つ打ち手（勝てるなら勝つ、負けそうなら防ぐ、…）
5. （発展）全部の手を読む、負けない打ち手
6. 打ち手どうしの総当たり戦

人が画面に打ち込んで遊ぶ形（`input()`）は、ノートブックを上から止まらずに実行するために、実行セルでは使いません。打ち込んで遊ぶ書き方は、あとで Markdown の中で見せます。

## 盤の表し方

盤の 9 つのマスに、次の番号を付けます。

```text
0 1 2
3 4 5
6 7 8
```

盤は、**9 個の文字を並べたリスト**で表します。`"."` は空きマス、`"X"` と `"O"` は置かれた印です。リストの番号 `0` から `8` が、そのままマスの番号になります。

「3 個ずつの 3 行」にして、リストのリスト（`board[行][列]`）で表す方法もあります。この回では、1 つのリストにします。理由は、マスを番号 1 つで指せるので、「どこに打つか」を整数 1 つで表せて、あとで作る打ち手が、`4`（真ん中）のように 1 つの数を返すだけで済むからです。行と列を使いたいときは、`行 * 3 + 列` で番号に直せます（真ん中は 1 行目、1 列目なので `1 * 3 + 1 = 4` です。行・列とも 0 から数えます）。

```python
import random

def new_board():
    return ["."] * 9   # "." を 9 個並べたリスト（全部が空きマス）

board = new_board()
print(board)
```

`["."] * 9` は、`"."` が 1 つ入ったリストを 9 回くり返して、9 個のリストにします。

そのまま `print` すると読みにくいので、3 行に分けて表示する関数を作ります。

```python
def show_board(board):
    for row in range(3):   # 行 0, 1, 2
        print(board[row * 3], board[row * 3 + 1], board[row * 3 + 2])

show_board(board)
```

行 `row` の 3 つのマスは、番号が `row * 3`、`row * 3 + 1`、`row * 3 + 2` です。`print` に 3 つ渡すと、間に空白を入れて、1 行に並べます。

### 手を打つ

マス `pos` に印 `mark` を置く関数を作ります。置けないとき（盤の外、または、もう置いてある）は、盤を変えずに、理由を返します。

```python
def place(board, pos, mark):
    # 置けたら "ok"、置けなければ理由の文字を返す
    if pos < 0 or pos > 8:
        return "盤の外です"
    if board[pos] != ".":
        return "もう置いてあります"
    board[pos] = mark   # 盤（リスト）の中身を書き換える
    return "ok"

print(place(board, 4, "X"))    # 真ん中に X
print(place(board, 4, "O"))    # 同じマスに置こうとする
print(place(board, 9, "O"))    # 盤の外
print(place(board, 0, "O"))    # 左上に O
show_board(board)
```

リストを関数に渡すと、関数の中の `board` は、呼んだ側と**同じリスト**を指します（コピーは作られません）。そのため、関数の中で `board[pos] = mark` と書き換えると、呼んだ側の `board` も変わります。`place` は盤を返していない（返すのは `"ok"` などの文字だけ）のに、盤に印が置かれたのは、このためです。教材1 第1部 第4回「リストとタプル」で見た、`b = a` で `a` も変わってしまう話と同じ仕組みです。

### やってみよう

`place(board, 8, "X")` を足して、右下に X を置き、`show_board(board)` で確かめましょう。そのあと、同じマスに、もう一度置いてみます。

## 勝ちと引き分けの判定

3 つ並べて勝ちになる並びは、縦に 3 本、横に 3 本、斜めに 2 本の、**全部で 8 本**です。マスの番号で、全部を書き出します。

```python
LINES = [
    (0, 1, 2), (3, 4, 5), (6, 7, 8),   # 横
    (0, 3, 6), (1, 4, 7), (2, 5, 8),   # 縦
    (0, 4, 8), (2, 4, 6),              # 斜め
]
```

`( )` で囲んだ 3 つの数は、タプルです（教材1 第1部 第4回「リストとタプル」）。変わらない並びなので、リストではなくタプルを使いました。

勝ちの判定は、8 本を順に見て、3 つのマスが同じ印（空きマスではない）かを調べます。

```python
def winner(board):
    # 勝った人の印（"X" か "O"）を返す。まだ誰も勝っていなければ None
    for a, b, c in LINES:   # 3つ組を、a, b, c に取り出す
        if board[a] != "." and board[a] == board[b] == board[c]:
            return board[a]
    return None

def is_full(board):
    return "." not in board   # 空きマスが 1 つも無ければ、満杯
```

`for a, b, c in LINES` は、3 つ組を 1 つずつ取り出し、中身を `a`、`b`、`c` の 3 つの変数に分けて入れながら繰り返します（教材2 第2回「じゃんけん・おみくじ」の `for name, strategy in ...` の、2 つ組が 3 つ組になったものです）。`board[a] == board[b] == board[c]` は、3 つが全部等しいか、という意味です。`None` は「何も無い」を表す値です。`"." not in board` は、リストに `"."` が入っていないとき `True` になります。

確かめます。

```python
test = ["X", "X", "X",
        "O", "O", ".",
        ".", ".", "."]
show_board(test)
print("勝者：", winner(test))
print("満杯か：", is_full(test))
```

勝者は `X` になります（上の横 1 本が全部 X です）。

### やってみよう

`test` の中身を、斜め（0, 4, 8）が O で並ぶ盤に書き換えて、`winner(test)` が `O` を返すか確かめましょう。

## 打ち手を関数にする

教材2 第2回「じゃんけん・おみくじ」では、じゃんけんの出し方（戦略）を、「記録を受け取って、手を返す関数」の形にそろえました。三目並べも同じです。**打ち手は、盤と自分の印を受け取って、打つマスの番号を返す関数**にします。

まず、空いているマスの番号を集める関数を作ります。

```python
def legal_moves(board):
    # 打てるマス（空きマス）の番号を並べたリストを返す
    moves = []
    for pos in range(9):
        if board[pos] == ".":
            moves.append(pos)
    return moves

print(legal_moves(test))
```

最初の打ち手は、空きマスからランダムに選ぶ人です。

```python
def play_random(board, mark):
    return random.choice(legal_moves(board))   # 空きマスから 1 つ選ぶ
```

`random.choice(リスト)` は、リストから要素を 1 つ、ランダムに選びます。

次に、1 ゲームを最後まで進める関数を作ります。X が先に打ちます。X の打ち手と O の打ち手を引数で受け取り、勝った印（`"X"`、`"O"`、または `"引き分け"`）と、最後の盤を返します。

```python
def other(mark):
    return "O" if mark == "X" else "X"   # 相手の印

def play_game(strategy_x, strategy_o, verbose=False):
    board = new_board()
    strategies = {"X": strategy_x, "O": strategy_o}   # 印から打ち手を引く辞書
    mark = "X"
    while True:                                  # 決着がつくまで繰り返す
        pos = strategies[mark](board, mark)      # 今の人の打ち手に聞く
        board[pos] = mark
        if verbose:
            print(mark, "が", pos, "に打ちました")
            show_board(board)
            print()
        if winner(board) is not None:
            return mark, board
        if is_full(board):
            return "引き分け", board
        mark = other(mark)                       # 手番を交代する
```

`"O" if mark == "X" else "X"` は、条件に合えば前の値、合わなければ後ろの値、になる 1 行の書き方です。`while True:` は、`return` で関数を抜けるまで繰り返します（教材1 第1部 第7回「繰り返し」では `break` で抜けましたが、関数の中なら `return` でも抜けられます）。`winner(board) is not None` は、「`winner` の答えが `None` ではない」、つまり誰かが勝った、という意味です（`None` かどうかを調べるときは、`==` ではなく `is` を使うのが決まった書き方です）。`strategies[mark](board, mark)` は、辞書から関数を取り出して、そのまま呼んでいます（教材2 第2回「じゃんけん・おみくじ」で、関数を引数として渡したのと同じ考え方です）。`verbose=False` は、省略したときの値を決めておく書き方（デフォルト引数）で、`verbose=True` と書くと、途中経過を表示します。

乱数の種を固定して、ランダム対ランダムを 1 回、途中経過つきで見ます。

```python
random.seed(1)
result, final_board = play_game(play_random, play_random, verbose=True)
print("結果：", result)
```

打つ人の記録が、1 手ずつ出ます。最後の盤を見て、本当に 3 つ並んでいるか（または満杯か）、確かめてください。

### やってみよう

`random.seed(1)` の `1` を、`2`、`3` に変えて、結果がどう変わるか見ましょう。

## ルールで打つ打ち手

ランダムな人は、勝てる場面でも見逃します。人間が考えるようなルールを、順番に並べた打ち手を作ります。

1. 打てば自分が勝てるマスがあれば、そこに打つ
2. 相手が次に打てば勝つマスがあれば、そこに打って防ぐ
3. 真ん中が空いていれば、真ん中に打つ
4. 四隅（0, 2, 6, 8）が空いていれば、そこに打つ
5. どれでもなければ、空きマスのどこかに打つ

「打てば勝てるマス」を探す関数を作ります。空きマスに、試しに印を置いて、勝てるかを調べます。盤は書き換えたくないので、**コピーに**置きます。

```python
def find_winning_move(board, mark):
    # mark が打てば勝てるマスの番号を返す。無ければ None
    for pos in legal_moves(board):
        trial = board.copy()       # 盤のコピーを作る（元の盤は変えない）
        trial[pos] = mark
        if winner(trial) == mark:
            return pos
    return None
```

`board.copy()` は、リストのコピーを新しく作ります。`trial = board` と書くと、同じリストに別の名前を付けただけになり、`trial` を書き換えると `board` も変わってしまうので、注意してください。

ルールの打ち手は、この関数を、順に使います。

```python
def play_rule(board, mark):
    pos = find_winning_move(board, mark)           # 1. 勝てるなら勝つ
    if pos is not None:
        return pos
    pos = find_winning_move(board, other(mark))    # 2. 相手の勝ちを防ぐ
    if pos is not None:
        return pos
    if board[4] == ".":                            # 3. 真ん中
        return 4
    corners = []                                   # 4. 四隅
    for c in [0, 2, 6, 8]:
        if board[c] == ".":
            corners.append(c)
    if len(corners) > 0:
        return random.choice(corners)
    return random.choice(legal_moves(board))       # 5. どこでもよい
```

相手の印（`other(mark)`）で `find_winning_move` を呼ぶと、「相手が打てば勝てるマス」、つまり防ぐべきマスが分かります。

動かして、ルールで打つ人が、ランダムに打つ人に対して、どう打つか見ます。

```python
random.seed(1)
result, final_board = play_game(play_rule, play_random, verbose=True)
print("結果：", result)
```

X（ルール）が真ん中から始めて、O（ランダム）の手に応じて打ちます。結果を見てください。

### 何千回も対戦させる

1 回の勝ち負けは運です。教材2 第2回「じゃんけん・おみくじ」のように、何回も戦わせて、勝ち・負け・引き分けを辞書で数えます。X と O では先手・後手で有利さが違うので、先手と後手を入れ替えた両方を見ます。

```python
def count_results(strategy_x, strategy_o, n):
    # n 回対戦して、X の勝ち、O の勝ち、引き分けの回数を数える
    counts = {"X": 0, "O": 0, "引き分け": 0}
    for i in range(n):
        result, board = play_game(strategy_x, strategy_o)
        counts[result] += 1
    return counts

random.seed(0)
print("ルール(X) vs ランダム(O)：", count_results(play_rule, play_random, 1000))
print("ランダム(X) vs ルール(O)：", count_results(play_random, play_rule, 1000))
print("ランダム(X) vs ランダム(O)：", count_results(play_random, play_random, 1000))
```

ルールで打つ人は、先手でも後手でも、ほとんどの対戦で勝ちます。ランダムどうしでは、先に打てる X のほうが勝ちが多く、先手が有利だと分かります。ルールで打つ人が、後手のときに、ごくたまに負けるのは、ルールが「次の 1 手」しか見ていないからです（相手が 2 か所で同時に 3 つ並びそうな形を作ると、1 か所しか防げません）。

### やってみよう

`play_rule` の 3 番（真ん中）と 4 番（四隅）の順番を入れ替えた打ち手を作り、ランダム相手の結果が変わるか、確かめましょう（問3で、もう少し詳しくやります）。

## 発展：全部の手を読む打ち手（再帰とミニマックス法）

この節は発展です。難しければ、読み飛ばして「実例：打ち手の総当たり戦」に進んでも、あとの内容は読めます。ただし、この節で作る打ち手 `play_perfect` を「実例」でも使うので、読み飛ばすときも、この節のコードのセルは順に実行しておいてください。

ルールの打ち手は、人間が考えたルールに頼っています。三目並べは小さなゲームなので、**「ありうる全部の進み方」を読み切って、絶対に負けない手を選ぶ**こともできます。それには、「再帰」という考え方を使います。

### 再帰：関数が自分自身を呼ぶ

**再帰**は、関数の中で、その関数自身を呼ぶ書き方です。カウントダウンで見てみます。

```python
def countdown(n):
    if n == 0:             # 終わりの条件（0 になったら、ここで止まる）
        print("発射！")
        return
    print(n)
    countdown(n - 1)       # 自分自身を、1 小さい数で呼ぶ

countdown(3)
```

`countdown(3)` は、`3` を表示して、`countdown(2)` を呼びます。`countdown(2)` は `2` を表示して `countdown(1)` を呼び、…と進んで、`countdown(0)` で「発射！」を表示して止まります。再帰には、**終わりの条件**（これ以上は自分を呼ばない場面）が必ず要ります。無いと、いつまでも止まりません（実際は、Python が途中でエラーにして止めます）。

値を返す例もやってみます。1 から `n` までの合計を、「`n` に、1 から `n - 1` までの合計を足したもの」と考えます。

```python
def total(n):
    if n == 0:
        return 0                  # 終わりの条件：0 までの合計は 0
    return n + total(n - 1)       # n に、「n - 1 までの合計」を足す

print(total(4))   # 4 + 3 + 2 + 1 = 10
```

大きな問題を、「同じ形の、少し小さな問題」に分けていくのが再帰です。三目並べでは、「今の盤から先の勝ち負け」を、「1 手打ったあとの盤から先の勝ち負け」に分けていきます。

### ミニマックス法

考え方は、次のとおりです。盤と、今打つ人の印が決まっているとき、その人にとっての盤の「点数」を、こう決めます。

- すでに、今打つ人の相手が勝っている盤は `-1` 点（負け）。今打つ人が勝っている盤は `1` 点
- 満杯で勝負がついていなければ `0` 点（引き分け）
- そうでなければ、打てる手を 1 つずつ試す。1 手打つと、今度は相手が打つ番になる。その盤の点数を、**相手の点数として、再帰で求める**。相手の点数が低いほど、自分には良いので、`-（相手の点数）` を、自分の点数とする。そのうち、一番良い点数を選ぶ

自分は点数が大きい手、相手は自分の点数が小さくなる手を選ぶので、この考え方は「ミニマックス法」と呼ばれます。

```python
stats = {"calls": 0}   # 関数を何回呼んだか数える

def minimax(board, mark):
    # mark が今打つ番のとき、mark にとっての盤の点数（1: 勝ち、0: 引き分け、-1: 負け）
    stats["calls"] += 1
    winner_mark = winner(board)
    if winner_mark is not None:        # 終わりの条件 1：勝負がついている
        return 1 if winner_mark == mark else -1
    if is_full(board):                 # 終わりの条件 2：満杯
        return 0
    best = -2                          # 点数は -1 から 1 なので、-2 は「まだ無い」の意味
    for pos in legal_moves(board):
        board[pos] = mark                                  # 打ってみる
        score = -minimax(board, other(mark))               # 相手の点数のマイナスが、自分の点数
        board[pos] = "."                                   # 打つ前に戻す
        if score > best:
            best = score
    return best
```

`board[pos] = "."` で、打つ前に戻しています。盤を書き換えて試し、元に戻す、という書き方で、コピーを作らずに済みます。

まず、**空の盤**で、X にとっての点数を求めます。

```python
stats["calls"] = 0
print("空の盤の点数（X にとって）：", minimax(new_board(), "X"))
print("関数を呼んだ回数：", stats["calls"])
```

点数は `0` です。**お互いに最善を尽くせば、三目並べは引き分け**になる、という意味です。呼んだ回数は、50 万回を超えます。全部の進み方を、最初から読んでいるためです。

### 同じ盤を 2 度読まない：メモ（辞書）

打つ順番が違っても、同じ盤にたどり着くことがよくあります（たとえば「X が 0、O が 4、X が 8」と「X が 8、O が 4、X が 0」は、どちらも同じ盤になります）。**一度求めた点数を辞書に残し**（これを**メモ化**といいます）、同じ盤が来たら、そこから先を読み直さずに、辞書から答えを出します。辞書の「キー」には、盤と今打つ人の印の組を使います。盤はリストで、リストは中身を変えられるので辞書のキーにはできません（教材1 第1部 第5回「辞書と集合」の「キーにできるもの」）。そこで `tuple(board)` で、変えられないタプルに直します。

```python
def minimax_memo(board, mark, memo):
    stats["calls"] += 1
    key = (tuple(board), mark)          # 盤を変わらないタプルにして、印と組にする
    if key in memo:                     # もう求めてあるなら、それを返す
        return memo[key]
    winner_mark = winner(board)
    if winner_mark is not None:
        best = 1 if winner_mark == mark else -1
    elif is_full(board):
        best = 0
    else:
        best = -2
        for pos in legal_moves(board):
            board[pos] = mark
            score = -minimax_memo(board, other(mark), memo)
            board[pos] = "."
            if score > best:
                best = score
    memo[key] = best                    # 求めた点数を、辞書に残す
    return best

memo = {}
stats["calls"] = 0
print("空の盤の点数（X にとって）：", minimax_memo(new_board(), "X", memo))
print("関数を呼んだ回数：", stats["calls"])
print("辞書に残った盤の数：", len(memo))
```

答えは同じ `0` で、呼んだ回数は、約 55 万回から、約 1.6 万回に減りました。辞書に残った盤は 5478 個で、これが、三目並べのゲームの中に出てくる、盤と今打つ人の組の、全部の数です。メモを使うと、重い計算でも、ずっと速くなります。

### 負けない打ち手

点数が一番高くなる手を選ぶ打ち手を作ります。

```python
perfect_memo = {}   # 打ち手の間で、メモを使い回す

def play_perfect(board, mark):
    best_score = -2
    best_pos = None
    for pos in legal_moves(board):
        board[pos] = mark
        score = -minimax_memo(board, other(mark), perfect_memo)
        board[pos] = "."
        if score > best_score:          # 同点なら、最初に見つけた手のまま
            best_score = score
            best_pos = pos
    return best_pos
```

完全な打ち手どうしを、途中経過つきで戦わせます。

```python
result, final_board = play_game(play_perfect, play_perfect, verbose=True)
print("結果：", result)
```

結果は**引き分け**です。完全な打ち手は、乱数を使わず、いつも同じ手を選ぶので、何回やっても同じ試合になります。空の盤の点数が `0` だったことと、合っています。

完全な打ち手を、ランダムな打ち手と、ルールの打ち手と戦わせます。

```python
random.seed(0)
print("完全(X) vs ランダム(O)：", count_results(play_perfect, play_random, 1000))
print("ランダム(X) vs 完全(O)：", count_results(play_random, play_perfect, 1000))
print("完全(X) vs ルール(O)：", count_results(play_perfect, play_rule, 1000))
print("ルール(X) vs 完全(O)：", count_results(play_rule, play_perfect, 1000))
```

完全な打ち手は、**1 回も負けません**。ランダムな相手には、先手ならほとんど勝ち、後手でも 8 割ほど勝ちます。ルールの打ち手とは、この 2000 回は全部引き分けでした。

後手のとき、ランダム相手に引き分けがそこそこあるのは、`play_perfect` が、点数の一番高い手のうち最初に見つけた手を選ぶだけで、「相手が間違えやすい手」を選ぶ工夫はしていないからです。点数は、勝ち・引き分け・負けの 3 つしか区別しないので、引き分けで終わる手も、勝てるかもしれない手も、同じ `0` 点に見えます。

### やってみよう

`perfect_memo` に残っている盤の数（`len(perfect_memo)`）を `print` してから、`count_results(play_perfect, play_random, 1000)` を実行し、もう一度 `print` して、増えているか見ましょう。数は増えないはずです。上で完全な打ち手どうしを戦わせたときに、最初の 1 手を選ぶところで、その先に出てくる盤を全部読み終えて、メモに残してあるからです。

## 実例：打ち手の総当たり戦

3 つの打ち手（ランダム、ルール、完全）の、ミニ大会を開きます。どの 2 人も、先手と後手を入れ替えて、500 回ずつ戦わせます。

```python
players = [("ランダム", play_random), ("ルール", play_rule), ("完全", play_perfect)]
n = 500   # 先手と後手、それぞれの回数

def duel(strategy_a, strategy_b, n):
    # a から見た、勝ち・負け・引き分けの回数（a が先手の n 回と、後手の n 回）
    wins = losses = draws = 0
    for i in range(n):
        result, board = play_game(strategy_a, strategy_b)   # a が先手（X）
        if result == "X":
            wins += 1
        elif result == "O":
            losses += 1
        else:
            draws += 1
        result, board = play_game(strategy_b, strategy_a)   # a が後手（O）
        if result == "O":
            wins += 1
        elif result == "X":
            losses += 1
        else:
            draws += 1
    return wins, losses, draws

random.seed(0)
points = {}                       # 名前 -> 得点（勝ち 1 点、引き分け 0.5 点）
for name, strategy in players:
    points[name] = 0
print("対戦（それぞれ", 2 * n, "回）")
print("A".ljust(8), "B".ljust(8), "Aの勝ち".ljust(8), "Bの勝ち".ljust(8), "引き分け")
for i in range(len(players)):
    for j in range(i + 1, len(players)):       # 同じ組を 2 度やらないように、j は i より後ろ
        name_a, strategy_a = players[i]
        name_b, strategy_b = players[j]
        wins, losses, draws = duel(strategy_a, strategy_b, n)
        print(name_a.ljust(8), name_b.ljust(8), str(wins).ljust(8), str(losses).ljust(8), draws)
        points[name_a] += wins + draws / 2
        points[name_b] += losses + draws / 2

print()
print("得点（勝ち 1 点、引き分け 0.5 点）：", points)
```

読み方のヒントは、次のとおりです。

- 「完全」は、誰にも負けません。ランダムには 9 割ほど勝ち、ルールとは全部引き分けです
- 「ルール」は、ランダムにはほとんど勝ちますが、「完全」には勝てません
- 「ランダム」は、運がよいと、「ルール」から引き分けや勝ちを拾えます。ただ、「完全」には、1 回も勝てません
- 得点は、「完全」と「ルール」が大きく上で、「ランダム」はずっと下です。「完全」と「ルール」の差が小さいのは、2 人の対戦が全部引き分けで、残りの差は、「ランダム」にどれだけ勝てたかだけだからです

`ljust(8)` は、文字列を 8 文字の幅に左詰めして、表の形をそろえます（教材2 第2回「じゃんけん・おみくじ」で使いました）。

## 発展：盤を絵で描く（matplotlib）

文字の盤を、グラフの機能で、絵にしてみます。日本語のタイトルを使うので、教材1 第1部 第12回「グラフ」と同じ準備をします。

```python
!pip install matplotlib-fontja
```

```python
import matplotlib.pyplot as plt
import matplotlib_fontja

def draw_board(board, title):
    fig, ax = plt.subplots(figsize=(3, 3))
    for k in [1, 2]:                         # 格子の線（縦 2 本、横 2 本）
        ax.plot([k, k], [0, 3], color="black")
        ax.plot([0, 3], [k, k], color="black")
    for pos in range(9):
        if board[pos] != ".":
            col = pos % 3                    # 列
            row = pos // 3                   # 行（上から数える）
            ax.text(col + 0.5, 2.5 - row, board[pos],
                    ha="center", va="center", fontsize=30)   # マスの中央に印を書く
    ax.set_xlim(0, 3)
    ax.set_ylim(0, 3)
    ax.axis("off")                           # 軸を消す
    ax.set_title(title)
    plt.show()

random.seed(1)
result, final_board = play_game(play_rule, play_random)
draw_board(final_board, "ルール(X) vs ランダム(O)：" + result)
```

`pos % 3` が列、`pos // 3`（割り算の整数部分）が行です。グラフは、下が `0`、上が `3` なので、上から数えた行を `2.5 - row` に直して、マスの中央に印を書いています。

### やってみよう

`draw_board` に、完全どうしの最終盤（`play_game(play_perfect, play_perfect)` の結果）を渡して、描いてみましょう。

## 打ち込んで遊ぶ書き方（実行しません）

人が遊ぶには、`input()` で、打つマスの番号を打ち込みます。人も、打ち手の関数にしてしまえば、`play_game` に、そのまま渡せます。次は**実行しない例**です。

```text
def play_human(board, mark):
    while True:                                   # 正しい番号が来るまで聞き直す
        text = input("0〜8 の番号を打ち込んでください：")
        pos = int(text)
        message = place(board.copy(), pos, mark)  # コピーで試して、打てるか確かめる
        if message == "ok":
            return pos
        print(message)

show_board(new_board())                           # 番号の確認用
play_game(play_human, play_rule, verbose=True)    # 人（X）が、ルールの打ち手（O）と対戦
```

このコードを自分のセルに写して動かすと、打ち込む欄が出ます。数ではない文字を打ち込まれても止まらないようにする（教材1 第1部 第13回「エラーの読み方と直し方」の `try` と `except` が使えます）、人が先手か後手かを選べるようにする、と育てていけます。打ち手を関数の形にそろえてあるので、「人 vs 完全」も、`play_game(play_human, play_perfect)` と書くだけです（人は引き分けまでしか持ち込めません）。

## 例題

### 問1（コードを少し変える）

盤を作り、X を真ん中（4）、O を左上（0）、X を右下（8）に置いて `show_board` で表示してください。そのあとで、`place(board, 4, "O")` と `place(board, 12, "O")` の結果を `print` して、メッセージの違いを確かめます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。リストで表した三目並べの盤に、place(board, pos, mark) という関数で印を置きたいです。答えは言わずに、使い方のヒントを 1 つだけください。」

### 問2（コードを少し変える）

盤の中の空きマスの数を返す関数 `count_empty(board)` を作り、`test` の盤（`X X X / O O . / . . .`）と、新しい盤で、結果を確かめてください。そのあと、先手が X のとき、満杯になった盤で X と O の数がどうなるか、ランダム対ランダムの最終盤（`play_game` が返す盤）で数えて確かめます。途中で勝負がつくと満杯にならないので、満杯で終わる試合になる `random.seed(1)` を、対戦の前に付けてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。リストの中に、ある文字がいくつ入っているかを数えたいです。答えは言わずに、使える書き方のヒントを 1 つだけください。」

### 問3（自分で書く）

「四隅を、真ん中より先に取る」ルールの打ち手 `play_corner_first(board, mark)` を書いてください（`play_rule` の 3 番と 4 番を入れ替えたものです）。`play_rule` と同じように、ランダム相手に 1000 回ずつ（先手のとき）戦わせて、勝ちの数を比べます。乱数の種は、どちらの前でも `random.seed(0)` にそろえます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。play_rule という関数の、真ん中を取るルールと、四隅を取るルールの順番を入れ替えた関数を作りたいです。答えは言わずに、どこを入れ替えればよいか、ヒントを 1 つだけください。」

### 問4（自分で書く）

「相手の勝ちを防がない」打ち手 `play_no_block(board, mark)` を作ってください（勝てるなら勝つ。それ以外は `play_rule` の 3 番以降と同じ、つまり真ん中、四隅、どこでも、の順）。`play_rule` と戦わせて、`play_no_block` の成績が、どれだけ悪くなるか、先手と後手を入れ替えて、500 回ずつ確かめてください（`duel` が使えます）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。勝てるなら勝つ、そうでなければ真ん中、四隅、どこでも、の順に選ぶ三目並べの打ち手を、関数として書きたいです。答えは言わずに、組み立ての手順のヒントを 1 つだけください。」

## この回のポイント

- 三目並べの盤は、9 個のリストで表し、勝ちになる並び 8 本を、タプルで書き出して調べる。リストは、関数に渡してもコピーされず同じリストを指すので、中身を書き換えると呼んだ側にも届く。試すときは `copy()` で、コピーに置く
- 打ち手を「盤と印を受け取って、マスの番号を返す関数」にそろえると、人でもコンピューターでも、取り替えて自動で何千回も戦わせられる（教材2 第2回「じゃんけん・おみくじ」と同じ考え方）
- （発展）再帰は、関数が自分自身を、少し小さい問題で呼ぶ書き方。三目並べは、ミニマックス法で全部の進み方を読むと、お互い最善なら必ず引き分けと分かり、メモ化（辞書）で、読む回数を大きく減らせる

## 解答

### 問1の解答

```python
board = new_board()
place(board, 4, "X")   # 真ん中に X
place(board, 0, "O")   # 左上に O
place(board, 8, "X")   # 右下に X
show_board(board)
print(place(board, 4, "O"))    # もう置いてあります
print(place(board, 12, "O"))   # 盤の外です
```

`place` は、打てたときは `"ok"` を、打てなかったときは理由を返します。真ん中は、もう X が置いてあるので「もう置いてあります」、12 は盤の番号（0〜8）にないので「盤の外です」になります。

### 問2の解答

```python
def count_empty(board):
    return board.count(".")   # "." がいくつあるか

print(count_empty(test))
print(count_empty(new_board()))

random.seed(1)
result, final_board = play_game(play_random, play_random)
print(result, "  X の数：", final_board.count("X"), "  O の数：", final_board.count("O"))
```

`リスト.count(値)` は、値がいくつあるかを返します（教材2 第2回「じゃんけん・おみくじ」で出てきました）。`test` は空きが 4 個、新しい盤は 9 個です。この種の試合は、盤が満杯になるまで続き、最後の 9 手目を打った X が勝ちました。盤が満杯になる試合では、X から交互に 9 マスを埋めるので、いつも X が 5 個、O が 4 個です（引き分けの試合も同じです）。

### 問3の解答

```python
def play_corner_first(board, mark):
    pos = find_winning_move(board, mark)
    if pos is not None:
        return pos
    pos = find_winning_move(board, other(mark))
    if pos is not None:
        return pos
    corners = []                                   # 四隅を先にする
    for c in [0, 2, 6, 8]:
        if board[c] == ".":
            corners.append(c)
    if len(corners) > 0:
        return random.choice(corners)
    if board[4] == ".":                            # そのあとで真ん中
        return 4
    return random.choice(legal_moves(board))

random.seed(0)
print("ルール：", count_results(play_rule, play_random, 1000))
random.seed(0)
print("四隅が先：", count_results(play_corner_first, play_random, 1000))
```

勝つ・防ぐの 2 つを先に置くところは同じで、そのあとの 2 つの順番だけを入れ替えました。結果の数は、種で変わりますが、どちらもランダムには、ほとんど勝ちます。

### 問4の解答

```python
def play_no_block(board, mark):
    pos = find_winning_move(board, mark)   # 勝てるなら勝つ。防ぐ手順は入れない
    if pos is not None:
        return pos
    if board[4] == ".":
        return 4
    corners = []
    for c in [0, 2, 6, 8]:
        if board[c] == ".":
            corners.append(c)
    if len(corners) > 0:
        return random.choice(corners)
    return random.choice(legal_moves(board))

random.seed(0)
print("no_block から見た（勝ち、負け、引き分け）：", duel(play_no_block, play_rule, 500))
```

防ぐ手順がないと、相手に 3 つ並べられる場面を見逃すので、負けが増えます（この種では、1000 回全部が負けでした）。1 手先を見て防ぐ、というルール 1 つで、強さが大きく変わることが分かります。

もっと知りたい人は、教材7「アルゴリズムとデータ構造」第25回「ゲームの先読み」で、先の手を読んで最善の手を選ぶ方法を、きちんと扱います。

次の回：第4回「暗号」
