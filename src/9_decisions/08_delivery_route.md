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

# 教材9「データで決める」第8回　配送のルートを決める

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/9_decisions/08_delivery_route.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 「店を出て、何か所かを回って、店に戻る」ときの回る順番を、座標から道のりを計算して比べられる
- 順番を全部試す方法（`itertools.permutations`）で、いちばん短い回り方を求められる。そして、回る場所が増えると、全部は試せなくなることを数で確かめられる
- 「いちばん近い所へ行く」方法と、「順番の一部を逆にして改善する」方法（2-opt）で、短い回り方を探せる
- そうして探した回り方は、いちばん短いとは限らないと分かり、地図の図と道のりの数で、そのことを確かめられる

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

教材9 第6回「生産と仕入れの計画」と第7回「シフト表を作る」は、この回では使いません（式を立てて `linprog` で解く方法とは別の、順番を決める問題を扱います）。

## 回る順番で、道のりが変わる

お店から、お客さんの家を何軒か回って荷物を届け、お店に戻る場面を考えます。回る順番は自由です。ところが、順番を変えると、走る道のりが変わります。**どの順番で回れば、道のりがいちばん短くなるか**を決める問題は、**巡回セールスマン問題**（じゅんかいセールスマンもんだい）とよばれ、配送や、機械の作業の順番を決めるときなどに出てきます。

この回では、グラフに日本語を使うので、`matplotlib-fontja` を入れます（教材1 第1部 第12回「グラフ」と同じです。`-q` は、表示を少なくする指定です）。Colab の接続が切れたあとは、このセルから、もう一度実行します。

```python
!pip install -q matplotlib-fontja
```

```python
import itertools   # 順番の並べ方を作る道具（あとで使う）
import math
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja
```

次の場面を使います（場所は、この回のために作った疑似データで、実際の地図ではありません）。

> お店（0 番）から、8 軒のお客さん（1〜8 番）に荷物を届けて、お店に戻ります。地図は、横も縦も 0〜10 の平面です（1 目盛りが 1 km だとします）。道は、どこでも、まっすぐ（直線）に走れるものとします。

場所の座標は、乱数で作ります。乱数は固定するので、毎回同じ地図になります（教材1 第1部の第10回「NumPy」で、`np.random.default_rng(0)` を使いました）。

```python
rng = np.random.default_rng(0)
points = rng.uniform(0, 10, (9, 2)).round(1)   # 9 か所の (x, y)。0 行目がお店
print(points)
```

9 行 2 列の表が出ます。1 行が 1 か所で、左が x、右が y です。0 行目の `[6.4 2.7]` がお店です。

地図に描いてみましょう。点の横の数字が、場所の番号です。

```python
def draw_map(ax, points, route=None, title=""):
    # 地図を描く。route があれば、お店 → route の順 → お店 の線を引く
    if route is not None:
        full = [0] + list(route) + [0]
        ax.plot(points[full, 0], points[full, 1], "-", color="tab:blue", zorder=1)
    ax.scatter(points[1:, 0], points[1:, 1], s=60, color="tab:orange", zorder=2)
    ax.scatter(points[0, 0], points[0, 1], s=140, color="tab:red", marker="*", zorder=3)
    for k, (x, y) in enumerate(points):
        ax.annotate(str(k), (x, y), textcoords="offset points", xytext=(6, 6))
    ax.set_xlim(-0.5, 10.5)
    ax.set_ylim(-0.5, 10.5)
    ax.set_aspect("equal")
    ax.set_xlabel("横（km）")
    ax.set_ylabel("縦（km）")
    ax.set_title(title)

fig, ax = plt.subplots(figsize=(5, 5))
draw_map(ax, points, title="お店（星）とお客さん（丸）")
plt.show()
```

星がお店、丸がお客さんです。この図を、この回の最後まで使います。

2 か所の間の道のり（直線の長さ）は、横の差と縦の差から、三平方の定理で出します（横の差の2乗と、縦の差の2乗を足して、平方根をとります）。全部の組み合わせの道のりを、表（**距離表**）にしておきます。`dist[i, j]` が、`i` 番から `j` 番までの道のりです。

