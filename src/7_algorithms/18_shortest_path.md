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

# 教材7「アルゴリズムとデータ構造」第18回　最短経路

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/18_shortest_path.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 辺に重み（時間、距離、費用など）がある重み付きグラフを、隣接リストで表せる。幅優先探索（BFS）が求めるのは「辺の数」が最小の道で、重みの合計が最小の道とは限らないことが分かる
- ダイクストラ法を、`heapq` を使って書ける。スタートから各頂点までの最短の距離を求め、親を覚えて道を復元できる。手間が O((V + E) log V) になる理由を説明できる
- 辺の重みが負のとき、ダイクストラ法が正しく働かなくなることが分かる。負の辺があるときは、ベルマン–フォード法という別の方法があることを知る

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
- 教材7 第11回「スタックとキュー」
- 教材7 第12回「辞書と集合はなぜ速いか」
- 教材7 第14回「ヒープと優先度つきキュー」
- 教材7 第16回「グラフの表し方」
- 教材7 第17回「幅優先探索と深さ優先探索」

## 準備

この回で使う道具を、先に読み込みます。`heapq` は第14回「ヒープと優先度つきキュー」、`deque` は第11回「スタックとキュー」で使いました。`random` は、あとでランダムなグラフを作るのに使います。

```python
import heapq
import random
from collections import deque
```

## 重み付きグラフを、隣接リストで表す

第17回「幅優先探索と深さ優先探索」では、駅から駅へ「何駅か」を、辺の数で数えました。でも、実際の移動では、駅によって、隣の駅までの**所要時間**が違います。1 駅でも、遠くて 30 分かかることもあれば、3 駅でも、合計 25 分で着くこともあります。

こういうときは、辺に**重み**（ここでは、分）を付けます（第16回「グラフの表し方」の、重み付きグラフです）。隣接リストでは、「隣の頂点」だけでなく、`(隣の頂点, 重み)` の `tuple` を `list` に並べます。

```python
station_edges = [
    ("東京", "品川", 6), ("品川", "渋谷", 12), ("渋谷", "新宿", 7), ("新宿", "池袋", 10),
    ("池袋", "上野", 14), ("上野", "東京", 4), ("東京", "新宿", 30), ("新宿", "中野", 8),
]

station_adj = {}
for a, b, minutes in station_edges:
    station_adj.setdefault(a, []).append((b, minutes))
    station_adj.setdefault(b, []).append((a, minutes))      # 無向グラフなので、両方に入れる
for name in station_adj:
    station_adj[name].sort()                                # 隣を、名前順に並べる

for name, nexts in station_adj.items():
    print(name, "の隣：", nexts)
```

駅の並びは、第16回「グラフの表し方」、第17回「幅優先探索と深さ優先探索」と同じです。東京と新宿の間は、ふつうの電車が 30 分かかる、という想定にしました。出力は、次のとおりです。

```text
東京 の隣： [('上野', 4), ('品川', 6), ('新宿', 30)]
品川 の隣： [('東京', 6), ('渋谷', 12)]
渋谷 の隣： [('品川', 12), ('新宿', 7)]
新宿 の隣： [('中野', 8), ('東京', 30), ('池袋', 10), ('渋谷', 7)]
池袋 の隣： [('上野', 14), ('新宿', 10)]
上野 の隣： [('東京', 4), ('池袋', 14)]
中野 の隣： [('新宿', 8)]
```

この回で求めるのは、**重みの合計が最小の道**です。これを**最短経路**と言い、その合計を**最短距離**と呼びます（重みが分なら「最短の時間」ですが、まとめて「距離」と呼びます）。

### やってみよう

`station_edges` に `("上野", "中野", 5)` を足して、`station_adj` を作るセルから実行し直し、上野の隣に何が増えるか見ましょう。確かめたら、足した行を消して、もう一度実行し直します。

## 幅優先探索では足りないとき

第17回「幅優先探索と深さ優先探索」の BFS は、辺の数が最小の道を見つけました。それを、そのまま、この重み付きグラフに使うとどうなるでしょうか。第17回の `bfs_with_parent` と `path_to` を、重み付きの隣接リストに合わせて書き直し、東京から各駅までの道を調べます（重みは、数えるだけで使いません）。

