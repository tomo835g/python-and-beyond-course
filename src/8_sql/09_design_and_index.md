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

# 教材8「データベースと SQL」第9回　表の分け方と、速く探す仕組み

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/8_sql/09_design_and_index.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 1つの大きな表に同じ情報を何度も書くと、なぜ直し漏れや食い違いが起きるかを説明でき、表を分けて ID でつなぐ形（1対多、多対多）に直せる
- 外部キーの確認が働く条件（`PRAGMA foreign_keys = ON` を接続のたびに書く）を言え、存在しない相手を指す行が入ることも、指されている行が消されることも防げる
- 数十万行の表で、インデックス（`CREATE INDEX`）の有無による検索時間の違いを測り、`EXPLAIN QUERY PLAN` で、全部を調べているのか、絞って探しているのかを確かめられる

## 先に済ませておく回

- 教材1 第1部 第2回「分からないときは AI に聞く」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材8 第1回「この教材での AI の使い方」
- 教材8 第2回「データベースとは」
- 教材8 第3回「取り出す」
- 教材8 第4回「集計」
- 教材8 第5回「表をつなぐ」
- 教材8 第7回「データを足す・直す・消す」

## 1つの大きな表の困りごと

最初は、何もかも1つの表に書きたくなります。喫茶店の注文を、「日付・お客の名前・メールアドレス・品名・値段・個数」の1行にして、`orders_flat` という表に入れてみます（`flat` は「平らな」という意味で、1枚にまとめた表のことです）。

```python
import sqlite3

# 結果を見るために、取り出した行を1行ずつ表示する関数
def show(db, sql, params=()):
    rows = db.execute(sql, params).fetchall()
    for row in rows:
        print(row)
    if len(rows) == 0:
        print("（該当する行なし）")

flat = sqlite3.connect(":memory:")
flat.execute("""
CREATE TABLE orders_flat (
    id INTEGER PRIMARY KEY,
    day TEXT,
    customer TEXT,
    email TEXT,
    item TEXT,
    price INTEGER,
    qty INTEGER
)
""")
flat_rows = [
    (1, "2026-12-01", "Aiko", "aiko@example.com", "coffee", 400, 2),
    (2, "2026-12-01", "Ben", "ben@example.com", "cake", 500, 1),
    (3, "2026-12-02", "Aiko", "aiko@example.com", "cake", 500, 1),
    (4, "2026-12-03", "Chika", "chika@example.com", "coffee", 400, 1),
    (5, "2026-12-04", "Aiko", "aiko@example.com", "tea", 350, 3),
    (6, "2026-12-04", "Ben", "ben@example.com", "coffee", 400, 1),
]
flat.executemany("INSERT INTO orders_flat VALUES (?, ?, ?, ?, ?, ?, ?)", flat_rows)
show(flat, "SELECT * FROM orders_flat")
```

次のように出ます。

```text
(1, '2026-12-01', 'Aiko', 'aiko@example.com', 'coffee', 400, 2)
(2, '2026-12-01', 'Ben', 'ben@example.com', 'cake', 500, 1)
(3, '2026-12-02', 'Aiko', 'aiko@example.com', 'cake', 500, 1)
(4, '2026-12-03', 'Chika', 'chika@example.com', 'coffee', 400, 1)
(5, '2026-12-04', 'Aiko', 'aiko@example.com', 'tea', 350, 3)
(6, '2026-12-04', 'Ben', 'ben@example.com', 'coffee', 400, 1)
```

一見、問題なさそうです。ところが、`coffee` の `400` は3行に、Aiko のメールアドレスは3行に、**同じ内容が何度も**書かれています。この重なりが、次の3つの困りごとを生みます。

### 直し漏れ（更新の異常）

`coffee` を `420` 円に値上げします。`WHERE id = 1` と、1行だけ直して、ほかの行を直し忘れたとします（`WHERE` の付け忘れは、教材8 第7回「データを足す・直す・消す」で見ました。ここでは、直す行が足りない場合です）。

```python
flat.execute("UPDATE orders_flat SET price = 420 WHERE id = 1")
show(flat, "SELECT item, price, COUNT(*) FROM orders_flat GROUP BY item, price ORDER BY item, price")
```

次のように出ます。

```text
('cake', 500, 2)
('coffee', 400, 2)
('coffee', 420, 1)
('tea', 350, 1)
```

`coffee` の値段が、`400`（2行）と `420`（1行）の2通りになりました。どちらが正しいのか、表を見ただけでは分かりません。同じように、Aiko がメールアドレスを変えたときに、1行だけ直すと、食い違いが生まれます。

```python
flat.execute("UPDATE orders_flat SET email = 'aiko@example.org' WHERE id = 5")
show(flat, "SELECT DISTINCT customer, email FROM orders_flat ORDER BY customer, email")
```

次のように出ます。

```text
('Aiko', 'aiko@example.com')
('Aiko', 'aiko@example.org')
('Ben', 'ben@example.com')
('Chika', 'chika@example.com')
```

### 消したら情報ごと消える、書く場所が無い（削除の異常、挿入の異常）

`id = 5` の注文（`tea` が3つ）を、取り消しとして消してみます。

```python
flat.execute("DELETE FROM orders_flat WHERE id = 5")
show(flat, "SELECT DISTINCT item, price FROM orders_flat ORDER BY item, price")
```

次のように出ます。

