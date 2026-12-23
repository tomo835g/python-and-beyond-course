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

# 教材1「Python」第2部 第11回　テストを書く

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/1_python/part2/11_testing.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- `assert` を使って、「この関数は、この入力ならこの結果になる」という確かめを、コードで書ける
- `pytest` で、テストのファイルをまとめて実行し、失敗の報告を読める（エラーを期待する `pytest.raises`、小数の `pytest.approx`、入力を並べる `parametrize` も使える）
- 「空のリスト、0、マイナス」などの境目の値を試して、見落としていた間違いを見つけ、直せる

## 先に済ませておく回

- 第1部 第6回「条件分岐」（`if`、`>=` と `>` の違い）
- 第1部 第7回「繰り返し」（`for`）
- 第1部 第8回「関数」（`def`、引数、`return`）
- 第1部 第9回「ライブラリを使う」（`import`、`!` で始まる命令、`!pip install`）
- 第1部 第13回「エラーの読み方と直し方」（エラーの最後の行を読む、`try` / `except`）
- 第1部 第15回「AI と一緒に書く」（AI が書いたコードを、小さく動かして確かめる）

第2部は、興味のある回だけを読む作りです。この回も、上の回が分かれば、単独で読めます。第2部 第10回「自分のモジュールを作る」で使った `%%writefile`（セルの中身をファイルに保存する命令）は、この回でも使います。第2部 第10回を読んでいなくても、使うときに、あらためて説明します。

## なぜテストを書くのか

第1部 第15回「AI と一緒に書く」では、AI が書いた「合格人数を数える関数」が、ちょうど 60 点の人を数えていない、という間違いを、小さな入力を動かして見つけました。あのとき、「答えが分かっている入力で動かして、結果を見る」ことをしました。**テスト**は、その確かめを、**コードとして書いて残しておく**ものです。

毎回、手で入力して目で確かめる代わりに、確かめをコードにしておくと、次のようにいいことがあります。

- **前に直した間違いが、また出てこないか（退行）を、すぐ確かめられる。** 関数を直したら、別の場所が壊れた、ということはよく起きます。テストがあれば、実行するだけで気づけます
- **安心して、コードを書き換えられる。** 「読みやすく書き直したい」ときに、テストが通れば、動きは変わっていないと分かります
- **AI が書いたコードを、確かめられる。** AI の書いたコードは、もっともらしく見えても、境目の値で間違えることがあります。自分で「この入力なら、この結果のはず」と書いておけば、AI のコードを、AI の説明に頼らず確かめられます
- **「何をする関数なのか」の記録になる。** テストを読めば、使い方の例が分かります

この回では、Python で最もよく使われるテストの道具の 1 つ、**pytest**（パイテスト）を使います。

## assert：「これは正しいはず」とコードに書く

まず、一番小さな道具が `assert`（アサート、「断言する」という意味）です。`assert 条件` と書くと、条件が `True` なら何も起きず、`False` なら `AssertionError` というエラーで止まります。

```python
def double(n):
    return n * 2


assert double(21) == 42
print("ここまで来ました")
```

`double(21) == 42` は `True` なので、何も起きずに次へ進み、`print` が動きます。わざと、間違った期待を書いてみます。

```python tags=["raises-exception"]
assert double(2) == 5
```

`AssertionError` が出て止まります。エラーが出るのが、「期待と違う」という知らせです。エラーに、説明の文字を付けることもできます（`assert 条件, "説明"`）。

```python tags=["raises-exception"]
assert double(2) == 5, "double(2) は 4 のはず"
```

エラーの最後の行に、書いた説明が出ます。なお、`python -O ファイル名` のように `-O`（最適化の指定）を付けて Python を動かすと、`assert` の行は**すべて取り除かれて、実行されません**。そのため、`assert` は、プログラム本体で欠かせない「入力のチェック」には使わず、主に確かめ（テスト）に使います（入力のチェックには、`if` と `raise` を使います）。

