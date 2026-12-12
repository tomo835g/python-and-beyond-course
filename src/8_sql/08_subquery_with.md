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

# 教材8「データベースと SQL」第8回　問い合わせを組み立てる（サブクエリと WITH）

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/8_sql/08_subquery_with.ipynb)

作者：Tomohiko KONNO ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- `WHERE` や `FROM` の中に別の `SELECT`（サブクエリ）を入れて、「平均より高いもの」や「集計した結果をもう一度集計する」問いを書ける
- `WITH` で、問いの途中の結果に名前を付け、段階に分けて読みやすく書ける
- 同じ問いを、サブクエリ・`JOIN`・`WITH` のどれでも書けることが分かり、読みやすさや行の重複で選べる

## 先に済ませておく回

- 教材1 第1部 第2回「分からないときは AI に聞く」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第11回「pandas」
- 教材8 第1回「この教材での AI の使い方」
- 教材8 第2回「データベースとは」
- 教材8 第3回「取り出す」
- 教材8 第4回「集計」
- 教材8 第5回「表をつなぐ」
- 教材8 第6回「pandas と SQL を行き来する」

## 問いを、小さな問いに分ける

「平均より高い品はどれか」という問いを、SQL で書くとき、これまでの知識だけだと、2回に分けることになります。1回目で平均を求め、その数字（たとえば `463`）を見て、2回目の `WHERE price > 463` に写す、という手順です。ところが、データが変われば平均も変わるので、写した数字は古くなります。

そこで、**1つの SQL の中に、別の `SELECT` を入れる**書き方があります。中に入れる `SELECT` を、**サブクエリ**（副問い合わせ）と呼びます。この回では、サブクエリと、それを読みやすくする `WITH` を扱います。

この回は1本で完結させるため、教材8 第3回「取り出す」と同じ喫茶店のメニュー `menu`（10行）と、日付つきの注文の表 `orders`（12行）を作ります。`orders` の1行は、「どの品が、いくつ、いつ注文されたか」の記録で、`menu_id` は `menu` の `id` と同じ値、`day` は注文の日付です（日付は、`2026-12-01` の形の文字列で入れます）。

```python
import sqlite3
import pandas as pd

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
    qty INTEGER,
    day TEXT
)
""")
order_rows = [
    (1, 1, 3, "2026-12-01"), (2, 2, 2, "2026-12-01"), (3, 3, 1, "2026-12-01"),
    (4, 1, 2, "2026-12-02"), (5, 2, 4, "2026-12-02"), (6, 4, 1, "2026-12-02"),
    (7, 6, 2, "2026-12-03"), (8, 1, 1, "2026-12-03"), (9, 7, 1, "2026-12-03"),
    (10, 3, 2, "2026-12-03"), (11, 10, 2, "2026-12-04"), (12, 1, 2, "2026-12-04"),
]
conn.executemany("INSERT INTO orders VALUES (?, ?, ?, ?)", order_rows)
conn.commit()

# クエリを実行して、取り出した行を1行ずつ表示する関数
def show(sql, params=()):
    rows = conn.execute(sql, params).fetchall()
    for row in rows:
        print(row)
    if len(rows) == 0:
        print("（該当する行なし）")

print("menu の件数：", len(menu_rows), "／ orders の件数：", len(order_rows))
show("SELECT AVG(price) FROM menu")
```

次のように出ます。

```text
menu の件数： 10 ／ orders の件数： 12
(463.0,)
```

`show` は、教材8 第3回「取り出す」と同じ、結果を見るための関数です。メニューの値段の平均は `463.0` 円でした。

## WHERE の中のサブクエリ：1つの値と比べる

平均を求める `SELECT AVG(price) FROM menu` を、かっこ `( )` で囲んで、`WHERE` の中に入れます。

```python
show("""
SELECT name, price
FROM menu
WHERE price > (SELECT AVG(price) FROM menu)
ORDER BY price DESC
""")
```

次のように出ます。

```text
('pasta', 800)
('sandwich', 600)
('cake', 500)
('latte', 480)
```

