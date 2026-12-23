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

# 教材1「Python」第2部 第8回　デコレータ（@ で関数に機能を足す）

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/1_python/part2/08_decorators.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 関数が「値」として、変数に入れたり、引数や戻り値にしたりできることが分かる
- `@` で関数に機能を付け足す「デコレータ」の仕組みが分かり、時間の計測や呼び出しの記録などを自分で書ける
- `functools.lru_cache` で、同じ計算の結果を覚えさせて、処理を速くできる

## 先に済ませておく回

- 第1部 第3回「変数と型」
- 第1部 第4回「リストとタプル」
- 第1部 第5回「辞書と集合」
- 第1部 第8回「関数」（`def`、引数、`return`、`key=len` の話）
- 第1部 第13回「エラーの読み方と直し方」（`try` / `except`）

第2部 第5回「クラス」の `@dataclass` と、第2部 第6回「クラスをもっと（継承など）」の `@property` で、「`@` の仕組みは、第2部 第8回『デコレータ』で扱う」と書きました。この回が、その続きです。第2部は、興味のある回だけを読む作りです。この回も、上の回が分かれば、単独で読めます。

## 関数は「値」：変数に入れる、渡す、返す

デコレータの話の前に、関数についての、大事な事実を確かめます。**Python では、関数も、数や文字列と同じ「値」の一つです。**

```python
def greet(name):
    return "こんにちは、" + name + "さん"

print(greet("田中"))        # () を付けると、呼び出し
print(greet)                # () を付けないと、関数そのもの
```

2 行目は、関数を呼び出さずに、関数そのものを表示しました（`<function greet at 0x…>` のように出ます。`0x` 以下は、場所を表す番号で、実行のたびに変わることがあります）。

関数そのものは、変数に入れられます。

```python
hello = greet               # () を付けない：関数そのものを、別の名前に入れる
print(hello("鈴木"))
```

`hello` と `greet` は、同じ関数を指す、2 つの名前です。

関数は、**ほかの関数の引数**にも渡せます。第1部 第8回「関数」で見た `max(words, key=len)` の `key=len` が、まさにこれです。`len` に `()` を付けずに、「この関数を使ってください」と渡していました。

```python
def apply_twice(func, value):
    """func を value に 2 回続けて適用する"""
    return func(func(value))

def add_ten(n):
    return n + 10

print(apply_twice(add_ten, 1))      # add_ten(add_ten(1))
```

`func` という引数に、関数 `add_ten` を渡しています。`def` のすぐ下の `"""…"""` は、関数の説明を書いておく文字列（docstring と呼びます）で、動きには影響しません。`apply_twice` の中では、`func(...)` と書けば、渡された関数が動きます。

関数は、**ほかの関数の戻り値**にもなれます。

```python
def choose(kind):
    if kind == "polite":
        return greet            # 関数そのものを返す
    else:
        return str.upper        # 文字列を大文字にするメソッド upper を、関数として取り出して返す

f = choose("polite")
print(f("山田"))
```

`choose("polite")` は、関数 `greet` を返したので、`f` は `greet` と同じ関数です。`f("山田")` で、呼び出せます。

### やってみよう

`apply_twice(len, "abc")` を実行してみましょう。エラーになります。なぜでしょうか（ヒント：1 回目の `len("abc")` は何を返し、2 回目の `len(...)` は何を受け取るでしょうか）。エラー文の言い回しは、Python の版で変わります。

## 関数の中の関数と、クロージャ

関数の中に、もう一つ関数を書くこともできます。これを**内側の関数**（内部関数）と呼びます。

```python
def make_greeter(greeting):
    def greeter(name):              # 内側の関数
        return greeting + "、" + name + "さん"
    return greeter                  # 内側の関数を返す

hello_greeter = make_greeter("こんにちは")
evening_greeter = make_greeter("こんばんは")

print(hello_greeter("田中"))
print(evening_greeter("田中"))
```

ここで不思議なことが起きています。`make_greeter("こんにちは")` の呼び出しは、`return` で終わっています。普通なら、引数 `greeting` は、関数が終わったら消えるはずです。ところが、返ってきた `hello_greeter` は、あとで呼んでも `"こんにちは"` を覚えています。

