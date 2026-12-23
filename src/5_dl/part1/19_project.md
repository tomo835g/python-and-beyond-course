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

# 教材5「ディープラーニングの基本と AI の使い方」第1部 第19回　通してやってみる

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/19_project.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 1つの課題（短い英語の文を、話題ごとに分類する）を、データを分ける、小さな網を学習する、コツを試す、学習済みモデルと比べる、誤りを読む、まで通してできる
- 検証用で選び、確かめ用は最後に1回だけ測る、という手順を、自分の手で守れる
- 「この結果から言えること」と「言えないこと」を、数字を根拠にして書き分けられる

## 先に済ませておく回

- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」
- 教材5 第1部 第2回「機械学習の考え方（急ぎ足）」
- 教材5 第1部 第5回「PyTorch の基本」
- 教材5 第1部 第6回「PyTorch で分類」
- 教材5 第1部 第7回「うまく学習させるコツ」
- 教材5 第1部 第11回「文章をベクトルにする」

第1部では、ニューラルネットワークが学習する仕組みを、部品ごとに学んできました。この回は、第1部の最後の回です。部品を1つずつ見るのではなく、**1つの課題を、最初から最後まで通して**やります。

課題は、「短い英語の文を読んで、話題（食べ物、スポーツ、勉強、旅行）を当てる」ことです。データは、その場で作ります（ダウンロードは要りません）。途中で、第11回「文章をベクトルにする」で使った学習済みの小さなモデル（`all-MiniLM-L6-v2`、約 90MB）を、1つだけダウンロードして使います（2回目からは、手元に保存された物を使います）。計算はすべて CPU で、全部で数十秒です。

流れは、次の6つです。

1. データを作って、練習用・検証用・確かめ用に分ける
2. 比べる基準（何もしないとき、単純な方法）を決める
3. 小さな網を PyTorch で組んで、学習する
4. 学習のコツを試して、検証用で選ぶ
5. 学習済みモデルの埋め込みと比べる
6. 確かめ用を1回だけ測り、誤りを読んで、言えることと言えないことを書く

## 準備

```python
!pip install sentence-transformers matplotlib-fontja
```

```python
import copy
import numpy as np
import torch
from torch import nn
from torch.utils.data import TensorDataset, DataLoader
from sklearn.model_selection import train_test_split
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.linear_model import LogisticRegression
from sentence_transformers import SentenceTransformer
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

torch.manual_seed(0)
torch.use_deterministic_algorithms(True)   # 同じ計算なら、毎回同じ結果になるようにする
torch.set_num_threads(1)                   # 計算を1本の流れで行う（並べて計算すると、足す順が変わり、結果がわずかに揺れることがあるため）
```

乱数は固定し、最後の2行で、何度動かしても同じ数が出るようにしています。それでも、Colab と手元のパソコンのように、計算する機械や、ライブラリの版が違うと、本文の正解率が1〜2文ぶんずれることがあります。本文の数は、書いた人の環境での値です。

## データを作る

本物の文章を集めるには、権利や手間の問題があるので、ここでは、部品を組み合わせて、短い文を作ります。文は「だれが + 何をした + 何を + いつ・どこで」の4つの部品でできていて、部品の候補は、話題ごとに決めてあります。

```python
names = ["food", "sports", "study", "travel"]      # 4つの話題（正解のクラス 0〜3）
topics = {
    "food": dict(
        subj=["I", "My sister", "The chef", "We", "My father"],
        verb=["cooked", "ate", "ordered", "tasted", "prepared", "baked"],
        obj=["a spicy curry", "fresh bread", "a bowl of soup", "grilled fish", "a chocolate cake", "some noodles"],
        tail=["for dinner", "at the restaurant", "in the kitchen", "this morning", "with a lot of salt", "on Sunday"]),
    "sports": dict(
        subj=["I", "My brother", "The coach", "We", "The team"],
        verb=["played", "won", "practiced", "lost", "watched", "trained for"],
        obj=["a tennis match", "the soccer game", "a basketball final", "the marathon", "a swimming race", "the baseball season"],
        tail=["at the stadium", "after school", "every weekend", "this morning", "in the rain", "on Sunday"]),
    "study": dict(
        subj=["I", "My friend", "The teacher", "We", "The student"],
        verb=["studied", "finished", "reviewed", "explained", "read", "wrote"],
        obj=["the math lesson", "a long report", "the history textbook", "a chemistry exam", "my homework", "a short essay"],
        tail=["at the library", "before class", "every evening", "this morning", "with a lot of notes", "on Sunday"]),
    "travel": dict(
        subj=["I", "My parents", "The guide", "We", "The tourist"],
        verb=["visited", "booked", "reached", "left", "explored", "flew to"],
        obj=["an old castle", "a small hotel", "the mountain village", "a busy airport", "a quiet beach", "the capital city"],
        tail=["by train", "during the holiday", "with a heavy bag", "in the summer", "this morning", "on Sunday"]),
}
```