SQL は、**かっこの中（サブクエリ）を先に動かし**、その結果の `463.0` を使って、外側の `WHERE price > 463.0` を動かします。平均が変わっても、書き直す必要がありません。

ここで使ったサブクエリは、行も列も1つだけの結果（`463.0`）を返しています。1つの値を返すサブクエリは、`>`、`=` などで、ふつうの数字のように比べられます。

### やってみよう

`WHERE price > (SELECT AVG(price) FROM menu)` の `AVG` を `MIN` に変えて動かし、結果がどうなるか見ましょう（最も安い品 `cookie`（250円）より高い品が、`cookie` 以外の9品、出ます）。見たら、`AVG` に戻しましょう。

## IN：別の表の結果を、候補として使う

サブクエリが、**値を何行か**返すこともあります。そのときは、`=` ではなく、教材8 第3回「取り出す」で見た `IN`（「この中のどれかに一致する」）で受けます。たとえば、「注文が1件でもある品」は、次のように書けます。

```python
show("""
SELECT name
FROM menu
WHERE id IN (SELECT menu_id FROM orders)
ORDER BY id
""")
```

次のように出ます。

```text
('coffee',)
('tea',)
('cake',)
('juice',)
('sandwich',)
('pasta',)
('latte',)
```

`SELECT menu_id FROM orders` が、注文のあった品の番号を返し、外側が「`menu` の `id` が、その中にある行」を取り出します。`coffee` は何度も注文されていますが、`IN` は「あるかないか」を見るだけなので、`coffee` の行が重なって出ることはありません。

反対に、「1件も注文が無い品」は `NOT IN` です。

```python
show("""
SELECT name
FROM menu
WHERE id NOT IN (SELECT menu_id FROM orders)
ORDER BY id
""")
```

次のように出ます。

```text
('cookie',)
('pudding',)
('soup',)
```

教材8 第5回「表をつなぐ」で、`LEFT JOIN` と `IS NULL` を使って同じ問いを解きました。ここでは、サブクエリでも書けることを覚えておいてください（比べ方は、あとの「JOIN とサブクエリ、どちらで書くか」で見ます）。

`NOT IN` には、落とし穴が1つあります。**候補の中に `NULL` が1つでも混ざると、結果が1行も出なくなります**。

```python
show("SELECT name FROM menu WHERE id NOT IN (1, 2, NULL)")
```

`（該当する行なし）` と出ます。`NULL` は「値が分からない」ことなので、「`3` は、`NULL` と等しくない」とは言い切れず、どの行も条件を満たせないのです。`orders.menu_id` に `NULL` が入りうる表で `NOT IN` を使うと、結果が空になることがあります。迷ったら、サブクエリの中に `WHERE menu_id IS NOT NULL` を付けるか、`LEFT JOIN ... IS NULL` を使います。

### やってみよう

「注文が1件でもある品」を出した `IN` のセルで、サブクエリ `SELECT menu_id FROM orders` の `orders` のあとに `WHERE day = '2026-12-03'` を付けて、12月3日に注文のあった品だけを取り出しましょう（`coffee`、`cake`、`sandwich`、`pasta` の4行が出ます）。

## FROM の中のサブクエリ：集計した結果を、もう一度集計する

サブクエリは、`FROM` の中にも入れられます。この場合、**サブクエリの結果を、1つの表のように使います**。集計した結果を、さらに集計したいときに便利です。

まず、日ごとの売上（値段 × 個数の合計）を求めます。教材8 第5回「表をつなぐ」で見た、表をつなぐ集計です。

```python
show("""
SELECT o.day, SUM(o.qty * m.price) AS sales
FROM orders AS o
INNER JOIN menu AS m ON o.menu_id = m.id
GROUP BY o.day
ORDER BY o.day
""")
```

次のように出ます。

```text
('2026-12-01', 2400)
('2026-12-02', 2650)
('2026-12-03', 3400)
('2026-12-04', 1760)
```