内側の関数は、**自分が作られたときの、外側の関数の変数を覚えている**のです。この仕組みを**クロージャ**といいます（英語の closure。外側の変数を、内側の関数に閉じ込めて持ち歩く、というイメージです）。`hello_greeter` と `evening_greeter` は、それぞれ別の `greeting` を、持ち歩いています。

「内側の関数は、外側の変数を覚えて持ち歩く」と、今は覚えれば十分です。デコレータは、この仕組みでできています。

### やってみよう

`make_greeter` を使って、`"おはよう"` のあいさつをする関数を作り、自分の名前で呼んでみましょう。

## デコレータの正体

いよいよ、デコレータです。**デコレータとは、「関数を受け取って、新しい関数を返す関数」です。** 受け取った関数に、前後の処理を付け足した、新しい関数を作るのが、よくある使い方です。

まず、付け足したい対象の関数を用意します。

```python
def add(a, b):
    return a + b

print(add(2, 3))
```

この `add` が呼ばれたときに、「呼ばれたよ」と表示する機能を、**`add` の中身を書き換えずに**付け足したいとします。デコレータを書きます。

```python
def announce(func):
    """func が呼ばれる前に、メッセージを表示する新しい関数を返す"""
    def wrapper(a, b):
        print("関数を呼びます")
        return func(a, b)           # もとの関数を呼ぶ
    return wrapper                  # 新しい関数を返す
```

`announce` は、関数 `func` を受け取ります。中で、新しい関数 `wrapper`（「包むもの」という意味です）を作り、それを返します。`wrapper` は、メッセージを表示してから、もとの `func` を呼びます。`func` は、クロージャで、覚えられています。

使ってみます。

```python
new_add = announce(add)     # add を渡して、新しい関数をもらう
print(new_add(2, 3))
```

「関数を呼びます」と表示されたあと、`5` が出ました。もとの `add` はそのままで、機能の付いた `new_add` ができました。

次のように、もとの名前に入れ直すこともできます。

```python
add = announce(add)         # add という名前を、新しい関数に付け替える
print(add(10, 20))
```

これ以降、`add(...)` と書くと、いつも、メッセージ付きの関数が動きます。

## `@` 記法：デコレータの短い書き方

「関数を作って、デコレータに通して、同じ名前に入れ直す」は、よく使うので、短い書き方があります。それが、`@` です。関数を定義する行の、すぐ上に書きます。

```python
@announce
def multiply(a, b):
    return a * b

print(multiply(4, 5))
```

`@announce` と書いたことは、`def` のあとに `multiply = announce(multiply)` と書いたことと、同じ意味です（細かな違いはありますが、ふだんは同じと考えて大丈夫です）。

大事なのは、`announce(multiply)` が動くのは、**`def` で関数を定義したときの 1 回だけ**だということです。`multiply(4, 5)` を呼ぶたびに動くのは、`announce` が返した `wrapper` のほうです。

次の 2 つは、同じ意味です。

```text
# 書き方 1：@ を使う
@announce
def multiply(a, b):
    return a * b

# 書き方 2：@ を使わない
def multiply(a, b):
    return a * b
multiply = announce(multiply)
```

これで、第2部 第5回「クラス」の `@dataclass` と、第2部 第6回「クラスをもっと（継承など）」の `@property` の `@` の意味が分かります。どちらも、「下にあるもの（クラスや関数）を、`@` の後ろの関数に通して、機能を付け足したものに置き換える」という意味です。この回の最後で、もう一度見ます。

### やってみよう

引数を 1 つ取る関数 `square(n)`（`n * n` を返す）を作り、その上に `@announce` を付けて、`square(7)` を呼んでみましょう。呼んだところで、エラーになります。なぜでしょうか。次の節で、直し方を見ます。

## どんな引数でも受け取る：`*args` と `**kwargs`

上の `announce` の `wrapper` は、`wrapper(a, b)` と、引数が 2 つに決め打ちされていました。だから、引数が 1 つの関数に使うと、エラーになります。

どんな引数の関数にも使えるデコレータにするには、**`*args`** と **`**kwargs`** を使います。第1部では扱っていないので、ここで説明します。

```python
def show_args(*args, **kwargs):
    print("args  :", args)
    print("kwargs:", kwargs)

show_args(1, 2, 3, name="田中", age=20)
```

