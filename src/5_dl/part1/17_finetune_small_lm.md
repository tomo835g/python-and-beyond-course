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

# 教材5「ディープラーニングの基本と AI の使い方」第1部 第17回　小さなモデルを追加学習させる

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/17_finetune_small_lm.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 学習済みの小さな言語モデル（`distilgpt2`）を、自分で作った短い文章の集まりで、PyTorch の学習ループを書いて追加学習し、書きぶりが変わるのを、前と後の生成で比べられる
- 学習率・歩数・バッチの大きさを変え、練習用と検証用の損失の動きから、学習しすぎ（過学習）と、元の力を失うこと（破滅的忘却）を見分けられる
- 全部の重みを動かさず、一部だけ動かすやり方（LoRA などの考え方）と、追加学習のときに気をつけること（データの権利・個人情報、重みの配り方とライセンス）を説明できる

## 先に済ませておく回

- 教材1 第1部 第8回「関数」
- 教材5 第1部 第7回「うまく学習させるコツ」
- 教材5 第1部 第9回「学習済みモデルを使う」
- 教材5 第1部 第15回「大規模言語モデルの仕組み」
- 教材5 第1部 第16回「小さな言語モデルを Colab で動かす」

第9回「学習済みモデルを使う」では、写真を分ける学習済みモデルの、最後の層だけを取り替えて学習する転移学習をしました。第16回「小さな言語モデルを Colab で動かす」では、公開されている小さな言語モデルを動かして、続きを作りました。この回は、その `distilgpt2` を、**自分で作った小さな文章の集まりで、少しだけ育て直す**（追加学習、ファインチューニング）回です。

使うモデルは、第16回と同じ `distilgpt2`（約 350MB。第16回で使った物が手元にあれば、それを使います）だけです。計算は CPU だけで、動作確認の環境では、全体で2分ほどでした（初回は、ダウンロードの時間が加わります）。メモリーは、最大で約 4GB でした（モデルのコピーを、何本か作るため）。Colab の GPU を使うと、もっと速く動きます。この回の数字は、動作確認の環境（`transformers` の版 5）のもので、版や環境が違うと、生成した文や数が少し変わります。

## 準備

```python
!pip install matplotlib-fontja
```

```python
import copy
import time
import torch
import transformers
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため
from transformers import AutoTokenizer, AutoModelForCausalLM

transformers.logging.set_verbosity_error()   # 毎回出る注意書き（警告）を表示しない

tokenizer = AutoTokenizer.from_pretrained("distilgpt2")
tokenizer.pad_token = tokenizer.eos_token    # 長さをそろえる詰め物（パディング）に、文の終わりの印を使う
base_model = AutoModelForCausalLM.from_pretrained("distilgpt2")
print(torch.__version__, transformers.__version__)
```

`base_model` は、追加学習の前の `distilgpt2` で、この回では**書き換えません**。追加学習のたびに、コピーを作って、そのコピーを学習します。パディングは、バッチ（一度にまとめて渡す文）の中で、短い文の後ろに足して長さをそろえる詰め物です。これは、あとで説明します。

## 事前学習と追加学習

`distilgpt2` は、大量のネット上の文章で、「次のトークンを当てる」学習（**事前学習**）を済ませたモデルです（第15回「大規模言語モデルの仕組み」）。重みの中には、英語の言葉の並べ方が、すでに入っています。

**追加学習**（**ファインチューニング**）は、この重みを出発点にして、**自分の少ない文章で、同じ「次のトークンを当てる」学習を、少しだけ続ける**ことです。第9回「学習済みモデルを使う」の転移学習と、考え方は同じです（すでに学習した物を、自分の目的に合わせる）。違いは、第9回では、最後の層以外を固定して、最後の層だけを学習しましたが、この回では、**全部の重みを、小さな学習率で少しずつ動かす**ことです。あとの節で、第9回のように一部だけを動かすやり方も試します。

| | 事前学習 | 追加学習（この回） |
|---|---|---|
| 文章 | 大量（数十億語以上） | 少量（この回は 24 文） |
| 出発点 | ランダムな重み | 事前学習で決まった重み |
| 歩数 | 何十万〜何百万歩 | 数十〜数百歩 |
| 計算 | 大きな計算機で、何日も | この回は、パソコンで十秒前後 |
| 目的 | 言葉の使い方を、広く覚える | 書きぶりや話題を、目的に寄せる |

## 練習用と検証用の文章を作る

追加学習に使う文章を、この回の中で作ります。決まった形の短い英語の文です。

