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

# 教材2「Python の使い道」第2回　じゃんけん・おみくじ

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/2_uses/02_janken_omikuji.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 乱数を使ったじゃんけんを関数で作り、勝ち負けを `if` と、剰余（`%`）を使った式の2通りで決められる
- 何回も遊んで勝ち・負け・引き分けを数え、「相手の癖を覚えるコンピューター」と「決まった順に出す人」の勝率をシミュレーションで比べられる
- 重み付きのおみくじと、日付で決まる「今日の運勢」を作り、出る確率を何万回もの試行で確かめてグラフにできる

## 先に済ませておく回

- 教材2 第1回「この教材での AI の使い方」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第12回「グラフ」

## この回で作るもの

教材2 第1回「この教材での AI の使い方」では、`random.choices` を使った小さなおみくじが出てきました。この回は、**乱数を使った遊び**を本格的に作ります。

1. じゃんけん：手を出すと、コンピューターが乱数で手を出し、勝ち負けを返す関数
2. 勝ち負けの決め方を、`if` の並びから、計算1つにまとめる
3. 何回も遊んで数える。相手の癖を覚えるコンピューターを作り、勝率を比べる
4. おみくじ：重み付き、日付で決まる「今日の運勢」、出る確率の確かめ

人が画面に打ち込んで遊ぶ形（`input()`）は、ノートブックを上から止まらずに実行するために、この回の実行セルでは使いません。代わりに、**手と乱数の種を引数にして関数を呼ぶ**形で動かします。打ち込んで遊ぶ書き方は、あとで Markdown の中で見せます。

## じゃんけんの関数

手は数で表します。`0` がグー、`1` がチョキ、`2` がパーです。コンピューターの手は、`random.randint(0, 2)` で選びます（`randint` は、教材1 第1部 第9回「ライブラリを使う」で使いました。両端を含む整数をランダムに返します）。

まず、勝ち負けを `if` と `elif` で決める版です。

```python
import random

HANDS = ["グー", "チョキ", "パー"]   # 番号 0, 1, 2 に対応する手の名前

def janken(my_hand, seed):
    random.seed(seed)                 # 乱数の種を固定する（毎回同じ結果にするため）
    cpu_hand = random.randint(0, 2)   # コンピューターの手
    if my_hand == cpu_hand:
        result = "引き分け"
    elif my_hand == 0 and cpu_hand == 1:   # グー vs チョキ
        result = "勝ち"
    elif my_hand == 1 and cpu_hand == 2:   # チョキ vs パー
        result = "勝ち"
    elif my_hand == 2 and cpu_hand == 0:   # パー vs グー
        result = "勝ち"
    else:
        result = "負け"
    return cpu_hand, result

cpu_hand, result = janken(0, 7)   # グーを出す。乱数の種は 7
print("あなた：", HANDS[0], "  コンピューター：", HANDS[cpu_hand], "  結果：", result)
```

`janken(0, 7)` の `0` は自分の手（グー）、`7` は乱数の種です。関数は、コンピューターの手と結果の2つを返します（`return` に2つ並べると、タプルとして返ります。教材1 第1部 第8回「関数」で見た書き方で、受け取る側の `cpu_hand, result = …` は、教材1 第1部 第4回「リストとタプル」のアンパックです）。`HANDS[cpu_hand]` で、番号から手の名前を取り出しています。

どの手が出るかは、種と Python の版で決まります。種を変えると、コンピューターの手も変わります。

```python
for seed in range(6, 11):   # 種を 6 から 10 まで変えてみる
    cpu_hand, result = janken(0, seed)
    print("種", seed, "：コンピューターは", HANDS[cpu_hand], "→", result)
```

### やってみよう

`janken(0, seed)` の `0` を `1`（チョキ）や `2`（パー）に変えて、動かしましょう。同じ種でも、自分の手によって勝ち負けが変わることを確かめます。

## 勝ち負けの決め方を、もっとすっきり書く

`if` が長くなりました。もっと短く書く方法を2つ見ます。

