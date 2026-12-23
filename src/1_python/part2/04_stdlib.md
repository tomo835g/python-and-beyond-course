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

# 教材1「Python」第2部 第4回　便利な標準ライブラリ

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/1_python/part2/04_stdlib.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 標準ライブラリとは何かが分かり、使いたいことが出てきたときに、ドキュメント・`help()`・AI で調べられる
- `collections`（数える・まとめる）、`itertools`（組み合わせを作る）、`random`（くじ引き）を使って、身近な作業を短いコードで書く
- `statistics` や `math` で計算し、NumPy の結果と比べる。`time.perf_counter` で、コードにかかる時間を測る

## 先に済ませておく回

- 第1部 第3回「変数と型」
- 第1部 第4回「リストとタプル」
- 第1部 第5回「辞書と集合」
- 第1部 第7回「繰り返し」
- 第1部 第8回「関数」
- 第1部 第9回「ライブラリを使う」（`import`、`random`、`statistics` の最初の使い方）
- 第1部 第10回「NumPy」（NumPy と乱数や標準偏差を比べるところと、例題の問3で使います）

第2部は、興味のある回だけを読む作りです。この回も、第1部だけを済ませていれば、単独で読めます。なお、標準ライブラリのうち、`re`（正規表現）は第2部 第1回「文字列の処理と正規表現」、`datetime`（日付と時刻）は第2部 第2回「日付と時刻」、`csv`・`json`・`pathlib`（ファイルの読み書き）は第2部 第3回「ファイルの読み書き」で扱っています。この回では、それ以外の、よく使う部品を選んで紹介します。

## 標準ライブラリとは

Python には、インストールしたその時点で、使える部品の集まりが付いてきます。これを**標準ライブラリ**といいます。`import` するだけで使えて、あとから `pip install` する必要はありません（第1部 第9回「ライブラリを使う」で、`math` や `random` を使いました）。NumPy や pandas のように、あとから入れるライブラリは**外部ライブラリ**といいます（Colab には、よく使うものが最初から入っています）。

標準ライブラリは、とても数が多いです。全部を覚える必要はありません。「こういうものがありそう」と知っておいて、必要になったときに調べれば十分です。この回では、その「ありそう」を増やすことが目的です。

### 調べ方

調べ方は、第1部 第9回で見た 3 つが基本です。

- **公式ドキュメント**：「Python collections」のように検索すると、Python の公式ドキュメントが出ます（日本語版もあります）。一番詳しく、例も載っています
- **`help()`**：Python の中から、説明を読めます
- **AI に聞く**：「Python で、リストの中の同じ単語が何回出るかを数える標準ライブラリはありますか」のように、**やりたいこと**を日本語で聞くと、使えそうな部品を教えてくれます

特に 3 つ目が強力です。関数の名前を知らなくても、やりたいことを言葉で伝えれば、部品の名前にたどり着けます。ただし、AI の答えには、間違いや古い書き方が混ざることがあるので、教えてもらったコードは、必ず自分で動かして確かめてください（第1部 第14回「AI を先生として使いこなす」）。

`help()` を使ってみましょう。出力が長いので、ここでは説明の最初の一部だけを表示します。

```python
import collections

text = collections.Counter.__doc__
print(" ".join(text.split()[:6]))     # 最初の 6 語だけ
```

`help(collections.Counter)` と書けば、説明の全体が読めます。上のセルでは、説明の文章（`__doc__`）の最初の 6 語だけを取り出しました（`split` と `join` は、この回の後のほうで説明します。今は「最初の 6 語を取り出している」と読めれば十分です）。結果は `Dict subclass for counting hashable items.` と出ます（「数えるための、辞書の仲間」という意味です）。英語ですが、ブラウザの翻訳や AI に訳してもらえば読めます。

### やってみよう

`help(collections.namedtuple)` を実行して、どんな説明が出るかを眺めてみましょう（全部読まなくてかまいません）。

## collections：数える、まとめる

`collections` は、リストや辞書の「ちょっと便利な版」を集めた標準ライブラリです。

### Counter：数える

文章の中に、同じ単語が何回出るかを数える場面を考えます。第1部 第5回「辞書と集合」と第7回「繰り返し」で見た方法だと、数を入れる辞書を用意して、`for` で 1 つずつ `+= 1` していく書き方になります（まだ無いキーにも対応するには、`.get(キー, 0)` などの工夫も要ります）。`Counter` を使うと、1 行で済みます。

```python
from collections import Counter

text = "the cat sat on the mat the cat ran"
words = text.split()            # 空白で区切って、単語のリストにする
counts = Counter(words)
print(counts)
```