```text
('cake', 500)
('coffee', 400)
('coffee', 420)
```

注文を消したら、`tea` が**350円であるという情報**も、一緒に消えてしまいました。同じ理由で、まだ一度も注文されていない新しい品（たとえば `juice`）の値段を、表に**書いておく場所がありません**（注文の行が無いと、品名と値段だけの行は作れません）。これが、消えると情報ごと無くなる困りごと（削除の異常）と、足せない困りごと（挿入の異常）です。

3つの困りごとの原因は、どれも、**「品の値段」「お客のメールアドレス」という別々の事実を、注文の行の中に混ぜて書いている**ことです。

## 表を分けて、ID でつなぐ

直し方は、事実ごとに表を分け、行を **ID**（番号）で指すことです。

| 表 | 書くこと |
| --- | --- |
| `customers` | お客1人につき1行（名前、メールアドレス） |
| `menu` | 品1つにつき1行（名前、値段） |
| `orders` | 注文1件につき1行（日付、お客の ID、品の ID、個数） |

こうすると、メールアドレスも値段も、**書いてある場所が1か所だけ**になります。値上げは `menu` の1行を直せば済み、食い違いようがありません。表を分けて、重なりをなくしていく考え方を、**正規化**と言います。難しい言葉に見えますが、やっていることは、「同じことを2か所に書かない」だけです（名前の付いた段階は、例題の前の「もっと知りたい人へ：正規形」に書きました）。

`orders` の `customer_id` や `menu_id` のように、別の表の主キーを指す列を**外部キー**と言いました（教材8 第5回「表をつなぐ」）。第5回では、`FOREIGN KEY (menu_id) REFERENCES shop_menu (id)` のように、列を並べた後ろに書きました。ここでは、列の定義のすぐ後ろに `REFERENCES 相手の表(相手の列)` とだけ書く、短い形を使います。意味は同じです。`NOT NULL`、`UNIQUE`、`CHECK` などの制約は、教材8 第7回「データを足す・直す・消す」で扱いました。

```python
conn = sqlite3.connect(":memory:")

conn.executescript("""
CREATE TABLE customers (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE
);
CREATE TABLE menu (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL UNIQUE,
    price INTEGER NOT NULL CHECK (price > 0)
);
CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    day TEXT NOT NULL,
    customer_id INTEGER NOT NULL REFERENCES customers(id),
    menu_id INTEGER NOT NULL REFERENCES menu(id),
    qty INTEGER NOT NULL CHECK (qty > 0)
);
""")
conn.executemany("INSERT INTO customers VALUES (?, ?, ?)", [
    (1, "Aiko", "aiko@example.com"),
    (2, "Ben", "ben@example.com"),
    (3, "Chika", "chika@example.com"),
])
conn.executemany("INSERT INTO menu VALUES (?, ?, ?)", [
    (1, "coffee", 400), (2, "tea", 350), (3, "cake", 500),
])
conn.executemany("INSERT INTO orders VALUES (?, ?, ?, ?, ?)", [
    (1, "2026-12-01", 1, 1, 2),
    (2, "2026-12-01", 2, 3, 1),
    (3, "2026-12-02", 1, 3, 1),
    (4, "2026-12-03", 3, 1, 1),
    (5, "2026-12-04", 1, 2, 3),
    (6, "2026-12-04", 2, 1, 1),
])
conn.commit()
print("できました")
```

`できました` と出ます。`executescript` は、`;` で区切った複数の文を、まとめて動かす道具です。

分けた表は、教材8 第5回「表をつなぐ」の `JOIN` で、元の1枚の表と同じ形に戻せます。

```python
join_sql = """
SELECT o.id, o.day, c.name, c.email, m.name, m.price, o.qty
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.id
INNER JOIN menu AS m ON o.menu_id = m.id
ORDER BY o.id
"""
show(conn, join_sql)
```

次のように出ます。

```text
(1, '2026-12-01', 'Aiko', 'aiko@example.com', 'coffee', 400, 2)
(2, '2026-12-01', 'Ben', 'ben@example.com', 'cake', 500, 1)
(3, '2026-12-02', 'Aiko', 'aiko@example.com', 'cake', 500, 1)
(4, '2026-12-03', 'Chika', 'chika@example.com', 'coffee', 400, 1)
(5, '2026-12-04', 'Aiko', 'aiko@example.com', 'tea', 350, 3)
(6, '2026-12-04', 'Ben', 'ben@example.com', 'coffee', 400, 1)
```

値上げを、もう一度やってみます。今度は、`menu` の1行を直すだけです。

```python
conn.execute("UPDATE menu SET price = 420 WHERE name = 'coffee'")
show(conn, """
SELECT DISTINCT m.name, m.price
FROM orders AS o INNER JOIN menu AS m ON o.menu_id = m.id
ORDER BY m.name
""")
```

次のように出ます。

```text
('cake', 500)
('coffee', 420)
('tea', 350)
```

`coffee` は `420` の1通りだけです。さらに、注文の行を消しても、`menu` に `tea` の行が残るので、値段は消えません。まだ注文のない品も、`menu` に足せます。

ただし、気を付けることもあります。ここでは、**どの注文も、品の値段を持たない**ので、過去の注文の金額も、いまの値段で計算されます。「注文した時点の値段」が必要なときは、注文の行にも値段を写しておく、という別の設計にします（重なりを、わざと許す場合です）。何を1か所にまとめ、何を写して残すかは、データの使い道で決まります。