- `*args`：名前を付けずに渡された引数（位置引数）を、**全部まとめて、タプルとして**受け取る（`args` は「引数」の意味の英語 arguments の略。名前は何でもよいが、`args` と書くのが習慣）
- `**kwargs`：`名前=値` の形で渡された引数（キーワード引数）を、**全部まとめて、辞書として**受け取る（`kwargs` は keyword arguments の略）

つまり、`*args` と `**kwargs` を並べて書けば、**どんな呼ばれ方でも、全部受け取れます。**

逆向きの使い方もあります。関数を呼ぶときに、タプルやリストの前に `*` を、辞書の前に `**` を付けると、中身が引数として**ばらして**渡されます。

```python
def add3(a, b, c):
    return a + b + c

nums = (1, 2, 3)
print(add3(*nums))          # add3(1, 2, 3) と同じ

params = {"a": 10, "b": 20, "c": 30}
print(add3(**params))       # add3(a=10, b=20, c=30) と同じ
```

この 2 つを組み合わせると、「受け取ったものを、そのまま、もとの関数に渡す」ことができます。これを使って、`announce` を書き直します。

```python
def announce(func):
    def wrapper(*args, **kwargs):       # どんな引数でも受け取る
        print("関数を呼びます")
        return func(*args, **kwargs)    # そのまま、もとの関数に渡す
    return wrapper

@announce
def square(n):
    return n * n

@announce
def greet(name, greeting="こんにちは"):
    return greeting + "、" + name + "さん"

print(square(7))
print(greet("田中", greeting="こんばんは"))
```

引数が 1 つの関数にも、キーワード引数を使う関数にも、使えました。これが、デコレータの、基本の形（ひな形）です。

```text
def デコレータ名(func):
    def wrapper(*args, **kwargs):
        （前の処理）
        result = func(*args, **kwargs)
        （後の処理）
        return result
    return wrapper
```

### やってみよう

`greet("鈴木")` のように、`greeting` を省略した呼び方も試してみましょう。

## `functools.wraps`：名前が入れ替わってしまう問題

デコレータを使うと、関数の「名前」が変わってしまう問題があります。確かめます。

```python
def square(n):
    """n の 2 乗を返す"""
    return n * n

print(square.__name__)      # 関数の名前
print(square.__doc__)       # 関数の説明（先頭に書いた文字列）
```

`__name__` は、関数が持っている名前、`__doc__` は、関数の最初に書いた説明の文字列（docstring）です。では、`announce` を通すとどうなるでしょうか。

```python
@announce
def square(n):
    """n の 2 乗を返す"""
    return n * n

print(square.__name__)
print(square.__doc__)
```

`__name__` が `wrapper` に、`__doc__` が `None`（何も無い、という値）になりました。`square` という名前が指しているのは、実は、デコレータの中で作られた `wrapper` だからです。`help(square)` で説明を見ようとしたときや、記録（ログ）に関数の名前を出したいときに、`wrapper` と出てしまい、困ります。

標準ライブラリの `functools` にある **`wraps`** を使うと、直せます。`wraps` 自身も、デコレータです。`wrapper` の上に、`@wraps(func)` と書きます。

```python
from functools import wraps

def announce(func):
    @wraps(func)                        # func の名前や説明を、wrapper に引き継ぐ
    def wrapper(*args, **kwargs):
        print("関数を呼びます")
        return func(*args, **kwargs)
    return wrapper

@announce
def square(n):
    """n の 2 乗を返す"""
    return n * n

print(square.__name__)
print(square.__doc__)
print(square(6))
```

名前も説明も、もとの `square` のものになりました。**デコレータを書くときは、`@wraps(func)` を付ける**と決めておくと、安全です。以降のデコレータは、全部、これを付けて書きます。

## 実用のデコレータ 1：実行時間を測る

ここからは、実際によく使われるデコレータを、いくつか作ります。まずは、関数の実行にかかった時間を測るものです。時間は、標準ライブラリ `time` の `perf_counter()` で測ります。呼んだ時点の時計の読みを、秒で返す関数なので、「あとの値 − 前の値」で、経過時間が分かります。

