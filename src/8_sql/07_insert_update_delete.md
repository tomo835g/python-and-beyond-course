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

# 教材8「データベースと SQL」第7回　データを足す・直す・消す

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/8_sql/07_insert_update_delete.ipynb)

作者：Tomohiko KONNO ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- `INSERT`、`UPDATE`、`DELETE` で、行を足す・直す・消すことができ、`WHERE` を付け忘れると何が起きるかを説明できる
- `commit` と `rollback` の違いを説明でき、値を `?` で渡す理由を言える
- 主キー、`NOT NULL`、`UNIQUE`、`CHECK` で、間違ったデータが入るのを防げる

## 先に済ませておく回

- 教材1 第1部 第2回「分からないときは AI に聞く」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材8 第1回「この教材での AI の使い方」
- 教材8 第2回「データベースとは」
- 教材8 第3回「取り出す」

## 見るだけの道具から、書き換える道具へ

教材8 第3回「取り出す」から第6回「pandas と SQL を行き来する」までは、すでにあるデータを**読む**話が中心でした。ところが、実際のデータは、新しい注文が入り、値段が変わり、売るのをやめた品が出るなど、**変わり続けます**。この回では、データを書き換える3つの文を扱います。

| やりたいこと | SQL の文 |
| --- | --- |
| 行を足す | `INSERT` |
| 行の中身を直す | `UPDATE` |
| 行を消す | `DELETE` |

書き換えには、読むだけのときにはなかった怖さがあります。**間違えて消したデータは、そのままでは戻ってきません**。この回の後半では、その怖さへの備え（`rollback`、`?`、制約）を順に見ていきます。

この回は1本で完結させるため、喫茶店のメニュー `menu`（4行）を作る関数 `make_db` を用意します。呼ぶたびに、**まっさらな状態のデータベース**がメモリの上にできるので、失敗しても、やり直せます。

この回の前半は、同じ `conn` に、足す・直す・消すを順に重ねていきます。「やってみよう」で行を足したり直したりすると、その後の本文の出力（`id` や行数、値段）が、本文に書いたものとずれます。本文と同じ結果に戻したいときは、下の `conn = make_db()` のセルから順に動かし直してください。

```python
import sqlite3

# 4行入りの menu を持つ、新しいデータベースを作って返す関数
def make_db():
    db = sqlite3.connect(":memory:")
    db.execute("""
    CREATE TABLE menu (
        id INTEGER PRIMARY KEY,
        name TEXT,
        category TEXT,
        price INTEGER
    )
    """)
    rows = [
        (1, "coffee", "drink", 400),
        (2, "tea", "drink", 350),
        (3, "cake", "sweet", 500),
        (4, "sandwich", "food", 600),
    ]
    db.executemany("INSERT INTO menu VALUES (?, ?, ?, ?)", rows)
    db.commit()
    return db

# 結果を見るために、取り出した行を1行ずつ表示する関数
def show(db, sql, params=()):
    rows = db.execute(sql, params).fetchall()
    for row in rows:
        print(row)
    if len(rows) == 0:
        print("（該当する行なし）")

conn = make_db()
show(conn, "SELECT * FROM menu")
```

次のように出ます。

```text
(1, 'coffee', 'drink', 400)
(2, 'tea', 'drink', 350)
(3, 'cake', 'sweet', 500)
(4, 'sandwich', 'food', 600)
```

関数の作り方は、教材1 第1部 第8回「関数」で習いました。この回の `show` は、これまでと違い、データベースを第1引数で受け取ります（データベースを何本か使い分けるためです）。

## INSERT：行を足す

`INSERT INTO 表の名前 (列の名前, ...) VALUES (値, ...)` で、1行足します。**列の名前を書いておく**と、値を入れる順番を間違えにくくなり、一部の列を省くこともできます（省いた列には、空を表す `NULL` が入ります。`id` だけは、下で見るように番号が自動で付きます）。値は、教材8 第2回「データベースとは」と同じく、`?` の場所に、タプルで渡します。

```python
cur = conn.execute(
    "INSERT INTO menu (id, name, category, price) VALUES (?, ?, ?, ?)",
    (5, "juice", "drink", 450),
)
print("足した行数：", cur.rowcount)
print("その行の id：", cur.lastrowid)
```

次のように出ます。

```text
足した行数： 1
その行の id： 5
```

