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

# 教材5「ディープラーニングの基本と AI の使い方」第1部 第5回　PyTorch の基本

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/05_pytorch_basics.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- PyTorch のテンソルと、その形（shape）を扱える
- 自動微分（`backward`）で勾配を求め、第4回「学習の仕組み」の手計算の勾配と一致することを確かめられる
- `nn.Linear`・損失・optimizer を使って、第4回と同じ学習を書き直せる。GPU があれば使える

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

第4回「学習の仕組み」では、損失を測り、勾配を求め、パラメータを動かす、という学習を、NumPy だけで作りました。勾配を求める式（逆伝播）は、層が増えるたびに手で書く必要がありました。この回で使う **PyTorch** は、ディープラーニング用のライブラリで、次の2つをやってくれます。

- 勾配を**自動で**求める（**自動微分**）
- 層・損失・パラメータの更新を、部品として用意している

この回では、第4回と**同じ問題、同じ学習**を PyTorch で書き直して、同じ答えになることを確かめます。PyTorch は Colab に最初から入っています（自分のパソコンでは、別に入れる必要があります）。分類（数字の見分けなど）は、第6回「PyTorch で分類」で扱う予定なので、この回は、数を予想する問題（**回帰**）だけを扱います。

```python
import numpy as np
import torch

print(torch.__version__)
```

バージョンの数字は、環境によって違います。

## テンソル：数を入れる箱

PyTorch で数を入れる箱は、**テンソル**です。NumPy の配列とほとんど同じものだと考えて構いません。違いは、あとで見る「勾配を覚える」「GPU に置ける」という働きがあることです。

```python
a = torch.tensor([1.0, 2.0, 3.0])
b = torch.tensor([[1.0, 2.0, 3.0],
                  [4.0, 5.0, 6.0]])

print(a)
print(b.shape, b.dtype)     # 形と、数の種類
print(a * 2 + 1)            # 配列と同じように、まとめて計算できる
print(b.sum(), b.mean())
print(b.sum(dim=0))         # dim=0：縦方向に足す（列ごとの合計）
```

`b.shape` は `torch.Size([2, 3])`（2行3列）、`b.dtype` は `torch.float32` です。`float32` は、小数を32ビットで持つ数の種類で、NumPy の標準（`float64`、64ビット）より、桁が少し粗い代わりに、メモリも計算も軽くなります。ディープラーニングでは、`float32` がよく使われます。`dim=0` は、NumPy の `axis=0` と同じで、`b.sum(dim=0)` は `[5. 7. 9.]` です。

NumPy の配列とは、互いに変換できます。

```python
arr = np.array([1.0, 2.0, 3.0])
t = torch.tensor(arr)           # 配列からテンソルへ
print(t.dtype)                  # NumPy の標準のまま float64 になる
t32 = torch.tensor(arr, dtype=torch.float32)
print(t32.dtype)
print(t32.numpy())              # テンソルから配列へ（グラフを描くときなどに使う）
```

`float64` と出てから、`float32` と出ます。PyTorch の層（あとで使う `nn.Linear` など）は `float32` が前提なので、NumPy のデータから作るときは、`dtype=torch.float32` を付けておきます。

### やってみよう

`b.sum(dim=0)` の `dim=0` を `dim=1` に変えて、動かしてみましょう。今度は行ごとの合計になり、`[ 6. 15.]` と出ます。見たら、`dim=0` に戻しておきます。

## 形（shape）：いちばん間違えやすいところ

PyTorch でつまずく原因のいちばんは、**形がそろっていない**ことです。第4回で使った家賃のデータで見てみます。同じ疑似データを、ここでも作ります（広さは 10 m² を 1 とした数、家賃は万円で、本当の規則は「家賃 = 2 × 広さ + 1」にばらつきを足したものです）。

```python
rng = np.random.default_rng(0)
area = rng.uniform(1, 5, size=20)                      # 広さ（10 m² が 1）
rent = 2 * area + 1 + rng.normal(0, 0.3, size=20)      # 家賃（万円）

x = torch.tensor(area, dtype=torch.float32)
y = torch.tensor(rent, dtype=torch.float32)
print(x.shape, y.shape)

x_col = x.reshape(-1, 1)        # 20個を、20行1列に並べ直す（-1 は「残りを自動で」）
y_col = y.reshape(-1, 1)
print(x_col.shape)
print((x_col - y).shape)        # 形が違うもの同士を引くと、どうなるか
print((x_col - y_col).shape)
```

