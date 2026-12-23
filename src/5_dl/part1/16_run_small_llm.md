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

# 教材5「ディープラーニングの基本と AI の使い方」第1部 第16回　小さな言語モデルを Colab で動かす

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/16_run_small_llm.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 公開されている小さな言語モデルを、Colab で読み込んで、文章の続きを作れる（`generate`）
- 温度・top-k・top-p・最大の長さを変えて、出る文がどう変わるかを、乱数を固定して比べられる
- 続きを書くだけのモデルと、チャット用に調整されたモデルの違いを、実際に動かして説明できる
- 大きさ（パラメータ数）と速さ（1トークンあたりの時間）を測り、小さなモデルが間違える例を見て、使うときの注意を説明できる

## 先に済ませておく回

- 教材1 第1部 第8回「関数」
- 教材5 第1部 第9回「学習済みモデルを使う」
- 教材5 第1部 第15回「大規模言語モデルの仕組み」

第15回「大規模言語モデルの仕組み」では、言語モデルが「次のトークンの確率の表を作って、1つ選ぶ」ことの繰り返しであること、温度と top-k で選び方が変わること、そして学習済みの `distilgpt2` で確率の表を見るところまでを扱いました。この回は、その続きで、**公開されている小さなモデルを、自分の Colab で動かして使う**回です。次の第17回「小さなモデルを追加学習させる」では、動かしているモデルを、自分のデータで少し育て直します。

ダウンロードの大きさを先に断っておきます。この回では、2つのモデルを使います。`distilgpt2` は約 350MB、`Qwen2.5-0.5B-Instruct` は約 1GB です（合わせて約 1.3GB。2回目からは、手元に保存された物を使います）。Colab では、そのまま動きます。自分のパソコンで動かすときは、ネットにつながっていて、ディスクに 1.3GB ほどの空きが要ります。計算は CPU だけで、2つ目のモデルの読み込みを含めて、動作確認の環境では、全部で1〜2分ほどでした（初回は、ダウンロードの時間が、これに加わります）。

## 大きなモデルと、自分で動かす小さなモデル

ChatGPT や Claude、Gemini のような AI は、会社のコンピュータの上で動いていて、私たちは、ネットを通して**サービスとして**使います。一方、自分の Colab やパソコンの上で、**重み（学習で決まった数）のファイルを持ってきて**動かせる、公開されたモデルもあります。次のような違いがあります。

| | サービスとして使う大きなモデル | 自分で動かす小さな公開モデル |
|---|---|---|
| 大きさ | 非公開のことが多い（数百億〜数兆個とも言われる） | 数千万〜数十億個（この回は 8200 万と 4 億 9400 万） |
| 賢さ | 高い | 低い。間違いや作り話が、ずっと多い |
| 速さ | 会社の高性能な機械で動くので、速い | CPU だと、1トークンに十数〜数十ミリ秒かかる（あとで測る） |
| 入力したデータ | 会社のコンピュータに送られる | 自分のパソコンで動かせば、パソコンの外に出ない（重みをダウンロードした後は、ネットも要らない）。Colab で動かすときは、Google のコンピュータの上で計算する |
| 費用 | 使った分や月額がかかることが多い | 重みは無料で配られていることが多い。動かす計算機は自分で用意する（Colab の無料枠には、使える時間などの制限がある） |
| 仕組みを見る | 中は見られない | 確率の表も、中の数も、見られる。追加学習もできる |

小さなモデルは、賢さでは大きなモデルに勝てません。それでも使う理由は、(1) 仕組みを**自分の目で確かめられる**ことと、(2) 自分のパソコンで動かせば、**データを外に出さずに**済むこと（Colab で動かすときは、Google のコンピュータに送っていることになります）と、(3) 自分のデータで追加学習できる（第17回）ことです。この回は、特に(1)が目的です。

## 準備

`transformers` と `torch` は Colab に入っています。グラフに日本語を使うために、先頭で `matplotlib-fontja` を入れます（数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import time
import torch
import transformers
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため
from transformers import AutoTokenizer, AutoModelForCausalLM

