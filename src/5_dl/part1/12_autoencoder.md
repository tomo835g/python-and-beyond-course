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

# 教材5「ディープラーニングの基本と AI の使い方」第1部 第12回　縮めて戻す網（オートエンコーダ）

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/12_autoencoder.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 入力を少ない数に縮めて、元に戻すニューラルネットワーク（**オートエンコーダ**）を PyTorch で作り、縮める数（**潜在の次元**）と、戻した画像の良さの関係を調べられる
- 縮めた数を2次元にして、数字の仲間ごとにまとまる様子を図で眺め、第11回「文章をベクトルにする」で使った PCA と見比べられる
- ノイズを取り除く使い方と、見たことのないものを見つける（異常の検出）使い方を、小さな例で動かせる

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
- 教材5 第1部 第8回「画像の分類」
- 教材5 第1部 第11回「文章をベクトルにする」

第6回「PyTorch で分類」と第7回「うまく学習させるコツ」では、手書き数字の画像（8×8 画素）を入力して、「何の数字か」という**正解**を当てる網を作りました。この回の網は、**正解を使いません**。入力した画像と、出てきた画像が**同じになる**ように学習します。「同じものを出すだけなら、何の役に立つのか」と思うかもしれません。ところが、網の途中に**狭い部分**（少ない数しか通れない場所）を作っておくと、網は、少ない数で画像の大事なところを表す方法を、自分で見つけるしかなくなります。この回では、その様子を見ます。

第11回「文章をベクトルにする」では、文章を数の並び（ベクトル）に直しました。この回は、画像を、自分で学習した少ない数の並びに直します。

計算はすべて CPU で、「やってみよう」を除けば、全部で1分ほどで終わります。使うのは、第6回から使っている sklearn の手書き数字（8×8 画素、1797枚）です。

## 準備：データと学習の道具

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
from sklearn.decomposition import PCA
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

print(torch.__version__)
```

バージョンの数字は、環境によって違います。

手書き数字を読み込みます。画素の値は 0 から 16 なので、16 で割って 0 から 1 にします（このあと、出力を 0 から 1 に収める関数を使うためです）。第6回「PyTorch で分類」と同じ分け方（練習用60%・検証用20%・確かめ用20%）で分けます。この回の網は、画像だけを使うので、正解の数字（`y_train` など）は、図に色を付けるときや、仲間はずれを選ぶときにだけ使います。

```python
digits = load_digits()
images = (digits.data / 16).astype(np.float32)   # (1797, 64)。8×8 画素を1列に並べたもの
labels = digits.target

X_train, X_rest, y_train, y_rest = train_test_split(
    images, labels, test_size=0.4, random_state=0, stratify=labels)
X_val, X_test, y_val, y_test = train_test_split(
    X_rest, y_rest, test_size=0.5, random_state=0, stratify=y_rest)

Xtr, Xva, Xte = torch.tensor(X_train), torch.tensor(X_val), torch.tensor(X_test)
print(Xtr.shape, Xva.shape, Xte.shape)
```

`torch.Size([1078, 64])`、`[359, 64]`、`[360, 64]` と出ます。

画像を並べて見る関数も作っておきます。1行に画像を並べ、行を重ねて、元の画像と、戻した画像などを見比べます。

```python
def show_rows(rows, titles, n=10):
    """rows は画像の束のリスト。各行に、先頭の n 枚を並べて描く"""
    fig, axes = plt.subplots(len(rows), n, figsize=(n * 1.0, len(rows) * 1.2), squeeze=False)
    for r, (imgs, title) in enumerate(zip(rows, titles)):
        for c in range(n):
            ax = axes[r, c]
            ax.imshow(np.asarray(imgs[c]).reshape(8, 8), cmap="gray_r", vmin=0, vmax=1)
            ax.set_xticks([])
            ax.set_yticks([])
        axes[r, 0].set_ylabel(title, rotation=0, ha="right", va="center")
    plt.show()

