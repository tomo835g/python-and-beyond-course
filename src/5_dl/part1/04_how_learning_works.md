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

# 教材5「ディープラーニングの基本と AI の使い方」第1部 第4回　学習の仕組み

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/04_how_learning_works.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 損失（予想の悪さを1つの数にしたもの）と勾配（パラメータを動かしたときの損失の変わり方）を説明できる
- 勾配降下法を NumPy で書き、学習率が大きすぎたり小さすぎたりするとどうなるかを見て説明できる
- 小さなネットワークで、誤差逆伝播（勾配を出力の側から順に求める方法）を手で計算し、数値微分で確かめられる

## 先に済ませておく回

- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」
- 教材5 第1部 第1回「この教材での AI の使い方」
- 教材5 第1部 第2回「機械学習の考え方（急ぎ足）」
- 教材5 第1部 第3回「ニューラルネットワークの仕組み」

第3回「ニューラルネットワークの仕組み」では、重みが決まったネットワークで、入力から出力を計算しました（順伝播）。この回では、その**重みを、データから自動で決める**仕組み、つまり学習を、**NumPy だけ**で作ります。ディープラーニング用の道具の PyTorch は、第5回「PyTorch の基本」から使います。この回で手作りするのは、PyTorch がまとめてやってくれる計算の中身を知るためです。

## 学習の流れ：損失を測って、パラメータを少し動かす

第2回「機械学習の考え方（急ぎ足）」で見たとおり、学習は「損失が小さくなる数を探すこと」でした。ディープラーニングでは、次の4つを何回も繰り返して探します。

1. 今のパラメータで、予想を出す（順伝播）
2. 予想の悪さを、**損失**という1つの数にする
3. パラメータを少し動かしたとき、損失がどう変わるか（**勾配**）を求める
4. 損失が**下がる向き**に、パラメータを少し動かす

この回では、3 の「勾配を求める」ところを、小さな例から順に作っていきます。まず、パラメータが1つだけの、いちばん単純な場合から始めます。

## 損失：パラメータが1つの場合

部屋の広さから家賃を当てるモデル「家賃 = w × 広さ + b」を考えます。データは、疑似データをその場で作ります（本当の規則は「家賃 = 2 × 広さ + 1」で、そこにばらつきを足します。広さは 10 m² を 1 とした数、家賃は万円です）。

```python
import numpy as np

rng = np.random.default_rng(0)
area = rng.uniform(1, 5, size=20)                      # 広さ（10 m² が 1）
rent = 2 * area + 1 + rng.normal(0, 0.3, size=20)      # 家賃（万円）。ばらつきを足してある

def mse_loss(w, b):
    pred = w * area + b                    # 予想
    return np.mean((pred - rent) ** 2)     # 平均二乗誤差：外れの2乗の平均

print(round(mse_loss(0.0, 1.0), 2), round(mse_loss(2.0, 1.0), 2), round(mse_loss(3.0, 1.0), 2))
```

第2回「機械学習の考え方（急ぎ足）」と同じ、**平均二乗誤差**です。`w` だけを動かし、`b` は `1.0` に固定したとき、損失は `w = 0` で `43.79`、`w = 2` で `0.04`、`w = 3` で `11.03` ほどです。`w` が本当の値（2）に近いほど小さくなっています。`w` を細かく動かして、損失の形を図にします。まず、グラフで日本語を使うための準備をします（数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

w_values = np.linspace(-1, 5, 200)
losses = [mse_loss(w, 1.0) for w in w_values]

plt.figure(figsize=(6, 4))
plt.plot(w_values, losses, color="red")
plt.xlabel("w（b は 1.0 に固定）")
plt.ylabel("損失")
plt.title("w を動かしたときの損失")
plt.show()
```

`w = 2` あたりが一番低い、お椀の形になります。学習とは、このお椀の**底を探すこと**です。ただし、パラメータが何百万もあるネットワークでは、お椀の形を全部描いて底を見つけることはできません。今いる場所の、**傾き**だけを手がかりに、下る向きへ少しずつ進みます。

### やってみよう

`mse_loss(2.0, 1.0)` の `2.0` を `1.0` や `2.5` に変えて、損失を見てみましょう。どちらも `2.0` のときより大きくなります（`1.0` で `10.97`、`2.5` で `2.8` ほどです）。見たら、そのままで構いません（元に戻す変更はありません）。

## 勾配：今いる場所の傾き

お椀の斜面のある場所で、`w` を少し増やしたとき、損失がどれだけ変わるか、その変わる割合が**傾き**です。損失をパラメータで見たときの傾きを、**勾配**といいます（パラメータが複数あるときは、パラメータごとの傾きを並べたものです）。傾きがマイナスなら、`w` を増やすと損失は減ります。プラスなら、`w` を増やすと損失は増えます。

傾きは、**数値微分**で求められます。`w` をほんの少し（`h`）だけ前後にずらして、損失の差を `2h` で割る方法です。

```python
def numerical_derivative(f, x, h=1e-5):
    return (f(x + h) - f(x - h)) / (2 * h)   # 前後にずらした差を、幅で割る

