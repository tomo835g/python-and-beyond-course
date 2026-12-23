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

# 教材5「ディープラーニングの基本と AI の使い方」第1部 第15回　大規模言語モデルの仕組み

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/15_llm.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 文章を作る AI の中心が、**次のトークンの確率の表**を作って、そこから1つ選ぶ、という繰り返しであることを、小さな言語モデルを自分で学習させて、確かめられる
- **前だけを見る注意**（因果マスク）の書き方と、**温度**・**top-k** で、選び方が変わる様子を説明できる
- 事前学習から、指示に従う追加学習、人の好みでの調整までの流れと、もっともらしい誤り（**幻覚**）が起きる理由を、確かめられたことと推測を分けて説明できる

## 先に済ませておく回

- 教材1 第1部 第8回「関数」
- 教材1 第1部 第10回「NumPy」
- 教材5 第1部 第6回「PyTorch で分類」
- 教材5 第1部 第9回「学習済みモデルを使う」
- 教材5 第1部 第13回「Transformer の考え方」

第13回「Transformer の考え方」では、トークンと注意を見ました。そして最後に、文章を作る型（GPT 型）では、各トークンが**自分より前だけ**を見ること、その話は第15回で扱うことを予告しました。この回が、その続きです。

ChatGPT のような**大規模言語モデル**（LLM）は、仕組みの中心だけを取り出すと、「ここまでの文章を見て、次に来るトークンの確率の表を作り、そこから1つ選ぶ」ことを繰り返す網です。この回では、同じことを、ごく小さな網で、自分で動かします。そのあと、大きくすると何が変わるのか、どう育てるのか、なぜ間違えるのかを見ます。

実際に言語モデルを Colab で動かして使う話は第16回「小さな言語モデルを Colab で動かす」、追加学習は第17回「小さなモデルを追加学習させる」で扱います。この回では、仕組みを見ることに絞ります。

計算はすべて CPU で、全部で2分ほどで終わります（最初に、学習済みモデルのダウンロードに少し時間がかかります）。

## 準備

この回で使うライブラリは、どれも Colab に入っているので、`pip install` は要りません。

```python
import numpy as np
import torch
from torch import nn
import transformers
from transformers import AutoTokenizer, AutoModelForCausalLM

transformers.logging.set_verbosity_error()   # 毎回出る注意書き（警告）を表示しない
torch.manual_seed(0)
print(torch.__version__)
```

バージョンの数字は、環境によって違います。

## 次のトークンを予測する：確率の表

**言語モデル**は、「ここまでの並び」を受け取って、「次に来るもの」の確率の表を返すものです。文章は、次の手順で作ります。

1. ここまでの並びから、次に来るものの確率の表を作る
2. 表から1つを、確率にしたがって選ぶ
3. 選んだものを、並びの最後に足して、1に戻る

第13回「Transformer の考え方」で見たトークンは、単語や単語の一部でした。この回の前半では、仕組みを見やすくするため、**1文字を1トークン**にします（文字単位）。「次の文字の確率の表」を作る、という形は同じです。

学習に使う文章は、自分で作ります。短い英語の文を、決まった型から乱数で組み立てる関数です（乱数は固定します）。

```python
subjects = ["the cat", "the dog", "a bird", "the girl", "the boy", "my friend", "the teacher"]
adjectives = ["", "", "small ", "big ", "happy ", "red "]
places = ["mat", "table", "roof", "garden", "bench"]
foods = ["fish", "bread", "apple", "soup", "cake"]

def make_sentence(g):
    """型から、1つの文を作る（g は乱数の生成器）"""
    subject = g.choice(subjects)
    kind = g.integers(4)
    if kind == 0:
        tail = f"sat on the {g.choice(places)}"
    elif kind == 1:
        tail = f"ate the {g.choice(adjectives)}{g.choice(foods)}"
    elif kind == 2:
        tail = f"saw a {g.choice(adjectives)}{g.choice(['cat', 'dog', 'bird'])}"
    else:
        tail = f"likes {g.choice(foods)}"
    return f"{subject} {tail}."

def make_text(n_sentences, seed):
    g = np.random.default_rng(seed)
    return " ".join(make_sentence(g) for _ in range(n_sentences))

train_text = make_text(3000, seed=1)   # 学習用
val_text = make_text(500, seed=99)     # 検証用：学習には使わず、比べるのに使う
print(len(train_text), "文字")
print(train_text[:150])
```

`g.integers(4)` は、`0` から `3` までの整数を1つ、`g.choice(リスト)` は、リストから1つを、乱数で選びます。`" ".join(make_sentence(g) for _ in range(n_sentences))` は、リスト内包表記の `[ ]` を省いた形で、作った文を空白でつないで、1つの文字列にします。

第13回「Transformer の考え方」と同じく、設定を変えたモデルどうしを比べるときは、学習には使わない**検証用**で比べます（最後に1回だけ測る確かめ用は、この回では作りません）。「学習用」は、第6回「PyTorch で分類」の「練習用」と同じ役目のデータです。

文字に番号を付けます。この文章に出てくる文字は少ないので、辞書は小さくて済みます。`lambda` は、その場で小さな関数を作る書き方です（第13回「Transformer の考え方」でも使いました）。

```python
chars = sorted(set(train_text + val_text))
char_to_id = {c: i for i, c in enumerate(chars)}
VOCAB = len(chars)
encode = lambda s: torch.tensor([char_to_id[c] for c in s])   # 文字列を、番号の並びにする
decode = lambda ids: "".join(chars[i] for i in ids)           # 番号の並びを、文字列に戻す

train_ids, val_ids = encode(train_text), encode(val_text)
print("文字の種類：", VOCAB)
print(chars)
```

まず、いちばん単純な言語モデルを作ります。**直前の1文字だけ**を見て、次の文字の確率を決めます。学習用の文章の中で、ある文字のあとに、どの文字が何回続いたかを数えるだけです。