### 辞書を使う

「グーはチョキに勝つ、チョキはパーに勝つ、パーはグーに勝つ」という決まりは、辞書（教材1 第1部 第5回「辞書と集合」）で書けます。

```python
beats = {0: 1, 1: 2, 2: 0}   # キーの手は、値の手に勝つ

def judge_dict(my_hand, cpu_hand):
    if my_hand == cpu_hand:
        return "引き分け"
    elif beats[my_hand] == cpu_hand:   # 自分の手が、相手の手に勝つなら
        return "勝ち"
    else:
        return "負け"

print(judge_dict(0, 1))   # グー vs チョキ
print(judge_dict(1, 0))   # チョキ vs グー
```

`if` と `elif` と `else` の3つに減りました。ルールがデータ（辞書）に出ているので、ルールを変えたいときも辞書を直すだけで済みます。

### 剰余の式を使う

もう1つ、計算だけで決める方法があります。自分の手の番号から、相手の手の番号を引いて、3 で割った余りを見ます。余りは `%` で求めます。例えば `7 % 3` は `1` です（教材1 第1部 第3回「変数と型」で出てきた演算子です）。

```python
for my_hand in range(3):
    for cpu_hand in range(3):
        print(HANDS[my_hand], "vs", HANDS[cpu_hand], "→ (自分 - 相手) % 3 =", (my_hand - cpu_hand) % 3)
```

グー → チョキ → パー → グーと、3つの手は輪のようにつながっていて、番号の並びでは「自分の次の番号の手」に勝ちます（パー（2）の次は、輪を回ってグー（0）です）。そのため、`(自分 - 相手) % 3` は次のように決まります。上の表で確かめてください。

- `0`：同じ手なので、引き分け
- `2`：自分が勝ち（例：グー（0）とチョキ（1）なら `(0 - 1) % 3 = 2`、パー（2）とグー（0）なら `(2 - 0) % 3 = 2`）
- `1`：自分が負け（例：グー（0）とパー（2）なら `(0 - 2) % 3 = 1`）

Python の `%` は、割られる数（ここでは `自分 - 相手`）が負でも、3 で割った余りを 0、1、2 のどれかで返します（`-1 % 3` は `2`、`-2 % 3` は `1`）。このおかげで、上のように書けます（ほかのプログラミング言語では、負の余りになるものもあります）。余り 0、1、2 の順に「引き分け」「負け」「勝ち」をリストに並べると、余りを番号にして、結果が1行で書けます。

```python
def judge_mod(my_hand, cpu_hand):
    return ["引き分け", "負け", "勝ち"][(my_hand - cpu_hand) % 3]

print(judge_mod(0, 1))
print(judge_mod(1, 0))
```

辞書の版と剰余の版が、同じ答えを出すかを、全部の組み合わせで確かめます。

```python
all_same = True
for my_hand in range(3):
    for cpu_hand in range(3):
        if judge_dict(my_hand, cpu_hand) != judge_mod(my_hand, cpu_hand):
            all_same = False
print("辞書の版と剰余の版は同じ答えか：", all_same)
```

`True` が出れば、同じ答えです。短い式は、読む人が一目では分かりにくいことがあります。**確かめる習慣**が大切です（教材2 第1回「この教材での AI の使い方」で見たように、AI が出した短い書き方も、動かして確かめます）。

### やってみよう

`judge_mod(2, 0)`（パー vs グー）と `judge_mod(2, 1)`（パー vs チョキ）を `print` して、答えを予想と比べましょう。

## 何回も遊んで数える

1 回の勝ち負けは運です。繰り返して数えると、様子が見えてきます。`for` で繰り返し、勝ち・負け・引き分けを辞書で数えます（数え方は、教材1 第1部 第7回「繰り返し」と第5回「辞書と集合」の組み合わせです）。ここでは、自分の手もランダムにします。