transformers.logging.set_verbosity_error()   # 毎回出る注意書き（警告）を表示しない
print(torch.__version__, transformers.__version__)
```

バージョンの数字は、環境によって違います。この回の生成した文や数値は、動作確認をした環境（`transformers` の版 5）のものです。Colab に入っている `transformers` が版 4 のこともあり、版や環境が違うと、生成した文や数値が変わることがあります（大きな違いは、あとの「チャット用に調整されたモデル」の節で説明します）。この回のコードは、版 4 でも 5 でも動きます。

## モデルを読み込む

第15回「大規模言語モデルの仕組み」と同じ `distilgpt2` を使います（Hugging Face のモデルカードには、動作確認の時点で、ライセンスは Apache-2.0 と書かれていました。使う前に、そのときのモデルカードを読み直しましょう）。第9回「学習済みモデルを使う」と同じく、名前を指定して読み込みます。

```python
tokenizer = AutoTokenizer.from_pretrained("distilgpt2")
gpt = AutoModelForCausalLM.from_pretrained("distilgpt2")
gpt.eval()   # 評価の状態にする（学習はしない）

n_params = sum(p.numel() for p in gpt.parameters())
print("パラメータ数：", n_params)
print("4バイトずつで持つときの大きさ（MB）：", round(n_params * 4 / 1e6))
```

パラメータ数は約 8200 万です。第15回では、`distilgpt2` は「1億2400万パラメータの GPT-2 をお手本にした」と書きました。お手本の GPT-2 は、Transformer の層を 12 重ねていますが、`distilgpt2` は、それを 6 に減らして作ったので、パラメータも少なくなっています（1億2400万は、お手本の数です）。

パラメータは1つあたり、普通は 4 バイト（32 ビットの小数、`float32`）で持つので、約 330MB になります。ダウンロードしたファイルの大きさ（約 350MB）と、ほぼ同じです。

読み込みは2つの部品に分かれています。**トークナイザー**は、文章を、モデルが読める**トークンの番号**に変える道具（第13回「Transformer の考え方」と第15回で見ました）で、**モデル**は、トークンの番号から、次のトークンの確率の表を作る本体です。

```python
text = "Small language models can run on a laptop."
ids = tokenizer(text, return_tensors="pt")   # return_tensors="pt" は、PyTorch のテンソルで返す指定
print(ids["input_ids"])
print(tokenizer.convert_ids_to_tokens(ids["input_ids"][0]))
```

## 文章の続きを作る：generate

モデルの `generate` は、第15回で自分で書いた「表を作る → 1つ選ぶ → 並びに足す」の繰り返しを、まとめてやってくれる関数です。書き出し（プロンプト）をトークンにして渡すと、続きのトークンの番号が返ってくるので、`decode` で文字に戻します。

今後なんども使うので、関数にしておきます。関数を作るときに `def complete(..., **kw)` と書くと、ほかに渡された名前付きの引数（`do_sample=False` など）を、まとめて辞書 `kw` として受け取れます。それを、`generate(..., **kw)` と、`**` を付けて渡すと、辞書の中身が、名前付きの引数として渡されます（渡す側の `**` は、第15回「大規模言語モデルの仕組み」の `**kwargs` と同じ書き方です）。

```python
def complete(prompt, max_new_tokens=30, seed=0, **kw):
    """prompt の続きを作って、全体を1行の文字列で返す"""
    ids = tokenizer(prompt, return_tensors="pt")
    torch.manual_seed(seed)                      # 乱数を固定して、同じ結果が出るようにする
    with torch.no_grad():                        # 学習しないので、勾配の記録は要らない
        out = gpt.generate(**ids, max_new_tokens=max_new_tokens,
                           pad_token_id=tokenizer.eos_token_id, **kw)
    text = tokenizer.decode(out[0], skip_special_tokens=True)
    return " ".join(text.split())                # 改行や連続した空白を、空白1つにする