### やってみよう

`assert double(0) == 0` と `assert double(-3) == -6` を書いて、動かしてみましょう。どちらも通るはずです。次に、わざと `-6` を `-5` に変えて、エラーを見てみましょう。

## 手でテスト関数を書く

確かめが増えてきたら、`test_` で始まる名前の関数にまとめます。関数にしておくと、「何を確かめているか」に名前が付き、あとで呼び出すだけで、まとめて確かめられます。

```python
def test_double_positive():
    assert double(21) == 42


def test_double_zero():
    assert double(0) == 0


def test_double_negative():
    assert double(-3) == -6


test_double_positive()
test_double_zero()
test_double_negative()
print("全部通りました")
```

テスト関数は、**エラーが出なければ成功、出たら失敗**です。ただ、テストが増えるたびに、呼び出しの行を足すのは面倒です。しかも、1 つ失敗すると、そこで止まって、あとのテストが動きません。この「集めて、まとめて動かして、結果をまとめて報告する」仕事を、してくれるのが pytest です。

## pytest を使う

pytest は、Colab には最初から入っていることがありますが、入っているかどうかは時期によって変わり得るので、念のため `pip` で入れます（`!pip install` のやり方は、第1部 第9回「ライブラリを使う」で見ました。先頭の `!` は、「Python のコードではなく、コンピュータへの命令です」という印でした）。すでに入っていれば、「すでに入っている」という意味の表示が出るだけです。`-q` は、表示を少なくする指定です。

次のセルは、Colab では何も変えません。手元のパソコンの Jupyter などで、このあとの `!pip` や `!pytest` が「command not found」（命令が見つからない）になるときのための準備です。いま動いている Python のある場所を、命令を探す場所（`PATH`）の最後に足しています。中身は分からなくても構いません（そうなったときは、このセルを実行してから、下の `!pip install` のセルを動かしてください）。

```python
import os
import sys

os.environ["PATH"] += os.pathsep + os.path.dirname(sys.executable)
```

```python
!pip install -q pytest
```

pytest は、**ファイル**を渡して使います。そこで、テストする関数を入れた `mathtools.py` と、そのテストを書いた `test_mathtools.py` を、`%%writefile` で作ります。セルの 1 行目に `%%writefile ファイル名` と書くと、2 行目以降が、そのファイルに保存されます（`%%` で始まる行は、Colab（Jupyter）のセルの特別な命令で、「マジックコマンド」と呼びます）。保存先は、いまのフォルダです。

まず、テストされる側です。

```python
%%writefile mathtools.py
"""テストの練習に使う、小さな関数を集めたモジュール。"""


def double(n):
    return n * 2


def is_even(n):
    return n % 2 == 0


def divide(a, b):
    if b == 0:
        raise ValueError("0 では割れません")
    return a / b


def add(a, b):
    return a + b
```

次が、テストを書いたファイルです。pytest は、ファイルの中の **`test_` で始まる名前の関数**を、テストとして自動で見つけて動かします。また、ファイル名を渡さずに `!pytest` とだけ実行すると、いまのフォルダ（とその下のフォルダ）から、**`test_` で始まる名前のファイル**（`_test.py` で終わる名前も）を探して、まとめて動かします（名前の付け方が決まりです）。この回では、どのファイルを動かすかが分かるように、毎回ファイル名を渡します。

```python
%%writefile test_mathtools.py
from mathtools import double, is_even


def test_double():
    assert double(21) == 42
    assert double(0) == 0
    assert double(-3) == -6


def test_is_even():
    assert is_even(4)
    assert not is_even(7)
    assert is_even(0)
```

`from mathtools import …` は、第2部 第10回「自分のモジュールを作る」で見た、自分のファイルから関数を取り出す書き方です（`mathtools.py` から、`double` と `is_even` を取り出しています）。`assert is_even(4)` のように、`== True` を付けなくても、`True` になる式をそのまま置けます。