```python
random.seed(0)   # 全体の乱数を固定する
tally = {"勝ち": 0, "負け": 0, "引き分け": 0}   # 数える表

for game in range(300):                  # 300回遊ぶ
    my_hand = random.randint(0, 2)       # 自分の手（ランダム）
    cpu_hand = random.randint(0, 2)      # コンピューターの手（ランダム）
    result = judge_mod(my_hand, cpu_hand)
    tally[result] += 1                   # その結果の数を 1 増やす

print(tally)
```

3つはどれも 100 回の前後になるはずです。ぴったりにならないのが、乱数らしいところです。

### やってみよう

回数 `300` を `30` や `30000` に変えましょう。回数が増えると、3つの数が、全体の 3 分の 1 に近づくでしょうか。

## 相手の癖を覚えるコンピューター

ここから、コンピューターに**考え方**を持たせます。人間のじゃんけんには、癖があります。例えば、最初にグーを出しやすい、などです。コンピューターが、相手の**今までの手を数えて、一番多い手に勝つ手を出す**ようにします。

考え方の流れは、次のとおりです。

1. 相手が今まで出した手を、記録（リスト）に残す
2. グー・チョキ・パーの、それぞれの回数を数える
3. 一番多かった手を、次も出すと予想する
4. その手に勝つ手を出す

手 `h` に勝つ手は、`(h + 2) % 3` です。確かめます（`h` がグー（0）なら、パー（2）が勝ちます）。

```python
def winner_against(hand):
    return (hand + 2) % 3   # hand に勝つ手

for hand in range(3):
    print(HANDS[hand], "に勝つのは", HANDS[winner_against(hand)])
```

手を出す人（戦略）を、**関数**として書きます。どの戦略も、「自分の手の記録」と「相手の手の記録」を受け取り、次の手を返す、という同じ形にします。形をそろえると、戦略を取り替えて試しやすくなります。

```python
def play_random(my_history, opp_history):
    # 毎回ランダムに出す
    return random.randint(0, 2)

def play_cycle(my_history, opp_history):
    # グー、チョキ、パー、グー、チョキ、パー、…と順に出す（決まった順番）
    return len(my_history) % 3

def play_biased(my_history, opp_history):
    # グーを出しやすい癖のある人（グー 5：チョキ 3：パー 2 の割合）
    return random.choices([0, 1, 2], weights=[5, 3, 2])[0]

def play_learner(my_history, opp_history):
    # 相手の一番多い手に勝つ手を出す。記録が空のときはランダム
    if len(opp_history) == 0:
        return random.randint(0, 2)
    counts = [opp_history.count(0), opp_history.count(1), opp_history.count(2)]
    most_common = counts.index(max(counts))   # 一番多い手（同数なら番号の小さいほう）
    return winner_against(most_common)
```

`リスト.count(値)` は、値がリストにいくつあるかを数えます（教材2 第1回「この教材での AI の使い方」で見ました）。`リスト.index(値)` は、その値が何番目にあるかを返します。`max(counts)` で一番大きい回数を取り、その番号が、一番多い手の番号になります。`random.choices(...)[0]` の `[0]` は、1 つだけ選んだリスト（要素が1つ）から、その中身を取り出す書き方です。

次に、2人の戦略を `rounds` 回戦わせる関数を作ります。

```python
def match(strategy_a, strategy_b, rounds, seed):
    # a の側から見た、勝ち・負け・引き分けの回数を返す
    random.seed(seed)
    history_a = []   # a の出した手の記録
    history_b = []   # b の出した手の記録
    wins = losses = draws = 0   # 3つの変数を、まとめて 0 にする
    for i in range(rounds):
        hand_a = strategy_a(history_a, history_b)
        hand_b = strategy_b(history_b, history_a)
        result = judge_mod(hand_a, hand_b)
        if result == "勝ち":
            wins += 1
        elif result == "負け":
            losses += 1
        else:
            draws += 1
        history_a.append(hand_a)   # 手を記録に足す
        history_b.append(hand_b)
    return wins, losses, draws
```