```python
cities = ["Tokyo", "Paris", "Cairo", "Lima", "Oslo", "Rome", "Seoul", "Delhi",
          "Dublin", "Sydney", "Vienna", "Nairobi", "Boston", "Madrid", "Quito", "Hanoi"]
weathers = ["sunny", "rainy", "cloudy", "windy", "snowy"]

# 都市ごとに、天気を2つ選んで、文を2つ作る
# enumerate は、番号 i と中身 c を一緒に取り出す。% 5 は、5 で割った余り（0〜4）
texts = [f"Weather report: {c} is {weathers[(i + k) % 5]} today. Have a nice day."
         for i, c in enumerate(cities) for k in [0, 2]]
print(len(texts), "文")
print(texts[0])
print(texts[1])
```

都市16個に、天気が2つずつで、32 文です。この文章は、著作権のある文章を使わず、この場で作った物です。実際の追加学習でも、**使ってよい文章かどうか**が、最初の問題になります（あとの節で述べます）。

練習用と検証用に分けます（第7回「うまく学習させるコツ」と同じ考え方）。検証用は、学習に使わず、「初めて見る文での成績」を見るための文です。ここでは、検証用の文を、**練習用に入っていない都市と天気の組み合わせ**にします（都市そのものは、練習用にも出ます）。

```python
# [0::2] は、先頭から1つおき。[1::4] は、1番目から4つおき。[3::4] は、3番目から4つおき
train_texts = texts[0::2] + texts[1::4]    # 練習用：24 文
val_texts = texts[3::4]                    # 検証用：8 文
print(len(train_texts), len(val_texts))
print(any(t in train_texts for t in val_texts))   # 検証用の文が練習用に混じっていないか（False なら混じっていない）
```

第15回「大規模言語モデルの仕組み」では、同じ役割のデータを「学習用」と呼びましたが、この回では、第7回と同じ「練習用」と呼びます。

さらに、「元の力が残っているか」を見るために、天気と関係のない、ふつうの英語の文を6つ用意します（これも、この場で作った文です）。追加学習の間は、この文を**学習に使いません**。

```python
general_texts = ["The capital of France is Paris.",
                 "Water boils at one hundred degrees Celsius.",
                 "She opened the window and looked at the garden.",
                 "Python is a popular programming language.",
                 "The meeting will start at nine in the morning.",
                 "He bought some bread and milk at the store."]
```

### やってみよう

`cities` に、好きな都市を1つ足して、`texts` の文の数がいくつになるかを、確かめましょう（都市1つにつき、2文増えます）。先頭の `texts[0]` と `texts[1]` で、天気の組み合わせが、都市ごとに決まっていることも見ましょう。

## トークンに分けて、次のトークンを当てる損失を測る

第15回「大規模言語モデルの仕組み」では、言語モデルは、文章をトークンに分け、「次のトークンの確率の表」を作ることを見ました。学習は、**実際に次に来たトークンに、高い確率を付けるほど、損失が小さくなる**ようにします（交差エントロピー損失。第15回と同じです）。

文を、トークンの番号にします。文の終わりに、終わりの印（`eos_token`）を足しておくと、「この文は、ここで終わり」ということも学習できます。

```python
pair = [train_texts[0] + tokenizer.eos_token, "Hello there." + tokenizer.eos_token]   # 長い文と短い文
enc = tokenizer(pair, return_tensors="pt", padding=True)
print(enc["input_ids"].shape)
print(tokenizer.convert_ids_to_tokens(enc["input_ids"][0]))
print(tokenizer.convert_ids_to_tokens(enc["input_ids"][1]))
print(enc["attention_mask"])
```

1つ目の文は 14 トークン（最後が、終わりの印）です。長さの違う2文を一度に渡すと、短いほうの後ろは、パディング（ここでは終わりの印と同じ物）で埋められ、`input_ids` は、2行×14列の表になります。`attention_mask` は、**本物のトークンが 1、パディングが 0** の印です。モデルは、この印で、パディングの部分を見ないようにします。この回では、この印を、パディングの部分を損失の計算から外す場所を決めるのにも使います（下の `make_batch`）。

パディングと、文の終わりに自分で足した終わりの印は、同じトークン（`<|endoftext|>`）ですが、`attention_mask` で区別できます。自分で足した終わりの印は、本物のトークンとして 1 になっているので、損失に入り、「ここで終わる」を学習します。後ろに詰めたパディングは 0 なので、損失に入りません。

