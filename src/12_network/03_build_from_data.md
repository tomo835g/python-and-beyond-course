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

# 教材12「つながりを分析する」第3回　データからネットワークを作る

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/12_network/03_build_from_data.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 「線の一覧」の表（CSV）から、向きなし・向きあり・重みつきのネットワークを作れる
- 名前の表記ゆれ、重複、自分自身への線といった、データの汚れに気づいて整えられる
- 隣接行列の表や、「誰がどこに所属しているか」の表から、ネットワークを作れる

## 先に済ませておく回

- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材12 第1回「この教材での AI の使い方」
- 教材12 第2回「ネットワークとは」

## データの形を知る

第2回「ネットワークとは」では、線を `("A", "B")` のようなタプルのリストにして、手で書きました。実際のつながりのデータは、たいてい**表**の形で手に入ります。ネットワークのデータの表は、よく使われる形が3つあります。

1. **線の一覧**：1行が1本の線。「誰から」「誰へ」の2列（重みがあれば、その列も）。いちばんよく使われる形
2. **隣接行列**：縦と横に点を並べた0と1の表（第2回「ネットワークとは」で作りました）
3. **所属の表**：1行が「誰が、どこに入っているか」。線は直接書かれておらず、「同じところにいる」ことから作る

この回では、3つの形から、第2回「ネットワークとは」と同じ5人のネットワークなどを作ります。データはすべて、コードの中に文字として書き込んでおくので、ファイルを用意しなくても、上から順に動かせます。

## 線の一覧の表から作る

まず、線の一覧を CSV 形式の文字（コンマで区切った表の文字）として用意します。`from` が線の一方の端、`to` がもう一方の端です。

```python
import io
import pandas as pd
import networkx as nx

# 線の一覧（CSV 形式の文字）。1行が1本の線
csv_text = """from,to
A,B
A,C
A,D
B,C
D,E
"""

# 文字を、ファイルのように読めるものに変えてから、pandas で読む
df = pd.read_csv(io.StringIO(csv_text))
print(df)
```

次の表が出ます。

```text
  from to
0    A  B
1    A  C
2    A  D
3    B  C
4    D  E
```

`io.StringIO(csv_text)` は、文字を「ファイルのように読めるもの」に変えるものです。手元の CSV ファイルを読むときは、ここを `"ファイルの名前.csv"` に置き換えるだけで、同じように読めます（教材1 第1部 第11回「pandas」の `read_csv` と同じです）。

表から、ネットワークを作るには、`nx.from_pandas_edgelist` を使います。どの列が線の端なのかを、`source`（元）と `target`（先）で教えます。

```python
G = nx.from_pandas_edgelist(df, source="from", target="to")

print(list(G.nodes))
print(list(G.edges))
print(G.number_of_nodes(), G.number_of_edges())
print(dict(G.degree))
```

点は `['A', 'B', 'C', 'D', 'E']`、線は `[('A', 'B'), ('A', 'C'), ('A', 'D'), ('B', 'C'), ('D', 'E')]` と出ます。続けて、`5 5` と、`{'A': 3, 'B': 2, 'C': 2, 'D': 2, 'E': 1}` が出ます。第2回「ネットワークとは」で手で書いて作ったネットワークと、同じものです。`number_of_nodes()` は点の数、`number_of_edges()` は線の数です。**データから作ったら、点の数と線の数を、まず確かめる**くせをつけましょう。表の行数と合っているか、思っていた人数と合っているかを見るためです。

形を図で確かめます。点の置き場所は、第2回「ネットワークとは」と同じにします。

```python
import matplotlib.pyplot as plt

pos = {"A": (0, 0), "B": (-1, 1), "C": (-1, -1), "D": (1, 0), "E": (2, 0)}

nx.draw(G, pos, with_labels=True, node_color="lightyellow", edgecolors="gray")
plt.show()
```

`A` を真ん中に、左上に `B`、左下に `C`、右に `D`、その右に `E` が並び、5本の線で結ばれた図が出ます。表の5行が、図の5本の線に対応しています。図の描き方は、第4回「ネットワークを描く」で詳しく扱う予定です。

表の行を1つずつタプルにして、第2回「ネットワークとは」の `add_edges_from` に渡しても、同じネットワークができます。

```python
pairs = list(df.itertuples(index=False, name=None))   # 表の行を、タプルのリストにする
print(pairs)

G_by_tuples = nx.Graph()
G_by_tuples.add_edges_from(pairs)
print(sorted(G_by_tuples.edges) == sorted(G.edges))
```

