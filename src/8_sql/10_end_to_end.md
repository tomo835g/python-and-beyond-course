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

# 教材8「データベースと SQL」第10回　通してやってみる

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/8_sql/10_end_to_end.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 1つの課題を、テーブルを作る、取り出す、集計する、つなぐ、pandas で加工する、の順に通して解ける
- 結果を、数え直しや pandas との照らし合わせで確かめる癖を、課題の流れの中で使える
- AI の書いた SQL を、動かして終わりにせず、確かめてから使える

## 先に済ませておく回

- 教材1 第1部 第2回「分からないときは AI に聞く」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材8 第1回「この教材での AI の使い方」
- 教材8 第2回「データベースとは」
- 教材8 第3回「取り出す」
- 教材8 第4回「集計」
- 教材8 第5回「表をつなぐ」
- 教材8 第6回「pandas と SQL を行き来する」

## 課題：学園祭の3つの模擬店の売上を調べる

この回は、新しい道具は、ほとんど出てきません。教材8 第2回「データベースとは」から第6回「pandas と SQL を行き来する」までで習ったことを、**1つの課題で通して使います**。仕事や研究で SQL を使うときも、道具を1つずつ使うのではなく、このように、順に組み合わせます。第7回「データを足す・直す・消す」、第8回「問い合わせを組み立てる（サブクエリと WITH）」、第9回「表の分け方と、速く探す仕組み」の道具は、ほとんど使わず、出てきたところで説明するので、読んでいなくても進められます。

課題は、次のとおりです。

> 学園祭で、3つの模擬店（`noodle`、`crepe`、`drink`）が、3日間、品を売りました。売上の記録から、次の3つを調べ、結果をデータベースに保存してください。
>
> 1. 店ごとの売上（円）と、売れた個数
> 2. 1つも売れなかった品
> 3. 日ごとの、店ごとの売上の動き

流れは、次のとおりです。

1. テーブルを作る（教材8 第2回、第5回）
2. データを入れ、件数を確かめる（教材8 第6回、第1回）
3. 問い1：店ごとの売上（教材8 第4回、第5回）
4. 問い2：1つも売れなかった品（教材8 第5回）
5. 問い3：日ごとの売上を、pandas で加工してグラフにする（教材8 第6回）
6. 結果をデータベースに保存する（教材8 第6回）
7. AI が書いた SQL を確かめる（教材8 第1回）

この回は1本で完結させるため、データは、この回の中で作ります。乱数の種を固定してあるので、何度動かしても同じ結果になります。データベースは、メモリの上だけに作る `:memory:` なので、ファイルは残りません。

## テーブルを作る

模擬店のデータは、3つの表に分けます。同じ情報を何度も書かずに、表と表を、番号（外部キー）でつなぐ、という考え方は、教材8 第5回「表をつなぐ」で習いました。

- `stalls`：模擬店（店の番号 `id`、店の名前 `name`）
- `items`：品（品の番号 `id`、どの店の品か `stall_id`、品名 `name`、値段 `price`）
- `sales`：売れた記録（記録の番号 `id`、日 `day`、品の番号 `item_id`、個数 `qty`）。1行が、1回の販売

`items.stall_id` は `stalls.id` を、`sales.item_id` は `items.id` を指す外部キーです。教材8 第5回「表をつなぐ」で習ったとおり、`FOREIGN KEY` を付け、`PRAGMA foreign_keys = ON` で確認を有効にします。

```python
import sqlite3
import numpy as np
import pandas as pd

conn = sqlite3.connect(":memory:")
conn.execute("PRAGMA foreign_keys = ON")   # 外部キーの確認を有効にする（接続ごとに必要）

conn.execute("""
CREATE TABLE stalls (
    id INTEGER PRIMARY KEY,
    name TEXT
)
""")
conn.execute("""
CREATE TABLE items (
    id INTEGER PRIMARY KEY,
    stall_id INTEGER,
    name TEXT,
    price INTEGER,
    FOREIGN KEY (stall_id) REFERENCES stalls (id)
)
""")
conn.execute("""
CREATE TABLE sales (
    id INTEGER PRIMARY KEY,
    day TEXT,
    item_id INTEGER,
    qty INTEGER,
    FOREIGN KEY (item_id) REFERENCES items (id)
)
""")
print([row[0] for row in conn.execute("SELECT name FROM sqlite_master WHERE type = 'table' ORDER BY name")])
```

