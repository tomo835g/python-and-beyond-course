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

# 教材7「アルゴリズムとデータ構造」第27回　通してやってみる

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/27_put_it_together.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 「小さな町で、何を、どうすればよいか」という身近な問いを、最短経路、最小全域木、ナップサック問題といった、これまでに習った問題に言い換えて、合う回の道具を選べる
- 選んだ道具を、いきなり信じずに、まず素朴な方法（全部試す）で答えを出し、速い方法の答えと突き合わせて確かめられる。手間も、数えて見積もれる
- 教材7 全体を、「どんな問いに、どの回の道具が合うか」の表でふり返れる。AI にアルゴリズムを選んでもらうときに、答えを素朴な方法で確かめられる

## 先に済ませておく回

- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材7 第3回「計算量」
- 教材7 第4回「全探索」
- 教材7 第14回「ヒープと優先度つきキュー」
- 教材7 第15回「グループをまとめる（Union-Find）」
- 教材7 第16回「グラフの表し方」
- 教材7 第18回「最短経路」
- 教材7 第19回「最小全域木（全部を安くつなぐ）」
- 教材7 第21回「貪欲法」
- 教材7 第23回「動的計画法2」

この回は、第1〜26回の内容を、1つの町の話の中でつなぎ直す回です。新しいアルゴリズムは出てきません。各方法の説明は一からやり直さず、「第N回『…』」と案内します。コードは、その回で書いた関数を、必要な分だけ、ここに写して使います（少し形を変えたものもあります。1本で完結するように、この回の中に全部書いてあります）。分からなくなったら、その回に戻ってください。

## 準備

この回で使う道具を、先に読み込みます（import の形は教材1 第1部 第9回「ライブラリを使う」）。`heapq` は第14回「ヒープと優先度つきキュー」、`combinations` は第4回「全探索」、`random` は乱数の道具です。`comb(n, k)` は「n 個から k 個を選ぶ選び方の数」を計算する関数です。

```python
import heapq
import random
from itertools import combinations
from math import comb
```

## 問いを、アルゴリズムの問題に言い換える

この回では、1つの小さな町「ひなた町」について、次の3つの問いに答えます。

1. 役場から、各場所まで、いちばん早く着くには何分かかるか
2. すべての場所を道でつなぐとき、道路の整備費は、合計でいくらが最小か
3. 市場から配達の軽トラに荷物を積むとき、積める重さの制限の中で、売上をいちばん大きくするには、何を積むか

アルゴリズムを選ぶときは、道具の名前から考えず、**問いを、入力と出力がはっきりした問題に言い換える**ところから始めます（第2回「アルゴリズムとは」）。言い換えると、使えそうな回が見えてきます。

| 町の問い | 言い換え | 使えそうな回 |
| --- | --- | --- |
| 役場から各場所へ、最短何分か | 重みつきグラフの、1つの頂点からの最短経路 | 第18回「最短経路」 |
| 全部の場所をつなぐ、最小の整備費 | 重みつきグラフの、最小全域木 | 第19回「最小全域木（全部を安くつなぐ）」 |
| 軽トラに積む荷物の選び方 | 重さの制限つきの、価値の最大化（ナップサック問題） | 第21回「貪欲法」、第23回「動的計画法2」 |

そして、道具を選んだあとの進め方は、3つの問いで共通です。

1. 素朴な方法（全部試す、第4回「全探索」）で、小さな例の答えを出す
2. 速い方法に替えて、素朴な方法と答えを突き合わせる
3. 手間を見積もる（第3回「計算量」）
4. ランダムな小さな例で、もう一度突き合わせる

## 町のデータ

ひなた町には、8つの場所と、13本の道があります。道は、`(場所A, 場所B, かかる分, 整備費)` の組で書きます（整備費の単位は、100万円とします）。道は、どちら向きにも通れます。

```python
places = ["役場", "駅", "市場", "学校", "病院", "公園", "港", "工場"]
roads = [
    ("役場", "駅", 4, 30), ("役場", "市場", 7, 20), ("役場", "学校", 10, 25),
    ("駅", "市場", 5, 35), ("駅", "港", 14, 50), ("市場", "病院", 6, 15),
    ("市場", "公園", 9, 28), ("学校", "病院", 8, 22), ("学校", "工場", 12, 40),
    ("病院", "公園", 4, 12), ("公園", "港", 7, 18), ("工場", "港", 6, 30),
    ("病院", "工場", 11, 26),
]

# かかる分を重みにした隣接リスト（第16回「グラフの表し方」、第18回「最短経路」と同じ形）
adj = {p: [] for p in places}
for a, b, minutes, cost in roads:
    adj[a].append((b, minutes))
    adj[b].append((a, minutes))

print(adj["役場"])
```

