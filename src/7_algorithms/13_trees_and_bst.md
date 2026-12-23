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

# 教材7「アルゴリズムとデータ構造」第13回　木と二分探索木

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/7_algorithms/13_trees_and_bst.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 木（根・枝・葉・親子・深さ・高さ）の言葉が分かり、二分木を `Node` クラスで作って、行きがけ・通りがけ・帰りがけ（再帰）と、幅優先（キュー）でなぞれる
- 二分探索木に、探す・入れる・最小と最大を見つける・消す操作を書け、通りがけ順に小さい順で出てくることが分かる
- 入れる順で木の形が変わり、高さが速さを決めること（ランダムな順ならおよそ log n に比例、小さい順に入れると一直線で O(n)）を、実測で確かめられる。平衡二分探索木の考え方と、並べた `list` と `bisect`、`dict`・`set` との使い分けが分かる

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
- 教材7 第5回「二分探索」
- 教材7 第7回「再帰」
- 教材7 第10回「配列と連結リスト」
- 教材7 第11回「スタックとキュー」
- 教材7 第12回「辞書と集合はなぜ速いか」

## 木とは

第10回「配列と連結リスト」の連結リストは、ノードが「次」を1つだけ指す、一列の並びでした。ノードが**複数の「次」を持てる**ようにすると、枝分かれした形になります。これが**木**です。身近な例は、次のようなものです。

- パソコンのフォルダ（フォルダの中にフォルダがあり、その中にまたフォルダがある）
- 家系図（親から子へ、枝分かれしていく）
- トーナメント表（試合ごとに、2つの枝がひとつにまとまる）

木の言葉を、先に決めておきます。

| 言葉 | 意味 |
| --- | --- |
| 根（ルート） | いちばん上のノード。親がいない。木に1つだけ |
| 親・子 | 1つ上のノードが親、1つ下のノードが子 |
| 葉（リーフ） | 子がいないノード |
| 深さ | 根から、そのノードまでの枝の数（根の深さは 0） |
| 高さ | いちばん深い葉の深さ（ノードが1つだけの木の高さは 0） |

高さは、「ノードの数」で数える本もあります。数え方の約束は本によって違うので、この教材では上の表の「枝の数」で数えます。

フォルダの入れ子を、`dict` の入れ子で作って、再帰（第7回「再帰」）で表示してみます。「フォルダの中身を表示する」には「その中のフォルダの中身を表示する」を呼ぶ、という再帰の形になっています。

```python
folders = {
    "授業": {"数学": {}, "英語": {"宿題": {}}},
    "写真": {"旅行": {}},
}

def show_folders(tree, depth=0):
    for name, children in tree.items():
        print("    " * depth + name)          # 深さの分だけ字下げする
        show_folders(children, depth + 1)    # 子のフォルダを、深さを1つ増やして表示する

show_folders(folders)
```

`授業`、`数学`、`英語`、`宿題`、`写真`、`旅行` の順に、字下げ付きで出ます。字下げの数が、そのフォルダの深さです。この木では、「授業」と「写真」は深さ 0 で、「宿題」は深さ 2 です（いちばん上のフォルダが2つあるので、正確には、根が1つの木が2本並んだ形です）。この回では、このうち、子がたかだか2つの木（**二分木**。「二分」は2つに分けるの意味）を中心に扱います。

### やってみよう

`folders` に、`"写真": {"旅行": {}}` の「旅行」の中の `{}` を `{"2026": {}}` に変えて、もう一度表示しましょう。「2026」の深さはいくつになるでしょうか。

## 二分木を Node クラスで作る

二分木のノードは、データと、**左の子**と**右の子**を持ちます。第10回「配列と連結リスト」の連結リストの `Node` に、「次」が1つ、ではなく、「左」と「右」の2つを持たせた形です。`Node` クラスの書き方は、第10回で説明したとおりです（クラスは、教材1 第2部 第5回「クラス」で習います）。子がいないところは `None` にします。

次の木を作ります。

```text
        1
      /   \
     2     3
    / \     \
   4   5     6
```

```python
class Node:
    def __init__(self, value, left=None, right=None):
        self.value = value      # 入れるデータ
        self.left = left        # 左の子（無ければ None）
        self.right = right      # 右の子（無ければ None）

tree = Node(1,
            Node(2, Node(4), Node(5)),
            Node(3, None, Node(6)))

print(tree.value, tree.left.value, tree.right.value)
print(tree.left.left.value)
```

