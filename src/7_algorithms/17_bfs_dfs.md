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

# 教材7「アルゴリズムとデータ構造」第17回　幅優先探索と深さ優先探索

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/17_bfs_dfs.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- グラフの頂点を「漏れなく、重ならずに」回るには、訪れた印（visited）が要る理由が分かる
- 幅優先探索（BFS。キューを使う）で、スタートから各頂点までの、辺の数が最小の距離を求め、親を覚えて道を復元できる。迷路の最短の歩数も求められる
- 深さ優先探索（DFS）を、再帰とスタックの2通りで書け、つながっている部分を数える、閉路があるかを調べる、に使える。BFS と DFS の違い（訪れる順、分かること、手間 O(V + E)）を説明できる

## 先に済ませておく回

- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」
- 教材7 第1回「この教材での AI の使い方」
- 教材7 第3回「計算量」
- 教材7 第7回「再帰」
- 教材7 第11回「スタックとキュー」
- 教材7 第12回「辞書と集合はなぜ速いか」
- 教材7 第13回「木と二分探索木」
- 教材7 第15回「グループをまとめる（Union-Find）」
- 教材7 第16回「グラフの表し方」

## 準備

この回では、迷路の図に日本語の題を付けるので、先頭で `matplotlib-fontja` を入れて、`import` します（教材1 第1部 第12回「グラフ」と同じです）。Colab の接続が切れたあとは、このセルから、もう一度実行します。

```python
!pip install -q matplotlib-fontja
import matplotlib_fontja
```

## グラフを、漏れなく、重ならずに回る

第16回「グラフの表し方」では、グラフを `dict` と `list` で表しました。この回では、そのグラフの上を**歩き回って**、次のようなことを調べます。

- スタートの頂点から、行ける頂点はどれか
- 何歩で行けるか
- つながっているかたまりは、いくつあるか

どれも、「スタートから、隣へ、隣へ、とたどって、全部の頂点を訪ねる」ことが基本です。この、グラフの頂点をたどって調べることを**探索**と言います。ただし、たどり方に気をつけないと、**同じ頂点を何度も訪ねたり、いつまでも終わらなかったり**します。

第16回「グラフの表し方」の駅の例で試します。辺は、第16回と同じです。隣の駅は、順番が決まるように、名前順に並べた `list` にします（日本語の名前は、文字コードの順に並びます）。

```python
station_edges = [
    ("東京", "品川"), ("品川", "渋谷"), ("渋谷", "新宿"), ("新宿", "池袋"),
    ("池袋", "上野"), ("上野", "東京"), ("東京", "新宿"), ("新宿", "中野"),
]

station_adj = {}
for a, b in station_edges:
    station_adj.setdefault(a, []).append(b)
    station_adj.setdefault(b, []).append(a)
for name in station_adj:
    station_adj[name].sort()                   # 隣の駅を、名前順に並べる

for name, nexts in station_adj.items():
    print(name, "の隣：", nexts)
```

`station_adj.setdefault(a, [])` は、キーが無ければ空の `list` を作る書き方です（第16回「グラフの表し方」で使いました）。

出力は、次のとおりです。

```text
東京 の隣： ['上野', '品川', '新宿']
品川 の隣： ['東京', '渋谷']
渋谷 の隣： ['品川', '新宿']
新宿 の隣： ['中野', '東京', '池袋', '渋谷']
池袋 の隣： ['上野', '新宿']
上野 の隣： ['東京', '池袋']
中野 の隣： ['新宿']
```

東京から出発して、「いま見ている駅の隣を、全部、あとで訪ねる駅の列に入れる。列の先頭から取り出して訪ねる」を、**訪れた駅の印を付けずに**繰り返すと、どうなるでしょうか。`deque`（第11回「スタックとキュー」のキュー）を使って、12 回だけ動かして、訪ねた順を見ます。

```python
from collections import deque

waiting = deque(["東京"])                     # あとで訪ねる駅の列
visited_order = []
for _ in range(12):                           # 終わらないので、12 回で打ち切る
    station = waiting.popleft()
    visited_order.append(station)
    for next_station in station_adj[station]:
        waiting.append(next_station)          # 印が無いので、訪ねた駅も、また入れてしまう

print(visited_order)
```

出力は `['東京', '上野', '品川', '新宿', '東京', '池袋', '東京', '渋谷', '中野', '東京', '池袋', '渋谷']` です。4 番目のあとで、もう `東京` に戻っています。駅の線路は輪になっている（**閉路**がある）ので、隣をたどると、同じ駅に何度も戻ってきます。打ち切りが無ければ、列は短くならず、**いつまでも終わりません**。

そこで、**訪れた印**（`visited`）を付けます。

- 駅を列に入れるときに、`visited`（`set`）にも入れる（スタートの駅は、最初に入れておく）
- 隣の駅が、すでに `visited` にあれば、もう列には入れない

これで、スタートから行ける各駅を、**ちょうど1回ずつ**訪ねることになります。`set` の `in`（入っているか）は、速く調べられます（第12回「辞書と集合はなぜ速いか」）。この回の探索は、すべて、この印を使います。

### やってみよう

`for _ in range(12):` の `12` を、`30` に変えて、`visited_order` がどう変わるかを見ましょう。同じ駅が、何度も出てきます。確かめたら、`12` に戻します。このセルだけを実行し直せば、動きます。

## 幅優先探索（BFS）：近い順に広がる

**幅優先探索**（はばゆうせんたんさく。Breadth-First Search、略して **BFS**）は、スタートに**近い頂点から順に**訪ねる方法です。水面に石を投げたときの、輪のように、スタートから、1 歩で行ける頂点、2 歩で行ける頂点、……と、広がっていきます。

