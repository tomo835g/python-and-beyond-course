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

# 教材5「ディープラーニングの基本と AI の使い方」第1部 第7回　うまく学習させるコツ

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/07_training_tips.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 学習率を変えたときの学習の様子と、最適化の方法（SGD と Adam）の違いを、動かして比べられる
- 入力を標準化する（平均と標準偏差は練習用だけから求める）ことと、早めに止める・Dropout・重みの減衰で過学習を抑えることを、PyTorch で書ける
- 学習曲線（エポックごとの損失の図）から、学習率が合わない・過学習している、といった状態を読み取り、検証用でモデルを選んで、確かめ用は最後に1回だけ測れる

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
- 教材5 第1部 第6回「PyTorch で分類」

第6回「PyTorch で分類」では、手書き数字（8×8 画素）を分類するモデルを、練習用・検証用・確かめ用の3つに分けたデータで学習しました。ただし、学習率は `0.1` と決め打ちで、うまくいかないときにどうするかは扱っていません。この回は、同じ手書き数字を使って、学習をうまく進めるための、次の道具を動かして試します。

- **学習率**を変える
- 最適化の方法を、SGD から **Adam** に変える
- 入力を**標準化**する
- 過学習を抑える：**早めに止める**、**Dropout**（ドロップアウト）、**重みの減衰**
- **学習曲線**を読む

どれも、「これを使えば必ず良くなる」という魔法ではありません。やってみて、検証用の成績で、効いたかどうかを確かめます。すべて CPU で、短い時間で動きます。

## 準備：第6回と同じデータと学習の道具

第6回「PyTorch で分類」と同じ手順で、データの読み込み、3つへの分割、モデル、`evaluate`、`fit` を用意します。この回は1本で完結するように、もう一度、全部書きます（コメントは、第6回で説明済みのところを短くしています）。

```python
import copy
import numpy as np
import torch
from torch import nn
from torch.utils.data import TensorDataset, DataLoader
from sklearn.datasets import load_digits
from sklearn.model_selection import train_test_split

print(torch.__version__)
```

```python
digits = load_digits()
X_all = digits.data / 16.0       # 画素の値を 0〜1 にする
y_all = digits.target            # 正解の数字（0〜9）

# 練習用 60%・検証用 20%・確かめ用 20%（第6回と同じ分け方）
X_train, X_rest, y_train, y_rest = train_test_split(
    X_all, y_all, test_size=0.4, random_state=0, stratify=y_all)
X_val, X_test, y_val, y_test = train_test_split(
    X_rest, y_rest, test_size=0.5, random_state=0, stratify=y_rest)

def to_float(arr):
    return torch.tensor(arr, dtype=torch.float32)

def to_label(arr):
    return torch.tensor(arr, dtype=torch.long)

Xtr, Xva, Xte = to_float(X_train), to_float(X_val), to_float(X_test)
ytr, yva, yte = to_label(y_train), to_label(y_val), to_label(y_test)

def make_loader(X, y):
    """ミニバッチ64枚ずつで取り出す DataLoader を作る（混ぜ方の乱数は固定）"""
    return DataLoader(TensorDataset(X, y), batch_size=64, shuffle=True,
                      generator=torch.Generator().manual_seed(0))

train_loader = make_loader(Xtr, ytr)
print(len(y_train), len(y_val), len(y_test))
```

`1078 359 360` と出ます。第6回「PyTorch で分類」では `train_loader` を直接作りましたが、この回は、入力を変えたデータで何回も使うので、`make_loader` という関数にしました。

モデルは、第6回と同じ形に、Dropout の位置（`drop`）を足したものです。`drop=0.0` なら、Dropout は何もしません（Dropout は、このあとの節で説明します）。

```python
def make_model(hidden=32, drop=0.0):
    return nn.Sequential(
        nn.Linear(64, hidden),
        nn.ReLU(),
        nn.Dropout(drop),         # drop=0.0 なら、何もしない
        nn.Linear(hidden, 10),
    )

def evaluate(model, X, y):
    """損失と正解率を返す"""
    model.eval()                                   # 予想するときのモード（Dropout は働かない）
    with torch.no_grad():
        logits = model(X)
        loss = nn.functional.cross_entropy(logits, y).item()
        accuracy = (logits.argmax(dim=1) == y).float().mean().item()
    return loss, accuracy
```

`fit` は、第6回の形を引き継ぎ、次の3つを足します。

- `optimizer_name`：`"sgd"` か `"adam"`（最適化の方法）
- `weight_decay`：重みの減衰の強さ（あとの節で説明します）
- `patience`：何エポック続けて検証用の損失が良くならなかったら止めるか（`None` なら、止めずに最後まで）

また、検証用のデータ（`X_val`、`y_val`）を、引数で渡すようにしました。あとで、入力を標準化したデータを渡すためです。戻り値も、（学習の記録, 検証用の損失がいちばん小さかったエポック）の2つになります。

