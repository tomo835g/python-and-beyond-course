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

# 教材5「ディープラーニングの基本と AI の使い方」第1部 第8回　画像の分類

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/08_image_classification.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 画像が「高さ×幅×色」の数の並びであることと、畳み込み（小さなフィルターを滑らせる計算）が何をしているかを、手で計算して説明できる
- `nn.Conv2d` と `nn.MaxPool2d` で、小さな畳み込みニューラルネットワーク（CNN）を作り、全結合の網と、正解率・重みの数・画像をずらしたときの成績で比べられる
- 間違えた画像を並べて見る、混同行列を作る、学習したフィルターを図にする、といった形で、モデルの中身と間違い方を確かめられる

## 先に済ませておく回

- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」
- 教材5 第1部 第3回「ニューラルネットワークの仕組み」
- 教材5 第1部 第5回「PyTorch の基本」
- 教材5 第1部 第6回「PyTorch で分類」
- 教材5 第1部 第7回「うまく学習させるコツ」

第6回「PyTorch で分類」と第7回「うまく学習させるコツ」では、8×8 画素の手書き数字を、**全結合の網**（隠れ層のすべての素子が、入力のすべての数とつながっている網）で分類しました。そのとき、8×8 の画像は、64個の数を**1列に並べて**入力しました。この回では、「画像は、縦と横に並んだものだ」という性質を使う網、**畳み込みニューラルネットワーク**（CNN）を作り、全結合の網と比べます。

画像を数として扱うこと自体は、教材4 第12回「画像を数として扱う」にも出てきます。この回は1本で完結するように、必要なところは、もう一度説明します。

この回の結果は、すべて CPU で、数十秒以内に動きます。ただし、手書き数字は小さく素直なデータなので、全結合の網でも、すでにかなりうまくいきます。CNN が「いつも大きく勝つ」ところまでは、この回の小さな実験では見えません。見えた差は、この回の環境での値として、控えめに受け取ってください。

## 準備：データと学習の道具

まず、必要なものを読み込み、グラフで日本語を使う準備をします（数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import torch
from torch import nn
from torch.utils.data import TensorDataset, DataLoader
from sklearn.datasets import load_digits
from sklearn.model_selection import train_test_split
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

print(torch.__version__)
```

バージョンの数字は、環境によって違います。

## 画像は数の並び

`load_digits` のデータには、64個を1列に並べたもの（`digits.data`）のほかに、8×8 の形のまま持っている `digits.images` もあります。こちらを使います。

```python
digits = load_digits()
images = digits.images / 16.0        # 画素の値は 0〜16 なので、16 で割って 0〜1 にする
labels = digits.target               # 正解の数字（0〜9）
print(images.shape, labels.shape)

print(labels[0])
print(np.round(images[0], 2))
```

`(1797, 8, 8) (1797,)` と出ます。1797枚の画像があり、1枚は、縦8×横8 の数の表です。`images[0]` の中身（数字の `0`）を見ると、`0` の所が背景（白）、大きい数が、濃く書かれた所です。

白黒（濃淡だけ）の画像は、**高さ×幅**の表1枚で表せます。カラーの画像は、赤・緑・青の3枚の表を重ねた、**高さ×幅×3**の数の並びです。この「重ねた1枚1枚」を**チャンネル**と呼びます。白黒ならチャンネルは1つ、カラーなら3つです。このあと CNN に入れるときは、チャンネルの数を、画像の形の中に、はっきり書きます。

```python
fig, axes = plt.subplots(1, 8, figsize=(10, 1.8))
for i, ax in enumerate(axes):
    ax.imshow(images[i], cmap="gray_r")
    ax.set_title(f"正解 {labels[i]}")
    ax.axis("off")
plt.show()
```

### やってみよう

`ax.imshow(images[i], ...)` の `images[i]` を `images[i + 100]` に、`labels[i]` を `labels[i + 100]` に変えて、別の8枚を見てみましょう。見たら、元に戻しておきます。

## データを3つに分けて、学習の道具を用意する

第6回「PyTorch で分類」と同じ分け方（練習用60%・検証用20%・確かめ用20%）で分けます。違うのは、画像を `(枚数, チャンネル数, 高さ, 幅)` の形にすることです。PyTorch の畳み込みは、この順で受け取ります。`a[:, None]` は、`a` の2番目の位置に、長さ1の軸を1つ足す書き方です。

```python
X_train, X_rest, y_train, y_rest = train_test_split(
    images, labels, test_size=0.4, random_state=0, stratify=labels)
X_val, X_test, y_val, y_test = train_test_split(
    X_rest, y_rest, test_size=0.5, random_state=0, stratify=y_rest)

def to_image(arr):
    """(枚数, 8, 8) の配列を、(枚数, 1, 8, 8) のテンソルにする"""
    return torch.tensor(arr[:, None], dtype=torch.float32)

def to_label(arr):
    return torch.tensor(arr, dtype=torch.long)

Xtr, Xva, Xte = to_image(X_train), to_image(X_val), to_image(X_test)
ytr, yva, yte = to_label(y_train), to_label(y_val), to_label(y_test)
print(Xtr.shape, Xva.shape, Xte.shape)

def make_loader(X, y):
    """ミニバッチ64枚ずつで取り出す DataLoader を作る（混ぜ方の乱数は固定）"""
    return DataLoader(TensorDataset(X, y), batch_size=64, shuffle=True,
                      generator=torch.Generator().manual_seed(0))