`x` の形は `torch.Size([20])`（20個が1列に並ぶ）、`x_col` の形は `torch.Size([20, 1])`（20行1列）です。形が違う `x_col - y` は、エラーにならず、`torch.Size([20, 20])` になります。20行1列と、20個を組み合わせて、20 × 20の全組み合わせを計算してしまうからです（NumPy でも同じ、**ブロードキャスト**という決まりです）。意図した計算は、`x_col - y_col` の `torch.Size([20, 1])` です。

エラーが出ないまま、答えだけが違ってしまうので、気づきにくい間違いです。損失を求める前に、`.shape` を出して確かめる癖を付けましょう。

PyTorch の層は、データを「**件数 × 特徴の数**」の形で受け取ります。ここでは、広さが1つだけなので、`20 × 1` です。特徴が2つ（広さと駅からの距離など）なら、`件数 × 2` です。

### やってみよう

`x_col = x.reshape(-1, 1)` の `-1, 1` を `1, -1` に変えて、`print(x_col.shape)` を見てみましょう。`torch.Size([1, 20])`（1行20列）になり、下の `x_col - y_col` は、形がそろわずに、20 × 20 の結果になってしまいます。見たら、`-1, 1` に戻しておきます。

## 自動微分：勾配を PyTorch に求めてもらう

PyTorch のテンソルは、`requires_grad=True` を付けると、そのテンソルを使った計算を**全部覚えて**います。計算の最後の数（損失）に対して `.backward()` を呼ぶと、覚えた計算を後ろからたどって、連鎖律で勾配を求めます（第4回「学習の仕組み」の誤差逆伝播を、PyTorch が自動でやります）。求めた勾配は、そのテンソルの `.grad` に入ります。

まず、簡単な例です。`y = x² − 4x` の、`x = 3` での傾きです。第4回の問2で、数値微分で `2.0` を出した問題です。

```python
x_s = torch.tensor(3.0, requires_grad=True)
y_s = x_s ** 2 - 4 * x_s
y_s.backward()
print(x_s.grad)
```

`tensor(2.)` と出ます。式で微分すると `2x − 4` なので、`x = 3` で `2` です。第4回の数値微分と、同じ数です。

次に、第4回の家賃の損失の傾きを、PyTorch と、NumPy の式の両方で求めます。第4回では、`w = 0.5`、`b = 1.0` のとき、`w` の傾きが `-32.83` でした。

```python
w = torch.tensor(0.5, requires_grad=True)
b = torch.tensor(1.0, requires_grad=True)

loss = ((w * x + b - y) ** 2).mean()      # 平均二乗誤差
loss.backward()                           # 勾配を求める
print(round(loss.item(), 2), round(w.grad.item(), 2), round(b.grad.item(), 2))

# 第4回と同じ、NumPy の式
error = 0.5 * area + 1.0 - rent
print(round(np.mean(2 * error * area), 2), round(np.mean(2 * error), 2))
```

PyTorch の結果は `24.64 -32.83 -9.19`、NumPy の式の結果は `-32.83 -9.19` です。`w` の傾きは、第4回の `-32.83` と同じで、`b` の傾きも一致します。`.item()` は、数が1つだけのテンソルから、普通の Python の数を取り出します。

### やってみよう

`w = torch.tensor(0.5, ...)` の `0.5` を `2.0` に変えて、動かしてみましょう。底に近いので、`w` の傾きは `0` に近い数になります（`0.03` ほどです）。見たら、`0.5` に戻しておきます。

## 第4回の手計算と、自動微分を照らし合わせる

第4回の、入力2つ・隠れ層2つ（ReLU）・出力1つの小さなネットワークの勾配は、手で式を書いて求めました。同じネットワークを、PyTorch に任せます。式は1行も書きません。