```python
def fit(model, loader, X_val, y_val, epochs=30, optimizer_name="sgd", lr=0.1,
        weight_decay=0.0, patience=None):
    """学習して、（エポックごとの（練習用の損失, 検証用の損失, 検証用の正解率）, いちばん良かったエポック）を返す"""
    loader.generator.manual_seed(0)                # 混ぜ方の乱数を、最初の状態に戻す
    if optimizer_name == "adam":
        optimizer = torch.optim.Adam(model.parameters(), lr=lr, weight_decay=weight_decay)
    else:
        optimizer = torch.optim.SGD(model.parameters(), lr=lr, weight_decay=weight_decay)
    loss_fn = nn.CrossEntropyLoss()
    history = []
    best_loss, best_epoch, best_state = float("inf"), 0, None   # float("inf") は無限大。最初の検証用の損失は、必ずこれより小さい
    for epoch in range(1, epochs + 1):
        model.train()                              # 学習するときのモード（Dropout が働く）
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
        if val_loss < best_loss:                   # 検証用の損失が、これまでで最小なら、モデルの中身を取っておく
            best_loss, best_epoch = val_loss, epoch
            best_state = copy.deepcopy(model.state_dict())
        if patience is not None and epoch - best_epoch >= patience:
            break                                  # patience エポック続けて良くならなかったので、止める
    if patience is not None:
        model.load_state_dict(best_state)          # いちばん良かったときの中身に戻す
    return history, best_epoch
```

`model.state_dict()` は、モデルの中の重みなどを、名前つきで並べたものです。これを `copy.deepcopy` で**コピーして**取っておくのが、ポイントです（コピーしないと、学習が進むたびに、取っておいたはずの中身も一緒に変わってしまいます）。`model.load_state_dict(...)` で、取っておいた中身を、モデルに戻せます。`patience` を指定したときだけ、この「止める」と「戻す」が働くので、指定しなければ、第6回の `fit` と同じ動きです。

最後に、確認です。第6回と同じ設定（SGD、学習率 `0.1`、30エポック）で動かします。

```python
torch.manual_seed(0)
model = make_model()
history, _ = fit(model, train_loader, Xva, yva)
print([round(v, 3) for v in history[-1]])
```

練習用の損失が `0.198`、検証用の損失が `0.214`、検証用の正解率が `0.944` ほどです。第6回「PyTorch で分類」の、30エポック目と同じです。

## 学習率を変える

学習率は、1回の更新で、重みを動かす大きさを決める数です。第4回「学習の仕組み」で、大きすぎると発散することを見ました。第6回「PyTorch で分類」の問3でも、`0.01`、`0.1`、`0.5` を比べました。ここでは、範囲を広げて、SGD の学習率を5通りに変えます。学習の記録は、あとで図に使うので、`curves` という辞書にしまっておきます。

```python
curves = {}                       # 図に使うため、学習の記録（エポックごとの損失など）をしまっておく
for lr in (0.001, 0.01, 0.1, 0.5, 2.0):
    torch.manual_seed(0)
    net = make_model()
    hist, _ = fit(net, train_loader, Xva, yva, optimizer_name="sgd", lr=lr)
    curves[f"SGD 学習率 {lr}"] = hist
    print(lr, "練習用の損失", round(hist[-1][0], 3), "検証用の正解率", round(hist[-1][2], 3))
```

結果は、次のようになります。

| 学習率 | 練習用の損失（30エポック目） | 検証用の正解率 |
|---|---|---|
| 0.001 | 2.299 | 0.120 |
| 0.01 | 2.021 | 0.657 |
| 0.1 | 0.198 | 0.944 |
| 0.5 | 0.056 | 0.978 |
| 2.0 | 2.314 | 0.100 |

`0.001` では、30エポックたっても、損失が `2.3`（10クラスを当てずっぽうに選んだときの損失 `log 10` と同じくらい）から、ほとんど動きません。`0.01` は、少し動きましたが、足りません。`0.5` がいちばん良く、`2.0` は、学習がうまくいかず、損失がまったく下がりません。検証用の損失の変化を、図にします。

```python
!pip install matplotlib-fontja
```

```python
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

fig, ax = plt.subplots(figsize=(7, 4))
for (name, hist), color in zip(curves.items(), ("gray", "green", "blue", "red", "black")):
    ax.plot(np.arange(1, len(hist) + 1), [h[1] for h in hist], color=color, label=name)
ax.set_xlabel("エポック")
ax.set_ylabel("検証用の損失")
ax.set_title("学習率で、損失の下がり方が違う")
ax.legend(loc="upper right", ncol=2)     # 線に重ならないように、2列にして右上に置く
plt.show()
```

5本の線は、`0.5`（赤）がいちばん速く下がり、`0.1`（青）がそれに続きます。`0.01`（緑）はゆっくり下がり、`0.001`（灰色）はほぼ横ばいです。`2.0`（黒）は、1エポック目に `3.4` ほどまで上がったあと、`2.3` あたりに張りついたままです。灰色の線は、黒い線とほとんど重なっていて、見えにくくなっています。

学習率は、小さすぎると、エポックを増やさないと進まず、大きすぎると、学習が崩れます。ちょうど良い値は、モデルやデータで変わるので、検証用の成績を見て決めます。

