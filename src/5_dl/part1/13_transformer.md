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

# 教材5「ディープラーニングの基本と AI の使い方」第1部 第13回　Transformer の考え方

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/13_transformer.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 文章を**トークン**（網が読む、文章の小さな部品）に切って、番号に直す様子を、実際のモデルのトークナイザーで確かめられる
- Transformer の中心の部品である**注意**（attention）を、小さな行列で、NumPy と PyTorch で書いて計算できる
- 位置の情報が要る理由と、多頭の注意の形を説明できる。小さな課題を学習させて、注意の重みを図で見て、そこから言えることと言えないことを分けられる

## 先に済ませておく回

- 教材1 第1部 第8回「関数」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」
- 教材5 第1部 第3回「ニューラルネットワークの仕組み」
- 教材5 第1部 第5回「PyTorch の基本」
- 教材5 第1部 第6回「PyTorch で分類」
- 教材5 第1部 第7回「うまく学習させるコツ」
- 教材5 第1部 第11回「文章をベクトルにする」

第11回「文章をベクトルにする」では、`all-MiniLM-L6-v2` というモデルに文章を入れて、数の並び（ベクトル）を得ました。そのモデルの中身が、**Transformer**（トランスフォーマー）です。いま話題の文章生成 AI も、この部品を土台にしています。第11回では、モデルが文章を**トークン**に切ることに触れ、「詳しくは第13回」としました。この回で、そのトークンから見ます。

Transformer の中心にあるのは、**注意**という計算です。文章のある位置の意味を決めるのに、**ほかの位置の情報を、どれだけ混ぜるか**を、重みとして計算します。この回では、その計算を小さな数で動かし、同じ計算を使う小さな網を学習させて、重みを覗いてみます。

大規模な言語モデルが、どう文章を作るのか（次の語を予測する話）は、第15回「大規模言語モデルの仕組み」で扱います。この回は、その土台となる、部品の考え方までです。

計算はすべて CPU で、全部で1分ほどで終わります（最初に、トークナイザーとモデルのダウンロードに少し時間がかかります）。

## 準備

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import torch
from torch import nn
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため
from transformers import AutoTokenizer, AutoModel

print(torch.__version__)
```

バージョンの数字は、環境によって違います。`transformers` は、学習済みの言語モデルを使うためのライブラリで、Colab には最初から入っています。

重みの表（行列）を、色の濃さで描く関数も、先に作っておきます。行が「見る側」、列が「見られる側」です。

```python
def show_weights(w, labels, title="", ax=None):
    """注意の重み w（行：見る側、列：見られる側）を、色で描く。数字も書き込む"""
    if ax is None:
        _, ax = plt.subplots(figsize=(4, 3.5))
    ax.imshow(w, cmap="Blues", vmin=0, vmax=1)
    ax.set_xticks(range(len(labels)))
    ax.set_xticklabels(labels, rotation=90)
    ax.set_yticks(range(len(labels)))
    ax.set_yticklabels(labels)
    ax.set_xlabel("見られる側")
    ax.set_ylabel("見る側")
    ax.set_title(title)
    if len(labels) <= 9:
        for i in range(len(labels)):
            for j in range(len(labels)):
                ax.text(j, i, f"{w[i][j]:.2f}", ha="center", va="center",
                        color="white" if w[i][j] > 0.5 else "black", fontsize=8)
```

## 文章をトークンに切る

網に文章を渡すには、まず文章を、**トークン**という部品に切ります。トークンは、単語のこともあれば、単語の一部のこともあります。そして、それぞれのトークンに、モデルが持つ辞書の**番号**（ID）を付けます。この作業をするものを**トークナイザー**と呼びます。

第11回「文章をベクトルにする」で使った、`all-MiniLM-L6-v2` のトークナイザーで、文章を切ってみます。

```python
name = "sentence-transformers/all-MiniLM-L6-v2"
tokenizer = AutoTokenizer.from_pretrained(name)

text = "The cat sat on the sofa because it was warm."
tokens = tokenizer.tokenize(text)
print(tokens)
```

英語の文は、ほぼ単語ごとに切れて、大文字は小文字になっています。次は、あまり出てこない長い単語です。

```python
print(tokenizer.tokenize("Unbelievably, tokenization splits rare words."))
```

`unbelievably` は `un`、`##bel`、`##ie`、`##va`、`##bly` の5つに、`tokenization` は `token`、`##ization` に切れています。`##` は、「前のトークンの続き」の印です。よく出てくる単語は1つのトークン、まれな単語は、よく出てくる部品の組み合わせになります。こうすれば、辞書の大きさを抑えながら、知らない単語でも、部品に分けて扱えます。

網に入れるときは、文章の始まりと終わりに、特別なトークン（`[CLS]` と `[SEP]`）が付き、全体が番号の並びになります。

```python
ids = tokenizer(text)["input_ids"]
print(ids)
print(tokenizer.convert_ids_to_tokens(ids))
print("辞書の大きさ：", tokenizer.vocab_size)
```