### やってみよう

`menu` に、まだ注文されていない品 `(5, 'juice', 450)` を足して、`SELECT * FROM menu` で見てみましょう。1つの大きな表では、注文が無いと書けなかった行です。

## 外部キーで、存在しない相手を指させない

教材8 第5回「表をつなぐ」で見たとおり、SQLite は、外部キーを付けても、**初めは約束を守らせてくれません**。上の `conn` は、まだ `PRAGMA foreign_keys = ON` を書いていないので、存在しないお客（`customer_id = 99`）の注文を入れても、通ってしまいます。まず、いまの設定を確かめます。

```python
print(conn.execute("PRAGMA foreign_keys").fetchone())
```

`(0,)` と出ます。`0` は「外部キーの確認をしない」という意味です。確認しないまま、存在しないお客の注文を入れます。

```python
cur = conn.execute("INSERT INTO orders VALUES (7, '2026-12-05', 99, 1, 1)")
print("足した行数：", cur.rowcount)
show(conn, """
SELECT o.id, c.name
FROM orders AS o
LEFT JOIN customers AS c ON o.customer_id = c.id
WHERE c.id IS NULL
""")
```

次のように出ます。

```text
足した行数： 1
(7, None)
```

入ってしまい、お客の名前は `None`（相手が見つからない）です。こうした行を**宙に浮いた行**と呼ぶことがあります。この行を消してから、外部キーの確認を、`PRAGMA foreign_keys = ON` で入れます。

```python
conn.execute("DELETE FROM orders WHERE id = 7")
conn.commit()
conn.execute("PRAGMA foreign_keys = ON")
print(conn.execute("PRAGMA foreign_keys").fetchone())
```

`(1,)` と出ます。`PRAGMA` は、SQLite の設定を変える文でした（教材8 第5回「表をつなぐ」）。次の2点を覚えておきましょう。

- この設定は、**接続ごと**です。`sqlite3.connect(...)` で接続し直すたびに、書き直します
- トランザクション（教材8 第7回「データを足す・直す・消す」）の途中では、書いてもエラーにならずに**黙って無視され**、`0` のままです。接続した直後に書くか、直前に `commit` します。上で `DELETE` の後に `commit` したのは、このためです

確認を入れた状態で、2つのことをしてみます。存在しないお客の注文を入れること、注文のあるお客（Aiko）を消すことです。

```python
attempts = [
    "INSERT INTO orders VALUES (8, '2026-12-05', 99, 1, 1)",
    "DELETE FROM customers WHERE id = 1",
]
for sql in attempts:
    try:
        conn.execute(sql)
        print("通った：", sql)
    except sqlite3.IntegrityError as e:
        print("止められた：", sql, "->", e)
```

次のように出ます。

```text
止められた： INSERT INTO orders VALUES (8, '2026-12-05', 99, 1, 1) -> FOREIGN KEY constraint failed
止められた： DELETE FROM customers WHERE id = 1 -> FOREIGN KEY constraint failed
```

どちらも止められました。**足すときは相手が存在すること、消すときは誰も指していないこと**を、データベースが見張ってくれます。消すのを止めるのは、何も書かないときの決まりです。`REFERENCES customers(id) ON DELETE CASCADE` と書くと、お客を消したときに、そのお客の注文も一緒に消えます。便利ですが、思わぬ行まで消えるので、AI が出した SQL にこの言葉があったら、それでよいか確かめましょう。注文の無いお客なら、消せます。

```python
conn.execute("INSERT INTO customers VALUES (4, 'Dai', 'dai@example.com')")
cur = conn.execute("DELETE FROM customers WHERE id = 4")
print("消した行数：", cur.rowcount)
```

`消した行数： 1` と出ます。外部キーの確認は、表を作るときの `REFERENCES` と、接続のたびの `PRAGMA foreign_keys = ON` の**両方**がそろって、働きます。以降の例では、接続の直後に必ず書きます。

### やってみよう

上の `attempts` に、`"UPDATE orders SET menu_id = 50 WHERE id = 1"` を足して動かしましょう。存在しない品の番号に直そうとするので、これも止められます。

## 1対多と、多対多

ここまでの `customers` と `orders` の関係は、**1対多**です。お客1人に、注文は何件もありますが、1件の注文のお客は1人だけです。1対多は、「多」の側の表に、外部キーを置けば書けます（`orders.customer_id`）。

では、**多対多**は、どう書くでしょうか。たとえば、学生とサークルです。1人の学生が複数のサークルに入り、1つのサークルに複数の学生がいます。どちらかの表に、「入っているサークルの ID」を1列で書こうとしても、複数は書けません（1つのセルに、`1,2` のように並べて書くと、検索も集計もしにくくなります）。

そこで、**間に、関係そのものを表す表を置きます**。「誰が、どれに入っているか」を1行ずつ書く表 `memberships` です。

