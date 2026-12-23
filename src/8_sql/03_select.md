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

# 教材8「データベースと SQL」第3回　取り出す

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/8_sql/03_select.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- `SELECT` で、テーブルから、ほしい列だけを取り出せる
- `WHERE` で、条件に合う行だけに絞り込める
- `ORDER BY` と `LIMIT` で、並べ替えと、上から何件かだけの取り出しができる

## 先に済ませておく回

- 教材1 第1部 第2回「分からないときは AI に聞く」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材8 第1回「この教材での AI の使い方」
- 教材8 第2回「データベースとは」

## 試すテーブルを用意する

データベースに入っているデータを、ほしい形で取り出すための SQL の文を、**クエリ**（問い合わせ）と呼びます。この回では、クエリの基本を、喫茶店のメニューのテーブルで試します。

教材8 第2回「データベースとは」で作った `menu` を、列を1つ（`category`、種類）足して、10行にしたものです。この回は1本で完結させるため、作り直します。

```python
import sqlite3

conn = sqlite3.connect(":memory:")
conn.execute("""
CREATE TABLE menu (
    id INTEGER PRIMARY KEY,
    name TEXT,
    category TEXT,
    price INTEGER
)
""")

menu_rows = [
    (1, "coffee", "drink", 400),
    (2, "tea", "drink", 350),
    (3, "cake", "sweet", 500),
    (4, "juice", "drink", 450),
    (5, "cookie", "sweet", 250),
    (6, "sandwich", "food", 600),
    (7, "pasta", "food", 800),
    (8, "pudding", "sweet", 350),
    (9, "soup", "food", 450),
    (10, "latte", "drink", 480),
]
conn.executemany("INSERT INTO menu VALUES (?, ?, ?, ?)", menu_rows)
conn.commit()

# クエリを実行して、取り出した行を1行ずつ表示する関数
def show(sql, params=()):
    rows = conn.execute(sql, params).fetchall()
    for row in rows:
        print(row)
    if len(rows) == 0:
        print("（該当する行なし）")

print("入れた件数：", len(menu_rows))
```

`入れた件数： 10` と出ます。`show` は、これからの例で、結果を見るために使う関数です。SQL の文を文字列で受け取り、取り出した行を1行ずつ `print` します。`params` は、`?` に入れる値を並べるタプルで、教材8 第2回「データベースとは」の `INSERT` と同じ使い方です（この回の例では、省略して空のままで使います。`?` で値を渡す例は、あとの「検索する関数を作る」で見ます）。関数の作り方は、教材1 第1部 第8回「関数」で習いました。

## SELECT で列を選ぶ

テーブルから取り出す文は、`SELECT 列の名前 FROM テーブルの名前` の形で書きます。「このテーブルから、この列を取り出して」という頼みごとです。列は、`,`（カンマ）で区切って、いくつでも並べられます。

```python
show("SELECT name, price FROM menu")
```

品名と値段だけが、10行出ます。

```text
('coffee', 400)
('tea', 350)
('cake', 500)
('juice', 450)
('cookie', 250)
('sandwich', 600)
('pasta', 800)
('pudding', 350)
('soup', 450)
('latte', 480)
```

`SELECT name, price` と書いたので、`id` と `category` は出てきません。列を並べる順に、値が出てきます。すべての列がほしいときは、列の名前の代わりに `*` と書きます（教材8 第2回「データベースとは」でも使いました）。

```python
show("SELECT * FROM menu LIMIT 3")
```

`LIMIT 3` は、あとで説明します。ここでは、「上から3行だけ」と思ってください。次のように出ます。

```text
(1, 'coffee', 'drink', 400)
(2, 'tea', 'drink', 350)
(3, 'cake', 'sweet', 500)
```

4つの列がすべて出ています。大きなテーブルでは、使わない列まで取り出すのは無駄なので、ほしい列だけを書くほうが読みやすくなります。

SQL の `SELECT` や `FROM` は、小文字で書いても動きます。この教材では、SQL の決まった言葉を大文字、自分で付けた名前（テーブルや列）を小文字にして、見分けやすくしています。

### やってみよう

`SELECT name, price FROM menu` を `SELECT category, name FROM menu` に変えて動かし、列の並びが変わることを見ましょう。見たら、元の `SELECT name, price FROM menu` に戻しましょう。

## 列の計算と、別名

取り出す列には、計算も書けます。値段に10%の消費税を足した金額を、列として出してみます。計算の結果の列には、`AS 名前` で別名を付けられます。