`conn.execute(...)` は、実行の結果を**カーソル**という入れ物で返します。ここでは、`rowcount`（この文が**何行に効いたか**）と `lastrowid`（最後に足した行の `id`）を見ています。`rowcount` は、思った行数に効いたかを確かめるのに、あとで何度も使います。

`id INTEGER PRIMARY KEY` の列は、値を省くと、**自動で、いまの最大より1大きい番号**が付きます。次のように、`id` を書かずに足してみます。

```python
cur = conn.execute(
    "INSERT INTO menu (name, category, price) VALUES (?, ?, ?)",
    ("cookie", "sweet", 250),
)
print("その行の id：", cur.lastrowid)
show(conn, "SELECT * FROM menu WHERE id >= 5")
```

次のように出ます。

```text
その行の id： 6
(5, 'juice', 'drink', 450)
(6, 'cookie', 'sweet', 250)
```

番号の付け方まで、データベースが面倒を見てくれるので、同じ `id` を重ねてしまう心配がありません。ただし、「いまの最大より1大きい番号」なので、いちばん大きい `id` の行を消したあとに足すと、消した行と同じ番号がもう一度使われます。一度使った番号を二度と使わせたくないときは、`id INTEGER PRIMARY KEY AUTOINCREMENT` と書く方法があります（この回では使いません）。

### やってみよう

上の `cookie` を足すセルの `"cookie", "sweet", 250` を、好きな品名と値段に変えて動かし、`lastrowid` が `7` になることを確かめましょう（もう1回動かすと、`8`、`9` と増えていきます）。

## executemany：まとめて足す

何行も足すときは、`execute` を何度も書かず、行のリストを作って `executemany` に渡します。`?` の並びと、タプルの中身の並びが同じなら、1行ずつ順に足されます。

```python
new_items = [
    ("pasta", "food", 800),
    ("pudding", "sweet", 350),
]
cur = conn.executemany(
    "INSERT INTO menu (name, category, price) VALUES (?, ?, ?)",
    new_items,
)
print("足した行数：", cur.rowcount)
show(conn, "SELECT * FROM menu WHERE id >= 7")
```

次のように出ます。

```text
足した行数： 2
(7, 'pasta', 'food', 800)
(8, 'pudding', 'sweet', 350)
```

ファイルや、教材1 第1部 第11回「pandas」の表から行を読み込んで足すときも、まず「タプルのリスト」を作って `executemany` に渡す、という形が基本です。

### やってみよう

`new_items` に、もう1つ、好きな品を足して（タプルの形をそろえます）、セルを動かしましょう。`足した行数` が `3` になれば成功です（`id` の番号は、それまでに足した行の数でずれます。同じ品が重なって入ってもかまいません）。

## UPDATE：行の中身を直す

`UPDATE 表の名前 SET 列 = 新しい値 WHERE 条件` で、条件に合う行の、指定した列を書き換えます。`WHERE` は、教材8 第3回「取り出す」で `SELECT` に付けたものと同じです。

```python
# coffee の値段を 420 円にする
cur = conn.execute("UPDATE menu SET price = ? WHERE name = ?", (420, "coffee"))
print("直した行数：", cur.rowcount)

# drink の品を、全部 50 円値上げする（今の値段に 50 を足す）
cur = conn.execute("UPDATE menu SET price = price + 50 WHERE category = ?", ("drink",))
print("直した行数：", cur.rowcount)

show(conn, "SELECT name, price FROM menu WHERE category = 'drink' ORDER BY id")
```

次のように出ます。

```text
直した行数： 1
直した行数： 3
('coffee', 470)
('tea', 400)
('juice', 500)
```

2つ目の `price = price + 50` は、「**今の値段**に 50 を足したものを、新しい値段にする」という意味です。`coffee` は、420 に 50 を足して 470 になっています。このように、1つの文で、条件に合う**複数の行をまとめて**直せます。

条件に合う行が1つもないと、エラーにはならず、`rowcount` が `0` になるだけです。「直したつもりで、実は何も直っていなかった」という間違いは、`rowcount` で気づけます。

### やってみよう

`name = ?` に渡す名前を、`"coffe"`（`e` が1つ足りない）に変えて動かしましょう。エラーは出ず、1つ目は `直した行数： 0` と出ます（2つ目の値上げはもう1回効くので、drink の値段はさらに 50 円上がります）。確かめたら、`"coffee"` に戻します。

## DELETE：行を消す

