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

# 教材1「Python」第2部 第5回　クラス

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/1_python/part2/05_class.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 「データ」と「そのデータを扱う関数」を 1 つにまとめた、自分用の部品（クラス）を作れる
- `__init__` と `self` の意味が分かり、クラスから、中身の違うものを何個でも作れる
- `print` したときの表示を整え、`@dataclass` で、データを入れるだけのクラスを短く書ける

## 先に済ませておく回

- 第1部 第3回「変数と型」
- 第1部 第4回「リストとタプル」（`append` などのメソッド）
- 第1部 第5回「辞書と集合」
- 第1部 第8回「関数」
- 第1部 第13回「エラーの読み方と直し方」（エラーの読み方）

第2部は、興味のある回だけを読む作りです。この回も、第1部だけを済ませていれば、単独で読めます。クラスの続き（継承など）は、第2部 第6回「クラスをもっと（継承など）」で扱います。

## これまでも「オブジェクト」を使ってきた

第1部では、すでに、クラスから作られたものを使っています。まず、それを確かめましょう。

```python
numbers = [3, 1, 2]
numbers.append(10)       # リストに値を足す
print(numbers)
print(type(numbers))     # リストの「型」
```

`type(numbers)` は `<class 'list'>` と出ます。`list` は、Python があらかじめ用意している**クラス**です。クラスは、「こういう性質を持ち、こういうことができるものを作る、設計図」のようなものです。そして、設計図から作られた、実際の 1 つ 1 つを**インスタンス**（または**オブジェクト**）といいます。`numbers` は、`list` というクラスから作られたインスタンスです。

文字列も、同じです。

```python
word = "python"
print(word.upper())      # 大文字にした文字列を返す
print(type(word))
```

`.append(...)` や `.upper()` のように、`値.名前(…)` の形で呼ぶ関数を**メソッド**といいます（第1部 第4回「リストとタプル」で `append` を使いました）。pandas の `df.head()` も、`DataFrame` というクラスのメソッドです。

つまり、`list` には「中身（要素の並び）」と「できること（`append` など）」が、`str` には「中身（文字）」と「できること（`upper` など）」が、1 つにまとまっています。この回では、**こういうまとまりを、自分で作る方法**を学びます。

### やってみよう

`type({"a": 1})` と `type(3.14)` を表示して、それぞれ何というクラスか確かめてみましょう。

## なぜクラスを作るのか

貯金箱を、プログラムで扱うことを考えます。貯金箱には、持ち主の名前と、残高があります。第1部 第5回「辞書と集合」の辞書と、第1部 第8回「関数」の関数で書くと、こうなります。

```python
def make_box(owner):
    return {"owner": owner, "balance": 0}

def deposit(box, amount):
    box["balance"] += amount

box_a = make_box("青木")
deposit(box_a, 500)
print(box_a)
```

これでも動きます。ただ、「貯金箱のデータ（辞書）」と「貯金箱を扱う関数」が、別々に置いてあります。貯金箱が増えて、関数も増えていくと、「この関数は、どの辞書用だったか」「辞書のキーの綴りを間違えていないか」が分かりにくくなります。辞書のキー（`"owner"`、`"balance"`）も、あちこちの関数に散らばって書かれるので、どこかで `"balence"` と綴りを間違えると、見つけにくくなります。

**クラスは、データと、それを扱う関数を、1 つのまとまりにする仕組み**です。上と同じことを、クラスで書くと、次のようになります。持っている値（`owner` と `balance`）が 1 か所にまとまって書かれ、それを扱う関数も、すぐ下に並びます（読み方は、このあと順に説明します。今は、「まとまって見える」ことだけ感じ取ってください）。

```python
class PiggyBank:
    def __init__(self, owner):
        self.owner = owner
        self.balance = 0

    def deposit(self, amount):
        self.balance += amount

box_b = PiggyBank("伊藤")
box_b.deposit(500)
print(box_b.balance)
```

`box_b.deposit(500)` は、`numbers.append(10)` と同じ形です。「データを持っているものに、命令する」書き方になりました。

## クラスを定義する

ここからは、1 歩ずつ進みます。まず、中身が空のクラスです。

```python
class Cat:
    pass                 # 中身は、まだ何も無い（pass は「何もしない」という意味）

tama = Cat()             # クラス名(): インスタンスを作る
print(type(tama))
```