```python
def make_dist(points):
    # 全部の組み合わせの道のり（直線の長さ）の表を作る
    n = len(points)
    dist = np.zeros((n, n))
    for i in range(n):
        for j in range(n):
            dist[i, j] = np.sqrt(((points[i] - points[j]) ** 2).sum())
    return dist

dist = make_dist(points)
print("お店（0 番）から 1 番まで:", round(dist[0, 1], 2))
print("1 番から 0 番まで       :", round(dist[1, 0], 2))
```

どちらも同じ値（`6.5`）です。行ったときも帰りも、道のりは同じ、という前提です。

次は、回る順番（`route`）を渡すと、お店から出て、その順に回って、お店に戻るまでの道のりを返す関数です。`route` には、お店（0 番）は入れず、お客さんの番号だけを並べます。関数は、教材1 第1部 第8回「関数」で習いました。

```python
def route_length(route, dist):
    # お店 → route の順 → お店 の道のりの合計
    full = [0] + list(route) + [0]   # 最初と最後にお店を足す
    total = 0
    for k in range(len(full) - 1):
        total += dist[full[k], full[k + 1]]
    return total

# 番号順に 1, 2, ..., 8 と回ったとき
route_by_number = [1, 2, 3, 4, 5, 6, 7, 8]
print("番号順に回ったときの道のり:", round(route_length(route_by_number, dist), 2))
```

`番号順に回ったときの道のり: 42.78` と出ます。

```python
fig, ax = plt.subplots(figsize=(5, 5))
draw_map(ax, points, route_by_number, title="番号順に回る（道のり 42.78）")
plt.show()
```

線が行ったり来たりして、遠回りに見えます。もっと短い回り方がありそうです。

### やってみよう

`route_by_number` を、`[8, 7, 6, 5, 4, 3, 2, 1]`（逆の順）にして、`route_length` を動かしてみましょう。道のりは、変わるでしょうか（お店に戻る回り方では、逆向きに回っても、通る線は同じなので、変わりません。42.78 のままのはずです）。確かめたら、`[1, 2, 3, 4, 5, 6, 7, 8]` に戻します。

## 全部の順番を試す

いちばん簡単な方法は、**考えられる順番を全部作って、それぞれの道のりを出し、いちばん短いものを選ぶ**ことです。順番を全部作るのが、`itertools.permutations` です。`itertools` は、Python に最初から入っているライブラリで（教材1 第1部 第9回「ライブラリを使う」と同じく、`import` して使います）、`permutations` は、並べる順番（**順列**）を 1 つずつ出してくれます。

まず、お客さんが 3 人（1〜3 番）のときで、動きを見ます。

```python
for route in itertools.permutations([1, 2, 3]):
    print(route, round(route_length(route, dist), 2))
```

3 人の並べ方は、3 × 2 × 1 = 6 通りで、次のように出ます。

```text
(1, 2, 3) 25.57
(1, 3, 2) 24.92
(2, 1, 3) 32.11
(2, 3, 1) 24.92
(3, 1, 2) 32.11
(3, 2, 1) 25.57
```

`(1, 3, 2)` と `(2, 3, 1)` は、同じ 24.92 です。逆向きに回っただけなので、同じ道のりになります（上の「やってみよう」と同じ話です）。`(1, 2, 3)` と `(3, 2, 1)`、`(2, 1, 3)` と `(3, 1, 2)` も同じです。順番は 6 通りですが、逆向きの 2 つずつが同じ回り方なので、違う回り方は 6 ÷ 2 = 3 通りで、いちばん短いのは 24.92 だと分かります。

これを、8 人（1〜8 番）でやってみます。`range(1, 9)` は 1 から 8 までの数です。`permutations` は、`for` で 1 つずつ取り出せます。いちばん短いものを覚えておく書き方は、教材1 第1部 第7回「繰り返し」の `for` と、第6回「条件分岐」の `if` の組み合わせです。

