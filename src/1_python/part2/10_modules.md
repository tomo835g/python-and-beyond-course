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

# 教材1「Python」第2部 第10回　自分のモジュールを作る

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/1_python/part2/10_modules.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 自分の関数を `.py` ファイルに書き、`import` で別の場所から使える（`import x`、`from x import f`、`import x as y`）
- `if __name__ == "__main__":` の意味が分かり、「実行するとき」と「読み込むとき」で動きを分けられる
- フォルダにまとめた「パッケージ」の作り方と、ファイルの名前の付け方の落とし穴が分かる

## 先に済ませておく回

- 第1部 第4回「リストとタプル」
- 第1部 第5回「辞書と集合」と第7回「繰り返し」（実例で、辞書の `.items()` を `for` で回します）
- 第1部 第8回「関数」（`def`、引数、`return`）
- 第1部 第9回「ライブラリを使う」（`import`、`from … import`、`as`、`!` で始まる命令）
- 第1部 第13回「エラーの読み方と直し方」（エラーの最後の行を読む）

第2部は、興味のある回だけを読む作りです。この回も、上の回が分かれば、単独で読めます。第2部 第9回「型ヒント（型を書いて間違いを防ぐ）」でも使った `%%writefile`（セルの中身をファイルに保存する命令）は、この回でも使います。第2部 第9回を読んでいなくても、使うときに、あらためて説明します。

## なぜコードをファイルに分けるのか

プログラムが長くなると、1 つのノートブックに、関数がいくつも並びます。そのうち、次のような困りごとが出てきます。

- 別のノートブックでも同じ関数を使いたいのに、コピーして貼るしかない（直すときは、全部のコピーを直す）
- 関数が増えて、どこに何があるか、分からなくなる
- 他の人（や、未来の自分）に、「この関数を使って」と渡しにくい

そこで、関数を `.py` というファイルに分けて書き、必要な場所で `import` して使います。第1部 第9回「ライブラリを使う」で使った `random` や `statistics` も、誰かが書いた `.py` ファイルです。**自分でも、同じものを作れます。**

## モジュールとは、ただの .py ファイル

Python では、`.py` ファイル 1 つが、**モジュール**（module）です。特別な作り方はありません。関数を書いた `.py` ファイルを置けば、それが、そのまま `import` できるモジュールになります。

ファイルは、`%%writefile ファイル名` を使って作ります。セルの 1 行目に `%%writefile ファイル名` と書くと、2 行目以降が、そのファイルに保存されます（`%%` で始まる行は、Colab（Jupyter）のセルの特別な命令で、「マジックコマンド」と呼びます）。保存先は、いまのフォルダです（Colab では、左のファイルの一覧に出てきます）。この回では、小さなファイルだけを作ります。

次のセルは、Colab では何も変えません。手元のパソコンの Jupyter などで、このあとの `!python` が「command not found」（命令が見つからない）になるときのための準備です。いま動いている Python のある場所を、命令を探す場所（`PATH`）の最後に足しています。中身は分からなくても構いません。

```python
import os
import sys

os.environ["PATH"] += os.pathsep + os.path.dirname(sys.executable)
```

まず、あいさつの関数を 1 つ書いたファイル `greeting.py` を作ります。

```python
%%writefile greeting.py
def hello(name):
    return "こんにちは、" + name + "さん"
```

`Writing greeting.py` のような表示が出れば、保存できています。左のファイルの一覧にも、`greeting.py` が増えているはずです。

## import で使う：3 つの書き方

ファイル名から `.py` を取った名前が、モジュールの名前です。`greeting.py` なら、`greeting` です（`import greeting.py` とは書きません）。第1部 第9回「ライブラリを使う」で見た 3 つの書き方が、そのまま使えます。

```python
import greeting

print(greeting.hello("田中"))
```

```python
from greeting import hello

print(hello("鈴木"))
```

```python
import greeting as g

print(g.hello("佐藤"))
```

- `import greeting`：使うときは `greeting.hello(…)`
- `from greeting import hello`：必要な関数だけ取り出す。使うときは `hello(…)`
- `import greeting as g`：短い別名を付ける。使うときは `g.hello(…)`