次のように出ます。

```text
['items', 'sales', 'stalls']
```

3つの表ができました。まだ行は入っていません。

## データを入れて、件数を確かめる

行は、pandas の表（`DataFrame`）で作り、`to_sql` で入れます。`to_sql` の `if_exists="replace"` だと、せっかく作った `PRIMARY KEY` や `FOREIGN KEY` が付いた表が捨てられ、制約の無い表に変わってしまうので、教材8 第6回「pandas と SQL を行き来する」で習ったとおり、`if_exists="append"` で、すでにある表に行を足します。

`sales` は、乱数で作った疑似データです。品の番号は、12品のうち 2 品（`takoyaki` と `cheese`）を、わざと入れずに作ってあります。問い2で、これを見つけます。

```python
stalls_df = pd.DataFrame({"id": [1, 2, 3], "name": ["noodle", "crepe", "drink"]})

items_df = pd.DataFrame({
    "id": list(range(1, 13)),
    "stall_id": [1, 1, 1, 1, 2, 2, 2, 2, 3, 3, 3, 3],
    "name": ["yakisoba", "udon", "ramen", "takoyaki",
             "choco", "banana", "strawberry", "cheese",
             "coffee", "tea", "soda", "juice"],
    "price": [400, 350, 500, 300, 450, 400, 500, 350, 200, 150, 180, 250],
})

rng = np.random.default_rng(0)             # 乱数の種を固定する
sold_item_ids = [1, 2, 3, 5, 6, 7, 9, 10, 11, 12]   # 4 と 8（takoyaki, cheese）は入れない
n = 60
sales_df = pd.DataFrame({
    "day": rng.choice(["day1", "day2", "day3"], size=n),   # choice は、並びの中から、でたらめに選ぶ
    "item_id": rng.choice(sold_item_ids, size=n),
    "qty": rng.integers(1, 5, size=n),     # 1 回の販売で、1〜4 個
})
# 日の順に並べて（kind="stable" は、同じ日の中の順番を崩さない指定）、
# 記録の番号 id を、先頭（0 番目）の列として 1 から振る
sales_df = sales_df.sort_values("day", kind="stable").reset_index(drop=True)
sales_df.insert(0, "id", np.arange(1, n + 1))

stalls_df.to_sql("stalls", conn, index=False, if_exists="append")
items_df.to_sql("items", conn, index=False, if_exists="append")
sales_df.to_sql("sales", conn, index=False, if_exists="append")

print(sales_df.head())
```

次のように出ます。

```text
   id   day  item_id  qty
0   1  day1        5    1
1   2  day1       11    4
2   3  day1        2    1
3   4  day1        7    3
4   5  day1       10    3
```

入れたあとは、**件数を自分で確かめます**。教材8 第1回「この教材での AI の使い方」で、結果を、自分で数えて確かめる、と習いました。入れたつもりで、入っていなかった、という事故を、早めに見つけるためです。

```python
counts = pd.read_sql_query("""
SELECT (SELECT COUNT(*) FROM stalls) AS stalls,
       (SELECT COUNT(*) FROM items)  AS items,
       (SELECT COUNT(*) FROM sales)  AS sales
""", conn)
print(counts)
print("pandas 側の行数：", len(stalls_df), len(items_df), len(sales_df))
```

次のように出ます。

```text
   stalls  items  sales
0       3     12     60
pandas 側の行数： 3 12 60
```

上の SQL は、`SELECT` の中に、かっこで囲んだ別の `SELECT` を3つ並べて、3つの表の件数を1行にまとめています（かっこの中の `SELECT` は、サブクエリと呼びます。教材8 第8回「問い合わせを組み立てる（サブクエリと WITH）」で扱います）。

SQL で数えた件数と、pandas の行数が、どちらも `3`、`12`、`60` で一致しました。

最後に、外部キーが働いているかも確かめます。`items` に無い品の番号 `99` の販売を入れようとすると、教材8 第5回「表をつなぐ」で見たとおり、エラーで止まります。

```python tags=["raises-exception"]
conn.execute("INSERT INTO sales VALUES (61, 'day3', 99, 1)")   # 99 は items に無い
```

`sqlite3.IntegrityError: FOREIGN KEY constraint failed` というエラーが出て、行は入りません。