```python
def brute_force(dist):
    # 全部の順番を試して、いちばん短い回り方と、その道のりを返す
    best_route = None
    best_length = float("inf")   # 最初は「とても大きい数」にしておく
    for route in itertools.permutations(range(1, len(dist))):
        length = route_length(route, dist)
        if length < best_length:     # これまでで一番短ければ、覚えなおす
            best_length = length
            best_route = list(route)
    return best_route, best_length

best_route, best_length = brute_force(dist)
print("試した順番の数:", math.factorial(8))
print("いちばん短い道のり:", round(best_length, 2))
```

`math.factorial(8)` は、8 × 7 × 6 × … × 1 の計算で、8 人の並べ方が全部で何通りかを出します。`試した順番の数: 40320`、`いちばん短い道のり: 32.81` と出ます。40320 通りを試して、32.81 がいちばん短いと分かりました（逆向きの回り方も同じ道のりなので、`best_route` は、2 通りのうちのどちらかです。どちらでも、道のりは同じです）。番号順の 42.78 より、約 10 km 短くなりました。

数え方を確かめておきます。場所は、お店を入れて 9 か所ですが、出発と戻りはお店に決めているので、並べるのはお客さんの 8 人だけで、8! = 40320 通りです（9 か所なら (9 − 1)! 通り、と言うこともできます）。そのうち、逆向きに回る 2 つずつは同じ回り方なので、違う回り方は 40320 ÷ 2 = 20160 通りです。この回のコードは、逆向きも含めて 40320 通りを全部試しています（半分にしても、数が増える速さは、ほとんど変わりません）。

```python
fig, ax = plt.subplots(figsize=(5, 5))
draw_map(ax, points, best_route, title="全部試した、いちばん短い回り方（32.81）")
plt.show()
```

線が交わらない、自然な回り方になりました。この方法は、**必ず最適な（いちばん短い）答えが出ます**。

### やってみよう

`brute_force` を、お客さんが 6 人（お店と 6 人の 7 か所）の地図で動かしてみましょう。`dist` の先頭の 7 行 7 列だけを取り出して渡します。

```python
small_dist = dist[:7, :7]
small_route, small_length = brute_force(small_dist)
print(small_route, round(small_length, 2))
```

`range(1, len(dist))` が 7 か所分になり、6 人の並べ方（6 × 5 × 4 × 3 × 2 × 1 = 720 通り）が試されます。結果は、`[3, 2, 4, 1, 5, 6] 32.05` のように出ます（逆向きの回り方が出ることもあります）。`small_dist` は、このセルの中だけで使う変数なので、元に戻す操作は要りません。

## 人数が増えると、全部は試せない

人数が増えると、順番の数は、どうなるでしょうか。`n` 人の並べ方は、`n` の階乗（n × (n−1) × … × 1）通りです。1 人増えるたびに、`n` 倍になります。

仮に、コンピュータが 1 秒に 1 億通りを試せるとして（これは、考えやすくするための仮の数で、この教材のコードの速さではありません）、何人まで全部試せるかを計算します。

```python
rows = []
for n in [4, 8, 10, 12, 15, 20, 25]:
    count = math.factorial(n)         # n 人の並べ方の数
    seconds = count / 1e8             # 1 秒に 1 億通りとしたときの秒数
    rows.append({"人数": n, "順番の数": f"{count:,}", "かかる時間（秒）": f"{seconds:,.1f}"})

pd.DataFrame(rows)
```

`f"{count:,}"` は、数を 3 けたごとにカンマで区切った文字にする書き方で、`f"{seconds:,.1f}"` は、それに加えて小数 1 けたにします。次のような表が出ます。

| 人数 | 順番の数 | かかる時間（秒） |
| --- | --- | --- |
| 4 | 24 | 0.0 |
| 8 | 40,320 | 0.0 |
| 10 | 3,628,800 | 0.0 |
| 12 | 479,001,600 | 4.8 |
| 15 | 1,307,674,368,000 | 13,076.7 |
| 20 | 2,432,902,008,176,640,000 | 24,329,020,081.8 |
| 25 | 15,511,210,043,330,985,984,000,000 | 155,112,100,433,309,856.0 |