番号は、辞書の何番目かを表すだけで、大小に意味はありません。そこで網は、番号ごとに、**数の並び（ベクトル）の表**を持っていて、番号で表の行を引き、そのベクトルを入力にします。この表を**埋め込み**（うめこみ）の表と呼びます。ベクトルに並ぶ数の個数を、ベクトルの**次元**と呼びます（第12回「縮めて戻す網（オートエンコーダ）」の「潜在の次元」と同じ言い方です。第11回「文章をベクトルにする」で `np.linalg.norm` で測った「長さ」とは別のものです）。PyTorch では `nn.Embedding(行の数, ベクトルの次元)` で作ります。表の値は、最初は乱数で、学習で決まります（下のコードの表は、学習していない、ただの乱数です）。

```python
torch.manual_seed(0)
table = nn.Embedding(tokenizer.vocab_size, 4)   # 4次元のベクトルを、番号の数だけ持つ表
vectors = table(torch.tensor(ids))
print(vectors.shape)   # (トークンの数, 4)
print(vectors[1])      # 2つ目（the）のベクトル
```

第11回「文章をベクトルにする」では、日本語の文を英語用のモデルに入れると `[UNK]`（知らない文字）だらけになることを見ました。切り方（辞書）は、モデルごとに違い、**自分の言語に合ったものを使う**必要があります。

### やってみよう

好きな英語の文や単語を `tokenizer.tokenize(...)` に入れて、どう切れるか見てみましょう。長い単語、まれな単語、数字を含む文字列（たとえば `"COVID-19"`）などを入れると、切れ方の違いが分かります。

```python
print(tokenizer.tokenize("Photosynthesis in 2024"))
```

## 注意：行列で書く

ここからが、この回の中心です。トークンのベクトルが並んだ表（**行ごとが1つのトークン**）があるとします。注意の計算では、各トークンについて、「ほかのどのトークンを、どれだけ参考にするか」を、重みとして求め、その重みで、ほかのトークンの情報を混ぜ合わせます。

そのために、各トークンのベクトルから、役割の違う3つのベクトルを作ります。

- **クエリ**（query、問い合わせ）：「自分は、どんな情報を探しているか」
- **キー**（key、見出し）：「自分は、どんな情報を持っているか」
- **バリュー**（value、中身）：「選ばれたときに渡す、実際の情報」

作り方は、どれも**行列をかけるだけ**です（`@` は、行列の積を求める書き方です）。クエリとキーの**似ている度合い**（内積）が大きいほど、重みが大きくなります。手順は4つです。

1. クエリとキーの内積で、点数の表を作る（`Q @ K.T`。`K.T` は、行と列を入れ替えた行列）
2. 点数を、ベクトルの次元 `d` の平方根 `√d` で割る（内積は `d` 個の掛け算を足したものなので、次元が大きいほど、点数の大きさがばらつきやすくなる。そのままだと、ソフトマックスが、ほぼ 1 つのトークンだけに重みを置く極端な形になりやすいので、`√d` で割って、次元によらず、点数の大きさをそろえる）
3. 行ごとにソフトマックスをかけ、足すと 1 になる**重み**にする
4. 重みで、バリューを混ぜ合わせる（`重み @ V`）

3つのトークン、4次元のベクトルで、NumPy で書いてみます。ベクトルの値と、3つの行列（学習の前の、ただの乱数）は、`rng` で作ります。

```python
rng = np.random.default_rng(0)
labels = ["猫", "が", "寝る"]
d = 4                                  # ベクトルの次元
X = rng.normal(size=(3, d))            # 3つのトークンのベクトル（行ごとが1つ）
Wq = rng.normal(size=(d, d))           # クエリを作る行列
Wk = rng.normal(size=(d, d))           # キーを作る行列
Wv = rng.normal(size=(d, d))           # バリューを作る行列

Q, K, V = X @ Wq, X @ Wk, X @ Wv
print("Q の形：", Q.shape)

scores = Q @ K.T / np.sqrt(d)          # 手順1・2
print(np.round(scores, 2))
```

点数の表は 3×3 で、`scores[i][j]` が、「トークン i が、トークン j を、どれだけ参考にしたいか」の点数です。これをソフトマックスにします。

```python
def softmax(z):
    """行ごとのソフトマックス（足すと 1 になる）。大きな数での桁あふれを防ぐため、最大値を引く"""
    e = np.exp(z - z.max(axis=-1, keepdims=True))
    return e / e.sum(axis=-1, keepdims=True)

weights = softmax(scores)              # 手順3
print(np.round(weights, 2))
print("行ごとの合計：", weights.sum(axis=1))

out = weights @ V                      # 手順4
print(out.shape)
```

重みの表の、各行が、足して 1 になっています。出力 `out` は、トークンと同じ数の行を持ち、各行は、**バリューの重み付きの平均**です。図にします。

```python
show_weights(weights, labels, "注意の重み")
plt.tight_layout()
plt.show()
```

一番上の行は、`猫` が、`猫` 自身、`が`、`寝る` を、どれだけ参考にするかを表します。本当にそう計算されているのか、`猫` の行を、行列を使わず、1つずつ計算して確かめます。

```python
# 猫（0番目）の行を、1つずつ計算する
q = Q[0]
my_scores = np.array([q @ K[j] / np.sqrt(d) for j in range(3)])   # 3つのキーとの点数
my_weights = np.exp(my_scores) / np.exp(my_scores).sum()          # ソフトマックス
my_out = sum(my_weights[j] * V[j] for j in range(3))              # バリューの重み付きの和

print(np.allclose(my_weights, weights[0]), np.allclose(my_out, out[0]))
```

