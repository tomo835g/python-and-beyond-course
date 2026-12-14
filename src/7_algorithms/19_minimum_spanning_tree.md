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

# 教材7「アルゴリズムとデータ構造」第19回　最小全域木（全部を安くつなぐ）

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/19_minimum_spanning_tree.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 全域木（全部の頂点をつなぐ、輪のない辺の集まり）と、最小全域木（その中で重みの合計が最小のもの）が何か、説明できる
- クラスカル法（第15回「グループをまとめる（Union-Find）」の `UnionFind` を使う）と、プリム法（`heapq` を使う）で、最小全域木を求められる
- 2つの方法が正しい理由を、「カットの性質」で直感的に説明できる。最短経路の木（第18回「最短経路」）とは、別のものだと分かる

## 先に済ませておく回

- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材7 第1回「この教材での AI の使い方」
- 教材7 第3回「計算量」
- 教材7 第4回「全探索」
- 教材7 第6回「並べ替え1」
- 教材7 第14回「ヒープと優先度つきキュー」
- 教材7 第15回「グループをまとめる（Union-Find）」
- 教材7 第16回「グラフの表し方」
- 教材7 第18回「最短経路」

## 準備

この回で使う道具を、先に読み込みます。`heapq` は第14回「ヒープと優先度つきキュー」で使いました。`random` は、あとでランダムなデータを作るのに使います。`combinations` は、「いくつかの中から、何個かを選ぶ組み合わせ」を、全部作ってくれる道具です（第4回「全探索」で使いました。あとで、全部の組み合わせを試すときに使います）。

```python
import heapq
import random
from itertools import combinations
```

Union-Find は、第15回「グループをまとめる（Union-Find）」で作った `UnionFind` を、この回で使う部分だけにして、ここに写します（1本で完結させるためです。くわしい説明は、第15回「グループをまとめる（Union-Find）」を見てください）。`union(a, b)` は、`a` と `b` を同じグループにまとめて、本当に合併したときだけ `True`、すでに同じグループなら `False` を返します。

```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n                # 根のところだけが意味を持つ（木の大きさ）
        self.count = n                     # グループの数

    def find(self, x):
        root = x
        while self.parent[root] != root:
            root = self.parent[root]
        while self.parent[x] != root:      # 経路圧縮
            next_x = self.parent[x]
            self.parent[x] = root
            x = next_x
        return root

    def union(self, a, b):
        """合併したら True、すでに同じグループなら False"""
        root_a, root_b = self.find(a), self.find(b)
        if root_a == root_b:
            return False
        if self.size[root_a] > self.size[root_b]:
            root_a, root_b = root_b, root_a    # 小さいほうを、大きいほうの下に
        self.parent[root_a] = root_b
        self.size[root_b] += self.size[root_a]
        self.count -= 1
        return True
```

## 全域木とは

7つの町 A〜G を、水道管でつなぐことを考えます。町と町の間に、水道管を引ける道があって、その工事の費用（単位は、百万円とします）が分かっています。町が**頂点**、引ける道が**辺**、費用が辺の**重み**です（第16回「グラフの表し方」、第18回「最短経路」の、重み付きの無向グラフです）。

```python
town_edges = [
    ("A", "B", 7), ("A", "D", 5), ("B", "C", 8), ("B", "D", 9), ("B", "E", 7), ("C", "E", 5),
    ("D", "E", 15), ("D", "F", 6), ("E", "F", 8), ("E", "G", 9), ("F", "G", 11),
]
towns = "ABCDEFG"                          # 文字列を、1 文字ずつの町の名前として使う

print("町の数 V =", len(towns), "／ 辺の数 E =", len(town_edges))
print("全部の辺の重みの合計：", sum(w for _, _, w in town_edges))
```

`for _, _, w in town_edges` は、`(町, 町, 重み)` の組から、重みだけを取り出す書き方です（`_` は「使わない」の印）。出力は、次のとおりです。

```text
町の数 V = 7 ／ 辺の数 E = 11
全部の辺の重みの合計： 90
```

11本の道の全部に、水道管を引くと、費用は 90 です。でも、「どの町にも水が届く」だけなら、全部の道に引かなくても済みます。町 A から町 B へ、直接引かなくても、A から D、D から… と回って届けばよいからです。

このように、**全部の頂点をつなぎ、輪（ぐるっと回って元に戻る道）が無い**ように選んだ辺の集まりを、**全域木**と呼びます。

- 全部の頂点が、辺をたどって行き来できる（つながっている）
- 輪が無い。輪があると、その輪の辺を1本抜いても、つながりは保てるので、むだになる
- この2つが成り立つとき、辺の数は、頂点の数 V より 1 少ない、**V − 1 本**になる（つながっていて、輪が無い図形を「木」と呼びます。木は、頂点が V 個なら、辺はいつも V − 1 本です）

そして、全域木の中で、**辺の重みの合計が最小**のものを、**最小全域木**と呼びます。この回の主題は、これを効率よく求める方法です。

まず、手で1つ作ってみます。辺の集まりが、全域木になっているかを調べる関数を書きます。`UnionFind` で、輪が無いこと（`union` が、いつも `True`）と、辺の数が V − 1 本であることを確かめます。