損失を測る関数を作ります。`labels` に、正解にあたるトークンの番号を渡すと、モデルが、次のトークンを当てる損失（平均）を返します（文の中の位置ごとに、次のトークンを当てた損失を、平均した値です。ずらす処理は、モデルの中でしてくれます）。パディングの部分は、`labels` を `-100` にすると、損失に入りません。

```python
def make_batch(texts):
    """文のリストを、モデルに渡せる形（番号の表、attention_mask、正解 labels）にする"""
    enc = tokenizer([t + tokenizer.eos_token for t in texts], return_tensors="pt", padding=True)
    labels = enc["input_ids"].clone()
    labels[enc["attention_mask"] == 0] = -100      # パディングの部分は、損失に入れない
    return enc, labels

def loss_of(model, texts):
    """文のリストに対する、次のトークンを当てる損失（小さいほど、その文を当てられている）"""
    model.eval()
    enc, labels = make_batch(texts)
    with torch.no_grad():                           # 学習しないので、勾配の記録は要らない
        return model(**enc, labels=labels).loss.item()

print("練習用：", round(loss_of(base_model, train_texts), 3))
print("検証用：", round(loss_of(base_model, val_texts), 3))
print("ふつうの文：", round(loss_of(base_model, general_texts), 3))
```

追加学習の前の損失は、練習用が約 4.8、検証用が約 4.6、ふつうの文が約 4.3 です。第15回では、23種類の文字のどれにも同じ確率を付ける当てずっぽうの損失は `log 23`（約 3.1）だと見ました。同じ考え方で、`distilgpt2` の 50257 個のトークンのどれにも同じ確率を付ける当てずっぽうなら、損失は `log 50257`、約 10.8 です。それよりは、ずっと小さい値ですが、「`Weather report: Tokyo is sunny today. Have a nice day.`」のような決まった形は、まだ、まったく知りません。

### やってみよう

自然な文と、語順をでたらめにした文で、損失を比べましょう。たとえば `loss_of(base_model, ["I like to drink coffee in the morning."])` と、`loss_of(base_model, ["I like to coffee drink morning the in."])` の値を比べます。どちらが大きいでしょうか。

## 追加学習の前に、続きを作ってみる

同じ書き出しから、学習の前と後で、続きを作って比べます。第16回「小さな言語モデルを Colab で動かす」の `complete` と同じ形の関数を作ります（モデルを引数にして、どのモデルでも使えるようにします）。乱数は、毎回、同じ種で固定します。

```python
def complete(model, prompt, max_new_tokens=25, seed=0, **kw):
    """prompt の続きを作って、全体を1行の文字列で返す"""
    model.eval()
    ids = tokenizer(prompt, return_tensors="pt")
    torch.manual_seed(seed)                          # 乱数を固定して、同じ結果が出るようにする
    with torch.no_grad():
        out = model.generate(**ids, max_new_tokens=max_new_tokens,
                             pad_token_id=tokenizer.eos_token_id, **kw)
    text = tokenizer.decode(out[0], skip_special_tokens=True)
    return " ".join(text.split())                    # 改行や連続した空白を、空白1つにする

prompts = ["Weather report: Berlin is", "Weather report: Tokyo is", "The capital of France is"]
for p in prompts:
    print("【貪欲】", complete(base_model, p, do_sample=False))
    print("【乱数】", complete(base_model, p, do_sample=True))
```

`do_sample=False` は、確率が最大のトークンを選ぶ（貪欲な選び方）、`do_sample=True` は、確率に従って選ぶ指定です（第16回で扱いました。`top_k` を書いていないので、既定の `top_k=50` も効いています）。追加学習の前は、天気とは関係のない続きが出ます（実際の出力は、上のセルで見てください）。`Berlin` は、練習用にも検証用にも出ない都市で、`Tokyo` は、練習用にある都市です。

## PyTorch の学習ループで、追加学習する

第5回「PyTorch の基本」と第6回「PyTorch で分類」で書いた、学習ループと同じ形です。1歩ごとに、(1) 練習用の文から、バッチ（一度に使う文）を選ぶ、(2) 損失を求める、(3) `backward()` で勾配を求める、(4) 最適化の道具で、重みを動かす、を繰り返します。

決めるのは、次の3つです。

- **学習率**（`lr`）：1歩で、重みを動かす大きさ。追加学習では、事前学習で得た物を壊さないよう、小さく（`1e-5`〜`1e-4` くらいに）するのがふつうです
- **歩数**（`steps`）：重みを動かす回数。ここでは、数十〜百数十歩です
- **バッチの大きさ**（`batch_size`）：1歩で使う文の数。ここでは 8 文です

