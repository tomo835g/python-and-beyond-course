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

# 教材1「Python」第1部 第9回　ライブラリを使う

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/1_python/part1/09_libraries.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 「ライブラリ」が、ほかの人が作った関数の詰め合わせであることが分かり、`import` で読み込んで使える
- `import 名前`、`from 名前 import …`、`as` の3つの書き方を使い分けられる
- `math`、`random`、`statistics`、`datetime` などの標準ライブラリで、計算や乱数、日付を扱える
- 使いたいライブラリで何ができるかを、`help` やドキュメント、AI で調べられる

## 先に済ませておく回

- 第3回「変数と型」
- 第4回「リストとタプル」
- 第5回「辞書と集合」
- 第7回「繰り返し」
- 第8回「関数」

## ライブラリとは

第8回「関数」では、関数を自分で作りました。しかし、平方根を求める、サイコロを振る、日付の差を数える、といった処理は、毎回自分で作らなくても、すでに誰かが関数として用意してくれています。そうした関数や部品を、ひとまとめにして配っているものを**ライブラリ**（図書館のように、必要なものを借りて使う場所）といいます。**モジュール**と呼ぶこともあります（この教材では、細かい違いは気にしないことにします）。

Python には、インストールしなくても最初から使えるライブラリが、たくさん付いています。これを**標準ライブラリ**といいます。さらに、世界中の人が作ったライブラリを追加して使うこともできます。第10回「NumPy」、第11回「pandas」、第12回「グラフ」で使うものは、その追加のライブラリの仲間です。

ライブラリの中身は、読み込まないと使えません。たとえば、平方根を求める `math.sqrt` を、読み込まずに使ってみます。次のセルは**わざとエラーを出します**。

```python tags=["raises-exception"]
print(math.sqrt(16))
```

`NameError`（名前のエラー）で、`math` という名前は定義されていない、という意味のメッセージが出ます（`name 'math'` で始まることが多いです）。ライブラリを使うには、先に**読み込む**必要があります。

### やってみよう

次の節に進んで `math` を読み込んだあと、この節のセルをもう一度実行すると、結果がどう変わるかを確かめます。今は、このまま次の節へ進んでください。

## import：ライブラリを読み込む

ライブラリを読み込むには、`import`（インポート、「取り込む」という意味）を使います。

```python
import math
```

このセルを実行しても、何も表示されません。`math` というライブラリが使える状態になっただけです。使うときは、`ライブラリ名.関数名(…)` の形で、ライブラリの名前と関数の名前を `.` でつなぎます。第4回「リストとタプル」の `リスト.append(…)` と似た形です。

```python
print(math.sqrt(16))
print(math.sqrt(2))
print(math.pi)
```

`math.sqrt(16)` は、16 の平方根（2乗すると 16 になる数）を返します。`math.pi` は、関数ではなく、円周率の値そのものです（かっこは付けません）。`math.sqrt(2)` の結果は、小数の末尾まで表示されるので、長い数が出ます。

`math` には、ほかにも、よく使う計算が入っています。

```python
print(math.ceil(2.1))        # 切り上げ
print(math.floor(2.9))       # 切り捨て
print(math.factorial(5))     # 5 の階乗（5 × 4 × 3 × 2 × 1）
print(math.hypot(3, 4))      # 直角三角形の斜辺の長さ
```

`math.ceil(2.1)` は `3`、`math.floor(2.9)` は `2`、`math.factorial(5)` は `120`、`math.hypot(3, 4)` は `5.0` です。

円の面積を、`math.pi` を使って求めてみます。

```python
radius = 5
area = math.pi * radius ** 2
print(area)
print(round(area, 2))
```

`round(area, 2)` は、小数第2位までに丸めます（`78.54`）。

### やってみよう

`radius` を 10 に変えて、円の面積を求めましょう。そのあと、前の節のわざとエラーを出したセル（`print(math.sqrt(16))`）を、もう一度実行してください。今度は `4.0` と表示されます。

## from … import：必要なものだけ取り出す

`math.sqrt` のように毎回 `math.` を付けるのが面倒なときは、`from ライブラリ名 import 名前` で、必要なものだけを取り出せます。取り出したものは、`math.` なしで使えます。

```python
from math import sqrt, pi

print(sqrt(25))
print(pi)
```