`class クラス名:` で、クラスを定義します。クラス名は、`PiggyBank` のように、単語の頭を大文字にして続ける書き方（キャメルケース）が、よく使われます。`Cat()` と、関数のように呼ぶと、`Cat` のインスタンスが 1 つできます。結果は `<class '__main__.Cat'>` と出ます（`__main__` は、「今このノートブックの中で作ったもの」という意味です）。

インスタンスには、あとから、値を付けられます。

```python
tama.name = "タマ"        # インスタンス.名前 = 値 で、値を持たせる
tama.age = 3
print(tama.name, tama.age)
```

こうして、インスタンスにくっつけた値を**属性**（アトリビュート）といいます。ただ、これだと、作るたびに `name` と `age` を付け忘れる心配があります。そこで、「作るときに、必ず属性を付ける」仕組みが要ります。それが `__init__` です。

## `__init__` と `self`

`__init__` と `self` は、初めての人が一番つまずくところです。ゆっくり読みましょう。

```python
class Cat:
    def __init__(self, name, age):
        self.name = name
        self.age = age

tama = Cat("タマ", 3)
print(tama.name, tama.age)
```

順に見ます。

- `def __init__(self, name, age):` は、クラスの中に書いた関数です。クラスの中の関数を**メソッド**と呼びます。`__init__` は名前が決まっていて、**インスタンスを作った直後に、Python が自動で呼んでくれる**特別なメソッドです（`init` は「初期化」の意味で、前後の `_` は 2 本ずつです）
- `Cat("タマ", 3)` と書くと、Python は、まず空のインスタンスを作り、それを `self` として、`__init__(self, "タマ", 3)` を呼びます。つまり、`self` には「今まさに作っている、そのインスタンス自身」が入り、`name` には `"タマ"`、`age` には `3` が入ります
- `self.name = name` は、「**このインスタンスの** `name` という属性に、引数の `name` を入れる」という意味です。左の `self.name` が属性、右の `name` が、ただの引数です。名前は同じですが、別のものです

`self` は、「自分自身」を指す名前だと思ってください。`Cat("タマ", 3)` と呼ぶとき、`self` の分は、自分では書きません（Python が自動で渡します）。そのため、`__init__` の引数は `(self, name, age)` の 3 つなのに、呼ぶときは `("タマ", 3)` の 2 つだけです。

`self` が何なのかを、目で確かめましょう。`__init__` の中で `self` を表示してみます。

```python
class Cat:
    def __init__(self, name, age):
        print("self は", self)
        self.name = name
        self.age = age

tama = Cat("タマ", 3)
print("tama は", tama)
```

`self` と `tama` が、同じものを指していることが、表示から分かります（`<__main__.Cat object at 0x…>` の後ろの数字は、メモリ上の場所で、実行のたびに変わりますが、2 行で同じ数字になります）。作っている最中の呼び名が `self`、できあがって変数 `tama` に入れた後の呼び名が `tama`、ということです。

### やってみよう

`Cat("ミケ", 5)` というインスタンスを、`mike` という名前で作って、`mike.name` と `mike.age` を表示してみましょう。`tama` の値は、変わらないままでしょうか。

## メソッドを足す

クラスには、「できること」を、メソッドとして足せます。メソッドは、第 1 引数に `self` を取る関数です。

```python
class Cat:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def meow(self):
        print(f"{self.name}：にゃあ")

    def describe(self):
        return f"{self.name}（{self.age} 歳）"

tama = Cat("タマ", 3)
tama.meow()
print(tama.describe())
```

`tama.meow()` と呼ぶと、`self` に `tama` が入ります。だから、メソッドの中の `self.name` は、`tama` の名前（`"タマ"`）になります。`self.` を付けると、**そのインスタンスが持っている属性**を、メソッドの中から読めます。

`meow` は、画面に表示するだけで、何も返しません。`describe` は、文字列を `return` で返します（第1部 第8回「関数」）。使い分けは、この後の「状態を変えるメソッド、値を返すメソッド」で、もう一度見ます。

## 同じクラスから、いくつでも作れる

クラスは設計図なので、そこから、中身の違うインスタンスを、何個でも作れます。

```python
tama = Cat("タマ", 3)
mike = Cat("ミケ", 5)
kuro = Cat("クロ", 1)

cats = [tama, mike, kuro]       # インスタンスは、リストに入れられる
for cat in cats:
    print(cat.describe())
```

