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

# 教材1「Python」第1部 第8回　関数

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/1_python/part1/08_functions.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 「関数」が、値を受け取って結果を返す部品であることが分かり、`def` で自分の関数を作れる
- 引数（関数に渡す値）と戻り値（関数が返す値）の使い分けや、引数の初期値を使える
- 同じ処理を何度も書く代わりに、関数にまとめて使い回せる
- `sorted(…, key=lambda …)` の形を読めて、並べる基準を自分で決められる

## 先に済ませておく回

- 第3回「変数と型」
- 第4回「リストとタプル」
- 第5回「辞書と集合」
- 第6回「条件分岐」
- 第7回「繰り返し」

## これまで使ってきたのも関数だった

第3回「変数と型」や第4回「リストとタプル」で、`print()`、`type()`、`len()`、`sum()`、`max()` などを使ってきました。これらはすべて**関数**です。関数とは、名前のあとのかっこに値を入れると、決まった処理をして結果を返してくれる部品のことです。

```python
scores = [70, 85, 60, 92, 55]

print(len(scores))
print(sum(scores))
print(max(scores))
```

かっこの中に渡す値を**引数**（ひきすう）、関数が返す結果を**戻り値**（もどりち）といいます。`len(scores)` では、`scores` が引数、`5` が戻り値です。戻り値は、変数に入れて使えます。

```python
how_many = len(scores)
print(how_many)
```

第4回「リストとタプル」で出てきた `.append()` のように `リスト.名前(…)` の形で使うものは**メソッド**といい、「あるものに対する操作」という形をした関数の仲間です。この回では、使う側だった関数を、**自分で作る**側に回ります。

### やってみよう

`len("Python")` と `len(scores)` を実行して、引数に文字列やリストを渡したときの戻り値をそれぞれ確かめましょう。

## 自分で関数を作る：def

同じ処理を何度も書くのは面倒で、書き間違いのもとにもなります。処理に名前を付けてまとめておけば、名前を呼ぶだけで何度でも使えます。関数は `def`（define、「定義する」の略）で作ります。

```python
def say_hello():
    print("こんにちは")
    print("今日もがんばりましょう")
```

このセルを実行しても、何も表示されません。`def` は「この名前の関数を作る」という宣言で、中の処理はまだ実行されていないからです。作った関数は、`名前()` と書いて**呼び出す**と実行されます。

```python
say_hello()
say_hello()
```

形は次のとおりです。

- `def` に続けて、関数の名前とかっこ、最後に `:` を書く（第6回「条件分岐」の `if` や第7回「繰り返し」の `for` と同じです）
- 中の処理は、インデント（字下げ）して書く。インデントされた行までが関数の中

名前の付け方は、変数と同じです（第3回「変数と型」）。`print` や `len` のような、すでにある関数と同じ名前は付けないようにします。

### やってみよう

`say_hello()` の中に `print("おつかれさまでした")` を足して、もう一度 `def` のセルを実行してから、`say_hello()` を呼び出してみましょう。関数の中身を直したら、`def` のセルを実行し直さないと、新しい中身にならないことを確かめてください。

## 引数を受け取る

関数に値を渡すには、`def` の行のかっこの中に、受け取る名前を書きます。この名前を**仮引数**（かりひきすう）といいます。呼び出すときに渡す値が、その名前に入って、関数の中で使えます。

```python
def greet(name):
    print(f"{name} さん、こんにちは")

greet("田中")
greet("佐藤")
```

1回目の呼び出しでは `name` が `"田中"`、2回目では `"佐藤"` になります。第7回「繰り返し」の `for` と組み合わせて、全員に挨拶することもできます。

```python
names = ["田中", "佐藤", "鈴木"]

for person in names:
    greet(person)
```

引数は、コンマで区切って複数にできます。渡す順番どおりに、名前に入ります。

