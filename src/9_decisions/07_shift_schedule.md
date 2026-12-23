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

# 教材9「データで決める」第7回　シフト表を作る

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/9_decisions/07_shift_schedule.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 「誰が、どの日に入るか」のように、入る・入らないの2通りだけを決める問題を、0 か 1 の変数で式にできる
- 必要な人数、1人あたりの上限、休み希望を、`linprog` の `A_ub`・`b_ub`・`bounds` に書いて、シフト表を求められる。表を見やすく表示できる
- 制約を足していくと解けなくなることがあると分かり、`status` を見て原因を考えられる
- 「公平さ」は、式に入れないと考慮されないことが分かり、式に入れる方法の1つを使える

## 先に済ませておく回

- 教材1 第1部 第2回「分からないときは AI に聞く」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材9 第1回「この教材での AI の使い方」
- 教材9 第2回「数字で比べる」
- 教材9 第3回「決め方を図にする」
- 教材9 第4回「シミュレーション」
- 教材9 第5回「最適化の入り口」
- 教材9 第6回「生産と仕入れの計画」

## 入る・入らないを 0 と 1 で表す

教材9 第6回「生産と仕入れの計画」では、`linprog` で、決めるもの（クッキーの袋数など）と制約を式にして、答えを求めました。そこでは、答えが小数になったときに `integrality=[1, 1]` で整数の答えを直接求める方法も見ました。この回は、その続きで、**シフト表**を作ります。

シフト表で決めるのは、「Aさんは月曜日に入るか、入らないか」のような、2通りのことです。これを、次のように 0 と 1 で表します。

- 入る：`1`
- 入らない：`0`

このように 0 か 1 の値だけをとる変数を、**0/1 の変数**といいます。人が5人、曜日が7日なら、決めるものは 5 × 7 = 35 個の 0/1 の変数です。これを `linprog` で解くには、教材9 第6回「生産と仕入れの計画」と同じ `integrality` を使い、さらに `bounds=(0, 1)` で「0 以上 1 以下」にします。整数で、0 以上 1 以下なら、0 か 1 のどちらかです。

この回では、グラフに日本語を使うので、`matplotlib-fontja` を入れます（教材1 第1部 第12回「グラフ」と同じです。`-q` は、表示を少なくする指定です）。Colab の接続が切れたあとは、このセルから、もう一度実行します。

```python
!pip install -q matplotlib-fontja
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja
from scipy.optimize import linprog   # 教材9 第6回「生産と仕入れの計画」と同じ道具
```

## 例：カフェの1週間のシフト

次の場面を使います（人の名前、時給、人数は、この回のために決めた例で、実際の店のデータではありません）。

> カフェに、5人のスタッフがいます。1週間の7日間（月〜日）について、1日に1回の勤務（1つのシフト）を、誰が担当するかを決めます。1日に必要な人数は、月〜木が 2 人、金・土・日が 3 人です。1人が入れるのは、1週間に 4 日までです。休み希望があります。青木さんは日曜、井上さんは月曜と火曜、宇野さんは水曜、遠藤さんは土曜と日曜が休みたいそうです。人件費（時給 × 1日の勤務時間 8 時間）を、なるべく小さくしたいです。

時給は、青木さん 1000円、井上さん 1100円、宇野さん 1200円、遠藤さん 1300円、小川さん 1500円とします。1日の勤務時間は全員同じなので、この回では、計算を簡単にするために、時給そのものを「1日入ったときの人件費の目安」として使います（時間をかけても、人どうしの高い・安いの順は変わりません）。

まず、データを Python に書きます。

```python
staff = ["青木", "井上", "宇野", "遠藤", "小川"]   # 5人
days = ["月", "火", "水", "木", "金", "土", "日"]   # 7日
n_staff = len(staff)
n_days = len(days)

need = np.array([2, 2, 2, 2, 3, 3, 3])           # 1日に必要な人数（月〜日）
wage = np.array([1000, 1100, 1200, 1300, 1500])  # 1日入ったときの費用の目安（人ごと）
max_days = 4                                     # 1人が入れる日数の上限

# 休み希望：人の番号 → 休みたい曜日のリスト
off = {0: ["日"], 1: ["月", "火"], 2: ["水"], 3: ["土", "日"], 4: []}
```