最適化の道具は、第7回「うまく学習させるコツ」で見た Adam の仲間の **AdamW**（重みの減衰を、Adam に合わせた形で加えた物）を使います。

関数の中の `copy.deepcopy(model)` は、モデルを、中身ごと丸ごとコピーする関数です。元の `base_model` を変えずに、コピーだけを学習するために使います。`torch.randperm(n)` は、`0` から `n-1` までを、ランダムな順に並べた番号を返します（先頭の `batch_size` 個を、その歩の文にします）。

```python
def finetune(model, train, steps, lr, batch_size=8, seed=0, every=5, only_last_block=False):
    """model のコピーを追加学習して、（学習した後のモデル, 記録）を返す。
    記録は every 歩ごとの（歩数, 練習用バッチの損失, 検証用の損失, ふつうの文の損失）のリスト"""
    m = copy.deepcopy(model)
    if only_last_block:                              # 一部だけ動かすとき（あとの節で使う）
        for p in m.parameters():
            p.requires_grad = False                  # いったん、全部を固定する
        for p in list(m.transformer.h[-1].parameters()) + list(m.transformer.ln_f.parameters()):
            p.requires_grad = True                   # 最後の層（ブロック）と、最後の正規化だけ動かす
    optimizer = torch.optim.AdamW([p for p in m.parameters() if p.requires_grad], lr=lr)
    torch.manual_seed(seed)                          # バッチの選び方を固定する
    history = []
    for step in range(1, steps + 1):
        m.train()
        idx = torch.randperm(len(train))[:batch_size]
        enc, labels = make_batch([train[i] for i in idx])
        loss = m(**enc, labels=labels).loss
        loss.backward()                              # 勾配を求める
        optimizer.step()                             # 重みを動かす
        optimizer.zero_grad()                        # 勾配を空にする
        if step % every == 0:
            history.append((step, loss.item(), loss_of(m, val_texts), loss_of(m, general_texts)))
    return m, history
```

`m.train()` は、学習のモードにする指定です（`distilgpt2` には、学習のときだけ働く Dropout が入っています。第7回「うまく学習させるコツ」で見ました）。損失を測る `loss_of` の中で `eval()` にしているので、歩ごとに `train()` に戻しています。

60 歩、学習率 `5e-5`、バッチ 8 文で、追加学習します。

```python
t0 = time.time()
tuned, hist = finetune(base_model, train_texts, steps=60, lr=5e-5)
print("かかった時間（秒）：", round(time.time() - t0, 1))
print("歩数  練習用バッチ  検証用  ふつうの文")
for step, tr, va, ge in hist[::2] + [hist[-1]]:
    print(f"{step:4d}  {tr:9.3f}  {va:8.3f}  {ge:8.3f}")
```

練習用バッチの損失は、5 歩で 2.6、60 歩で 0.5 ほどまで、検証用の損失は、学習前の 4.6 から、60 歩で 0.4 まで、急に下がります。最初の数十歩で、「`Weather report:` のあとの形」を覚えるからです（練習用バッチの損失は、歩ごとに違う8文で測り、Dropout も働いているので、少し上下します）。一方、天気と関係のない**ふつうの文の損失は、15 歩あたりまでは下がり（4.3 から 3.8）、そのあと上がって、60 歩では 4.8 になります**（学習前より高い値です）。はじめに下がる理由は、この回では確かめていません。1つの推測は、`loss_of` が、ふつうの文の終わりにも終わりの印を付けて測っているので、「`.` のあとに終わりの印を出す」ことを覚えた分が、ふつうの文にも効いた、というものです。そのあとの上がり方は、あとの節で見る「元の力を忘れる」兆しです。図にします。

```python
def plot_history(hist_list, names):
    """（歩数, 練習用, 検証用, ふつうの文）の記録を、2枚の図にする"""
    fig, axes = plt.subplots(1, 2, figsize=(11, 4))
    for h, name in zip(hist_list, names):
        steps_ = [r[0] for r in h]
        axes[0].plot(steps_, [r[2] for r in h], label=name)
        axes[1].plot(steps_, [r[3] for r in h], label=name)
    axes[0].set_title("検証用の損失")
    axes[1].set_title("ふつうの文の損失（元の力の目安）")
    for ax in axes:
        ax.set_xlabel("歩数")
        ax.set_ylabel("損失")
        ax.legend()
    plt.show()

plot_history([hist], ["学習率 5e-5"])
```