```python
x_in = torch.tensor([[1.0, 2.0]])
target = 2.0

W1 = torch.tensor([[0.5, -1.0],
                   [0.3,  0.4]], requires_grad=True)
b1 = torch.zeros(2, requires_grad=True)
W2 = torch.tensor([[1.0],
                   [-2.0]], requires_grad=True)
b2 = torch.zeros(1, requires_grad=True)

out = torch.relu(x_in @ W1 + b1) @ W2 + b2     # 順伝播（relu は ReLU）
loss_tiny = ((out - target) ** 2).sum()
loss_tiny.backward()

print(round(loss_tiny.item(), 2))
print("W2.grad", W2.grad.ravel())
print("W1.grad", W1.grad)
```

損失は `0.81` で、第4回と同じです。`W2.grad` は `[-1.9800, 0.0000]`、`W1.grad` は `[[-1.8, 0.], [-3.6, 0.]]` で、第4回で手計算した `d_W2` と `d_W1` に、一致します。2つ目の隠れ層のニューロンは、ReLU が `0` にしているので、傾きが `0` です。

手で書いた逆伝播と、自動微分が同じ結果を出すので、**逆伝播の式を、自分で書かなくてよい**ことが分かります。層をいくつ重ねても、`.backward()` を呼ぶだけで済みます。

### やってみよう

`target = 2.0` を `target = 1.1` に変えて、最初から動かし直してみましょう。出力が目標と同じになるので、`W2.grad` も `W1.grad` もすべて `0` になります（第4回の「やってみよう」と同じです）。見たら、`2.0` に戻して、動かし直しておきます。

## 自動微分で、第4回と同じ学習を書く

第4回の、`w = 0`、`b = 0` から、学習率 `0.02` で、200回の勾配降下法を、自動微分で書きます。第4回では、`w` が `2.007`、`b` が `0.972`、損失が `0.0454` ほどになりました。

```python
w = torch.tensor(0.0, requires_grad=True)
b = torch.tensor(0.0, requires_grad=True)
learning_rate = 0.02
losses_manual = []

for step in range(200):
    loss = ((w * x + b - y) ** 2).mean()      # 1. 予想を出して、損失を測る
    losses_manual.append(loss.item())
    loss.backward()                           # 2. 勾配を求める
    with torch.no_grad():                     # 3. 更新（この間は、計算を覚えさせない）
        w -= learning_rate * w.grad
        b -= learning_rate * b.grad
    w.grad.zero_()                            # 4. 勾配を 0 に戻す
    b.grad.zero_()

print(round(w.item(), 3), round(b.item(), 3), round(losses_manual[-1], 4))
```

結果は `2.007 0.972 0.0455` で、`w` と `b` は第4回と同じです。最後の損失が、第4回の `0.0454` と最後の桁で違うのは、ここでは**更新する前**の損失を記録しているので、最後の数が、200回目の更新をする直前の損失だからです（第4回は、更新した後の損失を記録していました）。

2つ、説明が必要なところがあります。

- `with torch.no_grad():` は、「この中の計算は、勾配の計算のために覚えなくてよい」という意味です。パラメータの更新は、勾配を求める計算の一部ではないので、覚えさせません。付けずに `w -= ...` と書くと、`requires_grad=True` のテンソルをその場で書き換えることになり、エラー（`RuntimeError`）になります
- `w.grad.zero_()`（勾配を `0` に戻す）は、必要です。`.backward()` は、勾配を `.grad` に**足していく**ので、戻さないと、前の回の勾配が残って、混ざってしまいます

足されることは、次のように確かめられます。

```python
v = torch.tensor(1.0, requires_grad=True)
for i in range(3):
    (v * 2).backward()      # v での傾きは、いつも 2
    print(v.grad)
```

`tensor(2.)`、`tensor(4.)`、`tensor(6.)` と出ます。傾きはいつも `2` なのに、`2` ずつ足されていきます。

### やってみよう

`w.grad.zero_()` と `b.grad.zero_()` の2行の先頭に `#` を付けて消し、動かしてみましょう。それまでの勾配が全部混ざるので、`w` と `b` は、底を通り過ぎては戻ることを繰り返し、200回たっても落ち着きません（最後に `3.582 2.071 2.2806` ほどと出ます）。見たら、`#` を外して、元に戻しておきます。