```python
show("SELECT name, price, ROUND(price * 1.1) AS price_with_tax FROM menu WHERE category = 'sweet'")
```

次のように出ます。

```text
('cake', 500, 550.0)
('cookie', 250, 275.0)
('pudding', 350, 385.0)
```

`price * 1.1` は、値段に1.1を掛ける計算です。`ROUND(...)` は、四捨五入する SQL の関数です。`WHERE category = 'sweet'` は、次の節で説明します。ここでは、「甘い物の行だけ」の意味だと思ってください。計算した結果は、もとのテーブルを書き換えるわけではなく、取り出すときに作られる列です。`AS price_with_tax` は、その列の名前です。

別名が実際に付くことは、結果の列の名前を調べると分かります。`conn.execute(...)` が返す結果には、`description` というものがあり、列の名前が入っています。

```python
cursor = conn.execute("SELECT name, price * 2 AS double_price FROM menu LIMIT 1")
print([column[0] for column in cursor.description])   # 列の名前だけを取り出す
```

`['name', 'double_price']` と出ます。`[column[0] for column in cursor.description]` は、「`cursor.description` から1つずつ取り出して、その `[0]`（最初の要素、列の名前）を集めたリストを作る」という意味の、Python の短い書き方です（教材1 第1部 第7回「繰り返し」の `for` 文で、空のリストに `append` していくのと同じことを1行で書いています）。この回のあとのほうでも使います。

### やってみよう

`1.1` を `1.08` に変えて動かし、金額が変わることを見ましょう。見たら、`1.1` に戻しましょう。

## WHERE で行を絞り込む

`WHERE 条件` を足すと、条件に合う行だけが取り出されます。条件には、Python の `if` と似た比較を書きます（教材1 第1部 第6回「条件分岐」で習いました）。ただし、書き方に違いがあります。

| 比較 | SQL の書き方 | Python との違い |
| --- | --- | --- |
| 等しい | `=` | Python は `==`。SQL は `=` 1つ |
| 等しくない | `<>`（`!=` でも動く） | Python は `!=` |
| 大きい、以上 | `>`、`>=` | 同じ |
| 小さい、以下 | `<`、`<=` | 同じ |

文字列の値は、**シングルクォート `'`** で囲みます。SQL の文全体を Python の文字列として `"` で囲んでいるので、中は `'` にすると、書きやすくなります。

```python
# 値段が 500 円以上の行
show("SELECT * FROM menu WHERE price >= 500")
```

次のように出ます。

```text
(3, 'cake', 'sweet', 500)
(6, 'sandwich', 'food', 600)
(7, 'pasta', 'food', 800)
```

```python
# 種類が drink の行の、品名だけ
show("SELECT name FROM menu WHERE category = 'drink'")
```

次のように出ます。

```text
('coffee',)
('tea',)
('juice',)
('latte',)
```

1つの値だけを取り出しても、1行は `('coffee',)` のように、タプルで出てきます（教材1 第1部 第4回「リストとタプル」で習ったとおり、要素が1つのタプルは、最後にカンマが付きます）。

存在しない列の名前を書くと、エラーになります。わざとエラーを出すセルです。

```python tags=["raises-exception"]
show("SELECT name FROM menu WHERE cost >= 500")
```

`OperationalError: no such column: cost` と出ます。「`cost` という列は無い」という意味です。列の名前を打ち間違えたときは、`PRAGMA table_info(menu)` で、列の名前を確かめましょう（教材8 第2回「データベースとは」）。

### やってみよう

`category = 'drink'` を `category = 'food'` に変えて動かし、出る品名が変わることを見ましょう。見たら、`'drink'` に戻しましょう。次に、`'drink'` を `"drink"` のようにダブルクォートに変えると、どうなるかも見てみましょう（SQL の文を囲む `"` と重なるので、Python の文字列が途中で切れて、エラーになります）。見たら、`'drink'` に戻しましょう。

## 条件を組み合わせる

`AND`（かつ）、`OR`（または）、`NOT`（でない）で、条件をつなげます。Python の `and`、`or`、`not` と同じ考え方です。

```python
# drink で、かつ 450 円より安い
show("SELECT name, price FROM menu WHERE category = 'drink' AND price < 450")
```

`('coffee', 400)` と `('tea', 350)` が出ます。

