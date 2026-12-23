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

# 教材5「ディープラーニングの基本と AI の使い方」第1部 第18回　画像生成の仕組み

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/18_image_generation.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 画像を作る AI の主な仕組みの一つ、**拡散モデル**（ノイズを少しずつ足す流れと、少しずつ取り除く流れを使う）の考え方を、小さな2次元の点の集まりで動かして説明できる
- 同じ考え方で、手書き数字の画像（8×8 画素）を、ノイズから作る小さなモデルを PyTorch で学習させ、作った画像を見られる
- 「文章から画像を作る」仕組み（条件をつける、ということ）と、第12回「縮めて戻す網（オートエンコーダ）」とのつながりを説明できる

## 先に済ませておく回

- 教材1 第1部 第8回「関数」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」
- 教材5 第1部 第5回「PyTorch の基本」
- 教材5 第1部 第6回「PyTorch で分類」
- 教材5 第1部 第11回「文章をベクトルにする」
- 教材5 第1部 第12回「縮めて戻す網（オートエンコーダ）」
- 教材5 第1部 第13回「Transformer の考え方」

第12回「縮めて戻す網（オートエンコーダ）」では、画像を縮めて元に戻す網を作り、「ノイズを取り除く」使い方も見ました。この回の主役の**拡散モデル**は、そのノイズ除去を、**何回も繰り返す**ことで、何もないところ（ただのノイズ）から画像を作り出します。

作りかたの考え方は、2つの流れで説明できます。

- **ノイズを足す流れ**：本物のデータに、少しずつノイズを足していく。これは計算だけでできて、学習は要らない。何回も足すと、元が何だったか分からない、ただのノイズになる
- **ノイズを取り除く流れ**：ただのノイズから、少しずつノイズを取り除いていく。**この向きだけを、網に学習させる**。うまくいけば、最後に、本物らしいデータが残る

画像を作る大きなモデルは重くて、CPU だけでは動かしにくいので、この回は、**小さな例**（2次元の点と、8×8 画素の数字）で仕組みを動かします。実際に大きな画像生成モデルを使うのは、教材5 第2部 第7回「画像を作る AI を使う」です。この回の計算はすべて CPU で、全部で1分ほどで終わります（乱数は固定してあります）。

## 準備

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import torch
from torch import nn
from sklearn.datasets import make_moons, load_digits
from sklearn.linear_model import LogisticRegression
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

torch.manual_seed(0)
print(torch.__version__)
```

バージョンの数字は、環境によって違います。

## 本物のデータにノイズを足していく

最初は、2次元の点の集まりで考えます。画像は64個の数の並びですが、点は2個の数の並びなので、図に描いて、一目で様子が分かるからです。データは、sklearn の `make_moons`（三日月を2つ向かい合わせにした形の点を作る関数）で作ります。平均を 0、ばらつきを 1 にそろえます。

```python
points, _ = make_moons(1000, noise=0.05, random_state=0)
points = (points - points.mean(axis=0)) / points.std(axis=0)
data2d = torch.tensor(points, dtype=torch.float32)

plt.figure(figsize=(4, 4))
plt.scatter(data2d[:, 0], data2d[:, 1], s=4)
plt.title("本物のデータ（1000個の点）")
plt.axis("equal")
plt.show()
```

ノイズを足す流れを、式にします。全部で `T` 回（ここでは 50 回）の段階があり、`t` 回目に足すノイズの大きさを `betas[t]` とします（最初は小さく、だんだん大きくします）。1回ごとに「元の値を少し弱めて、ノイズを少し足す」ことを繰り返すと、`t` 回目の状態は、**元のデータから一気に**、次の形で書けることが知られています。

`x_t = sqrt(ab_t) × x_0 + sqrt(1 - ab_t) × ノイズ`

`x_0` は本物のデータ、`x_t` は `t` 回目のノイズ入りのデータ（下のコードでは段階を `0` から数えるので、`t = 0` でも、ほんの少しノイズが入ります）、`ab_t`（`alpha bar`）は、`t` が大きいほど 0 に近づく数、ノイズは、平均 0、ばらつき 1 の正規分布から取った乱数です。`ab_t` が 1 に近ければほとんど元のまま、0 に近ければほとんどノイズです。

```python
T = 50
betas = torch.linspace(0.001, 0.15, T)      # 各段階で足すノイズの大きさ
alphas = 1 - betas
alpha_bar = torch.cumprod(alphas, dim=0)    # alphas を先頭から順に掛け合わせたもの（ab_t）

