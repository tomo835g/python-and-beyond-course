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

# 教材1「Python」第2部 第9回　型ヒント（型を書いて間違いを防ぐ）

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/1_python/part2/09_type_hints.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 変数、関数の引数、戻り値に「型ヒント」を書ける（`list[int]`、`dict[str, float]`、`str | None` など）
- 型ヒントは Python が自動でチェックするものではなく、「読む人と道具への目印」だと分かる
- 型チェッカー `mypy` を動かして、実行する前に、型の食い違いによる間違いを見つけられる

## 先に済ませておく回

- 第1部 第3回「変数と型」（`int`、`str`、`float` などの型）
- 第1部 第4回「リストとタプル」
- 第1部 第5回「辞書と集合」
- 第1部 第8回「関数」（`def`、引数、`return`、引数の初期値）
- 第1部 第9回「ライブラリを使う」（`!pip install` のやり方）

第2部 第5回「クラス」の `@dataclass` のところで、「`title: str` の `: str` は型ヒントで、第2部 第9回『型ヒント』で扱います」と書きました。この回が、その続きです。第2部は、興味のある回だけを読む作りです。この回も、上の回が分かれば、単独で読めます。

## 型ヒントとは

Python の変数には、型があります（第1部 第3回「変数と型」）。`5` は `int`、`"abc"` は `str` です。ただし、Python では、変数に「この変数には `int` だけを入れる」という宣言はしません。何を入れても動きます。

**型ヒント**（type hint）は、「この変数や引数には、この型の値を入れる予定です」と、コードの中に書いておく目印です。まず、型ヒントなしの関数と、ありの関数を見比べます。

```python
# 型ヒントなし
def add(a, b):
    return a + b

# 型ヒントあり：a と b は int、戻り値も int の予定
def add_typed(a: int, b: int) -> int:
    return a + b

print(add(2, 3))
print(add_typed(2, 3))
```

書き方は、次のとおりです。

- 引数の型：`引数名: 型`（`a: int`）
- 戻り値の型：引数の `)` のあとに `-> 型`（`-> int`）

どちらも、答えは `5` で、動きは同じです。型ヒントを付けても、関数の動きは変わりません。

## 型ヒントは、実行時にはチェックされない

ここが、一番大事なところです。**型ヒントがあっても、Python は、実行するときに型を調べません。** わざと、違う型を渡して確かめます。

```python
print(add_typed("3", "4"))      # int の予定の場所に、文字列を渡した
print(add_typed(1.5, 2))        # int の予定の場所に、小数を渡した
```

エラーにならず、`34`（文字列の足し算＝つなげる）と `3.5` が出ました。型ヒントは、無視されたのです。

型ヒントは、関数の `__annotations__` というところに、そのまま保存されているだけです。

```python
print(add_typed.__annotations__)
```

では、何のために書くのでしょうか。次の 3 つのためです。

1. **読む人のため**：関数を読んだだけで、何を渡して、何が返ってくるかが分かる
2. **エディタのため**：コードを書くときの候補表示（補完）が、賢くなる
3. **型チェッカーのため**：`mypy` のような道具が、プログラムを**実行せずに**、型の食い違いを見つけてくれる

3 つ目は、この回の後半で、実際に動かします。

### やってみよう

`add_typed(True, False)` を実行してみましょう（`True` は `1`、`False` は `0` として計算されます）。型ヒントは `int` ですが、動くでしょうか。

## 変数に型ヒントを付ける

変数にも、`変数名: 型 = 値` の形で、付けられます。

```python
count: int = 0
price: float = 120.5
name: str = "田中"
is_open: bool = True

print(count, price, name, is_open)
```

値を入れずに、`変数名: 型` だけ書くこともできます（あとで値を入れる予定のとき）。ただし、これは目印を書いただけで、変数はまだ作られていません。値を入れる前に使うと `NameError` になります。ふつうの変数では、型が明らかなときは、型ヒントを付けなくても構いません。付けたほうが読みやすいときや、中身が空のリストのように、型が決まらないときに付けます。