実行します。`!pytest` に、`-q`（表示を少なくする指定）と、テストのファイル名を渡します。

```python
!pytest -q test_mathtools.py
```

`..` のように点が 2 つ並び、最後に `2 passed`（2 つ成功）と出れば、成功です。点 1 つが、テスト関数 1 つに対応しています。最後の行の `in 0.01s` のような時間は、実行のたびに変わります。

### やってみよう

`test_mathtools.py` に、`assert is_even(-2)` の行を足して（`%%writefile` のセルを書き換えて）、`!pytest -q test_mathtools.py` を動かしてみましょう。

## 失敗したときの報告を読む

テストの本領は、失敗したときの報告です。わざと、間違った期待を書いたテストを作ります。

```python
%%writefile test_fail_demo.py
from mathtools import double


def test_double_wrong():
    result = double(21)
    assert result == 41
```

```python
!pytest -q test_fail_demo.py
```

出力は、次のような形です（pytest の版によって、細かい見た目は変わります）。

- `F`：テストが失敗した印（成功は `.`）
- `FAILURES` の下に、失敗したテストの名前（`test_double_wrong`）
- `>` で始まる行：失敗した行。ここでは `assert result == 41`
- `E` で始まる行：何が食い違ったか。`assert 42 == 41` のように、**実際の値**と**期待した値**が並ぶ
- `short test summary info` の下：失敗したテストの一覧（`FAILED test_fail_demo.py::test_double_wrong - assert 42 == 41` のように、1 行ずつ）
- 最後の行：`1 failed` のような、失敗と成功の数のまとめ

読むときは、まず `>` と `E` の行を見ます。「どのテストの、どの行が、どう食い違ったか」が、そこに書いてあります。食い違いが `assert 42 == 41` と分かれば、「`double(21)` は `42` を返している。だから、間違っているのは関数ではなく、期待の `41` のほうだ」と、次の手を考えられます。第1部 第13回「エラーの読み方と直し方」で、エラーの最後の行を読んだのと、同じ考え方です。

pytest は、失敗しても `!` のセルの実行を止めません（ふつうの Python のコードのエラーとは違い、セルは最後まで動きます）。ただし、命令としては「失敗した」という終わり方をします（終了コードが 0 でなくなります）。自動で確かめる仕組みの中では、これが「失敗」の知らせに使われます。

## エラーが出るのが正しい：pytest.raises

関数が、「0 では割れません」のように、間違った入力にエラーを出す作りのとき、**そのエラーが出ること**がテストの対象になります。`pytest.raises(エラーの種類)` を `with` と一緒に書くと、「この中で、そのエラーが出れば成功、出なければ失敗」になります（`with` は、「この中で」という範囲を示す書き方で、ここでは、この形のまま使えれば十分です）。実際のコードは、このあとの「入力を並べる：parametrize」の節で、ほかの 2 つの書き方と一緒に動かします。

## 小数の計算は、pytest.approx

第2部 第4回「便利な標準ライブラリ」で見たように、小数の計算には、小さな誤差が付きものです（`0.1 + 0.2 == 0.3` は `False` になります）。小数を `==` で比べるテストは、通らないことがあります。ほぼ等しいかを調べるには、`pytest.approx(期待する値)` を使います（`approx` は、「おおよその」という意味です）。

```python
import pytest

print(0.1 + 0.2 == 0.3)                       # 誤差のため、等しくない
print(0.1 + 0.2 == pytest.approx(0.3))        # ほぼ等しければ True
```

`False` と `True` が出ます。テストでは、`assert 計算結果 == pytest.approx(0.3)` のように書きます。何も指定しなければ、「期待する値の 100 万分の 1（`1e-6`）くらいまでのずれ」を、等しいとみなします（ずれの許し方は、`pytest.approx(0.3, abs=0.01)` のように変えられます）。

## 入力を並べる：parametrize