```python
def is_spanning_tree(vertices, tree_edges):
    """tree_edges が、vertices の全域木になっているか"""
    index = {v: i for i, v in enumerate(vertices)}   # 町の名前 → 0, 1, 2, ...
    uf = UnionFind(len(vertices))
    for a, b, _ in tree_edges:
        if not uf.union(index[a], index[b]):
            return False                             # 輪ができた
    return len(tree_edges) == len(vertices) - 1      # 輪が無くて V - 1 本なら、全部つながっている

hand_made = [("A", "B", 7), ("B", "C", 8), ("B", "D", 9), ("B", "E", 7), ("E", "F", 8), ("E", "G", 9)]
print(is_spanning_tree(towns, hand_made), "／ 費用：", sum(w for _, _, w in hand_made))

with_cycle = [("A", "B", 7), ("B", "D", 9), ("A", "D", 5), ("D", "E", 15), ("E", "F", 8), ("E", "G", 9)]
print(is_spanning_tree(towns, with_cycle), "（A-B-D-A が輪）")
```

「辺の数が V − 1 本で、輪が無ければ、全部つながっている」ことを使っています。出力は、次のとおりです。

```text
True ／ 費用： 48
False （A-B-D-A が輪）
```

手で作った全域木は、費用 48 でした。全部の道に引くより安いですが、これが最小かは、まだ分かりません。

### やってみよう

`hand_made` の `("B", "D", 9)` を `("A", "D", 5)` に変えて、`is_spanning_tree(towns, hand_made)` を動かしましょう。費用は、いくつになるでしょうか。確かめたら、元に戻します。

## 全部試すと、どうなるか

最小全域木を求める、いちばん素直な方法は、**辺の選び方を全部試す**ことです（第4回「全探索」と同じ考え方です）。11本から 6本を選ぶ組み合わせを、全部作って、全域木になっているものの中で、費用が最小のものを探します。

```python
def brute_force_mst(vertices, edges):
    """V - 1 本の選び方を全部試して、最小の全域木を探す"""
    best = None
    count_trees = 0
    for chosen in combinations(edges, len(vertices) - 1):
        if is_spanning_tree(vertices, chosen):
            count_trees += 1
            cost = sum(w for _, _, w in chosen)
            if best is None or cost < best[0]:
                best = (cost, chosen)
    return best, count_trees

best, count_trees = brute_force_mst(towns, town_edges)
print("全域木の数：", count_trees)
print("最小の費用：", best[0])
print("そのときの辺：", list(best[1]))
```

`best` は、`(費用, 辺の組)` の `tuple` です。出力は、次のとおりです。

```text
全域木の数： 141
最小の費用： 39
そのときの辺： [('A', 'B', 7), ('A', 'D', 5), ('B', 'E', 7), ('C', 'E', 5), ('D', 'F', 6), ('E', 'G', 9)]
```

この小さなグラフでさえ、全域木が 141 通りあり、最小の費用は 39 です（全部の道に引く 90 の、半分以下です）。でも、この方法は、すぐに行き詰まります。辺が 30 本、頂点が 15 個のグラフでも、「30 本から 14 本を選ぶ」組み合わせは、約 1 億 4500 万通りもあります。もっと賢い方法が必要です。

その賢い方法が、次の2つです。どちらも、「安い辺から、順に使う」という、**貪欲**（欲ばり）な考え方でできています。貪欲法は、第21回「貪欲法」で、あらためて扱います。

### やってみよう

`combinations(edges, len(vertices) - 1)` が、11 本から 6 本を選ぶ組み合わせを、いくつ作るか、`len(list(combinations(town_edges, 6)))` で確かめましょう（462 になります）。そのうち、全域木になっているのは、141 通りだけでした。

## クラスカル法：安い辺から、輪を作らないものだけ採用する

**クラスカル法**は、次の手順です。

1. 辺を、**重みの小さい順**に並べる
2. 先頭から1本ずつ見る。その辺の両端が、**まだ別のグループ**なら採用して、2つのグループを合併する
3. 両端が、すでに**同じグループ**なら、その辺を足すと輪ができるので、見送る
4. V − 1 本、採用したら（またはすべての辺を見たら）終わり

「同じグループか」の判定と、合併に、第15回「グループをまとめる（Union-Find）」の `UnionFind` を使います。`union` が `True` を返したときが「別のグループだったので、合併した（採用する）」、`False` のときが「同じグループだった（見送る）」です。

まず、動きが見えるように、採用か見送りかを表示する版を動かします。

```python
def kruskal(vertices, edges, show=False):
    """最小全域木の辺の一覧を返す（クラスカル法）"""
    index = {v: i for i, v in enumerate(vertices)}
    uf = UnionFind(len(vertices))
    chosen = []
    for a, b, w in sorted(edges, key=lambda e: e[2]):      # 重みの小さい順
        if uf.union(index[a], index[b]):                   # 別のグループだった → 採用
            chosen.append((a, b, w))
            if show:
                print(f"採用   {a}-{b}（{w}）  グループの数：{uf.count}")
        elif show:
            print(f"見送り {a}-{b}（{w}）  すでに同じグループ")
    return chosen

mst_edges = kruskal(towns, town_edges, show=True)
print("最小全域木：", mst_edges)
print("費用の合計：", sum(w for _, _, w in mst_edges))
```