15 人なら約 3.6 時間（13,077 秒）ですが、20 人だと約 243 億秒、約 770 年かかります。25 人では、約 49 億年かかります。コンピュータが 1000 倍速くなっても、人数が 5 人増えると、順番の数は、それ以上に増えるので、追いつきません。**回る場所が少し増えるだけで、全部を試す方法は、使えなくなります。**

実際の配送では、1 台のトラックが 1 日に 30 軒、50 軒を回ることもあります。そこで、「いちばん短いことは保証できないが、短い回り方を、現実的な時間で見つける」方法が使われます。この回では、その、いちばん基本的な 2 つを使います。

### やってみよう

`for n in [4, 8, 10, 12, 15, 20, 25]` の `25` を `30` に変えて、表を作り直してみましょう（`30` の階乗は、30 桁を超える数になります）。数がどれだけ大きくなるかを見たら、`25` に戻します。

## 近い順に回る

1 つ目の方法は、**いま居る所から、まだ行っていない所のうち、いちばん近い所へ行く**ことを、繰り返すものです。「近い順に回る」ので、**最近傍法**（さいきんぼうほう）といいます。人が地図を見て考えるときの、自然なやり方でもあります。

```python
def nearest_neighbor(dist):
    # お店から出発して、いちばん近い未訪問の場所へ行くのを繰り返す
    remaining = list(range(1, len(dist)))   # まだ行っていない場所
    current = 0                             # いま居る場所（最初はお店）
    route = []
    while remaining:                        # 残りがあるあいだ繰り返す
        nearest = min(remaining, key=lambda j: dist[current, j])
        route.append(nearest)
        remaining.remove(nearest)
        current = nearest
    return route

nn_route = nearest_neighbor(dist)
print("近い順に回る:", nn_route)
print("道のり:", round(route_length(nn_route, dist), 2))
```

`min(remaining, key=lambda j: dist[current, j])` は、「`remaining` の中で、`dist[current, j]`（いま居る所からの道のり）がいちばん小さい `j`」を選ぶ書き方です。`lambda j: ...` は、その場で作る小さな関数で、ここでは「`j` を渡すと、いま居る所からの道のりを返す」という意味です（`min` が、`remaining` の 1 つ 1 つに対して、この関数で道のりを調べます）。

結果は、`近い順に回る: [7, 6, 5, 8, 3, 4, 2, 1]`、`道のり: 35.51` です。全部試した 32.81 より、約 2.7 km 長くなりましたが、全部試すよりずっと速く、順番が 8 人でも 80 人でも、すぐに答えが出ます（1 歩ごとに、残りの場所との道のりを見比べるだけなので、80 人でも、見比べる回数は 80 × 80 = 6400 回より少なくて済みます）。

```python
fig, ax = plt.subplots(figsize=(5, 5))
draw_map(ax, points, nn_route, title="近い順に回る（35.51）")
plt.show()
```

最初は近い所から順に進みますが、左下の隅にある 1 番が最後まで残ってしまい、そこから、お店まで 6.5 km の線で戻ることになりました。近い所を先に取りすぎて、あとで遠回りになる、というのが、この方法の弱点です。

### やってみよう

`nearest_neighbor` の出発を、お店（`current = 0`）ではなく、別の場所から始めると、どうなるでしょうか。ここでは、お店はそのままで、順番の最初を、1 番に決めてみます。

```python
# 最初に 1 番へ行ってから、あとは近い順に回る
remaining = [j for j in range(1, 9) if j != 1]
current = 1
route_from_1 = [1]
while remaining:
    nearest = min(remaining, key=lambda j: dist[current, j])
    route_from_1.append(nearest)
    remaining.remove(nearest)
    current = nearest
print(route_from_1, round(route_length(route_from_1, dist), 2))
```

`[j for j in range(1, 9) if j != 1]` は、1〜8 から 1 を除いたリスト（`[2, 3, ..., 8]`）を作る書き方です（教材1 第1部 第7回「繰り返し」の `for` を、リストを作る形で使っています）。`[1, 7, 6, 5, 8, 3, 4, 2] 36.18` と出て、35.51 より長くなります。最初の 1 歩を変えると、そのあとの全部が変わります。このセルは、`nn_route` を変えないので、元に戻す操作は要りません。