`DELETE FROM 表の名前 WHERE 条件` で、条件に合う行を消します。

```python
cur = conn.execute("DELETE FROM menu WHERE name = ?", ("pudding",))
print("消した行数：", cur.rowcount)

cur = conn.execute("DELETE FROM menu WHERE name = ?", ("ramen",))
print("消した行数：", cur.rowcount)

print("残りの行数：", conn.execute("SELECT COUNT(*) FROM menu").fetchone()[0])
```

次のように出ます。

```text
消した行数： 1
消した行数： 0
残りの行数： 7
```

`ramen` という品は無いので、2回目は何も消えず、`0` です。ここでも、エラーにはなりません。

## WHERE を付け忘れると

`UPDATE` と `DELETE` で、いちばん怖い間違いは、**`WHERE` を付け忘れること**です。`WHERE` が無いと、条件がなくなり、**表の全部の行**が対象になります。教材8 第1回「この教材での AI の使い方」では `DELETE` で全部の行が消えるのを見たので、ここでは `UPDATE` で試します。別のデータベース `trial` を作って、そちらで動かします。

```python
trial = make_db()

# 値段を 0 円にするつもりが、WHERE を書き忘れた
cur = trial.execute("UPDATE menu SET price = 0")
print("直した行数：", cur.rowcount)
show(trial, "SELECT name, price FROM menu")
```

次のように出ます。

```text
直した行数： 4
('coffee', 0)
('tea', 0)
('cake', 0)
('sandwich', 0)
```

全部の品が0円になりました。`DELETE FROM menu` と書いていたら、全部の行が消えます。しかも、**エラーも警告も出ません**。

備えとして、次の3つの習慣が役に立ちます。

- 書き換える前に、**同じ `WHERE` で `SELECT` を動かして**、対象の行を目で見る
- 書き換えたあと、`rowcount` が**思った数**かを確かめる（1行のつもりが `4` なら、すぐ気づける）
- 次の節の `rollback` を使えるようにしておく

### やってみよう

`make_db()` で作り直した新しい `trial` に、`UPDATE menu SET price = 0 WHERE category = 'sweet'` を動かして、`rowcount` が `1`（`cake` だけ）になることを確かめましょう。

## トランザクション：commit と rollback

Python の `sqlite3` では、`INSERT`、`UPDATE`、`DELETE` を動かすと、自動で**トランザクション**が始まります（`sqlite3` が、裏で `BEGIN` という「始め」の命令を送ります）。トランザクションとは、「ここから、ひとまとまりの変更」という区切りです。次のどちらかで終わります。

| 呼び出し | 意味 |
| --- | --- |
| `conn.commit()` | ここまでの変更を**確定**する（ほかの人からも見え、ファイルに残る） |
| `conn.rollback()` | ここまでの変更を**取り消して**、確定した状態に戻す |

さきほどの `trial` の「全部0円」は、まだ `commit` していないので、`rollback` で取り消せます。

```python
print("取り消す前：", trial.in_transaction)
trial.rollback()
print("取り消した後：", trial.in_transaction)
show(trial, "SELECT name, price FROM menu")
```

次のように出ます。

```text
取り消す前： True
取り消した後： False
('coffee', 400)
('tea', 350)
('cake', 500)
('sandwich', 600)
```

`in_transaction` は、「確定も取り消しもしていない変更がある」かどうかです。`rollback` で、値段が元に戻りました。

`commit` の大事な働きがもう1つあります。変更は、`commit` するまで、**ほかの接続からは見えません**。ファイルに保存したデータベースに、2つの接続 `a`、`b` で入って、確かめます（一時的なフォルダに作るので、あとには残りません）。

```python
import os
import tempfile

path = os.path.join(tempfile.mkdtemp(), "shop.db")
a = sqlite3.connect(path)
a.execute("CREATE TABLE menu (id INTEGER PRIMARY KEY, name TEXT, price INTEGER)")
a.execute("INSERT INTO menu VALUES (1, 'coffee', 400)")
a.commit()

a.execute("UPDATE menu SET price = 999 WHERE id = 1")   # まだ commit しない
b = sqlite3.connect(path)                                 # 別の接続で開く

print("a から見た値段：", a.execute("SELECT price FROM menu").fetchone()[0])
print("b から見た値段：", b.execute("SELECT price FROM menu").fetchone()[0])

a.commit()
print("commit の後、b から見た値段：", b.execute("SELECT price FROM menu").fetchone()[0])
```