`text.split()` は、文字列を空白で区切って、リストにする、文字列のメソッドです（メソッドは、第1部 第4回「リストとタプル」の `append` と同じ、`値.名前(…)` の形の命令です）。`Counter(リスト)` は、リストの中身を数えて、`{値: 出た回数}` の形の、辞書の仲間を作ります。出た回数の多い順に並んで表示されます。

多い順に上から何個かだけ欲しいときは、`most_common` を使います。

```python
print(counts.most_common(2))     # 多い順に、上位 2 つ
print(counts["cat"])             # cat は 2 回
print(counts["dog"])             # 出てこない値は、エラーではなく 0
```

`most_common(2)` は、`(値, 回数)` の組（第1部 第4回「リストとタプル」のタプル）のリストを返します。`counts["dog"]` のように、出てこない値を指定しても、辞書のように `KeyError` にはならず、`0` になります。数えるときに、「まだ 1 回も出ていない」を、特別扱いしなくてよいのが楽です。

文字列を渡せば、1 文字ずつ数えます。

```python
print(Counter("mississippi"))
```

### やってみよう

`"mississippi"` を、`"banana"` に変えて、実行してみましょう。`a`、`n`、`b` が何回ずつ出るかを、自分で数えた結果と比べてください。

### defaultdict：最初の値を自動で作る辞書

「趣味ごとに、人の名前をまとめる」のように、辞書の値をリストにして、足していく場面があります。ふつうの辞書だと、「そのキーがまだ無ければ、空のリストを作る」という判断が必要です。

```python
hobbies = [("青木", "読書"), ("伊藤", "料理"), ("上田", "読書"), ("江口", "料理"), ("岡本", "旅行")]

by_hobby = {}
for name, hobby in hobbies:
    if hobby not in by_hobby:          # まだ無ければ、空のリストを作る
        by_hobby[hobby] = []
    by_hobby[hobby].append(name)

print(by_hobby)
```

これを、`defaultdict` で書き直します。

```python
from collections import defaultdict

by_hobby = defaultdict(list)           # 無いキーは、list() つまり空のリストで始める
for name, hobby in hobbies:
    by_hobby[hobby].append(name)

print(dict(by_hobby))
```

`defaultdict(list)` は、「まだ無いキーを使おうとしたら、`list()`（空のリスト）を自動で作って入れる」辞書です。`if` の判断が要らなくなりました。`list` の代わりに `int` を渡すと、最初の値が `0` になるので、数え上げにも使えます。最後の `dict(...)` は、ふつうの辞書に直しているだけで、見た目を整えるためのものです。

### namedtuple：名前の付いたタプル

第1部 第4回「リストとタプル」で見たタプルは、`("青木", 80)` のように、何番目が何を表すのかが、見ただけでは分かりにくいことがあります。`namedtuple` を使うと、各位置に名前を付けられます。

```python
from collections import namedtuple

Student = namedtuple("Student", ["name", "score"])     # 「Student という型」を作る
s = Student("青木", 80)

print(s)
print(s.name, s.score)       # 名前で取り出せる
print(s[1])                  # 番号でも取り出せる（ふつうのタプルと同じ）
```

`namedtuple("Student", ["name", "score"])` で、`name` と `score` の 2 つの部分を持つ型を作りました。`s.name` のように、`.名前` で取り出せます。中身はタプルなので、あとから書き換えることはできません。値の入れ物に名前を付けたいが、本格的な作り方（クラス）は大げさだ、というときに便利です。クラスは、第2部 第5回「クラス」で扱います。

## itertools：組み合わせを作る

`itertools` は、「繰り返し」を便利にする部品の集まりです。ここでは、組み合わせや並び方を作るものを中心に見ます。`itertools` の多くの関数は、結果を一度に全部作るのではなく、**必要なときに 1 つずつ取り出す入れ物**（イテレータ。第2部 第7回「イテレータとジェネレータ（for の裏側と内包表記）」で詳しく扱います）を返します。中身を見るには、`list(…)` で包んでリストにします。

### product：すべての組み合わせ

```python
import itertools as it

sizes = ["S", "M"]
colors = ["赤", "青", "白"]

print(list(it.product(sizes, colors)))
```

`it.product(A, B)` は、A から 1 つ、B から 1 つを選ぶ、すべての組み合わせを作ります（2 × 3 = 6 通り）。`for` を 2 重に重ねたのと同じ結果が、1 行で書けます。`repeat=` を使うと、同じ材料を何回か使えます。