`adj["役場"]` は、役場から直接行ける場所と、かかる分の組の一覧で、`[('駅', 4), ('市場', 7), ('学校', 10)]` と出ます。

## 問い1：役場から各場所へ、最短何分か

### 素朴な方法：役場から出る、行き止まりまでの全部の道を試す

「同じ場所を2回通らない道」を、役場から、深さ優先で全部たどり、各場所に着くまでの時間の最小を覚えます（第17回「幅優先探索と深さ優先探索」の考え方と、第4回「全探索」の「全部試す」の組み合わせです）。通った場所を `visited` に入れて進み、戻るときに `remove` で消します。第24回「バックトラッキング」の「選ぶ → 進む → 戻す」と同じ考え方です。遅いけれども、考え方が単純なので、間違えにくい方法です。

```python
def shortest_by_all_paths(adj, start):
    """同じ場所を通らない道を全部たどって、各場所までの最小の時間を返す"""
    best = {}
    def walk(v, visited, time):
        if v not in best or time < best[v]:
            best[v] = time
        for w, minutes in adj[v]:
            if w not in visited:
                visited.add(w)
                walk(w, visited, time + minutes)
                visited.remove(w)                 # 戻す
    walk(start, {start}, 0)
    return best

slow = shortest_by_all_paths(adj, "役場")
print(slow)
```

### 速い方法：ダイクストラ法

重みが負でない（時間は負にならない）ので、第18回「最短経路」のダイクストラ法が使えます。親も覚えて、道を復元できるようにしておきます。中身は第18回の `dijkstra_with_parent` と同じで、名前だけ `dijkstra` にしています。

```python
def dijkstra(adj, start):
    """start から各頂点までの最短の距離と、親（どこから来たか）を返す"""
    dist = {start: 0}
    parent = {start: None}
    done = set()
    heap = [(0, start)]
    while heap:
        d, v = heapq.heappop(heap)
        if v in done:
            continue                              # 古い情報は捨てる
        done.add(v)
        for w, cost in adj[v]:
            new_d = d + cost
            if w not in dist or new_d < dist[w]:
                dist[w] = new_d
                parent[w] = v
                heapq.heappush(heap, (new_d, w))
    return dist, parent

def path_to(parent, goal):
    """親をたどって、start から goal までの道を返す"""
    path = []
    v = goal
    while v is not None:
        path.append(v)
        v = parent[v]
    return path[::-1]

fast, parent = dijkstra(adj, "役場")
print(fast)
print("港までの道：", path_to(parent, "港"))
print("2つの方法の答えは同じか：", fast == slow)
```

`fast == slow` が `True` なら、この町では、速い方法の答えが、素朴な方法と一致したことになります。道は、役場、駅、港の順で、18分です。

### やってみよう

次のセルは、スタートを `"役場"` から `"港"` に変えたものです。動かすと、港から各場所までの時間と、港から学校までの道が出ます。上の `fast` と `parent` を上書きしないように、別の名前で受け取っています。`"学校"` をほかの場所に変えて、道の出方を見てください。

```python
dist_from_port, parent_from_port = dijkstra(adj, "港")
print(dist_from_port)
print(path_to(parent_from_port, "学校"))
```

## 問い2：全部の場所をつなぐ、最小の整備費

### 素朴な方法：道の選び方を全部試す

8つの場所を、輪を作らずにつなぐには、道が 7 本（場所の数 − 1）必要です。13本の道から 7 本を選ぶ選び方を、`combinations` で全部作り、「全部がつながっているか」を確かめて、整備費の合計が最小のものを探します（第19回「最小全域木（全部を安くつなぐ）」の、全部試す方法です）。つながっているかを調べるのに、第15回「グループをまとめる（Union-Find）」の `UnionFind` を使います。

