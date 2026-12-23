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

# 教材5「ディープラーニングの基本と AI の使い方」第1部 第9回　学習済みモデルを使う

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/09_pretrained_models.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 大きなデータで学習済みのモデルを `torchvision` から読み込み、前処理を合わせて、写真を1枚分類し、上位5件のラベルと確率を見られる
- 学習済みモデルの最後の層だけを取り替え、ほかの層は固定して学習する「転移学習」を、少ない画像で行い、一から学習した小さな CNN と比べられる
- 最後の層の手前の出力を「特徴量」として取り出し、似た画像を探せる。また、学習済みモデルの偏りや、ラベルに無いものを無理に当てはめる性質、利用条件の確かめ方を知る

## 先に済ませておく回

- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」
- 教材5 第1部 第5回「PyTorch の基本」
- 教材5 第1部 第6回「PyTorch で分類」
- 教材5 第1部 第7回「うまく学習させるコツ」
- 教材5 第1部 第8回「画像の分類」

第8回「画像の分類」では、小さな CNN を、手書き数字の小さな画像で、一から学習しました。この回では、**すでに大きなデータで学習し終えたモデル**（**学習済みモデル**）を、そのまま使うか、少しだけ自分のデータに合わせて使います。

学習済みの重みは、最初に `torchvision` がネットからダウンロードします（この回で使う2つのモデルで、合わせて約 55MB。`resnet18` が約 45MB、`mobilenet_v3_small` が約 10MB です。2回目からは、手元に保存された物を使います）。Colab では、そのまま動きます。自分のパソコンで動かすときは、ネットにつながっている必要があります。この回の計算は、すべて CPU で、数十秒から1分ほどで動きます。

## 準備

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import torch
from torch import nn
import torch.nn.functional as F
import torchvision
from torchvision import models
from torchvision.models import ResNet18_Weights, MobileNet_V3_Small_Weights
from sklearn.datasets import load_sample_images
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

torch.manual_seed(0)
print(torch.__version__, torchvision.__version__)
```

バージョンの数字は、環境によって違います。

## なぜ学習済みのモデルを使うのか

写真を「何が写っているか」で分けるモデルを、一から作ることを考えます。第8回「画像の分類」の手書き数字は、8×8 画素で1797枚、重みは約 1900 個の小さな問題でした。ふつうの写真は、何百画素四方もあり、写っている物も無数にあります。そのためのモデルは、重みが何百万個にもなり、学習には**何十万〜何百万枚の画像と、長い計算時間**が要ります。

そこで、大きな組織や研究者が、大量の画像で学習し終えたモデルを、重みごと公開しています。それを自分で使えば、大量のデータも計算も要りません。この回で使う `resnet18` は、**ImageNet**（約128万枚の写真を、1000種類の物や動物に分けたデータ）で学習したモデルです。

使い方は、大きく3つあります。

1. **そのまま使う**：学習に使った1000種類のラベルに当てはまる写真を、分類する
2. **少しだけ合わせる（転移学習）**：自分の分類（別のラベル）のために、最後の層だけ学習し直す
3. **特徴量を使う**：最後の層の手前の出力を、画像を表す数の並びとして使う

以下、順に動かします。

## 学習済みモデルを読み込み、重みの数を数える

`weights=ResNet18_Weights.DEFAULT` を渡すと、学習済みの重みがダウンロードされて、モデルに入ります（初回は数秒〜数十秒かかります）。`.eval()` は、第6回「PyTorch で分類」で見たように、評価の状態にする呼び方です。

```python
weights = ResNet18_Weights.DEFAULT
resnet = models.resnet18(weights=weights).eval()

def count_params(model):
    """モデルの重み（パラメータ）の数"""
    return sum(p.numel() for p in model.parameters())