## 順番の一部を逆にして、改善する

2 つ目の方法は、**できあがった回り方を、少しずつ直して、短くする**ものです。直し方は、「回る順番の、ある部分を、逆向きにする」だけです。

たとえば、`[7, 6, 5, 8, 3, 4, 2, 1]` の、`3, 4, 2` の部分（左から数えて 4 番目〜6 番目。数え方は、0 から始まります）を逆にして、`[7, 6, 5, 8, 2, 4, 3, 1]` にします。逆にした結果の道のりが、短くなったら、その直しを採用します。遠回りになっていた所を、つなぎ直すことに当たります。この方法を、**2-opt**（ツー・オプト）といいます（「2 本の線をつなぎ直す」ので、この名前です）。

まず、この 1 回の直しを、確かめます。リストの一部を取り出す書き方（`route[4:7]`）と、逆にする書き方（`[::-1]`）は、教材1 第1部 第4回「リストとタプル」の続きで、`route[a:b]` は、`a` 番目から `b` の手前までです。`[::-1]` は、リストを後ろから順に並べ直したものを作ります（`[3, 4, 2][::-1]` は `[2, 4, 3]` です）。

```python
route = nn_route                                # [7, 6, 5, 8, 3, 4, 2, 1]
i, j = 4, 6                                     # 4 番目〜6 番目（数え方は 0 から）を逆にする
new_route = route[:i] + route[i:j + 1][::-1] + route[j + 1:]
print("直す前:", route, round(route_length(route, dist), 2))
print("直した後:", new_route, round(route_length(new_route, dist), 2))
```

`直す前: [7, 6, 5, 8, 3, 4, 2, 1] 35.51`、`直した後: [7, 6, 5, 8, 2, 4, 3, 1] 33.44` と出ます。35.51 が 33.44 に短くなりました。この 1 回の直しで、約 2 km 短くなっています。

これを、**「どの直しをしても、短くならない」状態になるまで**、順番の組み合わせ（`i` と `j`）を全部試して、繰り返します。

```python
def two_opt(route, dist):
    # 順番の一部を逆にして、短くなるあいだ直し続ける。直した回数も返す
    route = list(route)
    count = 0
    improved = True
    while improved:
        improved = False
        for i in range(len(route) - 1):
            for j in range(i + 1, len(route)):
                new_route = route[:i] + route[i:j + 1][::-1] + route[j + 1:]
                if route_length(new_route, dist) < route_length(route, dist) - 1e-9:
                    route = new_route       # 短くなったので、直しを採用する
                    count += 1
                    improved = True
    return route, count

opt2_route, opt2_count = two_opt(nn_route, dist)
print("直した後:", opt2_route)
print("直した回数:", opt2_count)
print("道のり:", round(route_length(opt2_route, dist), 2))
```

`- 1e-9` は、小数の計算の、ごくわずかな誤差で「短くなった」と勘違いしないための工夫です。`直した回数: 2`、`道のり: 33.15` と出ます。近い順の 35.51 から、2 回の直しで 33.15 まで短くなりました。

```python
fig, axes = plt.subplots(1, 3, figsize=(13, 4.5))
draw_map(axes[0], points, nn_route, title="近い順に回る（35.51）")
draw_map(axes[1], points, opt2_route, title="2-opt で直した（33.15）")
draw_map(axes[2], points, best_route, title="全部試した（32.81）")
plt.show()
```

3 つを並べて、近い順に回った図と、2-opt で直した図の線の違いを見てみましょう。全部試した図に、少しずつ近づいているのが分かります。

### やってみよう

`two_opt` の入り口を、`nn_route` ではなく、番号順の `route_by_number` にして、動かしてみましょう。直す回数と、最後の道のりは、どうなるでしょうか。出発点の順番が違うと、同じ方法でも、行き着く先が変わることがあります。

```python
r, c = two_opt(route_by_number, dist)
print(r, c, round(route_length(r, dist), 2))
```

