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

# 教材12「つながりを分析する」第4回　ネットワークを描く

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/12_network/04_draw_network.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 点の置き場所を `spring_layout` で計算し、`seed` を決めて、毎回同じ配置で描ける
- 点の大きさ・色、線の太さに、次数や所属、重みを割り当てて描ける
- 日本語の名前を、図の中に表示できる
- 同じネットワークでも、描き方で見え方が変わることに気づいて、描き方を選べる

## 先に済ませておく回

- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」
- 教材12 第1回「この教材での AI の使い方」
- 教材12 第2回「ネットワークとは」
- 教材12 第3回「データからネットワークを作る」

## 準備

図の中で日本語を使うために、`matplotlib-fontja` を入れます（数秒から数十秒かかることがあります）。教材1 第1部 第12回「グラフ」で日本語のグラフを描くときと同じ準備です。

```python
!pip install matplotlib-fontja
```

```python
import matplotlib.pyplot as plt
import matplotlib_fontja   # 図で日本語を表示するため
import networkx as nx
import numpy as np
```

第2回「ネットワークとは」と同じ、5人のネットワークを作っておきます。

```python
G = nx.Graph()
G.add_edges_from([("A", "B"), ("A", "C"), ("A", "D"), ("B", "C"), ("D", "E")])
print(G.number_of_nodes(), G.number_of_edges())
```

`5 5` と出ます。

## 点の置き場所を決める

第2回「ネットワークとは」と第3回「データからネットワークを作る」では、点の置き場所を `pos = {"A": (0, 0), ...}` と、手で書きました。5人なら手で書けますが、点が10個、100個になると無理です。そこで、**置き場所を計算してくれる関数**を使います。

その代表が `nx.spring_layout` です。線で結ばれた点どうしはばね（spring）のように引き合い、どの2点も互いに押し合う、という力を考えて、力がつり合うあたりに点を置きます。そのため、線で結ばれた点は近くに、結ばれていない点は離れて置かれやすくなります。

```python
pos = nx.spring_layout(G, seed=0)

print(pos["A"])
nx.draw(G, pos, with_labels=True, node_color="lightyellow", edgecolors="gray")
plt.show()
```

`pos["A"]` は、`A` の置き場所を表す、2つの数の並び（x と y）で、`[-0.17228536 -0.1063947 ]` と出ます。図には、`D` と `E` が右上に伸び、`A`、`B`、`C` の三角形が左下にある、5つの点の図が出ます。

`spring_layout` は、点の最初の置き場所を乱数で決めてから計算します。そのため、`seed` を決めないと、**実行するたびに置き場所が変わる**ことがあります。`seed` は、乱数の出方を決める数です（教材1 第1部 第10回「NumPy」の `np.random.default_rng(0)` の `0` と同じ考え方です）。同じ `seed` なら、同じ置き場所になります。

```python
pos_a = nx.spring_layout(G, seed=0)
pos_b = nx.spring_layout(G, seed=0)
print(all(np.allclose(pos_a[n], pos_b[n]) for n in G.nodes))
```

`True` と出ます。`np.allclose` は、2つの数の並びが（ほぼ）同じかを調べる関数で、5つの点のすべてで同じだったということです。**図を描くときは、`seed` を決めておく**のが基本です。本文の説明と、自分の手元の図がずれないようにするためです。

`seed` を変えると、同じネットワークでも、置き場所が変わります。3つの `seed` で並べて描いてみます。`plt.subplots(1, 3)` は、図を横に3つ並べるための入れ物を作る書き方です（教材1 第1部 第12回「グラフ」で習った書き方の続きです）。

```python
fig, axes = plt.subplots(1, 3, figsize=(12, 3.5))

for ax, s in zip(axes, [0, 1, 2]):
    pos_s = nx.spring_layout(G, seed=s)
    nx.draw(G, pos_s, with_labels=True, node_color="lightyellow", edgecolors="gray", ax=ax)
    ax.set_title(f"seed={s}")

plt.show()
```

`seed` が `0`、`1`、`2` の3つの図が、横に並んで出ます。どれも `A` から `D`、`B`、`C` へ線が出て、`D` から `E` へ線が伸びる、同じつながりの図です。ただし、点の位置や向きは、図ごとに違います（`seed=2` では、左右が入れ替わったような図になります）。**置き場所は、つながりを見やすくするために計算で決めたもので、座標の値や向きそのものに意味はありません**。意味があるのは、第2回「ネットワークとは」で見たとおり、どの点とどの点が線でつながっているかです。