## 変数を1列に並べる

`linprog` が決めるものは、1列に並んだ数（`x[0]`, `x[1]`, …）です。シフト表は、人 × 日の表の形をしているので、表を1列に並べる決まりを作ります。「青木さん（0 番）の月〜日、次に井上さん（1 番）の月〜日、…」と並べると、`i` 番目の人の `d` 番目の日は、`i * 7 + d` 番目になります（`7` は日数です）。

```python
def idx(i, d):
    # i 番目の人の、d 番目の日が、1列の何番目か
    return i * n_days + d

print("青木（0 番）の月（0 番）:", idx(0, 0))
print("井上（1 番）の月（0 番）:", idx(1, 0))
print("小川（4 番）の日（6 番）:", idx(4, 6))
print("変数の数:", n_staff * n_days)
```

`0`、`7`、`34`、`35` と出ます。最後の変数（小川さんの日曜）が 34 番目で、全部で 35 個です（番号は 0 から数えるためです）。

あとで答えを表に戻すときは、1列に並んだ `x` を、`x.reshape(5, 7)` で、5行7列の表に直します。`reshape` は、数の並びを、行と列の形に並べ直す NumPy の機能です（教材1 第1部 第10回「NumPy」）。1列を 7 個ずつ区切って行にするので、上の並べ方とぴったり合います。

## 制約を `A_ub` に書く

ここで、制約を式にします。決めるものは `x`（35個の 0/1）です。式の中の `x[i, d]` は、`i` 番目の人が `d` 番目の日に入るかどうか（コードでは `x[idx(i, d)]`）を表します。`Σ`（シグマ）は「全部足す」という記号で、`Σ_i` は全員の分を、`Σ_d` は 7 日分を足す、という意味です。

- 目的：人件費 `Σ 費用 × x` を、**小さく**したい（`c` は、`wage` を 7 日分ずつ並べたもの）
- 必要な人数：`d` 日の人数 `Σ_i x[i, d] ≥ need[d]`（7 本）
- 1人の上限：`i` さんの日数 `Σ_d x[i, d] ≤ 4`（5 本）
- 休み希望：希望の日は、`x` を `0` に固定する（`bounds` に書く）
- 0/1：`bounds=(0, 1)` と `integrality` で表す

必要な人数は「以上（`≥`）」の制約なので、教材9 第6回「生産と仕入れの計画」の仕入れの例と同じように、両辺に -1 を掛けて「以下」の形にします。`Σ_i x[i, d] ≥ need[d]` は、`-Σ_i x[i, d] ≤ -need[d]` と同じです。

`A_ub` の1行は、35 個の数（その制約で、各変数にかける数）です。必要な人数の制約の1行目（月曜）は、月曜に当たる 5 個の変数（`idx(0, 0)`, `idx(1, 0)`, …）が `-1`、あとは `0` です。

```python
rows = []   # A_ub の行を、ここに入れていく
rhs = []    # b_ub の数を、ここに入れていく

# 必要な人数：-（その日に入る人の合計）<= -need
for d in range(n_days):
    row = np.zeros(n_staff * n_days)
    for i in range(n_staff):
        row[idx(i, d)] = -1
    rows.append(row)
    rhs.append(-need[d])

# 1人の上限：その人が入る日数の合計 <= max_days
for i in range(n_staff):
    row = np.zeros(n_staff * n_days)
    for d in range(n_days):
        row[idx(i, d)] = 1
    rows.append(row)
    rhs.append(max_days)

A = np.array(rows)
b = np.array(rhs)
print("A の形（行の数, 列の数）:", A.shape)
print("b:", b)
```

`A の形（行の数, 列の数）: (12, 35)` と、`b: [-2 -2 -2 -2 -3 -3 -3  4  4  4  4  4]` が出ます。制約が 12 本（7 + 5）、変数が 35 個です。

次に、休み希望を `bounds` に書きます。決めるもの 35 個の1つ1つに、`(最小, 最大)` を渡します。ふつうは `(0, 1)` ですが、休みたい日は `(0, 0)`（「0 以上 0 以下」、つまり 0 に固定）にします。

