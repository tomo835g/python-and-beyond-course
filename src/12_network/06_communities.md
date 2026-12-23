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

# 教材12「つながりを分析する」第6回　グループを見つける

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/12_network/06_communities.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 連結成分で、ネットワークが、つながっていない部分に分かれているかを調べられる
- モジュラリティの意味を説明し、NetworkX の関数でグループ分け（コミュニティ）を計算できる
- 方法や `seed` を変えると結果が変わることを確かめて、「これが本当のグループだ」と言い過ぎないで読める

## 先に済ませておく回

- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材12 第1回「この教材での AI の使い方」
- 教材12 第2回「ネットワークとは」
- 教材12 第3回「データからネットワークを作る」
- 教材12 第4回「ネットワークを描く」
- 教材12 第5回「中心にいるのは誰か」

## 準備

図の中で日本語を使うために、`matplotlib-fontja` を入れます（数秒から数十秒かかることがあります）。第4回「ネットワークを描く」と同じ準備です。

```python
!pip install matplotlib-fontja
```

```python
import matplotlib.pyplot as plt
import matplotlib_fontja   # 図で日本語を表示するため
import networkx as nx
import pandas as pd

jp_font = plt.rcParams["font.family"][0]   # 第4回「ネットワークを描く」と同じ、日本語の書体の名前
```

グループ分けの関数は、`nx.community` というまとまりの中にあります。この回では、`nx.community.modularity`、`nx.community.greedy_modularity_communities`、`nx.community.louvain_communities` を使います。

## 「グループ」とは

SNS やサークル、職場などのつながりを見ていると、「この人たちは、よくつながっているまとまりだ」と感じることがあります。このまとまりを、**グループ**とか**コミュニティ**といいます。ここでは、次のように考えます。

- 同じグループの中では、線が多い
- ちがうグループの間では、線が少ない

ただし、「グループ」の決まった定義はありません。上の2つの条件を、どう数にするかで、いろいろな方法があります。この回では、いちばん単純な**連結成分**から始めて、**モジュラリティ**という数を使う方法を見ます。そして、方法を変えると結果が変わることを確かめます。

## 連結成分：つながっていない部分

第2回「ネットワークとは」で、つながっていない人のかたまりを**連結成分**と呼ぶことを見ました。連結成分は、「グループ」のいちばん単純な形です。線が1本もないところで、ネットワークを分けるので、答えは1通りに決まります。

```python
split = nx.Graph([("A", "B"), ("A", "C"), ("B", "C"), ("D", "E"), ("E", "F"), ("G", "H")])

print(nx.number_connected_components(split))
print([sorted(group) for group in nx.connected_components(split)])

largest = max(nx.connected_components(split), key=len)   # 点の数がいちばん多いかたまり
print(sorted(largest))
print(split.subgraph(largest).number_of_edges())
```

`3`、`[['A', 'B', 'C'], ['D', 'E', 'F'], ['G', 'H']]`、`['A', 'B', 'C']`、`3` が出ます。`nx.number_connected_components` は、かたまりの数を返します。`max(..., key=len)` は、「`len`（点の数）がいちばん大きいもの」を選ぶ書き方で、いちばん大きいかたまりを取り出せます。`split.subgraph(largest)` は、そのかたまりの点と、点の間の線だけのネットワークです。実際のデータでは、大きなかたまりが1つと、小さなかたまりがいくつか、という形がよくあるので、まず最大のかたまりを取り出して分析することがあります。

### やってみよう

`split` に、`("C", "D")` の線を足して（`split.add_edge("C", "D")`）、`nx.number_connected_components(split)` を計算し直しましょう。`A` から `F` がつながって、`2` になります。確かめたら、`split.remove_edge("C", "D")` で線を取り除いて、元に戻します。

連結成分は、**1本でも線でつながっていれば、同じかたまり**になります。そのため、1本の線でゆるくつながった2つのグループがあっても、連結成分としては1つです。たとえば、第4回「ネットワークを描く」の12人のネットワーク `N` は、テニス部と文芸部の2つの部活が、わずか2本の線でつながっていて、連結成分は1つです。「ゆるくつながった、まとまり」を見つけるには、別の考え方が要ります。

## 例にするデータ：空手クラブ