```python
patterns = list(it.product("01", repeat=3))     # 0 と 1 を、3 つ並べる
print(len(patterns))
print(patterns[:3])
```

`"01"` は、文字列も 1 文字ずつの並びとして使えるので、`"0"` と `"1"` の 2 つの材料になります。2 × 2 × 2 で 8 通りです。コインを 3 回投げたときの、表裏の出方（表を 1、裏を 0 として）をすべて挙げた形になっています。

### combinations と permutations

```python
members = ["A", "B", "C", "D"]

print(list(it.combinations(members, 2)))     # 2 人を選ぶ（順番は区別しない）
print(list(it.permutations(members[:3], 2))) # 3 人から 2 人を選んで並べる（順番を区別する）
```

- `combinations(材料, k)`：k 個を選ぶ。**順番は区別しない**（`A, B` と `B, A` は同じ）。総当たり戦の対戦表に使えます。4 チームなら 6 試合
- `permutations(材料, k)`：k 個を選んで並べる。**順番を区別する**（`A, B` と `B, A` は別）。発表の順番を決めるときなどに使えます

材料が多いと、数は一気に増えます。たとえば 10 人の並べ方は 3628800 通りです。`list(…)` で全部をリストにすると、パソコンのメモリを使い切ることがあります。材料を増やす前に、数の見当を付けてください（数だけを知りたいときは、`math.comb` や `math.factorial` で計算できます。後で出てきます）。

### accumulate と groupby：少しだけ

`accumulate` は、**途中までの合計**を、順に出します。

```python
daily = [3, 1, 4, 1, 5]            # 毎日の売れた個数
print(list(it.accumulate(daily)))  # 累積（ここまでの合計）
```

`3`、`3+1`、`3+1+4`、…と足していった結果が出ます。pandas では `cumsum`、NumPy では `np.cumsum` が同じ働きです。

`groupby` は、**隣り合った**同じ値のものをまとめます。まとめる基準は、`key=` で指定します。

```python
words = ["to", "be", "cat", "dog", "bird"]

for length, group in it.groupby(words, key=len):     # 文字数が同じものが続く間、1 つの組にする
    print(length, list(group))
```

`key=len` は、「各単語の長さを基準にする」という意味です（`len` に丸括弧を付けずに、関数そのものを渡す書き方は、第1部 第8回「関数」の `max(words, key=len)` で見ました）。上の例は、たまたま短い順に並んでいたので、きれいにまとまりました。

注意点は、「隣り合っている間だけ」まとまることです。基準が同じでも離れていると、別の組になります。並び順を変えて試します。

```python
words2 = ["cat", "to", "dog", "be", "bird"]     # 長さがばらばらの順

for length, group in it.groupby(words2, key=len):
    print(length, list(group))

print("--- 先に並べ替えると ---")
for length, group in it.groupby(sorted(words2, key=len), key=len):
    print(length, list(group))
```

並べ替えないと、`3 ['cat']`、`2 ['to']`、`3 ['dog']`、…のように、同じ長さでもばらばらの組になります。`sorted(…, key=len)` で、先に同じ基準で並べ替えておくと、`2 ['to', 'be']`、`3 ['cat', 'dog']`、`4 ['bird']` とまとまります。`groupby` は、**使う前に同じ基準で並べ替えておく**のが決まった使い方です（表の集計は、pandas の `groupby` のほうが楽で、並べ替えも要りません）。

### やってみよう

`members` を 5 人（`"A"`〜`"E"`）に増やして、`combinations(members, 2)` の数を、`len(list(…))` で数えてみましょう（10 になります）。

## random：くじ引きと乱数

`random` は、第1部 第9回「ライブラリを使う」で、`randint`、`seed`、`choice`、`shuffle`、`sample` の使い方を見ました。ここでは、それを整理して、実際のくじ引きに使える形にします。

```python
import random

names = ["青木", "伊藤", "上田", "江口", "岡本"]

random.seed(0)                       # 乱数の出方を固定する（毎回同じ結果になる）
print(random.choice(names))          # 1 人を選ぶ
print(random.sample(names, 2))       # 重複なしで 2 人を選ぶ
```

使い分けは、次のとおりです。

- `random.choice(リスト)`：1 つ選ぶ。何回か呼ぶと、同じものが何回も選ばれることがある
- `random.sample(リスト, k)`：**重複なしで** k 個を選ぶ。元のリストは変わらない
- `random.shuffle(リスト)`：リスト自体を、ランダムな順番に並べ替える（元のリストが変わる）
- `random.choices(リスト, weights=…, k=…)`：**重複あり**で k 個選ぶ。`weights` で、選ばれやすさに差を付けられる（名前が `choice` に `s` が付いただけで、紛らわしいので注意）
- `random.random()`：0 以上 1 未満の、小数の乱数。`random.uniform(a, b)` は、a から b までの範囲の小数