### やってみよう

`seed` の `[0, 1, 2]` を `[10, 20, 30]` に変えて、図を描き直しましょう。どの図でも、`A` に3本、`E` に1本の線がつながっているのを確かめてください。確かめたら、`[0, 1, 2]` に戻します。

## 配置のしかたを選ぶ

置き場所の決め方は、`spring_layout` のほかにもあります。ここでは、あとの実例で使う、12人のネットワークを作って、3つの決め方を比べます。

12人は、2つの部活（`テニス部` と `文芸部`）に6人ずついて、メッセージを送り合った回数が、線の重みになっています（人の名前は架空です）。

```python
edges = [
    # テニス部の中
    ("さくら", "はると", 8), ("さくら", "みお", 5), ("さくら", "そうた", 3),
    ("はると", "みお", 6), ("みお", "ひなた", 2), ("そうた", "りく", 4),
    ("ひなた", "りく", 7), ("さくら", "ひなた", 1),
    # 文芸部の中
    ("ゆい", "けんと", 9), ("ゆい", "あおい", 4), ("けんと", "あおい", 6),
    ("あおい", "だいち", 3), ("だいち", "なな", 5), ("なな", "こうき", 2),
    ("ゆい", "なな", 1),
    # 部活をまたぐ線
    ("みお", "ゆい", 2), ("りく", "こうき", 1),
]

N = nx.Graph()
N.add_weighted_edges_from(edges)   # (点, 点, 重み) の3つ組から作る（第2回「ネットワークとは」）

club = {
    "さくら": "テニス部", "はると": "テニス部", "みお": "テニス部",
    "そうた": "テニス部", "ひなた": "テニス部", "りく": "テニス部",
    "ゆい": "文芸部", "けんと": "文芸部", "あおい": "文芸部",
    "だいち": "文芸部", "なな": "文芸部", "こうき": "文芸部",
}

print(N.number_of_nodes(), N.number_of_edges())
print(nx.is_connected(N))
print(dict(N.degree))
```

`12 17`、`True`、`{'さくら': 4, 'はると': 2, 'みお': 4, 'そうた': 2, 'ひなた': 3, 'りく': 3, 'ゆい': 4, 'けんと': 2, 'あおい': 3, 'だいち': 2, 'なな': 3, 'こうき': 2}` が出ます。12人、17本の線で、全員がつながっています。`club` は、人の名前から部活への対応を表す辞書です（教材1 第1部 第5回「辞書と集合」）。

日本語の名前を、点のラベルとして表示するには、注意が1つあります。`nx.draw` の `with_labels=True` のまま描くと、日本語が文字化けして、四角が並ぶことがあります。`matplotlib_fontja` を入れても、ネットワークのラベルには、使う書体を `font_family` で教える必要があります。今使っている日本語の書体の名前は、`plt.rcParams["font.family"][0]` で取り出せます。

```python
jp_font = plt.rcParams["font.family"][0]   # matplotlib_fontja が決めた、日本語の書体の名前
print(jp_font)
```

`IPAexGothic` と出ます。`matplotlib_fontja` が入れて使えるようにした日本語の書体の名前です。NetworkX のラベルは、何も指定しないと `"sans-serif"`（英字向けの書体の決め方）で描かれ、この書体の設定が使われないため、`font_family=jp_font` と指定します。Colab でも同じ書き方で表示できます。

次の3つの決め方で、同じ `N` を描きます。

- `spring_layout`：線で結ばれた点どうしが近づく（重みがあると、重みが大きい線ほど強く引き合う）。いちばんよく使う
- `circular_layout`：点を円周に等間隔で並べる。つながりに関係なく、並べる順番だけで決まる
- `kamada_kawai_layout`：2点の間をたどるのに必要な線の数が、図の上での距離に近くなるように決める（`weight=None` を付けたとき。下の注意を見てください）