次のように出ます。

```text
a から見た値段： 999
b から見た値段： 400
commit の後、b から見た値段： 999
```

変更した本人（`a`）には新しい値段が見え、ほかの接続（`b`）には、`commit` するまで古い値段のままです。「書いたのに、あとで開いたら入っていない」という間違いの多くは、**`commit` の忘れ**です。複数の人が同じデータベースを使うとき、書きかけのデータを見せないための仕組みでもあります。

もう1つ、トランザクションには、**ひとまとまりの変更は、全部成功するか、全部なかったことになるか**のどちらかにする働きがあります。これは、あとの「実例」で使います。

### やってみよう

上のセルの最後の `a.commit()` を `a.rollback()` に変えて、最初から動かしましょう。最後の行は、`400` になります。

## プレースホルダ（?）で値を渡す理由

ここまで、値はすべて `?`（**プレースホルダ**、値の置き場所）で渡してきました。教材8 第1回「この教材での AI の使い方」では、値を `f"... '{name}'"` のように SQL の文に直接書き込むと、`' OR '1'='1` のような入力で、`SELECT` が全部の行を返してしまうこと（**SQL インジェクション**）を見ました。書き換えの文では、これがもっと危険になります。見えてしまうだけでなく、**消されたり、書き換えられたりする**からです。品名を入力して、その品を消す場面で試します。

```python
db = make_db()
word = "x' OR '1'='1"      # 利用者が入力した文字列、のつもり

# 悪い例：文字列の中に、値を直接書き込む
bad_sql = f"DELETE FROM menu WHERE name = '{word}'"
print(bad_sql)
print("悪い例で消えた行数：", db.execute(bad_sql).rowcount)

# 良い例：? で渡す（比べるため、新しいデータベースで）
db = make_db()
cur = db.execute("DELETE FROM menu WHERE name = ?", (word,))
print("良い例で消えた行数：", cur.rowcount)
```

次のように出ます。

```text
DELETE FROM menu WHERE name = 'x' OR '1'='1'
悪い例で消えた行数： 4
良い例で消えた行数： 0
```

悪い例では、入力の中の `'` が、SQL の文字列の終わりと解釈され、後ろの `OR '1'='1'`（いつでも真になる条件）が**命令の一部**になってしまい、全部の行が消えました。良い例のように `?` で渡せば、入力は**ただの値**として扱われ、「`x' OR '1'='1` という名前の品」を探すだけなので、何も消えません。

攻撃でなくても、`O'Brien` のように `'` を含む名前を、悪い例の書き方で `INSERT` しようとすると、文が壊れて、エラーになります。値は、必ず `?` で渡しましょう。ただし、`?` で渡せるのは**値**だけです。表の名前や列の名前は `?` にできません。

### やってみよう

`word` を `"tea"` に変えて、悪い例と良い例のどちらも、消えた行数が `1` になることを確かめましょう。普通の入力では、どちらも同じ結果で、違いは、変な入力が来たときに出る、ということが分かります。

## 制約で、間違ったデータを防ぐ

人が気を付けるだけでは、間違ったデータは入ってきます。値段が空欄の行、同じ品名の重複、マイナスの値段などです。そこで、表を作るときに、**制約**（入れてよい値の決まり）を付けておくと、決まりに反する行は、データベースが**入れさせません**。主キーも制約の一つで、教材8 第2回「データベースとは」で、同じ値を2回入れられないことを見ました。

| 制約 | 意味 |
| --- | --- |
| `PRIMARY KEY` | 行を1つに決める列。重複を許さない |
| `NOT NULL` | 空（`NULL`）を許さない |
| `UNIQUE` | 同じ値の重複を許さない（主キー以外の列にも付けられる） |
| `CHECK (条件)` | 条件を満たさない値を許さない |

制約を付けた、新しい表 `menu_strict` を作ります。

```python
strict = sqlite3.connect(":memory:")
strict.execute("""
CREATE TABLE menu_strict (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL UNIQUE,
    category TEXT NOT NULL,
    price INTEGER NOT NULL CHECK (price > 0)
)
""")
strict.execute("INSERT INTO menu_strict VALUES (1, 'coffee', 'drink', 400)")
strict.commit()
print("最初の1行を入れました")
```