slope = numerical_derivative(lambda w: mse_loss(w, 1.0), 0.5)
print(round(slope, 2))
```

`lambda w: ...` は、短い関数をその場で作る書き方です（`def` で名前を付けた関数の、簡単な版です）。ここでは「`w` を受け取って、`b = 1.0` のときの損失を返す関数」を作って、`numerical_derivative` に渡しています。`w = 0.5` のところの傾きは、`-32.83` ほどです。大きなマイナスなので、`w` を増やすと、損失は大きく減る場所だと分かります。

平均二乗誤差には、式で傾きを求める方法もあります。1件分の損失 `(w × x + b − y)²` を `w` で微分すると、`2 × (w × x + b − y) × x` になるので、その平均です。`b` についても同じで、最後の `× x` が無くなります。

```python
def grad_w(w, b):
    error = w * area + b - rent
    return np.mean(2 * error * area)   # w での傾き

def grad_b(w, b):
    error = w * area + b - rent
    return np.mean(2 * error)          # b での傾き

print(round(grad_w(0.5, 1.0), 2))
```

`-32.83` と、数値微分と同じ数が出ます。式を使うと、同じ計算を何度も繰り返さずに済み、速く求められます。数値微分は遅いのですが、**式で求めた傾きが合っているかを確かめる**ときに、とても役に立ちます。この回の後半で、何度も使います。

### やってみよう

`numerical_derivative` の `0.5` を `2.0` に変えて、傾きを見てみましょう。底に近いので、`0` に近い数になります（`0.03` ほどです）。見たら、`0.5` に戻しておきます。

## 勾配降下法：傾きと逆向きに、少しずつ進む

傾きが分かったので、傾きと**逆向き**に、少しずつ進みます。1回の更新は、次の式です。

`新しい w = 今の w − 学習率 × 傾き`

**学習率**は、「傾きの何倍だけ動くか」を決める数で、人が決めます。この更新を繰り返す方法を、**勾配降下法**といいます。`w = 0` から始めて、20回繰り返します。

```python
w = 0.0
learning_rate = 0.05
w_history = [w]
loss_history = [mse_loss(w, 1.0)]

for step in range(20):
    w = w - learning_rate * grad_w(w, 1.0)   # 傾きと逆向きに、少し動かす
    w_history.append(w)
    loss_history.append(mse_loss(w, 1.0))

print(round(w, 3))
print(round(loss_history[0], 2), round(loss_history[1], 2), round(loss_history[-1], 3))
```

`w` は `1.999` ほどになり、本当の値の `2` にほぼ着きました。損失は、`43.79` から、1回目の更新後に `0.44` へ、20回後に `0.044` ほどまで下がります。傾きが急なうちは大きく動き、底に近づくと傾きが小さくなるので、動きも小さくなります。

### やってみよう

`w = 0.0` を `w = 5.0` に変えて、もう一度動かしてみましょう。右の斜面（傾きがプラス）から始めても、`w` は左へ動いて、`2` に近づきます（`1.999` ほどになります）。見たら、`0.0` に戻しておきます。

## 学習率：大きすぎても、小さすぎてもだめ

学習率は、人が決める数で、学習がうまくいくかどうかを大きく左右します。3つの値で、損失が下がる様子を比べます。

```python
def run_descent(learning_rate, steps=20):
    w = 0.0
    history = [mse_loss(w, 1.0)]
    for step in range(steps):
        w = w - learning_rate * grad_w(w, 1.0)
        history.append(mse_loss(w, 1.0))
    return w, history

fig, axes = plt.subplots(1, 3, figsize=(12, 3.5))
for ax, lr in zip(axes, (0.01, 0.05, 0.11)):
    w_end, history = run_descent(lr)
    ax.plot(history, color="red")
    ax.set_yscale("log")                     # 縦軸を対数目盛り（桁ごとに等間隔）にする
    ax.set_title(f"学習率 {lr}")
    ax.set_xlabel("更新の回数")
    ax.set_ylabel("損失")
    print(lr, round(w_end, 3), history[-1])
plt.tight_layout()                           # 図どうしの文字が重ならないように、間をあける
plt.show()
```

`set_yscale("log")` は、縦軸を対数目盛りにして、桁の違う数を1つの図に収めます。結果は次のとおりです。

- 学習率 `0.01`（小さい）：20回後でも `w` は `1.984` ほどで、損失は `0.046` ほど。下がってはいるが、ゆっくり
- 学習率 `0.05`：数回で底に着く（20回後 `w` は `1.999`、損失は `0.044` ほど）
- 学習率 `0.11`（大きい）：損失が**増え続け**、20回後には `4 × 10⁷`（4千万）ほどになる

学習率が大きすぎると、1回の更新で、お椀の底を**飛び越えて**、反対側のもっと高い場所に着きます。次はそこからさらに大きく飛び越えるので、行ったり来たりしながら、どんどん高くなります。これを、**発散**といいます。学習率が小さすぎると、安全ですが、底に着くまでに回数がかかります。ちょうどよい学習率は、問題ごとに違い、試して決めます。

### やってみよう

`(0.01, 0.05, 0.11)` を `(0.01, 0.05, 0.08)` に変えてみましょう。`0.08` は、発散する手前の大きさです。それでも `2` に近づきます（20回後の `w` は `1.992`、損失は `0.044` ほどになります）。発散するかどうかの境目は、この例では `0.08` と `0.11` の間にあります（`0.09` や `0.1` も試すと、確かめられます）。見たら、`0.11` に戻しておきます。

## パラメータが2つ以上のとき：勾配は、傾きを並べたもの

`w` と `b` の両方を動かすときも、やり方は同じです。`w` の傾きと `b` の傾きを、それぞれ求め、それぞれのパラメータを、傾きと逆向きに動かします。この2つの傾きを並べたものが、勾配です。

```python
w, b = 0.0, 0.0
learning_rate = 0.02
path = [(w, b)]
loss_curve = [mse_loss(w, b)]

