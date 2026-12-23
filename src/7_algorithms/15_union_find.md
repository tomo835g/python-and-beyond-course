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

# 教材7「アルゴリズムとデータ構造」第15回　グループをまとめる（Union-Find）

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/15_union_find.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 「いくつかのものを同じグループにまとめていき、2つが同じグループかを答える」問題が何かが分かり、素朴なやり方（グループの番号を全部書き換える）が遅い理由を説明できる
- Union-Find（各要素が親を指す木で、グループを表すもの）の `find`（根を探す）と `union`（根どうしをつなぐ）を書け、何も工夫しないと一直線の木になって遅いこと、「小さい木を大きい木の下につなぐ」と「経路圧縮」の2つの工夫でほぼ定数の速さになることを、実測で確かめられる
- グループの数・各グループの大きさを求められ、一度まとめたものを分けるのは苦手なことが分かる。島の数を数える問題に使える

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
- 教材7 第7回「再帰」
- 教材7 第10回「配列と連結リスト」
- 教材7 第12回「辞書と集合はなぜ速いか」
- 教材7 第13回「木と二分探索木」

## 何をするものか：グループにまとめていく

次のような場面を考えます。

- 友だちの友だちは、つながっている。「AさんとBさんは友だち」「BさんとCさんは友だち」と分かれば、AさんとCさんは（間接的に）つながっていると言える
- マス目の地図で、陸のマスがつながっているかたまり（島）が、いくつあるかを数える
- 同じメールアドレスや電話番号を使っている、別々のアカウントを、同じ人のものとしてまとめる

どれも、**「いくつかのものを、同じグループにまとめていく」**ことと、**「2つが同じグループかを答える」**ことの繰り返しです。最初は、みんなが1人きりのグループで、「この2つを同じグループにする」という情報が、次々と入ってきます。必要な操作は、次の2つです。

- **union**（ユニオン、合併）：2つの要素のグループを、1つにまとめる
- **find**（ファインド、探す）：ある要素が、どのグループに入っているかを調べる。2つの要素の `find` の答えが同じなら、同じグループ

この2つの操作を速くやるデータ構造を、**Union-Find**（素集合データ構造とも言います）と言います。この回では、まず素朴なやり方を作り、遅いことを確かめてから、速くしていきます。

要素には `0, 1, 2, ..., n - 1` の番号が付いているものとします（名前や座標しかないときは、`dict`（第12回「辞書と集合はなぜ速いか」）で、番号に直します）。

### やってみよう

上の3つの例のそれぞれで、「要素」と「グループ」は何にあたるか、自分の言葉で言ってみましょう（たとえば、島の数の例なら、要素は陸の1マスです）。

## 素朴なやり方：グループの番号を全部書き換える

いちばん思いつきやすいのは、「各要素が、どのグループかを表す番号（ラベル）」を `list`（第10回「配列と連結リスト」）に持っておくやり方です。`label[i]` が、要素 `i` のグループの番号です。最初は、`label[i] = i` です（みんなが1人きり）。

- `find`：`label[x]` を返すだけ。1回で済む（O(1)）
- `union(a, b)`：`a` のグループ全員のラベルを、`b` のラベルに書き換える。誰が `a` のグループかを知るには、`list` を全部見るしかないので、O(n)

```python
import time
import random

class NaiveGroups:
    def __init__(self, n):
        self.label = list(range(n))        # 最初は、みんなが別々のグループ

    def find(self, x):
        return self.label[x]

    def union(self, a, b):
        la, lb = self.label[a], self.label[b]
        if la == lb:
            return                         # もう同じグループ
        for i in range(len(self.label)):   # 全員を見て、a のグループを b のラベルに
            if self.label[i] == la:
                self.label[i] = lb

groups = NaiveGroups(6)
groups.union(0, 1)
groups.union(2, 3)
groups.union(1, 3)
print(groups.label)
print("0 と 2 は同じグループ？", groups.find(0) == groups.find(2))
print("0 と 4 は同じグループ？", groups.find(0) == groups.find(4))
```

`[3, 3, 3, 3, 4, 5]`、`0 と 2 は同じグループ？ True`、`0 と 4 は同じグループ？ False` と出ます。`0, 1, 2, 3` が、ラベル `3` のグループになり、`4` と `5` は1人きりのままです。

動きは正しいのですが、`union` のたびに `list` 全体を見ます。n 個の要素を、n - 1 回の `union` で全部まとめると、見る回数は、およそ n × n で、**O(n²)** です（第3回「計算量」）。要素の数を増やして、時間を測ってみます（時間は、環境や実行のたびに変わります）。

```python
for n in [1000, 2000, 4000]:
    groups = NaiveGroups(n)
    start = time.perf_counter()
    for i in range(n - 1):
        groups.union(i, i + 1)             # 0-1, 1-2, 2-3, ... と、順につなぐ
    elapsed = time.perf_counter() - start
    print(f"n = {n}: {elapsed:.2f} 秒（見た回数はおよそ {n * (n - 1):,} 回）")
```