train_loader = make_loader(Xtr, ytr)
```

`torch.Size([1078, 1, 8, 8])`、`[359, 1, 8, 8]`、`[360, 1, 8, 8]` と出ます。

次は、評価と学習の関数です。`evaluate` は第7回「うまく学習させるコツ」と同じです。`fit` は、第7回の `fit` から、この回で使わない引数（`weight_decay`、`patience`、SGD の選択）を外し、最適化は Adam だけにしたものです。

```python
def evaluate(model, X, y):
    """損失と正解率を返す"""
    model.eval()
    with torch.no_grad():
        logits = model(X)
        loss = nn.functional.cross_entropy(logits, y).item()
        accuracy = (logits.argmax(dim=1) == y).float().mean().item()
    return loss, accuracy

def fit(model, loader, X_val, y_val, epochs=30, lr=0.01):
    """Adam で学習して、エポックごとの（練習用の損失, 検証用の損失, 検証用の正解率）を返す"""
    loader.generator.manual_seed(0)                # 混ぜ方の乱数を、最初の状態に戻す
    optimizer = torch.optim.Adam(model.parameters(), lr=lr)
    loss_fn = nn.CrossEntropyLoss()
    history = []
    for epoch in range(epochs):
        model.train()
        total, count = 0.0, 0
        for xb, yb in loader:
            loss = loss_fn(model(xb), yb)
            optimizer.zero_grad()
            loss.backward()
            optimizer.step()
            total += loss.item() * len(yb)
            count += len(yb)
        val_loss, val_acc = evaluate(model, X_val, y_val)
        history.append((total / count, val_loss, val_acc))
    return history

def count_params(model):
    """モデルの重み（パラメータ）の数。sum( ... for p in ... ) は、for の各回の値を足し合わせる書き方"""
    return sum(p.numel() for p in model.parameters())
```

## 全結合の網で分類する

まず、これまでの全結合の網です。`nn.Flatten()` は、`(枚数, 1, 8, 8)` の画像を、`(枚数, 64)` の1列に並べ直す層です。そのあとは、第6回「PyTorch で分類」と同じ、`Linear`・`ReLU`・`Linear` です。隠れ層の素子は32個にします。

```python
def make_mlp(hidden=32):
    return nn.Sequential(
        nn.Flatten(),                  # 8×8 の画像を、64個の1列にする
        nn.Linear(64, hidden),
        nn.ReLU(),
        nn.Linear(hidden, 10),
    )

torch.manual_seed(0)
mlp = make_mlp()
history_mlp = fit(mlp, train_loader, Xva, yva)
print("重みの数：", count_params(mlp))
print("検証用の損失と正解率：", [round(v, 3) for v in evaluate(mlp, Xva, yva)])
```

重みの数は `2410`、検証用の正解率は `0.967` ほどです。

1列に並べるということは、「どの画素が、どの画素の隣か」という情報を、網に教えていないことになります。網から見ると、64個の入力は、ただの64個の数で、並び順に意味はありません。それを確かめるために、**64個の画素の並びを、全部の画像で同じ順番に、ぐちゃぐちゃに入れ替えて**学習してみます。

```python
perm = np.random.default_rng(0).permutation(64)       # 0〜63 を並べ替えた順番（全部の画像で同じ）

def scramble(X):
    """画素の並びを、全部の画像で同じ順番に入れ替える（形は元と同じ）"""
    return X.reshape(len(X), 64)[:, perm].reshape(-1, 1, 8, 8)

scr_loader = make_loader(scramble(Xtr), ytr)
torch.manual_seed(0)
mlp_scr = make_mlp()
history_scr = fit(mlp_scr, scr_loader, scramble(Xva), yva)
print("並べ替えた画像での、検証用の正解率：", round(history_scr[-1][2], 3))
```

`0.969` ほどで、並べ替えない場合（`0.967`）とほとんど変わりません。人間には何の画像か分からなくなっても、全結合の網には、関係がないのです。1層目の重みの並びを、画素と同じ順番に入れ替えれば、並べ替える前とまったく同じ計算になるからです（少し違う数が出るのは、重みの初期値の乱数との組み合わせが変わるためです）。これは、全結合の網が、画像の**隣どうしの関係**を使っていない、ということです。

```python
fig, axes = plt.subplots(1, 2, figsize=(4, 2.2))
axes[0].imshow(Xva[0, 0], cmap="gray_r")
axes[0].set_title("元の画像")
axes[1].imshow(scramble(Xva[:1])[0, 0], cmap="gray_r")
axes[1].set_title("並べ替えた画像")
for ax in axes:
    ax.axis("off")