やることは、さきほどのコードに、印を付けるだけです。第11回「スタックとキュー」で予告したとおり、あとで訪ねる頂点を**キュー**に入れます。先に入れた頂点が先に出る（先入れ先出し）ので、近い頂点から順に訪ねられます。

`dist` という `dict` に、「スタートから何歩か」を書きます。`dist` に入っていることが、「訪れた印」を兼ねます。

```python
def bfs(adj, start):
    """start から、辺の数がいちばん少ない道で、各頂点まで何歩か（dist）と、訪ねた順（order）を返す"""
    dist = {start: 0}                         # 訪れた印を兼ねる。スタートは 0 歩
    order = []
    queue = deque([start])
    while queue:
        v = queue.popleft()                   # 先頭から取り出して、訪ねる
        order.append(v)
        for w in adj[v]:
            if w not in dist:                 # まだ、見つけていない頂点だけ
                dist[w] = dist[v] + 1         # v から 1 歩先
                queue.append(w)               # キューの後ろに入れる
    return dist, order

dist, order = bfs(station_adj, "東京")
print("訪ねた順：", order)
print("東京から何駅か：", dist)
```

出力は次のとおりです。

```text
訪ねた順： ['東京', '上野', '品川', '新宿', '池袋', '渋谷', '中野']
東京から何駅か： {'東京': 0, '上野': 1, '品川': 1, '新宿': 1, '池袋': 2, '渋谷': 2, '中野': 2}
```

訪ねた順は、東京（0 歩）、そのあと 1 歩の上野・品川・新宿、そのあと 2 歩の池袋・渋谷・中野、と、**歩数の小さい順**になっています。ここでの「歩数」は、**辺の数**です（駅なら、乗り継ぎなしで、隣の駅へ 1 駅）。距離や時間は、考えていません。

「歩数の小さい順になる」理由は、次のとおりです。

- キューには、歩数が `k` の頂点が、全部並んだあとで、歩数が `k + 1` の頂点が並ぶ
- 歩数 `k` の頂点が先に取り出されるので、その隣（歩数 `k + 1`）が先に見つかる

つまり、はじめて見つけたときの `dist[w] = dist[v] + 1` が、そのまま、スタートから `w` までの、**辺の数が最小の道の長さ**になります。池袋は、東京から上野を通っても、新宿を通っても 2 歩で、これより少ない道はありません。

この `bfs` は、**キューに入れるときに**印（`dist`）を付けています。取り出したときに印を付ける書き方でも、歩数は正しく求まりますが、まだ取り出していない頂点が、別の頂点から見つかって、同じ頂点がキューに何度も入ってしまいます。BFS では、入れるときに印を付けるのがふつうです。

### やってみよう

`bfs(station_adj, "東京")` の `"東京"` を `"中野"` に変えて、動かしましょう。中野から見ると、どの駅が何駅になるでしょうか。このセルだけを実行し直せば、動きます。

## 親を覚えて、道を復元する

「何歩か」だけでなく、「**どの道を通るのか**」も知りたいことがあります。そのためには、各頂点で、「どの頂点から来たか」（**親**）を覚えておきます。第13回「木と二分探索木」の、親と子の親です。

`bfs` に、`parent` の `dict` を足します。ゴールから、親を逆にたどると、スタートまで戻れます。

```python
def bfs_with_parent(adj, start):
    dist = {start: 0}
    parent = {start: None}                    # スタートには、親がいない
    queue = deque([start])
    while queue:
        v = queue.popleft()
        for w in adj[v]:
            if w not in dist:
                dist[w] = dist[v] + 1
                parent[w] = v                 # w は、v から来た
                queue.append(w)
    return dist, parent

def path_to(parent, goal):
    """親を逆にたどって、start から goal までの道（頂点の list）を作る"""
    if goal not in parent:
        return None                           # スタートから行けない
    path = []
    v = goal
    while v is not None:
        path.append(v)
        v = parent[v]
    path.reverse()                            # ゴールからスタートの順を、逆にする
    return path

dist, parent = bfs_with_parent(station_adj, "東京")
print(parent)
print("東京から渋谷：", path_to(parent, "渋谷"), "→", dist["渋谷"], "駅")
print("東京から中野：", path_to(parent, "中野"), "→", dist["中野"], "駅")
```

出力は次のとおりです。

```text
{'東京': None, '上野': '東京', '品川': '東京', '新宿': '東京', '池袋': '上野', '渋谷': '品川', '中野': '新宿'}
東京から渋谷： ['東京', '品川', '渋谷'] → 2 駅
東京から中野： ['東京', '新宿', '中野'] → 2 駅
```

`parent` を見ると、池袋の親は上野です（池袋を最初に見つけたのが、上野から取り出したときだったため）。東京から新宿を通っても同じ 2 駅ですが、最短の道が複数あるときに、どれが出るかは、隣を調べる順で決まります。どれも、辺の数は最小です。

`path.reverse()` は、`list` の中身を、その場で逆順にします。

### やってみよう

`path_to(parent, "渋谷")` を `path_to(parent, "上野")` に変えて、道を見ましょう。そのあと、`station_edges` に `("東京", "池袋")` を足して、駅から作り直し（`station_adj` を作るセルから、ここまでを順に実行し直す）、池袋までの駅数と道が変わるか確かめましょう。確かめたら、足した辺を消して、もう一度、`station_adj` のセルから順に実行し直します。

## 迷路の、最短の歩数を求める