`dict(subj=[...], verb=[...])` は、`{"subj": [...], "verb": [...]}` と同じ辞書を作る書き方です（辞書は 教材1 第1部 第5回「辞書と集合」）。

次の関数で、文を作ります。話題ごとの部品から選ぶのが基本ですが、「何をした」「何を」「いつ・どこで」の3つは、それぞれ30%の確率で、**4つの話題からランダムに選んだ話題の部品**を使います（自分の話題が選ばれることもあるので、ほかの話題の部品になるのは、30% × 3/4 で、約 22% です）。現実の文章にも、話題がはっきりしない文や、まぎれる言葉が混じるので、そのまねです。ほかの話題の部品をいくつ使ったか（借りた部品の数）も、あとで誤りを読むために、記録しておきます。

```python
def make_sentences(n_per_topic, seed):
    rng = np.random.default_rng(seed)           # 乱数を固定する
    texts, labels, borrowed = [], [], []
    for k, name in enumerate(names):
        for _ in range(n_per_topic):
            parts = []
            n_borrowed = 0
            for key in ["subj", "verb", "obj", "tail"]:
                src = name
                if key != "subj" and rng.random() < 0.3:
                    src = names[rng.integers(4)]       # ほかの話題から借りる（自分の話題が選ばれることもある）
                    if src != name:
                        n_borrowed += 1
                parts.append(rng.choice(topics[src][key]))
            texts.append(" ".join(parts) + ".")
            labels.append(k)
            borrowed.append(n_borrowed)
    return texts, np.array(labels), np.array(borrowed)

texts, labels, borrowed = make_sentences(100, seed=0)
print(len(texts))
for i in (0, 1, 150, 250, 350):
    print(names[labels[i]], "|", texts[i], "| 借りた部品:", borrowed[i])
print("借りた部品の数ごとの文の数：", np.bincount(borrowed))
```

話題ごとに100文、全部で400文です。借りた部品が0個の文が `176` 文、1個が `168` 文、2個が `51` 文、3個が `5` 文です（この環境での値です）。たとえば、上に出た `My friend reviewed an old castle this morning.`（正解は勉強）のように、勉強の動詞と旅行の行き先が混ざった文や、もっと借りて、人間が読んでも迷う文が作られます。**正解は、文を作った元の話題**なので、部品の多くを借りた文は、正解と見た目が食い違います。この「どうしても残る間違い」の大きさが、あとで効いてきます。

### やってみよう

`for i in (0, 1, 150, 250, 350):` の `(0, 1, 150, 250, 350)` を、`(2, 3, 4, 102, 103)` に変えて、別の文を見てみましょう。借りた部品が多い文は、正解の話題が分かりにくいことを、自分の目で確かめます。見たら、元に戻しておきます。

## データを分ける

第6回「PyTorch で分類」の通り、練習用・検証用・確かめ用の3つに分けます。400文を、練習用 200、検証用 100、確かめ用 100 にします。

```python
idx = np.arange(len(texts))
train_idx, rest_idx = train_test_split(idx, test_size=0.5, random_state=0, stratify=labels)
val_idx, test_idx = train_test_split(rest_idx, test_size=0.5, random_state=0, stratify=labels[rest_idx])

print(len(train_idx), len(val_idx), len(test_idx))
print(np.bincount(labels[train_idx]))    # 練習用の、話題ごとの文の数（np.bincount は、0, 1, 2, … がそれぞれ何個あるかを数える）
```

`200 100 100` と出ます。練習用は、どの話題も `50` 文ずつです。**ここから先、確かめ用（`test_idx`）は、最後の節まで使いません**。

## 比べる基準を決める

網を組む前に、「何もしないとき」と「単純な方法」の成績を知っておきます。これがないと、網の正解率 `0.9` が、良いのか悪いのか、判断できません。

まず、「何もしない」ときの成績です。4つの話題が同数なので、いつも同じ話題を答えると、正解率は `0.25` です。

次に、**単語を数える**方法です。第11回「文章をベクトルにする」の `CountVectorizer` で、各文を「どの単語が何回出るか」の数の並びにします。単語の一覧は、**練習用の文だけ**から作ります（検証用や確かめ用の文を見て作ると、データ漏れになります）。これに、**ロジスティック回帰**（第2回「機械学習の考え方（急ぎ足）」で手書き数字を分けた、簡単な分類の方法。仕組みは 教材4 第5回「分類」にあります。ここでは、数の並びを入れると話題を答える道具、と考えれば十分です）を当てます。