左の図は、検証用の損失で、急に下がって、30 歩を過ぎたあたりから、ほぼ平らになります。右の図は、ふつうの文の損失で、はじめにわずかに下がり、そのあと上がっていきます。

## 追加学習の後に、続きを作る

学習の前と同じ書き出し、同じ乱数の種で、続きを作ります。

```python
for p in prompts:
    print("【貪欲】", complete(tuned, p, do_sample=False))
    print("【乱数】", complete(tuned, p, do_sample=True))
```

書きぶりが、変わりました。どの書き出しにも、「`... today. Have a nice day.`」という形の続きが付き、終わりの印のおかげで、そこで文が終わります。`Berlin` は、学習に出ていない都市ですが、同じ形で天気を言います（どの天気を言うかは、練習用の文から、まねただけで、本当の天気とは関係ありません）。

困るところもあります。**天気と関係のない書き出し**「`The capital of France is`」にも、「`rainy today. Have a nice day.`」（貪欲な選び方のとき。乱数では `sunny`）と続けました。小さな文章の集まりに、合わせすぎたのです。損失の表で、ふつうの文の損失が上がっていたのは、これの兆しでした。

整理すると、追加学習の効果は、(1) 目的の書きぶりを、少ない歩数で身につける、(2) 元の力が、その分、薄れる、の両方です。何を優先するかで、歩数や学習率を決めます。

### やってみよう

書き出しを、`"Weather report: Cairo is"` や `"Weather report: Lagos is"`、`"Today in Lima, the weather is"` に変えて、`tuned` と `base_model` の続きを比べましょう。学習した形から外れた書き出し（3つ目）では、どうなるでしょうか。

## 学習しすぎると、どうなるか

学習率を `1e-4` にして、歩数を 100 に増やします。練習用は、24 文しかないので、同じ文を、何度も見ることになります。

```python
t0 = time.time()
over, hist_over = finetune(base_model, train_texts, steps=100, lr=1e-4)
print("かかった時間（秒）：", round(time.time() - t0, 1))
print("歩数  練習用バッチ  検証用  ふつうの文")
for step, tr, va, ge in hist_over[1::3]:
    print(f"{step:4d}  {tr:9.3f}  {va:8.3f}  {ge:8.3f}")
best = min(hist_over, key=lambda r: r[2])      # 検証用の損失が最小の記録
print("検証用の損失がいちばん小さい歩数：", best[0], "、その値：", round(best[2], 3))
```

検証用の損失は、30 歩で最小（0.387）になり、100 歩では 0.734 まで上がります。`min(..., key=lambda r: r[2])` の `lambda` は、名前を付けない小さな関数で、「記録 `r` の、3番目の値（検証用の損失）で比べる」という意味です。

```python
plot_history([hist, hist_over], ["60 歩・5e-5", "100 歩・1e-4"])
```

見るところは、2つです。

- 検証用の損失は、はじめは下がりますが、30 歩あたりで底を打って、**また上がります**（第7回「うまく学習させるコツ」の過学習と同じ形です）。練習用バッチの損失は、0.3 前後の低いままです。24 文の、「どの都市が、どの天気か」を、**覚えこんで**しまうからです。検証用の文は、練習用に無い組み合わせなので、覚えたことは、役に立ちません
- ふつうの文の損失は、60 歩の学習（4.8）より、もっと大きく上がり、100 歩で 6.0 になります。事前学習で身につけた力が、追加学習で上書きされて失われる現象を、**破滅的忘却**といいます。ここでの「破滅的」は大げさですが、自分の文章に合わせるほど、元の力が下がりやすいことは、実際の追加学習でも知られています

練習用の文の書き出しだけを渡して、どれだけ覚えたかを見ます。

```python
for city in ["Tokyo", "Cairo", "Quito"]:
    prompt = f"Weather report: {city} is"
    out = complete(over, prompt, do_sample=False)
    print(out, "| 練習用にある文：", out in train_texts)
```

`out in train_texts` は、作った文が、練習用の文のどれかと、**一字一句同じか**を調べます。`True` が並ぶときは、新しく書いているのではなく、練習用を言い直しているだけです。ただし、この回の文は、形が決まっていて、短いので、覚えなくても、同じ文になることがあります。覚えたかどうかは、練習用にない書き出し（`Berlin` など）での、検証用の損失や出方も、合わせて見ます。

学習しすぎを防ぐ方法は、第7回と同じです。検証用の損失を見て、底の近くで**早めに止める**こと、学習率を下げること、歩数を減らすことです。