では、「1日あたりの売上の平均と、最大」は、どう求めるでしょうか。`AVG(SUM(...))` のように、集計関数の中に集計関数を入れることはできません。そこで、日ごとの売上を求める SQL を、`FROM` の中に入れて、その結果をもう一度集計します。

```python
show("""
SELECT AVG(d.sales), MAX(d.sales)
FROM (
    SELECT o.day, SUM(o.qty * m.price) AS sales
    FROM orders AS o
    INNER JOIN menu AS m ON o.menu_id = m.id
    GROUP BY o.day
) AS d
""")
```

次のように出ます。

```text
(2552.5, 3400)
```

1日あたりの売上の平均は `2552.5` 円、最も多い日は `3400` 円です。`FROM ( ... ) AS d` の、`d` が、サブクエリの結果につけた名前です。`FROM` の中に入れたサブクエリには、**必ず名前（別名）を付けます**。外側からは、`d.sales` のように、ふつうの表と同じく読めます。

### やってみよう

外側の `SELECT AVG(d.sales), MAX(d.sales)` を、`SELECT MIN(d.sales), MAX(d.sales)` に変えて動かし、売上が最も少ない日と多い日の売上を見ましょう（`1760` と `3400` が出ます）。

## 相関サブクエリ：外側の行ごとに、中身が変わる

ここまでのサブクエリは、外側とは関係なく、1回だけ動かせるものでした。これに対して、**外側の行の値を使って、行ごとに中身が変わる**サブクエリがあります。**相関サブクエリ**と呼びます。

たとえば、「その品の種類（`drink`、`food`、`sweet`）の平均より高い品」を探します。全体の平均ではなく、種類ごとの平均と比べたいので、外側の行の `category` が必要です。

```python
show("""
SELECT m.name, m.category, m.price
FROM menu AS m
WHERE m.price > (
    SELECT AVG(price) FROM menu WHERE category = m.category
)
ORDER BY m.id
""")
```

次のように出ます。

```text
('cake', 'sweet', 500)
('juice', 'drink', 450)
('pasta', 'food', 800)
('latte', 'drink', 480)
```

サブクエリの中の `m.category` が、外側の行の `category` です。たとえば外側が `juice`（`drink`）の行のときは、`drink` の平均 `420.0` と比べ、`450 > 420` なので残ります。`cake` なら `sweet` の平均 `366.67`、`pasta` なら `food` の平均 `616.67` と比べます。

相関サブクエリは、「行ごとにサブクエリをやり直す」ので、行が多い表では遅くなることがあります。この教材では、「こういう書き方がある」と知っておくだけで十分です。同じ問いは、種類ごとの平均を、次の `WITH` で先に表にしておき、`JOIN` でつないで比べる形でも書けます。

## WITH：途中の結果に名前を付ける

サブクエリを何重にも入れると、読みづらくなります。上の「日ごとの売上の平均と最大」も、`FROM` の中に長い SQL が入って、どこからが外側か見分けにくくなっていました。

そこで、`WITH` を使います。`WITH` は、**途中の結果に名前を付けて、そのあとの SQL で、ふつうの表のように使えるようにする**書き方で、**共通表式**（CTE）と呼びます。

```python
show("""
WITH daily AS (
    SELECT o.day, SUM(o.qty * m.price) AS sales
    FROM orders AS o
    INNER JOIN menu AS m ON o.menu_id = m.id
    GROUP BY o.day
)
SELECT AVG(sales), MAX(sales)
FROM daily
""")
```

次のように出ます。

```text
(2552.5, 3400)
```

`WITH daily AS ( ... )` が、「日ごとの売上を、`daily` と呼ぶ」という宣言です。そのあとの `SELECT` は、`daily` を、ふつうの表のように読みます。結果は、`FROM` の中に入れたときと同じですが、**段階が上から下へ並ぶ**ので、読みやすくなりました。この名前は、その1回の SQL の中だけで有効で、データベースに表が増えることはありません。

`daily` は、1つの SQL の中で何度でも使えます。「売上が、日ごとの平均より多い日」を出すには、`daily` を2回使います。