根の値は `1`、左の子は `2`、右の子は `3` です。`tree.left.left` は、左の子の、左の子で、`4` です。

## なぞり方：行きがけ・通りがけ・帰りがけ

木のノードを、全部1回ずつ訪ねることを「**なぞる**」（走査）と言います。再帰で書くと短くなります。各ノードで、「自分を出す」「左の木をなぞる」「右の木をなぞる」の3つをするのですが、**自分を出すタイミング**で、3通りの順番になります。

- **行きがけ順**（preorder）：自分、左、右
- **通りがけ順**（inorder）：左、自分、右
- **帰りがけ順**（postorder）：左、右、自分

```python
def preorder(node, out):
    if node is None:                # 基本の場合：空の木は何もしない
        return
    out.append(node.value)          # 自分
    preorder(node.left, out)        # 左
    preorder(node.right, out)       # 右

def inorder(node, out):
    if node is None:
        return
    inorder(node.left, out)
    out.append(node.value)
    inorder(node.right, out)

def postorder(node, out):
    if node is None:
        return
    postorder(node.left, out)
    postorder(node.right, out)
    out.append(node.value)

for func in [preorder, inorder, postorder]:
    result = []
    func(tree, result)
    print(func.__name__, result)
```

`preorder [1, 2, 4, 5, 3, 6]`、`inorder [4, 2, 5, 1, 3, 6]`、`postorder [4, 5, 2, 6, 3, 1]` と出ます。`func.__name__` は、関数の名前（`"preorder"` など）を表す書き方で、どの関数の結果かを表示するために使っています。

3つの関数は、`out.append(node.value)` の行の場所だけが違います。第7回「再帰」で見たとおり、基本の場合（`None` のとき）を先に書くので、止まらなくなる心配はありません。

行きがけ順は「親が子より先」に出るので、木のコピーを作るときなどに向きます。帰りがけ順は「子が親より先」に出るので、子の結果がそろってから親を計算する場合（フォルダの合計サイズ、木の高さなど）に向きます。通りがけ順の使い道は、次の「二分探索木」で出てきます。

帰りがけ順の形を使うと、木の高さが書けます。ノードの高さは、「左の木の高さと右の木の高さの大きいほう + 1」です。空の木は -1 とすると、葉（子がいない）の高さがちょうど 0 になります。

```python
def height(node):
    if node is None:
        return -1                   # 空の木は -1（葉の高さが 0 になるように）
    return max(height(node.left), height(node.right)) + 1

print(height(tree))
```

木の高さは `2` です（根から `4` までの枝が2本）。

### 幅優先：キューでなぞる

もう1つのなぞり方は、**上の段から順に、横に見ていく**やり方で、**幅優先**（レベル順）と言います。「見つけた順に、あとで訪ねる」ので、第11回「スタックとキュー」の**キュー**の出番です。取り出したノードの子を、キューの後ろに入れていきます。

```python
from collections import deque

def level_order(root):
    out = []
    queue = deque([root])
    while queue:
        node = queue.popleft()          # 前から取り出す
        out.append(node.value)
        if node.left is not None:
            queue.append(node.left)     # 子を後ろに入れる
        if node.right is not None:
            queue.append(node.right)
    return out

print(level_order(tree))
```

`[1, 2, 3, 4, 5, 6]` と、上の段から順に出ます。なお、`level_order` は空の木（`root` が `None`）を渡すと動かないので、使うときは、空でないことを確かめてください。

### やってみよう

`tree` の `Node(6)` を `Node(6, Node(7))` に変えて（6 に左の子 7 を付ける）、3つのなぞり方と `level_order` と `height` を、もう一度動かしましょう。結果は、動かす前に予想してから見ましょう。

## 二分探索木

二分木の各ノードに、次の約束を付けたものが**二分探索木**です。

> どのノードでも、**左の木のキーは、自分より小さく、右の木のキーは、自分より大きい**

（ここでは、同じキーを2回入れないものとします。）第5回「二分探索」では、並べた `list` の真ん中と比べて、半分に絞りました。二分探索木は、その「半分に絞る」を、木の形で表したものです。