for step in range(200):
    gw = grad_w(w, b)
    gb = grad_b(w, b)
    w = w - learning_rate * gw    # 2つのパラメータを、同時に動かす
    b = b - learning_rate * gb
    path.append((w, b))
    loss_curve.append(mse_loss(w, b))

print(round(w, 3), round(b, 3), round(loss_curve[-1], 4))
print(np.polyfit(area, rent, 1).round(3))
```

200回後、`w` は `2.007`、`b` は `0.972`、損失は `0.0454` ほどです。比べるために、`np.polyfit`（第2回「機械学習の考え方（急ぎ足）」でも使った、指定した次数の式を当てはめる関数。次数を `1` にすると直線です）で、損失が最小になる `w` と `b` を式で求めると、`[1.956 1.153]` です。勾配降下法の答えは、これに近づく途中にあります。回数を増やすと、もっと近づきます（1000回で `w = 1.957`、`b = 1.151` ほどです）。

`w` と `b` の組が、損失の平面の上を進む様子を、図にします。

```python
w_grid, b_grid = np.meshgrid(np.linspace(-0.5, 3.5, 100), np.linspace(-0.5, 3.0, 100))
loss_grid = np.zeros_like(w_grid)
for i in range(w_grid.shape[0]):
    for j in range(w_grid.shape[1]):
        loss_grid[i, j] = mse_loss(w_grid[i, j], b_grid[i, j])

path_array = np.array(path)
fig, axes = plt.subplots(1, 2, figsize=(11, 4))
axes[0].contour(w_grid, b_grid, np.log10(loss_grid), levels=15, cmap="Blues")
axes[0].plot(path_array[:, 0], path_array[:, 1], color="red", marker=".", markersize=3)
axes[0].set_xlabel("w")
axes[0].set_ylabel("b")
axes[0].set_title("損失の等高線と、進んだ道（赤）")
axes[1].plot(loss_curve, color="red")
axes[1].set_xlabel("更新の回数")
axes[1].set_ylabel("損失")
axes[1].set_title("損失が下がる様子")
plt.show()
```

`plt.contour` は、同じ値の場所を線で結ぶ、等高線を描く関数です（損失は桁が大きく違うので、`np.log10` で桁の数に直してから描いています）。左の図で、青い線は損失が同じ場所を結んでいて、真ん中ほど低い場所です。赤い点は、`w = 0, b = 0` から、等高線に直角に交わる向き（もっとも急に下る向き）へ進んでいます。右の図は、最初に急に下がり、あとはゆっくり下がる様子です。

等高線が細長い楕円なので、赤い道は、まず谷の底に向かってほぼ一直線に進み、そのあと谷に沿って、ゆっくり進んでいます。回数がかかるのは、このためです。

### やってみよう

`learning_rate = 0.02` を `0.04` に変えて、もう一度動かしてみましょう。進みが速くなって、200回後の損失が下がります（`0.0410` ほどになります）。見たら、`0.02` に戻しておきます。

## 誤差逆伝播：ネットワークの勾配を、出力の側から順に求める

ここまでは、損失が `w` や `b` で直接決まる、1段の式でした。ニューラルネットワークは層を重ねているので、損失は、何段もの計算の先にあります。層ごとの重みの傾きを求めるのが、**誤差逆伝播**（バックプロパゲーション）です。

考え方は、**連鎖律**（チェーンルール）と呼ばれる、微分の性質です。`a` が `b` に影響し、`b` が `c` に影響するとき、「`a` を少し動かしたときの `c` の変わり方」は、「`a` を動かしたときの `b` の変わり方」と「`b` を動かしたときの `c` の変わり方」の**かけ算**になります。ネットワークでは、計算の流れ（入力 → 隠れ層 → 出力 → 損失）を逆にたどって、かけ算をつないでいきます。まず「出力を少し動かすと、損失がどう変わるか」を求めます。それを使って「隠れ層の出力を少し動かすと、損失がどう変わるか」を求め、さらに「重みを少し動かすと、損失がどう変わるか」を求めます。このように、後ろから前へ進みます。

小さなネットワークで、手で計算します。入力は2つ、隠れ層は2つ（ReLU）、出力は1つで、1件のデータだけを考えます。損失は、`(出力 − 目標)²` です。

```python
def relu(z):
    return np.maximum(0, z)

