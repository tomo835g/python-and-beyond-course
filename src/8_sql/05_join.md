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

# 教材8「データベースと SQL」第5回　表をつなぐ

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/8_sql/05_join.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- `INNER JOIN` と `LEFT JOIN` で、2つの表を、共通の値でつなげて読める
- つなぐ条件（`ON`）を書き忘れると行が爆発的に増えることが分かり、外部キーの役割を説明できる
- つないだ表を集計するとき、行が重複して数え過ぎることに気づき、防げる

## 先に済ませておく回

- 教材1 第1部 第2回「分からないときは AI に聞く」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材8 第1回「この教材での AI の使い方」
- 教材8 第2回「データベースとは」
- 教材8 第3回「取り出す」
- 教材8 第4回「集計」

## 試すテーブルを用意する

教材8 第2回「データベースとは」で見たとおり、データベースには、表（テーブル）をいくつも入れられます。品名や値段は、メニューの表 `menu` にだけ書き、注文の表 `orders` には、メニューの番号（`menu_id`）だけを書いておくと、値段が変わっても1か所を直せば済みます。ただ、そのままでは、注文の一覧を見ても、`menu_id` が `1` だと言われても、何の品なのか分かりません。この回では、**2つの表をつなげて、1つの表のように読む**方法を扱います。

この回は1本で完結させるため、教材8 第3回「取り出す」と同じ喫茶店のメニュー `menu`（10行）と、注文の表 `orders`（8行）を作ります。`orders` の1行は、「どの品が、いくつ注文されたか」の1件の記録です。`menu_id` は、`menu` の `id` と同じ値を入れます。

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

conn.execute("""
CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    menu_id INTEGER,
    qty INTEGER
)
""")
# menu_id は、menu の id と同じ値。個数は qty
order_rows = [
    (1, 1, 3), (2, 2, 2), (3, 3, 1), (4, 1, 2),
    (5, 2, 4), (6, 4, 1), (7, 6, 2), (8, 1, 1),
]
conn.executemany("INSERT INTO orders VALUES (?, ?, ?)", order_rows)
conn.commit()

# クエリを実行して、取り出した行を1行ずつ表示する関数
def show(sql, params=()):
    rows = conn.execute(sql, params).fetchall()
    for row in rows:
        print(row)
    if len(rows) == 0:
        print("（該当する行なし）")