関数を、別の関数の引数として渡しています。`match(play_learner, play_random, …)` のように、関数の名前を `()` を付けずに書くと、関数そのものが渡り、受け取った側は `strategy_a(...)` のように、ふつうの関数として呼べます。

ここからの「勝率」は、**勝った回数 ÷ 全部の回数**です。引き分けも、全部の回数に含めています。勝ち・負け・引き分けの割合を足すと 1 になります。まず、癖のある人と、ランダムに出す人を相手に、学習するコンピューターを戦わせます。

```python
rounds = 1000
for name, strategy in [("ランダム", play_random), ("グー多め", play_biased)]:
    wins, losses, draws = match(play_learner, strategy, rounds, 0)
    print("学習 vs", name, "：勝率", wins / rounds, "  負けの割合", losses / rounds, "  引き分けの割合", draws / rounds)
```

`for name, strategy in [...]` は、（名前, 関数）の組を並べたリストを回し、毎回、組をアンパックして `name` と `strategy` に入れています。

この種では、ランダムに出す相手への勝率は 0.327 で、約 3 分の 1 のままです。**ランダムに出す人の手は予想できない**ので、学習しても勝てません（どんな出し方をしても、グー・チョキ・パーを等しい確率で出す相手には、勝つ確率は 3 分の 1 です）。一方、グーが多い癖のある人には、勝率が 0.505 まで上がります。グー 5：チョキ 3：パー 2 なので、相手は 2 回に 1 回グーを出します。学習する側は、すぐにグーが一番多いと分かってパーを出し続けるので、勝率は約 0.5、負け（相手のチョキ）は約 0.3、引き分け（相手のパー）は約 0.2 になります。癖があると、学習するコンピューターが勝ちます。

決まった順番（グー、チョキ、パー、…）で出す人とは、どうなるでしょうか。

```python
wins, losses, draws = match(play_learner, play_cycle, rounds, 0)
print("学習 vs くり返し：勝率", wins / rounds, "  負けの割合", losses / rounds, "  引き分けの割合", draws / rounds)
```

意外なことに、勝ち・負け・引き分けがほぼ 3 分の 1 ずつで、勝てません。グー、チョキ、パーを順に出す人の手は、どの手も**同じ回数**ずつ出ます。数えると、いつも同数か 1 回差なので、`play_learner` は、同数のときに番号の小さいグーを選ぶこともあって、ずっと「次はグー」と予想し、パーを出し続けます。相手はグー、チョキ、パーと順に出すので、勝ち、負け、引き分けが順に繰り返されます。順番の癖ははっきりあるのに、**数えるだけの学習は、順番の癖を見抜けない**のです。順番の癖を見抜くには、「直前の手の次に何が来たか」を覚える、など別の工夫が必要です。

### やってみよう

`play_biased` の重み `[5, 3, 2]` を `[8, 1, 1]`（グーがとても多い）や `[4, 3, 3]`（ほとんど癖がない）に変えて、学習するコンピューターの勝率がどう変わるか見ましょう。

## 打ち込んで遊ぶ書き方（実行しません）

実際に自分で遊ぶには、`input()` で手を打ち込みます。`input()` は、画面に問いを出し、人が打ち込んだ文字を受け取る関数です。ノートブックを上から止まらずに実行する中では使えないので、次は**実行しない例**として見てください。

```text
import random

hands = ["グー", "チョキ", "パー"]
while True:                                   # 終わりと言うまで繰り返す
    text = input("0:グー 1:チョキ 2:パー（やめるときは q）：")
    if text == "q":
        break                                 # 繰り返しを抜ける
    my_hand = int(text)                       # 文字を整数に直す
    cpu_hand = random.randint(0, 2)
    print("コンピューターは", hands[cpu_hand])
    print(["引き分け", "負け", "勝ち"][(my_hand - cpu_hand) % 3])
```