plt.show()
```

### やってみよう

`perm = np.random.default_rng(0).permutation(64)` の `0` を `1` に変えて（別の並べ替えになります）、そこから下のセルを動かし直して、正解率を見てみましょう。並べ替え方が変わっても、`0.98` ほど（`0.981`）で、並べ替えない場合と大きくは変わりません。見たら、`0` に戻して、動かし直しておきます。

## 畳み込み：小さなフィルターを滑らせる

画像の隣どうしの関係を使う方法が、**畳み込み**です。小さな数の表（**フィルター**、または**カーネル**）を用意して、画像の上を、1つずつずらしながら滑らせます。各位置で、フィルターと、画像の同じ大きさの部分を、重なった数どうしで掛け合わせて、全部足します。その1つの数が、その位置での出力になります。

まず、数の計算を手でやってみます。`convolve` は、2次元の画像 `img` に、フィルター `kernel` を滑らせる関数です。`np.pad` は、画像の周りに、`0` を足して広げます。

```python
def convolve(img, kernel, padding=0, stride=1):
    """画像にフィルターを滑らせた結果を返す（畳み込みの手計算版）"""
    img = np.pad(img, padding)                       # 周りに 0 を padding 個ずつ足す
    kh, kw = kernel.shape
    out_h = (img.shape[0] - kh) // stride + 1
    out_w = (img.shape[1] - kw) // stride + 1
    out = np.zeros((out_h, out_w))
    for i in range(out_h):
        for j in range(out_w):
            part = img[i * stride : i * stride + kh, j * stride : j * stride + kw]   # 重なる部分
            out[i, j] = np.sum(part * kernel)                                         # 掛けて、全部足す
    return out
```

縦の線に反応するフィルターを作ります。真ん中の列が `2`、両脇が `-1` で、「真ん中が濃く、両脇が薄い」ときに、大きな値が出ます。数字の `1` の画像にかけてみます。

```python
vertical = np.array([[-1, 2, -1],
                     [-1, 2, -1],
                     [-1, 2, -1]], dtype=float)
horizontal = vertical.T                # 転置（行と列を入れ替え）すると、横の線のフィルターになる

idx_one = int(np.where(y_train == 1)[0][0])        # 練習用の中で、最初の「1」の番号
img = X_train[idx_one]
out_v = convolve(img, vertical)
out_h = convolve(img, horizontal)
print(img.shape, out_v.shape)
print("出力の最大：縦線", round(out_v.max(), 2), "横線", round(out_h.max(), 2))

fig, axes = plt.subplots(1, 3, figsize=(8, 2.8))
axes[0].imshow(img, cmap="gray_r")
axes[0].set_title("元の画像（数字の 1）")
for ax, data, title in zip(axes[1:], (out_v, out_h), ("縦線のフィルター", "横線のフィルター")):
    ax.imshow(data, cmap="RdBu_r", vmin=-3, vmax=3)    # 2枚を同じ目盛りで。赤：正、青：負
    ax.set_title(title)
for ax in axes:
    ax.axis("off")
plt.show()
```

`(8, 8) (6, 6)` と出ます。3×3 のフィルターは、8×8 の画像の上を、横に6か所、縦に6か所動けるので、出力は 6×6 です。出力の2枚は、同じ目盛りの色で描いています（赤が正の大きな値、青が負の値、白が `0` 付近）。図の真ん中（縦線のフィルター）では、数字の `1` の縦の線に沿って、赤い列が出ます（最大 `2.75`）。線のすぐ脇は、「真ん中が薄く、脇が濃い」形になるので、青になります。右（横線のフィルター）は、全体に白っぽく（最大 `0.69`）、縦の線には、ほとんど反応しません。数字の形によって、どの向きの線がどこにあるかが、このような「特徴の地図」（**特徴マップ**）で分かります。

出力の大きさは、画像の大きさ `n`、フィルターの大きさ `k`、周りに足す幅（**パディング**）`p`、動かす幅（**ストライド**）`s` から、`(n + 2p - k) // s + 1` で決まります（`//` は、割り算の整数部分です）。

```python
print(convolve(img, vertical, padding=0).shape)               # そのまま
print(convolve(img, vertical, padding=1).shape)               # 周りに 0 を1周足す
print(convolve(img, vertical, padding=1, stride=2).shape)     # 2つずつ飛ばして滑らせる
```

`(6, 6)`、`(8, 8)`、`(4, 4)` と出ます。3×3 のフィルターで、`padding=1` にすると、出力の大きさが、入力と同じ 8×8 に保たれます。`stride=2` にすると、出力は、ほぼ半分の大きさになります。

PyTorch の `nn.Conv2d` は、この計算を、フィルターの数字も学習で決めながら、まとめてやる層です。同じフィルターを渡して、手計算と同じ結果になることを確かめます。ただし、縦線のフィルターは、上下を逆にしても左右を逆にしても同じ形なので、「重ねる向き」の違いが確かめられません。そこで、乱数で作った、向きのはっきりしない 3×3 のフィルター `kernel` を使います。`nn.Conv2d(1, 1, 3)` の `1, 1` は、入力のチャンネル数と、出力のチャンネル数（フィルターの数）、`3` は、フィルターの大きさです。

```python
kernel = np.random.default_rng(0).normal(size=(3, 3))           # 乱数で作った 3×3 のフィルター

conv = nn.Conv2d(1, 1, kernel_size=3, bias=False)               # 入力1チャンネル、フィルター1つ、3×3
with torch.no_grad():
    conv.weight[:] = torch.tensor(kernel, dtype=torch.float32)    # フィルターの数を、手で入れる
x = torch.tensor(img[None, None], dtype=torch.float32)            # (1, 1, 8, 8) の形にする
out_torch = conv(x)[0, 0].detach().numpy()
print(conv.weight.shape)
print("手計算と同じか：", np.allclose(out_torch, convolve(img, kernel), atol=1e-5))
print("上下左右を逆にしたフィルターと同じか：", np.allclose(out_torch, convolve(img, kernel[::-1, ::-1]), atol=1e-5))
```