```python
club = sqlite3.connect(":memory:")
club.execute("PRAGMA foreign_keys = ON")
club.executescript("""
CREATE TABLE students (id INTEGER PRIMARY KEY, name TEXT NOT NULL);
CREATE TABLE clubs (id INTEGER PRIMARY KEY, name TEXT NOT NULL);
CREATE TABLE memberships (
    student_id INTEGER NOT NULL REFERENCES students(id),
    club_id INTEGER NOT NULL REFERENCES clubs(id),
    PRIMARY KEY (student_id, club_id)
);
""")
club.executemany("INSERT INTO students VALUES (?, ?)",
                 [(1, "Aiko"), (2, "Ben"), (3, "Chika")])
club.executemany("INSERT INTO clubs VALUES (?, ?)",
                 [(1, "tennis"), (2, "jazz"), (3, "chess")])
club.executemany("INSERT INTO memberships VALUES (?, ?)",
                 [(1, 1), (1, 2), (2, 2), (3, 1), (3, 2), (3, 3)])
club.commit()

show(club, """
SELECT c.name, s.name
FROM memberships AS ms
INNER JOIN students AS s ON ms.student_id = s.id
INNER JOIN clubs AS c ON ms.club_id = c.id
ORDER BY c.name, s.name
""")
```

次のように出ます。

```text
('chess', 'Chika')
('jazz', 'Aiko')
('jazz', 'Ben')
('jazz', 'Chika')
('tennis', 'Aiko')
('tennis', 'Chika')
```

`PRIMARY KEY (student_id, club_id)` は、**2つの列の組**で1行を決める主キーです。同じ学生が同じサークルに2回入る行は、作れません。

```python
try:
    club.execute("INSERT INTO memberships VALUES (1, 1)")
except sqlite3.IntegrityError as e:
    print("入れられない：", e)
```

次のように出ます。

```text
入れられない： UNIQUE constraint failed: memberships.student_id, memberships.club_id
```

間の表は、集計にも使えます。学生ごとに、入っているサークルの数を数えます。

```python
show(club, """
SELECT s.name, COUNT(*) AS n_clubs
FROM memberships AS ms
INNER JOIN students AS s ON ms.student_id = s.id
GROUP BY s.id
ORDER BY s.id
""")
```

次のように出ます。

```text
('Aiko', 2)
('Ben', 1)
('Chika', 3)
```

多対多の表は、学生と授業の履修、本と著者、商品とタグなど、身の回りに多くあります。形はいつも、「間に表を置き、両側の ID を外部キーにする」です。

### 分けすぎにも注意

表を分けるほど、同じことを2か所に書かなくなりますが、その代わり、**読むときに `JOIN` が増えます**。上の注文の例でも、「誰が何を頼んだか」を見るだけで、3つの表をつなぎました。細かく分けすぎると、`JOIN` が何本も続いて、書くのも読むのも大変になり、遅くもなります。目安は、**「同じ事実が2か所に書かれていないか」**を基準に分け、それ以上は、分けすぎないことです。

## 数十万行の表で、探すのが遅くなる

ここからは、もう一つのテーマ、**速く探す仕組み**です。表の行が数百行なら、どう探しても一瞬です。行が数十万行になると、探し方によって、時間が大きく変わります。

疑似データで、売上の表 `sales`（30万行）を作ります。乱数は固定するので、毎回同じデータになります。

```python
import random
import time

rng = random.Random(0)
big = sqlite3.connect(":memory:")
big.execute("""
CREATE TABLE sales (
    id INTEGER PRIMARY KEY,
    customer_id INTEGER,
    day TEXT,
    amount INTEGER
)
""")
sales_rows = [
    (i,
     rng.randint(1, 50000),
     f"2026-{rng.randint(1, 12):02d}-{rng.randint(1, 28):02d}",
     rng.randint(100, 5000))
    for i in range(1, 300001)
]
big.executemany("INSERT INTO sales VALUES (?, ?, ?, ?)", sales_rows)
big.commit()
print("行数：", big.execute("SELECT COUNT(*) FROM sales").fetchone()[0])
```

`行数： 300000` と出ます。お客の番号 `customer_id` が `12345` の売上の件数と合計を探す問いを、時間を測りながら動かします。時間は、`time.perf_counter()` を、動かす前と後に呼んで、差を取ります（`time` は、Python に初めから入っている時間の道具です）。1回では誤差が大きいので、20回繰り返して、平均を取る関数 `measure` を作ります。

```python
# SQL を n 回動かし、1回あたりの平均時間（ミリ秒）と、最後の結果を返す関数
def measure(db, sql, params=(), n=20):
    start = time.perf_counter()
    for _ in range(n):
        result = db.execute(sql, params).fetchall()
    elapsed = time.perf_counter() - start
    return elapsed / n * 1000, result

query = "SELECT COUNT(*), SUM(amount) FROM sales WHERE customer_id = ?"
ms_before, result = measure(big, query, (12345,))
print("結果：", result)
print(f"インデックスなし：1回あたり {ms_before:.3f} ミリ秒")
```

結果は、`[(5, 15414)]` と出ます。時間は、環境で変わりますが、例えば次のように出ます。

```text
インデックスなし：1回あたり 8.193 ミリ秒
```

8ミリ秒は、1回なら気になりません。ただし、これは30万行の1回の問いです。表が1億行になったり、同じ問いを1秒間に何百回も受けたりすると、困ります。なぜ時間がかかるのかを、次に見ます。

## EXPLAIN QUERY PLAN：どう探しているかを見る

データベースは、問いを受けると、**どう探すかの計画**を立ててから動きます。その計画を見せてくれるのが、文の頭に `EXPLAIN QUERY PLAN` を付ける書き方です。