## リストや辞書の中身の型：`list[int]`、`dict[str, float]`

リストは「何のリストか」、辞書は「キーと値が何か」を、`[ ]` の中に書きます。

```python
scores: list[int] = [80, 65, 92]                    # int のリスト
prices: dict[str, float] = {"りんご": 120.0, "みかん": 80.5}   # キーが str、値が float の辞書
point: tuple[int, str] = (3, "A")                   # 1 つ目が int、2 つ目が str のタプル
tags: set[str] = {"python", "type"}                 # str の集合

print(scores, prices, point, tags)
```

- `list[int]`：`int` が並んだリスト
- `dict[str, float]`：キーが `str`、値が `float` の辞書
- `tuple[int, str]`：タプルは、場所ごとに型を書く（`int` が 1 つ目、`str` が 2 つ目）
- `set[str]`：`str` の集合

`list[int]` のように、型を `[ ]` の中に入れて、「何の入ったリストか」まで書くことを、**ジェネリクス**（総称型）と呼ぶことがありますが、「入れ物の中身まで書く書き方」と覚えれば十分です。

`list` や `dict` を引数に取る関数では、こう書きます。

```python
def average(scores: list[int]) -> float:
    """点数のリストの平均を返す"""
    return sum(scores) / len(scores)

def total_price(prices: dict[str, float]) -> float:
    """辞書の値を、全部足す"""
    total = 0.0
    for price in prices.values():
        total += price
    return total

print(average([80, 65, 92]))
print(total_price({"りんご": 120.0, "みかん": 80.5}))
```

関数の 1 行目の `"""…"""`（`"` を 3 つ並べて囲んだ文字列）は、**docstring**（説明の文字列）と呼ばれ、関数が何をするかの説明を書いておく決まった場所です。動きには影響しません。

> 古い解説では、`from typing import List, Dict` と書いて、`List[int]`、`Dict[str, float]` と大文字で書いているものがあります。Python 3.9 以降は、小文字の `list[int]`、`dict[str, float]` を直接書けます。この教材では、小文字で書きます。古い書き方を見かけたら、「同じ意味」と読み替えてください。

### やってみよう

`names: list[str] = ["A", "B"]` と、`ages: dict[str, int] = {"A": 20, "B": 21}` を作ってみましょう。

## 「値が無い」かもしれない：`X | None`

関数が、「見つかれば値を返し、見つからなければ `None` を返す」ことがあります（`None` は、「何もない」を表す特別な値です。第1部 第5回「辞書と集合」の `.get()` で出てきました）。このときは、**`型 | None`** と書きます。`|` は、「または」の意味です。

```python
def find_first_even(numbers: list[int]) -> int | None:
    """最初の偶数を返す。無ければ None"""
    for n in numbers:
        if n % 2 == 0:
            return n
    return None

print(find_first_even([3, 5, 8, 10]))
print(find_first_even([3, 5, 7]))
```

`int | None` は、「`int` か `None` のどちらか」という意味です。`|` で型をつなげる書き方は、**Python 3.10 以降**で使えます（Colab は新しい版なので使えます）。`str | int` のように、`None` 以外の組み合わせにも使えます。

昔の書き方に、`from typing import Optional` で、`Optional[int]` と書くものがあります。`int | None` と同じ意味です。古い解説や、他人のコードでよく見かけるので、読めるようにしておきましょう。Optional は英語で「省略できる」という意味ですが、ここでは「`None` でもよい」という意味で、「省略できる引数」という意味ではありません。引数を省略できるかどうかは、型ヒントではなく、初期値があるかどうか（このあとの「引数の初期値と型ヒント」）で決まります。

```python
from typing import Optional

def find_first_odd(numbers: list[int]) -> Optional[int]:     # int | None と同じ意味
    for n in numbers:
        if n % 2 == 1:
            return n
    return None

print(find_first_odd([2, 4, 5]))
```

