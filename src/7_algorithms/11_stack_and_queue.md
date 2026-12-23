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

# 教材7「アルゴリズムとデータ構造」第11回　スタックとキュー

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/11_stack_and_queue.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- スタック（後から入れたものを先に出す）とキュー（先に入れたものを先に出す）の違いを、出し入れの順番で説明できる
- `list` でスタックを、`collections.deque` でキューを作り、かっこの対応の確かめ、逆ポーランド記法の計算、窓口の順番待ちの模擬に使える
- 空のときに取り出そうとしたらどうなるかを考えて、`Stack`・`Queue` というクラスで操作を限った入れ物を書ける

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
- 教材7 第7回「再帰」
- 教材7 第10回「配列と連結リスト」

## スタックとキューとは

第10回「配列と連結リスト」では、入れ物の形によって、先頭や末尾への出し入れの速さが変わることを見ました。この回では、**出し入れの順番を決めた入れ物**を2つ扱います。

- **スタック**：**後から入れたものを先に出す**（後入れ先出し、LIFO）。積み重ねた本や、重ねたお皿のように、いちばん上に置いて、いちばん上から取ります
- **キュー**：**先に入れたものを先に出す**（先入れ先出し、FIFO）。窓口の順番待ちの行列のように、後ろに並んで、前から呼ばれます

どちらも、「どこに入れて、どこから出すか」を、1か所ずつに決めた入れ物です。決めてしまうと、できることは減りますが、「間違った場所から取り出す」心配が減ります。また、出し入れする端に合った入れ物を選べば、出し入れはどれも O(1) で済みます（どの入れ物が合うかを、この回で見ます）。操作ごとの手間は、第3回「計算量」の書き方で表します。

時間を計る関数を用意します。第10回「配列と連結リスト」と同じ形です。

```python
import time

def measure(func, *args):
    start = time.perf_counter()
    result = func(*args)
    seconds = time.perf_counter() - start     # かかった秒数
    return result, seconds
```

`*args` は、「いくつでも引数を受け取る」書き方で、`measure(関数, 引数)` と書くと、その関数を呼び出して、結果と秒数の組を返します。この回では秒数だけを使うので、`_, seconds = measure(...)` のように受け取ります。`_` は「使わない値」を入れておく変数名の習慣です（`for _ in range(3):` の `_` も同じで、番号を使わずに3回くり返す、という意味です）。

実行時間は、使っている環境（パソコンや Colab の状態）で変わります。この回の秒数は、**およその大きさ**として読んでください。

## スタック：list の append と pop

スタックは、`list` で作れます。**末尾**に `append` で入れ（積む）、**末尾**から `pop` で出す（取る）と、後から入れたものが先に出ます。

```python
stack = []
stack.append("本A")             # 積む
stack.append("本B")
stack.append("本C")
print(stack)

print(stack.pop())              # いちばん上（最後に積んだもの）を取る
print(stack.pop())
print(stack)
```

`本C`、`本B` の順に出て、最後に `['本A']` が残ります。最後に積んだ「本C」が、最初に出ました。

スタックを `list` で作るとき、出し入れを**末尾**で行うのが大事です。第10回「配列と連結リスト」で見たとおり、`list` は末尾の `append` と `pop()` が速く（`append` はならして O(1)、`pop()` は O(1)）、先頭の出し入れは後ろをずらすので O(n) でした。スタックの出し入れは末尾だけなので、`list` がそのまま合います。

```python
def push_pop_many(n):
    stack = []
    for i in range(n):
        stack.append(i)
    while stack:                # 空になるまで（空のリストは「偽」として扱われる）
        stack.pop()

print("個数    積んで全部取る")
for n in [100_000, 200_000, 400_000]:
    _, seconds = measure(push_pop_many, n)
    print(n, round(seconds, 4))
```

手元の実行では、0.003 秒、0.006 秒、0.014 秒ほどで、個数が2倍になると、時間もおよそ2倍になりました（環境で変わります）。1回の出し入れが一定の手間で、それを n 回くり返すので、全体は O(n) です。

空のスタックから `pop()` を呼ぶと、取り出すものが無いので、エラーになります。わざとエラーを出して見てみます。