```python
# 探し方の計画を、読みやすく表示する関数
def plan(db, sql, params=()):
    for row in db.execute("EXPLAIN QUERY PLAN " + sql, params).fetchall():
        print(row[-1])   # 最後の要素が、計画の説明文

plan(big, query, (12345,))
```

次のように出ます。

```text
SCAN sales
```

`SCAN sales` は、`sales` の**行を、先頭から最後まで全部見ていく**という意味です（SQLite のバージョンによっては `SCAN TABLE sales` と出ます）。30万行を全部見て、`customer_id` が `12345` かどうかを確かめているので、行が増えれば、時間も同じ割合で増えます。辞書を、最初のページから1ページずつ読んで、言葉を探すようなものです。

## インデックスで速くする

辞書には、五十音順に並んだ**索引**があるので、言葉を、すぐに探せます。データベースにも、同じ仕組みがあり、**インデックス**と言います。列を指定して作ります。

```python
start = time.perf_counter()
big.execute("CREATE INDEX idx_sales_customer ON sales (customer_id)")
print(f"インデックスを作る時間：{(time.perf_counter() - start) * 1000:.1f} ミリ秒")

plan(big, query, (12345,))
ms_after, result = measure(big, query, (12345,))
print("結果：", result)
print(f"インデックスあり：1回あたり {ms_after:.4f} ミリ秒")
print(f"速くなった割合：およそ {ms_before / ms_after:.0f} 倍")
```

`CREATE INDEX 名前 ON 表(列)` で作ります。名前は、`idx_表_列` のように、何のインデックスか分かるものにすると、後で困りません。結果は、次のようになります。計画の行は、いつも同じ内容が出ます。時間は、環境で変わりますが、例えば次のように出ます。

```text
インデックスを作る時間：75.5 ミリ秒
SEARCH sales USING INDEX idx_sales_customer (customer_id=?)
結果： [(5, 15414)]
インデックスあり：1回あたり 0.0031 ミリ秒
速くなった割合：およそ 2600 倍
```

`SCAN`（全部を見る）が、`SEARCH ... USING INDEX`（インデックスを使って、絞って探す）に変わりました。結果は同じ `[(5, 15414)]` のままで、速さだけが変わります。インデックスは、**答えを変えずに、探し方だけを変える**仕組みです。

インデックスの中身は、列の値を、順に並べて、「この値の行は、どこにあるか」を持つ、並んだ表のようなものです。並んでいるので、辞書の索引のように、途中を飛ばして目的の場所に行けます。

### 主キーで探すのは、初めから速い

`id INTEGER PRIMARY KEY` の列には、何も書かなくても、探す仕組みが備わっています。

```python
plan(big, "SELECT * FROM sales WHERE id = 100")
```

次のように出ます。

```text
SEARCH sales USING INTEGER PRIMARY KEY (rowid=?)
```

`rowid` は、SQLite が行ごとに持っている番号です。`INTEGER PRIMARY KEY` の列は、この番号そのものになります。`id` で探すのは、初めから速いのです。**主キー以外の列で、何度も探す列**に、インデックスを付ける、と考えてください。たとえば、`WHERE` や `JOIN ... ON` によく出る列です（外部キーの列は、`JOIN` で探されやすいので、候補になります）。

### インデックスが効かない場合

インデックスを作っても、**いつでも使われるわけではありません**。次の2つを見てください。

```python
print("列に計算をしたとき：")
plan(big, "SELECT * FROM sales WHERE customer_id + 0 = 12345")
print("インデックスのない列で探したとき：")
plan(big, "SELECT * FROM sales WHERE day = '2026-03-15'")
```

次のように出ます。

```text
列に計算をしたとき：
SCAN sales
インデックスのない列で探したとき：
SCAN sales
```

1つ目は、`customer_id` にインデックスがあるのに、列に `+ 0` と計算を掛けたので、インデックスが使えません。インデックスは `customer_id` の値そのものの順に並んでいますが、SQLite は、`customer_id + 0` のような計算の結果を、その並びで探すことはしません。そのため、全部の行で計算して比べます（答えは同じでも、書き方で探し方が変わります）。2つ目は、`day` にインデックスがないので、全部を見ます。**計算を掛けずに、列をそのまま比べる**形で書くと、インデックスが働きます。心配なときは、`EXPLAIN QUERY PLAN` で確かめましょう。

## インデックスの欠点

速くなるなら、すべての列に付ければよいか、というと、そうはなりません。インデックスには、代わりに払うものがあります。

- **足す・直す・消すが遅くなる**：行を足すたびに、インデックスも並べ直して更新する
- **場所を取る**：インデックスは、表とは別に、データを持つ
- **作るのにも時間がかかる**：上で見たように、30万行でも、作る時間がかかる

同じ30万行を、インデックスなしと、インデックス2つ（`customer_id` と `day`）ありの、2つの表に入れて、時間と大きさを比べます。

```python
# インデックスを付けるか付けないかで、30万行を足す時間と、データベースの大きさを測る関数
def load_test(with_index):
    db = sqlite3.connect(":memory:")
    db.execute("""
    CREATE TABLE sales (
        id INTEGER PRIMARY KEY, customer_id INTEGER, day TEXT, amount INTEGER
    )
    """)
    if with_index:
        db.execute("CREATE INDEX i1 ON sales (customer_id)")
        db.execute("CREATE INDEX i2 ON sales (day)")
    start = time.perf_counter()
    db.executemany("INSERT INTO sales VALUES (?, ?, ?, ?)", sales_rows)
    db.commit()
    sec = time.perf_counter() - start
    pages = db.execute("PRAGMA page_count").fetchone()[0]
    page_size = db.execute("PRAGMA page_size").fetchone()[0]
    return sec, pages * page_size / 1_000_000

for with_index in (False, True):
    sec, mb = load_test(with_index)
    label = "インデックス2つあり" if with_index else "インデックスなし   "
    print(f"{label}：足す時間 {sec:.2f} 秒、大きさ {mb:.1f} MB")
```