`sorted(edges, key=lambda e: e[2])` は、各辺 `e` の 3つ目（重み）で並べ替える書き方です（`lambda` は、名前のない短い関数をその場で作る書き方で、第6回「並べ替え1」で使いました。教材1 第1部 第8回「関数」の `def` と同じ働きをします）。出力は、次のとおりです。

```text
採用   A-D（5）  グループの数：6
採用   C-E（5）  グループの数：5
採用   D-F（6）  グループの数：4
採用   A-B（7）  グループの数：3
採用   B-E（7）  グループの数：2
見送り B-C（8）  すでに同じグループ
見送り E-F（8）  すでに同じグループ
見送り B-D（9）  すでに同じグループ
採用   E-G（9）  グループの数：1
見送り F-G（11）  すでに同じグループ
見送り D-E（15）  すでに同じグループ
最小全域木： [('A', 'D', 5), ('C', 'E', 5), ('D', 'F', 6), ('A', 'B', 7), ('B', 'E', 7), ('E', 'G', 9)]
費用の合計： 39
```

読み方のこつは、次のとおりです。

- 重み 5 の辺 A-D、C-E、重み 6 の D-F、重み 7 の A-B、B-E までは、すべて別のグループどうしをつなぐので、採用する。グループの数は 7 から、1 本ごとに 1 ずつ減る
- B-C（8）は、B と C が、B-E、C-E を通って、すでにつながっているので、見送る。足すと、B-C-E-B の輪ができてしまう
- E-F（8）、B-D（9）も、同じ理由で見送る。そのあと E-G（9）を採用すると、グループが 1 つになる
- 採用した辺は 6 本（V − 1 本）。残りの F-G（11）、D-E（15）は、見る必要がない。上のコードは、念のため最後まで見ています

結果は、さきほどの全部試す方法と、同じ 39 でした。辺が同じ重みのときは、どれを先に見るかで、選ばれる辺が変わることがあります（最小の費用は、変わりません）。ここでは、重みが同じ辺（8 が 2 本、9 が 2 本など）でも、結果の費用が変わらないことを、あとで確かめます。

### やってみよう

`town_edges` の `("B", "D", 9)` の `9` を `1` に変えて、`kruskal(towns, town_edges, show=True)` を動かし、採用される辺と、費用がどう変わるか見ましょう。確かめたら `9` に戻します。

## プリム法：1つの町から、つなぐ範囲を広げていく

**プリム法**は、見方が違います。1つの頂点から始めて、**つながった範囲を、1つずつ広げていく**方法です。第18回「最短経路」のダイクストラ法に、よく似ています。

1. 好きな頂点を 1 つ選んで、「つながった頂点」の集まりにする
2. 「つながった頂点」から、まだ入っていない頂点へのびる辺の中で、**重みが最小の辺**を選んで、採用する。その先の頂点を、「つながった頂点」に加える
3. 全部の頂点が入るまで、2 を繰り返す

「重みが最小の辺を選ぶ」ところに、`heapq` を使います。ヒープには、`(重み, 今の頂点, 行き先)` の `tuple` を入れます。取り出した辺の行き先が、すでに「つながった頂点」に入っていたら、ダイクストラ法と同じく、**捨てます**。

隣接リストは、第18回「最短経路」と同じ形（`(隣の頂点, 重み)` を並べた `list`）です。

```python
def make_adj(edges):
    """辺の一覧から、隣接リスト（無向グラフ）を作る"""
    adj = {}
    for a, b, w in edges:
        adj.setdefault(a, []).append((b, w))
        adj.setdefault(b, []).append((a, w))
    return adj

def prim(adj, start, show=False):
    """start から広げて、最小全域木の辺の一覧を返す（プリム法）"""
    visited = {start}                                      # つながった頂点
    chosen = []
    heap = [(w, start, v) for v, w in adj[start]]          # (重み, 今の頂点, 行き先)
    heapq.heapify(heap)
    while heap:
        w, u, v = heapq.heappop(heap)                      # 重みが最小の辺を取り出す
        if v in visited:
            if show:
                print(f"捨てる {u}-{v}（{w}）  {v} は、すでにつながっている")
            continue
        visited.add(v)
        chosen.append((u, v, w))
        if show:
            print(f"採用   {u}-{v}（{w}）  つながった町：{len(visited)} 個")
        for x, wx in adj[v]:
            if x not in visited:
                heapq.heappush(heap, (wx, v, x))
    return chosen

town_adj = make_adj(town_edges)
prim_edges = prim(town_adj, "A", show=True)
print("最小全域木：", prim_edges)
print("費用の合計：", sum(w for _, _, w in prim_edges))
```

出力は、次のとおりです。

```text
採用   A-D（5）  つながった町：2 個
採用   D-F（6）  つながった町：3 個
採用   A-B（7）  つながった町：4 個
採用   B-E（7）  つながった町：5 個
採用   E-C（5）  つながった町：6 個
捨てる B-C（8）  C は、すでにつながっている
捨てる F-E（8）  E は、すでにつながっている
捨てる D-B（9）  B は、すでにつながっている
採用   E-G（9）  つながった町：7 個
捨てる F-G（11）  G は、すでにつながっている
捨てる D-E（15）  E は、すでにつながっている
最小全域木： [('A', 'D', 5), ('D', 'F', 6), ('A', 'B', 7), ('B', 'E', 7), ('E', 'C', 5), ('E', 'G', 9)]
費用の合計： 39
```