`{n * (n - 1):,}` の `:,` は、数を3桁ごとにコンマで区切って表示する書き方です。n が 2 倍になると、時間はおよそ 4 倍になります。これは、n² に比例する増え方です。n が数十万、数百万になると、とても待てません。「全員のラベルを書き換える」という作業を、減らしたいところです。

### やってみよう

`for n in [1000, 2000, 4000]:` を `[500, 1000, 2000]` に変えて、時間が約何倍ずつになるかを見ましょう。

## 木で表す：各要素が「親」を指す

発想を変えます。グループの全員に印を付けるのをやめて、**各要素が「親」を1つだけ指す**ことにします。`parent[i]` が、要素 `i` の親の番号です。親をたどっていくと、最後は、**自分が自分の親**になっている要素に着きます。これが**根**で、グループの**代表**です。同じグループの要素は、同じ根にたどり着きます。つまり、グループは、1本の木（第13回「木と二分探索木」。根・親・子・高さの言葉も、そこで見たものです）で表されます。

- `find(x)`：`x` から親をたどって、根を返す
- `union(a, b)`：`a` の根と `b` の根を調べて、**根どうしをつなぐ**（一方の根の親を、もう一方の根にする）。すでに同じ根なら、何もしない

`union` で書き換えるのは、1か所だけです。全員を書き換える必要は、ありません。

```python
def find(parent, x):
    while parent[x] != x:                  # 自分が親になるまで、親をたどる
        x = parent[x]
    return x

def union(parent, a, b):
    root_a = find(parent, a)
    root_b = find(parent, b)
    if root_a != root_b:
        parent[root_a] = root_b            # a の根を、b の根の下につなぐ

parent = list(range(8))                    # 最初は、みんなが自分の親（根）
union(parent, 0, 1)
union(parent, 2, 3)
union(parent, 1, 3)
union(parent, 4, 5)
print(parent)
print("0 と 2：", find(parent, 0) == find(parent, 2))
print("0 と 4：", find(parent, 0) == find(parent, 4))
print("根の一覧：", [i for i in range(8) if parent[i] == i])
```

出力は、`[1, 3, 3, 3, 5, 5, 6, 7]`、`0 と 2： True`、`0 と 4： False`、`根の一覧： [3, 5, 6, 7]` です。順に追ってみましょう。

- `union(0, 1)`：0 の根は 0、1 の根は 1。`parent[0] = 1`
- `union(2, 3)`：`parent[2] = 3`
- `union(1, 3)`：1 の根は 1、3 の根は 3。`parent[1] = 3`。これで、`0 → 1 → 3` と `2 → 3` が、根 `3` の木になる
- `union(4, 5)`：`parent[4] = 5`

根は `3, 5, 6, 7` の4つなので、グループも4つです（`{0, 1, 2, 3}`、`{4, 5}`、`{6}`、`{7}`）。`0` の `find` は、`0 → 1 → 3` と2回たどって、`3` に着きます。

### やってみよう

`union(parent, 1, 3)` の下に `union(parent, 3, 7)` を足して動かし、`parent` と「根の一覧」がどう変わるかを見ましょう。`0` から根まで、何回たどるでしょうか。

## 何も工夫しないと、一直線の木になる

この作り方で、気をつけることがあります。`find` が遅くなるかどうかは、木の**高さ**（根から、いちばん深い要素までの枝の数）で決まります。`find` は、根まで親をたどる回数がかかるからです。

`union` の仕方によっては、木が**一直線**になります。第13回「木と二分探索木」で、二分探索木に小さい順に入れると一直線になり、探すのが O(n) になったのと、同じ形です。さきほどの `union(i, i + 1)` を、`0-1, 1-2, 2-3, ...` の順に呼ぶと、どうなるかを見ます。

```python
def depth(parent, x):
    """x から根まで、親を何回たどるか"""
    count = 0
    while parent[x] != x:
        x = parent[x]
        count += 1
    return count

for n in [1000, 2000, 4000]:
    parent = list(range(n))
    for i in range(n - 1):
        union(parent, i, i + 1)            # 0-1, 1-2, 2-3, ... と、順につなぐ
    print(f"n = {n}: 要素 0 から根まで {depth(parent, 0)} 回")
```

関数の最初の行の `"""..."""`（3つの引用符で囲んだ文字列）は、その関数が何をするかのメモで、動きには関係しません。

`999`、`1999`、`3999` と出ます。`n - 1` 回です。`parent[0] = 1`、`parent[1] = 2`、...と、**一直線の木**になったからです。この木で `find(0)` をすると O(n) かかります。素朴なやり方の `find` は O(1) でしたから、この点では、かえって悪くなっています。

このままでは、`union` は速くなっても、`find` が遅くなってしまいます。木の高さを、小さく保つ工夫が要ります。次の節から、2つの工夫を見ます。