```python
counts = np.zeros((VOCAB, VOCAB))
for a, b in zip(train_ids[:-1].tolist(), train_ids[1:].tolist()):
    counts[a, b] += 1                                   # a のあとに b が続いた回数
table = counts / counts.sum(axis=1, keepdims=True)      # 行ごとに、足すと 1 の確率にする

row = table[char_to_id["t"]]                            # t のあとに来る文字の確率
for i in np.argsort(row)[::-1][:5]:
    print(repr(chars[i]), round(row[i], 3))
```

`np.argsort(row)` は、値の小さい順に並べたときの番号を返します。`[::-1]` で逆順（大きい順）にして、`[:5]` で上位5つを取ります。`repr(文字)` は、文字を `'h'` のように引用符つきで表示する書き方で、空白 `' '` も見えるようになります。

`t` のあとには、`h`（`the` の `h`）が多いことが分かります。この表から、1文字ずつ選んで、文章を作ります。`rng.choice(VOCAB, p=確率)` は、確率にしたがって番号を1つ選ぶ書き方です。

```python
rng = np.random.default_rng(0)
current = char_to_id["t"]
out = ["t"]
for _ in range(120):
    current = rng.choice(VOCAB, p=table[current])       # 表の行から、1つ選ぶ
    out.append(chars[current])
print("".join(out))
```

英語の単語に似た並びは出ますが、文として読める所は、ほとんどありません。直前の1文字だけでは、「`the cat` のあとには、`sat` か `ate` が来る」といった、**少し前からの流れ**が分からないためです。

### やってみよう

下のセルは、`"."`（文の終わり）のあとに来る文字を、確率の高い順に5つ表示します。`ch = "."` を `ch = " "`（半角の空白）に変えて、空白のあとと比べてみましょう。表の形がどう違うか、違いが出る理由も考えてみましょう（この文章が、どんな型で作られているかがヒントです）。

```python
ch = "."
row_ch = table[char_to_id[ch]]
print(repr(ch), "のあと：", [(chars[i], round(float(row_ch[i]), 2)) for i in np.argsort(row_ch)[::-1][:5]])
```

## 前だけを見る注意（因果マスク）

少し前からの流れを使うには、第13回「Transformer の考え方」の**注意**を使います。ただし、文章を作る網では、注意に1つ制限が要ります。

学習のとき、網は、並びの**すべての位置で**、「次の文字」を当てる練習を一度にします（`the ca` から `t` を当てる、`the c` から `a` を当てる、というように）。もし、ある位置が、**自分より後ろ**の文字を見られたら、答えを見て当てることになってしまいます。そして、文章を作るときは、後ろの文字は、まだ存在しません。そこで、各位置は、**自分とそれより前だけ**を見ます。

そのために、点数の表（第13回「Transformer の考え方」の手順1・2のあと）の、**未来にあたる部分を `-inf`（マイナス無限大）に置き換えて**から、ソフトマックスをかけます。`exp(-inf)` は 0 なので、未来への重みが 0 になります。これを**因果マスク**と呼びます。4つのトークンで確かめます。

```python
def softmax(z):
    """行ごとのソフトマックス（足すと 1 になる）"""
    e = np.exp(z - z.max(axis=-1, keepdims=True))
    return e / e.sum(axis=-1, keepdims=True)

rng = np.random.default_rng(0)
n = 4
scores = rng.normal(size=(n, n))              # 点数の表（学習前のただの乱数）

mask = np.triu(np.ones((n, n), dtype=bool), k=1)   # 右上（未来）が True の表
masked = np.where(mask, -np.inf, scores)           # 未来の点数を -inf にする

print(mask.astype(int))
print(np.round(softmax(masked), 2))
```

`np.triu(…, k=1)` は、対角線より右上の部分だけを残し、ほかを 0（ここでは `False`）にする書き方です。重みの表は、**左下の三角形**だけに数が入り、各行の合計は 1 です。1行目（最初のトークン）は、自分しか見られないので、重みは `1.0` です。

### やってみよう

マスクの形を変えると、見られる範囲が変わります。下のセルは、前だけを見るマスクに、**遠い過去は見ない**制限を足したものです（`np.tril` は `np.triu` の反対で、左下の部分だけを残す書き方、`|` は「どちらかが `True` なら `True`」です）。`window`（自分を入れて、何個まで見るか）を `1` や `3` に変えて、重みの表がどう変わるかを見ましょう。

```python
window = 2
far_past = np.tril(np.ones((n, n), dtype=bool), k=-window)   # window 個より前（見せたくない所）が True
print(np.round(softmax(np.where(mask | far_past, -np.inf, scores)), 2))
```

## 小さな言語モデルを自分で学習する

第13回「Transformer の考え方」の `SelfAttention` に、因果マスクを足して、文字を入れて、次の文字の点数を出す網を作ります。部品は、第13回と同じです（位置の情報は、この回では、第13回の波ではなく、位置ごとに学習で決まる `nn.Embedding` の表にします）。

網の部品を `class` で書く型は、第13回「Transformer の考え方」と同じです。`class 名前(nn.Module):` の下に、部品を並べる `__init__` と、計算の順番を書く `forward` を書きます。