読み方のこつは、次のとおりです。

- A から出る辺は、A-D（5）と A-B（7）。小さい A-D を採用して D が入る。すると D から出る辺 D-F（6）、D-B（9）、D-E（15）がヒープに加わる
- 次に小さい D-F（6）、A-B（7）、B-E（7）、E-C（5）と、つながる範囲が広がっていく。E-C は、E が入ったあとで、はじめてヒープに入るので、取り出されるのは、そのあと
- 先に入った B-C（8）、E-F の 8、D-B（9）などは、行き先がすでにつながったあとで取り出されるので、捨てる

クラスカル法と、採用された辺の**組**は同じです（取り出された順や、辺の向きの書き方が違うだけです）。費用も 39 です。

### やってみよう

`prim(town_adj, "A", show=True)` の `"A"` を `"G"` に変えて動かしましょう。採用される順は変わりますが、費用の合計は、変わらないはずです。

## なぜ正しいか：カットの性質

どちらの方法も、「そのとき安い辺を、採用する」という欲ばりな選び方です。それなのに、なぜ、全体で最小になるのでしょうか。理由は、次の**カットの性質**です。

頂点を、2つの組 S と、それ以外に分けます（これを**カット**と呼びます）。S と、それ以外をまたぐ辺のうち、**重みが最小の辺**は、**最小全域木に入れてよい**（重みがすべて違うときは、必ず入る）。

たとえば、`{A, B, D}` と、残りの `{C, E, F, G}` に分けます。またぐ辺は、B-C（8）、B-E（7）、D-E（15）、D-F（6）です。その中で最小は、D-F（6）で、実際に最小全域木に入っています。コードでも確かめられます。

```python
group = {"A", "B", "D"}
crossing = [(a, b, w) for a, b, w in town_edges if (a in group) != (b in group)]   # 片方だけが group に入る辺
print("またぐ辺：", crossing)
print("その中で最小：", min(crossing, key=lambda e: e[2]))
print("最小全域木に入っている？", min(crossing, key=lambda e: e[2]) in mst_edges)
```

`(a in group) != (b in group)` は、「`a` と `b` の片方だけが `group` に入っている」という条件です。出力は、次のとおりです。

```text
またぐ辺： [('B', 'C', 8), ('B', 'E', 7), ('D', 'E', 15), ('D', 'F', 6)]
その中で最小： ('D', 'F', 6)
最小全域木に入っている？ True
```

**なぜ、そう言えるか**を、直感的に説明します。カットをまたぐ辺のうち、最小のものを e とします。もし、ある全域木 T が、e を使っていなかったとします。T に e を足すと、輪ができます。この輪は、カットを一度またいで行ったら、どこかで、もう一度またいで戻ってくるので、e のほかに、もう 1 本、カットをまたぐ辺 f を含みます。e は、またぐ辺の中で最小ですから、e の重みは、f の重み以下です。そこで、T から f を抜いて、e を足せば、まだ全域木のまま（輪は、f を抜いて消える）で、重みの合計は、増えません。つまり、e を使う全域木のほうが、同じかそれ以上に安いのです。だから、e は、使ってよいと言えます。

ここから、2つの方法が正しいことが分かります。ただし、2つの方法では、途中までに採用した辺があります。そこで、カットは、**採用済みの辺が、どれもカットをまたがない**ように選びます。そうすれば、上の説明で抜く f は、採用済みの辺ではないので、「採用済みの辺を全部含む最小全域木」が、e を足したあとも、ある、と言えます。これを 1 本ずつ繰り返すので、最後にできる全域木は、最小です。

- **プリム法**：「つながった頂点」の集まりを S と考えます。採用済みの辺は、どれも S の中にあるので、カットをまたぎません。ヒープから取り出す、最小の辺（行き先がまだつながっていないもの）は、S と、それ以外をまたぐ辺の中で最小。だから、採用してよい
- **クラスカル法**：辺 e を採用するのは、両端が別のグループのとき。e の片方の端のグループを S と考えます。採用済みの辺は、どれもグループの中にあるので、カットをまたぎません。e より先に見た辺は、採用された（両端が同じグループになった）か、見送られた（両端がもともと同じグループだった）かなので、どれも S をまたぎません。S をまたぐ辺は、まだ見ていない辺だけで、その重みは e 以上です。だから、e は、S をまたぐ辺の最小で、採用してよい

どちらも、「安い辺を、いま採用しても、あとで困らない」ことが、カットの性質で保証されています。ここでの説明は、直感的なものです。きちんとした証明は、ほかの本や、AI に聞いてみてください。

### やってみよう

`group = {"A", "B", "D"}` を、`{"C"}` に変えて、またぐ辺と、その最小を見ましょう。C に出入りする辺のうち、最小のものは、最小全域木に入っているでしょうか。

## 最短経路の木との違い

第18回「最短経路」のダイクストラ法でも、`parent` をたどると、スタートから各頂点への道が、木の形になりました（**最短経路の木**）。これも、全部の頂点をつなぐ、輪の無い辺の集まりで、全域木です。最小全域木と、同じものでしょうか。

町 A を、スタートにして、ダイクストラ法で、最短経路の木を作って、比べます。ダイクストラ法は、第18回「最短経路」の `dijkstra_with_parent` と同じです。