「元のリストを変えたくない」ときは、`random.sample(names, len(names))`（全員を重複なしで選ぶ、つまり並べ替え）か、コピー（`names.copy()`）してから `shuffle` します。

```python
random.seed(0)
print(random.choices(["当たり", "はずれ"], weights=[1, 9], k=10))   # 当たりが出る確率は 1/10
```

この seed では、10 回とも `はずれ` でした。1/10 の確率でも、10 回引いて 1 回も当たらないことは珍しくありません（0.9 を 10 回かけて、約 35% の確率で起きます）。

### seed を固定すること

`random.seed(0)` を実行すると、その後の乱数の並びが決まります。同じ `seed` からは、同じ並びが出ます。

```python
random.seed(42)
print([random.randint(1, 6) for _ in range(5)])

random.seed(42)
print([random.randint(1, 6) for _ in range(5)])     # seed を戻したので、同じ並びになる
```

くじ引きの本番では、毎回結果が変わってほしいので、`seed` は固定しません。この教材では、本文の結果と、動かしたときの結果をそろえるために固定しています。

ただし、同じ seed で同じ結果になるのは、同じバージョンの Python（NumPy なら同じバージョンの NumPy）で動かしたときです。`randint`、`choice`、`shuffle` などの作り方は、バージョンが変わると変わることがあると、公式ドキュメントにも書かれています。この回に書いた乱数の結果は、Python 3.14 と NumPy 2.5 で確かめたものです。Colab のバージョンによっては、違う結果が出ることがあります。

### NumPy の乱数との違い

第1部 第10回「NumPy」では、`np.random.default_rng(0)` で、乱数を作る道具（`rng`）を作りました。`random` との違いを、並べて見ます。

```python
import numpy as np

random.seed(0)
rng = np.random.default_rng(0)

print(random.randint(1, 6))                  # 6 を含む
print(rng.integers(1, 7, size=3))            # 7 を含まない。3 個まとめて作る
print(rng.choice(["a", "b", "c"], 2, replace=False))   # random.sample に当たる
```

| | `random`（標準ライブラリ） | NumPy の `rng` |
|---|---|---|
| 準備 | `random.seed(0)` で、全体の状態を固定 | `rng = np.random.default_rng(0)` で、道具を作る |
| サイコロ | `random.randint(1, 6)`（6 を**含む**） | `rng.integers(1, 7)`（7 を**含まない**） |
| 重複なしで選ぶ | `random.sample(x, k)` | `rng.choice(x, k, replace=False)` |
| まとめて作る | 1 つずつ（`[… for _ in range(n)]`） | `size=n` で一度に配列（`np.ndarray`）で作る |

**同じ種でも、同じ数が出るとは限りません**。2 つは、別の仕組みで乱数を作っているからです。上のセルでも、`random.seed(0)` と `default_rng(0)` で、出た数は別でした。少しの個数なら `random`、大量の乱数を作って計算するなら NumPy、と使い分けます。

### やってみよう

`random` の最初のセル（`names` を作ったセル）の `random.seed(0)` を `random.seed(1)` に変えて、`random.sample(names, 2)` の結果を見てみましょう。選ばれる 2 人が変わります（たまたま 1 人が重なることもあります）。`random.seed(0)` に戻すと、元と同じ 2 人が出ることも確かめてください。

## statistics と math：計算の部品

### statistics：平均・中央値・ばらつき

`statistics` の `mean`、`median`、`stdev` は、第1部 第9回「ライブラリを使う」で見ました。NumPy と答えを比べながら、もう少し見ます。

```python
import statistics as st

x = [2, 4, 4, 4, 5, 5, 7, 9]

print(st.mean(x))       # 平均
print(st.median(x))     # 中央値
print(st.mode(x))       # 最頻値（一番多く出る値）
print(st.stdev(x))      # 標準偏差（標本）
print(st.pstdev(x))     # 標準偏差（母集団）
print(np.std(x))        # NumPy の標準偏差
```

平均は `5`、中央値は `4.5`、最頻値は `4` です。注目するのは、標準偏差の値です。`st.stdev(x)` は `2.138…`、`st.pstdev(x)` と `np.std(x)` は `2.0` と、値が違います。

