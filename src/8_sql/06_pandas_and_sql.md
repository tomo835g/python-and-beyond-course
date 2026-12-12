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

# 教材8「データベースと SQL」第6回　pandas と SQL を行き来する

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/8_sql/06_pandas_and_sql.ipynb)

作者：Tomohiko KONNO ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- `pd.read_sql_query` で、SQL の結果を pandas の表（DataFrame）として受け取れる
- `DataFrame.to_sql` で、pandas の表をデータベースに書き込め、`if_exists` の3つの値の違いを説明できる
- 同じ集計を SQL と pandas の両方で書き、結果が一致するか確かめられる。どちらを使うかの目安を言える

## 先に済ませておく回

- 教材1 第1部 第2回「分からないときは AI に聞く」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第11回「pandas」
- 教材8 第1回「この教材での AI の使い方」
- 教材8 第2回「データベースとは」
- 教材8 第3回「取り出す」
- 教材8 第4回「集計」
- 教材8 第5回「表をつなぐ」

## 2つの道具を行き来する

教材8 第3回「取り出す」から第5回「表をつなぐ」までは、SQL で、データベースから行を取り出し、集計し、表をつなぎました。一方、教材1 第1部 第11回「pandas」では、pandas の `DataFrame`（行と列でできた表）で、同じようなことをしました。

実際の仕事では、**どちらか一方だけを使うことは、あまりありません**。データはデータベースに入っていて、そこから必要な分だけを SQL で取り出し、細かい加工やグラフは pandas で行い、結果をまたデータベースに戻す、という流れがよくあります。この回では、2つの道具の間を行き来する方法と、使い分けの目安を扱います。

この回は1本で完結させるため、教材8 第5回「表をつなぐ」と同じ喫茶店のメニュー `menu`（10行）と、注文の表 `orders`（8行）を作ります。データベースは、メモリの上だけに作る `:memory:` なので、ファイルは残りません。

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
```

次のように出ます。

```text
menu の件数： 10 ／ orders の件数： 8
```

`show` は、教材8 第3回「取り出す」と同じ、結果を見るための関数です。この回では、結果を pandas の表で受け取るので、あまり使いません。

## read_sql_query：SQL の結果を DataFrame で受け取る

`pd.read_sql_query(SQL の文, 接続)` は、SQL を実行して、結果をそのまま `DataFrame` にして返します。教材8 第3回「取り出す」では、行は `fetchall()` でタプルとして、列の名前は `cursor.description` から、別々に取り出しました。`read_sql_query` は、その両方を1つの表にまとめて返してくれます。

```python
menu_df = pd.read_sql_query("SELECT * FROM menu", conn)
print(menu_df)
print(menu_df.dtypes)
```

次のように出ます。

```text
   id      name category  price
0   1    coffee    drink    400
1   2       tea    drink    350
2   3      cake    sweet    500
3   4     juice    drink    450
4   5    cookie    sweet    250
5   6  sandwich     food    600
6   7     pasta     food    800
7   8   pudding    sweet    350
8   9      soup     food    450
9  10     latte    drink    480
id          int64
name          str
category      str
price       int64
dtype: object
```

列の名前は、SQL の列の名前（別名を付けていれば別名）が、そのまま使われます。`dtypes` は、各列の型です。`INTEGER` の列は `int64`（整数）になります。文字の列は、お使いの pandas のバージョンによって、`str` と出たり `object` と出たりしますが、どちらも文字の列です。

教材8 第3回「取り出す」で習った、`?` を使って値を渡す書き方は、`params=` に渡します。

```python
drink_df = pd.read_sql_query(
    "SELECT name, price FROM menu WHERE category = ? AND price >= ?",
    conn,
    params=("drink", 400),
)
print(drink_df)
```

次のように出ます。

```text
     name  price