```python
def bfs_with_parent(adj, start):
    """辺の数がいちばん少ない道を探す（重みは見ない）"""
    dist = {start: 0}                         # 辺の数
    parent = {start: None}
    queue = deque([start])
    while queue:
        v = queue.popleft()
        for w, _ in adj[v]:                   # 重みは使わないので、_ に受ける
            if w not in dist:
                dist[w] = dist[v] + 1
                parent[w] = v
                queue.append(w)
    return dist, parent

def path_to(parent, goal):
    """親を逆にたどって、start から goal までの道を作る（第17回と同じ）"""
    if goal not in parent:
        return None
    path = []
    v = goal
    while v is not None:
        path.append(v)
        v = parent[v]
    path.reverse()
    return path

def path_minutes(adj, path):
    """道に沿って、重みを足し合わせる"""
    total = 0
    for a, b in zip(path, path[1:]):          # 隣り合う 2 頂点ずつ
        for w, minutes in adj[a]:
            if w == b:
                total += minutes
    return total

hops, parent = bfs_with_parent(station_adj, "東京")
for goal in ["渋谷", "新宿", "中野"]:
    path = path_to(parent, goal)
    print(goal, "：", hops[goal], "辺", path, "→", path_minutes(station_adj, path), "分")
```

`zip(path, path[1:])` は、`path` と、1 つずらした `path` を組にして、隣り合う 2 つずつを取り出します。出力は、次のとおりです。

```text
渋谷 ： 2 辺 ['東京', '品川', '渋谷'] → 18 分
新宿 ： 1 辺 ['東京', '新宿'] → 30 分
中野 ： 2 辺 ['東京', '新宿', '中野'] → 38 分
```

BFS は、東京から新宿へ、**辺 1 本**（30 分）の道を選びました。でも、東京、品川、渋谷、新宿と、辺を 3 本通るほうが、6 + 12 + 7 = 25 分で、速く着きます。辺の数が少ない道は、重みの合計が小さい道とは限りません。

BFS が使えるのは、**どの辺の重みも同じ**（すべて 1 と見なせる）ときだけです。重みがばらばらのときは、別の方法が要ります。

### やってみよう

`for goal in ["渋谷", "新宿", "中野"]:` の `["渋谷", "新宿", "中野"]` を `["上野", "池袋"]` に変えて動かし、BFS の道と時間を見ましょう。池袋は、BFS が選んだ道が、本当に最短かどうか、考えてみてください（答えは、このあとのダイクストラ法のところで確かめます）。

## ダイクストラ法の考え方

**ダイクストラ法**は、辺の重みが 0 以上のグラフで、スタートから各頂点までの最短距離を求める方法です。考え方は、BFS に似ています。BFS は「近い順」の「近い」を辺の数で決めましたが、ダイクストラ法は、**いま分かっている距離が小さい順**に頂点を確定していきます。

1. スタートの距離を 0 とする。ほかの頂点は、まだ分からない（無限大と見なす）
2. まだ確定していない頂点のうち、**いま分かっている距離がいちばん小さい頂点 `v`** を選んで、確定する
3. `v` の隣 `w` について、「`v` を通って `w` へ行く距離」（`v` までの距離 + 辺の重み）が、いま分かっている `w` の距離より小さければ、`w` の距離を更新する
4. 2 と 3 を、全部確定するまで繰り返す

2 の「いちばん小さいものを取り出す」が、第14回「ヒープと優先度つきキュー」の、`heapq` の役目です。`(距離, 頂点)` の `tuple` をヒープに入れて、`heappop` で、距離がいちばん小さいものを取り出します。

まず、動きが見えるように、取り出すたびに、様子を表示する版を動かします。

```python
def dijkstra_trace(adj, start):
    dist = {start: 0}
    done = set()                              # 確定した頂点
    heap = [(0, start)]
    while heap:
        d, v = heapq.heappop(heap)
        if v in done:
            print(f"取り出す ({d}, {v})：確定済みなので捨てる")
            continue
        done.add(v)
        print(f"取り出す ({d}, {v})：{v} を {d} 分で確定")
        for w, minutes in adj[v]:
            new_d = d + minutes
            if w not in dist or new_d < dist[w]:
                dist[w] = new_d
                heapq.heappush(heap, (new_d, w))
                print(f"    {w} を {new_d} 分に更新して、ヒープに入れる")

dijkstra_trace(station_adj, "東京")
```

出力は、次のとおりです。