```python
cv = CountVectorizer().fit([texts[i] for i in train_idx])      # 単語の一覧は練習用だけから作る
X_bow = cv.transform(texts).toarray().astype("float32")        # 各文を、単語の数の並びにする
print(X_bow.shape)

y = torch.tensor(labels)

logreg = LogisticRegression(max_iter=1000).fit(X_bow[train_idx], labels[train_idx])
print("練習用", round(logreg.score(X_bow[train_idx], labels[train_idx]), 3))
print("検証用", round(logreg.score(X_bow[val_idx], labels[val_idx]), 3))
```

`(400, 119)` と出ます（単語の種類が119個）。単語を数えるだけのロジスティック回帰で、練習用の正解率は `0.99`、検証用は `0.89` です。ここが、小さな網の比べる相手です。

### やってみよう

`CountVectorizer()` を `CountVectorizer(binary=True)` に変えて、動かし直してみましょう。`binary=True` は、単語が何回出たかではなく、出たか出なかったか（0 か 1）だけを数える指定です。この文では、同じ単語が2回出ることがほとんどないので、結果はほとんど変わりません。見たら、元に戻しておきます。

## 小さな網を組んで、学習する

第5回「PyTorch の基本」と第6回「PyTorch で分類」で書いた学習を、関数にまとめます。入力は119個の数、隠れ層は32個のニューロン、出力は4つの話題の点数です。

エポックごとに、検証用の正解率を測り、**検証用で一番良かったエポックの重みを取っておいて**、最後にそれに戻します（第7回「うまく学習させるコツ」の「早めに止める」と同じ考え方です）。

```python
def fit(X, hidden=32, lr=0.01, weight_decay=0.0, epochs=60, seed=0):
    torch.manual_seed(seed)
    model = nn.Sequential(nn.Linear(X.shape[1], hidden), nn.ReLU(), nn.Linear(hidden, 4))
    X = torch.tensor(X)
    loader = DataLoader(TensorDataset(X[train_idx], y[train_idx]), batch_size=32, shuffle=True)
    optimizer = torch.optim.Adam(model.parameters(), lr=lr, weight_decay=weight_decay)
    loss_fn = nn.CrossEntropyLoss()

    best_acc, best_state, best_epoch = -1, None, 0
    history = []                                   # （練習用の正解率, 検証用の正解率）を、エポックごとに入れる
    for epoch in range(epochs):
        model.train()
        for xb, yb in loader:
            optimizer.zero_grad()
            loss_fn(model(xb), yb).backward()
            optimizer.step()
        model.eval()
        with torch.no_grad():
            train_acc = (model(X[train_idx]).argmax(dim=1) == y[train_idx]).float().mean().item()
            val_acc = (model(X[val_idx]).argmax(dim=1) == y[val_idx]).float().mean().item()
        history.append((train_acc, val_acc))
        if val_acc > best_acc:                      # 検証用で一番良いエポックを覚える
            best_acc, best_state, best_epoch = val_acc, copy.deepcopy(model.state_dict()), epoch
    model.load_state_dict(best_state)
    model.eval()
    return model, best_acc, best_epoch, history

model_bow, val_acc, best_epoch, history = fit(X_bow)
print("検証用の正解率", round(val_acc, 3), "／ 一番良かったエポック", best_epoch)
print("最後のエポックの練習用の正解率", round(history[-1][0], 3))
```

この環境では、検証用の正解率は `0.87`、一番良かったのは `4` エポック目（0 から数えます）、最後のエポックの練習用の正解率は `1.0` です。練習用は満点なのに、検証用は `0.87` で、ロジスティック回帰の `0.89` より少し低い、という結果です。練習用の文は200文しかなく、網は覚え込む力が余っているので、第7回「うまく学習させるコツ」の過学習が、早い段階で起きています。

なお、検証用は100文なので、正解率の `0.01` は、たった1文です。`0.87` と `0.89` の差は、2文の差にすぎません。小さな差を、勝ち負けと読まないように、注意します。

### やってみよう

`fit(X_bow)` を `fit(X_bow, hidden=8)` に変えて、隠れ層を小さくしてみましょう。検証用の正解率が、どう変わるか見ます。見たら、元に戻しておきます。

## うまく学習させるコツを試す

第7回「うまく学習させるコツ」のうち、この課題に効きそうな2つを、検証用で比べます。1つは**学習率**、もう1つは**重みの減衰**（`weight_decay`。重みが大きくなりすぎないよう、少しずつ小さくする仕組み）です。