### やってみよう

上のセルの `99` を、`items` にある `1` に変えると、エラーなく入ります。入れてみて、`SELECT COUNT(*) FROM sales` が `61` になることを確かめましょう。確かめたら、入れた行を `conn.execute("DELETE FROM sales WHERE id = 61")` で消して、`60` に戻しましょう。

## 問い1：店ごとの売上

店ごとの、売上（値段 × 個数の合計）と、売れた個数の合計を出します。売上は `sales` と `items`（値段）、店の名前は `stalls` にあるので、**3つの表をつなぎます**。つなぐときは、教材8 第5回「表をつなぐ」で習ったとおり、`INNER JOIN` を重ね、`ON` で、外部キーと主キーを結びます。

```python
sql_stall = pd.read_sql_query("""
SELECT st.name AS stall,
       SUM(s.qty * i.price) AS sales_yen,
       SUM(s.qty) AS total_qty
FROM sales AS s
INNER JOIN items AS i ON s.item_id = i.id
INNER JOIN stalls AS st ON i.stall_id = st.id
GROUP BY st.id
ORDER BY sales_yen DESC
""", conn)
print(sql_stall)
```

次のように出ます。

```text
    stall  sales_yen  total_qty
0   crepe      24550         54
1  noodle      14800         34
2   drink      11920         69
```

売上は `crepe` が一番多く、一方、売れた個数は `drink` が一番多くなりました。値段の安い飲み物は、たくさん売れても、売上に直すと小さい、ということが分かります。

この結果は、**そのまま信じず、別の方法でも確かめます**。教材8 第6回「pandas と SQL を行き来する」のとおり、同じ集計を pandas で書き、`equals` で比べます。

```python
# 3つの表を、pandas で取り出す。列の名前がぶつからないよう、先に付け替える
items_pd = pd.read_sql_query("SELECT id AS item_id, stall_id, name AS item_name, price FROM items", conn)
stalls_pd = pd.read_sql_query("SELECT id AS stall_id, name AS stall FROM stalls", conn)
sales_pd = pd.read_sql_query("SELECT * FROM sales", conn)

merged = sales_pd.merge(items_pd, on="item_id").merge(stalls_pd, on="stall_id")
merged["sales_yen"] = merged["qty"] * merged["price"]

pandas_stall = (
    merged.groupby("stall", as_index=False)
    .agg(sales_yen=("sales_yen", "sum"), total_qty=("qty", "sum"))
    .sort_values("sales_yen", ascending=False)
    .reset_index(drop=True)
)
print(sql_stall.equals(pandas_stall))
```

`True` と出ます。SQL と pandas の結果が一致したので、集計は、正しく書けていそうです。`merge(..., on="item_id")` は、両方の表にある列の名前 `item_id` で、表をつなぐ書き方です（教材8 第6回では、左右で列の名前が違うので `left_on` と `right_on` を使いました。名前が同じときは `on` だけで済みます）。`agg(列の名前=(元の列, 集計の仕方))` は、1回の `groupby` で、いくつかの集計を、名前を付けて出す書き方です。

全体の売上は、`24550 + 14800 + 11920 = 51270` 円です。これを、もう1つの方法で確かめます。つながずに、`sales` と `items` だけで、全体の合計を出します。

```python
total = pd.read_sql_query("""
SELECT SUM(s.qty * i.price) AS total_yen
FROM sales AS s
INNER JOIN items AS i ON s.item_id = i.id
""", conn)
print(total)
print("店ごとの合計：", sql_stall["sales_yen"].sum())
```

次のように出ます。

```text
   total_yen
0      51270
店ごとの合計： 51270
```

どちらも `51270` で、店ごとの合計と、全体の合計が合いました。

### やってみよう

`ORDER BY sales_yen DESC` を `ORDER BY total_qty DESC` に変えて動かし、売れた個数の多い順に、`drink`、`crepe`、`noodle` と並ぶことを見ましょう。見たら、`sales_yen` に戻しましょう（`equals` で比べるセルも、戻してから動かします）。

## 問い2：1つも売れなかった品

「1つも売れなかった品」は、`sales` に、一度も出てこない品です。教材8 第5回「表をつなぐ」で習った、`LEFT JOIN` で `items` の行を全部残し、相手（`sales`）のいない行を `IS NULL` で探す書き方を使います。