`最初の1行を入れました` と出ます。次に、決まりに反する行を、わざと入れます。エラーが出ても止まらずに、メッセージを表示して先へ進むために、`try` と `except` を使います。`try:` の中でエラー（ここでは `sqlite3.IntegrityError`）が出たら、止まらずに、`except` の中を動かす、という書き方です。エラーの読み方は、教材1 第1部 第13回「エラーの読み方と直し方」で扱います。

```python
bad_rows = [
    (2, "tea", None, 350),         # category が空（NOT NULL に反する）
    (3, "coffee", "drink", 380),   # name が coffee で重複（UNIQUE に反する）
    (4, "cake", "sweet", -500),    # 値段がマイナス（CHECK に反する）
    (1, "juice", "drink", 450),    # id が重複（PRIMARY KEY に反する）
]
for row in bad_rows:
    try:
        strict.execute("INSERT INTO menu_strict VALUES (?, ?, ?, ?)", row)
        print("入った：", row)
    except sqlite3.IntegrityError as e:
        print("入れられない：", row, "->", e)

print("行数：", strict.execute("SELECT COUNT(*) FROM menu_strict").fetchone()[0])
```

次のように出ます。

```text
入れられない： (2, 'tea', None, 350) -> NOT NULL constraint failed: menu_strict.category
入れられない： (3, 'coffee', 'drink', 380) -> UNIQUE constraint failed: menu_strict.name
入れられない： (4, 'cake', 'sweet', -500) -> CHECK constraint failed: price > 0
入れられない： (1, 'juice', 'drink', 450) -> UNIQUE constraint failed: menu_strict.id
行数： 1
```

4行とも入らず、行数は1のままです。メッセージには、どの制約に、どの列が反したかが書いてあります。`INSERT` だけでなく、`UPDATE` でも、制約は守られます。

```python
try:
    strict.execute("UPDATE menu_strict SET price = 0 WHERE id = 1")
except sqlite3.IntegrityError as e:
    print("直せない：", e)
print(strict.execute("SELECT price FROM menu_strict WHERE id = 1").fetchone()[0])
```

次のように出ます。

```text
直せない： CHECK constraint failed: price > 0
400
```

制約は、**表を作るときに付けておく**のがいちばん楽です。あとから付け足すのは、SQLite では難しいので、作る前に、「この列は空でよいか」「重なってよいか」「範囲はあるか」を考えておきましょう。第9回「表の分け方と、速く探す仕組み」では、表をどう分けて作るかを、制約と合わせて扱います。

### やってみよう

`bad_rows` に、`(5, "milk", "drink", 0)` を足して動かしましょう。値段が `0` なので、`CHECK (price > 0)` に反して、入れられません。次に `0` を `1` に変えると、入ります。

## 実例：喫茶店の在庫を、ひとまとまりで更新する

ラテを1杯つくると、コーヒー豆が1、牛乳が2、カップが1減ります。在庫の表 `stock` を作り、数が**マイナスにならない**ように `CHECK` を付けます。

```python
shop = sqlite3.connect(":memory:")
shop.execute("""
CREATE TABLE stock (
    item TEXT PRIMARY KEY,
    qty INTEGER NOT NULL CHECK (qty >= 0)
)
""")
shop.executemany("INSERT INTO stock VALUES (?, ?)", [("beans", 5), ("milk", 4), ("cup", 10)])
shop.commit()

# ラテ1杯あたりに使う量
latte_use = [("beans", 1), ("milk", 2), ("cup", 1)]

# ラテを n 杯つくり、在庫を減らす。途中で失敗したら、全部なかったことにする
def sell_latte(n):
    try:
        with shop:   # うまくいけば commit、エラーなら rollback
            for item, amount in latte_use:
                shop.execute(
                    "UPDATE stock SET qty = qty - ? WHERE item = ?",
                    (amount * n, item),
                )
        print(n, "杯つくりました")
    except sqlite3.IntegrityError as e:
        print("つくれません：", e)

def show_stock():
    print(shop.execute("SELECT item, qty FROM stock ORDER BY item").fetchall())

sell_latte(1)
show_stock()
sell_latte(1)
show_stock()
sell_latte(1)
show_stock()
```

次のように出ます。

```text
1 杯つくりました
[('beans', 4), ('cup', 9), ('milk', 2)]
1 杯つくりました
[('beans', 3), ('cup', 8), ('milk', 0)]
つくれません： CHECK constraint failed: qty >= 0
[('beans', 3), ('cup', 8), ('milk', 0)]
```