## 引数の初期値と型ヒント

引数に初期値があるときは、`引数名: 型 = 初期値` と書きます（`=` の前後に空白を入れるのが、ふつうの書き方です）。

```python
def greet(name: str, greeting: str = "こんにちは") -> str:
    return greeting + "、" + name + "さん"

print(greet("田中"))
print(greet("田中", greeting="こんばんは"))
```

初期値が `None` のときは、型ヒントも `str | None` のように、`None` を含めます。

```python
def greet_maybe(name: str | None = None) -> str:
    if name is None:                    # None かどうかは、is None で調べる
        return "こんにちは、どなたか"
    return "こんにちは、" + name + "さん"

print(greet_maybe())
print(greet_maybe("鈴木"))
```

戻り値が無い関数（`print` するだけで `return` しない関数）の戻り値は、`-> None` と書きます。

```python
def show_total(prices: list[float]) -> None:
    print("合計：", sum(prices))

show_total([100.0, 250.5])
```

## `@dataclass` と型ヒント

`@dataclass` は、第2部 第5回「クラス」で扱う道具です。`class 名前:` で、いくつかの値（属性）をひとまとめにした「自分の型」を作るときに、先頭に「`属性名: 型`」を並べるだけで、値を入れて作る仕組み（`__init__`）や、`print` したときの表示を、自動で作ってくれます。クラスをまだ読んでいなくても、「名前の付いた値をまとめる入れ物を作っている」と思って見てください。ここで書く `: 型` が、型ヒントです。

```python
from dataclasses import dataclass

@dataclass
class Student:
    name: str
    scores: list[int]
    club: str | None = None         # 初期値つき：入っていなければ None

s = Student("田中", [80, 90])
print(s)
```

`@dataclass` は、属性の名前と順番を、型ヒントの並びから読み取っています。ただし、**型そのものは、チェックしません。**

```python
bad = Student(123, "abc")       # name に int、scores に str を渡した
print(bad)
```

エラーなく作れてしまいました。ここでも、型の食い違いを見つけるのは、`mypy` のような型チェッカーの仕事です。

## 関数を渡すときの型：`Callable`

関数は、`()` を付けずに名前だけ書けば、値として、ほかの関数に渡せます（第1部 第8回「関数」の `max(words, key=len)` の `key=len` がその例です。第2部 第8回「デコレータ（@ で関数に機能を足す）」でも使います）。「関数を受け取る引数」の型ヒントは、`Callable` と書きます。ここは、軽く見るだけで構いません。

```python
from collections.abc import Callable

def apply_twice(func: Callable[[int], int], value: int) -> int:
    """int を受け取って int を返す関数 func を、2 回続けて適用する"""
    return func(func(value))

def add_ten(n: int) -> int:
    return n + 10

print(apply_twice(add_ten, 1))
```

`Callable[[int], int]` は、「`int` を 1 つ受け取って、`int` を返す関数」という意味です。`[ ]` の中の、最初の `[int]` が引数の型（複数なら `[int, str]`）、あとの `int` が戻り値の型です。

## 型チェッカー mypy で、実行する前に間違いを見つける

ここまで、型ヒントは「目印」にすぎない、と見てきました。ではここから、その目印を読んで、食い違いを教えてくれる道具を動かします。**`mypy`**（マイパイ）は、Python の型チェッカーとして、よく使われている道具です。プログラムを実行せずに、ファイルを読んで、型ヒントと矛盾している場所を見つけます。

mypy は、Colab に最初から入っているとは限らないので、`pip` で入れます（`!pip install` のやり方は、第1部 第9回「ライブラリを使う」で見ました。先頭の `!` は、「Python のコードではなく、コンピュータへの命令です」という印でした）。

```python
!pip install -q mypy
```

`-q` は、入れるときの表示を少なくする指定です。

