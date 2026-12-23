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

# 教材1「Python」第2部 第6回　クラスをもっと（継承など）

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/1_python/part2/06_class_more.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 既にあるクラスを土台にして、新しいクラスを作れる（継承）。メソッドの上書きと `super()` が分かる
- 「継承を使うか、部品として持たせるか」を、「is-a」「has-a」の考え方で選べる
- `@property`、`__len__` や `__lt__` などの特殊メソッド、自作のエラー（`raise`）で、クラスを使いやすくできる

## 先に済ませておく回

- 第1部 第3回「変数と型」
- 第1部 第4回「リストとタプル」（リストの `append`、`sorted` など）
- 第1部 第6回「条件分岐」
- 第1部 第7回「繰り返し」
- 第1部 第8回「関数」
- 第1部 第13回「エラーの読み方と直し方」（エラーの読み方）
- 第2部 第5回「クラス」（`class`、`__init__`、`self`、メソッド）。この回の最初に、短い復習を付けています

第2部は、興味のある回だけを読む作りです。この回も、第1部と、第2部 第5回「クラス」の内容が分かれば、単独で読めます。

## 復習：クラスの基本

第2部 第5回「クラス」の要点だけ、おさらいします。クラスは、データ（**属性**）と、それを扱う関数（**メソッド**）を 1 つにまとめた設計図です。`__init__` は、インスタンスを作った直後に自動で呼ばれ、`self` は「そのインスタンス自身」です。

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def describe(self):
        return f"{self.name}（動物）"

pochi = Animal("ポチ")
print(pochi.describe())
```

この回では、このクラスを土台にして、話を進めます。

## 継承：既にあるクラスを土台にする

「犬」や「猫」も動物なので、`name` と `describe` は、同じように欲しくなります。`Animal` をコピーして書き直すと、同じ内容が増えて、直すときに大変です。そこで、**継承**を使います。クラス名の後ろの `()` に、土台にするクラスを書きます。

```python
class Dog(Animal):          # Animal を土台にして、Dog を作る
    pass

pochi = Dog("ポチ")
print(pochi.name)
print(pochi.describe())
```

`Dog` の中には何も書いていないのに、`name` も `describe` も使えました。`Dog` は、`Animal` の `__init__` と `describe` を、**引き継いで**いるからです。土台になるクラスを**親クラス**（基底クラス）、引き継ぐ側を**子クラス**（サブクラス）といいます。ここでは、`Animal` が親、`Dog` が子です。

子クラスには、親にない機能を足せます。

```python
class Dog(Animal):
    def bark(self):
        print(f"{self.name}：わん")

pochi = Dog("ポチ")
pochi.bark()
print(pochi.describe())     # 親から引き継いだメソッドも使える
```

### やってみよう

`Animal` を土台にして `Cat` クラスを作り、`meow` メソッド（`にゃあ` と表示する）を足して、`Cat("タマ")` で動かしてみましょう。

## メソッドの上書き（オーバーライド）

親から引き継いだメソッドの動きを、子クラスで変えたいときは、同じ名前のメソッドを、子クラスの中で書き直します。これを**上書き**（オーバーライド）といいます。

```python
class Dog(Animal):
    def describe(self):                 # 親の describe を上書きする
        return f"{self.name}（犬）"

class Cat(Animal):
    def describe(self):
        return f"{self.name}（猫）"

animals = [Animal("ナナシ"), Dog("ポチ"), Cat("タマ")]
for a in animals:
    print(a.describe())
```

同じ `describe()` という呼び方なのに、`Animal` と `Dog` と `Cat` で、結果が変わりました。Python は、インスタンスのクラスから順に探して、最初に見つかった `describe` を使います。`Dog` には `describe` があるので、それが使われ、無ければ親の `Animal` のものが使われます。

## `super()`：親の `__init__` を呼ぶ

子クラスに、親にはない属性を持たせたいことがあります。たとえば、犬には「芸（trick）」を持たせたいとします。子クラスで `__init__` を書き直すと、親の `__init__` は、**自動では呼ばれなくなります**。そこで、`super().__init__(...)` で、親の `__init__` を呼びます。`super()` は、「親クラスのほうのメソッドを呼ぶ」ための書き方です（正確には、「このクラスの次に探すクラス」を指します。親が 1 つだけのこの回の例では、親クラスのことだと考えて構いません）。

```python
class Dog(Animal):
    def __init__(self, name, trick):
        super().__init__(name)      # 親の __init__ に、name の設定を任せる
        self.trick = trick          # 子クラスだけの属性

    def describe(self):
        return f"{self.name}（犬、得意技：{self.trick}）"