x = np.array([[1.0, 2.0]])        # 入力（1件、数が2つ）
t = 2.0                           # 目標（本当の答え）

W1 = np.array([[0.5, -1.0],
               [0.3,  0.4]])      # 1段目の重み（2行 × 2列）
b1 = np.zeros(2)
W2 = np.array([[1.0],
               [-2.0]])           # 2段目の重み（2行 × 1列）
b2 = np.zeros(1)

# 順伝播：途中の値も、あとで使うので残しておく
z1 = x @ W1 + b1                  # 隠れ層の、ReLU を通す前
h = relu(z1)                      # 隠れ層の出力
o = h @ W2 + b2                   # ネットワークの出力
loss = ((o - t) ** 2).sum()       # 損失

print(z1, h, o, round(float(loss), 2))
```

`z1` は `[[ 1.1 -0.2]]`、`h` は `[[1.1 0. ]]`（2つ目は ReLU で `0` になりました）、出力 `o` は `1.1`、損失は `0.81` です。目標が `2` なのに、出力は `1.1` で、足りません。

次に、後ろから順に、傾きを求めます。式の形は、ここまでの連鎖律で決まります。

```python
# 逆伝播：出力の側から、順に傾きを求める
d_o = 2 * (o - t)              # 損失を出力 o で見た傾き：(o − t)² の微分
d_W2 = h.T @ d_o               # W2 での傾き：o = h @ W2 + b2 なので、h をかける
d_b2 = d_o.sum(axis=0)         # b2 での傾き（o は b2 だけ増える）
d_h = d_o @ W2.T               # 隠れ層の出力 h での傾き：W2 をかけて戻す
d_z1 = d_h * (z1 > 0)          # ReLU を戻す：z1 が正の所は 1 倍、負の所は 0 倍
d_W1 = x.T @ d_z1              # W1 での傾き：z1 = x @ W1 + b1 なので、x をかける
d_b1 = d_z1.sum(axis=0)        # b1 での傾き

print("d_o ", d_o)
print("d_W2", d_W2.ravel())
print("d_h ", d_h)
print("d_z1", d_z1)
print("d_W1", d_W1)
```

`.T` は、行列の行と列を入れ替えます（転置）。`z1 > 0` は、`z1` の各要素が正なら `True`、そうでなければ `False` で、`d_h * (z1 > 0)` のように計算に使うと、`True` は `1`、`False` は `0` として扱われます。結果は次のとおりです。

- `d_o` は `[[-1.8]]`。出力が目標より小さいので、出力を**増やせば**損失が減る（マイナス）
- `d_W2` は `[-1.98 0. ]`。1つ目の隠れ層の出力は `1.1` で、`-1.8` と `1.1` をかけた値です。2つ目は、出力が `0` なので、`W2` を動かしても出力は変わらず、傾きも `0` です
- `d_h` は `[[-1.8 3.6]]`。`W2` は `[1, -2]` なので、`-1.8` に `1` と `-2` をかけた値です
- `d_z1` は `[[-1.8 0.]]`。2つ目は、ReLU が `0` に切っていたので、`0` に戻ります。**ReLU が出力を 0 にしたニューロンには、傾きが届かない**ことが分かります
- `d_W1` は `[[-1.8 0.] [-3.6 0.]]`。入力 `[1, 2]` に、`d_z1` をかけた値です

この傾きが合っているか、数値微分で確かめます。パラメータを1つずつ前後にずらして、損失の変わり方を見ます。

```python
def numerical_grad(f, param, h=1e-5):
    """param の要素を1つずつ前後にずらして、f() の変わり方から傾きを求める"""
    grad = np.zeros_like(param)
    for i in np.ndindex(param.shape):      # 配列の、すべての位置を順に取り出す
        old = param[i]
        param[i] = old + h
        up = f()                           # 少し増やしたときの損失
        param[i] = old - h
        down = f()                         # 少し減らしたときの損失
        param[i] = old                     # 元に戻す
        grad[i] = (up - down) / (2 * h)
    return grad

def tiny_loss():
    return (((relu(x @ W1 + b1) @ W2 + b2) - t) ** 2).sum()

for name, param, analytic in (("W1", W1, d_W1), ("b1", b1, d_b1), ("W2", W2, d_W2), ("b2", b2, d_b2)):
    numerical = numerical_grad(tiny_loss, param)
    print(name, np.abs(numerical - analytic).max() < 1e-6)