第16回「グラフの表し方」の最後に、迷路をグラフとして見ました。`S` から `G` までの最短の歩数は、**BFS** で求まります。マスが頂点、上下左右に隣り合う通れるマスが辺です。マスは `(行, 列)` の `tuple` にします（第16回「グラフの表し方」と同じです）。

迷路から隣接リストを作る部分を、関数にまとめます。

```python
maze = [
    "S.#.....",
    ".##.###.",
    "....#...",
    ".##.#.#.",
    "...#..#G",
]

def build_maze_graph(maze):
    """迷路（文字列の list）から、通れるマスの隣接リストを作る"""
    rows, cols = len(maze), len(maze[0])
    adj = {}
    for r in range(rows):
        for c in range(cols):
            if maze[r][c] == "#":
                continue                      # 壁は、頂点にしない
            adj[(r, c)] = []
            for dr, dc in [(-1, 0), (1, 0), (0, -1), (0, 1)]:    # 上、下、左、右
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and maze[nr][nc] != "#":
                    adj[(r, c)].append((nr, nc))
    return adj

maze_adj = build_maze_graph(maze)
start, goal = (0, 0), (4, 7)                  # S と G のマス

dist, parent = bfs_with_parent(maze_adj, start)
print("通れるマスの数：", len(maze_adj))
print("S から行けるマスの数：", len(dist))
print("G までの最短の歩数：", dist[goal])
```

出力は、`通れるマスの数： 27`、`S から行けるマスの数： 27`、`G までの最短の歩数： 15` です。通れる 27 マスの全部に、S から行けて、G までは 15 歩です。

親をたどって、道を `*` で書き込んで見ます。

```python
path = path_to(parent, goal)
print("道のマスの数：", len(path), "（歩数は、それより 1 少ない）")

drawn = [list(row) for row in maze]           # 文字列は書き換えられないので、list の list にする
for r, c in path[1:-1]:                       # S と G は残して、間のマスに印を付ける
    drawn[r][c] = "*"
for row in drawn:
    print("".join(row))
```

出力は次のとおりです。

```text
道のマスの数： 16 （歩数は、それより 1 少ない）
S.#*****
*##*###*
****#..*
.##.#.#*
...#..#G
```

`S` から、下へ 2 マス、右へ 3 マス進み、上へ 2 マス上がって、上の通路を右へ 4 マス進み、最後に下へ 4 マス降りて `G` に着きます（2 + 3 + 2 + 4 + 4 = 15 歩）。この迷路は、枝分かれはありますが、回り道が無いので、`G` までの道は 1 本しかありません。回り道が増えると、BFS が、近道を選んでくれます（次の「やってみよう」で見ます）。

各マスの、S からの歩数を、色と数字で図にしてみます（壁は灰色、`np.nan` は「値なし」です）。

```python
import numpy as np
import matplotlib.pyplot as plt

def draw_maze_distance(maze, dist, title):
    rows, cols = len(maze), len(maze[0])
    values = np.full((rows, cols), np.nan)    # 壁は nan（値なし）のまま
    for (r, c), d in dist.items():
        values[r, c] = d
    cmap = plt.get_cmap("YlOrRd").copy()
    cmap.set_bad("0.4")                       # 値なしのマス（壁）は、灰色
    fig, ax = plt.subplots(figsize=(7, 4.5))
    ax.imshow(values, cmap=cmap)
    for (r, c), d in dist.items():
        ax.text(c, r, str(d), ha="center", va="center")
    ax.set_title(title)
    ax.set_xticks([])
    ax.set_yticks([])
    plt.show()

draw_maze_distance(maze, dist, "S からの歩数（幅優先探索）")
```

左上の `S` が 0 で、道に沿って、数が 1、2、3、……と増え、`G` が 15 の、迷路の図が出ます。同じ数のマスは、S から同じ歩数で行けるマスです。いちばん遠いのは `G` ではなく、下の行の行き止まりの 18 のマスです。`ax.imshow(values, ...)` は、2 次元の配列の値を、色の濃さで描く命令です。

### やってみよう

`maze` の最初の行 `"S.#....."` を `"S......."` に変えて（`#` を `.` にして、近道を作る）、`maze_adj` を作るセルから、ここまでを順に実行し直しましょう。`G` までの歩数は、15 から、11 に縮みます。BFS が、新しい近道を見つけたのです。確かめたら、`"S.#....."` に戻して、もう一度、順に実行し直します。

## 深さ優先探索（DFS）：行けるところまで行く

**深さ優先探索**（ふかさゆうせんたんさく。Depth-First Search、略して **DFS**）は、**行けるところまで、深く進んで**から、行き止まりになったら、戻って、別の道を試す方法です。迷路で、壁にぶつかるまで進み、行き止まりで引き返す歩き方と同じです。

第7回「再帰」で習った、**再帰**で書くのが、いちばん素直です。

1. 頂点 `v` を訪ねて、印を付ける
2. `v` の隣のうち、まだ印の無い `w` について、`w` から DFS を始める（自分を呼ぶ）

```python
def dfs_recursive(adj, v, visited, order):
    visited.add(v)                            # 訪れた印を付ける
    order.append(v)
    for w in adj[v]:
        if w not in visited:
            dfs_recursive(adj, w, visited, order)    # 隣から、さらに深く

visited = set()
order = []
dfs_recursive(station_adj, "東京", visited, order)
print("訪ねた順：", order)
```

出力は `訪ねた順： ['東京', '上野', '池袋', '新宿', '中野', '渋谷', '品川']` です。BFS（東京、上野、品川、新宿、池袋、渋谷、中野）とは、順番が違います。

訪ねた順を、たどってみます。