print(count_params(resnet))
print(len(weights.meta["categories"]), weights.meta["categories"][:5])
```

`11689512` と出ます。約 1170 万個で、第8回の CNN（`1898` 個）の約 6000 倍です。ラベルは1000種類で、最初の5つは `tench`（魚）、`goldfish`（金魚）などの英語です。

`resnet18` は、畳み込み層17層と、最後の全結合層1層の、合わせて18層を重ねたモデルです（ResNet は、層をまたぐ近道をつけて、深くしても学習しやすくした仕組みです。ここでは、詳しくは扱いません）。もっと小さなモデルとして `mobilenet_v3_small` もあります。比べてみます。

```python
mobilenet = models.mobilenet_v3_small(weights=MobileNet_V3_Small_Weights.DEFAULT).eval()
print(count_params(mobilenet))
```

`2542856` と出ます。約 250 万個で、`resnet18` の約 5分の1です。小さいモデルは、動かすのが速く、スマートフォンなどにも入れやすい代わりに、ImageNet での正解率は少し下がります（公開されている値は、`weights.meta["_metrics"]` で見られます）。

### やってみよう

`weights.meta["_metrics"]` と `MobileNet_V3_Small_Weights.DEFAULT.meta["_metrics"]` を表示して、2つのモデルの正解率（`acc@1`、`acc@5`）を比べましょう（`resnet18` は `69.758`・`89.078`、`mobilenet_v3_small` は `67.668`・`87.402` です）。`acc@1` は、1番目の予想が当たった割合、`acc@5` は、上位5つの中に正解が入っていた割合です。

## 前処理を、学習のときと同じにする

学習済みモデルは、**学習のときと同じ前処理をした画像**を受け取る前提で作られています。`resnet18` の場合は、次のとおりです。

```python
preprocess = weights.transforms()
print(preprocess)
```

画像の短い辺を 256 画素に縮め、真ん中から 224×224 を切り出し、画素の値を 0〜255 から 0〜1 に直したうえで、色（赤・緑・青）ごとに、平均 `0.485, 0.456, 0.406` を引いて、標準偏差 `0.229, 0.224, 0.225` で割る、という内容です。この平均と標準偏差は、ImageNet の画像から求めた値で、平均を引いて標準偏差で割ると、各色の値が 0 の近くに集まります。

なぜ、学習のときと同じ前処理が要るのでしょうか。モデルの重みは、この前処理をした数（0 の近くに集まった数）が入ってくる前提で、学習で決まっています。たとえば、0〜1 に直すのを忘れて 0〜255 のまま入れると、平均を引いて標準偏差で割っても、0 の近くには集まらず、1000 を超える数も出ます。モデルは、学習で一度も見たことのない大きさの数を受け取ります。そうなると、成績が落ちます。これは、あとの問4で、実際に確かめます。

## 写真を1枚分類して、上位5件を見る

使う画像は、`scikit-learn` に入っている見本の2枚（中国の寺と、花）です。ネットから取ってこないので、リンク切れの心配がありません。

```python
sample_images = load_sample_images()
print(sample_images.filenames)
for im in sample_images.images:
    print(im.shape, im.dtype)

fig, axes = plt.subplots(1, 2, figsize=(10, 3.5))
for ax, im, name in zip(axes, sample_images.images, ("寺", "花")):
    ax.imshow(im)
    ax.set_title(name)
    ax.axis("off")
plt.show()
```

2枚とも `(427, 640, 3)`（高さ427×幅640×色3）で、`uint8`（0〜255 の整数）です。PyTorch の画像は「色×高さ×幅」の順なので、`permute(2, 0, 1)` で並べ替えてから、前処理に渡します。

```python
categories = weights.meta["categories"]

def top5(model, image, preprocess=preprocess):
    """画像（高さ×幅×3 の NumPy 配列）を分類して、上位5件の（ラベル, 確率）を返す"""
    x = torch.tensor(image).permute(2, 0, 1)         # テンソルにして、色×高さ×幅 にする
    x = preprocess(x).unsqueeze(0)                    # 前処理して、先頭に「枚数」の軸を足す
    with torch.no_grad():
        probs = model(x).softmax(dim=1)[0]            # 1000個の得点を、確率にする
    values, indices = probs.topk(5)
    return [(categories[i], round(float(v), 3)) for v, i in zip(values, indices)]

for name, im in zip(("寺", "花"), sample_images.images):
    print(name, top5(resnet, im))
```

`softmax` は、1000個の得点を、足すと 1 になる確率に直す計算です（第3回「ニューラルネットワークの仕組み」〜第6回「PyTorch で分類」で見ました）。`topk(5)` は、大きいほうから5つを取り出します。

寺の写真は、`bell cote`（鐘楼）が `0.532`、`palace`（宮殿）が `0.313`、`monastery`（修道院）が `0.078` ほどです。寺という札は無いので、近い建物のラベルが上に来ました。「建物だ」という点では、うまく当てています。

花の写真は、`honeycomb`（ハチの巣）が `0.668` で1位、`hen-of-the-woods`（キノコの一種）が `0.182` です。花の写真なのに、花のラベルが上位に出ません。理由は、あとの「注意」の節で考えます。

### やってみよう

`mobilenet` でも、同じ2枚を分類してみましょう。`top5(resnet, im)` の `resnet` を `mobilenet` に変え、前処理として `preprocess=MobileNet_V3_Small_Weights.DEFAULT.transforms()` も渡します（`top5(mobilenet, im, preprocess=MobileNet_V3_Small_Weights.DEFAULT.transforms())`）。上位のラベルは、同じでしょうか。`print(MobileNet_V3_Small_Weights.DEFAULT.transforms())` で前処理を表示すると、この2つのモデルでは、たまたま同じ内容です。ただし、モデルによっては、切り出す大きさなどが違うことがあるので、そのモデルの `weights.transforms()` を使う、と決めておくのが安全です。

## 転移学習：最後の層だけ取り替えて学習する

ImageNet の1000種類ではなく、**自分で決めた分類**に使いたいとします。ここでは、上の寺と花の写真から、小さな切り抜き（64×64 画素）を取り出して、何が写っているかで、次の4つに分ける問題を作ります。

- 0：建物（寺の写真の、建物の部分）
- 1：木（寺の写真の、右下の木の部分）
- 2：花びら（花の写真の、花の真ん中あたり）
- 3：背景（花の写真の、左のぼやけた部分）

クラスごとに、写真の中の範囲（長方形）を決めておき、その中のランダムな位置から切り抜いて、画像の数を増やします。範囲は、長いほうの辺の向きに3つに分け、**1つ目から練習用、2つ目から検証用、3つ目から確かめ用**を取ります。同じ場所の切り抜きが、練習用と確かめ用の両方に入ることはありません。練習用は、1クラス10枚（合計40枚）だけです。

もう1つ、切り抜きを**白黒**にします。色付きのままだと、「青緑なら背景、だいだい色なら花びら」のように、色だけで、ほぼ見分けられてしまいます。白黒にして、模様や形で見分けないと当たらない問題にします（色付きのままだとどうなるかは、あとの「やってみよう」で試します）。

```python
temple, flower = sample_images.images            # 寺の写真と、花の写真