### やってみよう

`for lr in (0.001, 0.01, 0.1, 0.5, 2.0):` の `0.5` を `1.0` に変えて、動かし直してみましょう。`1.0` では、練習用の損失が `0.021` ほど、検証用の正解率が `0.981` ほどになり、`0.5` より、さらに良くなります（`2.0` は崩れるので、この問題では、`1.0` までは、まだ学習できます）。ただし、この結果は、この問題だけのもので、大きいほど良い、という意味ではありません。見たら、`0.5` に戻して、動かし直しておきます（あとの図で `curves` を使います）。

## 最適化の方法：SGD と Adam

ここまで使ってきた `torch.optim.SGD` は、勾配に学習率をかけて、重みを動かす、いちばん素直な方法です。もう1つよく使われるのが **Adam** です。Adam は、過去の勾配の平均や大きさも使って、重みごとに、動かす大きさを自動で調整します。そのため、SGD より、学習率の選びが雑でも、うまく進むことが多い方法です。PyTorch では、`torch.optim.Adam(model.parameters(), lr=...)` と書きます（上の `fit` に入れてあります）。

Adam では、学習率の目安が、SGD より小さくなります。よく使われる出発点は、`0.001` です。SGD（`0.1`）と、Adam（`0.001` と `0.01`）を比べます。

```python
settings = [("SGD 0.1", "sgd", 0.1), ("Adam 0.001", "adam", 0.001), ("Adam 0.01", "adam", 0.01)]
for name, opt, lr in settings:
    torch.manual_seed(0)
    net = make_model()
    hist, _ = fit(net, train_loader, Xva, yva, optimizer_name=opt, lr=lr)
    curves[name] = hist
    print(name, "5エポック目の正解率", round(hist[4][2], 3), "30エポック目の正解率", round(hist[-1][2], 3))
```

結果は、次のようになります（検証用の正解率）。

| 方法と学習率 | 5エポック目 | 30エポック目 |
|---|---|---|
| SGD 0.1 | 0.794 | 0.944 |
| Adam 0.001 | 0.805 | 0.925 |
| Adam 0.01 | 0.928 | 0.967 |

この問題では、Adam の学習率 `0.01` が、5エポックの時点でも、30エポックの時点でも、最も良い値でした。ただし、`0.001` の Adam は、30エポックの時点では、SGD の `0.1` より、少し低くなっています。「Adam が、いつも SGD に勝つ」のではなく、**学習率が合っていれば、どちらでも学習できて、Adam は、合わせやすいことが多い**、くらいに受け取ってください。

```python
fig, ax = plt.subplots(figsize=(7, 4))
for name, color in (("SGD 0.1", "blue"), ("Adam 0.001", "green"), ("Adam 0.01", "red")):
    ax.plot(np.arange(1, 31), [h[2] for h in curves[name]], color=color, label=name)
ax.set_xlabel("エポック")
ax.set_ylabel("検証用の正解率")
ax.set_title("SGD と Adam の、正解率の上がり方")
ax.legend()
plt.show()
```

赤（Adam `0.01`）は、最初の数エポックで一気に上がります。青（SGD `0.1`）と緑（Adam `0.001`）は、それより遅れて上がります。

### やってみよう

`settings` の `("Adam 0.01", "adam", 0.01)` の `0.01` を `0.1` に変えて（名前の `"Adam 0.01"` もそのままで構いません）、動かし直してみましょう。Adam でも、学習率が大きすぎると、`0.1` では、30エポック目の検証用の損失が `0.421` と、`0.01` のとき（`0.100` ほど）より、ずっと大きくなり、正解率も `0.914` ほどに下がります。見たら、`0.01` に戻して、動かし直しておきます。

## 入力の標準化

第5回「PyTorch の基本」の実例では、特徴ごとに、平均を引いて標準偏差で割って、大きさをそろえました。これを**標準化**と呼びます。入力の大きさがそろうと、学習率の選びが楽になり、学習が速く進むことが多くなります。

手書き数字では、画素ごとに（64個の入力のそれぞれについて）、練習用の平均と標準偏差を求めます。**平均と標準偏差は、練習用だけから**求めて、検証用と確かめ用にも、同じ値を使います（全部のデータから求めると、確かめ用の情報が入り込み、データ漏れになります）。

ひとつ注意があります。端の画素のように、ほとんどの画像で `0` のままの画素は、標準偏差がほぼ `0` で、これで割ると、とても大きな数になってしまいます。そこで、標準偏差に `0.1` の下限を付けます。`np.maximum(a, 0.1)` は、`a` の各要素と `0.1` の大きいほうを返す関数です。

```python
mean = X_train.mean(axis=0)                       # 画素ごとの平均（練習用だけから）
std_raw = X_train.std(axis=0)                     # 画素ごとの標準偏差（練習用だけから）
std = np.maximum(std_raw, 0.1)                    # 小さすぎる標準偏差には、下限を付ける
print("標準偏差が 0.1 より小さい画素の数：", (std_raw < 0.1).sum())

Ztr = to_float((X_train - mean) / std)            # 練習用
Zva = to_float((X_val - mean) / std)              # 検証用（練習用の mean と std を使う）
Zte = to_float((X_test - mean) / std)             # 確かめ用（練習用の mean と std を使う）
std_loader = make_loader(Ztr, ytr)

print(round(Ztr.mean().item(), 3), round(Zva.mean().item(), 3))
```