```python
print("学習率を変える")
for lr in (0.0001, 0.001, 0.01, 0.1):
    _, acc, ep, hist = fit(X_bow, lr=lr)
    print(f"  lr={lr}: 検証用 {acc:.3f}（{ep} エポック目）／ 最後の練習用 {hist[-1][0]:.3f}")

print("重みの減衰を変える（学習率は 0.01）")
for wd in (0.0, 0.001, 0.01, 0.03):
    _, acc, ep, hist = fit(X_bow, lr=0.01, weight_decay=wd)
    print(f"  weight_decay={wd}: 検証用 {acc:.3f}（{ep} エポック目）／ 最後の練習用 {hist[-1][0]:.3f}")
```

この環境では、次のようになります。

| 設定 | 検証用の正解率 | 一番良かったエポック | 最後の練習用の正解率 |
|---|---|---|---|
| lr=0.0001 | 0.71 | 59 | 0.825 |
| lr=0.001 | 0.87 | 45 | 0.995 |
| lr=0.01 | 0.87 | 4 | 1.0 |
| lr=0.1 | 0.87 | 3 | 1.0 |
| weight_decay=0 | 0.87 | 4 | 1.0 |
| weight_decay=0.001 | 0.88 | 44 | 1.0 |
| weight_decay=0.01 | 0.91 | 10 | 0.995 |
| weight_decay=0.03 | 0.92 | 16 | 0.98 |

読み取れることは、次の3つです。

- 学習率が小さすぎる（`0.0001`）と、60エポックでは足りず、練習用も `0.825` までしか上がらない（未学習）
- 学習率が `0.001` 以上なら、検証用は、どれも `0.87` で、差はない（一番良かったエポックだけが違う）
- 重みの減衰を `0.01` や `0.03` にすると、検証用が `0.91`、`0.92` まで上がる。ただし、`0.87` との差は、検証用100文のうちの4〜5文である

差が小さいので、`0.01` と `0.03` のどちらが良いかは、このデータでは決められません。ここでは、検証用の正解率が最も高い `weight_decay=0.03` を採用します。

学習の様子を、グラフで見ます。`weight_decay` が `0`（なし）と `0.03` で、練習用と検証用の正解率の動きを比べます。

```python
_, _, _, hist_plain = fit(X_bow, lr=0.01, weight_decay=0.0)
model_bow, acc_bow, ep_bow, hist_wd = fit(X_bow, lr=0.01, weight_decay=0.03)

fig, axes = plt.subplots(1, 2, figsize=(9, 3.2), sharey=True)
for ax, hist, title in zip(axes, (hist_plain, hist_wd), ("減衰なし", "減衰 0.03")):
    ax.plot([h[0] for h in hist], label="練習用")
    ax.plot([h[1] for h in hist], label="検証用")
    ax.set_title(title)
    ax.set_xlabel("エポック")
axes[0].set_ylabel("正解率")
axes[0].legend()
plt.show()
```

練習用の正解率は、どちらも早く `1.0` 近くまで上がります。減衰なしでは、検証用は、はじめの数エポックで一番高く（`0.87`）なり、そのあとは、少しずつ下がっていきます（最後は `0.82`。過学習です）。減衰ありでは、検証用は、はじめの数エポックで上がったあと、`0.86`〜`0.92` の間で上下し、下がりにくくなります。どちらも、練習用との間に、すき間が残ります。

なお、検証用の線は、エポックごとに1〜3文ぶん上下しています。`fit` は、その中で一番高いエポックを選ぶので、表の `0.92` は、たまたま高く出た山を拾った値でもあります。すき間が残るのは、練習用の文が少ないからだけでなく、文の中に、そもそも当てにくい（ほかの話題の部品を借りた）ものが混じっているからです。あとの「誤りを読む」の節で、これを確かめます。

### やってみよう

`fit(X_bow, lr=0.01, weight_decay=0.03)` の `weight_decay=0.03` を `weight_decay=0.3` に変えて、検証用の正解率を見てみましょう。減衰を強くしすぎると、どうなるでしょうか。見たら、元に戻しておきます。

## 学習済みモデルの埋め込みと比べる

単語を数える方法では、「`pizza`」のように、練習用の文に出なかった単語は、無いものとして扱われてしまいます。第11回「文章をベクトルにする」の学習済みモデルは、たくさんの文章で、あらかじめ学習してあるので、練習用に出なかった単語でも、意味の近さを、ベクトルに反映できるはずです。文を**埋め込み**（384個の数の並び）にして、同じ網と、同じロジスティック回帰に入れて、比べます。

```python
embedder = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")
X_emb = embedder.encode(texts, normalize_embeddings=True).astype("float32")
print(X_emb.shape)
```

`(400, 384)` と出ます。埋め込みを求めるときに、練習用か検証用かは関係なく、文だけを使っています（このモデルは、この課題のデータでは学習していません）。