```python
def dijkstra_with_parent(adj, start):
    dist = {start: 0}
    parent = {start: None}
    done = set()
    heap = [(0, start)]
    while heap:
        d, v = heapq.heappop(heap)
        if v in done:
            continue
        done.add(v)
        for w, cost in adj[v]:
            new_d = d + cost
            if w not in dist or new_d < dist[w]:
                dist[w] = new_d
                parent[w] = v
                heapq.heappush(heap, (new_d, w))
    return dist, parent

dist, parent = dijkstra_with_parent(town_adj, "A")
weight_of = {frozenset((a, b)): w for a, b, w in town_edges}     # 辺（順番なし）→ 重み
shortest_tree = [(parent[v], v, weight_of[frozenset((parent[v], v))]) for v in towns if parent[v] is not None]

def edge_set(edges):
    """辺の向きを気にせず比べるために、frozenset の集まりにする"""
    return {frozenset((a, b)) for a, b, _ in edges}

print("A からの最短経路の木：", shortest_tree)
print("  費用の合計：", sum(w for _, _, w in shortest_tree))
print("最小全域木        ：", mst_edges)
print("  費用の合計：", sum(w for _, _, w in mst_edges))
print("同じ辺の集まり？", edge_set(shortest_tree) == edge_set(mst_edges))
print("最短経路の木にだけある辺：", sorted(tuple(sorted(e)) for e in edge_set(shortest_tree) - edge_set(mst_edges)))
```

`frozenset((a, b))` は、順番を気にしない、変えられない集合です。`A-B` と `B-A` を、同じ辺として扱うために使っています（`set` は教材1 第1部 第5回「辞書と集合」、`frozenset` は、辞書のキーや、`set` の中身にできる `set` と考えてください）。出力は、次のとおりです。

```text
A からの最短経路の木： [('A', 'B', 7), ('B', 'C', 8), ('A', 'D', 5), ('B', 'E', 7), ('D', 'F', 6), ('F', 'G', 11)]
  費用の合計： 44
最小全域木        ： [('A', 'D', 5), ('C', 'E', 5), ('D', 'F', 6), ('A', 'B', 7), ('B', 'E', 7), ('E', 'G', 9)]
  費用の合計： 39
同じ辺の集まり？ False
最短経路の木にだけある辺： [('B', 'C'), ('F', 'G')]
```

最短経路の木は、費用が 44 で、最小全域木の 39 より高く、辺の集まりも違います。違いは、「何を小さくしたいか」です。

- **最短経路の木**：スタートから**各頂点までの道の長さ**を、それぞれ、できるだけ短くする。だから、スタートから、各頂点への道が、枝分かれした形になる。スタートを変えると、木も変わることがある
- **最小全域木**：**辺の重みの合計**を、できるだけ小さくする。どの頂点が、どこからつながるかは、気にしない。スタートも、決める必要が無い

たとえば、町 G は、最短経路の木では、A から 22 の道（A、D、F、G）で、辺 F-G（11）を使います。最小全域木は、G につなぐ辺を、いちばん安い E-G（9）にします（そのかわり、A から G までの道は、A、B、E、G の、7 + 7 + 9 = 23 と、少し長くなります）。

プリム法と、ダイクストラ法は、コードがよく似ていますが、ヒープに入れる値が違います。ダイクストラ法は「スタートからの距離の合計」、プリム法は「その辺 1 本だけの重み」です。

### やってみよう

`dijkstra_with_parent(town_adj, "A")` の `"A"` を `"E"` に変えて、最短経路の木を作り直し、費用の合計を見ましょう。スタートを変えると、最短経路の木は、変わるでしょうか。最小全域木は、どうでしょうか。

## 手間と、使い分け

**手間**は、頂点 V 個、辺 E 本のとき、次のとおりです（第3回「計算量」の書き方）。

- クラスカル法：辺を並べ替えるのに、O(E log E)。そのあと、E 本について、`union` を呼ぶ（第15回「グループをまとめる（Union-Find）」のとおり、1回の手間は、ほぼ一定）。辺の数は、頂点の組の数 V² 以下なので、log E は log V の定数倍で、全体で **O(E log V)**
- プリム法：ヒープに入れる回数は、高々 2E 回で、入れる、取り出すは、それぞれ O(log E)（第14回「ヒープと優先度つきキュー」）。全体で、同じく **O(E log V)**（つながったグラフでは、E は V − 1 以上なので、頂点の数 V の分の手間は、ここに含まれます）

どちらも、手間は同じ程度です。使い分けの目安は、次のとおりです。

- 辺の一覧（`(頂点, 頂点, 重み)` の `list`）がすでにある → クラスカル法（並べ替えて、前から見ていくだけ。`UnionFind` があれば、短く書ける）
- 隣接リストがすでにある → プリム法（第18回「最短経路」のダイクストラ法と、ほぼ同じ形で書ける）
- ほぼ、どの2頂点の間にも辺がある、辺がとても多いグラフでは、ヒープを使わずに書くプリム法（手間は O(V²)）が速いことが知られている（この教材では扱わない）