```python tags=["raises-exception"]
empty = []
empty.pop()
```

`IndexError: pop from empty list`（空のリストからの pop）が出ます。「空のときにどうするか」は、この回の後半の「クラスで包んで、操作を限る」でもう一度考えます。

### やってみよう

`stack.append("本C")` の次の行に `stack.append("本D")` を足して動かしましょう。最初に出てくるのが「本D」に変わります。`print(stack.pop())` の行をもう1つ増やすと、出る順番はどうなるかも確かめてください。

## スタックの使い道1：かっこの対応を確かめる

「`(` を閉じる `)` が、ちゃんと対応しているか」は、スタックで確かめられます。考え方はこうです。

- 開きかっこ（`(`、`[`、`{`）が出てきたら、スタックに積む
- 閉じかっこが出てきたら、スタックの**いちばん上**を取り出して、種類が合っているか見る（いちばん上が、いちばん最近に開いたかっこだからです）
- 最後に、スタックが空になっていれば OK。残っていれば、閉じていないかっこがあります

```python
pairs = {")": "(", "]": "[", "}": "{"}      # 閉じかっこ → 対応する開きかっこ

def is_balanced(text):
    stack = []
    for ch in text:
        if ch in "([{":
            stack.append(ch)                     # 開きかっこは積む
        elif ch in pairs:
            if not stack or stack.pop() != pairs[ch]:
                return False                     # 取るものが無い、または種類が違う
    return not stack                             # 最後に空なら True

for text in ["(1 + 2) * [3 - {4}]", "(1 + 2]", "((1 + 2)", "1 + 2)"]:
    print(text, "→", is_balanced(text))
```

`True`、`False`、`False`、`False` の順に出ます。`"(1 + 2]"` は、`]` が来たときに、いちばん上が `(` で種類が違うので `False`、`"((1 + 2)"` は、最後に `(` が1つ残るので `False`、`"1 + 2)"` は、閉じかっこが来たときにスタックが空なので `False` です。

`if not stack or stack.pop() != pairs[ch]:` の `or` は、左が真なら右を調べない、という動きをします。スタックが空のとき（`not stack` が真）は、右の `stack.pop()` は実行されないので、空のスタックから取り出すエラーにはなりません。`ch in "([{"` は、「文字 `ch` が、文字列 `"([{"` の中にあるか」、`ch in pairs` は、「`ch` が辞書 `pairs` のキーにあるか」を調べます。1 回調べるごとにスタックの出し入れは O(1) なので、文字数を n とすると、全体は O(n) です。

### やってみよう

`for text in [...]:` のリストに、`"{[()]}"` と `"{[(])}"` を足して動かしましょう。前者は `True`、後者は `False` になります。後者は、全体としては、開いた数と閉じた数が同じでも、順番が入れ違っているので、対応していません。

## スタックの使い道2：元に戻す（undo）の履歴

文書を編集するソフトの「元に戻す」（undo）は、スタックそのものです。操作するたびに、直前の状態を積んでおき、「元に戻す」を押したら、いちばん上を取り出して戻します。**最後にやった操作から順に**戻るので、スタックが合います。

```python
text = ""
history = []                         # 直前の状態を積むスタック

for word in ["Hello", ", ", "world"]:
    history.append(text)             # 変える前の状態を積む
    text = text + word
    print("入力：", repr(text))

while history:                       # 「元に戻す」を押し続ける
    text = history.pop()
    print("元に戻す：", repr(text))
```

`repr(text)` は、文字列を引用符つきで見せる関数です（空の文字列が `''` と見えるので、わかりやすくなります）。入力で `'Hello'`、`'Hello, '`、`'Hello, world'` と伸びたあと、元に戻すと `'Hello, '`、`'Hello'`、`''` と、逆の順に縮みます。実際の編集ソフトは、文書の全体ではなく「変えた部分」だけを積むなどの工夫をしますが、「最後から順に戻る」はスタックの動きです。

### やってみよう

`for word in ["Hello", ", ", "world"]:` に `"!"` を足して動かしましょう。入力が1回増えるので、元に戻す回数も1回増えます。

## スタックの使い道3：関数の呼び出し