### やってみよう

`union(parent, i, i + 1)` を `union(parent, i + 1, i)`（つなぐ向きを逆にしたもの）に変えて、要素 0 から根までの回数がどうなるかを見ましょう。次に、`depth(parent, n - 1)` も見てみましょう。

## 工夫1：小さい木を、大きい木の下につなぐ

2つの木をつなぐとき、**どちらを下にするか**で、高さが変わります。大きい木の根の下に、小さい木をつなげば、小さい木の要素の深さは 1 だけ増えますが、大きい木の要素の深さは変わりません。小さいほうの要素が少ないので、深くなる要素の数も少なくて済みます。

そこで、各根に、**その木の大きさ（要素の数）**を持たせておき、`union` では、**大きさが小さいほうの根を、大きいほうの根の下につなぐ**ことにします（「大きさによる併合」と呼びます。大きさの代わりに、木の高さを使う方法もあります）。

```python
def union_by_size(parent, size, a, b):
    root_a = find(parent, a)
    root_b = find(parent, b)
    if root_a == root_b:
        return
    if size[root_a] > size[root_b]:
        root_a, root_b = root_b, root_a    # root_a が小さいほうになるように入れ替える
    parent[root_a] = root_b                # 小さいほうを、大きいほうの下に
    size[root_b] += size[root_a]

def max_depth(parent):
    return max(depth(parent, x) for x in range(len(parent)))

n = 1000
parent = list(range(n))
size = [1] * n
for i in range(n - 1):
    union_by_size(parent, size, i, i + 1)
print("順につないだとき、いちばん深い要素：", max_depth(parent))
```

さきほど一直線になった順（0-1, 1-2, ...）でつないでも、いちばん深い要素は `1` です。大きなグループの根に、1人きりの `i + 1` が、いつも下に付くからです。

ただし、これは都合のよい順番でした。木が深くなりやすいのは、**同じ大きさの木どうしをつなぐ**ときです。1人ずつのペアを作り、ペアどうし、4人どうし...と、同じ大きさのものを次々につないでみます。

```python
n = 1024
parent = list(range(n))
size = [1] * n
step = 1
while step < n:
    for start in range(0, n, 2 * step):    # 大きさ step の木を、2つずつつなぐ
        union_by_size(parent, size, start, start + step)
    step *= 2
print("同じ大きさどうしをつないだとき、いちばん深い要素：", max_depth(parent))
```

`10` と出ます。`1024 = 2¹⁰` なので、`log₂ 1024 = 10` と同じです。実は、**大きさによる併合をすると、木の高さは、いつも `log₂ n` 以下**です。理由は、こうです。ある要素の深さが 1 増えるのは、その要素のいる木が、「大きさが自分以上の木」の下につけられるときだけです。つないだ後の木の大きさは、元の大きさの **2 倍以上**になります。木の大きさは、n を超えられないので、深さが増えるのは、多くても `log₂ n` 回です（これは、第3回「計算量」で見た「半分にしていく回数」と、同じ仲間の話です）。

つまり、`find` は **O(log n)** です。n が 100 万でも、たどる回数は、20 回以下です。

### やってみよう

`n = 1024` を `n = 1000` に変えて動かすと、`start + step` が範囲外になって、エラーになります。`union_by_size(...)` の行を `if start + step < n:` の下に入れて直してから、いちばん深い要素がいくつになるかを見ましょう。`log₂ 1000` は約 9.97 です。

## 工夫2：経路圧縮

もう1つの工夫は、`find` のついでに、木を直してしまうことです。`find(x)` で、`x` から根までたどった道の途中の要素は、みんな同じ根の下にいます。それなら、**道の途中の要素の親を、根に直接つなぎ直して**おけばよいのです。次に同じ要素を `find` するときは、1回で根に着きます。これを**経路圧縮**（けいろあっしゅく）と言います。

根を見つけたあとで、もう一度 `x` から道をたどり、途中の要素の親を、根に書き換えます（繰り返しで書く）。

```python
def find_compress(parent, x):
    root = x
    while parent[root] != root:            # まず、根を探す
        root = parent[root]
    while parent[x] != root:               # もう一度たどって、根に直接つなぎ直す
        next_x = parent[x]
        parent[x] = root
        x = next_x
    return root

# 一直線の木（0 → 1 → 2 → ... → 7）を、手で作って試す
parent = [1, 2, 3, 4, 5, 6, 7, 7]
print("前：", parent)
find_compress(parent, 0)
print("後：", parent)
```

出力は、`前： [1, 2, 3, 4, 5, 6, 7, 7]` と `後： [7, 7, 7, 7, 7, 7, 7, 7]` です。`0` から根 `7` までの道の途中にいた要素が、みんな、根に直接つながりました。

同じことは、**再帰**（第7回「再帰」）でも書けます。「親の `find` の結果を、自分の親にする」と考えます。