```python
class UnionFind:
    """グループ分けの道具（第15回「グループをまとめる（Union-Find）」。小さい木を大きい木の下につなぐ、経路圧縮つき）"""
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n
        self.count = n                            # グループの数

    def find(self, x):
        root = x
        while self.parent[root] != root:
            root = self.parent[root]
        while self.parent[x] != root:             # 経路圧縮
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
            root_a, root_b = root_b, root_a
        self.parent[root_a] = root_b
        self.size[root_b] += self.size[root_a]
        self.count -= 1
        return True


def mst_cost_brute(vertices, edges):
    """V−1 本の辺の選び方を全部試して、全部をつなぐ最小の費用を返す。edges は (a, b, 費用)"""
    index = {v: i for i, v in enumerate(vertices)}
    best = None
    tried = 0
    for chosen in combinations(edges, len(vertices) - 1):
        tried += 1
        uf = UnionFind(len(vertices))
        for a, b, w in chosen:
            uf.union(index[a], index[b])
        if uf.count == 1:                         # 全部が1つにつながった（V−1 本なので、輪はない）
            total = sum(w for _, _, w in chosen)
            if best is None or total < best:
                best = total
    return best, tried

cost_edges = [(a, b, cost) for a, b, minutes, cost in roads]   # 整備費を重みにした辺の一覧
slow_cost, tried = mst_cost_brute(places, cost_edges)
print("試した選び方：", tried, "通り")
print("最小の整備費：", slow_cost)
```

`13` 本から `7` 本を選ぶ選び方は、`comb(13, 7)` で `1716` 通りです。

### 速い方法：クラスカル法

第19回「最小全域木（全部を安くつなぐ）」のクラスカル法です。辺を重みの小さい順に見て、輪にならなければ採用します。

```python
def kruskal(vertices, edges):
    """最小全域木の辺の一覧を返す（クラスカル法）"""
    index = {v: i for i, v in enumerate(vertices)}
    uf = UnionFind(len(vertices))
    chosen = []
    for a, b, w in sorted(edges, key=lambda e: e[2]):    # 重みの小さい順
        if uf.union(index[a], index[b]):                 # 別のグループだった → 採用
            chosen.append((a, b, w))
    return chosen

mst = kruskal(places, cost_edges)
print("採用する道：", mst)
fast_cost = sum(w for _, _, w in mst)
print("最小の整備費：", fast_cost)
print("素朴な方法と同じか：", fast_cost == slow_cost)
```

`sorted(edges, key=lambda e: e[2])` は、辺 `e` の3つ目（費用）で並べ替える書き方です（`lambda` は、名前のない短い関数をその場で作る書き方で、第6回「並べ替え1」と第19回「最小全域木（全部を安くつなぐ）」で使いました）。`kruskal` と `UnionFind` は、第19回と同じ中身です。

### やってみよう

道の費用を1本だけ変えたらどうなるかを、元のデータを書き換えずに、新しい一覧を作って確かめます。次のセルは、「公園と港をつなぐ道」の費用を `18` から `60` に変えた一覧 `trial_edges` を作り、最小の整備費を求めます（`{a, b} == {"公園", "港"}` と `60 if 条件 else w` の書き方は、第19回「最小全域木（全部を安くつなぐ）」の例題の解答で使いました）。公園と港の道の代わりに工場と港の道（30）が選ばれ、整備費は `155` に増えます。`60` を `25` などに変えて、採用する道がどう変わるかも見てください。

```python
trial_edges = [(a, b, 60 if {a, b} == {"公園", "港"} else w) for a, b, w in cost_edges]
trial_mst = kruskal(places, trial_edges)
print("採用する道：", trial_mst)
print("最小の整備費：", sum(w for _, _, w in trial_mst))
```

## 問い3：軽トラに積む荷物を選ぶ

軽トラの積める重さは、11 です。市場にある荷物は、`(名前, 重さ, 売上)` で、次のとおりです。売上の単位は、1000円です。

```python
delivery_items = [("米", 9, 54), ("野菜", 6, 35), ("牛乳", 5, 28),
                  ("卵", 4, 22), ("パン", 3, 15), ("缶詰", 7, 39)]
truck_capacity = 11
```

### 貪欲法は、もっともらしいが、確かめが要る

「重さあたりの売上が大きい順に積む」やり方（第21回「貪欲法」）は、考えやすく、速い方法です。ただ、この問題では、いつも最適とは限らないと習いました。確かめます。第21回の `greedy_knapsack` に、売上の合計も返すように足したものです。

```python
def greedy_knapsack(items, capacity):
    """重さあたりの売上が大きい順に、入るものを積む。(売上の合計, 積んだ名前) を返す"""
    total = 0
    chosen = []
    left = capacity
    for name, weight, value in sorted(items, key=lambda x: x[2] / x[1], reverse=True):
        if weight <= left:
            chosen.append(name)
            left -= weight
            total += value
    return total, chosen

print("貪欲法：", greedy_knapsack(delivery_items, truck_capacity))
```