```python
layouts = {
    "spring_layout": nx.spring_layout(N, seed=0),
    "circular_layout": nx.circular_layout(N),
    "kamada_kawai_layout": nx.kamada_kawai_layout(N, weight=None),   # 重みを使わない
}

fig, axes = plt.subplots(1, 3, figsize=(15, 5))

for ax, (name, pos_l) in zip(axes, layouts.items()):
    nx.draw(N, pos_l, with_labels=True, font_family=jp_font, font_size=9,
            node_color="lightyellow", edgecolors="gray", node_size=900, ax=ax)
    ax.set_title(name)

plt.show()
```

3つの図が横に並んで出ます。左の `spring_layout` では、12人が輪のように並び、テニス部の6人は右下に、文芸部の6人は左上に、それぞれ固まります。真ん中の `circular_layout` では、12人が円の上に並び、線が円の中を何本も横切ります。右の `kamada_kawai_layout` では、テニス部が上、文芸部が下に分かれ、線の交差が少ない、読みやすい図になります。このように、配置の決め方によって、読みやすさが変わります。名前は、どの図でも日本語で表示されています。

`circular_layout` は、点の並べ方（`N.nodes` の順番）で決まるので、`seed` は要りません。`kamada_kawai_layout` も、`seed` なしで、同じ結果が出ます（`kamada_kawai_layout` は、内部で NumPy と SciPy という計算の道具を使います。Colab には最初から入っています）。

**注意**：`kamada_kawai_layout` は、`weight=None` を付けないと、重みを「線の長さ」として使います。`N` の重みはメッセージの回数なので、メッセージが多い2人ほど遠くに置かれ、意味が逆になります（試しに `weight=None` を消して描くと、点が重なり合った、読みにくい図になります）。一方、`spring_layout` は、重みを「引き合う強さ」として使うので、メッセージが多い2人ほど近くに置かれます。同じ重みでも、配置の決め方によって使われ方が違うので、重みの意味に合わせて選びます。

### やってみよう

`layouts` の辞書に、`"shell_layout": nx.shell_layout(N)` を足して、`plt.subplots(1, 3, ...)` を `plt.subplots(1, 4, figsize=(20, 5))` に変え、4つ並べましょう。`shell_layout` も円の上に点を並べる決め方です。確かめたら、足した1行を消して、`1, 3` と `figsize=(15, 5)` に戻します。

## 大きさと色で、情報を載せる

図の点や線には、大きさや色、太さを付けられます。この「見た目」に、データの中身を割り当てると、1枚の図にたくさんの情報が載ります。

- 点の**大きさ**：次数（つながりの数）
- 点の**色**：所属（どの部活か）
- 線の**太さ**：重み（メッセージの回数）

大きさや色を、点ごとに別々にするときは、**点の順番に並べたリスト**を渡します。順番は `N.nodes` の順番です。ここからは、点・線・ラベルを別々に描く `nx.draw_networkx_nodes`、`nx.draw_networkx_edges`、`nx.draw_networkx_labels` を使います。1つずつ描いて重ねるので、細かく指定できます。

```python
pos = nx.spring_layout(N, seed=0)

degrees = dict(N.degree)
sizes = [degrees[n] * 300 for n in N.nodes]                    # 次数 × 300 を、点の大きさにする
colors = ["tomato" if club[n] == "テニス部" else "skyblue" for n in N.nodes]
widths = [round(N[u][v]["weight"] * 0.8, 1) for u, v in N.edges]   # 重み × 0.8 を、線の太さにする

print(sizes[:4])
print(colors[:4])
print(widths[:4])
```

`[1200, 600, 1200, 600]`、`['tomato', 'tomato', 'tomato', 'tomato']`、`[6.4, 4.0, 2.4, 0.8]` が出ます。`N.nodes` の最初の4人は、`さくら`、`はると`、`みお`、`そうた` で、次数が `4`、`2`、`4`、`2` なので、大きさは `1200`、`600`、`1200`、`600` です。線の太さは、`N.edges` の順で、`さくら` から出る4本（重みが `8`、`5`、`3`、`1`）の、`0.8` 倍が並んでいます。

`colors` の行は、1行で書く条件式（教材1 第1部 第6回「条件分岐」）を、リスト内包表記（同じ第1部の第7回「繰り返し」）の中で使ったものです。`N.nodes` から1人ずつ `n` に取り出し、部活が `テニス部` なら `"tomato"`（赤）、そうでなければ `"skyblue"`（水色）を、リストに並べます。