```python
unsold = pd.read_sql_query("""
SELECT i.name AS item, st.name AS stall
FROM items AS i
INNER JOIN stalls AS st ON i.stall_id = st.id
LEFT JOIN sales AS s ON s.item_id = i.id
WHERE s.id IS NULL
ORDER BY i.id
""", conn)
print(unsold)
```

次のように出ます。

```text
       item   stall
0  takoyaki  noodle
1    cheese   crepe
```

`takoyaki`（`noodle` の品）と `cheese`（`crepe` の品）が、1つも売れませんでした。データを作るときに、この2品を入れなかったので、予想どおりです。

これも、別の方法で確かめます。pandas では、`items_pd` の `item_id` のうち、`sales_pd` の `item_id` に**含まれない**ものを探します。

```python
sold_ids = set(sales_pd["item_id"])            # 売れた品の番号の集合（教材1 第1部 第5回）
unsold_pd = items_pd[~items_pd["item_id"].isin(sold_ids)]
print(unsold_pd["item_name"].tolist())
```

次のように出ます。

```text
['takoyaki', 'cheese']
```

`isin` は、「この中に含まれるか」を調べ、`~` は、真偽を逆にします（含まれない、になります）。`tolist()` は、列の値をリストにして出します（教材1 第1部 第4回「リストとタプル」）。SQL と pandas の両方で、同じ2品が出ました。

## 問い3：日ごとの売上を、pandas で加工してグラフにする

日ごと、店ごとの売上は、SQL で、`day` と店で `GROUP BY` して出します。そのあとの加工とグラフは、教材8 第6回「pandas と SQL を行き来する」の目安のとおり、pandas で行います。

```python
daily = pd.read_sql_query("""
SELECT s.day, st.name AS stall, SUM(s.qty * i.price) AS sales_yen
FROM sales AS s
INNER JOIN items AS i ON s.item_id = i.id
INNER JOIN stalls AS st ON i.stall_id = st.id
GROUP BY s.day, st.id
ORDER BY s.day, st.id
""", conn)
print(daily)
```

次のように出ます。

```text
    day   stall  sales_yen
0  day1  noodle       6150
1  day1   crepe       6450
2  day1   drink       4250
3  day2  noodle       4650
4  day2   crepe       9250
5  day2   drink       3650
6  day3  noodle       4000
7  day3   crepe       8850
8  day3   drink       4020
```

3日 × 3店 = 9行が、縦に並んでいます。このままだと、日ごとの動きが見にくいので、**横長の表に組み替えます**。`pivot_table` は、「行にする列」「列にする列」「中に入れる値」を決めて、表を組み替える pandas の道具です（この回で初めて使う道具です）。

```python
pivot = daily.pivot_table(index="day", columns="stall", values="sales_yen", fill_value=0)
print(pivot)
```

次のように出ます。

```text
stall   crepe   drink  noodle
day                          
day1   6450.0  4250.0  6150.0
day2   9250.0  3650.0  4650.0
day3   8850.0  4020.0  4000.0
```

行が `day`、列が店、中が売上になりました。`fill_value=0` は、その日にその店の売上が無いとき、欠けたままにせず `0` を入れる、という指定です（ここでは、どの日も、どの店も売れているので、使われません）。`pivot_table` は、同じマスに入る値を平均でまとめる作りなので、中の値は小数（`6450.0` のように `.0` 付き）になります。ここでは1マスに1行だけなので、値は元の売上のままです。

この表を、棒グラフにします。日本語のグラフを描くときは、`matplotlib-fontja` を入れます（教材1 第1部 第12回「グラフ」で習ったとおりです）。

```python
!pip install matplotlib-fontja
```

```python
import matplotlib.pyplot as plt
import matplotlib_fontja

ax = pivot.plot(kind="bar", figsize=(6, 3.5), rot=0)
ax.set_title("日ごとの店ごとの売上")
ax.set_xlabel("日")
ax.set_ylabel("売上（円）")
plt.tight_layout()
plt.show()
```

グラフが出ます。横軸が `day1`、`day2`、`day3` で、それぞれの日に、店ごとの棒が3本並びます。`crepe` は、2日目と3日目に、9000円前後まで伸び、ほかの2店を大きく上回っています。`noodle` は、1日目が6150円で、日がたつにつれて、4650円、4000円と下がっています。