```

`np.ndindex(param.shape)` は、配列のすべての位置（`(0, 0)`、`(0, 1)`、…）を順に取り出します。`param` は、関数の中で**その場で書き換えて**、終わったら元に戻しています（`tiny_loss` が、同じ `W1` などを見ているため）。4つとも `True` と出て、手で求めた傾きは、数値微分と一致しました。

この確認を、**勾配チェック**といいます。逆伝播は、式の書き間違いが起きやすいので、新しく書いたときは、小さな例で数値微分と比べておくと安心です。

### やってみよう

`t = 2.0` を `t = 1.1` に変えて、`d_o` と `d_W2` を見てみましょう。出力 `o` が目標と同じになるので、`d_o` は `0`、`d_W2` も `0` になります（損失も `0` です）。傾きが `0` なら、そこは底（動かす必要がない場所）です。見たら、`2.0` に戻しておきます。

## 誤差逆伝播を、何件ものデータと、何層にも広げる

上の計算は、1件のデータで、損失が1つでした。実際は、`N` 件のデータの損失の**平均**を使います。平均の傾きは、傾きの平均なので、同じ式を、`N` 件をまとめた行列で書けば、行列積が、件数ぶんの足し算を一度にやってくれます。ここでは、`d_o` を `N` で割って平均にしておきます。

ネットワークを、次の関数にまとめます。パラメータは、辞書（`params`）に入れます。

```python
def init_params(n_in, n_hidden, n_out, seed, scale):
    rng = np.random.default_rng(seed)
    return {"W1": rng.normal(0, scale, size=(n_in, n_hidden)), "b1": np.zeros(n_hidden),
            "W2": rng.normal(0, scale, size=(n_hidden, n_out)), "b2": np.zeros(n_out)}

def forward(params, X):
    z1 = X @ params["W1"] + params["b1"]
    h = relu(z1)
    o = h @ params["W2"] + params["b2"]
    return z1, h, o

def backward(params, X, z1, h, d_o):
    """出力での傾き d_o（件数 × 出力の数）から、各パラメータの傾きを求める"""
    d_h = d_o @ params["W2"].T
    d_z1 = d_h * (z1 > 0)
    return {"W1": X.T @ d_z1, "b1": d_z1.sum(axis=0),
            "W2": h.T @ d_o, "b2": d_o.sum(axis=0)}
```

`backward` は、さきほど手で書いた計算と同じ形で、`d_o`（損失を出力で見た傾き）だけ、損失の種類ごとに違います。**損失の種類が違っても、`backward` は同じものが使える**ことがポイントです。

まず、第3回「ニューラルネットワークの仕組み」の XOR を、**学習で**解きます。第3回では、人が考えて重みを決めましたが、今回は、乱数の重みから、勾配降下法で見つけます。隠れ層は4個にします。出力は、数を直接出す形（活性化関数なし）で、損失は平均二乗誤差です。`(出力 − 目標)²` の平均を出力で見た傾きは、`2 × (出力 − 目標) / N` です。

```python
X_xor = np.array([[0, 0], [0, 1], [1, 0], [1, 1]], dtype=float)
t_xor = np.array([[0], [1], [1], [0]], dtype=float)

def xor_loss(params):
    return np.mean((forward(params, X_xor)[2] - t_xor) ** 2)

params = init_params(2, 4, 1, seed=0, scale=1.0)
params["b1"] += 0.1     # ReLU がちょうど 0 になる場所（傾きが決まらない所）を避けるため、少しずらす

# 勾配チェック：逆伝播の傾きが、数値微分と合うか
z1, h, o = forward(params, X_xor)
grads = backward(params, X_xor, z1, h, 2 * (o - t_xor) / len(X_xor))
for name in params:
    numerical = numerical_grad(lambda: xor_loss(params), params[name])
    print(name, np.abs(numerical - grads[name]).max() < 1e-6)
```

4つとも `True` です（`lambda: xor_loss(params)` は、引数のない関数をその場で作る書き方で、`params` を書き換えながら呼ばれます）。逆伝播が、複数件・複数層でも合っていることが確かめられました。この `backward` を使って、学習します。

```python
learning_rate = 0.1
xor_losses = []

for step in range(2000):
    z1, h, o = forward(params, X_xor)
    xor_losses.append(np.mean((o - t_xor) ** 2))
    grads = backward(params, X_xor, z1, h, 2 * (o - t_xor) / len(X_xor))
    for name in params:
        params[name] -= learning_rate * grads[name]    # すべてのパラメータを、傾きと逆向きに動かす

print(round(xor_losses[0], 3), xor_losses[-1])
print(forward(params, X_xor)[2].ravel().round(3))
```

損失は、`2.8` から、ほぼ `0`（`10⁻²⁹` ほど）まで下がり、出力は `[0. 1. 1. 0.]` ほど（目標 `[0, 1, 1, 0]` とぴったり）になります。人が決めた重みではなく、**データから重みを見つけられました**。図にします。

```python
grid = np.linspace(0, 1, 101)
g1, g2 = np.meshgrid(grid, grid)
points = np.column_stack([g1.ravel(), g2.ravel()])
outputs = forward(params, points)[2].reshape(g1.shape)