0  coffee    400
1   juice    450
2   latte    480
```

飲み物のうち、値段が400円以上の3品が、`DataFrame` として返ってきました。値を SQL の文に直接書き込まず、`?` と `params=` を使うのは、教材8 第3回「取り出す」と同じ理由です（値の中に引用符などが入っていても、壊れないため）。

結果は `DataFrame` なので、教材1 第1部 第11回「pandas」の道具が、そのまま使えます。

```python
print(drink_df["price"].mean())
print(drink_df.sort_values("price", ascending=False).head(2))
```

次のように出ます。

```text
443.3333333333333
    name  price
2  latte    480
1  juice    450
```

### 相手のいない行は NaN になる

教材8 第5回「表をつなぐ」で見た `LEFT JOIN` の結果には、相手のいない行の `NULL` が入りました。pandas に受け取ると、数の列の `NULL` は `NaN`（数値ではない、という意味の、欠けた値の印）になります（文字の列では、pandas のバージョンによって `NaN` と出たり `None` と出たりします）。

```python
join_df = pd.read_sql_query("""
SELECT m.name, m.price, o.qty
FROM menu AS m
LEFT JOIN orders AS o ON o.menu_id = m.id
ORDER BY m.id, o.id
""", conn)
print(join_df)
print(join_df.dtypes)
```

次のように出ます。

```text
        name  price  qty
0     coffee    400  3.0
1     coffee    400  2.0
2     coffee    400  1.0
3        tea    350  2.0
4        tea    350  4.0
5       cake    500  1.0
6      juice    450  1.0
7     cookie    250  NaN
8   sandwich    600  2.0
9      pasta    800  NaN
10   pudding    350  NaN
11      soup    450  NaN
12     latte    480  NaN
name         str
price      int64
qty      float64
dtype: object
```

`qty` は、もともと整数でしたが、`NaN` を入れるために、小数の型（`float64`）になり、`3` が `3.0` と出ています。SQL の結果を pandas に渡すと、`NULL` のある整数の列は小数になる、と覚えておくと、びっくりしません。

### やってみよう

`category = ?` に渡している `"drink"` を `"sweet"` に変えて、`drink_df` を作るセルを動かし、結果が変わることを見ましょう。見たら、`"drink"` に戻しましょう。

## to_sql：DataFrame をデータベースに書き込む

逆向きは、`DataFrame.to_sql(表の名前, 接続)` です。`DataFrame` の中身を、データベースの新しい表として書き込みます。

```python
menu_df.to_sql("menu_copy", conn, index=False)
print(pd.read_sql_query("SELECT COUNT(*) AS n FROM menu_copy", conn))
```

次のように出ます。

```text
    n
0  10
```

`menu_copy` という表ができ、10行が入りました。`index=False` は、`DataFrame` の行の番号（先頭の `0, 1, 2, ...`）を、列として書き込まない、という指定です。付けないと、`index` という余分な列が増えます。

では、同じ表の名前に、もう一度書き込むとどうなるでしょうか。ここに `if_exists`（すでにあったとき、という意味）が関わります。

```python tags=["raises-exception"]
menu_df.to_sql("menu_copy", conn, index=False)
```

`ValueError: Table 'menu_copy' already exists.`（`menu_copy` という表は、すでにあります）というエラーが出ます。`if_exists` を書かなかったときの初期値は `"fail"` で、**すでに同じ名前の表があれば、何もせずにエラーにする**、という意味です。うっかり上書きしないための安全な初期値です。

`if_exists` の値で、よく使うのは次の3つです（新しい版の pandas には、表は残したまま中の行を全部消してから書き込む `"delete_rows"` もあります）。

- `"fail"`：エラーにする（初期値）
- `"replace"`：古い表を**捨てて**、新しく作り直す
- `"append"`：古い表の**後ろに、行を足す**

```python
# append：後ろに足す。10行 + 10行 = 20行になる
menu_df.to_sql("menu_copy", conn, index=False, if_exists="append")
print(pd.read_sql_query("SELECT COUNT(*) AS n FROM menu_copy", conn))