```python
class CausalSelfAttention(nn.Module):
    """前だけを見る多頭の注意"""
    def __init__(self, d, n_heads):
        super().__init__()
        self.n_heads = n_heads
        self.qkv = nn.Linear(d, 3 * d)    # クエリ・キー・バリューを、1つの行列でまとめて作る
        self.out = nn.Linear(d, d)

    def forward(self, x):
        B, T, d = x.shape
        h = self.n_heads
        q, k, v = [z.view(B, T, h, d // h).transpose(1, 2) for z in self.qkv(x).chunk(3, dim=-1)]
        scores = q @ k.transpose(-1, -2) / (d // h) ** 0.5
        future = torch.triu(torch.ones(T, T, dtype=torch.bool), diagonal=1)   # 未来の位置が True
        scores = scores.masked_fill(future, float("-inf"))                    # 因果マスク
        w = torch.softmax(scores, dim=-1)
        return self.out((w @ v).transpose(1, 2).reshape(B, T, d))

class TinyLM(nn.Module):
    """文字の番号の並びを入れると、各位置ごとに、次の文字の点数（ロジット）を出す網"""
    def __init__(self, vocab, max_len, d=32, n_heads=4, n_layers=2):
        super().__init__()
        self.tok_emb = nn.Embedding(vocab, d)       # 文字ごとのベクトルの表
        self.pos_emb = nn.Embedding(max_len, d)     # 位置ごとのベクトルの表
        self.attns = nn.ModuleList([CausalSelfAttention(d, n_heads) for _ in range(n_layers)])
        self.ffs = nn.ModuleList([nn.Sequential(nn.Linear(d, 4 * d), nn.ReLU(), nn.Linear(4 * d, d))
                                  for _ in range(n_layers)])
        self.head = nn.Linear(d, vocab)

    def forward(self, ids):
        z = self.tok_emb(ids) + self.pos_emb(torch.arange(ids.shape[1]))
        for attn, ff in zip(self.attns, self.ffs):
            z = z + attn(z)       # 残差接続
            z = z + ff(z)
        return self.head(z)
```

第13回の `SelfAttention` と違うのは、次の所です。

- `self.qkv(x).chunk(3, dim=-1)`：1つの行列でまとめて作った結果を、最後の軸で3等分して、クエリ・キー・バリューに分ける
- `torch.triu(…, diagonal=1)`：上の NumPy の `np.triu(…, k=1)` と同じく、未来の位置が `True` の表を作る
- `scores.masked_fill(future, float("-inf"))`：`future` が `True` の所の点数を、`-inf` に置き換える

実際の大規模言語モデルには、この網に、数を整える部品などが少し付きますが、骨組みは同じです（注意の層と、小さな網の層を、段ごとに重ねる）。

学習します。学習用の文章から、長さ `48` の切り出しを、ランダムな位置から64本取ります。**入力は、その切り出し、正解は、1文字ずつ後ろにずらした切り出し**です（`the ca` なら、正解は `he cat`）。各位置が、`VOCAB` クラスの分類です。損失は、第6回「PyTorch で分類」と同じ交差エントロピーです。最適化の方法の `AdamW` は、Adam の仲間です（第7回「うまく学習させるコツ」で名前が出ました）。

```python
CONTEXT = 48   # 網が一度に見る文字の数

def get_batch(data, batch_size, g):
    start = torch.randint(0, len(data) - CONTEXT - 1, (batch_size,), generator=g)
    x = torch.stack([data[s:s + CONTEXT] for s in start])
    y = torch.stack([data[s + 1:s + CONTEXT + 1] for s in start])   # 1文字ずらした正解
    return x, y

def val_loss(model):
    """検証用の文章での、1文字あたりの損失（毎回、同じ切り出しで測る）"""
    model.eval()
    g = torch.Generator().manual_seed(5)
    x, y = get_batch(val_ids, 500, g)
    with torch.no_grad():
        return nn.functional.cross_entropy(model(x).reshape(-1, VOCAB), y.reshape(-1)).item()

def train_lm(d, n_layers, n_heads, steps=1500, seed=0, verbose=False):
    torch.manual_seed(seed)
    g = torch.Generator().manual_seed(seed)
    model = TinyLM(VOCAB, CONTEXT, d, n_heads, n_layers)
    optimizer = torch.optim.AdamW(model.parameters(), lr=3e-3)
    for step in range(steps):
        model.train()
        x, y = get_batch(train_ids, 64, g)
        loss = nn.functional.cross_entropy(model(x).reshape(-1, VOCAB), y.reshape(-1))
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
        if verbose and step % 300 == 0:
            print(f"{step:5d} 回目：学習の損失 {loss.item():.3f}")
    return model

lm = train_lm(d=32, n_layers=2, n_heads=4, verbose=True)
print("パラメータ数：", sum(p.numel() for p in lm.parameters()))
print("検証用の損失：", round(val_loss(lm), 3))
print("当てずっぽうの損失（ln 文字の種類）：", round(float(np.log(VOCAB)), 3))
```

損失は、1文字あたり、正解の文字に付けた確率の `−log` の平均です（第6回「PyTorch で分類」）。23種類の文字のどれにも同じ確率 `1/23` を付ける当てずっぽうなら、損失は `−log(1/23) = log 23`、約 `3.135` です（第6回で、3クラスの当てずっぽうが `log 3` だったのと同じ考え方です）。学習前の網は、これより少し悪い `3.4` ほどから始まり、学習後は `0.28` ほどまで下がりました。

ただし、損失は `0` にはなりません。この文章は乱数で組み立てたので、たとえば `the cat ` のあとに `sat`、`ate`、`saw`、`likes` のどれが来るかは、どんなに賢い網でも、確実には当てられないためです。

この網で、文章を作ります。手順は、「次のトークンを予測する：確率の表」の節の、確率の表から選ぶ繰り返しと同じで、表を作る所だけが、この網になります。入力は、直近の `48` 文字までです。

コードの中の、`encode(text)[-CONTEXT:]` は最後の48文字、`[None]` は、先頭に長さ1の軸を足して、「1本だけの束」の形にする書き方です。`torch.multinomial(probs, 1, generator=g)` は、確率 `probs` にしたがって、番号を1つ選びます（NumPy の `rng.choice(VOCAB, p=…)` と同じ働きです）。`probs.topk(top_k).values[-1]` は、上から `top_k` 番目の確率、`torch.where(条件, A, B)` は、条件が `True` の所は `A`、それ以外は `B` を取る書き方です。