それぞれのインスタンスは、自分専用の `name` と `age` を持っています。`tama.age` を変えても、`mike.age` は変わりません。

```python
tama.age = 4                    # 誕生日が来た
print(tama.age, mike.age)
```

```python
ages = []
for cat in cats:
    ages.append(cat.age)        # 1 匹ずつ、年齢をリストに足す
print(ages)
print(sum(ages) / len(ages))
```

`for` 文（第1部 第7回「繰り返し」）や、`append`、`sum`、`len`（第1部 第4回「リストとタプル」）は、いつも通り使えます。自分で作ったクラスのインスタンスも、`list` や `str` と同じように、変数に入れたり、リストに入れたりできます。

## 状態を変えるメソッド、値を返すメソッド

メソッドには、大きく 2 種類あります。貯金箱で見ましょう。

```python
class PiggyBank:
    def __init__(self, owner):
        self.owner = owner
        self.balance = 0

    def deposit(self, amount):
        """入金する（インスタンスの状態を変える）。何も返さない"""
        self.balance += amount

    def withdraw(self, amount):
        """出金する。残高が足りなければ、False を返して何もしない"""
        if amount > self.balance:
            return False
        self.balance -= amount
        return True

    def is_empty(self):
        """空かどうかを返す（状態は変えない）"""
        return self.balance == 0

box = PiggyBank("青木")
box.deposit(1000)
print(box.balance)
print(box.withdraw(300))      # 出金できたので True
print(box.withdraw(5000))     # 足りないので False
print(box.balance)
print(box.is_empty())
```

メソッドの最初の行にある `"""…"""`（引用符 3 つで囲んだ文字列）は、そのメソッドが何をするかの説明書きで、**ドキュメンテーション文字列**（docstring）といいます。動きには影響しないので、コメントのようなものだと思ってかまいません。

- `deposit` と、成功したときの `withdraw` は、**インスタンスの状態（`self.balance`）を書き換え**ます。第1部 第4回「リストとタプル」の `append` が、リストそのものを変えるのと同じです
- `is_empty` は、状態を変えずに、**調べた結果を返す**だけです。`str` の `upper` が、元の文字列は変えずに、新しい文字列を返すのと同じです

どちらの形にするかは、「呼んだ人が欲しいのは、何か」で決めます。状態を変えるメソッドの場合、`print(box.deposit(100))` のように結果を表示すると `None` が出ます。何も `return` していないからです。戻り値が欲しいのか、状態を変えたいのかを、はっきり分けておくと、使う側が迷いません。

### やってみよう

`box.deposit(200)` を実行してから、`box.balance` を表示してみましょう。`1000 - 300 + 200 = 900` になります。

## きれいに表示する：`__repr__` と `__str__`

インスタンスを、そのまま `print` すると、どうなるでしょうか。

```python
box = PiggyBank("青木")
print(box)
```

`<__main__.PiggyBank object at 0x…>` のような、人間には読みにくい表示になります。表示のされ方は、`__repr__` と `__str__` という特別なメソッドで決められます。

```python
class PiggyBank:
    def __init__(self, owner):
        self.owner = owner
        self.balance = 0

    def deposit(self, amount):
        self.balance += amount

    def __repr__(self):
        # 開発者向け。どんなインスタンスか、分かる形にする
        return f"PiggyBank(owner={self.owner!r}, balance={self.balance})"

    def __str__(self):
        # 利用者向け。print で見せたい形にする
        return f"{self.owner}さんの貯金箱：{self.balance} 円"

box = PiggyBank("青木")
box.deposit(1500)
print(box)          # __str__ が使われる
print(repr(box))    # __repr__ が使われる
print([box])        # リストの中では __repr__ が使われる
```

- `print(box)` や `str(box)` では、`__str__` が使われます
- `repr(box)` や、リストの中身の表示、コードセルの最後の値の表示では、`__repr__` が使われます
- `__str__` が無いときは、`__repr__` が代わりに使われます。まず `__repr__` だけ書けば十分です

`!r` は、f 文字列（第1部 第5回「辞書と集合」で使った `f"…{…}…"`）の中で、値を `repr` の形（文字列なら、引用符付き）で出すための印です。`__repr__` は、できれば「その表示をそのままコードとして書くと、同じものが作れる」形にし、それが難しければ、どんなインスタンスかが分かる形にするのが慣例です（この `PiggyBank` は `__init__` が `balance` を受け取らないので、厳密には前者になっていません）。