同じ形のテストを、入力だけ変えて何度も書くのは、面倒です。`@pytest.mark.parametrize` を使うと、「入力と期待する値の組」を並べて、1 つの関数で、まとめて確かめられます（`@` で始まる行は、関数の上に付ける「デコレータ」です。第2部 第8回「デコレータ（@ で関数に機能を足す）」で扱いますが、ここでは、形をまねすれば使えます）。

`pytest.raises`、`pytest.approx`、`parametrize` の 3 つをまとめて、別のテストファイルに書きます（`match="0"` は、「エラーの文に `0` が含まれること」も確かめる指定です）。

```python
%%writefile test_mathtools_more.py
import pytest
from mathtools import add, divide, is_even


def test_divide_by_zero():
    # ValueError が出れば成功
    with pytest.raises(ValueError):
        divide(1, 0)


def test_divide_message():
    # エラーの文に「0」が含まれることも確かめる
    with pytest.raises(ValueError, match="0"):
        divide(1, 0)


def test_add_float():
    assert add(0.1, 0.2) == pytest.approx(0.3)


@pytest.mark.parametrize("n, expected", [
    (0, True),
    (1, False),
    (-2, True),
    (-3, False),
])
def test_is_even_many(n, expected):
    assert is_even(n) == expected
```

```python
!pytest -q test_mathtools_more.py
```

テストの関数は 4 つですが、`parametrize` の 4 つの組が別々に数えられるので、`7 passed`（`1 + 1 + 1 + 4`）と出ます。`parametrize` の 1 行目の `"n, expected"` は、テスト関数の引数の名前で、下の `(0, True)` などが、その値の組です。

`-v`（くわしく表示）を付けると、1 つずつの名前が出ます。

```python
!pytest -v test_mathtools_more.py
```

`test_is_even_many[0-True]` のように、入力の組ごとに名前が付いて、どの組が失敗したのかが、すぐ分かります。

## テストを先に書く：赤から緑へ

ここまでは、関数を書いてから、テストを書きました。順番を逆にする書き方があります。**先にテストを書き、失敗するのを確かめ、それから通るように関数を書く**やり方で、「テスト駆動開発」（TDD）と呼ばれます。小さな 1 周は、次の通りです。

1. 作りたい関数の、期待する動きを、テストに書く
2. 動かして、**失敗する**のを確かめる（「赤」。テストが失敗の印（赤）で表示されることから、そう呼ばれます）
3. テストが通る、最小限の関数を書く
4. 動かして、**通る**のを確かめる（「緑」）

先にテストを書くと、「何を作るのか」が、はっきりします。また、赤を見ておくと、「テストが、本当に間違いを見つけられる」ことも確かめられます（最初から通るテストは、役に立っているのか、分かりません）。

例として、「数を、下限と上限の間に収める関数 `clamp(x, low, high)`」を作ります（`x` が `low` より小さければ `low`、`high` より大きければ `high`、そうでなければ `x` のまま）。まず、テストを先に書きます。

```python
%%writefile test_clamp.py
from clampmod import clamp


def test_clamp_inside():
    assert clamp(5, 0, 10) == 5


def test_clamp_below():
    assert clamp(-3, 0, 10) == 0


def test_clamp_above():
    assert clamp(15, 0, 10) == 10
```

次に、「赤」を見るために、**わざと、何もしない仮の関数**を作ります（`x` をそのまま返すだけです）。

```python
%%writefile clampmod.py
def clamp(x, low, high):
    return x
```

```python
!pytest -q test_clamp.py
```

`test_clamp_inside` は、たまたま通りますが、残りの 2 つは失敗します（最後の行に、`2 failed, 1 passed` のように出ます）。赤が見えました。次に、通る関数を書きます。

```python
%%writefile clampmod.py
"""数を範囲に収める関数。"""


def clamp(x, low, high):
    """x を、low 以上 high 以下に収めて返す。"""
    if x < low:
        return low
    if x > high:
        return high
    return x
```

```python
!pytest -q test_clamp.py
```