```python
logreg_emb = LogisticRegression(max_iter=1000).fit(X_emb[train_idx], labels[train_idx])
print("ロジスティック回帰（埋め込み）：練習用", round(logreg_emb.score(X_emb[train_idx], labels[train_idx]), 3),
      "／ 検証用", round(logreg_emb.score(X_emb[val_idx], labels[val_idx]), 3))

for lr, wd in [(0.001, 0.0), (0.01, 0.0), (0.001, 0.01), (0.01, 0.01)]:
    _, acc, ep, hist = fit(X_emb, lr=lr, weight_decay=wd)
    print(f"網（埋め込み）lr={lr}, weight_decay={wd}: 検証用 {acc:.3f}（{ep} エポック目）")
```

この環境では、ロジスティック回帰（埋め込み）は、練習用 `0.93`、検証用 `0.86` です。網（埋め込み）は、検証用が `0.88`、`0.87`、`0.88`、`0.89` です（上の順）。

埋め込みの網では、検証用が一番高い `lr=0.01`、`weight_decay=0.01` の `0.89` を、この方法の代表にします。単語を数える方法（ロジスティック回帰 `0.89`、網 `0.92`）と比べて、検証用の正解率は、ほとんど変わりません（差は、100文のうち数文です）。「学習済みのモデルを使えば、必ずよくなる」とは、この課題では見えませんでした。理由の1つは、この課題の語彙が少なく、検証用と確かめ用の文の単語が、**すべて**練習用の200文にも出ていることです（同じ部品から作っているので、`cv` の119語に入らない単語がありません）。単語を数えるだけでも、困らない課題だったのです。

## 確かめ用を、1回だけ測る

検証用の正解率が最も高かったのは、「単語を数える + 小さな網（`weight_decay=0.03`）」の `0.92` です。ただし、差は数文の範囲なので、決め手としては弱いものです。それでも、**どれかに決めなければ、確かめ用を測れません**。ここでは、検証用の最高のものを、選びます。選び終わったので、確かめ用を**1回だけ**測ります。

```python
X_test_bow = torch.tensor(X_bow[test_idx])
with torch.no_grad():
    pred_test = model_bow(X_test_bow).argmax(dim=1).numpy()
test_acc = (pred_test == labels[test_idx]).mean()
print("確かめ用の正解率", round(float(test_acc), 3))
```

確かめ用の正解率は `0.88` です。検証用の `0.92` より低くなりました。検証用で選んだので（方法も、`weight_decay` も、エポックも）、検証用の成績には、少し「選んだ分の得」が入っていて、初めて見るデータでは、それより下がりやすくなります。今回の `0.04` の差は、100文のうちの4文で、偶然の範囲にも見えます。**確かめ用の `0.88` を、この方法の、初めて見る文での成績の目安とします**。確かめ用が気に入らなくても、確かめ用を見て設定を選び直してはいけません。選び直したくなったら、検証用の側で選び直し、確かめ用を測るのは1回に保ちます（第6回「PyTorch で分類」）。

## 誤りを読む

間違えた文を見て、何が起きているかを読みます。これは、確かめ用を、結果を読むためにだけ使うもので、設定を選び直すためには使いません。

```python
test_labels = labels[test_idx]
wrong = np.where(pred_test != test_labels)[0]
print(len(wrong), "文間違えた（確かめ用は", len(test_idx), "文）")
for j in wrong[:8]:                 # 多いので、はじめの8文だけ表示する
    i = test_idx[j]
    print(f"正解 {names[labels[i]]:6s} 予想 {names[pred_test[j]]:6s} | 借りた部品 {borrowed[i]} | {texts[i]}")
```

`12` 文間違えています（`np.where(条件)[0]` は、条件が成り立つ位置の番号を取り出します）。表示された文を読むと、「自分の話題の部品が少ししか残っていない文」や、「ほかの話題の部品のほうが多い文」が目立ちます。

借りた部品の数ごとに、正解率を見ます。

```python
test_borrowed = borrowed[test_idx]
for k in range(4):
    mask = (test_borrowed == k)
    if mask.sum() > 0:
        acc_k = (pred_test[mask] == test_labels[mask]).mean()
        print(f"借りた部品 {k} 個：{mask.sum()} 文、正解率 {acc_k:.2f}")
```

借りた部品が `0` 個の文は、すべて当たります（`43` 文中 `43` 文）。借りた部品が `1` 個の文は `0.93`、`2` 個の文は `0.53`、`3` 個の文は `2` 文とも外れています。12文の間違いのうち、9文が、借りた部品が2個以上の文です。借りた部品が増えるほど、正解率は下がります。借りた部品が2個以上の文は、元の話題より、借りた先の話題のほうが、部品の数が多くなることがあるので、**人間が読んでも、正解を決められない**ものが含まれます。つまり、残った間違いの多くは、網が下手だからというより、**ラベル（正解）のほうが、文の内容と食い違っている**ために起きています。網をどれだけ大きく、うまく学習させても、この食い違いは、なくなりません。