print("ab の最初と最後：", alpha_bar[0].item(), alpha_bar[-1].item())


def add_noise(x0, t, noise, ab=alpha_bar):
    """本物のデータ x0 に、t 回目までのノイズを一気に足す（ab は、段階ごとの ab_t を並べたもの）"""
    a = ab[t].reshape(-1, *([1] * (x0.dim() - 1)))   # x0 の形に合わせる
    return a.sqrt() * x0 + (1 - a).sqrt() * noise
```

`torch.cumprod` は、先頭から順に掛け合わせた値を並べる関数です（`[a, b, c]` なら `[a, a×b, a×b×c]`）。`add_noise` の `ab[t].reshape(-1, *([1] * (x0.dim() - 1)))` は、データごとの `ab_t` を、`x0` の各行に掛けられるように、縦1列の形に直す書き方です（`x0` が 1000行2列なら、`reshape(-1, 1)` と同じで、1000行1列になります）。`ab` の最後がほぼ 0 なので、最後の段階では、元のデータの形はほとんど残りません。

`t` を変えて、点の集まりがどう崩れていくかを見ます。`torch.full((個数,), t)` は、すべて `t` の値を、指定した個数だけ並べたものを作ります（1000個の点すべてを、同じ段階 `t` にするため）。

```python
generator = torch.Generator().manual_seed(0)
noise2d = torch.randn(data2d.shape, generator=generator)

fig, axes = plt.subplots(1, 4, figsize=(12, 3))
for ax, t in zip(axes, [0, 10, 25, T - 1]):
    noisy = add_noise(data2d, torch.full((len(data2d),), t), noise2d)
    ax.scatter(noisy[:, 0], noisy[:, 1], s=3)
    ax.set_title(f"t = {t}")
    ax.set_xlim(-4, 4)
    ax.set_ylim(-4, 4)
plt.show()
```

三日月の形が、だんだんぼやけて、最後は丸い、ただのノイズの雲になります。ここまでは計算だけで、学習は何もしていません。

### やってみよう

`[0, 10, 25, T - 1]` を `[0, 5, 10, 15]` に変えて動かしてみましょう。三日月が崩れる速さは、段階の進みに応じてどう変わりますか。

## 「ノイズを取り除く」ことを学習する

次が学習です。**ノイズ入りの点 `x_t` と、いま何回目か（`t`）を入れると、そこに混ざっているノイズを答える網**を作ります。ノイズが分かれば、それを引き算して、少し元に近づけます。

学習のやり方は、これまでの回と同じ「正解を当てる」形です。

1. 本物の点 `x_0`、段階 `t`、ノイズを、ランダムに選ぶ
2. `add_noise` で `x_t` を作る
3. 網に `x_t` と `t` を入れて、ノイズを答えさせ、本物のノイズとの**ずれ**（平均二乗誤差）を小さくする

正解のノイズは自分で作ったものなので、人が正解を付ける必要がありません。第12回「縮めて戻す網（オートエンコーダ）」と同じように、データそのものから正解ができます。

```python
net2d = nn.Sequential(
    nn.Linear(3, 128), nn.ReLU(),     # 入力は、x_t の2個と、t の1個
    nn.Linear(128, 128), nn.ReLU(),
    nn.Linear(128, 2),                # 出力は、ノイズの2個
)
optimizer = torch.optim.Adam(net2d.parameters(), lr=0.001)

generator = torch.Generator().manual_seed(0)
for step in range(3000):
    idx = torch.randint(0, len(data2d), (256,), generator=generator)
    x0 = data2d[idx]
    t = torch.randint(0, T, (256,), generator=generator)
    noise = torch.randn(x0.shape, generator=generator)
    xt = add_noise(x0, t, noise)

    predicted = net2d(torch.cat([xt, (t / T)[:, None]], dim=1))   # t は T で割って 0〜1 にする
    loss = nn.functional.mse_loss(predicted, noise)
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()
    if step % 1000 == 0:
        print(step, round(loss.item(), 3))