# replace：表を作り直す。先頭の3行だけを書くと、3行になる
menu_df.head(3).to_sql("menu_copy", conn, index=False, if_exists="replace")
print(pd.read_sql_query("SELECT COUNT(*) AS n FROM menu_copy", conn))
```

次のように出ます。

```text
    n
0  20
   n
0  3
```

注意が2つあります。

- `"append"` は、同じセルをもう一度動かすたびに、同じ行が**もう一度足されます**。気づかないうちに、行が重複して増えていきます
- `"replace"` は、古い表の中身を、**確認なしで捨てます**。違う表の名前を書き間違えて、大事な表を捨てないよう、表の名前をよく見てから動かします

もうひとつ。`to_sql` が作る表は、`PRIMARY KEY` や `FOREIGN KEY`（教材8 第5回「表をつなぐ」）などの制約を、持ちません。列の名前と型だけが、`DataFrame` から推測して作られます。

```python
print(conn.execute("SELECT sql FROM sqlite_master WHERE name = 'menu_copy'").fetchone()[0])
```

次のように出ます。

```text
CREATE TABLE "menu_copy" (
"id" INTEGER,
  "name" TEXT,
  "category" TEXT,
  "price" INTEGER
)
```

`id` は、ただの `INTEGER` の列で、主キーになっていません。制約まで付けた表を作りたいときは、先に `CREATE TABLE` で自分で作っておき、`if_exists="append"` で行を足す、という方法があります。

手元の Excel や CSV のファイルも、`pd.read_excel` や `pd.read_csv` で `DataFrame` にすれば、同じ `to_sql` でデータベースに入れられます。Excel のファイルの読み方は、教材16「仕事を自動にする」第4回「Excel を読む」で扱う予定です（準備中です）。

### やってみよう

`menu_df.head(3).to_sql("menu_copy", conn, index=False, if_exists="replace")` の `head(3)` を `head(5)` に変えて動かし、`menu_copy` の行数が5行になることを、`SELECT COUNT(*)` で見ましょう。見たら、`head(3)` に戻して、もう一度動かしましょう。

## 同じ集計を、SQL と pandas で書く

SQL でも pandas でも、同じ集計ができます。**書き方が違っても、結果が同じになる**ことを、実際に確かめてみましょう。題材は、教材8 第5回「表をつなぐ」でやった、種類ごとの売上（値段 × 個数の合計）です。まず、SQL で書きます。

```python
sql_result = pd.read_sql_query("""
SELECT m.category, SUM(o.qty * m.price) AS sales
FROM orders AS o
INNER JOIN menu AS m ON o.menu_id = m.id
GROUP BY m.category
ORDER BY sales DESC
""", conn)
print(sql_result)
```

次のように出ます。

```text
  category  sales
0    drink   4950
1     food   1200
2    sweet    500
```

次に、同じ集計を pandas で書きます。まず、2つの表を、それぞれ `DataFrame` として取り出します。

```python
orders_df = pd.read_sql_query("SELECT * FROM orders", conn)
menu_df = pd.read_sql_query("SELECT * FROM menu", conn)

# 表をつなぐ。orders の menu_id と、menu の id が等しい行どうしを、つなぐ
merged = orders_df.merge(menu_df, left_on="menu_id", right_on="id")
print(merged.columns.tolist())
```

次のように出ます。

```text
['id_x', 'menu_id', 'qty', 'id_y', 'name', 'category', 'price']
```

`merge` は、pandas で表をつなぐ道具で、SQL の `INNER JOIN ... ON` にあたります。`left_on` が左の表（`orders_df`）の列、`right_on` が右の表（`menu_df`）の列です。両方の表に `id` という列があったので、`id_x`（左の表の）、`id_y`（右の表の）と、名前が変わっています（SQL で、`id` があいまいだと怒られたのと、同じ問題です）。

続けて、売上の列を作り、種類ごとに足し合わせます。

```python
merged["sales"] = merged["qty"] * merged["price"]