どれも、同じ関数を使っています。

### やってみよう

`greeting.py` に、別の関数（たとえば、`bye(name)` で「さようなら、○○さん」を返す）を足したくなったら、`%%writefile greeting.py` のセルを書き換えて実行すればよいのでしょうか。やってみる前に、次の「更新されない」の節を読んでください。

## Python は、どこからモジュールを探すのか

`import greeting` と書くと、Python は、決まった場所の一覧を、順に探します。その一覧が、`sys.path` です。一覧の先頭のほうには、**いま動かしているファイルのあるフォルダ**（ノートブックなら、ふつうは、いまのフォルダ）があり、そのあとに、標準ライブラリやインストールしたライブラリの置き場が続きます。だから、いまのフォルダに置いた `greeting.py` が、見つかります。

```python
import os
import sys

# いまのフォルダが、探す場所の一覧に入っているか
print(os.getcwd() in sys.path or "" in sys.path)
print(greeting.__file__.endswith("greeting.py"))     # 読み込まれたファイル
```

`""`（空の文字列）は、「いまのフォルダ」の意味です。`greeting.__file__` には、読み込んだファイルの場所が入っています。

見つからないときは、`ModuleNotFoundError`（モジュールが見つからないエラー）になります。

```python tags=["raises-exception"]
import not_exist
```

最後の行に `No module named 'not_exist'`（`not_exist` というモジュールは無い）と出ます（文面は、Python の版で変わることがあります）。このエラーが出たら、次の 3 つを疑います。

- 名前の書き間違い（大文字・小文字も区別されます）
- ファイルが、いまのフォルダに無い（`%%writefile` のセルを、実行し忘れていないか）
- 外のライブラリなら、`!pip install` を、まだしていない（第1部 第9回「ライブラリを使う」）

探す場所を増やしたいときは、`sys.path.append("フォルダの場所")` と書きます。この回の最後の方で、Google ドライブに置くときに使います。

## 落とし穴：書き換えても、import 済みのモジュールは更新されない

ノートブックで、一番ひっかかりやすいところです。`greeting.py` の中身を、書き換えてみます。

```python
%%writefile greeting.py
def hello(name):
    return "ようこそ、" + name + "さん"
```

ファイルは、書き換わりました。もう一度、使ってみます。

```python
import greeting

print(greeting.hello("田中"))
```

`ようこそ` ではなく、**古い `こんにちは`** が出ます。Python は、一度 `import` したモジュールを、メモリーに覚えていて、2 回目の `import` では、ファイルを読み直さないからです。

（同じ理由で、このノートブックを、再起動せずに上からもう一度実行すると、この節の表示は、説明と違ってきます。すでに新しいほうが読み込まれているからです。やり直すときは、このあと説明する「再起動」をしてから、上から実行してください。）

読み直させるには、`importlib.reload` を使います。

```python
import importlib

importlib.reload(greeting)
print(greeting.hello("田中"))
```

今度は、`ようこそ` が出ました。ただし、もう 1 つ罠があります。さきほど `from greeting import hello` で取り出した `hello` は、古い関数のままです。

```python
print(hello("田中"))        # from で取り出した、古いほう
```

`from … import` は、そのときの関数を、手元の名前 `hello` に結び付けます。`reload` は、モジュールの中に新しい関数を作り直しますが、手元の `hello` は、古い関数を指したままなのです。もう一度 `from … import` を実行すれば、新しくなります。

```python
from greeting import hello

print(hello("田中"))
```

まとめると、モジュールのファイルを書き換えたら、次のどれかをします。

- `importlib.reload(モジュール)` を実行する（`from … import` で取り出していたものは、もう一度、取り出す）
- Colab のメニューの「ランタイム」から、再起動（セッションの再起動）をして、ノートブックを上から実行し直す。確実だが、変数も全部消える
- （発展）`%load_ext autoreload` と `%autoreload 2` を実行しておくと、書き換えが自動で反映される。調べてみてください

