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

# 教材5「ディープラーニングの基本と AI の使い方」第1部 第6回　PyTorch で分類

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/06_pytorch_classification.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- `Dataset` と `DataLoader` で、データをミニバッチに分けて取り出せる
- 分類の損失 `nn.CrossEntropyLoss`（中にソフトマックスを含む）を使い、`model.train()` と `model.eval()` を使い分けて、手書き数字を分類する学習を書ける
- データを練習用・検証用・確かめ用の3つに分けて、データ漏れを避けながら、モデルを選んで、正解率を測れる

## 先に済ませておく回

- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」
- 教材5 第1部 第1回「この教材での AI の使い方」
- 教材5 第1部 第2回「機械学習の考え方（急ぎ足）」
- 教材5 第1部 第3回「ニューラルネットワークの仕組み」
- 教材5 第1部 第4回「学習の仕組み」
- 教材5 第1部 第5回「PyTorch の基本」

第5回「PyTorch の基本」では、数を予想する問題（回帰）を、PyTorch で学習しました。この回では、**分類**（クラスを当てる問題）を扱います。題材は、8×8 画素の**手書きの数字**（0 から 9）の画像で、「この画像は、どの数字か」を当てます。scikit-learn に最初から入っているデータなので、ダウンロードは要りません。

回帰との違いは、主に次の3つです。

- 出力が、数字の種類と同じ数（10個）になる
- 損失が、`nn.CrossEntropyLoss` になる
- 結果を、損失だけでなく、**正解率**（当たった割合）でも見る

それに加えて、データがたくさんあるので、一度に全部ではなく、**ミニバッチ**（少しずつ）で学習します。また、データを3つに分けて、モデルを選ぶ練習をします。

```python
import numpy as np
import torch
from torch import nn

print(torch.__version__)
```

バージョンの数字は、環境によって違います。

## データ：手書きの数字

```python
from sklearn.datasets import load_digits

digits = load_digits()
X_all = digits.data / 16.0       # 画素の値は 0〜16 なので、16 で割って、0〜1 にする
y_all = digits.target            # 正解の数字（0〜9）
print(X_all.shape, y_all.shape)
print(X_all.min(), X_all.max())
print(np.bincount(y_all))        # 数字ごとの枚数
```

`(1797, 64) (1797,)` と出ます。1797枚の画像があり、1枚は 8×8 = 64 個の画素を、1列に並べたものです。画素の値（`0` から `16`）を `16` で割って、`0` から `1` にしてあります。`np.bincount` は、`0` から `9` の数字がそれぞれ何枚あるかを数える関数で、どの数字も180枚前後です。

画像を、いくつか表示してみます。グラフで日本語を使うための準備をします（数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

fig, axes = plt.subplots(1, 8, figsize=(10, 1.8))
for i, ax in enumerate(axes):
    ax.imshow(X_all[i].reshape(8, 8), cmap="gray_r")     # 64個を 8×8 に戻して表示する
    ax.set_title(f"正解 {y_all[i]}")
    ax.axis("off")
plt.show()
```

粗い画像ですが、人間が見れば、数字だと分かります。ニューラルネットワークには、この64個の数を、そのまま入力します。

### やってみよう

`ax.imshow(X_all[i].reshape(8, 8), ...)` の `X_all[i]` を `X_all[i + 100]` に、`y_all[i]` を `y_all[i + 100]` に変えて、別の8枚を見てみましょう。見たら、元に戻しておきます。

## データを3つに分ける：練習用・検証用・確かめ用

第2回「機械学習の考え方（急ぎ足）」では、データを練習用と確かめ用の2つに分けました。モデルを**選ぶ**ところ（隠れ層の大きさや学習率を決めるところ）まで進むと、もう1つ必要になります。

- **練習用**：学習に使う
- **検証用**：学習には使わない。いくつかのモデルや設定を**比べて、選ぶ**ために使う
- **確かめ用**：学習にも、選ぶことにも使わない。選び終わった後、**最後に1回だけ**測る

確かめ用で比べて選んでしまうと、確かめ用に合うものを選んだことになり、確かめ用の成績は、初めて見るデータでの成績より、良く見えてしまいます。これが**データ漏れ**の一種です。検証用を選ぶために使い、確かめ用は、最後まで取っておきます。

ここでは、1797枚を、練習用60%、検証用20%、確かめ用20%に分けます。`train_test_split` を2回使います。`stratify=` は、分けた後の各グループで、数字の割合が同じになるようにする指定です。

```python
from sklearn.model_selection import train_test_split