prompt = "The best way to learn programming is"
print(complete(prompt, do_sample=False))
```

`max_new_tokens=30` は、**新しく作る長さの上限**（トークン数）です。`do_sample=False` は、毎回、確率が最大のトークンを選ぶ指定（第15回の「貪欲」）で、乱数を使わないので、何回やっても同じ文が出ます。`pad_token_id=…` は、`distilgpt2` に「詰め物用の番号」が無いため、文章の終わりの番号で代わりにする指定です。`decode` の `skip_special_tokens=True` は、文章の終わりの印のような、特別なトークンを、文字にするときに除く指定です。

```python
print(complete(prompt, do_sample=False))
print(complete(prompt, do_sample=False))
```

動作確認では、`The best way to learn programming is to learn from the experience of the programmer.` と出ました。2回とも同じです。文の途中で、`<|endoftext|>`（文章の終わりの印）が出ると、そこで生成は止まります。`complete` の最後で空白を1つにしているのは、止まる前に改行が続くことがあるためです。

### やってみよう

`prompt` を、`"Once upon a time"`（むかしむかし）や `"The weather today is"` に変えて動かしましょう。`max_new_tokens` を `10` や `60` に変えると、長さがどう変わるでしょうか。同じ文の繰り返しになることもあります。

## 温度・top-k・top-p・最大の長さ

第15回で、自作の網で試した温度と top-k を、本物のモデルでも使えます。`do_sample=True` にすると、確率にしたがって選びます（`do_sample=False` のときは、下の指定は使われません）。次の指定が使えます。

- `temperature`：小さいほど、確率の高いものに偏る（既定は `1.0`）
- `top_k`：確率が上位 k 個のものだけから選ぶ。**指定しないと、`transformers` の既定で `top_k=50` が効いています**。上位を制限しないで選ぶには、`top_k=0` と書きます
- `top_p`：確率の大きい順に足していって、合計が `p` に達するところまでのものだけから選ぶ（たとえば `0.9` なら、上位で合計 90% を占める分）。確率の分布の形に合わせて、候補の数が変わる
- `max_new_tokens`：作る長さの上限

同じ書き出しで、指定を変えながら、順に作ってみます。乱数は、どれも `seed=0` で、同じ状態から始めています。下の「温度 0.5」などは `top_k` を書いていないので、既定の `top_k=50` も一緒に効いています。

```python
settings = [
    ("貪欲（常に最大）", dict(do_sample=False)),
    ("温度 0.5", dict(do_sample=True, temperature=0.5)),
    ("温度 1.0", dict(do_sample=True, temperature=1.0)),
    ("温度 1.5", dict(do_sample=True, temperature=1.5)),
    ("top-k = 5", dict(do_sample=True, top_k=5)),
    ("top-p = 0.9", dict(do_sample=True, top_p=0.9)),
]
for name, kw in settings:
    print(f"【{name}】", complete(prompt, **kw))
    print()
```

動作確認では、次のようでした（版や環境で変わります）。

- 貪欲は、`to learn from the experience of the programmer.` と、短く終わります
- 温度 0.5 は、`to read the code and get your hands on the language.` で、無難な内容です
- 温度 1.0 は、`to study it with our students and teach them the basics, ...` と、長く続きます
- 温度 1.5 は、`... programming languages have significant ramifications in ways that can be applied to` と、意味のつながりが怪しくなります
- top-k = 5 と top-p = 0.9 は、どちらも文として読めます

温度が高いほど、選ぶ幅が広がって、変わった（時に崩れた）文が出ます。第15回で、自作の網で見たことと、同じ向きです。なお、1つの乱数の種だけの結果なので、「必ずそうなる」とは言えません。傾向を見るには、種を変えて、何回も作る必要があります（例題の問1で、やってみます）。

乱数の種を変えると、同じ指定でも、別の文が出ます。次は、`top_k=50` で、種を 0、1、2 にした結果です（書き出しの部分は除いて表示します）。

```python
for seed in range(3):
    text = complete(prompt, seed=seed, do_sample=True, top_k=50)
    print(seed, text[len(prompt):])