`True True` と出れば、行列の計算は、1つずつの計算を、まとめて行っているだけだと確かめられました。

ここで使った `Wq`、`Wk`、`Wv` は乱数なので、重みの形に、意味はありません。**本物のモデルでは、この3つの行列が学習で決まり**、「何を探して、何を見出しにするか」が、課題に合うように整います。

同じ計算を、PyTorch で書くと、次のようになります。最後に、PyTorch が用意している `scaled_dot_product_attention` とも一致することを確かめます。

```python
def attention_torch(x, Wq, Wk, Wv):
    q, k, v = x @ Wq, x @ Wk, x @ Wv
    w = torch.softmax(q @ k.T / (x.shape[-1] ** 0.5), dim=-1)
    return w @ v, w

Xt, Wqt, Wkt, Wvt = [torch.tensor(a) for a in (X, Wq, Wk, Wv)]
out_t, w_t = attention_torch(Xt, Wqt, Wkt, Wvt)

print(np.allclose(out_t.numpy(), out))                        # NumPy の結果と一致するか
official = nn.functional.scaled_dot_product_attention(
    Xt @ Wqt, Xt @ Wkt, Xt @ Wvt)                              # PyTorch の用意した関数
print(torch.allclose(out_t, official))
```

### やってみよう

ソフトマックスに入れる点数を10倍（`scores * 10`）や 0 倍（`scores * 0`）にして、重みの表を表示してみましょう。点数の差が大きいと重みはどうなるか、差がないと重みはどうなるかを見ます。

```python
print(np.round(softmax(scores * 10), 2))
```

## 位置の情報が要る理由

上の計算には、一つ、困ったところがあります。トークンを**並べ替えて**から計算しても、出力の行が、並べ替えられるだけで、中身は変わりません。確かめましょう。`X` の行を入れ替えて（`perm`）、同じ計算をします。

```python
def self_attention(X, Wq, Wk, Wv):
    """上と同じ計算を、関数にしたもの。出力と重みを返す"""
    Q, K, V = X @ Wq, X @ Wk, X @ Wv
    w = softmax(Q @ K.T / np.sqrt(X.shape[1]))
    return w @ V, w

perm = [2, 0, 1]                                  # 行の順番を入れ替える
out_a, _ = self_attention(X, Wq, Wk, Wv)
out_b, _ = self_attention(X[perm], Wq, Wk, Wv)
print(np.allclose(out_a[perm], out_b))            # 出力も、同じ順番で入れ替わっただけか
```

`True` と出ます。「猫 が 寝る」と「寝る 猫 が」で、各トークンの出力の中身は同じで、出てくる順番が、入力と同じように入れ替わるだけです。注意は、**どのトークンが何番目にあるかを、知りません**。しかし、言葉では、語順が大事です（「犬が人を噛む」と「人が犬を噛む」は違います）。

そこで、入力のベクトルに、**位置を表す数**を足します。いろいろな方法があり、この回では、元の論文にある、**波（`sin` と `cos`）で位置を表す方法**を使います。位置ごとに、周期の違う波の値を並べると、どの位置も、ほかと違う数の並びになります。

```python
def positional_encoding(n_pos, d):
    """位置 0 〜 n_pos-1 の、d 次元の位置ベクトル（sin と cos を、周期を変えて並べる）"""
    pos = np.arange(n_pos)[:, None]
    i = np.arange(d // 2)[None, :]
    angle = pos / (10000 ** (2 * i / d))
    pe = np.zeros((n_pos, d))
    pe[:, 0::2] = np.sin(angle)     # 0, 2, 4, … 番目の列（1つおき）に sin
    pe[:, 1::2] = np.cos(angle)     # 1, 3, 5, … 番目の列に cos
    return pe

pe = positional_encoding(16, 32)
plt.figure(figsize=(6, 3.5))
plt.imshow(pe, cmap="RdBu", aspect="auto")
plt.xlabel("ベクトルの何番目の数か")
plt.ylabel("トークンの位置")
plt.colorbar()
plt.show()
```

縦に見ると、左のほうは速く、右のほうはゆっくり変わる波になっています。時計の、秒針・分針・時針のように、組み合わせて位置が分かります。これを足してから、もう一度、並べ替えのテストをします。

```python
pe3 = positional_encoding(3, d)
out_a, _ = self_attention(X + pe3, Wq, Wk, Wv)
# 並べ替えたトークンには、並べ替えたあとの位置（0, 1, 2）の波を足す
out_b, _ = self_attention(X[perm] + pe3, Wq, Wk, Wv)
print(np.allclose(out_a[perm], out_b))
```

今度は `False` になります。位置の波を足したことで、同じトークンでも、どの位置にあるかで、出力が変わるようになりました。

位置の入れ方は、これだけではありません。位置ごとの値を、学習で決める方法や、入力に足す代わりに、クエリとキーを位置に応じて変える方法もあります。どの方法でも、考え方は同じで、**位置の情報を、注意の計算のどこかに混ぜる**ことです。

### やってみよう

位置ベクトルの次元を、`d = 4` の `pe3` から、`positional_encoding(3, 8)` のように変えると、位置 0、1、2 のベクトルは、どう変わるでしょうか。表示して、見比べましょう。