3杯目は、牛乳が足りません。しかし、`UPDATE` は、`beans`、`milk`、`cup` の順に動くので、牛乳の前に、**豆はすでに1つ減らされていました**。もしここで、豆だけが減ったまま止まっていたら、在庫の数が、実際とずれてしまいます。この例では、`with shop:` が、エラーを見つけて `rollback` したので、一度減った豆も元の `3` に戻り、3つとも2杯目の後のままです。

使ったことを整理すると、次のようになります。

- `with shop:` の中は、**ひとまとまりのトランザクション**になる。最後まで動けば `commit`、途中でエラーが出れば `rollback` される（エラーそのものは `with` の外に伝わるので、`except` で受け止める。接続は閉じず、続けて使える）
- `CHECK (qty >= 0)` が、在庫がマイナスになるという**あり得ない状態を止める**
- この2つを合わせると、「全部成功するか、全部なかったことになるか」が保てる

仕入れが入ったときは、`executemany` で、まとめて足します。

```python
with shop:
    shop.executemany(
        "UPDATE stock SET qty = qty + ? WHERE item = ?",
        [(10, "milk"), (5, "beans")],
    )
show_stock()
sell_latte(3)
show_stock()
```

次のように出ます。

```text
[('beans', 8), ('cup', 8), ('milk', 10)]
3 杯つくりました
[('beans', 5), ('cup', 5), ('milk', 4)]
```

AI にこの種のコードを頼むときは、**どの列に制約を付けたいか、どこからどこまでを1つのトランザクションにしたいか**を伝えます。返ってきたコードは、①`WHERE` が付いているか、②値が `?` で渡されているか、③`commit` か `with conn:` で確定されているか、を、自分の目で確かめてから使いましょう。

## 例題

この回の `make_db`、`show`、`sqlite3`、`os`、`tempfile` を使います。問1と問3は、`make_db()` で新しいデータベースを作ってから始めます。

### 問1（コードを少し変える）

次のコードは、`drink` の品を50円値上げします。動かしたあと、下の空のセルで、`sweet` の品を100円**値下げ**するように変えてください。`直した行数： 1` と、`('cake', 400)` が出ます。

```python
q1 = make_db()
cur = q1.execute("UPDATE menu SET price = price + 50 WHERE category = ?", ("drink",))
print("直した行数：", cur.rowcount)
show(q1, "SELECT name, price FROM menu WHERE category = ?", ("drink",))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。UPDATE menu SET price = price + 50 WHERE category = ? を、sweet の品を100円値下げする文に変えたいです。答えは言わずに、変える場所のヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、書き込み用の接続 `w` で行を足し、読み取り用の接続 `r` で行数を数えます。`0` と出てしまい、足したはずの行が見えません。動かしたあと、下の空のセルで、**1行だけ足して**、`1` と出るようにしてください。

```python
path = os.path.join(tempfile.mkdtemp(), "memo.db")
w = sqlite3.connect(path)
w.execute("CREATE TABLE memo (id INTEGER PRIMARY KEY, text TEXT)")
w.commit()

w.execute("INSERT INTO memo (text) VALUES (?)", ("first",))
r = sqlite3.connect(path)
print(r.execute("SELECT COUNT(*) FROM memo").fetchone()[0])
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。Python の sqlite3 で、別の接続から INSERT した行が見えません。原因の名前だけを教えて、直し方は言わずに、ヒントを 1 つだけください。」

### 問3（自分で書く）

`make_db()` で新しいデータベースを作り、次の3つをしてください。

1. `sweet` の品を2つ、`executemany` で足す（`cookie` 250円、`pudding` 350円。`id` は省く）
2. `category` が `sweet` の行を、`DELETE` で全部消し、消した行数を出す
3. 残りの行数を出す

`消した行数： 3` と `残りの行数： 3` が出ます（元からある `cake` も `sweet` です）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。Python の sqlite3 で、executemany で2行足し、DELETE ... WHERE category = ? で消して、cursor.rowcount で消した数を出したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問4（自分で書く）

新しい `sqlite3.connect(":memory:")` に、名簿の表 `members` を作ってください。列は、`student_id`（整数の主キー）、`name`（文字列、`NOT NULL`）、`email`（文字列、`UNIQUE`）とします。次に、次の4行を、1行ずつ `try` と `except sqlite3.IntegrityError` で入れ、入れられなかった行は `入れられない：` と行の中身を出してください。最後に行数を出します。