このコードを自分のセルに写して動かすと、打ち込む欄が出ます。`0` や `1` ではなく「グー」などの文字を打ち込めるようにしたり、数以外を打ち込まれても止まらないようにしたり（教材1 第1部 第13回「エラーの読み方と直し方」の `try` と `except` が使えます）、と育てていけます。この回の `janken(my_hand, seed)` のように、**遊ぶ部分を関数にしておく**と、打ち込みの部分は、あとから付けられます。

## おみくじ：重みを付けて選ぶ

おみくじに戻ります。教材2 第1回「この教材での AI の使い方」では、`random.choices` の `weights` で、大吉が出やすいおみくじを見ました。ここでは、本物のおみくじのように、運勢ごとの出る割合を決めます。

```python
fortunes = ["大吉", "中吉", "小吉", "末吉", "凶"]
weights = [10, 30, 35, 15, 10]   # 出る割合（合計が 100 になるようにしました）

random.seed(0)
print(random.choices(fortunes, weights=weights, k=10))   # 10回引く
```

`weights` の合計は 100 になるようにしたので、数をそのまま「％」と読めます（合計が 100 でなくても、割合として扱われます）。

### 今日の運勢：日付で決まるおみくじ

「その日の運勢は、1日のうち、何度引いても同じ」にしたいときは、**日付から乱数の種を作ります**。同じ日なら同じ種で、同じ結果です。日が変わると、種が変わって、結果も変わります。

日付は、教材1 第1部 第9回「ライブラリを使う」で見た `datetime` の `date` で扱います。

```python
from datetime import date

def fortune_of(day):
    seed = day.year * 10000 + day.month * 100 + day.day   # 2026年12月1日 → 20261201
    random.seed(seed)
    return random.choices(fortunes, weights=weights)[0]

print(fortune_of(date(2026, 12, 1)))
print(fortune_of(date(2026, 12, 1)))   # 同じ日なので、同じ結果
print(fortune_of(date(2026, 12, 2)))   # 日が変わると、変わることがある
```

この種では、12月2日もたまたま同じ「中吉」でした。日付が違えば種は必ず違いますが、出る運勢が変わるとは限りません（5種類しかないので、同じものが出ることもよくあります）。

ここでは、日付を `date(2026, 12, 1)` と**決めて**書いています（ノートブックを、いつ動かしても同じ結果にするためです）。**実際の「今日」を使う**ときは、次のようにします。

```text
print(fortune_of(date.today()))   # 動かした日の運勢（日が変わると、結果も変わる）
```

`date.today()` は、動かした日の日付を返します。動かす日によって結果が変わるので、この教材では実行しません。自分のセルで試してみてください。

### やってみよう

`date(2026, 12, 1)` を、自分の誕生日に変えて、今日の運勢のかわりに「誕生日の運勢」を出してみましょう。

## 出る確率を、シミュレーションで確かめる

`weights` で決めたとおりの割合で出るでしょうか。何回も引いて、数えて確かめます。数えるのは、`tally` と同じ辞書です。

```python
def count_fortunes(n, seed):
    random.seed(seed)
    counts = {}
    for name in fortunes:
        counts[name] = 0
    for name in random.choices(fortunes, weights=weights, k=n):   # n回引いて、1つずつ数える
        counts[name] += 1
    return counts

print(count_fortunes(100, 0))
print(count_fortunes(10000, 0))
```

`counts[name] = 0` で、全部の運勢を 0 回から数え始めます。100 回では、割合がかなりずれることがあります（大吉は 10 回のはずが 5 回でした）。10000 回では、決めた割合（10、30、35、15、10）に近くなります。回数を増やしていって、ずれがどう変わるかを見ます。「大吉が出る割合」が、決めた 0.10 からどれだけずれたかです。`abs(…)` は、数の絶対値（マイナスを取った大きさ）を返す関数です。

```python
for n in [10, 100, 1000, 10000, 100000, 1000000]:
    counts = count_fortunes(n, 0)
    ratio = counts["大吉"] / n   # 大吉が出た割合
    print(n, "回：大吉の割合", round(ratio, 4), "  ずれ", round(abs(ratio - 0.10), 4))
```