# クラスごとの範囲：（名前, 写真, 上端, 下端, 左端, 右端）。数は、画素の位置
regions = [
    ("建物", temple, 90, 400, 130, 310),
    ("木", temple, 300, 427, 400, 640),
    ("花びら", flower, 120, 330, 260, 430),
    ("背景", flower, 0, 427, 0, 220),
]
class_names = [r[0] for r in regions]

def make_crops(part, per_class, seed, size=64, gray=True):
    """各クラスの範囲を、長いほうの辺の向きに3つに分け、part 番目（0, 1, 2）から、切り抜きを per_class 枚ずつ取る"""
    rng = np.random.default_rng(seed)
    xs, ys = [], []
    for k, (name, im, top, bottom, left, right) in enumerate(regions):
        if bottom - top >= right - left:          # 縦に長い範囲は、上・真ん中・下に分ける
            step = (bottom - top) // 3
            top = top + part * step
            bottom = top + step
        else:                                     # 横に長い範囲は、左・真ん中・右に分ける
            step = (right - left) // 3
            left = left + part * step
            right = left + step
        for _ in range(per_class):
            r = rng.integers(top, bottom - size + 1)
            c = rng.integers(left, right - size + 1)
            xs.append(im[r:r + size, c:c + size])
            ys.append(k)
    x = torch.tensor(np.stack(xs)).permute(0, 3, 1, 2).float() / 255   # 0〜1 の、色×高さ×幅
    if gray:
        x = x.mean(dim=1, keepdim=True).repeat(1, 3, 1, 1)   # 白黒にする（3色の平均を、3色すべてに入れる）
    return x, torch.tensor(ys)

Xtr, ytr = make_crops(0, 10, seed=0)     # 練習用：1つ目の範囲から、1クラス10枚
Xva, yva = make_crops(1, 15, seed=1)     # 検証用：2つ目の範囲から、1クラス15枚
Xte, yte = make_crops(2, 30, seed=2)     # 確かめ用：3つ目の範囲から、1クラス30枚
print(Xtr.shape, Xva.shape, Xte.shape)

# 範囲を、写真の上に線で描く（白：練習用、黄：検証用、赤：確かめ用）
fig, axes = plt.subplots(1, 2, figsize=(10, 3.5))
for ax, im in zip(axes, (temple, flower)):
    ax.imshow(im)
    ax.axis("off")
for name, im, top, bottom, left, right in regions:
    ax = axes[0] if im is temple else axes[1]
    for part, color in zip((0, 1, 2), ("white", "yellow", "red")):
        if bottom - top >= right - left:
            step = (bottom - top) // 3
            t, b, l, r = top + part * step, top + (part + 1) * step, left, right
        else:
            step = (right - left) // 3
            t, b, l, r = top, bottom, left + part * step, left + (part + 1) * step
        ax.add_patch(plt.Rectangle((l, t), r - l, b - t, fill=False, color=color, linewidth=2))
    ax.text(left, top - 5, name, color="white", backgroundcolor="black")
plt.show()

# 練習用の切り抜きを、クラスごとに6枚ずつ見る
fig, axes = plt.subplots(4, 6, figsize=(9, 6.2))
for k in range(4):
    for j in range(6):
        axes[k, j].imshow(Xtr[ytr == k][j].permute(1, 2, 0))
        axes[k, j].axis("off")
    axes[k, 0].set_title(class_names[k], loc="left")