```python
c = np.repeat(wage, n_days).astype(float)   # 費用を、人ごとに 7 日分ずつ並べる（35 個）

bounds = [(0, 1)] * (n_staff * n_days)      # ふつうは 0 か 1（(0, 1) を 35 個並べたリスト）
for i, off_days in off.items():
    for day_name in off_days:
        d = days.index(day_name)            # 曜日の名前から、番号を探す
        bounds[idx(i, d)] = (0, 0)          # 休み希望の日は 0 に固定

print("c の先頭 8 個:", c[:8])
print("休み希望（0, 0）の数:", bounds.count((0, 0)))
```

`c の先頭 8 個: [1000. 1000. 1000. 1000. 1000. 1000. 1000. 1100.]` と `休み希望（0, 0）の数: 6` が出ます（希望は 1 + 2 + 1 + 2 = 6 日分）。

## 解いて、表で見る

`linprog` に渡します。0/1 の変数にするために、`integrality` に、全部 `1`（整数）の並びを渡します。

```python
result = linprog(c, A_ub=A, b_ub=b, bounds=bounds, integrality=np.ones(n_staff * n_days))

print("成功したか（0 なら成功）:", result.status)
print("人件費の目安の合計:", result.fun)   # 小さくする問題なので、符号は戻さない
```

`成功したか（0 なら成功）: 0` と `人件費の目安の合計: 19900.0` が出ます。教材9 第6回「生産と仕入れの計画」では、大きくする問題だったので符号を戻しましたが、今回は小さくする問題なので、そのまま読みます。

`result.x` は、35 個の 0/1 の並びです。見やすい表にします。計算の都合で `0.9999…` のような値が出ることがあるので、`np.round` で丸めて整数にしてから、`reshape` します。

```python
def make_table(x):
    # 1列の x を、人 × 日の表（DataFrame）にして、入る日を ○、入らない日を - で表す
    grid = np.round(x).astype(int).reshape(n_staff, n_days)
    table = pd.DataFrame(grid, index=staff, columns=days)
    return grid, table.replace({1: "○", 0: "-"})

grid, shown = make_table(result.x)
print(shown)
print()
print("1人あたりの日数:", dict(zip(staff, grid.sum(axis=1).tolist())))
print("1日あたりの人数:", dict(zip(days, grid.sum(axis=0).tolist())))
```

次のような表が出ます（`○` の位置は、同じ費用になる並べ方がいくつもあるときに、環境で少し違うことがあります。そのため、表の中身は、下の `check` で確かめます）。

```text
    月  火  水  木  金  土  日
青木  ○  ○  -  ○  -  ○  -
井上  -  -  ○  -  ○  ○  ○
宇野  -  ○  -  -  ○  ○  ○
遠藤  ○  -  ○  ○  ○  -  -
小川  -  -  -  -  -  -  ○
```

1人あたりの日数は、`青木 4 日、井上 4 日、宇野 4 日、遠藤 4 日、小川 1 日` です。1日あたりの人数は、必要な人数と同じ `[2, 2, 2, 2, 3, 3, 3]` です。

表は見やすいのですが、「本当に条件を守っているか」は、目で見るだけでは危ないので、確かめる関数を作っておきます。

```python
def check(grid):
    # シフト表 grid（5行7列の 0/1）が、条件を守っているかを調べる
    enough = (grid.sum(axis=0) >= need).all()           # どの日も、必要な人数以上
    limit_ok = (grid.sum(axis=1) <= max_days).all()      # 誰も、日数の上限を超えない
    wish_ok = all(grid[i, days.index(day_name)] == 0     # 休み希望の日には入っていない
                  for i, off_days in off.items() for day_name in off_days)
    return bool(enough), bool(limit_ok), bool(wish_ok)

print("必要な人数・日数の上限・休み希望:", check(grid))
```

`必要な人数・日数の上限・休み希望: (True, True, True)` と出ます。`all(... for ...)` は、並べた条件が全部 `True` のときだけ `True` になる書き方です（教材1 第1部 第7回「繰り返し」の `for` を、`all` の中で使っています）。