めったにありませんが、もう 1 つ知っておくと安心なことがあります。Python は、読み込みを速くするために、`__pycache__` というフォルダに、モジュールの「下ごしらえ済みの控え」を作ります。ファイルが書き換わったかどうかは、ファイルの**時刻（秒の単位）と大きさ**で見分けています。そのため、**同じ 1 秒のうちに、同じ大きさの中身に書き換える**と、`reload` しても、古いままになることがあります（手で書き換えるときには、まず起きません。「すべてのセルを実行」で、上から一気に動かしたときに起こりえます）。この回の例は、書き換える前と後で、文字の数を変えてあります。もし `reload` しても変わらないときは、1 秒以上たってから、`%%writefile` のセルを、もう一度実行してから `reload` するか、再起動してください。

```python
import importlib

importlib.invalidate_caches()
```

上のセルは、「新しくファイルを作ったのに、`import` で見つからない」ときに、Python の探した結果の覚え書きを捨てる命令です。ふつうは要りませんが、ファイルを作った直後の `import` で `ModuleNotFoundError` が出たら、試してください。

## `if __name__ == "__main__":`：実行するときと、読み込むときを分ける

`.py` ファイルは、2 通りの使い方があります。

- ほかのファイルから、`import` して使う
- 単独で、`python ファイル名` として実行する（ノートブックでは、`!python ファイル名`）

実は、Python は、ファイルの中の `__name__` という特別な変数に、「どちらの使い方か」を入れてくれます。確かめるために、次のファイルを作ります。

```python
%%writefile name_demo.py
print("このファイルの __name__ は", __name__)
```

`!python` で、単独で実行します（`!` は、「Python のコードではなく、コンピュータへの命令です」という印でした）。

```python
!python name_demo.py
```

次は、`import` で読み込みます。

```python
import name_demo
```

実行したときは `__main__`、`import` したときは、ファイルの名前（`name_demo`）が入っています。これを使うと、「単独で実行されたときだけ動く部分」を、書き分けられます。

```python
%%writefile calc.py
def double(n):
    return n * 2


if __name__ == "__main__":
    # 単独で実行したときだけ、ここが動く（動作確認や、使い方の例に使う）
    print("直接実行されました：", double(21))
```

`if __name__ == "__main__":` の行は、「このファイルが、単独で実行されているなら」という意味です。`import` では、この中は、動きません。

```python
!python calc.py
```

```python
import calc

print(calc.double(5))
```

`import` のほうでは、`直接実行されました` が出ず、`double` だけを、使えました。これが、この書き方の使い道です。「関数の部品」と「その確認用のコード」を、同じファイルに書いても、読み込んだ側には、確認用のコードが勝手に動かないので、安心です。他の人のコードで、ファイルの末尾にこの行を見かけたら、「単独で実行したときの入口」と読んでください。

### やってみよう

`calc.py` の `print` の中の `21` を、別の数に変えて（`%%writefile` のセルを書き換えて）、`!python calc.py` を実行してみましょう。`!python` は、毎回、ファイルを読み直すので、`reload` は要りません。

## モジュールの説明を書く：docstring と help()

関数の最初に書く `"""…"""`（`"` を 3 つ並べて囲んだ文字列）を、**docstring**（説明の文字列）と呼びます（第2部 第9回「型ヒント（型を書いて間違いを防ぐ）」でも出てきました）。同じものを、**ファイルの先頭**にも書けます。これが、モジュールの説明になります。書いておくと、`help()` で、自分が書いた説明が読めます（`help` は、第1部 第9回「ライブラリを使う」で見ました）。

```python
%%writefile tempconv.py
"""温度の変換をする、小さなモジュール。"""


def celsius_to_fahrenheit(c):
    """摂氏 c 度を、華氏に変えて返す。"""
    return c * 9 / 5 + 32
```

```python
import tempconv

print(tempconv.__doc__)
print(tempconv.celsius_to_fahrenheit(100))
help(tempconv.celsius_to_fahrenheit)
```

`モジュール.__doc__` で、docstring の文字列そのものを取り出せます。`help(…)` は、関数の名前と引数、そして docstring を、きれいに並べて表示します。何ヶ月かたって、自分の関数の使い方を忘れたときに、助けになります。

## 名前の落とし穴：標準ライブラリと同じ名前を付けない