```python
show("""
WITH daily AS (
    SELECT o.day, SUM(o.qty * m.price) AS sales
    FROM orders AS o
    INNER JOIN menu AS m ON o.menu_id = m.id
    GROUP BY o.day
)
SELECT day, sales
FROM daily
WHERE sales > (SELECT AVG(sales) FROM daily)
ORDER BY day
""")
```

次のように出ます。

```text
('2026-12-02', 2650)
('2026-12-03', 3400)
```

平均 `2552.5` 円より売上が多かった日は、12月2日と3日です。`FROM` の中にサブクエリを書く方法だと、同じ長い SQL を2か所に書くことになりますが、`WITH` なら名前を呼ぶだけです。

`WITH` には、カンマで区切って、名前を**いくつでも**並べられます。あとに書く名前は、先に書いた名前を使えます。次の例で確かめます。

```python
show("""
WITH item_sales AS (
    SELECT m.id, m.name, m.category, SUM(o.qty * m.price) AS sales
    FROM menu AS m
    INNER JOIN orders AS o ON o.menu_id = m.id
    GROUP BY m.id
),
cat_sales AS (
    SELECT category, SUM(sales) AS cat_total
    FROM item_sales
    GROUP BY category
)
SELECT i.category, i.name, i.sales, ROUND(100.0 * i.sales / c.cat_total, 1) AS pct
FROM item_sales AS i
INNER JOIN cat_sales AS c ON i.category = c.category
ORDER BY i.category, i.sales DESC
""")
```

次のように出ます。

```text
('drink', 'coffee', 3200, 47.7)
('drink', 'tea', 2100, 31.3)
('drink', 'latte', 960, 14.3)
('drink', 'juice', 450, 6.7)
('food', 'sandwich', 1200, 60.0)
('food', 'pasta', 800, 40.0)
('sweet', 'cake', 1500, 100.0)
```

段階は3つです。①品ごとの売上 `item_sales` を作り、②それを種類ごとに足した `cat_sales` を作り、③品ごとの売上を、種類の売上で割って、種類の中での割合（`pct`、%）を出しています。`cat_sales` が `item_sales` を使っていることに注目してください。書く順序は、「材料になるものを先に」です。

### やってみよう

上の最後の `SELECT` の `ORDER BY i.category, i.sales DESC` を、`ORDER BY pct DESC` に変えて動かし、割合の大きい順に並ぶことを見ましょう（`cake` の `100.0` が先頭になります）。見たら、元に戻しましょう。

## JOIN とサブクエリ、どちらで書くか

「注文のあった品の名前」を、`IN` のサブクエリではなく、`JOIN` でも書けます。

```python
show("""
SELECT m.name
FROM menu AS m
INNER JOIN orders AS o ON o.menu_id = m.id
ORDER BY m.id
""")
```

次のように出ます（長いので、最初の6行だけを書きます）。

```text
('coffee',)
('coffee',)
('coffee',)
('coffee',)
('tea',)
('tea',)
```

`coffee` が4回出ました。`JOIN` は、注文の数だけ行を複製するので、教材8 第5回「表をつなぐ」で見た**行の重複**が起きます。`IN` のサブクエリは、あるかないかだけを見るので、重複しませんでした。`JOIN` で重複なしにしたいときは、`SELECT DISTINCT m.name` と書きます。

```python
show("""
SELECT DISTINCT m.name
FROM menu AS m
INNER JOIN orders AS o ON o.menu_id = m.id
ORDER BY m.id
""")
```

7品（`coffee`、`tea`、`cake`、`juice`、`sandwich`、`pasta`、`latte`）だけが出て、`IN` のときと同じ結果になります。

どちらで書くかの目安は、次のとおりです。

| 場面 | 向いている書き方 |
| --- | --- |
| 「あるか・ないか」だけを知りたい（注文のある品、無い品） | `IN`、`NOT IN`、または `LEFT JOIN ... IS NULL` |
| 別の表の列も、結果に並べたい（品名と注文の個数） | `JOIN` |
| 平均や最大など、1つの値と比べたい | `WHERE` の中のサブクエリ |
| 集計の結果を、もう一度集計したい。段階が2つ以上ある | `WITH` |