plt.show()
```

`(40, 3, 64, 64)`、`(60, ...)`、`(120, ...)` と出ます。白黒にした画像も、`resnet18` が受け取れるように、3つの色に同じ値を入れて、色付きと同じ形（色3つ）にしています。`plt.Rectangle` は、長方形を描く部品で、`ax.add_patch` で図に足します（図を描くためだけのコードなので、細かく読まなくても構いません）。

次に、前処理です。`resnet18` と同じように、色ごとに ImageNet の平均を引いて、標準偏差で割ります。ただし、計算を速くするため、224×224 には拡大せず、64×64 のまま渡します（`resnet18` は、最後の層の手前で、画像全体の平均を取るので、224 と違う大きさでも動きます。ただし、学習のときと大きさが違うので、そのぶん、成績が少し落ちるかもしれません）。

```python
mean = torch.tensor([0.485, 0.456, 0.406]).view(1, 3, 1, 1)
std = torch.tensor([0.229, 0.224, 0.225]).view(1, 3, 1, 1)

def prepare(x):
    """0〜1 の画像（枚数×3×高さ×幅）を、ImageNet と同じ平均・標準偏差で揃える"""
    return (x - mean) / std

print(prepare(Xtr).shape)
```

`.view(1, 3, 1, 1)` は、3つの数を「枚数1×色3×高さ1×幅1」の形にする書き方です。こうしておくと、`x - mean` で、色ごとに、どの画素からも同じ数が引かれます。

`resnet18` を読み込み直し、**全部の重みを固定して**（`requires_grad = False`）、最後の層 `fc` だけを、新しい `nn.Linear(512, 4)` に取り替えます。`requires_grad = False` は、「この重みは、`backward()` で勾配を求めず、学習で変えない」という印です。あとから作った `fc` は、初期の状態で `requires_grad = True` なので、これだけが学習されます。

```python
torch.manual_seed(0)
model = models.resnet18(weights=weights)
for p in model.parameters():
    p.requires_grad = False                 # すべて固定する
model.fc = nn.Linear(512, 4)                # 最後の層を、4クラス用に取り替える

trainable = sum(p.numel() for p in model.parameters() if p.requires_grad)
print(count_params(model), trainable)
```

全体は `11178564` 個で、そのうち学習される（固定されていない）のは `2052` 個（`512×4 + 4`）です。第8回「画像の分類」の CNN（`1898` 個）と同じくらいの数だけを学習します。

固定した層は、学習中ずっと同じ計算をするだけです。毎回同じ画像を入れるので、出てくる数も毎回同じです。そこで、**固定した部分の出力を、先に1回だけ計算して取っておけば**、学習を速くできます。最後の層の手前の出力（512個の数）を、画像ごとに計算します。

```python
def extract(model, x):
    """最後の層を取り除いた resnet18 で、画像から 512 個の特徴量を取り出す"""
    body = nn.Sequential(*list(model.children())[:-1], nn.Flatten())   # fc 以外をつなぐ
    body.eval()
    with torch.no_grad():
        return body(x)

Ftr = extract(model, prepare(Xtr))
Fva = extract(model, prepare(Xva))
Fte = extract(model, prepare(Xte))
print(Ftr.shape)
```

`model.children()` は、モデルを作っている部品（層のまとまり）を、前から順に取り出します。`list(...)[:-1]` で、最後の部品（`fc`）を除いたリストにし、前に付けた `*` で、リストの中身を1つずつ `nn.Sequential` に渡します（`nn.Sequential(a, b, c)` と書いたのと同じになります）。`nn.Flatten()` は、出力を、画像ごとに1列の数の並びにします。

`body.eval()` は、必ず要ります。`resnet18` の中には、**BatchNorm**（バッチ正規化）という層があります。この層は、学習のモード（`train()`）では、そのとき入れたミニバッチの平均と標準偏差を使って計算し、さらに、中に覚えている平均と標準偏差も書き換えます。`requires_grad = False` は、重みを学習で変えないようにするだけで、このふるまいは止めません。評価のモード（`eval()`）にすると、ImageNet で学習したときに覚えた平均と標準偏差を使い、書き換えもしないので、同じ画像からは、いつも同じ特徴量が出ます。

`torch.Size([40, 512])` と出ます。これを、新しい最後の層に入れて、学習します。下のコードの `F.cross_entropy` は、第6回「PyTorch で分類」の `nn.CrossEntropyLoss` と同じ損失を計算する関数です（`F` は、準備のセルで `torch.nn.functional` に付けた短い名前です）。`torch.randperm(n)` は、`0` から `n - 1` までの番号を、ばらばらの順に並べたもので、毎エポック、画像を取り出す順番を混ぜるのに使います。

```python
def accuracy(layer, features, labels):
    with torch.no_grad():
        return (layer(features).argmax(dim=1) == labels).float().mean().item()