これは、ばらつきを計算するときの、割り算の仕方が違うためです。

- データが、「調べたい全体の一部（標本）」のとき：`n - 1` で割る。`st.stdev`
- データが、「全体そのもの（母集団）」のとき：`n` で割る。`st.pstdev`
- NumPy の `np.std` は、初期設定が `n` で割る方（`st.pstdev` と同じ）。`n - 1` で割りたいときは、`ddof=1` を付ける

```python
print(np.std(x, ddof=1))    # st.stdev(x) と同じ値になる
```

ライブラリによって初期設定が違うので、**どちらで割っているか**は、ライブラリを変えたときに、結果が食い違う原因になります。pandas の `std` は、`stdev` と同じ `n - 1` 側が初期設定です。

では、`statistics` を使う意味はどこにあるのでしょうか。NumPy や pandas のほうが、大量のデータで速く、機能も多いです。一方、`statistics` は、標準ライブラリなので、**追加のインストールなしで使える**（NumPy が入っていない環境でも動く）ので、数個のデータの平均を出したい、小さなスクリプトなどに向いています。

### math：数学の関数

```python
import math

print(math.sqrt(2))               # 平方根
print(math.pi)                    # 円周率
print(math.ceil(2.1), math.floor(-2.1))   # 切り上げ、切り捨て
print(math.gcd(12, 18))           # 最大公約数
print(math.factorial(5))          # 5 の階乗（5 × 4 × 3 × 2 × 1）
print(math.comb(5, 2))            # 5 個から 2 個を選ぶ組み合わせの数
```

結果は、順に `1.4142135623730951`、`3.141592653589793`、`3 -3`、`6`、`120`、`10` です。`math.comb(5, 2)` は、先ほどの `combinations` で数えた総数と同じ考え方で、`len(list(it.combinations(range(5), 2)))` と同じ `10` になります。大きな数は、`math.comb` で数だけ計算するほうが、速くて安全です。

コンピュータの小数の計算には、小さな誤差が付きものです（小数を 2 進数で表すため、`0.1` のような数も、ぴったりには表せません）。「ほぼ等しいか」を調べるには、`math.isclose` を使います。

```python
print(0.1 + 0.2 == 0.3)               # False（わずかな誤差で、等しくない）
print(math.isclose(0.1 + 0.2, 0.3))   # True（ほぼ等しい）
```

### やってみよう

`x` の最後の `9` を `90` に変えて、`st.mean(x)` と `st.median(x)` を比べてみましょう。極端に大きな値が入ると、どちらが大きく動くでしょうか（平均が大きく動きます）。

## time：かかった時間を測る

コードにかかる時間は、`time.perf_counter()` を、実行の前後で呼んで、差を取ると測れます。`perf_counter` は、「ある時点からの経過秒数」を、細かい精度で返す関数です。

```python
import time

start = time.perf_counter()
total = sum(range(1_000_000))              # 100 万個の数を足す
elapsed = time.perf_counter() - start

print(total)
print(f"{elapsed:.4f} 秒")
```

`total` は `499999500000` と表示されます。かかった時間は、パソコンや、そのときの混み具合によって変わるので、ここでは値を示しません（目安として、0.1 秒より短いことが多いです）。`1_000_000` は、桁が読みやすいように、`_` で区切って書いた `1000000` です。

測るときのコツは、**同じ処理でも、毎回少しずつ違う**ことです。1 回だけの測定を信じず、何回か測って、一番小さい値などを見ます。

```python
def measure(func, repeat=5):
    """func を repeat 回動かして、かかった時間（秒）のリストを返す"""
    times = []
    for _ in range(repeat):
        start = time.perf_counter()
        func()
        times.append(time.perf_counter() - start)
    return times

def with_loop():
    total = 0
    for i in range(300_000):
        total += i

def with_sum():
    sum(range(300_000))

print(f"for で足す：最小 {min(measure(with_loop)):.4f} 秒")
print(f"sum で足す：最小 {min(measure(with_sum)):.4f} 秒")
```

どちらも同じ結果（0 から 299999 までの合計）を出す処理です。実行してみると、`sum` のほうが短く済む（数倍速い）ことが多いです。数字は環境で変わるので、「どちらが速いか」の傾向だけを見てください。

時間を測りたいだけなら、もっと手軽な方法もあります。Colab のコードセルの 1 行目に、`%%time` と書くと、そのセルにかかった時間が表示されます。これは「マジックコマンド」と呼ばれる、Colab や Jupyter の機能で、Python の文法ではありません（ふつうの `.py` のファイルに書くと、エラーになります）。1 行だけなら、`%time 1 行のコード` です。