標準偏差が `0.1` より小さい画素は、`17` 個あります。標準化したあとの平均は、練習用では `0.0` ですが、検証用では、`0.005` ほどになります。検証用には、練習用の平均を使っているので、検証用の平均がぴったり `0` にならないのは、正しい状態です。

標準化の有無で、学習がどう変わるかを比べます。標準化なしの行は、これまでと同じ学習をもう一度動かして、並べます。

```python
settings = [("SGD 0.1", "sgd", 0.1), ("SGD 0.01", "sgd", 0.01), ("Adam 0.001", "adam", 0.001)]
for name, opt, lr in settings:
    for label, loader, X_v in (("標準化なし", train_loader, Xva), ("標準化あり", std_loader, Zva)):
        torch.manual_seed(0)
        net = make_model()
        hist, _ = fit(net, loader, X_v, yva, optimizer_name=opt, lr=lr)
        curves[f"{name}（{label}）"] = hist
        print(name, label, "5エポック目", round(hist[4][2], 3), "30エポック目", round(hist[-1][2], 3))
```

結果は、次のようになります（検証用の正解率）。

| 方法と学習率 | 標準化なし 5エポック目 | 標準化なし 30エポック目 | 標準化あり 5エポック目 | 標準化あり 30エポック目 |
|---|---|---|---|---|
| SGD 0.1 | 0.794 | 0.944 | 0.905 | 0.972 |
| SGD 0.01 | 0.142 | 0.657 | 0.359 | 0.855 |
| Adam 0.001 | 0.805 | 0.925 | 0.836 | 0.969 |


3つとも、標準化ありのほうが、検証用の正解率が高くなりました。特に、学習率が小さい（`SGD 0.01`）場合は、標準化なしでは、30エポックでも `0.657` だった正解率が、`0.855` まで上がります。標準化なしと、ありの2本を、図にします。

```python
fig, axes = plt.subplots(1, 2, figsize=(11, 4))
for ax, name in zip(axes, ("SGD 0.01", "SGD 0.1")):
    ax.plot(np.arange(1, 31), [h[2] for h in curves[f"{name}（標準化なし）"]], color="gray", label="標準化なし")
    ax.plot(np.arange(1, 31), [h[2] for h in curves[f"{name}（標準化あり）"]], color="red", label="標準化あり")
    ax.set_xlabel("エポック")
    ax.set_ylabel("検証用の正解率")
    ax.set_title(name)
    ax.legend()
plt.show()
```

左（`SGD 0.01`）では、標準化ありの赤い線が、灰色の線より、ずっと速く上がります。右（`SGD 0.1`）でも、赤い線が先に進みますが、差は小さくなります。この数は、この教材の動作確認の環境での値で、画素ごとの標準偏差に付けた下限など、細かい決め方でも、少し変わります。標準化は、学習率の選びを楽にしてくれる、地味で効く工夫です。

### やってみよう

`std = np.maximum(std_raw, 0.1)` の `0.1` を `0.0001` に変えて、そのセルを動かし直し、最後に `print(Zva.abs().max().item())` を足して、標準化したあとの検証用の、絶対値の最大を見てみましょう。`0.1` のときは `9.3` ほどですが、`0.0001` のときは `37.9` ほどになり、ほとんど変わらない画素が、とても大きな数になります（確かめ用では、この回の最後まで、何も測りません）。見たら、`0.1` に戻して、`print` の行は消し、そのセルから下を、上から順に動かし直しておきます。

## 過学習と早めに止める

第2回「機械学習の考え方（急ぎ足）」で、**過学習**（練習用に合わせすぎて、初めて見るデータでの成績が下がること）を見ました。ニューラルネットワークは、重みがたくさんあるので、練習用を丸暗記するような学習ができてしまいます。

ただし、手書き数字は、わりに素直なデータで、このままでは、過学習が目立ちません。そこで、過学習の様子が見えるように、**練習用の正解の2割を、わざと別の数字に書き換えます**（現実にも、人が付けた正解には、間違いが混じることがあります）。検証用と確かめ用の正解は、そのままにします。書き換えたデータを丸暗記すると、初めて見るデータでは、かえって成績が下がります。

```python
rng = np.random.default_rng(0)
y_noisy = y_train.copy()
change = rng.choice(len(y_noisy), size=len(y_noisy) // 5, replace=False)   # 2割の番号を選ぶ
y_noisy[change] = rng.integers(0, 10, size=len(change))                     # ランダムな数字に書き換える
print("正解が変わった枚数：", (y_noisy != y_train).sum())

ytr_noisy = to_label(y_noisy)
noisy_loader = make_loader(Ztr, ytr_noisy)        # 標準化した入力と、間違いの混じった正解
```