```python
fig, ax = plt.subplots(figsize=(8, 6))

nx.draw_networkx_edges(N, pos, width=widths, edge_color="gray", ax=ax)
nx.draw_networkx_nodes(N, pos, node_size=sizes, node_color=colors, edgecolors="white", ax=ax)
nx.draw_networkx_labels(N, pos, font_family=jp_font, font_size=10, ax=ax)

ax.set_title("点の大きさ＝次数、色＝部活（赤：テニス部、青：文芸部）、線の太さ＝メッセージ数")
ax.axis("off")   # 軸を消す
plt.show()
```

右下に赤い6人（テニス部）、左上に青い6人（文芸部）が固まった図が出ます。大きな点は、`さくら`、`みお`、`ゆい` の3人で、次数が `4` です。いちばん太い線は、文芸部の `ゆい` と `けんと` の間（9通）で、そのつぎに、テニス部の `さくら` と `はると` の間（8通）が太く描かれます。部活をまたぐ `みお` と `ゆい`、`りく` と `こうき` の線は、細い線です。

この図からは、「部活の中では、メッセージのやりとりが多く、部活をまたぐ線は、少なく細い」ことが読み取れます。

色は、数に割り当てることもできます。次数の大小を、色の濃さで表します。

```python
fig, ax = plt.subplots(figsize=(8, 6))

deg_values = [degrees[n] for n in N.nodes]

nx.draw_networkx_edges(N, pos, edge_color="lightgray", ax=ax)
nodes = nx.draw_networkx_nodes(N, pos, node_size=700, node_color=deg_values,
                               cmap=plt.cm.Blues, vmin=0, vmax=6, edgecolors="gray", ax=ax)
nx.draw_networkx_labels(N, pos, font_family=jp_font, font_size=10, ax=ax)

plt.colorbar(nodes, ax=ax, label="次数")   # 色と数の対応を、横に付ける
ax.set_title("点の色の濃さ＝次数")
ax.axis("off")
plt.show()
```

いちばん濃い青の点が次数 `4` の `さくら`、`みお`、`ゆい` の3人、いちばん薄い青の点が次数 `2` の5人、その間の色の点が次数 `3` の4人、という図が出ます。右側に、色と次数の対応を示す棒（**カラーバー**）が付きます。`cmap` は、数を色に変える色の並びで、`vmin=0, vmax=6` は「`0` を一番薄い色、`6` を一番濃い色にする」という指定です。次数は最大でも `4` ですが、`4` を一番濃い色にすると、点の上の黒い名前が読めなくなるので、上の端を `6` にして、`4` の点を中くらいの濃さの青にしています。

**色や大きさを使うときは、何を表しているかを、図の中か、すぐそばに必ず書きます**。凡例（説明）のない図は、見た人に、何も伝わりません。

### やってみよう

`sizes` を作る行の `* 300` を `* 100` に変えて、図を描き直しましょう。点の大きさが小さくなって、ラベルが点からはみ出すことを確かめてください。確かめたら、`* 300` に戻します（戻したら、`sizes` を作るセルと、そのすぐ下の図のセルを、もう一度動かします）。

## 描き方で、印象が変わる

同じネットワークでも、描き方で、見た人の受ける印象は変わります。ここでは、2つの例を見ます。

1つ目は、**大きさの付け方**です。次数に比例させた点の大きさと、次数を3乗した点の大きさで、同じ `N` を描いてみます。

```python
pos = nx.spring_layout(N, seed=0)

fig, axes = plt.subplots(1, 2, figsize=(12, 5))

size_plans = {
    "次数に比例（次数 × 250）": [degrees[n] * 250 for n in N.nodes],
    "次数を3乗（次数の3乗 × 20）": [degrees[n] ** 3 * 20 for n in N.nodes],
}

for ax, (title, sz) in zip(axes, size_plans.items()):
    nx.draw_networkx_edges(N, pos, edge_color="lightgray", ax=ax)
    nx.draw_networkx_nodes(N, pos, node_size=sz, node_color="lightyellow", edgecolors="gray", ax=ax)
    nx.draw_networkx_labels(N, pos, font_family=jp_font, font_size=9, ax=ax)
    ax.set_title(title)
    ax.axis("off")

plt.show()
print(sorted(set(degrees.values())))
print([d * 250 for d in sorted(set(degrees.values()))])
print([d ** 3 * 20 for d in sorted(set(degrees.values()))])
```