この回の主なデータは、NetworkX に入っている、**空手クラブ**のネットワークです。これは、1970年代に、ある大学の空手クラブを調べた研究で作られた、有名なデータです。点はクラブの34人で、クラブの外でも付き合いがあった2人を、線で結んでいます。調べている間に、クラブは2つに分かれてしまいました。そのため、グループ分けの方法を試す、定番の例として、よく使われます。点は `0` から `33` の番号で、各人には、分かれたあとにどちらについたかを表す名前（`"Mr. Hi"` か `"Officer"`）が付いています。

```python
karate = nx.karate_club_graph()   # NetworkX に入っているデータ（ダウンロードは不要）

print(karate.number_of_nodes(), karate.number_of_edges())
print(karate.nodes[0])
print(list(karate.edges(data=True))[:2])
```

`34 78` と、`{'club': 'Mr. Hi'}`、`[(0, 1, {'weight': 4}), (0, 2, {'weight': 5})]` が出ます。34人、78本の線で、各点には `club` の名前が付いています。線には `weight` という重みも付いています（2人がいっしょに過ごした場面の種類の数です）。ここでは、**つながりがあるかないかだけ**を使うので、重みは外します。

```python
Z = nx.Graph(karate.edges)   # 点の組だけから作り直す（重みを外す）
club = {n: karate.nodes[n]["club"] for n in karate.nodes}   # 点 → クラブの名前の辞書

print(Z.number_of_edges(), nx.is_connected(Z))
print(pd.Series(club).value_counts().to_dict())
```

`78 True` と、`{'Mr. Hi': 17, 'Officer': 17}` が出ます。全員がつながっていて（連結成分は1つ）、2つの名前は17人ずつです。`nx.Graph(karate.edges)` は、`karate.edges`（点の組のリスト）から新しいネットワークを作る書き方で、重みは引き継がれません（第3回「データからネットワークを作る」で、組のリストからネットワークを作りました）。`pd.Series(club).value_counts()` は、辞書を pandas の `Series`（教材1 第1部 第11回「pandas」）にして、名前ごとの人数を数える書き方です。

2つの名前を、色にして描きます。点の置き場所は、あとの図でも使うので、`pos_z` に取っておきます。

```python
pos_z = nx.spring_layout(Z, seed=0)
colors = ["tomato" if club[n] == "Mr. Hi" else "skyblue" for n in Z.nodes]

fig, ax = plt.subplots(figsize=(8, 6))
nx.draw_networkx_edges(Z, pos_z, edge_color="lightgray", ax=ax)
nx.draw_networkx_nodes(Z, pos_z, node_color=colors, node_size=300, edgecolors="gray", ax=ax)
nx.draw_networkx_labels(Z, pos_z, font_family=jp_font, font_size=8, ax=ax)
ax.set_title("空手クラブ34人（赤：Mr. Hi、青：Officer）")
ax.axis("off")
plt.show()
```

34個の点の図が出ます。上のほうに赤、下のほうに青が、ある程度ひとかたまりずつに集まって見えます。ただし、赤の `2` や `8` は青の近くにあり、青の `9` は赤の近くにあって、境目のあたりで色が混ざっています。この赤と青は、データに付いた名前であって、「本当のグループ」の正解と決まったものではありません。この回では、**コンピュータが線のつなぎ方だけから見つけたグループが、この名前とどれくらい重なるか**を、1つの参考として見ます。

## モジュラリティ：グループ分けの良さを数にする

「同じグループの中で線が多く、ちがうグループの間で線が少ない」を、1つの数にしたものが、**モジュラリティ**（記号は `Q`）です。グループ分けを1つ決めると、`Q` が決まります。

```text
Q ＝ （グループごとに）［ グループの中の線の割合 − グループの次数の合計から期待される割合 ］ を足し合わせたもの
```

もう少し式に近く書くと、線の総数を `m`、グループ `c` の中の線の数を `L_c`、グループ `c` の人の次数を全部足した数を `d_c` として、次のようになります。

```text
Q ＝ Σ （ L_c / m − ( d_c / (2m) )² ）
```

`Σ` は、全部のグループについて足す、という意味です。前半の `L_c / m` は、「全部の線のうち、グループの中にある線の割合」です。後半の `( d_c / (2m) )²` は、「各人の次数は今のままで、線のつなぎ先を**でたらめに**決め直したら、グループの中に入りそうな線の割合」の目安です。つまり、「でたらめにつないだときより、グループの中に線が多いほど、`Q` が大きい」ということです。