`conv.weight` の形は `torch.Size([1, 1, 3, 3])`（フィルターの数、入力のチャンネル数、高さ、幅）です。`np.allclose` は、2つの配列の数が、ほぼ全部同じかを調べる関数です。1つ目は `True`、2つ目は `False` と出ます（`kernel[::-1, ::-1]` は、行の順と列の順を、両方とも逆にしたものです）。

つまり、PyTorch の `nn.Conv2d` は、ここで書いたように、フィルターを**そのままの向きで**重ねて、掛けて足しています。実は、数学で「畳み込み」と呼ぶ計算は、フィルターを上下左右に逆にしてから重ねるもので、逆にしないこの計算は、正しくは**相互相関**と呼ばれます。ディープラーニングでは、慣例で、どちらも「畳み込み」と呼びます。フィルターの数は学習で決まるので、逆にしてもしなくても、学べることは変わらないためです。

フィルターが1つだと、1種類の特徴しか取れません。そこで、`nn.Conv2d(1, 8, 3)` のように、**フィルターを何個も**用意します。8個なら、出力は、特徴マップ8枚（**チャンネル8つ**）になります。2層目の畳み込みは、前の層の8枚をまとめて入力にするので、`nn.Conv2d(8, 16, 3)` のように、入力のチャンネル数が `8` になります。

### やってみよう

`out_h = convolve(img, horizontal)` を、数字の `7` の画像にかけたものに変えてみましょう。`idx_seven = int(np.where(y_train == 7)[0][0])` で番号を探して、`out_h = convolve(X_train[idx_seven], horizontal, padding=1)` にして、そのセルを動かし直します（元の画像と縦線の図は `1` のままです）。この `7` は、いちばん上の行に横棒があるので、`padding=1` にしないと、フィルターの真ん中を横棒に合わせられません。横線のフィルターの図の、いちばん上の行と、真ん中あたり（この `7` には、途中にも横の線があります）に、赤い所が出ます（絵の出方は、書き方によって変わります）。見たら、`out_h = convolve(img, horizontal)` に戻して、動かし直しておきます。

## プーリング：小さく縮める

畳み込みのあとに、よく**プーリング**を入れます。特徴マップを、小さな区画に分けて、それぞれの区画を1つの数にまとめて、マップを小さくする操作です。**最大プーリング**（`nn.MaxPool2d`）は、区画の中の最大の値を取ります。

```python
a = torch.tensor([[1., 3., 2., 0.],
                  [4., 2., 1., 1.],
                  [0., 1., 5., 2.],
                  [2., 0., 3., 4.]]).reshape(1, 1, 4, 4)      # (枚数, チャンネル, 高さ, 幅)
pool = nn.MaxPool2d(2)                                          # 2×2 の区画ごとに、最大を取る
print(pool(a)[0, 0])
```

`tensor([[4., 2.], [2., 5.]])` と出ます。4×4 が 2×2 に縮み、左上の区画（`1, 3, 4, 2`）なら `4` が残ります。プーリングには、次の2つの働きがあります。

- 特徴マップが小さくなり、あとの層の計算と重みが減る
- 特徴が、区画の中で少し動いても、出力が変わりにくくなる（少しのずれに強くなる）

## 小さな CNN を作って学習する

畳み込みとプーリングを使って、小さな CNN を作ります。構成は、次のとおりです。

- 畳み込み（フィルター8個、3×3、`padding=1`）→ ReLU → 最大プーリング（8×8 が 4×4 に）
- 畳み込み（フィルター16個、3×3、`padding=1`）→ ReLU → 最大プーリング（4×4 が 2×2 に）
- 1列に並べて（16枚×2×2 = 64個）、全結合の層で10個の出力にする

```python
def make_cnn(c1=8, c2=16):
    return nn.Sequential(
        nn.Conv2d(1, c1, kernel_size=3, padding=1),    # (1, 8, 8) → (c1, 8, 8)
        nn.ReLU(),
        nn.MaxPool2d(2),                               # → (c1, 4, 4)
        nn.Conv2d(c1, c2, kernel_size=3, padding=1),   # → (c2, 4, 4)
        nn.ReLU(),
        nn.MaxPool2d(2),                               # → (c2, 2, 2)
        nn.Flatten(),                                  # → c2 × 2 × 2 個の1列
        nn.Linear(c2 * 4, 10),
    )

# 画像1枚を通して、各層の出力の形を見る
cnn_demo = make_cnn()
x = Xtr[:1]
for layer in cnn_demo:
    x = layer(x)
    print(layer.__class__.__name__, tuple(x.shape))     # 層の種類の名前と、出力の形
```

形は、`Conv2d (1, 8, 8, 8)`、`ReLU (1, 8, 8, 8)`、`MaxPool2d (1, 8, 4, 4)`、`Conv2d (1, 16, 4, 4)`、`ReLU (1, 16, 4, 4)`、`MaxPool2d (1, 16, 2, 2)`、`Flatten (1, 64)`、`Linear (1, 10)` と変わっていきます（先頭の `1` は枚数）。

第7回「うまく学習させるコツ」の流れで、そのまま学習します。重みの数は、全結合の網（`2410`）と同じくらいか、少し少なくなるようにしてあります。

重みの数は、層ごとに、次のように数えられます（バイアスは、出力1つにつき1個）。

- 1層目の畳み込み：フィルター8個 ×（入力1チャンネル × 3 × 3）＋ バイアス8個 ＝ 80
- 2層目の畳み込み：フィルター16個 ×（入力8チャンネル × 3 × 3）＋ バイアス16個 ＝ 1168
- 最後の全結合：64 × 10 ＋ 10 ＝ 650