左右に、同じ配置で、点の大きさだけが違う2つの図が出ます（`node_size` は点の面積です）。続けて、`[2, 3, 4]`、`[500, 750, 1000]`、`[160, 540, 1280]` が出ます。次数が `2` と `4` の点では、左の図では大きさが2倍ですが、右の図では8倍です。右の図では、次数が `4` の3人だけが、ずっと大きく見えて、「この3人が飛び抜けている」という印象になります。実際の次数の差は、`2` と `4` の、2倍だけです。

2つ目は、**置き場所の決め方**です。同じ `N` を、`spring_layout` と `circular_layout` で描いた図（さきほどの3つの図）は、見た目がまったく違いました。`spring_layout` では2つの部活が左上と右下に固まったので、「2つのグループに分かれている」と見えます。`circular_layout` では、`N.nodes` の順番に並べるだけなので、同じ部活の人が円の同じ側に並びますが、線が円の中を何本も横切って、つながりの様子が読み取りにくくなります。

どちらも、同じデータの、正しい図です。だからこそ、**図の印象だけで、「このネットワークは、こういうものだ」と言い切らない**ようにします。

- 点の大きさ、色の濃さは、数の差を、大きく見せることも、小さく見せることもできる。何を割り当て、どんな倍率にしたかを書いておく
- 置き場所は、計算で決めたもので、`seed` や配置の決め方で変わる。**置き場所の近さ・遠さを、そのまま「仲のよさ」と読まない**。つながりの有無は、線で見る
- 図は、数で確かめる前の、見当をつけるための道具にする。「`さくら`、`みお`、`ゆい` の次数が大きい」は、`N.degree` の数字で確かめる

### やってみよう

`size_plans` の右の `** 3 * 20` を `** 2 * 70` に変えて、図を描き直しましょう。次数が `2` の点が `280`、`4` の点が `1120` になって、差は `4` 倍になります（印象が、3乗のときと、比例のときの間になります）。確かめたら、`** 3 * 20` に戻します。

## 実例：部活をまたぐ人を探す

ここまでの道具を合わせて、12人のネットワークから、**部活をまたぐ人**を探します。部活をまたぐ線は、`みお` と `ゆい`、`りく` と `こうき` の2本です。コードでも、見つけられます。

```python
cross = [(u, v) for u, v in N.edges if club[u] != club[v]]   # 両端の部活が違う線だけ取り出す
print(cross)

cross_people = sorted({n for edge in cross for n in edge})   # 集合で、重なりを除く
print(cross_people)

N_cut = N.copy()
N_cut.remove_edges_from(cross)   # またぐ線を取り除いた写し
print(nx.is_connected(N_cut), len(list(nx.connected_components(N_cut))))
```

`[('みお', 'ゆい'), ('りく', 'こうき')]` と、`['こうき', 'みお', 'ゆい', 'りく']`、`False 2` が出ます。`{n for edge in cross for n in edge}` は、線の両端の名前を、集合（教材1 第1部 第5回「辞書と集合」）に集める書き方です。`N_cut` は、またぐ2本の線を取り除いた写しで、第2回「ネットワークとは」の `nx.is_connected` と `nx.connected_components`（かたまりの数は `len(list(...))` で数えます）を使うと、つながっていない、2つのかたまりに分かれたと分かります。部活をまたぐ線の端にいるのは、`こうき`、`みお`、`ゆい`、`りく` の4人です。

この4人を、図の上で目立たせます。点の縁（ふち）を、太くて黒い線にします。部活は色、次数は大きさ、メッセージ数は線の太さ、部活をまたぐ線は破線にします。