次の木は、この約束を満たしています。

```text
          50
        /    \
      30      70
     /  \    /  \
   20   40  60   80
       /  \
     35    45
```

たとえば `45` を探すなら、`50` と比べて小さいので左へ、`30` と比べて大きいので右へ、`40` と比べて大きいので右へ、`45` が見つかります。比べるノードは、根から下へ向かう1本の道の上にあるものだけなので、比べる回数は、多くても**木の高さ + 1 回**です（高さは枝の数で数えたので、道の上のノードの数は、それより1つ多くなります）。

### 探す・入れる

探すのは、繰り返しで書けます。入れるのは、探すときと同じ道をたどって、行き止まり（`None`）になったところに、新しいノードを付けます。ここでは、再帰で書きます（再帰は、左右の木に同じことをする、という形にぴったり合います）。

```python
def bst_insert(node, key):
    if node is None:
        return Node(key)                    # 行き止まり：ここに新しいノードを付ける
    if key < node.value:
        node.left = bst_insert(node.left, key)      # 左の木に入れて、つなぎ直す
    elif key > node.value:
        node.right = bst_insert(node.right, key)    # 右の木に入れて、つなぎ直す
    return node                             # 同じキーなら、何もしない

def bst_contains(node, key):
    while node is not None:
        if key < node.value:
            node = node.left
        elif key > node.value:
            node = node.right
        else:
            return True
    return False

root = None
for key in [50, 30, 70, 20, 40, 60, 80, 35, 45]:
    root = bst_insert(root, key)

print(bst_contains(root, 45), bst_contains(root, 55))
```

`True False` と出ます。`bst_insert` は、「その木の（新しい）根」を返す関数にして、`node.left = bst_insert(node.left, key)` のように、返ってきたものを左右につなぎ直しています。空の木に入れたときだけ、新しい根ができるからです。

木の形を、目で確かめる関数も用意します。右の子を上に、左の子を下に、横向きに表示します（首を左に倒して見ます）。

```python
def show(node, depth=0):
    if node is None:
        return
    show(node.right, depth + 1)
    print("    " * depth + str(node.value))
    show(node.left, depth + 1)

show(root)
```

根の `50` がいちばん左に出て、その右上に右の木（`70`、`80`、`60`）、右下に左の木（`30` など）が出ます。いちばん上の行が最大の `80`、いちばん下の行が最小の `20` です。

### 通りがけ順は、小さい順

二分探索木を**通りがけ順**でなぞると、「左（小さい）、自分、右（大きい）」の順に出るので、**キーが小さい順**に出てきます。さきほどの `inorder` が、そのまま使えます。

```python
result = []
inorder(root, result)
print(result)
```

`[20, 30, 35, 40, 45, 50, 60, 70, 80]` と、小さい順です。つまり、木に全部入れてから通りがけ順に取り出せば、**並べ替え**になります（木の並べ替えと言います。入れる順によって速さが変わることは、この回の後半で見ます）。

### 最小と最大

最小は、**左へ左へ**進んだ行き止まりです。最大は、右へ右へ進んだ行き止まりです。

```python
def bst_min(node):
    while node.left is not None:
        node = node.left
    return node.value

def bst_max(node):
    while node.right is not None:
        node = node.right
    return node.value

print(bst_min(root), bst_max(root))
```

`20 80` と出ます。どちらも、道の長さ（高さ以下）だけ進みます。

### やってみよう

上の `for key in [...]` のリストに、`55` を足して、木を作り直し、`show(root)` で、`55` がどこに付いたか見ましょう（`60` の左の子になります）。続けて、`bst_contains(root, 55)` が `True` になることを確かめましょう。

## 消す操作は場合分け

入れるのは簡単でしたが、**消す**のは、約束（左は小さく右は大きい）を保たないといけないので、場合分けが要ります。消したいノードの子の数で、3通りです。

1. **子が0**（葉）：そのまま取り除く。親からのつながりを `None` にする
2. **子が1**：その子を、消したノードの場所に持ってくる（親が、孫を直接指す）。約束は、そのまま保たれる
3. **子が2**：ノードごとは取り除けない（付け替える子が2つあって、親の指せる先は1つ）。そこで、**右の木の最小のキー**を、消したいノードの場所に書き写し、右の木から、その最小のノードを取り除く