合わせて `1898` です。畳み込みの重みの数は、フィルターの大きさとチャンネル数だけで決まり、画像の大きさには関係しません。同じフィルターを、画像のどの位置でも使い回すからです。全結合の網は、`64 × 32 + 32 = 2080` と `32 × 10 + 10 = 330` で `2410` です。

```python
torch.manual_seed(0)
cnn = make_cnn()
history_cnn = fit(cnn, train_loader, Xva, yva)
print("重みの数：", count_params(cnn))
print("検証用の損失と正解率：", [round(v, 3) for v in evaluate(cnn, Xva, yva)])
```

重みの数は `1898`、検証用の正解率は `0.989` ほどです。全結合の網（`2410` 個で `0.967`）より、少ない重みで、少し良い値になりました。学習の様子を、検証用の損失で比べます。

```python
fig, axes = plt.subplots(1, 2, figsize=(10, 3.5))
for hist, name, color in ((history_mlp, "全結合の網", "gray"), (history_cnn, "CNN", "red")):
    axes[0].plot(range(1, 31), [h[0] for h in hist], color=color, label=name)
    axes[1].plot(range(1, 31), [h[1] for h in hist], color=color, label=name)
axes[0].set_title("練習用の損失")
axes[1].set_title("検証用の損失")
for ax in axes:
    ax.set_xlabel("エポック")
    ax.legend()
plt.show()
```

最後には、CNN のほうが、練習用の損失も、検証用の損失も、低くなっています。ただし、検証用は359枚なので、正解率の差の `0.022` は、およそ8枚分です。乱数（初期値）を変えて学習し直すと、数は変わります（この環境で、初期値を4通り試すと、全結合の網が `0.967〜0.978`、CNN が `0.975〜0.989` でした）。CNN のほうが良い向きに出ましたが、差は小さいので、「この小さなデータでは、少し良い」くらいに受け取ります。

### やってみよう

`cnn = make_cnn()` を `cnn = make_cnn(4, 8)` に変えて（フィルターを、4個と8個に減らす）、このセルを動かし直しましょう。`count_params` が `666` になり、検証用の正解率は `0.961` ほどです。重みが約3分の1でも、全結合の網（`0.967`）に近い値が出ます。見たら、`make_cnn()` に戻して、動かし直しておきます（あとで `cnn` を使います）。

## 実例：画像を少しずらしたら、当たるか

実際の写真では、写したい物の位置は、毎回少しずつ違います。畳み込みは、同じフィルターを、画像の全体に滑らせるので、物の位置が少しずれても、同じ特徴を（ずれた位置に）取れます。ただし、この回の CNN の最後は全結合の層で、2×2 の位置ごとに別の重みを持つので、ずれに強いかどうかは、試してみないと分かりません。確かめます。検証用の画像を、横に1画素ずらして（右へ1つ。はみ出した分は捨て、空いた所は `0`（白）にして）、そのまま同じモデルに見せます。学習のときには、ずらした画像は見せていません。

```python
def shift(X, dx, dy):
    """画像を、右に dx 画素、下に dy 画素ずらす（はみ出した分は捨て、空いた所は 0）"""
    out = torch.zeros_like(X)
    h, w = X.shape[2], X.shape[3]
    out[:, :, max(dy, 0) : h + min(dy, 0), max(dx, 0) : w + min(dx, 0)] = \
        X[:, :, max(-dy, 0) : h + min(-dy, 0), max(-dx, 0) : w + min(-dx, 0)]
    return out

for name, model in (("全結合の網", mlp), ("CNN", cnn)):
    row = [round(evaluate(model, shift(Xva, dx, 0), yva)[1], 3) for dx in (-2, -1, 0, 1, 2)]
    print(name, row)
```

左から、左に2・左に1・ずらさない・右に1・右に2 のときの、検証用の正解率です。

| モデル | 左に2 | 左に1 | ずらさない | 右に1 | 右に2 |
|---|---|---|---|---|---|
| 全結合の網 | 0.187 | 0.437 | 0.967 | 0.440 | 0.125 |
| CNN | 0.173 | 0.747 | 0.989 | 0.677 | 0.448 |

```python
fig, ax = plt.subplots(figsize=(6, 3.5))
shifts = [-2, -1, 0, 1, 2]
for name, model, color in (("全結合の網", mlp, "gray"), ("CNN", cnn, "red")):
    ax.plot(shifts, [evaluate(model, shift(Xva, dx, 0), yva)[1] for dx in shifts], "o-", color=color, label=name)
ax.set_xlabel("横にずらした画素数（正は右）")
ax.set_ylabel("検証用の正解率")
ax.set_title("画像をずらしたときの正解率")
ax.legend()
plt.show()
```

どちらも、ずらすと大きく下がります。8×8 の画像で、1画素は、画像の幅の8分の1なので、大きなずれです。それでも、1画素ずらしたときと、右に2画素ずらしたときは、CNN のほうが高くなりました（左に2画素では、ほぼ同じで、全結合の網が少し上です）。この回の環境で、初期値を4通り試しても、右に1画素ずらしたときは、全結合の網が `0.44〜0.49`、CNN が `0.53〜0.71` で、CNN が上でした。ただし、CNN も、ずらしに強いと言えるほどではありません。ずらした画像も混ぜて学習する（**データ拡張**といいます）と、もっと良くなるのですが、この回では扱いません。