```python
# food、または 300 円より安い
show("SELECT name, category FROM menu WHERE category = 'food' OR price < 300")
```

次のように出ます。

```text
('cookie', 'sweet')
('sandwich', 'food')
('pasta', 'food')
('soup', 'food')
```

`cookie` は、food ではありませんが、250円で「300円より安い」に当てはまるので、`OR` では出てきます。

`AND` と `OR` を一緒に使うときは、かっこ `( )` で、先にまとめるところを示します。かっこが無いと、`AND` が先にまとまります（Python と同じ決まりです）。読み間違えないように、かっこは付けておくのが安全です。

```python
# drink か sweet の行のうち、350 円以下のもの
show("SELECT name FROM menu WHERE (category = 'drink' OR category = 'sweet') AND price <= 350")
```

次のように出ます。

```text
('tea',)
('cookie',)
('pudding',)
```

「いくつかの値のどれか」は、`IN` で短く書けます。「ある範囲の中」は、`BETWEEN 下の値 AND 上の値` で書けます（両端を含みます）。

```python
# 上の drink か sweet は、IN を使うとこう書ける（結果は同じ）
show("SELECT name FROM menu WHERE category IN ('drink', 'sweet') AND price <= 350")

# 400 円以上 500 円以下
show("SELECT name, price FROM menu WHERE price BETWEEN 400 AND 500")
```

1つ目は、上と同じ3行が出ます。2つ目は、次のように出ます。

```text
('coffee', 400)
('cake', 500)
('juice', 450)
('soup', 450)
('latte', 480)
```

`BETWEEN 400 AND 500` は、400も500も含むので、`coffee`（400）と `cake`（500）も出ています。この `AND` は、条件をつなぐ `AND` とは別の、`BETWEEN` の一部です。

### やってみよう

`price <= 350` を `price <= 300` に変えて、`IN` を使ったほうのセルを動かしましょう。出る行が `cookie` だけになります。見たら、`350` に戻しましょう。

## 文字の一部で探す（LIKE）

「`c` で始まる品名」のように、文字列の一部で探したいときは、`LIKE` を使います。`%` は「何文字でもよい（0文字でもよい）」を表す記号です。

```python
# c で始まる品名
show("SELECT name FROM menu WHERE name LIKE 'c%'")

# e で終わる品名
show("SELECT name FROM menu WHERE name LIKE '%e'")
```

1つ目は、`coffee`、`cake`、`cookie` が出ます。2つ目は、次のように出ます。

```text
('coffee',)
('cake',)
('juice',)
('cookie',)
('latte',)
```

`'%e%'` と書くと、「`e` がどこかに入っている」という意味になります（先頭や最後にあっても当てはまります）。SQLite の `LIKE` は、英字（a〜z）の大文字と小文字を区別しないで探します（`'Coffee' LIKE 'c%'` も当てはまります）。ほかのデータベースでは区別するものもあるので、使うデータベースで確かめましょう。

### やってみよう

`'c%'` を `'%o%'` に変えて動かし、`o` が入っている品名を見ましょう（`coffee`、`cookie`、`soup` が出ます）。見たら、`'c%'` に戻しましょう。

## ORDER BY で並べ替える

`ORDER BY 列の名前` を足すと、その列の小さい順（昇順）に並びます。大きい順（降順）にしたいときは、列の名前の後ろに `DESC` を付けます。

```python
# 値段の高い順
show("SELECT name, price FROM menu ORDER BY price DESC, id")
```

次のように出ます。

```text
('pasta', 800)
('sandwich', 600)
('cake', 500)
('latte', 480)
('juice', 450)
('soup', 450)
('coffee', 400)
('tea', 350)
('pudding', 350)
('cookie', 250)
```

`ORDER BY price DESC, id` と、列を `,` で並べると、「まず値段の高い順。値段が同じものは、`id` の小さい順」という意味になります。`juice` と `soup` が同じ450円、`tea` と `pudding` が同じ350円なので、`id` で順番を決めています。

`ORDER BY` を書かないと、行の出る順番は、決まっていません。たまたま入れた順に出ることが多いのですが、そうなると決まっているわけではありません。順番が大事なときは、必ず `ORDER BY` を書きます。

列を2つ並べて、「種類ごとに、値段の高い順」にもできます。

```python
show("SELECT name, category, price FROM menu ORDER BY category, price DESC")
```

次のように出ます。