次のセルは、Colab では何も変えません。手元のパソコンの Jupyter などで、`!pip` や、このあとの `!mypy`、`!python` が「command not found」（命令が見つからない）になるときのための準備です。いま動いている Python のある場所を、命令を探す場所（`PATH`）の最後に足しています。中身は分からなくても構いません（そうなったときは、このセルを実行してから、上の `!pip install` のセルをもう一度実行してください）。

```python
import os
import sys

os.environ["PATH"] += os.pathsep + os.path.dirname(sys.executable)
```

mypy は、**ファイル**を渡して使います。そこで、ノートブックのセルの中身を、そのままファイルに書き出す方法を使います。セルの 1 行目に **`%%writefile ファイル名`** と書くと、2 行目以降が、そのファイルに保存されます（`%%` で始まる行は、Colab（Jupyter）のセルの特別な命令で、「マジックコマンド」と呼びます）。保存先は、いまのフォルダ（Colab では、左のファイルの一覧に出てきます）です。

```python
%%writefile hint_demo.py
def add(a: int, b: int) -> int:
    return a + b

result: int = add("3", "4")
name: str = 123
```

このファイルは、型ヒントと食い違う書き方を、わざと 2 か所に入れています。mypy で調べます。

```python
!mypy hint_demo.py
```

次のような形の、日本語ではなく英語のメッセージが出ます。

```text
hint_demo.py:4: error: Argument 1 to "add" has incompatible type "str"; expected "int"  [arg-type]
hint_demo.py:4: error: Argument 2 to "add" has incompatible type "str"; expected "int"  [arg-type]
hint_demo.py:5: error: Incompatible types in assignment (expression has type "int", variable has type "str")  [assignment]
Found 3 errors in 1 file (checked 1 source file)
```

上は、mypy 2.4 での出力です。文面や行の分かれ方は、mypy の版によって変わることがあります。4 行目は、`"3"` と `"4"` の 2 つの引数それぞれについて、別の行で指摘されています。読み方は、次のとおりです。

- `hint_demo.py:4:`：ファイル名と、**行番号**。ここでは 4 行目（ファイルの中での行番号。`%%writefile` の行はファイルに入らないので、セルの 2 行目が、ファイルの 1 行目になる）
- `error:`：間違いの見つかった印
- そのあとの文：何が食い違ったか。「`add` の 1 番目（2 番目）の引数が `str` だが、`int` のはず」「`str` の変数に、`int` を入れようとした」
- 最後の行：見つかった間違いの数（ここでは 3 つ）
- 末尾の `[arg-type]` のような部分：間違いの種類の名前（AI や検索に使える）

エラーの読み方は、第1部 第13回「エラーの読み方と直し方」と同じで、行番号と、最後の文が手がかりです。

では、このファイルを直して、もう一度調べます。

```python
%%writefile hint_demo.py
def add(a: int, b: int) -> int:
    return a + b

result: int = add(3, 4)
name: str = "田中"
```

```python
!mypy hint_demo.py
```

`Success: no issues found in 1 source file` のような、問題が無かったという報告が出ます（文面は版で変わることがあります）。

> mypy は、実行前に調べるだけで、**調べて見つかった間違いを、実行時に止めることはしません**。見つかっても、`python hint_demo.py` で動かせば、動きます。「エディタの赤線や、点検の道具」のようなものと考えてください。

### やってみよう

`hint_demo.py` の `add(3, 4)` を、`add(3, "4")` に書き換えて（`%%writefile` のセルを書き換えて実行して）、`!mypy hint_demo.py` を実行し、何行目に、どんなメッセージが出るか、読んでみましょう。

## 型を「何でもいい」にする：`Any`

どうしても、型を決められない、あるいは決めたくないときは、`typing` の **`Any`**（「何でも」）を使います。

```python
from typing import Any

def show(value: Any) -> None:
    print("値：", value)

show(10)
show("abc")
show([1, 2, 3])
```

`Any` は、mypy に「ここは、型を調べなくていい」と伝える目印です。便利ですが、使いすぎると、型ヒントを書いた意味が薄れます。迷ったら、まず具体的な型を書いて、本当に必要なときだけ `Any` にします。