### やってみよう

間違えた文の表示のセルで、`for j in wrong[:8]:` を `for j in wrong:` に変えて、12文すべてを表示してみましょう。借りた部品が `1` 個なのに間違えた文を探し、どの部品が、どちらの話題に引っぱったのかを、読んで考えます。見たら、元に戻しておきます。

## 新しい単語の文では

検証用と確かめ用の文は、練習用と**同じ部品**から作った文です。そこで、練習用に一度も出なかった単語を使った文を、手で12文書いて、4つの方法を試します。これは、選ぶためには使わない、別のデータです。

```python
new_texts = [
    "We roasted a pizza for lunch.",                         # food
    "Grandma boiled rice and vegetables.",
    "He sipped hot coffee with some sugar.",
    "She scored a goal in the rugby final.",                # sports
    "The runners finished the race in record time.",
    "He lifted weights at the gym.",
    "I solved the physics problems before the exam.",       # study
    "The professor graded the essays.",
    "She memorized vocabulary for the quiz.",
    "They boarded the ferry to the island.",                # travel
    "We took photos of the temple.",
    "He packed his suitcase for the trip.",
]
new_labels = np.repeat(np.arange(4), 3)

X_new_bow = cv.transform(new_texts).toarray().astype("float32")
X_new_emb = embedder.encode(new_texts, normalize_embeddings=True).astype("float32")

model_emb, _, _, _ = fit(X_emb, lr=0.01, weight_decay=0.01)

with torch.no_grad():
    pred_net_bow = model_bow(torch.tensor(X_new_bow)).argmax(dim=1).numpy()
    pred_net_emb = model_emb(torch.tensor(X_new_emb)).argmax(dim=1).numpy()
pred_lr_bow = logreg.predict(X_new_bow)
pred_lr_emb = logreg_emb.predict(X_new_emb)

for label, pred in [("単語を数える + 網", pred_net_bow), ("単語を数える + ロジスティック回帰", pred_lr_bow),
                    ("埋め込み + 網", pred_net_emb), ("埋め込み + ロジスティック回帰", pred_lr_emb)]:
    print(f"{label}: {(pred == new_labels).sum()} / {len(new_labels)}")
```

この環境では、12文のうち、単語を数える網は `7` 文、単語を数えるロジスティック回帰は `8` 文、埋め込みの網とロジスティック回帰は、どちらも `12` 文を当てます。ここで見てほしいのは、単語を数える方法が、新しい単語に弱いことです。`pizza` や `rugby` は、練習用の単語の一覧にないので、`CountVectorizer` は、その単語を、無かったことにします。文の中に、話題と関係の薄い単語（`we`、`the` など）しか残らないと、どの話題かの手がかりが、ほとんど残りません。

```python
# 一覧にある単語だけを取り出す（inverse_transform は、数の並びを、単語に戻す）
print(cv.inverse_transform(cv.transform(["The professor graded the essays."])))
```

`[array(['the'], ...)]` と出ます。`The professor graded the essays.` から残るのは `the` だけで、`professor`、`graded`、`essays` は、無かったことにされます。これでは、勉強の文だと当てる手がかりがありません。

## この結果から言えること、言えないこと

ここまでの数字を、並べます（すべて、この環境での値です）。

| 見たもの | 結果 |
|---|---|
| 何もしない | 検証用 0.25 |
| 単語を数える + ロジスティック回帰 | 検証用 0.89 |
| 単語を数える + 小さな網（`weight_decay=0.03`） | 検証用 0.92、確かめ用 0.88 |
| 埋め込み + 小さな網 | 検証用 0.89 |
| 埋め込み + ロジスティック回帰 | 検証用 0.86 |

**言えること**

- どの方法も、何もしない場合（`0.25`）より、はるかに高い。この課題の文には、話題の手がかりがある
- 小さな網は、単語を数える単純な方法に、大きな差をつけて勝ったわけではない（検証用で数文の差）。**網にしたから良くなる、とは言えなかった**
- 練習用に出なかった単語の文（手書き12文）では、埋め込みが `12` 文、単語を数える方法が `7`〜`8` 文だった。学習済みモデルの良さは、検証用の正解率には出ず、**単語が練習用と違うデータ**で見えた（ただし12文だけの結果）
- 学習率は、小さすぎると未学習になる。重みの減衰は、検証用の正解率を少し上げた（この設定では）
- 残った間違いは、ほかの話題の部品が混ざった文に集中している。ここは、網を改良しても、直らない部分が大きい

**言えないこと**