`rng.integers(0, 10, size=...)` は、`0` から `9` までの整数を、ランダムに選びます。たまたま元と同じ数字になることもあるので、実際に変わった枚数は、`1078 // 5 = 215` より少なくなり、`194` 枚です。

ここから先は、隠れ層を大きく（`256`）して、Adam（学習率 `0.001`）で、100エポック学習します。まず、何も対策しない場合です。比べた結果は、`results` という辞書にしまっておきます。

```python
results = {}                                      # 名前：（モデル, 検証用の正解率）

torch.manual_seed(0)
net = make_model(256)
hist, best_epoch = fit(net, noisy_loader, Zva, yva, epochs=100, optimizer_name="adam", lr=0.001)
curves["過学習（対策なし）"] = hist
val_loss, val_acc = evaluate(net, Zva, yva)
results["対策なし"] = (net, val_acc)

print("検証用の損失がいちばん小さいエポック：", best_epoch)
print("最後の、練習用（間違い入り）の正解率：", round(evaluate(net, Ztr, ytr_noisy)[1], 3))
print("最後の、検証用の損失と正解率：", round(val_loss, 3), round(val_acc, 3))
```

検証用の損失は、`20` エポックで最小（`0.370`）になり、そのあと、少しずつ上がります。最後の検証用の損失は `0.482`、正解率は `0.875` です。練習用の（間違い入りの）正解率は `0.996` で、間違った正解まで、ほぼ全部覚えています。図にします。

```python
hist = np.array(curves["過学習（対策なし）"])
epoch_no = np.arange(1, len(hist) + 1)

fig, axes = plt.subplots(1, 2, figsize=(11, 4))
axes[0].plot(epoch_no, hist[:, 0], color="red", label="練習用")
axes[0].plot(epoch_no, hist[:, 1], color="blue", linestyle="--", label="検証用")
axes[0].axvline(best_epoch, color="gray", linestyle=":", label="検証用の損失が最小")
axes[0].set_xlabel("エポック")
axes[0].set_ylabel("損失")
axes[0].set_title("練習用だけが下がり続ける")
axes[0].legend()
axes[1].plot(epoch_no, hist[:, 2], color="blue")
axes[1].set_xlabel("エポック")
axes[1].set_ylabel("検証用の正解率")
axes[1].set_title("検証用の正解率")
plt.show()
```

左の図で、練習用の損失（赤い実線）は、0 に近づくまで下がり続けます。検証用の損失（青い破線）は、灰色の点線の位置（最小のエポック）まで下がり、そのあとは上がります。この「練習用は下がり続けるのに、検証用は上がり始める」形が、過学習の目印です。右の図の、検証用の正解率も、少し下がっています。

### 早めに止める

過学習が始まる前に、学習を止めれば良い、というのが**早めに止める**（early stopping）です。検証用の損失が、`patience` エポック続けて良くならなかったら、そこで止めて、いちばん良かったときの中身に戻します。上で作った `fit` の `patience` が、これです。

```python
torch.manual_seed(0)
net = make_model(256)
hist, best_epoch = fit(net, noisy_loader, Zva, yva, epochs=100, optimizer_name="adam", lr=0.001, patience=5)
val_loss, val_acc = evaluate(net, Zva, yva)       # 戻した後のモデルで、測り直す
results["早めに止める"] = (net, val_acc)
print("止まったエポック：", len(hist), "いちばん良かったエポック：", best_epoch)
print("検証用の損失と正解率：", round(val_loss, 3), round(val_acc, 3))
```

`25` エポックで止まり、`20` エポックのときの中身に戻っています。検証用の損失は `0.370`、正解率は `0.944` です。対策なしの、最後の正解率（`0.875`）より、上がっています。

`patience` は、小さいと、たまたま一時的に損失が上がっただけで止まってしまい、大きいと、止めるのが遅れます。ここでは `5` にしましたが、決まった正解はありません。

早めに止めるときも、**どこで止めるかを決めるのは、検証用の損失**です。確かめ用を見ながら止めるところを決めると、確かめ用でモデルを選んだことになり、データ漏れです。

### やってみよう

`patience=5` を `patience=20` に変えて、動かし直してみましょう。止まるのが遅くなり、`40` エポックで止まります（いちばん良かったのは、同じ `20` エポックです）。見たら、`5` に戻して、動かし直しておきます。

## Dropout と重みの減衰

過学習を抑える方法は、ほかにもあります。ここでは、よく使う2つを試します。

**Dropout**（ドロップアウト）：学習のたびに、ランダムに、一部のニューロンの出力を `0` にします。毎回、少し違うネットワークで学習することになり、特定のニューロンへの頼りすぎを防げます。`nn.Dropout(0.5)` は、半分を `0` にする、という意味です。第6回「PyTorch で分類」で見たとおり、Dropout は `model.train()` のときだけ働き、`model.eval()` のときは働きません。上の `fit` と `evaluate` は、このとおりに書いてあるので、そのまま使えます。