```python
def show_score(name, point):
    print(f"{name} さんは {point} 点です")

show_score("田中", 70)
show_score("佐藤", 85)
```

引数の数が合わないと、エラーになります。わざとエラーを出して見てみます。次のセルは**わざとエラーを出します**。

```python tags=["raises-exception"]
show_score("田中")
```

`TypeError`（型のエラー）で、引数が足りない、という意味のメッセージが出ます（`show_score()` で始まり、`missing` を含む文が出ることが多いです）。

### やってみよう

`show_score` に、名前と点数を逆の順番（`show_score(70, "田中")`）で渡して、何が表示されるか確かめましょう。エラーにはならず、意味の合わない文になります。

## 結果を返す：return

`print` で画面に出すだけでは、結果を次の計算に使えません。`len()` や `sum()` のように、結果を**返す**には、`return` を使います。

```python
def double(n):
    return n * 2

result = double(21)
print(result)
```

`return` の後ろの値が戻り値になり、`double(21)` の呼び出しの場所に入ります。呼び出し全体が `42` という値に置き換わるイメージです。そのため、戻り値は、そのまま別の計算に使えます。

```python
print(double(5) + double(10))
```

`return` が実行されると、その時点で関数は終わります。`return` より後ろの行は実行されません。

```python
def check(point):
    if point >= 60:
        return "合格"
    return "不合格"

print(check(70))
print(check(55))
```

`point` が 60 以上なら、1つ目の `return` で関数が終わるので、「不合格」の行は実行されません。60 未満のときは、`if` の中は実行されず、次の行の `return "不合格"` に進みます。

戻り値は、1つだけではなく、第4回「リストとタプル」のタプルとしてまとめて返すこともできます。

```python
def min_and_max(values):
    return min(values), max(values)

lowest, highest = min_and_max([70, 85, 60, 92, 55])
print(f"最低 {lowest} 点、最高 {highest} 点")
```

`return min(values), max(values)` は、2つの値のタプルを返しています。受け取る側で `lowest, highest = …` と書くと、タプルのアンパック（第4回「リストとタプル」）で2つに分けられます。

### やってみよう

引数を2つ受け取って、足した結果を返す関数 `add(a, b)` を作り、`add(3, 4)` が `7` になることを確かめましょう。そのあと、`add(add(1, 2), add(3, 4))` の結果を予想してから実行してください。

## print と return のちがい

`print` と `return` は、似ているようで違います。同じことをするつもりで、両方を書いた関数を比べてみます。

```python
def double_print(n):
    print(n * 2)

def double_return(n):
    return n * 2

a = double_print(5)
b = double_return(5)

print("a の中身：", a)
print("b の中身：", b)
```

`double_print(5)` の呼び出しでは、`10` が画面に表示されますが、戻り値はありません。`return` が無い関数は、`None`（「何も無い」という意味の特別な値）を返します。そのため、`a` には `None` が入ります。一方、`double_return(5)` は、`10` を戻り値として返すので、`b` に `10` が入ります。

違いは、次のように整理できます。

- `print`：画面に出す。人が見るためのもので、プログラムの中で結果を使うことはできない
- `return`：値を呼び出した側に返す。その値は、変数に入れたり、次の計算に使ったりできる

関数の中で `print` するだけにして、戻り値を使おうとするのは、よくあるまちがいです。「結果を使いたい」ときは `return` を使い、画面に出すのは呼び出す側で `print` する、と覚えておくと整理しやすくなります。

### やってみよう

`double_print(5) + 1` と `double_return(5) + 1` を、それぞれ実行してみましょう。片方はエラーになります（実行前に、どちらがエラーになるか予想してください。エラーのメッセージは `TypeError` で始まります）。

## 引数の初期値

引数に**初期値**（デフォルト値）を決めておくと、呼び出すときにその引数を省略できます。`名前=値` の形で書きます。