```python
import time
from functools import wraps

def timer(func):
    """関数の実行時間（秒）を表示するデコレータ"""
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__}: {elapsed:.4f} 秒")   # :.4f は「小数点以下 4 桁で表示」
        return result
    return wrapper

@timer
def slow_sum(n):
    """1 から n までを、1 つずつ足す"""
    total = 0
    for i in range(1, n + 1):
        total += i
    return total

print(slow_sum(1_000_000))
```

実行のたびに、かかった時間が表示されます（値は、環境や、そのときの混み具合で変わります）。計算の結果 `500000500000` は、変わりません。

`slow_sum` の中には、時間を測るコードは、1 行もありません。「測る」という機能を、`@timer` の 1 行で、付けたり外したりできるのが、デコレータの良いところです。

## 実用のデコレータ 2：呼び出しを記録する

どの関数が、どんな引数で呼ばれ、何を返したか。この記録（ログ）を表示するデコレータです。

```python
def log_calls(func):
    """呼び出しと、戻り値を表示するデコレータ"""
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"呼び出し：{func.__name__}  args={args}  kwargs={kwargs}")
        result = func(*args, **kwargs)
        print(f"戻り値　：{result}")
        return result
    return wrapper

@log_calls
def power(base, exponent=2):
    return base ** exponent

power(3)
power(2, exponent=10)
```

ここで `*args` と `**kwargs` を受け取っているおかげで、「どんな形で呼ばれたか」が、そのまま表示できます。（最後に、`1024` がもう一度出るのは、Colab では、セルの最後の行の値が自動で表示されるためです。）

### やってみよう

`@log_calls` と `@timer` を、同じ関数に、2 段重ねて付けてみましょう。上の `@` から順に外側になります。

```text
@log_calls
@timer
def power(base, exponent=2):
    ...
```

呼び出しの記録と、時間の表示の順番が、どうなるかを観察してください。

## 実用のデコレータ 3：呼ばれた回数を数える

関数が、何回呼ばれたかを数えるデコレータです。回数は、`wrapper` 自身に**属性**として持たせます。属性とは、`名前.属性名` の形で読み書きできる、そのものにくっつけた値のことです（関数にも、`wrapper.count = 0` のように付けられます）。

```python
def count_calls(func):
    """関数が呼ばれた回数を、count 属性に記録するデコレータ"""
    @wraps(func)
    def wrapper(*args, **kwargs):
        wrapper.count += 1
        return func(*args, **kwargs)
    wrapper.count = 0       # 最初は 0 回
    return wrapper

@count_calls
def say_hi():
    return "hi"

say_hi()
say_hi()
say_hi()
print(say_hi.count)
```

`3` と出ます。`say_hi.count` で、いつでも、回数を読めます。

## 実用のデコレータ 4：失敗したらやり直す（簡単なリトライ）

ネットワークからデータを取る処理などは、たまたま失敗することがあります。そのとき、すぐ諦めず、数回やり直すデコレータを書きます。ここでは、「最初の 2 回は失敗して、3 回目に成功する」関数を、わざと作って試します（第1部 第13回「エラーの読み方と直し方」の `try` / `except` を使います）。

```python
def retry(func):
    """失敗したら、最大 3 回まで試すデコレータ"""
    @wraps(func)
    def wrapper(*args, **kwargs):
        for attempt in range(1, 4):         # 1, 2, 3 回目
            try:
                return func(*args, **kwargs)
            except Exception as e:
                print(f"{attempt} 回目に失敗：{e}")
                if attempt == 3:
                    raise                   # 3 回目も失敗したら、エラーをそのまま出す
    return wrapper

calls = {"n": 0}        # 呼ばれた回数を数える辞書

@retry
def fetch_data():
    calls["n"] += 1
    if calls["n"] < 3:                      # 最初の 2 回は失敗する
        raise ConnectionError("つながりません")
    return "データ"

print(fetch_data())
```

ここで、第1部では扱っていない書き方が 3 つあります。

- `raise ConnectionError("つながりません")`：エラーを、わざと起こす書き方（第2部 第6回「クラスをもっと（継承など）」でも扱います）。`ConnectionError` は、「接続できなかった」ことを表す、Python に最初からあるエラーの種類
- `except Exception as e:`：`Exception` は、ほとんど全ての種類のエラーをまとめて受け取る書き方。`as e` で、起きたエラーを変数 `e` に入れる（`print` すると、エラーのメッセージが出る）
- `raise` だけ：下で説明