時間と大きさは、環境で変わりますが、例えば次のように出ます。

```text
インデックスなし   ：足す時間 0.16 秒、大きさ 7.7 MB
インデックス2つあり：足す時間 0.47 秒、大きさ 18.1 MB
```

インデックス2つで、足す時間は、約3倍、大きさは、約2倍強になりました。ここから、次の判断ができます。

- 探すことが多い（読むのが中心）の表には、よく探す列に付ける
- 足すことが多く、探すことは少ない表（たとえば、記録を貯めるだけの表）には、付けすぎない
- 付けたものの、使われていないインデックスは、場所と手間だけを食う（`DROP INDEX 名前` で消せます）

インデックスは、**いつ使うかを決める道具**で、迷ったら、`EXPLAIN QUERY PLAN` で確かめ、時間を測って決めます。

## 実例：図書館の貸出記録を、設計して、探す

実例として、図書館の貸出記録を作ります。本（`books`）、会員（`members`）、貸出（`loans`）の3つの表に分けます。本1冊が何度も借りられ、会員1人が何冊も借りるので、`loans` が、2つの外部キーを持つ「間の表」です（会員と本の多対多を、貸出という出来事で結んだ形です）。会員5000人、本2000冊、貸出20万件の疑似データを作ります。

```python
rng2 = random.Random(1)
lib = sqlite3.connect(":memory:")
lib.execute("PRAGMA foreign_keys = ON")
lib.executescript("""
CREATE TABLE books (id INTEGER PRIMARY KEY, title TEXT NOT NULL);
CREATE TABLE members (id INTEGER PRIMARY KEY, name TEXT NOT NULL);
CREATE TABLE loans (
    id INTEGER PRIMARY KEY,
    member_id INTEGER NOT NULL REFERENCES members(id),
    book_id INTEGER NOT NULL REFERENCES books(id),
    loaned_on TEXT NOT NULL
);
""")
lib.executemany("INSERT INTO books VALUES (?, ?)",
                [(i, f"Book {i:04d}") for i in range(1, 2001)])
lib.executemany("INSERT INTO members VALUES (?, ?)",
                [(i, f"Member {i:04d}") for i in range(1, 5001)])
lib.executemany("INSERT INTO loans VALUES (?, ?, ?, ?)", [
    (i,
     rng2.randint(1, 5000),
     rng2.randint(1, 2000),
     f"2026-{rng2.randint(1, 12):02d}-{rng2.randint(1, 28):02d}")
    for i in range(1, 200001)
])
lib.commit()
print("loans の行数：", lib.execute("SELECT COUNT(*) FROM loans").fetchone()[0])
```

`loans の行数： 200000` と出ます。会員 `777` の、古い順に3冊分の貸出を、本の題名つきで見ます（窓口の画面で、会員の履歴を開くイメージです）。

```python
lib_sql = """
SELECT l.loaned_on, b.title
FROM loans AS l
INNER JOIN books AS b ON l.book_id = b.id
WHERE l.member_id = ?
ORDER BY l.loaned_on
LIMIT 3
"""
print("--- 計画（インデックスなし）")
plan(lib, lib_sql, (777,))
ms1, result = measure(lib, lib_sql, (777,))
print("結果：", result)
print(f"1回あたり {ms1:.3f} ミリ秒")
```

結果と計画は、次のようになります。時間は、環境で変わりますが、例えば次のように出ます。

```text
--- 計画（インデックスなし）
SCAN l
SEARCH b USING INTEGER PRIMARY KEY (rowid=?)
USE TEMP B-TREE FOR ORDER BY
結果： [('2026-01-04', 'Book 0003'), ('2026-01-09', 'Book 0907'), ('2026-02-13', 'Book 0202')]
1回あたり 4.126 ミリ秒
```

計画を上から読みます。`SCAN l` は、`loans`（別名 `l`）の20万行を全部見ていること、`SEARCH b USING INTEGER PRIMARY KEY` は、そこから見つけた行の `book_id` で、`books` を主キーで絞って探していること、最後の `USE TEMP B-TREE FOR ORDER BY` は、並べ替えのために、一時的に並べ直していることです。遅さの原因は、`SCAN l` です。`WHERE` に出る `member_id` に、インデックスを付けます。

```python
lib.execute("CREATE INDEX idx_loans_member ON loans (member_id)")
print("--- 計画（インデックスあり）")
plan(lib, lib_sql, (777,))
ms2, result = measure(lib, lib_sql, (777,))
print("結果：", result)
print(f"1回あたり {ms2:.4f} ミリ秒")
```

結果と計画は、次のようになります。時間は、環境で変わりますが、例えば次のように出ます。