```python
def greet_with(name, greeting="こんにちは"):
    print(f"{name} さん、{greeting}")

greet_with("田中")
greet_with("佐藤", "おはようございます")
```

`greeting` を省略した1回目は、初期値の「こんにちは」が使われます。渡した2回目は、渡した値が使われます。

呼び出すときに `名前=値` の形で、どの引数かを指定して渡すこともできます。これを**キーワード引数**といいます。順番を気にしなくてよく、何の値か読み取りやすくなります。

```python
greet_with(greeting="こんばんは", name="鈴木")
```

初期値のある引数は、初期値のない引数よりあとに書きます。`def greet_with(greeting="こんにちは", name):` のように、逆にするとエラーになります。

実は、これまで使ってきた関数にも、初期値のある引数がありました。第7回「繰り返し」の `print(row * column, end=" ")` の `end=" "` は、キーワード引数です。`print` は、`end` を省略すると改行しますが、`end=" "` を渡すと、改行の代わりに空白を入れます。

### やってみよう

`greet_with("高橋", greeting="お疲れさまです")` を実行してみましょう。最初の引数は名前だけ、2つ目は名前付きで渡しています。

## 関数の中の変数：その関数の中だけで使える

関数の中で作った変数は、**その関数の中だけ**で使えます。関数が終わると消えてしまうので、外から使おうとするとエラーになります。

```python
def average(values):
    total = sum(values)
    return total / len(values)

print(average([70, 85, 60]))
```

関数の中の `total` は、`average` の呼び出しが終わると消えます。わざとエラーを出して確かめます。次のセルは**わざとエラーを出します**。

```python tags=["raises-exception"]
print(total)
```

`NameError`（名前のエラー）で、`total` という名前は定義されていない、という意味のメッセージが出ます（`name 'total'` で始まることが多いです）。

反対に、関数の外で作った変数は、関数の中から読めます。ただし、関数の中で同じ名前に代入すると、それは**別の新しい変数**になり、外の変数は変わりません。

```python
point = 100

def change_point():
    point = 0              # 関数の中だけの、別の point
    print("関数の中：", point)

change_point()
print("関数の外：", point)
```

関数の外の `point` は 100 のままです。関数の中の `point` は、`change_point` が終わると消えます。同じ名前で別の変数ができて混乱しやすいので、関数が必要とする値は、できるだけ引数で受け取り、結果は `return` で返す書き方にしましょう。

### やってみよう

`change_point` の中の `point = 0` の行を消して、上のセルをもう一度実行しましょう。関数の中の `print` が、外の `point` を読んで 100 と表示します。

## 関数を引数として渡す

この節は少し発展的な内容です。初めて読むときは、この節と次の「その場で書く短い関数：lambda」を飛ばして、「よくあるまちがい」に進んでもかまいません。

第5回「辞書と集合」では、辞書のなかで値が最大のキーを求める短い書き方 `max(scores, key=scores.get)` を、「`key=` の意味を知るには第8回「関数」の考え方が要る」として、使わずにおきました。ここで、その意味を見ます。

関数の名前は、`()` を付けなければ、関数そのものを表す値になります。`()` を付けると呼び出しですが、付けなければ「この関数を使ってください」と渡せます。`max` の `key=` には、「何を基準に最大を選ぶか」を決める関数を渡します。

まず、文字数が最大の単語を選んでみます。

```python
words = ["apple", "fig", "banana", "kiwi"]

print(max(words))
print(max(words, key=len))
```

1つ目は、アルファベット順で最後のもの（`"kiwi"`）です。2つ目は、`key=len` で、各単語に `len` を適用した値（文字数）を比べて最大を選ぶので、`"banana"` になります。`len` に `()` を付けていないことに注意してください。

自分で作った関数も渡せます。次の例は、辞書のなかで、点数の高い人の名前を求めます。

```python
scores = {"田中": 70, "佐藤": 85, "鈴木": 60}

def get_point(name):
    return scores[name]

print(max(scores, key=get_point))
```