def train_head(F_tr, y_tr, epochs=30, lr=0.01, seed=0):
    """512個の特徴量から4クラスに分ける最後の層だけを、Adam で学習する"""
    torch.manual_seed(seed)
    head = nn.Linear(512, 4)
    optimizer = torch.optim.Adam(head.parameters(), lr=lr)
    for epoch in range(epochs):
        order = torch.randperm(len(y_tr))
        for i in range(0, len(order), 16):          # ミニバッチ16枚ずつ
            idx = order[i:i + 16]
            loss = F.cross_entropy(head(F_tr[idx]), y_tr[idx])
            optimizer.zero_grad()
            loss.backward()
            optimizer.step()
    return head

head = train_head(Ftr, ytr)
print("練習用", round(accuracy(head, Ftr, ytr), 3), "検証用", round(accuracy(head, Fva, yva), 3))
```

練習用の正解率は `1.0`、検証用は `0.9` ほどです。40枚で学習した最後の層だけで、練習用とは別の場所の切り抜きを、9割当てました。

比べるために、同じ40枚で、小さな CNN（第8回「画像の分類」の CNN と同じ層の並びで、入力を3チャンネルに、プーリングの区画を 4×4 にしたもの）を、**一から**学習します。

```python
def make_small_cnn():
    return nn.Sequential(
        nn.Conv2d(3, 8, 3, padding=1), nn.ReLU(), nn.MaxPool2d(4),
        nn.Conv2d(8, 16, 3, padding=1), nn.ReLU(), nn.MaxPool2d(4),
        nn.Flatten(), nn.Linear(16 * 4 * 4, 4))

def train_scratch(X_tr, y_tr, epochs=30, lr=0.01, seed=0):
    """小さな CNN を、一から学習する（同じ 30 エポック、Adam、ミニバッチ16枚）"""
    torch.manual_seed(seed)
    net = make_small_cnn()
    optimizer = torch.optim.Adam(net.parameters(), lr=lr)
    for epoch in range(epochs):
        order = torch.randperm(len(y_tr))
        for i in range(0, len(order), 16):
            idx = order[i:i + 16]
            loss = F.cross_entropy(net(X_tr[idx]), y_tr[idx])
            optimizer.zero_grad()
            loss.backward()
            optimizer.step()
    return net

scratch = train_scratch(prepare(Xtr), ytr)
print("練習用", round(accuracy(scratch, prepare(Xtr), ytr), 3),
      "検証用", round(accuracy(scratch, prepare(Xva), yva), 3), "重みの数", count_params(scratch))
```

64×64 の画像は、`MaxPool2d(4)` を2回通ると 4×4 になるので、最後の全結合層への入力は `16 × 4 × 4 = 256` 個です。重みの数は `2420` で、転移学習で学習する `2052` 個と同じくらいです。一から学習した CNN の検証用の正解率は `0.733` ほどで、転移学習の `0.9` より低いです（練習用は、どちらも `1.0` で、40枚は覚えています）。この CNN は、40枚の中の模様を覚えただけで、別の場所では、あまり当たりません。学習済みの `resnet18` は、大量の写真で「形や模様の見分け方」を学んでいるので、最後の層を少し学習するだけで、それを使えます。

### やってみよう

色付きのままだと、どうなるでしょうか。`Xtr, ytr = make_crops(0, 10, seed=0)` などの3行に、それぞれ `gray=False` を足して（`make_crops(0, 10, seed=0, gray=False)` のように）、そのセルから、上の CNN のセルまでを、順に動かし直してみましょう。転移学習の検証用は `0.867` ほど、一から学習した CNN は `0.917` ほどで、CNN のほうが高くなります。色だけで見分けられる問題なら、40枚でも、小さな CNN で十分に当たり、学習済みのよさは出ません。学習済みのモデルが役に立つのは、形や模様のような、少ない画像からは学びにくい手がかりが要る問題です。見たら、`gray=False` を消して、そのセルから順に動かし直しておきます。

## 確かめ用で、1回だけ測る

ここまで、比べるのには検証用だけを使いました。この比べ方で、転移学習のほうを選んだので、選んだ1つだけを、確かめ用で1回だけ測ります。あわせて、**特徴量を先に計算するやり方が、モデル全体を通した結果と同じか**も確かめます。学習した最後の層を `model.fc` に入れ、`model` 全体に、切り抜きの画像を通します。

```python
model.fc = head                      # 学習した最後の層を、モデルに戻す
model.eval()
with torch.no_grad():
    pred = model(prepare(Xte)).argmax(dim=1)