# まず、練習用 60% と、残り 40% に分ける
X_train, X_rest, y_train, y_rest = train_test_split(
    X_all, y_all, test_size=0.4, random_state=0, stratify=y_all)
# 残りを、検証用と確かめ用に半分ずつ分ける
X_val, X_test, y_val, y_test = train_test_split(
    X_rest, y_rest, test_size=0.5, random_state=0, stratify=y_rest)

print(len(y_train), len(y_val), len(y_test))
```

`1078 359 360` と出ます。

この回の画素は、定数の `16` で割っただけで、データの平均や標準偏差を使っていません。もし、第5回「PyTorch の基本」の実例のように、平均と標準偏差で大きさをそろえるなら、その平均と標準偏差は、練習用だけから求めて、検証用と確かめ用にも同じ値を使います（全部のデータから求めると、確かめ用の情報が入り込むので、データ漏れになります）。

### やってみよう

`random_state=0`（1つ目の `train_test_split`）を `1` に変えて、動かし直し、`print(len(y_train), len(y_val), len(y_test))` を見てみましょう。枚数は変わらず、分かれ方（どの画像が入るか）だけが変わります。見たら、`0` に戻して、動かし直しておきます。

## Dataset と DataLoader：ミニバッチで取り出す

第4回「学習の仕組み」と第5回「PyTorch の基本」では、全部のデータを一度に使って、勾配を求めました。データが多いと、これは重くなります。そこで、データを少しずつ（たとえば64枚ずつ）取り出し、その64枚だけで勾配を求めて、更新します。この少しずつの塊を**ミニバッチ**と呼びます。全部のデータを1周するのを、**1エポック**と呼びます。1078枚を64枚ずつにすると、1エポックで17回更新します。

ミニバッチを取り出す仕組みが、次の2つです。

- `TensorDataset(入力, 正解)`：入力と正解を組にして、1件ずつ取り出せるようにしたもの（`Dataset` の一種）
- `DataLoader(データセット, batch_size=, shuffle=)`：データセットから、`batch_size` 件ずつ、まとめて取り出す。`shuffle=True` は、エポックごとに並びを混ぜる

まず、NumPy のデータを、テンソルにします。入力は `float32`、正解の数字は整数（`torch.long`）にします（理由は、このあとの損失の節で説明します）。

```python
from torch.utils.data import TensorDataset, DataLoader

def to_float(arr):
    return torch.tensor(arr, dtype=torch.float32)

def to_label(arr):
    return torch.tensor(arr, dtype=torch.long)

Xtr, Xva, Xte = to_float(X_train), to_float(X_val), to_float(X_test)
ytr, yva, yte = to_label(y_train), to_label(y_val), to_label(y_test)

train_loader = DataLoader(
    TensorDataset(Xtr, ytr),
    batch_size=64,
    shuffle=True,
    generator=torch.Generator().manual_seed(0),     # 混ぜ方の乱数を固定する
)

print(len(train_loader))                       # ミニバッチの数
xb, yb = next(iter(train_loader))              # 1つ目のミニバッチを取り出す
print(xb.shape, yb.shape, yb.dtype)
```

`17` と、`torch.Size([64, 64]) torch.Size([64]) torch.int64` と出ます。17個のミニバッチ（16個が64枚、最後の1個が54枚）があり、1つ目は、「64枚 × 64画素」の入力と、64個の正解です。`for xb, yb in train_loader:` と書けば、ミニバッチが1つずつ取り出されます。

### やってみよう

`batch_size=64` を `batch_size=100` に変えて、動かし直し、`print(len(train_loader))` を見てみましょう。`11` と出ます（1078 ÷ 100 を切り上げた数です）。見たら、`64` に戻して、動かし直しておきます。

## 分類のモデルと損失：CrossEntropyLoss

モデルは、第5回「PyTorch の基本」の `nn.Sequential` で作ります。入力は64個、出力は、数字の種類と同じ10個です。

```python
def make_model(hidden=32):
    return nn.Sequential(
        nn.Linear(64, hidden),    # 入力64（画素）→ 隠れ層
        nn.ReLU(),
        nn.Linear(hidden, 10),    # 隠れ層 → 出力10（数字0〜9それぞれの「点数」）
    )