```

`torch.cat([a, b], dim=1)` は、2つの表を横につなげる書き方です。ここでは、`x_t`（256行2列）と、`t` を 1 列にしたもの（256行1列）をつないで、256行3列にしています。`(t / T)[:, None]` の `[:, None]` は、第8回「画像の分類」で見た、長さ1の軸を足す書き方で、長さ256の並びを、256行1列にします。

損失は、最初の約 1 から、0.35〜0.4 くらいまで下がります。0 にならないのは、ノイズが濃いとき、「元のデータがどこにあったか」が、はっきりとは分からないからです。

## ノイズから点を作る

学習した網で、**生成**します。最後の段階 `T - 1` の、ただのノイズ（正規分布の乱数）から始めて、`t = T-1, T-2, …, 0` の順に、網が答えたノイズを少しずつ引いていきます。1回の更新は、拡散モデルの論文で使われた式（DDPM と呼ばれる方式）で、次の形です。

`x_{t-1} = (x_t − betas[t] / sqrt(1 − ab_t) × 網の答え) / sqrt(alphas[t])`（`t > 0` のときは、さらに小さな乱数を足す）

`reversed(range(T))` は、`range(T)` を逆の順（`T - 1` から `0` へ）にたどる書き方です。式の細かい導き方は、この回では扱いません。「答えたノイズを少し引いて、少し拡大する。最後以外は、ごく小さなランダムさを足す」と読めば十分です。途中の様子も、あとで見られるように記録します。

```python
def sample2d(n, record_at=()):
    """ただのノイズから点を n 個作る。record_at に入れた t の時点の点も記録して返す"""
    x = torch.randn(n, 2, generator=generator)
    record = {}
    for t in reversed(range(T)):
        with torch.no_grad():
            pred = net2d(torch.cat([x, torch.full((n, 1), t / T)], dim=1))
        x = (x - betas[t] / (1 - alpha_bar[t]).sqrt() * pred) / alphas[t].sqrt()
        if t > 0:
            x = x + betas[t].sqrt() * torch.randn(n, 2, generator=generator)
        if t in record_at:
            record[t] = x.clone()
    return x, record


new_points, record = sample2d(1000, record_at=(40, 30, 20, 10, 0))

fig, axes = plt.subplots(1, 5, figsize=(14, 3))
for ax, t in zip(axes, [40, 30, 20, 10, 0]):
    ax.scatter(record[t][:, 0], record[t][:, 1], s=3)
    ax.set_title(f"t = {t} まで進めた後")
    ax.set_xlim(-3, 3)
    ax.set_ylim(-3, 3)
plt.show()
```

ただの雲だった点が、段階を進めるにつれて、三日月の形に集まっていきます。「三日月を描く」とは、どこにも書いていません。網は、本物の点にノイズを混ぜたものから学習し、「ノイズを少し取り除く」ことの積み重ねで、データの形を再現しました。

本物のデータと、作った点を並べて、近さを数でも確かめます。各点について、本物の1000個の中で一番近い点までの距離を求め、平均します。`torch.cdist(a, b)` は、`a` の各点と `b` の各点の距離を、全部の組について表にする関数で、`.min(dim=1)` で、行ごとに一番小さい距離を取り出します。

```python
def mean_nearest_distance(points):
    """各点から、本物のデータの一番近い点までの距離の平均"""
    return torch.cdist(points, data2d).min(dim=1).values.mean().item()


random_cloud = torch.randn(1000, 2, generator=generator)
print("作った点        ：", round(mean_nearest_distance(new_points), 3))
print("ただのノイズの点：", round(mean_nearest_distance(random_cloud), 3))
```

作った点のほうが、ただのノイズの点よりずっと小さい（本物に近い）値になります。

### やってみよう

学習の繰り返しの回数 `range(3000)` を `range(300)` に減らして、網を作り直し（`net2d` の作成から）、もう一度、生成して図と距離を見てみましょう。学習が足りないと、点の形はどうなりますか。見たら、`range(3000)` に戻して、もう一度、学習し直しておきます（例題の問3で、この `net2d` を使います）。

## 8×8 の数字の画像で作る

同じ仕組みを、手書き数字の画像（第6回「PyTorch で分類」から使っている sklearn の手書き数字、8×8 画素、1797枚）に使います。違いは、点が2個の数の並びだったところが、画像では64個の数の並びになることだけです。網に入る数が増えるだけで、考え方は変わりません。

画素の値は 0 から 16 なので、`-1` から `1` の範囲にそろえます（ノイズが、平均 0 を中心に混ざるため）。

さらに、ここでは、**「どの数字を作るか」を網に教えます**。次の節で説明するように、これが「文章から画像を作る」仕組みの、一番小さな形です。数字のラベル（0 から 9）は、番号を数のベクトルに直す部品（`nn.Embedding`。第13回「Transformer の考え方」でトークンの番号に使った、学習で決まるベクトルの表）に通して、網に入れます。

```python
digits = load_digits()
images = torch.tensor(digits.data / 16 * 2 - 1, dtype=torch.float32)   # -1 から 1 に
labels = torch.tensor(digits.target)
print(images.shape)