第7回「再帰」で、関数が自分を呼ぶと、呼び出しが積み重なって、いちばん新しい呼び出しが終わるまで、古い呼び出しは待つことを見ました。待っている呼び出しの記録を、Python は内部で**スタック**として覚えています。呼び出すと積み、`return` で戻ると、いちばん上から取り出して、その続きに戻ります。

第7回「再帰」で見たとおり、この積み重ねの数には上限があり、超えると `RecursionError` になります。1 から n までの合計を、再帰で書いてみます。

```python
import sys

def sum_recursive(n):
    if n == 0:
        return 0
    return n + sum_recursive(n - 1)     # 戻ってきてから n を足す：それまで待つ

print(sys.getrecursionlimit())          # 深さの上限（環境で変わる）
print(sum_recursive(500))
```

上限（Colab では `1000`）と、`125250` が出ます。深さが n に比例するので、n が大きすぎると、上限を超えます。

```python tags=["raises-exception"]
print(sum_recursive(100_000))
```

`RecursionError: maximum recursion depth exceeded` が出ます。

この「待っている呼び出し」を、**自分で作ったスタックに置き換える**と、上限を気にせずに書けます。「あとで足す n」を、スタックに積んでおくやり方です。

```python
def sum_with_stack(n):
    pending = []                         # 足すのを待っている数のスタック
    while n > 0:
        pending.append(n)                # 呼び出しの代わりに、積む
        n -= 1
    total = 0
    while pending:
        total += pending.pop()           # 戻ってくる代わりに、取り出して足す
    return total

print(sum_with_stack(500))
print(sum_with_stack(100_000))
```

`125250` と `5000050000` が出ます。自分で作ったスタックは、`list` なので、数が増えても上限にぶつかりません（メモリーの許す限り、積めます）。再帰のほうが書きやすい問題は多いので、いつも置き換えるわけではありません。深さがデータの大きさに比例して増えそうなときの、1つの逃げ道、と覚えてください。第17回「幅優先探索と深さ優先探索」で扱う深さ優先探索も、再帰の代わりに、自分で作ったスタックで書くことができます。

### やってみよう

`sum_with_stack(100_000)` を `sum_with_stack(1_000_000)` に変えて動かしましょう。上限に関係なく、`500000500000` が出ます。

## スタックの使い道4：逆ポーランド記法の計算

ふつうの式 `(3 + 4) * 2` は、かっこがあります。かっこを使わずに、**演算の記号を、数のあとに書く**書き方が、**逆ポーランド記法**です。同じ式は `3 4 + 2 *` と書きます。

計算のしかたは、スタックだけで済みます。左から順に読んで、

- 数が出てきたら、スタックに積む
- 記号が出てきたら、スタックから**2つ取り出して**計算し、結果を積む

`3 4 + 2 *` なら、3 を積む → 4 を積む → `+` で 4 と 3 を取り出して 7 を積む → 2 を積む → `*` で 2 と 7 を取り出して 14 を積む、で、最後に残った 14 が答えです。

```python
def evaluate_rpn(tokens):
    stack = []
    for token in tokens:
        if token in ("+", "*"):
            right = stack.pop()          # 先に取れるのは、あとから積んだ右の数
            left = stack.pop()
            if token == "+":
                stack.append(left + right)
            else:
                stack.append(left * right)
        else:
            stack.append(int(token))     # 数は積む
    return stack.pop()

print(evaluate_rpn("3 4 + 2 *".split()))
print(evaluate_rpn("1 2 3 * +".split()))
```

`"3 4 + 2 *".split()` は、文字列を空白で区切って、`['3', '4', '+', '2', '*']` というリストにします。結果は、`14` と `7`（`1 + 2 * 3`）です。「右の数を先に取る」のは、足し算とかけ算では結果に影響しませんが、引き算や割り算では大事です（問1で扱います）。

### やってみよう

`evaluate_rpn("1 2 3 * +".split())` の式を、`"1 2 + 3 *".split()` に変えて動かしましょう。`(1 + 2) * 3` に当たるので、`9` が出ます。同じ数と記号でも、並べる順番で、かっこの代わりをしている様子が分かります。