2 回失敗の表示のあと、3 回目で `データ` が返ります。`raise` だけを書くと、いま捕まえたエラーを、もう一度そのまま出す、という意味です。実際のプログラムでは、やり直す前に少し待つ（`time.sleep`）ことが多いですが、ここでは省略しました。

## 結果を覚えておく：`functools.lru_cache`

最後に、特に便利なデコレータを紹介します。**同じ引数で呼ばれたら、計算し直さず、前の結果を返す**ようにする、**キャッシュ**（覚えておく仕組み）です。標準ライブラリの `functools` に、`lru_cache` と `cache` があります。

効果が分かりやすい例として、フィボナッチ数（`0, 1, 1, 2, 3, 5, 8, …`。前の 2 つを足していく数）を、定義のまま書いた関数を使います。

```python
def fib(n):
    """n 番目のフィボナッチ数（定義のまま書いた版）"""
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)

print([fib(i) for i in range(10)])
```

最後の行の `[ ... for ... in ...]` は、「リストを作る短い書き方（リスト内包表記。第1部 第7回「繰り返し」）」です。`for` 文で `append` するのと、同じ結果になります。

この `fib` は、関数の中から自分自身を呼んでいます。この書き方は、**再帰**といいます。ところが、この書き方は、とても無駄が多いのです。`fib(32)` を求めるために、`fib(31)` と `fib(30)` を求め、`fib(31)` の中でも、また `fib(30)` を求め…と、同じ計算を何度も繰り返します。時間を測って、確かめます。この回の `timer`（先に作ったもの）を使います。

```python
@timer
def slow_fib():
    return fib(32)

print(slow_fib())
```

答えの `2178309` が出ました。かかった時間も表示されますが、環境によって違います。

ここに、`lru_cache` を付けます。

```python
from functools import lru_cache

@lru_cache(maxsize=None)        # 結果を、いくつでも覚える
def fast_fib(n):
    if n < 2:
        return n
    return fast_fib(n - 1) + fast_fib(n - 2)

@timer
def fast_fib_run():
    return fast_fib(32)

print(fast_fib_run())
```

同じ答えが、見た目では一瞬で出ます。`fast_fib(30)` を、一度計算したら、その結果を覚えておき、次に `fast_fib(30)` が呼ばれても、計算せずに、覚えた結果を返すからです。

「一瞬」を、数字でも確かめましょう。

```python
start = time.perf_counter()
fib(32)
slow_time = time.perf_counter() - start

fast_fib.cache_clear()          # 覚えた結果を、いったん全部消す（公平に比べるため）
start = time.perf_counter()
fast_fib(32)
fast_time = time.perf_counter() - start

print("キャッシュ付きのほうが速い：", fast_time < slow_time)
print("100 倍以上速い　　　　　　：", fast_time * 100 < slow_time)
```

どちらも `True` になります（具体的な秒数は、環境で変わるので、比べた結果だけを表示しています）。

`lru_cache` が覚えている様子は、`cache_info()` で見られます。

```python
fast_fib.cache_clear()
fast_fib(30)
info = fast_fib.cache_info()
print(info.hits, info.misses)       # 順に、hits と misses
```

`28 31` と出ます（`fast_fib(30)` を求める間に、0 から 30 までの 31 通りを一度ずつ計算し、覚えた結果を 28 回使った、ということです）。`misses` は、「覚えていなくて、実際に計算した回数」、`hits` は「覚えていた結果を返した回数」です。

Python 3.9 以降では、覚える数を制限しない場合の短い書き方として、`@cache` も使えます。

```python
from functools import cache

@cache
def fib_cached(n):
    if n < 2:
        return n
    return fib_cached(n - 1) + fib_cached(n - 2)

print(fib_cached(50))
```

`lru_cache` の `lru` は、「最も長く使われていないものから捨てる」という意味の英語の略です。`@lru_cache(maxsize=100)` のように数を決めると、覚える数が 100 を超えたとき、最も長い間使われていない結果から忘れます。

**使うときの注意が、2 つあります。**

- 引数に、辞書やリストのような、中身を変えられるものを渡すと、`TypeError` になります（覚えるときに、引数を辞書のキーのように使うためです。辞書のキーにできないものは渡せません）。数、文字列、（中にリストなどを含まない）タプルなら使えます
- 覚えている結果を返すので、**同じ引数なら、いつも同じ結果が返る関数**にだけ使います。現在時刻や、乱数、外部の最新データを返す関数に付けると、古い結果を返し続けてしまいます