torch.manual_seed(0)              # 重みの最初の乱数を固定する
model = make_model()
logits = model(xb)
print(logits.shape)
print(logits[0].detach().round(decimals=2))
```

`torch.Size([64, 10])` と出ます。64枚それぞれに、10個の数が出ます。この10個は、各数字への「点数」で、**ロジット**と呼びます。まだ学習していないので、意味のある値ではありません。

ロジットは、負の数や1より大きい数も取れるので、そのままでは「確率」ではありません。ロジットを、「足すと1になる、0以上の数」（確率）にするのが**ソフトマックス**です。大きい点数ほど大きい確率にします。

分類の損失は、「正解の数字の確率が、どれだけ小さいか」を測ります。正解の確率を `p` として、`−log p` を損失にします（交差エントロピー）。`p = 1` なら `0`、`p` が小さいほど大きい数になります。PyTorch では、これを `nn.CrossEntropyLoss` が、**ソフトマックスまで含めて**計算します。そのため、モデルの最後には、ソフトマックスを付けず、**ロジットをそのまま**損失に渡します。

小さな例で、手計算と、`nn.CrossEntropyLoss` が一致することを確かめます。

```python
logit_demo = torch.tensor([[2.0, 0.5, -1.0]])     # 3つのクラスへの点数
target_demo = torch.tensor([0])                    # 正解はクラス 0

prob = torch.softmax(logit_demo, dim=1)            # ソフトマックスで、確率にする
print(prob.round(decimals=3))
print(round(-torch.log(prob[0, 0]).item(), 4))     # 正解の確率の −log
print(round(nn.CrossEntropyLoss()(logit_demo, target_demo).item(), 4))
```

確率は `[0.786, 0.175, 0.039]` で、足すと `1` になります。損失は、どちらの書き方でも `0.2413` です。

`nn.CrossEntropyLoss` に渡す正解は、`[0, 1, 2, ...]` のような**整数のクラスの番号**です（`[0, 0, 1]` のような形にはしません）。前の節で正解を `torch.long` にしたのは、このためです。

### やってみよう

`target_demo = torch.tensor([0])` の `0` を `2` に変えて、動かしてみましょう。正解のクラスの確率が小さい（`0.039`）ので、損失は `3.2413` と大きくなります。見たら、`0` に戻しておきます。

## 学習のループ：model.train() と model.eval()

学習の形は、第5回「PyTorch の基本」と同じです。違うのは、ミニバッチごとに、4つの手順を繰り返すことです。さらに、モデルを使う場面に合わせて、2つの切り替えをします。

- `model.train()`：学習するときのモード
- `model.eval()`：予想するとき（検証用・確かめ用で測るとき）のモード

この回のモデルでは、2つのモードで、結果は変わりません。しかし、層によっては、変わります。たとえば、**ドロップアウト**（学習のたびに、ランダムに一部のニューロンを `0` にして、過学習を防ぐ層。第7回「うまく学習させるコツ」で扱う予定）は、`train()` のときだけ働き、`eval()` のときは働きません。次の小さな例で見ます。

```python
torch.manual_seed(1)
drop_net = nn.Sequential(nn.Linear(64, 32), nn.ReLU(), nn.Dropout(0.5), nn.Linear(32, 10))
x_one = Xva[:1]                                   # 検証用の1枚

drop_net.train()
print(drop_net(x_one)[0, :3].detach().round(decimals=3))   # 同じ画像でも、呼ぶたびに値が違う
print(drop_net(x_one)[0, :3].detach().round(decimals=3))