どれでも書ける問いが多いので、**どれが正しいか**ではなく、**自分が読みやすいか、行の重複が起きないか**で選びます。どちらでも結果が同じになることは、`pandas` の `equals`（教材8 第6回「pandas と SQL を行き来する」）や行数で確かめられます。

### やってみよう

`SELECT DISTINCT m.name` から `DISTINCT` を消して動かし、行が重複して増えることを見ましょう（`12` 行になります）。見たら、`DISTINCT` を戻しましょう。

## もっと知りたい人へ：窓関数

この節は、読み飛ばしても、あとの例題は解けます。

窓関数（ウィンドウ関数）は、**行を減らさずに、行ごとに順位や累計などを付ける**書き方です。`GROUP BY` は、集計すると行が減りますが、窓関数は、元の行をそのまま残します。`OVER ( ... )` を付けるのが目印で、`PARTITION BY` はグループ分け、`ORDER BY` は並べ方です。順位を付ける関数が、よく使われます。

```python
show("""
SELECT name, category, price,
       ROW_NUMBER() OVER (PARTITION BY category ORDER BY price DESC) AS rn,
       RANK() OVER (ORDER BY price DESC) AS rk
FROM menu
ORDER BY category, rn
""")
```

次のように出ます。

```text
('latte', 'drink', 480, 1, 4)
('juice', 'drink', 450, 2, 5)
('coffee', 'drink', 400, 3, 7)
('tea', 'drink', 350, 4, 8)
('pasta', 'food', 800, 1, 1)
('sandwich', 'food', 600, 2, 2)
('soup', 'food', 450, 3, 5)
('cake', 'sweet', 500, 1, 3)
('pudding', 'sweet', 350, 2, 8)
('cookie', 'sweet', 250, 3, 10)
```

- `rn`（`ROW_NUMBER`）は、種類（`PARTITION BY category`）の中で、値段の高い順に、1、2、3、……と番号を振ります。同じ値段でも、必ず違う番号になります（同じ値段の品のどちらが先になるかは決まっていないので、決めたいときは `ORDER BY price DESC, id` のように並べ方を足します）
- `rk`（`RANK`）は、`menu` 全体で、値段の高い順の順位です。同じ値段は同じ順位になり、次の順位が飛びます（`juice` と `soup` は、どちらも450円で5位。次の `coffee` は、6位ではなく7位です）

窓関数は、`WHERE` の中には直接書けません。「種類ごとに最も高い品」は、`WITH` で順位を付けてから、外側で `rn = 1` を取り出して書きます。

```python
show("""
WITH ranked AS (
    SELECT name, category, price,
           ROW_NUMBER() OVER (PARTITION BY category ORDER BY price DESC) AS rn
    FROM menu
)
SELECT category, name, price
FROM ranked
WHERE rn = 1
ORDER BY category
""")
```

次のように出ます。

```text
('drink', 'latte', 480)
('food', 'pasta', 800)
('sweet', 'cake', 500)
```

もう1つ、よく使うのが、**累計**です。日ごとの売上に、その日までの合計（累計）を並べます。`SUM` に `OVER (ORDER BY day)` を付けると、日付の順に、先頭からその行までを足していきます。

```python
show("""
WITH daily AS (
    SELECT o.day, SUM(o.qty * m.price) AS sales
    FROM orders AS o
    INNER JOIN menu AS m ON o.menu_id = m.id
    GROUP BY o.day
)
SELECT day, sales, SUM(sales) OVER (ORDER BY day) AS running
FROM daily
ORDER BY day
""")
```

次のように出ます。

```text
('2026-12-01', 2400, 2400)
('2026-12-02', 2650, 5050)
('2026-12-03', 3400, 8450)
('2026-12-04', 1760, 10210)
```