```python
pos = nx.spring_layout(N, seed=0)

in_club = [(u, v) for u, v in N.edges if club[u] == club[v]]   # 部活の中の線
cross_w = [N[u][v]["weight"] * 0.8 for u, v in cross]
in_w = [N[u][v]["weight"] * 0.8 for u, v in in_club]

edge_color = "gray"
node_lw = [3 if n in cross_people else 0.5 for n in N.nodes]   # またぐ人の縁を太くする

fig, ax = plt.subplots(figsize=(9, 6.5))

nx.draw_networkx_edges(N, pos, edgelist=in_club, width=in_w, edge_color=edge_color, ax=ax)
nx.draw_networkx_edges(N, pos, edgelist=cross, width=cross_w, edge_color="black", style="dashed", ax=ax)
nx.draw_networkx_nodes(N, pos, node_size=sizes, node_color=colors,
                       edgecolors="black", linewidths=node_lw, ax=ax)
nx.draw_networkx_labels(N, pos, font_family=jp_font, font_size=10, ax=ax)

ax.set_title("縁が太い人と破線：部活をまたぐ線がある人（大きさ＝次数、色＝部活、太さ＝メッセージ数）")
ax.axis("off")
plt.show()

print(len(in_club), len(cross), len(in_club) + len(cross) == N.number_of_edges())
print(sum(N[u][v]["weight"] for u, v in in_club), sum(N[u][v]["weight"] for u, v in cross))
```

右下に赤（テニス部）、左上に青（文芸部）が固まった図が出ます。縁が太く黒いのは、`みお`、`ゆい`、`りく`、`こうき` の4人です。部活をまたぐ2本の線は、細い黒の破線で、両端の2人を結びます。続けて、`15 2 True` と、`66 3` が出ます。線は、部活の中が15本、またぐものが2本で、合計は17本です。メッセージの数は、部活の中の合計が `66`、またぐものの合計が `3`（`2` と `1`）です。

読めることを、数字で確かめながら整理します。

- 12人のうち、部活をまたぐ線がある人は4人で、またぐ線は2本しかない
- メッセージの数は、部活の中が `66`、またぐものが `3` で、またぐものはごくわずか
- またぐ2本の線を取り除くと、12人は2つのかたまりに分かれる（`False 2`）。この2本が、部活どうしをつないでいる

ただし、この図で2つの部活が離れて見えるのは、`spring_layout` が、線で結ばれた人どうしを近づけた結果です。**部活で分かれて見えるのは、線のつなぎ方が、そう作られているから**です。置き場所は線のつなぎ方から計算した目安で、`seed` を変えれば動きます。図の上の距離を、そのまま数として読むことはできません。分かれ方の数字での確かめ方は、第6回「グループを見つける」で扱う予定です。

## 例題

### 問1（コードを少し変える）

次のコードは、5人のネットワーク `G` を、`seed=0` の `spring_layout` で描きます。動かしたあと、下の空のセルで、`seed=3` にして描き直し、`A` の置き場所（`pos["A"]`）を表示してください。そのあと、`seed=3` でもう一度計算した置き場所が、1回目と同じになることを、`np.allclose` で確かめてください（`True` になります）。

```python
pos = nx.spring_layout(G, seed=0)
nx.draw(G, pos, with_labels=True, node_color="lightyellow", edgecolors="gray")
plt.show()
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「NetworkX の spring_layout で、同じ配置を再現したいです。答えは言わずに、seed の使い方のヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、4人のネットワーク `K` で、全員を同じ大きさ・同じ色で描きます。動かしたあと、下の空のセルで、次数に比例した大きさ（次数 × 400）で描き直してください。次数が最大の点が、いちばん大きく描かれます。

```python
K = nx.Graph([("あ", "い"), ("あ", "う"), ("あ", "え"), ("い", "う")])
pos_k = nx.spring_layout(K, seed=0)
nx.draw(K, pos_k, with_labels=True, font_family=jp_font, node_color="lightyellow", edgecolors="gray")
plt.show()
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「NetworkX で、次数に応じて点の大きさを変えたいです。答えは言わずに、node_size に渡すもののヒントを 1 つだけください。」

### 問3（自分で書く）

4つの点 `p`、`q`、`r`、`s` のネットワーク `T` と、所属の辞書 `team`（実例の `club` と同じ形）が、次のように作ってあります。`team` を使って、色（`team` が `"赤"` なら `"tomato"`、`"青"` なら `"skyblue"`）、大きさ（次数 × 500）で図を描いてください。点も線も、`pos_t = nx.spring_layout(T, seed=0)` の置き場所を使います。