drop_net.eval()
print(drop_net(x_one)[0, :3].detach().round(decimals=3))   # 同じ画像なら、同じ値
print(drop_net(x_one)[0, :3].detach().round(decimals=3))
```

`train()` のときは、同じ画像でも2回の値が違い、`eval()` のときは、同じ値になります（具体的な数は、PyTorch のバージョンで変わることがあります）。層を足したときのために、「学習の前に `model.train()`、測る前に `model.eval()`」を、習慣にしておきましょう。測るときは、勾配を覚える必要がないので、`torch.no_grad()` の中で計算します（第5回「PyTorch の基本」でも使いました）。

予想は、10個のロジットのうち、**いちばん大きい点数のクラス**とします（`argmax`）。**正解率**は、予想が正解と一致した割合です。

```python
def evaluate(model, X, y):
    """損失と正解率を返す"""
    model.eval()                                   # 予想するときのモード
    with torch.no_grad():                          # 勾配を覚えさせない
        logits = model(X)
        loss = nn.functional.cross_entropy(logits, y).item()
        accuracy = (logits.argmax(dim=1) == y).float().mean().item()
    return loss, accuracy

def fit(model, loader, epochs=30, lr=0.1):
    """学習して、エポックごとの（練習用の損失, 検証用の損失, 検証用の正解率）を返す"""
    loader.generator.manual_seed(0)                # 混ぜ方の乱数を、最初の状態に戻す（動かし直しても同じ結果になるように）
    optimizer = torch.optim.SGD(model.parameters(), lr=lr)
    loss_fn = nn.CrossEntropyLoss()
    history = []
    for epoch in range(epochs):
        model.train()                              # 学習するときのモード
        total, count = 0.0, 0
        for xb, yb in loader:                      # ミニバッチを1つずつ取り出す
            loss = loss_fn(model(xb), yb)
            optimizer.zero_grad()
            loss.backward()
            optimizer.step()
            total += loss.item() * len(yb)         # 件数をかけて足し、あとで平均にする
            count += len(yb)
        val_loss, val_acc = evaluate(model, Xva, yva)
        history.append((total / count, val_loss, val_acc))
    return history

torch.manual_seed(0)
model = make_model()
print("学習前", [round(v, 3) for v in evaluate(model, Xva, yva)])

history = fit(model, train_loader)
for epoch in (1, 5, 10, 30):
    if epoch <= len(history):                      # 学習したエポックの数までを表示する
        print(epoch, [round(v, 3) for v in history[epoch - 1]])
```

学習前の検証用は、損失が `2.327`、正解率が `0.053` ほどです。10種類のうち1つを当てずっぽうに選ぶと、正解率は `0.1` ほどなので、それより悪い状態から始まります。エポックごとの（練習用の損失、検証用の損失、検証用の正解率）は、次のようになります。

| エポック | 練習用の損失 | 検証用の損失 | 検証用の正解率 |
|---|---|---|---|
| 1 | 2.288 | 2.245 | 0.198 |
| 5 | 1.738 | 1.614 | 0.794 |
| 10 | 0.706 | 0.669 | 0.894 |
| 30 | 0.198 | 0.214 | 0.944 |

損失が下がり、検証用の正解率は、0.05 ほどから 0.94 ほどまで上がりました。学習は、数秒で終わります。

`fit` の最初の行の `loader.generator.manual_seed(0)` は、`DataLoader` の混ぜ方の乱数を、最初の状態に戻す指定です。これが無いと、混ぜ方の乱数は前の続きから使われるので、同じセルを動かし直すたびに、結果が少しずつ変わります。この行のおかげで、`fit` を何回呼んでも、同じ混ぜ方で学習が進みます。

学習の様子を、図にします。

```python
hist = np.array(history)
epoch_no = np.arange(1, len(hist) + 1)          # 横軸のエポックの番号（1から）