2つの方法が、いつも同じ費用になることを、ランダムなグラフで確かめます。小さいグラフでは、全部試す方法（`brute_force_mst`）の答えとも比べます。重みは 1〜10 の整数にするので、同じ重みの辺がたくさんできます。そのときは、最小全域木が何通りもできるので、辺の集まりではなく、費用だけを比べます。

```python
def random_connected_edges(n, extra, seed):
    """頂点 0〜n-1 の、つながったグラフを、ランダムに作る（重みは 1〜10）"""
    rng = random.Random(seed)
    edges = {}
    for v in range(1, n):                                  # まず、全体がつながるように、木を作る
        u = rng.randrange(v)
        edges[(u, v)] = rng.randint(1, 10)
    while len(edges) < n - 1 + extra:                      # 辺を足す
        a, b = sorted(rng.sample(range(n), 2))
        edges.setdefault((a, b), rng.randint(1, 10))
    return [(a, b, w) for (a, b), w in edges.items()]

def total(edges):
    return sum(w for _, _, w in edges)

for seed in range(5):
    vertices = list(range(6))
    edges = random_connected_edges(6, 4, seed)             # 頂点 6 個、辺 9 本
    cost_k = total(kruskal(vertices, edges))
    cost_p = total(prim(make_adj(edges), 0))
    cost_b = brute_force_mst(vertices, edges)[0][0]
    print(f"seed={seed}：クラスカル {cost_k}、プリム {cost_p}、全部試す {cost_b}")
    assert cost_k == cost_p == cost_b

big_edges = random_connected_edges(500, 1500, seed=1)
big_k = total(kruskal(range(500), big_edges))
big_p = total(prim(make_adj(big_edges), 0))
print(f"頂点 500 個、辺 {len(big_edges)} 本：クラスカル {big_k}、プリム {big_p}")
assert big_k == big_p
```

`random_connected_edges` は、まず、各頂点を、それより前の頂点のどれかにつなぐ（これで、全体がつながる）、そのあと、辺を足します。`kruskal` の中では、頂点の一覧を `enumerate(vertices)` と `len(vertices)` にしか使わないので、文字列 `"ABCDEFG"`、`list`、`range(500)` のどれでも渡せます。`edges.setdefault((a, b), ...)` は、すでにある辺なら、そのままにします。出力は、次のとおりです。

```text
seed=0：クラスカル 21、プリム 21、全部試す 21
seed=1：クラスカル 31、プリム 31、全部試す 31
seed=2：クラスカル 25、プリム 25、全部試す 25
seed=3：クラスカル 29、プリム 29、全部試す 29
seed=4：クラスカル 14、プリム 14、全部試す 14
頂点 500 個、辺 1999 本：クラスカル 1016、プリム 1016
```

全部試す方法と、2つの方法が、全部一致しました。大きいグラフでも、2つは同じ費用になります。

**つながっていないグラフ**では、どうなるでしょうか。全部の頂点をつなぐ全域木は、そもそも作れません。クラスカル法は、途中でやめず、見られる辺を全部見て、**グループごとの最小全域木**（**最小全域森**）を作ります。採用した辺の数が V − 1 本に届かないことで、つながっていないと分かります。

```python
split_edges = [("A", "B", 3), ("B", "C", 1), ("D", "E", 2)]     # A-B-C と D-E は、つながっていない
forest = kruskal("ABCDE", split_edges)
print("採用した辺：", forest)
print("辺の数 =", len(forest), "／ V - 1 =", len("ABCDE") - 1)
```

出力は、`採用した辺： [('B', 'C', 1), ('D', 'E', 2), ('A', 'B', 3)]` と、`辺の数 = 3 ／ V - 1 = 4` です。辺が 3 本で、4 本に届かないので、5 つの町は、2 つ以上のグループに分かれたままだと分かります。採用した辺 1 本ごとにグループが 1 つ減るので、グループの数は、5 − 3 = 2 です。

### やってみよう

`split_edges` に、`("C", "D", 10)` を足して、もう一度動かしましょう。辺の数は、いくつになるでしょうか。

## 実例：近い町どうしを結ぶ、通信ケーブル

12 の町が、平面の上にあって、町と町を、まっすぐなケーブルで結べるとします。ケーブルの費用は、町どうしの**距離**に比例します。全部の町が、通信できるようにする、ケーブルの最小の長さを求めます。

町は、0〜100 の座標を、ランダムに作ります（乱数は固定）。どの2つの町の間にも、辺があるものとして、辺の重みを、町の間の距離にします。

```python
import math

rng = random.Random(0)
points = [(rng.randint(0, 100), rng.randint(0, 100)) for _ in range(12)]     # 12 の町の座標
print("町の座標：", points)

edges = []
for i in range(len(points)):
    for j in range(i + 1, len(points)):
        edges.append((i, j, math.dist(points[i], points[j])))   # 町 i と町 j の距離
print("辺の数：", len(edges))

mst = kruskal(range(len(points)), edges)
print("最小全域木の辺の数：", len(mst))
print("ケーブルの長さの合計：", round(total(mst), 1))
```

`math.dist` は、2 点の間の距離を返す、標準ライブラリの関数です（教材1 第1部 第9回「ライブラリを使う」）。12 の町のどの2つにも辺があるので、辺は、12 × 11 ÷ 2 = 66 本です。出力は、次のとおりです。