### やってみよう

`max_days = 4` を `5` に変えて、もう一度、`A` を作るところから動かしてみましょう（`A` を作るセルは、`max_days` を使っています）。人件費の目安の合計は、変わるでしょうか（上限がゆるくなったので、減ることはあっても、増えることはありません。19300 になるはずです）。確かめたら、`4` に戻して、動かし直します。

## 公平さは、式に入れないと考慮されない

さきほどの表では、1人あたりの日数が、青木さん・井上さん・宇野さん・遠藤さんが 4 日、小川さんが 1 日でした。人件費を小さくするため、時給の高い小川さんを、必要なところだけにしています。人件費の面では最適ですが、**小川さんは 1 週間に 1 日しか働けません**。

ここで大事なことがあります。`linprog` は、式に書いたことだけを考えます。「みんなが同じくらい働けるように」とは、一言も書いていないので、考慮されません。**公平さは、式に入れなければ、答えには反映されません**。「公平にしてほしい」と思っているだけでは、道具には伝わりません。

公平さの入れ方は、いろいろあります。ここでは、いちばん単純な「**1人あたりの最低日数を決める**」方法を使います。「全員が、1週間に 3 日以上入る」という制約です。これは「以上」の制約なので、両辺に -1 を掛けます。`Σ_d x[i, d] ≥ 3` は、`-Σ_d x[i, d] ≤ -3` です。

```python
min_days = 3   # 1人が入る日数の最低ライン（公平さのための制約）

rows_fair = []
rhs_fair = []
for i in range(n_staff):
    row = np.zeros(n_staff * n_days)
    for d in range(n_days):
        row[idx(i, d)] = -1        # -（その人の日数）<= -min_days
    rows_fair.append(row)
    rhs_fair.append(-min_days)

A_fair = np.vstack([A, np.array(rows_fair)])   # 元の制約の下に、5 行足す
b_fair = np.concatenate([b, rhs_fair])

result_fair = linprog(c, A_ub=A_fair, b_ub=b_fair, bounds=bounds, integrality=np.ones(n_staff * n_days))
grid_fair, shown_fair = make_table(result_fair.x)

print("成功したか:", result_fair.status)
print("人件費の目安の合計:", result_fair.fun)
print(shown_fair)
print("1人あたりの日数:", dict(zip(staff, grid_fair.sum(axis=1).tolist())))
print("条件:", check(grid_fair))
```

`np.vstack` は、2つの表（配列）を、縦に重ねる関数です。`np.concatenate` は、2つの並びを、つなげる関数です。

`成功したか: 0` と `人件費の目安の合計: 20400.0` が出ます。1人あたりの日数は、青木さんと井上さんが 4 日、宇野さん・遠藤さん・小川さんが 3 日です。全員が 3 日入って 15 日分、残りの 2 日分を、時給の安い2人に回すと、費用がいちばん小さくなるためです（日数はこう決まりますが、どの曜日に入るかは、環境で少し違うことがあります）。人件費の目安は、19900 から 20400 に、500 増えました。**公平にすると、費用が増える**ことが、数字で見えます。この 500 を払ってでも公平にするか、人件費を優先するかは、式では決まりません。店の人が決めることです。

2つの結果の、1人あたりの日数を、図で比べます。

```python
x_pos = np.arange(n_staff)
plt.figure(figsize=(7, 4))
plt.bar(x_pos - 0.2, grid.sum(axis=1), width=0.4, label="人件費だけを小さくした場合")
plt.bar(x_pos + 0.2, grid_fair.sum(axis=1), width=0.4, label="全員 3 日以上の条件を足した場合")
plt.xticks(x_pos, staff)
plt.ylabel("1週間に入る日数")
plt.title("公平さの条件を足すと、日数の偏りが小さくなる")
plt.ylim(0, 5.5)   # 上に凡例を置く場所を空ける
plt.legend(loc="upper right", fontsize=8)
plt.show()
```

各人の左の棒（人件費だけを小さくした場合）は、小川さんだけが 1 日で、ほかは 4 日です。右の棒（条件を足した場合）は、全員が 3 日以上になっています。