自分のファイルに、`random.py` や `pandas.py` のような、**すでにあるライブラリと同じ名前**を付けてはいけません。Python は、探す場所の先頭（いまのフォルダ）を、先に見ます。そこに、同じ名前の自分のファイルがあると、本物ではなく、**自分のファイルが読み込まれてしまう**のです。

この現象を、本物の `random` を壊さないように、別のフォルダの中で、別の Python を動かして確かめます。まず、フォルダ `shadowdemo` を作り、その中に、わざと `random.py` を作ります。

```python
import os

os.makedirs("shadowdemo", exist_ok=True)       # フォルダを作る（すでにあっても、エラーにしない）
```

```python
%%writefile shadowdemo/random.py
# わざと、標準ライブラリと同じ名前にしたファイル
def hello():
    return "これは、自分で作った random.py です"
```

`%%writefile` のあとの `shadowdemo/random.py` は、「フォルダ `shadowdemo` の中の `random.py`」という意味です。次の命令は、まず `shadowdemo` に移ってから、新しい Python に `import random` をさせます（`cd` は、いるフォルダを移す命令、`&&` は、「それが成功したら、続けて」の意味です）。

```python
!cd shadowdemo && python -c "import random; print(hasattr(random, 'randint')); print(random.hello())"
```

`False` と、`これは、自分で作った random.py です` が出ました。`import random` が、標準の `random` ではなく、フォルダの中の `random.py` を読み込んだので、本物にある `randint` が、無くなっています（`hasattr` は、「その名前を持っているか」を調べる関数です）。いまのフォルダには、`random.py` が無いので、同じ確認をすると、`True` になります。

```python
!python -c "import random; print(hasattr(random, 'randint'))"
```

これが、「`random.py` を作ったら、`random.randint` が動かなくなった」という、初心者によくある困りごとの正体です。エラーは、`AttributeError`（その名前を持っていない）として出て、自分のファイルが原因だと気づきにくいのが、やっかいなところです（Python 3.13 からは、エラーの文の最後に、「標準ライブラリと同じ名前なので、名前を変えることを考えて（consider renaming）」という案内が付くようになりました。Colab の Python の版によっては、まだ出ません）。自分のファイルには、次のような名前を付けましょう。

- 標準ライブラリや、`numpy`、`pandas` などと、同じ名前を避ける（`random.py`、`math.py`、`pandas.py`、`test.py` など）
- 迷ったら、「`gradeutils`（成績の道具）」のように、用途が分かる、少し具体的な名前にする
- すでに作ってしまったら、そのファイルを消すか名前を変え、ノートブックを再起動する

## パッケージ：フォルダにまとめる

モジュールが増えたら、フォルダにまとめられます。モジュールを入れたフォルダを、**パッケージ**（package）と呼びます。フォルダには、ふつう、`__init__.py` というファイル（中身は空でもよい）を入れます。`import` するときは、`フォルダ名.ファイル名` の形で書きます。

```text
mypkg/              ← パッケージ（フォルダ）
    __init__.py     ← パッケージの目印（空でもよい）
    stats.py        ← mypkg.stats というモジュール
    labels.py       ← mypkg.labels というモジュール
```

実は、今の Python（3.3 から）では、`__init__.py` が無いフォルダも、パッケージとして `import` できます（「名前空間パッケージ」という、少し特別な使い方のための仕組みです）。それでも、ふつうのパッケージには `__init__.py` を入れておくのが、広く使われている書き方で、この回でもそうします。

すでに使ったものにも、パッケージの中のモジュールがあります。第1部 第12回「グラフ」の `import matplotlib.pyplot as plt` は、`matplotlib` というパッケージの中の、`pyplot` というモジュールを読み込んでいます。小さなパッケージを、実際に作ります。

```python
import os

os.makedirs("mypkg", exist_ok=True)
```

```python
%%writefile mypkg/__init__.py
"""練習用の、小さなパッケージ。"""
```

```python
%%writefile mypkg/shapes.py
def square_area(side):
    return side * side
```

使うときは、`from パッケージ.モジュール import 関数` と書きます。

```python
from mypkg.shapes import square_area

print(square_area(5))
```