`from` を使う書き方は、短く書けますが、その名前がどのライブラリのものか、あとから読むと分かりにくくなります。たとえば、自分で作った関数や変数が、取り出した名前と同じだと、片方がもう片方を上書きして、混乱のもとになります。このため、迷ったら `import ライブラリ名` と `ライブラリ名.関数名` の形のほうが読みやすくて安全です。

### やってみよう

`from math import ceil, floor` を書いて、`ceil(7.2)` と `floor(7.8)` を実行しましょう。`math.` なしで動くことを確かめてください。

## as：短い名前を付ける

ライブラリの名前が長いとき、`as` で、短い別名を付けて読み込めます。`import ライブラリ名 as 別名` の形です。

```python
import statistics as st

scores = [70, 85, 60, 92, 55]
print(st.mean(scores))
print(st.median(scores))
```

`statistics` は、平均や中央値などの統計の計算を集めた標準ライブラリです。`st.mean(scores)` は平均（`72.4`）、`st.median(scores)` は中央値（データを小さい順に並べたときの真ん中の値、`70`）です。

別名は、好きな名前を付けられますが、慣習で決まっているものがあります。第10回「NumPy」で `import numpy as np`、第11回「pandas」で `import pandas as pd` と書きます。ほかの人のコードを読むときにも出てくるので、そのまま覚えておくと役に立ちます。

ここまでの3つの書き方を、並べて整理します。

- `import math`：ライブラリ全体を読み込む。使うときは `math.sqrt(…)`
- `from math import sqrt`：必要なものだけ取り出す。使うときは `sqrt(…)`
- `import statistics as st`：別名を付けて読み込む。使うときは `st.mean(…)`

### やってみよう

`statistics` の `st.stdev(scores)`（標準偏差、データのばらつきの大きさを表す値）を実行してみましょう。`15.85…` と、小数が長く続く値が表示されます。

## 標準ライブラリを使ってみる：random

`random` は、乱数（でたらめな数）を扱う標準ライブラリです。サイコロを振ったり、くじを引いたりするときに使います。

```python
import random

print(random.randint(1, 6))
```

`random.randint(1, 6)` は、1 以上 6 以下の整数を、ランダムに1つ返します。このセルは、**実行するたびに結果が変わります**。何度か実行して、違う数が出ることを確かめてください。

結果が変わると、本文の説明と実行結果が食い違ってしまいます。そこで、乱数の出方を決める**種**（たね）を `random.seed(…)` で固定すると、毎回同じ順番で同じ数が出るようになります。

```python
random.seed(0)
print([random.randint(1, 6) for _ in range(10)])
```

`[… for _ in range(10)]` は、第7回「繰り返し」のリスト内包表記で、同じことを10回繰り返して、結果をリストにします（`_` は、繰り返しの番号を使わないときに付ける、慣習の名前です）。上のセルは、何度実行しても、同じ10個の数が表示されます。`random.seed(0)` の `0` を `1` や `42` に変えると、別の並びになりますが、その並びも毎回同じです。

`random` には、リストから選ぶ関数もあります。

```python
random.seed(1)
members = ["田中", "佐藤", "鈴木", "高橋", "伊藤"]

print(random.choice(members))        # 1人を選ぶ
random.shuffle(members)              # リストの中身をシャッフルする
print(members)
```

`random.choice(…)` はリストから1つを選び、`random.shuffle(…)` はリスト自体の順番を入れ替えます（元のリストが変わるので、`print` の結果は元の順番と違います）。

### やってみよう

`random.seed(0)` の行を消して（または `#` を付けてコメントにして）、サイコロのセルを何度か実行してみましょう。実行するたびに、出る数が変わります。次に、`random.seed(0)` を戻して、同じ数が出ることを確かめてください。

## 標準ライブラリを使ってみる：datetime

`datetime` は、日付や時刻を扱う標準ライブラリです。日付と日付の差を求めたり、「100日後は何日か」を計算したりできます。ここでは、必要なものだけ `from` で取り出して使います。

```python
from datetime import date, timedelta

exam_day = date(2027, 3, 1)
start_day = date(2026, 12, 1)

print(exam_day)
print(exam_day - start_day)
```