pandas_result = (
    merged.groupby("category", as_index=False)["sales"].sum()
    .sort_values("sales", ascending=False)
    .reset_index(drop=True)
)
print(pandas_result)
```

次のように出ます。

```text
  category  sales
0    drink   4950
1     food   1200
2    sweet    500
```

`groupby("category")` は、SQL の `GROUP BY category` にあたり、`["sales"].sum()` は `SUM(sales)` にあたります。`sort_values` は `ORDER BY`、`reset_index(drop=True)` は、並べ替えで乱れた行の番号を、`0` から振り直す、という意味です。

見た目は同じですが、**一致しているかどうかは、人の目に頼らず、コードで確かめましょう**。2つの `DataFrame` が、中身も型も同じかどうかは、`equals` で分かります。

```python
print(sql_result.equals(pandas_result))
```

`True` と出ます。2つの結果は一致しました。

一致しないときは、よくある理由が3つあります。

- **行の順番が違う**：SQL は `ORDER BY` を書かないと、順番が決まりません。同じ値が並ぶときは、`ORDER BY sales DESC, category` のように、決め手になる列を足します
- **型が違う**：整数と小数、`3` と `3.0` などです。`equals` は型も見ます
- **小数の誤差**：平均などの小数は、ごくわずかにずれることがあります。そのときは、両方を同じ桁に丸めてから（SQL なら `ROUND`、pandas なら `round`）比べます

平均でも確かめてみましょう。

```python
sql_avg = pd.read_sql_query("""
SELECT category, AVG(price) AS avg_price
FROM menu
GROUP BY category
ORDER BY category
""", conn)

pandas_avg = (
    menu_df.groupby("category", as_index=False)["price"].mean()
    .rename(columns={"price": "avg_price"})
    .sort_values("category")
    .reset_index(drop=True)
)
print(sql_avg)
print(sql_avg.equals(pandas_avg))
```

次のように出ます。

```text
  category   avg_price
0    drink  420.000000
1     food  616.666667
2    sweet  366.666667
True
```

`True` です。`mean()` は `AVG` にあたり、`rename` は、列の名前を、SQL の別名（`AS avg_price`）と同じにするために付けています。

### やってみよう

`sql_result.equals(pandas_result)` の前に、`pandas_result = pandas_result.sort_values("sales")` を足して、並びを逆にしてから動かし、`False` になることを見ましょう。同じ内容でも、行の順番が違えば、`equals` は `False` を返します。見たら、足した行を消しましょう。

## どちらを使うか：目安

2つの道具は、できることが重なっていますが、得意なことが違います。

| 場面 | 向いている道具 | 理由 |
| --- | --- | --- |
| データが大きく、一部だけ必要 | SQL | データベースの中で絞り込んでから取り出すと、受け取る量が少なくて済む |
| 表をつなぐ、集計する | どちらでもよい | この回で見たとおり、同じ結果になる。慣れているほうでよい |
| 計算の途中の結果を、何度も見直したい | pandas | `DataFrame` に入れておくと、列を足したり、並べ替えたりを、気軽に試せる |
| グラフを描く、統計を出す、機械学習に渡す | pandas | 教材1 第1部 第12回「グラフ」などの道具は、`DataFrame` を前提にしている |
| 結果を保存し、他の人や他のプログラムと共有する | SQL（データベースに書く） | 1か所にまとまり、誰が見ても同じ内容になる |

迷ったときの目安は、次の2つです。

- **データベースの中にあるものを、取り出す・絞る・集計するまでは SQL、その先の加工は pandas**。まず SQL で必要な分だけに絞り、`read_sql_query` で受け取る、という順が基本です
- **データの量が、パソコンのメモリに余裕で入る小さなものなら、どちらでもよい**。一度に `SELECT *` で全部受け取る書き方は、大きなデータだと動かなくなることがあるので、大きなデータで試す前に、行数を `SELECT COUNT(*)` で調べるのが安全です

これは目安で、決まりではありません。会社や研究室のやり方があるときは、それに合わせます。

## 実例：集計を pandas で加工して、データベースに戻す

種類ごとの売上に、**全体に占める割合（%）**を足して、データベースに保存します。割り算や丸めは、SQL でも書けますが、ここでは pandas で書きます。

```python
summary = pandas_result.copy()
summary["share_pct"] = (summary["sales"] / summary["sales"].sum() * 100).round(1)
print(summary)
```

次のように出ます。

```text
  category  sales  share_pct