## nn.Linear・損失・optimizer で書き直す

上のコードは、PyTorch が用意している部品で、もっと短く書けます。

- `nn.Linear(入力の数, 出力の数)`：「入力 × 重み + バイアス」の層。重み（`weight`）とバイアス（`bias`）を、持っています
- `nn.MSELoss()`：平均二乗誤差の損失
- `torch.optim.SGD(パラメータ, lr=学習率)`：パラメータを、傾きと逆向きに動かす係（optimizer）。第4回の勾配降下法と同じ更新をします。`SGD` は、「確率的勾配降下法」の略で、データを一部ずつ使うときの名前ですが、全部のデータを使う今は、勾配降下法と同じです

```python
from torch import nn

model = nn.Linear(1, 1)                   # 入力1つ、出力1つ：出力 = w × 入力 + b
nn.init.zeros_(model.weight)              # 第4回と同じ、w = 0、b = 0 から始める
nn.init.zeros_(model.bias)

loss_fn = nn.MSELoss()
optimizer = torch.optim.SGD(model.parameters(), lr=0.02)

losses_nn = []
for step in range(200):
    pred = model(x_col)                   # 予想（x_col は 20 行 1 列）
    loss = loss_fn(pred, y_col)           # 損失
    optimizer.zero_grad()                 # 勾配を 0 に戻す
    loss.backward()                       # 勾配を求める
    optimizer.step()                      # パラメータを更新する
    losses_nn.append(loss.item())

print(round(model.weight.item(), 3), round(model.bias.item(), 3), round(losses_nn[-1], 4))
```

`2.007 0.972 0.0455` と、同じ結果です。手で書いた手順のうち、勾配を `0` に戻す、勾配を求める、更新する、の3つが、`zero_grad`、`backward`、`step` の呼び出しになりました。PyTorch の学習のコードは、**どんなに大きなネットワークでも、この形**です。

- 予想を出す：`model(入力)`
- 損失を測る：`loss_fn(予想, 目標)`
- `optimizer.zero_grad()` → `loss.backward()` → `optimizer.step()`

2つの書き方の損失の下がり方を、重ねて図にします。まず、グラフで日本語を使うための準備をします（数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

w_fit = model.weight.item()
b_fit = model.bias.item()
line = np.linspace(0.8, 5.2, 50)

fig, axes = plt.subplots(1, 2, figsize=(11, 4))
axes[0].plot(losses_manual, color="red", linewidth=4, label="自動微分で手書き")
axes[0].plot(losses_nn, color="blue", linestyle="--", label="nn.Linear と optimizer")
axes[0].set_yscale("log")
axes[0].set_xlabel("更新の回数")
axes[0].set_ylabel("損失")
axes[0].set_title("損失が下がる様子（2つの線が重なる）")
axes[0].legend()
axes[1].scatter(area, rent, color="black", label="データ")
axes[1].plot(line, w_fit * line + b_fit, color="red", label="学習した直線")
axes[1].set_xlabel("広さ（10 m² が 1）")
axes[1].set_ylabel("家賃（万円）")
axes[1].set_title("学習した直線")
axes[1].legend()
plt.show()
```

左の図は、2つの書き方の損失が、ぴったり重なって下がる様子です（縦軸は対数目盛りです）。右の図は、学習した直線で、データの真ん中を通ります。

### やってみよう

`lr=0.02` を `lr=0.1` に変えて、`model = nn.Linear(1, 1)` から動かし直してみましょう。この例では、学習率が大きすぎて、損失が増え続け、`inf`（無限大）や `nan`（数ではない）になります（第4回の「学習率」と同じ、発散です）。見たら、`lr=0.02` に戻して、動かし直しておきます。

## 層を重ねる：nn.Sequential

層を重ねるときは、`nn.Sequential` に、上から順に並べます。第4回の XOR を、PyTorch で解きます。第4回と同じ、入力2つ、隠れ層4つ（ReLU）、出力1つ、損失は平均二乗誤差です。

```python
x_xor = torch.tensor([[0, 0], [0, 1], [1, 0], [1, 1]], dtype=torch.float32)
t_xor = torch.tensor([[0], [1], [1], [0]], dtype=torch.float32)

