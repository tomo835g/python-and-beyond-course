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

# 教材8「データベースと SQL」第2回　データベースとは

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/8_sql/02_what_is_database.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- データベース、テーブル（表）、行、列、主キーという言葉の意味を、自分の言葉で説明できる
- Python の `sqlite3` で、テーブルを作り、行を入れ、列の名前や型を確かめられる
- データベースを、メモリの中に作る場合と、ファイルに保存する場合の違いが分かる

## 先に済ませておく回

- 教材1 第1部 第2回「分からないときは AI に聞く」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第8回「関数」
- 教材8 第1回「この教材での AI の使い方」

## データベースとは

**データベース**は、データを決まった形で整理してしまっておく仕組みです。住所録、商品の一覧、成績の記録、買い物の履歴など、「同じ形のデータがたくさんある」ものを扱うのに向いています。

データベースの中では、データは**テーブル**（表）の形で持ちます。Excel のシートに似ていて、次の言葉を使います。

| 言葉 | 意味 | 喫茶店のメニューの例 |
| --- | --- | --- |
| テーブル（表） | 同じ種類のデータの集まり | メニューの表 |
| 行（レコード） | 1件分のデータ。1行 = 1件 | coffee、400円、の1行 |
| 列（カラム、フィールド） | 1種類の項目。列には名前が付く | 品名、値段 |
| 主キー | 行を1つに決めるための、重ならない値の列 | 番号（id） |

この教材では、**SQLite**（エスキューライト）というデータベースを使います。第1回「この教材での AI の使い方」で見たように、Python に最初から入っている `sqlite3` で動かせます。

Python のリストにタプルを並べても、似た形のデータは作れます（教材1 第1部 第4回「リストとタプル」）。何が違うのかを、まず見てみます。

```python
# Python のリストで作ったメニュー（1つのタプルが1件）
menu_list = [(1, "coffee", 400), (2, "tea", 350), (3, "cake", 500)]
print(menu_list)
print(menu_list[0])
```

`[(1, 'coffee', 400), (2, 'tea', 350), (3, 'cake', 500)]` と、1行目の `(1, 'coffee', 400)` が出ます。これでも持てますが、リストは、プログラムを終えると消えます。また、タプルの中の `400` が「値段」だということは、どこにも書かれていません。データベースのテーブルは、**列に名前と型を付けて**、**ファイルに保存でき**、**何万件になっても探したり数えたりできる**ようにしたものです。

データベースを動かすソフトのことを、**データベース管理システム**と呼びます。SQLite もその1つです。このソフトに頼みごとをするときの言葉が、第1回で出てきた **SQL** です。

## テーブルを作って、行を入れる

喫茶店のメニューのテーブルを作ってみます。SQL の文は、Python から見ると文字列です。それを `conn.execute(...)` に渡して、データベースに実行してもらいます。

```python
import sqlite3

# メモリの中だけにデータベースを作る（動かし終わると消える）
conn = sqlite3.connect(":memory:")

# テーブルを作る。列の名前と、入れるデータの種類（型）を並べる
conn.execute("""
CREATE TABLE menu (
    id INTEGER PRIMARY KEY,
    name TEXT,
    price INTEGER
)
""")

# 3件の行を入れる（? には、タプルの値が順に入る）
menu_rows = [(1, "coffee", 400), (2, "tea", 350), (3, "cake", 500)]
conn.executemany("INSERT INTO menu VALUES (?, ?, ?)", menu_rows)
conn.commit()

print("入れた件数：", len(menu_rows))
```

`入れた件数： 3` と出ます。`CREATE TABLE menu (...)` が「menu という名前のテーブルを作る」という頼みごとで、かっこの中に、列を1つずつ「名前 型」の形で並べます。`id INTEGER PRIMARY KEY` の意味は、あとで説明します。`INSERT INTO menu VALUES (?, ?, ?)` は「menu に1行入れる」という意味です。`conn.commit()` は、ここまでの変更を確定する呼び出しです。

入れたものを見てみます。`SELECT * FROM menu` は、「menu のすべての列を取り出す」という意味です（`SELECT` の細かい書き方は、第3回「取り出す」で扱う予定です）。

```python
cursor = conn.execute("SELECT * FROM menu")
for row in cursor:   # 取り出した行を、1つずつ表示する
    print(row)
```