```python
def find_recursive(parent, x):
    if parent[x] != x:
        parent[x] = find_recursive(parent, parent[x])   # 親の根を求めて、直接つなぐ
    return parent[x]

parent = [1, 2, 3, 4, 5, 6, 7, 7]
find_recursive(parent, 0)
print(parent)
```

結果は、同じです（`[7, 7, 7, 7, 7, 7, 7, 7]`）。短くて読みやすい反面、**木が深いと、再帰が深くなりすぎる**ことに気をつけます。第7回「再帰」で見たように、再帰の深さには上限（Colab では約 1000）があります。一直線の木で、試してみます。

```python tags=["raises-exception"]
n = 5000
parent = list(range(1, n)) + [n - 1]      # 0 → 1 → 2 → ... → 4999（一直線）
find_recursive(parent, 0)
```

`RecursionError: maximum recursion depth exceeded`（再帰の深さが上限を超えた）で止まります。さきほどの工夫1（小さいほうを下に）をしておけば、高さは `log₂ n` 以下なので、再帰でも、まず問題は起きません。ただ、経路圧縮だけ使うときや、安全に書きたいときは、**繰り返しで書く**のが無難です。この回では、繰り返しの版を使います。

### やってみよう

`find_compress(parent, 0)` を `find_compress(parent, 3)` に変えて、結果の `parent` がどう変わるかを見ましょう。`0, 1, 2` は、変わるでしょうか。

## 2つの工夫を比べる

どれくらい効くかを、数で確かめます。工夫のあり・なしを選べる `UF` クラスを作り、`find` で**親をたどった回数**を数えます。

```python
class UF:
    def __init__(self, n, by_size=True, compress=True):
        self.parent = list(range(n))
        self.size = [1] * n
        self.by_size = by_size             # 工夫1を使うか
        self.compress = compress           # 工夫2を使うか
        self.steps = 0                     # 親をたどった回数の合計

    def find(self, x):
        root = x
        while self.parent[root] != root:
            root = self.parent[root]
            self.steps += 1
        if self.compress:
            while self.parent[x] != root:
                next_x = self.parent[x]
                self.parent[x] = root
                x = next_x
        return root

    def union(self, a, b):
        root_a, root_b = self.find(a), self.find(b)
        if root_a == root_b:
            return
        if self.by_size and self.size[root_a] > self.size[root_b]:
            root_a, root_b = root_b, root_a
        self.parent[root_a] = root_b
        self.size[root_b] += self.size[root_a]

settings = [("工夫なし", False, False), ("工夫1だけ", True, False),
            ("工夫2だけ", False, True), ("両方", True, True)]
```

まず、ランダムな組を `union` していく場合です（乱数は固定します）。n 個の要素に、n 回の `union` をして、その中の `find` で親をたどった回数の合計を見ます。`{uf.steps:>9,}` は、9文字の幅に右寄せし、3桁ごとにコンマで区切る書き方です。

```python
n = 20000
print("ランダムな組を n 回つなぐ（n = 20000）")
for name, by_size, compress in settings:
    rng = random.Random(0)
    uf = UF(n, by_size, compress)
    start = time.perf_counter()
    for _ in range(n):
        uf.union(rng.randrange(n), rng.randrange(n))
    elapsed = time.perf_counter() - start
    print(f"{name}：たどった回数の合計 {uf.steps:>9,}（時間 {elapsed:.3f} 秒）")
```

もう1つ、さきほどの「順につなぐ」で木を作ってから（工夫なしなら一直線の木になります）、ランダムな要素を n 回 `find` します。`" ／ ".join(row)` は、`row` の中の文字列を、` ／ ` をはさんで1つにつなげる書き方です。

```python
print("順につないだあと、ランダムな要素を n 回 find")
for n in [1000, 2000, 4000]:
    row = []
    for name, by_size, compress in settings:
        uf = UF(n, by_size, compress)
        for i in range(n - 1):
            uf.union(i, i + 1)
        uf.steps = 0                       # つなぐときの回数は数えず、find の分だけ数える
        rng = random.Random(0)
        for _ in range(n):
            uf.find(rng.randrange(n))
        row.append(f"{name} {uf.steps:,}")
    print(f"n = {n}：", " ／ ".join(row))
```

出力を読みます（この実行では、ランダムな組で、「工夫なし」が約 877 万回、「工夫1だけ」が約 3.4 万回、「工夫2だけ」が約 6.7 万回、「両方」が約 2.7 万回でした。乱数を変えれば、数は少し変わります）。

- 「工夫なし」は、たどる回数が桁違いに多い。一直線の木のとき、n が 2 倍になると、`find` n 回分の回数はおよそ 4 倍になる（O(n²)）
- 「工夫1だけ」「工夫2だけ」は、どちらも、大きく減る。順につなぐ場合、「工夫1だけ」は、つないだ時点で1段だけの木になっている。「工夫2だけ」は、つないだ時点では一直線の木だが、最初の `find` が道の途中をまとめて根につなぎ直すので、そのあとの `find` は短く済む
- 「両方」は、ランダムな組でも、最も回数が少ない