**重みの減衰**（weight decay）：重みの大きさを、毎回の更新で、少しずつ `0` に近づけます。重みが大きくなりすぎるのを防ぎ、練習用の細かい形（間違った正解も含む）への、合わせすぎを減らします。PyTorch では、最適化の方法に、`weight_decay=` を渡すだけです。SGD に渡した場合は、そのまま「毎回、重みを少し `0` に近づける」働きになります。Adam に渡した場合は、重みに比例する量が勾配に足され、そのあと Adam の「重みごとの調整」も受けるので、働き方が少し違います（この違いをなくし、重みを直接 `0` に近づける版が `torch.optim.AdamW` です。この回では、`fit` の `Adam` のままで試します）。強さは、大きすぎると、練習用にも合わなくなるので、検証用で選びます。

```python
# Dropout 0.5
torch.manual_seed(0)
net = make_model(256, drop=0.5)
hist, _ = fit(net, noisy_loader, Zva, yva, epochs=100, optimizer_name="adam", lr=0.001)
curves["Dropout 0.5"] = hist
val_acc = evaluate(net, Zva, yva)[1]
results["Dropout 0.5"] = (net, val_acc)
print("Dropout 0.5", round(evaluate(net, Zva, yva)[0], 3), round(val_acc, 3))

# 重みの減衰 0.01
torch.manual_seed(0)
net = make_model(256)
hist, _ = fit(net, noisy_loader, Zva, yva, epochs=100, optimizer_name="adam", lr=0.001, weight_decay=0.01)
curves["重みの減衰 0.01"] = hist
val_acc = evaluate(net, Zva, yva)[1]
results["重みの減衰 0.01"] = (net, val_acc)
print("重みの減衰 0.01", round(evaluate(net, Zva, yva)[0], 3), round(val_acc, 3))
```

結果は、次のようになります（検証用）。

| 対策 | 検証用の損失 | 検証用の正解率 |
|---|---|---|
| 対策なし（100エポック目） | 0.482 | 0.875 |
| Dropout 0.5 | 0.357 | 0.922 |
| 重みの減衰 0.01 | 0.386 | 0.944 |

どちらの対策も、何もしないときより、検証用の正解率が上がります。ただし、差の大きさは、データやモデル、乱数によって変わります。上の数は、この環境の1回の結果で、「必ずこれだけ良くなる」という意味ではありません。

図で、練習用の損失と、検証用の損失を、3つの場合で比べます。

```python
fig, axes = plt.subplots(1, 3, figsize=(12, 3.5), sharey=True)
names = ["過学習（対策なし）", "Dropout 0.5", "重みの減衰 0.01"]
for ax, name in zip(axes, names):
    h = np.array(curves[name])
    ax.plot(np.arange(1, len(h) + 1), h[:, 0], color="red", label="練習用")
    ax.plot(np.arange(1, len(h) + 1), h[:, 1], color="blue", linestyle="--", label="検証用")
    ax.set_title(name)
    ax.set_xlabel("エポック")
axes[0].set_ylabel("損失")
axes[0].legend()
plt.show()
```

左（対策なし）では、赤い線が `0.07` まで下がり、青い線（`0.482`）と、大きく離れます。Dropout では、赤い線が `0.385` ほど、重みの減衰では `0.573` ほどで止まり、青い線との差は、小さくなります（赤い線が、青い線より上になっているのは、練習用の正解には間違いが混じっているためと、Dropout が学習中も働いているためです）。**練習用に合わせすぎるのを抑えて、練習用と検証用の差を縮める**のが、これらの対策の働きです。

### やってみよう

`# Dropout 0.5` のコードの `make_model(256, drop=0.5)` の `0.5` を `0.8` に変えて、動かし直してみましょう。8割を `0` にするので、学習中の練習用の損失は、`0.75` ほどと、下がりにくくなります。それでも、検証用の正解率は `0.955` ほどで、`0.5` のときより高くなりました。大きいほど良い、あるいは悪い、とは言えず、検証用で選ぶことになります。見たら、`0.5` に戻して、動かし直しておきます（あとの節で、`results` を使います）。

## 学習曲線の読み方

ここまでの図は、どれも、エポックごとの損失を並べた**学習曲線**です。形から、学習の状態が読み取れます。これまでに作った学習曲線から、4つの代表的な形を、1枚に並べます。

```python
fig, axes = plt.subplots(2, 2, figsize=(11, 7), sharey=True)     # 4枚の縦軸の目盛りをそろえる
panels = [
    ("SGD 学習率 0.01", "学習率が小さすぎる"),
    ("SGD 学習率 2.0", "学習率が大きすぎる"),
    ("過学習（対策なし）", "過学習"),
    ("Adam 0.001（標準化あり）", "うまくいっている（ラベルに間違いがないデータ）"),
]
for ax, (key, title) in zip(axes.ravel(), panels):
    h = np.array(curves[key])
    ax.plot(np.arange(1, len(h) + 1), h[:, 0], color="red", label="練習用")
    ax.plot(np.arange(1, len(h) + 1), h[:, 1], color="blue", linestyle="--", label="検証用")
    ax.set_title(title)
    ax.set_xlabel("エポック")
    ax.set_ylabel("損失")
    ax.legend()
plt.tight_layout()
plt.show()
```