### やってみよう

`row = [...]` の行の `shift(Xva, dx, 0)` を `shift(Xva, dx, dx)` に変えて、斜めにずらした場合も見てみましょう（`dx` が正なら右下、負なら左上にずれます）。右下に1画素ずれたとき（`dx` が `1` の列）、全結合の網は `0.086`、CNN は `0.334` ほどです。見たら、元に戻しておきます。

## 間違えた画像を見る

正解率だけでなく、どんな画像を間違えたのかも見ます。検証用のうち、CNN が間違えた画像を並べます。`argmax(dim=1)` は、10個の出力のうち、最大の位置（予想した数字）を返します。

```python
cnn.eval()
with torch.no_grad():
    pred_va = cnn(Xva).argmax(dim=1)
wrong = np.where(pred_va.numpy() != y_val)[0]               # 間違えた画像の番号
print("間違えた枚数：", len(wrong), "／", len(y_val))

fig, axes = plt.subplots(1, len(wrong), figsize=(1.4 * len(wrong), 2))
for ax, i in zip(np.atleast_1d(axes), wrong):         # np.atleast_1d は、1枚だけのときも並びとして扱うため
    ax.imshow(X_val[i], cmap="gray_r")
    ax.set_title(f"正解{y_val[i]}\n予想{pred_va[i].item()}", fontsize=9)
    ax.axis("off")
plt.show()
```

間違えたのは、`4` 枚（359枚中）です。正解と予想は、（正解 `6`・予想 `1`）、（`8`・`1`）、（`8`・`7`）、（`1`・`8`）でした。図を見て、人間でも迷いそうな画像かどうかを、自分の目で確かめてみましょう。

間違い方の全体は、**混同行列**で見ます。行が正解、列が予想で、`(正解 3, 予想 8)` の枚数のように、数えた表です。対角線（正解と予想が同じ所）が正しく当たった枚数で、それ以外が、間違いの種類です。

```python
from sklearn.metrics import confusion_matrix

cm = confusion_matrix(y_val, pred_va.numpy(), labels=range(10))

fig, ax = plt.subplots(figsize=(5, 4.5))
im = ax.imshow(cm, cmap="Blues")
for i in range(10):
    for j in range(10):
        if cm[i, j] > 0:
            ax.text(j, i, cm[i, j], ha="center", va="center",
                    color="white" if cm[i, j] > cm.max() / 2 else "black", fontsize=8)
ax.set_xticks(range(10))
ax.set_yticks(range(10))
ax.set_xlabel("予想した数字")
ax.set_ylabel("正解の数字")
ax.set_title("検証用の混同行列（CNN）")
plt.show()
```

対角線以外に数が入っているのは、上の4か所だけで、どれも `1` 枚です。間違いが、どの数字とどの数字の間に集まるかを見ると、モデルの苦手なところが分かります。ただし、検証用は359枚と少なく、間違いも4枚なので、「この組み合わせが苦手だ」と言い切るには、枚数が足りません。

### やってみよう

`pred_va = cnn(Xva).argmax(dim=1)` の `cnn` を `mlp` に変えて（その上の `cnn.eval()` も `mlp.eval()` に）、全結合の網の間違いを見てみましょう。間違えた枚数が `12` 枚に増え、並ぶ画像が増えます。見たら、元に戻しておきます。

## 学習したフィルターを見る

CNN の1層目のフィルターは、自分で決めたものではなく、学習で決まった数です。図にして見ます。`cnn[0]` は、`Sequential` の最初の層（最初の `Conv2d`）で、`.weight` が、フィルターの数です。

```python
filters = cnn[0].weight.detach().numpy()          # (8, 1, 3, 3)
print(filters.shape)

fig, axes = plt.subplots(1, 8, figsize=(10, 1.8))
vmax = np.abs(filters).max()
for k, ax in enumerate(axes):
    ax.imshow(filters[k, 0], cmap="RdBu_r", vmin=-vmax, vmax=vmax)   # 赤：正の値、青：負の値
    ax.set_title(f"フィルター{k + 1}", fontsize=8)
    ax.axis("off")
plt.show()
```

`(8, 1, 3, 3)` と出ます。赤い所が正、青い所が負の値で、各フィルターは、「赤の所が濃く、青の所が薄い」ときに強く反応します。手で作った縦線のフィルターのように、はっきりした向きのあるものがあるか、図を見て確かめてみましょう。大きな画像のモデルでは、「1層目は、線や端を見つけるフィルターになる」と言われることがありますが、8×8 の小さな画像で、3×3 の8個だけでは、そこまで、はっきり見えるとは限りません。

学習前と学習後の違いも見ておきます。同じ構成の、学習していない CNN のフィルターは、乱数で決めた値です。`torch.manual_seed(0)` のあとに作るので、学習した `cnn` の、学習を始める前と同じ値です。2段を同じ目盛りの色で描いて、値の大きさや並び方が、どう変わったかを見比べます。

```python
torch.manual_seed(0)
fresh = make_cnn()                                  # 学習していない CNN
filters0 = fresh[0].weight.detach().numpy()

print("絶対値の最大：学習前", round(float(np.abs(filters0).max()), 2), "学習後", round(float(np.abs(filters).max()), 2))

fig, axes = plt.subplots(2, 8, figsize=(10, 3))
vmax = np.abs(filters).max()                        # 2段とも、学習後の大きさに合わせた同じ目盛り
for row, (f, name) in enumerate(((filters0, "学習前"), (filters, "学習後"))):
    for k in range(8):
        axes[row, k].imshow(f[k, 0], cmap="RdBu_r", vmin=-vmax, vmax=vmax)
        axes[row, k].axis("off")
    axes[row, 0].set_title(name, fontsize=9, loc="left")
plt.show()
```