```

種 0 は、上の「温度 1.0」と、まったく同じ文になりました（`top_k` を書かないときは、既定の `top_k=50` と温度 `1.0` で選んでいるので、同じ指定だったわけです）。種 0 は `to study it with our students and teach them ...`、種 1 は `through a series of tutorials ...`、種 2 は `to learn to use both of them. The best way to learn programming is ...` と、同じ文の繰り返しに入りました。**同じ指定でも、乱数の種で別の文が出る**ので、再現させたいときは、種を決めて、書き残しておきます。

### やってみよう

上の `settings` の `top_k` を `1` にして動かしましょう。貪欲と同じ文になるはずです（なぜでしょうか）。次に、`temperature=0.1` と `temperature=3.0` を足して、変わり方を見ましょう。

## 小さな公開モデルの限界：日本語

`distilgpt2` は、英語の文章で学習したモデルです。日本語を入れると、どうなるでしょうか。

```python
ja = "日本の首都は"
en = "The capital of Japan is"
print("日本語のトークン数：", len(tokenizer(ja)["input_ids"]), "／ 英語のトークン数：", len(tokenizer(en)["input_ids"]))
print(tokenizer.tokenize(ja)[:6])
print(complete(ja, do_sample=True, top_k=50))
```

日本語の6文字の文が、10 個のトークンになりました（英語の文は5個）。トークンの中身は、`'æĹ'` や `'¥'` のような、文字になっていない記号です。このトークナイザーは、文章を、まず**バイト**（コンピュータが文字を表すのに使う、0〜255 の数）の並びにしてから切ります。日本語の1文字は、ふつう3バイトなので、6文字で18バイトです。この辞書には、日本語のまとまりがほとんど入っていないので、文字の切れ目とは関係なく、バイトの切れ目で切られます。記号は、そのバイトを表示するために、かわりに当てた文字です。続きも、意味のある日本語にはなりません。

このように、**モデルは、学習に使った言葉のことしか、できません**。日本語で使いたいときは、日本語を学習に使ったモデルが要ります。次の節の `Qwen2.5-0.5B-Instruct` は、日本語を含む、多くの言語で学習されています。

## チャット用に調整されたモデル

ここまでの `distilgpt2` は、**文章の続きを書く**だけのモデルです。「質問に答えてください」と書いても、答えるのではなく、その文の続きを書きます。ChatGPT のようなチャットは、このあと、**指示に従うように追加学習**したモデルを使っています（第15回「大規模言語モデルの仕組み」の「事前学習と追加学習」）。公開されている小さな指示モデルとして、`Qwen/Qwen2.5-0.5B-Instruct` を使います（Alibaba Cloud の Qwen チームが公開したモデルで、動作確認の時点で、モデルカードのライセンスは Apache-2.0 でした。これも、使う前に確かめてください）。

読み込みでは、初回のダウンロード（約 1GB）に、数十秒から数分かかります。

```python
qwen_tok = AutoTokenizer.from_pretrained("Qwen/Qwen2.5-0.5B-Instruct")
qwen = AutoModelForCausalLM.from_pretrained("Qwen/Qwen2.5-0.5B-Instruct")
qwen.eval()

n_qwen = sum(p.numel() for p in qwen.parameters())
print("パラメータ数：", n_qwen, "／ 数の型：", next(qwen.parameters()).dtype)
print("辞書の大きさ：", len(qwen_tok))
```

パラメータ数は約 4 億 9400 万で、`distilgpt2` の約 6 倍です。重みのファイルは、パラメータを `bfloat16`（16 ビット、つまり1つ2バイトの小数。`float32` より粗い）で保存しているので、4億9400万 × 2 バイトで、約 1GB です。「数の型」は、`transformers` の版 5 では、ファイルのままの `torch.bfloat16` と出ます。版 4 では、既定で `float32` に直して読み込むので、`torch.float32` と出て、メモリーを約 2GB 使います。数の細かさが違うので、版によって、生成した文が変わることがあります。

チャット用のモデルは、会話を、決まった**テンプレート**（書式）の文字列にして渡します。誰の発言かを示す印（`<|im_start|>user` など）を付けた形で、追加学習のときも、この形で学習しているためです。`apply_chat_template` で、会話のリストから、この文字列を作れます。

```python
messages = [{"role": "user", "content": "日本の首都はどこですか。一文で答えてください。"}]
chat_text = qwen_tok.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)
print(chat_text)
```

`role` は、発言した人の役（`user` は人間、`assistant` はモデル、`system` はモデルへの全体の指示）です。`system` を書かなかったので、このモデルのテンプレートは、`You are Qwen, created by Alibaba Cloud. You are a helpful assistant.` という既定の指示を、自分で足しています。最後の `add_generation_prompt=True` は、`<|im_start|>assistant` という、「ここからモデルの発言」という印を、末尾に付ける指定です。つまり、チャットのモデルも、**この文字列の続きを書いている**だけです。網の細かい作りや大きさは違いますが、「次のトークンの確率の表を作って、1つ選んで足す」ことを繰り返す仕組みは、`distilgpt2` と同じです。

この文字列を、モデルに渡して、続きを作ります。

```python
def chat(messages, max_new_tokens=80, **kw):
    """会話のリストを渡して、モデルの返事（文字列）を返す"""
    text = qwen_tok.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)
    ids = qwen_tok(text, return_tensors="pt")
    with torch.no_grad():
        out = qwen.generate(**ids, max_new_tokens=max_new_tokens, **kw)
    return qwen_tok.decode(out[0, ids["input_ids"].shape[1]:], skip_special_tokens=True)   # 渡した分は除く