注意：この比べ方は、ある決まった使い方での結果です。「工夫2だけ」でも、全体の手間は、1回あたり平均して O(log n) 以内に収まることが知られています。「工夫1だけ」の最悪は O(log n) です。**両方そろえる**と、1回あたりの手間を、たくさんの操作で平均すると（ならすと）、**逆アッカーマン関数**（ぎゃくアッカーマンかんすう）という、とてもゆっくり増える関数 α(n) に比例する程度に収まる（O(α(n))）ことが、証明されています。平均の話なので、1回だけを見ると、O(log n) かかることもあります。α(n) は、宇宙にある原子の数くらいの n でも、4 以下です。そのため、実際には「**ほぼ定数**」と言ってよい速さです（厳密には、定数ではありません）。名前だけ覚えておけば十分で、証明は、この教材では扱いません。

### やってみよう

`n = 20000` を `n = 40000` に変えて、「工夫なし」と「両方」で、たどった回数が何倍になるかを見ましょう。

## 使いやすい形にまとめる：グループの数と、大きさ

2つの工夫を入れた `UnionFind` を、使いやすい形にまとめます。数えるための `steps` は外し、次の機能を足します。

- `count`：グループの数。最初は n で、`union` で本当に合併したときだけ、1 減らす
- `group_size(x)`：`x` のいるグループの大きさ。根が `size` を持っているので、`find` して、読むだけ
- `groups()`：グループごとの、要素の一覧（`dict`）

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

    def same(self, a, b):
        return self.find(a) == self.find(b)

    def group_size(self, x):
        return self.size[self.find(x)]

    def groups(self):
        result = {}
        for x in range(len(self.parent)):
            result.setdefault(self.find(x), []).append(x)
        return result

uf = UnionFind(10)
for a, b in [(0, 1), (2, 3), (1, 3), (4, 5), (6, 7), (7, 8), (5, 8)]:
    uf.union(a, b)
print("グループの数：", uf.count)
print("0 と 6 は同じ？", uf.same(0, 6))
print("0 と 3 は同じ？", uf.same(0, 3))
print("4 のいるグループの大きさ：", uf.group_size(4))
print("グループの一覧：", list(uf.groups().values()))
```

出力は、`グループの数： 3`、`0 と 6 は同じ？ False`、`0 と 3 は同じ？ True`、`4 のいるグループの大きさ： 5`、`グループの一覧： [[0, 1, 2, 3], [4, 5, 6, 7, 8], [9]]` です。

- `(4, 5)`、`(6, 7)`、`(7, 8)`、`(5, 8)` で、`{4, 5, 6, 7, 8}` の5つが1つになった。最後の `(5, 8)` は、`{4, 5}` と `{6, 7, 8}` という別々のグループをつないでいる。7組とも本当に合併したので、グループの数は 10 - 7 = 3 になる。もし続けて `(4, 8)` のような、すでに同じグループの組を渡すと、`union` は `False` を返して、`count` は変わらない
- `groups()` の `result.setdefault(根, [])` は、`dict` にその根のキーがまだ無ければ空の `list` を入れてから、そのキーの `list` を返す書き方。続く `.append(x)` で、その `list` に `x` を足している
- 一覧の並びは、`find` の結果（根）の順ではなく、要素の番号の順（0 から）に、最初に出てきたグループから並ぶ（`dict` は、キーを入れた順を覚えているため）

`count` は、`union` が `True` のときだけ減るので、「n から、本当に合併した回数を引いたもの」と、いつも等しくなります。

### やってみよう

`for a, b in [...]` の組に `(3, 9)` を足して、グループの数と、一覧がどう変わるかを見ましょう。`0` のいるグループの大きさは、いくつになるでしょうか。

## 苦手なこと：まとめたものを、分ける

Union-Find は、「まとめる」ことと「同じグループか調べる」ことが速い代わりに、**一度まとめたものを、分けるのが苦手**です。分けるには、その要素の下にぶら下がっている要素の親も、付け替える必要があります。しかも、経路圧縮で、木の形は、どんどん変わっています。さらに、`size` と `count` も直さなければなりません。

```python
uf = UnionFind(4)
uf.union(0, 1)
uf.union(1, 2)
print("親：", uf.parent)
print("大きさ：", uf.size)
```

`親： [1, 1, 1, 3]`、`大きさ： [1, 3, 1, 1]` と出ます。1 が根で、0 と 2 が、その下にいます。ここから「1 を、グループから抜く」ことを考えます。根を抜くと、1 の下にいる 0 と 2 の親を直す必要がありますが、`parent` は「子から親」の向きしか覚えていないので、1 を親にしている要素がどれかは、`parent` を全部調べないと分かりません。つまり、結局は、全体を見ることになります。

必要になったら、次のように考えます。

- 「分ける」ことが、あまり起こらないなら、分けるたびに、Union-Find を**最初から作り直す**
- 「あとから分ける」ことが分かっているなら、時間を**逆にたどって**、「分ける」を「まとめる」に読み替えられないかを考える（この回では扱いません）
- 分けることが多いなら、そもそも、別のデータ構造を考える（グラフ（第16回「グラフの表し方」）として持ち、その都度、調べ直す方法もあります）

### やってみよう

上のセルの `uf.union(1, 2)` の下に `uf.union(2, 3)` を足して、`親` と `大きさ` がどうなるかを見ましょう。「どの要素が根か」は、見つけられるでしょうか。

## 使い道：島の数を数える

マス目の地図で、陸のマス（`1`）が、上下左右につながっているかたまりを**島**と言います。島がいくつあるかを、Union-Find で数えます。

- マス `(r, c)`（`r` 行、`c` 列）に、番号 `r * (列の数) + c` を付ける
- 陸のマスについて、**右**と**下**のマスが陸なら、`union` する（左と上は、そちらのマスから見たときに、数えられている）
- 陸のマスの根を集めて、何種類あるかを数える（水のマスは、1人きりのまま、数えない）

```python
grid = [
    "11000",
    "11000",
    "00100",
    "00011",
    "10011",
]