`[('A', 'B'), ('A', 'C'), ('A', 'D'), ('B', 'C'), ('D', 'E')]` と、`True` が出ます。`df.itertuples(index=False, name=None)` は、表の行を1行ずつ、タプルにして取り出す書き方です。`from_pandas_edgelist` は、この作業を1行で済ませてくれる関数、と考えてください。

### やってみよう

`csv_text` の最後に `E,A` の行を足して、`df` と `G` を作り直し、`G.number_of_edges()` を確かめましょう（`6` になるはずです）。確かめたら、足した行を消して、作り直します。

## 向きと重みを付けて作る

向きのあるネットワークは、`create_using=nx.DiGraph` を付けると作れます。「左の人が、右の人をフォローしている」の表で試します。

```python
follow_text = """from,to
A,B
B,A
C,A
D,A
D,C
"""
follow_df = pd.read_csv(io.StringIO(follow_text))

D = nx.from_pandas_edgelist(follow_df, "from", "to", create_using=nx.DiGraph)

print(list(D.edges))
print(D.has_edge("A", "B"), D.has_edge("C", "B"))
print(dict(D.in_degree))
```

`[('A', 'B'), ('B', 'A'), ('C', 'A'), ('D', 'A'), ('D', 'C')]`、`True False`、`{'A': 3, 'B': 1, 'C': 1, 'D': 0}` が出ます。第2回「ネットワークとは」で作った `D` と同じです。`create_using` を付けないと、向きのない `nx.Graph` になって、`("A", "B")` と `("B", "A")` が1本にまとまってしまいます。**表のデータに「向きがあるかどうか」は書かれていない**ので、作る人が、データの意味を考えて選びます。

重みは、表に列を足して、`edge_attr` で教えます。

```python
message_text = """from,to,messages
A,B,12
A,C,3
B,C,7
A,D,1
D,E,5
"""
message_df = pd.read_csv(io.StringIO(message_text))

W = nx.from_pandas_edgelist(message_df, "from", "to", edge_attr="messages")

print(W["A"]["B"])
print(dict(W.degree(weight="messages")))
```

`{'messages': 12}` と、`{'A': 16, 'B': 19, 'C': 10, 'D': 6, 'E': 5}` が出ます。第2回「ネットワークとは」では重みの名前を `weight` にしましたが、ここでは `messages` にしました。`edge_attr` に付けた列の名前が、そのまま重みの名前になります。重みの合計を出すときも、`degree(weight="messages")` と、同じ名前で教えます。第2回「ネットワークとは」の `W.degree(weight="weight")` の結果と同じ数が出ています。

### やってみよう

`create_using=nx.DiGraph` を付けずに `follow_df` からネットワークを作り（名前は `D_wrong` にします）、`list(D_wrong.edges)` と、`D_wrong.number_of_edges()` を見ましょう。向きがなくなって、線の数が `4` に減るはずです（`A-B` と `B-A` が1本にまとまるためです）。確かめたら、`D_wrong` は使わないので、そのままで構いません。

## 汚れたデータを整える

実際のデータは、きれいとは限りません。次のような問題が、よくあります。

- **表記ゆれ**：`A` と `a`、`B` と ` B `（前後に空白）が、別の点として数えられる
- **重複**：同じ線が何度も出てくる
- **自分自身への線**：`C,C` のように、同じ点の間の線

わざと汚れたデータを作って、何が起きるか見ます。

```python
dirty_text = """from,to
A,B
 b ,A
A,C
C,C
B,C
D,E
d,e
e,D
"""
dirty_df = pd.read_csv(io.StringIO(dirty_text))
print(dirty_df)

G_dirty = nx.from_pandas_edgelist(dirty_df, "from", "to")
print(G_dirty.number_of_nodes(), G_dirty.number_of_edges())
print(sorted(G_dirty.nodes))
print(list(nx.selfloop_edges(G_dirty)))
```

次の表が出ます。

```text
  from to
0    A  B
1   b   A
2    A  C
3    C  C
4    B  C
5    D  E
6    d  e
7    e  D
```

続けて、`8 8`、`[' b ', 'A', 'B', 'C', 'D', 'E', 'd', 'e']`、`[('C', 'C')]` が出ます。本当は5人のはずなのに、点が8個に増えています。`' b '`（空白つき）と `'B'`、`'d'` と `'D'`、`'e'` と `'E'` が、別の点として数えられたためです。コンピューターは、人間が「同じ」と思うものを、自動では同じと見なしません。`nx.selfloop_edges` は、自分自身への線（**自己ループ**）を取り出す関数で、`C` から `C` への線が1本見つかります。