torch.manual_seed(0)                       # 重みの最初の乱数を固定する
net = nn.Sequential(
    nn.Linear(2, 4),                       # 入力2つ → 隠れ層4つ
    nn.ReLU(),                             # ReLU
    nn.Linear(4, 1),                       # 隠れ層4つ → 出力1つ
)
optimizer = torch.optim.SGD(net.parameters(), lr=0.1)

for step in range(2000):
    loss = nn.functional.mse_loss(net(x_xor), t_xor)
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()

print(loss.item() < 1e-6)
print(net(x_xor).detach().ravel().round(decimals=3))
```

`True` と、`[0. 1. 1. 0.]` ほどの出力が出ます。第4回で手作りした `forward` と `backward` が、`nn.Sequential` と `.backward()` の2つで済みました。`.detach()` は、「勾配の計算のための記録」を切り離して、結果だけを取り出すときに付けます（これを付けないと、表示に `grad_fn=...` という記録が混ざります）。

重みの最初の乱数は、`torch.manual_seed(0)` で固定します。この seed を `2` に変えると、第4回の「学習は、いつもうまくいくとは限りません」と同じように、出力が `[0.5 0.5 0.5 0.5]` のまま下がらなくなります。

なお、`torch.manual_seed` で固定しても、出てくる乱数や計算の細かい結果は、PyTorch のバージョンや、CPU か GPU かで変わることがあります。この回の、乱数で始める学習の数（ここの XOR、実例、問4）は、この教材の動作確認の環境での値です。違う数が出ても、学習がうまくいっていれば問題ありません。

### やってみよう

`torch.manual_seed(0)` の `0` を `2` に変えて、動かし直してみましょう。出力は `[0.5 0.5 0.5 0.5]` ほどになり、損失は `0.25` ほどで下がりません（上に書いたとおり、環境によっては、`2` でもうまくいくことがあります。そのときは、ほかの数も試してみましょう）。見たら、`0` に戻して、動かし直しておきます。

## GPU を使う

**GPU** は、同じ計算を大量に並べてこなすことが得意な部品で、大きなネットワークの学習は、GPU があると、ずっと速くなります。Colab では、画面上部のメニューの「ランタイム」から「ランタイムのタイプを変更」を選んで、GPU を選べます（メニューの名前や位置は、変わることがあります）。

PyTorch では、GPU のあるなしを確かめて、あれば使う、無ければ CPU を使う、と書くのが決まった書き方です。

```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
print(device)
```

GPU があれば `cuda`、無ければ `cpu` と出ます（`cuda` は、GPU を使うための仕組みの名前です）。このノートブックの動作確認は CPU で行っているので、手元で `cpu` と出ても、問題ありません。

GPU を使うには、**モデルと、データの両方を**、`.to(device)` で、その場所に送ります。

```python
model_dev = nn.Linear(1, 1).to(device)
x_dev = x_col.to(device)
y_dev = y_col.to(device)

optimizer = torch.optim.SGD(model_dev.parameters(), lr=0.02)
for step in range(200):
    loss = loss_fn(model_dev(x_dev), y_dev)
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()