6人の小さなネットワークで、手で計算してみます。

```python
T = nx.Graph([("a", "b"), ("a", "c"), ("b", "c"), ("c", "d"),
              ("d", "e"), ("d", "f"), ("e", "f")])   # 三角形が2つ、1本の線でつながる

def modularity_by_hand(graph, groups):
    m = graph.number_of_edges()
    q = 0
    for group in groups:
        inside = graph.subgraph(group).number_of_edges()    # グループの中の線の数
        degree_sum = sum(graph.degree[n] for n in group)    # グループの人の次数の合計
        q += inside / m - (degree_sum / (2 * m)) ** 2
    return q

good = [{"a", "b", "c"}, {"d", "e", "f"}]      # 三角形ごとに分ける
other = [{"a", "b"}, {"c", "d"}, {"e", "f"}]   # 2人ずつに分ける
whole = [{"a", "b", "c", "d", "e", "f"}]       # 全員を1つにする

for name, groups in [("good", good), ("other", other), ("whole", whole)]:
    print(name, round(modularity_by_hand(T, groups), 3), round(nx.community.modularity(T, groups), 3))
```

`def` は、自分で関数を作る書き方です（教材1 第1部 第8回「関数」）。次の3行が出ます。

```text
good 0.357 0.357
other 0.082 0.082
whole 0.0 0.0
```

手で作った関数の結果と、`nx.community.modularity` の結果が合います。`good` では、線が7本、三角形のそれぞれの中に3本ずつ、次数の合計が7です。1つの三角形について `3/7 − (7/14)² ≈ 0.179` で、2つの三角形を足すと `0.357` です。全員を1つにまとめると、「中の線の割合」が `1`、「期待される割合」も `1` で、引き算は `0` になります。**どんなネットワークでも、全員を1つにすると `Q` は `0` です**。

`Q` は、グループ分けを比べるための数です。同じネットワークで、別のグループ分けを比べると、`good` のほうが大きい、というふうに使います。`Q` は、ネットワークごとに、取りうる大きさが違うので、「`Q` が0.3以上なら良い」といった決まった目安は、ここでは使いません。

空手クラブのクラブの名前で分けたときの `Q` も、計算できます。

```python
club_groups = [{n for n in Z.nodes if club[n] == name} for name in ["Mr. Hi", "Officer"]]
print([len(g) for g in club_groups])
print(round(nx.community.modularity(Z, club_groups), 3))
```

`[17, 17]` と、`0.358` が出ます。

### やってみよう

`other` を、`[{"a", "b", "c"}, {"d"}, {"e", "f"}]` に変えて、`modularity_by_hand(T, other)` を計算し直しましょう（`d` だけが別のグループになります）。`0.194` と、`good` の `0.357` より小さい数になります。確かめたら、`other` を元の `[{"a", "b"}, {"c", "d"}, {"e", "f"}]` に戻します。

## 自動でグループを見つける

グループ分けの数（`Q`）が決まったので、「`Q` ができるだけ大きくなるグループ分けを探す」ことができます。全部の分け方を調べるのは無理なので、うまく近い答えを探す方法がいくつか考えられています。NetworkX には、次の2つがあります。

- `nx.community.greedy_modularity_communities`：まず1人ずつを別々のグループにして、`Q` がいちばん増えるように、グループを1つずつ合体させていく方法（greedy は「欲ばりな」という意味です）
- `nx.community.louvain_communities`：まず1人ずつを別々のグループにして、1人ずつ、`Q` が増えるグループへ移して、そのあと、できたグループを1つの点とみなして、同じことを繰り返す方法（ルーヴァン法）。順番をでたらめに決める部分があるので、`seed` を決めて、毎回同じ結果になるようにします

```python
def tidy(groups):
    # グループを、人の番号順のリストにして、いちばん小さい番号の順に並べる
    return sorted([sorted(g) for g in groups], key=lambda g: g[0])

greedy = tidy(nx.community.greedy_modularity_communities(Z))
louvain = tidy(nx.community.louvain_communities(Z, seed=0))

for name, groups in [("greedy", greedy), ("louvain", louvain)]:
    print(name, len(groups), round(nx.community.modularity(Z, groups), 3))
    for g in groups:
        print("  ", len(g), g)
```