### やってみよう

`min_days = 3` を `4` に変えて、公平さのコードを動かしてみましょう。「全員が 4 日以上」で、上限も 4 日なので、全員がちょうど 4 日になります（延べ 20 日分で、必要な 17 日分より多くなります）。`status` と人件費の目安の合計を見てください（解けますが、費用は 24400 まで増えるはずです。必要な人数は「以上」なので、多く入ってもかまわないのです）。確かめたら、`3` に戻します。

## 制約を足すと、解けなくなる

制約をたくさん足していくと、全部を守れる計画が、1つもなくなることがあります。たとえば、人件費を気にして、「1人が入れるのは、1週間に 3 日まで」に厳しくしたとします。

必要な延べ人数は 17 日分ですが、5 人が 3 日ずつ入っても 15 日分で、2 日分足りません。解けないはずです。確かめます。

```python
b_hard = b.copy()
b_hard[n_days:] = 3          # 1人の上限の 5 本を、3 日にする（b の後ろ 5 個が、上限の制約）

result_hard = linprog(c, A_ub=A, b_ub=b_hard, bounds=bounds, integrality=np.ones(n_staff * n_days))
print("status:", result_hard.status)
print(result_hard.message)
```

`status: 2` と、`The problem is infeasible.` で始まる文が出ます（「全部の制約を守れる点が無い」という意味です。教材9 第6回「生産と仕入れの計画」と同じです。細かい文面は、SciPy のバージョンで少し違うことがあります）。このとき `result.x` は使えません。使うと、`None` が入っていて、エラーになります。

では、なぜ解けないのかを、どう調べればよいでしょうか。`linprog` の `message` は、「解けない」ことは教えてくれますが、「どの制約が原因か」までは教えてくれません。自分で、制約を1つずつ見直します。シフトの問題では、次のような計算が役に立ちます。

```python
print("必要な延べ人数:", need.sum())
print("入れる延べ人数の上限（上限 3 日の場合）:", n_staff * 3)

# 曜日ごとに、休み希望を出していない人が何人いるか
for d, day_name in enumerate(days):
    available = sum(1 for i in range(n_staff) if day_name not in off[i])
    print(day_name, "入れる人:", available, "／ 必要:", need[d], "／", "OK" if available >= need[d] else "足りない")
```

`必要な延べ人数: 17` と `入れる延べ人数の上限（上限 3 日の場合）: 15` が出て、延べで足りないと分かります。曜日ごとの表は、休み希望だけを見ると、どの曜日も足りています（日曜は、青木さんと遠藤さんが休みたいので、入れるのは 3 人で、必要な 3 人ちょうどです）。この結果から、休み希望を見なくても、日数の上限だけで延べの人数が足りなくなる、と分かります。

解けなくなったときは、次のように考えます。

- 制約を1つずつ外して（または、ゆるめて）解き直し、解けるようになるものを探す
- 上のように、延べの数や、その日に入れる人の数など、簡単な計算で原因を探す
- 「必要な人数を減らす」「上限を増やす」「人を増やす」のどれで解決するかは、式では決まらない。店の人が決めることなので、選択肢を並べて見せる

### やってみよう

休み希望を、今よりも増やしてみましょう。たとえば `off = {0: ["日"], 1: ["月", "火"], 2: ["水"], 3: ["土", "日"], 4: []}` の、小川さん（4 番）を `4: ["日"]` に変えます（小川さんも日曜に休みたい、ということです）。`bounds` を作り直して解き直すと、`status` はいくつになるでしょうか（日曜に入れる人が 2 人だけになり、必要な 3 人に足りないので、`2` のはずです）。確かめたら、`4: []` に戻して、`bounds` も作り直します。

## 実例：休みを「できれば」にする

ここまでは、休み希望を「必ず守る」条件（`bounds` で 0 に固定）として書きました。しかし、現場では、「できれば休ませてあげたいが、どうしてもだめなら出てもらう」という場合も多いです。