### やってみよう

`__str__` の中身を、`f"[{self.owner}] 残高 {self.balance} 円"` に変えて、`print(box)` の表示が変わることを確かめましょう。

## 同じかどうかを比べる：`__eq__`

`==` で、2 つのインスタンスを比べると、どうなるでしょうか。

```python
class Coin:
    def __init__(self, value):
        self.value = value

a = Coin(100)
b = Coin(100)
print(a == b)
```

中身は同じ `100` ですが、`False` になります。何も決めなければ、`==` は「全く同じ 1 つのインスタンスか」を調べるからです。「中身が同じなら等しい」にしたいときは、`__eq__` を書きます。

```python
class Coin:
    def __init__(self, value):
        self.value = value

    def __eq__(self, other):
        # other は、比べる相手。value が同じなら等しいとする
        return self.value == other.value

a = Coin(100)
b = Coin(100)
c = Coin(500)
print(a == b)
print(a == c)
```

`a == b` と書くと、Python が `a.__eq__(b)` を呼びます。`self` が `a`、`other` が `b` です。（この `__eq__` は、相手も `Coin` だと決めつけて `other.value` を読んでいるので、`a == 100` のように別の種類の値と比べると `AttributeError` になります。ここでは、`Coin` どうしを比べる場合だけを考えます。）

もう 1 つ、注意があります。`__eq__` を自分で書いたクラスのインスタンスは、そのままでは集合（`set`）に入れたり、辞書のキーにしたりできなくなります（第1部 第5回「辞書と集合」）。`{a}` と書くと `TypeError: unhashable type: 'Coin'` のようなエラーになります（Python 3.14 では `cannot use 'Coin' as a set element (unhashable type: 'Coin')` という形）。入れたいときは `__hash__` という特殊メソッドも書く必要がありますが、この回では扱いません。`__repr__` や `__eq__` のように、前後に `_` が 2 本ずつ付いたメソッドを、**特殊メソッド**といいます。ほかにもたくさんありますが、続きは、第2部 第6回「クラスをもっと（継承など）」で扱います。

## クラス属性とインスタンス属性

ここまでの `self.name` のような属性は、インスタンスごとに別々の値を持つので、**インスタンス属性**といいます。これに対して、クラスの直下に書いた値は、**クラス属性**といい、そのクラスの全インスタンスで共通です。

```python
class Cat:
    species = "ネコ"            # クラス属性：全員で共通

    def __init__(self, name):
        self.name = name        # インスタンス属性：1 匹ごとに別

tama = Cat("タマ")
mike = Cat("ミケ")
print(tama.species, mike.species, tama.name, mike.name)
print(Cat.species)              # クラスの名前からも読める
```

「全員に共通の決まり（消費税率、種類名など）」は、クラス属性に置くと便利です。

### 脇道：リストをクラス属性にすると危ない

クラス属性にリストのような**中身を書き換えられるもの**を置くと、全員で 1 つを共有するので、思わぬことが起きます。読み飛ばしてもかまいません。

```python
class Team:
    members = []                # 危ない：全 Team で共通のリスト

    def add(self, name):
        self.members.append(name)

team_a = Team()
team_b = Team()
team_a.add("青木")
print(team_b.members)           # team_b には、何も足していないのに…
```

`team_b.members` に `青木` が入っています。`team_a` も `team_b` も、自分の `members` を持っていないので、`self.members` と書くと、クラスの `Team.members`（1 つしかないリスト）が見つかります。`append` は、その 1 つのリストそのものを書き換えるので、全インスタンスから同じ変化が見えるのです。

なお、`tama.species = "トラ"` のように、インスタンスを通して `=` で入れた場合は、クラス属性は書き換わらず、`tama` だけのインスタンス属性が新しくできます（`mike.species` は `"ネコ"` のまま）。危ないのは、`append` のように、**クラス属性のリストの中身を書き換える**場合です。インスタンスごとに別のリストを持たせたいときは、`__init__` の中で `self.members = []` と書きます。

```python
class Team:
    def __init__(self):
        self.members = []       # インスタンスごとに、別のリストを作る

    def add(self, name):
        self.members.append(name)

team_a = Team()
team_b = Team()
team_a.add("青木")
print(team_a.members, team_b.members)
```