```text
町の座標： [(49, 97), (53, 5), (33, 65), (62, 51), (100, 38), (61, 45), (74, 27), (64, 17), (36, 17), (96, 12), (79, 32), (68, 90)]
辺の数： 66
最小全域木の辺の数： 11
ケーブルの長さの合計： 222.9
```

66 本の辺のうち、必要なのは 11 本だけで、合計の長さは、約 222.9 です。

「そんなに難しくせずに、各町から、**いちばん近い町**へだけ、ケーブルをつなげばよいのでは」と考える人もいるでしょう。それで、全部の町がつながるか、確かめます。

```python
uf = UnionFind(len(points))
nearest_edges = set()
for i in range(len(points)):
    # i から見て、いちばん近い町 j を探す（i 自身は除く）
    j = min((k for k in range(len(points)) if k != i), key=lambda k: math.dist(points[i], points[k]))
    nearest_edges.add((min(i, j), max(i, j)))              # 同じ辺を、2 回数えないように
    uf.union(i, j)

nearest_length = sum(math.dist(points[i], points[j]) for i, j in nearest_edges)
print("辺の数：", len(nearest_edges), "／ ケーブルの長さの合計：", round(nearest_length, 1))
print("つながったグループの数：", uf.count)
```

`(k for k in range(len(points)) if k != i)` は、i 以外の町の番号を、1 つずつ作る書き方です（`[...]` の内包表記の、`list` を作らない版です）。`min(..., key=...)` は、`key` で測った値が最小の要素を返します。出力は、次のとおりです。

```text
辺の数： 9 ／ ケーブルの長さの合計： 164.9
つながったグループの数： 3
```

いちばん近い町だけにつなぐと、ケーブルは 164.9 と短くなりますが、町が、いくつかのグループに分かれて、**全部はつながりません**。「全部の町がつながる」という条件を守りつつ、最小にするのが、最小全域木です。

## 例題

### 問1：重みを変えると、最小全域木は変わるか（やさしい）

次のコードは、さきほどの `town_edges` から、最小全域木を求めて、費用を表示します。町 C と町 E の間の費用 `5` を `20` に変えた辺の一覧 `new_edges` を作って、最小全域木の費用が、どう変わるかを表示してください（このセルの前に、`kruskal` のセルを、実行しておきます）。

```python
mst = kruskal(towns, town_edges)
print(sum(w for _, _, w in mst), mst)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。辺の一覧 town_edges から、クラスカル法で最小全域木を求める関数 kruskal があります。答えは言わずに、辺の一覧のうち 1 本だけ重みを変えた新しい一覧を作るには、どう書けばよいか、ヒントを1つだけください。」

### 問2：いちばん高い全域木（やや易しい）

辺の重みの合計が、**最大**の全域木（**最大全域木**）を求めたいとします。たとえば、「つなぐと儲かる額」が重みのときです。`kruskal` を少し変えて、最大全域木の費用を、`town_edges` で求めてください。変えるところは、1 か所で済みます。`kruskal` のセルを、実行しておきます。

```python
print(sum(w for _, _, w in kruskal(towns, town_edges)))     # 最小は 39
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。クラスカル法は、辺を重みの小さい順に並べて見ていきます。答えは言わずに、最大全域木を求めるには、並べ方をどう変えればよいか、ヒントを1つだけください。」

### 問3：全部つながるときだけ、費用を返す関数

頂点の一覧 `vertices` と、辺の一覧 `edges` を受け取り、全部の頂点をつなぐ最小全域木の**費用の合計**を返す関数 `mst_cost(vertices, edges)` を書いてください。全部をつなぐことができないとき（グラフがつながっていないとき）は、`-1` を返してください。`UnionFind` を使います。たとえば、`mst_cost(towns, town_edges)` は `39`、`mst_cost("ABCDE", [("A", "B", 3), ("B", "C", 1), ("D", "E", 2)])` は `-1` です。

自分で書く問題なので、書き出しの見本を載せます（ここでは実行されない形で載せています）。下の空のセルに写して、続きを書いてください。

```text
def mst_cost(vertices, edges):
    index = {v: i for i, v in enumerate(vertices)}
    uf = UnionFind(len(vertices))
    cost = 0
    # ここに続きを書く：重みの小さい順に見て、union が True なら cost に足す
    # 最後に、全部の頂点がつながったかを調べて、返す値を決める
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。クラスカル法で最小全域木の費用を求める関数を書いています。答えは言わずに、すべての辺を見終わったあとで、全部の頂点がつながったかどうかを、UnionFind の count を使って調べるには、どう書けばよいか、ヒントを1つだけください。」

### 問4：町を3つのグループに分ける

実例の `points`（12 の町の座標）を、近い町どうしの **3 つのグループ**に分けたいとします。やり方は、最小全域木を作ってから、**重みがいちばん大きい辺を 2 本、取り除く**ことです（木から辺を 1 本取ると、2 つに分かれ、2 本取ると、3 つに分かれます）。残った辺で、`UnionFind` を使って、グループを作ってください。実例の `edges`、`kruskal`、`UnionFind` を使います。各グループに入る町の番号の一覧を、表示してください（グループの並びは、問いません）。

```python
mst = kruskal(range(len(points)), edges)
mst_sorted = sorted(mst, key=lambda e: e[2], reverse=True)     # 重みの大きい順
print([round(w, 1) for _, _, w in mst_sorted[:3]])             # 大きい 3 本の重み
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。最小全域木の辺の一覧から、重みが大きい辺を 2 本取り除いて、残った辺で、町を 3 つのグループに分けたいです。答えは言わずに、取り除いたあとの辺で、UnionFind を使って、グループごとに町を集めるには、どう考えればよいか、ヒントを1つだけください。」