次のように3行出ます。

```text
(1, 'coffee', 400)
(2, 'tea', 350)
(3, 'cake', 500)
```

1行が1つのタプルです。リストで作ったものと同じ見た目ですが、これは、データベースの**テーブルの中にある行**を取り出したものです。

### やってみよう

`menu_rows` に `(4, "juice", 450)` を足して、上のセルから順に動かし直し、4行出ることを確かめましょう。確かめたら、足した行を消して、もう一度上から動かし直し、3行に戻しましょう（データベースはメモリの中に作るので、`":memory:"` の行からやり直せば、最初の状態に戻ります）。

## 列の名前と型を調べる

テーブルを作るときに決めた列の名前や型は、あとから調べられます。`PRAGMA table_info(menu)` は、SQLite の、「テーブルの列の情報を教えて」という頼みごとです。

```python
for column in conn.execute("PRAGMA table_info(menu)"):
    print(column)
```

次のように、列ごとに1つのタプルが出ます。

```text
(0, 'id', 'INTEGER', 0, None, 1)
(1, 'name', 'TEXT', 0, None, 0)
(2, 'price', 'INTEGER', 0, None, 0)
```

タプルの中身は、順に、列の番号、列の名前、型、（今は使わない2つの項目）、主キーかどうか（`1` なら主キー）です。`id` だけ最後が `1` になっていて、`id` が主キーだと分かります。

**型**は、その列に入れるデータの種類です。SQLite でよく使うのは、次の3つです。

| 型 | 入れるもの | 例 |
| --- | --- | --- |
| `INTEGER` | 整数 | 400 |
| `REAL` | 小数 | 4.5 |
| `TEXT` | 文字列 | `'coffee'` |

SQLite は、型に対してゆるいところがあります。次のコードで、試してみます。「試し用」のデータベースを別に作って、整数の列に、いろいろな値を入れます。

```python
trial = sqlite3.connect(":memory:")
trial.execute("CREATE TABLE t (x INTEGER)")

# 整数に見える文字列、整数、小数、整数に見えない文字列を入れる
for value in ["450", 450, 4.5, "abc"]:
    trial.execute("INSERT INTO t VALUES (?)", (value,))

# typeof(x) は、実際に入った値の型を教えてくれる
for row in trial.execute("SELECT x, typeof(x) FROM t"):
    print(row)
```

次のように出ます。

```text
(450, 'integer')
(450, 'integer')
(4.5, 'real')
('abc', 'text')
```

整数の列に `"450"` を入れると、整数の `450` に直されます。一方、`4.5` や `"abc"` は、直せないので、そのまま入ります。`INTEGER` と書いても、整数以外が入ってしまうことがあるということです。データベースの種類によっては、もっと厳しく調べるものもありますが、SQLite では、入れる側が気を付ける必要があります。

### やってみよう

`["450", 450, 4.5, "abc"]` に、`"4.0"` を足して動かし、どう入るかを見ましょう。結果を見たら、足した `"4.0"` を消して、元に戻しましょう。

## 主キー

メニューに、同じ品名の行が2つあったら、どちらを指しているのか分からなくなります。そこで、1行を1つに決めるための値の列を用意します。それが**主キー**です。上で `id INTEGER PRIMARY KEY` と書いたのが、`id` を主キーにするという指定です。

主キーには、**同じ値を2回入れられません**。すでにある `id` の `1` をもう一度入れて、どうなるかを見ます。わざとエラーを出すセルです。

```python tags=["raises-exception"]
conn.execute("INSERT INTO menu VALUES (1, 'milk', 300)")
```

`IntegrityError: UNIQUE constraint failed: menu.id` というエラーが出ます。「menu の id が重なってはいけない、という決まりに反した」という意味です。エラーになったので、`milk` の行は入っていません。次で確かめます。

```python
print(conn.execute("SELECT COUNT(*) FROM menu").fetchone()[0])
```

`3` と出ます。`COUNT(*)` は行の数を数える書き方で、`fetchone()` は、結果の1行目だけを返し、`[0]` でその中の最初の値を取り出しています。エラーになった頼みごとは、実行されないので、3行のままです。