### 素朴な方法と、動的計画法

素朴な方法は、荷物の入れる・入れないの組み合わせを全部試すことです（第4回「全探索」）。速い方法は、第23回「動的計画法2」の表を埋める方法です。

```python
def knapsack_brute(items, capacity):
    """全部の選び方を試して、重さの制限に収まるものの、売上の最大を返す"""
    best = 0
    for k in range(len(items) + 1):
        for chosen in combinations(items, k):
            if sum(w for _, w, _ in chosen) <= capacity:
                best = max(best, sum(v for _, _, v in chosen))
    return best

def knapsack_table(items, capacity):
    """表 table[i][w]（最初の i 個を使い、重さの制限が w のときの、売上の最大）を返す"""
    n = len(items)
    table = [[0] * (capacity + 1) for _ in range(n + 1)]
    for i in range(1, n + 1):
        name, weight, value = items[i - 1]
        for w in range(capacity + 1):
            table[i][w] = table[i - 1][w]                       # 入れない場合
            if weight <= w:                                     # 入る重さなら、入れる場合と比べる
                table[i][w] = max(table[i][w], table[i - 1][w - weight] + value)
    return table

best_brute = knapsack_brute(delivery_items, truck_capacity)
best_dp = knapsack_table(delivery_items, truck_capacity)[-1][truck_capacity]
print("全部試す：", best_brute)
print("動的計画法：", best_dp)
```

貪欲法は `54`（米だけ）で、全部試す方法と動的計画法は `63`（野菜と牛乳。重さは 6 + 5 = 11）です。重さあたりの売上がいちばん大きいのは米（9 で 54、重さ1あたり 6）ですが、米を積むと、残りの重さは 2 で、何も積めなくなります。貪欲法は、米を先に積んで取り消さないので、もっとよい組み合わせを見落とします。この問題では、**貪欲法の答えを、そのまま信じてはいけません**。素朴な方法との突き合わせで、はじめて分かりました。

### やってみよう

荷物を1つ足したら、答えがどう変わるかを、`delivery_items` は書き換えずに、新しい一覧を作って確かめます。次のセルは、「水」（重さ 2、売上 5）を足した `more_items` で、貪欲法と動的計画法を比べます。貪欲法は、米の残りの重さ 2 に水を積んで `59` になりますが、動的計画法の `63` には届きません。水の重さや売上を変えて、差がどうなるかも見てください。

```python
more_items = delivery_items + [("水", 2, 5)]
g_total, g_chosen = greedy_knapsack(more_items, truck_capacity)
dp_total = knapsack_table(more_items, truck_capacity)[-1][truck_capacity]
print("貪欲法", g_total, g_chosen, "／ 動的計画法", dp_total)
```

## 手間を見積もる

速い方法に替える意味は、手間の増え方にあります（第3回「計算量」）。町が大きくなったら、素朴な方法は、どこまで使えるでしょうか。数えて確かめます。

### 最短経路：道の数

縦横 `k` 個ずつの場所が、格子状につながった町（四角い碁盤の目）で、左上から右下まで行く「同じ場所を通らない道」の数を数えます。数え方は、上の `shortest_by_all_paths` と同じ「選ぶ → 進む → 戻す」で、右下に着いたら 1 と数えます（第24回「バックトラッキング」の解答にも、同じ格子の道を数える関数があります）。さらに、ダイクストラ法が、ヒープに入れた回数も数えます（第18回「最短経路」の `dijkstra_count_pushes` と同じ数え方です）。表示の `f"{paths:,}"` は、数を `8,512` のように3けたごとのカンマを付けて表示する書き方です。