fig, axes = plt.subplots(1, 2, figsize=(11, 4))
axes[0].plot(epoch_no, hist[:, 0], color="red", label="練習用")
axes[0].plot(epoch_no, hist[:, 1], color="blue", linestyle="--", label="検証用")
axes[0].set_xlabel("エポック")
axes[0].set_ylabel("損失")
axes[0].set_title("損失が下がる様子")
axes[0].legend()
axes[1].plot(epoch_no, hist[:, 2], color="blue")
axes[1].set_xlabel("エポック")
axes[1].set_ylabel("検証用の正解率")
axes[1].set_title("検証用の正解率が上がる様子")
plt.show()
```

左の図は、練習用（赤い実線）と検証用（青い破線）の損失で、どちらも下がり、近い値で並んでいます。この回の範囲では、過学習は、まだ目立ちません。右の図は、検証用の正解率で、エポックが進むと上がっていきます。

### やってみよう

`fit(model, train_loader)` の `epochs=30` を `epochs=5` に変えて（`fit(model, train_loader, epochs=5)`）、`model = make_model()` から動かし直してみましょう。5エポックでは足りず、検証用の正解率は `0.79` ほどです。見たら、`epochs=30` の元の書き方に戻して、動かし直しておきます。

## 検証用でモデルを選ぶ

隠れ層の大きさ（ニューロンの数）を変えて、4つのモデルを比べます。比べるのは**検証用の正解率**で、確かめ用は使いません。

```python
results = {}
for hidden in (4, 16, 64, 256):
    torch.manual_seed(0)
    net = make_model(hidden)
    hist_h = fit(net, train_loader)
    results[hidden] = (net, hist_h[-1][2])         # モデルと、最後の検証用の正解率
    train_acc = evaluate(net, Xtr, ytr)[1]
    print(hidden, "練習用", round(train_acc, 3), "検証用", round(hist_h[-1][2], 3))

best_hidden = max(results, key=lambda h: results[h][1])   # 検証用の正解率が最大のもの
print("選んだ大きさ：", best_hidden)
```

出力は、次のようになります（隠れ層の大きさ、練習用の正解率、検証用の正解率）。

| 隠れ層の大きさ | 練習用の正解率 | 検証用の正解率 |
|---|---|---|
| 4 | 0.505 | 0.515 |
| 16 | 0.948 | 0.942 |
| 64 | 0.969 | 0.961 |
| 256 | 0.972 | 0.953 |

隠れ層のニューロンが4つでは、表現力が足りず、練習用でも正解率が上がりません（未学習）。大きくすると上がりますが、64と256では、差はわずかです。256は、練習用では少し高いのに、検証用では64より少し低くなりました。検証用の正解率が最大の `64` が選ばれます（正解率が近いので、乱数や環境によっては、`256` が選ばれることもあります）。

選び終わったので、**ここで初めて**、確かめ用を使います。測るのは、選んだモデル1つだけです。

```python
best_model = results[best_hidden][0]
test_loss, test_acc = evaluate(best_model, Xte, yte)
print(round(test_loss, 3), round(test_acc, 3))
```

確かめ用の損失は `0.202` ほど、正解率は `0.944` ほどです。確かめ用は、選ぶために使っていないので、「初めて見るデータでは、このくらい当たる」という目安として使えます。ここで確かめ用の結果が悪かったからといって、確かめ用を見ながら設定を選び直すと、確かめ用が検証用の役目をしてしまいます。やり直したくなったら、検証用の側で設定を選び直し、確かめ用を測る回数は、最後の1回に保ちます。

なお、乱数を `torch.manual_seed` で固定しても、出てくる数や、どちらが選ばれるかは、PyTorch や scikit-learn のバージョン、CPU か GPU かで変わることがあります。この回の数は、この教材の動作確認の環境での値です。違う数が出ても、数字が、傾向（学習で正解率が上がる、4つでは足りない、など）と合っていれば問題ありません。

### やってみよう

`for hidden in (4, 16, 64, 256):` の `(4, 16, 64, 256)` を `(4, 16)` に変えて、このセルだけを動かし直してみましょう。候補が変わると、選ばれる大きさが `16` に変わります。確かめ用は、選び直すたびに測るものではないので、ここでは測りません。見たら、元に戻して、このセルを動かし直しておきます。

## 実例：どの数字を、どう間違えるか

選んだモデルが、確かめ用のどの画像を間違えたのかを見ます。これは、確かめ用を使った、結果の読み取りだけで、設定を選び直すためには使いません。

```python
best_model.eval()
with torch.no_grad():
    pred_test = best_model(Xte).argmax(dim=1).numpy()