`max(scores, …)` は、辞書のキー（名前）を順に調べます。`key=get_point` を渡すと、各名前に `get_point` を適用した値（点数）を比べて、点数が最大の名前を返します。第5回「辞書と集合」の `scores.get` も、「名前を渡すと点数を返す関数」なので、同じ働きをします。

```python
print(max(scores, key=scores.get))
```

### やってみよう

`max` を `min` に変えて、点数が最低の人の名前を求めましょう。

## その場で書く短い関数：lambda

この節も少し発展的な内容です。上の「関数を引数として渡す」を読んでから進んでください。初めて読むときは飛ばしてもかまいません。

上の `get_point` のように、`key=` に渡すためだけの関数を、毎回 `def` で作るのは少し面倒です。1 行で済む関数なら、**lambda**（ラムダ）で、名前を付けずにその場で書けます。

```python
def get_point(name):
    return scores[name]

print(max(scores, key=get_point))
print(max(scores, key=lambda name: scores[name]))   # 同じ意味
```

`lambda name: scores[name]` は、「`name` を受け取って、`scores[name]` を返す関数」という意味です。`lambda 引数: 返す値` の形で、`:` の後ろの値が、そのまま戻り値になります（`return` は書きません）。

lambda がいちばんよく出てくるのは、第4回「リストとタプル」の `sorted()` で、**何を基準に並べるか**を決めるときです。（名前, 点数）の組のリストを、点数の順に並べてみます。

```python
students = [("田中", 70), ("佐藤", 85), ("鈴木", 60), ("高橋", 92)]

print(sorted(students))                                       # 組の 1 つ目（名前）で並ぶ（漢字は五十音順にならない）
print(sorted(students, key=lambda s: s[1]))                   # 点数の低い順
print(sorted(students, key=lambda s: s[1], reverse=True))     # 点数の高い順
```

`key=lambda s: s[1]` は、「組 `s` を受け取って、2 番目（点数）を返す関数」です。`sorted` は、各組をこの関数に通した値（点数）を比べて並べます。`reverse=True` を付けると、大きい順になります。`max(students, key=lambda s: s[1])` のように、`max` や `min` でも同じ書き方ができます。

辞書を、値の順に並べるときも、同じ形です。`.items()` は (キー, 値) の組を並べるので、`item[1]` が値です。

```python
scores = {"田中": 70, "佐藤": 85, "鈴木": 60}

for name, point in sorted(scores.items(), key=lambda item: item[1], reverse=True):
    print(f"{name} さん：{point} 点")
```

ほかの教材でも、`sorted(…, key=lambda …)` や、pandas の列の値 1 つ 1 つに関数を当てはめる `.map(lambda …)` の形で、lambda がよく出てきます。「`:` の前が受け取るもの、後ろが返す値」と読めれば十分です。2 行以上になる処理は、lambda では書けないので、`def` で関数を作ります。

### やってみよう

`words = ["apple", "fig", "banana", "kiwi"]` を、`sorted(words, key=lambda w: len(w))` で文字数の短い順に並べてみましょう。できたら、`lambda w: w[-1]`（最後の 1 文字）に変えて、何の順になるか確かめてください。

## よくあるまちがい

関数では、`:` やインデント、`return`、呼び出しの `()` を書き忘れるまちがいがよく起きます。まず、`:` を書き忘れた場合です。次のセルは**わざとエラーを出します**。

```python tags=["raises-exception"]
def hello()
    print("こんにちは")
```

`SyntaxError`（書き方のエラー）が出ます。`def` の行の最後にも `:` が必要です。

次は、`def` を作っただけで呼び出していない場合です。エラーにはなりませんが、何も起きません。

```python
def say_goodbye():
    print("さようなら")
```

「何も表示されない」と思ったら、呼び出す `say_goodbye()` の行を書き忘れていないか確かめましょう。