show_rows([X_val], ["検証用"])
```

## 縮めて戻す網を作る

オートエンコーダは、2つの部分をつなげた網です。

- **エンコーダ**：入力（64個の数）を、少ない個数の数に縮める部分
- **デコーダ**：縮めた数から、元の入力（64個の数）を作り直す部分

間にある、縮めた数のことを**潜在**（せんざい。表に出ていない、という意味）の表現と呼び、その個数を**潜在の次元**と呼びます。ここでは、潜在の次元を `k` とします。

学習では、入力と出力の**ずれ**を小さくします。ずれの測り方は、画素ごとの差を2乗して平均した、**平均二乗誤差**（MSE）です。正解のラベルは要りません。

```python
def make_ae(k, hidden=32):
    """64 → hidden → k → hidden → 64 のオートエンコーダ。k が潜在の次元"""
    return nn.Sequential(
        nn.Linear(64, hidden), nn.ReLU(),
        nn.Linear(hidden, k),                    # ここが狭い部分（潜在）
        nn.Linear(k, hidden), nn.ReLU(),
        nn.Linear(hidden, 64), nn.Sigmoid(),     # 出力を 0 から 1 に収める
    )

print(make_ae(8))
```

`nn.Sigmoid()` は、どんな数も 0 から 1 の間に収める関数です（第3回「ニューラルネットワークの仕組み」に出てきた、活性化関数の一つです）。画素の値が 0 から 1 なので、出力もそこに合わせます。

次は、学習の関数です。第8回「画像の分類」の `fit` とほぼ同じ形ですが、違いが3つあります。損失がクロスエントロピーから MSE に変わること、`DataLoader` を関数の中で作ること、`DataLoader` に入れる組が、入力と、**入力と同じ画像**（これが正解の代わり）であることです（`noise` は、あとの「ノイズを取り除く」で使うので、今は `0` のままにします）。

```python
def fit(model, X_in, X_val, epochs=60, lr=0.005, noise=0.0):
    """Adam で学習して、エポックごとの（練習用の損失, 検証用の損失）を返す。
    正解は、入力と同じ画像。noise が 0 より大きければ、入力にだけノイズを足す"""
    generator = torch.Generator().manual_seed(0)    # 混ぜ方とノイズの乱数を固定
    loader = DataLoader(TensorDataset(X_in, X_in), batch_size=64, shuffle=True,
                        generator=generator)
    optimizer = torch.optim.Adam(model.parameters(), lr=lr)
    history = []
    for epoch in range(epochs):
        model.train()
        total, count = 0.0, 0
        for xb, tb in loader:
            if noise > 0:
                xb = (xb + noise * torch.randn(xb.shape, generator=generator)).clamp(0, 1)
            loss = nn.functional.mse_loss(model(xb), tb)
            optimizer.zero_grad()
            loss.backward()
            optimizer.step()
            total += loss.item() * len(xb)
            count += len(xb)
        history.append((total / count, mse(model, X_val)))
    return history

def mse(model, X):
    """画像全体の平均二乗誤差（入力と出力のずれ）"""
    model.eval()
    with torch.no_grad():
        return nn.functional.mse_loss(model(X), X).item()
```

`torch.randn(形, generator=generator)` は、平均 0、標準偏差 1 の乱数を、指定した形で作ります。`generator=` で、乱数の出どころを、上で固定したものにしています。`clamp(0, 1)` は、値を 0 から 1 の間に収める関数です。ノイズを足して、範囲の外に出た値を切り落とします。`mse` は `fit` より後で作っていますが、`fit` を**動かす**ときまでに作ってあれば、問題ありません。では、潜在の次元を `k = 8` にして、学習します。64個の数を、8個に縮めます。

```python
torch.manual_seed(0)
ae8 = make_ae(8)
history = fit(ae8, Xtr, Xva)