def count_islands(grid):
    rows, cols = len(grid), len(grid[0])
    uf = UnionFind(rows * cols)
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] != "1":
                continue                   # 水のマスは、飛ばす
            if c + 1 < cols and grid[r][c + 1] == "1":
                uf.union(r * cols + c, r * cols + c + 1)       # 右が陸
            if r + 1 < rows and grid[r + 1][c] == "1":
                uf.union(r * cols + c, (r + 1) * cols + c)     # 下が陸
    roots = {uf.find(r * cols + c)
             for r in range(rows) for c in range(cols) if grid[r][c] == "1"}
    return len(roots)

print("島の数：", count_islands(grid))
```

最後の `roots = {...}` は、`for` で取り出した値を集めて `set`（集合）を作る書き方です（`[... for ...]` のリスト内包表記の、集合版です）。同じ根は1つにまとまるので、`len(roots)` が島の数になります。

`島の数： 4` と出ます。左上の4マス（2 行 × 2 列）、中ほどの1マス、右下の4マス、左下の1マスの、4つです（斜めは、つながっているとは数えていません。中ほどの1マスは、左上の島とも右下の島とも斜めに接していますが、別の島です）。

もっと大きな地図でも試します。乱数で、陸と水を決めた、300 行 × 300 列の地図です（陸の割合は 4 割、乱数は固定）。

```python
rng = random.Random(0)
big = ["".join("1" if rng.random() < 0.4 else "0" for _ in range(300)) for _ in range(300)]

start = time.perf_counter()
print("島の数：", count_islands(big))
print(f"時間：{time.perf_counter() - start:.2f} 秒（環境で変わります）")
```

9万マスの地図でも、時間は、1 秒かかりません。島の数は `9594` と出ます（陸が 4 割だと、小さな島がたくさんできます）。

### やってみよう

`grid` の中の `"10011"`（最後の行）を `"11011"` に変えて、島の数がどう変わるかを見ましょう（左下の陸が、上の行とつながるか、右下の島とつながるかを考えながら）。

## この先で使う場面：Kruskal 法（予告）

Union-Find は、第19回「最小全域木（全部を安くつなぐ）」の Kruskal（クラスカル）法でも使います。いくつかの地点と、地点どうしを結ぶ線（**辺**。第16回「グラフの表し方」で習います）があるとき、全部の地点がつながるように、長さの合計がいちばん短くなる辺を選ぶ方法です。「辺を、短い順に見ていき、両端がまだ別のグループなら採用して、`union` する。すでに同じグループなら、その辺を足すと、ぐるっと回って元に戻る道（**輪**）ができるので、採用しない」という手順です。「同じグループか」の判定が、この回の `same`（`find` 2回）にあたります。作り方は、その回で扱います。

## 実例：同じ人の、別のアカウントをまとめる

最後に、実際に使う場面を1つ見ます。ウェブサービスのアカウントが、8つあります。それぞれ、メールアドレスと、電話番号が登録されています。**メールアドレスか電話番号のどちらかが同じ**アカウントは、同じ人のものだと考えて、まとめます。

```python
accounts = [
    ("a0", "tanaka@example.com", "090-1111"),
    ("a1", "sato@example.com",   "090-2222"),
    ("a2", "tanaka2@example.com", "090-1111"),   # a0 と電話が同じ
    ("a3", "suzuki@example.com", "090-3333"),
    ("a4", "sato@example.com",   "090-4444"),    # a1 とメールが同じ
    ("a5", "tanaka2@example.com", "090-5555"),   # a2 とメールが同じ
    ("a6", "ito@example.com",    "090-6666"),
    ("a7", "ito2@example.com",   "090-4444"),    # a4 と電話が同じ
]