`import mypkg.shapes` と書いて、`mypkg.shapes.square_area(5)` と使うこともできます。

パッケージの中のモジュールどうしで、お互いを `import` するときは、`from .shapes import square_area` のように、先頭に `.` を付ける**相対 import**（そうたい import）という書き方もあります（`.` は「同じフォルダの」という意味です）。他の人のコードでよく見かけます。この回では、読めるようになるだけで構いません。使わなくても、`from mypkg.shapes import …` の形で、困りません。

## 実例：成績処理の関数を、モジュールとパッケージにまとめる

身近な場面として、学生の点数から、平均と評価を出す関数を、モジュールにします。まず、1 つのファイル `gradeutils.py` にまとめます。疑似データを使います。

```python
%%writefile gradeutils.py
"""成績の処理に使う、小さな関数を集めたモジュール。"""


def average(scores):
    """点数のリストの平均を返す。空のときは None を返す。"""
    if not scores:
        return None
    return sum(scores) / len(scores)


def grade_label(avg):
    """平均点から、評価（A・B・C）を返す。"""
    if avg >= 80:
        return "A"
    elif avg >= 60:
        return "B"
    return "C"


if __name__ == "__main__":
    # 単独で実行したときだけ、動作確認をする
    print(average([80, 90]), grade_label(85))
```

別の場所（ここでは、別のセル）から、使います。

```python
import gradeutils

students = {"田中": [80, 90], "鈴木": [55, 70, 60], "佐藤": []}

for name, scores in students.items():
    avg = gradeutils.average(scores)
    if avg is None:
        print(name, "：点数がありません")
    else:
        print(name, round(avg, 1), gradeutils.grade_label(avg))
```

`avg is None` は、「`avg` が `None`（第1部 第8回「関数」で見た、「何も無い」という値）かどうか」を調べる書き方です。

ノートブックには、データと、結果を表示する部分だけが残り、関数の本体は、`gradeutils.py` に移りました。別のノートブックでも、`gradeutils.py` を同じフォルダに置けば、`import gradeutils` だけで、同じ関数が使えます。単独で実行すると、確認用の 1 行だけが動きます。

```python
!python gradeutils.py
```

関数が増えてきたら、パッケージに分けます。ここでは、「平均などを計算する `stats.py`」と、「評価を付ける `labels.py`」に分けて、`gradepkg` というパッケージにします。

```python
import os

os.makedirs("gradepkg", exist_ok=True)
```

```python
%%writefile gradepkg/__init__.py
"""成績の処理に使う、小さなパッケージ。"""
```

```python
%%writefile gradepkg/stats.py
"""平均など、点数の計算をするモジュール。"""


def average(scores):
    """点数のリストの平均を返す。空のときは None を返す。"""
    if not scores:
        return None
    return sum(scores) / len(scores)


def highest(scores):
    """点数のリストの最高点を返す。空のときは None を返す。"""
    if not scores:
        return None
    best = scores[0]
    for s in scores:
        if s > best:
            best = s
    return best
```

```python
%%writefile gradepkg/labels.py
"""評価（A・B・C）を付けるモジュール。"""


def grade_label(avg):
    """平均点から、評価（A・B・C）を返す。"""
    if avg >= 80:
        return "A"
    elif avg >= 60:
        return "B"
    return "C"
```

使ってみます。

```python
from gradepkg.stats import average, highest
from gradepkg.labels import grade_label

scores = [55, 70, 60]
avg = average(scores)
print(avg, highest(scores), grade_label(avg))
```

ファイルが、「計算」と「評価」に分かれたので、どこに何があるか、見つけやすくなりました。小さなプログラムなら、1 つのファイルで十分です。**1 つのファイルが長くなって、探しにくくなったら**、パッケージに分けることを考えます。

## Colab で、自分のモジュールを、次のセッションでも使う

Colab で、`%%writefile` で作ったファイルは、**セッションが終わると、消えます**（しばらく操作しないで放っておいたときや、ランタイムを切断・削除したときなど）。「セッションの再起動」では、変数は消えますが、ファイルは残ります。次に開いたときは、ファイルの一覧が空になっています。そこで、次のいずれかの方法を使います（この節は、読むだけです。ここでは、動かしません）。