```text
取り出す (0, 東京)：東京 を 0 分で確定
    上野 を 4 分に更新して、ヒープに入れる
    品川 を 6 分に更新して、ヒープに入れる
    新宿 を 30 分に更新して、ヒープに入れる
取り出す (4, 上野)：上野 を 4 分で確定
    池袋 を 18 分に更新して、ヒープに入れる
取り出す (6, 品川)：品川 を 6 分で確定
    渋谷 を 18 分に更新して、ヒープに入れる
取り出す (18, 池袋)：池袋 を 18 分で確定
    新宿 を 28 分に更新して、ヒープに入れる
取り出す (18, 渋谷)：渋谷 を 18 分で確定
    新宿 を 25 分に更新して、ヒープに入れる
取り出す (25, 新宿)：新宿 を 25 分で確定
    中野 を 33 分に更新して、ヒープに入れる
取り出す (28, 新宿)：確定済みなので捨てる
取り出す (30, 新宿)：確定済みなので捨てる
取り出す (33, 中野)：中野 を 33 分で確定
```

読み方のこつは、次のとおりです。

- 東京を確定すると、上野 4、品川 6、新宿 30 が、ヒープに入る。小さい順に、上野、品川が取り出される
- 新宿は、はじめ 30 と分かるが、池袋を通る道が見つかって 28 に、さらに渋谷を通る道が見つかって 25 に更新される。更新のたびに入れるので、古い `(30, 新宿)` と `(28, 新宿)` は、ヒープに残ったままになる
- 新宿が 25 で確定したあとで、残った古い 2 つが取り出されたときは、すでに確定済みなので、捨てる（`if v in done: continue`）。ヒープから、途中のものを取り除くのは難しいので、**古いものは残しておいて、取り出したときに捨てる**、という書き方が、よく使われます

### やってみよう

`dijkstra_trace(station_adj, "東京")` の `"東京"` を `"中野"` に変えて動かし、確定する順が、どうなるか見ましょう。中野から、いちばん遠い駅は、どこでしょうか。

## ダイクストラ法を書く

表示を取り除いて、関数にします。`dist` に入っていることは、「距離が分かった（見つけた）」印です。確定済みかどうかは、`done` で調べます。

```python
def dijkstra(adj, start):
    """start から各頂点までの、重みの合計が最小の距離（dist）を返す"""
    dist = {start: 0}
    done = set()
    heap = [(0, start)]                       # (距離, 頂点) を、距離の小さい順に取り出す
    while heap:
        d, v = heapq.heappop(heap)
        if v in done:
            continue                          # 古い情報は捨てる
        done.add(v)                           # 取り出した距離 d で確定
        for w, cost in adj[v]:
            new_d = d + cost                  # v を通って w へ行く距離
            if w not in dist or new_d < dist[w]:
                dist[w] = new_d
                heapq.heappush(heap, (new_d, w))
    return dist

dist = dijkstra(station_adj, "東京")
print(dist)
```

出力は `{'東京': 0, '上野': 4, '品川': 6, '新宿': 25, '池袋': 18, '渋谷': 18, '中野': 33}` です。先ほどの BFS で調べた、新宿 30 分、中野 38 分より、短くなりました。池袋は 18 分で、BFS が選んだ道（東京、上野、池袋）と同じです。BFS の道が、たまたま最短だったのです。

ヒープに入れる `(距離, 頂点)` は、まず距離で比べられます（第14回「ヒープと優先度つきキュー」）。距離が同じときは、頂点の名前（文字列）で比べるので、頂点が比べられる型（文字列や整数）であれば、エラーにはなりません。頂点が、比べられない型のときは、第14回「ヒープと優先度つきキュー」の、通し番号を入れる工夫が要ります。

### やってみよう

`dijkstra(station_adj, "東京")` の `"東京"` を `"中野"` に変えて、動かしましょう。中野から、各駅までの時間が出ます。

## 道を復元する

BFS のときと同じく、各頂点に、「どの頂点から来たか」（親）を覚えさせます。距離を更新したときに、親も更新します。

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
                parent[w] = v                 # 距離を更新したら、親も v に直す
                heapq.heappush(heap, (new_d, w))
    return dist, parent

dist, parent = dijkstra_with_parent(station_adj, "東京")
print(parent)
for goal in ["新宿", "中野"]:
    print("東京から", goal, "：", path_to(parent, goal), "→", dist[goal], "分")
```

`path_to` は、BFS のときのものを、そのまま使えます（`parent` の形が同じためです）。出力は、次のとおりです。

```text
{'東京': None, '上野': '東京', '品川': '東京', '新宿': '渋谷', '池袋': '上野', '渋谷': '品川', '中野': '新宿'}
東京から 新宿 ： ['東京', '品川', '渋谷', '新宿'] → 25 分
東京から 中野 ： ['東京', '品川', '渋谷', '新宿', '中野'] → 33 分
```

新宿の親は、東京ではなく、渋谷です（30 分の直通より、渋谷を通る 25 分が速いため）。中野の道は、新宿の道に、中野を足したものになります。

先ほどの `path_minutes` で、道に沿って重みを足し合わせると、`dist` と同じになるはずです。確かめます。

```python
for goal in station_adj:
    assert path_minutes(station_adj, path_to(parent, goal)) == dist[goal]