グラフを見て気づいたことは、**元の数字に戻って確かめます**。`pivot` の `noodle` の列が、日がたつにつれて下がっているかを、コードで見ます。

```python
print(pivot["noodle"].tolist())
print(pivot["noodle"].is_monotonic_decreasing)
```

次のように出ます。

```text
[6150.0, 4650.0, 4000.0]
True
```

`is_monotonic_decreasing` は、値が、後ろに行くほど小さくなる（等しいのは許す）、並びかどうかを調べます。`True` なので、`noodle` の売上は、3日間、下がり続けています。ただし、原因（天気か、売り方か、品か）は、この表からは分かりません。数字から言えるのは「下がった」ことまでです。

### やってみよう

`pivot.plot(kind="bar", ...)` の `kind="bar"` を `kind="line"` に変えて動かし、折れ線グラフになることを見ましょう（`rot=0` は、そのままでかまいません）。見たら、`"bar"` に戻しましょう。

## 結果をデータベースに保存する

ここまでの結果のうち、店ごとの売上は、あとから何度も使うので、`stall_summary` という表として、データベースに保存します。教材8 第6回「pandas と SQL を行き来する」のとおり、集計の結果は、元のデータからいつでも作り直せるので、`if_exists="replace"` で、動かすたびに作り直します。

```python
summary = sql_stall.copy()
summary["share_pct"] = (summary["sales_yen"] / summary["sales_yen"].sum() * 100).round(1)
summary.to_sql("stall_summary", conn, index=False, if_exists="replace")

print(pd.read_sql_query("SELECT * FROM stall_summary ORDER BY share_pct DESC", conn))
```

次のように出ます。

```text
    stall  sales_yen  total_qty  share_pct
0   crepe      24550         54       47.9
1  noodle      14800         34       28.9
2   drink      11920         69       23.2
```

`share_pct` は、全体の売上に占める割合（%）です。割合を足した表が `stall_summary` に入り、SQL で読み返せました。

保存したあとも、確かめます。割合の合計が、ほぼ100になるはずです（丸めているので、ぴったりとは限りません）。

```python
print(pd.read_sql_query("SELECT ROUND(SUM(share_pct), 1) AS total_pct FROM stall_summary", conn))
```

次のように出ます。

```text
   total_pct
0      100.0
```

## AI が書いた SQL を確かめる

最後に、AI に SQL を頼む場面です。教材8 第1回「この教材での AI の使い方」で習った、結果を自分で数えて確かめる、を使います。

次のように頼んだとします。

```text
SQLite を使っています。sales（id, day, item_id, qty）、items（id, stall_id, name, price）、
stalls（id, name）の3つの表があります。店ごとに、「売れた品の種類の数」を出す SQL を書いてください。
```

AI の返事の例です（見本です。実際に AI を呼び出してはいません）。

```text
店ごとに、売れた品の種類の数を数えるには、sales と items と stalls をつないで、
店ごとにまとめて、行を数えます。

SELECT st.name AS stall, COUNT(*) AS n_items
FROM sales AS s
INNER JOIN items AS i ON s.item_id = i.id
INNER JOIN stalls AS st ON i.stall_id = st.id
GROUP BY st.id
ORDER BY st.id;
```

もっともらしい返事です。動かしてみます。**エラーは出ず、結果も出ます**。

```python
ai_sql = pd.read_sql_query("""
SELECT st.name AS stall, COUNT(*) AS n_items
FROM sales AS s
INNER JOIN items AS i ON s.item_id = i.id
INNER JOIN stalls AS st ON i.stall_id = st.id
GROUP BY st.id
ORDER BY st.id
""", conn)
print(ai_sql)
```

次のように出ます。

```text
    stall  n_items
0  noodle       13
1   crepe       22
2   drink       25
```

`noodle` に `13` 品、`crepe` に `22` 品、`drink` に `25` 品、と出ました。でも、データを入れるときに見たとおり、1店の品は4つずつです。25品は、ありえません。

原因は、教材8 第5回「表をつなぐ」で見た、**つないだあとの、行の重複**です。`COUNT(*)` は、つないだ表の**行**を数えます。つないだ表の1行は、1回の販売なので、数えているのは、販売の回数であって、品の種類ではありません。種類の数には、`COUNT(DISTINCT i.id)` が必要です。直して、pandas の `nunique`（重ならない値の数）と比べます。