## この回のポイント

- 全域木は、全部の頂点をつなぐ、輪の無い辺の集まりで、辺は V − 1 本。その中で、重みの合計が最小のものが、最小全域木。辺を全部の組み合わせで試す方法は、すぐに行き詰まる
- クラスカル法は、辺を重みの小さい順に見て、両端が別のグループなら採用する（`UnionFind` で判定）。プリム法は、1 つの頂点から、いちばん安い辺を選んで、つなぐ範囲を広げる（`heapq` を使う）。どちらも、手間は O(E log V)。正しい理由は、カットの性質：カットをまたぐ辺の最小は、採用してよい
- 最小全域木は、辺の重みの合計を最小にする。最短経路の木は、スタートからの道の長さを、それぞれ最小にする。別のものなので、辺の集まりも費用も、違うことがある。次の回の第20回「トポロジカルソート（作業の順番を決める）」では、辺に向きがあるグラフを扱う

## 解答

### 問1の解答

```python
new_edges = [(a, b, 20 if {a, b} == {"C", "E"} else w) for a, b, w in town_edges]     # C-E だけ 20 にする
mst_new = kruskal(towns, new_edges)
print(sum(w for _, _, w in mst_new), mst_new)
assert sum(w for _, _, w in mst_new) == 42
```

`42` と、辺の一覧が出ます。C-E が 20 になったので、C は、B-C（8）で、つなぐことになります。C-E（5）が B-C（8）に変わった分、費用は、39 − 5 + 8 = 42 に増えます。ほかの 5 本は、変わりません。`{a, b} == {"C", "E"}` は、辺の向きを気にせずに、「C と E の間の辺か」を調べる書き方です。`20 if 条件 else w` は、条件が成り立つときは `20`、そうでないときは `w` になる書き方です。

### 問2の解答

```python
def kruskal_max(vertices, edges):
    """最大全域木（クラスカル法で、大きい順に見る）"""
    index = {v: i for i, v in enumerate(vertices)}
    uf = UnionFind(len(vertices))
    chosen = []
    for a, b, w in sorted(edges, key=lambda e: e[2], reverse=True):     # 大きい順
        if uf.union(index[a], index[b]):
            chosen.append((a, b, w))
    return chosen

max_tree = kruskal_max(towns, town_edges)
print(sum(w for _, _, w in max_tree), max_tree)
assert sum(w for _, _, w in max_tree) == 59
```

`59` と、辺の一覧が出ます。`sorted` に `reverse=True` を付けて、大きい順に見るだけで、あとは同じです。輪を作らないように、大きい辺から採用していくと、最大の全域木になります。カットの性質も、「またぐ辺の最大は、入れてよい」と、向きを変えれば、同じように言えます。

### 問3の解答

```python
def mst_cost(vertices, edges):
    index = {v: i for i, v in enumerate(vertices)}
    uf = UnionFind(len(vertices))
    cost = 0
    for a, b, w in sorted(edges, key=lambda e: e[2]):
        if uf.union(index[a], index[b]):
            cost += w
    return cost if uf.count == 1 else -1             # グループが 1 つなら、全部つながっている

print(mst_cost(towns, town_edges))
print(mst_cost("ABCDE", [("A", "B", 3), ("B", "C", 1), ("D", "E", 2)]))
assert mst_cost(towns, town_edges) == 39
assert mst_cost("ABCDE", [("A", "B", 3), ("B", "C", 1), ("D", "E", 2)]) == -1
assert mst_cost("A", []) == 0
```

`39` と `-1` が出ます。`uf.count` は、グループの数なので、全部の辺を見たあとで 1 なら、全部の頂点がつながっています。頂点が 1 つだけのときは、辺が無くても、グループは 1 つなので、費用は 0 です。

### 問4の解答

```python
mst = kruskal(range(len(points)), edges)
mst_sorted = sorted(mst, key=lambda e: e[2], reverse=True)    # 重みの大きい順
keep = mst_sorted[2:]                                         # 大きい 2 本を取り除いた、残り

uf = UnionFind(len(points))
for i, j, _ in keep:
    uf.union(i, j)

groups = {}
for town in range(len(points)):
    groups.setdefault(uf.find(town), []).append(town)         # 同じ根の町を、同じ list に集める
clusters = list(groups.values())
print(clusters)
assert len(clusters) == 3
assert sorted(t for c in clusters for t in c) == list(range(12))
```

`[[0, 11], [1, 3, 4, 5, 6, 7, 8, 9, 10], [2]]` と出ます（グループの並びは、この通りでなくても構いません）。グループの数が 3 で、12 の町が、どれか 1 つのグループに入っていることを、`assert` で確かめています。最小全域木の長い辺は、「遠い町どうしをつなぐ辺」なので、取り除くと、近い町どうしの固まりが残ります。この方法は、データを近いものどうしに分ける**クラスタリング**の 1 つとして、実際に使われます。

次の回：第20回「トポロジカルソート（作業の順番を決める）」