# このあと使う、段階とノイズの設定（点のときより、段階を増やした）
T_img = 100
betas_img = torch.linspace(0.001, 0.08, T_img)
alphas_img = 1 - betas_img
alpha_bar_img = torch.cumprod(alphas_img, dim=0)
print("ab の最後：", round(alpha_bar_img[-1].item(), 4))


def show_rows(rows, titles, n=10):
    """rows は画像の束のリスト。各行に、先頭の n 枚を並べて描く（-1〜1 の値を 0〜1 に直す）"""
    fig, axes = plt.subplots(len(rows), n, figsize=(n * 1.0, len(rows) * 1.2), squeeze=False)
    for r, (imgs, title) in enumerate(zip(rows, titles)):
        for c in range(n):
            ax = axes[r, c]
            ax.imshow(((np.asarray(imgs[c]) + 1) / 2).reshape(8, 8), cmap="gray_r", vmin=0, vmax=1)
            ax.set_xticks([])
            ax.set_yticks([])
        axes[r, 0].set_ylabel(title, rotation=0, ha="right", va="center")
    plt.show()
```

点のときの `T`、`betas`、`alphas`、`alpha_bar` とは別に、画像用の `T_img`、`betas_img`、`alphas_img`、`alpha_bar_img` を作りました（`add_noise` の最後の引数に `alpha_bar_img` を渡して、画像用の設定で使います）。まず、ノイズを足す流れを、1枚の画像で見ます。

```python
generator = torch.Generator().manual_seed(0)
one = images[:1]                                    # 先頭の1枚
steps = [0, 20, 40, 60, 80, 99]
row = [add_noise(one, torch.tensor([t]), torch.randn(one.shape, generator=generator), alpha_bar_img)[0]
       for t in steps]
show_rows([row], [f"t を {steps} と進める"], n=len(steps))
```

段階が進むほど、数字が見えなくなり、最後は、ただの砂嵐になります。ここから、逆に、数字を取り出すのが、今回の目的です。

網を作ります。入力は、ノイズ入りの画像（64個）、段階 `t`（1個）、ラベルの埋め込み（16個）です。出力は、ノイズ（64個）です。ラベルには、`0` から `9` に加えて、**「ラベルなし」を表す番号 `10`** も用意します。学習のとき、ときどき（10回に1回ほど）ラベルをわざと「ラベルなし」に差し替えます。理由は、あとの「条件の強さを変える」で分かります。

網は、第13回「Transformer の考え方」と同じ `class 名前(nn.Module):` の型で書きます（`__init__` に部品を並べ、`forward` に計算の順番を書く。クラスそのものは 教材1 第2部 第5回「クラス」で習います）。

```python
class DigitDenoiser(nn.Module):
    def __init__(self):
        super().__init__()
        self.label_embedding = nn.Embedding(11, 16)    # 0〜9 と、「ラベルなし」の 10
        self.body = nn.Sequential(
            nn.Linear(64 + 1 + 16, 256), nn.ReLU(),
            nn.Linear(256, 256), nn.ReLU(),
            nn.Linear(256, 256), nn.ReLU(),
            nn.Linear(256, 64),
        )

    def forward(self, x, t, label):
        h = torch.cat([x, (t.float() / T_img)[:, None], self.label_embedding(label)], dim=1)
        return self.body(h)


torch.manual_seed(0)
net = DigitDenoiser()
optimizer = torch.optim.Adam(net.parameters(), lr=0.001)

generator = torch.Generator().manual_seed(0)
for step in range(4000):
    idx = torch.randint(0, len(images), (128,), generator=generator)
    x0 = images[idx]
    label = labels[idx].clone()
    label[torch.rand(128, generator=generator) < 0.1] = 10   # 1割は「ラベルなし」にする
    t = torch.randint(0, T_img, (128,), generator=generator)
    noise = torch.randn(x0.shape, generator=generator)

    loss = nn.functional.mse_loss(net(add_noise(x0, t, noise, alpha_bar_img), t, label), noise)
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()
    if step % 1000 == 0:
        print(step, round(loss.item(), 3))