`time.sleep(秒数)` は、指定した秒数、待ちます。何かを少しずつ表示したいときなどに使えますが、この回では使いません。

### やってみよう

`with_loop` と `with_sum` の中の `300_000` を、両方とも `3_000_000` に増やして、時間が約 10 倍になるかを見てみましょう（環境によって、きっちり 10 倍にはなりません）。

## string、os、sys、shutil、pprint：ほかの部品を少しだけ

ここからは、「こんな部品がある」を知ってもらうために、ごく短く見ます。

### string：文字の一覧

アルファベットや数字の一覧が、`string` に入っています。自分で打ち込むより、間違いがありません。

```python
import string

print(string.ascii_lowercase)    # 小文字のアルファベット
print(string.ascii_uppercase)    # 大文字のアルファベット
print(string.digits)             # 数字
```

パスワードのような、でたらめな文字列を作るときの材料になります（ただし、本当に安全なパスワードを作るときは、`random` ではなく、`secrets` という別の標準ライブラリを使います。`random` は、ゲームやくじ引きなど、安全性が要らない場面向けです）。

```python
random.seed(0)
chars = string.ascii_lowercase + string.digits
print("".join(random.choices(chars, k=8)))      # 8 文字のでたらめな文字列
```

`"".join(リスト)` は、文字のリストを、間に何も入れずに、1 つの文字列につなぎます。

### os、sys、shutil：パソコンや Python の情報とファイル操作

- `os`：OS（Windows や Mac などの、パソコンの基本のソフト）に関する操作。ファイルの有無を調べる `os.path.exists`、環境変数を調べる `os.environ` など。ファイルやフォルダの扱いは、最近は `pathlib`（第2部 第3回「ファイルの読み書き」）が主役です
- `sys`：Python 自身の情報。`sys.version_info`（バージョン）など
- `shutil`：ファイルやフォルダの、コピー・移動・削除など、まとまった操作

```python
import os
import sys
import shutil
from pathlib import Path

print(sys.version_info.major)       # Python のバージョンの、大きい方の数字（3 と出る）

work = Path("stdlib_files")
work.mkdir(exist_ok=True)           # 作業用のフォルダを作る（あっても、エラーにしない）
(work / "a.txt").write_text("こんにちは", encoding="utf-8")

shutil.copy(work / "a.txt", work / "b.txt")      # ファイルをコピーする
print(os.path.exists(work / "b.txt"))            # コピーできたか調べる

shutil.rmtree(work)                 # フォルダごと、中身も全部削除する
print(work.exists())
```

`Path`、`mkdir`、`write_text` は、第2部 第3回「ファイルの読み書き」で扱ったものです。ここでは、作業用のフォルダを作る材料として使いました。`shutil.rmtree` は、**元に戻せない削除**です。パスを間違えると、大事なフォルダを消してしまうので、必ず、自分が作ったフォルダだけに使ってください。

### pprint：入れ子のデータを見やすく表示する

入れ子になった辞書やリストは、`print` だと、1 行で長く表示されて、読みにくくなります。`pprint`（pretty print、見やすい表示）は、折り返して表示します。

```python
from pprint import pprint

data = {
    "seminar": "データ分析ゼミ",
    "groups": {"班1": ["青木", "木村", "上田", "江口"], "班2": ["佐野", "岡本", "工藤", "清水"]},
    "topics": ["環境", "経済", "言語", "健康"],
}
pprint(data, width=50)
```

`width=50` は、1 行の最大の文字数の目安です。省略すると 80 です。表示を見ると、キーの順番が、書いた順（`seminar`、`groups`、`topics`）ではなく、並べ替えた順（`groups`、`seminar`、`topics`）になっています。`pprint` は、初期設定で辞書のキーを並べ替えて表示するためです（書いた順のままにしたいときは、`sort_dicts=False` を付けます）。`json` で読んだ、深い入れ子のデータの確認に便利です。

## 実例：ゼミの班分けと、発表テーマの集計

ここまでの部品を、組み合わせてみます。場面は、ゼミ（架空の、12 人）の班分けです。

1. 12 人をランダムに並べ替えて、4 人ずつの 3 班に分ける（`random.shuffle`）
2. 各人が選んだ、発表テーマの希望を数える（`Counter`）
3. テーマごとに、人をまとめる（`defaultdict`）
4. くじ引きが、本当に公平かを、たくさん繰り返して確かめる（`random.choice` と `Counter`）

名前は、すべて架空のものです。