fig, axes = plt.subplots(1, 2, figsize=(11, 4))
axes[0].plot(xor_losses, color="red")
axes[0].set_yscale("log")
axes[0].set_xlabel("更新の回数")
axes[0].set_ylabel("損失")
axes[0].set_title("XOR の学習：損失が下がる様子")
cs = axes[1].contourf(g1, g2, outputs, levels=20, cmap="Blues")
fig.colorbar(cs, ax=axes[1], label="出力")
axes[1].scatter([0, 1], [1, 0], color="red", s=80, clip_on=False, zorder=3, label="答えが 1")
axes[1].scatter([0, 1], [0, 1], color="black", s=80, clip_on=False, zorder=3, label="答えが 0")
axes[1].set_xlabel("x1")
axes[1].set_ylabel("x2")
axes[1].set_title("学習後の出力")
axes[1].legend(loc="lower center")
plt.show()
```

左の図は、損失が `2.8` から、ほぼ `0` まで、桁を落としながら下がります（縦軸は対数目盛りです）。右の図は、第3回で見た図と同じように、赤い点（答えが 1）の間を結ぶ帯が濃く、黒い点（答えが 0）の周りは薄くなっています。形は、第3回で人が作った重みとは違うかもしれませんが、4つの点については、同じ答えを出します。

学習は、**いつもうまくいくとは限りません**。最初の重み（乱数の種）によっては、損失が途中で下がらなくなることがあります。たとえば、隠れ層の ReLU が、どの入力でも `0` を出す状態になると、そのニューロンには傾きが届かなくなり、動けません（さきほどの手計算の `d_z1` の2つ目と同じです）。乱数の種を変えて、試してみましょう。

### やってみよう

`params = init_params(2, 4, 1, seed=0, scale=1.0)` の `seed=0` を `seed=5` に変えて、学習のセルまでを動かし直してみましょう。この種では、損失が `0.167` ほどで下がらなくなり、出力は `[0.333 1. 0.333 0.333]` ほどになります（目標 `[0, 1, 1, 0]` に合うのは2つ目だけで、ほかの3つは `0.333` のまま動きません）。見たら、`seed=0` に戻して、もう一度動かしておきます。

## 実例：手書き数字を、学習で見分ける

実例として、第3回「ニューラルネットワークの仕組み」の「64 → 16 → 10」のネットワークを、手書き数字のデータで**学習**させます。第3回では、学習前の正解率が `0.096`（当てずっぽうと同じ）でした。

分類なので、損失は、平均二乗誤差ではなく、**交差エントロピー**を使います。ネットワークが、正解の数字に付けた確率を `p` とすると、`−log(p)` がその1件の損失です。`p` が `1` なら `0`、`p` が小さいほど大きくなります。10種類に同じ確率（`0.1`）を付けた学習前の状態では、`−log(0.1)` で、約 `2.30` です。

ソフトマックスを通してから交差エントロピーを求めるとき、その損失を、ソフトマックスに入れる前の出力 `o` で見た傾きは、驚くほど簡単で、**`確率 − 正解（正解の数字の所だけ 1 の、10個の数）`** になります（この式の導き方は、この回では省きます）。これを `N` で割ったものを `d_o` として、さきほどと同じ `backward` に渡します。

手書き数字は、**練習用と確かめ用に分け**、学習には練習用だけを使い、確かめ用は、損失と正解率を測るためだけに使います（第2回「機械学習の考え方（急ぎ足）」の決まりです）。

```python
from sklearn.datasets import load_digits
from sklearn.model_selection import train_test_split

def softmax(o):
    e = np.exp(o - o.max(axis=1, keepdims=True))
    return e / e.sum(axis=1, keepdims=True)

def cross_entropy(o, y):
    p = softmax(o)
    return -np.mean(np.log(p[np.arange(len(y)), y] + 1e-12))   # 正解の数字に付けた確率の、-log の平均

digits = load_digits()
X_all = digits.data / 16
y_all = digits.target
X_train, X_test, y_train, y_test = train_test_split(X_all, y_all, test_size=0.25, random_state=0)
Y_train = np.eye(10)[y_train]     # 正解の数字の所だけ 1 の、10個の数（ワンホット表現）

print(X_train.shape, X_test.shape)
print(Y_train[:2].astype(int))
```

`np.eye(10)` は、10 × 10 の単位行列（対角線だけ 1）で、`np.eye(10)[y_train]` は、その行を、`y_train` の数字の番号で取り出します。結果は、正解の数字の所だけが `1` の行（**ワンホット表現**）になります。形は `(1347, 64)` と `(450, 64)` で、`Y_train` の最初の2行は、数字の `2` と `8` に対応する並びです（`[[0 0 1 0 0 0 0 0 0 0] [0 0 0 0 0 0 0 0 1 0]]`）。

先に、この `d_o` の式が合っているかを、数値微分で確かめます（5枚だけで、パラメータ全部を確かめます）。

```python
check_params = init_params(64, 16, 10, seed=0, scale=0.1)
X_five, y_five = X_train[:5], y_train[:5]

z1, h, o = forward(check_params, X_five)
d_o = (softmax(o) - np.eye(10)[y_five]) / len(y_five)
grads = backward(check_params, X_five, z1, h, d_o)

for name in check_params:
    numerical = numerical_grad(lambda: cross_entropy(forward(check_params, X_five)[2], y_five), check_params[name])
    print(name, np.abs(numerical - grads[name]).max() < 1e-6)