「**書き換えられる値は、`__init__` の中で `self.…` に入れる**」と覚えておけば、まず困りません。

## データを入れるだけなら：`@dataclass`

`PiggyBank` や `Coin` のように、「いくつかの値を持たせたい」だけのクラスは、`__init__` と `__repr__` と `__eq__` を、毎回書くのが面倒です。標準ライブラリの `dataclasses` を使うと、短く書けます。

```python
from dataclasses import dataclass

@dataclass
class Book:
    title: str
    author: str
    price: int

book1 = Book("吾輩は猫である", "夏目漱石", 500)
book2 = Book("吾輩は猫である", "夏目漱石", 500)
print(book1)
print(book1 == book2)
print(book1.price)
```

`@dataclass` の `@` は、「この下のクラスに、便利な機能を付け足す」という印です（仕組みの詳しい説明は、第2部 第8回「デコレータ（@ で関数に機能を足す）」で扱います。今は、「`@dataclass` を付けると、`__init__` と `__repr__` と `__eq__` が自動で作られる」と覚えれば十分です）。

書き方は、「`属性名: 型`」を並べるだけです。`title: str` の `: str` は、「文字列を入れる予定」という目印（型ヒント、第2部 第9回「型ヒント（型を書いて間違いを防ぐ）」で扱います）で、Python が自動でチェックはしません。ただ、`@dataclass` では、**この書き方が必須**なので、そういうものとして書いてください。

メソッドも、ふつうのクラスと同じように足せます。デフォルト値（省略したときの値）も付けられます。

```python
@dataclass
class Book:
    title: str
    author: str
    price: int
    read: bool = False          # 省略したら False

    def mark_read(self):
        self.read = True

book = Book("坊っちゃん", "夏目漱石", 400)
print(book)
book.mark_read()
print(book)
```

`read: bool = False` のように、デフォルト値を持つ属性は、持たない属性より後ろに書きます。

1 つ注意があります。上の「リストをクラス属性にすると危ない」と同じ理由で、`@dataclass` では、`tags: list = []` のように、リストをそのままデフォルト値にすることはできません（クラスを定義した時点で `ValueError: mutable default <class 'list'> for field tags is not allowed: use default_factory` というエラーになります）。インスタンスごとに空のリストを持たせたいときは、`from dataclasses import dataclass, field` としてから、`tags: list = field(default_factory=list)` と書きます（「作るたびに `list()` を呼んで、新しい空のリストを作る」という意味です）。

### やってみよう

`Book` に、`pages: int = 200` という属性を、`read` の下に足して、`print(book)` の表示がどう変わるか確かめましょう。

## よくあるエラー

クラスを書き始めたときに出やすいエラーを、わざと起こして、読み方を確かめます。読み方は、第1部 第13回「エラーの読み方と直し方」と同じで、一番下の行から読みます。

### `self` を書き忘れる

メソッドの第 1 引数の `self` を書き忘れると、どうなるでしょうか。

```python tags=["raises-exception"]
class Cat:
    def __init__(self, name):
        self.name = name

    def meow():                 # self を書き忘れた
        print("にゃあ")

tama = Cat("タマ")
tama.meow()
```

`TypeError: Cat.meow() takes 0 positional arguments but 1 was given` と出ます。「引数を 0 個取るはずなのに、1 個渡された」という意味です。`tama.meow()` と呼ぶと、Python は自動で `tama` を `self` として渡します。ところが、`meow` は引数を受け取る口（`self`）を持たないので、合わないのです。`def meow(self):` に直せば動きます。

### 引数が足りない

`__init__` が要求する引数を、渡し忘れた場合です。

```python tags=["raises-exception"]
tama = Cat()                    # name を渡していない
```

`TypeError: Cat.__init__() missing 1 required positional argument: 'name'` と出ます。「`name` が足りない」と、名前まで教えてくれています。`self` は自動で渡されるので、数えなくてかまいません。

### メソッドの中で `self.` を付け忘れる

メソッドの中で、属性を `self.` なしで書くと、ただの変数だと思われます。

```python tags=["raises-exception"]
class Cat:
    def __init__(self, name):
        self.name = name

    def meow(self):
        print(f"{name}：にゃあ")   # self. を付け忘れた

tama = Cat("タマ")
tama.meow()
```