```python
def next_logits(model, text):
    """text の次に来る文字の、点数（ロジット）を返す"""
    ids = encode(text)[-CONTEXT:][None]
    model.eval()
    with torch.no_grad():
        return model(ids)[0, -1]

def generate(model, prompt, n_chars=200, temperature=1.0, top_k=None, seed=0):
    g = torch.Generator().manual_seed(seed)
    text = prompt
    for _ in range(n_chars):
        logits = next_logits(model, text)
        if temperature == 0:
            next_id = int(logits.argmax())                       # いちばん確率が高いものを選ぶ
        else:
            probs = torch.softmax(logits / temperature, dim=-1)  # 温度で割ってから確率にする
            if top_k is not None:
                kth = probs.topk(top_k).values[-1]
                probs = torch.where(probs >= kth, probs, torch.zeros_like(probs))   # 上位 top_k 個だけ残す
                probs = probs / probs.sum()
            next_id = int(torch.multinomial(probs, 1, generator=g))
        text += chars[next_id]
    return text

print(generate(lm, "the cat "))
```

`temperature` と `top_k` は、次の節で説明します（ここでは、温度 `1.0`、top-k なしで、確率の表どおりに選んでいます）。直前の1文字だけの表と比べると、**単語として読める並び**で、文の形にもなっています。学習用の文章の文を、そのまま写しているのでしょうか。生成した文のうち、学習用の文章に出てきた文と一字一句同じものの割合を、調べます。

```python
def split_sentences(text):
    """ピリオドで区切って、文のリストにする（最後の、途中で切れた部分は捨てる）"""
    return [s.strip() + "." for s in text.split(".")[:-1]]

known = set(split_sentences(train_text))     # 学習用の文章に出てきた文
print("学習用の文章にある、文の種類：", len(known))

sample = generate(lm, "the ", n_chars=3000)
generated = split_sentences(sample)
n_known = sum(s in known for s in generated)
print(f"生成した {len(generated)} 文のうち、学習用にある文：{n_known}")
print("学習用にない文の例：", [s for s in generated if s not in known][:5])
```

学習用にある文が大半ですが、ないものもあります。読める文になっていて、学習用には出てこない組み合わせ（上の例の `the girl ate the bird.` は、この文章を作った型には、鳥を食べる文は無いので、網が、別々に覚えたものを組み合わせたものです）と、`the rie.` のような、単語として崩れたものが、混ざっています。**網は、文を丸ごと覚えているのではなく、「この並びのあとには、この文字が来やすい」という確率の表を、覚えている**のです。この見方は、あとで「もっともらしい誤り」を考えるときに、また使います。

## 温度と top-k：表から、どう選ぶか

確率の表が同じでも、**どう選ぶか**で、文章は変わります。主な選び方は、次の3つです。

- **いちばん確率が高いものを、いつも選ぶ**（貪欲な選び方）。同じ入力からは、いつも同じ文章になる
- **温度**（temperature）：点数（ロジット）を温度 `T` で割ってから、ソフトマックスをかける。`T` を小さくすると、確率の高いものにさらに偏り、大きくすると、確率の差が小さくなる（`T = 1` は、そのまま）
- **top-k**：確率の高い上位 `k` 個だけを残して、残りの確率を 0 にし、足して 1 になるように直してから、選ぶ

まず、`the cat ` の次の文字の確率の表が、温度でどう変わるかを見ます。

```python
logits = next_logits(lm, "the cat ")
for T in [0.5, 1.0, 2.0]:
    probs = torch.softmax(logits / T, dim=-1)
    top = probs.topk(4)
    print(f"温度 {T}：", [(chars[i], round(p.item(), 3)) for p, i in zip(top.values, top.indices)])
```

温度 `0.5` では、確率の高いものに偏り、温度 `2.0` では、差が縮まって、本来は来ない文字（`t`）にも、確率が回っています。この表から、実際に文章を作って、選び方を比べます。生成した文を、学習用にあった文かどうか、文の種類が何種類あるかで測ります。

`dict(temperature=0)` は、`{"temperature": 0}` と同じ辞書を作る書き方です。`generate(lm, "the ", **kwargs)` の `**` は、辞書の中身を、名前付きの引数として渡す書き方で、`generate(lm, "the ", temperature=0)` と書いたのと同じになります。

```python
settings = [("貪欲（常に最大）", dict(temperature=0)),
            ("温度 0.5", dict(temperature=0.5)),
            ("温度 1.0", dict(temperature=1.0)),
            ("温度 2.0", dict(temperature=2.0)),
            ("温度 1.0、top-k=3", dict(temperature=1.0, top_k=3))]

for name, kwargs in settings:
    text = generate(lm, "the ", n_chars=2000, **kwargs)
    sents = split_sentences(text)
    n_known = sum(s in known for s in sents)
    print(f"{name}：{len(sents)} 文、学習用にある文 {n_known}、文の種類 {len(set(sents))}")
    print("   ", text[:90])
```

見るところは、2つです。

- 温度が低いほど、同じ文の繰り返しが増え、文の種類が減る。貪欲な選び方では、文の種類が2つだけで、同じ文を繰り返している
- 温度が高いほど、学習用にある文の割合が減り、崩れた文が増える。温度 `2.0` では、学習用にある文は 89 文のうち 19 文だけで、崩れた文が多い

**温度を上げると、「新しい」文も出るが、崩れた文も出る**というトレードオフがあります。top-k は、確率の低い所を切り捨てるので、崩れた文を減らす効果が期待できます。ただし、この実験では、温度 `1.0` に `k = 3` を足しても、学習用にある文の数は、ほぼ同じでした（76 文と 75 文）。文の種類は 72 から 57 に減っています。

理由は、この文章の型にあります。文の頭（`the cat`、`the dog`、`the girl`、`the boy`、`the teacher` など）や、食べ物（5種類）のように、**正しい続きが3つより多い**所がたくさんあります。そういう所では、上位3個に入らない文字も、正しい文の一部です。動作確認で、温度 `1.0` の生成を1文字ずつ調べたところ、上位3個以外の文字を選んだ文は 36 文あり、そのうち 31 文は、学習用にある文でした（調べたコードは載せていません）。`k = 3` は、崩れた文を減らすより、正しい選択肢まで削って、文の種類を減らしたことになります。これは1つの乱数の種、1つの網での結果です。どの設定が良いかは、使う目的（正確さ重視か、いろいろな案がほしいか）で決まります。