```

4つとも `True` です。1210個のパラメータすべてで、傾きが合いました。学習の関数を作ります。

```python
def train_digits(learning_rate, steps, seed=0):
    params = init_params(64, 16, 10, seed=seed, scale=0.1)
    history = {"train_loss": [], "test_loss": [], "train_acc": [], "test_acc": []}
    for step in range(steps):
        z1, h, o = forward(params, X_train)
        o_test = forward(params, X_test)[2]
        history["train_loss"].append(cross_entropy(o, y_train))
        history["test_loss"].append(cross_entropy(o_test, y_test))
        history["train_acc"].append((o.argmax(axis=1) == y_train).mean())
        history["test_acc"].append((o_test.argmax(axis=1) == y_test).mean())
        d_o = (softmax(o) - Y_train) / len(y_train)        # 交差エントロピーの傾き
        grads = backward(params, X_train, z1, h, d_o)
        for name in params:
            params[name] -= learning_rate * grads[name]
    return params, history

params_digits, history = train_digits(learning_rate=0.5, steps=300)

for step in (0, 10, 50, 100, 200, 299):
    print(step, round(history["train_loss"][step], 3), round(history["test_loss"][step], 3),
          round(history["train_acc"][step], 3), round(history["test_acc"][step], 3))
```

表示は、更新の回数、練習用の損失、確かめ用の損失、練習用の正解率、確かめ用の正解率の順です。練習用の損失は、`2.297` から、`0.484`（50回目）、`0.122`（200回目）、`0.083`（最後）と下がり、確かめ用の正解率は、`0.096` から、`0.896`（50回目）、`0.96`（200回目）、`0.969`（最後）ほどまで上がります。第3回で `0.096` だったネットワークが、同じ形のまま、重みを決めただけで、約97%当たるようになりました。

練習用と確かめ用の、損失と正解率を図にします。

```python
fig, axes = plt.subplots(1, 2, figsize=(11, 4))
axes[0].plot(history["train_loss"], color="red", label="練習用")
axes[0].plot(history["test_loss"], color="blue", linestyle="--", label="確かめ用")
axes[0].set_xlabel("更新の回数")
axes[0].set_ylabel("損失（交差エントロピー）")
axes[0].legend()
axes[1].plot(history["train_acc"], color="red", label="練習用")
axes[1].plot(history["test_acc"], color="blue", linestyle="--", label="確かめ用")
axes[1].set_xlabel("更新の回数")
axes[1].set_ylabel("正解率")
axes[1].set_ylim(0, 1)
axes[1].legend()
plt.show()
```

左は損失で、どちらも下がります。ただし、後半は、練習用の損失のほうが小さくなっていき、確かめ用との差が少しずつ開きます。右は正解率で、どちらも `0.9` あたりまで急に上がり、そのあとゆっくり上がります。練習用だけが下がり、確かめ用が上がり始めたら、過学習のしるしです（第2回「機械学習の考え方（急ぎ足）」）。

ここでは様子を見るために、確かめ用の損失を毎回測っていますが、学習（重みの更新）には使っていません。ただし、この図を見て「何回で止めるか」や「学習率をいくつにするか」を決めると、確かめ用に合わせて選んだことになり、確かめ用の情報が決めごとに漏れます（第2回の「データ漏れ」）。本来は、練習用の中からさらに一部を分けて、決めごとにはそちらを使い、確かめ用は最後に1回だけ測ります（このやり方は、教材4 第17回「交差検証とパラメータの調整」で扱います）。

### やってみよう

`train_digits(learning_rate=0.5, steps=300)` の `learning_rate` を `0.05` に変えて、最後の確かめ用の正解率（`history["test_acc"][-1]`）を見てみましょう。学習率が小さいので、300回では、まだ途中です（`0.833` ほどです）。見たら、`0.5` に戻しておきます。

## 例題

### 問1（コードを少し変える）

本文の、パラメータが1つの勾配降下法（`b = 1.0` に固定）を、`w = 5.0` から始めて、20回繰り返します。下のコードは、`w = 0.0` から始めて、最後の `w` を出します。動かしたあと、空のセルで、`w` の始めの値を `5.0` に変えて、最後の `w` を出してください（`1.999` ほどになります）。

```python
w = 0.0
for step in range(20):
    w = w - 0.05 * grad_w(w, 1.0)