0    drink   4950       74.4
1     food   1200       18.0
2    sweet    500        7.5
```

全体の売上は 4950 + 1200 + 500 = 6650円で、`drink` はその 74.4% です。これを `sales_summary` という表としてデータベースに書き込み、SQL で読み返します。

```python
summary.to_sql("sales_summary", conn, index=False, if_exists="replace")
show("SELECT category, share_pct FROM sales_summary WHERE share_pct >= 10 ORDER BY share_pct DESC")
```

次のように出ます。

```text
('drink', 74.4)
('food', 18.0)
```

割合が10%以上の種類だけが、SQL で取り出せました。ここでは `if_exists="replace"` を使っています。**集計の結果は、元のデータから、いつでも作り直せる**ので、動かすたびに、前の結果を捨てて作り直す（`replace`）ほうが、行が重複して増える心配がありません。

AI に、「SQL で取り出した結果を pandas で加工して、データベースに戻したい」のように相談するときは、**データベースの種類（SQLite）、元の表の列の名前、pandas で何を足したいか、戻す先の表の名前**を伝えます。返ってきたコードは、①`if_exists` が何になっているか（`replace` が、大事な表を捨てないか）、②`index=False` が付いているか、③SQL と pandas の結果が `equals` で一致するか、を、自分で確かめてから使いましょう。

## 例題

この回の `conn`、`menu_df`、`orders_df`、`pd` を使います。

### 問1（コードを少し変える）

次のコードは、`menu` から、種類が `drink` で値段が400円以上の品を、`DataFrame` で出します。動かしたあと、下の空のセルで、種類が `sweet` で値段が300円以上の品を出すように変えてください（`cake` と `pudding` の2行が出ます）。

```python
pd.read_sql_query(
    "SELECT name, price FROM menu WHERE category = ? AND price >= ?",
    conn,
    params=("drink", 400),
)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。pd.read_sql_query に params=(\"drink\", 400) を渡して、category と price で絞り込んでいます。sweet の300円以上に変えたいです。答えは言わずに、変える場所のヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、値段が450円以上の品を、`pricey` という表に書き込み、行数を出します。`if_exists="append"` なので、このセルを2回動かすと、行数が `6` から `12` に増えます。動かしたあと、下の空のセルで、何回動かしても行数が `6` のままになるように変えてください。

```python
pricey_df = pd.read_sql_query("SELECT * FROM menu WHERE price >= 450", conn)
pricey_df.to_sql("pricey", conn, index=False, if_exists="append")
print(pd.read_sql_query("SELECT COUNT(*) AS n FROM pricey", conn))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「pandas の to_sql で、同じセルを何回動かしても、表の行数が増えないようにしたいです。if_exists の値をどう変えればよいか、答えは言わずに、ヒントを 1 つだけください。」

### 問3（自分で書く）

`menu` から、種類ごとの品数を、SQL（`read_sql_query`）と pandas（`menu_df` の `groupby`）の両方で出し、`equals` で一致するか確かめてください。列の名前は、どちらも `category` と `n` にします。`True` と出ます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「pandas の初心者です。DataFrame を category ごとに groupby して品数を数え、列の名前を n にしたいです。SQL の COUNT(*) AS n と equals で比べるために、並びもそろえたいです。答えは言わずに、ヒントを 1 つだけください。」

### 問4（自分で書く）

`orders_df` と `menu_df` を `merge` でつなぎ、品ごとの注文の個数の合計を求め、`qty` の多い順（同じ個数なら品名の順）に、`name` と `qty` を出してください。`coffee` 6、`tea` 6、`sandwich` 2、`cake` 1、`juice` 1 の5行が出ます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「pandas の初心者です。orders_df の menu_id と menu_df の id で merge して、name ごとに qty の合計を出し、qty の多い順、同じなら name の順に並べたいです。答えは言わずに、使う関数の名前だけヒントとして教えてください。」

## この回のポイント

- `pd.read_sql_query(SQL, conn, params=...)` で、SQL の結果を `DataFrame` で受け取れる。数の列の `NULL` は `NaN` になり、`NULL` のある整数の列は小数の型になる
- `to_sql(表の名前, conn, index=False, if_exists=...)` で書き込む。初期値の `"fail"` は同名の表があればエラー、`"replace"` は古い表を捨てて作り直し、`"append"` は実行のたびに行が足される。制約は付かない
- 同じ集計を SQL と pandas で書き、`equals` で一致を確かめる。ずれるときは、行の順番、型、小数の誤差を疑う
- データベースから取り出す・絞る・集計するまでは SQL、その先の加工やグラフは pandas、が基本の目安

## 解答

### 問1の解答

```python
pd.read_sql_query(
    "SELECT name, price FROM menu WHERE category = ? AND price >= ?",
    conn,
    params=("sweet", 300),
)
```

次のように出ます。

```text
      name  price
0     cake    500
1  pudding    350
```

`params` の値を、`("sweet", 300)` に変えるだけです。SQL の文のほうは変えません。`cookie`（250円）は、300円未満なので出ません。

### 問2の解答

```python
pricey_df = pd.read_sql_query("SELECT * FROM menu WHERE price >= 450", conn)
pricey_df.to_sql("pricey", conn, index=False, if_exists="replace")
print(pd.read_sql_query("SELECT COUNT(*) AS n FROM pricey", conn))
```

次のように出ます。

```text
   n
0  6
```

`if_exists="append"` を `"replace"` に変えます。`replace` は、毎回、古い表を捨てて作り直すので、何回動かしても、6行のままです（450円以上は `cake`、`juice`、`sandwich`、`pasta`、`soup`、`latte` の6品）。ただし、`replace` は、同じ名前の表の中身を、確認なしで捨てます。ここで使っているのは、元の `menu` からいつでも作り直せる表なので、問題ありません。

### 問3の解答

```python
sql_count = pd.read_sql_query("""
SELECT category, COUNT(*) AS n
FROM menu
GROUP BY category
ORDER BY category
""", conn)

pandas_count = (
    menu_df.groupby("category", as_index=False)
    .size()
    .rename(columns={"size": "n"})
    .sort_values("category")
    .reset_index(drop=True)
)
print(sql_count)
print(sql_count.equals(pandas_count))
```

次のように出ます。

```text
  category  n
0    drink  4
1     food  3
2    sweet  3
True
```

`groupby(...).size()` は、グループごとの行数を数え、SQL の `COUNT(*)` にあたります。`as_index=False` を付けると、`category` が普通の列として残り、数えた結果は `size` という名前の列に入るので、`rename` で `n` に直します。`ORDER BY category` と `sort_values("category")` で並びをそろえるのも、一致させるための大事な点です。

### 問4の解答

```python
merged = orders_df.merge(menu_df, left_on="menu_id", right_on="id")
result = (
    merged.groupby("name", as_index=False)["qty"].sum()
    .sort_values(["qty", "name"], ascending=[False, True])
    .reset_index(drop=True)
)
print(result)
```

次のように出ます。

```text
       name  qty
0    coffee    6
1       tea    6
2  sandwich    2
3      cake    1
4     juice    1
```

`merge` で表をつなぎ、`name` ごとに `qty` を足します。`sort_values` に、列の名前のリストと `ascending=[False, True]` を渡すと、`qty` は大きい順、`name` は ABC 順に並びます。どちらも6個の `coffee` と `tea` は、品名の順です。

次の回：第7回「データを足す・直す・消す」（準備中です。第7〜9回を読まなくても、第10回「通してやってみる」に進めます）