## キュー：deque の append と popleft

キューは、**後ろに入れて、前から出す**入れ物です。`list` で作ろうとすると、「後ろに入れる」は `append` で速いのですが、「前から出す」は `pop(0)` になり、第10回「配列と連結リスト」で見たとおり、残りを毎回ずらすので O(n) です。そこで、**`collections.deque`** の出番です。`append` で右端に入れ、`popleft` で左端から出すと、どちらも O(1) です。

```python
from collections import deque

queue = deque()
queue.append("Aさん")           # 後ろに並ぶ
queue.append("Bさん")
queue.append("Cさん")
print(queue)

print(queue.popleft())          # 前から呼ばれる
print(queue.popleft())
print(queue)
```

`Aさん`、`Bさん` の順に出て、`deque(['Cさん'])` が残ります。先に並んだ人が、先に出ました。

`list.pop(0)` と `deque.popleft()` の差を、実測で確かめます。n 個を入れて、前から全部取り出すまでの時間です（第10回「配列と連結リスト」でも、同じ形で計りました）。

```python
def drain_list(n):
    data = list(range(n))
    while data:
        data.pop(0)                 # 前から取り出す（残りを毎回ずらす）

def drain_deque(n):
    d = deque(range(n))
    while d:
        d.popleft()                 # 前から取り出す

print("個数    list.pop(0)    deque.popleft")
for n in [20_000, 40_000, 80_000]:
    _, t_list = measure(drain_list, n)
    _, t_deque = measure(drain_deque, n)
    print(n, round(t_list, 4), round(t_deque, 4))
```

手元の実行では、次のようになりました（環境で変わります）。

    個数    list.pop(0)    deque.popleft
    20000 0.0221 0.0005
    40000 0.1079 0.001
    80000 0.4459 0.0021


`list.pop(0)` は個数が2倍になるごとに約4倍に、`deque.popleft` は約2倍になっています。キューの「前から出す」には、`deque` を使います。

空の `deque` から `popleft()` を呼ぶと、`list` の `pop()` と同じように、エラーになります（`IndexError: pop from an empty deque`）。

### やってみよう

`queue.append("Cさん")` の次の行に `queue.append("Dさん")` を足して動かしましょう。出る順番は、並んだ順（A、B、C、D）のままです。スタックでは、逆の順に出ていたのと、比べてください。

## 実例：窓口の順番待ちを模擬する

窓口が1つあって、お客さんが次々に来る場面を、コンピューターの中で**模擬**（シミュレーション。実際にやる代わりに、仕組みを真似て動かして調べること）してみます。来た順に並び、窓口が空いたら、いちばん前の人が呼ばれます。まさにキューです。

模擬のルールは、次のとおりです。

- 時間は、1分ずつ進む
- 毎分、40% の確率で1人来て、行列の後ろに並ぶ（来るのは最初の 180 分間だけ）
- 窓口が空いたら、行列の先頭の人を呼ぶ。1人にかかる時間は、1〜3 分のどれかで、同じ確率で決まる（平均 2 分）
- 並んでから呼ばれるまでの**待ち時間**を、人ごとに記録する

乱数は、`random.Random(0)` で、毎回同じになるように固定します。

```python
import random
from collections import deque

def simulate(arrival_prob, windows, seed=0, open_minutes=180):
    rng = random.Random(seed)            # 乱数の種を固定する
    queue = deque()                      # 並んでいる人の「来た時刻」
    busy_until = [0] * windows           # 各窓口が、何分まで使用中か
    waits = []                           # 待ち時間の記録
    t = 0
    while t < open_minutes or queue:     # 閉店後も、行列が空になるまで続ける
        if t < open_minutes and rng.random() < arrival_prob:
            queue.append(t)              # 1人来て、後ろに並ぶ
        for w in range(windows):
            if busy_until[w] <= t and queue:     # 空いた窓口があり、待っている人もいる
                arrived = queue.popleft()        # 先頭の人を呼ぶ
                waits.append(t - arrived)
                busy_until[w] = t + rng.randint(1, 3)
        t += 1
    return waits

waits = simulate(0.4, 1)
print("来た人数：", len(waits))
print("待ち時間の平均：", round(sum(waits) / len(waits), 1), "分")
print("待ち時間の最大：", max(waits), "分")
```