整えるには、pandas の文字の関数を使います。`.str.strip()` は前後の空白を取り、`.str.upper()` は大文字にそろえます。

```python
clean_df = dirty_df.copy()               # 元の表は変えずに、写しを作る
for col in ["from", "to"]:
    clean_df[col] = clean_df[col].str.strip().str.upper()   # 空白を取って、大文字にそろえる
print(clean_df)

G_clean = nx.from_pandas_edgelist(clean_df, "from", "to")
print(G_clean.number_of_nodes(), G_clean.number_of_edges())
print(sorted(G_clean.nodes))
print(list(nx.selfloop_edges(G_clean)))
```

次の表が出ます。

```text
  from to
0    A  B
1    B  A
2    A  C
3    C  C
4    B  C
5    D  E
6    D  E
7    E  D
```

続けて、`5 5`、`['A', 'B', 'C', 'D', 'E']`、`[('C', 'C')]` が出ます。点は5個に減りました。表は8行あるのに、線は5本です。`A,B` と `B,A` は、向きのないネットワークでは同じ線なので、1本にまとまります。`D,E`、`D,E`、`E,D` の3行も、1本にまとまります。`nx.Graph` は、同じ2点の間に2本目の線を作らないからです。自己ループは、表記を直しても残っています。

自己ループを残すかどうかは、データの意味で決めます。「友だち」の関係で、自分と自分が友だち、という行は、入力の間違いかもしれません。ここでは取り除きます。

```python
G_clean.remove_edges_from(list(nx.selfloop_edges(G_clean)))   # 自己ループを取り除く

print(G_clean.number_of_edges())
print(sorted(sorted(e) for e in G_clean.edges))
```

`4` と、`[['A', 'B'], ['A', 'C'], ['B', 'C'], ['D', 'E']]` が出ます。`remove_edges_from` は、線をまとめて取り除く関数です。`list(...)` で囲むのは、取り除きながら一覧を読むと、途中で一覧が変わってしまうのを避けるためです。

表に重複が何度も出てくる場合に、**出てきた回数を重みにする**やり方もあります。「同じ2人が3回やりとりした」を、線の太さにする考え方です。ただし、元のデータが何を表しているかで、重複の意味が変わります。重複を1本にまとめるか、回数を重みにするかは、データを作った人に確かめるか、決めた理由を書いておきます。なお、`edge_attr` で重みの列を付けた表に同じ線が何行もあるとき、`from_pandas_edgelist` は重みを足し合わせず、後の行の値で上書きします。回数や合計を重みにしたいときは、ネットワークを作る前に、自分で数えたり足したりしておきます（この回の終わりの実例で、数えてから作るやり方を見ます）。

### やってみよう

`clean_df` を作る行から `.str.strip()` を外して、`.str.upper()` だけにし、ネットワークを作り直しましょう。点の数が `8` から `6` にしか減らないはずです（`' B '` と `'B'` が、空白があるせいで別のままだからです）。確かめたら、`.str.strip()` を戻しておきます。

## 隣接行列から作る

第2回「ネットワークとは」では、ネットワークから隣接行列を作りました。逆に、隣接行列の表から、ネットワークを作ることもできます。

```python
import numpy as np

# 隣接行列（行と列は、A から E の順）
adj = np.array([
    [0, 1, 1, 1, 0],
    [1, 0, 1, 0, 0],
    [1, 1, 0, 0, 0],
    [1, 0, 0, 0, 1],
    [0, 0, 0, 1, 0],
])

M = nx.from_numpy_array(adj)

print(list(M.nodes))
print(list(M.edges))
```

`[0, 1, 2, 3, 4]` と、`[(0, 1), (0, 2), (0, 3), (1, 2), (3, 4)]` が出ます。`nx.from_numpy_array` は、配列の行と列の番号（`0` から）を、点の名前にします。名前を付けたいときは、`nx.relabel_nodes` で、番号から名前への対応表（辞書）を渡して、付け替えます。

```python
names = dict(enumerate("ABCDE"))   # {0: 'A', 1: 'B', ...} の対応表
print(names)

M = nx.relabel_nodes(M, names)
print(list(M.edges))
```