名簿の学籍番号、商品の商品番号のように、「重ならない番号」を主キーにするのがふつうです。

### やってみよう

上のエラーのセルの `1` を `4` に変えて動かし、エラーにならずに4行目が入ることを、次のセルで確かめましょう（`4` と出ます）。確かめたら、`4` を `1` に戻し、`":memory:"` の行からやり直して、3行に戻しましょう。

## ファイルに保存する

ここまでは、`":memory:"` と書いて、メモリの中だけにデータベースを作ってきました。接続を閉じたり、ノートブックを止めたりすると消えるので、練習には便利ですが、記録を残すことはできません。

`sqlite3.connect` に、`":memory:"` の代わりに**ファイルの名前**を渡すと、そのファイルにデータベースが保存されます。ファイルが無ければ新しく作られ、あれば中身を開きます。次のコードは、一時的なフォルダの中に `cafe.db` を作り、閉じてから、もう一度開いて、データが残っているかを見ます。

```python
import os
import tempfile

# 一時的なフォルダを作る。with の中の処理が終わると、フォルダごと自動で消える
with tempfile.TemporaryDirectory() as folder:
    path = os.path.join(folder, "cafe.db")   # フォルダの中のファイルの場所

    # 1回目：ファイルにデータベースを作って、行を入れ、閉じる
    file_conn = sqlite3.connect(path)
    file_conn.execute("CREATE TABLE menu (id INTEGER PRIMARY KEY, name TEXT, price INTEGER)")
    file_conn.executemany("INSERT INTO menu VALUES (?, ?, ?)", menu_rows)
    file_conn.commit()
    file_conn.close()
    print("ファイルができたか：", os.path.exists(path))

    # 2回目：同じファイルを開き直して、行が残っているかを見る
    again = sqlite3.connect(path)
    print("開き直した件数：", again.execute("SELECT COUNT(*) FROM menu").fetchone()[0])
    again.close()
```

次のように出ます。

```text
ファイルができたか： True
開き直した件数： 3
```

閉じて開き直しても、3件が残っています。これが、メモリの中のデータベースとの違いです。ふだん使うときは、`tempfile` を使わずに、`sqlite3.connect("cafe.db")` のように、ファイルの名前だけを書きます。すると、いま動かしているフォルダに `cafe.db` ができます。ただし、Colab の置き場所は、しばらくすると消えることがあります。残したいときは、ファイルを自分のパソコンなどに保存してください。この教材の例では、ファイルを残さないようにするため、基本はメモリの中に作ります。

## テーブルがいくつもあるデータベース

データベースの中には、テーブルをいくつも入れられます。喫茶店には、メニューの表のほかに、注文の記録があります。注文の表を、同じデータベースに足してみます。

```python
conn.execute("""
CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    menu_id INTEGER,
    qty INTEGER
)
""")

# menu_id は、menu の id と同じ値。個数は qty
order_rows = [(1, 1, 3), (2, 2, 2), (3, 3, 1), (4, 1, 2), (5, 2, 4)]
conn.executemany("INSERT INTO orders VALUES (?, ?, ?)", order_rows)
conn.commit()

# このデータベースにあるテーブルの一覧
# sqlite_master は、SQLite が自分で持っている、テーブルの台帳
tables = conn.execute("SELECT name FROM sqlite_master WHERE type = 'table' ORDER BY name")
print(tables.fetchall())
```

`[('menu',), ('orders',)]` と出ます。`WHERE type = 'table'` でテーブルだけに絞り、`ORDER BY name` で名前の順に並べています。テーブルが2つになりました。注文の表には、品名や値段は入れず、**メニューの番号（`menu_id`）だけ**を入れました。品名と値段は menu にだけ書いておけば、値段が変わったときに、1か所を直すだけで済みます。注文のたびに `coffee` や `400` を書き写すと、直す場所が何百行にもなってしまいます。

注文の表の `menu_id` と、メニューの表の `id` を結びつけて、1つの表のように読む方法は、第5回「表をつなぐ」で扱う予定です。

### やってみよう

`order_rows` に `(6, 3, 2)` を足して、`conn` を作る行から順に動かし直し、`SELECT COUNT(*) FROM orders` で `6` と出ることを確かめましょう。確かめたら、足した行を消して、動かし直し、`5` に戻しましょう。