pochi = Dog("ポチ", "お手")
print(pochi.describe())
```

`super().__init__(name)` を書き忘れると、どうなるでしょうか。わざと忘れてみます。

```python tags=["raises-exception"]
class BadDog(Animal):
    def __init__(self, name, trick):
        self.trick = trick          # super().__init__ を書き忘れた

    def describe(self):
        return f"{self.name}（犬）"

bad = BadDog("ポチ", "お手")
print(bad.describe())
```

`AttributeError: 'BadDog' object has no attribute 'name'` と出ます（エラー文の細かい言い回しは、Python の版で少し変わります）。親の `__init__` が呼ばれず、`name` が作られなかったからです。「子クラスで `__init__` を書いたら、まず `super().__init__(…)`」と覚えておきましょう。

親のメソッドを上書きしつつ、親の処理も使いたいときにも、`super()` が使えます。

```python
class Cat(Animal):
    def describe(self):
        base = super().describe()       # 親の describe の結果を、まず取り出す
        return base + "、猫"

print(Cat("タマ").describe())
```

### やってみよう

`Cat` に、`indoor`（室内飼いかどうか、`True` か `False`）という属性を足してみましょう。`__init__(self, name, indoor)` を書いて、`super().__init__(name)` を呼び、`Cat("タマ", True).indoor` を表示します。

## `isinstance` と `issubclass`：種類を調べる

あるインスタンスが、あるクラスの仲間かどうかは、`isinstance(値, クラス)` で調べられます。

```python
pochi = Dog("ポチ", "お手")
print(isinstance(pochi, Dog))       # Dog のインスタンスか
print(isinstance(pochi, Animal))    # 親の Animal の仲間でもある
print(isinstance(pochi, Cat))       # Cat ではない
print(isinstance(3, int))           # 組み込みの型にも使える
```

子クラスのインスタンスは、親クラスの仲間でもあるので、`isinstance(pochi, Animal)` は `True` です。クラスどうしの関係は、`issubclass(子, 親)` で調べます。

```python
print(issubclass(Dog, Animal))
print(issubclass(Animal, Dog))
print(issubclass(bool, int))        # 実は、bool は int の子クラス
```

`type(pochi) == Dog` でも調べられますが、`type` は、ちょうどそのクラスかどうかしか見ません。`type(pochi) == Animal` は、`Dog` が `Animal` の子クラスでも、`False` になります。「仲間かどうか」を知りたいときは、`isinstance` を使うのが、ふつうです。

## 継承か、部品か：「is-a」と「has-a」

継承は便利ですが、何にでも使うものではありません。迷ったときの目安は、次の 2 つの言い方です。

- 「**A は B の一種だ**」と言える（犬は動物の一種）→ 継承（is-a の関係）
- 「**A は B を持っている**」と言える（買い物かごは商品を持っている）→ 部品として持たせる（has-a の関係）

has-a は、第2部 第5回「クラス」の `Cart` が `Item` のリストを属性に持っていた、あの形です。次は、`Engine`（エンジン）を例にした比べです。

```python
class Engine:
    def __init__(self, power):
        self.power = power          # 馬力

    def start(self):
        return f"エンジン（{self.power} 馬力）が始動"

class Car:
    def __init__(self, name, engine):
        self.name = name
        self.engine = engine        # 車は、エンジンを「持っている」（has-a）

    def start(self):
        return f"{self.name}：" + self.engine.start()

car = Car("試作 1 号", Engine(90))
print(car.start())
```

`class Car(Engine)` と書くこともできますが、「車はエンジンの一種」とは言えません。このように、言い方がおかしいときは、継承ではなく、属性として持たせます。迷ったら、**まずは持たせる（has-a）形で書き、「一種だ」と自然に言えるときだけ継承する**、くらいで、ひとまず十分です。継承は、親を直すと子にも影響が及ぶので、深く重ねすぎると、読みにくくなります。

## 同じ名前のメソッドで、種類ごとに違う動きをさせる

継承と上書きを使うと、「種類は違うが、同じ呼び方で使える」クラスを作れます。図形で試しましょう。どの図形にも `area`（面積）というメソッドを用意します。

```python
import math