- **ノートブックの先頭に、`%%writefile` のセルを置く**：いちばん簡単。開くたびに、上から実行すれば、ファイルが作り直される。モジュールが小さいときは、これで十分
- **自分のパソコンに `.py` を保存しておき、毎回アップロードする**：Colab の画面の左側にあるファイルの一覧から、アップロードの操作ができる（見た目は変わることがあります）。コードでは、`from google.colab import files` のあと `files.upload()` で、ファイルを選ぶ画面が出る
- **Google ドライブに置く**：ドライブを、Colab に接続（マウント）して、`.py` を置いたフォルダを、探す場所に足す。1 度置けば、どのノートブックからでも、使える

Google ドライブに置いた場合の、書き方の例です（実行にはドライブへの許可が要るので、ここでは動かしません。フォルダの名前は、自分の置いた場所に直してください）。

```text
from google.colab import drive
drive.mount("/content/drive")             # 許可を求める画面が出る

import sys
sys.path.append("/content/drive/MyDrive/mylib")    # .py を置いたフォルダ

import gradeutils                          # mylib の中の gradeutils.py が使える
```

`sys.path.append(…)` が、さきほどの「探す場所の一覧」に、フォルダを足す書き方です。これで、`import gradeutils` が、ドライブの `mylib` の中から、見つけられます。

## さらに先へ：pip でインストールできる形にする

ここまでは、「同じフォルダ（または、探す場所に足したフォルダ）に置いた、ファイル」を使いました。さらに進むと、自分のパッケージを、**`pip install` でインストールできる形**にできます。パッケージのフォルダと並べて、`pyproject.toml` という設定ファイル（パッケージの名前、版、作者などを書く）を置くと、`pip install .` のような命令で、どこからでも `import` できるようになります。作ったものを、PyPI（パイパイ。`pip install` で入れる、ライブラリの公開場所）に公開して、他の人が `pip install` できるようにすることもできます。

この教材では、ここまでは扱いません。興味が出たら、「Python パッケージ pyproject.toml 作り方」などで調べたり、AI に聞いたりしてみてください。

## 例題

### 問1

`textutils.py` を作り、文字列を大文字にして、最後に `!` を付けて返す関数 `shout(text)` を書いてください（例：`"hello"` を渡すと `"HELLO!"` を返す）。`import textutils as tu` で読み込んで、`tu.shout("hello")` を表示してください。

`%%writefile` は、セルの**1 行目**に書かないと働きません。下のセルの `# ここに書いてみよう` は消してから、書いてください。また、同じセルの 2 行目以降は、全部ファイルに入ってしまうので、`import` は、セルを 1 つ足して（画面の上のほうの「＋ コード」のようなボタンで足せます。見た目は変わることがあります）、そちらに書きます（問2〜問4も同じです）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、ノートブックの中の `%%writefile` で .py ファイルを作って、`import` する手順を、答えのコードは書かずに、3 ステップで教えてください。」

### 問2

`area.py` を作り、半径を受け取って円の面積を返す関数 `circle_area(r)` を書いてください（`math.pi` を使います）。さらに、ファイルを単独で実行したときだけ、半径 `1` の円の面積を表示するようにしてください。`!python area.py` で表示され、`import area` では、表示されないことを確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「`if __name__ == "__main__":` は、何をするものですか。例を使って、中学生にも分かるように説明してください。ただし、私の課題の答えは書かないでください。」

### 問3

`msg.py` に、`MESSAGE = "初版"` と書いて保存し、`import msg` で `msg.MESSAGE` を表示してください。そのあと、`msg.py` を `MESSAGE = "改訂版"` に書き換えて保存し、もう一度 `import msg` して、表示がどうなるか確かめてください。最後に、`importlib.reload` を使って、`改訂版` が表示されるようにしてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、`import` 済みのモジュールのファイルを書き換えても、表示が変わりません。なぜですか。答えは言わずに、調べるべきキーワードを 1 つ教えてください。」

### 問4