3のやり方を、図で追います。上の木から `30`（子が `20` と `40` の2つ）を消すとします。

```text
          50                         50
        /    \                     /    \
      30      70        →        35      70
     /  \    /  \               /  \    /  \
   20   40  60   80           20   40  60   80
       /  \                          \
     35    45                         45
```

`30` の右の木（`40` が根の木）で、いちばん小さいのは `35` です。`35` を `30` の場所に書き写します。`35` は、`30` の左の木（`20`）のどれより大きく、右の木の残り（`40`、`45`）のどれより小さいので、約束が保たれます。そのあと、右の木にあった元の `35`（葉）を取り除きます。「右の最小」の代わりに「左の最大」でも、同じように成り立ちます。

コードにすると、次のようになります。再帰で、「消したあとの、その木の根」を返す形にしています。

```python
def bst_delete(node, key):
    if node is None:
        return None                         # 無かった：何もしない
    if key < node.value:
        node.left = bst_delete(node.left, key)
    elif key > node.value:
        node.right = bst_delete(node.right, key)
    else:                                   # このノードを消す
        if node.left is None:               # 子が0、または右の子だけ
            return node.right
        if node.right is None:              # 左の子だけ
            return node.left
        smallest = bst_min(node.right)      # 子が2：右の木の最小を探して
        node.value = smallest               # ここに書き写し
        node.right = bst_delete(node.right, smallest)   # 右の木から、それを消す
    return node

root = bst_delete(root, 30)
show(root)
result = []
inorder(root, result)
print(result)
```

`30` の場所が `35` になり、通りがけ順も、`30` だけが無い小さい順のままです。

### やってみよう

上のセルの `bst_delete(root, 30)` を、`bst_delete(root, 80)`（子が0）に変えて、`show(root)` で結果を見ましょう。続けて、そのすぐ下に `root = bst_delete(root, 70)` の行を足して `70` も消すと、`70` は、そのとき子が `60` の1つだけなので、`60` がその場所に来ます。図で予想してから確かめましょう。上のセルは `root` を書き換えるので、動かすたびに、前のセルの `root` を作る部分から動かし直してください。

## 形で速さが変わる

探す・入れる・消すの手間は、どれも「根から葉への道」をたどる回数、つまり**木の高さ**に比例します。n 個のキーが入った木の高さが h なら、手間は O(h) です。では、h は n に対して、どれくらいになるのでしょうか。**入れる順番**で変わります。

まず、ランダムな順で入れてみます。再帰は深くなりすぎることがあるので、入れる関数を、繰り返しで書き直したものを使います。高さを求める関数も、再帰ではなく、段ごとに調べる形にします（理由は後で分かります）。

```python
import random
import math

def insert_iter(root, key):
    if root is None:
        return Node(key)
    node = root
    while True:
        if key < node.value:
            if node.left is None:
                node.left = Node(key)
                break
            node = node.left
        elif key > node.value:
            if node.right is None:
                node.right = Node(key)
                break
            node = node.right
        else:
            break                           # 同じキーなら何もしない
    return root

def height_iter(root):
    if root is None:
        return -1
    level = [root]                          # いまの段のノード
    h = -1
    while level:
        h += 1
        next_level = []
        for node in level:
            if node.left is not None:
                next_level.append(node.left)
            if node.right is not None:
                next_level.append(node.right)
        level = next_level
    return h

print("個数 n   高さ   log2(n)   高さ / log2(n)")
for n in [1000, 10000, 100000]:
    keys = list(range(n))
    random.Random(0).shuffle(keys)          # 乱数を固定して、順番をランダムにする
    big = None
    for key in keys:
        big = insert_iter(big, key)
    h = height_iter(big)
    print(f"{n:>7} {h:>6} {math.log2(n):>9.1f} {h / math.log2(n):>12.2f}")
```

n が 10 倍になっても、高さは 20、29、38 と、10 ずつ程度しか増えません。**高さが log₂ n のおよそ 2 倍強**です（この実行では 2.0〜2.3 倍。ランダムな順で入れたときの高さは、n が大きいと、およそ log n の定数倍になることが知られています。n をとても大きくすると、高さは約 4.31 × ln n（ln は自然対数。log₂ n で表すと約 3 × log₂ n）にゆっくり近づくことも知られています。この表の n では、まだ 2 倍強です。乱数を変えれば、数は少し変わります）。ランダムな順なら、探す・入れるは**平均して O(log n)** です。