class Shape:
    def __init__(self, name):
        self.name = name

    def area(self):
        return 0                # 親では決まらないので、仮の値

class Rectangle(Shape):
    def __init__(self, width, height):
        super().__init__("長方形")
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height

class Circle(Shape):
    def __init__(self, radius):
        super().__init__("円")
        self.radius = radius

    def area(self):
        return math.pi * self.radius ** 2

shapes = [Rectangle(3, 4), Circle(1), Rectangle(2, 5)]
for s in shapes:
    print(f"{s.name}：{s.area():.2f}")
```

`for` 文の中の `s.area()` は、1 行しか書いていませんが、長方形のときは `width * height`、円のときは `π × radius²` が使われます。呼ぶ側は、図形の種類を調べる必要がありません。「同じ呼び方（`area()`）で、種類ごとに違う動きをする」ことを、**多態性**（ポリモーフィズム）といいます。図形の種類が増えても（三角形を足すなど）、`area` を持つクラスを足せば、`for` 文のほうは書き直さなくて済みます。

```python
total = 0
for s in shapes:
    total += s.area()
print(f"面積の合計：{total:.2f}")
```

`{s.area():.2f}` の `:.2f` は、小数点以下 2 桁で表示する指定です（第1部 第3回「変数と型」の f 文字列の書式と同じです）。

### やってみよう

`Shape` を土台にして、`Triangle`（底辺 `base` と高さ `height`、面積は `底辺 × 高さ ÷ 2`）を作り、`shapes` に足して、もう一度合計を出してみましょう。

## `@property`：属性のように見せるメソッド

円の直径も、`circle.diameter` と、属性のように読めると便利です。`@property` を付けたメソッドは、`()` なしで、属性のように読めます。ここで `@` は、「この下の関数に、ある機能を付け足す」印です（第2部 第5回「クラス」の `@dataclass` と同じ書き方で、仕組みは第2部 第8回「デコレータ（@ で関数に機能を足す）」で扱います。今は、「`@property` を付けると、`()` なしで呼べる」と覚えれば十分です）。

```python
class Circle:
    def __init__(self, radius):
        self.radius = radius

    @property
    def diameter(self):
        return self.radius * 2

c = Circle(5)
print(c.diameter)           # () を付けない
```

`diameter` は、`radius` から、読むたびに計算されます。`c.radius` を変えると、`c.diameter` も、それに合わせて変わります（値が二重に持たれて、食い違うことがありません）。

```python
c.radius = 10
print(c.diameter)
```

もう 1 つの使い方は、**値のチェック**です。たとえば、年齢に負の数を入れさせたくありません。属性名の前に `_` を付けた名前（`_age`）は、「クラスの中だけで使う、内部用の名前」という慣例の印です（外からも触れますが、触らないでほしい、という合図です）。値の出し入れの窓口として `age` を用意し、入れるときにチェックします。

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age              # この行でも、下の setter が呼ばれる

    @property
    def age(self):                  # 読むとき
        return self._age

    @age.setter
    def age(self, value):           # 値を入れるとき（p.age = … と書いたとき）
        if value < 0:
            raise ValueError("年齢は 0 以上にしてください")
        self._age = value

p = Person("青木", 20)
p.age = 21
print(p.age)
```

`@age.setter` を付けたメソッドは、`p.age = 21` のように値を入れたときに呼ばれます。この中で、値を `self.age` ではなく `self._age` に入れているのは、`self.age = value` と書くと、また同じ setter が呼ばれ、それが終わりなく続いてエラーになるからです。`raise ValueError(…)` は、自分でエラーを起こす書き方です（次の節で説明します）。負の数を入れてみます。

```python tags=["raises-exception"]
p.age = -5
```

`ValueError: 年齢は 0 以上にしてください` と出ます。`__init__` の中の `self.age = age` も、この setter を通るので、`Person("伊藤", -1)` のように作る時点でも、同じエラーになります。