print("練習用の損失", round(history[-1][0], 4), "検証用の損失", round(history[-1][1], 4))
```

損失の変化を、図にします。

```python
history_array = np.array(history)
plt.plot(history_array[:, 0], label="練習用")
plt.plot(history_array[:, 1], label="検証用")
plt.xlabel("エポック")
plt.ylabel("損失（平均二乗誤差）")
plt.legend()
plt.show()
```

練習用も検証用も、下がっていきます。第7回「うまく学習させるコツ」で見たように、練習用だけが下がり続けて、検証用が上がり始めたら、過学習のしるしです。ここでは、そうはなっていません。

数だけでは分かりにくいので、元の画像と、戻した画像を並べて見ます。

```python
ae8.eval()
with torch.no_grad():
    restored = ae8(Xva)

show_rows([Xva, restored], ["元の画像", "戻した画像"])
```

64個の数を8個に縮めたのに、数字は、だいたい読めます。ただし、細かいところはぼやけたり、別の数字に近い形になったりしています。

### やってみよう

`show_rows([Xva, restored], ...)` の、`Xva` と `restored` の2行に、**差**の行を足してみましょう。`(Xva - restored).abs()` が、画素ごとの差の大きさです。`show_rows([Xva, restored, (Xva - restored).abs()], ["元の画像", "戻した画像", "差"])` と書きます。差が大きい（黒い）のは、どのあたりでしょうか。

## 潜在の次元を変える

縮める数 `k` を変えると、戻した画像の良さは、どう変わるでしょうか。`k` を `2`、`4`、`8`、`16`、`32` にして、それぞれ学習し、検証用の損失を比べます。

比べる相手として、第11回「文章をベクトルにする」で使った **PCA**（主成分分析）も入れます。PCA は、データの散らばりが大きい向きを軸に選んで、少ない数で表し直す方法です。ニューラルネットワークを使わないので、「ニューラルネットワークで縮めるのと、どれだけ違うか」を知る物差しになります。`PCA(k)` で `k` 個に縮め、`inverse_transform` で元の64個に戻します。

```python
ks = [2, 4, 8, 16, 32]
ae_loss, pca_loss = [], []

for k in ks:
    torch.manual_seed(0)
    model = make_ae(k)
    fit(model, Xtr, Xva)
    ae_loss.append(mse(model, Xva))

    pca = PCA(n_components=k).fit(X_train)             # 練習用だけで作る
    restored_pca = pca.inverse_transform(pca.transform(X_val))
    pca_loss.append(((restored_pca - X_val) ** 2).mean())

print("k    オートエンコーダ  PCA")
for k, a, p in zip(ks, ae_loss, pca_loss):
    print(f"{k:<4} {a:.4f}            {p:.4f}")