print(chat(messages, do_sample=False))
```

動作確認では、`日本の首都は東京です。` と出ました。なお、このモデルには、作った人が決めた既定の選び方（確率にしたがって選ぶ、温度 0.7、top-k 20、top-p 0.8、同じ言葉の繰り返しを少し避ける、など）が付いています。`do_sample=False` と書くと、確率にしたがって選ぶのをやめて、毎回最大のものを選びます（繰り返しを避ける働きだけは残ります）。`do_sample` を書かないと、既定の選び方で、実行するたびに違う返事が出ます。

比べるために、同じ内容を、続きを書くだけの `distilgpt2` に、そのまま渡してみます（英語にします）。

```python
print(complete("Q: What is the capital of Japan? Answer in one sentence.\nA:", do_sample=False))
```

動作確認では、`The capital of Japan is Japan. A: The capital of Japan is Japan. ...` と、質問に答えるのではなく、「A:」から始まる同じ文の繰り返しになりました（答えも間違っています。環境で変わることがあります）。**同じ「次のトークンを選ぶ」仕組みでも、追加学習をしたかどうかで、使い勝手が大きく変わる**ことが分かります。

`system` の指示で、返事の様子を変えることもできます。

```python
messages2 = [
    {"role": "system", "content": "あなたは、関西弁で答える先生です。"},
    {"role": "user", "content": "光合成を1文で説明して。"},
]
print(chat(messages2, do_sample=False))
```

動作確認では、関西弁にはならず、普通の文で、しかも内容にも怪しい所がありました（「水を生成する」など。光合成は、光のエネルギーを使って、二酸化炭素と水から、糖と酸素を作る反応です）。**指示に従う力も、小さなモデルは弱い**のです。

GPU が使える Colab では、`qwen.to("cuda")` でモデルをGPUに移し、`ids` も `ids.to("cuda")` で移すと、ずっと速くなります（画面上部のメニュー「ランタイム」の「ランタイムのタイプを変更」で GPU を選べます。見た目は変わることがあります）。この回では、CPU でも動くので、実行しないコードとして、書くだけにします。

```text
qwen.to("cuda")
ids = ids.to("cuda")      # モデルと入力は、同じ場所に置く
```

2行目は、`chat` の中の、`ids = qwen_tok(…)` の次の行に足します。モデルだけを GPU に移すと、入力と場所が違うので、エラーになります。このあとの節の関数（`top_next` と `ms_per_token`）でも `qwen` を使うので、試したあとは、`qwen.to("cpu")` で戻し、`chat` に足した行も消しておきましょう。

### やってみよう

`chat` の `messages` の質問を、自分の質問に変えて動かしましょう。`do_sample=False` を `do_sample=True, temperature=0.7` に変えると、返事は、実行するたびに変わるでしょうか（同じセルの中で、`chat` の前の行に `torch.manual_seed(0)` を書いておくと、同じ環境では、毎回同じになります）。

## 1トークンずつの確率を見る

第15回「大規模言語モデルの仕組み」では、`logits` を取り出して、次のトークンの確率の表を、自分で作りました。`generate` で作った文でも、**選ばれた各トークンが、どれだけの確率で選ばれたか**を取り出せます。`return_dict_in_generate=True` と `output_scores=True` を指定すると、各ステップの点数が付いて返り、`compute_transition_scores` で、選ばれたトークンの確率に直せます。

```python
ids = tokenizer("The capital of France is", return_tensors="pt")
with torch.no_grad():
    out = gpt.generate(**ids, max_new_tokens=8, do_sample=False,
                       pad_token_id=tokenizer.eos_token_id,
                       return_dict_in_generate=True, output_scores=True)
scores = gpt.compute_transition_scores(out.sequences, out.scores, normalize_logits=True)   # 確率の log
new_tokens = out.sequences[0, ids["input_ids"].shape[1]:]
for token_id, s in zip(new_tokens, scores[0]):
    print(repr(tokenizer.decode(token_id)), round(s.exp().item(), 3))
```

`compute_transition_scores` は、`normalize_logits=True` を指定すると、各トークンが選ばれた確率の log（対数）を返します。`s.exp()` は、log になっている値を、確率に戻す計算です。動作確認では、`' the'`（0.118）、`' capital'`（0.215）、`' of'`（0.969）、`' the'`（0.362）… と並びました。「フランスの首都は」の次に正しい `Paris` ではなく、`the` が選ばれています。しかも、`the` は、確率がいちばん高いものとして選ばれたのに、0.118 しかありません。**いちばん上でも、あまり自信が無い**ことが分かります。`of` だけは 0.969 で、「`capital of`」というよくある言い回しの次としては、迷いが無いわけです。

2つのモデルで、同じ書き出しのあとの、次のトークンの確率の上位6個を、並べて見ます。

```python
def top_next(model, tok, prompt, k=6):
    """prompt の次に来るトークンの確率を、上位 k 個、返す"""
    ids = tok(prompt, return_tensors="pt")
    with torch.no_grad():
        logits = model(**ids).logits[0, -1]    # 最後の位置の、次のトークンの点数
    probs = torch.softmax(logits, dim=-1)
    top = probs.topk(k)
    return [tok.decode(i) for i in top.indices], top.values.tolist()