回数が増えるほど、ずれが小さくなる傾向が見えます（種によっては、途中で逆になることもあります）。これは**大数の法則**と呼ばれる性質の表れです。「試す回数を増やすと、出る割合が、本来の確率に近くなっていく」という性質で、回数が少ないうちの割合は大きくずれることがありますが、回数を増やすほど、大きなずれは起きにくくなります。ぴったり一致することが保証されるわけではありません。回数の少ないうちに、運が良い・悪いと感じても、確率が変わったわけではありません。

### グラフで見る

決めた割合と、10000 回引いた結果を、棒グラフで並べます。日本語を表示するための準備は、教材1 第1部 第12回「グラフ」と同じです（先に済ませておく回に入れています）。

```python
!pip install matplotlib-fontja
```

```python
import matplotlib.pyplot as plt
import matplotlib_fontja

n = 10000
counts = count_fortunes(n, 0)
theory = [w / 100 for w in weights]                 # 決めた割合（％を 0 から 1 の数に直す）
observed = [counts[name] / n for name in fortunes]  # 引いた結果の割合

xs = range(len(fortunes))   # 棒を並べる位置 0, 1, 2, ...
plt.bar([x - 0.2 for x in xs], theory, width=0.4, label="決めた割合")
plt.bar([x + 0.2 for x in xs], observed, width=0.4, label="10000回引いた結果")
plt.xticks(xs, fortunes)    # 位置に、運勢の名前を付ける
plt.ylabel("割合")
plt.title("おみくじの出る割合")
plt.legend()
plt.show()
```

`[w / 100 for w in weights]` は、`weights` の要素を1つずつ `w` に入れて `w / 100` を計算し、結果を並べたリストを作る書き方です（リスト内包表記といい、教材1 第1部 第7回「繰り返し」で習いました。教材1 第1部 第9回「ライブラリを使う」の `[… for _ in range(10)]` も同じ形です。`for` で空のリストに `append` していくのと同じ結果になります）。`[x - 0.2 for x in xs]` も同じ書き方で、棒の位置を左に 0.2 ずらしたリストです。`plt.bar` を 2 回呼んで、2 組の棒を、少しずらして並べています。`plt.bar` の `width` は棒の幅、`label` は凡例（`plt.legend()` で出る説明）の文字です。`plt.xticks(位置, 名前)` で、横軸の目盛りに運勢の名前を付けます。2 組の棒は、ほとんど同じ高さになるはずです。

### やってみよう

`n = 10000` を `n = 100` に変えて、もう一度描きましょう。2 組の棒がどれくらいずれるか、見ます。

## 実例：3つの戦略の総当たり戦

じゃんけんの戦略を、3つ戦わせます。

- 「くり返し」：グー、チョキ、パーの順に出す
- 「グー多め」：グー 5：チョキ 3：パー 2 の割合で出す
- 「学習」：相手の一番多い手に勝つ手を出す

どの組み合わせも、1000 回ずつ戦わせて、勝率を表にします。`for` の中に `for` を入れて、全部の組み合わせを回します。

```python
strategies = [("くり返し", play_cycle), ("グー多め", play_biased), ("学習", play_learner)]
rounds = 1000

print("行の戦略から見た勝率（列の戦略と戦った結果。引き分けも回数に含む）")
print("          ", end="")
for name_b, strategy_b in strategies:
    print(name_b.ljust(8), end="")   # 列の見出し
print()

for name_a, strategy_a in strategies:
    print(name_a.ljust(8), end="  ")
    for name_b, strategy_b in strategies:
        wins, losses, draws = match(strategy_a, strategy_b, rounds, 0)
        print(str(round(wins / rounds, 2)).ljust(8), end="")
    print()
```

`end=""` は、`print` の最後に改行を付けない指定で、同じ行に続けて表示できます。`ljust(8)` は、文字列を 8 文字の幅に左詰めします（表の形をそろえるためです）。

読み方のヒントは、次のとおりです。