手元の実行では、来た人数は 81 人、待ち時間の平均は 3.6 分、最大は 9 分でした。


呼ばれた時刻から数えるのではなく、**並んだ時刻から呼ばれる時刻まで**を待ち時間にしています。窓口は平均 2 分に1人を終えられ、お客さんは平均 2.5 分に1人（40%）来るので、窓口は、平均すると来る人に追いつけますが、時間の 8 割ほどは誰かの相手をしていて、余裕は大きくありません。そのため、続けて人が来たときなどは行列が伸びて、待ち時間が長くなります。

窓口を2つにすると、どうなるでしょうか。

```python
waits2 = simulate(0.4, 2)
print("窓口2つ  来た人数：", len(waits2),
      "平均：", round(sum(waits2) / len(waits2), 1), "分",
      "最大：", max(waits2), "分")
```

手元の実行では、来た人数 70 人、平均 0.1 分、最大 1 分でした。1つのときの 81 人と人数が違うのは、「人が来るかどうか」と「1人にかかる時間」を、同じ `rng` から順に取り出した乱数で決めているためです。窓口の数が違うと、かかる時間を決めるために乱数を取り出す時刻が変わるので、その後の「来るかどうか」に使われる乱数がずれて、来る人数も変わります。


行列はほとんどできず、待ち時間は大きく減ります。ここで使った `popleft` と `append` は、どちらも O(1) なので、人数が増えても、行列の出し入れが重くなることはありません。

この模擬は、乱数で人の来方を決めているので、種（`seed`）を変えると結果は変わります。1回の模擬の数字だけで「窓口を増やすと待ち時間は1/〇になる」と言い切ることはできません。種を変えて何回か試して、傾向を見るのが安全です。

もっと知りたい人は、教材14「シミュレーション」第7回「行列の待ち時間」で、行列の模擬を、種を変えてたくさん回して、窓口の数や来る人の数で待ち時間がどう変わるかを調べます。

### やってみよう

`simulate(0.4, 1)` を `simulate(0.4, 1, seed=1)` に変えて動かしましょう。人数や待ち時間が、種で変わることが分かります。

## キューの使い道：幅優先探索の予告

キューは、「**見つけた順に処理していく**」場面でよく使われます。たとえば、迷路で、スタート地点に近い場所から順に調べていく **幅優先探索**は、「次に調べる場所」を行列に並べて、先頭から取り出して調べ、そこから行ける新しい場所を後ろに並べます。第17回「幅優先探索と深さ優先探索」で扱います。反対に、「次に調べる場所」を**スタック**に積んで、いちばん新しく見つけたものから調べると、**深さ優先探索**と呼ばれる調べ方になります。同じグラフの探索でも、キューとスタックのどちらを使うかで、調べる順番が変わります。

## クラスで包んで、操作を限る

`list` でスタックを作ると、うっかり `stack.insert(0, x)` のように、先頭に入れる操作もできてしまいます。**使える操作だけを窓口に出した入れ物**を作っておくと、スタックとして使うときに、決まりを破りにくくなります。クラスを使います（クラスは、教材1 第2部 第5回「クラス」で習います。この回では、第10回「配列と連結リスト」で説明した `class`、`__init__` と `self`、ドットでの値の取り出しとメソッドの呼び出しが分かれば足ります）。

ここでは、もう1つ決めておきたいことがあります。**空のときに取り出そうとしたら、どうするか**です。選び方は、主に次の2つです。

- エラーにして、止める（`raise IndexError(...)`。`raise` は、わざとエラーを起こす書き方です）。「空なのに取り出す」のは、使う側の間違いのことが多く、止めたほうが気づけます
- `None` のような「無い」ことを表す値を返す。呼ぶ側が、毎回それを確かめる必要があります

ここでは、1つ目の、エラーにするほうで作ります。取り出す前に調べたい人のために、空かどうかを返す `is_empty` も付けます。