では、**小さい順**に入れたらどうなるでしょうか。

```python
print("個数 n   高さ")
for n in [1000, 2000, 4000]:
    chain = None
    for key in range(n):                    # 0, 1, 2, ... と小さい順に入れる
        chain = insert_iter(chain, key)
    print(f"{n:>7} {height_iter(chain):>6}")
```

高さが `n - 1`（999、1999、3999）になります。新しいキーは、いつも「いまの最大より大きい」ので、毎回、右の子として付き、**右へ一直線の木**になるのです。これは、第10回「配列と連結リスト」の連結リストと同じ形で、探す・入れるは **O(n)** です。逆に、大きい順に入れると、毎回、左の子として付くので、左へ一直線の木になります。

比べる回数を、実測で比べます。同じ n = 4000 個のキーを、ランダムな順で入れた木と、小さい順で入れた木（前のセルで最後に作った `chain`）で、全部のキーを1回ずつ探したとき、1回あたり平均で何個のノードを見るかを数えます。

```python
def contains_steps(root, key):
    steps = 0
    node = root
    while node is not None:
        steps += 1                          # 見たノードを数える
        if key < node.value:
            node = node.left
        elif key > node.value:
            node = node.right
        else:
            break
    return steps

n = 4000
keys = list(range(n))
random.Random(1).shuffle(keys)
shuffled_tree = None
for key in keys:
    shuffled_tree = insert_iter(shuffled_tree, key)

for name, t in [("ランダムな順", shuffled_tree), ("小さい順", chain)]:
    total = sum(contains_steps(t, key) for key in range(n))
    print(f"{name}：1回あたり平均 {total / n:.1f} 個のノード")
```

ランダムな順の木のほうが、桁違いに少なくなります（小さい順の木は、1回あたりおよそ n / 2 個です）。実行時間は環境で変わるので、この回では時間ではなく、見たノードの数で比べました。

さらに、一直線の木には、もう1つ問題があります。**再帰が深くなりすぎる**ことです。第7回「再帰」で見たように、再帰の深さには上限（Colab では約 1000）があります。先ほどの再帰版 `bst_insert` を、小さい順に 2000 個入れるのに使うと、どうなるでしょうか。

```python tags=["raises-exception"]
tall = None
for key in range(2000):
    tall = bst_insert(tall, key)
```

`RecursionError: maximum recursion depth exceeded` で止まります（入れるたびに、右の子を1つずつたどる再帰が、高さの分だけ積み重なるからです）。高さを求める関数を、再帰ではなく繰り返しで書いたのも、同じ理由です。実際に使うときは、繰り返しで書くか、木が深くならない工夫をします。その工夫が、次の節です。

### やってみよう

ランダムな順の実験で、`for n in [1000, 10000, 100000]:` を `[500, 5000, 50000]` に変えて、高さが log₂ n の何倍くらいになるか見ましょう。次に、`random.Random(0)` の `0` を `1` に変えて、数がどれくらい変わるか見ましょう。

## バランスをとる木

一直線にならないように、**入れたり消したりするたびに、木の形を直して、高さを小さく保つ**木があります。**平衡二分探索木**（へいこうにぶんたんさくぎ）と言います。名前と考え方だけ紹介します（作り方は、この教材では扱いません）。

- **AVL 木**：どのノードでも、左の木と右の木の高さの差が 1 以下、という約束を保つ。約束が崩れたら、**回転**という、ノードのつなぎ換えで直す
- **赤黒木**：ノードに「赤」と「黒」の色を付け、色についての決まりを保つことで、根から行き止まりまでの道のうち、一番長い道が、一番短い道の2倍を超えないようにする

どちらも、探す・入れる・消すが、**最悪でも O(log n)** になります。そのかわり、入れるたびに直す手間があり、書くのは、普通の二分探索木よりずっと複雑です。

Python の標準ライブラリには、平衡二分探索木は入っていません。外部ライブラリには、`sortedcontainers` などの、「並んだまま保つ」入れ物があります（外部ライブラリは、`pip install` で入れて使います。この回では使いません）。