`3 passed` と出れば、緑です。ここで、ファイル `clampmod.py` を書き換えて、`!pytest` を動かし直しました。`!pytest` は、毎回、新しい Python を起動するので、第2部 第10回「自分のモジュールを作る」で見た「`import` 済みのモジュールが更新されない」ことは、起きません。ただし、その回で触れた、「同じ 1 秒のうちに、同じ大きさの中身に書き換えると、古いままになることがある」という、まれな落とし穴は、ここでも起こり得ます。上の 2 つの版は、大きさが大きく違うので、問題ありません。

## よいテストとは：境目の値を試す

テストは、数をたくさん書けばよいわけではありません。間違いが起きやすいのは、**境目の値**です。次のような入力を、まず試します。

- **空**：空のリスト `[]`、空の文字列 `""`（平均を出す関数に空のリストを渡すと、0 で割ってしまうかもしれません）
- **0**：ゼロ、点数が 0 点の人
- **マイナス**：負の数
- **ちょうど境目**：「60 点以上」なら、59、60、61。第1部 第15回「AI と一緒に書く」で見た、`>` と `>=` の間違いは、ここで見つかります
- **1 つだけ**：リストの要素が 1 個のとき

もう 1 つの心得は、**1 つのテストでは、1 つのことを確かめる**ことです。1 つの関数に何でも詰め込むと、失敗したときに、何が悪かったのか分かりにくくなります。テストの関数の名前を `test_average_empty`（空のときの平均）のように付けておくと、失敗の報告を見ただけで、見当が付きます。

## 実例：成績の関数のテストで、間違いを見つける

身近な場面として、点数から評価を決める関数のテストを書きます。「80 点以上が A、60 点以上が B、それ以外が C」と「点数のリストの平均（リストが空のときは `None`）」という関数を、次のように書きました（疑似データです）。わざと、2 つの間違いが入っています。見つけられるでしょうか。読んで、気づいたら、メモしておいてください。

```python
%%writefile grading.py
def average(scores):
    return sum(scores) / len(scores)


def grade_label(score):
    if score > 80:
        return "A"
    elif score >= 60:
        return "B"
    return "C"
```

次に、境目の値を並べて、テストを書きます。「空のリストは `None`」「80 点は A」のように、**あるべき姿**を先に書き出してあります。

```python
%%writefile test_grading.py
import pytest
from grading import average, grade_label


@pytest.mark.parametrize("score, expected", [
    (100, "A"),
    (80, "A"),
    (79, "B"),
    (60, "B"),
    (59, "C"),
    (0, "C"),
])
def test_grade_label(score, expected):
    assert grade_label(score) == expected


def test_average():
    assert average([80, 90]) == 85


def test_average_single():
    assert average([70]) == 70


def test_average_empty():
    assert average([]) is None
```

```python
!pytest -q test_grading.py
```

失敗が 2 種類出ます。報告の読み方は、前と同じです。

- `test_grade_label[80-A]`：`>` の行と、`E` の行に、`'B' == 'A'` のような食い違いが出ます。**ちょうど 80 点**が、A ではなく B になっています。原因は、`if score > 80` が `>` で、`>=` ではないことです（第1部 第15回「AI と一緒に書く」と、同じ種類の間違いです）
- `test_average_empty`：`ZeroDivisionError` が出ています。空のリストでは、`len(scores)` が `0` で、0 で割ってしまうからです。この報告では `>` の行が 2 か所に出ます。1 つ目はテストの行（`assert average([]) is None`）、2 つ目は、そこから呼ばれた `grading.py` の中の、エラーが起きた行（`return sum(scores) / len(scores)`）です。下のほうの `>` と `E` が、エラーが起きた場所です

ほかのテスト（`100`、`79`、`60` など）は通っています。「どこが正しくて、どこが間違っているか」が分かるのが、テストをたくさんの入力に分けて書くよさです。2 つを直します（空のときは `None` を返すことにします）。