この場合は、`bounds` で固定せず、「希望を破って入れたら、罰金（ペナルティ）を取る」という形で、目的の式に入れます。希望の日に入ったとき、その分の費用を、たとえば 3000円ぶん加えます。そうすると、費用が小さくなる範囲で、なるべく希望を守る計画になります。

```python
penalty = 3000   # 希望の日に入れたときに、費用に足す額（この例のために決めた数）

# 休み希望は bounds で固定せず、全部 (0, 1) に戻す
bounds_soft = [(0, 1)] * (n_staff * n_days)

# 希望の日の費用に、penalty を足す
c_soft = c.copy()
for i, off_days in off.items():
    for day_name in off_days:
        c_soft[idx(i, days.index(day_name))] += penalty

result_soft = linprog(c_soft, A_ub=A_fair, b_ub=b_fair, bounds=bounds_soft, integrality=np.ones(n_staff * n_days))
grid_soft, shown_soft = make_table(result_soft.x)

broken = sum(grid_soft[i, days.index(day_name)] for i, off_days in off.items() for day_name in off_days)
print("成功したか:", result_soft.status)
print("目的の値（人件費の目安 ＋ 罰金）:", result_soft.fun)
print("希望を破った回数:", broken)
print(shown_soft)
```

`broken` は、休み希望の日に入っている回数の合計です（希望の日の `grid_soft` の値、0 か 1 を、全部足しています）。`成功したか: 0`、`目的の値（人件費の目安 ＋ 罰金）: 20400.0`、`希望を破った回数: 0` と出ます（全員 3 日以上、という条件を足したままでも、希望を全部守れるため、罰金はかかりません）。

ペナルティを使うと、「必ず守る」から「できれば守る」へと、**守る強さを調整できます**。`penalty` を小さくすれば、希望より費用を優先し、大きくすれば、希望を優先します。ただし、どれくらいの額が適切かは、式からは決まりません。ここでも、決めるのは人です。

### やってみよう

`penalty = 3000` を `0` に変えて、動かしてみましょう。罰金がないので、希望を気にせず、費用だけで決まります。目的の値は 20400 のまま変わりません（この例では、希望を守っても破っても、いちばん小さい費用は同じ 20400 だからです）。希望を破った回数は、同じ費用の並べ方のどれが選ばれるかで決まるので、環境によって違います（手元では 3 でしたが、0 になることもあります）。罰金が無いと、希望を守る理由が式に無いので、守られるかどうかは偶然まかせになる、ということです。確かめたら、`3000` に戻します。

## 例題

### 問1（コードを少し変える）

本文のカフェの例で、土曜の必要人数を 3 人から 4 人に増やします（`need = np.array([2, 2, 2, 2, 3, 4, 3])`）。`A` と `b` を作り直し、休み希望を `bounds` に入れたまま、`linprog` を動かして、`status` と人件費の目安の合計を出してください。