```

`{k:<4}` は、`k` を、4文字分の幅に左に寄せて書く指定です（表の列をそろえるため）。

```python
plt.plot(ks, ae_loss, "o-", label="オートエンコーダ")
plt.plot(ks, pca_loss, "s--", label="PCA")
plt.xlabel("潜在の次元 k")
plt.ylabel("検証用の損失（小さいほど良い）")
plt.legend()
plt.show()
```

次のことが読み取れます。

- `k` を増やすと、どちらも損失が下がる。縮める量が少ないほど、元に戻しやすいので、当たり前です
- `k` が小さいときは、オートエンコーダのほうが、PCA より良い。PCA は直線的な縮め方だけですが、オートエンコーダは、曲がった縮め方もできるからです。どちらも練習用だけで作り、同じ検証用で測っているので、測り方の条件はそろっています
- `k = 16` で、ほぼ並び、`k = 32` では、PCA のほうが、ずっと良い（`0.0028` と `0.0104`）

`k = 32` で PCA が勝つ理由は、主に2つ考えられます。1つ目は、網の形です。`make_ae` の前後の層（`hidden`）は32個なので、`k = 32` では、潜在の前の層も、潜在と同じ32個の幅しかありません。しかも、そこを通るときに ReLU が負の数を `0` にするので、情報の一部が消えます。本当の狭い部分が、潜在ではなく、その手前にできているわけです。2つ目は、求め方です。PCA は、「直線的な縮め方の中で、いちばん良いもの」を、計算で、ぴったり求めます。32個あれば、手書き数字の散らばりの約97%を表せるので、曲がった縮め方の出番は、ほとんど残っていません。一方の網は、60エポックの学習で、少しずつ近づいているだけで、いちばん良い所まで、たどり着いているとは限りません。**網のほうが、いつも PCA に勝つわけではありません**。網の大きさや学習の長さで、結果は変わります。

### やってみよう

`fit(model, Xtr, Xva)` を `fit(model, Xtr, Xva, epochs=200)` に変えて、`k = 32` の、オートエンコーダの損失が、どこまで下がるか見ましょう（時間は、少しかかります）。PCA に追いつくでしょうか（この教材の環境では `0.0058` ほどで、下がりはしますが、PCA の `0.0028` には届きませんでした）。見たら、`epochs=200` を消して、元に戻しておきます。

## 潜在空間を2次元で眺める

`k = 2` にすると、潜在は、2個の数です。1枚の画像が、平面の上の**1つの点**になります。点を描けば、網が、画像をどう並べたかが見えます。点の色には、正解の数字を使います（学習には使っていません。眺めるためだけです）。

エンコーダの部分だけを取り出すには、`nn.Sequential` の最初から、潜在の層までを、スライスで取ります。`model[:3]` は、`Linear`、`ReLU`、`Linear` の3つです。2次元に縮めるのは難しいので、ここでは、前後の層を64個に広げ（`hidden=64`）、100エポック学習します（上の表の `k = 2` とは、設定が違います）。

```python
torch.manual_seed(0)
ae2 = make_ae(2, hidden=64)
fit(ae2, Xtr, Xva, epochs=100)
print("検証用の損失", round(mse(ae2, Xva), 4))

encoder2 = ae2[:3]                       # 64 → 64 → 2 の部分
with torch.no_grad():
    z_ae = encoder2(Xva).numpy()         # 検証用の画像の、潜在の座標（359 行 2 列）

pca2 = PCA(n_components=2).fit(X_train)
z_pca = pca2.transform(X_val)

fig, axes = plt.subplots(1, 2, figsize=(11, 4.5))
for ax, z, title in [(axes[0], z_ae, "オートエンコーダの潜在（2次元）"),
                     (axes[1], z_pca, "PCA（2次元）")]:
    sc = ax.scatter(z[:, 0], z[:, 1], c=y_val, cmap="tab10", s=12)
    ax.set_title(title)
ax.legend(*sc.legend_elements(), title="数字", fontsize=7, loc="best", ncol=2)
plt.show()
```

`sc.legend_elements()` は、点の色ごとの見本と名前の組を作ります。前に付けた `*` は、その組を、ばらして `legend` に渡す書き方です。2つの図は、軸の目盛りの大きさが違うので、形だけを見比べます。

どちらの図でも、同じ数字の点は、なんとなく近くに集まっています。教えていないのに、**数字の違いに沿って並ぶ**のは、数字の見た目の違いが、画像の違いの主な部分だからです。ただし、2個の数で10種類を分けるのは、さすがに無理があり、重なっているところがたくさんあります。どちらの図が、きれいに分かれて見えるかは、学習のやり直しなどで変わります。

**デコーダだけを取り出して使う**こともできます。平面の上の好きな点を選んで、デコーダに入れると、その点に対応する画像が出てきます。

```python
decoder2 = ae2[3:]                       # 2 → 64 → 64 の部分
grid = np.linspace(-1, 1, 8)             # 横方向に 8 個の点を選ぶ
centre = z_ae.mean(axis=0)               # 点の中心あたり
points = np.array([centre + [g * z_ae[:, 0].std() * 2, 0] for g in grid], dtype=np.float32)