print(round(loss.item(), 3))
print(model_dev.weight.device)
print(model_dev.weight.detach().cpu().numpy())   # NumPy に戻すときは、先に CPU に戻す
```

`.numpy()` や、グラフを描く関数は、CPU 上のテンソルしか受けつけません。GPU に置いたテンソルは、`.cpu()` で戻してから使います（数が1つだけのテンソルの `.item()` は、GPU の上でもそのまま使えます）。モデルとデータが違う場所にあると、「別々のデバイスにある」という趣旨のエラーが出ます。そのときは、`.to(device)` を忘れていないか、確かめます。

小さな家賃の例では、GPU を使っても速くなりません（データを GPU に送る手間のほうが大きいためです）。GPU が役に立つのは、第9回「学習済みモデルを使う」以降で出てくるような、大きなネットワークや、たくさんのデータのときです。

### やってみよう

Colab で GPU が使える場合は、「ランタイムのタイプを変更」で GPU にしてみましょう。タイプを変えると、それまでに作った変数が全部消えるので、ノートブックの最初のセルから、上の2つのセルまでを、順に動かし直します。`device` が `cuda` になり、`model_dev.weight.device` に `cuda:0` と出ます。見たら、ランタイムのタイプを CPU に戻して、もう一度、最初から動かし直しておきます（GPU を使えない場合は、何も変えず、そのままで構いません）。

## 実例：広さと駅からの距離で、家賃を予想する

ここまでの部品を、**特徴が2つ**のデータで使います。部屋の広さと、駅から歩く時間（分）から、家賃を予想します。疑似データを作ります（本当の規則は「家賃 = 2 × 広さ − 0.15 × 歩く時間 + 4」に、ばらつきを足したものです）。第2回「機械学習の考え方（急ぎ足）」の決まりどおり、データは**練習用と確かめ用に分け**、確かめ用は、最後に測るためだけに使います。

```python
rng = np.random.default_rng(1)
n = 100
area2 = rng.uniform(1.5, 6, size=n)               # 広さ（10 m² が 1）
walk = rng.uniform(1, 20, size=n)                 # 駅から歩く時間（分）
rent2 = 2 * area2 - 0.15 * walk + 4 + rng.normal(0, 0.4, size=n)

features = np.column_stack([area2, walk])         # 100 行 2 列
X_train_np, X_test_np = features[:80], features[80:]
y_train_np, y_test_np = rent2[:80], rent2[80:]

# 特徴の大きさをそろえる（平均と標準偏差は、練習用だけから求める）
mean = X_train_np.mean(axis=0)
std = X_train_np.std(axis=0)

def to_tensor(arr):
    return torch.tensor(arr, dtype=torch.float32)

X_train = to_tensor((X_train_np - mean) / std).to(device)
X_test = to_tensor((X_test_np - mean) / std).to(device)
y_train2 = to_tensor(y_train_np).reshape(-1, 1).to(device)
y_test2 = to_tensor(y_test_np).reshape(-1, 1).to(device)
print(X_train.shape, y_train2.shape)
```

`torch.Size([80, 2]) torch.Size([80, 1])` と出ます。広さは 1.5〜6、歩く時間は 1〜20 と、数の大きさが違います。大きさが違うと、学習率をうまく決めにくいので、特徴ごとに、平均を引いて、標準偏差で割って、大きさをそろえます。この平均と標準偏差は、**練習用だけから**求めて、確かめ用にも同じ値を使います（確かめ用の情報を使うと、データ漏れになります）。

学習は、さきほどと同じ形です。`nn.Linear` の入力の数を `2` にするだけです。

```python
torch.manual_seed(0)
model2 = nn.Linear(2, 1).to(device)               # 入力2つ：出力 = w1 × 広さ + w2 × 歩く時間 + b
optimizer = torch.optim.SGD(model2.parameters(), lr=0.1)

losses2 = []
for step in range(200):
    loss = loss_fn(model2(X_train), y_train2)
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()
    losses2.append(loss.item())

with torch.no_grad():                              # 確かめ用の損失は、勾配を覚えさせずに測る
    test_loss = loss_fn(model2(X_test), y_test2).item()
    baseline = loss_fn(torch.full_like(y_test2, y_train2.mean().item()), y_test2).item()

print(round(losses2[0], 1), round(losses2[10], 2), round(losses2[-1], 3))
print(round(test_loss, 3), round(baseline, 2))
```

練習用の損失は、`123.4` から、10回後に `1.57`、最後に `0.139` まで下がります。確かめ用の損失は `0.097` です。比べるために、「いつも練習用の家賃の平均を答える」予想の損失は、`7.38` ほどです。学習した予想のほうが、ずっと小さくなりました。

学習した重みを、元の単位（広さが1増えると家賃がいくら増えるか）に直します。標準偏差で割っていたので、重みを標準偏差で割れば、元の単位になります。

```python
w_std = model2.weight.detach().cpu().numpy().ravel()
b_std = model2.bias.item()

w_orig = w_std / std                      # 元の単位の重み
b_orig = b_std - (w_orig * mean).sum()    # 元の単位のバイアス
print(w_orig.round(2), round(b_orig, 2))