```text
('latte', 'drink', 480)
('juice', 'drink', 450)
('coffee', 'drink', 400)
('tea', 'drink', 350)
('pasta', 'food', 800)
('sandwich', 'food', 600)
('soup', 'food', 450)
('cake', 'sweet', 500)
('pudding', 'sweet', 350)
('cookie', 'sweet', 250)
```

まず `category` の順（`drink`、`food`、`sweet` と、アルファベット順）に並び、同じ `category` の中で、値段の高い順になっています。`DESC` は、すぐ前の列（`price`）だけにかかります。

### やってみよう

`ORDER BY price DESC, id` から `DESC` を取って動かし、安い順になることを見ましょう。見たら、`DESC` を戻しましょう。

## LIMIT で件数を決める

`LIMIT 件数` を最後に足すと、上から指定した件数だけを取り出します。`ORDER BY` と組み合わせると、「一番高いものを3つ」のような取り出し方ができます。

```python
# 値段の高い順に3つ
show("SELECT name, price FROM menu ORDER BY price DESC, id LIMIT 3")
```

次のように出ます。

```text
('pasta', 800)
('sandwich', 600)
('cake', 500)
```

`LIMIT` の後ろに `OFFSET 件数` を付けると、「上から何件を飛ばして」の指定ができます。「安い順に並べて、3件飛ばして、次の3件」は次のようになります。

```python
show("SELECT name, price FROM menu ORDER BY price, id LIMIT 3 OFFSET 3")
```

次のように出ます。

```text
('coffee', 400)
('juice', 450)
('soup', 450)
```

安い順は、`cookie`（250）、`tea`（350）、`pudding`（350）、`coffee`（400）、`juice`（450）、`soup`（450）、…と並ぶので、3件飛ばした4番目から、3件が出ています。たくさんの行があるテーブルの、1ページ目、2ページ目…を取り出すときに使える形です。

ここまでに出てきた `SELECT`、`FROM`、`WHERE`、`ORDER BY`、`LIMIT` は、**この順に**書きます。順番を変えると、エラーになります。

```text
SELECT 列 FROM テーブル WHERE 条件 ORDER BY 並べ方 LIMIT 件数
```

使わないものは省けますが、順番は守ります。

### やってみよう

「値段の高い順に3つ」のセルの `LIMIT 3` を `LIMIT 5` に変えて動かし、5行出ることを見ましょう。見たら、`3` に戻しましょう。

## 重なりをなくす（DISTINCT）

列の値には、同じものが何度も出てきます。`SELECT category FROM menu` は10行出ますが、`drink` などが重なります。`DISTINCT` を付けると、重なりを1つにまとめて出します。

```python
show("SELECT DISTINCT category FROM menu")
```

次のように出ます。

```text
('drink',)
('sweet',)
('food',)
```

どんな種類があるのかを知りたいときに使えます。ここでも `ORDER BY` を書いていないので、出る順番は決まっていません。順番をそろえたいときは、`ORDER BY category` を足します。種類ごとの件数や平均を出す方法は、教材8 第4回「集計」で扱います。

## 検索する関数を作る

ここまでは、SQL の文を、`show("...")` の中に固定で書いてきました。条件を変えながら何度も使うときは、教材1 第1部 第8回「関数」で習った関数にして、条件を引数で渡すと便利です。条件の値は、SQL の文の中に文字列として書き込まず、`?` で渡します（教材8 第2回「データベースとは」の `INSERT` と同じ使い方です）。

```python
def names_in_category(category, max_price):
    # category の行のうち、max_price 円以下の品名を、安い順に返す
    rows = conn.execute(
        "SELECT name FROM menu WHERE category = ? AND price <= ? ORDER BY price, id",
        (category, max_price),
    ).fetchall()
    return [row[0] for row in rows]   # ('tea',) のタプルから、中身だけを取り出す

print(names_in_category("drink", 400))
print(names_in_category("sweet", 400))
print(names_in_category("food", 100))
```

次のように出ます。

```text
['tea', 'coffee']
['cookie', 'pudding']
[]
```

3つ目は、100円以下の food が無いので、空のリストになります。

`?` を使わずに、`f"... category = '{category}'"` のように、値を文字列の中に直接書き込むと、値に `'` などが入ったときに、SQL の文が壊れてしまいます。悪意のある入力で、データベースを勝手に操作される危険もあります。値を渡すときは、必ず `?` を使いましょう。

### やってみよう