```python
print(np.round(positional_encoding(3, 4), 2))
```

## 多頭の注意と、層を重ねる

ここまでの注意は、「どこを見るか」の基準が**1通り**でした。しかし、文章には、見たい関係がいろいろあります（直前の語との関係、動詞と主語の関係など）。そこで、クエリ・キー・バリューのベクトルを、それぞれ**いくつかに分けて**、分けた部分ごとに、別々の注意を計算し、あとでつなぎ合わせる方法を使います。1通りの注意を**頭**（head）と呼び、複数の頭を使うのが**多頭の注意**（multi-head attention）です。

形で見るのが分かりやすいです。`d = 32` 次元のベクトルを、`4` つの頭に分けると、1つの頭は `8` 次元を担当します。

ここからは、網の部品を、`class` という書き方で、自分で作ります。クラスは 教材1 第2部 第5回「クラス」で習うものですが、この回では、次の決まった型として読めば十分です。

- `class 名前(nn.Module):` の下に、`__init__` と `forward` の2つの関数を書く
- `__init__` には、学習で決まる行列などの部品を、`self.名前 = …` の形で並べる（最初の `super().__init__()` は、決まり文句）
- `forward` には、入力 `x` から出力を作る計算の順番を書く。作った部品を `layer(x)` のように呼ぶと、`forward` が動く

第5回「PyTorch の基本」から使ってきた `nn.Sequential` は、層を順に通すだけの網を、この型を書かずに作れる道具でした。注意のように、途中で形を変えたり、重みも返したりするときは、こうして自分で書きます。

コードの中の `view` は、数の並びを、同じ数のまま別の形に組み直す書き方（第9回「学習済みモデルを使う」でも使いました）、`transpose(1, 2)` は、2番目と3番目の軸を入れ替える書き方、`lambda` は、その場で小さな関数を作る書き方（第6回「PyTorch で分類」で使いました）です。

```python
class SelfAttention(nn.Module):
    """多頭の自己注意（自己注意：同じ並びの中で、お互いを見る注意）"""
    def __init__(self, d, n_heads):
        super().__init__()
        self.n_heads = n_heads
        self.q = nn.Linear(d, d)    # 3つの行列（クエリ・キー・バリュー）。nn.Linear は行列をかける層
        self.k = nn.Linear(d, d)
        self.v = nn.Linear(d, d)
        self.out = nn.Linear(d, d)  # 頭ごとの結果をつないだあとに、もう一度混ぜる

    def forward(self, x, uniform=False):
        B, T, d = x.shape           # バッチの数、トークンの数、ベクトルの次元
        h = self.n_heads
        # (B, T, d) を (B, 頭, T, d/頭) の形にする
        split = lambda z: z.view(B, T, h, d // h).transpose(1, 2)
        q, k, v = split(self.q(x)), split(self.k(x)), split(self.v(x))
        w = torch.softmax(q @ k.transpose(-1, -2) / (d // h) ** 0.5, dim=-1)
        if uniform:                 # 調べるため：重みを、全部同じ（平均）にしてしまう
            w = torch.full_like(w, 1 / T)
        z = (w @ v).transpose(1, 2).reshape(B, T, d)   # 頭の結果を、つなぎ直す
        return self.out(z), w

torch.manual_seed(0)
layer = SelfAttention(32, 4)
x = torch.randn(2, 5, 32)           # 2つの文章、各5トークン、32次元
y, w = layer(x)
print("出力の形：", y.shape)         # 入力と同じ形
print("重みの形：", w.shape)         # (文章, 頭, 見る側, 見られる側)
```

入力と同じ形で出てくるので、**何層でも重ねられます**。実際の Transformer は、注意の層と、各トークンに別々にかける小さなニューラルネットワーク（全結合の層）を1組にして、これを何段も重ねます。段ごとに、入力に結果を**足す**配線（**残差接続**）を付けて、深くても学習しやすくします。`all-MiniLM-L6-v2` は 6 段、12 個の頭を持ちます（名前の `L6` が段の数です）。

この回の小さな課題では、1組を、次のように書きます。`register_buffer` は、学習しない数（ここでは位置の波）を、網に持たせておく書き方、`nn.ModuleList` は、部品を、段の数だけリストにして持たせる書き方です。

```python
class TinyTransformer(nn.Module):
    """トークンの番号の並びを入れると、各位置ごとに、クラスの点数を出す小さな網"""
    def __init__(self, vocab, n_pos, n_out, d=32, n_heads=1, n_layers=1, use_pos=True):
        super().__init__()
        self.emb = nn.Embedding(vocab, d)
        self.use_pos = use_pos
        self.register_buffer("pe", torch.tensor(positional_encoding(n_pos, d), dtype=torch.float32))
        self.attns = nn.ModuleList([SelfAttention(d, n_heads) for _ in range(n_layers)])
        self.ffs = nn.ModuleList([nn.Sequential(nn.Linear(d, 64), nn.ReLU(), nn.Linear(64, d))
                                  for _ in range(n_layers)])
        self.head = nn.Linear(d, n_out)

    def forward(self, tokens, uniform=False):
        z = self.emb(tokens)
        if self.use_pos:
            z = z + self.pe             # 位置の情報を足す
        all_w = []
        for attn, ff in zip(self.attns, self.ffs):
            a, w = attn(z, uniform)
            z = z + a                   # 残差接続
            z = z + ff(z)
            all_w.append(w)
        return self.head(z), all_w

for n_layers in [1, 4]:
    net = TinyTransformer(vocab=6, n_pos=8, n_out=6, n_layers=n_layers)
    print(n_layers, "層：パラメータ数", sum(p.numel() for p in net.parameters()))
```