### やってみよう

`fib_cached(100)` を、`print` してみましょう。キャッシュ無しの `fib(100)` を実行すると、どうなるでしょうか（実行すると、終わらなくなるので、実行はしないでください）。

## 発展：引数を取るデコレータ

ここは、読み飛ばしてもかまいません（発展の内容です）。

`@lru_cache(maxsize=100)` のように、デコレータに引数を渡したくなることがあります。たとえば、「関数を n 回繰り返す」デコレータ `repeat(n)` です。

```python
def repeat(n):
    """関数を n 回続けて呼ぶデコレータを作る"""
    def decorator(func):                # ここが、これまでのデコレータ
        @wraps(func)
        def wrapper(*args, **kwargs):
            result = None
            for _ in range(n):          # _ は「使わない変数」の習慣的な名前
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(3)
def hello():
    print("やあ")

hello()
```

「やあ」が 3 回出ました。仕組みは、3 段重ねの関数です。

1. `repeat(3)` を呼ぶ。返ってくるのは、**デコレータ**（`decorator`）。`n = 3` は、クロージャで覚えられている
2. `@repeat(3)` は、「`repeat(3)` を呼んで、返ってきたデコレータを `@` に使う」という意味になる
3. そのデコレータ `decorator` が、`hello` を受け取って、`wrapper` を返す

`@repeat(3)` は、`hello = repeat(3)(hello)` と同じです。

```python
def hello2():
    print("やあ")

hello2 = repeat(2)(hello2)      # @repeat(2) と同じ
hello2()
```

引数付きのデコレータは、「関数が 3 段」で、初めは混乱しやすいので、まずは、「`@名前(引数)` は、引数でデコレータを作ってから、それを使う」と覚えておくだけで十分です。

## `@dataclass`、`@property` などを見直す

この回で分かったことを使って、これまでに出てきた `@` を、もう一度見ます。この節は、クラス（第2部 第5回「クラス」）を使います。第2部 第5回、第6回を読んでいない人は、飛ばしてかまいません。

### `@property`

第2部 第6回「クラスをもっと（継承など）」で、`@property` を付けたメソッドは、`()` なしで、属性のように読める、と学びました。`property` は、メソッドを受け取って、「属性のように読める特別なもの」に置き換えるデコレータです。

```python
class Circle:
    def __init__(self, radius):
        self.radius = radius

    @property
    def diameter(self):         # diameter = property(diameter) と同じ
        return self.radius * 2

c = Circle(5)
print(c.diameter)       # () なしで読める
```

### `@dataclass`

第2部 第5回「クラス」の `@dataclass` は、クラスを受け取って、`__init__` や `__repr__` などのメソッドを**自動で付け足して**、返すデコレータです。デコレータは、関数だけでなく、クラスにも付けられます。

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

p = Point(3, 4)
print(p)
```

### `@staticmethod` と `@classmethod`

クラスの中で使う、あと 2 つのデコレータも、紹介します（どちらも、第2部 第5回、第6回では扱っていません）。

- `@staticmethod`：`self` を受け取らない、ただの関数を、クラスの中に置くためのもの。クラスや、その持ち物に関係する関数を、まとめて書いておきたいときに使う
- `@classmethod`：`self` の代わりに、**クラス自身**（慣習で `cls` と書く）を、最初の引数として受け取るメソッドにするもの。クラス全体にかかわる処理や、別の作り方（もう一つの「入り口」）を用意したいときに使う

```python
class Temperature:
    def __init__(self, celsius):
        self.celsius = celsius

    @staticmethod
    def is_valid(celsius):
        """絶対零度（-273.15 度）より下はあり得ない"""
        return celsius >= -273.15

    @classmethod
    def from_fahrenheit(cls, fahrenheit):
        """華氏から、Temperature を作る"""
        return cls((fahrenheit - 32) * 5 / 9)