`running` が累計で、`2400 + 2650 = 5050`、`5050 + 3400 = 8450` と増えていきます。窓関数は、SQLite では、バージョン 3.25 以上で使えます（Colab の Python に付いている SQLite では、ふつう使えます）。

## 実例：売れ方の良し悪しを、段階を踏んで調べる

実例として、「各品の売上は、その種類の売上のうち、何%を占めるのか。さらに、売上が、全品の売上の平均より多い品はどれか」を、`WITH` で書き、`pd.read_sql_query`（教材8 第6回「pandas と SQL を行き来する」）で `DataFrame` として受け取ります。

```python
sql = """
WITH item_sales AS (
    SELECT m.id, m.name, m.category, SUM(o.qty * m.price) AS sales
    FROM menu AS m
    INNER JOIN orders AS o ON o.menu_id = m.id
    GROUP BY m.id
),
cat_sales AS (
    SELECT category, SUM(sales) AS cat_total
    FROM item_sales
    GROUP BY category
)
SELECT i.category, i.name, i.sales,
       ROUND(100.0 * i.sales / c.cat_total, 1) AS pct,
       CASE WHEN i.sales > (SELECT AVG(sales) FROM item_sales)
            THEN 'above' ELSE 'below' END AS vs_avg
FROM item_sales AS i
INNER JOIN cat_sales AS c ON i.category = c.category
ORDER BY i.sales DESC
"""
result = pd.read_sql_query(sql, conn)
print(result)
```

次のように出ます。

```text
  category      name  sales    pct vs_avg
0    drink    coffee   3200   47.7  above
1    drink       tea   2100   31.3  above
2    sweet      cake   1500  100.0  above
3     food  sandwich   1200   60.0  below
4    drink     latte    960   14.3  below
5     food     pasta    800   40.0  below
6    drink     juice    450    6.7  below
```

`CASE WHEN ... THEN ... ELSE ... END` は、条件によって値を切り替える書き方で、ここでは平均より多いかどうかで、`above` か `below` を入れています。品ごとの売上の平均は、約 `1458.6`（`10210 ÷ 7` 品）なので、`coffee`、`tea`、`cake` が `above` です。

`DataFrame` になったので、あとは教材1 第1部 第11回「pandas」の道具で、加工やグラフにできます。AI に、複数の段階がある SQL を書いてもらうときは、**段階ごとに分けて頼む**と、確かめやすくなります。「まず品ごとの売上を出す SQL を書いてください。次に、それを使って種類ごとの割合を出す `WITH` に直してください」のように頼み、返ってきた SQL は、**段階ごとに結果を見て**確かめましょう（`WITH` の中身だけを、先に単独で動かしてみます）。

## 例題

この回の `conn`、`show`、`pd` を使います。

### 問1（コードを少し変える）

次のコードは、平均より**高い**品を出します。動かしたあと、下の空のセルで、平均より**安い**品を、値段の安い順（同じ値段なら `id` の順）に出すように変えてください（`cookie`、`tea`、`pudding`、`coffee`、`juice`、`soup` の6行が出ます）。

```python
show("""
SELECT name, price
FROM menu
WHERE price > (SELECT AVG(price) FROM menu)
ORDER BY price DESC
""")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。WHERE price > (SELECT AVG(price) FROM menu) で平均より高い品を出しています。平均より安い品に変えて、値段の安い順に並べたいです。答えは言わずに、変える場所のヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、注文が1件でもある品の名前を、`IN` のサブクエリで出します。動かしたあと、下の空のセルで、**12月4日（`2026-12-04`）に注文のあった品**だけを出すように変えてください（`coffee` と `latte` の2行が出ます）。

```python
show("""
SELECT name
FROM menu
WHERE id IN (SELECT menu_id FROM orders)
ORDER BY id
""")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。WHERE id IN (SELECT menu_id FROM orders) で、注文のある品を出しています。日付が 2026-12-04 の注文だけに絞りたいです。答えは言わずに、サブクエリのどこを変えるか、ヒントを 1 つだけください。」

### 問3（自分で書く）