`{0: 'A', 1: 'B', 2: 'C', 3: 'D', 4: 'E'}` と、`[('A', 'B'), ('A', 'C'), ('A', 'D'), ('B', 'C'), ('D', 'E')]` が出ます。`enumerate("ABCDE")` は、文字を1つずつ取り出して、`0` から番号を付けて組にする書き方で、`dict(...)` でその組を辞書にしています（`enumerate` は、教材1 第1部 第7回「繰り返し」で習いました）。

行と列に名前の付いた pandas の表（`DataFrame`）なら、名前をそのまま点の名前にして作れます。

```python
adj_df = pd.DataFrame(adj, index=list("ABCDE"), columns=list("ABCDE"))
print(adj_df)

M2 = nx.from_pandas_adjacency(adj_df)
print(list(M2.edges))
```

次の表と、`[('A', 'B'), ('A', 'C'), ('A', 'D'), ('B', 'C'), ('D', 'E')]` が出ます。

```text
   A  B  C  D  E
A  0  1  1  1  0
B  1  0  1  0  0
C  1  1  0  0  0
D  1  0  0  0  1
E  0  0  0  1  0
```

`from_pandas_adjacency` は、表の行と列の名前を、点の名前にします。向きのあるネットワークにしたいときは、`create_using=nx.DiGraph` を付けます。同じネットワークを、線の一覧からも、隣接行列からも作れました。**同じつながりを表していれば、元の形が違っても、できあがるネットワークの点と線は同じ**です。

### やってみよう

`adj` の1行目の `[0, 1, 1, 1, 0]` を `[0, 1, 1, 0, 0]` に、4行目の `[1, 0, 0, 0, 1]` を `[0, 0, 0, 0, 1]` に変えて、`M` を作り直し、線の一覧がどう変わるか見ましょう（`A` と `D` の線が無くなります）。確かめたら、元に戻します。

## 所属の表からつながりを作る

「誰が、どのサークルに入っているか」のように、**所属**の表からも、ネットワークを作れます。この表には、人と人の線は書かれていません。そこで、「同じサークルにいる人どうしは、つながっている」と決めて、線を作ります。これは、データに書かれていない線を、**こちらが決めて作る**作業です。

## 実例：サークルの所属表から、人のつながりを作る

5人の学生 `P` から `T` が、3つのサークルに入っているとします（人の名前は記号です）。

```python
member_text = """person,club
P,music
P,tennis
Q,music
R,tennis
R,music
S,tennis
T,chess
S,chess
"""
member_df = pd.read_csv(io.StringIO(member_text))

# サークルごとに、メンバーを見る
for club, group in member_df.groupby("club"):
    print(club, list(group["person"]))
```

`chess ['T', 'S']`、`music ['P', 'Q', 'R']`、`tennis ['P', 'R', 'S']` が出ます。`groupby` は、同じ値（ここではサークル名）の行ごとにまとめる関数で、`for` で、まとまりを1つずつ取り出しています（教材1 第1部 第11回「pandas」では、`groupby` をグループごとの平均を出すのに使いました。ここでは「サークルごとにまとめて取り出す」と読んでください）。

次に、サークルごとに、メンバーの2人組をすべて作ります。`itertools.combinations` を使います。

```python
from itertools import combinations
from collections import Counter

print(list(combinations(["P", "Q", "R"], 2)))   # 3人から2人を選ぶ組み合わせ

shared = Counter()   # 2人が、いくつのサークルで一緒か、を数える入れ物
for club, group in member_df.groupby("club"):
    for pair in combinations(sorted(group["person"]), 2):
        shared[pair] += 1

print(dict(shared))
```

`[('P', 'Q'), ('P', 'R'), ('Q', 'R')]` と、`{('S', 'T'): 1, ('P', 'Q'): 1, ('P', 'R'): 2, ('Q', 'R'): 1, ('P', 'S'): 1, ('R', 'S'): 1}` が出ます。`combinations(リスト, 2)` は、リストから2つを選ぶ組み合わせを、順番の違いを区別せずにすべて出します。`sorted(...)` で名前の順に並べておくのは、`('P', 'R')` と `('R', 'P')` を、別の組にしないためです。`Counter` は、数えるための辞書のようなもので、`shared[pair] += 1` で、その組の数を1つ増やします（数えていなかった組は、`0` から始まります）。`P` と `R` は、`music` と `tennis` の2つのサークルで一緒なので、`2` です。

数えた結果を、重みつきのネットワークにします。