print("menu の件数：", len(menu_rows), "／ orders の件数：", len(order_rows))
show("SELECT * FROM orders ORDER BY id")
```

次のように出ます。

```text
menu の件数： 10 ／ orders の件数： 8
(1, 1, 3)
(2, 2, 2)
(3, 3, 1)
(4, 1, 2)
(5, 2, 4)
(6, 4, 1)
(7, 6, 2)
(8, 1, 1)
```

`orders` だけを見ても、`1` が何の品か分かりません。`show` は、教材8 第3回「取り出す」と同じ、結果を見るための関数です。

## INNER JOIN：両方に相手がある行だけをつなぐ

`menu_id` が `1` なら `menu` の `id` が `1` の行（`coffee`）、というように、2つの表の対応する行をつなげるのが `JOIN` です。まずは `INNER JOIN` を使います。

```python
show("""
SELECT o.id, m.name, m.price, o.qty
FROM orders AS o
INNER JOIN menu AS m ON o.menu_id = m.id
ORDER BY o.id
""")
```

次のように出ます。

```text
(1, 'coffee', 400, 3)
(2, 'tea', 350, 2)
(3, 'cake', 500, 1)
(4, 'coffee', 400, 2)
(5, 'tea', 350, 4)
(6, 'juice', 450, 1)
(7, 'sandwich', 600, 2)
(8, 'coffee', 400, 1)
```

読み方は、次のとおりです。

- `FROM orders AS o` は、「注文の表を、`o` という短い名前で呼ぶ」という意味です。`AS` で別名を付けるのは、列の別名（教材8 第3回「取り出す」）と同じ書き方で、表にも付けられます
- `INNER JOIN menu AS m` は、「メニューの表を、`m` と呼んで、つなぐ」という意味です
- `ON o.menu_id = m.id` が、**つなぐ条件**です。「注文の `menu_id` と、メニューの `id` が等しい行どうしを、つなぐ」と読みます。`表の名前.列の名前` と書くと、どちらの表の列なのかが決まります

`orders` の8行それぞれに、対応する `menu` の1行がつながり、品名と値段が横に並びました。「注文の記録」と「メニューの情報」が、1つの表のように読めます。`INNER JOIN` は、**どちらの表にも相手がある行だけ**を残します。ここでは、8行すべてに相手がいたので、8行です。

別名を付けた表の列は、`o.qty` のように書きます。両方の表に同じ名前の列（ここでは `id`）があるのに、どちらの表のものか書かないと、SQL は選べません。

```python tags=["raises-exception"]
show("""
SELECT id, name
FROM orders AS o
INNER JOIN menu AS m ON o.menu_id = m.id
""")
```

`sqlite3.OperationalError: ambiguous column name: id`（`id` という列名があいまい）というエラーが出ます。`o.id` か `m.id` のように、表の名前を付けると直ります。表をつなぐときは、**列には、どの表のものかを付ける**癖をつけると安心です。

つないだ結果にも、`WHERE`、`ORDER BY`、集計などが、これまでどおり使えます。

```python
show("""
SELECT m.name, o.qty
FROM orders AS o
INNER JOIN menu AS m ON o.menu_id = m.id
WHERE o.qty >= 3
ORDER BY m.name
""")
```

次のように出ます。

```text
('coffee', 3)
('tea', 4)
```

個数が3以上の注文は、`coffee` の3個と `tea` の4個です。

なお、`INNER JOIN` は、`INNER` を省いて `JOIN` とだけ書いても同じ意味です。

### やってみよう

上の `WHERE o.qty >= 3` を `WHERE o.qty >= 2` に変えて動かし、行が増えることを見ましょう。見たら、`3` に戻しましょう。

## つなぐ条件を書き忘れると

`ON` を書き忘れると、どうなるでしょうか。SQLite では、`FROM menu JOIN orders` のように `ON` を書かなくてもエラーにならず、**2つの表の行の、すべての組み合わせ**ができます。

```python
show("SELECT COUNT(*) FROM menu JOIN orders")
```

`(80,)` と出ます。`menu` の10行と `orders` の8行の、すべての組み合わせの `10 × 8 = 80` 行です。本来は8行のはずなので、行が10倍に増えてしまいました。

```python
show("SELECT m.name, o.id, o.qty FROM menu AS m JOIN orders AS o ORDER BY m.id, o.id LIMIT 3")
```

次のように出ます。

```text
('coffee', 1, 3)
('coffee', 2, 2)
('coffee', 3, 1)
```

`coffee` と、注文1・2・3が、`menu_id` に関係なくつながっています。注文2は `tea` の注文なのに、`coffee` と組み合わされています。これでは意味のある結果になりません。

つないだあとに、行数が思ったより増えた（または、数字が大きくなり過ぎた）ときは、まず**つなぐ条件を書き忘れていないか**を疑ってください。つないだ結果の行数が、元の表より極端に増えるのは、危険の合図です。

### やってみよう

`SELECT COUNT(*) FROM menu AS m JOIN orders AS o ON o.menu_id = m.id` を動かして、`ON` を付けると `(8,)` に戻ることを確かめましょう。

## 外部キー：表と表の約束

`orders` の `menu_id` のように、**別の表の主キーを指す列**を、**外部キー**と呼びます。`JOIN` の `ON` では、外部キーと、指している先の主キーを、等号で結ぶのが基本です。

実は、ここまでの `orders` は、`menu_id` が外部キーになる、という約束を、SQLite に伝えていません。伝えていないと、`menu` に無い番号（たとえば `99`）を入れても、そのまま入ってしまいます。約束を伝えるには、`CREATE TABLE` で `FOREIGN KEY` を指定し、さらに SQLite では、`PRAGMA foreign_keys = ON` を実行して、確認を有効にします。ほかの表を壊さないよう、この節では、小さな表を別のデータベース `fk` に作ります。

`PRAGMA` は、教材8 第2回「データベースとは」で、列の情報を調べるのに使いました。SQLite の設定を変えるときにも使います。`PRAGMA foreign_keys = ON` は、外部キーの確認を有効にします。SQLite では、この確認が最初は無効で、設定は接続ごとなので、接続を作るたびに、最初に実行します。

```python
fk = sqlite3.connect(":memory:")
fk.execute("PRAGMA foreign_keys = ON")
fk.execute("CREATE TABLE shop_menu (id INTEGER PRIMARY KEY, name TEXT)")
fk.execute("""
CREATE TABLE shop_orders (
    id INTEGER PRIMARY KEY,
    menu_id INTEGER,
    qty INTEGER,
    FOREIGN KEY (menu_id) REFERENCES shop_menu (id)
)
""")
fk.execute("INSERT INTO shop_menu VALUES (1, 'coffee')")
fk.execute("INSERT INTO shop_orders VALUES (1, 1, 3)")   # menu_id = 1 は、shop_menu にある
print("入れた件数：", fk.execute("SELECT COUNT(*) FROM shop_orders").fetchone()[0])
```

`入れた件数： 1` と出ます。`FOREIGN KEY (menu_id) REFERENCES shop_menu (id)` が、「`menu_id` は、`shop_menu` の `id` を指す」という約束です。では、`shop_menu` に無い番号を入れるとどうなるでしょうか。

```python tags=["raises-exception"]
fk.execute("INSERT INTO shop_orders VALUES (2, 99, 1)")   # 99 は shop_menu に無い
```

`sqlite3.IntegrityError: FOREIGN KEY constraint failed`（外部キーの約束が守られていない）というエラーが出て、行は入りません。存在しない品の注文が、あとから見つからなくなる、という事故を、入れる時点で防げます。

約束を伝えていない（または `PRAGMA` を実行していない）と、`99` も入ってしまいます。そのとき、`INNER JOIN` でつなぐと、相手のいない注文は、結果から消えてしまいます（数字の合計が合わなくなる原因になります）。外部キーは、表と表の関係を守る約束で、`JOIN` の結果が正しいことを支えます。

この回のこの後の例では、短くするため、`orders` に `FOREIGN KEY` は付けませんが、`menu_id` が外部キーである、という意味で使います。

### やってみよう

上の `INSERT INTO shop_orders VALUES (2, 99, 1)` を `INSERT INTO shop_orders VALUES (3, 1, 1)` に変えて（注文の番号を `3` に、`menu_id` を `1` に）動かし、今度はエラーにならないことを見ましょう。見たら、`(2, 99, 1)` に戻しましょう（注文の番号を `2` のまま `99` だけ `1` にすると、戻して動かし直したときに、番号 `2` が重なるという別のエラーが出てしまいます）。

## LEFT JOIN：片方の表の行を、全部残す

`INNER JOIN` は、相手のいる行だけを残しました。注文の無い品（たとえば `cookie`）は、`menu` からつないだ結果には出てきません。「メニューのすべての品について、注文を見たい。注文の無い品も、残したい」ときは、`LEFT JOIN` を使います。

```python
show("""
SELECT m.name, o.id, o.qty
FROM menu AS m
LEFT JOIN orders AS o ON o.menu_id = m.id
ORDER BY m.id, o.id
""")
```

次のように出ます。

```text
('coffee', 1, 3)
('coffee', 4, 2)
('coffee', 8, 1)
('tea', 2, 2)
('tea', 5, 4)
('cake', 3, 1)
('juice', 6, 1)
('cookie', None, None)
('sandwich', 7, 2)
('pasta', None, None)
('pudding', None, None)
('soup', None, None)
('latte', None, None)
```

`FROM menu AS m LEFT JOIN orders AS o` の、**左側の表（`FROM` に書いた `menu`）の行は、すべて残ります**。注文のあった `coffee` は注文の数だけ（3行）、注文の無い `cookie` などは、注文の列が `None`（`NULL`、教材8 第4回「集計」）の1行になります。全部で13行です（`INNER JOIN` なら、注文のある品の分の8行だけでした）。

`LEFT JOIN` で、`NULL` の行だけを取り出すと、「注文が1件も無い品」が分かります。

```python
show("""
SELECT m.name
FROM menu AS m
LEFT JOIN orders AS o ON o.menu_id = m.id
WHERE o.id IS NULL
ORDER BY m.id
""")
```

次のように出ます。

```text
('cookie',)
('pasta',)
('pudding',)
('soup',)
('latte',)
```

`IS NULL` は、教材8 第4回「集計」で見た「値が無い」を探す書き方です。注文の無い5品が出ました。`o.id` は、注文の表の主キーなので、相手がいるときは `NULL` にならない、と分かっていて、「相手がいない」の目印に使えます。

`LEFT JOIN` で、**右側の表の条件を `WHERE` に書く**と、`NULL` の行が落ちて、結果が `INNER JOIN` と同じになってしまいます（上の `o.id IS NULL` のように、`NULL` の行を探す条件は別です）。条件の置き場所で、結果が変わります。

```python
# ON に条件を書く：menu の行は全部残り、条件に合う注文だけがつながる
show("""
SELECT m.name, o.qty
FROM menu AS m
LEFT JOIN orders AS o ON o.menu_id = m.id AND o.qty >= 3
ORDER BY m.id, o.id
LIMIT 4
""")
print("--")
# WHERE に条件を書く：つないだあとに絞るので、NULL の行が落ちる
show("""
SELECT m.name, o.qty
FROM menu AS m
LEFT JOIN orders AS o ON o.menu_id = m.id
WHERE o.qty >= 3
ORDER BY m.id
""")
```

次のように出ます。

```text
('coffee', 3)
('tea', 4)
('cake', None)
('juice', None)
--
('coffee', 3)
('tea', 4)
```

`ON` の側に書くと、「つなぐ相手の条件」になり、`menu` の行は残ります。`WHERE` の側に書くと、「つないだあとの行の絞り込み」になり、`NULL` の行は条件を満たさないので消えます。「全部残したい」ときは、`ON` に書く、と覚えてください。

### やってみよう

上の最初の SQL の `o.qty >= 3` を `o.qty >= 2` に変えて動かし、`coffee` と `tea` が2行ずつになることを見ましょう（`LIMIT 4` なので、出るのは上の4行だけです）。見たら、`3` に戻しましょう。

## つないだ表を集計する：行の重複に注意

表をつないでから集計すると、強力です。品ごとの売れた個数と売上（値段 × 個数の合計）を出します。注文の無い品も `0` で残したいので、`LEFT JOIN` と、教材8 第4回「集計」で見た `COALESCE` を使います。

```python
show("""
SELECT m.name,
       COALESCE(SUM(o.qty), 0) AS total_qty,
       COALESCE(SUM(o.qty * m.price), 0) AS sales
FROM menu AS m
LEFT JOIN orders AS o ON o.menu_id = m.id
GROUP BY m.id
ORDER BY sales DESC, m.id
""")
```

次のように出ます。

```text
('coffee', 6, 2400)
('tea', 6, 2100)
('sandwich', 2, 1200)
('cake', 1, 500)
('juice', 1, 450)
('cookie', 0, 0)
('pasta', 0, 0)
('pudding', 0, 0)
('soup', 0, 0)
('latte', 0, 0)
```

`coffee` は、6個売れて、`400 × 6 = 2400` 円です。

教材8 第4回「集計」では、`SELECT` に書く列は、`GROUP BY` の列か、集計関数の中の列にする、と説明しました。ここでは `GROUP BY m.id` なのに、`m.name` も書いています。`id` は主キーなので、同じ `id` のグループの中では、品名も必ず1つに決まります。そのため、SQLite では、この場合は書いても困りません（ほかのデータベースには、エラーにするものもあります）。

ここまでは問題ありません。しかし、つないだ表の集計には、**行が重複して、数え過ぎる**落とし穴があります。

つなぐと、`menu` の1行は、注文の数だけ複製されます（`coffee` は3行）。この複製された行を、`menu` 側の列で集計すると、数え過ぎます。たとえば、「注文のあった品の値段の合計」を出そうとして、つないでから `SUM(m.price)` を出してみます。

```python
show("""
SELECT SUM(m.price)
FROM menu AS m
INNER JOIN orders AS o ON o.menu_id = m.id
""")
show("""
SELECT SUM(price)
FROM menu
WHERE id IN (SELECT menu_id FROM orders)
""")
```

次のように出ます。

```text
(3450,)
(2300,)
```

注文のあった品は、`coffee`（400）、`tea`（350）、`cake`（500）、`juice`（450）、`sandwich`（600）の5品で、値段の合計は `2300` です。1つ目の `3450` は、`coffee` が3回、`tea` が2回、足されているので、数え過ぎです。2つ目の SQL は、`IN` を使って「注文に出てくる品の `id`」だけに `menu` を絞り、つながずに、値段の合計を出しています。`WHERE id IN (...)` の `( ... )` の中の `SELECT` は、「`orders` に出てくる `menu_id` の一覧」を作る、小さな SQL です（詳しくは、教材8 第8回「問い合わせを組み立てる（サブクエリと WITH）」で扱います）。

個数を数えるときも同じです。種類ごとに、「何品の注文があったか」を数えます。

```python
show("""
SELECT m.category, COUNT(*) AS n_rows, COUNT(DISTINCT m.id) AS n_items
FROM menu AS m
INNER JOIN orders AS o ON o.menu_id = m.id
GROUP BY m.category
ORDER BY m.category
""")
```

次のように出ます。

```text
('drink', 6, 3)
('food', 1, 1)
('sweet', 1, 1)
```

`COUNT(*)` は、つないだ**行の数**（`drink` は6件の注文）、`COUNT(DISTINCT m.id)` は、**品の数**（`drink` は、`coffee`、`tea`、`juice` の3品）です。数えたいものは「注文の件数」なのか「品の数」なのかを、先に決めてください。「品の数」を数えたいときは、`COUNT(DISTINCT m.id)` のように、重なりをなくして数えます。

`LEFT JOIN` で、注文の無い行を数えるときにも、似た落とし穴があります。

```python
show("""
SELECT m.name, COUNT(*) AS wrong, COUNT(o.id) AS right_count
FROM menu AS m
LEFT JOIN orders AS o ON o.menu_id = m.id
GROUP BY m.id
ORDER BY m.id
LIMIT 6
""")
```

次のように出ます。

```text
('coffee', 3, 3)
('tea', 2, 2)
('cake', 1, 1)
('juice', 1, 1)
('cookie', 1, 0)
('sandwich', 1, 1)
```

注文の無い `cookie` は、`LEFT JOIN` で、`NULL` の1行になります。`COUNT(*)` は、その行も数えるので `1` になりますが、注文は0件です。`COUNT(o.id)` は、`NULL` を数えないので、`0` と正しく出ます（教材8 第4回「集計」の、`COUNT(*)` と `COUNT(列)` の違いです）。**`LEFT JOIN` で件数を数えるときは、右側の表の列を `COUNT` に書く**、と覚えてください。

つないでから集計するときは、次の3つを、結果を使う前に確かめましょう。

- つなぐ条件（`ON`）を書いたか
- つないだ結果の行数は、予想と合っているか（まず、つないだだけの結果の行数を見る）
- 数えたり合計したりする列は、複製される側の表の列ではないか

## 実例：品ごと・種類ごとの売上をまとめる

`menu` と `orders` をつないで、喫茶店の、種類ごとの売上をまとめます。売上は、値段 × 個数の合計です。注文の無い種類も、`0` で残します。

```python
show("""
SELECT m.category,
       COUNT(o.id) AS n_orders,
       COALESCE(SUM(o.qty), 0) AS total_qty,
       COALESCE(SUM(o.qty * m.price), 0) AS sales
FROM menu AS m
LEFT JOIN orders AS o ON o.menu_id = m.id
GROUP BY m.category
ORDER BY sales DESC
""")
```

次のように出ます。

```text
('drink', 6, 13, 4950)
('food', 1, 2, 1200)
('sweet', 1, 1, 500)
```

`drink` は注文6件、13個、売上4950円で、1位です。`COUNT(o.id)` で数えているので、注文の件数が正しく出ています。

次に、「注文のあった品だけ」の、売上の高い品を、上から3つ取り出します（`LIMIT` は、教材8 第3回「取り出す」）。

```python
show("""
SELECT m.name, SUM(o.qty * m.price) AS sales
FROM orders AS o
INNER JOIN menu AS m ON o.menu_id = m.id
GROUP BY m.id
ORDER BY sales DESC
LIMIT 3
""")
```

次のように出ます。

```text
('coffee', 2400)
('tea', 2100)
('sandwich', 1200)
```

`coffee`、`tea`、`sandwich` の順です。AI に、「注文の表とメニューの表をつないで、種類ごとの売上を出したい」のように相談するときは、**2つの表の名前、列の名前、どの列どうしで対応するのか**（`orders.menu_id` が `menu.id` を指している、など）を、伝えると、`JOIN` の入った SQL が返ってきます。返ってきた SQL は、行数の少ない表で動かして、①つなぐ条件があるか、②相手のいない行をどう扱っているか（`INNER JOIN` か `LEFT JOIN` か）、③数え過ぎていないか、を、自分で数えた結果と合わせて確かめましょう。

## 例題

この回の `conn`（`menu` と `orders`）を使います。

### 問1（コードを少し変える）

次のコードは、注文ごとに、番号・品名・個数を出します。動かしたあと、下の空のセルで、個数のかわりに、**小計**（`m.price * o.qty`、`subtotal` という別名を付ける）を出すように変えてください（先頭の行は `(1, 'coffee', 1200)` です）。

```python
show("""
SELECT o.id, m.name, o.qty
FROM orders AS o
INNER JOIN menu AS m ON o.menu_id = m.id
ORDER BY o.id
""")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。orders と menu を INNER JOIN して、注文ごとに品名と個数 o.qty を出しています。個数のかわりに、値段と個数を掛けた小計を出したいです。答えは言わずに、変える場所のヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、品ごとの注文の件数を出しますが、注文の無い品が出てきません（5行が出ます）。動かしたあと、下の空のセルで、注文の無い品も `0` 件として出すように変えてください（10行になり、`('cookie', 0)` なども出ます）。