print("どの駅も、道の重みの合計が、dist と同じです")
```

### やってみよう

`station_edges` の `("東京", "新宿", 30)` の `30` を `20` に変えて、`station_adj` を作るセルから、ここまでを順に実行し直しましょう。新宿への道は、どうなるでしょうか。確かめたら、`30` に戻して、もう一度、順に実行し直します。

## なぜ正しく、どれくらい速いか

**なぜ正しいか**。取り出した `(d, v)` の `d` が（`v` が確定済みでなければ）、`v` の最短距離だと言える理由は、次のとおりです。`d` より短い道で `v` へ行けたとします。その道は、スタート（確定済み）から出て、どこかで初めて、まだ確定していない頂点 `x` に入ります。`x` の 1 つ手前の頂点は確定済みで、確定したときに隣の `x` を調べてあるので、`x` までの道の長さは、`x` のいま分かっている距離以上です。そして、`d` はヒープでいちばん小さいので、`x` のいま分かっている距離は `d` 以上です。`x` から先へ進んでも、**重みは 0 以上なので、距離は減りません**。だから、その道の長さも `d` 以上になり、「`d` より短い」に反します。この「重みが 0 以上」が、ダイクストラ法の大事な前提です。

**どれくらい速いか**。隣接リストで、頂点が V 個、辺が E 本のとき、次のとおりです。

- 各頂点は、1 回だけ確定して、隣の一覧を 1 回だけ見る。合計で、辺を見る回数は、有向グラフでは E 回、無向グラフでは 2E 回（1 本の辺を、両端から 1 回ずつ見る）
- ヒープに入れるのは、距離が更新されたときだけ。更新は、辺を 1 回見るごとに、多くても 1 回なので、入れる回数は、高々 2E 回（と、スタート 1 回）
- 入れる、取り出すは、ヒープに入っている数を n として O(log n)（第14回「ヒープと優先度つきキュー」）。n は 2E + 1 以下で、E は V² 以下なので、log n は、O(log V) の定数倍

あわせて、**O((V + E) log V)** です（第3回「計算量」の書き方）。BFS の O(V + E) に、ヒープの log が付いたものです。確かめます。頂点 1000 個、辺 3000 本、重み 1〜20 のランダムなグラフ（乱数は固定）で、ヒープに入れた回数を数えます。

```python
def random_weighted_adj(n, m, seed=0):
    """頂点 n 個、辺 m 本、重み 1〜20 のグラフを、ランダムに作る"""
    rng = random.Random(seed)
    adj = {v: [] for v in range(n)}
    seen = set()
    while len(seen) < m:
        a, b = rng.sample(range(n), 2)        # 異なる 2 頂点
        if (min(a, b), max(a, b)) in seen:
            continue                          # 同じ辺は、2 回作らない
        seen.add((min(a, b), max(a, b)))
        weight = rng.randint(1, 20)
        adj[a].append((b, weight))
        adj[b].append((a, weight))
    return adj

def dijkstra_count_pushes(adj, start):
    dist = {start: 0}
    done = set()
    heap = [(0, start)]
    pushes = 1                                # ヒープに入れた回数
    while heap:
        d, v = heapq.heappop(heap)
        if v in done:
            continue
        done.add(v)
        for w, cost in adj[v]:
            if w not in dist or d + cost < dist[w]:
                dist[w] = d + cost
                heapq.heappush(heap, (d + cost, w))
                pushes += 1
    return dist, pushes