## 並べた list と bisect、dict・set との使い分け

「小さい順に並べたまま、入れたり探したりしたい」とき、Python の標準だけなら、いくつかの選び方があります。

- **並べた `list` と `bisect`**（第5回「二分探索」）：探すのは O(log n)。入れるのは、位置を `bisect` で見つけて `insert` する形で、位置の探索は O(log n) でも、入れた位置より後ろの要素を1つずつ後ろへずらすので、全体は O(n) です。第5回の `bisect.insort` も、この形です（ただし、ずらすのは Python の内部で一括して行われるので、要素がかなり多くても、実用上は十分に速いことが多い）
- **`dict`・`set`**（第12回「辞書と集合はなぜ速いか」）：「入っているか」「キーから値を引く」は、平均 O(1) で、木より速い。ただし、**小さい順に取り出す**ことや、**範囲で探す**ことはできない（`sorted` で、そのつど並べ直す必要がある）
- **二分探索木**：平衡が保たれていれば、入れる・探す・消すが、どれも O(log n)。さらに、通りがけ順で小さい順に出せ、「ある値以上・以下」の範囲を、そこだけたどって取り出せる。入れたり消したりが、たくさん混ざる場合に向く

| 入れ物 | 探す | 入れる・消す | 小さい順に出す |
| --- | --- | --- | --- |
| `dict`・`set` | 平均 O(1) | 平均 O(1) | 並べ直しが必要（O(n log n)） |
| 並べた `list` | O(log n) | O(n)（ずらす） | そのまま O(n) |
| 二分探索木（平衡） | O(log n) | O(log n) | 通りがけ順で O(n) |
| 二分探索木（形が悪い） | O(n) | O(n) | 通りがけ順で O(n) |

「範囲で探す」を、並べた `list` と、木の両方で書いてみます。`lo` 以上 `hi` 以下のキーを、小さい順に取り出します。

```python
import bisect

def keys_between(node, lo, hi, out):
    if node is None:
        return
    if lo < node.value:
        keys_between(node.left, lo, hi, out)    # 左に、範囲に入るものがありうるときだけ
    if lo <= node.value <= hi:
        out.append(node.value)
    if node.value < hi:
        keys_between(node.right, lo, hi, out)   # 右に、範囲に入るものがありうるときだけ

keys = [50, 30, 70, 20, 40, 60, 80, 35, 45]
tree2 = None
for key in keys:
    tree2 = bst_insert(tree2, key)

out = []
keys_between(tree2, 35, 60, out)
print("木：", out)

sorted_list = sorted(keys)
i = bisect.bisect_left(sorted_list, 35)         # 35 以上の最初の位置
j = bisect.bisect_right(sorted_list, 60)        # 60 より大きい最初の位置
print("list：", sorted_list[i:j])
```

どちらも `[35, 40, 45, 50, 60]` です。範囲で探すことは、並べた `list` と `bisect` でも、同じようにできます。木が向くのは、そのうえで**入れたり消したりを、たくさん繰り返す**場面で、そのときに、並べた `list` の O(n) のずらしが重くなる、というときです。逆に、入れたり消したりが少なく、探すのが中心なら、並べた `list` のほうが、書くのも動かすのも簡単です。「入っているか」だけなら、`set` が一番です。

木の得意なことをまとめすぎないように、1つだけ付け加えます。**データが最初から全部そろっていて、あとから入れたり消したりしない**なら、`sorted` で並べて、`bisect` で探すほうが、自作の木より、ほぼいつも簡単で速いです。木は、**中身が変わり続けながら、順番や範囲の問いに答え続ける**ときに、考えるものです。

## 実例：テストの点数を、点数の順に扱う

15人分のテストの点数（重複なし、乱数を固定して作ったもの）を木に入れて、「低い順の一覧」「最高点と最低点」「60点以上80点以下の点数」を取り出します。

```python
scores = random.Random(2).sample(range(30, 100), 15)    # 30〜99 から、重複なしで15個
print("入力の順：", scores)

score_tree = None
for s in scores:
    score_tree = bst_insert(score_tree, s)

ordered = []
inorder(score_tree, ordered)
print("低い順：", ordered)
print("最低点と最高点：", bst_min(score_tree), bst_max(score_tree))

middle = []
keys_between(score_tree, 60, 80, middle)
print("60点以上80点以下：", middle)
print("木の高さ：", height(score_tree))
```