with torch.no_grad():
    generated = decoder2(torch.tensor(points))
show_rows([generated], ["デコーダの出力"], n=8)
```

横方向に点を動かすと、出てくる数字の形が、少しずつ変わっていきます。学習に使っていない点からも、画像を作れる、ということです（これは、第18回「画像生成の仕組み」の、とても小さな入り口です）。

### やってみよう

`points` の作り方で、`[g * ..., 0]` の `0` の部分（縦方向）を、`g * z_ae[:, 1].std() * 2` に変えてみましょう（横と縦が同時に動き、斜めに動きます）。出てくる数字は、どう変わるでしょうか。

## ノイズを取り除く

オートエンコーダは、縮める途中で、細かい情報を捨てます。この性質は、**ノイズ**（余計な、でたらめな乱れ）を取り除くのに使えます。作り方は、少しの工夫だけです。学習のとき、入力に**わざとノイズを足し**、出力は**ノイズのない元の画像**に合わせます。網は、「ノイズが乗った画像から、元の画像を作る」ことを学びます。

`fit` の引数 `noise=0.3` で、入力に、標準偏差 `0.3` のノイズを毎回新しく足します。出力を合わせる相手は、ノイズを足す前の画像です。

```python
torch.manual_seed(0)
denoiser = make_ae(16, hidden=64)
history_denoiser = fit(denoiser, Xtr, Xva, noise=0.3)   # 返ってくる損失の記録が画面に並ばないように、名前を付けて受け取る
```

検証用の画像に、学習のときとは別の乱数でノイズを足して、きれいにできるか見ます（あとの問2で、学習のノイズの強さを比べて選ぶので、確かめ用ではなく、検証用を使います）。

```python
generator = torch.Generator().manual_seed(1)
noisy = (Xva + 0.3 * torch.randn(Xva.shape, generator=generator)).clamp(0, 1)

denoiser.eval()
with torch.no_grad():
    cleaned = denoiser(noisy)

print("ノイズ入りと元のずれ", round(nn.functional.mse_loss(noisy, Xva).item(), 4))
print("除去後と元のずれ    ", round(nn.functional.mse_loss(cleaned, Xva).item(), 4))
show_rows([Xva, noisy, cleaned], ["元の画像", "ノイズ入り", "除去後"])
```

ずれが、半分以下（`0.0526` から `0.0217`）になります。図でも、ノイズでかすんでいた数字が、読めるようになります。ただし、完全には戻りません。縮めている間に失った細かいところは、戻せないからです。

### やってみよう

`noise=0.3` で学習した `denoiser` に、ノイズなしの画像（`Xva`）を入れると、どうなるでしょうか。上で作った `mse` を使って `mse(denoiser, Xva)` を計算し、ノイズ入りの画像のとき（上の「除去後と元のずれ」）と比べましょう。

## 実例：見たことのないものを見つける

オートエンコーダの、もう一つの使い道が、**異常の検出**です。「普通のもの」だけで学習した網は、普通のものを、うまく戻せます。ところが、普通でないもの（学習で見たことのないもの）は、うまく戻せず、ずれが大きくなります。**ずれの大きさを、異常の目印にする**わけです。

工場の製品検査で、不良品の写真がほとんど手に入らないときなどに使われます。良品の写真だけで、学習できるからです。ここでは、手書き数字の `0` から `4` を「普通」、`5` から `9` を「異常」とみなします。学習には、普通の数字だけを使います。

```python
normal_train = Xtr[torch.tensor(y_train < 5)]
normal_val = Xva[torch.tensor(y_val < 5)]

torch.manual_seed(0)
detector = make_ae(8)
fit(detector, normal_train, normal_val)