print(Temperature.is_valid(-300))
t = Temperature.from_fahrenheit(212)
print(t.celsius)
```

`Temperature.is_valid(-300)` は、インスタンスを作らずに、クラスから直接呼べます。`from_fahrenheit` は、華氏 212 度（水が沸騰する温度）から、`Temperature` を作ります。`cls(...)` は、`Temperature(...)` を呼ぶのと同じです（`cls` は、このクラス自身です）。

どれも、「下にあるものを、機能付きのものに置き換える」という、同じ仕組みの `@` です。

## 実例：遅いデータ検索に、時間計測とキャッシュを付ける

身近な場面として、「学籍番号から、学生の名前を調べる」関数を考えます。実際には、データベースやネットワークに問い合わせるので時間がかかる、という想定で、`time.sleep`（指定した秒数だけ、待つ関数）を使って、遅い検索を真似します。

まず、疑似データと、遅い検索関数を作ります。

```python
students = {
    1001: "田中 花子",
    1002: "鈴木 太郎",
    1003: "佐藤 次郎",
}

def lookup_student(student_id):
    """学籍番号から名前を調べる（遅い問い合わせの真似）"""
    time.sleep(0.2)             # 0.2 秒かかる、という想定
    return students.get(student_id, "該当なし")

start = time.perf_counter()
print(lookup_student(1001))
print(lookup_student(1001))
print(lookup_student(1001))
elapsed = time.perf_counter() - start
print("0.5 秒以上かかった：", elapsed >= 0.5)
```

同じ人を 3 回調べると、3 回とも、同じだけ待たされます。次に、この回で作った `timer` と、`lru_cache` を、重ねて付けます。

```python
@timer                      # 外側：キャッシュの効果も含めて、時間を測る
@lru_cache(maxsize=None)    # 内側：結果を覚える
def lookup_student_fast(student_id):
    time.sleep(0.2)
    return students.get(student_id, "該当なし")

print(lookup_student_fast(1001))    # 1 回目：実際に問い合わせる
print(lookup_student_fast(1001))    # 2 回目：覚えた結果を返す
print(lookup_student_fast(1002))    # 別の番号は、また問い合わせる
print(lookup_student_fast(1001))    # もう一度：覚えた結果
```

表示された時間を見ると、1 回目と、別の番号の初回だけが、0.2 秒ほどかかり、覚えた結果を返したときは、ほぼ 0 秒です（正確な値は、環境で変わります）。

「呼び出しを数える」デコレータも、足してみましょう。`lru_cache` がちゃんと働いて、本当の問い合わせの回数が減ったことを、確かめられます。

```python
@lru_cache(maxsize=None)
@count_calls                # 本当に問い合わせた回数を数える（キャッシュの内側に置く）
def lookup_student_counted(student_id):
    return students.get(student_id, "該当なし")

ids = [1001, 1002, 1001, 1001, 1003, 1002]
for sid in ids:
    lookup_student_counted(sid)

print("呼んだ回数　　　：", len(ids))
print("実際の問い合わせ：", lookup_student_counted.__wrapped__.count)
```

6 回呼んで、実際に中の関数が動いたのは、3 回（番号が 3 種類）です。`__wrapped__` は、`lru_cache`（や、`@wraps` を付けたデコレータ）が、包む前の関数を取っておく場所です。ここでは、`count_calls` の `wrapper` を指すので、`.count` で回数が読めます。

小さなデコレータを、必要なぶんだけ重ねて、もとの関数を書き換えずに、機能を足せました。

## 例題

### 問1

次の `add_one` に、この回の `announce` のようなデコレータ `show_result` を付けたいと考えています。`show_result` は、「もとの関数を呼んで、戻り値を `結果：…` と表示し、戻り値をそのまま返す」デコレータです。`show_result` を書き、`@show_result` を `add_one` に付けて、`add_one(5)` を呼んでください（`*args`、`**kwargs`、`@wraps` を使うこと）。

```python
def add_one(n):
    return n + 1
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、関数の戻り値を表示するデコレータを書きたいです。答えのコードは書かずに、デコレータの基本の形（wrapper を返す形）を、骨組みだけ教えてください。」

### 問2

`add_one.__name__` が何になるかを、`@wraps` あり／なしの 2 通りで確かめてください。`@wraps` を付けた問1の `show_result` と、`@wraps` を付け忘れたデコレータ `bad_decorator`（中身は `show_result` と同じで、`@wraps(func)` の行だけ無いもの）を、それぞれ `add_one` に付けて比べます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python のデコレータで、wraps を付けないと関数の __name__ がどうなるか、短い例で見せてください。ただし、答えを説明する前に、私に予想を聞いてください。」