# 比べるために、式（最小二乗法）で求めた答え
A = np.column_stack([X_train_np, np.ones(len(X_train_np))])
print(np.linalg.lstsq(A, y_train_np, rcond=None)[0].round(2))
```

`[ 1.98 -0.15] 4.01` と出ます。本当の規則（`2`、`-0.15`、`4`）に近い値が、データから見つかりました。`np.linalg.lstsq` は、損失が最小になる重みを、式で直接求める関数で、同じ `[ 1.98 -0.15 4.01]` になります。勾配降下法は、同じ答えに、少しずつ近づいて着いたことになります。

予想と、実際の家賃を比べる図にします。

```python
with torch.no_grad():
    pred_test = model2(X_test).cpu().numpy().ravel()    # グラフ用に、CPU の NumPy に戻す

fig, axes = plt.subplots(1, 2, figsize=(11, 4))
axes[0].plot(losses2, color="red")
axes[0].set_yscale("log")
axes[0].set_xlabel("更新の回数")
axes[0].set_ylabel("損失（練習用）")
axes[0].set_title("損失が下がる様子")
axes[1].scatter(y_test_np, pred_test, color="blue")
lims = [y_test_np.min() - 0.5, y_test_np.max() + 0.5]
axes[1].plot(lims, lims, color="red", linestyle="--", label="予想 = 実際")
axes[1].set_xlabel("実際の家賃（万円）")
axes[1].set_ylabel("予想した家賃（万円）")
axes[1].set_title("確かめ用での、予想と実際")
axes[1].legend()
plt.show()
```

左は、損失が下がる様子です。右は、確かめ用の20件の、予想と実際の比べです。点が赤い破線（予想と実際が等しい線）の近くに並んでいれば、よく当たっています。

ただし、この例の学習率 `0.1` は、様子を見ながら決めた値です。学習率をいくつか試して選ぶときに、確かめ用の損失を見て選ぶと、データ漏れになります（第4回の実例の最後の注意と同じです）。選ぶためのデータの分け方は、第6回「PyTorch で分類」で扱います。

## 例題

### 問1（コードを少し変える）

テンソルの形を、見て確かめます。下のコードは、2行3列のテンソルを作って、形と、行ごとの合計（`dim=1`）を出します。動かしたあと、空のセルで、`reshape` を使って、このテンソルを3行2列に並べ直して、形を出してください（`torch.Size([3, 2])` になります）。

```python
m = torch.tensor([[1, 2, 3],
                  [4, 5, 6]])
print(m.shape)
print(m.sum(dim=1))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。テンソルの形を変えたいです。答えは言わずに、reshape の使い方のヒントを 1 つだけください。」

### 問2（コードを少し変える）

自動微分を使って、`f(x) = x³` の、`x = 2` での傾きを出します。下のコードは、`f(x) = x² − 4x` の、`x = 3` での傾きを出します。動かしたあと、空のセルで、`f(x) = x³`、`x = 2` に変えてください（`12` になります。第4回の問2と同じ数です）。