`NameError: name 'name' is not defined. Did you mean: 'self.name'?` と出ます（後ろの `Did you mean: …`「…のことですか」は Python 3.12 以降で付く提案で、古い版では出ません）。メソッドの中の `name` は、引数でもその中で作った変数でもないので、「そんな名前は無い」と言われます。メソッドの中から、インスタンスの属性を読み書きするときは、必ず `self.name` のように書きます。

### 無い属性を読む

綴りを間違えた属性を読むと、`AttributeError` になります（辞書の `KeyError` とは別の名前です）。

```python tags=["raises-exception"]
tama = Cat("タマ")
print(tama.nmae)                # 綴りを間違えた
```

`AttributeError: 'Cat' object has no attribute 'nmae'` と出ます。「`Cat` のインスタンスには、`nmae` という属性が無い」という意味です。綴りを疑ってください。

## 実例：買い物かごを作る

身近な題材として、買い物かごを作ります。商品を入れて、合計金額を出し、中身を表示できるようにします。商品は `@dataclass` で、買い物かごは、ふつうのクラスで作ります（商品の名前と値段は、ダミーです）。

```python
from dataclasses import dataclass

@dataclass
class Item:
    name: str
    price: int          # 1 個の値段（円）
    quantity: int = 1   # 個数

    def subtotal(self):
        """この商品の小計を返す"""
        return self.price * self.quantity


class Cart:
    def __init__(self):
        self.items = []         # かごの中身。インスタンスごとに別のリスト

    def add(self, item):
        """商品をかごに入れる"""
        self.items.append(item)

    def total(self):
        """合計金額を返す"""
        result = 0
        for item in self.items:
            result += item.subtotal()
        return result

    def __str__(self):
        text = ""
        for item in self.items:
            text += f"{item.name} × {item.quantity}：{item.subtotal()} 円\n"   # \n は改行
        text += f"合計：{self.total()} 円"
        return text


cart = Cart()
cart.add(Item("ノート", 180, 3))
cart.add(Item("ボールペン", 120))
cart.add(Item("消しゴム", 90, 2))
print(cart)
```

`Cart` は、`Item` のリストを、自分の属性 `self.items` として持っています。「クラスの属性に、別のクラスのインスタンスを持たせる」のは、よくある形です。`total` は、`Item` の `subtotal` を、`for` 文で 1 つずつ足し合わせています。`__str__` では、明細を 1 行ずつ文字列 `text` に足しています（`\n` は改行を表す記号です）。`__str__` を作ってあるので、`print(cart)` で、そのまま明細が出ます。

別のかごを作っても、中身は混ざりません。

```python
cart2 = Cart()
cart2.add(Item("付箋", 200))
print(cart2.total(), cart.total())
```

### やってみよう

`cart.add(Item("定規", 150))` を足してから、`print(cart)` を実行しましょう。合計がいくらになるか、先に暗算してから確かめてください。

## 例題

### 問1

次のクラスは、勉強時間を記録する `StudyLog` です。`__init__` と `add_hours` は書いてあります。**今日までの合計時間を返す** `total` メソッドを足して、3 つの記録を入れたあと、合計を表示してください（`2.5 + 1.0 + 3.5 = 7.0` になります）。