`names_in_category("drink", 400)` を `names_in_category("drink", 480)` に変えて動かし、`latte` が増えることを見ましょう。見たら、`400` に戻しましょう。

## 実例：読書記録から探す

教材8 第2回「データベースとは」で作った読書記録を、少し増やして、取り出してみます。ジャンルの列（`genre`）を足し、8冊にします。

```python
reading = sqlite3.connect(":memory:")
reading.execute("""
CREATE TABLE reading_log (
    id INTEGER PRIMARY KEY,
    title TEXT,
    genre TEXT,
    pages INTEGER,
    finished TEXT
)
""")

book_rows = [
    (1, "Python 入門", "tech", 240, "2026-04-10"),
    (2, "統計の考え方", "tech", 180, "2026-05-02"),
    (3, "文章の書き方", "language", 120, "2026-05-20"),
    (4, "世界の歴史", "history", 320, "2026-06-15"),
    (5, "数学の散歩", "math", 210, "2026-06-30"),
    (6, "日本語の謎", "language", 150, "2026-07-08"),
    (7, "データの見方", "tech", 160, "2026-07-25"),
    (8, "古代の文明", "history", 280, "2026-08-12"),
]
reading.executemany("INSERT INTO reading_log VALUES (?, ?, ?, ?, ?)", book_rows)
reading.commit()

def show_reading(sql, params=()):
    rows = reading.execute(sql, params).fetchall()
    for row in rows:
        print(row)
    if len(rows) == 0:
        print("（該当する行なし）")

# 6 月以降に読み終えた本を、読み終えた順に
show_reading("SELECT title, finished FROM reading_log WHERE finished >= '2026-06-01' ORDER BY finished")
```

次のように出ます。

```text
('世界の歴史', '2026-06-15')
('数学の散歩', '2026-06-30')
('日本語の謎', '2026-07-08')
('データの見方', '2026-07-25')
('古代の文明', '2026-08-12')
```

日付は `'2026-06-15'` のように、年・月・日の順に、けたをそろえて書いた文字列にしています。この形だと、文字列として比べても、日付の前後の順と同じになるので、`>=` や `ORDER BY` がそのまま使えます。`'2026-6-5'` のように、けたをそろえないと、順番がずれてしまいます。

次は、ページ数の多い本から、上位3冊です。

```python
show_reading("SELECT title, pages FROM reading_log ORDER BY pages DESC, id LIMIT 3")
```

次のように出ます。

```text
('世界の歴史', 320)
('古代の文明', 280)
('Python 入門', 240)
```

最後に、「`の` を題名に含む本のうち、tech 以外のもの」を探します。

```python
show_reading("SELECT title, genre FROM reading_log WHERE title LIKE '%の%' AND genre <> 'tech' ORDER BY id")
```

次のように出ます。

```text
('文章の書き方', 'language')
('世界の歴史', 'history')
('数学の散歩', 'math')
('日本語の謎', 'language')
('古代の文明', 'history')
```

`統計の考え方` と `データの見方` にも `の` が入っていますが、`genre` が `tech` なので、`genre <> 'tech'` で除かれています。`'%の%'` のように日本語でも `LIKE` が使えます。

AI に、「ページ数が 200 以上で、6 月以降に読み終えた本を、新しい順に出したい」のように相談するときは、列の名前と、並べ方の希望を伝えると、`WHERE` と `ORDER BY` の入った SQL が返ってきます。返ってきた SQL は、小さな表で動かし、自分で数えた結果と合うかを確かめましょう。

## 例題

この回の `conn`（`menu`）を使います。

### 問1（コードを少し変える）

次のコードは、`menu` の行のうち、値段が 500 円以上の行の、品名と値段を出します。動かしたあと、下の空のセルで、`category` が `drink` の行の、品名と値段を出すように変えてください（`coffee`、`tea`、`juice`、`latte` の4行が出ます）。

```python
show("SELECT name, price FROM menu WHERE price >= 500")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。SELECT name, price FROM menu WHERE price >= 500 で行を絞っています。category が drink の行だけに変えたいです。答えは言わずに、WHERE の中をどう変えるかのヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、値段の高い順に、上から3つを出します。動かしたあと、下の空のセルで、値段の**安い**順に、上から2つ（`cookie`、`tea`）を出すように変えてください。同じ値段のときは `id` の小さい順にします。

```python
show("SELECT name, price FROM menu ORDER BY price DESC, id LIMIT 3")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。ORDER BY price DESC, id LIMIT 3 で、値段の高い順に3件出しています。安い順に2件にしたいです。答えは言わずに、変える場所のヒントを 1 つだけください。」