def errors(model, X):
    """1枚ごとの、入力と出力のずれ（画素ごとの2乗の差の平均）"""
    model.eval()
    with torch.no_grad():
        return ((model(X) - X) ** 2).mean(dim=1).numpy()
```

しきい値（これより大きければ「異常」とする値）を決めます。検証用の、普通の画像のずれのうち、**小さいほうから95%**にあたる値にします。`np.quantile(配列, 0.95)` が、その値を返します。つまり、普通の画像の5%ほどは、間違えて「異常」にしてしまってもよい、という決め方です。しきい値を決めるのに、異常の画像は使いません（実際の場面では、異常の例は、ほとんど手に入らないからです）。確かめ用は、ここまで一度も使っていません。ここで、1回だけ使います。

```python
threshold = np.quantile(errors(detector, normal_val), 0.95)
print("しきい値", round(float(threshold), 4))

test_errors = errors(detector, Xte)
is_normal = y_test < 5

print("普通の数字を「異常」と判定した割合", round((test_errors[is_normal] > threshold).mean(), 3))
print("異常の数字を「異常」と判定した割合", round((test_errors[~is_normal] > threshold).mean(), 3))
```

`~is_normal` の `~` は、`True` と `False` を入れ替える記号で、「普通でない」を表します。学習で見ていない、`5` から `9` のうち、8割ほどを見つけられています。普通の数字を間違えて異常と言ってしまう割合は、3％ほどです（検証用で決めた5%に近い値です）。ただし、確かめ用の普通と異常は、それぞれ180枚ほどしかないので、割合は、数%くらいは、ぶれるものと考えます。また、しきい値を上げれば、普通を間違える割合は減りますが、見逃す異常が増えます。どちらの間違いを減らしたいかで、しきい値を決めます。数字ごとのずれの平均も見てみましょう。

```python
means = [test_errors[y_test == d].mean() for d in range(10)]
plt.bar(range(10), means, color=["tab:blue"] * 5 + ["tab:red"] * 5)
plt.axhline(threshold, color="gray", linestyle="--", label="しきい値")
plt.xticks(range(10))
plt.xlabel("数字")
plt.ylabel("ずれの平均")
plt.legend()
plt.show()
```

青い棒（普通の `0`〜`4`）は、しきい値より下、赤い棒（異常の `5`〜`9`）は、しきい値より上に出ます。ただし、これは平均です。1枚ずつ見ると、しきい値より下に入ってしまう異常の画像もあります（それが、見逃した2割です）。`8` と `9` の棒は、ほかの異常より低めです。高めの `5` と、低めの `9` について、元の画像と、網に通して戻した画像を並べて、違いを見てみます（確かめ用は使わず、検証用の画像で見ます）。

```python
fives = Xva[torch.tensor(y_val == 5)]        # 検証用の 5
nines = Xva[torch.tensor(y_val == 9)]        # 検証用の 9
detector.eval()
with torch.no_grad():
    fives_restored = detector(fives)
    nines_restored = detector(nines)
show_rows([fives, fives_restored, nines, nines_restored],
          ["元の 5", "戻した 5", "元の 9", "戻した 9"])
```

`5` は、戻すと、ぼやけて、別の形に崩れるものが多くあります。一方の `9` は、ぼやけてはいますが、`9` らしい形が、かなり残っています。網は `9` を一度も見ていないのに、`9` に近い形を作れています。`9` の形の部品（上の丸、右側の縦の線）が、普通の数字（`4` や `3` など）にも出てくるので、それを組み合わせて戻せてしまうのだと考えられます。戻せてしまう分、ずれが小さくなり、見逃しやすくなります（ここで見たのは `5` と `9` だけで、`8` で同じことが言えるかは確かめていません）。**「普通でないもの」が、普通に似ているほど、この方法では見つけにくくなります**。

## 例題

### 問1（コードを少し変える）

網の途中の、隠れ層の幅（`hidden`）を変えると、潜在の次元が同じでも、戻し方が変わるでしょうか。`k = 8` のまま、`hidden` を `8`、`32`、`128` にして学習し、検証用の損失を表示してください。下のコードを動かして、`hidden=32` のときの値を見たあと、空のセルで、ほかの2つを試します。

```python
torch.manual_seed(0)
model = make_ae(8, hidden=32)
fit(model, Xtr, Xva)
print(32, round(mse(model, Xva), 4))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。make_ae の hidden を 8、32、128 に変えて、それぞれ学習して、検証用の損失を並べて表示したいです。答えは言わずに、繰り返しの書き方のヒントを 1 つだけください。」