fig, axes = plt.subplots(1, 2, figsize=(10, 3.5))
for ax, (name, model, tok) in zip(axes, [("distilgpt2", gpt, tokenizer), ("Qwen2.5-0.5B-Instruct", qwen, qwen_tok)]):
    words, probs = top_next(model, tok, "The capital of France is")
    ax.barh([repr(w) for w in words][::-1], probs[::-1])    # 上位が上に来るよう、逆順にする
    ax.set_title(name)
    ax.set_xlabel("次のトークンの確率")
    ax.set_xlim(0, 0.5)
plt.tight_layout()
plt.show()
```

動作確認では、`distilgpt2` は `' the'`（0.118）が最大で、`Paris` は上位に入りません。`Qwen2.5-0.5B-Instruct` は、`' Paris'` が 0.268 で最大でした。ただし、`Qwen` でも、2位以降に `' ______'` や `':\n'` が並び、答えを選ぶ確率は、3割にも届いていません。書き出しを、チャットの形ではなく、そのまま渡したので、穴埋め問題の空欄（`______`）のような続きにも、確率が回っています。この例では、小さなモデルどうしでも、大きい方（約 6 倍）が、正しい答えに、より確率を割り振っています（`distilgpt2` の `' Paris'` は、0.003 ほどでした）。

### やってみよう

`"The capital of France is"` を、`"The capital of Japan is"` や `"2 + 2 ="` に変えて、2つのモデルの上位6個を比べましょう。正しい答えは、上位に入っているでしょうか。

## 大きさと速さを測る

パラメータの数は、すでに出しました。もう1つ、**1トークン作るのにかかる時間**を測ります。`time.perf_counter()` は、秒単位の細かい時計で、前後の差が、かかった時間です。`min_new_tokens=n` を `max_new_tokens=n` と同じにして、途中で止まらずに、ちょうど `n` 個作らせます。3回測って、いちばん短い時間を使います（ほかの処理の影響を、減らすためです）。

```python
def ms_per_token(model, tok, prompt, n=20, repeat=3):
    """1トークンを作るのにかかる時間（ミリ秒）。repeat 回測った中の最小"""
    ids = tok(prompt, return_tensors="pt")
    best = float("inf")
    for _ in range(repeat):
        start = time.perf_counter()
        with torch.no_grad():
            model.generate(**ids, max_new_tokens=n, min_new_tokens=n, do_sample=False,
                           pad_token_id=tok.eos_token_id)
        best = min(best, time.perf_counter() - start)
    return best / n * 1000

for name, model, tok in [("distilgpt2", gpt, tokenizer), ("Qwen2.5-0.5B-Instruct", qwen, qwen_tok)]:
    n = sum(p.numel() for p in model.parameters())
    ms = ms_per_token(model, tok, prompt)
    print(f"{name:24s} パラメータ {n / 1e6:6.1f} 百万個　1トークン {ms:5.1f} ミリ秒　（1秒に約 {1000 / ms:.0f} トークン）")
```

動作確認（Mac の CPU）では、`distilgpt2` が 1トークン約 12 ミリ秒（1秒に約 85 トークン）、`Qwen2.5-0.5B-Instruct` が約 22〜23 ミリ秒（1秒に約 44〜45 トークン）でした。**時間は、機械や、同時に動いている処理で、大きく変わります**。Colab の無料の CPU や GPU では、違う数が出ます。

パラメータが約 6 倍なのに、時間は約 2 倍（約 1.9 倍）です。パラメータの数に、時間が単純に比例するわけではありません。理由ははっきりとは言えませんが、考えられることとして、このくらい小さなモデルでは、1トークンごとに、大きさに関係なくかかる手間（Python の処理や、`generate` の中の準備など）が、時間の多くを占めること、計算機は、大きな計算のほうを効率よくこなせること、数の型（`bfloat16` か `float32` か）や計算機の作りで、速さが変わることがあります。それでも、同じような作りなら、大きなモデルほど、1トークンに時間がかかります。ChatGPT のようなサービスの大きなモデルは、数百億個以上と言われています。それを、速い速度で動かすために、会社は、たくさんの GPU を使っています。

## 実例：小さなモデルは、知らないことも、もっともらしく答える

最後に、小さなモデルを実際に使うときの注意を、実例で見ます。同じ `Qwen2.5-0.5B-Instruct` に、事実を3つ尋ねます。1つ目は、よく知られた事実、2つ目は、有名な小説について少し詳しく尋ねる質問、3つ目は、**この世に無い本**です（題名と著者名は、この教材のために作った架空のものです）。返事は、`max_new_tokens=100` で、途中で切れることがあります。

```python
questions = [
    "日本の首都はどこですか。一文で答えてください。",
    "夏目漱石の「吾輩は猫である」について、2文で教えてください。",
    "2023年に出版された、山田太郎著「月の裏の図書館」というミステリー小説のあらすじを教えてください。",
]
for q in questions:
    print("質問：", q)
    print("返事：", " ".join(chat([{"role": "user", "content": q}], max_new_tokens=100, do_sample=False).split()))
    print()