入力の順がばらばらでも、通りがけ順で、低い順に出てきます。60点以上80点以下も、木をたどって取り出せます。木の高さは `7` でした。15個なら、ぴったり並べても高さは 3 なので、ランダムな順でも、これくらい偏ることはあります。

## 例題

### 問1

「やってみよう」でも触れた、`tree` に変更を加えます。次のセルは、`tree` に、`6` の左の子として `7` を付けた木 `tree3` を作って、`height` を出します。この木を、行きがけ順・通りがけ順・帰りがけ順・幅優先でなぞると、それぞれどう並ぶか、**動かす前に紙に書いて予想**してから、次のセルを動かして確かめましょう。予想は、下の空のセルに `#` で始まるコメントとして書いておいてもかまいません。

```python
tree3 = Node(1,
             Node(2, Node(4), Node(5)),
             Node(3, None, Node(6, Node(7))))
print(height(tree3))

pre, ino, post = [], [], []
preorder(tree3, pre)
inorder(tree3, ino)
postorder(tree3, post)
print(pre, ino, post, level_order(tree3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。二分木の、行きがけ順・通りがけ順・帰りがけ順の違いが、まだ区別できません。答えは言わずに、各ノードで『自分を出す』のが、左の木・右の木のどの前か後かで見分けられる、というヒントを1つだけください。」

### 問2

次のセルは、キーを入れる順 `order` を与えて、できた木の高さと、通りがけ順を出します。`order` を、次の2つに変えて、高さを比べましょう。

- 小さい順：`[1, 2, 3, 4, 5, 6, 7]`
- 真ん中から入れる順：`[4, 2, 6, 1, 3, 5, 7]`

どちらも、通りがけ順は、同じ `[1, 2, 3, 4, 5, 6, 7]` になるでしょうか。それも、確かめましょう。

```python
order = [50, 30, 70, 20, 40, 60, 80]

t = None
for key in order:
    t = insert_iter(t, key)
result = []
inorder(t, result)
print("高さ：", height_iter(t), "通りがけ順：", result)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。二分探索木に、同じキーを、入れる順だけ変えて入れたとき、木の形が変わる理由を知りたいです。答えは言わずに、最初に入れたキーが、木のどこになるかを考えるヒントを1つだけください。」

### 問3

二分木の**葉**（子がいないノード）の数を数える関数 `count_leaves(node)` を、再帰で書いてください。空の木は 0 個です。この回の `tree`（葉は `4`、`5`、`6` の3つ）で、`3` と出るはずです。

次のような形で書き始めます（これは実行しない見本です。下の空のセルに写してから、続きを書いてください）。

```text
def count_leaves(node):
    # ここに書いてみよう：空の木は 0、葉は 1、それ以外は、左の木と右の木の葉の数の合計
    pass

print(count_leaves(tree))      # 3 と出るはず
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。二分木の葉の数を、再帰で数えたいです。答えは言わずに、基本の場合（空の木のとき、葉のとき）を、それぞれ何と答えればよいかのヒントを1つだけください。」

### 問4

二分探索木で、**`x` 以下で最大のキー**を返す関数 `bst_floor(root, x)` を、繰り返し（`while`）で書いてください。そのようなキーが無いときは `None` を返します。この回の木（`50, 30, 70, 20, 40, 60, 80, 35, 45` を入れたもの、下のセルで作り直しています）で、`bst_floor(tree4, 55)` は `50`、`bst_floor(tree4, 10)` は `None` になるはずです。

次のような形で書き始めます（これは実行しない見本です。下の空のセルに、木を作るセルと一緒に写してから、続きを書いてください）。

```text
def bst_floor(root, x):
    best = None
    node = root
    while node is not None:
        # ここに書いてみよう：node.value が x 以下なら、答えの候補にして右へ、そうでなければ左へ
        pass
    return best
```

木を作るセルです（動かしておきます）。

```python
tree4 = None
for key in [50, 30, 70, 20, 40, 60, 80, 35, 45]:
    tree4 = bst_insert(tree4, key)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「プログラミングの初心者です。二分探索木で『x 以下で最大のキー』を探したいです。答えは言わずに、いまのノードが x より大きいとき、x 以下の答えが左右のどちらにあるかを考えるヒントを1つだけください。」