```python
class Stack:
    def __init__(self):
        self._items = []                 # 中身（外からは直接触らない約束で、先頭に _ を付ける）

    def push(self, value):
        self._items.append(value)        # 積む

    def pop(self):
        if not self._items:
            raise IndexError("空のスタックから取り出そうとしました")
        return self._items.pop()         # いちばん上を取る

    def peek(self):
        if not self._items:
            raise IndexError("空のスタックです")
        return self._items[-1]           # 取り出さずに、いちばん上を見るだけ

    def is_empty(self):
        return len(self._items) == 0

    def size(self):
        return len(self._items)


class Queue:
    def __init__(self):
        self._items = deque()            # 中身は deque

    def enqueue(self, value):
        self._items.append(value)        # 後ろに並ぶ

    def dequeue(self):
        if not self._items:
            raise IndexError("空のキューから取り出そうとしました")
        return self._items.popleft()     # 先頭を取る

    def is_empty(self):
        return len(self._items) == 0

    def size(self):
        return len(self._items)
```

`_items` のように、名前の先頭に `_` を付けるのは、「外からは直接触らない」という、Python の約束事です（触れなくなるわけではなく、触らないでほしい、という印です）。`peek` は、取り出さずに、いちばん上（末尾）の値を見るだけの操作で、`self._items[-1]` の `-1` は、「最後の1個」の意味です（教材1 第1部 第4回「リストとタプル」で習いました）。

```python
s = Stack()
s.push(1)
s.push(2)
s.push(3)
print(s.peek(), s.size())               # 見るだけ：個数は変わらない
print(s.pop(), s.pop(), s.pop())        # 3, 2, 1 の順
print(s.is_empty())

q = Queue()
for name in ["Aさん", "Bさん", "Cさん"]:
    q.enqueue(name)
print(q.dequeue(), q.dequeue(), q.size())
```

`3 3`、`3 2 1`、`True`、`Aさん Bさん 1` と出ます。空のスタックから取り出そうとすると、決めたとおり、エラーで止まります。

```python tags=["raises-exception"]
s.pop()                                 # もう空なので、エラーになる
```

`IndexError: 空のスタックから取り出そうとしました` と出ます。取り出す前に、`is_empty()` で確かめるのが、基本の書き方です。

```python
while not q.is_empty():                 # 空でない間、取り出す
    print(q.dequeue())
```

`Cさん` と出て、終わります。エラーを受け止めて続ける書き方（`try` と `except`）もありますが、この回では扱いません。

### やってみよう

`Stack` クラスに、`clear` というメソッド（`self._items = []` とするだけ）を足して、`s.clear()` のあとに `s.is_empty()` が `True` になることを確かめましょう。クラスの中に `def clear(self):` を書き足して、`Stack` のセルを動かし直します。前に作った `s` は、`clear` の無い古い `Stack` のままなので、`s = Stack()` で作り直し、`s.push(1)` で何か積んでから試してください。

## 優先度つきキュー：第14回に任せる

キューは「先に来た順」でしたが、「順番ではなく、**急ぎのものから**先に出したい」場面もあります（救急の受け付けや、締め切りの近い仕事からやる場合など）。これは**優先度つきキュー**と呼ばれ、仕組みも速さも、ふつうのキューとは違います。第14回「ヒープと優先度つきキュー」で扱います。

## 計算量のまとめ

| 操作 | `list` のスタック | `deque` のキュー |
| --- | --- | --- |
| 入れる | `append`：ならして O(1) | `append`：O(1) |
| 出す | `pop()`：O(1) | `popleft()`：O(1) |
| 見るだけ（先頭や上） | `x[-1]`：O(1) | `q[0]`：O(1) |
| 空かどうか | `len(x) == 0`：O(1) | `len(q) == 0`：O(1) |

`list` のキュー（`pop(0)`）は、出すのが O(n) でした。「どの端で入れて、どの端で出すか」が、入れ物を選ぶ決め手です。

## 例題

### 問1（コードを少し変える）

「逆ポーランド記法の計算」の `evaluate_rpn` に、引き算 `-` と割り算 `/` も計算できるようにしてください。`"10 2 -".split()` は `8`、`"20 4 /".split()` は `5.0` になります。次のコードの、`if token in ("+", "*"):` の行と、その下の `if` の部分を書き足します。**先に取り出した数が右、あとに取り出した数が左**であることに、注意してください。