```text
(1, "Aki", "aki@example.com")
(2, "Ben", "ben@example.com")
(3, None, "cho@example.com")     # name が空
(4, "Dai", "aki@example.com")    # email が重複
```

`入れられない： (3, None, 'cho@example.com')` と、`入れられない： (4, 'Dai', 'aki@example.com')` が出て、行数は `2` です。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。NOT NULL と UNIQUE を付けた表に、制約に反する行をわざと入れて、sqlite3.IntegrityError を try と except で受け止めたいです。答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- `INSERT`（足す）、`UPDATE`（直す）、`DELETE`（消す）は、`WHERE` が無いと**全部の行**に効く。書き換える前に同じ `WHERE` で `SELECT` し、後で `rowcount` で行数を確かめる
- 書き換えは `commit` で確定し、`rollback` で取り消す。`commit` するまで、ほかの接続には見えない。`with conn:` なら、成功で `commit`、エラーで `rollback`
- 値は、SQL の文に書き込まず、必ず `?` で渡す（SQL インジェクション対策）。`PRIMARY KEY`、`NOT NULL`、`UNIQUE`、`CHECK` の制約を表に付けておくと、間違ったデータをデータベースが止めてくれる

## 解答

### 問1の解答

```python
q1 = make_db()
cur = q1.execute("UPDATE menu SET price = price - 100 WHERE category = ?", ("sweet",))
print("直した行数：", cur.rowcount)
show(q1, "SELECT name, price FROM menu WHERE category = ?", ("sweet",))
```

次のように出ます。

```text
直した行数： 1
('cake', 400)
```

`+ 50` を `- 100` に、`"drink"` を `"sweet"` に変えるだけです。`make_db` の `menu` には、`sweet` が `cake` の1行だけなので、`rowcount` は `1` です。

### 問2の解答

```python
path = os.path.join(tempfile.mkdtemp(), "memo.db")
w = sqlite3.connect(path)
w.execute("CREATE TABLE memo (id INTEGER PRIMARY KEY, text TEXT)")
w.commit()

w.execute("INSERT INTO memo (text) VALUES (?)", ("first",))
w.commit()    # この1行を足す
r = sqlite3.connect(path)
print(r.execute("SELECT COUNT(*) FROM memo").fetchone()[0])
```

`1` と出ます。`INSERT` の後に `w.commit()` を足します。`commit` するまで、変更は `w` の中だけにあり、別の接続 `r` からは見えません。

### 問3の解答

```python
q3 = make_db()
q3.executemany(
    "INSERT INTO menu (name, category, price) VALUES (?, ?, ?)",
    [("cookie", "sweet", 250), ("pudding", "sweet", 350)],
)
cur = q3.execute("DELETE FROM menu WHERE category = ?", ("sweet",))
print("消した行数：", cur.rowcount)
print("残りの行数：", q3.execute("SELECT COUNT(*) FROM menu").fetchone()[0])
```

次のように出ます。

```text
消した行数： 3
残りの行数： 3
```

`cake`、`cookie`、`pudding` の3行が消え、`coffee`、`tea`、`sandwich` が残ります。`id` を省いたので、自動で番号が付きます。

### 問4の解答

```python
members = sqlite3.connect(":memory:")
members.execute("""
CREATE TABLE members (
    student_id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE
)
""")

rows = [
    (1, "Aki", "aki@example.com"),
    (2, "Ben", "ben@example.com"),
    (3, None, "cho@example.com"),
    (4, "Dai", "aki@example.com"),
]
for row in rows:
    try:
        members.execute("INSERT INTO members VALUES (?, ?, ?)", row)
    except sqlite3.IntegrityError:
        print("入れられない：", row)

print("行数：", members.execute("SELECT COUNT(*) FROM members").fetchone()[0])
```

次のように出ます。

```text
入れられない： (3, None, 'cho@example.com')
入れられない： (4, 'Dai', 'aki@example.com')
行数： 2
```

3行目は `name` が `NULL` なので `NOT NULL` に、4行目は `email` が1行目と同じなので `UNIQUE` に反します。入れられなかった行は、データベースに残らないので、行数は `2` です。

次の回：第8回「問い合わせを組み立てる（サブクエリと WITH）」（準備中です。第8・9回を読まなくても、第10回「通してやってみる」に進めます）