```python
%%writefile grading.py
"""成績の処理に使う、小さな関数を集めたモジュール。"""


def average(scores):
    """点数のリストの平均を返す。空のときは None を返す。"""
    if not scores:
        return None
    return sum(scores) / len(scores)


def grade_label(score):
    """点数から、評価（A・B・C）を返す。80 点以上が A、60 点以上が B。"""
    if score >= 80:
        return "A"
    elif score >= 60:
        return "B"
    return "C"
```

```python
!pytest -q test_grading.py
```

`9 passed` のように、全部通りました（`parametrize` の 6 つと、ほかの 3 つ）。これで、あとで関数を書き換えるときも、`!pytest` を動かすだけで、前に直した間違いが戻ってきていないか、確かめられます。

## 発展：doctest

関数の説明（docstring）の中に、「`>>>` に続けて、動かす式を書き、その次の行に、結果を書く」という形で、使い方の例を書いておくと、その例を**そのままテストとして動かせます**。これが **doctest**（ドクテスト）で、標準ライブラリに入っています。小さな例を、説明とテストの両方に使えます。

```python
%%writefile doctest_demo.py
def square(n):
    """n の 2 乗を返す。

    >>> square(3)
    9
    >>> square(-2)
    4
    """
    return n * n
```

pytest では、`--doctest-modules` を付けると、docstring の例も動かせます。

```python
!pytest -q --doctest-modules doctest_demo.py
```

`1 passed` と出ます（docstring 1 つが、テスト 1 つです）。ふつうのテストの代わりにはなりませんが、「使い方の例が、古くなって動かなくなっていないか」を確かめるのに便利です。興味があれば、調べてみてください。

## 例題

### 問1　手でテストを書く

次の関数 `triple`（3 倍にして返す）に対して、`assert` を使ったテスト関数 `test_triple` を書き、呼び出して、動かしましょう。確かめる入力は、正の数、0、負の数の 3 つにしてください。

```python
def triple(n):
    return n * 3
```

```python
# ここに書いてみよう
```

詰まったら、AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。『3 倍にする関数 triple』のテストを assert で書きたいのですが、どんな入力を選べばよいですか。」

### 問2　pytest で、エラーと小数を確かめる

次のモジュール `shop.py` の `discount_price(price, percent)` は、価格 `price` から `percent` 割引（`percent` は 0 から 100）した値段を返し、`percent` が範囲外なら `ValueError` を出します。この関数に対して、`test_shop.py` を書いて、`!pytest -q test_shop.py` で動かしましょう。

- `discount_price(1000, 10)` が `900` になる
- `discount_price(980, 8)` が、小数の誤差を気にしない形で `901.6` になる
- `percent` が `101` のときと、`-1` のときに、`ValueError` が出る

`%%writefile` は、セルの**1 行目**に書かないと働きません。下のセルの `# ここに書いてみよう` は消してから、書いてください。また、同じセルの 2 行目以降は、全部ファイルに入ってしまうので、`!pytest` は、セルを 1 つ足して（画面の上のほうの「＋ コード」のようなボタンで足せます。見た目は変わることがあります）、そちらに書きます（問3も同じです）。

```python
%%writefile shop.py
def discount_price(price, percent):
    if percent < 0 or percent > 100:
        raise ValueError("割引は 0 から 100 の間で指定してください")
    return price * (100 - percent) / 100
```

```python
# ここに書いてみよう
```

詰まったら、AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。pytest で『ある入力のときに ValueError が出ること』を確かめるには、どう書けばよいですか。」

### 問3　テストを先に書いて、関数を作る

合格人数を数える関数 `count_pass(scores, border=60)` を、テストを先に書く順で作りましょう（`border` は合格の点で、「`border` 点以上」を数えます。第1部 第15回「AI と一緒に書く」で出てきた関数と、同じ考え方です）。