もう1つは、`return` を書き忘れて、戻り値が `None` になる場合です。

```python
def add_wrong(a, b):
    result = a + b

print(add_wrong(3, 4))
```

`None` と表示されます。関数の中で `result` に入れているだけで、`return` していないからです。`return a + b` と書けば、`7` が返ります。

最後に、`()` の付け忘れです。関数の名前だけを書いて `()` を付けないと、呼び出しにならず、関数そのものを表す値が表示されます。

```python
print(say_hello)
```

「`<function say_hello at …>`」のような文字が出るだけで、`say_hello` の中身は実行されません（`…` の部分は実行のたびに変わります）。呼び出すときは `say_hello()` です。

### やってみよう

`add_wrong` の `result = a + b` を `return a + b` に直して、`def` のセルから実行し直しましょう。

## 実例：成績づけを関数にまとめる

第7回「繰り返し」の実例では、全員の成績を出す処理と、成績ごとに人数を数える処理を、それぞれ別に書きました。どちらにも、点数から成績（優・良・可・不可）を決める `if` / `elif` が、同じ形で入っていました。同じ処理が複数の場所にあると、直すときに両方を直さなくてはなりません。成績を決める部分を関数にまとめてみます。

```python
def get_grade(point):
    if point >= 90:
        return "優"
    elif point >= 80:
        return "良"
    elif point >= 60:
        return "可"
    else:
        return "不可"

print(get_grade(70))
print(get_grade(92))
print(get_grade(55))
```

`get_grade` は、点数を受け取り、成績を返します。それぞれの条件に合うとき、`return` で関数が終わります。この関数を使って、第7回「繰り返し」の全員分の成績づけを書き直します。

```python
scores = {"田中": 70, "佐藤": 85, "鈴木": 60, "高橋": 92, "伊藤": 55}

for name, point in scores.items():
    print(f"{name} さんは {point} 点で、成績は「{get_grade(point)}」です")
```

`if` / `elif` がなくなって、すっきりしました。成績ごとの人数を数える処理も、同じ関数を使えます。

```python
grade_count = {"優": 0, "良": 0, "可": 0, "不可": 0}

for name, point in scores.items():
    grade_count[get_grade(point)] += 1

print(grade_count)
```

`get_grade(point)` が返した成績の文字（`"可"` など）をキーにして、辞書の値を 1 増やしています。

評価の基準を変えたくなったら（たとえば「優」を 85 点以上にする）、`get_grade` の中だけを直せば、使っている場所すべてに反映されます。関数にまとめる大きな利点です。

最後に、グループ全体をまとめて扱う関数も作ってみます。点数の辞書を受け取り、平均点以上の人の名前を、リストで返します。

```python
def above_average(score_dict):
    average = sum(score_dict.values()) / len(score_dict)
    result = []
    for name, point in score_dict.items():
        if point >= average:
            result.append(name)
    return result

print(above_average(scores))
```

第7回「繰り返し」の実例と同じ処理ですが、`scores` に限らず、どんな点数の辞書にも使えるようになりました。別のクラスの点数にも使い回せます。

```python
class_b = {"小林": 50, "加藤": 80, "吉田": 65}

print(above_average(class_b))
```

### やってみよう

`get_grade` の中の 80 を 70 に変えて、`def` のセルから順に実行し直しましょう。成績ごとの人数を数えるセルの結果が、どう変わるでしょうか。

## 例題

### 問1（コードを少し変える）

次の関数は、点数を受け取って、そのまま表示します。点数を 2 倍にして返す関数 `double_point` に変えてください。そのうえで、`double_point(35)` が `70` になることを確かめてください。