結果は、`[7, 6, 5, 1, 4, 2, 3, 8]`、直した回数 4、道のり 34.06 です（近い順から始めた 33.15 より長く、出発点で行き着く先が変わりました）。結果を受け取る変数は、本文の `opt2_route` ではなく別の名前（`r`、`c`）にするので、本文の変数は変わりません。

## 見つけた回り方は、最適とは限らない

3 つの方法の結果を、表にまとめて比べます。

```python
result = pd.DataFrame({
    "方法": ["番号順", "近い順に回る", "近い順 + 2-opt", "全部試す"],
    "道のり": [
        route_length(route_by_number, dist),
        route_length(nn_route, dist),
        route_length(opt2_route, dist),
        best_length,
    ],
})
result["道のり"] = result["道のり"].round(2)
result["全部試した場合との差"] = (result["道のり"] - result["道のり"].min()).round(2)
result
```

次のような表が出ます。

| 方法 | 道のり | 全部試した場合との差 |
| --- | --- | --- |
| 番号順 | 42.78 | 9.97 |
| 近い順に回る | 35.51 | 2.70 |
| 近い順 + 2-opt | 33.15 | 0.34 |
| 全部試す | 32.81 | 0.00 |

2-opt を使うと、全部試した 32.81 に、かなり近づきました。それでも、**33.15 は、32.81 には届いていません**。2-opt は、「どの 1 回の直しでも、もう短くならない」ところで止まります。教材9 第5回「最適化の入り口」の言葉でいえば、**局所解**で止まる、ということです。しかし、全部試した答えは、2 か所以上を同時に変えないと、たどり着けない所にあることがあります。つまり、**この回の 2 つの方法は、いつも最適な答えを出すとは限らない**、ということです。こういう、「よさそうな答えを、速く見つける」方法を、**ヒューリスティクス**（発見的な方法）といいます。

ここで大事なのは、次の 3 点です。

- 全部試せるなら、最適な答えが得られる。ただし、人数が増えると、試せなくなる
- 近い順に回る方法や 2-opt は、速いが、最適とは限らない。どれだけ最適に近いかは、全部試せる小さな例で確かめられる
- 全部試せない大きな問題では、最適との差は分からない。出てきた答えは、「いまのところ、よい答え」として使う

### やってみよう

全部試した答えとの差を、別の地図で見てみましょう。次のセルは、別の地図（乱数の値を `14` にしたもの）で、同じ 3 つの方法を動かします。

```python
points_b = np.random.default_rng(14).uniform(0, 10, (9, 2)).round(1)
dist_b = make_dist(points_b)
route_b, length_b = brute_force(dist_b)
nn_b = nearest_neighbor(dist_b)
opt2_b, _ = two_opt(nn_b, dist_b)
print("全部試す:", round(length_b, 2))
print("近い順:", round(route_length(nn_b, dist_b), 2))
print("近い順 + 2-opt:", round(route_length(opt2_b, dist_b), 2))
```

`opt2_b, _ = ...` の `_` は、「受け取るが使わない値」（ここでは直した回数）を入れておく変数名です。`全部試す: 23.6`、`近い順: 25.58`、`近い順 + 2-opt: 23.75` と出ます。この地図でも、2-opt は、全部試した 23.60 には、わずかに届きません。このセルは、`points_b`、`dist_b` など別の名前を使っているので、本文の `points` と `dist` は変わらず、元に戻す操作は要りません。

## 実例：12 軒の配送の日

お店と、12 軒のお客さんの日を考えます。12 人の順番は、12! = 479,001,600 通りです。上の表の仮の速さなら約 4.8 秒ですが、この回のコード（Python で 1 通りずつ道のりを数える書き方）で全部試すと、とても長くかかります。そこで、全部は試さずに、近い順 + 2-opt を使います。

さらに、2-opt の結果は、出発の順番で変わるので、**ばらばらの順番から 2-opt を 30 回始めて、いちばん短かったものを採用**します（乱数は固定します）。