`date(2027, 3, 1)` は、2027 年 3 月 1 日を表す値です（年、月、日の順に渡します）。日付どうしを引き算すると、日数の差が求まります（`90 days, 0:00:00` は、「90 日と 0 時間 0 分 0 秒」という意味です）。`timedelta` は、「日数の長さ」を表す値で、日付に足したり引いたりできます。

```python
print(start_day + timedelta(days=100))
print((exam_day - start_day).days)
```

1行目は、12 月 1 日の 100 日後の日付（`2027-03-11`）です。2行目の `.days` は、日数の差を、数字だけ（`90`）で取り出します。

日付の見た目を整える `strftime` もあります。`%Y` が年、`%m` が月、`%d` が日を表します。

```python
print(start_day.strftime("%Y年%m月%d日"))
print(start_day.weekday())
```

`weekday()` は曜日を数字で返し、月曜が 0、火曜が 1、…、日曜が 6 です。2026 年 12 月 1 日は火曜なので、`1` と表示されます。

なお、「今日の日付」は `date.today()` で得られますが、実行する日によって結果が変わるので、この回では使いません。自分で試してみるのは自由です。

### やってみよう

自分の誕生日を `date(…)` で作り、`start_day` との日数の差を `.days` で求めてみましょう（誕生日のほうが前なら、`start_day - 誕生日` と書きます）。

## ほかの標準ライブラリ

標準ライブラリには、ほかにも、たくさんの種類があります。初学者に身近なものを、いくつか挙げます。

- `math`：平方根、切り上げ、三角関数などの数学の計算
- `random`：乱数、ランダムな選択
- `statistics`：平均、中央値、標準偏差などの統計
- `datetime`：日付と時刻
- `string`：アルファベットや数字の文字の一覧など、文字列にまつわる部品
- `time`：時間の計測や待ち時間

どれも、`import` するだけで使えます。全部を覚える必要はありません。使いたいことが出てきたときに、次の節の方法で調べれば十分です。

## 使い方を調べる：help・ドキュメント・AI

ライブラリを使いこなす力は、「全部覚えること」ではなく、「必要なことを調べられること」です。調べる方法は3つあります。

1つ目は、`dir` で、ライブラリの中にどんな名前があるかを見る方法です。

```python
names = dir(math)
print(len(names) > 30)
print("sqrt" in names)
print("hypot" in names)
```

`dir(math)` は、`math` の中の名前を、リストで返します。全部だと長いので、名前の数が 30 より多いか、`"sqrt"` や `"hypot"` が入っているか（`in` は第4回「リストとタプル」で使いました）を確かめました。どれも `True` と表示されます。`print(names)` と書けば、全部の名前を見られます。

2つ目は、`help` で、その関数の説明を見る方法です。

```python
help(math.hypot)
```

英語で、使い方の説明が出ます。読むのが大変なときは、AI に聞くとよいです。

3つ目は、公式の**ドキュメント**（説明書）です。「Python math」や「Python random」などで検索すると、Python の公式ドキュメントが見つかります。関数ごとに、使い方と例が載っています。日本語版もあります。

AI に聞くときは、「何をしたいか」を具体的に伝えると、答えが役に立ちます。たとえば、次のように聞きます。

```text
Python で、リストの中からランダムに3人を重複なしで選びたいです。
標準ライブラリで使える関数を教えてください。使い方の例も1つお願いします。
```

AI が教えてくれた関数の名前は、`help` やドキュメントで本当に存在するかを確かめると安心です。AI は、ときどき存在しない関数を答えることがあるからです。確かめ方は、第2回「分からないときは AI に聞く」も見てください。

### やってみよう

`help(random.sample)` を実行して、どんな引数を渡す関数かを読んでみましょう。そのあと、`random.seed(0)` を実行してから、`random.sample([1, 2, 3, 4, 5], 2)` を実行して、重複なしで 2 個が選ばれることを確かめてください。

## 標準ライブラリに無いものを使う：pip

標準ライブラリに無い、追加のライブラリを使うには、まずそのライブラリを**インストール**（自分のコンピュータや Colab に入れること）します。インストールには `pip`（ピップ）という道具を使います。

Colab では、よく使うライブラリ（NumPy、pandas、グラフ用の matplotlib など）は、最初から入っています。そのため、第10回「NumPy」と第11回「pandas」では、インストールをしなくても、`import` するだけで使えます（第12回「グラフ」では、グラフに日本語を表示するための小さなライブラリだけを追加で入れます）。