層を重ねると、その分、パラメータ（学習で決まる数）が増えます。

### やってみよう

上の `SelfAttention(32, 4)` を、頭の数を `1` や `8` に変えて動かし、重みの形（`w.shape`）がどう変わるか確かめましょう。`d` が頭の数で割り切れないと（たとえば `5`）、どうなるでしょうか。

```python
print(SelfAttention(32, 8)(x)[1].shape)
```

## 小さな課題で、注意の重みを見る

学習させた Transformer の注意は、何をしているのでしょうか。注意の重みを見られる、小さな課題を作ります。

課題は、**並びを逆にすること**です。0 から 5 までの数が8個並んだものを入れて、同じ数を、**逆の順**で出させます（`[3, 0, 5, 1, 1, 2, 4, 0]` を入れたら、`[0, 4, 2, 1, 1, 5, 0, 3]` が正解）。出力の i 番目を作るには、入力の「後ろから i 番目」を、見に行く必要があります。注意が使えそうな課題です。

まず、データを作る関数を用意します。乱数で並びを作り、正解は逆順にした並びです。学習用（第6回「PyTorch で分類」の「練習用」と同じ役目）と、検証用は、別の乱数の種で作ります。この回では、設定を変えた網どうしを比べるので、比べるのには、第6回と同じく**検証用**を使います（最後に1回だけ測る確かめ用は、この回では作りません）。

```python
VOCAB, LENGTH = 6, 8      # 数の種類（0〜5）と、並びの長さ

def make_data(n, seed):
    g = np.random.default_rng(seed)
    x = g.integers(0, VOCAB, size=(n, LENGTH))
    y = x[:, ::-1].copy()                      # 逆順（torch.tensor に渡すため、copy で作り直しておく）
    return torch.tensor(x), torch.tensor(y)

X_train, y_train = make_data(4000, seed=1)
X_val, y_val = make_data(1000, seed=99)         # 検証用：学習には使わず、比べるのに使う
print(X_train[0].tolist(), "→", y_train[0].tolist())
```

学習します。1回ごとに、学習用から64個の並びを選んで、損失（交差エントロピー）を小さくします。各位置が、6クラス（0〜5）の分類です。`torch.randint(0, n, (64,))` は、`0` から `n - 1` までの整数を、64個、乱数で選ぶ書き方です。

```python
def train(use_pos=True, n_heads=1, steps=1500, seed=0):
    torch.manual_seed(seed)
    model = TinyTransformer(VOCAB, LENGTH, VOCAB, n_heads=n_heads, use_pos=use_pos)
    optimizer = torch.optim.Adam(model.parameters(), lr=3e-3)
    g = torch.Generator().manual_seed(seed)
    for step in range(steps):
        idx = torch.randint(0, len(X_train), (64,), generator=g)
        logits, _ = model(X_train[idx])
        loss = nn.functional.cross_entropy(logits.reshape(-1, VOCAB), y_train[idx].reshape(-1))
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
    return model

def accuracy(model, X, y, uniform=False):
    model.eval()
    with torch.no_grad():
        logits, _ = model(X, uniform=uniform)
    return (logits.argmax(dim=-1) == y).float().mean().item()   # 位置ごとの正解率

model = train(use_pos=True)
print("検証用の正解率：", round(accuracy(model, X_val, y_val), 3))
```

`1.0`、つまり、全部の位置で正しく逆にできています（当てずっぽうなら、6クラスなので約 `0.17` です）。注意の重みを、1つの並びで見ます。

```python
sample = X_val[:1]
model.eval()
with torch.no_grad():
    _, all_w = model(sample)
w = all_w[0][0, 0].numpy()                 # 1つ目の層、1つ目の文章、1つ目の頭
names = [f"{i}:{t}" for i, t in enumerate(sample[0].tolist())]   # 「位置:数」の形

show_weights(w, names, "逆順を学習した網の注意の重み")
plt.tight_layout()
plt.show()
```

重みは、右上から左下への**斜めの線**に集まっています。位置 0 の行は位置 7 を、位置 7 の行は位置 0 を、といった具合に、逆の位置を見ています。出力の i 番目を作るために、入力の「後ろから i 番目」の値を、注意で集めているわけです。

ここで、2つ、確かめをします。1つ目は、**位置の情報を入れない**網です。

```python
model_nopos = train(use_pos=False)
print("位置の情報なし：", round(accuracy(model_nopos, X_val, y_val), 3))
```