## 自分でエラーを起こす：`raise`

関数やメソッドの中で、「この値は受け付けられない」と判断したら、`raise` で、自分でエラーを起こせます。`raise エラーの種類("メッセージ")` と書きます。

```python
def average(scores):
    if len(scores) == 0:
        raise ValueError("点数が 1 つもありません")
    return sum(scores) / len(scores)

print(average([80, 70, 90]))
```

```python tags=["raises-exception"]
print(average([]))
```

`ValueError: 点数が 1 つもありません` と出ます。`raise` を使わなければ、`0` で割る `ZeroDivisionError` になり、「何が悪かったのか」が分かりにくくなります。`raise` を使えば、**呼んだ人に、自分の言葉で、原因を伝えられます**。値の種類が違うときは `TypeError`、値は正しい種類でも、内容がおかしいときは `ValueError`、というのが、よくある使い分けです。

エラーが起きても止まらないようにするには、`try` / `except` を使います（第1部 第13回「エラーの読み方と直し方」で習いました）。`try:` の中を実行し、エラーが起きたら、`except エラーの種類:` の中に移ります。ここでは、`except ValueError as e:` のように `as e` を付けて、起きたエラーを変数 `e` で受け取っています。`print` で `e` を表示すると、`raise` のときに書いたメッセージが出ます。

```python
try:
    print(average([]))
except ValueError as e:         # e に、エラーの内容が入る
    print("エラーを受け取りました：", e)
print("続きの処理")
```

### 自分用のエラーの種類を作る：継承の例

エラーの種類も、実は**クラス**で、`ValueError` や `TypeError` など、ふだん目にするエラーのほとんどは、`Exception` というクラスを土台にしています（`isinstance(ValueError(), Exception)` は `True` です）。自分用のエラーは、`Exception` を継承して作れます。

```python
class InsufficientFundsError(Exception):
    """残高が足りないときのエラー"""
    pass

class Wallet:
    def __init__(self, balance):
        self.balance = balance

    def pay(self, amount):
        if amount > self.balance:
            raise InsufficientFundsError(f"残高 {self.balance} 円では、{amount} 円を払えません")
        self.balance -= amount

wallet = Wallet(1000)
wallet.pay(300)
print(wallet.balance)
```

```python tags=["raises-exception"]
wallet.pay(5000)
```

`InsufficientFundsError: 残高 700 円では、5000 円を払えません` と出ます。中身が `pass` だけでも、`Exception` の機能（メッセージを持つなど）は、継承で引き継がれています。エラーに自分の名前を付けておくと、`except InsufficientFundsError:` のように、**そのエラーだけを受け取る**ことができます。

```python
try:
    wallet.pay(5000)
except InsufficientFundsError as e:
    print("払えませんでした：", e)
```

`isinstance` でも確かめられます。自作のエラーは `Exception` の仲間です。

```python
err = InsufficientFundsError("テスト")
print(isinstance(err, Exception))
print(issubclass(InsufficientFundsError, Exception))
```

## 特殊メソッド：自作のクラスを、組み込みの型のように使う

第2部 第5回「クラス」では、`__repr__`、`__str__`、`__eq__` を使いました。名前の前後に `_` が 2 本ずつ付いた特殊メソッドは、ほかにも多く、書いておくと、自作のクラスが `len` や `[ ]`、`sorted`、`+` に対応します。曲のプレイリストで試します。

### `__len__` と `__getitem__`

```python
class Playlist:
    def __init__(self, title):
        self.title = title
        self.songs = []

    def add(self, song):
        self.songs.append(song)

    def __len__(self):                  # len(playlist) で呼ばれる
        return len(self.songs)

    def __getitem__(self, index):       # playlist[0] で呼ばれる
        return self.songs[index]

pl = Playlist("作業用")
pl.add("曲 A")
pl.add("曲 B")
pl.add("曲 C")
print(len(pl))
print(pl[0])
print(pl[-1])
```

`len(pl)` と書くと、Python が `pl.__len__()` を呼び、`pl[0]` と書くと、`pl.__getitem__(0)` を呼びます。`__getitem__` を持つクラスは、`for` 文でも使えます。