- 「埋め込みのほうが良い」とも「単語を数えるほうが良い」とも、言えない。検証用100文では、2〜3文の差を、区別できない。乱数の種を変えて、何度も測れば、もう少し言えるかもしれない
- この結果は、**ここで作った人工の文**についてのものである。本物の文章（長さも、言葉も、話題の混ざり方も違う）で同じ結果になる、とは言えない
- 確かめ用の `0.88` は、100文での1回の測定で、本当の成績は、これより数ポイント上下しても、おかしくない
- 新しい単語の文での結果は、手で書いた12文だけである。1文が、約8ポイント分なので、細かい差は、読めない

データの作り方が、結果の大部分を決めています。**同じ手順でも、データが変われば、結論は変わります**。この手順（分ける、基準を決める、検証用で選ぶ、確かめ用は1回、誤りを読む）を守ることが、数字を信じてよい範囲を、見極める助けになります。

## 実例：自分の文を、分類してみる

最後に、手で書いた文を、本文で選んだ網（単語を数える）と、埋め込みの網に、分類させてみます。

```python
def predict_topic(sentence):
    with torch.no_grad():
        p_bow = model_bow(torch.tensor(cv.transform([sentence]).toarray().astype("float32"))).argmax(dim=1).item()
        p_emb = model_emb(torch.tensor(embedder.encode([sentence], normalize_embeddings=True).astype("float32"))).argmax(dim=1).item()
    return names[p_bow], names[p_emb]

for s in ["I baked a cake after the tennis match.",
          "We explored a quiet beach on Sunday.",
          "The student ate noodles at the library."]:
    print(s, "->", predict_topic(s))
```

この環境では、1文目は2つとも `sports`、2文目は、単語を数える網が `food`、埋め込みの網が `travel`、3文目は2つとも `study` と答えます。2文目は、旅行の部品だけでできた文なのに、単語を数える網は外しました。なぜそうなったかは、網の中を調べないと分かりませんが、分かりやすく見える文でも外すことがある、ということです。また、人間が読んでも決められない文（`I baked a cake after the tennis match.` は、食べ物か、スポーツか）では、答えが、どちらの話題とも言えます。こういう文に、1つの答えを出させる、という使い方が、そもそも無理なこともあります。分類の結果を使うときは、**自信が低い文を、人間が確認する**、といった使い方も考えられます。

### やってみよう

`for s in [...]` の文を、自分で考えた英語の文に変えて、動かしてみましょう。どの話題かはっきりした文と、まぎらわしい文で、2つの方法の答えが、どう変わるかを見ます。

## 例題

### 問1（コードを少し変える）

本文の `fit` を使って、学習するエポックの数 `epochs` を `20`、`60`、`120` にして、単語を数える入力（`X_bow`、`lr=0.01`、`weight_decay=0.03`）で学習してください。`for` 文で繰り返し、それぞれ、`fit` が返す「検証用の正解率」と「一番良かったエポック」に加えて、**最後のエポックの検証用の正解率**（`fit` が返す履歴の、最後の組の2つ目）も出します。長く学習すると、どれが変わり、どれが変わらないでしょうか。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。同じ学習を、エポックの数だけ変えて、3回繰り返して比べたいです。関数は4つの値を返し、4つ目は（練習用, 検証用）の組のリストです。答えは言わずに、最後の組の2つ目を取り出すヒントを 1 つだけください。」

### 問2（コードを少し変える）

本文の `fit` は、乱数の種（`seed`）を `0` に固定しています。`seed` を `0`、`1`、`2`、`3`、`4` に変えて、`X_bow`（`lr=0.01`、`weight_decay=0.03`）の検証用の正解率を、5つ出してください。平均と、最大と最小の差も出して、「検証用100文での差の読み方」を考えてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。乱数の種を変えて、同じ学習を5回行い、正解率の平均とばらつきを見たいです。答えは言わずに、結果をためる方法のヒントを 1 つだけください。」

### 問3（自分で書く）

別の文の集まりで、確かめ直します。`make_sentences(100, seed=1)` で、新しく400文を作り、本文で選んだ網（`model_bow`）の正解率を、その全体で測ってください。単語の一覧（`cv`）は、練習用だけから作ったままのものを使います。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。すでに学習したモデルで、新しく作ったデータの正解率を測りたいです。答えは言わずに、手順の順番のヒントを 1 つだけください。」

### 問4（自分で書く）