## 発展：`TypedDict` と `Literal`

ここは、読み飛ばしてもかまいません（発展の内容です）。

**`Literal`** は、「この値のどれか」と、値そのものを並べる型です。

```python
from typing import Literal

def set_mode(mode: Literal["read", "write"]) -> str:
    return "モード：" + mode

print(set_mode("read"))
```

`mode` に入れてよいのは、`"read"` か `"write"` の 2 つだけ、という意味です。`set_mode("delete")` と書くと、mypy が指摘します（実行はできてしまいます）。

**`TypedDict`** は、「キーの名前と、それぞれの値の型が決まっている辞書」を表します。

```python
from typing import TypedDict

class StudentRecord(TypedDict):
    name: str
    score: int

record: StudentRecord = {"name": "田中", "score": 85}
print(record["name"], record["score"])
```

見た目は、クラスに似ていますが、中身は、ふつうの辞書です。`record["scor"]` のように、キーを書き間違えると、mypy が指摘します。辞書でデータをやり取りするときに便利です。

## 型ヒントと AI

型ヒントは、AI と一緒にコードを書くときにも役立ちます。

- AI にコードを書いてもらうとき、「型ヒント付きで書いてください」と頼むと、関数が何を受け取って何を返すのかが、はっきりしたコードが返ってくる
- 自分のコードを AI に見せるとき、型ヒントが付いていると、AI が関数の使い方を取り違えにくい
- 型ヒントのない関数を、「この関数に型ヒントを付けてください」と AI に頼むのは、よい使い方。ただし、返ってきたものが正しいかは、自分で `mypy` を動かして確かめられる
- `mypy` のエラーメッセージも、英語のまま AI に貼って、「何を言っているか、日本語で説明して」と聞ける（第1部 第13回「エラーの読み方と直し方」と同じ使い方）

## 実例：成績処理のモジュールで、mypy に間違いを見つけてもらう

身近な場面として、学生の点数から平均と評価を出す、小さなプログラムを作ります。疑似データを使います。まず、型ヒント付きで書いたものを、ファイルに保存します。**このファイルには、間違いが入っています。** 実行する前に、mypy に見つけてもらいましょう。

```python
%%writefile grades.py
from dataclasses import dataclass


@dataclass
class Student:
    name: str
    scores: list[int]


def average(scores: list[int]) -> float:
    """点数のリストの平均を返す。空のときは None を返す。"""
    if not scores:
        return None
    return sum(scores) / len(scores)


def find_student(students: list[Student], name: str) -> Student | None:
    """名前で探す。いなければ None を返す。"""
    for s in students:
        if s.name == name:
            return s
    return None


def grade_label(avg: float) -> str:
    """平均点から、評価（A・B・C）を返す。"""
    if avg >= 80:
        return "A"
    elif avg >= 60:
        return "B"
    return "C"


students = [Student("田中", [80, 90]), Student("鈴木", [])]
tanaka = find_student(students, "田中")
print(tanaka.name, average(tanaka.scores))
print(grade_label("85"))
```

mypy にかけます。

```python
!mypy grades.py
```

次のような指摘が出ます（mypy 2.4 での出力です。文面や、行の分かれ方は、版で変わることがあります）。

```text
grades.py:13: error: Incompatible return value type (got "None", expected "float")  [return-value]
grades.py:36: error: Item "None" of "Student | None" has no attribute "name"  [union-attr]
grades.py:36: error: Item "None" of "Student | None" has no attribute "scores"  [union-attr]
grades.py:37: error: Argument 1 to "grade_label" has incompatible type "str"; expected "float"  [arg-type]
Found 4 errors in 1 file (checked 1 source file)
```

見つかった間違いを、1 つずつ読みます。