左上は、損失がほとんど下がらず、30エポックの時点でも、まだ高い値のままです（学習率が小さすぎる）。右上は、最初の数エポックのあと、損失が `2.3` のあたりから動きません（学習率が大きすぎて、学習が崩れている）。左下は、練習用だけが下がり続け、検証用が途中から上がります（過学習）。右下は、練習用も検証用も下がり、近い値で並んでいます（うまくいっている）。

読み方を、表にまとめます。

| 見えること | 疑うこと | 試すこと |
|---|---|---|
| 練習用の損失が、ほとんど下がらない | 学習率が小さすぎる、または大きすぎる、入力の大きさがそろっていない | 学習率を変える、標準化する、Adam を試す |
| 練習用も検証用も、下がっていくが、まだ下がりきらない | 学習が足りない（エポックが少ない、モデルが小さい） | エポックを増やす、隠れ層を大きくする |
| 練習用だけが下がり続け、検証用が上がる | 過学習 | 早めに止める、Dropout、重みの減衰、データを増やす |
| 損失が、急に跳ね上がる | 学習率が大きすぎる | 学習率を下げる |

この表は、疑う手がかりで、答えではありません。同じ形でも、原因がほかにあることがあります。実際に試して、検証用の成績で確かめます。

### やってみよう

上の `panels` の `("SGD 学習率 2.0", "学習率が大きすぎる")` の `2.0` を `0.5` に変えて（`"SGD 学習率 0.5"` と書きます）、図を描き直してみましょう。右上の図が、うまく学習できている形に変わります。見たら、元に戻して、動かし直しておきます。

## 実例：検証用で選んで、確かめ用は最後に1回

間違いの混じった正解のデータで、対策を比べて、いちばん良いものを選びます。候補は、ここまでの4つ（対策なし、早めに止める、Dropout、重みの減衰）に、「Dropout と重みの減衰を両方使う」を足した5つです。選ぶのは、**検証用の正解率**で、確かめ用は使いません。

```python
torch.manual_seed(0)
net = make_model(256, drop=0.5)
hist, _ = fit(net, noisy_loader, Zva, yva, epochs=100, optimizer_name="adam", lr=0.001, weight_decay=0.01)
results["Dropout 0.5 と重みの減衰 0.01"] = (net, evaluate(net, Zva, yva)[1])

for name, (net, val_acc) in results.items():
    print(name, round(val_acc, 3))

best_name = max(results, key=lambda name: results[name][1])      # 検証用の正解率が最大のもの
print("選んだ候補：", best_name)
```

検証用の正解率は、次のようになります。

| 候補 | 検証用の正解率 |
|---|---|
| 対策なし | 0.875 |
| 早めに止める | 0.944 |
| Dropout 0.5 | 0.922 |
| 重みの減衰 0.01 | 0.944 |
| Dropout 0.5 と重みの減衰 0.01 | 0.950 |

検証用の正解率がいちばん高い「Dropout 0.5 と重みの減衰 0.01」が選ばれます（2番目は、`0.944` の2つです。差は、小さいです）。選び終わったので、**ここで初めて**、確かめ用を使います。測るのは、選んだ1つだけです。

```python
best_net = results[best_name][0]
test_loss, test_acc = evaluate(best_net, Zte, yte)
print(round(test_loss, 3), round(test_acc, 3))
```

確かめ用の損失は `0.372` ほど、正解率は `0.958` ほどです。検証用の正解率と近い値なので、初めて見るデータでも、このくらいの成績が期待できます。ここで確かめ用の結果が気に入らなくても、確かめ用を見ながら設定を選び直してはいけません。やり直したくなったら、検証用の側で選び直し、確かめ用を測る回数は、最後の1回に保ちます。

なお、乱数を `torch.manual_seed` で固定しても、出てくる数や、どれが選ばれるかは、PyTorch や scikit-learn のバージョン、CPU か GPU かで変わることがあります。この回の数は、この教材の動作確認の環境での値です。違う数が出ても、傾向（学習率が合わないと進まない、標準化で進みやすくなる、過学習の対策で検証用の成績が上がる、など）と合っていれば問題ありません。

## 例題

### 問1（コードを少し変える）

標準化した練習用の画素ごとの平均が、ほぼ `0` になっていることを確かめます。下のコードを動かしたあと、空のセルで、同じことを検証用（`Zva`）について行って、練習用との違いを見てください（`0` より少し離れた値になります）。

```python
print(round(Ztr.mean(dim=0).abs().max().item(), 4))      # 画素ごとの平均の、絶対値の最大
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。テンソルの、画素ごと（列ごと）の平均を出して、絶対値の最大を見たいです。答えは言わずに、使う関数のヒントを 1 つだけください。」

### 問2（コードを少し変える）

早めに止めるときの `patience` を変えると、止まるエポックがどう変わるかを見ます。下のコードを動かしたあと、空のセルで、`patience` を `1` と `20` にして、それぞれ、止まったエポックと、いちばん良かったエポックを出してください。

```python
torch.manual_seed(0)
net_q = make_model(256)
hist_q, best_q = fit(net_q, noisy_loader, Zva, yva, epochs=100, optimizer_name="adam", lr=0.001, patience=5)
print(len(hist_q), best_q)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。早めに止める学習で、patience の値を変えて、止まるエポックを比べたいです。答えは言わずに、どこを変えればよいかのヒントを 1 つだけください。」