## 全部ではなく、一部だけ動かす

ここまでは、約 8200 万個の重みを、全部動かしました。重みが何十億個もあるモデルでは、全部を動かす追加学習は、メモリーも時間も大きくなります。そこで、**重みの一部だけを動かす**やり方があります。第9回「学習済みモデルを使う」で、最後の層以外を固定した転移学習が、その一例です。

上の `finetune` に、`only_last_block=True` を付けると、Transformer のブロック（`distilgpt2` には6つあります）のうち最後の1つと、そのあとの正規化（数の大きさをそろえる層。重みは 1536 個だけ）を動かし、残りは `requires_grad = False` で固定します（第9回と同じ書き方です）。学習してから、動かした重みの数を数えます。

第9回と、まったく同じではありません。第9回では、いちばん最後の層（`fc`）を新しい物に取り替えて、それだけを学習しました。`distilgpt2` のいちばん最後の層（次のトークンの確率の表を作る層）は、いちばん最初の、トークンを数の並びにする表と、重みを共有しています。ここを動かすと入口も変わるので、この回では固定したまま、その手前の最後のブロックを動かします。「ほとんどを固定して、出口に近い所だけを学習する」という考え方が同じです。

```python
t0 = time.time()
part_model, hist_part = finetune(base_model, train_texts, steps=60, lr=5e-5, only_last_block=True)
print("かかった時間（秒）：", round(time.time() - t0, 1))

# 重みの数を数える（p.numel() は、その重みの表に入っている数の個数）
print("全部の重み：", sum(p.numel() for p in part_model.parameters()))
print("動かした重み：", sum(p.numel() for p in part_model.parameters() if p.requires_grad))   # requires_grad が True の物だけ
print("60 歩後の検証用の損失：全部を動かす", round(hist[-1][2], 3), "／ 最後のブロックだけ", round(hist_part[-1][2], 3))
print("60 歩後のふつうの文の損失：全部を動かす", round(hist[-1][3], 3), "／ 最後のブロックだけ", round(hist_part[-1][3], 3))
```

動かした重みは、全体の約 9% です（約 710 万個）。同じ歩数・学習率では、全部を動かす（0.378）より、検証用の損失の下がりが遅く（0.987）、そのかわり、ふつうの文の損失は、上がらず、学習前（4.34）より低い 3.87 のままです（全部を動かすと 4.84）。動かす重みが少ないほど、元の力が残りやすい、という傾向です（この回の1つの設定での結果なので、いつもそうとは限りません）。

大きなモデルの追加学習では、**LoRA**（ローラ、Low-Rank Adaptation）という方法がよく使われます。元の重みの表は固定して、そこに、**小さな2つの表の掛け算（低ランクの補正）を足し**、その小さな表だけを学習します。動かす重みは、全体の 1% 未満になることもあり、保存するのも、小さな補正だけで済みます。Hugging Face の `peft` というライブラリが、この方法を、手軽に使える形で提供しています（この回では使いません。名前を知っておけば十分です）。また、`transformers` の `Trainer` という道具は、この回で書いた学習ループを、まとめて引き受けてくれます。

## 指示に従うように調整する

第16回「小さな言語モデルを Colab で動かす」で使った `Qwen2.5-0.5B-Instruct` は、続きを書くだけの事前学習のあとで、**指示と、望ましい答えの組**で、この回と同じ「次のトークンを当てる」学習を、追加でしたモデルです（第15回の「指示に従う追加学習」）。この回のやり方の、大きな規模の例です。「質問されたら答える」という書きぶりに、追加学習で寄せています。公開された技術報告によると、Qwen2.5 の指示モデルは、そのあと、第15回で見た「人の好みでの調整」にあたる段階も経ています。

## 実例：メニューの言い回しに寄せる

別の形の文でも、同じ関数で追加学習できます。レストランのメニューの形の、短い文を作って、60 歩だけ学習します。

```python
items = ["Tomato soup", "Green salad", "Fried rice", "Apple pie", "Hot coffee", "Orange juice",
         "Beef stew", "Fish curry", "Cheese toast", "Vegetable pasta", "Chicken sandwich", "Rice ball"]
menu_texts = [f"Menu: {item} costs {price} dollars. Please enjoy your meal."
              for i, item in enumerate(items) for price in [3 + i % 6, 7 + i % 4]]
print(len(menu_texts), "文：", menu_texts[0])

menu_model, hist_menu = finetune(base_model, menu_texts, steps=60, lr=5e-5)
for p in ["Menu: Hot tea costs", "Menu: Pizza costs"]:
    print("【前】", complete(base_model, p, do_sample=False))
    print("【後】", complete(menu_model, p, do_sample=False))
```