print("モデル全体で、確かめ用", round((pred == yte).float().mean().item(), 3))
print("特徴量から、確かめ用  ", round(accuracy(head, Fte, yte), 3))
```

どちらも同じ `1.0` が出て、特徴量を先に計算するやり方が、モデル全体を通した結果と合うことが分かります。`model.eval()` は、BatchNorm を評価のモードにするために書いています。学習のモードのまま計算すると、2つの結果は合わなくなります（この回では、`extract` の中の `body` が `model` と同じ層を使っていて、`body.eval()` で、もう評価のモードになっています。そのため、ここで `model.eval()` を書き忘れても結果は変わりませんが、測る前には必ず書く、と決めておくのが安全です）。

確かめ用の120枚は、すべて当たりました。ただし、この値は、割り引いて読む必要があります。

- 切り抜きは、どれも、たった2枚の写真から取っています。練習用・検証用・確かめ用は、写真の中の場所は違いますが、同じ建物、同じ木、同じ花です。別の寺や、別の花の写真で、同じくらい当たるとは限りません
- 確かめ用の切り抜きは、狭い範囲から30枚ずつ取っているので、互いに重なり合っています。120枚あっても、中身の違う画像が120枚あるわけではありません
- この例（クラスの決め方、白黒にすること、範囲の分け方）は、書く途中で、確かめ用の結果も見て作り直しました（最初の作り方では、写真の上半分と下半分をクラスにしていましたが、検証用と確かめ用で、結果が大きく食い違ったためです）。そのため、ここでの確かめ用は、厳密には「一度も見ずに残しておいたデータ」ではありません

本当に使うときは、写真を何枚も集め、**写真ごと**に、練習用・検証用・確かめ用に分けます。このあとの例題では、確かめ用は使いません（比べるのは、検証用で行います）。

### やってみよう

`train_head(Ftr, ytr)` の `epochs=30` を `5` や `100` に変えて、検証用の正解率がどう変わるか見ましょう（`train_head(Ftr, ytr, epochs=5)` のように書きます。`5` で `0.883`、`100` で `0.9` ほどで、あまり変わりません）。変えたら、元に戻しておきます。

## 特徴量で、似た画像を探す

最後の層の手前の、512個の数は、その画像の**特徴**を表す数の並び（**ベクトル**）だと考えられます。似た画像は、似たベクトルになるはずです。練習用の40枚から1枚を選び、検証用の60枚の中から、**ベクトルの向きが近い**（コサイン類似度が高い）ものを探してみます。コサイン類似度は、2つのベクトルの向きがどれだけ揃っているかを、-1〜1 の数で表したもので、長さを 1 に揃えてから内積を取ると求まります。

練習用と検証用は、写真の中の別の場所から取っているので、重なった切り抜き（ほとんど同じ画像）が見つかる、ということはありません。

```python
Fn_tr = F.normalize(Ftr, dim=1)          # 長さを 1 に揃える
Fn_va = F.normalize(Fva, dim=1)
similarity = Fn_tr @ Fn_va.T             # 練習用と検証用の、全部の組のコサイン類似度（40×60）

query = 5
top = similarity[query].topk(4).indices
fig, axes = plt.subplots(1, 5, figsize=(10, 2.3))
axes[0].imshow(Xtr[query].permute(1, 2, 0))
axes[0].set_title("探す画像\n" + class_names[ytr[query]])
for ax, j in zip(axes[1:], top):
    ax.imshow(Xva[j].permute(1, 2, 0))
    ax.set_title(f"{similarity[query, j]:.2f}\n" + class_names[yva[j]])
for ax in axes:
    ax.axis("off")
plt.show()