```python
rng_b = np.random.default_rng(5)
points13 = rng_b.uniform(0, 10, (13, 2)).round(1)   # 13 か所（0 番がお店）
dist13 = make_dist(points13)

# 近い順 + 2-opt
nn13 = nearest_neighbor(dist13)
opt2_13, _ = two_opt(nn13, dist13)
print("近い順:", round(route_length(nn13, dist13), 2))
print("近い順 + 2-opt:", round(route_length(opt2_13, dist13), 2))

# ばらばらの順番から 2-opt を 30 回始めて、いちばん短いものを採用
rng_start = np.random.default_rng(0)
best13 = opt2_13
best13_length = route_length(opt2_13, dist13)
for _ in range(30):
    start = rng_start.permutation(range(1, 13)).tolist()   # ばらばらの出発の順番
    route_k, _ = two_opt(start, dist13)
    length_k = route_length(route_k, dist13)
    if length_k < best13_length:
        best13, best13_length = route_k, length_k
print("30 回の出発のうち、いちばん短い道のり:", round(best13_length, 2))
```

`rng_start.permutation(range(1, 13))` は、1〜12 の数をばらばらの順に並べ替えたものを作り、`.tolist()` で、NumPy の配列を、ふつうのリストに直しています。`for _ in range(30)` の `_` は、「何回目か」を使わないときの変数名です。

`近い順: 41.66`、`近い順 + 2-opt: 37.42`、`30 回の出発のうち、いちばん短い道のり: 37.42` と出ます。近い順の 41.66 から、2-opt で 37.42 へ、約 4.2 km 短くなりました。30 回やり直しても、37.42 より短い回り方は、見つかりませんでした。

```python
fig, axes = plt.subplots(1, 2, figsize=(10, 5))
draw_map(axes[0], points13, nn13, title="近い順に回る（41.66）")
draw_map(axes[1], points13, best13, title="2-opt で直した（37.42）")
plt.show()
```

ただし、37.42 が最適かどうかは、この方法では分かりません。全部試した答えとの差は、人数が多いと、確かめられないからです。実際の配送では、ここで見た「最適とは限らないが、短い」回り方を、そのまま使うことが多く、まだ短くできそうなら、別の出発の順番から試す回数を増やしたり、ほかの方法を調べたりします。

### やってみよう

`range(30)` を `range(100)` に変えて、30 回を 100 回にしてみましょう。道のりは、37.42 より短くなるでしょうか（手元では、37.42 のままでした。ただし、100 回やっても短い回り方が見つからなかったことは、37.42 が最適だという証明にはなりません。「この探し方では、これ以上は見つからなかった」というだけです）。動かし終わったら、`range(30)` に戻します。

## 例題

### 問1（コードを少し変える）

本文の地図（`points`、`dist`）で、お客さんを 5 人（1〜5 番）だけにします（`dist` の先頭の 6 行 6 列を使います）。全部試して、いちばん短い道のりを出してください。試す順番の数も、`math.factorial` で出してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「初心者です。Python で、距離表（二次元の配列）の先頭の 6 行 6 列だけを取り出して使いたいです。答えは言わずに、取り出し方のヒントを 1 つだけください。」

### 問2（コードを少し変える）

本文の地図で、近い順に回る方法の結果（`nn_route`）の道のりを、「お店の戻りを入れない」場合（最後の客から、お店に戻らない、片道）で出してください。`route_length` の合計から、最後の「お店へ戻る」道のりを引くだけで、確かめられます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「初心者です。route_length で、お店へ戻る最後の区間だけを除いた道のりを出したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問3（自分で書く）

本文の地図で、**ばらばらの順番を 200 回作って、いちばん短いものを採用する**方法を書いて、道のりを出してください（乱数は `np.random.default_rng(1)` で固定し、順番は `rng.permutation(range(1, 9))` で作ります）。近い順（35.51）や、2-opt（33.15）、全部試した答え（32.81）と、比べてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「初心者です。Python で、乱数で作った順番を 200 回試して、いちばん短い道のりのものを覚えておく書き方を知りたいです。答えは言わずに、ヒントを 1 つだけください。」

### 問4（自分で書く）