絶対値の最大は、学習前が `0.33`、学習後が `1.22` ほどです。同じ目盛りで描くと、学習前のフィルターは、どれも薄い色で、学習後は、はっきりした赤と青になります。学習で、値が大きく育ったことが分かります。赤と青の並び方がどう変わったかも、上下を見比べてみましょう。

### やってみよう

`torch.manual_seed(0)` を `torch.manual_seed(1)` に変えて、学習前のフィルターを作り直してみましょう。学習前のフィルターは、乱数が変わると、まったく別の形になります（このときは、学習した `cnn` の出発点とは別のものです）。見たら、`0` に戻しておきます。

## 確かめ用で、1回だけ測る

ここまで、全結合の網と CNN を比べるのにも、間違いを調べるのにも、検証用だけを使ってきました。確かめ用（`Xte`、`yte`）は、まだ一度も使っていません。検証用の正解率で比べて、CNN（`make_cnn()`）を選んだので、第7回「うまく学習させるコツ」と同じように、選んだ1つだけを、確かめ用で1回だけ測ります。

```python
test_loss, test_acc = evaluate(cnn, Xte, yte)
print("確かめ用の損失と正解率：", round(test_loss, 3), round(test_acc, 3))
```

確かめ用の正解率は `0.983` ほどで、検証用（`0.989`）と近い値です。初めて見る手書き数字でも、このくらいは当たると期待できます。このあとの例題では、確かめ用は使いません（比べるのは、検証用で行います）。

## 例題

### 問1（コードを少し変える）

1層目のフィルターの大きさだけを変えた CNN を学習します。`make_cnn_k(k)` は、1層目を `k×k` のフィルターにし、`padding=k // 2` で、出力の大きさを 8×8 に保ちます（`k` が `5` なら `padding=2`）。下のコードを動かして、`5×5` のときの重みの数と、検証用の正解率を見ましょう。そのあと、空のセルで、`make_cnn_k(5)` を `make_cnn_k(1)`（`1×1` のフィルター、`padding=0`）に変えて、同じことを試し、`3×3` の `make_cnn()`（`1898` 個、`0.989`）と比べてください。

```python
def make_cnn_k(k=5):
    return nn.Sequential(
        nn.Conv2d(1, 8, kernel_size=k, padding=k // 2),
        nn.ReLU(),
        nn.MaxPool2d(2),
        nn.Conv2d(8, 16, kernel_size=3, padding=1),
        nn.ReLU(),
        nn.MaxPool2d(2),
        nn.Flatten(),
        nn.Linear(64, 10),
    )

torch.manual_seed(0)
net = make_cnn_k(5)
fit(net, train_loader, Xva, yva)
print(count_params(net), round(evaluate(net, Xva, yva)[1], 3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。nn.Conv2d の kernel_size を 5 から 1 に変えて、重みの数と正解率を比べたいです。答えは言わずに、重みの数がどう変わるかを考えるためのヒントを 1 つだけください。」

### 問2（コードを少し変える）

本文の `convolve` で、縦線のフィルターを、**斜めの線**に反応するフィルターに変えてみましょう。下の `diagonal` は、左上から右下（`\` の向き）の線に反応するフィルターです。数字の `1` と、数字の `7` の画像にかけて、出力の最大値を表示します。空のセルでは、`diagonal` をまねて、右上から左下（`/` の向き）の線に反応するフィルター `anti` を作り、同じ2枚にかけてください。`7` の画像には、`\` と `/` のどちらのフィルターが強く反応するでしょうか。

```python
diagonal = np.array([[ 2, -1, -1],
                     [-1,  2, -1],
                     [-1, -1,  2]], dtype=float)

idx_seven = int(np.where(y_train == 7)[0][0])
for name, im in (("1", X_train[idx_one]), ("7", X_train[idx_seven])):
    print(name, round(convolve(im, diagonal).max(), 2))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「NumPy の初心者です。3×3 の配列で、左上から右下の斜めの線に反応するフィルターを、右上から左下の向きに変えたいです。答えは言わずに、どの位置に 2 を置けばよいかのヒントを 1 つだけください。」

### 問3（自分で書く）

全結合の網の隠れ層を大きくすれば、ずらした画像にも強くなるでしょうか。`make_mlp(hidden)` の `hidden` を `8`、`32`、`128` に変えて学習し、それぞれの重みの数と、ずらさない検証用の正解率、右に1画素ずらした検証用の正解率を表示してください（学習は `fit(..., epochs=30)`、`torch.manual_seed(0)` を、モデルを作る前に毎回置きます）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。隠れ層の大きさを for 文で変えながら、同じ学習を繰り返して、正解率を比べたいです。答えは言わずに、for 文の中で何をする必要があるかのヒントを 1 つだけください。」

### 問4（自分で書く）

CNN（`make_cnn()`）を、**並べ替えた画像**（`scramble` で、画素の並びを入れ替えたもの）で学習して、検証用の正解率を見ましょう。全結合の網は、並べ替えても変わりませんでした（`0.967` と `0.969`）。CNN は、どうなるでしょうか。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。入力を加工した画像で学習して、加工していない画像のときと正解率を比べたいです。答えは言わずに、DataLoader と評価に、それぞれどのデータを渡せばよいかのヒントを 1 つだけください。」