- 東京の隣のうち、先頭の上野へ進む。上野の隣の池袋へ。池袋の隣の新宿へ進む
- 新宿の隣は、中野、東京、池袋、渋谷の順。中野へ進むと、中野は行き止まり（隣の新宿は、訪問済み）なので、新宿へ戻る
- 新宿に戻って、次の渋谷へ進み、渋谷の隣の品川へ。これで全部

「戻る」動作は、書いていません。**再帰の呼び出しが終わると、自然に、呼び出した場所へ戻る**ためです（第7回「再帰」で見た、呼び出しの積み重なりです）。

### やってみよう

`dfs_recursive(station_adj, "東京", visited, order)` の `"東京"` を `"中野"` に変えて、訪ねた順を見ましょう。`visited` と `order` を空から作り直す行（`visited = set()` と `order = []`）も同じセルにあるので、このセルだけを実行し直せば、動きます。確かめたら、`"東京"` に戻して、もう一度実行します。

## DFS をスタックで書く

第11回「スタックとキュー」で、「あとで訪ねる頂点を、**スタック**に積んで、いちばん新しく見つけたものから調べると、深さ優先になる」と予告しました。再帰を使わずに、スタックで書きます。

```python
def dfs_stack(adj, start, reverse_neighbors=True):
    visited = set()
    order = []
    stack = [start]                           # list を、スタックとして使う
    while stack:
        v = stack.pop()                       # いちばん新しく積んだものを、取り出す
        if v in visited:
            continue                          # 積んだあとで、別の道から先に訪ねていた
        visited.add(v)                        # 取り出して、訪ねるときに、印を付ける
        order.append(v)
        neighbors = reversed(adj[v]) if reverse_neighbors else adj[v]    # 隣の順を、逆にするか
        for w in neighbors:
            if w not in visited:
                stack.append(w)
    return order

print("再帰       ：", order)
print("スタック（reversed あり）：", dfs_stack(station_adj, "東京"))
print("スタック（reversed なし）：", dfs_stack(station_adj, "東京", reverse_neighbors=False))
```

出力は次のとおりです（`order` は、さきほどの再帰の結果です。「やってみよう」で `"中野"` に変えた場合は、`"東京"` に戻してから実行します）。

```text
再帰       ： ['東京', '上野', '池袋', '新宿', '中野', '渋谷', '品川']
スタック（reversed あり）： ['東京', '上野', '池袋', '新宿', '中野', '渋谷', '品川']
スタック（reversed なし）： ['東京', '新宿', '渋谷', '品川', '池袋', '上野', '中野']
```

`A if 条件 else B` は、条件が正しければ `A`、そうでなければ `B` になる書き方です。`reversed(...)` は、`list` を逆の順に取り出す書き方です（`list` そのものは変えません）。

ここで、**正直に**書いておくことがあります。スタックで書いた DFS は、書き方によって、訪ねる順が、再帰と**少し違う**ことがあります。

- スタックは、「後から積んだものが先に出る」ので、隣を `adj[v]` の順に積むと、**最後の隣**から、先に訪ねる。再帰は、先頭の隣から進むので、順が逆になる
- `reversed(...)` で、逆の順に積むと、先頭の隣が、いちばん上に積まれるので、再帰と同じ順になる
- `reversed` なしの結果も、「行けるところまで進んで、行き止まりで戻る」DFS です。同じ頂点を、全部、1回ずつ訪ねる点も同じです。訪ねる**順**が違うだけです

隣を積むときに、印を付けてしまう書き方もありますが、その書き方だと、再帰の DFS と、訪ねる順が合わなくなることがあります。この回では、上のように、**取り出したときに印を付ける**書き方にします。そのため、同じ頂点が、スタックに2回入ることがあり、`if v in visited: continue` が要ります。

DFS を使う多くの場面では、訪ねる順は大事ではありません（このあとの、つながっている部分を数える使い道では、「全部訪ねる」ことが大事です）。順まで合わせたいときだけ、`reversed` を付けます。

### やってみよう

`dfs_stack(station_adj, "東京")` の呼び出しを、`dfs_stack(station_adj, "上野")` に変えて、再帰と、スタック（`reversed` あり）で、訪ねる順が同じか確かめましょう。再帰のほうは、`dfs_recursive` で、スタートを `"上野"` にして、新しく作り直した `visited` と `order` で動かします。

## 深い再帰には、注意する

第7回「再帰」で、再帰の深さには上限があり、**上限を超えると `RecursionError` になる**ことを見ました（Colab では、上限は 1000 です。`sys.getrecursionlimit()` で見られます）。DFS を再帰で書くと、**深さが、頂点の数に近くなる**ことがあります。

たとえば、頂点が 5000 個、一列に並んだグラフ（`0 - 1 - 2 - ... - 4999`）です。

```python
n = 5000
line_adj = {i: [j for j in (i - 1, i + 1) if 0 <= j < n] for i in range(n)}
print(line_adj[0], line_adj[1], line_adj[4999])
```

`[1] [0, 2] [4998]` と出ます。端の頂点は隣が 1 つ、間の頂点は隣が 2 つです。

再帰の DFS を、0 から動かします。

```python tags=["raises-exception"]
visited = set()
order = []
dfs_recursive(line_adj, 0, visited, order)
print(len(order))
```

`RecursionError: maximum recursion depth exceeded`（再帰の深さが上限を超えた）が出ます。0 から 1、2、……と、戻らずに進み続けるので、深さが 5000 まで要り、途中で上限の 1000 を超えるためです。

スタックの DFS は、再帰を使わないので、再帰の深さの上限とは関係なく、同じグラフでも動きます。

```python
print(len(dfs_stack(line_adj, 0)))
```