### やってみよう

温度 `2.0` では、崩れた文が多く出ました。温度が高いときにも、top-k は効かないのでしょうか。下のセルは、温度 `2.0` に `top_k=3` を足して作った文を数えます。`top_k` を `2` や `5` に変えたり、`top_k=None`（top-k なし）にしたりして、学習用にある文の数がどう変わるかを見ましょう。

```python
text_k = generate(lm, "the ", n_chars=2000, temperature=2.0, top_k=3)
sents_k = split_sentences(text_k)
print(len(sents_k), "文、学習用にある文", sum(s in known for s in sents_k))
```

## 大きくすると何が変わるか

同じ作りで、網の大きさ（ベクトルの次元と、段の数）だけを変えて、3つ学習させます。真ん中は、ここまで使ってきた `lm` です。

```python
configs = [(8, 1, 2), (32, 2, 4), (64, 2, 4)]     # （ベクトルの次元, 段の数, 頭の数）
for d, n_layers, n_heads in configs:
    model = lm if (d, n_layers) == (32, 2) else train_lm(d, n_layers, n_heads)
    n_params = sum(p.numel() for p in model.parameters())
    sents = split_sentences(generate(model, "the ", n_chars=2000))
    share = np.mean([s in known for s in sents])
    print(f"次元 {d}、{n_layers} 段：パラメータ数 {n_params:6d}、検証用の損失 {val_loss(model):.3f}、学習用にある文の割合 {share:.2f}")
```

パラメータ数が増えると、検証用の損失が下がり、生成した文が、読める文になる割合も上がっています。ただし、この文章は、乱数で型を組み立てたもの（次の語が、本当にばらつく）なので、**大きくしても、損失はあるところで、ほとんど下がらなくなります**（ここでは、次元 `32` と `64` で、`0.283` と `0.280` です）。小さな網では足りないが、ある大きさからは、「小さな言語モデルを自分で学習する」の節で見た、データそのものの揺れ（次の語が本当にばらつく分）が残る、ということだと考えられます。3つの大きさを1回ずつ試しただけなので、これ以上のことは言えません。

本物の大規模言語モデルでは、何が違うのでしょうか。次の数字は、**論文に書かれているもの**です（この回では、再計算していません）。

- GPT-3（Brown ら、2020年、「Language Models are Few-Shot Learners」）：パラメータ数は **1750億**、学習に使ったトークンは **3000億**
- この回の `lm`：パラメータ数は約 **2.8万**、学習で読んだトークン（文字）は、1500回 × 64本 × 48文字で、のべ約 **460万**（ただし、元の文章は7万文字ほどで、同じ文章を何十回も繰り返し読んでいます）。パラメータ数だけを比べると、GPT-3 は、約 **620万倍**（`175e9 / 28183`）

```python
print(round(175e9 / sum(p.numel() for p in lm.parameters())))
```

大きさと性能の関係は、次の2つの研究が、よく引用されます。

- Kaplan ら（2020年、「Scaling Laws for Neural Language Models」）：言語モデルの損失は、パラメータ数、データの量、学習に使う計算の量に対して、べき乗の形の、なめらかな関係で下がっていく、と報告した（ほかの2つが足を引っ張らない範囲での話です）
- Hoffmann ら（2022年、「Training Compute-Optimal Large Language Models」。このとき作ったモデルの名前から、通称 Chinchilla）：計算の量が決まっているとき、パラメータ数だけを増やすのではなく、**データの量も、いっしょに増やす**ほうがよい（パラメータ数を2倍にするなら、学習に使うトークンの数も2倍にする）、と報告した

これらは、**損失（次のトークンの予測のうまさ）が下がる**という話です。GPT-3 の論文では、モデルを大きくすると、多くの課題（翻訳や、知識を問う質問など）で成績が上がったと報告されています。ただし、「何を、どの大きさで、できるようになるか」は、一律には言えません。**損失が下がることが、事実を間違えなくなることと同じではない**点には、この回の最後の節で、また触れます。

## 学習済みのモデルで、確率の表を見る

ここからは、ほかの人が学習させた、本物の言語モデルを使います。`distilgpt2` は、OpenAI が公開した GPT-2 の、いちばん小さい版（1億2400万パラメータ）をお手本にして、Hugging Face が、さらに小さく学習させたモデルです。Hugging Face のモデルの紹介ページ（モデルカード）には、動作確認の時点で、ライセンスは Apache-2.0 と書かれていました。使う前に、そのときのモデルカードを読み直しましょう。GPT-2 は、第13回「Transformer の考え方」の最後に出てきた「GPT 型」（前だけを見る注意）の、古い小さなモデルです。第9回「学習済みモデルを使う」と同じく、名前を指定して読み込みます。文章を作る言語モデルを読み込むときは、`AutoModelForCausalLM` を使います。

```python
tokenizer = AutoTokenizer.from_pretrained("distilgpt2")
gpt = AutoModelForCausalLM.from_pretrained("distilgpt2")
gpt.eval()

print("パラメータ数：", sum(p.numel() for p in gpt.parameters()))
print("辞書の大きさ：", tokenizer.vocab_size)
print(tokenizer.tokenize("The cat sat on the sofa. Unbelievably, tokenization splits rare words."))
```

辞書の大きさは `50257` で、自作の網（`23` 文字）とは桁が違います。トークンは、単語、単語の一部、記号です。`Ġ` は、**直前に空白がある**という印です。第13回「Transformer の考え方」で見た `##` とは、違う書き方ですが、よく出る部品を1つのトークンにして、まれな単語は、部品に分ける点は同じです。