```python
# 本文の例。need を変えて、A と b、bounds を作り直す
need = np.array([2, 2, 2, 2, 3, 3, 3])   # ここを変える
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「初心者です。linprog で作るシフト表で、必要な人数 need を変えたあと、A_ub と b_ub を作り直して解きたいです。答えは言わずに、何を作り直す必要があるかのヒントを 1 つだけください。」

### 問2（コードを少し変える）

本文のカフェの例で、青木さんの休み希望に「金曜」を足します（`off` の `0: ["日"]` を `0: ["金", "日"]` にします）。問1で `need` を変えたので、先に `need` を `[2, 2, 2, 2, 3, 3, 3]` に戻して、`A` と `b` も作り直します。そのあと、`bounds` を作り直して解き、人件費の目安の合計と、`check` の結果を出してください。本文の 19900 から、変わるでしょうか。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「初心者です。linprog の bounds で、特定の変数だけを 0 に固定する書き方を知りたいです。答えは言わずに、ヒントを 1 つだけください。」

### 問3（自分で書く）

本文のカフェの例（`need` は元の `[2, 2, 2, 2, 3, 3, 3]` に戻します）に、制約を1つ足します。「青木さんと井上さんは、仲が悪いので、同じ日に入らないようにする」です。どの日も、`x[青木, d] + x[井上, d] ≤ 1` になります（7 本の制約です）。`A` と `b` に 7 行足して解き、人件費の目安の合計と、青木さんと井上さんが同じ日に入っていないことの確認を出してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「初心者です。linprog で作るシフト表に、「2人が同じ日に入らない」という制約（2つの変数の和が 1 以下）を 7 日分足したいです。答えは言わずに、A_ub の行をどう作るかのヒントを 1 つだけください。」

### 問4（自分で書く）

本文のカフェの例で、「1人が入れるのは 3 日まで」にしたら解けなくなりました。そこで、小川さんと同じ条件（休み希望なし）のスタッフ「木村」さんを 1 人増やして、6 人にします（時給は 1000円です）。6 人のシフト表が解けるかを、調べてください。変数は 6 × 7 = 42 個になるので、`staff`、`wage`、`off`、`A`、`c`、`bounds` を、6 人用に作り直します。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「初心者です。linprog で作るシフト表で、人数が 5 人から 6 人に増えました。変数の並べ方（idx）や A_ub を、人数が変わっても動くように書き直したいです。答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- 入る・入らないのような 2 通りの決めごとは、0/1 の変数で表す。`linprog` では、`bounds=(0, 1)` と `integrality` を使う。人 × 日の表は、`i * 日数 + d` のように、1列に並べて変数にし、答えは `reshape` で表に戻す
- 必要な人数、1人の上限、希望は、`A_ub`・`b_ub`・`bounds` に書く。「以上」の制約は、教材9 第6回「生産と仕入れの計画」と同じく、両辺に -1 を掛けて「以下」の形にする。答えは、表に直して見る。それとは別に、`check` のような関数で、条件を守っているかを確かめる
- 制約を足すと、解けなくなることがある。`status` が `0` 以外のときは、答えを使わずに、延べの数などを簡単に計算して、原因を探す。どれをゆるめるかは、式では決まらない
- 公平さは、式に入れないと考慮されない。最低日数のような制約を足すと、偏りは小さくなるが、費用は増える。どちらを選ぶかは、人が決める

## 解答

### 問1の解答

```python
need = np.array([2, 2, 2, 2, 3, 4, 3])   # 土曜を 4 人にした

rows = []
rhs = []
for d in range(n_days):
    row = np.zeros(n_staff * n_days)
    for i in range(n_staff):
        row[idx(i, d)] = -1
    rows.append(row)
    rhs.append(-need[d])
for i in range(n_staff):
    row = np.zeros(n_staff * n_days)
    for d in range(n_days):
        row[idx(i, d)] = 1
    rows.append(row)
    rhs.append(max_days)
A = np.array(rows)
b = np.array(rhs)

result1 = linprog(c, A_ub=A, b_ub=b, bounds=bounds, integrality=np.ones(n_staff * n_days))
print("status:", result1.status)
print("人件費の目安の合計:", result1.fun)
```

`status: 0` と `人件費の目安の合計: 21400.0` が出ます。土曜に入れるのは、遠藤さん（土曜が休み希望）以外の 4 人で、全員が入ることになり、本文の 19900 より 1500 増えます。もし、日曜を 4 人にすると、日曜に入れる人（休み希望を出していない人）は 3 人しかいないので、解けなくなります（`need` を `[2, 2, 2, 2, 3, 3, 4]` にして確かめてみましょう。`status` は `2` のはずです）。確かめたら、`need` を元に戻します。

### 問2の解答

```python
need = np.array([2, 2, 2, 2, 3, 3, 3])   # 元に戻す
off2 = {0: ["金", "日"], 1: ["月", "火"], 2: ["水"], 3: ["土", "日"], 4: []}

# need を戻したので、A と b は本文のものを作り直しておく
rows = []
rhs = []
for d in range(n_days):
    row = np.zeros(n_staff * n_days)
    for i in range(n_staff):
        row[idx(i, d)] = -1
    rows.append(row)
    rhs.append(-need[d])
for i in range(n_staff):
    row = np.zeros(n_staff * n_days)
    for d in range(n_days):
        row[idx(i, d)] = 1
    rows.append(row)
    rhs.append(max_days)