uf = UnionFind(len(accounts))
owner = {}                                       # メールや電話番号 → 最初に見つけたアカウントの番号
for i, (name, email, phone) in enumerate(accounts):
    for key in (email, phone):
        if key in owner:
            uf.union(i, owner[key])              # 同じ連絡先を使うアカウントを、同じグループに
        else:
            owner[key] = i

print("人の数（グループの数）：", uf.count)
for members in uf.groups().values():
    print([accounts[i][0] for i in members])
```

`人の数（グループの数）： 4`、そのあとに `['a0', 'a2', 'a5']`、`['a1', 'a4', 'a7']`、`['a3']`、`['a6']` と出ます。`a0` と `a2` は電話番号、`a2` と `a5` はメールアドレスで、つながっています。`a0` と `a5` は、直接は同じものを持っていませんが、**友だちの友だち**と同じで、間接的につながるので、同じグループにまとまります。

連絡先の数が増えて、アカウントが何百万にもなっても、2つの工夫を入れた Union-Find なら、1つの連絡先あたりの手間が、平均して、ほぼ一定で済みます。

## 例題

### 問1（コードを少し変える）

次のセルは、`UnionFind` に組を入れて、**グループの数**を表示します。これを、**いちばん大きいグループの大きさ**を表示するように、書き換えましょう（`group_size` か、`groups()` を使います）。

```python
uf = UnionFind(8)
for a, b in [(0, 1), (1, 2), (2, 3), (4, 5), (6, 7)]:
    uf.union(a, b)
print(uf.count)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。Union-Find で、いちばん大きいグループの大きさを求めたいです。答えは言わずに、各要素の group_size を使って、最大を求めるやり方のヒントを1つだけください。」

### 問2（コードを少し変える）

次のセルは、一直線の木（0 → 1 → ... → 15）で、`find_counted` を 4 回呼んで、親をたどった回数を表示します。経路圧縮をしていないので、毎回同じ回数かかります。ループの中に**1行**足して、2回目以降は、回数が減っていくようにしましょう。足すのは、「いま見ている `x` の親を、**親の親**に付け替える」行です（たどる道の長さが、1回ごとにおよそ半分になるので、「経路半減」と呼びます）。

```python
def find_counted(parent, x):
    steps = 0
    while parent[x] != x:
        x = parent[x]
        steps += 1
    return x, steps

parent = list(range(1, 16)) + [15]
for _ in range(4):
    root, steps = find_counted(parent, 0)
    print(steps)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。Union-Find の find で、根まで親をたどるループの中に1行足して、通った要素の親を親の親に付け替えたいです。答えは言わずに、parent[x] をどう書き換えるかのヒントを1つだけください。」

### 問3（自分で書く）

要素の数 `n` と、`union` する組の `list` を受け取り、**1組つなぐたびの、グループの数**を `list` で返す関数 `counts_after_each(n, pairs)` を書いてください。`n = 5`、`pairs = [(0, 1), (1, 2), (0, 2), (3, 4)]` のとき、`[4, 3, 3, 2]` になるはずです（3組目は、すでに同じグループなので、数は変わりません）。

次のような形で書き始めます（これは実行しない見本です。下の空のセルに写してから、続きを書いてください）。

```text
def counts_after_each(n, pairs):
    uf = UnionFind(n)
    result = []
    # ここに書いてみよう：組を1つずつ union して、そのたびの uf.count を result に足す
    return result

print(counts_after_each(5, [(0, 1), (1, 2), (0, 2), (3, 4)]))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。Union-Find で、組を1つ union するたびのグループの数を記録したいです。答えは言わずに、どの値をリストに記録すればよいかのヒントを1つだけください。」

### 問4（自分で書く）

要素の数 `n` と、辺（つながる組）の `list` を受け取り、**はじめて、輪ができる辺**の番号（0 から数える）を返す関数 `first_cycle_edge(n, edges)` を書いてください。「輪ができる」とは、その辺の両端が、すでに同じグループになっていることです。そのような辺が無ければ `-1` を返します。`n = 6`、`edges = [(0, 1), (1, 2), (3, 4), (2, 0), (4, 5)]` のとき `3` になり、`edges = [(0, 1), (1, 2), (3, 4)]` のときは `-1` になるはずです（Kruskal 法で、辺を採用するかどうかを決めるときの考え方です）。

次のような形で書き始めます（これは実行しない見本です。下の空のセルに写してから、続きを書いてください）。