- 「学習」は、「グー多め」には、勝率が約 0.5 まで上がります。相手の癖を数えて、そこを突くからです
- 「くり返し」と「学習」は、互角（勝ち・負け・引き分けが 3 分の 1 ずつ）です。数えるだけでは、順番の癖が見抜けません
- 「グー多め」は、相手を見ずに手を出していて、この 3 つの相手には、どれも勝率が 0.3 前後です
- 「くり返し」どうしは、勝率が 0.0 です。同じ順番で出し合うので毎回同じ手になり、**全部引き分け**になるからです
- 「学習」どうしも、この種では勝率が 0.0（全部引き分け）です。これは、最初の1回（記録が空なのでランダム）で、たまたま2人が同じ手を出したためです。そのあとは、2人とも同じ記録を見て同じ計算をするので、ずっと同じ手になります。`match` の種を `1` に変えると、最初の手が違い、引き分けは無くなって、勝ち負けがつきます

**どんな相手にも勝てる戦略は、ここにはありません**。相手の癖に合う戦略だけが、勝てます。そして、ランダムに出す相手には、どんな戦略でも勝率は約 3 分の 1 にしかなりません（「学習」で確かめたとおりです）。

## 例題

### 問1（コードを少し変える）

次のコードは、自分がパーを出したときの結果を、種 `6` から `10` まで見ます。パーのかわりに、チョキを出すように変えて、動かしてください。

```python
for seed in range(6, 11):
    cpu_hand, result = janken(2, seed)
    print("種", seed, "：コンピューターは", HANDS[cpu_hand], "→", result)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。じゃんけんの関数 janken(my_hand, seed) で、自分の手を番号で渡しています。チョキは何番か、答えは言わずに、見つけ方のヒントを 1 つだけください。」

### 問2（コードを少し変える）

`janken` の勝ち負けの決め方を、`judge_mod` を使って、短く書き直した関数 `janken2(my_hand, seed)` を作ってください。`janken(0, 7)` と `janken2(0, 7)` が同じ答えになることも確かめます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。乱数でコンピューターの手を決めたあと、別の関数 judge_mod(my_hand, cpu_hand) で勝ち負けを決める形に直したいです。答えは言わずに、手順のヒントを 1 つだけください。」

### 問3（自分で書く）

「パーばかり出す人」の戦略 `play_paper(my_history, opp_history)` を書き、`match` で「学習」と 1000 回戦わせて、学習する側の勝率を `print` してください。どうなると思うか、先に予想してから動かします。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。毎回パー（2）を返す関数を作り、match 関数で戦わせたいです。答えは言わずに、関数の形のヒントを 1 つだけください。」

### 問4（自分で書く）

「学習」は、最初の手から全部を数えます。そこで、人の好みが途中で変わると、対応が遅れます。**最近の 10 手だけを数える**学習 `play_recent_learner(my_history, opp_history)` を書いてください（`opp_history[-10:]` で、最後の 10 個を取り出せます）。次に、好みが途中で変わる人 `play_switcher` を用意します。最初の 500 手は、グーが多く（グー 5：チョキ 3：パー 2）、そのあとはパーが多く（グー 2：チョキ 3：パー 5）なります。「学習」と「最近 10 手の学習」のどちらが、`play_switcher` に強いか、1000 回ずつ戦わせて比べてください。

```python
def play_switcher(my_history, opp_history):
    # 前半（最初の500手）はグー多め、後半はパー多め
    if len(my_history) < 500:
        return random.choices([0, 1, 2], weights=[5, 3, 2])[0]
    return random.choices([0, 1, 2], weights=[2, 3, 5])[0]
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。リストの最後の 10 個だけを取り出して、その中の 0 と 1 と 2 の個数を数えたいです。答えは言わずに、使う書き方のヒントを 1 つだけください。」

## この回のポイント