パラメータ数は約8200万で、自作の網の約3000倍ですが、GPT-3 よりは、ずっと小さなモデルです。

次の1トークンの確率の表を、上位から見ます。`tokenizer(…)` が返すのは、`input_ids`（トークンの番号）などを入れた辞書のようなもので、`gpt(**ids)` は、その中身を、名前付きの引数としてまとめて渡す書き方です（温度の節の `**kwargs` と同じです）。

```python
def top_next(prompt, k=6, temperature=1.0):
    """prompt の次に来るトークンの確率を、上位 k 個、返す"""
    ids = tokenizer(prompt, return_tensors="pt")
    with torch.no_grad():
        logits = gpt(**ids).logits[0, -1]          # いちばん最後の位置の、次のトークンの点数
    probs = torch.softmax(logits / temperature, dim=-1)
    top = probs.topk(k)
    return [(tokenizer.decode(i), round(p.item(), 3)) for p, i in zip(top.values, top.indices)]

for prompt in ["I like to drink", "The cat sat on the", "2 + 2 ="]:
    print(prompt, "→", top_next(prompt))
```

どの文も、確率が最大のトークンでも、2割に届かず、候補がいろいろ並びます（`I like to drink` のあとには、飲み物の名前だけでなく、`a` や `and` も上位に来ます）。**どれを選ぶかで、文章がいろいろに変わる**ことになります。`2 + 2 =` のあとでは、正解の `4` は5番目で、確率は `0.028` ほどでした。`0`、`1`、`2`、`3` と、数が小さい順に並んでいて、この小さなモデルが、計算をしているようには見えません。この確率の表から、温度や top-k で選ぶ点は、自作の網と同じです。実際にモデルを動かして文章を作る話（`generate` の使い方など）は、第16回「小さな言語モデルを Colab で動かす」で扱います。

この確率の表は、文全体の「もっともらしさ」を測るのにも使えます。文の1トークン目から順に、「そのトークンが、直前までの並びのあとに来る確率」を掛け合わせると、文全体の確率になります（足し算にするため、`log` を取って足します）。

1トークン目の確率も測れるように、先頭に `tokenizer.bos_token` を付けます。GPT-2 では、文章の区切りの印 `<|endoftext|>` が、始まりの印を兼ねています。`log_softmax` は、ソフトマックスの `log` を一度に計算する関数、`log_probs.gather(1, 番号)` は、各行（各位置）から、`番号` の列の値だけを取り出す書き方です。

```python
def sentence_logprob(sentence):
    """文全体の確率の log（0 以下の数。大きい（0 に近い）ほど、もっともらしい）"""
    ids = tokenizer(tokenizer.bos_token + sentence, return_tensors="pt")["input_ids"]   # 先頭に、始まりの印を付ける
    with torch.no_grad():
        logits = gpt(ids).logits
    log_probs = torch.log_softmax(logits[0, :-1], dim=-1)               # 各位置が出す、次のトークンの log 確率
    picked = log_probs.gather(1, ids[0, 1:, None])[:, 0]                # 実際に次に来たトークンの log 確率だけ取る
    return picked.sum().item()

for s in ["I like to drink coffee in the morning.", "I like to coffee drink morning the in."]:
    print(round(sentence_logprob(s), 1), s)
```

語順がでたらめな文は、点数がかなり低くなりました。「もっともらしい文」と「そうでない文」を、確率で見分けられます。ここで、`log` の足し算なので、**トークンが多い文ほど、点数は小さく（マイナスが大きく）なりやすい**ことに注意します。比べるときは、長さが近い文どうしにします。

## 事前学習と追加学習：作り方の流れ

ChatGPT のような、質問に答える AI は、ふつう、次の段階を順に踏んで作られます。この節は、**概念の説明**で、コードは動かしません。

1. **事前学習**（pre-training）：大量の文章で、この回の自作の網と同じ「次のトークンの予測」を学習する。ここで、言葉の使い方や、いろいろな知識が、網の重みに入っていく。この段階だけのモデルは、質問に答えるのではなく、**文章の続きを書く**ことが得意で、質問文の続きに、別の質問を並べることなどもある
2. **指示に従う追加学習**（instruction tuning、または教師ありの追加学習）：「指示」と、人が書いた「望ましい答え」の組を使って、同じ「次のトークンの予測」を、追加で学習する。「質問されたら、答える」という振る舞いが、身につく
3. **人の好みでの調整**：同じ質問に対する複数の答えを、人が比べて順位を付ける。その順位を予想する網（**報酬モデル**）を作り、言語モデルが、高く評価される答えを出すように、**強化学習**（うまくいったかの点数を手がかりに、振る舞いを直す学習）で調整する。これが **RLHF**（Reinforcement Learning from Human Feedback、人の評価からの強化学習）。同じ目的の、別の方法もある

2と3の流れは、OpenAI の Ouyang ら（2022年、「Training language models to follow instructions with human feedback」）の論文がよく引用されます。この論文では、GPT-3 をこの流れで調整したモデルを InstructGPT と呼び、13億パラメータの InstructGPT の答えのほうが、1750億パラメータの GPT-3 の答えより、人に好まれたと報告しています。大きさだけでは、指示に従うようにはならない、ということです。いまの製品が、実際に、どんなデータ・手順で作られているかは、**公開されていないことが多く**、この説明は、公開された論文に沿った、一般的な流れです。

追加学習を、実際に自分で動かす話は、第17回「小さなモデルを追加学習させる」で扱います。この回の自作の網は、事前学習の、ごく小さな版にあたります。

## もっともらしい誤り（幻覚）

言語モデルが、**事実でないことを、自然な文章で言う**ことを、**幻覚**（ハルシネーション）と呼びます。なぜ起きるのかを、この回で動かしたことから考えます。