wrong = np.where(pred_test != y_test)[0]          # 間違えた画像の番号
print(len(wrong), "枚間違えた（確かめ用は", len(y_test), "枚）")

fig, axes = plt.subplots(1, 8, figsize=(10, 2.2))
for ax, i in zip(axes, wrong[:8]):
    ax.imshow(X_test[i].reshape(8, 8), cmap="gray_r")
    ax.set_title(f"予想 {pred_test[i]}\n正解 {y_test[i]}")
    ax.axis("off")
plt.show()
```

`20` 枚（360枚のうち5.6%）ほど間違えています（`0.944` の正解率と合います）。間違えた画像の最初の8枚が、予想と正解つきで並びます。粗い画像で、人間が見ても迷いそうなものが含まれます。

どの数字が間違えやすいかを、数字ごとの正解率で見ます。

```python
for digit in range(10):
    mask = (y_test == digit)
    acc_digit = (pred_test[mask] == digit).mean()
    print(digit, round(acc_digit, 3), f"（{mask.sum()}枚）")
```

数字ごとに、正解率は違います。全体の正解率だけを見ていると、特定の数字だけが苦手だ、ということに気づけません。分類では、全体の正解率に加えて、どこで間違えているかを見ると、改善のヒントになります（くわしい評価の方法は、教材4 第6回「分類の評価」にあります）。

## 例題

### 問1（コードを少し変える）

下のコードは、10件のデータを、4件ずつのミニバッチにして取り出し、各ミニバッチの件数を出します。動かしたあと、空のセルで、最後の中途半端なミニバッチ（2件）を捨てるようにして、件数を出してください（`DataLoader` の引数 `drop_last=True` を使います。`4` と `4` が出ます）。

```python
data_q = TensorDataset(torch.arange(10).float().reshape(-1, 1), torch.arange(10))
loader_q = DataLoader(data_q, batch_size=4, shuffle=False)
for xb_q, yb_q in loader_q:
    print(len(yb_q))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。DataLoader で、最後の足りない1バッチを使わないようにしたいです。答えは言わずに、引数の名前のヒントを 1 つだけください。」

### 問2（コードを少し変える）

本文の損失の例を、少し変えます。下のコードは、ロジットから、ソフトマックスと `−log` で損失を出します。動かしたあと、空のセルで、ロジットを `[[0.0, 0.0, 0.0]]`（3つのクラスが同じ点数）に変えて、`nn.CrossEntropyLoss` で損失を出してください（`1.0986` になります。3つのクラスを当てずっぽうに選ぶときの損失で、`log 3` と同じです）。