```python
def evaluate_rpn(tokens):
    stack = []
    for token in tokens:
        if token in ("+", "*"):
            right = stack.pop()
            left = stack.pop()
            if token == "+":
                stack.append(left + right)
            else:
                stack.append(left * right)
        else:
            stack.append(int(token))
    return stack.pop()

print(evaluate_rpn("3 4 + 2 *".split()))   # 14（いまはここまで動く）
# 書き足したら、"10 2 -" で 8、"20 4 /" で 5.0 になるか試す
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。逆ポーランド記法の計算で、`10 2 -` の `-` のとき、スタックから取り出した2つの数のどちらが引かれる数になるのかが、混乱します。答えは言わずに、`3 4 +` の例で、取り出す順番を書き出して考えるヒントを 1 つだけください。」

### 問2（コードを少し変える）

窓口の模擬で、**お客さんの来る確率**を 0.4 から 0.3、0.5 に変えて、1つの窓口のときの待ち時間の平均と最大が、どう変わるかを調べてください。先に、「来る確率が 0.5 になったら、待ち時間は〇〇」と予想してから動かします。

```python
for prob in [0.4]:
    waits = simulate(prob, 1)
    print(prob, "平均：", round(sum(waits) / len(waits), 1), "分",
          "最大：", max(waits), "分")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。窓口の順番待ちの模擬で、お客さんの来る確率を上げると待ち時間がどう変わるか、予想が立てられません。答えは言わずに、『1分に来る人の平均』と『1分に終わる人の平均』を比べるヒントを 1 つだけください。」

### 問3（自分で書く）

文字列の中のかっこの**入れ子の深さの最大**を返す関数 `max_depth(text)` を書いてください。たとえば `"(1 + (2 * 3))"` の深さは 2、`"(a)(b)"` は 1、かっこが無ければ 0 です。かっこは `(` と `)` だけを考え、対応は正しいものとします。スタックの大きさの最大を覚えておく、という書き方ができます。手間は何になるでしょうか。

次のような形で書き始めます（これは実行しない見本です。下の空のセルに写してから、続きを書いてください）。

```text
def max_depth(text):
    # ここに書いてみよう
    pass

print(max_depth("(1 + (2 * 3))"))     # 2 と出るはず
print(max_depth("(a)(b)"))            # 1 と出るはず
print(max_depth("abc"))               # 0 と出るはず
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。かっこの入れ子の深さの最大を、スタックを使って求めたいです。答えは言わずに、スタックに積むタイミングと、最大を更新するタイミングについて、ヒントを 1 つだけください。」

### 問4（自分で書く）

7 人が円になって座り、1番の人から数えて、**3 番目の人を1人ずつ外していく**ゲームを作ります（外れた人の次の人から、また数え直します）。外れる順番を、リストで返す関数 `elimination_order(n, k)` を書いてください。`deque` を使い、「先頭から k - 1 人を、後ろに回して、次の1人を外す」を、全員が外れるまでくり返します（最後に残った1人も、最後に外れる人として順番に入れます）。

次のような形で書き始めます（これは実行しない見本です。下の空のセルに写してから、続きを書いてください）。

```text
from collections import deque

def elimination_order(n, k):
    people = deque(range(1, n + 1))    # 1 番から n 番まで
    order = []
    # ここに書いてみよう
    return order

print(elimination_order(7, 3))         # [3, 6, 2, 7, 5, 1, 4] と出るはず
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。deque を使って、先頭の人を後ろに回す動きを、k - 1 回くり返してから、次の1人を外したいです。答えは言わずに、popleft と append の組み合わせで、先頭の人を後ろに回す書き方のヒントを 1 つだけください。」

## この回のポイント

- スタックは「後から入れたものを先に出す」。`list` の `append` と `pop()`（どちらも末尾）で作れて、出し入れは O(1)（`append` はならして O(1)）。かっこの対応、元に戻す（undo）の履歴、関数の呼び出し、逆ポーランド記法の計算に使う
- キューは「先に入れたものを先に出す」。`collections.deque` の `append` と `popleft` で作れて、出し入れは O(1)（`list` の `pop(0)` は O(n) で、個数が増えると遅い）。順番待ちの模擬や、幅優先探索（第17回）に使う
- クラスで包むと、使える操作を限れる。空のときに取り出そうとしたらどうするか（エラーにするか、`None` を返すか）を、先に決めておく