```python
fixed = pd.read_sql_query("""
SELECT st.name AS stall, COUNT(DISTINCT i.id) AS n_items
FROM sales AS s
INNER JOIN items AS i ON s.item_id = i.id
INNER JOIN stalls AS st ON i.stall_id = st.id
GROUP BY st.id
ORDER BY st.id
""", conn)
print(fixed)

check = merged.groupby("stall")["item_id"].nunique()
print(check)
```

次のように出ます。

```text
    stall  n_items
0  noodle        3
1   crepe        3
2   drink        4
stall
crepe     3
drink     4
noodle    3
Name: item_id, dtype: int64
```

直した SQL の結果と、pandas の結果が一致しました。`noodle` は `yakisoba`、`udon`、`ramen` の3品（`takoyaki` が売れていない）、`crepe` は3品（`cheese` が売れていない）、`drink` は4品です。問い2の結果とも、つじつまが合います。

この例のように、**AI の SQL は、動いて、それらしい数字が出ても、間違えていることがあります**。この回で使った確かめ方（件数を数える、別の方法で出して比べる、結果が常識に合うかを見る）は、AI が書いた SQL を使うときに、いつも役に立ちます。

## 例題

この回の `conn`、`pd`、`merged`、`pivot` を使います。ほかの表を作り直したときは、上から動かし直します。

### 問1（コードを少し変える）

次のコードは、1日目（`day1`）の、店ごとの売上を出します。動かしたあと、下の空のセルで、2日目（`day2`）の、店ごとの売上を出すように変えてください（`crepe` 9250、`noodle` 4650、`drink` 3650 と出ます）。

```python
pd.read_sql_query("""
SELECT st.name AS stall, SUM(s.qty * i.price) AS sales_yen
FROM sales AS s
INNER JOIN items AS i ON s.item_id = i.id
INNER JOIN stalls AS st ON i.stall_id = st.id
WHERE s.day = ?
GROUP BY st.id
ORDER BY sales_yen DESC
""", conn, params=("day1",))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite の初心者です。pd.read_sql_query の params=(\"day1\",) で、日を指定して集計しています。2日目に変えたいです。答えは言わずに、変える場所のヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、品ごとの売れた個数の合計が多い、上位3品を出します。動かしたあと、下の空のセルで、個数ではなく、**売上（値段 × 個数）の多い**上位3品を出すように変えてください（`choco` 11250、`strawberry` 8500、`ramen` 7000 と出ます）。

```python
pd.read_sql_query("""
SELECT i.name, SUM(s.qty) AS total_qty
FROM sales AS s
INNER JOIN items AS i ON s.item_id = i.id
GROUP BY i.id
ORDER BY total_qty DESC, i.id
LIMIT 3
""", conn)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite で、品ごとの個数の合計が多い上位3品を出す SQL があります。個数ではなく、値段 × 個数の合計が多い上位3品に変えたいです。答えは言わずに、変える場所のヒントを 1 つだけください。」

### 問3（自分で書く）

店ごとの、**販売の回数**（`sales` の行数）を、SQL（`read_sql_query`）と pandas（`merged` の `groupby`）の両方で出し、`equals` で一致するか確かめてください。列の名前は、どちらも `stall` と `n_sales` にし、店の名前の順に並べます。`True` と出ます（`crepe` 22、`drink` 25、`noodle` 13 です）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「pandas の初心者です。merged という表を stall ごとに groupby して、行数を数え、列の名前を n_sales にしたいです。SQL の COUNT(*) AS n_sales と equals で比べるために、並びもそろえたいです。答えは言わずに、ヒントを 1 つだけください。」

### 問4（自分で書く）

日ごとの、全体の売上（3店の合計）を、SQL で出し、`daily_total` という表としてデータベースに保存してください。何回動かしても、行が増えないようにします。保存したあと、`SELECT` で読み返すと、`day1` 16850、`day2` 17550、`day3` 16870 と出ます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「SQLite で、日ごとの売上の合計を出して、pandas の to_sql で別の表に保存したいです。何回動かしても行が増えないように、if_exists をどうすればよいか、答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- 課題は、テーブルを作る、入れて件数を確かめる、つないで集計する、pandas で加工する、保存する、の順に通す。1つずつ使った道具を、順に組み合わせるのが、実際の使い方
- 制約（`PRIMARY KEY`、`FOREIGN KEY`）の付いた表に行を入れるときは、`to_sql` の `if_exists="append"` を使う。`replace` だと、制約の無い表に変わる
- 結果は、そのまま信じない。件数を数える、同じ集計を pandas でも出して `equals` で比べる、合計が合うか見る、で確かめる
- AI の SQL は、エラーなしで動いても、数字が間違っていることがある。つないだ表で、種類を数えるときは `COUNT(DISTINCT ...)` を使う