n, m = 1000, 3000
big_adj = random_weighted_adj(n, m)
big_dist, pushes = dijkstra_count_pushes(big_adj, 0)
print("頂点の数 V =", n, "／ 辺の数 E =", m)
print("0 から行けた頂点の数：", len(big_dist))
print("ヒープに入れた回数：", pushes, "（2E + 1 =", 2 * m + 1, "以下）")
print("いちばん遠い頂点までの距離：", max(big_dist.values()))
```

出力は、次のとおりです。

```text
頂点の数 V = 1000 ／ 辺の数 E = 3000
0 から行けた頂点の数： 999
ヒープに入れた回数： 1492 （2E + 1 = 6001 以下）
いちばん遠い頂点までの距離： 50
```

ヒープに入れた回数は、上限の 2E + 1 より、ずっと少なくなっています。理由の1つは、無向グラフの辺を 2 回目に見るときは、向こう側の頂点が、もう確定していることです（確定した頂点の距離は、重みが 0 以上なので、もう縮まず、更新されません）。なので、入れる回数は、実は E + 1 回以下です。さらに、見つけた道が、すでに分かっている距離より長ければ、更新しないので、もっと少なくなります。

## 負の辺があるとき

ここまでは、重みが 0 以上でした。重みが**負**（マイナス）の辺は、現実にもあります。たとえば、「途中で、お金がもらえる」「高い所から低い所へ下ると、エネルギーが戻る」などです。重みを「得た量」の符号を変えたものと見ると、負の辺が出てくることがあります。

負の辺があると、ダイクストラ法の「確定した距離は、もう減らない」が、成り立たなくなります。次のような、向きのあるグラフで見ます（有向グラフ。辺は、矢印の向きにだけ進めます）。

- `s` から `a` へ、重み 1。`s` から `b` へ、重み 2
- `b` から `a` へ、重み **−5**
- `a` から `c` へ、重み 1

本当の最短距離は、`b` が 2（`s` から直接）、`a` が 2 − 5 = −3（`s`、`b`、`a` と回る）、`c` が −3 + 1 = −2（そのあと `c` へ）です。ダイクストラ法に、かけてみます。

```python
neg_adj = {
    "s": [("a", 1), ("b", 2)],
    "a": [("c", 1)],
    "b": [("a", -5)],
    "c": [],
}
print(dijkstra(neg_adj, "s"))
```

出力は `{'s': 0, 'a': -3, 'b': 2, 'c': 2}` です。`c` の距離が、2 のまま、正しくありません（本当は −2）。次のことが起きたためです。

- `a` を、距離 1 で、先に確定してしまい、そこから `c` を、1 + 1 = 2 と求めた
- そのあとで、`b` から回ると、`a` が −3 に縮むことが分かった。でも、確定済みの `a` からは、もう、隣を調べ直さないので、`c` が直らない

しかも、**合計が負になる閉路**（**負の閉路**。回るたびに、合計が減る輪）があるときは、最短距離そのものが、決まりません（回れば回るほど、減るため）。

負の辺がある（けれど、負の閉路は無い）ときのために、**ベルマン–フォード法**があります。次の節で、軽く見ます。

### やってみよう

`neg_adj` の `"b": [("a", -5)]` の `-5` を `-1` に変えて、`dijkstra(neg_adj, "s")` の結果を見ましょう。今度は、`c` が、正しくなります（確かめたら `-5` に戻します）。負の辺があっても、確定したあとに、距離が縮まなければ、結果が正しいことはありますが、いつもそうだと言える保証は、ありません。

## ベルマン–フォード法を、軽く

**ベルマン–フォード法**は、確定の順を気にせずに、**全部の辺を、何周も、見直して**、距離を縮められるなら縮める方法です。

- 全部の辺 `(u, v, 重み)` について、「`u` を通って `v` に行くほうが短いなら、`v` の距離を更新する」を、1 周とする
- 負の閉路が無ければ、最短の道は、同じ頂点を 2 度通る必要がないので、辺を高々 V − 1 本しか通らない。k 周すると、辺が k 本以下の道の中での最短が、必ず見つかっているので、V − 1 周すれば、全部の距離が決まる
- もう 1 周して、まだ縮められるなら、スタートから行けるところに負の閉路がある

```python
INF = float("inf")                            # 無限大（どんな数より大きい）

def bellman_ford(vertices, edges, start):
    """辺の一覧 edges = [(u, v, 重み)] から、最短距離と、start から行ける負の閉路の有無を返す（有向グラフ）"""
    dist = {v: INF for v in vertices}
    dist[start] = 0
    for _ in range(len(vertices) - 1):        # V - 1 周
        changed = False
        for u, v, weight in edges:
            if dist[u] != INF and dist[u] + weight < dist[v]:
                dist[v] = dist[u] + weight
                changed = True
        if not changed:
            break                             # 1 周で変わらなければ、もう変わらない
    has_negative_cycle = any(
        dist[u] != INF and dist[u] + weight < dist[v] for u, v, weight in edges)
    return dist, has_negative_cycle

neg_edges = [("s", "a", 1), ("s", "b", 2), ("a", "c", 1), ("b", "a", -5)]
print(bellman_ford("sabc", neg_edges, "s"))