```

学習の中身は、点のときと同じです。違うのは、網が大きくなったことと、ラベルを渡していることだけです。

## 数字を指定して画像を作る

点のときと同じ手順で、ノイズから画像を作ります。`label` に、作りたい数字を渡します。途中の様子として、`0` から `9` の数字を、1枚ずつ、ノイズから作る流れを記録します。

```python
def sample_images(label, record_at=(), guidance=0.0):
    """ノイズから、label で指定した数字の画像を作る（guidance は、次の節で説明する）"""
    n = len(label)
    no_label = torch.full((n,), 10)
    x = torch.randn(n, 64, generator=generator)
    record = {}
    for t in reversed(range(T_img)):
        tt = torch.full((n,), t)
        with torch.no_grad():
            pred = net(x, tt, label)
            if guidance > 0:
                pred = pred + guidance * (pred - net(x, tt, no_label))
        x = (x - betas_img[t] / (1 - alpha_bar_img[t]).sqrt() * pred) / alphas_img[t].sqrt()
        if t > 0:
            x = x + betas_img[t].sqrt() * torch.randn(n, 64, generator=generator)
        if t in record_at:
            record[t] = x.clone()
    return x.clamp(-1, 1), record


want = torch.arange(10)                          # 0, 1, ..., 9 を1枚ずつ
made, record = sample_images(want, record_at=(80, 60, 40, 20))

show_rows([record[80], record[60], record[40], record[20], made],
          ["t=80", "t=60", "t=40", "t=20", "最後"])
```

上の行ほど途中の様子で、一番下の行が、できあがった画像です。砂嵐から、だんだん数字の形が浮かんでくるのが分かります。`clamp(-1, 1)` は、画素の値を -1 から 1 の範囲に収める操作です。

本当に指定した数字ができているかは、目で見るだけでなく、数でも確かめられます。ここでは、本物の画像で学習した、ふつうの分類器（ロジスティック回帰。第2回「機械学習の考え方（急ぎ足）」で数字の画像を分けたときと同じものです）に、作った画像を判定させて、指定した数字と合っている割合を求めます。

```python
judge = LogisticRegression(max_iter=2000).fit(digits.data / 16, digits.target)


def match_rate(made_images, wanted):
    """作った画像を判定器に見せて、指定した数字と一致した割合を返す"""
    predicted = judge.predict((made_images.numpy() + 1) / 2)
    return (predicted == wanted.numpy()).mean()


many_labels = torch.arange(10).repeat(20)        # 0〜9 を20枚ずつ、200枚
made_many, _ = sample_images(many_labels)
print("指定した数字と一致した割合：", match_rate(made_many, many_labels))
show_rows([made_many[i::10][:10] for i in range(0, 10, 3)], ["0 を指定", "3 を指定", "6 を指定", "9 を指定"])
```

この教材の環境では、約 0.88 でした。100% にならない分は、8×8 画素では人が見ても迷う形があることや、画像がまだ崩れていることが考えられます。どちらなのかは、一枚ずつ見ないと分かりません。

同じ数字を指定しても、毎回、少しずつ違う画像ができます。出発点のノイズと、途中で足す小さなランダムさが違うからです。本物の画像を写しているのではなく、「その数字らしい」画像を新しく作っています。

### やってみよう

`show_rows` の行に出す数字を、`range(0, 10, 3)`（0、3、6、9）から `range(1, 10, 3)`（1、4、7）などに変えて、ほかの数字も見てみましょう。

## 文章から画像を作る仕組み

数字のラベルを渡して、その数字を作る、という上の仕組みを、少し広げると、「文章から画像を作る」仕組みになります。

- 数字のラベル（0〜9）の代わりに、**文章**を渡す
- 文章は、第11回「文章をベクトルにする」のように、数の並び（**埋め込み**）に直す。意味の近い文章は、近いベクトルになる。ここでは、`nn.Embedding` が数字のラベルを埋め込みにした部分が、文章を埋め込みにする別のモデルに置き換わる、と考えればよい
- ノイズを取り除く網は、ノイズ入りの画像と段階に加えて、**文章の埋め込みも見ながら**、ノイズを答える。「この文章に合う画像になるように、ノイズを取り除く」ように学習する
- 学習には、画像と、その画像を説明する文章の組を、大量に使う

作るときは、ただのノイズと、ユーザーが書いた文章（の埋め込み）を渡して、ノイズを取り除く繰り返しを行います。文章が違えば、取り除く向きが変わり、違う画像ができます。この回の `label` が、文章に変わっただけです。

実際の画像生成のモデルは、ここに、いくつかの工夫を加えています。ここでは名前と役割だけ紹介します。

- 網は、第13回「Transformer の考え方」で見た注意の仕組みを持つものが多く、画像の各場所が、文章のどの言葉に注目するかを、注意で決めている
- 画像をそのままではなく、第12回「縮めて戻す網（オートエンコーダ）」のような網（オートエンコーダの仲間）で**小さな表現に縮めた空間（潜在の空間）で拡散を行う**モデルがある。画像は画素が多く、そのまま拡散するのは重いので、縮めた世界でノイズを取り除き、最後にデコーダで画像に戻す。Stable Diffusion と呼ばれるモデルは、この考え方（潜在拡散モデル）を使っています

第12回の「縮めて戻す」と、この回の「ノイズから作る」が、実は、組み合わせて使われています。

## 条件の強さを変える

上で、学習のときに、ときどきラベルを「ラベルなし」に差し替えました。その目的は、**条件にどれだけ従うかを、作るときに調整する**ためです。

「ラベルありの答え」と「ラベルなしの答え」の**差**は、「ラベルがあることで、答えがどちらへ動いたか」を表します。この差を、さらに `guidance` 倍して足すと、ラベルに従う向きを強められます。上の `sample_images` の `guidance` の部分です。画像生成では、この考え方は**分類器なしの誘導**（classifier-free guidance）と呼ばれ、よく使われます（以前は、別に学習した分類器を使って向きを強めていたので、それと区別して「分類器なし」と呼びます）。強めるほど、指定に忠実になりますが、強すぎると、画像が不自然になったり、多様さが減ったりします。

試してみます。`guidance` を `0`（使わない）と `2` にして、一致した割合を比べます。

```python
for g in [0.0, 2.0]:
    generator = torch.Generator().manual_seed(1)      # 出発点のノイズをそろえる
    made_g, _ = sample_images(many_labels, guidance=g)
    print("guidance =", g, "一致した割合：", match_rate(made_g, many_labels))