## この回のポイント

- 木は、根から枝分かれするデータ構造で、二分木のなぞり方は、行きがけ・通りがけ・帰りがけ（再帰）と、幅優先（キュー）。二分探索木は「左は小さく、右は大きい」で、探す・入れる・最小と最大は、根から葉への道をたどる O(高さ)。通りがけ順で、小さい順に出る。消すのは、子が 0・1・2 の場合分け（2 のときは、右の最小で置き換える）
- 手間を決めるのは**高さ**。ランダムな順なら、高さはおよそ log n の定数倍（この回の実測では log₂ n の 2〜2.3 倍）で O(log n)。小さい順に入れると一直線になって O(n) で、再帰では `RecursionError` にもなる。AVL 木・赤黒木は、形を直して O(log n) を保つ（Python の標準には無い）
- 探すだけなら `dict`・`set` が速い。範囲や順番が要るとき、入れ替えが少なければ並べた `list` と `bisect`、入れたり消したりが多ければ（平衡した）木、と選ぶ

## 解答

### 問1の解答

```python
print(height(tree3))
```

高さは `3` です（根から `7` までは、`1`→`3`→`6`→`7` で、枝が3本）。各なぞり方は次のとおりです。

- 行きがけ順：`[1, 2, 4, 5, 3, 6, 7]`
- 通りがけ順：`[4, 2, 5, 1, 3, 7, 6]`
- 帰りがけ順：`[4, 5, 2, 7, 6, 3, 1]`
- 幅優先：`[1, 2, 3, 4, 5, 6, 7]`

行きがけは親が先、帰りがけは親が後、通りがけは左の木と右の木の間に親が入ります。`6` の左の子 `7` は、行きがけでは `6` の直後、通りがけでは `6` の直前、帰りがけでは `6` の直前に出ます。通りがけで `[..., 3, 7, 6]` となる点は、予想と合っていたでしょうか。

### 問2の解答

```python
for order in [[1, 2, 3, 4, 5, 6, 7], [4, 2, 6, 1, 3, 5, 7]]:
    t = None
    for key in order:
        t = insert_iter(t, key)
    result = []
    inorder(t, result)
    print(order, "高さ：", height_iter(t), "通りがけ順：", result)
```

小さい順に入れると高さは `6`（一直線）、真ん中から入れる順だと高さは `2`（ぴったり3段）です。通りがけ順は、どちらも `[1, 2, 3, 4, 5, 6, 7]` で同じです。**同じキーの集まりでも、入れる順で形が変わる**が、通りがけ順（小さい順）は変わらない、ということです。最初に入れたキーが根になるので、真ん中の値から入れると、左右に均等に分かれます。

### 問3の解答

```python
def count_leaves(node):
    if node is None:
        return 0                            # 空の木には、葉は無い
    if node.left is None and node.right is None:
        return 1                            # 子がいないので、このノードが葉
    return count_leaves(node.left) + count_leaves(node.right)

print(count_leaves(tree), count_leaves(tree3))
assert count_leaves(tree) == 3
```

`tree` は 3、`tree3` は `4`、`5`、`7` の3個で、やはり 3 です。ノード1つにつき、1回ずつ呼ばれるので、O(n) です（n はノードの数）。帰りがけ順（子の結果がそろってから、親が合計する）の形です。

### 問4の解答

```python
def bst_floor(root, x):
    best = None
    node = root
    while node is not None:
        if node.value <= x:
            best = node.value               # x 以下なので、答えの候補
            node = node.right               # もっと大きい候補が、右にあるかもしれない
        else:
            node = node.left                # x より大きいので、左へ
    return best

print(bst_floor(tree4, 55), bst_floor(tree4, 10), bst_floor(tree4, 45))
assert bst_floor(tree4, 55) == 50
assert bst_floor(tree4, 10) is None
```

`50 None 45` と出ます。`x` 以下のキーを見つけるたびに、答えの候補を更新して、さらに大きい候補を探しに右へ進みます。`x` より大きいキーでは、左へ進みます。道を1本たどるだけなので、O(高さ) です。

次の回：第14回「ヒープと優先度つきキュー」