位置の情報を入れないと、正解率は `0.377` で、半分にも届きません。前の節で見たとおり、位置の情報がない注意は、入力を並べ替えると、出力も同じように並べ替わるだけです（埋め込みの表や、各トークンに別々にかける全結合の層も同じ性質を持つので、網全体でも同じです）。そのため、1つの並びの中に**同じ数が2か所**あると、その2か所には、必ず同じ答えを出してしまいます。逆順の課題では、`[3, 0, 5, 1, 1, 2, 4, 0]` の `0`（位置 1 と位置 7）のように、同じ数でも、位置によって正解が違う（位置 1 は `4`、位置 7 は `3`）ので、全部は当てられません。当てずっぽう（`0.17`）より高いのは、並びにどの数が何個あるかは分かるので、それを手がかりに、ある程度は当てられるからです。

2つ目は、学習した網の注意の重みを、**全部同じ（平均）にしてしまう**確かめです。

```python
print("重みを平均にした：", round(accuracy(model, X_val, y_val, uniform=True), 3))
```

正解率は `1.0` から `0.363` に下がります。この網の出力は、注意の重みに頼っていることが分かります。

ただし、**言い過ぎないよう**に、整理しておきます。

- 注意の重みの図は、「その層が、どの位置のバリューを、どれだけ混ぜたか」を、そのまま表しています。ただし、これが「網が、そう**考えている**から」の証拠になるわけではありません。ここで斜めの線がはっきり見えたのは、課題が単純で、網が1層だったことが大きいと考えられます
- 層を重ねたり、頭を増やしたりすると、1つの図から読み取れることは、一気に減ります。重みの図は、**手がかりの1つ**です
- 重みを平均にすると正解率が下がる、という確かめは、「この重みが効いている」ことは示しても、「重みが説明になっている」とまでは言えません

### やってみよう

頭を2つ（`n_heads=2`）にして学習し、検証用の正解率と、1つ目の層の、2つの頭の重みを表示してみましょう。2つの頭の重みは、同じ形になるでしょうか。`n_heads=2` を `4` に変えても試せます。

```python
model2 = train(n_heads=2)
print(round(accuracy(model2, X_val, y_val), 3))
with torch.no_grad():
    _, all_w2 = model2(sample)
fig, axes = plt.subplots(1, 2, figsize=(8, 3.5))
for head, ax in enumerate(axes):
    show_weights(all_w2[0][0, head].numpy(), names, f"頭 {head}", ax=ax)
plt.tight_layout()
plt.show()
```

## 実例：本物の Transformer の注意を覗く

第11回「文章をベクトルにする」で使った、`all-MiniLM-L6-v2` の注意の重みも、取り出せます。1つの英語の文を入れて、6段のうち、1段目と6段目の重みを、12個の頭の平均で見ます。

このモデルは、**BERT**（バート）と呼ばれる型の Transformer で、この回の小さな網と同じく、各トークンが、**前と後ろの両方**のトークンを見ます。文章を読んで、ベクトルにするのに向いた型です。一方、文章を作る AI（**GPT** などの型）は、次の語を予想するので、各トークンが、**自分より前**のトークンだけを見るように、注意に制限をかけています。その話は、第15回「大規模言語モデルの仕組み」で扱います。

`transformers` の `AutoModel.from_pretrained` は、名前を指定して、学習済みの網を読み込む関数です。

```python
bert = AutoModel.from_pretrained(name, attn_implementation="eager")   # 重みを取り出せる実装を指定
bert.eval()

sentence = "The cat sat on the sofa because it was warm."
enc = tokenizer(sentence, return_tensors="pt")
with torch.no_grad():
    result = bert(**enc, output_attentions=True)

tok_names = tokenizer.convert_ids_to_tokens(enc["input_ids"][0])
print("段の数：", len(result.attentions), "／ 重みの形：", tuple(result.attentions[0].shape))

fig, axes = plt.subplots(1, 2, figsize=(11, 5))
for ax, layer in zip(axes, [0, 5]):
    mean_w = result.attentions[layer][0].mean(dim=0).numpy()   # 12個の頭の平均
    show_weights(mean_w, tok_names, f"{layer + 1}段目（頭の平均）", ax=ax)
plt.tight_layout()
plt.show()
```

どの行も、足すと 1 です。この図を、数でも見ます。`[CLS]` と `[SEP]`（文の始まりと終わりの特別なトークン）に、重みの何割が向いているかを、段ごとに出します。

```python
for layer in range(6):
    mean_w = result.attentions[layer][0].mean(dim=0).numpy()
    special = mean_w[:, [0, -1]].sum(axis=1).mean()   # 先頭と末尾の列の重みの合計の、行の平均
    print(f"{layer + 1}段目：特別なトークンに向かう重みの平均 {special:.2f}")

# 6段目で、it の行が、cat と sofa にどれだけ重みを置いているか
last_w = result.attentions[5][0].mean(dim=0).numpy()
i_it, i_cat, i_sofa = tok_names.index("it"), tok_names.index("cat"), tok_names.index("sofa")
print("6段目の it の行：cat", round(float(last_w[i_it, i_cat]), 2), "／ sofa", round(float(last_w[i_it, i_sofa]), 2))
```