neg_cycle_edges = neg_edges + [("c", "b", 1)]      # b → a → c → b の輪は、-5 + 1 + 1 = -3
print(bellman_ford("sabc", neg_cycle_edges, "s"))
```

`"sabc"` のような文字列も、1 文字ずつの並びとして、`len(...)` や `for` で使えます。`any(...)` は、中の条件が 1 つでも `True` になれば `True` を返します。ここでは、「どれか 1 本の辺で、まだ縮められるか」を調べています。出力は、次のとおりです。

```text
({'s': 0, 'a': -3, 'b': 2, 'c': -2}, False)
({'s': 0, 'a': -6, 'b': -1, 'c': -2}, True)
```

1 つ目は、`c` が −2 と、正しく求まります。2 つ目は、輪ができて、負の閉路があるので、`True` が返ります（このとき、距離の値には、意味がありません）。

手間は、V − 1 周 × E 本で、O(V × E) です。ダイクストラ法の O((V + E) log V) より遅いので、**負の辺が無ければ、ダイクストラ法**、負の辺があるときだけ、ベルマン–フォード法、と使い分けます。この教材では、ここまでにします。

### やってみよう

`neg_edges` の `("b", "a", -5)` を `("b", "a", 5)` に変えて、`bellman_ford("sabc", neg_edges, "s")` を動かしましょう。`{'s': 0, 'a': 1, 'b': 2, 'c': 2}` になるはずです。重みが全部 0 以上のときは、ダイクストラ法と同じ答えになります（確かめたら `-5` に戻します）。

## 実例：いちばん近い避難所までの距離

町を結ぶ道があって、**避難所が 2 か所**あるとします。「各町から、いちばん近い避難所まで、何 km か」を求めます。町ごとに、2 か所からの距離を、別々に調べて、小さいほうを取ることもできますが、もっとうまい方法があります。

ダイクストラ法の、スタートを**複数にして**、最初に、**全部を距離 0 としてヒープに入れる**のです。避難所から、同時に、水が広がるイメージです。

```python
town_edges = [("A町", "B町", 3), ("B町", "C町", 4), ("C町", "D町", 2), ("D町", "E町", 6),
              ("E町", "F町", 3), ("B町", "E町", 9), ("C町", "F町", 7), ("F町", "G町", 2)]
town_adj = {}
for a, b, km in town_edges:
    town_adj.setdefault(a, []).append((b, km))
    town_adj.setdefault(b, []).append((a, km))

def dijkstra_multi(adj, starts):
    """複数のスタートから、いちばん近いスタートまでの距離を求める"""
    dist = {s: 0 for s in starts}             # スタートは、全部、距離 0
    done = set()
    heap = [(0, s) for s in starts]
    heapq.heapify(heap)
    while heap:
        d, v = heapq.heappop(heap)
        if v in done:
            continue
        done.add(v)
        for w, cost in adj[v]:
            if w not in dist or d + cost < dist[w]:
                dist[w] = d + cost
                heapq.heappush(heap, (d + cost, w))
    return dist

shelters = ["A町", "G町"]
nearest = dijkstra_multi(town_adj, shelters)
only_a = dijkstra(town_adj, "A町")
for town in sorted(town_adj):
    print(f"{town}：いちばん近い避難所まで {nearest[town]} km（A町だけなら {only_a[town]} km）")
```

出力は、次のとおりです。

```text
A町：いちばん近い避難所まで 0 km（A町だけなら 0 km）
B町：いちばん近い避難所まで 3 km（A町だけなら 3 km）
C町：いちばん近い避難所まで 7 km（A町だけなら 7 km）
D町：いちばん近い避難所まで 9 km（A町だけなら 9 km）
E町：いちばん近い避難所まで 5 km（A町だけなら 12 km）
F町：いちばん近い避難所まで 2 km（A町だけなら 14 km）
G町：いちばん近い避難所まで 0 km（A町だけなら 16 km）
```

E 町、F 町、G 町は、G 町の避難所のほうが近く、A 町だけを避難所にしたときより、大きく短くなります。1 回のダイクストラ法で、全部の町の答えが出ています。スタートを増やしても、関数の中身は、ほとんど変わりません。

## 例題

### 問1：重みを変えると、道が変わるか（やさしい）

次のコードは、駅のグラフを作って、東京から新宿までの時間と道を表示します。渋谷と新宿の間の重みを `7` から `15` に変えて、新宿までの時間と道が、どう変わるかを表示してください（このセルの前に、`dijkstra_with_parent` と `path_to` のセルを、実行しておきます）。

```python
edges1 = [
    ("東京", "品川", 6), ("品川", "渋谷", 12), ("渋谷", "新宿", 7), ("新宿", "池袋", 10),
    ("池袋", "上野", 14), ("上野", "東京", 4), ("東京", "新宿", 30), ("新宿", "中野", 8),
]
adj1 = {}
for a, b, minutes in edges1:
    adj1.setdefault(a, []).append((b, minutes))
    adj1.setdefault(b, []).append((a, minutes))