```python
T = nx.Graph([("p", "q"), ("p", "r"), ("p", "s"), ("q", "r")])
team = {"p": "赤", "q": "赤", "r": "青", "s": "青"}
pos_t = nx.spring_layout(T, seed=0)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「NetworkX で、所属の辞書から点の色のリストを作って、draw_networkx_nodes に渡したいです。答えは言わずに、リストの作り方のヒントを 1 つだけください。」

### 問4（自分で書く）

実例の12人のネットワーク `N` で、メッセージの数（重み）の合計が、いちばん大きい人（`N.degree(weight="weight")` の最大）を探して、`pos` の上で、その人の点だけを `"gold"` 色、ほかの人を `"lightgray"` 色にして描いてください。点の大きさはすべて `600`、ラベルは日本語で表示します。最後に、コメントで、探した人の名前と合計を書いてください。

```python
pos = nx.spring_layout(N, seed=0)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「NetworkX で、重みつきの次数がいちばん大きい点を見つけたいです。答えは言わずに、辞書の最大値を探す方法のヒントを 1 つだけください。」

## この回のポイント

- 置き場所は `nx.spring_layout` などで計算する。`seed` を決めると、毎回同じ配置で描ける。座標の値や図の上の距離は目安で、意味があるのは線のつながり
- 次数は大きさ、所属は色、重みは太さで表せる。何を表しているかを、図に書く。日本語のラベルは、`font_family` を指定する
- 描き方（大きさの付け方、配置の決め方）で、印象は変わる。印象は数字で確かめて、図だけで言い切らない

## 解答

### 問1の解答

```python
pos3 = nx.spring_layout(G, seed=3)
print(pos3["A"])
nx.draw(G, pos3, with_labels=True, node_color="lightyellow", edgecolors="gray")
plt.show()

pos3b = nx.spring_layout(G, seed=3)
print(all(np.allclose(pos3[n], pos3b[n]) for n in G.nodes))
```

`A` の置き場所として `[0.17187234 0.1590724 ]` と、`True` が出ます。同じ `seed` で、もう一度計算しても、置き場所は同じです。

### 問2の解答

```python
sizes_k = [K.degree(n) * 400 for n in K.nodes]
print(sizes_k)
nx.draw(K, pos_k, with_labels=True, font_family=jp_font, node_size=sizes_k,
        node_color="lightyellow", edgecolors="gray")
plt.show()
```

`[1200, 800, 800, 400]` が出ます。`あ` の次数が `3`、`い` と `う` が `2`、`え` が `1` なので、大きさは `1200`、`800`、`800`、`400` です。`あ` がいちばん大きく描かれます。

### 問3の解答

```python
colors_t = ["tomato" if team[n] == "赤" else "skyblue" for n in T.nodes]
sizes_t = [T.degree(n) * 500 for n in T.nodes]
print(colors_t, sizes_t)

nx.draw_networkx_edges(T, pos_t, edge_color="gray")
nx.draw_networkx_nodes(T, pos_t, node_size=sizes_t, node_color=colors_t, edgecolors="gray")
nx.draw_networkx_labels(T, pos_t)
plt.axis("off")
plt.show()
```

`['tomato', 'tomato', 'skyblue', 'skyblue']`、`[1500, 1000, 1000, 500]` が出ます。`p` は次数が `3` で、いちばん大きな赤い点になります。`s` は次数が `1` で、いちばん小さな青い点です。ラベルは英字なので、`font_family` は付けていません。

### 問4の解答

```python
wdeg = dict(N.degree(weight="weight"))
top = max(wdeg, key=wdeg.get)   # 値がいちばん大きい人の名前
print(top, wdeg[top])

top_colors = ["gold" if n == top else "lightgray" for n in N.nodes]

fig, ax = plt.subplots(figsize=(8, 6))
nx.draw_networkx_edges(N, pos, edge_color="lightgray", ax=ax)
nx.draw_networkx_nodes(N, pos, node_size=600, node_color=top_colors, edgecolors="gray", ax=ax)
nx.draw_networkx_labels(N, pos, font_family=jp_font, font_size=10, ax=ax)
ax.axis("off")
plt.show()

# いちばん大きいのは さくら（17）。
```

`さくら 17` が出ます。`さくら` は、`はると`（8）、`みお`（5）、`そうた`（3）、`ひなた`（1）への線の重みの合計が `17` で、12人のなかでいちばん大きい値です。図では、`さくら` の点だけが金色になります。`max(辞書, key=辞書.get)` は、辞書の値がいちばん大きい項目の名前（キー）を取り出す書き方です。

次の回：第5回「中心にいるのは誰か」