1. **13 行目**：`average` は `float` を返すと書いたのに、点数が空のときに `None` を返している。**型ヒントのほうが嘘**でした。空のときは `None` を返すので、戻り値は `float | None` と書くのが正しい
2. **36 行目**：`find_student` は `Student | None` を返します。`None` のとき（名前が見つからなかったとき）、`tanaka.name` は、エラーになります。**`None` の場合を調べていない**のが間違い
3. **37 行目**：`grade_label` に、数ではなく、文字列 `"85"` を渡している。`"85" >= 80` は、実行するとエラー（`TypeError`）になる

3 つとも、プログラムを実行する前に、見つかりました。直したものを、書きます。

```python
%%writefile grades.py
from dataclasses import dataclass


@dataclass
class Student:
    name: str
    scores: list[int]


def average(scores: list[int]) -> float | None:
    """点数のリストの平均を返す。空のときは None を返す。"""
    if not scores:
        return None
    return sum(scores) / len(scores)


def find_student(students: list[Student], name: str) -> Student | None:
    """名前で探す。いなければ None を返す。"""
    for s in students:
        if s.name == name:
            return s
    return None


def grade_label(avg: float) -> str:
    """平均点から、評価（A・B・C）を返す。"""
    if avg >= 80:
        return "A"
    elif avg >= 60:
        return "B"
    return "C"


students = [Student("田中", [80, 90]), Student("鈴木", [])]
for target in ["田中", "鈴木", "佐藤"]:
    student = find_student(students, target)
    if student is None:                     # 見つからなかった場合を、先に処理する
        print(target, "：名簿にいません")
        continue
    avg = average(student.scores)
    if avg is None:                         # 点数が無い場合
        print(target, "：点数がありません")
        continue
    print(target, avg, grade_label(avg))
```

```python
!mypy grades.py
```

指摘が無くなります（`Success: ...` のような文面。版で変わることがあります）。実行してみます。

```python
!python grades.py
```

田中さんは `85.0 A`、鈴木さんは点数が無い、佐藤さんは名簿にいない、と出ます。

ここで大事なのは、**型ヒントを `float | None` と正直に書いたから、mypy が「`None` の場合を処理していない」と教えてくれた**ことです。`None` が返りうる関数は、受け取る側が、`is None` で確かめる決まりにすると、`None` を忘れて起きる間違いを、減らせます。

## 例題

### 問1

次の関数に、型ヒントを付けてください。`tax_included` は、`price`（整数）と `rate`（小数、初期値 `0.1`）を受け取り、税込みの値段（小数）を返します。`first_name` は、名前のリスト（文字列のリスト）を受け取り、最初の名前を返します。空のリストなら `None` を返します。

```python
def tax_included(price, rate=0.1):
    return price * (1 + rate)

def first_name(names):
    if not names:
        return None
    return names[0]
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の関数に型ヒントを付けたいです。答えは言わずに、『初期値がある引数』と『None を返すことがある戻り値』の型ヒントの書き方を、1 つずつ、短い例で教えてください。」

### 問2

「型ヒントは、実行時にチェックされない」ことを、自分の手で確かめてください。`double(n: int) -> int` という関数（`n * 2` を返す）を作り、`double("ab")` を呼んで、結果を表示します。何が出るでしょうか。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で `n * 2` の n に文字列を渡すと何が起きますか。答えは言わずに、予想するためのヒントを 1 つください。」

### 問3

次のファイル `shop.py` を、`%%writefile` で作り、mypy で調べてください。どの行に、どんな指摘が出るかを読み、ファイルを直して、指摘が無くなるまで繰り返してください。

```text
def total(prices: list[int]) -> int:
    return sum(prices)

def discount(price: int, percent: int) -> int:
    return price * (100 - percent) / 100

print(total([100, 200, "300"]))
print(discount(1000, 20))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「mypy のエラーメッセージを貼ります。何を言っているか日本語で説明してください。ただし、直し方のコードは書かず、どこを見ればよいかだけ教えてください。」

### 問4