print(round(w, 3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「勾配降下法の初心者です。始めの値だけ変えて、同じ繰り返しの結果を比べたいです。答えは言わずに、どこを変えればよいかのヒントを 1 つだけください。」

### 問2（コードを少し変える）

数値微分の `numerical_derivative` を使って、関数 `f(x) = x² − 4x` の、`x = 3` での傾きを出します。下のコードは、これを動かして `2.0` を出します。動かしたあと、空のセルで、関数を `f(x) = x³` に変えて、`x = 2` での傾きを出してください（`12.0` ほどになります。式で微分すると `3x²` で、`x = 2` なら `12` です）。

```python
slope = numerical_derivative(lambda x: x ** 2 - 4 * x, 3.0)
print(round(slope, 3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。lambda で書いた関数の式だけを変えて、同じ計算をもう一度したいです。答えは言わずに、どこを書き換えればよいかのヒントを 1 つだけください。」

### 問3（自分で書く）

ニューロン1つ（シグモイドを通す）の傾きを、連鎖律で求めて、数値微分と比べてください。入力 `x = 1.5`、重み `w = 0.8`、バイアス `b = -0.5`、目標 `t = 1.0` で、`z = w × x + b`、`p = sigmoid(z)`、損失は `(p − t)²` です。次の順に求めます。

1. `dL/dp = 2 × (p − t)`
2. `dp/dz = p × (1 − p)`（シグモイドの傾きです）
3. `dz/dw = x`、`dz/db = 1`
4. `dL/dw = dL/dp × dp/dz × dz/dw`、`dL/db = dL/dp × dp/dz × dz/db`

`w` の傾きは `-0.221`、`b` の傾きは `-0.147` ほどになります。数値微分（`numerical_derivative`）で、`w` と `b` の傾きを出して、一致することを確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「連鎖律の初心者です。シグモイドを通した1つのニューロンの、重みでの傾きを、手順を分けて書きたいです。答えは言わずに、最初に求める傾きのヒントを 1 つだけください。」

### 問4（自分で書く）

本文の `train_digits` を使って、学習率を `0.05`、`0.5`、`2.0` にして、300回学習したあとの、確かめ用の正解率を出してください。学習率ごとに、`for` 文で繰り返します（`0.05` で `0.833` ほど、`0.5` で `0.969` ほど、`2.0` で `0.153` ほどになります）。小さすぎても大きすぎてもうまくいかないことを確かめます（ここでは様子を見るためなので、確かめ用で比べています）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。関数に違う値を順に渡して、結果を並べて表示したいです。答えは言わずに、for 文の使い方のヒントを 1 つだけください。」

## この回のポイント

- 学習は、「予想を出す → 損失を測る → 勾配を求める → 傾きと逆向きにパラメータを少し動かす」の繰り返し。この動かし方が勾配降下法
- 学習率は、1回にどれだけ動かすか。大きすぎると発散し、小さすぎると遅い
- 勾配は、誤差逆伝播で、出力の側から順に、連鎖律のかけ算でつないで求める。ReLU が `0` にしたところには、傾きが届かない
- 逆伝播の式は、数値微分で確かめられる（勾配チェック）。損失が違っても、層を戻す部分（`backward`）は同じ形で使える
- 学習の結果は、確かめ用の損失や正解率で判断する。PyTorch は、この逆伝播の計算を自動でやってくれる。第5回「PyTorch の基本」で扱う

## 解答

### 問1の解答

```python
w = 5.0
for step in range(20):
    w = w - 0.05 * grad_w(w, 1.0)
print(round(w, 3))
```

`1.999` ほどになります。始めの値が、底の右側でも左側でも、傾きと逆向きに進めば、底に近づきます。

### 問2の解答

```python
slope = numerical_derivative(lambda x: x ** 3, 2.0)
print(round(slope, 3))
```

`12.0` と出ます。`x³` の傾きは `3x²` なので、`x = 2` で `12` です。`lambda x: ...` の式だけを変えれば、ほかの関数にも使えます。

### 問3の解答

```python
def sigmoid(z):
    return 1 / (1 + np.exp(-z))

x_n, w_n, b_n, t_n = 1.5, 0.8, -0.5, 1.0

# 連鎖律で求める
z_n = w_n * x_n + b_n
p_n = sigmoid(z_n)
dL_dp = 2 * (p_n - t_n)
dp_dz = p_n * (1 - p_n)
dL_dw = dL_dp * dp_dz * x_n
dL_db = dL_dp * dp_dz * 1.0
print(round(float(dL_dw), 3), round(float(dL_db), 3))

# 数値微分で確かめる
def loss_n(w, b):
    return (sigmoid(w * x_n + b) - t_n) ** 2

print(round(numerical_derivative(lambda w: loss_n(w, b_n), w_n), 3),
      round(numerical_derivative(lambda b: loss_n(w_n, b), b_n), 3))
```

連鎖律では `-0.221` と `-0.147`、数値微分でも同じ数が出ます。`p` は `0.668` ほどで、目標の `1` より小さいので、`w` と `b` を増やせば損失は減ります（傾きがマイナスです）。

### 問4の解答

```python
for lr in (0.05, 0.5, 2.0):
    _, hist = train_digits(learning_rate=lr, steps=300)
    print(lr, round(hist["test_acc"][-1], 3))
```

`0.05` では `0.833` ほど、`0.5` では `0.969` ほど、`2.0` では `0.153` ほどになります。`0.05` は、300回では足りず、途中の状態です。`2.0` は、大きすぎて、更新が行き過ぎて、学習がうまく進みません（正解率は、当てずっぽうに近い値です）。なお、本当に学習率を1つに決めるときは、本文で書いたとおり、確かめ用ではなく、練習用から分けたデータで比べます。

次の回：第5回「PyTorch の基本」