```python
import random
from collections import Counter, defaultdict

names = ["青木", "伊藤", "上田", "江口", "岡本", "加藤", "木村", "工藤", "小林", "斉藤", "佐野", "清水"]

random.seed(2026)

# 1. 班分け：並べ替えて、4 人ずつに切る
members = names.copy()              # 元の名簿は変えたくないので、コピーを並べ替える
random.shuffle(members)

groups = {}
for i in range(3):
    groups[f"班{i + 1}"] = members[i * 4 : (i + 1) * 4]     # i 番目の 4 人

for group_name, group_members in groups.items():
    print(group_name, group_members)
```

`members[i * 4 : (i + 1) * 4]` は、リストの一部を切り出す書き方（スライス。第1部 第4回「リストとタプル」）で、`i = 0` なら `members[0:4]`、`i = 1` なら `members[4:8]` です。並べ替えた順に、4 人ずつ切っています。

次に、各人の発表テーマの希望を、ランダムに決めたデータで作ります（本当はアンケートの結果を使うところですが、ここは疑似データです）。

```python
topics = ["環境", "経済", "言語", "健康"]
wish = {name: random.choice(topics) for name in names}     # 各人の第 1 希望

print(wish)

# 2. 希望の数を数える
print(Counter(wish.values()).most_common())

# 3. テーマごとに、人をまとめる
by_topic = defaultdict(list)
for name, topic in wish.items():
    by_topic[topic].append(name)

for topic, people in by_topic.items():
    print(f"{topic}（{len(people)} 人）：{'、'.join(people)}")
```

`{name: … for name in names}` は、`for` で辞書を一度に作る書き方で、第1部 第9回「ライブラリを使う」で見た `[… for _ in range(10)]`（リストを一度に作る書き方）の辞書版です。`wish = {}` を作って、`for name in names:` の中で `wish[name] = random.choice(topics)` と 1 人ずつ入れるのと同じ結果になります。`wish.values()` は、辞書の値だけを取り出します（第1部 第5回「辞書と集合」）。`Counter` に渡して、`most_common()` で、人数の多い順に並べました。

最後に、`random.choice` で「今日の司会」を選ぶくじ引きを、1200 回繰り返して、偏りがないかを確かめます。

```python
# 4. 公平かどうかの確認：1200 回引いて、誰が何回選ばれたかを数える
leaders = Counter()
for _ in range(1200):
    leaders[random.choice(names)] += 1

print(leaders.most_common(3))
print("最小", min(leaders.values()), "／最大", max(leaders.values()))
```

12 人なので、全員がちょうど `1200 ÷ 12 = 100` 回になるのが「理想」ですが、実際は、`83` 回から `138` 回までばらつきました。これは、乱数のくじなら自然なことです。1200 回引いても、全員が同じ回数にはなりません。「くじは、短い期間でみると、偏って見えるのがふつう」と分かると、「あの人ばかり当たる」と感じたときの見方が変わります。毎回かならず全員に回したいなら、くじではなく、`shuffle` した順番に、1 人ずつ当てていく方法が向いています。

### やってみよう

`random.seed(2026)` を別の数に変えて、実例のセルを最初から実行してみましょう。班の顔ぶれも、人数の偏りも変わります。

## 例題

### 問1

次の文章を `split()` で単語に分けて、`Counter` で数え、**出た回数の多い上位 3 つ**を、`most_common` で表示してください。

```python
sentence = "to be or not to be that is the question"
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、文章を単語に分けて、同じ単語が何回出るかを数えて、多い順に上位 3 つを出したいです。答えのコードは書かずに、使うライブラリとメソッドの名前だけ教えてください。」

### 問2

4 つのチーム `"A"`、`"B"`、`"C"`、`"D"` の、総当たり戦（全チームが、ほかの全チームと、1 回ずつ対戦する）の対戦表を、`itertools` で作って、1 行ずつ表示してください（`A 対 B` の形）。そのあと、全部で何試合になるかも表示してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の itertools で、4 つのチームの総当たり戦の対戦表を作りたいです。combinations と permutations のどちらを使うべきかだけ、理由をつけて教えてください。」

### 問3

次のテストの点数について、`statistics` で、平均・中央値・標準偏差（標本のもの）を求めて表示してください。そのあと、NumPy の `np.std` で、`st.stdev` と**同じ値**を出す方法を書いて、2 つが同じになることを `math.isclose` で確かめてください。

```python
scores = [62, 75, 80, 55, 91, 68, 73, 84]
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、statistics.stdev と同じ値を NumPy の np.std で出したいです。答えは言わずに、np.std の引数のうち、何を指定すればよいかのヒントを 1 つだけください。」