## 解答

### 問1の解答

```python
pd.read_sql_query("""
SELECT st.name AS stall, SUM(s.qty * i.price) AS sales_yen
FROM sales AS s
INNER JOIN items AS i ON s.item_id = i.id
INNER JOIN stalls AS st ON i.stall_id = st.id
WHERE s.day = ?
GROUP BY st.id
ORDER BY sales_yen DESC
""", conn, params=("day2",))
```

次のように出ます。

```text
    stall  sales_yen
0   crepe       9250
1  noodle       4650
2   drink       3650
```

`params` の値を `("day2",)` に変えるだけです。値が1つのときも、タプルにするため、`("day2",)` のように、最後に `,` を付けます。

### 問2の解答

```python
pd.read_sql_query("""
SELECT i.name, SUM(s.qty * i.price) AS sales_yen
FROM sales AS s
INNER JOIN items AS i ON s.item_id = i.id
GROUP BY i.id
ORDER BY sales_yen DESC, i.id
LIMIT 3
""", conn)
```

次のように出ます。

```text
         name  sales_yen
0       choco      11250
1  strawberry       8500
2       ramen       7000
```

`SUM(s.qty)` を `SUM(s.qty * i.price)` に変え、`ORDER BY` の列の名前も、新しい別名 `sales_yen` に合わせます。個数の上位3品は `soda`、`tea`、`choco` でしたが、売上では、値段の高い `choco`、`strawberry`、`ramen` に入れ替わります。

### 問3の解答

```python
sql_n = pd.read_sql_query("""
SELECT st.name AS stall, COUNT(*) AS n_sales
FROM sales AS s
INNER JOIN items AS i ON s.item_id = i.id
INNER JOIN stalls AS st ON i.stall_id = st.id
GROUP BY st.id
ORDER BY st.name
""", conn)

pandas_n = (
    merged.groupby("stall", as_index=False)
    .size()
    .rename(columns={"size": "n_sales"})
    .sort_values("stall")
    .reset_index(drop=True)
)
print(sql_n)
print(sql_n.equals(pandas_n))
```

次のように出ます。

```text
    stall  n_sales
0   crepe       22
1   drink       25
2  noodle       13
True
```

`COUNT(*)` と `groupby(...).size()` は、どちらも行数を数えます。並びは、SQL が `ORDER BY st.name`、pandas が `sort_values("stall")` で、店の名前の順にそろえます。この回の AI の例で `COUNT(*)` を使ったのは間違いでしたが、ここで数えたいのは、販売の回数（行数）なので、`COUNT(*)` で正しいです。何を数えたいかで、使い分けます。

### 問4の解答

```python
daily_total = pd.read_sql_query("""
SELECT s.day, SUM(s.qty * i.price) AS sales_yen
FROM sales AS s
INNER JOIN items AS i ON s.item_id = i.id
GROUP BY s.day
ORDER BY s.day
""", conn)
daily_total.to_sql("daily_total", conn, index=False, if_exists="replace")
print(pd.read_sql_query("SELECT * FROM daily_total ORDER BY day", conn))
```

次のように出ます。

```text
    day  sales_yen
0  day1      16850
1  day2      17550
2  day3      16870
```

`if_exists="replace"` なので、何回動かしても、`daily_total` は3行のままです。3日分を足すと `16850 + 17550 + 16870 = 51270` で、問い1で確かめた全体の売上と一致します。

## 教材8 の終わり

これで、教材8「データベースと SQL」は終わりです。表を作り、取り出し、集計し、つなぎ、pandas と行き来し、AI が書いた SQL を確かめるところまで、通して使いました。次に進むなら、教材9「データで決める」や、教材10「ネットワークとセキュリティ」など、ほかの教材から、興味のあるものを選んでください。