最初から入っていないライブラリを使いたいときは、コードセルに、`!pip install ライブラリ名` と書いて実行します。先頭の `!` は、「これは Python のコードではなく、コンピュータへの命令です」という印です。たとえば、次の形です（実行しません）。

```text
!pip install ライブラリ名
```

Colab では、しばらく使わずに接続が切れたり、ノートブックを開き直したりすると、自分で入れたライブラリが消えていることがあります。そのため、ノートブックの先頭に `!pip install` のセルを置いておき、開くたびに実行するのが一般的です。この教材のノートブックでも、必要なものがあれば、先頭のセルに書いてあります。

存在しない名前を `import` すると、エラーになります。次のセルは**わざとエラーを出します**。

```python tags=["raises-exception"]
import no_such_library
```

`ModuleNotFoundError`（モジュールが見つからないエラー）で、`No module named` という意味のメッセージが出ます（`No module named 'no_such_library'` のような文が出ることが多いです）。名前の綴りが違うか、そのライブラリがまだインストールされていない、という意味です。標準ライブラリなら綴りを、追加のライブラリなら `!pip install` を、確かめましょう。

### やってみよう

`import` の綴りをわざと変えて、`import mth` を実行してみましょう。同じ `ModuleNotFoundError` が出ることを確かめてください。

## よくあるまちがい

ライブラリを使うときのまちがいは、ほとんどが次の3つです。

1つ目は、`import` を書き忘れる、または `import` のセルを実行していないことです。上の節のように、`NameError` が出ます。ノートブックを開き直したあとは、`import` のセルを、もう一度実行する必要があります。

2つ目は、`import math` で読み込んだのに、`math.` を付け忘れることです。次のセルは**わざとエラーを出します**。

```python tags=["raises-exception"]
print(factorial(5))
```

`NameError` で、`factorial` という名前は定義されていない、という意味のメッセージが出ます（`name 'factorial'` で始まることが多いです）。`math.factorial(5)` と書くか、`from math import factorial` で取り出す必要があります。

3つ目は、同じ名前の変数を作って、ライブラリや関数を上書きしてしまうことです。たとえば、`import random` の後で `random = 5` と書くと、`random` がライブラリではなく、数の 5 になってしまいます。ライブラリの名前（`math`、`random`、`statistics`、`datetime` など）や、`print`、`sum`、`max` のような関数の名前は、変数の名前には使わないようにしましょう。この回でも、変数の名前は `radius`、`area`、`members` のように、ライブラリと重ならない名前を使っています。

## 実例：成績の統計と、日付つきのくじ引き

ここまでの `statistics`、`random`、`datetime` を組み合わせて、使う場面を1つ見てみましょう。ゼミのメンバーの点数から、平均や中央値を求め、発表する人をくじ引きで決めて、発表の日付も計算します。

まず、点数と、ゼミのメンバーを用意します。

```python
import statistics
import random
from datetime import date, timedelta

scores = {"田中": 70, "佐藤": 85, "鈴木": 60, "高橋": 92, "伊藤": 55}
values = list(scores.values())

print("平均：", statistics.mean(values))
print("中央値：", statistics.median(values))
print("最高点：", max(values), " 最低点：", min(values))
```

`scores.values()` で、辞書の値（点数）だけを取り出し、`list()` でリストにしています（第5回「辞書と集合」）。点数の平均と中央値を、`statistics` で求めました。

次に、発表する人を、くじ引きで3人選びます。毎回同じ結果になるように、`random.seed` を使います。

```python
random.seed(2026)
presenters = random.sample(list(scores), 3)
print(presenters)
```

`list(scores)` は、辞書のキー（名前）のリストです。`random.sample(…, 3)` は、重複なしで3人を選びます。何度実行しても、同じ3人が同じ順番で出ます。

最後に、1週間ごとに1人ずつ発表するとして、発表の日付を計算します。

```python
first_day = date(2026, 12, 8)

for number, person in enumerate(presenters):
    talk_day = first_day + timedelta(weeks=number)
    print(f"{talk_day.strftime('%m月%d日')}：{person} さん")
```

`enumerate` は、第7回「繰り返し」で使った、リストの要素に 0, 1, 2, … と番号を付けて取り出す関数です（`for number, person in enumerate(presenters)` で、番号と中身を同時に受け取れます）。`timedelta(weeks=number)` は、「number 週間」の長さです。最初の人は 12 月 8 日、次は 12 月 15 日、その次は 12 月 22 日になります。