```text
def first_cycle_edge(n, edges):
    uf = UnionFind(n)
    # ここに書いてみよう：辺を番号つきで順に見て、両端が同じグループなら、その番号を返す
    return -1

print(first_cycle_edge(6, [(0, 1), (1, 2), (3, 4), (2, 0), (4, 5)]))
print(first_cycle_edge(6, [(0, 1), (1, 2), (3, 4)]))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。Union-Find で、辺を順に見ていって、最初に両端がすでに同じグループになっている辺を見つけたいです。答えは言わずに、union の戻り値や same をどう使えばよいかのヒントを1つだけください。」

## この回のポイント

- Union-Find は、「同じグループにまとめる（`union`）」と「同じグループか調べる（`find`）」を繰り返すためのデータ構造。素朴に、ラベルを全部書き換えると、`union` が O(n) で、n 回で O(n²) になる
- 各要素が親を指す木で表し、根がグループの代表とする。`find` は根までたどり、`union` は根どうしをつなぐ。何も工夫しないと一直線の木になり、`find` が O(n) になる（第13回「木と二分探索木」と同じ偏り）。「小さい木を大きい木の下に」で、高さが `log₂ n` 以下（`find` は O(log n)）。さらに経路圧縮（`find` の途中の要素を、根に直接つなぎ直す）を足すと、1回あたり、平均して、ほぼ定数（逆アッカーマン関数）になる。再帰で書くと深すぎてエラーになることがあるので、繰り返しで書くのが無難
- グループの数（`union` が成功したときだけ 1 減らす）や、グループの大きさ（根に持たせる）が、すぐ分かる。一度まとめたものを分けるのは苦手。島の数を数える、同じ人のアカウントをまとめる、第19回「最小全域木（全部を安くつなぐ）」の Kruskal 法、などに使う

## 解答

### 問1の解答

```python
uf = UnionFind(8)
for a, b in [(0, 1), (1, 2), (2, 3), (4, 5), (6, 7)]:
    uf.union(a, b)
largest = max(uf.group_size(x) for x in range(8))
print(largest)
assert largest == 4
```

`4` と出ます（`{0, 1, 2, 3}` が最大です）。`print(uf.count)` は、グループの数（この組なら 3）でした。`max(len(members) for members in uf.groups().values())` でも、同じ値が得られます。

### 問2の解答

```python
def find_counted(parent, x):
    steps = 0
    while parent[x] != x:
        parent[x] = parent[parent[x]]      # 親を、親の親に付け替える（経路半減）
        x = parent[x]
        steps += 1
    return x, steps

parent = list(range(1, 16)) + [15]
steps_list = []
for _ in range(4):
    root, steps = find_counted(parent, 0)
    steps_list.append(steps)
    print(steps)
assert steps_list[0] > steps_list[-1]
```

`8`、`4`、`2`、`1` と出ます（足す前は、`15` が 4 回）。1回の `find` で、たどる要素の親を、1つ飛ばしに付け替えるので、道の長さが、およそ半分になります。経路圧縮は、道の全部を根に直接つなぎますが、この「半減」は、1行で済み、再帰も要らないので、よく使われます。2つの工夫を合わせたときの速さも、同じ（逆アッカーマン関数）です。

### 問3の解答

```python
def counts_after_each(n, pairs):
    uf = UnionFind(n)
    result = []
    for a, b in pairs:
        uf.union(a, b)
        result.append(uf.count)            # つなぐたびに、グループの数を記録
    return result

print(counts_after_each(5, [(0, 1), (1, 2), (0, 2), (3, 4)]))
assert counts_after_each(5, [(0, 1), (1, 2), (0, 2), (3, 4)]) == [4, 3, 3, 2]
assert counts_after_each(3, []) == []
```

`[4, 3, 3, 2]` と出ます。3組目の `(0, 2)` は、すでに同じグループ（0, 1, 2）なので、`union` が `False` を返して、`count` は変わりません。

### 問4の解答

```python
def first_cycle_edge(n, edges):
    uf = UnionFind(n)
    for i, (a, b) in enumerate(edges):
        if not uf.union(a, b):             # すでに同じグループなら、輪ができる
            return i
    return -1

print(first_cycle_edge(6, [(0, 1), (1, 2), (3, 4), (2, 0), (4, 5)]))
print(first_cycle_edge(6, [(0, 1), (1, 2), (3, 4)]))
assert first_cycle_edge(6, [(0, 1), (1, 2), (3, 4), (2, 0), (4, 5)]) == 3
assert first_cycle_edge(6, [(0, 1), (1, 2), (3, 4)]) == -1
```

`3` と `-1` が出ます。`(2, 0)` を見た時点で、0 と 2 は、`(0, 1)`、`(1, 2)` で、すでにつながっているので、この辺を足すと輪（0 - 1 - 2 - 0）ができます。`union` の戻り値（合併したか）を使うと、`same` を別に呼ばずに済みます。Kruskal 法も、同じ形で「採用するか」を決めます（第19回「最小全域木（全部を安くつなぐ）」）。

次の回：第16回「グラフの表し方」