`5000` と出ます。深さが頂点の数に比例しそうな、大きなグラフでは、スタックで書くほうが安全です（スタックは、メモリーの許す限り積めます。第11回「スタックとキュー」）。BFS は、もともと再帰を使わないので、この心配はありません。

### やってみよう

`n = 5000` を `n = 500` に変えて、`line_adj` を作るセルから、順に実行し直しましょう。再帰の DFS でも、動くはずです（深さ 500 は、上限の 1000 より小さいためです）。確かめたら、`n = 5000` に戻します。

## DFS の使い道：つながっている部分を数える

グラフの中で、辺をたどって行き来できる頂点のかたまりを、**連結成分**（つながっている部分）と言います（第16回「グラフの表し方」の「つながっている」です）。DFS を、スタート頂点を変えながら何度か動かすと、いくつあるかが分かります。

1. 全部の頂点を、順に見る
2. まだ印の無い頂点が見つかったら、そこから DFS を始めて、行ける頂点に、全部印を付ける。成分を 1 つ見つけたので、数を 1 増やす

第15回「グループをまとめる（Union-Find）」の、島の数と、同じ問題です。同じ地図で、DFS を使って数えて、答えが同じになるか確かめます。陸のマス（`"1"`）を頂点にして、上下左右に隣り合う陸のマスを辺にします。

```python
def build_grid_graph(grid, directions):
    """陸のマス（"1"）を頂点にした隣接リスト。directions は、隣と見なす向きの list"""
    rows, cols = len(grid), len(grid[0])
    adj = {}
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] != "1":
                continue
            adj[(r, c)] = [(r + dr, c + dc) for dr, dc in directions
                           if 0 <= r + dr < rows and 0 <= c + dc < cols
                           and grid[r + dr][c + dc] == "1"]
    return adj

def count_components(adj):
    """つながっている部分（連結成分）の数"""
    visited = set()
    count = 0
    for s in adj:
        if s in visited:
            continue
        count += 1                            # 新しい成分を見つけた
        stack = [s]                           # s から行ける頂点に、全部、印を付ける
        visited.add(s)
        while stack:
            v = stack.pop()
            for w in adj[v]:
                if w not in visited:
                    visited.add(w)
                    stack.append(w)
    return count

FOUR = [(-1, 0), (1, 0), (0, -1), (0, 1)]    # 上、下、左、右

grid = [
    "11000",
    "11000",
    "00100",
    "00011",
    "10011",
]
print("島の数：", count_components(build_grid_graph(grid, FOUR)))
```

`島の数： 4` と出ます。第15回「グループをまとめる（Union-Find）」の、Union-Find で数えた答えと同じです。ここでは、`count_components` の中の、スタックの使い方が、少し違います。隣を積むときに、すぐ印を付けています。**成分を数えるだけ**なら、訪ねる順は関係なく、全部の頂点に印が付けばよいので、この書き方で、よいのです。

第15回「グループをまとめる（Union-Find）」の、300 行 × 300 列の大きな地図（陸が 4 割、乱数は固定）でも、同じ答えになるか確かめます。

```python
import random

rng = random.Random(0)
big = ["".join("1" if rng.random() < 0.4 else "0" for _ in range(300)) for _ in range(300)]
print("島の数：", count_components(build_grid_graph(big, FOUR)))
```

`島の数： 9594` と出ます。第15回「グループをまとめる（Union-Find）」と、同じ数です。

同じ問題が、2通りで解けました。どちらも、手間は、ほぼ頂点と辺の数に比例します。Union-Find は、辺が**あとから増えていく**ときに、そのつど「いま何グループか」を答えるのが得意でした。DFS は、**グラフが最初から決まっている**ときに、全体を一度に調べるのに向きます。

### やってみよう

`grid` の最後の行 `"10011"` を `"11011"` に変えて、島の数がどう変わるかを見ましょう（第15回「グループをまとめる（Union-Find）」の「やってみよう」と同じです）。`grid` を作るセルから、実行し直します。

## DFS の使い道：閉路があるか（無向グラフ）

輪（閉路）が、グラフの中にあるかも、DFS で調べられます。**無向グラフ**で、DFS をしながら、**訪ねた頂点（来た道の親は除く）に、もう一度ぶつかったら、閉路がある**、と考えます。

- 頂点 `v` から、隣 `w` を見る
- `w` が、`v` に来る前にいた頂点（親）なら、来た道を戻っているだけなので、無視する
- `w` が、親ではないのに、すでに訪ねていれば、別の道で、同じ頂点に着いた、つまり閉路がある

次のコードは、辺が 2 本以上同じ頂点どうしを結ばない、普通のグラフを前提にしています。再帰で書きます。

```python
def has_cycle(adj):
    visited = set()

    def visit(v, parent):
        visited.add(v)
        for w in adj[v]:
            if w == parent:
                continue                      # 来た道を戻るだけ
            if w in visited:
                return True                   # 別の道で、訪ねた頂点に出会った
            if visit(w, v):
                return True
        return False

    for s in adj:
        if s not in visited and visit(s, None):
            return True
    return False

line4 = {0: [1], 1: [0, 2], 2: [1, 3], 3: [2]}          # 一直線（閉路なし）
print("駅のグラフ：", has_cycle(station_adj))
print("一直線のグラフ：", has_cycle(line4))
```

`駅のグラフ： True`、`一直線のグラフ： False` と出ます。駅のグラフには、東京、品川、渋谷、新宿の輪などがあるので、閉路があります。一直線のグラフに、輪はありません。