言語モデルは、「次のトークンの確率の表」を作るように学習されます。つまり、学習で上げようとしているのは、「**もっともらしい続き**」の確率で、「**事実**」の確率ではありません。自作の網で見たとおり、網は、文を丸ごと覚えているのではなく、確率の表を覚えていて、`the girl ate the bird.` のような、**学習用にはなかった組み合わせ**を、平気で作ります。

学習済みの `distilgpt2` で、確かめます。まず、実在しない賞を使った、書き出しを与えて、続きを作らせます。`do_sample=True` は、確率にしたがって選ぶ指定、`top_k=40` は、上位40個から選ぶ指定です。

```python
prompt = "The Zorblax Prize in Physics was awarded to"      # Zorblax Prize は、作り話（存在しない賞）
ids = tokenizer(prompt, return_tensors="pt")
for seed in range(3):
    torch.manual_seed(seed)
    out = gpt.generate(**ids, max_new_tokens=25, do_sample=True, top_k=40, pad_token_id=tokenizer.eos_token_id)
    print(seed, tokenizer.decode(out[0][ids["input_ids"].shape[1]:]).replace("\n", " "))
```

実在しない賞なのに、動作確認では、人名や大学名を並べた、もっともらしい続きが出ました（出る文は、環境で変わることがあります）。`distilgpt2` は、事前学習だけのモデルで、文章の続きを書くだけです。「〜に授与された」の続きとして、「そんな賞は知らない」という文は、確率の表の上位に来にくいのです。

次に、事実が正しい文と、間違っている文の点数を比べます。

```python
pairs = [["The capital of France is Paris.", "The capital of France is Berlin.", "The capital of France is Rome."],
         ["Water boils at 100 degrees Celsius.", "Water boils at 50 degrees Celsius."]]
for group in pairs:
    for s in group:
        print(round(sentence_logprob(s), 1), s)
    print()
```

`Paris` の文は、`Berlin` や `Rome` の文より、わずかに点数が高いだけで、`100` と `50` の文は、小数第1位まで同じ点数でした。この小さなモデルの確率は、**事実かどうか**より、**文として自然かどうか**のほうを、強く反映しています。もっと大きなモデルでは、知識を問う質問に正しく答える割合が上がることが、GPT-3 の論文でも報告されています。ただし、間違いが無くなるわけではありません（この回では、大きなモデルは確かめていません）。

ここまでで、**確かめられたこと**は、次の通りです。

- 言語モデルは、確率の表から選ぶだけで、**表の中に、事実かどうかの印は無い**（この回のコードの作りから分かること）
- 小さなモデルは、存在しないものについて、もっともらしい文を作った。事実の違いに、ほとんど反応しない文もあった

**推測**（広く言われている説明で、この回の実験だけでは確かめられないもの）は、次の通りです。

- 学習用の文章に出てくる回数が少ない事実（珍しい人名など）ほど、間違えやすい
- 「分からない」と答える例が、学習の文章に少ない。人の評価で調整するとき、自信のある答えのほうが高く評価されやすいと、分からなくても、答えを作る方向に調整される可能性がある

だから、言語モデルの答えは、**そのまま信じずに、大事な事実は、自分で確かめる**必要があります。確かめ方は、教材5 第2部 第5回「LLM の答えを確かめる」で扱います。

## 実例：英文の前置詞を、確率で選ぶ

文の確率を使って、**英作文で、空欄に入る前置詞を選ぶ**道具を作ります。`___` の所に、候補を1つずつ入れた文を作り、`sentence_logprob` が、いちばん高いものを選びます。候補は、1トークンの短い語どうしなので、長さがそろって、比べられます。

```python
def rank_candidates(template, candidates):
    """template の ___ に、候補を入れた文の点数を、高い順に返す"""
    scored = [(sentence_logprob(template.replace("___", c)), c) for c in candidates]
    return sorted(scored, reverse=True)

questions = [("She is good ___ playing tennis.", ["at", "in", "on", "of", "for"]),
             ("We are afraid ___ spiders.", ["of", "at", "in", "on", "to"]),
             ("I am looking forward ___ meeting you.", ["to", "for", "at", "of", "in"])]
for template, candidates in questions:
    ranking = rank_candidates(template, candidates)
    print(template, "→", ranking[0][1], "／ 2位との差", round(ranking[0][0] - ranking[1][0], 1))
```

3問とも、人が見て自然な前置詞（`at`、`of`、`to`）が、1位でした。2位との差は、`3.0`、`7.5`、`11.5` で、log の点数としては、はっきりした差です。

この道具には、限りがあります。

- 動作確認では、この3問が全部合いましたが、3問だけです。ほかの問題で、どれくらい合うかは、確かめていません。たくさんの問題で試して、正解率を測る必要があります。候補の選び方などを手直ししながら試すなら、手直しに使った問題とは別の問題を取っておき、最後に1回だけ測ります（第6回「PyTorch で分類」の、確かめ用の考え方と同じです）
- 「どの前置詞も入りうる文」（意味によって、`in` も `at` も正しい）では、1つに決められない
- 点数が高いのは、**この小さなモデルが学習した文章に多い**言い方です。使われる頻度が低い、正しい言い方が、低く出ることもあります

答えを決める道具ではなく、**迷ったときに、ヒントをくれる**道具として使うのが、無理のない使い方です。

## 例題

### 問1（コードを少し変える）

本文の `top_next` を使って、プロンプト（モデルに渡す、書き出しの文） `"In the morning, I usually"` の次のトークンの確率を、温度 `0.5`、`1.0`、`2.0` で調べ、**上位3個の確率の合計**を、温度ごとに表示してください。温度が上がると、合計は、どう動くでしょうか。

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。`[('a', 0.1), ('b', 0.2)]` のような、(文字, 数) の組のリストから、数だけを足し合わせる書き方を知りたいです」

```python
# ここに書いてみよう
```

### 問2（コードを少し変える）