問3の続きです。問3で作った400文について、本文の「誤りを読む」と同じように、借りた部品の数（0〜3個）ごとに、文の数と、`model_bow` の正解率を出してください。`make_sentences` は、借りた部品の数も返します（問3で `_` で受けたものを、変数で受け取ります）。結果が、本文の確かめ用と同じ傾向かを見て、「言えること」と「言えないこと」を、コードのコメントで1つずつ書いてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「NumPy の初心者です。予想の配列と正解の配列があり、別の配列の値（0〜3）ごとに分けて、正解率を出したいです。答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- 課題は、「データを分ける → 基準を決める → 網を組んで学習 → コツを試して検証用で選ぶ → 学習済みモデルと比べる → 確かめ用を1回 → 誤りを読む」の順に通す。確かめ用は最後に1回だけ測る
- 網を組む前に、「何もしない」と「単純な方法」の成績を知っておく。単純な方法に大きく勝てなければ、網にした意味は、はっきりしない
- 100文の検証用では、1文が1ポイント分。小さな差を、勝ち負けと読まない。誤りを読み、どこで間違えているかを見る
- 結果は、データの作り方に強く左右される。言えること（数字の根拠がある）と、言えないこと（別のデータ、細かい差）を、書き分ける

## 解答

### 問1の解答

```python
for epochs in (20, 60, 120):
    _, acc, ep, hist = fit(X_bow, lr=0.01, weight_decay=0.03, epochs=epochs)
    print(epochs, "一番良い検証用", round(acc, 3), "（", ep, "エポック目）／ 最後の検証用", round(hist[-1][1], 3))
```

`fit` は、4つの値（モデル、検証用の正解率、一番良かったエポック、履歴）を返すので、使わない値は、`_` で受けます。`hist[-1]` は履歴の最後の組で、`[1]` がその2つ目（検証用）です。この環境では、どれも、一番良い検証用は `0.92`（`16` エポック目）で、最後のエポックの検証用は `0.89`、`0.88`、`0.89` です。乱数の種が同じなので、はじめの20エポックは、3回とも同じ動きをします。その中の `16` エポック目が一番良く、`fit` は検証用で一番良かったエポックに戻すので、長く学習しても、返す結果は変わりません。最後まで学習したままの網を使っていたら、`0.88`〜`0.89` でした。

### 問2の解答

```python
accs = []
for seed in range(5):
    _, acc, _, _ = fit(X_bow, lr=0.01, weight_decay=0.03, seed=seed)
    accs.append(acc)
print([round(a, 3) for a in accs])
print("平均", round(float(np.mean(accs)), 3), "／ 最大と最小の差", round(max(accs) - min(accs), 3))
```

この環境では、5つの値は `0.91` から `0.92` で、種による差は1文でした（平均は `0.918`）。ただし、ここで変えたのは、網の重みの始まりと、ミニバッチの順番の乱数だけで、検証用の100文は、同じままです。別の100文で測れば、値はもっと動くかもしれません（確かめ用の `0.88` との差が、その例です）。1文が1ポイントなので、`0.01` 程度の差は、設定の違いというより、揺れの範囲と読みます。

### 問3の解答

```python
texts2, labels2, _ = make_sentences(100, seed=1)
X2 = cv.transform(texts2).toarray().astype("float32")      # 単語の一覧は、練習用から作ったまま
with torch.no_grad():
    pred2 = model_bow(torch.tensor(X2)).argmax(dim=1).numpy()
print(round(float((pred2 == labels2).mean()), 3))
```

`0.92` と出ます（この環境での値）。400文で測っているので、100文の確かめ用より、ばらつきが小さい値です。ただし、同じ部品から作った文なので、400文のうち8文は、練習用とまったく同じ文です。本物の文章での成績とは、別のものです。

なお、この400文は、確かめ用を測ったあとで、結果を読むためだけに使っています。これを見て設定を選び直せば、確かめ用と同じく、目安としての役目は無くなります。

### 問4の解答

```python
texts2, labels2, borrowed2 = make_sentences(100, seed=1)    # 3つ目も受け取る
X2 = cv.transform(texts2).toarray().astype("float32")
with torch.no_grad():
    pred2 = model_bow(torch.tensor(X2)).argmax(dim=1).numpy()

for k in range(4):
    mask = (borrowed2 == k)
    acc_k = (pred2[mask] == labels2[mask]).mean()
    print(f"借りた部品 {k} 個：{mask.sum()} 文、正解率 {acc_k:.2f}")

# 言えること：借りた部品が増えるほど正解率が下がる傾向は、別の400文でも同じだった
# 言えないこと：3個の文は10文しかないので、その正解率（0.30）は、1文で10ポイント動く
```

この環境では、`0` 個が `185` 文で `0.98`、`1` 個が `163` 文で `0.96`、`2` 個が `42` 文で `0.64`、`3` 個が `10` 文で `0.30` です。本文の確かめ用と同じく、借りた部品が増えるほど下がります。本文では `0` 個の文はすべて当たりましたが、ここでは少し外れています。文の数が多いと、本文の100文では見えなかった間違いも、出てきます。

次の回：第2部 第1回「Colab 組み込みの Gemini を使う」