`def visit(...)` を、`has_cycle` の中に書いているのは、`adj` と `visited` を、そのまま使えるようにするためです（関数の中に、関数を書けます。関数は、教材1 第1部 第8回「関数」で習いました）。なお、閉路がない無向グラフで、つながっているものが、第16回「グラフの表し方」で見た「木」です。

**有向グラフ**の閉路は、考え方が少し違い（上の「親を除く」だけでは、正しく調べられません）、作業の順番を決めるときに大事になります。第20回「トポロジカルソート（作業の順番を決める）」で扱います。

### やってみよう

`line4` に、`3` と `0` をつなぐ辺を足して（`{0: [1, 3], 1: [0, 2], 2: [1, 3], 3: [2, 0]}`）、`has_cycle` の結果が、`True` に変わることを確かめましょう。

## BFS と DFS を比べる

同じグラフを、BFS と DFS で回って、訪ねる順の違いを見ます。小さな、枝分かれする木で試します（頂点 0 が根で、第13回「木と二分探索木」の二分木のように、各頂点から 2 つずつ枝分かれします）。

```python
tree_edges = [(0, 1), (0, 2), (1, 3), (1, 4), (2, 5), (2, 6)]
tree_adj = {v: [] for v in range(7)}
for a, b in tree_edges:
    tree_adj[a].append(b)
    tree_adj[b].append(a)

_, bfs_order = bfs(tree_adj, 0)
print("BFS：", bfs_order)
print("DFS：", dfs_stack(tree_adj, 0))
```

出力は `BFS： [0, 1, 2, 3, 4, 5, 6]` と `DFS： [0, 1, 3, 4, 2, 5, 6]` です。BFS は、上の段から、横に順に（0、1と2、3と4と5と6）。DFS は、1 の下を、3、4 と、先に行き止まりまで進んでから、2 へ戻ります。

| | BFS（幅優先） | DFS（深さ優先） |
| --- | --- | --- |
| あとで訪ねる頂点の入れ物 | キュー（`deque`）。先に入れたものを、先に出す | スタック（または再帰）。後から入れたものを、先に出す |
| 訪ねる順 | スタートに近い順（歩数の小さい順） | 行けるところまで進んで、戻る |
| 向く問題 | 最短の歩数（辺の数の最小）。近い順に、何かしたいとき | つながっている部分を数える。閉路の判定。順を問わず、行ける頂点を全部回るとき |
| 手間（隣接リスト） | O(V + E) | O(V + E) |

手間が O(V + E) になる理由です。

- 各頂点は、`dist`（または `visited`）に印が付くので、キュー（スタック）に入るのも、取り出されるのも、**1回だけ**（スタックの DFS は、同じ頂点が重複して入ることがありますが、積む回数は、隣の一覧の長さの合計（無向グラフでは辺の数の 2 倍）に 1 を足した数でおさえられます）
- 各頂点について、隣の一覧を、**1回だけ**、端から端まで見る。無向グラフでは、全部の頂点の次数の合計が、辺の数の 2 倍（第16回「グラフの表し方」）

あわせて V + 2E に比例するので、O(V + E) です（計算量の書き方は、第3回「計算量」）。隣接行列で書くと、頂点 1 つの隣を調べるのに、行を全部見る（V 回）ので、全体で O(V²) になります。第16回「グラフの表し方」で見た、隣接リストが向く理由の1つです。

確かめます。頂点 1000 個、辺 3000 本のランダムなグラフ（乱数は固定）で、BFS が、隣を確かめた回数を数えます。グラフの作り方は、第16回「グラフの表し方」と同じです（`combinations(range(n), 2)` は、`n` 個から 2 つを選ぶ組を全部作り、`rng.sample(リスト, m)` は、その中から重ならないように `m` 個を選びます）。

```python
from itertools import combinations

def random_edges(n, m, seed=0):
    """頂点 n 個の、辺が m 本のグラフを、ランダムに作る（辺の重なりなし）"""
    rng = random.Random(seed)
    all_pairs = list(combinations(range(n), 2))
    return rng.sample(all_pairs, m)

n, m = 1000, 3000
random_adj = {v: [] for v in range(n)}
for a, b in random_edges(n, m):
    random_adj[a].append(b)
    random_adj[b].append(a)

reached = {0: 0}
queue = deque([0])
checks = 0                                    # 隣を確かめた回数
while queue:
    v = queue.popleft()
    for w in random_adj[v]:
        checks += 1
        if w not in reached:
            reached[w] = reached[v] + 1
            queue.append(w)

print("頂点の数 V =", n, "／ 辺の数 E =", m)
print("0 から行けた頂点の数：", len(reached))
print("隣を確かめた回数：", checks)
print("最大の歩数：", max(reached.values()))
```

出力は、`頂点の数 V = 1000 ／ 辺の数 E = 3000`、`0 から行けた頂点の数： 997`、`隣を確かめた回数： 6000`、`最大の歩数： 6` です。確かめた回数 6000 は、辺の数 3000 の、ちょうど 2 倍です。無向グラフでは、各辺が、両端の頂点の隣の一覧に 1 回ずつ入っているためです（1000 個のうち 3 個は、辺が 1 本もつながっていなくて、行けませんでした。辺の無い頂点は、隣の一覧が空なので、回数は変わりません）。1000 個の頂点と 3000 本の辺で、6000 回ほどで、全体を調べられています。

最後に、BFS で足りなくなる場面を、書いておきます。BFS が求めるのは、**辺の数**が最小の道です。辺に**重み**（距離、運賃、時間など）があるときは、辺の数が少なくても、重みの合計が小さいとは限りません。たとえば、「1 本で 100 の道」と、「3 本で、合計 6 の道」では、辺の数が少ない前者を BFS は選びますが、重みの合計は後者のほうが小さいです。重み付きのグラフで、重みの合計が最小の道を求める方法は、第18回「最短経路」で扱います。