### 問3

この回で作った `count_calls` を使って、`greet(name)`（`"こんにちは、" + name` を返す）が何回呼ばれたかを数えてください。`greet` に `@count_calls` を付け、4 回呼んだあと、回数を表示します。そのあと、`@` を使わずに、`greet = count_calls(greet)` と書いても、同じように動くことも確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、@デコレータ と、関数 = デコレータ(関数) が同じ意味だというのを、短いコードで確かめたいです。答えは言わずに、ヒントを 1 つだけください。」

### 問4

`@lru_cache` を使って、「階段を 1 段または 2 段ずつ上るとき、n 段の階段の上り方が何通りあるか」を求める関数 `stairs(n)` を作ってください。ルールは、`stairs(1) = 1`、`stairs(2) = 2`、`n >= 3` では `stairs(n) = stairs(n - 1) + stairs(n - 2)` です。`stairs(40)` の値を表示してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、再帰の関数にキャッシュ（functools.lru_cache）を付けて速くしたいです。答えのコードは書かずに、再帰の関数の書き方と、lru_cache の付け方を、別々に、短く教えてください。」

## この回のポイント

- 関数は値なので、変数に入れたり、引数や戻り値にしたりできる。内側の関数は、外側の変数を覚えている（クロージャ）。デコレータは、「関数を受け取って、新しい関数を返す関数」で、`@deco` は `f = deco(f)` の短い書き方
- デコレータの基本形は、`*args` と `**kwargs` で何でも受け取り、もとの関数に渡す `wrapper` を作って返すもの。`@wraps(func)` を付けると、名前や説明が入れ替わらない。時間の計測、呼び出しの記録、回数の記録、やり直しなどを、もとの関数を書き換えずに付けられる
- `functools.lru_cache`（や `cache`）は、同じ引数の結果を覚えて、計算を省く。いつも同じ結果を返す関数にだけ使う。`@dataclass`、`@property`、`@staticmethod`、`@classmethod` も、同じ仕組みのデコレータ

## 解答

### 問1の解答

```python
from functools import wraps

def show_result(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        result = func(*args, **kwargs)
        print("結果：", result)
        return result
    return wrapper

@show_result
def add_one(n):
    return n + 1

value = add_one(5)
print(value)
```

`結果： 6` と、`6` が出ます。戻り値をそのまま返しているので、`value` にも `6` が入っています。

### 問2の解答

```python
from functools import wraps

def show_result(func):              # 問1と同じ（@wraps あり）
    @wraps(func)
    def wrapper(*args, **kwargs):
        result = func(*args, **kwargs)
        print("結果：", result)
        return result
    return wrapper

def bad_decorator(func):
    def wrapper(*args, **kwargs):       # @wraps を付け忘れた
        result = func(*args, **kwargs)
        print("結果：", result)
        return result
    return wrapper

@show_result
def add_one(n):
    return n + 1

print(add_one.__name__)

@bad_decorator
def add_one(n):
    return n + 1

print(add_one.__name__)
```

`add_one` と、`wrapper` が出ます。`@wraps` が無いと、名前が `wrapper` に入れ替わります。

### 問3の解答

```python
# 書き方 1：@ を使う
@count_calls
def greet(name):
    return "こんにちは、" + name

for name in ["A", "B", "C", "D"]:
    greet(name)

print(greet.count)

# 書き方 2：@ を使わない
def greet(name):
    return "こんにちは、" + name

greet = count_calls(greet)      # @count_calls と同じ

for name in ["A", "B", "C", "D"]:
    greet(name)

print(greet.count)
```

どちらも `4` と出ます。書き方 2 では、新しく `count_calls` を通したので、回数は 0 から数え直しになります。

### 問4の解答

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def stairs(n):
    if n <= 2:
        return n
    return stairs(n - 1) + stairs(n - 2)

print(stairs(40))
```

`165580141` と出ます。キャッシュが無くても、小さい `n` なら答えは出ますが、`n = 40` ほどになると、同じ計算を何度も繰り返して、とても遅くなります。

次の回：第9回「型ヒント（型を書いて間違いを防ぐ）」