nearest = similarity.argmax(dim=0)       # 検証用の各画像に、いちばん似ている練習用の1枚
print("いちばん似た1枚が、同じクラスだった割合", round((ytr[nearest] == yva).float().mean().item(), 3))
```

`F.normalize(..., dim=1)` は、各画像のベクトルを、長さ 1 に揃えます。`@` は、第3回「ニューラルネットワークの仕組み」で使った、行列の掛け算です。`.T` で、行と列を入れ替えています。

探す画像（建物）に近い4枚は、すべて同じ「建物」の切り抜きで、類似度は `0.80`〜`0.77` ほどです（グラフの題の数は、類似度です）。検証用の60枚すべてについて、練習用からいちばん似た1枚を探し、そのクラスを答えにすると、`0.9` が当たりました。上の転移学習（検証用 `0.9`）と同じくらいです。最後の層を学習しなくても、特徴量で似た物を探すだけで、分類の代わりになることがあります。

画像の代わりに、**文章**でも同じことができます。文章をベクトルにして、似た文章を探す方法は、第11回「文章をベクトルにする」で扱います。

### やってみよう

`query = 5` を、`query = 15`（木）や `query = 26`（花びら）に変えて、探す画像と、近い4枚を見ましょう。`15` では、近い4枚は同じ「木」ですが、`26` では、近い4枚がすべて「背景」になり、外れます。似ているかどうかは、モデルが学習で身につけた見方で決まるので、人間の見方と合わないこともあります。

## 注意：学習済みモデルの得意・不得意

学習済みモデルを使うときは、次の3つに気をつけます。

**1. 得意・不得意は、学習に使ったデータで決まる。** ImageNet は、ネットから集めた写真が中心で、動物や乗り物など、特定の物の写真が多く入っています。そのため、ImageNet に多い物は得意で、少ない物（地域の文化に固有の物や、医療や顕微鏡の画像など）は、不得意なことがあります。データの偏りは、モデルの偏りになります。

**2. ラベルに無い物は、無理に既存のラベルに当てはめる。** 上の花の写真は、`honeycomb`（ハチの巣）と答えました。1000種類のラベルの中に、この写真にぴったりのものが無く、そのうえ、モデルは「どれでもない」と答える仕組みを持たないためです（`softmax` は、必ず合計が 1 になるように、どれかに確率を割り振ります）。確率が高くても、当たっているとは限りません。「この画像が、ラベルの一覧に入る物か」は、人間が考える必要があります。

**3. ライセンスと利用条件を確かめる。** モデルの重みには、学習に使ったデータとあわせて、使える範囲が決まっていることがあります。研究や授業に使ってよくても、商品に組み込むのは禁止、という場合があります。`torchvision` のドキュメント（モデルの一覧のページ）には、学習済みの重みには、学習に使ったデータから来る条件が付いていることがあり、自分の使い方で使ってよいかは、使う人が確かめる、という趣旨の注意が書いてあります。ImageNet の写真そのものも、研究や教育のための利用を前提に配られています。この回のように、授業や自分の勉強で動かすのとは別に、商品やサービスに組み込むなどのときは、使う前に、モデルと学習データの条件を読み、分からなければ詳しい人に相談しましょう。自分のデータをモデルに通すとき、そのデータを外部に送ってよいかも、確かめましょう（この回の方法は、自分のパソコンや Colab の中だけで計算しています）。

## 例題

### 問1（コードを少し変える）

上の分類では、`resnet18` の前処理（短い辺を256、真ん中を224切り出し）を使いました。寺の写真の、**右半分だけ**を切り出して、`top5(resnet, ...)` にかけ、上位5件を見ましょう。下のコードは、左半分（`temple[:, :320]`、幅640のうち左の320列）の例です（`temple` は、転移学習の節で、寺の写真に付けた名前です）。空のセルで、右半分に変えて動かし、ラベルがどう変わるか見てください。

```python
print(top5(resnet, temple[:, :320]))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「NumPy の初心者です。(427, 640, 3) の配列の、右半分だけを取り出したいです。答えは言わずに、スライスの書き方のヒントを 1 つだけください。」

### 問2（コードを少し変える）

軽いモデル `mobilenet_v3_small` で、転移学習の特徴量を取り出すと、結果は変わるでしょうか。`mobilenet` は、最後に分類する部分が `classifier` という名前で、`resnet18` の `fc` とは形が違います。次のコードは、`mobilenet` の特徴量部分 `features` と、平均を取る `avgpool` を使って、特徴量（576個）を取り出します。空のセルで、`Ftr_m`、`Fva_m` を使って、最後の層 `nn.Linear(576, 4)` を学習し、検証用の正解率を求めて、`resnet18`（`0.9`）と比べてください（`train_head` は、`nn.Linear(512, 4)` に固定されているので、同じ形の関数を、576個用に自分で書き直します）。