```

`guidance` を強めると、一致した割合が上がります（この教材の環境では、`0` のとき 0.86、`2` のとき 1.0 でした。数は環境で変わります）。

画像生成のソフトで「guidance scale」として 7 などの数が出てくることがあります。多くは、ラベルありの答えを `scale` 倍、ラベルなしの答えを `scale - 1` 倍して引く書き方で、この回の `guidance` に 1 を足した数にあたります（ソフトによって書き方が違うことがあります）。

## 実例：ラベルなしで作ると、何が出るか

ラベルを「ラベルなし」（`10`）にすると、網は、どの数字を作るかを指定されません。そのとき、何が出るでしょうか。作ったものを、判定器に読ませて、数字ごとの枚数を数えます。

```python
generator = torch.Generator().manual_seed(2)
free_labels = torch.full((300,), 10)
made_free, _ = sample_images(free_labels)

predicted = judge.predict((made_free.numpy() + 1) / 2)
print("判定した数字ごとの枚数：", np.bincount(predicted, minlength=10))
show_rows([made_free[:10], made_free[10:20]], ["ラベルなし", "ラベルなし"])
```

指定しなくても、「何かの数字らしい」画像ができ、`0` から `9` のいろいろな数字が出てきます（この教材の環境では、`8` が多く、`0`、`2`、`6` が少ない偏りがありました。判定器の間違いも混ざるので、偏りの大きさは目安です）。網は、特定の数字ではなく、「手書き数字の集まり全体」の形を学んでいるからです。ここまでの流れで、拡散モデルは、データの集まり全体の形を学ぶもので、ラベルや文章は、その中から一部を選ぶ**条件**だと言えます。

ただし、この画像は、1797枚の小さな画像から学んだ、とても小さなモデルの結果です。大きなモデルが作る写真のような画像とは、規模がまったく違います。また、作った画像が、学習に使った画像とどれだけ似ているかは、画像が増えるほど、調べにくい問題になります。画像を作る AI を使うときの注意は、教材5 第2部 第7回「画像を作る AI を使う」でも触れます。

## 例題

### 問1（コードを少し変える）

点の拡散モデルで、段階の数 `T` を `50` から `10` に減らすと、作った点は、本物に近いままでしょうか。下のコードは、`T = 10` で、`betas` を作り直し、学習から生成までを一通りやる関数です。動かして、本物に近い度合いを表す値（小さいほど近い）を、`T = 50` のとき（上の「ノイズから点を作る」の値）と比べてください。そのあと、空のセルで、`T = 25` も試します（`beta_end` は、`T × beta_end` が約 7.5 になるように選ぶと、betas の合計がそろいます）。

```python
def train_and_generate_2d(num_steps, beta_end, n_train=3000):
    """段階が num_steps の点の拡散モデルを学習して、1000個の点を作り、近さを返す"""
    b = torch.linspace(0.001, beta_end, num_steps)
    a = 1 - b
    ab = torch.cumprod(a, dim=0)
    net_s = nn.Sequential(nn.Linear(3, 128), nn.ReLU(), nn.Linear(128, 128), nn.ReLU(), nn.Linear(128, 2))
    opt = torch.optim.Adam(net_s.parameters(), lr=0.001)
    g = torch.Generator().manual_seed(0)
    for _ in range(n_train):
        idx = torch.randint(0, len(data2d), (256,), generator=g)
        x0 = data2d[idx]
        t = torch.randint(0, num_steps, (256,), generator=g)
        noise = torch.randn(x0.shape, generator=g)
        xt = ab[t].sqrt()[:, None] * x0 + (1 - ab[t]).sqrt()[:, None] * noise
        loss = nn.functional.mse_loss(net_s(torch.cat([xt, (t / num_steps)[:, None]], dim=1)), noise)
        opt.zero_grad()
        loss.backward()
        opt.step()
    x = torch.randn(1000, 2, generator=g)
    for t in reversed(range(num_steps)):
        with torch.no_grad():
            pred = net_s(torch.cat([x, torch.full((1000, 1), t / num_steps)], dim=1))
        x = (x - b[t] / (1 - ab[t]).sqrt() * pred) / a[t].sqrt()
        if t > 0:
            x = x + b[t].sqrt() * torch.randn(1000, 2, generator=g)
    return x, round(mean_nearest_distance(x), 3)