## この回のポイント

- 画像は、高さ×幅×色（チャンネル）の数の並び。全結合の網は、画像を1列に並べるので、画素の並びを入れ替えても成績が変わらない（隣どうしの関係を使っていない）
- 畳み込みは、小さなフィルターを画像の上で滑らせて、掛けて足す計算。フィルターの数だけ特徴マップ（チャンネル）ができ、パディングとストライドで出力の大きさが決まる。最大プーリングは、区画の最大を取って、マップを小さくする
- `nn.Conv2d`・`nn.MaxPool2d` で小さな CNN を作り、同じ `fit` で学習できる。畳み込みの重みの数は、画像の大きさによらない。この回の小さなデータでは、重みの数が少なくても、全結合の網と同じか少し良い成績だったが、差は小さく、乱数で変わる
- 画像を少しずらすと、どちらも大きく下がる。1画素のずれでは CNN のほうが下がり方は小さかったが、強いと言えるほどではない
- 間違えた画像を並べる、混同行列で間違い方を見る、1層目のフィルターを図にする、といった形で、正解率だけでは分からないことを確かめる

この回の数は、この教材の動作確認の環境での値です。乱数を `torch.manual_seed` で固定しても、PyTorch や scikit-learn のバージョン、CPU か GPU かで、数が少し変わることがあります。違う数が出ても、傾向（CNN は少ない重みで同じくらい当たる、ずらすと大きく下がる、など）と合っていれば問題ありません。

## 解答

### 問1の解答

```python
torch.manual_seed(0)
net = make_cnn_k(1)
fit(net, train_loader, Xva, yva)
print(count_params(net), round(evaluate(net, Xva, yva)[1], 3))
```

`kernel_size=5` のときは、`2026` 個、検証用の正解率 `0.983` ほどです。`kernel_size=1` では、`1834` 個、`0.811` ほどでした。違うのは1層目の重みだけで、`5×5` は `8 × 25 + 8 = 208`、`3×3` は `80`、`1×1` は `8 × 1 + 8 = 16` です。`1×1` のフィルターは、隣の画素を見ず、1つの画素の値を何倍かするだけです。そのすぐ後のプーリングで画像が 4×4 に縮むので、元の 8×8 での細かい形（隣どうしの関係）を、1層目では取れないまま失います（2層目は 3×3 なので、縮んだ後の隣は見ています）。そのため、成績が大きく下がったと考えられます。`5×5` は、`3×3`（`0.989`）と同じくらいでした。フィルターを大きくすると、1回で見える範囲は広がりますが、重みも増えます（この回の値は、どれも初期値1通りでの結果です）。

### 問2の解答

```python
anti = np.array([[-1, -1,  2],
                 [-1,  2, -1],
                 [ 2, -1, -1]], dtype=float)

for name, im in (("1", X_train[idx_one]), ("7", X_train[idx_seven])):
    print(name, round(convolve(im, diagonal).max(), 2), round(convolve(im, anti).max(), 2))
```

`diagonal`（`\`）では、`1` が `0.5`、`7` が `1.69` ほど、`anti`（`/`）では、`1` が `0.94`、`7` が `2.38` ほどです。`7` には、`/` のフィルターのほうが強く反応します。`7` の横棒から下へ伸びる線が、右上から左下へ傾いているためです。`1` は、ほぼまっすぐな縦の線なので、どちらの斜めのフィルターにも弱くしか反応しません（縦線のフィルターでは `2.75` でした）。ただし、これは、練習用の中の最初の `1` と `7` の1枚ずつでの値で、書き方が違う画像では、値も変わります。

### 問3の解答

```python
for hidden in (8, 32, 128):
    torch.manual_seed(0)
    net = make_mlp(hidden)
    fit(net, train_loader, Xva, yva, epochs=30)
    acc = evaluate(net, Xva, yva)[1]
    acc_shift = evaluate(net, shift(Xva, 1, 0), yva)[1]
    print(hidden, count_params(net), round(acc, 3), round(acc_shift, 3))
```

`8` で `610` 個・`0.950`・`0.421`、`32` で `2410` 個・`0.967`・`0.440`、`128` で `9610` 個・`0.983`・`0.490` ほどです。隠れ層を大きくすると、ずらさない画像の正解率は上がりますが、ずらした画像の正解率は、あまり上がりません。全結合の網は、画像の位置の関係を使わないので、素子を増やしても、ずれへの強さは、あまり変わらない、と読めます（ただし、この1回の結果だけでは、断定はできません）。

### 問4の解答

```python
torch.manual_seed(0)
net = make_cnn()
history = fit(net, make_loader(scramble(Xtr), ytr), scramble(Xva), yva)
print(round(history[-1][2], 3))
```

`0.955` ほどです。並べ替えない場合（`0.989`）より下がりました。CNN は、隣どうしの画素の関係を使っているので、並べ替えて隣が壊れると、成績が下がります。ただし、この小さなデータでは、並べ替えても、`0.955` と、それほど大きくは下がりません（2層目以降や、最後の全結合の層が、残った情報で補えているためと考えられますが、この実験だけでは確かめていません）。全結合の網は、並べ替えても成績が変わらないので、ここが違いです。

次の回：第9回「学習済みモデルを使う」