### 問2（コードを少し変える）

ノイズ除去で、学習のときのノイズの強さ（`noise=0.3`）を `0.1` と `0.5` に変えて、学習します。それぞれ、検証用の画像に、**強さ `0.3` のノイズ**を足したもの（上の `noisy`）を入力して、除去後と元のずれを表示し、`0.3` のとき（上の「除去後と元のずれ」）と比べてください。学習のときのノイズの強さによって、結果は変わるでしょうか。

```python
torch.manual_seed(0)
model = make_ae(16, hidden=64)
fit(model, Xtr, Xva, noise=0.1)
model.eval()
with torch.no_grad():
    print(0.1, round(nn.functional.mse_loss(model(noisy), Xva).item(), 4))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。ノイズの強さを変えて学習した網に、同じノイズ入りの画像を入れて、元の画像とのずれを比べたいです。答えは言わずに、何を変えて何を変えないのかを整理するヒントを 1 つだけください。」

### 問3（自分で書く）

潜在が2次元のオートエンコーダ（`ae2`、`encoder2`、`decoder2`）を使って、数字 `0` の画像の潜在の座標の平均と、数字 `1` の画像の潜在の座標の平均を求めてください。その2点の**ちょうど真ん中の点**を `decoder2` に入れて、出てくる画像を `show_rows` で表示してください（検証用の `Xva`、`y_val` を使います）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。潜在の座標の配列から、ラベルが 0 の行だけを取り出して平均を求め、2点の真ん中をデコーダに入れたいです。答えは言わずに、配列から条件で行を選ぶ書き方のヒントを 1 つだけください。」

### 問4（自分で書く）

異常の検出を、**逆**にします。`5` から `9` を「普通」にして学習し、`0` から `4` を「異常」とみなします。しきい値は、検証用の普通の画像のずれの、95%にあたる値にします。確かめ用で、普通と異常を、それぞれ何割「異常」と判定するかを表示してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。オートエンコーダの異常検出で、普通と異常の数字を入れ替えて、同じ手順をやり直したいです。答えは言わずに、どの行の条件を変えればよいかのヒントを 1 つだけください。」

## この回のポイント

- オートエンコーダは、入力を、少ない数（潜在）に縮めて、元に戻す網。**正解のラベルなしで、入力そのものを正解にして学習する**。狭い部分があるので、網は、大事なところだけを残す方法を見つける
- 潜在の次元を小さくするほど、戻した画像は粗くなる。PCA と比べると、小さい次元では網が良いが、**いつも勝つわけではない**。潜在を2次元にすると、点として眺められる
- 使い道は、ノイズ除去（入力にノイズを足して、ノイズなしを正解にする）と、異常の検出（普通のものだけで学習し、戻せないものを異常とする）。普通に似た異常は、見つけにくい

この回の数は、この教材の動作確認の環境での値です。乱数を `torch.manual_seed` で固定しても、PyTorch や scikit-learn のバージョン、CPU か GPU かで、数が少し変わることがあります。違う数が出ても、傾向（`k` を増やすと損失が下がる、ノイズ入りよりも除去後のほうがずれが小さい、など）と合っていれば問題ありません。

## 解答

### 問1の解答

```python
for hidden in [8, 32, 128]:
    torch.manual_seed(0)
    model = make_ae(8, hidden=hidden)
    fit(model, Xtr, Xva)
    print(hidden, round(mse(model, Xva), 4))