# 全部の段階の betas の合計が、T = 50 のとき（約 3.8）と同じくらいになるように、beta_end を大きくしてある
_, dist10 = train_and_generate_2d(10, 0.75)
print("T = 10：", dist10)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。train_and_generate_2d(10, 0.75) の呼び出しを、段階の数を変えて試したいです。答えは言わずに、beta_end をどう決めればよいかのヒントを 1 つだけください。」

### 問2（コードを少し変える）

数字の画像で、`guidance` を `0`、`1`、`4` にして、指定した数字との一致した割合を比べてください（`many_labels` と `match_rate` を使います）。強くすればするほど良いでしょうか。一致した割合だけでなく、`show_rows` で画像も見て考えてください。下のコードは `guidance = 1` の分です。

```python
generator = torch.Generator().manual_seed(1)
made_1, _ = sample_images(many_labels, guidance=1.0)
print(1.0, match_rate(made_1, many_labels))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。guidance を 0、1、4 に変えて、同じ書き方を繰り返したいです。答えは言わずに、繰り返しの書き方のヒントを 1 つだけください。」

### 問3（自分で書く）

点の拡散モデルで、生成のときに、**小さな乱数を足す部分を取り除く**（`if t > 0:` の中の行を使わない）と、点はどうなるでしょうか。`sample2d` を参考に、乱数を足さない版を書いて、1000個の点を作り、散布図に描いてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。拡散モデルの生成の関数から、途中で足すランダムな項だけを抜いた版を書きたいです。答えは言わずに、元の関数をコピーして別の名前の関数にするときに気をつけることのヒントを 1 つだけください。」

### 問4（自分で書く）

数字の画像で、**数字 `3` だけ**を、100枚作ってください（`guidance` は `2.0`）。その100枚を判定器に読ませて、`3` と判定された割合を表示し、先頭の10枚を `show_rows` で見てください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。すべて同じラベル（3）の 100 個のラベルを作って、画像を作るところから判定までやりたいです。答えは言わずに、同じ値を並べた配列の作り方のヒントを 1 つだけください。」

## この回のポイント

- 拡散モデルは、**ノイズを足す流れ**（計算だけ）の逆向きを、網に学習させる。「ノイズ入りのデータと段階を入れると、混ざったノイズを答える」網を作り、ただのノイズから、少しずつノイズを取り除いて、データらしいものを作る
- 数字のラベルを網に渡すと、その数字を作れる。文章から画像を作る仕組みは、ラベルを**文章の埋め込み**に置き換えたもの。作るときに、条件の強さを変える工夫（誘導）がある
- 画像を縮めた空間で拡散を行うモデルがあり、第12回「縮めて戻す網（オートエンコーダ）」の縮めて戻す仕組みとつながっている。この回の網は、とても小さいので、写真のような画像は作れない

この回の数は、この教材の動作確認の環境での値です。乱数を固定しても、PyTorch のバージョンや CPU で、数が少し変わることがあります。傾向（作った点のほうがノイズの点より本物に近い、ラベルを指定すると一致する、など）と合っていれば問題ありません。

## 解答

### 問1の解答

```python
for num_steps, beta_end in [(10, 0.75), (25, 0.3)]:
    _, dist = train_and_generate_2d(num_steps, beta_end)
    print("T =", num_steps, "：", dist)