- じゃんけんの勝ち負けは、`if` を並べても、辞書でも、`(自分 - 相手) % 3` でも書ける。短い書き方は、全部の組み合わせで、元の書き方と同じ答えになるか確かめる
- 戦略を「記録を受け取って手を返す関数」の形にそろえると、取り替えて何回も戦わせ、勝率を比べられる。数えるだけの学習は、癖のある相手には強く、ランダムや順番の癖には弱い
- 重み付きのおみくじは、`random.choices` の `weights` で作れる。日付から種を作ると、その日は同じ結果になる。何千回も引くと、出る割合は決めた確率に近づく（大数の法則）

## 解答

### 問1の解答

```python
for seed in range(6, 11):
    cpu_hand, result = janken(1, seed)   # チョキは 1
    print("種", seed, "：コンピューターは", HANDS[cpu_hand], "→", result)
```

`HANDS` の並び（グー、チョキ、パー）で、チョキは `1` 番です。出る手は、乱数の種で決まるので、パーのときと同じ種なら、コンピューターの手は同じです。自分の手を変えると、勝ち負けだけが変わります。

### 問2の解答

```python
def janken2(my_hand, seed):
    random.seed(seed)
    cpu_hand = random.randint(0, 2)
    return cpu_hand, judge_mod(my_hand, cpu_hand)

print(janken(0, 7))
print(janken2(0, 7))
print(janken(0, 7) == janken2(0, 7))   # True
```

`janken` の `if` の並びを、`judge_mod` の1行に置き換えただけなので、同じ答えになります。乱数を使う順番（`seed`、次に `randint`）を変えないことが大切です。変えると、同じ種でも別の手が出ます。

### 問3の解答

```python
def play_paper(my_history, opp_history):
    return 2   # いつもパー

wins, losses, draws = match(play_learner, play_paper, 1000, 0)
print("学習する側の勝率：", wins / 1000)
```

学習する側は、最初の1回（記録が空なのでランダム）を除いて、相手の一番多い手がパーだと分かり、チョキを出し続けます。勝率は、ほぼ 1 になります（この種では、最初の1回もたまたま勝って、1.0 でした）。癖が強いほど、学習は強いです。

### 問4の解答

```python
def play_recent_learner(my_history, opp_history):
    recent = opp_history[-10:]   # 最近の10手（10手に満たなければ、あるだけ）
    if len(recent) == 0:
        return random.randint(0, 2)
    counts = [recent.count(0), recent.count(1), recent.count(2)]
    return winner_against(counts.index(max(counts)))

for name, strategy in [("学習（全部）", play_learner), ("学習（最近10手）", play_recent_learner)]:
    wins, losses, draws = match(strategy, play_switcher, 1000, 0)
    print(name, "：勝率", wins / 1000)
```

この種では、全部を数える「学習」が 0.342、最近の 10 手を数える学習が 0.427 で、最近の 10 手の側が勝っています。全部を数える「学習」は、前半に積み上がったグーの記録（約 250 回）が残っているので、後半に相手がパー多めに変わっても、パーの数がグーに追いつくのは 1000 手の終わりごろ（グーもパーも約 350 回）なので、ほとんどの間パーを出し続けます。後半の相手はパーが多いので、勝率は前半の約 0.5 から約 0.2 に落ちます。最近の 10 手だけを数える学習は、すぐに切り替えられる反面、10 手だけでは偶然に左右されやすい、という弱点もあります（実際、好みが変わらない「グー多め」が相手なら、全部を数える「学習」のほうが勝率が高くなります）。1 回の結果だけで決めないように、種を変えて比べてみます。

```python
for seed in range(3):
    a = match(play_learner, play_switcher, 1000, seed)[0]
    b = match(play_recent_learner, play_switcher, 1000, seed)[0]
    print("種", seed, "：学習（全部）の勝ち", a, "  学習（最近10手）の勝ち", b)
```

3つの種のどれでも、最近の 10 手を数える側が勝っていて、この相手（途中で好みが変わる人）には、最近の手を重く見るほうが強そうだと分かります。ただし、どちらが強いかは、相手の癖の強さや、切り替わる時期で変わります。

次の回：第3回「三目並べ」