```python
def grid_adj(k):
    """k × k の格子の隣接リスト（どの道も、かかる時間は1）"""
    g = {}
    for r in range(k):
        for c in range(k):
            g[(r, c)] = [(r + dr, c + dc) for dr, dc in [(1, 0), (-1, 0), (0, 1), (0, -1)]
                         if 0 <= r + dr < k and 0 <= c + dc < k]
    return g

def count_simple_paths(g, v, goal, visited):
    """v から goal までの、visited の場所を通らない道の数"""
    if v == goal:
        return 1
    total = 0
    for w in g[v]:
        if w not in visited:
            visited.add(w)                        # 選ぶ
            total += count_simple_paths(g, w, goal, visited)   # 進む
            visited.remove(w)                     # 戻す
    return total

def dijkstra_pushes(g, start):
    """ダイクストラ法で、ヒープに入れた回数（辺の重みは、すべて1とする）"""
    dist = {start: 0}
    done = set()
    heap = [(0, start)]
    pushes = 1
    while heap:
        d, v = heapq.heappop(heap)
        if v in done:
            continue
        done.add(v)
        for w in g[v]:
            if w not in dist or d + 1 < dist[w]:
                dist[w] = d + 1
                heapq.heappush(heap, (d + 1, w))
                pushes += 1
    return pushes

for k in [3, 4, 5, 6]:
    g = grid_adj(k)
    paths = count_simple_paths(g, (0, 0), (k - 1, k - 1), {(0, 0)})
    pushes = dijkstra_pushes(g, (0, 0))
    print(f"k = {k}：場所 {k * k} 個、道 {paths:,} 通り、ヒープに入れた回数 {pushes} 回")
```

### 最小全域木と、ナップサック：選び方の数

最小全域木は、辺 `E` 本から `V − 1` 本を選ぶ選び方の数が `comb(E, V − 1)` です。ナップサックは、荷物 `n` 個の入れる・入れないで `2 ** n` 通りです。動的計画法の表のマスの数は、およそ `n × (容量 + 1)` です（第23回「動的計画法2」と同じ数え方です）。

```python
for v, e in [(8, 13), (20, 40), (40, 80)]:
    print(f"場所 {v} 個、辺 {e} 本：全部試す選び方 {comb(e, v - 1):,} 通り、クラスカル法で並べ替える辺 {e} 本")

print()
for n in [10, 20, 30, 40]:
    print(f"荷物 {n} 個：全部試す選び方 {2 ** n:,} 通り、表のマス（容量 100 のとき）{n * 101:,} 個")
```

出力を見て、次のことが言えます。

- 道の数は、`k` が 3、4、5、6 と増えると、`12`、`184`、`8,512`、`1,262,816` と、爆発的に増えます。場所の数は `9`、`16`、`25`、`36` と、ゆっくり増えているのに、です。一方、ダイクストラ法がヒープに入れた回数は、場所の数と同じ `9`、`16`、`25`、`36` でした（この格子では、どの道も時間が同じ1なので、一度ヒープに入れた場所の時間が、あとで縮むことがありません。だから、各場所を1回ずつ入れるだけで済みます。一般には、時間が縮むたびに入れ直すので、もっと多くなりますが、第18回「最短経路」で見たとおり、無向グラフなら多くても「辺の数 + 1」回です）。この格子では、素朴な方法は、すぐに使えなくなります
- 最小全域木の素朴な方法は、場所が 20 個、辺が 40 本でも、選び方が約 1300 億通りになります。クラスカル法は、40 本の辺を並べ替えて1回ずつ見るだけです
- ナップサックの素朴な方法は、荷物が 40 個で約 1.1 兆通りです。表は、`40 × 101 = 4040` マスで済みます。ただし、表の大きさは、荷物の数だけでなく、重さの制限の**大きさ**にも比例します。重さの制限を `10 ** 9` のように大きくすると、表は大きくなりすぎます（第23回「動的計画法2」）

言い過ぎないために、1つ補います。ここで数えたのは、**この例での回数**です。素朴な方法が「いつでも遅い」わけではありません。場所が数個で、1回きりなら、素朴な方法のほうが、書きやすく、間違えにくいこともあります。

## 結果を確かめる：ランダムな小さな例で突き合わせる

町の1つの例で答えが合っただけでは、関数が正しいとは言えません。ランダムに作った小さな例を、たくさん使って、速い方法と素朴な方法を突き合わせます。乱数は固定して、毎回同じ結果になるようにします。