```

この教材の環境では、`T = 10` で約 0.153、`T = 25` で約 0.085、上の `T = 50` で約 0.071 でした。段階の数が少ないと、1回で取り除くノイズが大きくなり、「少し取り除く」ことの近似が粗くなるので、本物から離れやすくなります。数は環境で少し違います。

### 問2の解答

```python
def variety(made_images, wanted):
    """同じ数字を指定した画像どうしの、画素ごとのばらつき（標準偏差）を、数字ごとに求めて平均する"""
    return np.mean([made_images[wanted == k].std(dim=0).mean().item() for k in range(10)])


print("本物の画像　　　　　 ばらつき：", round(variety(images, labels), 3))
for g in [0.0, 1.0, 4.0]:
    generator = torch.Generator().manual_seed(1)
    made_g, _ = sample_images(many_labels, guidance=g)
    print("guidance =", g, "一致した割合：", match_rate(made_g, many_labels),
          " ばらつき：", round(variety(made_g, many_labels), 3))
    show_rows([made_g[3::10][:10]], [f"3、g={g}"])
```

この教材の環境では、一致した割合は、`0` で 0.855、`1` と `4` はどちらも 1.0 で、`1` から先は、この数では差が出ませんでした（200枚すべてを、判定器が指定どおりの数字と読みました）。つまり、一致した割合だけでは、`1` と `4` のどちらが良いかは決められません。

そこで、同じ数字を指定した画像どうしが、どれだけ違うか（ばらつき）も測りました。本物の画像は約 0.33、`guidance` が `0`、`1`、`4` では、約 0.32、0.28、0.22 と、強くするほど小さくなりました。強くすると、**同じ数字の画像が、どれも似た形になる**（多様さが減る）ということです。画像を見ても、`4` では、濃淡のはっきりした、似た形の画像が並びます。指定に合うことと、多様さ・自然さは、引き換えになりやすく、「強くするほど良い」とは言えません。どのくらいがちょうど良いかは、目的と、画像を見て決めます。

### 問3の解答

```python
def sample2d_no_random(n):
    x = torch.randn(n, 2, generator=generator)
    for t in reversed(range(T)):
        with torch.no_grad():
            pred = net2d(torch.cat([x, torch.full((n, 1), t / T)], dim=1))
        x = (x - betas[t] / (1 - alpha_bar[t]).sqrt() * pred) / alphas[t].sqrt()
    return x


generator = torch.Generator().manual_seed(0)
no_random = sample2d_no_random(1000)
plt.figure(figsize=(4, 4))
plt.scatter(no_random[:, 0], no_random[:, 1], s=4)
plt.title("乱数を足さずに作った点")
plt.axis("equal")
plt.show()
print(round(mean_nearest_distance(no_random), 3))
```

この教材の環境では、点の横と縦のばらつき（`no_random.std(dim=0)`）が、約 0.35 と 0.60 で、本物（どちらも約 1）より小さくなりました。散布図でも、点は真ん中のあたりに寄り集まり、三日月の外側の部分には、ほとんどありません。2つの三日月の間の、本物の点が無い所にも、多くの点があります。作った点から見た「本物に近い度合い」は 0.11 で、乱数を足したときの 0.071 より大きくなりました。**逆に、本物の各点から、一番近い作った点までの距離の平均**（`torch.cdist(data2d, no_random).min(dim=1).values.mean()`）は、約 0.30 で、乱数を足したとき（約 0.04）よりずっと大きくなりました。つまり、作った点は、**三日月の全体を覆えていません**。この作り方の式は、途中で乱数を足すことを前提にしているので、その行だけを取り除くと、点が広がらなくなります。生成の途中の小さなランダムさは、作るものの多様さを保つ役割があります。

### 問4の解答

```python
generator = torch.Generator().manual_seed(3)
threes = torch.full((100,), 3)
made_threes, _ = sample_images(threes, guidance=2.0)
print("3 と判定された割合：", match_rate(made_threes, threes))
show_rows([made_threes[:10]], ["3 を指定"])
```

`torch.full((100,), 3)` は、すべて `3` の長さ100の配列を作ります。

次の回：第19回「通してやってみる」