### 問3（自分で書く）

`category` が `sweet` か `food` のうち、値段が 500 円以下の行の、品名と値段を、安い順に出してください。同じ値段のときは `id` の小さい順にします。`cookie`、`pudding`、`soup`、`cake` の順に4行が出ます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。category が sweet か food で、price が 500 以下の行を、price の小さい順に出したいです。答えは言わずに、WHERE の中の条件のつなぎ方のヒントを 1 つだけください。」

### 問4（自分で書く）

関数 `search_menu(word, max_price)` を作ってください。

- `menu` の `name` に、文字列 `word` を含む行のうち、値段が `max_price` 円以下のものの、品名を、安い順に（同じ値段のときは `id` の小さい順に）、リストで返す
- `word` と `max_price` は `?` で渡す。`LIKE` に渡す形（`%` で `word` をはさんだもの）は、Python の側で、`"%" + word + "%"` のようにして作る

`search_menu("e", 400)` は `['cookie', 'tea', 'coffee']`、`search_menu("zzz", 1000)` は `[]` になることを確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の sqlite3 で、LIKE を使って、品名に特定の文字を含む行を探す関数を作りたいです。値は ? で渡したいです。答えは言わずに、% を付ける場所のヒントを 1 つだけください。」

## この回のポイント

- `SELECT 列 FROM テーブル` で、ほしい列だけを取り出す。`*` はすべての列。計算した列には `AS` で別名を付けられる
- `WHERE` で行を絞る。比較は `=`、`<>`、`>`、`<` など。文字列はシングルクォートで囲む。`AND`、`OR`、`NOT`、`IN`、`BETWEEN`、`LIKE` で条件を組み合わせる
- `ORDER BY` で並べ、`DESC` で逆順にする。順番が大事なときは必ず書く。`LIMIT` で件数、`OFFSET` で飛ばす件数を決める
- 書く順番は `SELECT`、`FROM`、`WHERE`、`ORDER BY`、`LIMIT`
- 条件の値は、SQL の文に書き込まず、`?` で渡す

## 解答

### 問1の解答

```python
show("SELECT name, price FROM menu WHERE category = 'drink'")
```

次のように出ます。

```text
('coffee', 400)
('tea', 350)
('juice', 450)
('latte', 480)
```

`price >= 500` を `category = 'drink'` に変えるだけです。文字列は、シングルクォートで囲みます。

### 問2の解答

```python
show("SELECT name, price FROM menu ORDER BY price, id LIMIT 2")
```

次のように出ます。

```text
('cookie', 250)
('tea', 350)
```

`DESC` を取ると、安い順になります。`tea` と `pudding` は同じ350円ですが、`id` が小さい `tea`（2）が先に来ます。`LIMIT` を `2` にしています。

### 問3の解答

```python
show("SELECT name, price FROM menu WHERE category IN ('sweet', 'food') AND price <= 500 ORDER BY price, id")
```

次のように出ます。

```text
('cookie', 250)
('pudding', 350)
('soup', 450)
('cake', 500)
```

`category = 'sweet' OR category = 'food'` と書いても、同じです。その場合は、かっこで囲んでから `AND price <= 500` につなぎます。かっこが無いと、`AND` が先にまとまり、「`sweet` の行（値段は見ない）、または、`food` で500円以下の行」という意味になります。今の `menu` では `sweet` がすべて500円以下なので、たまたま同じ結果になりますが、600円の `sweet` があれば、それも出てしまいます。

### 問4の解答

```python
def search_menu(word, max_price):
    pattern = "%" + word + "%"   # word の前後に % を付ける
    rows = conn.execute(
        "SELECT name FROM menu WHERE name LIKE ? AND price <= ? ORDER BY price, id",
        (pattern, max_price),
    ).fetchall()
    return [row[0] for row in rows]

print(search_menu("e", 400))
print(search_menu("zzz", 1000))
```

`['cookie', 'tea', 'coffee']` と `[]` が出ます。`name` に `e` を含む行は、`coffee`（400）、`tea`（350）、`cake`（500）、`juice`（450）、`cookie`（250）、`latte`（480）の6つで、400円以下は `cookie`、`tea`、`coffee` の3つです。`%` を付けた文字列は、Python で作ってから、`?` に渡しています。

次の回：第4回「集計」