```python
def random_connected_graph(n, extra, rng):
    """n 個の場所をつなぐ、ランダムなグラフ。道は (a, b, 重み)。extra 本を足して、輪を作る"""
    edges = {}
    for v in range(1, n):
        u = rng.randrange(v)                      # 先にできた場所のどれかとつなぐ → 全部つながる
        edges[(u, v)] = rng.randint(1, 9)
    for _ in range(extra):
        u, v = sorted(rng.sample(range(n), 2))
        edges.setdefault((u, v), rng.randint(1, 9))
    return [(u, v, w) for (u, v), w in edges.items()]

rng = random.Random(0)
for _ in range(300):
    n = rng.randint(2, 7)
    edges = random_connected_graph(n, rng.randint(0, 5), rng)
    vertices = list(range(n))

    # 最短経路：ダイクストラ法と、全部の道を試す方法
    g = {v: [] for v in vertices}
    for a, b, w in edges:
        g[a].append((b, w))
        g[b].append((a, w))
    assert dijkstra(g, 0)[0] == shortest_by_all_paths(g, 0)

    # 最小全域木：クラスカル法と、選び方を全部試す方法（費用の合計を比べる）
    kruskal_total = sum(w for _, _, w in kruskal(vertices, edges))
    assert kruskal_total == mst_cost_brute(vertices, edges)[0]

    # ナップサック：動的計画法と、全部試す方法
    items = [(f"item{i}", rng.randint(1, 6), rng.randint(1, 20)) for i in range(rng.randint(0, 7))]
    capacity = rng.randint(0, 15)
    assert knapsack_table(items, capacity)[-1][capacity] == knapsack_brute(items, capacity)
print("300 組、すべて一致しました")
```

`assert 条件` は、条件が `False` のときだけ、エラーで止まる書き方です。最後の表示が出たので、300 組すべてで、速い方法と素朴な方法の答えが一致したことになります。

ここで確かめたのは、**この種類の小さな例**での一致です。大きな町や、特別な形の町で、必ず正しいことの証明ではありません。それでも、素朴な方法は、考え方が単純で、間違えにくいので、速い方法の間違いを見つける道具として、とても役に立ちます。

## 教材7 全体をふり返る：どんな問いに、どの回の道具が合うか

教材7で習った道具を、「問い」の側から、表にまとめます。

| 問いの形 | 合う道具 | 習った回 |
| --- | --- | --- |
| 手順が正しいか、速いかを調べたい | 素朴な方法との突き合わせ、計算量 | 第1回「この教材での AI の使い方」、第2回「アルゴリズムとは」、第3回「計算量」 |
| 条件に合う候補を、全部調べたい | 全探索 | 第4回「全探索」 |
| 並んだデータから、値や境目を探したい | 二分探索 | 第5回「二分探索」 |
| 並べ替えたい | 並べ替え | 第6回「並べ替え1」、第8回「並べ替え2」 |
| 大きな問題を、小さな同じ形の問題に分けたい | 再帰 | 第7回「再帰」 |
| 約数、素数、最大公約数、べき乗など、整数の計算 | 整数のアルゴリズム | 第9回「整数のアルゴリズム」 |
| 先頭や途中への出し入れと、番号での取り出しの、どちらが多いか | 配列（`list`）と連結リスト、`deque` | 第10回「配列と連結リスト」 |
| 「入っているか」を速く調べたい | 辞書と集合（ハッシュ表） | 第12回「辞書と集合はなぜ速いか」 |
| 順番待ち、後戻り、いちばん小さいものを取り出す | スタックとキュー、ヒープ | 第11回「スタックとキュー」、第14回「ヒープと優先度つきキュー」 |
| 順序つきのデータを、探して、入れて、消す | 木と二分探索木 | 第13回「木と二分探索木」 |
| 同じグループかを調べながら、まとめていく | Union-Find | 第15回「グループをまとめる（Union-Find）」 |
| ものどうしのつながりを表したい | グラフ（辺の一覧、隣接行列、隣接リスト） | 第16回「グラフの表し方」 |
| つながり、最小の辺の数での道、つながっている部分 | 幅優先探索、深さ優先探索 | 第17回「幅優先探索と深さ優先探索」 |
| 重みの合計が最小の道 | ダイクストラ法 | 第18回「最短経路」 |
| 全部をつなぐ最小の費用 | 最小全域木 | 第19回「最小全域木（全部を安くつなぐ）」 |
| 「A が終わってから B」という順序 | トポロジカルソート | 第20回「トポロジカルソート（作業の順番を決める）」 |
| 取り消さずに選んでよい問題（確かめが要る） | 貪欲法 | 第21回「貪欲法」 |
| 小さな同じ問題を何度も解いている | 動的計画法 | 第22回「動的計画法1」、第23回「動的計画法2」 |
| 全探索を、見込みのない枝で打ち切りたい | バックトラッキング | 第24回「バックトラッキング」 |
| 2人で交互に打つゲームの先読み | ミニマックス法 | 第25回「ゲームの先読み」 |
| 文章の中から、短い文字列を探す | `in`・`find`、ローリングハッシュ、KMP 法 | 第26回「文字列の検索」 |