次のように出ます。

```text
greedy 3 0.381
   8 [0, 4, 5, 6, 10, 11, 16, 19]
   9 [1, 2, 3, 7, 9, 12, 13, 17, 21]
   17 [8, 14, 15, 18, 20, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33]
louvain 4 0.415
   11 [0, 1, 2, 3, 7, 11, 12, 13, 17, 19, 21]
   5 [4, 5, 6, 10, 16]
   14 [8, 9, 14, 15, 18, 20, 22, 23, 26, 27, 29, 30, 32, 33]
   4 [24, 25, 28, 31]
```

`greedy` は3つのグループで `Q` は `0.381`、`louvain`（`seed=0`）は4つのグループで `Q` は `0.415` です。どちらも、クラブの名前で分けたとき（`0.358`）より、`Q` は大きくなっています。`tidy` は、結果を見やすく並べる、自分で作った関数です（`nx.community` の関数は、グループを点の集合のリストとして返し、並び順が決まっていないため）。

クラブの名前との重なりを、表にします。

```python
def overlap_table(groups):
    label = {n: i for i, g in enumerate(groups) for n in g}   # 点 → グループの番号
    return pd.crosstab(pd.Series(label, name="グループ"), pd.Series(club, name="クラブ"))

print(overlap_table(greedy))
print(overlap_table(louvain))
```

`pd.crosstab` は、2つの項目の組み合わせを、数えて表にする関数です（教材1 第2部 第14回「pandas をもっと（欠けた値・表をつなぐ・ピボット）」で扱います）。ここでは、同じ番号の人どうしを組にして、「どのグループで、どちらのクラブか」の人数を数えます。次の2つの表が出ます。

```text
クラブ   Mr. Hi  Officer
グループ                 
0          8        0
1          8        1
2          1       16
クラブ   Mr. Hi  Officer
グループ                 
0         11        0
1          5        0
2          1       13
3          0        4
```

`greedy` の `グループ 2`（17人）は、`Officer` が16人で、`Mr. Hi` が1人です。`グループ 0`（8人）は全員が `Mr. Hi` で、`グループ 1`（9人）は、`Mr. Hi` が8人、`Officer` が1人です。`louvain` では、`Mr. Hi` が、`グループ 0`（11人）と `グループ 1`（5人）の2つに分かれ、`グループ 2`（14人）と `グループ 3`（4人）は、`Officer` がほとんどです（`グループ 2` に `Mr. Hi` が1人）。どちらも、クラブの名前とかなり重なります。ただし、ぴったり同じではなく、グループの数も違います。

図にして、2つの結果を並べます。

```python
palette = ["gold", "lightgreen", "plum", "lightsalmon", "lightsteelblue", "khaki", "lightpink", "lightgray"]

def draw_groups(graph, groups, pos, ax, title):
    color_of = {n: palette[i % len(palette)] for i, g in enumerate(groups) for n in g}   # 点 → 色
    nx.draw_networkx_edges(graph, pos, edge_color="lightgray", ax=ax)
    nx.draw_networkx_nodes(graph, pos, node_color=[color_of[n] for n in graph.nodes],
                           node_size=300, edgecolors="gray", ax=ax)
    nx.draw_networkx_labels(graph, pos, font_family=jp_font, font_size=8, ax=ax)
    ax.set_title(title)
    ax.axis("off")

fig, axes = plt.subplots(1, 2, figsize=(14, 6))
draw_groups(Z, greedy, pos_z, axes[0], "greedy_modularity_communities（3グループ）")
draw_groups(Z, louvain, pos_z, axes[1], "louvain_communities, seed=0（4グループ）")
plt.show()
```

2つの図が、横に並んで出ます。置き場所は、前の図と同じです。色は、グループの番号に決めたもので、色そのものには意味がありません。左の図では、上のほうが黄色と黄緑の2つ、下のほうが紫の1つに分かれます。右の図では、左の図の紫のうち、`24`、`25`、`28`、`31` の4人が橙色で分かれ、上のほうは、右上の5人（`4`、`5`、`6`、`10`、`16`）が黄緑、残りが黄色になります。また、左の図で黄緑だった `9` は、右の図では紫に入ります。