### やってみよう

`tree_edges` に、`(3, 5)` を足して（`3` と `5` をつなぐ。輪ができます）、`tree_adj` を作るセルから、順に実行し直しましょう。BFS と DFS の順は、どう変わるでしょうか。変わらないほうは、なぜでしょうか。確かめたら、`(3, 5)` を消して、もう一度、順に実行し直します。

## 実例：友だちの友だちは、何人を介してつながるか

「共通の知り合いをたどって、何人を介せば、その人に会えるか」は、BFS が、そのまま答えます。第16回「グラフの表し方」の、友だち関係を使います。8 組の友だち関係で、7 人です。

```python
friend_edges = [("青木", "伊藤"), ("青木", "上田"), ("伊藤", "上田"), ("上田", "江口"),
                ("伊藤", "江口"), ("江口", "加藤"), ("上田", "小野"), ("小野", "木村")]
friends = {}
for a, b in friend_edges:
    friends.setdefault(a, []).append(b)
    friends.setdefault(b, []).append(a)
for name in friends:
    friends[name].sort()

dist, parent = bfs_with_parent(friends, "青木")
for name in friends:
    print(f"青木から {name} まで：{dist[name]} 歩 {path_to(parent, name)}")
```

出力は次のとおりです。

```text
青木から 青木 まで：0 歩 ['青木']
青木から 伊藤 まで：1 歩 ['青木', '伊藤']
青木から 上田 まで：1 歩 ['青木', '上田']
青木から 江口 まで：2 歩 ['青木', '上田', '江口']
青木から 加藤 まで：3 歩 ['青木', '上田', '江口', '加藤']
青木から 小野 まで：2 歩 ['青木', '上田', '小野']
青木から 木村 まで：3 歩 ['青木', '上田', '小野', '木村']
```

青木さんから、加藤さんや木村さんには、3 歩（間に 2 人）です。友だち関係の広がりは、BFS の「輪」で見ると、1 歩目が友だち、2 歩目が友だちの友だち、……です。第16回「グラフの表し方」では、友だちの友だちを、自分で数えて探しました。BFS なら、何歩先でも、同じ書き方で調べられます。

## 例題

### 問1：何駅で行けるか（やさしい）

次のコードは、東京から、各駅まで何駅かを、`dist` に求めます（`bfs` と、駅のグラフは、さきほどと同じです。ここまでのセルを、実行したあとで動かします）。これを書き換えて、**中野から、ちょうど 2 駅で行ける駅**の名前を、名前順に並べて、表示してください。

```python
dist, order = bfs(station_adj, "東京")
print(dist)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。幅優先探索で、スタートから各頂点までの歩数を入れた dict があります。答えは言わずに、歩数がちょうど 2 の頂点だけを取り出すには、dict のどこをどう使えばよいか、ヒントを1つだけください。」

### 問2：斜めもつなぐ（やや易しい）

次のコードは、島の数を、上下左右の 4 方向で数えます。**斜めに接していても、つながっている**ことにして（8 方向）、島の数を求めてください。4 方向と 8 方向で、答えがどう変わるかを、表示してください。

```python
grid2 = [
    "11000",
    "11000",
    "00100",
    "00011",
    "10011",
]
print("4 方向：", count_components(build_grid_graph(grid2, FOUR)))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。マス目の島の数を、上下左右の 4 方向のリスト FOUR を使って数えるコードがあります。答えは言わずに、斜めも含めた 8 方向にするには、そのリストをどう変えればよいか、ヒントを1つだけください。」

### 問3：最短の歩数を返す関数

隣接リスト `adj`（無向グラフ）と、2 つの頂点 `start`、`goal` を受け取り、`start` から `goal` までの**最小の歩数（辺の数）**を返す関数 `shortest_hops(adj, start, goal)` を書いてください。`goal` に行けないときは `-1` を返してください。たとえば、駅のグラフで、`shortest_hops(station_adj, "東京", "中野")` は `2`、辺をたどって行き来できない 2 頂点では `-1` です。

自分で書く問題なので、書き出しの見本を載せます（ここでは実行されない形で載せています）。下の空のセルに写して、続きを書いてください。

```text
def shortest_hops(adj, start, goal):
    dist = {start: 0}
    queue = deque([start])
    # ここに続きを書く：キューから取り出して、隣を調べる。goal が見つかったら、歩数を返す
    return -1
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。幅優先探索で、スタートからゴールまでの最小の歩数を返す関数を書いています。答えは言わずに、ゴールが見つかったときに、いつ return すればよいかを考えるためのヒントを1つだけください。」

### 問4：木かどうか

無向グラフの隣接リスト `adj` を受け取り、そのグラフが**木**（第16回「グラフの表し方」の、つながっていて、閉路がないグラフ）なら `True`、そうでなければ `False` を返す関数 `is_tree(adj)` を書いてください。たとえば、`{0: [1], 1: [0, 2], 2: [1]}` は `True`、輪になっている `{0: [1, 2], 1: [0, 2], 2: [0, 1]}` や、2 つに分かれている `{0: [1], 1: [0], 2: [3], 3: [2]}` は `False` です。この回の関数 `has_cycle` や `count_components` を使ってもかまいません。

自分で書く問題なので、書き出しの見本を載せます（ここでは実行されない形で載せています）。下の空のセルに写して、続きを書いてください。

```text
def is_tree(adj):
    # ここに続きを書く：「つながっている」と「閉路がない」を、それぞれ、どう調べるか
    pass
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。無向グラフが木かどうかを調べる関数を書いています。答えは言わずに、『つながっている』ことと『閉路がない』ことを、これまでに習った探索で、それぞれ確かめる考え方のヒントを1つだけください。」