```text
--- 計画（インデックスあり）
SEARCH l USING INDEX idx_loans_member (member_id=?)
SEARCH b USING INTEGER PRIMARY KEY (rowid=?)
USE TEMP B-TREE FOR ORDER BY
結果： [('2026-01-04', 'Book 0003'), ('2026-01-09', 'Book 0907'), ('2026-02-13', 'Book 0202')]
1回あたり 0.0196 ミリ秒
```

`SCAN l` が `SEARCH l USING INDEX ...` に変わりました。結果は同じで、時間は、この例では約200分の1になっています。会員 `777` の貸出は、全部で 43 件なので、20万行を全部見る代わりに、その43件だけを見ています。

設計とインデックスは、**別々の話に見えて、つながっています**。表を分けると、外部キーの列（ここでは `member_id` と `book_id`）で `JOIN` する場面が増えます。そのため、外部キーの列は、インデックスの候補になりやすいのです。`books` 側の `id` は、主キーなので、初めから探す仕組みがあります（計画の `SEARCH b USING INTEGER PRIMARY KEY`）。AI に SQL の設計を頼むときも、「この表で、よく探す列はどれか」「外部キーの列にインデックスは付いているか」と聞いて、確かめましょう。

## もっと知りたい人へ：正規形

表の分け方には、「第1正規形」「第2正規形」「第3正規形」という名前の付いた段階があります。この回で見た例で言うと、次のとおりです。

- 第1正規形：1つのセルに、値を1つだけ書く（サークルを `1,2` のように並べて書かない）
- 第2正規形：主キーが2つ以上の列の組のとき、その一部の列だけで決まる事実を、別の表に出す（`memberships` に学生の名前を書き足すと、名前は `student_id` だけで決まるので、これに反します）
- 第3正規形：主キー以外の列から決まる事実（品名から決まる値段など）を、別の表に出す

この回で `orders_flat` を3つに分けたのは、主に第3正規形に当たる考え方です。名前を覚えるより、「同じ事実を、2か所に書いていないか」を、自分のデータで確かめる習慣が大切です。AI に、「この表を正規化してください。どこが重なっているか理由も教えてください」と頼んで、答えを、この回の3つの困りごと（直し漏れ、消えると情報ごと無くなる、足せない）に照らして、確かめるのも良い練習になります。

## 例題

この回の `conn`（お客・メニュー・注文の3表、外部キー確認あり）、`big`（30万行の `sales`）、`show`、`plan`、`measure` を使います。

### 問1（コードを少し変える）

次のコードは、注文の一覧を、お客の名前と品名つきで出します。動かしたあと、下の空のセルで、**お客が Ben の注文だけ**を、日付・品名・個数の3列で出すように変えてください（`('2026-12-01', 'cake', 1)` と `('2026-12-04', 'coffee', 1)` の2行が出ます）。

```python
show(conn, """
SELECT o.id, c.name, m.name, o.qty
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.id
INNER JOIN menu AS m ON o.menu_id = m.id
ORDER BY o.id
""")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。orders、customers、menu の 3 つの表を JOIN して、注文の一覧を出しています。お客の名前が Ben の注文だけにして、日付・品名・個数の 3 列にしたいです。答えは言わずに、ヒントを 1 つだけください。」

### 問2（コードを少し変える）

`conn` は、外部キーの確認が入った状態です。次のコードは、`menu` に、まだ注文されていない品 `soup`（`id` は `4`）を足し、すぐ消します。動かしたあと、下の空のセルで、**注文のある品 `cake`（`id` が `3`）を消そうとする**とどうなるかを、`try` と `except sqlite3.IntegrityError` を使って確かめてください（`止められた：FOREIGN KEY constraint failed` のような表示にします）。

```python
conn.execute("INSERT INTO menu VALUES (4, 'soup', 600)")
cur = conn.execute("DELETE FROM menu WHERE id = 4")
print("消した行数：", cur.rowcount)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。外部キーの確認を PRAGMA foreign_keys = ON で入れています。注文のある品を DELETE しようとして、エラーを try と except で受け取って表示したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問3（自分で書く）

学生と授業の多対多を作ります。新しいデータベースに、`students`（`id`、`name`）、`courses`（`id`、`title`）、間の表 `enrollments`（`student_id`、`course_id`。2つの列の組が主キー、どちらも外部キー）を作り、次のデータを入れてください。そのうえで、**授業ごとの履修者の数**を、授業の題名順に出してください。`('art', 2)` と `('math', 3)` が出ます。

- 学生：`(1, 'Aiko')`、`(2, 'Ben')`、`(3, 'Chika')`
- 授業：`(1, 'math')`、`(2, 'art')`
- 履修：`(1, 1)`、`(2, 1)`、`(3, 1)`、`(1, 2)`、`(3, 2)`

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。学生と授業の多対多を、間の表 enrollments で作りたいです。2 つの列の組を主キーにして、どちらも外部キーにする CREATE TABLE の書き方が分かりません。答えは言わずに、ヒントを 1 つだけください。」

### 問4（自分で書く）