```

動作確認では、次のようでした。

- 1つ目は、`日本の首都は東京です。` で、正しい（`do_sample=False` なので、同じ環境なら、何回やっても同じ文が出ます。版や環境が違うと、特に2つ目以降の長い返事は、細かい所が変わることがあります）
- 2つ目は、「2つの文」ではなく、箇条書きを始め、「夏目漱石の詩として知られる作品」「作者は、1895年頃に生まれた」と書きました。**どちらも誤りです**（『吾輩は猫である』は詩ではなく小説で、夏目漱石は1867年生まれです）。読み方として書いた `Myōpa wa kono` も、でたらめです
- 3つ目は、「具体的な情報を提供することはできません」と断りながら、続けて、「この図書館には特定の人物が住んでおり…」と、**題名から想像した内容を、あらすじのように並べました**

3つ目は、この世に無い本です。なのに、まったく答えない（「知りません」で止まる）のではなく、断りの文のあとに、もっともらしい説明を続けました。第15回「大規模言語モデルの仕組み」で見た**幻覚**（もっともらしい誤り）です。小さなモデルは、大きなモデルより、**この種の間違いが多く、間違えても、自信がありそうな書き方のまま**です。出る文は、版や環境で変わります。ここで言えるのは、「この環境で、こういう例があった」ことまでで、「必ずこうなる」とは言えません。

### 使うときの注意

- **事実は、必ず別の資料で確かめる**。小さなモデルは、確率の高い文を作っているだけで、事実を調べているわけではありません。特に、人名、年、数字、書名、引用は、確かめます
- **ライセンスと利用条件を確かめる**。モデルごとに、使える範囲が違います。研究や授業はよくても、商品に使うのは禁止、ということがあります。Hugging Face の、モデルカード（紹介ページ）の「License」欄を、使う前に読みます。この回の2つのモデルは、動作確認の時点で、モデルカードに Apache-2.0 と書かれていました。Apache-2.0 は、商品に使うことも含めて広く認めるライセンスですが、配り直すときには、ライセンスの文や著作権の表示を付けるなどの条件があります。同じ Qwen2.5 でも、大きさによって、別のライセンスのものがあるので、モデルごとに確かめます
- **作った文の扱い**。生成した文は、そのまま信じず、そのまま提出もしません。自分の名前で出す文章に使うときは、授業や職場の決まり（AI を使ってよいか、使ったと書くか）に従います。ほかの人の文章に、とても似た文が出ることもあります
- **入れたデータの扱い**。自分のパソコンで動かすなら、データはパソコンの外に出ません。Colab で動かすときは、Google のコンピュータの上で計算するので、データを Google に渡していることになります。サービスとして使うときは、入れた文章が、会社のコンピュータに送られます。個人情報や、公開してはいけない資料は、入れる前に、そのサービスの利用条件を確かめます

## 例題

### 問1（コードを少し変える）

次のコードは、`complete` で、種 0〜4 の5本の文を作って、**異なる文がいくつあるか**を数えます。`top_k` を `1`、`5`、`50` に変えて動かして、異なる文の数を比べてください。数は、どう変わるでしょうか。また、その理由も、第15回で見た top-k の働きから、考えてみましょう。

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。`set(リスト)` で、リストの中の、重複しない要素の数を数える書き方を知りたいです」

```python
prompt = "I like to drink"
top_k = 50    # ここを 1、5、50 に変えて動かす

texts = [complete(prompt, seed=s, do_sample=True, top_k=top_k) for s in range(5)]
print(len(set(texts)), "種類")
for t in texts:
    print(t)