`WITH` を使って、日ごとの売上を求め、**売上がいちばん多かった日**の日付と売上を、1行で出してください。`('2026-12-03', 3400)` と出ます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。orders と menu をつないで、日ごとの売上（qty * price の合計）を WITH で作り、売上がいちばん多い日を 1 行だけ出したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問4（自分で書く）

相関サブクエリ（または `WITH`）を使って、**種類ごとに、いちばん高い品**を出してください。`menu` の `name`、`category`、`price` を、`id` の順に出します。`cake`、`pasta`、`latte` の3行が出ます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。menu から、category ごとに price がいちばん高い品を出したいです。相関サブクエリで、外側の行と同じ category の MAX(price) と比べる方法を考えています。答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- `WHERE` の中のサブクエリは、先に動いて、1つの値（平均など）や値の並び（`IN`）を外側に渡す。`NOT IN` は、候補に `NULL` が混ざると、1行も出なくなる。`FROM` の中のサブクエリは、集計の結果をもう一度集計するときに使い、名前を付ける
- 段階が2つ以上あるときは `WITH` で名前を付けて、上から下へ読める形にする。同じ名前を、何度でも使える。表としては残らない
- 同じ問いが、サブクエリ・`JOIN`・`WITH` のどれでも書けることが多い。「あるか・ないか」だけなら `IN`、別の表の列も並べるなら `JOIN`（行の重複に注意）、段階が増えたら `WITH`。窓関数は、行を減らさずに順位や累計を付ける

## 解答

### 問1の解答

```python
show("""
SELECT name, price
FROM menu
WHERE price < (SELECT AVG(price) FROM menu)
ORDER BY price, id
""")
```

次のように出ます。

```text
('cookie', 250)
('tea', 350)
('pudding', 350)
('coffee', 400)
('juice', 450)
('soup', 450)
```

`>` を `<` に変え、並べ方を `price`（小さい順）と `id` にしました。`cookie` など注文の無い品も含まれるのは、サブクエリが、`menu` 全体の平均を出しているからです。

### 問2の解答

```python
show("""
SELECT name
FROM menu
WHERE id IN (SELECT menu_id FROM orders WHERE day = '2026-12-04')
ORDER BY id
""")
```

次のように出ます。

```text
('coffee',)
('latte',)
```

サブクエリの中に `WHERE day = '2026-12-04'` を足しました。内側が、12月4日の注文の品の番号（`10` と `1`）を返し、外側が、その番号の品を取り出します。

### 問3の解答

```python
show("""
WITH daily AS (
    SELECT o.day, SUM(o.qty * m.price) AS sales
    FROM orders AS o
    INNER JOIN menu AS m ON o.menu_id = m.id
    GROUP BY o.day
)
SELECT day, sales
FROM daily
ORDER BY sales DESC
LIMIT 1
""")
```

次のように出ます。

```text
('2026-12-03', 3400)
```

`WITH` で日ごとの売上を作り、売上の大きい順に並べて、先頭の1行だけ取っています。同じ売上の日が2つあるときは、どちらか1つだけが出る点に注意してください。両方を出したいときは、`WHERE sales = (SELECT MAX(sales) FROM daily)` と書きます。

### 問4の解答

```python
show("""
SELECT m.name, m.category, m.price
FROM menu AS m
WHERE m.price = (
    SELECT MAX(price) FROM menu WHERE category = m.category
)
ORDER BY m.id
""")
```

次のように出ます。

```text
('cake', 'sweet', 500)
('pasta', 'food', 800)
('latte', 'drink', 480)
```

外側の行の値段が、同じ種類の最高値に等しい行だけを残しました。同じ最高値の品が2つあれば、2つとも出ます。窓関数の `ROW_NUMBER` で書いた場合は、同じ値段でも1つだけが選ばれます。「同点を全部出したいのか、1つにしたいのか」は、問いによって決まります。

次の回：第9回「表の分け方と、速く探す仕組み」（準備中です。第9回を読まなくても、第10回「通してやってみる」に進めます）