学習の前は、`$10.00` のような、メニューの形ではない書き方が出ますが、あとは、「`... dollars. Please enjoy your meal.`」の形の文になります（値段の数字は、練習用の文のどれかをまねたもので、正しい値段ではありません）。**形は身につくが、中身の正しさは、保証されません**。この `menu_model` は、検証用の文を作っていないので、学習しすぎは確かめていません。実際に使うときは、検証用を必ず用意します。

## 注意：データの権利・個人情報・重みの配り方

追加学習は、手軽にできますが、使う前に、次のことを確かめます。

- **学習データの権利**：他人が書いた文章（本、記事、ネット上の文章、授業の資料）を、勝手に追加学習に使ってよいとは限りません。著作権や、サイトの利用規約を確かめます。この回で、文章を、その場で作ったのは、そのためです
- **個人情報**：名前、連絡先、メールやチャットの内容、成績などを学習に入れると、モデルが覚えこんで、続きを作るときに、そのまま出てくることがあります（この回の「覚えこむ」と同じ仕組みです）。一度、重みに入った情報を、あとから取り出して消すのは、難しいです
- **重みの配り方とライセンス**：追加学習したモデルは、元のモデルから作った物です。元のモデルのライセンスで、再配布や商用利用、元の表示がどう決まっているかを、確かめます（`distilgpt2` は、動作確認の時点で、モデルカードに Apache-2.0 と書かれていました。使う前に、そのときの表示を読み直しましょう）。学習データにも、独自の条件があることがあります。人に配る重みに、学習データの中身が含まれていないか（個人情報が出てこないか）も、確かめます
- 保存の仕方：学習した重みを、ファイルとして残すときは、`model.save_pretrained("フォルダ名")` と `tokenizer.save_pretrained("フォルダ名")` を使います（この回では、ファイルを作らないために、実行しません）。読み込むときは、`from_pretrained("フォルダ名")` にフォルダ名を渡します

## 例題

### 問1（コードを少し変える）

学習率を変えると、検証用の損失と、ふつうの文の損失は、どう変わるでしょうか。次のコードは、`lr` を 1つ決めて 30 歩学習し、最後の値を表示します。`lr` を `1e-5`、`5e-5`、`2e-4` に変えて動かして、数字を比べてください。どの学習率が、検証用の損失を下げながら、ふつうの文の損失を上げすぎないでしょうか。

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。学習率を大きくしたとき、追加学習で、元の力が失われやすくなる理由を、考える手がかりが欲しいです」

```python
lr = 5e-5    # ここを 1e-5、5e-5、2e-4 に変えて動かす

_, h = finetune(base_model, train_texts, steps=30, lr=lr)
print("検証用の損失：", round(h[-1][2], 3), "／ ふつうの文の損失：", round(h[-1][3], 3))
```

```python
# ここに書いてみよう
```

### 問2（コードを少し変える）

練習用の文の数を減らすと、どうなるでしょうか。次のコードは、練習用の文のうち、先頭の `n_train` 個だけで、60 歩学習し、検証用の損失がいちばん小さい歩数と、最後の値を表示します。`n_train` を `4`、`12`、`24` に変えて動かして、比べてください。文が少ないほど、どうなるでしょうか。

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。練習用のデータが少ないほど、モデルが練習用を覚えこみやすくなる理由を、考える手がかりが欲しいです」

```python
n_train = 24    # ここを 4、12、24 に変えて動かす

_, h = finetune(base_model, train_texts[:n_train], steps=60, lr=1e-4)
best = min(h, key=lambda r: r[2])
print("検証用の損失が最小の歩数：", best[0], "、その値：", round(best[2], 3), "／ 最後の値：", round(h[-1][2], 3))
```

```python
# ここに書いてみよう
```

### 問3（自分で書く）

「早めに止める」を、やってみましょう。本文の「学習しすぎると、どうなるか」で見た、学習率 `1e-4`、100 歩の記録 `hist_over` から、検証用の損失がいちばん小さい歩数を調べます。その歩数だけ、もう一度、学習率 `1e-4` で学習し直してください（`finetune` の `steps` に、その歩数を渡します）。できたモデルと、100 歩まで学習した `over` で、`"Weather report: Tokyo is"` と `"The capital of France is"` の続きを作って、どう違うかを見てください。

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。学習の記録から、検証用の損失がいちばん小さかった歩数を選び、その歩数で、同じ関数を呼び出して学習し直したいです」