```

`hidden=8` では `0.0299`、`32` では `0.018`、`128` では `0.013` です。潜在の次元（`8`）が同じでも、前後の層が広いほど、縮める前と戻した後の計算が複雑にできて、戻し方が良くなります。ただし、広げるほど重みの数が増え、学習も重くなります。数字は、環境によって、少し違うことがあります。

### 問2の解答

```python
for strength in [0.1, 0.3, 0.5]:
    torch.manual_seed(0)
    model = make_ae(16, hidden=64)
    fit(model, Xtr, Xva, noise=strength)
    model.eval()
    with torch.no_grad():
        print(strength, round(nn.functional.mse_loss(model(noisy), Xva).item(), 4))
```

学習のときのノイズが `0.1` で `0.0246`、`0.3`（検証用に足したノイズと同じ強さ）で `0.0217`、`0.5` で `0.0249` です。検証用に足したノイズと同じ強さのときが、いちばん良くなりました。弱すぎると、ノイズを消す練習が足りず、強すぎると、元の画像の手がかりまで失われる、と考えられます。ただし、差は小さく（`0.003` ほど）、乱数を変えると順位が入れ替わることもありえます。ノイズ入りのままのずれは `0.0526` なので、どれも、何もしないよりは、ずっと良い値です。数字は、環境によって、少し違うことがあります。

### 問3の解答

```python
z0 = z_ae[y_val == 0].mean(axis=0)      # 数字 0 の座標の平均
z1 = z_ae[y_val == 1].mean(axis=0)      # 数字 1 の座標の平均
middle = ((z0 + z1) / 2).astype(np.float32)

with torch.no_grad():
    middle_image = decoder2(torch.tensor(middle[None, :]))
show_rows([middle_image], ["真ん中の点"], n=1)
```

`z_ae[y_val == 0]` は、ラベルが `0` の行だけを取り出します。`.astype(np.float32)` は、PyTorch の網に合わせて、数の種類を `float32` にそろえるためです。`middle[None, :]` は、先頭に長さ1の軸を足して、「1枚分の束」（1行2列）にする書き方です（第8回「画像の分類」の `a[:, None]` と同じ考え方です）。

真ん中の点から出てくる画像は、`0` と `1` を半分ずつ混ぜたような形にはなりません。この教材の環境では、`5` や `8` に少し似た、ぼんやりした形になりました。潜在の散布図で、`0` の点の集まりと `1` の点の集まりの間には、`8` や `5`、`7` の点があるからです（真ん中の点に近い点を調べると、多くが `8`、`5`、`7` でした）。潜在の空間では、2つの点の真ん中が、見た目の「中間」になるとは限らず、その場所にある別のものが出てくることがあります。どんな形になるかは、学習のやり直しなどで変わります。

### 問4の解答

```python
normal_train2 = Xtr[torch.tensor(y_train >= 5)]
normal_val2 = Xva[torch.tensor(y_val >= 5)]

torch.manual_seed(0)
detector2 = make_ae(8)
fit(detector2, normal_train2, normal_val2)

threshold2 = np.quantile(errors(detector2, normal_val2), 0.95)
test_errors2 = errors(detector2, Xte)
is_normal2 = y_test >= 5

print("普通を「異常」と判定した割合", round((test_errors2[is_normal2] > threshold2).mean(), 3))
print("異常を「異常」と判定した割合", round((test_errors2[~is_normal2] > threshold2).mean(), 3))
```

普通（`5` から `9`）を「異常」と判定した割合は `0.044`、異常（`0` から `4`）を「異常」と判定した割合は `0.822` です。普通と異常を入れ替えても、8割ほどを見つけられます。数字は、環境によって、少し違うことがあります。

次の回：第13回「Transformer の考え方」
