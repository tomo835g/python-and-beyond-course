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

# 教材8「データベースと SQL」第4回　集計

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/8_sql/04_aggregate.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- `COUNT`、`SUM`、`AVG`、`MIN`、`MAX` で、行の数・合計・平均・最小・最大を求められる
- `GROUP BY` で、グループごとに集計し、`HAVING` で、集計した結果を絞り込める
- `NULL`（値が無いこと）が集計でどう扱われるかが分かり、`COUNT(*)` と `COUNT(列)` の違いを説明できる

## 先に済ませておく回

- 教材1 第1部 第2回「分からないときは AI に聞く」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材8 第1回「この教材での AI の使い方」
- 教材8 第2回「データベースとは」
- 教材8 第3回「取り出す」

## 試すテーブルを用意する

**集計**は、たくさんの行を、1つの数にまとめる（または、グループごとの数にまとめる）ことです。「メニューは何品あるか」「値段の平均はいくらか」のような問いに答えます。

この回は1本で完結させるため、教材8 第3回「取り出す」と同じ、喫茶店のメニュー `menu`（10行）を作り直します。あわせて、あとの節で使う、小テストの点数の表 `quiz` も作ります。`quiz` の `score` が空（`None`）の行は、テストを受けなかった人です。この空については、あとの「NULL の扱い」で説明します。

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
CREATE TABLE quiz (
    id INTEGER PRIMARY KEY,
    student TEXT,
    class TEXT,
    score INTEGER
)
""")
quiz_rows = [
    (1, "Aki", "A", 8),
    (2, "Ben", "A", 6),
    (3, "Chie", "A", None),   # テストを受けなかった（点数が無い）
    (4, "Dai", "B", 10),
    (5, "Emi", "B", None),
    (6, "Fumi", "B", 7),
    (7, "Gen", "B", 9),
    (8, "Hana", "C", None),
]
conn.executemany("INSERT INTO quiz VALUES (?, ?, ?, ?)", quiz_rows)
conn.commit()

# クエリを実行して、取り出した行を1行ずつ表示する関数
def show(sql, params=()):
    rows = conn.execute(sql, params).fetchall()
    for row in rows:
        print(row)
    if len(rows) == 0:
        print("（該当する行なし）")

print("menu の件数：", len(menu_rows), "／ quiz の件数：", len(quiz_rows))
```

`menu の件数： 10 ／ quiz の件数： 8` と出ます。`show` は、教材8 第3回「取り出す」と同じ、結果を見るための関数です。

## 集計関数：数える・合計・平均・最小・最大

集計をする SQL の関数を、**集計関数**と呼びます。この回で使うのは、次の5つです。

| 関数 | 意味 |
| --- | --- |
| `COUNT(*)` | 行の数 |
| `SUM(列)` | 合計 |
| `AVG(列)` | 平均 |
| `MIN(列)` | 最小値 |
| `MAX(列)` | 最大値 |

`SELECT` の列の場所に書くと、テーブル全体（`WHERE` があれば、絞り込んだ行）を、1行の結果にまとめます。

```python
show("SELECT COUNT(*) FROM menu")
show("SELECT SUM(price), AVG(price), MIN(price), MAX(price) FROM menu")
```

次のように出ます。

```text
(10,)
(4630, 463.0, 250, 800)
```

メニューは10品、値段の合計は4630円、平均は463.0円、最も安いのは250円、最も高いのは800円です。`COUNT(*)` は、教材8 第2回「データベースとは」でも使いました。結果が1行になるので、「`(10,)`」のように、1つの値のタプルが出ます。

`WHERE` と組み合わせると、絞り込んだ行だけを集計できます。

```python
show("SELECT COUNT(*), SUM(price), AVG(price) FROM menu WHERE category = 'drink'")
```

次のように出ます。

```text
(4, 1680, 420.0)
```

`drink` は4品、合計は1680円、平均は420.0円です。`WHERE` が先に行を絞り、そのあとで集計が行われます。

整数の列の `SUM` は整数、`AVG` は小数で返ります。平均を「`SUM(...) / COUNT(*)`」で自分で書くと、整数どうしの割り算になって、小数点以下が切り捨てられることがあります（教材8 第1回「この教材での AI の使い方」でも見ました）。

```python
show("SELECT SUM(price) / COUNT(*), AVG(price) FROM menu")
```

次のように出ます。

```text
(463, 463.0)
```

このデータでは、たまたま割り切れるので同じ値ですが、型が違います（`463` と `463.0`）。平均がほしいときは、`AVG` を使うのが安全です。小数点以下のけた数をそろえたいときは、教材8 第3回「取り出す」で使った `ROUND` に、2つ目の値としてけた数を渡し、`ROUND(AVG(price), 1)`（小数第1位までに四捨五入）のように書きます。

### やってみよう

`SELECT COUNT(*), SUM(price), AVG(price) FROM menu WHERE category = 'drink'` の `'drink'` を `'food'` に変えて動かし、結果が変わることを見ましょう。見たら、`'drink'` に戻しましょう。

## 該当する行が1つも無いとき

`WHERE` の条件に合う行が1つも無いとき、集計関数はどうなるでしょうか。

```python
show("SELECT COUNT(*), SUM(price), MAX(price) FROM menu WHERE category = 'none'")
```

次のように出ます。

```text
(0, None, None)
```

`COUNT(*)` は `0` を返します。`SUM` や `MAX` は、`None`（値が無いこと）を返します。SQL では、集計する行が1つも無いとき、`SUM` も `0` ではなく「値が無い」を返す決まりになっています。この `None` が、SQL では `NULL` と呼ばれるものです。あとの「NULL の扱い」で詳しく説明し、`0` に置き換える書き方も見ます。

## GROUP BY でグループごとに集計する

「種類ごとに、何品あるか」を知りたいときは、`GROUP BY 列` を使います。`GROUP BY category` と書くと、`category` が同じ値の行を1つのグループにまとめ、集計関数が、グループごとに計算されます。

```python
show("SELECT category, COUNT(*) FROM menu GROUP BY category ORDER BY category")
```

次のように出ます。

```text
('drink', 4)
('food', 3)
('sweet', 3)
```

種類は3つあるので、結果は3行です。`drink` は4品、`food` と `sweet` は3品ずつです。`GROUP BY` で使った列（ここでは `category`）は、`SELECT` にも並べると、どのグループの数なのかが分かります。

集計関数は、いくつでも並べられます。`AS` で別名を付けると、結果が読みやすくなります（教材8 第3回「取り出す」）。

```python
show("""
SELECT category, COUNT(*) AS n, ROUND(AVG(price), 1) AS avg_price, MAX(price) AS max_price
FROM menu
GROUP BY category
ORDER BY category
""")
```

次のように出ます。

```text
('drink', 4, 420.0, 480)
('food', 3, 616.7, 800)
('sweet', 3, 366.7, 500)
```

種類ごとの品数、平均の値段、最も高い値段が出ました。`food` の平均は、`(600 + 800 + 450) / 3` の約 616.7 円です。

SQL の文の中の書く順番は、これまでの `SELECT`、`FROM`、`WHERE` のあと、`GROUP BY`、`ORDER BY`、`LIMIT` の順です。`WHERE` は、グループにまとめる**前**に行を絞ります。

```python
# 400 円以上の品だけを、種類ごとに数える
show("SELECT category, COUNT(*) FROM menu WHERE price >= 400 GROUP BY category ORDER BY category")
```

次のように出ます。

```text
('drink', 3)
('food', 3)
('sweet', 1)
```

400 円以上の `drink` は `coffee`、`juice`、`latte` の3品、`sweet` は `cake` の1品だけです。

`GROUP BY` の結果も、`ORDER BY` で並べ替えられます。集計関数に `AS` で付けた別名を、`ORDER BY` に書けます。

```python
show("SELECT category, SUM(price) AS total FROM menu GROUP BY category ORDER BY total DESC")
```

次のように出ます。

```text
('food', 1850)
('drink', 1680)
('sweet', 1100)
```

種類ごとの値段の合計を、大きい順に並べました。

`GROUP BY` を使うときは、`SELECT` に書く列に注意が必要です。`GROUP BY category` と書いたのに、`SELECT` に、グループにも集計関数にも入っていない列（たとえば `price`）を書くと、どうなるでしょうか。

```python
show("SELECT category, price FROM menu GROUP BY category ORDER BY category")
```

SQLite では、エラーにならず、次のように出ます。

```text
('drink', 400)
('food', 600)
('sweet', 500)
```

各グループの、どれか1行の `price` が出ています。どの行かは、決まっていると思ってはいけません（ほかのデータベースでは、エラーになることが多いです）。`GROUP BY` と一緒に書く列は、`GROUP BY` に使った列か、集計関数の中の列のどちらかにします。

### やってみよう

`SELECT category, COUNT(*) FROM menu GROUP BY category ORDER BY category` の `COUNT(*)` を `SUM(price)` に変えて動かし、「種類ごとの数」が「種類ごとの合計」に変わることを見ましょう。見たら、`COUNT(*)` に戻しましょう。

## HAVING でグループを絞り込む

「品数が4品以上の種類だけ」のように、**集計した結果**で絞りたいときは、`WHERE` ではなく `HAVING` を使います。

```python
show("SELECT category, COUNT(*) AS n FROM menu GROUP BY category HAVING COUNT(*) >= 4 ORDER BY category")
```

次のように出ます。

```text
('drink', 4)
```

`WHERE` と `HAVING` の違いは、いつ絞るかです。

| | いつ絞るか | 条件に書けるもの |
| --- | --- | --- |
| `WHERE` | グループにまとめる**前**（行ごと） | 列の値。集計関数は書けない |
| `HAVING` | グループにまとめた**後**（グループごと） | 集計した結果（`COUNT(*)`、`AVG(price)` など） |

たとえば「`WHERE COUNT(*) >= 4`」と書くと、エラーになります（行を絞る時点では、まだ数えていないからです）。次のコードで、わざとエラーを出して確かめます。

```python tags=["raises-exception"]
conn.execute("SELECT category, COUNT(*) FROM menu WHERE COUNT(*) >= 4 GROUP BY category")
```

`OperationalError: misuse of aggregate: COUNT()` のようなエラーが出ます（メッセージの細かい文面は、SQLite のバージョンで変わることがあります）。「集計関数の使い方が違う」と言っているのです。

`WHERE` と `HAVING` は、両方使えます。そのときは、まず `WHERE` で行を絞り、グループにまとめ、最後に `HAVING` で絞ります。

```python
# 500 円以下の品だけで、種類ごとの合計を出し、合計が 700 円以上の種類を残す
show("""
SELECT category, COUNT(*) AS n, SUM(price) AS total
FROM menu
WHERE price <= 500
GROUP BY category
HAVING SUM(price) >= 700
ORDER BY category
""")
```

次のように出ます。

```text
('drink', 4, 1680)
('sweet', 3, 1100)
```

`food` は、500円以下が `soup`（450円）の1品だけで、合計 450 円なので、`HAVING` で除かれました。

### やってみよう

`HAVING COUNT(*) >= 4` を `HAVING COUNT(*) >= 3` に変えて動かし、残る種類が増えることを見ましょう。見たら、`4` に戻しましょう。

## NULL の扱い

テーブルの値が「分からない」「そもそも無い」ときは、`NULL`（ヌル）という特別な値を入れます。`0` や空の文字列 `''` とは別のものです。Python では、`NULL` は `None` として出てきます。`quiz` の `score` は、テストを受けなかった人が `NULL` です。

まず、`NULL` の行を探してみます。

```python
show("SELECT * FROM quiz WHERE score = NULL")
show("SELECT * FROM quiz WHERE score IS NULL")
```

1つ目は「（該当する行なし）」、2つ目は次のように出ます。

```text
(3, 'Chie', 'A', None)
(5, 'Emi', 'B', None)
(8, 'Hana', 'C', None)
```

`NULL` かどうかを調べるには、`=` ではなく、`IS NULL` と書きます。`score = NULL` は、「値が無いものと等しいか」という問いが「分からない」になり、どの行も合わなくなります。逆に、`NULL` ではない行は `IS NOT NULL` で探せます。

次に、集計関数が `NULL` をどう扱うかを見ます。`COUNT(*)` と `COUNT(score)` を並べます。

```python
show("SELECT COUNT(*), COUNT(score), SUM(score), AVG(score), MIN(score), MAX(score) FROM quiz")
```

次のように出ます。

```text
(8, 5, 40, 8.0, 6, 10)
```

- `COUNT(*)` は、`NULL` があっても、**行の数**を数えます。8行なので `8` です
- `COUNT(score)` は、`score` が `NULL` ではない行だけを数えます。点数のある5人なので `5` です
- `SUM`、`AVG`、`MIN`、`MAX` も、`NULL` の行は**無視して**計算します。`SUM(score)` は5人の合計 40、`AVG(score)` は `40 / 5` の `8.0` です（`NULL` を `0` として8人で割った `5.0` ではありません）

つまり、`COUNT(*)` と `COUNT(列)` は、その列に `NULL` が無ければ同じ数になり、`NULL` があれば、`COUNT(列)` のほうが少なくなります。「テストを受けた人数」を知りたいなら `COUNT(score)`、「名簿の人数」を知りたいなら `COUNT(*)` です。

`NULL` を `0` として計算したいときは、`COALESCE(列, 0)`（列が `NULL` なら `0` に置き換える）を使います。

```python
show("SELECT AVG(score), AVG(COALESCE(score, 0)) FROM quiz")
```

次のように出ます。

```text
(8.0, 5.0)
```

受けなかった人を、0点として平均に入れるかどうかで、答えが変わりました。どちらが正しいかは、何を知りたいかで決まります。集計の前に、`NULL` があるかどうかと、あるときにどう扱いたいかを考えましょう。

「該当する行が1つも無いとき」に見た、`SUM` が `None` になる場合も、`COALESCE` で `0` にできます。

```python
show("SELECT SUM(price), COALESCE(SUM(price), 0) FROM menu WHERE category = 'none'")
```

`(None, 0)` と出ます。`SUM(price)` が `NULL` なので、`COALESCE` が `0` に置き換えました。

グループごとに集計しても、同じです。

```python
show("SELECT class, COUNT(*), COUNT(score), AVG(score) FROM quiz GROUP BY class ORDER BY class")
```

次のように出ます。

```text
('A', 3, 2, 7.0)
('B', 4, 3, 8.666666666666666)
('C', 1, 0, None)
```

クラス C は、1人だけで、その人が受けていないので、`COUNT(score)` は `0`、`AVG(score)` は `None` です。

### やってみよう

`SELECT COUNT(*), COUNT(score) FROM quiz` を動かし、`8` と `5` が出ることを確かめましょう。そのあと、`COUNT(score)` を `COUNT(class)` に変えて動かし、`class` には `NULL` が無いので `8` になることを見ましょう。見たら、`COUNT(score)` に戻しましょう。

## 重なりをなくして数える（COUNT(DISTINCT 列)）

教材8 第3回「取り出す」で、`DISTINCT` は、重なりをなくして取り出すものでした。数えるときは、`COUNT(DISTINCT 列)` と書きます。

```python
show("SELECT COUNT(class), COUNT(DISTINCT class) FROM quiz")
```

次のように出ます。

```text
(8, 3)
```

`COUNT(class)` は8行すべてを数え、`COUNT(DISTINCT class)` は、`A`、`B`、`C` の3種類を数えます。「クラスはいくつあるか」を知りたいときに使えます。

## 実例：1週間の売れ行きをまとめる

喫茶店の1週間の売れ行きを、集計してみます。表 `sales` の1行は、「何曜日に、どの品が、いくつ売れたか」の1件の記録です。

```python
conn.execute("""
CREATE TABLE sales (
    id INTEGER PRIMARY KEY,
    day TEXT,
    item TEXT,
    qty INTEGER
)
""")
sales_rows = [
    (1, "Mon", "coffee", 3), (2, "Mon", "cake", 1), (3, "Mon", "latte", 2),
    (4, "Tue", "coffee", 4), (5, "Tue", "tea", 2), (6, "Tue", "cookie", 3),
    (7, "Wed", "coffee", 2), (8, "Wed", "pasta", 1), (9, "Wed", "latte", 3), (10, "Wed", "cake", 2),
    (11, "Thu", "tea", 1), (12, "Thu", "coffee", 5),
]
conn.executemany("INSERT INTO sales VALUES (?, ?, ?, ?)", sales_rows)
conn.commit()

show("SELECT COUNT(*), SUM(qty) FROM sales")
```

`(12, 29)` と出ます。12件の記録で、合計29個が売れました。

まず、品ごとの売れた個数を、多い順に並べます。同じ個数のときは、品名の順にします。

```python
show("SELECT item, SUM(qty) AS total FROM sales GROUP BY item ORDER BY total DESC, item")
```

次のように出ます。

```text
('coffee', 14)
('latte', 5)
('cake', 3)
('cookie', 3)
('tea', 3)
('pasta', 1)
```

`coffee` が14個で、1位です。次に、曜日ごとの売れた個数を見て、最も売れた日を1つだけ取り出します（教材8 第3回「取り出す」の `LIMIT` です）。

```python
show("SELECT day, SUM(qty) AS total FROM sales GROUP BY day ORDER BY total DESC, day LIMIT 1")
```

`('Tue', 9)` と出ます。火曜日が9個で、最も売れました。

最後に、「売れた個数の合計が5個以上の品」だけを残します。集計した結果で絞るので、`HAVING` です。

```python
show("SELECT item, SUM(qty) AS total FROM sales GROUP BY item HAVING SUM(qty) >= 5 ORDER BY total DESC, item")
```

次のように出ます。

```text
('coffee', 14)
('latte', 5)
```

AI に、「曜日ごとの売れた個数を出したい」のように相談するときは、表の名前と列の名前、何をグループにして、何を合計するかを伝えると、`GROUP BY` の入った SQL が返ってきます。返ってきた SQL は、行数の少ない表で動かして、自分で数えた結果と合うか（特に `NULL` の行があるとき、`COUNT(*)` と `COUNT(列)` の使い分けが合っているか）を確かめましょう。

## 例題

この回の `conn`（`menu` と `quiz`）を使います。

### 問1（コードを少し変える）

次のコードは、`drink` の品数と、最も高い値段を出します。動かしたあと、下の空のセルで、`food` の品数と、最も**安い**値段を出すように変えてください（`(3, 450)` と出ます）。

```python
show("SELECT COUNT(*), MAX(price) FROM menu WHERE category = 'drink'")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。SELECT COUNT(*), MAX(price) FROM menu WHERE category = 'drink' で、drink の品数と最高値を出しています。food の品数と最安値にしたいです。答えは言わずに、変える場所のヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、種類ごとの、最も高い値段を出します。動かしたあと、下の空のセルで、種類ごとの、最も**安い**値段を出すように変えてください（`drink` が 350、`food` が 450、`sweet` が 250 です）。

```python
show("SELECT category, MAX(price) FROM menu GROUP BY category ORDER BY category")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。GROUP BY category で、種類ごとの MAX(price) を出しています。最安値に変えたいです。答えは言わずに、変える場所のヒントを 1 つだけください。」

### 問3（自分で書く）

`menu` で、種類ごとの平均の値段（小数第1位までに四捨五入し、`avg_price` という別名を付ける）を求め、平均が400円以上の種類だけを、平均の高い順に出してください。`('food', 616.7)`、`('drink', 420.0)` の2行が出ます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。種類ごとの平均の値段を出して、平均が 400 以上の種類だけを残したいです。答えは言わずに、WHERE と HAVING のどちらを使うかのヒントを 1 つだけください。」

### 問4（自分で書く）

`quiz` で、クラスごとに、テストを受けた人数（`score` が `NULL` ではない人）と、平均点（小数第1位までに四捨五入）を出してください。ただし、受けた人が2人以上のクラスだけにし、クラスの順に並べます。`('A', 2, 7.0)`、`('B', 3, 8.7)` の2行が出ます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。quiz の score には NULL があります。class ごとに、score がある人数と平均点を出したいです。答えは言わずに、COUNT(*) と COUNT(score) のどちらを使うかのヒントを 1 つだけください。」

## この回のポイント

- `COUNT`、`SUM`、`AVG`、`MIN`、`MAX` は、行をまとめて1つの値にする。`WHERE` で絞った行が集計の対象になる
- `GROUP BY` でグループごとに集計する。`SELECT` に書く列は、`GROUP BY` の列か、集計関数の中の列にする。集計した結果の絞り込みは `HAVING`、行の絞り込みは `WHERE`
- `NULL` は「値が無い」こと。探すときは `IS NULL`。`COUNT(*)` は行の数、`COUNT(列)` は `NULL` ではない行の数。`SUM`、`AVG`、`MIN`、`MAX` は `NULL` を無視する
- 書く順番は `SELECT`、`FROM`、`WHERE`、`GROUP BY`、`HAVING`、`ORDER BY`、`LIMIT`

## 解答

### 問1の解答

```python
show("SELECT COUNT(*), MIN(price) FROM menu WHERE category = 'food'")
```

`(3, 450)` と出ます。`'drink'` を `'food'` に、`MAX` を `MIN` に変えます。`food` は `sandwich`（600）、`pasta`（800）、`soup`（450）の3品です。

### 問2の解答

```python
show("SELECT category, MIN(price) FROM menu GROUP BY category ORDER BY category")
```

次のように出ます。

```text
('drink', 350)
('food', 450)
('sweet', 250)
```

`MAX` を `MIN` に変えるだけです。

### 問3の解答

```python
show("""
SELECT category, ROUND(AVG(price), 1) AS avg_price
FROM menu
GROUP BY category
HAVING AVG(price) >= 400
ORDER BY avg_price DESC
""")
```

次のように出ます。

```text
('food', 616.7)
('drink', 420.0)
```

平均は、集計した結果なので、`WHERE` ではなく `HAVING` で絞ります。`sweet` の平均は約366.7円なので、除かれます。`HAVING` には、`ROUND` をしていない `AVG(price)` を書いています。`ORDER BY` には、別名 `avg_price` を使えます。

### 問4の解答

```python
show("""
SELECT class, COUNT(score) AS taken, ROUND(AVG(score), 1) AS avg_score
FROM quiz
GROUP BY class
HAVING COUNT(score) >= 2
ORDER BY class
""")
```

次のように出ます。

```text
('A', 2, 7.0)
('B', 3, 8.7)
```

受けた人数は、`NULL` を数えない `COUNT(score)` で求めます（`COUNT(*)` だと、受けなかった人も入ってしまいます）。クラス C は、受けた人が0人なので、`HAVING COUNT(score) >= 2` で除かれます。クラス B の平均は、`(10 + 7 + 9) / 3` の約8.67を、小数第1位に四捨五入した8.7です。

次の回：第5回「表をつなぐ」