どの問題にも、最初に、**素朴な方法（全部試す）で、小さな例の答えを出して、確かめる**という使い方ができました。この回の流れ（問いを言い換える、道具を選ぶ、素朴な方法で確かめる、速い方法に替える、手間を見積もる、ランダムな例で突き合わせる）は、自分の問題でも、そのまま使えます。

次に進むなら、たとえば次のような道があります（ほかの教材は、必要な回だけ読んで構いません）。

- 教材9「データで決める」：最短経路や最適化を、配送のルートやシフト表など、仕事の意思決定に使います
- 教材4「機械学習」：データから学ぶ方法（回帰、分類、クラスタリングなど）です。第8回「近いものの多数決（k 近傍法）」のように、近いものを探す計算が多く、手間の見積もりが役に立ちます
- 教材8「データベースと SQL」：第9回「表の分け方と、速く探す仕組み」で、たくさんのデータを速く探す仕組み（索引）を見ます。順に並べておくと、途中を飛ばして速く探せるという、この教材の第5回「二分探索」と同じ考え方が使われています

## AI と一緒に、アルゴリズムを選ぶときの注意

「こういう問題を解きたい。どのアルゴリズムがよいか」と AI に聞くと、速く、それらしい答えが返ってきます。この回の流れに照らして、確かめるべき点は、次のとおりです。

- **問いの言い換えが合っているか**：AI が「これはナップサック問題です」と言ったら、入力と出力が、こちらの問いと合っているかを、自分で確かめます。たとえば、「いちばん早く着く」と「いちばん安く全部つなぐ」は、似て見えて、別の問題です（最短経路と最小全域木）
- **貪欲法を、勧められたとき**：「いちばんよさそうなものから選べばよい」と言われたら、それが最適になる理由が、書いてあるかを見ます。理由がなければ、素朴な方法と、ランダムな小さな例で突き合わせます。この回の問い3のように、外れることがあります
- **速い方法の答えを、そのまま信じない**：AI が書いたコードは、小さな例で、素朴な方法と突き合わせます。空、1個、同じ値などの端の場合も入れます（第1回「この教材での AI の使い方」）
- **手間の言い方が、言い過ぎていないか**：「O(n) で速いです」とあったら、何の `n` か、最悪の場合か平均か、を聞き返します。表のマスの数のように、`n` 以外の大きさに比例する場合もあります
- **前提が書いてあるか**：「負の重みがない」「重さが整数」「グラフがつながっている」のような前提が、こちらの問題に合っているかを見ます

AI に頼むときの聞き方の例です。AI の返事の例は、見本で、**実際に AI を呼び出したものではありません**（返事は、聞くたびに、AI の種類によって変わります）。

```text
頼み方の例：
「商店街の10軒を回って、荷物を届けます。各店の間の移動時間は分かっています。
次の3つに答えてください。
(1) この問題は、教科書にある、どの種類の問題に言い換えられますか。理由も書いてください。
(2) その方法が正しく働く前提（たとえば、重みが負でないこと）を挙げてください。
(3) 答えが合っているかを、素朴な方法で確かめるやり方を、Python で教えてください。」
```

```text
よくない返事の例：
「いちばん近い店から順に回れば、最短になります。」
  → 貪欲法で最短になる理由が書かれていません。問い3のように、外れる可能性があります。
```

この頼み方の問題は、全部の店を1回ずつ回る道のうち最短のものを探す「巡回セールスマン問題」と呼ばれる種類で、教材7では扱っていません。どんな大きさでも速く、必ず最短を求める方法は、知られていません。それでも、10軒くらいなら、回る順を全部試す素朴な方法で答えを出して、AI の答えと突き合わせられます。

## 例題

### 問1（コードを少し変える）

町の問い1のデータ `adj` と `dijkstra` を使って、**役場から 15 分以内に着ける場所**を、近い順に、`(場所の名前, 分)` の組の一覧として表示してください。役場自身は、含めません。

```python
# ここに書いてみよう
```

詰まったら、AI にこう聞いてみましょう。「辞書の中身を、値の小さい順に並べて、条件に合うものだけ取り出す書き方のヒントを、1つだけください。答えのコードは書かないでください。」

### 問2（自分で書く）

町の道のうち、**1本を通行止めにしたとき**、役場から港までの最短の時間が、どう変わるかを調べます。元の `adj` は書き換えずに、`roads` の中から指定した1本（場所の組）を除いた隣接リストを返す関数 `adj_without(roads, closed)` を作り、13本それぞれを通行止めにしたときの、役場から港までの時間を、時間が長くなる道（通行止めで困る道）が先に来るように、一覧にしてください。`closed` は `("役場", "駅")` のような組で、向きはどちらでも構いません。