A = np.array(rows)
b = np.array(rhs)

bounds2 = [(0, 1)] * (n_staff * n_days)
for i, off_days in off2.items():
    for day_name in off_days:
        bounds2[idx(i, days.index(day_name))] = (0, 0)

result2 = linprog(c, A_ub=A, b_ub=b, bounds=bounds2, integrality=np.ones(n_staff * n_days))
grid2, shown2 = make_table(result2.x)
print("status:", result2.status)
print("人件費の目安の合計:", result2.fun)
print("条件（必要な人数・上限・休み希望）:", check(grid2))
```

`check` は、本文の `off` で休み希望を調べるので、青木さんの金曜は見ません。気になる場合は、`grid2[0, days.index("金")]` が `0` かを、自分で見ます。`status: 0`、`人件費の目安の合計: 19900.0` と出ます。青木さんを金曜に入れなくても、同じ費用の並べ方があったので（本文の表でも、青木さんは金曜に入っていませんでした）、本文の答えと同じ費用でした。必ず費用が増える、とは限りません。

### 問3の解答

```python
# 本文の A と b（元の need の場合）に、7 行足す
rows3 = []
rhs3 = []
for d in range(n_days):
    row = np.zeros(n_staff * n_days)
    row[idx(0, d)] = 1    # 青木さん（0 番）
    row[idx(1, d)] = 1    # 井上さん（1 番）
    rows3.append(row)
    rhs3.append(1)         # 2 人の合計が 1 以下

A3 = np.vstack([A, np.array(rows3)])
b3 = np.concatenate([b, rhs3])

result3 = linprog(c, A_ub=A3, b_ub=b3, bounds=bounds, integrality=np.ones(n_staff * n_days))
grid3, shown3 = make_table(result3.x)
print("status:", result3.status)
print("人件費の目安の合計:", result3.fun)
print("同じ日に入っていない:", (grid3[0] + grid3[1] <= 1).all())
```

`status: 0`、`人件費の目安の合計: 20300.0`、`同じ日に入っていない: True` と出ます。制約を足したので、費用は、本文の 19900 より増えています（減ることはありません）。`grid3[0] + grid3[1]` は、2 人の 0/1 を日ごとに足したもので、全部 1 以下なら、同じ日に入っていません。

### 問4の解答

```python
staff6 = staff + ["木村"]
wage6 = np.append(wage, 1000)
off6 = dict(off)
off6[5] = []              # 木村さんは希望なし
n6 = len(staff6)
max3 = 3

rows6 = []
rhs6 = []
for d in range(n_days):
    row = np.zeros(n6 * n_days)
    for i in range(n6):
        row[i * n_days + d] = -1
    rows6.append(row)
    rhs6.append(-need[d])
for i in range(n6):
    row = np.zeros(n6 * n_days)
    row[i * n_days:(i + 1) * n_days] = 1
    rows6.append(row)
    rhs6.append(max3)

bounds6 = [(0, 1)] * (n6 * n_days)
for i, off_days in off6.items():
    for day_name in off_days:
        bounds6[i * n_days + days.index(day_name)] = (0, 0)

c6 = np.repeat(wage6, n_days).astype(float)
result6 = linprog(c6, A_ub=np.array(rows6), b_ub=np.array(rhs6), bounds=bounds6, integrality=np.ones(n6 * n_days))
print("status:", result6.status)
print("人件費の目安の合計:", result6.fun)
grid6 = np.round(result6.x).astype(int).reshape(n6, n_days)
print("1人あたりの日数:", dict(zip(staff6, grid6.sum(axis=1).tolist())))
```

`status: 0`、`人件費の目安の合計: 19800.0`、1人あたりの日数は、全員 3 日以下（合計 17 日）と出ます。6 人 × 3 日 = 18 日分で、必要な 17 日分を超えるので、解けるようになりました。人を増やすことで、制約をゆるめずに解けています。木村さん（時給 1000円）が入ったので、本文の 19900 より安くなっています。人を増やす費用（採用や教育）は、この式には入っていません。式に入れなければ考慮されない、という点は、ここでも同じです。

次の回：第8回「配送のルートを決める」