### 問3（自分で書く）

標準化した入力（`std_loader`、`Zva`）で、ラベルに間違いのないデータを使い、Adam の学習率を `0.0003`、`0.001`、`0.003`、`0.01` に変えて、30エポック学習したあとの、検証用の正解率を比べてください（毎回 `torch.manual_seed(0)` の後で `make_model()` を作ります）。確かめ用（`Zte`、`yte`）は使いません。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。Adam の学習率を変えながら、同じ学習を繰り返して、検証用の正解率を比べたいです。答えは言わずに、for 文の中に何を入れればよいかのヒントを 1 つだけください。」

### 問4（自分で書く）

間違いの混じった正解（`noisy_loader`）で、隠れ層 `256`、Adam（学習率 `0.001`）、100エポックのまま、`weight_decay` を `0.001`、`0.01`、`0.03` に変えて、検証用の正解率を比べてください（Dropout は使いません）。そのうえで、どの値がいちばん良かったかを、読み取ってください。確かめ用は使いません。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。weight_decay を変えながら、同じ学習を繰り返して、検証用の正解率を比べたいです。答えは言わずに、最適化の方法にどう渡すかのヒントを 1 つだけください。」

## この回のポイント

- 学習率は、小さいと進まず、大きいと崩れる。Adam は SGD より学習率の選びが楽なことが多いが、いつも勝つわけではない。どれが良いかは、検証用で確かめる
- 入力は標準化する。平均と標準偏差は、練習用だけから求めて、検証用と確かめ用にも同じ値を使う
- 過学習は、練習用の損失だけが下がり続け、検証用の損失が上がる形で見つかる。早めに止める（検証用の損失で決める）、Dropout、重みの減衰で抑える
- 学習曲線の形から、学習率が合わない・過学習している、といった状態を疑える。疑いは、検証用の成績で確かめる
- 選ぶのは検証用。確かめ用は、選び終わったあとに、1回だけ測る

## 解答

### 問1の解答

```python
print(round(Zva.mean(dim=0).abs().max().item(), 4))
```

練習用は `0.0`、検証用は `0.134` ほどです。標準化に使った平均と標準偏差は、練習用だけから求めたものなので、練習用の画素ごとの平均は、ほぼ `0` になり、検証用は、ぴったり `0` にはなりません。これは、正しい状態です（検証用の情報で平均を求め直すと、検証用の情報が、標準化に入り込みます）。

### 問2の解答

```python
for patience in (1, 20):
    torch.manual_seed(0)
    net_q = make_model(256)
    hist_q, best_q = fit(net_q, noisy_loader, Zva, yva, epochs=100, optimizer_name="adam", lr=0.001, patience=patience)
    print(patience, len(hist_q), best_q)
```

`patience=1` では `14 13`、`patience=20` では `40 20` と出ます（左が止まったエポック、右がいちばん良かったエポックです）。`patience=5` のときは、`25 20` でした。`patience` が小さいと、最初に損失が上がった時点で止まるので、早く止まり、まだ良くなる途中で止まってしまうことがあります。大きいと、いちばん良い時点から、`patience` エポック分は進んでから止まり、そのあと、いちばん良かった中身に戻ります。

### 問3の解答

```python
for lr in (0.0003, 0.001, 0.003, 0.01):
    torch.manual_seed(0)
    net = make_model()
    hist_q, _ = fit(net, std_loader, Zva, yva, optimizer_name="adam", lr=lr)
    print(lr, round(hist_q[-1][2], 3))
```

`0.0003` で `0.891`、`0.001` で `0.969`、`0.003` と `0.01` で `0.978` ほどです。学習率が小さすぎる（`0.0003`）と、30エポックでは足りず、`0.003` と `0.01` は同じ値になりました。差は小さいので、選ぶなら、どちらも候補です（確かめ用ではなく、検証用で決めます）。

### 問4の解答

```python
for wd in (0.001, 0.01, 0.03):
    torch.manual_seed(0)
    net = make_model(256)
    hist_q, _ = fit(net, noisy_loader, Zva, yva, epochs=100, optimizer_name="adam", lr=0.001, weight_decay=wd)
    print(wd, round(evaluate(net, Zva, yva)[1], 3))
```

`0.001` で `0.875`、`0.01` で `0.944`、`0.03` で `0.955` ほどです。この範囲では、`0.03` が、いちばん高くなりました（本文で使った `0.01` より、少し良い値です）。ただし、さらに大きくすると、練習用にも合わなくなる（未学習になる）ので、どこまで大きくしてよいかは、検証用の正解率を見ながら決めます。

次の回：第8回「画像の分類」