### やってみよう

新しいセルで、`louvain3 = tidy(nx.community.louvain_communities(Z, seed=3))` と計算して、グループの数と `Q`（`nx.community.modularity(Z, louvain3)`）を `print` で確かめましょう。`louvain`（`seed=0`）の `4` グループ、`0.415` と比べます。`greedy` と `louvain` は書き換えないので、元に戻す作業は要りません。

## 方法や seed で、結果が変わる

ここまでで、同じネットワークから、グループの数が3つの結果と、4つの結果が出ました。これは、間違いではありません。**グループ分けは、方法を変えても、同じ方法で `seed` を変えても、結果が変わるものです**。

まず、同じ方法（`louvain_communities`）で、`seed` だけを変えます。

```python
rows = []
partitions = set()   # 出てきた分け方を集める（同じ分け方は1つだけ残る）
for seed in range(10):
    groups = tidy(nx.community.louvain_communities(Z, seed=seed))
    partitions.add(tuple(tuple(g) for g in groups))
    rows.append({"seed": seed, "グループの数": len(groups),
                 "Q": round(nx.community.modularity(Z, groups), 4),
                 "人数": sorted((len(g) for g in groups), reverse=True)})

print(pd.DataFrame(rows))
print(len(partitions))
```

次の表と、`4` が出ます。

```text
   seed  グループの数       Q              人数
0     0       4  0.4151  [14, 11, 5, 4]
1     1       4  0.4188  [12, 11, 6, 5]
2     2       4  0.4156  [13, 12, 5, 4]
3     3       4  0.4188  [12, 11, 6, 5]
4     4       4  0.4156  [13, 12, 5, 4]
5     5       4  0.4198  [12, 11, 6, 5]
6     6       4  0.4188  [12, 11, 6, 5]
7     7       4  0.4156  [13, 12, 5, 4]
8     8       4  0.4198  [12, 11, 6, 5]
9     9       4  0.4188  [12, 11, 6, 5]
```

10通りの `seed` で、グループの数はいつも4つですが、各グループの人数は変わり、全部で4種類の分け方が出ました。`Q` は `0.415` から `0.420` の間で動いています。`seed` が違うと、途中で点を動かす順番が変わって、行きつく先が少し変わるからです。「いちばん `Q` が大きい分け方」が見つかるとは限りません（`Q` が最大の分け方を、確実に見つけるのは、計算が重くなります）。

次に、方法を変えます。さきほど、`greedy`（3グループ、`Q` は `0.381`）と `louvain`（4グループ、`Q` は `0.415`）で、結果が違うことを見ました。

最後に、`louvain_communities` の `resolution` という設定です。これは、グループの大きさの好みを決める数で、小さいと大きなグループが、大きいと小さなグループが、見つかりやすくなります（ふつうは `1`）。

```python
for resolution in [0.5, 1, 2]:
    groups = nx.community.louvain_communities(Z, seed=0, resolution=resolution)
    print(resolution, len(groups), sorted((len(g) for g in groups), reverse=True))
```

`0.5 2 [18, 16]`、`1 4 [14, 11, 5, 4]`、`2 8 [7, 6, 5, 5, 4, 3, 2, 2]` が出ます。設定を変えるだけで、2グループにも、8グループにもなります。`0.5` の2グループは、クラブの名前（17人ずつ）と近いですが、18人と16人で、同じ分け方ではありません。もし、クラブの名前に合うように設定を選んでいたら、それは、答えに合わせて設定を選んだだけで、グループが見つかったとはいえません。

ここまでの結果から、次のことがいえます。

- 「グループの数」は、ネットワークの中に、1つだけ決まって入っているものではない。方法や設定で変わる
- `Q` が大きいほど、「グループの中の線が多い」といえるが、`Q` が最大の分け方が、「本当のグループ」とは限らない
- 同じ方法でも、`seed` で、小さな違いが出る。`seed` は書いておく（第1回「この教材での AI の使い方」の、乱数を固定する、と同じ理由）

モジュラリティを使う方法には、小さなまとまりを見落としやすい、という性質が知られています。「グループが見つからなかった」ことが、「グループがない」ことの証拠にもなりません。

## 実例：12人のグループを見つける