```python
class StudyLog:
    def __init__(self, subject):
        self.subject = subject
        self.hours = []             # 1 回ごとの勉強時間（時間）

    def add_hours(self, h):
        self.hours.append(h)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python のクラスに、リストの属性の合計を返すメソッドを足したいです。答えのコードは書かずに、メソッドの第 1 引数と、属性の読み方のヒントを 1 つだけください。」

### 問2

問1の `StudyLog` に、`print` したときに `数学：3 回、合計 7.0 時間` の形で表示される `__str__` を足してください。`"数学"` の `StudyLog` に、`2.5`、`1.0`、`3.5` を入れて、`print` で確かめます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python のクラスで、print したときの表示を決める特殊メソッドの名前と、戻り値の型を教えてください。コード全体は書かないでください。」

### 問3

`@dataclass` で、`Student` クラスを作ってください。属性は、`name`（文字列）、`score`（整数）、`passed`（真偽値、デフォルトは `False`）です。さらに、「`score` が 60 以上なら `passed` を `True` にする」`judge` メソッドを足し、`Student("青木", 72)` と `Student("伊藤", 55)` に `judge` を呼んで、`print` してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の dataclass で、デフォルト値のある属性と、その属性を書き換えるメソッドを持つクラスを書きたいです。答えは言わずに、書く順番だけ教えてください。」

### 問4

銀行口座 `Account` クラスを作ってください。`owner` と `balance`（最初は `0`）を持ち、`deposit(amount)`（入金）と `withdraw(amount)`（出金）メソッドを持ちます。`withdraw` は、残高が足りないとき、残高を変えずに `False` を返し、出金できたら `True` を返します。`Account("青木")` に `1000` 円を入金し、`300` 円と `2000` 円を出金しようとして、それぞれの結果と、最後の残高を表示してください。2 つ目の口座 `Account("伊藤")` を作って、残高が `0` のままであることも確かめます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、残高が足りないと出金できない銀行口座クラスを作りたいです。答えのコードは書かずに、deposit と withdraw の中で、それぞれ何をするかを、日本語の手順で教えてください。」

## この回のポイント

- クラスは、データ（属性）と、それを扱う関数（メソッド）を 1 つにまとめる設計図。`list` や `str`、`DataFrame` と同じように、`インスタンス.メソッド()` で使える。`クラス名(…)` で、インスタンスをいくつでも作れ、それぞれが自分の属性を持つ
- `__init__` は、インスタンスを作った直後に、自動で呼ばれる。`self` は、そのインスタンス自身で、呼ぶときには書かず（Python が渡す）、メソッドの中で `self.属性` と書いて、属性を読み書きする。書き換えられる値（リストなど）は、クラス属性ではなく、`__init__` の中で `self.…` に入れる
- `__repr__`・`__str__` で表示を、`__eq__` で `==` の意味を決められる。データを持たせるだけのクラスは、`@dataclass` で短く書ける。`self` の書き忘れ（`TypeError`）や、引数不足（`TypeError`）、綴りの間違い（`AttributeError`）は、エラー文をそのまま読めば直せる

## 解答

### 問1の解答

```python
class StudyLog:
    def __init__(self, subject):
        self.subject = subject
        self.hours = []

    def add_hours(self, h):
        self.hours.append(h)

    def total(self):
        return sum(self.hours)

log = StudyLog("数学")
log.add_hours(2.5)
log.add_hours(1.0)
log.add_hours(3.5)
print(log.total())
```

`total` は、状態を変えず、値を返すメソッドです。`self.hours` で、このインスタンスのリストを読んで、`sum` で足しています。`7.0` と出ます。

### 問2の解答

```python
class StudyLog:
    def __init__(self, subject):
        self.subject = subject
        self.hours = []

    def add_hours(self, h):
        self.hours.append(h)

    def total(self):
        return sum(self.hours)

    def __str__(self):
        return f"{self.subject}：{len(self.hours)} 回、合計 {self.total()} 時間"

log = StudyLog("数学")
for h in [2.5, 1.0, 3.5]:
    log.add_hours(h)
print(log)
```

`数学：3 回、合計 7.0 時間` と出ます。`__str__` の中から、ほかのメソッド `self.total()` も呼べます。

### 問3の解答

```python
from dataclasses import dataclass

@dataclass
class Student:
    name: str
    score: int
    passed: bool = False

    def judge(self):
        self.passed = self.score >= 60

s1 = Student("青木", 72)
s2 = Student("伊藤", 55)
s1.judge()
s2.judge()
print(s1)
print(s2)
```

`Student(name='青木', score=72, passed=True)` と `Student(name='伊藤', score=55, passed=False)` と出ます。デフォルト値のある `passed` は、最後に書きます。`self.score >= 60` は、`True` か `False` になるので、そのまま `passed` に入れられます。

### 問4の解答

```python
class Account:
    def __init__(self, owner):
        self.owner = owner
        self.balance = 0

    def deposit(self, amount):
        self.balance += amount

    def withdraw(self, amount):
        if amount > self.balance:
            return False            # 足りない：何も変えない
        self.balance -= amount
        return True

acc = Account("青木")
acc.deposit(1000)
print(acc.withdraw(300))
print(acc.withdraw(2000))
print(acc.balance)

other = Account("伊藤")
print(other.balance)
```

`True`、`False`、`700`、`0` の順に出ます。2 回目の出金は、残高 `700` に対して `2000` なので失敗し、残高は `700` のままです。`other` は別のインスタンスなので、`acc` の入金の影響を受けず、`0` のままです。

次の回：第6回「クラスをもっと（継承など）」