この1文では、2段目から5段目で、重みの6割ほどが、`[CLS]` や `[SEP]` に向かっています（1段目と6段目は 3割ほどです）。文の中身とは関係の薄い特別なトークンに、重みの多くが向いているわけです。1段目の図には、対角線のすぐ左に、うっすらと斜めの線（各トークンが、**すぐ前のトークン**を見る形）が見えますが、逆順の課題ほど、はっきりしたものではありません。`it` が `cat` を見ている、といった、人が期待する形も、はっきりとは出ていません（6段目の `it` の行は、`cat` に `0.16`、`sofa` に `0.17` ほどで、ほとんど差がありません）。ここで見たのは、1つの文の、頭を平均した図だけで、頭ごとの図や、ほかの文は確かめていません。**注意の重みは、「網が何を理由にしたか」を、そのまま教えてくれるものではない**と、頭に置いておきましょう。

## 例題

### 問1（コードを少し変える）

本文の、3トークンの注意（`weights`）で、クエリを作る行列 `Wq` と、キーを作る行列 `Wk` を、どちらも**単位行列**（`np.eye(d)`。かけても何も変わらない行列）に変えて、重みの表を計算し、表示してください（トークンの値 `X` と `d` は、本文のままです）。

このとき、クエリもキーも `X` そのものになるので、点数の表の対角線（自分自身との点数）は、自分自身との内積です。では、どの行でも、**自分自身への重みが、その行でいちばん大きく**なるでしょうか。そうならない行があれば、点数の表（`X @ X.T / np.sqrt(d)`）と、各トークンのベクトルの長さ（`np.linalg.norm(X, axis=1)`。第11回「文章をベクトルにする」で使いました）も表示して、理由を考えてください。下のコードは、`Wq`、`Wk` を変える前の重みの表の、対角線（自分自身への重み）を表示するところまでです。

```python
print(np.round(np.diag(weights), 2))     # 重みの表の、対角線（自分自身への重み）
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「NumPy の初心者です。2つのベクトルの内積が、ベクトルの長さと向きの近さで、どう決まるかを知りたいです。答えは言わずに、自分自身との内積より、ほかのベクトルとの内積のほうが大きくなるのは、どんなときかのヒントを 1 つだけください。」

### 問2（コードを少し変える）

本文では、位置の情報なしの網（1段）は、逆順の課題を、半分も当てられませんでした。では、段を増やせば、位置の情報がなくても、解けるようになるでしょうか。本文の `TinyTransformer` を、`n_layers=2`（2段）、`use_pos=False` にして、逆順の課題を学習し、検証用の正解率を、1段のとき（本文の `model_nopos`）と比べてください。学習の関数 `train` は、段の数を受け取らないので、`train` をコピーして、`n_layers` を受け取れるように書き換えてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「PyTorch の初心者です。自分で書いた学習の関数に、引数を1つ足して、モデルの作り方に渡したいです。答えは言わずに、関数の引数の足し方のヒントを 1 つだけください。」

### 問3（自分で書く）

**最大値**の課題を、解いてみましょう。0 から 5 までの数が8個並んだものを入れて、**どの位置にも、その並びの最大値**を出させます（`[3, 0, 2, 1, 1, 2, 4, 0]` なら、`[4, 4, 4, 4, 4, 4, 4, 4]`）。出力は、0 から 5 の6クラスです。本文の `make_data` と `train` を参考に、学習用の4000個と、検証用の1000個（種を変える）を作り、`TinyTransformer(VOCAB, LENGTH, VOCAB)` を学習して、検証用の正解率を表示してください。本文の `X_train` などは、上書きしないように、別の名前にしましょう。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「NumPy の初心者です。形が (4000, 8) の配列の各行の最大値を、その行の8個の位置すべてに並べた、同じ形の配列を作りたいです。答えは言わずに、使える関数か引数のヒントを 1 つだけください。」

### 問4（自分で書く）

問3の最大値の課題で、位置の情報を入れない（`use_pos=False`）網も学習し、入れた網と、検証用の正解率を比べてください。結果を、本文の逆順の課題のとき（位置の情報なしでは `0.377`）と見比べて、違いの理由を、本文の「位置の情報が要る理由」と関係づけて、1〜2行で書いてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「位置の情報がなくても解ける課題と、解けない課題の違いを知りたいです。答えは言わずに、『入力の順番を入れ替えたら、正解も同じように入れ替わるか』という観点で、考え方のヒントを 1 つだけください。」

## この回のポイント

- 網は、文章を**トークン**に切って、番号にし、番号ごとのベクトルの表を引いて読む。切り方（辞書）はモデルごとに違い、まれな単語は、部品に分かれる
- **注意**は、クエリとキーの内積から、点数 → ソフトマックス → 重みを求め、重みでバリューを混ぜる計算。行列だけで書ける。注意だけでは語順が分からないので、**位置の情報**を入力に足す。頭を複数にするのが多頭の注意で、層を重ねて Transformer になる
- 学習した網の注意の重みは、ヒントにはなるが、**網が何を理由にしたかを、そのまま示すものではない**。重みを変えると結果が変わることと、重みが説明になることは、別の話

この回の数は、この教材の動作確認の環境での値です。乱数を固定しても、PyTorch のバージョンや、CPU か GPU かで、数が少し変わることがあります。違う数が出ても、傾向（位置の情報なしでは、逆順の正解率が大きく下がる、など）と合っていれば問題ありません。

## 解答

### 問1の解答

```python
W_id = np.eye(d)
w_id = softmax((X @ W_id) @ (X @ W_id).T / np.sqrt(d))
print(np.round(w_id, 2))
print(np.round(np.diag(w_id), 2))
print(np.round(X @ X.T / np.sqrt(d), 2))     # 点数の表
print(np.round(np.linalg.norm(X, axis=1), 2))  # 各トークンのベクトルの長さ
```

自分自身への重みは `0.35`、`0.68`、`0.70` で、2つ目（`が`）と3つ目（`寝る`）は、その行でいちばん大きくなりました。ところが、1つ目（`猫`）の行では、`が` への重み（`0.42`）のほうが、自分自身（`0.35`）より大きくなります。

理由は、点数の表で分かります。`猫` の行の点数は、自分自身が `0.23`、`が` が `0.41` です。内積は、「2つのベクトルの長さの積 × 向きの近さ」です。自分自身との内積は、向きがぴったり同じでも、「自分の長さの2乗」にしかなりません。`猫` のベクトルは短く（長さ `0.67`）、`が` のベクトルは長い（`1.74`）うえに、向きもある程度近いので、`が` との内積のほうが大きくなりました。つまり、クエリとキーが同じでも、**自分自身を見るとは限らず、長いベクトルに重みが集まることがあります**。本物のモデルでは、`Wq` と `Wk` が別々に学習されるので、自分を見るか、ほかを見るかも、学習で決まります。

### 問2の解答

```python
def train_layers(n_layers, use_pos=True, steps=1500, seed=0):
    torch.manual_seed(seed)
    model = TinyTransformer(VOCAB, LENGTH, VOCAB, n_layers=n_layers, use_pos=use_pos)
    optimizer = torch.optim.Adam(model.parameters(), lr=3e-3)
    g = torch.Generator().manual_seed(seed)
    for step in range(steps):
        idx = torch.randint(0, len(X_train), (64,), generator=g)
        logits, _ = model(X_train[idx])
        loss = nn.functional.cross_entropy(logits.reshape(-1, VOCAB), y_train[idx].reshape(-1))
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
    return model