```python
def extract_mobilenet(x):
    """mobilenet_v3_small の特徴量（576個）を取り出す"""
    with torch.no_grad():
        return mobilenet.avgpool(mobilenet.features(x)).flatten(1)

Ftr_m = extract_mobilenet(prepare(Xtr))
Fva_m = extract_mobilenet(prepare(Xva))
print(Ftr_m.shape)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。特徴量が 576 個のとき、nn.Linear の引数をどう変えればよいかを知りたいです。答えは言わずに、元の関数のどの数字を変える必要があるかのヒントを 1 つだけください。」

### 問3（自分で書く）

学習に使う画像が少ないほど、転移学習のよさは、はっきりするでしょうか。練習用を、1クラス `3`、`10`、`20` 枚にして（`make_crops(0, n, seed=0)`）、転移学習（`train_head`）と、一から学習した CNN（`train_scratch`）の検証用の正解率を、並べて表示してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。for 文で n を変えながら、同じ手順を繰り返して結果を表示したいです。答えは言わずに、for 文の中で、何を毎回作り直す必要があるかのヒントを 1 つだけください。」

### 問4（自分で書く）

前処理がずれると、どのくらい成績が落ちるでしょうか。画素の値を 0〜1 に直すのを忘れて、0〜255 のまま使ってしまった、とします。`Xtr * 255`、`Xva * 255` を `prepare` に渡して、特徴量の取り出し（`extract`）、最後の層の学習（`train_head`）、検証用の正解率を求め、正しい前処理のとき（`0.9`）と比べてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。前処理を変えた画像で、同じ学習と評価をやり直して、結果を比べたいです。答えは言わずに、どこの関数に、どの画像を渡し直せばよいかのヒントを 1 つだけください。」

## この回のポイント

- 大きなデータで学習済みのモデルは、重みごと公開されていて、`torchvision` で読み込める。自分で一から学習するには、大量の画像と計算が要る。使うときは、学習のときと同じ前処理（大きさ・平均・標準偏差）にそろえる
- 転移学習は、ほかの層を固定して（`requires_grad = False`、BatchNorm があるので `eval()` も）、最後の層だけを取り替えて学習する。この回では、白黒の切り抜き1クラス10枚でも、一から学習した小さな CNN より当たった。ただし、色だけで見分けられる問題では差が出ず、写真2枚から作った小さな実験の結果なので、いつもそうとは限らない
- 最後の層の手前の出力は、画像を表すベクトル（特徴量）として使える。似たベクトルを探せば、似た画像が見つかる
- 学習済みモデルは、学習に使ったデータの偏りを引き継ぐ。ラベルに無い物も、無理に既存のラベルに当てはめる。ライセンスや利用条件も、使う前に確かめる

この回の数は、この教材の動作確認の環境での値です。乱数を固定しても、PyTorch や torchvision のバージョン、学習済みの重みの版、CPU か GPU かで、数が少し変わることがあります。違う数が出ても、傾向（転移学習のほうが、少ない画像で当たる、など）と合っていれば問題ありません。

## 解答

### 問1の解答

```python
print(top5(resnet, temple[:, 320:]))
```

寺の右半分では、`lakeside`（湖畔）が `0.248`、`cliff`（崖）が `0.108`、`promontory`（岬）が `0.105` ほどでした（左半分では `palace` が `0.423`）。右半分には、建物があまり写っておらず、空や木が中心なので、景色のラベルが並びます。切り出す場所で、答えが変わります。確率が小さい（`0.25` ほど）ことも、モデルの自信の低さを表しています。

### 問2の解答

```python
def train_head_m(F_tr, y_tr, epochs=30, lr=0.01, seed=0):
    torch.manual_seed(seed)
    head = nn.Linear(576, 4)
    optimizer = torch.optim.Adam(head.parameters(), lr=lr)
    for epoch in range(epochs):
        order = torch.randperm(len(y_tr))
        for i in range(0, len(order), 16):
            idx = order[i:i + 16]
            loss = F.cross_entropy(head(F_tr[idx]), y_tr[idx])
            optimizer.zero_grad()
            loss.backward()
            optimizer.step()
    return head

head_m = train_head_m(Ftr_m, ytr)
print(round(accuracy(head_m, Fva_m, yva), 3))
```

`0.717` ほどです（`resnet18` は `0.9`）。この例では、小さいモデルの特徴量のほうが、当たりにくい結果になりました。ただし、64×64 の白黒の切り抜きという、学習のときとかなり違う画像での、1回の結果なので、`mobilenet_v3_small` がいつも劣る、とまでは言えません。

### 問3の解答

```python
for n in (3, 10, 20):
    X_small, y_small = make_crops(0, n, seed=0)
    head_n = train_head(extract(model, prepare(X_small)), y_small)
    scratch_n = train_scratch(prepare(X_small), y_small)
    print(n, round(accuracy(head_n, Fva, yva), 3),
          round(accuracy(scratch_n, prepare(Xva), yva), 3))
```

`3` 枚で `0.9` と `0.617`、`10` 枚で `0.9` と `0.733`、`20` 枚で `0.917` と `0.7` ほどです（左が転移学習、右が一から）。転移学習は、1クラス3枚でも `0.9` 当たり、枚数を増やしてもあまり変わりません。一から学習した CNN は、3枚では低く、10枚・20枚でも転移学習に届きません。差がいちばん大きいのは、3枚のときです。ただし、一から学習した CNN が、20枚のほうが10枚より少し下がるなど、枚数を増やしても単調には上がりません。練習用の切り抜きが、ランダムに選ばれるので、その選ばれ方で、値が動くためと考えられます（検証用が60枚なので、1枚の違いで `0.017` 動きます）。

### 問4の解答

```python
F_tr_255 = extract(model, prepare(Xtr * 255))
F_va_255 = extract(model, prepare(Xva * 255))
head_255 = train_head(F_tr_255, ytr)
print(round(accuracy(head_255, F_va_255, yva), 3))
```

`0.65` ほどです。正しい前処理のとき（`0.9`）より、はっきり下がりました。最後の層は、ずれた前処理の特徴量に合わせて学習し直していますが、固定した `resnet18` の部分は、0〜1 の画像を ImageNet の平均・標準偏差で揃えた数が入ってくる前提で学習されているので、255 倍の数からは、役に立つ特徴量が出にくくなる、と読めます。ただし、この小さな実験の1回の結果です（なお、0〜1 には直したうえで、平均・標準偏差で揃えるのだけを忘れた場合（`prepare(Xtr)` の代わりに `Xtr` をそのまま `extract` に渡す）は、この例では `0.883` ほどで、差は小さくなりました。ずれ方によって、落ち方は違います）。

次の回：第10回「写真の中の物を見つける」