```python
triples = [(a, b, n) for (a, b), n in shared.items()]   # (人1, 人2, 一緒のサークルの数)

C = nx.Graph()
C.add_weighted_edges_from(triples)

print(C.number_of_nodes(), C.number_of_edges())
print(dict(C.degree))
print(C["P"]["R"]["weight"])
```

`5 6`、`{'S': 3, 'T': 1, 'P': 3, 'Q': 2, 'R': 3}`、`2` が出ます。5人、6本の線のネットワークです。`[(a, b, n) for (a, b), n in shared.items()]` は、`shared` の1つずつから、組の2人と数を取り出して、3つ組にしたリストを作る書き方です（第2回「ネットワークとは」の `[ ... for ... in ...]` と同じ形です）。

図に描きます。線の太さは、一緒のサークルの数です。

```python
pos_c = {"P": (0, 0), "Q": (-1, 1), "R": (-1, -1), "S": (1, 0), "T": (2, 0)}
widths = [C[u][v]["weight"] * 2 for u, v in C.edges]   # 重みの2倍を、線の太さにする

nx.draw(C, pos_c, with_labels=True, node_color="lightyellow", edgecolors="gray", width=widths)
plt.show()
```

`P`、`Q`、`R` が三角形のようにつながり、`P` と `R` の間の線がいちばん太くなります。`P` と `S`、`R` と `S` もつながり、`S` から `T` への線が、右へ1本伸びる図が出ます。`T` は `chess` にだけ入っていて、同じサークルにいるのは `S` だけなので、線が1本です。

この結果から、読めることがあります。

- `P`、`R`、`S` は、それぞれ3人と同じサークルにいる（次数が3）
- `T` は、`S` とだけつながっている。`T` がほかの人とつながるには、`S` を通るしかない
- `P` と `R` は、2つのサークルで一緒で、いちばん近い関係に見える

ただし、これは「同じサークルに入っている」という**所属**から、こちらが作った線です。同じサークルにいても、話したことがない人もいるでしょう。「つながっている」と言えるのは、所属が同じ、というところまでです。何を線にしたのかを、いつも覚えておきます。

## 例題

### 問1（コードを少し変える）

次のコードは、「左の人が、右の人をフォローしている」の表から、向きのないネットワークを作って、線の一覧を表示します。動かしたあと、下の空のセルで、向きのあるネットワークに作り直し、`K`、`L`、`M`、`N` それぞれの入次数を、辞書にして表示してください。

```python
follow2_text = """follower,followed
K,L
K,M
L,M
M,K
N,K
"""
follow2_df = pd.read_csv(io.StringIO(follow2_text))

G_follow = nx.from_pandas_edgelist(follow2_df, "follower", "followed")
print(list(G_follow.edges))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「ネットワーク分析の初心者です。pandas の表から NetworkX で、向きのあるネットワークを作りたいです。答えは言わずに、from_pandas_edgelist に足す引数のヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、汚れたデータからネットワークを作って、点の数と線の数を表示します。動かしたあと、下の空のセルで、前後の空白を取って大文字にそろえ、自己ループを取り除いてから、点の数と線の数を表示してください。整えたあとは、`4` と `3` になります。

```python
dirty2_text = """from,to
 x ,y
y,Z
z,z
Y,x
w,Z
"""
dirty2_df = pd.read_csv(io.StringIO(dirty2_text))

G_dirty2 = nx.from_pandas_edgelist(dirty2_df, "from", "to")
print(G_dirty2.number_of_nodes(), G_dirty2.number_of_edges())
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「pandas の表の文字列の、前後の空白を取って大文字にそろえたいです。答えは言わずに、使う関数の名前のヒントを 1 つだけください。」

### 問3（自分で書く）

隣接行列の表 `adj2_df`（行と列の名前は `W`、`X`、`Y`、`Z`）が、次のように作ってあります。これからネットワークを作って、線の一覧と、全員の次数を表示してください。そのあと、コメントで「いちばん次数が大きいのは誰か」を書いてください。