第4回「ネットワークを描く」と第5回「中心にいるのは誰か」で使った12人のネットワーク `N` で、グループを見つけます。テニス部と文芸部で、メッセージを送り合った回数が重みです（人の名前は架空です）。部活は、「本当のグループ」ではなく、人の名前に付けた**所属**です。この所属と、線のつなぎ方から見つけたグループが、重なるかを見ます。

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
N.add_weighted_edges_from(edges)

club_n = {
    "さくら": "テニス部", "はると": "テニス部", "みお": "テニス部",
    "そうた": "テニス部", "ひなた": "テニス部", "りく": "テニス部",
    "ゆい": "文芸部", "けんと": "文芸部", "あおい": "文芸部",
    "だいち": "文芸部", "なな": "文芸部", "こうき": "文芸部",
}
club_groups_n = [{n for n in N.nodes if club_n[n] == name} for name in ["テニス部", "文芸部"]]

print(nx.number_connected_components(N))
```

`1` と出ます。12人は、全員がつながっています（連結成分は1つです）。

グループ分けの関数は、重み（`weight=`）を、「**大きいほど強いつながり**」として使います。第5回「中心にいるのは誰か」で見た、近接中心性・媒介中心性（重みを渡すと、距離として使う）とは、読み方が逆です。しかも、ふつうに呼んだときの扱いが、関数で違います。`nx.community.modularity` と `louvain_communities` は、重みを**使います**が、`greedy_modularity_communities` は、重みを**使いません**。そのため、重みを使うかどうかは、毎回自分で `weight=` を渡して決めます。重みを使わず、つながりがあるかないかだけにしたいときは `weight=None`、使いたいときは `weight="weight"` です。

```python
for use_weight in [None, "weight"]:
    print("重み：", use_weight, " 部活で分けたQ：", round(nx.community.modularity(N, club_groups_n, weight=use_weight), 3))
    for seed in range(3):
        groups = tidy(nx.community.louvain_communities(N, seed=seed, weight=use_weight))
        print("  seed", seed, round(nx.community.modularity(N, groups, weight=use_weight), 3), groups)
    groups = tidy(nx.community.greedy_modularity_communities(N, weight=use_weight))
    print("  greedy", round(nx.community.modularity(N, groups, weight=use_weight), 3), groups)
```

次のように出ます（長いので、グループは人の名前で書いています）。

```text
重み： None  部活で分けたQ： 0.381
  seed 0 0.381 [['あおい', 'けんと', 'こうき', 'だいち', 'なな', 'ゆい'], ['さくら', 'そうた', 'はると', 'ひなた', 'みお', 'りく']]
  seed 1 0.407 [['あおい', 'けんと', 'だいち', 'なな', 'ゆい'], ['こうき', 'そうた', 'りく'], ['さくら', 'はると', 'ひなた', 'みお']]
  seed 2 0.407 [['あおい', 'けんと', 'だいち', 'なな', 'ゆい'], ['こうき', 'そうた', 'りく'], ['さくら', 'はると', 'ひなた', 'みお']]
  greedy 0.381 [['あおい', 'けんと', 'こうき', 'だいち', 'なな', 'ゆい'], ['さくら', 'そうた', 'はると', 'ひなた', 'みお', 'りく']]
重み： weight  部活で分けたQ： 0.453
  seed 0 0.536 [['あおい', 'けんと', 'ゆい'], ['こうき', 'だいち', 'なな'], ['さくら', 'はると', 'みお'], ['そうた', 'ひなた', 'りく']]
  seed 1 0.536 [['あおい', 'けんと', 'ゆい'], ['こうき', 'だいち', 'なな'], ['さくら', 'はると', 'みお'], ['そうた', 'ひなた', 'りく']]
  seed 2 0.536 [['あおい', 'けんと', 'ゆい'], ['こうき', 'だいち', 'なな'], ['さくら', 'はると', 'みお'], ['そうた', 'ひなた', 'りく']]
  greedy 0.536 [['あおい', 'けんと', 'ゆい'], ['こうき', 'だいち', 'なな'], ['さくら', 'はると', 'みお'], ['そうた', 'ひなた', 'りく']]