本文の「やってみよう」で使った別の地図（`np.random.default_rng(14).uniform(0, 10, (9, 2)).round(1)`）で、近い順に回る方法の結果から、2-opt で直す前と後の、2 つの図を、横に並べて描いてください。それぞれの道のりも、図の題に入れてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「初心者です。matplotlib で、2 つの図を横に並べて、それぞれに題を付けたいです。答えは言わずに、plt.subplots の使い方のヒントを 1 つだけください。」

## この回のポイント

- 配送の回る順番を決める問題は、順番を変えると道のりが変わる。回る場所の座標から距離表を作り、順番を渡すと道のりを返す関数を作ると、いろいろな方法を、同じ物差しで比べられる
- 順番を全部試す（`itertools.permutations`）と、必ず最適な答えが出る。ただし、`n` 人の順番は、`n` の階乗通りに増えるので、人数が少し増えただけで、試せなくなる
- 近い順に回る方法や、順番の一部を逆にして改善する方法（2-opt）は、速く、かなり短い回り方を見つけるが、最適とは限らない。全部試せる小さな例で、どれだけ最適に近いかを確かめておき、大きな問題では、出てきた答えを「いまのところ、よい答え」として使う

## 解答

### 問1の解答

```python
small_dist = dist[:6, :6]                 # お店 + お客さん 5 人
small_route, small_length = brute_force(small_dist)
print("試す順番の数:", math.factorial(5))
print("いちばん短い道のり:", round(small_length, 2))
```

`試す順番の数: 120`、`いちばん短い道のり: 31.54` と出ます。`dist[:6, :6]` は、行と列のどちらも、先頭の 6 つ（0〜5 番）を取り出す書き方で、`brute_force` は、`len(dist)` から人数を決めるので、そのまま使えます。

### 問2の解答

```python
full_length = route_length(nn_route, dist)
last_leg = dist[nn_route[-1], 0]          # 最後の客から、お店へ戻る道のり
print("戻りを入れた道のり:", round(full_length, 2))
print("片道の道のり:", round(full_length - last_leg, 2))
```

`戻りを入れた道のり: 35.51`、`片道の道のり: 29.01` と出ます。`nn_route[-1]` は、最後に回る客の番号（1 番）で、`dist[1, 0]` が、お店へ戻る道のり（6.5）です。

### 問3の解答

```python
rng3 = np.random.default_rng(1)
best_random_length = float("inf")
for _ in range(200):
    r = rng3.permutation(range(1, 9)).tolist()
    length = route_length(r, dist)
    if length < best_random_length:
        best_random_length = length
print("ばらばらの順番 200 回のうち、いちばん短い道のり:", round(best_random_length, 2))
```

`ばらばらの順番 200 回のうち、いちばん短い道のり: 35.68` と出ます。近い順（35.51）には、わずかに及ばず、2-opt（33.15）や全部試した答え（32.81）よりも、かなり長くなりました。全部で 40320 通りのうちの 200 通りだけなので、運しだいです。乱数の値を変えれば、結果も変わります。

### 問4の解答

```python
points_b = np.random.default_rng(14).uniform(0, 10, (9, 2)).round(1)
dist_b = make_dist(points_b)
nn_b = nearest_neighbor(dist_b)
opt2_b, _ = two_opt(nn_b, dist_b)

fig, axes = plt.subplots(1, 2, figsize=(10, 5))
draw_map(axes[0], points_b, nn_b, title=f"近い順に回る（{route_length(nn_b, dist_b):.2f}）")
draw_map(axes[1], points_b, opt2_b, title=f"2-opt で直した（{route_length(opt2_b, dist_b):.2f}）")
plt.show()
```

題には、`近い順に回る（25.58）` と `2-opt で直した（23.75）` と出ます。`f"...{式:.2f}"` は、数を小数 2 けたで文字に入れる書き方です。`draw_map` は、本文のものをそのまま使っています。

もっと知りたい人へ：全部の順番を試すやり方は教材7 第4回「全探索」、その場でいちばん良さそうなものを選んでいく「近い順に回る」の考え方は教材7 第21回「貪欲法」で、詳しく扱います。

次の回：第9回「需要を予測して在庫を決める」