dist1, parent1 = dijkstra_with_parent(adj1, "東京")
print(dist1["新宿"], path_to(parent1, "新宿"))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。駅の辺の一覧 edges1 から、ダイクストラ法で東京から新宿までの最短の道を求めるコードがあります。答えは言わずに、渋谷と新宿の間の重みだけを変えて、結果を比べるには、どこをどう書き換えればよいか、ヒントを1つだけください。」

### 問2：BFS の道と、ダイクストラ法の道（やや易しい）

東京から、各駅への道について、**BFS（辺の数が最小）の道と、ダイクストラ法（重みの合計が最小）の道が、違う駅**を、全部表示してください。駅の名前と、2 つの道を、並べて出します。駅のグラフ `station_adj` は、この回の最初のものを使います（`bfs_with_parent`、`dijkstra_with_parent`、`path_to` のセルを、実行しておきます）。

```python
_, bfs_parent = bfs_with_parent(station_adj, "東京")
_, dij_parent = dijkstra_with_parent(station_adj, "東京")
print(path_to(bfs_parent, "新宿"))
print(path_to(dij_parent, "新宿"))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。同じグラフで、2 つの方法で求めた道の dict（親の dict）が 2 つあります。答えは言わずに、全部の駅について、2 つの道を比べて、違うものだけを表示するには、どんな繰り返しと if を使えばよいか、ヒントを1つだけください。」

### 問3：ゴールまでの最短の時間を返す関数

重み付きの隣接リスト `adj`（無向グラフ）と、2 つの頂点 `start`、`goal` を受け取り、`start` から `goal` までの**最短距離**を返す関数 `shortest_time(adj, start, goal)` を書いてください。`goal` に行けないときは `-1` を返してください。`goal` を取り出して確定したら、そこで、やめて構いません。たとえば、駅のグラフで、`shortest_time(station_adj, "東京", "中野")` は `33` です。

自分で書く問題なので、書き出しの見本を載せます（ここでは実行されない形で載せています）。下の空のセルに写して、続きを書いてください。

```text
def shortest_time(adj, start, goal):
    done = set()
    dist = {start: 0}
    heap = [(0, start)]
    # ここに続きを書く：取り出して、goal なら距離を返す。そうでなければ、隣を調べる
    return -1
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。ダイクストラ法で、ゴールまでの最短の距離を返す関数を書いています。答えは言わずに、ヒープが空になるまで取り出し続ける繰り返しの中で、確定済みの頂点を飛ばすには、どう書けばよいか、ヒントを1つだけください。」

### 問4：マスごとに時間がかかる迷路

次の `grid` は、各マスの数字が、「そのマスに入るのにかかる時間」です。左上 `(0, 0)` から、右下 `(3, 4)` まで、上下左右に動きます。最初のマスは、入る時間に入れません。かかる時間の**最小の合計**を求めてください。マス `(行, 列)` を頂点にして、ダイクストラ法を、書いてください。

```python
grid = [
    "13111",
    "19191",
    "11191",
    "99111",
]
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。マス目の各マスに、入るのにかかる時間の数字があります。左上から右下まで、時間の合計が最小の道を、ダイクストラ法で求めたいです。答えは言わずに、(行, 列) の隣のマスと、そこへの重みを、どう取り出せばよいか、ヒントを1つだけください。」

## この回のポイント

- 辺に重みがあるグラフは、隣接リストに `(隣の頂点, 重み)` を並べて表す。BFS が求めるのは、辺の数が最小の道で、重みの合計が最小とは限らない。BFS が使えるのは、どの辺の重みも同じときだけ
- ダイクストラ法は、重みが 0 以上のとき、`heapq` に `(距離, 頂点)` を入れて、距離が小さい順に確定する。更新のたびに親を覚えれば、道を復元できる。手間は O((V + E) log V)
- 負の辺があると、ダイクストラ法は、正しいとは限らない。負の辺があるときは、ベルマン–フォード法（O(V × E)）を使う。次の回の第19回「最小全域木（全部を安くつなぐ）」では、重み付きグラフの、別の問題を扱う

## 解答

### 問1の解答

```python
edges1 = [
    ("東京", "品川", 6), ("品川", "渋谷", 12), ("渋谷", "新宿", 15), ("新宿", "池袋", 10),
    ("池袋", "上野", 14), ("上野", "東京", 4), ("東京", "新宿", 30), ("新宿", "中野", 8),
]                                                            # 渋谷と新宿の間を 15 に
adj1 = {}
for a, b, minutes in edges1:
    adj1.setdefault(a, []).append((b, minutes))
    adj1.setdefault(b, []).append((a, minutes))