```

同じ12人のネットワークでも、見えるグループが、設定で変わります。

- 重みを使わないとき、`seed=0` の `louvain` と `greedy` は、部活と同じ2グループを返す（`Q` は `0.381`）。ただし、同じ重みなしでも、`louvain` の `seed=1` と `seed=2` は、`こうき`、`そうた`、`りく` の3人を、別のグループにした3グループを返し、`Q` は `0.407` と、部活の分け方より大きい
- 回数の重みを使うと、`louvain` は `seed` が変わっても、`greedy` も、同じ4グループを返す（`Q` は `0.536`）。`さくら`、`はると`、`みお` の3人、`あおい`、`けんと`、`ゆい` の3人のように、メッセージの回数が多い3人組に分かれる
- 部活で分けたときの `Q` は、重みなしで `0.381`、重みありで `0.453`。どちらも、ここで見つかった `Q` の最大（`0.407`、`0.536`）より小さい

ここで、「`louvain` が見つけた4グループ、3グループのほうが、部活より正しい」とはいえません。`Q` は、「線のつなぎ方の上で、グループの中が濃いか」しか見ていないからです。部活は、メッセージの多さとは別の、人の所属です。**どの分け方が正しいかは、何のためにグループを知りたいかで決まります**。

図で、3つの分け方を並べます。

```python
pos = nx.spring_layout(N, seed=0)   # 第4回「ネットワークを描く」と同じ置き場所

by_club = tidy(club_groups_n)
louvain_plain = tidy(nx.community.louvain_communities(N, seed=1, weight=None))
louvain_weighted = tidy(nx.community.louvain_communities(N, seed=0))

fig, axes = plt.subplots(1, 3, figsize=(18, 6))
draw_groups(N, by_club, pos, axes[0], "部活（所属）")
draw_groups(N, louvain_plain, pos, axes[1], "louvain, seed=1, 重みなし")
draw_groups(N, louvain_weighted, pos, axes[2], "louvain, seed=0, 重みあり")
plt.show()
```

3つの図が、横に並んで出ます。置き場所は同じです。左は、部活の分け方で、黄色が文芸部の6人、黄緑がテニス部の6人です。真ん中（重みなし、`seed=1`）は、文芸部のうち `こうき` だけが、`そうた`、`りく` と同じ黄緑のグループに入り、テニス部の4人（`さくら`、`はると`、`ひなた`、`みお`）が紫になります。右（重みあり）は、4つの3人組に分かれ、`こうき` は `だいち`、`なな` と、`そうた` は `りく`、`ひなた` と、同じグループです。部活をまたぐ線の端にいる `こうき` と `りく` は、分け方によって、一緒になる相手が変わります。

最後に、読み取りの注意をまとめます。

- 見つかったグループは、「線のつなぎ方から、ある方法で計算した分け方」で、「本当にそうなっているグループ」とは限らない。方法、設定、`seed` を書いておく
- グループの数や、どこで分かれるかは、方法や設定で変わる。1つの結果だけを見て、「このネットワークは3グループだ」とは言わない
- つながりの種類が1つ（メッセージ）だけのとき、グループは「メッセージのやりとりの多いまとまり」で、仲の良さや、所属とは別のもの
- 12人のネットワークは小さく、線を1本足し引きするだけで、結果が変わることがある

## 例題

### 問1（コードを少し変える）

次のコードは、ネットワーク `S` の連結成分の数を数えます。動かしたあと、下の空のセルで、**いちばん大きいかたまりの点の数**を表示してください（`4` になります）。

```python
S = nx.Graph([("a", "b"), ("b", "c"), ("d", "e"), ("f", "g"), ("g", "h"), ("f", "h"), ("h", "i")])
print(nx.number_connected_components(S))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「NetworkX で、連結成分のうち、点の数がいちばん多いものを取り出したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、この回の `T` を、`good` の分け方で分けたときの `Q` を、`nx.community.modularity` で計算します。動かしたあと、下の空のセルで、`{"a", "b", "c", "d"}` と `{"e", "f"}` の2つに分けたときの `Q` を計算して、`good` の `0.357` と、どちらが大きいかを、コメントで書いてください。