```python
x_q = torch.tensor(3.0, requires_grad=True)
f = x_q ** 2 - 4 * x_q
f.backward()
print(x_q.grad)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。自動微分で、式だけ変えて傾きを出したいです。答えは言わずに、どこを書き換えればよいかのヒントを 1 つだけください。」

### 問3（自分で書く）

本文の家賃のデータ（`x_col`、`y_col`）を使って、`nn.Linear(1, 1)`（`w` と `b` は `0` から）で、学習率を `0.02`、`0.05`、`0.1` にして、200回学習したあとの、最後の損失を出してください。学習率ごとに、`for` 文で繰り返します（`0.02` で `0.0455` ほど、`0.05` で `0.0406` ほどになり、`0.1` では発散して、`inf` や `nan` になります）。第4回で見た、大きすぎる学習率の発散を、PyTorch でも確かめます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。学習率を変えながら、同じ学習を繰り返して、最後の損失を比べたいです。答えは言わずに、for 文の中に何を入れればよいかのヒントを 1 つだけください。」

### 問4（自分で書く）

曲線を、層を重ねたネットワークで当てはめます。`x = torch.linspace(-2, 2, 41).reshape(-1, 1)`、`y = x ** 2` を作り、`nn.Sequential` で、入力1つ → 16個の隠れ層（ReLU）→ 出力1つのネットワークを作って、学習率 `0.05` の `SGD` で2000回学習してください（重みの乱数は `torch.manual_seed(0)` で固定します）。損失は `nn.functional.mse_loss` です。最後の損失（`0.005` ほど）と、`x = 1.5` での予想（`2.36` ほどです。本当の値は `2.25` です）を出します。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。nn.Sequential で小さなネットワークを作って、学習のループを書きたいです。答えは言わずに、ループの中の4つの手順を、順に教えてください。」

## この回のポイント

- テンソルは、NumPy の配列に近い箱。形（`shape`）は「件数 × 特徴の数」にそろえる。形がずれると、エラーなしで答えが変わることがあるので、`.shape` で確かめる
- `requires_grad=True` と `.backward()` で、勾配が自動で求まる。第4回の手計算の勾配と、一致する。勾配は足されるので、更新のたびに `0` に戻す
- 学習の形は、「`model(入力)` で予想 → `loss_fn` で損失 → `optimizer.zero_grad()` → `loss.backward()` → `optimizer.step()`」。第4回の勾配降下法と、中身は同じ
- GPU を使うときは、モデルとデータの両方を `.to(device)` で送る。NumPy やグラフに戻すときは、`.cpu()` に戻す
- 分類（クラスを当てる問題）は、第6回「PyTorch で分類」で扱う予定

## 解答

### 問1の解答

```python
m = torch.tensor([[1, 2, 3],
                  [4, 5, 6]])
print(m.reshape(3, 2).shape)
```

`torch.Size([3, 2])` と出ます。`m.reshape(3, 2)` の `3` と `2` のかけ算は、もとの要素の数（6）と同じでなければなりません。片方を `-1` にすると、残りを自動で決めてくれます（`m.reshape(-1, 2)` でも同じです）。

### 問2の解答

```python
x_q = torch.tensor(2.0, requires_grad=True)
f = x_q ** 3
f.backward()
print(x_q.grad)
```

`tensor(12.)` と出ます。`x³` の傾きは `3x²` なので、`x = 2` で `12` です。第4回の数値微分と、同じ数が出ました。

### 問3の解答

```python
for lr in (0.02, 0.05, 0.1):
    m = nn.Linear(1, 1)
    nn.init.zeros_(m.weight)
    nn.init.zeros_(m.bias)
    opt = torch.optim.SGD(m.parameters(), lr=lr)
    for step in range(200):
        loss = nn.functional.mse_loss(m(x_col), y_col)
        opt.zero_grad()
        loss.backward()
        opt.step()
    print(lr, loss.item())
```

`0.02` で `0.0455` ほど、`0.05` で `0.0406` ほど、`0.1` で `inf`（環境によっては `nan`）と出ます。学習率 `0.1` は、更新のたびに底を飛び越えて、損失が増え続け、数が大きくなりすぎて、`inf` になります。第4回で、`w` だけを動かしたときの発散の境目は `0.08` と `0.11` の間でした。`0.1` は、それと同じくらいの大きさで、`b` も動かすこの例でも、発散しました。

### 問4の解答

```python
x_c = torch.linspace(-2, 2, 41).reshape(-1, 1)
y_c = x_c ** 2

torch.manual_seed(0)
net_c = nn.Sequential(nn.Linear(1, 16), nn.ReLU(), nn.Linear(16, 1))
opt = torch.optim.SGD(net_c.parameters(), lr=0.05)

for step in range(2000):
    loss = nn.functional.mse_loss(net_c(x_c), y_c)
    opt.zero_grad()
    loss.backward()
    opt.step()

print(round(loss.item(), 4))
print(round(net_c(torch.tensor([[1.5]])).item(), 2))
```

最後の損失は `0.0051`、`x = 1.5` での予想は `2.36` と出ます（重みの乱数で始めるので、環境によっては少し違う数になります）。本当の値の `2.25` に近いですが、ぴったりではありません。ReLU の隠れ層は、曲線を、短い直線をつないだ形で近づけるためです。隠れ層の数を増やすと、もっと近づきます。

次の回：第6回「PyTorch で分類」