`@dataclass` で、本の情報を表す `Book` を作ってください。属性は、`title`（文字列）、`pages`（整数）、`translator`（文字列。翻訳者がいない本もあるので、無い場合は `None`、初期値も `None`）です。`Book` を使って、本のリストを受け取り、ページ数が最も多い本の題名を返す関数 `longest_title(books: list[Book]) -> str | None` を作ってください（リストが空なら `None`）。ファイルに書いて、mypy で調べ、指摘が無いことを確かめます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、最大値を持つ要素を探す関数を、型ヒント付きで書きたいです。答えのコードは書かずに、手順を、日本語の箇条書きで 3 つに分けて教えてください。」

## この回のポイント

- 型ヒント（`a: int`、`-> int`、`list[int]`、`dict[str, float]`、`str | None` など）は、「この型の予定」という目印で、**Python は実行時にチェックしない**。値が無いかもしれないときは `X | None`（古い書き方は `Optional[X]`）。`@dataclass` の `属性名: 型` も、型ヒント
- 型ヒントの役目は、読む人への説明、エディタの補完、そして `mypy` のような型チェッカーに、実行する前に間違いを見つけてもらうこと。`%%writefile` でファイルを作り、`!mypy ファイル名` で調べる。出力の文面は、版で変わる
- 型ヒントを正直に書く（`None` を返しうるなら `| None` と書く）と、`None` の処理忘れのような間違いを、mypy が教えてくれる。`Any`、`Callable`、`Literal`、`TypedDict` は、必要になったときに調べて使えばよい

## 解答

### 問1の解答

```python
def tax_included(price: int, rate: float = 0.1) -> float:
    return price * (1 + rate)

def first_name(names: list[str]) -> str | None:
    if not names:
        return None
    return names[0]

print(tax_included(1000))
print(first_name(["田中", "鈴木"]))
print(first_name([]))
```

引数の初期値は `rate: float = 0.1` の形です。`None` を返すことがあるので、`first_name` の戻り値は `str | None` です。`1100.0`、`田中`、`None` が出ます（小数の計算なので、`1100.0000000000002` のように、わずかな誤差が出る場合があります）。

### 問2の解答

```python
def double(n: int) -> int:
    return n * 2

print(double("ab"))
```

`abab` と出ます。`"ab" * 2` は、文字列を 2 回つなげる計算で、エラーにはなりません。型ヒントは `int` ですが、実行時にはチェックされないので、そのまま動いてしまいます。mypy にかければ、この呼び出しは指摘されます。

### 問3の解答

```python
%%writefile shop.py
def total(prices: list[int]) -> int:
    return sum(prices)

def discount(price: int, percent: int) -> int:
    return price * (100 - percent) // 100

print(total([100, 200, 300]))
print(discount(1000, 20))
```

```python
!mypy shop.py
!python shop.py
```

もとのファイルでは、5 行目で、`int` を返すと書いたのに `/`（割り算）は `float` を返すこと、7 行目で、`list[int]` に文字列 `"300"` が混ざっていることが、指摘されます（文面は版で変わります）。直したものでは、`//`（小数点以下を切り捨てる割り算）にして、`300` を数にしています。指摘は無くなり、`600` と `800` が出ます。割り算を `/` のままにして、戻り値の型を `float` に変える直し方もあります。

### 問4の解答

```python
%%writefile book.py
from dataclasses import dataclass


@dataclass
class Book:
    title: str
    pages: int
    translator: str | None = None


def longest_title(books: list[Book]) -> str | None:
    if not books:
        return None
    longest = books[0]
    for book in books:
        if book.pages > longest.pages:
            longest = book
    return longest.title


books = [Book("Python 入門", 320), Book("統計の本", 450, "鈴木"), Book("小さな本", 90)]
print(longest_title(books))
print(longest_title([]))
```

```python
!mypy book.py
!python book.py
```

指摘は無く、`統計の本` と `None` が出ます。最初の本から始めて、ページ数が多い本が見つかったら入れ替えています（第1部 第15回「AI と一緒に書く」の、最大値の求め方と同じ考え方です）。

次の回：第10回「自分のモジュールを作る」