```python
print(round(nx.community.modularity(T, [{"a", "b", "c"}, {"d", "e", "f"}]), 3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「NetworkX の modularity に渡すグループの分け方は、どんな形で書きますか。答えは言わずに、形のヒントを 1 つだけください。」

### 問3（自分で書く）

NetworkX には、ルネサンス期のフィレンツェの有力な家どうしの、結婚関係のネットワークも入っています（`nx.florentine_families_graph()`、15家）。このネットワーク `F` について、`greedy_modularity_communities` と、`louvain_communities`（`seed=0`）で、グループを見つけてください。それぞれ、グループの数と、`nx.community.modularity` の数を表示して、コメントで、どちらの `Q` が大きいかを書いてください。

```python
F = nx.florentine_families_graph()
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「NetworkX で、モジュラリティを使うグループ分けの関数を 2 つ使って、結果を比べたいです。答えは言わずに、関数の名前のヒントを 1 つだけください。」

### 問4（自分で書く）

この回の `Z`（空手クラブ）と、`greedy`（`greedy_modularity_communities` の結果）を使います。線のうち、**同じグループの中にある線の数**と、**ちがうグループをまたぐ線の数**を数えて、表示してください。合計が、`Z` の線の数 `78` と合うことも確かめてください。

```python
# greedy は、この回の本文で作ったものを使います
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「ネットワークの線を 1 本ずつ見て、両端の点が同じグループかどうかを数えたいです。答えは言わずに、点とグループの番号を対応させる辞書を作る方法のヒントを 1 つだけください。」

## この回のポイント

- グループ（コミュニティ）に、決まった定義はない。連結成分は「線がまったく無いところで分ける」いちばん単純な方法で、1本でもつながっていれば同じかたまりになる。ゆるくつながったグループは、別の方法で探す
- モジュラリティ `Q` は、「グループの中の線の割合 − でたらめにつないだときに期待される割合」を足したもので、グループ分けの比べやすい数。ただし、`Q` が最大の分け方が、「本当のグループ」とは限らない
- 結果は、方法（`greedy`、`louvain`）、設定（`resolution`、重みの有無）、`seed` で変わる。1つの結果を、正解のように読まず、使った方法と設定を書いておく

## 解答

### 問1の解答

```python
largest_s = max(nx.connected_components(S), key=len)
print(len(largest_s), sorted(largest_s))
```

`4 ['f', 'g', 'h', 'i']` が出ます。連結成分は3つ（`a`、`b`、`c` の3人、`d`、`e` の2人、`f`、`g`、`h`、`i` の4人）で、いちばん大きいのは4人です。最初のコードの `3` は、連結成分の数で、点の数ではありません。

### 問2の解答

```python
print(round(nx.community.modularity(T, [{"a", "b", "c", "d"}, {"e", "f"}]), 3))

# good の 0.357 のほうが大きい
```

`0.122` が出ます。`d` を、三角形 `d`、`e`、`f` から引き離して、`a`、`b`、`c` の側に入れると、`d` から `e` と `f` への2本が、グループをまたぐので、`Q` は `0.357` より下がります。

### 問3の解答

```python
greedy_f = nx.community.greedy_modularity_communities(F)
louvain_f = nx.community.louvain_communities(F, seed=0)

print(len(greedy_f), round(nx.community.modularity(F, greedy_f), 3))
print(len(louvain_f), round(nx.community.modularity(F, louvain_f), 3))

# greedy のほうが、わずかに大きい（0.399 と 0.398）
```

`3 0.399` と、`4 0.398` が出ます。`greedy` は3グループ、`louvain` は4グループで、`Q` はほとんど同じですが、この `seed` では、`greedy` のほうがわずかに大きくなりました。`louvain` のほうがいつも `Q` が大きい、とは限りません。差がごく小さいので、どちらがよいとも言えず、グループの数も違うので、分け方の中身を見て決めます。

### 問4の解答

```python
label = {n: i for i, g in enumerate(greedy) for n in g}   # 点 → グループの番号
inside = sum(1 for u, v in Z.edges if label[u] == label[v])
between = sum(1 for u, v in Z.edges if label[u] != label[v])

print(inside, between, inside + between == Z.number_of_edges())
```

`59 19 True` が出ます。78本の線のうち、同じグループの中が59本、ちがうグループをまたぐものが19本です。`inside / 78` が、モジュラリティの前半の `L_c / m` を、全部のグループで足した数（`59/78 ≈ 0.756`）にあたります。

次の回：第7回「つながりを通した広がり」