## 実例：自分の読書記録のデータベース

身近な題材で、テーブルを一から考えてみます。読んだ本の記録をつけるデータベースです。決めることは、次の3つです。

1. 何の1件を1行にするか：本1冊
2. 列は何にするか：番号、題名、ページ数、読み終えた日
3. 主キーは何にするか：番号（`id`）

この3つを、そのままテーブルにします。

```python
reading = sqlite3.connect(":memory:")
reading.execute("""
CREATE TABLE reading_log (
    id INTEGER PRIMARY KEY,
    title TEXT,
    pages INTEGER,
    finished TEXT
)
""")

def add_book(title, pages, finished):
    # id は書かない。主キーの id は、SQLite が自動で付けてくれる
    reading.execute(
        "INSERT INTO reading_log (title, pages, finished) VALUES (?, ?, ?)",
        (title, pages, finished),
    )
    reading.commit()

add_book("Python 入門", 240, "2026-04-10")
add_book("統計の考え方", 180, "2026-05-02")
add_book("文章の書き方", 120, "2026-05-20")

for row in reading.execute("SELECT * FROM reading_log"):
    print(row)
```

次のように出ます。

```text
(1, 'Python 入門', 240, '2026-04-10')
(2, '統計の考え方', 180, '2026-05-02')
(3, '文章の書き方', 120, '2026-05-20')
```

`INSERT INTO reading_log (title, pages, finished) VALUES (...)` のように、列の名前を書いて入れると、書かなかった `id` には、`1`、`2`、`3` と、重ならない番号が自動で付きます。日付は、`'2026-04-10'` のような文字列にして、`TEXT` の列に入れています。日付の扱いは、あとの回で出てきたときに説明します。

最後に、行数と、ページ数の合計を確かめます（`SUM` の意味は、第4回「集計」で扱う予定です）。

```python
print(reading.execute("SELECT COUNT(*) FROM reading_log").fetchone()[0])
print(reading.execute("SELECT SUM(pages) FROM reading_log").fetchone()[0])
print(240 + 180 + 120)   # 自分で足した合計。SQL の結果と同じはず
```

`3`、`540`、`540` と出ます。本が3冊で、ページ数は 240 + 180 + 120 = 540 なので、SQL の結果と合っています。第1回「この教材での AI の使い方」で見た「自分で数えて確かめる」を、ここでも使いました。

AI に、「読書記録のテーブルに、『感想』の列を足したい」のように相談するのも、この回の知識があれば、列の名前と型を伝えて聞けます。返ってきた SQL は、小さな表で動かし、`PRAGMA table_info` で、列が思ったとおりにできたかを確かめましょう。

## 例題

### 問1（コードを少し変える）

次のコードは、`menu` の列の情報を表示します。動かしたあと、下の空のセルで、`orders` の列の情報を表示するように変えてください（3つの列、`id`、`menu_id`、`qty` が出ます）。

```python
for column in conn.execute("PRAGMA table_info(menu)"):
    print(column)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。PRAGMA table_info(menu) で menu の列の情報を表示しています。別のテーブルの列の情報を表示したいです。答えは言わずに、変える場所のヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、`menu` の行数を数えます。動かしたあと、下の空のセルで、`orders` の行数を数えるように変えてください（`5` と出ます）。

```python
print(conn.execute("SELECT COUNT(*) FROM menu").fetchone()[0])
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。SELECT COUNT(*) FROM menu で行数を数えています。別のテーブルの行数を数えたいです。答えは言わずに、変える場所のヒントを 1 つだけください。」

### 問3（自分で書く）

新しい試し用のデータベース `practice` を、メモリの中に作ってください。その中に、次のテーブル `members` を作り、2件の行を入れます。

- 列：`id`（整数の主キー）、`name`（文字列）、`age`（整数）
- 行：`(1, "Aki", 19)` と `(2, "Ben", 20)`

そのあと、`PRAGMA table_info(members)` で、列の名前を確かめ、`SELECT COUNT(*) FROM members` で、`2` と出ることを確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「sqlite3 で、メモリの中のデータベースにテーブルを作って、2件の行を入れたいです。答えは言わずに、CREATE TABLE の列の並べ方のヒントを 1 つだけください。」

### 問4（自分で書く）