```python
adj2_df = pd.DataFrame(
    [[0, 1, 0, 0],
     [1, 0, 1, 1],
     [0, 1, 0, 0],
     [0, 1, 0, 0]],
    index=list("WXYZ"), columns=list("WXYZ"),
)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「NetworkX で、行と列に名前の付いた隣接行列の表から、ネットワークを作りたいです。答えは言わずに、使う関数の名前のヒントを 1 つだけください。」

### 問4（自分で書く）

4人の学生（`a` から `d`）が、3つの授業（`math`、`art`、`bio`）を取っています。表 `class_df` は、次のように作ってあります。「同じ授業を取っている」2人を線にするときの重みとして、2人が**いくつの授業で一緒か**を数えてください。そのあと、いちばん多くの授業で一緒の2人を表示します（`Counter` の `most_common(1)` が使えます。結果は `[(('a', 'b'), 3)]` の形です）。

```python
from itertools import combinations
from collections import Counter

class_df = pd.DataFrame({
    "student": ["a", "b", "c", "a", "b", "d", "a", "b", "c", "d"],
    "course": ["math"] * 3 + ["art"] * 3 + ["bio"] * 4,
})
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「授業の履修の表から、同じ授業を取っている2人の組み合わせを数えたいです。答えは言わずに、groupby と combinations をどう組み合わせるかのヒントを 1 つだけください。」

## この回のポイント

- ネットワークのデータの表は、線の一覧、隣接行列、所属の表の3つの形が多い。線の一覧からは `nx.from_pandas_edgelist`、隣接行列からは `nx.from_pandas_adjacency` や `nx.from_numpy_array` で作れる
- 向きがあるかどうかは、表には書かれていない。データの意味を考えて、`create_using=nx.DiGraph` を付けるか決める。重みは `edge_attr` で教える
- データから作ったら、まず点の数と線の数を確かめる。表記ゆれ、重複、自己ループがあると、数が思ったとおりにならない。`.str.strip()`、`.str.upper()`、`remove_edges_from` で整える
- 所属の表から作る線は、こちらが「同じところにいる」と決めて作ったもの。何を線にしたのかを覚えておく

## 解答

### 問1の解答

```python
D_follow = nx.from_pandas_edgelist(follow2_df, "follower", "followed", create_using=nx.DiGraph)
print(dict(D_follow.in_degree))
```

`{'K': 2, 'L': 1, 'M': 2, 'N': 0}` が出ます。`K` は `M` と `N` から、`M` は `K` と `L` からフォローされているので、入次数は `2` です。向きのないネットワークでは、`K-M` と `M-K` が1本にまとまり、線が4本になっていました（`[('K', 'L'), ('K', 'M'), ('K', 'N'), ('L', 'M')]`）。向きをつけると、5本の線が、そのまま残ります。

### 問2の解答

```python
clean2_df = dirty2_df.copy()
for col in ["from", "to"]:
    clean2_df[col] = clean2_df[col].str.strip().str.upper()

G_clean2 = nx.from_pandas_edgelist(clean2_df, "from", "to")
G_clean2.remove_edges_from(list(nx.selfloop_edges(G_clean2)))
print(G_clean2.number_of_nodes(), G_clean2.number_of_edges())
```

`4 3` が出ます。整える前は、`7 5` でした（`' x '`、`x`、`z`、`Z`、`Y` などが別々の点になっていました）。整えると、点は `W`、`X`、`Y`、`Z` の4個です。`X,Y` と `Y,X` は1本にまとまり、`Z,Z` の自己ループを取り除いて、残りは `X-Y`、`Y-Z`、`W-Z` の3本です。

### 問3の解答

```python
H = nx.from_pandas_adjacency(adj2_df)
print(list(H.edges))
print(dict(H.degree))

# いちばん次数が大きいのは X（3）。
```

`[('W', 'X'), ('X', 'Y'), ('X', 'Z')]` と、`{'W': 1, 'X': 3, 'Y': 1, 'Z': 1}` が出ます。`X` だけが、`W`、`Y`、`Z` の3人とつながっています。形は、`X` を真ん中にした星のようになります。

### 問4の解答

```python
shared2 = Counter()
for course, group in class_df.groupby("course"):
    for pair in combinations(sorted(group["student"]), 2):
        shared2[pair] += 1

print(dict(shared2))
print(shared2.most_common(1))
```

`{('a', 'b'): 3, ('a', 'd'): 2, ('b', 'd'): 2, ('a', 'c'): 2, ('b', 'c'): 2, ('c', 'd'): 1}` と、`[(('a', 'b'), 3)]` が出ます。`a` と `b` は、`math`、`art`、`bio` の3つとも一緒なので、`3` です。`c` と `d` は、`bio` だけが一緒なので、`1` です。同じ授業を取っていることが分かるだけで、2人が仲がよいかどうかまでは、このデータからは言えません。

次の回：第4回「ネットワークを描く」