### 問4

12 人の名簿（実例と同じ `names`）を使って、「4 週間の掃除当番」を決めてください。`random.seed(0)` のあと、名簿を `shuffle`（元の `names` は変えないこと）し、**1 週目から 4 週目まで、3 人ずつ**を割り当てて、`1 週目：…` の形で表示します。さらに、全員が 1 回ずつ当たっていることを、`Counter` で確かめてください（全員が `1` になります）。

```python
names = ["青木", "伊藤", "上田", "江口", "岡本", "加藤", "木村", "工藤", "小林", "斉藤", "佐野", "清水"]
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、12 人の名簿を元のリストを変えずにシャッフルして、3 人ずつの 4 つの組に分けたいです。答えは言わずに、手順を 4 つくらいに分けて教えてください。」

## この回のポイント

- 標準ライブラリは、`import` するだけで使える部品の集まり。全部を覚えず、やりたいことを AI やドキュメントで調べる。`Counter`（数える）、`defaultdict`（まとめる）、`itertools`（組み合わせ・並び方）、`random`（くじ引き）、`statistics`・`math`（計算）、`time.perf_counter`（時間を測る）が、よく使う
- `random.choice` は 1 つ選ぶ、`sample` は重複なしで選ぶ、`shuffle` は元のリストを並べ替える、`choices` は重複ありで選ぶ。`random` と NumPy の `rng` は別の仕組みで、同じ種でも同じ数にならない。`stdev` と `np.std` は、割り算の仕方が違う（`ddof=1` で `n - 1` にそろう）
- 時間は 1 回だけでなく何回か測り、値ではなく傾向を見る。`shutil.rmtree` のように元に戻せない操作は、自分が作ったフォルダだけに使う

## 解答

### 問1の解答

```python
from collections import Counter

sentence = "to be or not to be that is the question"
counts = Counter(sentence.split())
print(counts.most_common(3))
```

`to` と `be` が 2 回ずつなので、`[('to', 2), ('be', 2), ('or', 1)]` と出ます。3 位以下は、全部 1 回なので、先に出てきたものから順に並びます。

### 問2の解答

```python
import itertools as it

teams = ["A", "B", "C", "D"]
matches = list(it.combinations(teams, 2))

for home, away in matches:
    print(f"{home} 対 {away}")

print(len(matches), "試合")
```

`A 対 B` と `B 対 A` は同じ試合なので、順番を区別しない `combinations` を使います。結果は、`A 対 B` から `C 対 D` までの 6 試合です。`permutations` を使うと、同じ試合が 2 回ずつ（12 試合）出てしまいます。

### 問3の解答

```python
import math
import statistics as st
import numpy as np

scores = [62, 75, 80, 55, 91, 68, 73, 84]

print(st.mean(scores))
print(st.median(scores))
print(st.stdev(scores))

np_std = np.std(scores, ddof=1)       # ddof=1 で、n - 1 で割る
print(np_std)
print(math.isclose(st.stdev(scores), np_std))
```

平均は `73.5`、中央値は `74.0`、標準偏差は `11.74…` です。`np.std` に `ddof=1` を付けると、`n - 1` で割る標本の標準偏差になり、`st.stdev` と同じ値になるので、`math.isclose` は `True` を返します。`ddof=1` を付けないと、`n` で割る値（`st.pstdev` と同じ）になり、少し小さくなります。

### 問4の解答

```python
import random
from collections import Counter

names = ["青木", "伊藤", "上田", "江口", "岡本", "加藤", "木村", "工藤", "小林", "斉藤", "佐野", "清水"]

random.seed(0)
members = names.copy()          # 元の names は変えないように、コピーを並べ替える
random.shuffle(members)

counter = Counter()
for week in range(4):
    duty = members[week * 3 : (week + 1) * 3]     # その週の 3 人
    print(f"{week + 1} 週目：{'、'.join(duty)}")
    counter.update(duty)                          # Counter に、名前を足していく

print(set(counter.values()))
```

1 週目は `伊藤、斉藤、小林`、2 週目は `加藤、佐野、上田`、3 週目は `江口、工藤、岡本`、4 週目は `青木、清水、木村` になります。並べ替えたリストを、3 人ずつ順に切っているので、同じ人が 2 回出ることはありません。`counter.update(リスト)` は、リストの中身を、数えて足します。最後の `set(counter.values())` は、「回数の種類」を集めたもので、全員が 1 回ずつなら `{1}` になります。

次の回：第5回「クラス」