```python
for song in pl:
    print(song)
```

これは、`__getitem__` が、`0, 1, 2, …` と順に呼ばれ、範囲外になったところで終わるためです（`IndexError` を合図に止まります）。繰り返しの仕組みを、きちんと自分で決めたいときは、`__iter__` というメソッドを書きます。詳しくは、第2部 第7回「イテレータとジェネレータ（for の裏側と内包表記）」で扱います。

### `__lt__`：並べ替えに対応する

`sorted` で、自作のクラスのリストを並べ替えたいとします。何も書かないと、どうなるでしょうか。

```python tags=["raises-exception"]
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score

    def __repr__(self):
        return f"Student({self.name!r}, {self.score})"

students = [Student("青木", 72), Student("伊藤", 55), Student("上田", 88)]
print(sorted(students))
```

`TypeError: '<' not supported between instances of 'Student' and 'Student'` と出ます。「`Student` どうしを `<` で比べられない」という意味です。`sorted`（第1部 第4回「リストとタプル」）は、内部で、要素どうしを `<` で比べて並べているからです。比べ方を、`__lt__`（less than、「より小さい」）で教えます。

```python
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score

    def __repr__(self):
        return f"Student({self.name!r}, {self.score})"

    def __lt__(self, other):            # self < other のとき True を返す
        return self.score < other.score

students = [Student("青木", 72), Student("伊藤", 55), Student("上田", 88)]
print(sorted(students))
print(min(students))
print(max(students))
```

`__lt__` を 1 つ書いておけば、`sorted`、`min`、`max` が使えます。`sorted(students, reverse=True)` で、逆順にもできます。

`max` は内部で `>` を使いますが、`__gt__` を書いていなくても動きました。Python は、`a > b` を `a` 側で決められないとき、左右を入れ替えた `b < a` を試し、`b.__lt__(a)` を呼ぶからです。ただし、`<=` や `>=` は、`__lt__` だけでは使えません（`students[0] <= students[1]` は `TypeError` になります）。

なお、`__lt__` のほかに、`__le__`（以下）、`__gt__`（より大きい）、`__ge__`（以上）もあります。全部を手で書くのが面倒なときは、標準ライブラリの `functools.total_ordering` という道具もあります（この回では扱いません。気になったら、AI に聞いてみてください）。

### `__add__`：`+` に対応する

`+` も、同じ仕組みです。`a + b` は、`a.__add__(b)` を呼びます。

```python
class Money:
    def __init__(self, yen):
        self.yen = yen

    def __add__(self, other):
        return Money(self.yen + other.yen)      # 新しい Money を返す

    def __repr__(self):
        return f"Money({self.yen})"

wallet_a = Money(300)
wallet_b = Money(500)
print(wallet_a + wallet_b)
```

足した結果は、新しい `Money` で、`wallet_a` と `wallet_b` は変わりません。`Money` に、`__eq__` や `__lt__` を足せば、`==` や並べ替えにも対応させられます。

## 抽象クラス（`abc`）：ひとこと

図形の例で、親の `Shape.area` は、「仮の値 `0`」を返していました。「子クラスは、必ず `area` を書いてください」と決めたいときは、標準ライブラリの `abc`（抽象基底クラス）という仕組みを使います。`abc` を使うと、`area` を書き忘れた子クラスは、インスタンスを作る時点でエラーになります。この回では使い方までは扱いません。「そういう仕組みがある」ことだけ、覚えておいてください。必要になったら、「Python の abc で、`area` を必ず書かせるにはどうすればいいですか」と、AI に聞くと、すぐ教えてもらえます。

## 実例：図書館の貸し出し

最後に、学んだことを組み合わせます。図書館には、本、雑誌、DVD があり、それぞれ、貸出できる日数と、延滞したときの 1 日あたりの延滞料が違うとします（題材も金額も、ダミーです）。

- 共通のこと（題名、貸出日数、延滞料の計算）は、親クラス `LibraryItem` に書く
- 種類ごとの違い（貸出日数、延滞料の単価）は、子クラスで上書きする
- 延滞日数が負の数のようなおかしな値は、`raise ValueError` ではじく
- 自作のエラー `ItemNotAvailableError` で、「貸出中の物は借りられない」を表す
- `LibraryItem` の並べ替えは、題名順にする（`__lt__`）