model_2layers_nopos = train_layers(2, use_pos=False)
print("位置なし、2段：", round(accuracy(model_2layers_nopos, X_val, y_val), 3))
print("位置なし、1段：", round(accuracy(model_nopos, X_val, y_val), 3))
```

変えたのは、`TinyTransformer` を作るときに `n_layers` を渡すところだけです。動作確認では、2段で `0.375`、1段で `0.377` で、ほとんど変わりませんでした。位置の情報がないと、どの段も「入力を並べ替えたら、出力も同じように並べ替わるだけ」なので、何段重ねても、網全体が同じ性質のままです。本文で見たとおり、同じ数が2か所にあると、その2か所に同じ答えしか出せないことは、段を増やしても変わりません。足りないのが「位置の情報」なら、段を増やしても補えない、ということです（位置の情報を入れれば、2段でも `1.0` になります。`train_layers(2)` で確かめられます）。

### 問3の解答

```python
def make_max_data(n, seed):
    g = np.random.default_rng(seed)
    x = g.integers(0, VOCAB, size=(n, LENGTH))
    y = np.repeat(x.max(axis=1, keepdims=True), LENGTH, axis=1)   # 各行の最大値を、8個並べる
    return torch.tensor(x), torch.tensor(y)

Xm_train, ym_train = make_max_data(4000, seed=1)
Xm_val, ym_val = make_max_data(1000, seed=99)
print(Xm_train[0].tolist(), "→", ym_train[0].tolist())

def train_max(use_pos=True, steps=1500, seed=0):
    torch.manual_seed(seed)
    model = TinyTransformer(VOCAB, LENGTH, VOCAB, use_pos=use_pos)
    optimizer = torch.optim.Adam(model.parameters(), lr=3e-3)
    g = torch.Generator().manual_seed(seed)
    for step in range(steps):
        idx = torch.randint(0, len(Xm_train), (64,), generator=g)
        logits, _ = model(Xm_train[idx])
        loss = nn.functional.cross_entropy(logits.reshape(-1, VOCAB), ym_train[idx].reshape(-1))
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
    return model

model_max = train_max()
print("最大値（位置あり）：", round(accuracy(model_max, Xm_val, ym_val), 3))
```

`x.max(axis=1, keepdims=True)` は、各行の最大値を、形 `(n, 1)` のまま取り出します。`np.repeat(…, LENGTH, axis=1)` で、それを横に8個並べると、`x` と同じ形 `(n, 8)` になります。動作確認では、検証用の正解率は `1.0` でした。

### 問4の解答

```python
model_max_nopos = train_max(use_pos=False)
print("位置あり：", round(accuracy(model_max, Xm_val, ym_val), 3))
print("位置なし：", round(accuracy(model_max_nopos, Xm_val, ym_val), 3))
```

動作確認では、位置あり、位置なしとも `1.0` でした。最大値は、**並べ替えても変わらず**、どの位置の正解も同じです。入力を並べ替えたら、正解も同じように並べ替わる（ここでは、全部同じなので変わらない）課題なので、位置の情報がなくても解けます。逆順の課題は、同じ数でも、位置によって正解が違うので、位置の情報なしでは解けませんでした。位置の情報が要るかどうかは、**課題が、順番に頼るかどうか**で決まります。

次の回：第14回「音声を文字にする」