dist1, parent1 = dijkstra_with_parent(adj1, "東京")
print(dist1["新宿"], path_to(parent1, "新宿"))
assert dist1["新宿"] == 28
assert path_to(parent1, "新宿") == ["東京", "上野", "池袋", "新宿"]
```

`28 ['東京', '上野', '池袋', '新宿']` と出ます。渋谷を通る道が 6 + 12 + 15 = 33 分に延びたので、直通の 30 分よりも、上野と池袋を通る 4 + 14 + 10 = 28 分のほうが速くなり、道が変わりました。重みを 1 か所変えるだけで、最短の道が、それまで使っていなかった道に変わることがあります。

### 問2の解答

```python
_, bfs_parent = bfs_with_parent(station_adj, "東京")
_, dij_parent = dijkstra_with_parent(station_adj, "東京")

different = []
for station in sorted(station_adj):
    bfs_path = path_to(bfs_parent, station)
    dij_path = path_to(dij_parent, station)
    if bfs_path != dij_path:                                 # 道が違う駅だけ
        different.append(station)
        print(station, "BFS：", bfs_path, "／ ダイクストラ：", dij_path)
assert different == ["中野", "新宿"]
```

`中野` と `新宿` の、2 駅が出ます。どちらも、BFS は、30 分の直通（東京、新宿）を通り、ダイクストラ法は、渋谷を通る道を選びます。ほかの駅は、BFS の道が、たまたま最短でした。`sorted(station_adj)` は、`dict` のキーを、名前の文字コードの順に並べます。

### 問3の解答

```python
def shortest_time(adj, start, goal):
    done = set()
    dist = {start: 0}
    heap = [(0, start)]
    while heap:
        d, v = heapq.heappop(heap)
        if v in done:
            continue
        if v == goal:
            return d                                         # 取り出した時点で、確定している
        done.add(v)
        for w, cost in adj[v]:
            if w not in dist or d + cost < dist[w]:
                dist[w] = d + cost
                heapq.heappush(heap, (d + cost, w))
    return -1                                                # 取り出し尽くしても、goal が出てこない

print(shortest_time(station_adj, "東京", "中野"))
assert shortest_time(station_adj, "東京", "中野") == 33
assert shortest_time(station_adj, "東京", "東京") == 0
assert shortest_time({"A": [], "B": []}, "A", "B") == -1
```

`33` と出ます。`goal` を**ヒープから取り出した時点**で返すのが、ポイントです。隣に `goal` を見つけた時点では、もっと短い道が、あとで見つかるかもしれません。確定するのは、ヒープから取り出したときです。

### 問4の解答

```python
def grid_min_cost(grid, start, goal):
    rows, cols = len(grid), len(grid[0])
    dist = {start: 0}                                        # 最初のマスは、入る時間に入れない
    done = set()
    heap = [(0, start)]
    while heap:
        d, (r, c) = heapq.heappop(heap)
        if (r, c) in done:
            continue
        done.add((r, c))
        if (r, c) == goal:
            return d
        for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:    # 上、下、左、右
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols:
                new_d = d + int(grid[nr][nc])                # 入るマスの数字が、重み
                if (nr, nc) not in dist or new_d < dist[(nr, nc)]:
                    dist[(nr, nc)] = new_d
                    heapq.heappush(heap, (new_d, (nr, nc)))
    return -1

answer = grid_min_cost(grid, (0, 0), (3, 4))
print(answer)
assert answer == 7
```

`7` と出ます。`d, (r, c) = heapq.heappop(heap)` は、取り出した `(距離, (行, 列))` を、`d` と、`r`、`c` に、一度に分ける書き方です。隣接リストを作らなくても、「隣のマスと、そこへの重み」を、その場で作りながら、同じダイクストラ法で解けます。重みが「入るマスの数字」なので、辺の重みは、行き先のマスで決まります。数字の大きいマス（9）を、避けて通る道が、選ばれます。

次の回：第19回「最小全域木（全部を安くつなぐ）」