```python
def show_point(point):
    print(point)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の関数で、print と return の違いを、例を1つ使って教えてください。答えのコードは書かずに、私のコード（ここに貼る）のどこを return にすればよいかのヒントだけお願いします。」

### 問2（コードを少し変える）

次の関数は、円の半径から円周の長さを求めます（円周率は 3.14 とします）。半径に加えて、円周率も引数で渡せるようにしてください。円周率には初期値 3.14 を付けて、省略したら 3.14 が使われるようにします。

```python
def circle_length(radius):
    return 2 * 3.14 * radius

print(circle_length(10))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の関数で、引数に初期値を付ける書き方を、ヒントだけ教えてください。答えのコードは書かずに、def の行をどう書き換えるかの考え方だけお願いします。」

### 問3（自分で書く）

リストを受け取って、その中の偶数だけを足した合計を返す関数 `even_total(numbers)` を作ってください。`even_total([1, 2, 3, 4, 5, 6])` が 12 になることを確かめてください。偶数かどうかは、第1回「Colab の使い方」の `%`（割り算の余り）、足していく形は第7回「繰り返し」の `for` を使います。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、リストの中の条件に合う数だけを足して、その合計を返す関数を作るには、何を組み合わせればよいか、ヒントだけ教えてください。答えのコードは書かないでください。」

### 問4（自分で書く）

点数のリストを受け取って、最高点と最低点の差を返す関数 `score_range(values)` を作ってください。`score_range([70, 85, 60, 92, 55])` が 37 になることを確かめてください。そのうえで、`print` の中に関数の呼び出しを入れて、`score_range([10, 20, 30])` の結果（20）を画面に出してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、リストの最大値と最小値の差を求める関数を作る考え方を、ヒントだけ教えてください。答えのコードは書かずに、使う関数の名前と、return の書き方だけお願いします。」

## この回のポイント

- `def 名前(引数):` で関数を作り、`名前(値)` で呼び出す。関数にまとめると、同じ処理を使い回せて、直すのも1か所で済む
- 結果を呼び出した側で使いたいときは、`return` で返す。`print` は画面に出すだけで、`return` が無い関数は `None` を返す
- 関数の中の変数は、その関数の中だけで使える。必要な値は引数で受け取り、結果は `return` で返すと分かりやすい
- `lambda 引数: 返す値` で、名前のない短い関数をその場で書ける。`sorted(…, key=lambda s: s[1])` のように、並べる基準を渡すときによく使う

## 解答

### 問1の解答

```python
def double_point(point):
    return point * 2

print(double_point(35))
```

`print(point)` を `return point * 2` に変えます。`print` は画面に出すだけですが、`return` なら、結果を呼び出した側で使えます。`70` と表示されます。

### 問2の解答

```python
def circle_length(radius, pi=3.14):
    return 2 * pi * radius

print(circle_length(10))
print(circle_length(10, 3.14159))
```

`pi=3.14` が初期値です。省略した1回目は 3.14 が使われて、62.800000000000004 と表示されます（ほぼ 62.8 です。コンピュータは小数を2進数で計算するので、末尾にごくわずかなずれが出ることがあります）。2回目は、渡した値が使われます。初期値のある引数は、初期値のない `radius` よりあとに書きます。

### 問3の解答

```python
def even_total(numbers):
    total = 0
    for n in numbers:
        if n % 2 == 0:
            total += n
    return total

print(even_total([1, 2, 3, 4, 5, 6]))
```

`total = 0` を `for` の前に書き、偶数のときだけ足します。`return total` は `for` の外（`for` の行と同じ深さのインデント）に書きます。`for` の中に書くと、1回目の繰り返しで関数が終わってしまいます。2 + 4 + 6 で 12 です。

### 問4の解答

```python
def score_range(values):
    return max(values) - min(values)

print(score_range([70, 85, 60, 92, 55]))
print(score_range([10, 20, 30]))
```

`max(values)` と `min(values)` は、どちらも戻り値を返す関数なので、引き算の中にそのまま書けます。92 − 55 で 37、30 − 10 で 20 です。

次の回：第9回「ライブラリを使う」