次の準備のコードを動かすと、`menu` の表に1行だけ入った `shop` というデータベースができます。

```python
shop = sqlite3.connect(":memory:")
shop.execute("CREATE TABLE menu (id INTEGER PRIMARY KEY, name TEXT, price INTEGER)")
shop.execute("INSERT INTO menu VALUES (1, 'coffee', 400)")
shop.commit()
```

次のような関数 `add_menu(db, id, name, price)` を作ってください。

- `db` の `menu` に、1行を `?` を使って入れる
- 入れられたら `True` を返す
- `id` が重なって `IntegrityError` になったら、入れずに `False` を返す

`add_menu(shop, 2, "tea", 350)` は `True`、続けて `add_menu(shop, 1, "cake", 500)` は `False` になり、最後に `shop` の `menu` の行数が `2` になることを確かめてください。`try` と `except` は、エラーが出たときの別の処理を書く書き方です。`except sqlite3.IntegrityError:` と書くと、主キーが重なったときのエラーだけを受け取れます。やり直すときは、準備のコードから動かし直してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の sqlite3 で、主キーが重なったときのエラー IntegrityError を try と except で受け取りたいです。答えは言わずに、try の中に何を書くかのヒントを 1 つだけください。」

## この回のポイント

- データベースは、データを決まった形で整理してしまっておく仕組み。データはテーブル（表）に入り、1行が1件、1列が1つの項目
- 列には名前と型が付く。SQLite は型にゆるいので、入れる側が確かめる。`PRAGMA table_info(テーブル名)` で、列の情報を調べられる
- 主キーは、行を1つに決める、重ならない値の列。同じ値を2回入れるとエラーになる
- `":memory:"` のデータベースは、接続を閉じたり、ノートブックを止めたりすると消える。ファイルの名前を渡すと、保存されて、開き直しても残る
- 品名や値段のような、同じ情報は、1か所のテーブルにだけ書き、ほかのテーブルは番号で指す

## 解答

### 問1の解答

```python
for column in conn.execute("PRAGMA table_info(orders)"):
    print(column)
```

次のように出ます。

```text
(0, 'id', 'INTEGER', 0, None, 1)
(1, 'menu_id', 'INTEGER', 0, None, 0)
(2, 'qty', 'INTEGER', 0, None, 0)
```

`menu` を `orders` に変えるだけです。`id` が主キーなので、最後が `1` になっています。

### 問2の解答

```python
print(conn.execute("SELECT COUNT(*) FROM orders").fetchone()[0])
```

`5` と出ます。`order_rows` に入れた5行です。

### 問3の解答

```python
practice = sqlite3.connect(":memory:")
practice.execute("CREATE TABLE members (id INTEGER PRIMARY KEY, name TEXT, age INTEGER)")
practice.executemany(
    "INSERT INTO members VALUES (?, ?, ?)",
    [(1, "Aki", 19), (2, "Ben", 20)],
)
practice.commit()

for column in practice.execute("PRAGMA table_info(members)"):
    print(column[1])   # 2つ目の値が、列の名前
print(practice.execute("SELECT COUNT(*) FROM members").fetchone()[0])
```

`id`、`name`、`age` の3つの列の名前が出て、そのあとに `2` と出ます。`PRAGMA table_info` が返す1行は、`(0, 'id', 'INTEGER', 0, None, 1)` のようなタプルで、`column[1]` が列の名前です。

### 問4の解答

```python
def add_menu(db, id, name, price):
    try:
        db.execute("INSERT INTO menu VALUES (?, ?, ?)", (id, name, price))
        db.commit()
        return True
    except sqlite3.IntegrityError:   # 主キーが重なったときだけ、ここに来る
        return False

print(add_menu(shop, 2, "tea", 350))     # True
print(add_menu(shop, 1, "cake", 500))    # False
print(shop.execute("SELECT COUNT(*) FROM menu").fetchone()[0])
```

`True`、`False`、`2` と出ます。2つ目の呼び出しは、`id` の `1` が `coffee` で使われているので、`IntegrityError` になり、`except` の中で `False` を返します。このとき `cake` の行は入りません。`try` の中の頼みごとがエラーになっても、プログラム全体は止まらず、`except` に進みます。

次の回：第3回「取り出す」