## 解答

### 問1の解答

```python
def evaluate_rpn(tokens):
    stack = []
    for token in tokens:
        if token in ("+", "-", "*", "/"):
            right = stack.pop()          # 先に取るのが右の数
            left = stack.pop()
            if token == "+":
                stack.append(left + right)
            elif token == "-":
                stack.append(left - right)
            elif token == "*":
                stack.append(left * right)
            else:
                stack.append(left / right)
        else:
            stack.append(int(token))
    return stack.pop()

print(evaluate_rpn("10 2 -".split()))
print(evaluate_rpn("20 4 /".split()))
print(evaluate_rpn("3 4 + 2 * 5 -".split()))
```

    8
    5.0
    9

`10 2 -` では、10、2 の順に積むので、最初に取れるのは 2（右）、次が 10（左）で、`left - right` は `10 - 2` です。順番を逆にして `right - left` と書くと、`2 - 10` で `-8` になってしまいます。割り算の `/` は、Python では結果が小数（`5.0`）になります。3つ目は、`(3 + 4) * 2 - 5` に当たり、`9` です。

### 問2の解答

```python
for prob in [0.3, 0.4, 0.5]:
    waits = simulate(prob, 1)
    print(prob, "平均：", round(sum(waits) / len(waits), 1), "分",
          "最大：", max(waits), "分")
```

手元の実行では、次のようになりました。

    0.3 平均： 1.4 分 最大： 5 分
    0.4 平均： 3.6 分 最大： 9 分
    0.5 平均： 12.4 分 最大： 29 分


来る確率が上がるほど、待ち時間は長くなります。1分に来る人の平均が、窓口が1分に終えられる人の平均（約 0.5 人）に近づくと、行列がたまりやすくなります。0.5 では、平均で 1 分に 0.5 人来て、1 分に約 0.5 人しか終えられないので、行列が伸びたままになりやすく、待ち時間は急に長くなります。ただし、乱数で決めているので、結果は種で変わります（種を変えて、何回か試してみてください）。

### 問3の解答

```python
def max_depth(text):
    stack = []
    deepest = 0
    for ch in text:
        if ch == "(":
            stack.append(ch)
            deepest = max(deepest, len(stack))   # 積んだあとの大きさで、最大を更新
        elif ch == ")":
            stack.pop()
    return deepest

print(max_depth("(1 + (2 * 3))"))
print(max_depth("(a)(b)"))
print(max_depth("abc"))
```

    2
    1
    0

開きかっこでスタックに積み、閉じかっこで取り出します。スタックの大きさが、そのときの「入れ子の深さ」なので、積んだあとの大きさの最大を覚えておきます。文字を1回ずつ見て、出し入れは O(1) なので、全体は文字数 n に対して **O(n)** です。（スタックに積む代わりに、深さを数える整数だけで書くこともできます。スタックにしたのは、この回の練習のためです。）

### 問4の解答

```python
from collections import deque

def elimination_order(n, k):
    people = deque(range(1, n + 1))
    order = []
    while people:
        for _ in range(k - 1):
            people.append(people.popleft())      # 先頭の人を、後ろに回す
        order.append(people.popleft())           # k 番目の人を外す
    return order

print(elimination_order(7, 3))
assert elimination_order(7, 3) == [3, 6, 2, 7, 5, 1, 4]
```

    [3, 6, 2, 7, 5, 1, 4]

「先頭の人を後ろに回す」は、`popleft` で取り出して、すぐ `append` で後ろに足す動きです。これを k - 1 回して、次の `popleft` で k 番目の人を外します。1回の出し入れは O(1) で、全体では、n 人を外すのに、1人あたり k 回ほどの出し入れがあるので、**O(n × k)** です。`list` で `pop(0)` を使うと、1回ごとに O(n) かかるので、`deque` のほうが向いています。

次の回：第12回「辞書と集合はなぜ速いか」