パッケージ `shopkit` を作ってください。`shopkit/__init__.py`（中身は docstring だけ）と、`shopkit/price.py` を作り、`price.py` に、本体価格 `price` と税率 `rate`（初期値 `0.1`）を受け取り、税込みの値段を、**四捨五入して整数**にして返す関数 `with_tax` を書きます。`from shopkit.price import with_tax` で読み込み、`with_tax(1000)` と `with_tax(980, 0.08)` を表示してください。四捨五入には `round(…)` を使います。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python のパッケージは、フォルダに何を置けばできますか。`__init__.py` の役目も教えてください。私の課題の答えのコードは書かないでください。」

## この回のポイント

- `.py` ファイルが、そのままモジュール。`%%writefile ファイル名` で作り、`import ファイル名（.py なし）`、`from … import …`、`import … as …` で使う。探すのは、いまのフォルダなど、`sys.path` の一覧。見つからないと `ModuleNotFoundError`
- 一度 `import` したモジュールは、ファイルを書き換えても更新されない。`importlib.reload(…)` か、再起動で更新する（`from … import` で取り出したものは、取り出し直す）。`if __name__ == "__main__":` の中は、`!python ファイル名` で実行したときだけ動き、`import` では動かない
- モジュールを入れたフォルダがパッケージ（ふつうは `__init__.py` を置く）で、`from パッケージ.モジュール import 関数` で使う。`random.py` のような、標準ライブラリと同じ名前のファイルを作ると、自分のファイルが先に読み込まれて壊れる。Colab のファイルは、セッションが終わると消えるので、先頭で作り直すか、ドライブに置く

## 解答

### 問1の解答

```python
%%writefile textutils.py
def shout(text):
    return text.upper() + "!"
```

```python
import textutils as tu

print(tu.shout("hello"))
```

`HELLO!` と出ます。`.upper()` は、文字列を大文字にする機能です。`import textutils as tu` のあとは、`tu.shout(…)` で使います。

### 問2の解答

```python
%%writefile area.py
import math


def circle_area(r):
    return math.pi * r * r


if __name__ == "__main__":
    print(circle_area(1))
```

```python
!python area.py
```

```python
import area

print(round(area.circle_area(2), 2))
```

`!python area.py` では、`3.141592653589793` が出ます。`import area` では、`if __name__ == "__main__":` の中は動かないので、何も表示されず、そのあとの `print` で `12.57` が出ます（モジュールの中で、`import math` もできます）。

### 問3の解答

```python
%%writefile msg.py
MESSAGE = "初版"
```

```python
import msg

print(msg.MESSAGE)
```

```python
%%writefile msg.py
MESSAGE = "改訂版"
```

```python
import msg

print(msg.MESSAGE)        # 書き換えたのに、古いまま
```

```python
import importlib

importlib.reload(msg)
print(msg.MESSAGE)
```

1 回目は `初版`、書き換えて `import` し直しても、`初版` のまま、`reload` のあとで、`改訂版` になります。モジュールの変数も、関数と同じく、`import` 済みのものが覚えられています。

### 問4の解答

```python
import os

os.makedirs("shopkit", exist_ok=True)
```

```python
%%writefile shopkit/__init__.py
"""買い物の計算をする、小さなパッケージ。"""
```

```python
%%writefile shopkit/price.py
def with_tax(price, rate=0.1):
    """税込みの値段を、四捨五入した整数で返す。"""
    return round(price * (1 + rate))
```

```python
from shopkit.price import with_tax

print(with_tax(1000))
print(with_tax(980, 0.08))
```

`1100` と `1058` が出ます。`980 * 1.08` は `1058.4` で、四捨五入すると `1058` です。なお、`round` は、厳密には四捨五入とは少し違い、ちょうど真ん中（`.5`）のときは、偶数のほうに丸めます（`round(0.5)` は `0`、`round(1.5)` は `2`）。また、小数の計算には小さな誤差があるので、ちょうど真ん中に見える値が、少しずれていることもあります。この問題の値では、どちらも関係ありません。フォルダ `shopkit` と、その中の `__init__.py` があるので、`from shopkit.price import …` の形で、`price.py` の関数が使えます。

次の回：第11回「テストを書く」