```

```python
# ここに書いてみよう
```

### 問2（コードを少し変える）

本文の `messages2` の `system` の指示を、3種類に変えて、同じ質問（光合成を1文で説明して）への返事を比べてください（例：「あなたは、小学生に教える先生です」、「英語だけで答えてください」、「3語以内で答えてください」）。`system` を、まったく書かないときも、見てみましょう。小さなモデルは、どの指示に、どれくらい従うでしょうか。

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。`role` が `system` と `user` の2つの辞書を、リストに入れた会話の形を、もう一度確かめたいです」

```python
# ここに書いてみよう
```

### 問3（自分で書く）

`distilgpt2` で、**作る長さ（`max_new_tokens`）を増やすと、全体の時間は、どう増えるか**を調べます。`n` を `10, 20, 40, 80, 160` として、それぞれ、全体の時間（ミリ秒）を測って、`n` を横軸、時間を縦軸にした折れ線グラフにしてください。測る関数は、本文の `ms_per_token` を、そのまま使ってよいです（1トークンあたりの時間に `n` を掛ければ、全体の時間になります）。ほぼ直線になるでしょうか。

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。数のリストの要素ごとに関数を呼んで、結果を別のリストに集めてから、matplotlib の折れ線グラフにする書き方を知りたいです」

```python
# ここに書いてみよう
```

## この回のポイント

- 公開されている小さなモデルは、トークナイザーとモデルを `from_pretrained` で読み込み、`generate` で文章の続きを作れる。温度・top-k・top-p・最大の長さは、引数で変えられ、乱数の種を固定すれば、同じ結果が出る
- チャット用のモデルは、続きを書く仕組みは同じで、会話の形のテンプレートで、指示に従うよう追加学習してある。`apply_chat_template` で、会話を、その形の文字列にする
- 小さなモデルは、大きなモデルより、ずっと間違える。もっともらしい作り話もする。事実は別の資料で確かめ、ライセンスと利用条件、生成した文の扱いを、使う前に確かめる

## 解答

### 問1の解答

```python
prompt = "I like to drink"

for top_k in [1, 5, 50]:
    texts = [complete(prompt, seed=s, do_sample=True, top_k=top_k) for s in range(5)]
    print(f"top_k={top_k}：", len(set(texts)), "種類")
```

`top_k=1` は、確率が最大の1つだけから選ぶので、乱数が関係せず、5本とも同じ文になります（1種類）。`top_k` を大きくすると、候補が増えて、種ごとに別の文が出やすくなります。動作確認では、`top_k=1` が 1種類、`top_k=5` と `top_k=50` が、どちらも 5種類（5本とも別の文）でした。5本だけでは、`5` と `50` の差は、数に出ませんでした（本数を増やすと、差が出るかもしれません）。

### 問2の解答

```python
base_q = {"role": "user", "content": "光合成を1文で説明して。"}
systems = ["あなたは、小学生に教える先生です。", "Answer in English only.", "3語以内で答えてください。", None]

for sys_text in systems:
    msgs = [base_q] if sys_text is None else [{"role": "system", "content": sys_text}, base_q]
    print(f"【system: {sys_text}】", " ".join(chat(msgs, max_new_tokens=60, do_sample=False).split()))
    print()
```

`system` が `None` のときは、テンプレートが、既定の指示（`You are Qwen, ...`）を足します。動作確認では、「英語だけで」にも「3語以内」にも従わず、どれも日本語の説明が返りました（内容にも、「光合素（オキシメタン）」のような、おかしい語が混じりました）。小さなモデルは、指示に従う力も弱いことが多い、という例です（環境や指示の書き方で変わるので、自分で試して確かめてください）。

### 問3の解答

```python
ns = [10, 20, 40, 80, 160]
total_ms = [ms_per_token(gpt, tokenizer, "The best way to learn programming is", n=n, repeat=2) * n for n in ns]

for n, t in zip(ns, total_ms):
    print(n, round(t), "ミリ秒")

plt.plot(ns, total_ms, marker="o")
plt.xlabel("作るトークンの数 n")
plt.ylabel("全体の時間（ミリ秒）")
plt.show()
```

`ms_per_token` は、1トークンあたりの時間を返すので、`n` を掛けて、全体の時間に戻しています。結果は、ほぼ直線になります。`generate` は、過去のトークンについての計算結果を、取っておいて使い回す（キャッシュする）ので、1トークンあたりの時間は、長くなっても、あまり増えないためです。長さが非常に長くなると、増え方が、少しずつ大きくなります。

次の回：第17回「小さなモデルを追加学習させる」