`big`（30万行の `sales`）で、`day` が `'2026-03-15'` の売上の件数を探します。次の3つをしてください。(1) インデックスを作る前の計画と時間を見る。(2) `day` に、`idx_sales_day` という名前のインデックスを作る。(3) もう一度、計画と時間を見て、`SCAN` が `SEARCH` に変わったことと、速くなったことを確かめる。件数は、どちらも同じです。同じ名前のインデックスは2つ作れないので、もう一度やり直すときと、下の解答を動かすときは、先に、`big` を作るセル（`big = sqlite3.connect(":memory:")` と書いたセル）を動かして、インデックスのない表に戻します（`DROP INDEX` で消すだけだと、計画の表示が、消す前の `SEARCH` のまま残ることがあります）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。30 万行の sales 表で、day 列で探す SELECT COUNT(*) の時間を、インデックスの前後で比べたいです。EXPLAIN QUERY PLAN と CREATE INDEX を使う流れを考えています。答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- 同じ事実を何か所にも書くと、直し漏れ・食い違い・消えると情報ごと無くなる、という困りごとが起きる。事実ごとに表を分け、ID（外部キー）で指す。1対多は多の側に外部キーを置き、多対多は間に表を置く。分けすぎると `JOIN` が増える
- 外部キーは、`REFERENCES` で付け、接続のたびに `PRAGMA foreign_keys = ON` を書いて初めて働く。存在しない相手を指す行も、指されている行を消すことも、止められる
- 行が多い表で、決まった列で何度も探すときは、`CREATE INDEX` で速くなる。`EXPLAIN QUERY PLAN` で、`SCAN`（全部を見る）が `SEARCH`（絞って探す）になったかを確かめる。代わりに、足す・直すが遅くなり、場所を取る。時間は環境で変わるので、自分の環境で測る

## 解答

### 問1の解答

```python
show(conn, """
SELECT o.day, m.name, o.qty
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.id
INNER JOIN menu AS m ON o.menu_id = m.id
WHERE c.name = 'Ben'
ORDER BY o.id
""")
```

次のように出ます。

```text
('2026-12-01', 'cake', 1)
('2026-12-04', 'coffee', 1)
```

選ぶ列を `o.day, m.name, o.qty` に変え、`WHERE c.name = 'Ben'` を足しました。お客の名前は `customers` にしかないので、`JOIN` で `customers` をつないだまま、`WHERE` で絞ります。

### 問2の解答

```python
try:
    conn.execute("DELETE FROM menu WHERE id = 3")
    print("通った")
except sqlite3.IntegrityError as e:
    print("止められた：", e)
```

次のように出ます。

```text
止められた： FOREIGN KEY constraint failed
```

`cake` は、注文2件（`orders` の `id` が `2` と `3`）から指されているので、消せません。`soup` は、誰からも指されていないので、消せました。

### 問3の解答

```python
school = sqlite3.connect(":memory:")
school.execute("PRAGMA foreign_keys = ON")
school.executescript("""
CREATE TABLE students (id INTEGER PRIMARY KEY, name TEXT NOT NULL);
CREATE TABLE courses (id INTEGER PRIMARY KEY, title TEXT NOT NULL);
CREATE TABLE enrollments (
    student_id INTEGER NOT NULL REFERENCES students(id),
    course_id INTEGER NOT NULL REFERENCES courses(id),
    PRIMARY KEY (student_id, course_id)
);
""")
school.executemany("INSERT INTO students VALUES (?, ?)",
                   [(1, "Aiko"), (2, "Ben"), (3, "Chika")])
school.executemany("INSERT INTO courses VALUES (?, ?)",
                   [(1, "math"), (2, "art")])
school.executemany("INSERT INTO enrollments VALUES (?, ?)",
                   [(1, 1), (2, 1), (3, 1), (1, 2), (3, 2)])
school.commit()

show(school, """
SELECT c.title, COUNT(*) AS n_students
FROM enrollments AS e
INNER JOIN courses AS c ON e.course_id = c.id
GROUP BY c.id
ORDER BY c.title
""")
```

次のように出ます。

```text
('art', 2)
('math', 3)
```

間の表 `enrollments` に、2つの外部キーと、2列の主キーを付けました。履修者の数は、間の表の行を、授業ごとに数えれば出ます（`GROUP BY` は教材8 第4回「集計」）。

### 問4の解答

```python
q = "SELECT COUNT(*) FROM sales WHERE day = '2026-03-15'"

print("--- インデックスなし")
plan(big, q)
ms_a, result_a = measure(big, q)
print("結果：", result_a)

big.execute("CREATE INDEX idx_sales_day ON sales (day)")

print("--- インデックスあり")
plan(big, q)
ms_b, result_b = measure(big, q)
print("結果：", result_b)

print(f"インデックスなし {ms_a:.3f} ミリ秒 → インデックスあり {ms_b:.3f} ミリ秒")
```

次のように出ます。時間は、環境で変わりますが、例えば次のように出ます。

```text
--- インデックスなし
SCAN sales
結果： [(952,)]
--- インデックスあり
SEARCH sales USING COVERING INDEX idx_sales_day (day=?)
結果： [(952,)]
インデックスなし 8.427 ミリ秒 → インデックスあり 0.021 ミリ秒
```

`SCAN sales` が `SEARCH sales USING COVERING INDEX idx_sales_day (day=?)` に変わりました。`COVERING INDEX` は、この問いに要る列（ここでは `day` だけ）が、インデックスの中にそろっているので、表の行を見に行かずに答えが出る、という意味です。結果の件数（`952`）は変わりません。ただし、`day` は、1日あたり約900件と、1つの値で多くの行が当たる列なので、`customer_id`（約6件ずつ）の場合ほどの差は出ません。**1つの値で絞れる行数が少ないほど、インデックスの効果が大きい**、と覚えておきましょう。

次の回：第10回「通してやってみる」