標準ライブラリの部品を組み合わせるだけで、平均の計算、くじ引き、日付の計算が、短いコードでできました。自分で作る必要がないので、書き間違いも減ります。

### やってみよう

`random.sample(list(scores), 3)` の `3` を 2 に変えて、2 人だけ選んでみましょう。そのうえで、`random.seed(2026)` の数を変えると、選ばれる人がどう変わるかを見てください。

## 例題

### 問1（コードを少し変える）

次のコードは、半径 5 の円の面積を求めます。半径を 8 に変えて、面積を、小数第1位までに丸めて表示してください。

```python
import math

radius = 5
print(math.pi * radius ** 2)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の round() 関数で、小数を小数第1位に丸める方法を、ヒントだけ教えてください。答えのコードは書かずに、引数に何を渡すかの考え方だけお願いします。」

### 問2（コードを少し変える）

次のコードは、サイコロを 5 回振った結果を表示します。`random.seed` の値を 100 に変えて、実行のたびに同じ結果が出ることを確かめてください。次に、サイコロの目を 1 から 10 までの整数に変えてください。

```python
import random

random.seed(0)
print([random.randint(1, 6) for _ in range(5)])
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の random.randint の引数の意味を、ヒントだけ教えてください。答えのコードは書かずに、どの数がどの範囲を表すかだけお願いします。」

### 問3（自分で書く）

点数のリスト `[70, 85, 60, 92, 55]` について、平均と中央値を `statistics` で求めて、「平均 72.4、中央値 70」のような形で、`f` 文字列を使って表示してください。そのあと、`import statistics as st` の形に書き換えても、同じ結果になることを確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の statistics ライブラリで、平均と中央値を求める関数の名前を、ヒントだけ教えてください。答えのコードは書かないでください。」

### 問4（自分で書く）

2027 年 1 月 1 日まで、あと何日かを、2026 年 12 月 1 日を基準にして求めてください。`datetime` から `date` を取り出して使います。答えは、日数の数字だけを `print` で表示してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の datetime.date で、2つの日付の差の日数を、数字だけで取り出す方法を、ヒントだけ教えてください。答えのコードは書かずに、使う属性の名前だけお願いします。」

## この回のポイント

- ライブラリは、ほかの人が作った関数の詰め合わせで、`import` で読み込んでから使う。標準ライブラリは、インストールなしで使える
- `import math`（`math.sqrt(…)`）、`from math import sqrt`（`sqrt(…)`）、`import statistics as st`（`st.mean(…)`）の3つの書き方がある。迷ったら、どのライブラリのものか分かる `import ライブラリ名` を使う
- 使い方は `dir`、`help`、公式ドキュメント、AI で調べる。乱数の結果を固定するには `random.seed` を使う。標準に無いライブラリは `!pip install` で入れる

## 解答

### 問1の解答

```python
import math

radius = 8
print(round(math.pi * radius ** 2, 1))
```

`radius` を 8 に変え、`round(…, 1)` で小数第1位までに丸めます。8 × 8 × 円周率で、`201.1` と表示されます。

### 問2の解答

```python
import random

random.seed(100)
print([random.randint(1, 10) for _ in range(5)])
```

`random.seed(100)` にすると、何度実行しても同じ並びが出ます。`random.randint(1, 10)` の引数は、「最小値」と「最大値」で、どちらも含まれます。`randint(1, 6)` がサイコロなら、`randint(1, 10)` は 1 から 10 までの整数です。

### 問3の解答

```python
import statistics

values = [70, 85, 60, 92, 55]
print(f"平均 {statistics.mean(values)}、中央値 {statistics.median(values)}")
```

`import statistics as st` の形にするなら、`st.mean(values)` と `st.median(values)` と書きます。結果は同じで、`平均 72.4、中央値 70` と表示されます。

### 問4の解答

```python
from datetime import date

start_day = date(2026, 12, 1)
new_year = date(2027, 1, 1)
print((new_year - start_day).days)
```

日付どうしの引き算の結果は、日数の長さを表す値で、`.days` で日数の数字だけを取り出せます。12 月 1 日から 1 月 1 日までは、`31` 日です。

次の回：第10回「NumPy」