本文の `train_lm` は、学習の回数 `steps` を、引数で受け取れます。`d=32, n_layers=2, n_heads=4` のまま、`steps=200` にして学習し直して、検証用の損失（`val_loss`）と、`"the "` から 2000 文字作ったときの、学習用にある文の割合を、本文の `lm`（`steps=1500`）と比べてください。本文の `lm` は、上書きしないように、別の名前（`lm_short` など）に入れましょう。

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。関数に、引数を、名前を付けて渡す書き方を、もう一度確かめたいです」

```python
# ここに書いてみよう
```

### 問3（自分で書く）

文 `"The children are playing in the park."` の、単語の並びを、でたらめに入れ替えた文を、5つ作ってください（`np.random.default_rng(0)` の `permutation` を使います。最後のピリオドは、文末に付け直します）。元の文と、入れ替えた5つの文の `sentence_logprob` を比べて、**元の文の点数が、いちばん高かったか**を、表示してください。

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。単語のリストを、ランダムな順番に並べ替えて、また1つの文字列につなぐ方法を知りたいです」

```python
# ここに書いてみよう
```

### 問4（自分で書く）

自作の網 `lm` を使って、**文の確率**を測る関数を書いてください。文を `encode` で番号の並びにして、`lm` に入れると、各位置が、次の文字の点数を出します。それを `log_softmax` にして、実際に次に来た文字の `log` 確率を足したものを、返します（`sentence_logprob` の、文字版です。先頭の1文字は、予測する前の文字がないので、数えません）。作った関数で、次の3つの文の点数を求めて、見比べてください。

- `"the cat sat on the mat."`
- `"the cat sat on the cat."`
- `"the sat cat on the mat."`

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。PyTorch で、各位置の点数の表から、正解の番号の所だけを取り出す `gather` の使い方を知りたいです」

```python
# ここに書いてみよう
```

## この回のポイント

- 文章を作る言語モデルは、「ここまでの並びから、次のトークンの確率の表を作り、そこから1つ選んで足す」ことの繰り返し。前だけを見る注意（因果マスク）を使い、温度や top-k で、選び方（崩れやすさと、単調さ）を変えられる
- 大きくする（パラメータ数・データ・計算量）と、損失はなめらかに下がると報告されている（ただし、データそのものの揺れの分は残る）。作り方の流れは、事前学習、指示に従う追加学習、人の好みでの調整。数字は、出どころを確かめて使う
- 確率の表が学ぶのは、**もっともらしさ**で、事実ではない。幻覚が起きるのは、そのため。大事な事実は、自分で確かめる

## 解答

### 問1の解答

```python
for T in [0.5, 1.0, 2.0]:
    top3 = top_next("In the morning, I usually", k=3, temperature=T)
    print(T, top3, "合計", round(sum(p for _, p in top3), 3))
```

`top_next` は、`(トークン, 確率)` の組のリストを返すので、`p for _, p in …` で、確率だけを取り出して足します（`_` は、使わない値を受け取る名前の習慣です）。上位3個の確率の合計は、温度が上がると小さくなります（動作確認では、`0.563`、`0.151`、`0.017`）。確率の差が縮まって、上位以外にも確率が回るためです。なお、`top_next` は、確率を、小数第3位に丸めて返すので、合計には、小さな丸めの誤差が入ります。

### 問2の解答

```python
lm_short = train_lm(d=32, n_layers=2, n_heads=4, steps=200)
sents = split_sentences(generate(lm_short, "the ", n_chars=2000))
print("検証用の損失（200 回）：", round(val_loss(lm_short), 3), "／ 1500 回：", round(val_loss(lm), 3))
print("学習用にある文の割合（200 回）：", round(np.mean([s in known for s in sents]), 2))
```

動作確認では、検証用の損失は、200回で `0.426`、1500回で `0.283` でした。学習用にある文の割合は、200回では `0.09` で、1500回の `lm`（本文では `0.92`）より、ずっと低くなりました。学習の回数が少ないと、損失が高く、崩れた文が多い、という向きです。ただし、乱数の種も、網も1つずつの結果です。

### 問3の解答

```python
rng = np.random.default_rng(0)
original = "The children are playing in the park."
words = original[:-1].split()                                   # ピリオドを除いて、単語に分ける
shuffled = [" ".join(rng.permutation(words)) + "." for _ in range(5)]

scores = [sentence_logprob(s) for s in [original] + shuffled]
print([round(x, 1) for x in scores])
print("元の文が最高：", scores[0] == max(scores))
```

`rng.permutation(words)` は、リストの並びを、でたらめに入れ替えたものを返します。動作確認では、元の文が `-28.4`、入れ替えた5つが `-48.7` から `-65.9` で、元の文が最高でした。入れ替えた文が、たまたま元の文と同じになることもあります（その場合は、点数も同じです）。5つだけの比較なので、「元の文は、必ず高い」とまでは言えません。

### 問4の解答

```python
def char_logprob(model, sentence):
    ids = encode(sentence)[None]                              # (1, 文字数)
    model.eval()
    with torch.no_grad():
        logits = model(ids)[0, :-1]                           # 最後の位置は、次の文字が無いので除く
    log_probs = torch.log_softmax(logits, dim=-1)
    picked = log_probs.gather(1, ids[0, 1:, None])[:, 0]      # 実際に次に来た文字の log 確率
    return picked.sum().item()

for s in ["the cat sat on the mat.", "the cat sat on the cat.", "the sat cat on the mat."]:
    print(round(char_logprob(lm, s), 2), s)
```

次の文字の点数は、`model(ids)` で、全部の位置について、一度に出ます。`ids[0, 1:]` が、「実際に次に来た文字」にあたります。動作確認では、点数は、1文目が `-6.34`、2文目が `-14.67`、3文目が `-38.09` でした。2文目は、文法としては読めますが、この文章を作った型には無い文（猫の上に座る文）なので、1文目より、大きく低くなっています。3文目は、さらに低く、語順の崩れた文を、網が「ありそうにない」と見ています。

次の回：第16回「小さな言語モデルを Colab で動かす」