```python
logit_q = torch.tensor([[2.0, 0.5, -1.0]])
target_q = torch.tensor([0])
p_q = torch.softmax(logit_q, dim=1)
print(round(-torch.log(p_q[0, target_q.item()]).item(), 4))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。nn.CrossEntropyLoss の使い方で、ロジットと正解の渡し方を確認したいです。答えは言わずに、渡す2つのものの形のヒントを 1 つだけください。」

### 問3（自分で書く）

学習率を変えて、検証用で比べます。本文の `fit` と `make_model` を使って、`lr` を `0.01`、`0.1`、`0.5` にして、30エポック学習したあとの、検証用の正解率を出してください（`for` 文で繰り返します。毎回、`torch.manual_seed(0)` の後で `make_model()` を作ります。`0.01` では `0.66` ほど、`0.1` では `0.944` ほど、`0.5` では `0.98` ほどになります）。確かめ用（`Xte`、`yte`）は使いません。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。学習率を変えながら、同じ学習を繰り返して、検証用の正解率を比べたいです。答えは言わずに、for 文の中に何を入れればよいかのヒントを 1 つだけください。」

### 問4（自分で書く）

本文で選んだモデル（`best_model`）が、確かめ用で、**どの正解の数字を、どの数字と間違えたか**を調べます。間違えた画像について、（正解、予想）の組を、`print` で、全部並べてください（`wrong`、`pred_test`、`y_test` を使えます）。そのあと、いちばん多かった組み合わせを、`collections.Counter` の `most_common(1)` で出してください。`Counter` は、同じものが何個あるかを数える道具で、`Counter(リスト).most_common(1)` で、いちばん多いものが出ます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。間違えた画像について、（正解、予想）の組を数えて、いちばん多い組を出したいです。答えは言わずに、Counter の使い方のヒントを 1 つだけください。」

## この回のポイント

- データは、**練習用**（学習）・**検証用**（モデルや設定を選ぶ）・**確かめ用**（最後に1回だけ測る）に分ける。確かめ用で選ぶと、データ漏れになる
- `TensorDataset` と `DataLoader` で、データをミニバッチに分けて取り出す。全部のデータを1周するのが1エポック
- 分類のモデルは、クラスの数だけロジットを出し、`nn.CrossEntropyLoss` に渡す。ソフトマックスは、損失の中に含まれるので、モデルの最後には付けない。正解は、整数のクラスの番号
- 学習の前に `model.train()`、測る前に `model.eval()` と `torch.no_grad()`。予想は `argmax`、正解率は予想と正解が一致した割合
- 全体の正解率に加えて、どこで間違えているかも見る

## 解答

### 問1の解答

```python
loader_q = DataLoader(data_q, batch_size=4, shuffle=False, drop_last=True)
for xb_q, yb_q in loader_q:
    print(len(yb_q))
```

`4` と `4` が出ます。`drop_last=True` で、最後の2件は捨てられます。捨てた分のデータは、`shuffle=True` なら、エポックごとの混ぜ方によって、別のエポックで使われます。

### 問2の解答

```python
logit_q = torch.tensor([[0.0, 0.0, 0.0]])
target_q = torch.tensor([0])
print(round(nn.CrossEntropyLoss()(logit_q, target_q).item(), 4))
```

`1.0986` と出ます。3つとも同じ点数なので、ソフトマックスは、どのクラスも `1/3` になり、損失は `−log(1/3) = log 3 ≈ 1.0986` です。10クラスなら、同じ考え方で、`log 10 ≈ 2.303` で、本文の学習前の損失（`2.327`）が、この値に近かったのは、このためです。

### 問3の解答

```python
for lr in (0.01, 0.1, 0.5):
    torch.manual_seed(0)
    net = make_model()
    hist_q = fit(net, train_loader, lr=lr)
    print(lr, round(hist_q[-1][2], 3))
```

`0.01` で `0.66` ほど、`0.1` で `0.944` ほど、`0.5` で `0.98` ほどです（`0.1` は本文の学習と同じ設定なので、本文と同じ `0.944` になります）。学習率が小さいと、30エポックでは足りず（未学習）、大きくすると、同じエポック数で、より進みます。ただし、第4回「学習の仕組み」で見たとおり、大きすぎると発散します。この例の `0.5` は、うまくいきましたが、モデルや問題によっては、`0.5` でも発散します。比べるのは、検証用で、確かめ用は、使っていません。

### 問4の解答

```python
from collections import Counter

pairs = [(int(y_test[i]), int(pred_test[i])) for i in wrong]
print(pairs)
print(Counter(pairs).most_common(1))
```

間違えた画像の（正解、予想）の組が、リストで出ます。`Counter(pairs).most_common(1)` は、いちばん多い組と、その回数を、`[((正解, 予想), 回数)]` の形で出します。どの数字を、どの数字と間違えやすいかが分かり、モデルを改善するヒントになります（この確かめ用では、いちばん多いのは、正解 `8` を `1` と間違えた組で、3回ほどです。20枚の間違いのうちの3枚なので、間違いは、いろいろな組に散らばっています）。確かめ用の結果を読むだけで、設定を選び直すためには使っていません。

次の回：第7回「うまく学習させるコツ」