1. `test_count_pass.py` に、テストを書く。空のリスト（`0`）、ちょうど境目（`[60]` が `1`）、境目の 1 点下（`[59]` が `0`）、`[70, 55, 60]` が `2`、`border` を変えた `count_pass([70, 55, 60], 70)` が `1` を確かめる
2. 関数を書く前に、`!pytest -q test_count_pass.py` を動かして、失敗する（赤）のを確かめる（モジュールがまだ無いので、「モジュールが見つからない」という種類の失敗になります。前に `count_pass.py` を作ったことがあって、ファイルが残っていると、赤になりません。そのときは、解答にあるように、先にファイルを消してください）
3. `count_pass.py` に関数を書いて、もう一度動かし、通る（緑）のを確かめる

```python
# ここに書いてみよう
```

```python
# ここに書いてみよう
```

詰まったら、AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。`count_pass` のテストを先に書きたいのですが、境目の値として、どんな入力を選べばよいですか。」

## この回のポイント

- テストは、「この入力なら、この結果」という確かめを、コードとして残したもの。直したあとの確かめ、書き換えたあとの確かめ、AI が書いたコードの確かめに使える
- pytest は、`test_` で始まるファイルと関数を集めて動かす。`!pytest -q ファイル名` で実行し、失敗したら `>` と `E` の行を読む。エラーは `pytest.raises`、小数は `pytest.approx`、入力の並べは `parametrize`
- 間違いは、境目の値（空、0、マイナス、ちょうど境目）に潜む。先にテストを書いて失敗を見る（赤）→ 通す（緑）の小さな 1 周で、安心して作り進められる

## 解答

### 問1の解答

```python
def triple(n):
    return n * 3


def test_triple():
    assert triple(5) == 15
    assert triple(0) == 0
    assert triple(-2) == -6


test_triple()
print("通りました")
```

正の数、0、負の数を、それぞれ確かめています。エラーが出ずに `print` まで来れば、通っています。

### 問2の解答

```python
%%writefile test_shop.py
import pytest
from shop import discount_price


def test_discount_basic():
    assert discount_price(1000, 10) == 900


def test_discount_float():
    assert discount_price(980, 8) == pytest.approx(901.6)


def test_discount_too_large():
    with pytest.raises(ValueError):
        discount_price(1000, 101)


def test_discount_negative():
    with pytest.raises(ValueError):
        discount_price(1000, -1)
```

```python
!pytest -q test_shop.py
```

`4 passed` と出ます。小数の `901.6` は、計算の誤差があるかもしれないので、`pytest.approx` で比べています。範囲外の 2 つは、`pytest.raises(ValueError)` で、「エラーが出る」のを確かめています。

### 問3の解答

まず、テストを書きます。

```python
%%writefile test_count_pass.py
from count_pass import count_pass


def test_empty():
    assert count_pass([]) == 0


def test_exactly_border():
    assert count_pass([60]) == 1


def test_just_below_border():
    assert count_pass([59]) == 0


def test_mixed():
    assert count_pass([70, 55, 60]) == 2


def test_other_border():
    assert count_pass([70, 55, 60], 70) == 1
```

関数がまだ無い状態で動かします（赤）。この回を 2 度目に動かすときなどに、前に作った `count_pass.py` が残っていると、赤になりません。そこで、念のため、先に消しておきます（`os.remove` は、ファイルを消す命令です）。

```python
import os

if os.path.exists("count_pass.py"):
    os.remove("count_pass.py")
```

```python
!pytest -q test_count_pass.py
```

`count_pass.py` が無いので、テストのファイルを読み込む段階で、`ModuleNotFoundError` のような失敗（「エラー」と数えられます）になります。次に、関数を書きます。

```python
%%writefile count_pass.py
def count_pass(scores, border=60):
    """border 点以上の人数を返す。"""
    count = 0
    for score in scores:
        if score >= border:
            count += 1
    return count
```

```python
!pytest -q test_count_pass.py
```

`5 passed` と出れば、緑です。`[60]` と `[59]` のテストが、`>` と `>=` の間違いを防いでいます。

次の回：第12回「グラフをもっと」