```python
class ItemNotAvailableError(Exception):
    """すでに貸出中のものを借りようとしたときのエラー"""
    pass


class LibraryItem:
    loan_days = 14          # 貸出日数（子クラスで上書きする）
    fee_per_day = 10        # 延滞料（円 / 日）

    def __init__(self, title):
        self.title = title
        self.on_loan = False

    def borrow(self):
        if self.on_loan:
            raise ItemNotAvailableError(f"『{self.title}』は貸出中です")
        self.on_loan = True

    def give_back(self):
        self.on_loan = False

    def late_fee(self, days_late):
        if days_late < 0:
            raise ValueError("延滞日数は 0 以上にしてください")
        return days_late * self.fee_per_day

    def __lt__(self, other):
        return self.title < other.title

    def __repr__(self):
        return f"{type(self).__name__}({self.title!r})"


class Book(LibraryItem):
    loan_days = 14
    fee_per_day = 10


class Magazine(LibraryItem):
    loan_days = 7
    fee_per_day = 20


class DVD(LibraryItem):
    loan_days = 3
    fee_per_day = 100
    # late_fee は、親のものをそのまま使う


items = [Book("星の旅"), DVD("海の記録"), Magazine("週刊 科学"), Book("朝の散歩")]

for item in sorted(items):                  # 題名順（__lt__ を使う）
    print(item, f"貸出 {item.loan_days} 日、5 日延滞で {item.late_fee(5)} 円")
```

ここで `loan_days = 14` のように、クラスの直下に書いた値は、第2部 第5回「クラス」で出てきた**クラス属性**です（そのクラスの全インスタンスで共通の値）。子クラスで同じ名前の値を書くと、親の値を上書きできます。`self.fee_per_day` と書くと、`Book` なら 10、`DVD` なら 100 が使われます。`late_fee` は、親に 1 つだけ書いてあり、子クラスは、そのまま使っています。`__repr__` の `type(self).__name__` は、そのインスタンスのクラスの名前（`Book` など）です。

なお、ここでの「題名順」は、文字列を `<` で比べた順、つまり文字の番号（文字コード）の順です。漢字の題名は、読み（五十音）の順には並びません（上の結果も、「ほし」「あさ」「うみ」「しゅうかん」の順です）。読みの順にしたいときは、読みがなの属性を別に持たせて、それで比べます。

借りる動作も確かめます。

```python
book = items[0]
book.borrow()
print(book.on_loan)

try:
    book.borrow()                       # 2 回目は、貸出中なのでエラー
except ItemNotAvailableError as e:
    print("借りられませんでした：", e)

book.give_back()
print(book.on_loan)
```

延滞日数に負の数を渡すと、`ValueError` です。

```python tags=["raises-exception"]
print(items[1].late_fee(-2))
```

### やってみよう

`LibraryItem` を土台にして、`Newspaper`（貸出日数 1、延滞料 5 円）を作り、`Newspaper("今日の新聞").late_fee(3)` を表示してみましょう（`3 × 5 = 15` になります）。

## 例題

### 問1

下の `Animal` を土台にして、`Bird` クラスを作ってください。`describe` を上書きして、`スズメ（鳥）` の形の文字列を返すようにします（`"スズメ"` の部分は、`self.name` を使います）。`Bird("スズメ")` を作って、`describe()` の結果を表示してください。

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def describe(self):
        return f"{self.name}（動物）"
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、親クラスのメソッドを子クラスで上書きする書き方を知りたいです。答えのコードは書かずに、子クラスの書き出しの形だけ、ヒントを 1 つください。」

### 問2

問1の `Animal` を土台にして、`Parrot` クラスを作ってください。`__init__(self, name, word)` で、`super().__init__(name)` を呼び、`word`（覚えた言葉）も持たせます。`speak` メソッドで、`ポロン：こんにちは` の形で表示します（`ポロン` は名前、`こんにちは` は `word`）。`Parrot("ポロン", "こんにちは")` で試してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の super().__init__() は、何のために書くのですか。コードは書かず、書かなかったときに何が起きるかを、短く教えてください。」

### 問3