```python
show("""
SELECT m.name, COUNT(*) AS n
FROM menu AS m
INNER JOIN orders AS o ON o.menu_id = m.id
GROUP BY m.id
ORDER BY m.id
""")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。menu と orders を INNER JOIN して、品ごとの注文の件数を数えていますが、注文の無い品が出ません。0 件の品も出したいです。答えは言わずに、変える場所のヒントを 2 つ以内で教えてください。」

### 問3（自分で書く）

`menu` と `orders` をつないで、種類（`category`）ごとの売上（値段 × 個数の合計）を、`sales` という別名を付けて、高い順に出してください。`('drink', 4950)`、`('food', 1200)`、`('sweet', 500)` の3行が出ます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。orders と menu をつないで、category ごとの売上（price × qty の合計）を高い順に出したいです。答えは言わずに、どの列どうしを ON で結ぶか、何を GROUP BY に書くかのヒントを 1 つだけください。」

### 問4（自分で書く）

一度も注文されていない品の、品名と値段を、値段の高い順に出してください。`('pasta', 800)`、`('latte', 480)`、`('soup', 450)`、`('pudding', 350)`、`('cookie', 250)` の5行が出ます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。menu と orders があり、注文が1件も無い品を探したいです。答えは言わずに、LEFT JOIN のあとで、どの列が NULL の行を探せばよいか、ヒントを 1 つだけください。」

## この回のポイント

- `JOIN ... ON` で、2つの表の、対応する行をつなぐ。`INNER JOIN` は、両方に相手がある行だけ、`LEFT JOIN` は、左側の表の行を全部残す（相手がいなければ `NULL`）
- `ON` を書き忘れると、すべての組み合わせができて、行が爆発的に増える（10行 × 8行で80行）。列には、`o.qty` のように、どの表のものかを付ける
- 外部キーは、別の表の主キーを指す列。`FOREIGN KEY` と `PRAGMA foreign_keys = ON` で、存在しない相手を入れられなくできる
- つないだ表の集計では、行が複製されて数え過ぎることがある。数えたいものを決め、`COUNT(DISTINCT ...)` や、右側の表の列の `COUNT(o.id)` を使い分ける

## 解答

### 問1の解答

```python
show("""
SELECT o.id, m.name, m.price * o.qty AS subtotal
FROM orders AS o
INNER JOIN menu AS m ON o.menu_id = m.id
ORDER BY o.id
""")
```

次のように出ます。

```text
(1, 'coffee', 1200)
(2, 'tea', 700)
(3, 'cake', 500)
(4, 'coffee', 800)
(5, 'tea', 1400)
(6, 'juice', 450)
(7, 'sandwich', 1200)
(8, 'coffee', 400)
```

`o.qty` を、`m.price * o.qty AS subtotal` に変えるだけです。値段は `menu` に、個数は `orders` にあるので、つないだことで、1つの式の中で掛けられます。

### 問2の解答

```python
show("""
SELECT m.name, COUNT(o.id) AS n
FROM menu AS m
LEFT JOIN orders AS o ON o.menu_id = m.id
GROUP BY m.id
ORDER BY m.id
""")
```

次のように出ます。

```text
('coffee', 3)
('tea', 2)
('cake', 1)
('juice', 1)
('cookie', 0)
('sandwich', 1)
('pasta', 0)
('pudding', 0)
('soup', 0)
('latte', 0)
```

変える場所は2つあります。`INNER JOIN` を `LEFT JOIN` にして、注文の無い品も残すこと。そして、`COUNT(*)` を `COUNT(o.id)` にして、`NULL` の行を数えないようにすることです。`COUNT(*)` のままだと、`cookie` などが、`0` ではなく `1` になってしまいます。

### 問3の解答

```python
show("""
SELECT m.category, SUM(o.qty * m.price) AS sales
FROM orders AS o
INNER JOIN menu AS m ON o.menu_id = m.id
GROUP BY m.category
ORDER BY sales DESC
""")
```

次のように出ます。

```text
('drink', 4950)
('food', 1200)
('sweet', 500)
```

`orders.menu_id` と `menu.id` を `ON` で結び、`m.category` で `GROUP BY` します。`drink` は、`coffee` の 2400、`tea` の 2100、`juice` の 450 を足した 4950 です。どの種類にも注文があるので、`INNER JOIN` でも `LEFT JOIN` でも同じ結果です（`LEFT JOIN` に `menu` を左側にして書いても、同じ3行が出ます）。

### 問4の解答

```python
show("""
SELECT m.name, m.price
FROM menu AS m
LEFT JOIN orders AS o ON o.menu_id = m.id
WHERE o.id IS NULL
ORDER BY m.price DESC
""")
```

次のように出ます。

```text
('pasta', 800)
('latte', 480)
('soup', 450)
('pudding', 350)
('cookie', 250)
```

`menu` を左にして `LEFT JOIN` し、相手のいない行（`o.id IS NULL`）だけを残します。そのあと、`ORDER BY m.price DESC` で、値段の高い順に並べます。

次の回：第6回「pandas と SQL を行き来する」