```python
# ここに書いてみよう
```

## この回のポイント

- 追加学習は、事前学習で決まった重みを出発点に、自分の少ない文章で、同じ「次のトークンを当てる」学習を、小さな学習率で、数十〜数百歩だけ続けること。書きぶりが、少ない歩数で変わる。損失は、練習用と検証用に加えて、元の力の目安になる文でも測る
- 学習しすぎると、練習用を覚えこんで、検証用の損失が上がり、元の力（ふつうの文の損失）も落ちる（破滅的忘却）。検証用の損失を見て、早めに止める。一部だけ動かす方法（最後のブロックだけ、LoRA など）は、元の力が残りやすい傾向がある（いつもではない）
- 追加学習の前に、学習データの権利と個人情報を確かめ、学習した重みを配るときは、元のモデルのライセンスを確かめる。覚えさせた形は身につくが、中身の正しさは保証されない

## 解答

### 問1の解答

```python
for lr in [1e-5, 5e-5, 2e-4]:
    _, h = finetune(base_model, train_texts, steps=30, lr=lr)
    print(f"lr={lr}：検証用の損失 {h[-1][2]:.3f} ／ ふつうの文の損失 {h[-1][3]:.3f}")
```

`lr=1e-5` は、30 歩では、検証用の損失が 1.655 までしか下がりません（ふつうの文は 3.890 で、学習前の 4.339 より、少し下がっています）。`5e-5` は、検証用が 0.437、ふつうの文が 4.070 です。`2e-4` は、検証用が 0.374 と、いちばん小さくなりますが、ふつうの文の損失が 7.553 まで上がり、元の力を、大きく失っています。この設定では、`5e-5` が、いちばんつり合っています。学習率は、大きいほど、少ない歩数で目的の形を覚える反面、元の力を壊しやすい、というトレードオフです（数は、環境や版で少し変わります）。

### 問2の解答

```python
for n_train in [4, 12, 24]:
    _, h = finetune(base_model, train_texts[:n_train], steps=60, lr=1e-4)
    best = min(h, key=lambda r: r[2])
    print(f"n_train={n_train}：最小の歩数 {best[0]}、最小の値 {best[2]:.3f}、最後の値 {h[-1][2]:.3f}")
```

動作確認では、`n_train=4` が、最小の歩数 20・最小の値 0.788・最後の値 1.059、`n_train=12` が 15・0.467・0.906、`n_train=24` が 30・0.387・0.434 でした。練習用の文が少ないほど、最小の値が高くなります（検証用の文で、うまくいきにくい）。4 文と 12 文では、底を打ったあと、60 歩までに大きく上がります（0.788 から 1.059、0.467 から 0.906）。少ない文を何度も見るので、覚えこみやすいためと考えられます。24 文のときは、60 歩では、まだ、あまり上がりません（本文の 100 歩の学習では、上がっていました）。底の歩数（20、15、30）は、文の数の順には並んでいません。1つの乱数の種での結果なので、細かい差は気にしなくてかまいません。

### 問3の解答

```python
best_step = min(hist_over, key=lambda r: r[2])[0]     # 検証用の損失が最小の歩数
print("止める歩数：", best_step)

early, _ = finetune(base_model, train_texts, steps=best_step, lr=1e-4)
for p in ["Weather report: Tokyo is", "The capital of France is"]:
    print("【早めに止めた】", complete(early, p, do_sample=False))
    print("【100 歩】", complete(over, p, do_sample=False))
print("ふつうの文の損失：早めに止めた", round(loss_of(early, general_texts), 3),
      "／ 100 歩", round(loss_of(over, general_texts), 3))
```

動作確認では、止める歩数は 30 でした。30 歩で止めたモデルは、`Tokyo` に、練習用に無い `windy` を付けました（100 歩のモデルは、練習用の文と同じ `cloudy`）。形は身につけていて、練習用の文を、そのまま言い直しているわけではありません。ふつうの文の損失は、30 歩で止めたほうが 5.305、100 歩までが 6.026 で、早めに止めると、忘れ方は小さくなります。ただし、学習前の 4.339 よりは高く、`The capital of France is` にも、天気の続きを付けていて、**早めに止めても、忘れは、完全には防げません**。そこで、学習率を下げたり、一部だけ動かしたりします（本文の「全部ではなく、一部だけ動かす」）。

## 次の回

次の回：第18回「画像生成の仕組み」