`Rectangle`（長方形）のクラスを作ってください。`width` と `height` を持ち、`area`（面積）を返すメソッドを持ちます。さらに `__lt__` を書いて、面積が小さい順に並べ替えられるようにし、`Rectangle(3, 4)`、`Rectangle(1, 2)`、`Rectangle(5, 1)` を `sorted` で並べて、`width`、`height` を順に表示してください（面積は `12`、`2`、`5` なので、`1×2`、`5×1`、`3×4` の順になります）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、自作クラスのリストを sorted で並べ替えたいです。答えのコードは書かずに、どの特殊メソッドを書けばよいか、そのメソッドの引数と戻り値の形を教えてください。」

### 問4

`@property` と `raise` を使って、`Temperature`（温度）クラスを作ってください。`celsius`（摂氏）を持ち、値を入れるときに、`-273.15` より小さいと `ValueError` を起こします（そんな低い温度は無いからです）。さらに、`fahrenheit`（華氏）を、`@property` で読めるようにします（`華氏 = 摂氏 × 9 ÷ 5 + 32`）。`Temperature(100).fahrenheit` が `212.0` になること、`Temperature(-300)` で `ValueError` になることを確かめてください（エラーのほうは、`try` / `except` で受け取ると、ノートブックが止まりません）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、値を入れるときにチェックする @property と setter の書き方を知りたいです。答えのコードは書かずに、getter と setter で、それぞれ何を書くかを手順で教えてください。」

## この回のポイント

- 継承は、`class 子(親):` で、親の属性とメソッドを引き継ぐ。同じ名前のメソッドを子クラスで書けば上書きでき、子で `__init__` を書いたら、まず `super().__init__(…)` で親を呼ぶ。「一種だ」（is-a）と言えるときは継承、「持っている」（has-a）ときは、属性として持たせる
- 同じ名前のメソッド（`area()` など）で、種類ごとに違う動きをさせると、呼ぶ側は種類を気にしなくてよい（多態性）。`isinstance` で、仲間かどうかを調べられる
- `@property` で、属性のように読め、setter で値をチェックできる。`__len__`、`__getitem__`、`__lt__`、`__add__` などを書くと、自作のクラスが `len`、`[ ]`、`sorted`、`+` に対応する。`raise ValueError(…)` で、自分の言葉でエラーを伝えられ、`Exception` を継承すれば、自作のエラーも作れる

## 解答

### 問1の解答

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def describe(self):
        return f"{self.name}（動物）"

class Bird(Animal):
    def describe(self):
        return f"{self.name}（鳥）"

bird = Bird("スズメ")
print(bird.describe())
```

`スズメ（鳥）` と出ます。`__init__` は、書かなくても、親のものが引き継がれます。

### 問2の解答

```python
class Parrot(Animal):
    def __init__(self, name, word):
        super().__init__(name)
        self.word = word

    def speak(self):
        print(f"{self.name}：{self.word}")

parrot = Parrot("ポロン", "こんにちは")
parrot.speak()
```

`ポロン：こんにちは` と出ます。`self.name` は、親の `__init__` が作った属性です。

### 問3の解答

```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height

    def __lt__(self, other):
        return self.area() < other.area()

rects = [Rectangle(3, 4), Rectangle(1, 2), Rectangle(5, 1)]
for r in sorted(rects):
    print(r.width, r.height)
```

`1 2`、`5 1`、`3 4` の順に出ます。`__lt__` で、面積を比べているので、`sorted` が使えます。

### 問4の解答

```python
class Temperature:
    def __init__(self, celsius):
        self.celsius = celsius          # setter を通る

    @property
    def celsius(self):
        return self._celsius

    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("-273.15 度より低い温度はありません")
        self._celsius = value

    @property
    def fahrenheit(self):
        return self._celsius * 9 / 5 + 32

print(Temperature(100).fahrenheit)

try:
    Temperature(-300)
except ValueError as e:
    print("エラー：", e)
```

`212.0` と、`エラー： -273.15 度より低い温度はありません` が出ます。`fahrenheit` は、setter を作っていないので、`t.fahrenheit = 50` のように、値を入れようとすると、エラーになります（読むだけの属性になります）。

次の回：第7回「イテレータとジェネレータ（for の裏側と内包表記）」