```python
# ここに書いてみよう
```

詰まったら、AI にこう聞いてみましょう。「グラフから辺を1本取り除いたコピーを作る方法を、考え方だけ教えてください。答えのコードは、まだ書かないでください。」

### 問3（自分で書く）

次の荷物と、重さの制限 `3` から `14` まで（`3` と `14` を含む）について、貪欲法と動的計画法の売上が**違う重さの制限**を、すべて挙げてください。荷物は、この問題用の別の一覧です。上の `delivery_items` は、使いません。

```python
quiz_items = [("A", 7, 41), ("B", 5, 29), ("C", 4, 22), ("D", 3, 14), ("E", 2, 9)]
```

```python
# ここに書いてみよう
```

詰まったら、AI にこう聞いてみましょう。「2つの関数の答えを、いろいろな入力で比べて、違うものだけ集めたいです。答えのコードは書かずに、繰り返しの書き方のヒントを1つだけください。」

## この回のポイント

- アルゴリズムを選ぶときは、道具の名前からではなく、問いを、入力と出力のはっきりした問題に言い換えるところから始める。言い換えると、使えそうな回が見える
- 速い方法は、素朴な方法（全部試す）で小さな例の答えを出し、突き合わせて確かめる。ランダムな小さな例で、何度も突き合わせる。貪欲法は、いつも最適とは限らないので、特に確かめる
- 手間は、数えて見積もる。素朴な方法は、少し大きくなると使えなくなることが多い。ただし、小さな例や1回きりなら、素朴な方法で足りることもある。AI が選んだアルゴリズムも、同じやり方で確かめる

## 解答

### 問1の解答

```python
dist_town, _ = dijkstra(adj, "役場")
near = sorted((minutes, name) for name, minutes in dist_town.items()
              if name != "役場" and minutes <= 15)
print([(name, minutes) for minutes, name in near])
```

`dist_town.items()` は、(場所, 分) の組を順に取り出します。条件に合うものを `(分, 場所)` の組にして `sorted` で並べると、分の小さい順になり、表示するときに `(場所, 分)` に戻しています。出力は、`[('駅', 4), ('市場', 7), ('学校', 10), ('病院', 13)]` です。港（18分）と公園（16分）は、15分を超えるので、入りません。

### 問2の解答

```python
def adj_without(roads, closed):
    """roads から、closed の1本を除いた隣接リストを返す（かかる分を重みにする）"""
    g = {p: [] for p in places}
    for a, b, minutes, cost in roads:
        if {a, b} == set(closed):                 # 通行止めの道は、入れない
            continue
        g[a].append((b, minutes))
        g[b].append((a, minutes))
    return g

results = []
for a, b, minutes, cost in roads:
    g = adj_without(roads, (a, b))
    dist_closed, _ = dijkstra(g, "役場")
    results.append((dist_closed.get("港", float("inf")), (a, b)))   # 港に着けなければ無限大
results.sort(key=lambda r: r[0], reverse=True)                  # 時間の長い順
for time, road in results:
    print(road, time)
```

港に着けないときは、時間を無限大（`float("inf")`、第21回「貪欲法」で使いました）にしておくと、時間の長い順に並べたとき、先頭に来ます。この町は、1本を止めても、全部の場所がつながったままなので、無限大は出ません。時間が同じ道は、`roads` の順のまま並びます（`sort` は安定なため。第6回「並べ替え1」）。時間が 23 分に伸びるのは、「役場と駅」の道と「駅と港」の道の2本で、残りの 11 本は、止めても 18 分のままです（役場、駅、港の道が最短で、止めると、役場、市場、公園、港の 23 分に替わるためです）。元の `adj` や `roads` は、書き換えていません。

### 問3の解答

```python
different = []
for capacity in range(3, 15):
    g_total, _ = greedy_knapsack(quiz_items, capacity)
    dp_total = knapsack_table(quiz_items, capacity)[-1][capacity]
    if g_total != dp_total:
        different.append(capacity)
print(different)
```

重さの制限ごとに、2つの答えを比べて、違うものだけ集めています。出力は `[6, 8, 9, 13]` です。この4つの重さの制限で、貪欲法が外れます。動的計画法の答えは、全部試す方法と同じはずなので、念のため `knapsack_brute(quiz_items, capacity)` とも突き合わせるとよいです。

次の回：なし（教材7「アルゴリズムとデータ構造」は、これで終わりです）