## この回のポイント

- グラフを回るときは、訪れた印（`visited`、または `dist`）が要る。印が無いと、閉路で、同じ頂点に戻って、終わらなくなる。印があれば、各頂点を 1 回ずつ訪ねる
- BFS（幅優先）は、キュー（`deque`）で、近い頂点から順に訪ねる。スタートから、辺の数が最小の歩数が求まり、親を覚えれば、道も復元できる。DFS（深さ優先）は、再帰かスタックで、行けるところまで進んで戻る。スタックで書くと、訪ねる順が再帰と違うことがあるが、深い再帰の `RecursionError` を避けられる。DFS は、つながっている部分を数える、閉路を調べる、に使う
- どちらも、隣接リストで、手間は O(V + E)。最短の歩数（辺の数）が分かるのは BFS。重み付きのグラフの最短経路は、BFS では足りず、第18回「最短経路」で扱う

## 解答

### 問1の解答

```python
dist, order = bfs(station_adj, "中野")                       # スタートを 中野 に
two_away = sorted(name for name, d in dist.items() if d == 2)  # 歩数がちょうど 2 の駅
print(two_away)
assert two_away == ["東京", "池袋", "渋谷"]
```

`['東京', '池袋', '渋谷']` と出ます。中野から 1 駅で行けるのは新宿だけで、新宿の隣の、東京、池袋、渋谷が、2 駅です。`sorted(...)` は、名前の文字コードの順に並べるので、`東京`、`池袋`、`渋谷` の順になります。`dist.items()` は、`(キー, 値)` の組を、順に取り出します。

### 問2の解答

```python
EIGHT = FOUR + [(-1, -1), (-1, 1), (1, -1), (1, 1)]          # 斜め 4 方向を足す

print("4 方向：", count_components(build_grid_graph(grid2, FOUR)))
print("8 方向：", count_components(build_grid_graph(grid2, EIGHT)))
assert count_components(build_grid_graph(grid2, FOUR)) == 4
assert count_components(build_grid_graph(grid2, EIGHT)) == 2
```

`4 方向： 4`、`8 方向： 2` と出ます。斜めもつなぐと、左上の 4 マスと、中ほどの 1 マスと、右下の 4 マスが、1 つの島につながります（中ほどの 1 マスが、左上の島とも、右下の島とも、斜めに接しているため）。左下の 1 マスは、斜めにも、ほかの陸に接していないので、1 つのままで、あわせて 2 つです。隣と見なす向きを変えるだけで、グラフが変わり、同じ `count_components` で、答えが出ます。

### 問3の解答

```python
def shortest_hops(adj, start, goal):
    dist = {start: 0}
    queue = deque([start])
    while queue:
        v = queue.popleft()
        if v == goal:
            return dist[v]                     # 取り出した頂点が goal なら、その歩数
        for w in adj[v]:
            if w not in dist:
                dist[w] = dist[v] + 1
                queue.append(w)
    return -1                                  # キューが空になっても見つからない

print(shortest_hops(station_adj, "東京", "中野"))
print(shortest_hops({0: [1], 1: [0], 2: []}, 0, 2))
print(shortest_hops(station_adj, "東京", "東京"))
assert shortest_hops(station_adj, "東京", "中野") == 2
assert shortest_hops({0: [1], 1: [0], 2: []}, 0, 2) == -1
assert shortest_hops(station_adj, "東京", "東京") == 0
```

`2`、`-1`、`0` と出ます。BFS は、近い順に取り出すので、`goal` を最初に取り出した時点の `dist` が、最小の歩数です（見つけた時点で、すぐ返してもかまいません）。キューが空になるまで探しても見つからなければ、行けないので `-1` です。スタートとゴールが同じなら、0 歩です。

### 問4の解答

```python
def is_tree(adj):
    if not adj:
        return False                           # 頂点が 1 つも無いものは、木に含めない
    start = next(iter(adj))                    # 最初のキーの頂点を 1 つ選ぶ
    seen = {start}
    stack = [start]
    while stack:
        v = stack.pop()
        for w in adj[v]:
            if w not in seen:
                seen.add(w)
                stack.append(w)
    connected = (len(seen) == len(adj))        # 全部の頂点に行けるか
    num_edges = sum(len(nexts) for nexts in adj.values()) // 2
    return connected and num_edges == len(adj) - 1    # つながっていて、辺が V - 1 本

print(is_tree({0: [1], 1: [0, 2], 2: [1]}))
print(is_tree({0: [1, 2], 1: [0, 2], 2: [0, 1]}))
print(is_tree({0: [1], 1: [0], 2: [3], 3: [2]}))
assert is_tree({0: [1], 1: [0, 2], 2: [1]}) is True
assert is_tree({0: [1, 2], 1: [0, 2], 2: [0, 1]}) is False
assert is_tree({0: [1], 1: [0], 2: [3], 3: [2]}) is False
```

`True`、`False`、`False` と出ます。`next(iter(adj))` は、`dict` の最初のキーを 1 つ取り出す書き方です。「つながっていて、辺がちょうど V − 1 本」なら、閉路は無い、という性質を使いました（つながっている V 個の頂点を結ぶには V − 1 本が最小で、それより 1 本でも多いと、どこかに輪ができます）。別の解き方として、`count_components(adj) == 1`（つながっている）と、`not has_cycle(adj)`（閉路がない）を組み合わせることもできます（`count_components` は、隣接リストなら、何でも数えられます）。

次の回：第18回「最短経路」
