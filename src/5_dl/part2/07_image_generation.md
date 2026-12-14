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

# 教材5「ディープラーニングの基本と AI の使い方」第2部 第7回　画像を作る AI を使う

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part2/07_image_generation.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 言葉から画像を作るサービスと、公開されているモデルの違いを説明でき、プロンプト（頼む文）を、主題・様子・画風・構図に分けて組み立てられる
- 生成の設定（歩数、ガイダンスの強さ、乱数の種、画像の大きさ）が何を決めるかを言え、Colab の GPU で画像を作るコードの見本を読める。画像の一部を描き直す、画像から画像を作る、という使い方の名前と考え方が分かる
- 作った画像を CLIP で確かめる考え方（と、その限界）が分かる。著作権、肖像権、偽の画像、AI で作ったことの表示、学習データの偏り、利用規約とライセンスについて、気をつけることを言える

## 先に済ませておく回

- 教材1 第1部 第2回「分からないときは AI に聞く」
- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材5 第2部 第1回「Colab 組み込みの Gemini を使う」（個人情報の注意と、Colab の中か外かを調べる話を使います）
- 教材5 第2部 第6回「画像と言葉をつなぐ」（CLIP を、あとの節で使います）

画像を作るモデルは、無料の Colab では重いので、この回では、**画像を作るコードは実行せず、見本として読みます**（くわしくは、次の「この回の計算について」）。

この教材5の第2部は、第1部（ニューラルネットワークを自分で作る話）を飛ばしても読めます。画像を作る仕組み（**拡散モデル**。ノイズだけの状態から、ノイズを少しずつ取り除いて画像にする方法）は、第1部 第18回「画像生成の仕組み」で、小さな例を自分で動かして説明しています。この回では**仕組みは繰り返さず**、画像を作る AI を**使う側**として、頼み方、設定、確かめ方、気をつけることを見ます。仕組みの話が出たところには、その回を案内します。

## この回の計算について（先に読んでください）

画像を作る大きなモデル（Stable Diffusion の仲間など）は、重みのファイルだけで**数 GB** あり、**GPU**（画像のような大きな計算を速くこなす部品）が無いと、とても遅くなります。Colab では、メニューの「ランタイム」から GPU を選べます（画面の名前や場所は変わることがあります）。無料で使える GPU には、使える時間や量の制限があります。無料でよく割り当てられる GPU（T4 など）は、GPU のメモリーが 16GB ほどで、この回の見本のモデル（SDXL）は、数を半分の細かさ（`float16`）にすれば動くことが多い、と言われます。ただし、私は確かめていませんし、割り当てや設定によっては、メモリーが足りずに止まることもあります。

そこで、この回は次のように作ってあります。

- **実際に画像を作るコードは、実行しません**。「Colab の GPU で動かす見本」として、`text` と書いた枠（コードの形をした、実行されない見本）に入れてあります。自分で動かしたいときは、GPU を選んだ Colab で、その中身を新しいコードセルに貼って実行してください。私（作者）はこの見本を、**Colab で動かして確かめてはいません**。ライブラリやモデルの名前、引数は変わることがあるので、動かなかったら、エラーの文を読んで、ライブラリの説明や AI に聞いてください（教材1 第1部 第13回「エラーの読み方と直し方」）
- 見本の結果は、「こうなる**傾向がある**」と説明するだけで、画像は載せません。作った画像は、実行のたびに、モデルの版や環境でも変わります
- **このノートブックの実行されるセルは、軽いものだけ**です。プロンプトを文字で組み立てる、設定と計算量の関係を数で見る、図で考え方を見る、第6回「画像と言葉をつなぐ」の CLIP を、手元の見本の画像で動かす、という内容です。全部 CPU で、1分ほどで終わります

## 準備

日本語のグラフのために、次を実行します。

```python
!pip install matplotlib-fontja
```

```python
import sys
import numpy as np
import pandas as pd
import torch
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため
from PIL import Image
from skimage import data
from sklearn.datasets import load_sample_images
from transformers import CLIPModel, CLIPProcessor

torch.manual_seed(0)
pd.set_option("display.width", 200)

IN_COLAB = "google.colab" in sys.modules   # Colab の中なら True（第2部 第1回「Colab 組み込みの Gemini を使う」）
print("Colab の中か:", IN_COLAB)
```

CLIP のモデルは、第6回「画像と言葉をつなぐ」と同じ `openai/clip-vit-base-patch32`（約 605MB）を、あとの節で読み込みます。

## 言葉から画像を作る：サービスと公開モデル

言葉から画像を作る方法は、大きく2つあります。

1. **サービスとして使う**：ブラウザやアプリで、頼む文を入力すると、画像ができてくる（チャット型の AI に付いている機能や、画像専用のサービスなど）。重い計算は、サービスの側の計算機がやる
2. **公開されているモデルを、自分で動かす**：モデルの重みをダウンロードして、自分の環境（Colab の GPU など）で動かす。Stable Diffusion の系統や、そのほかの公開モデルがある

違いを、表にします。これは**よくある傾向**で、サービスやモデルごとに違います。

| 見る点 | サービス | 公開モデルを自分で動かす |
| --- | --- | --- |
| 使い方 | 文を入れるだけ。準備は少ない | GPU のある環境と、コードが要る |
| 費用 | 無料の枠や、月額、使った分の課金など。サービスごとに違う | モデルは無料のことが多いが、GPU の時間（Colab の制限、有料のプラン）がかかる |
| 設定 | 歩数などは、見えない、または一部だけ選べる | 歩数、ガイダンス、乱数の種などを、全部自分で決められる |
| 入れた文や画像 | サービスの会社に送られる。保存や、改善への利用のされ方は、規約で決まっている | 自分の環境の中で処理される（ただし Colab は Google のサービスなので、その規約に従う） |
| 使ってよい範囲 | サービスの利用規約で決まる（商用利用、画像の権利、表示の義務など） | モデルのライセンスで決まる（制限の付いたものもある） |
| 禁止されていること | サービス側が、止める仕組みを持っていることが多い | 自分の責任。自由な分、気をつけることも自分で決める |

「サービスのほうが安全」「公開モデルのほうが自由」と、簡単には言えません。どちらも、**規約やライセンスを自分で読んで確かめる**のが基本です（あとの節で、もう一度書きます）。入れた文が、どう扱われるかも、サービスごとに違います。第2部 第1回「Colab 組み込みの Gemini を使う」と同じで、**個人情報や他人の写真は、入力しない**のが原則です。

この回のコード見本は、公開モデルを、Colab で動かす形で書きます。サービスで使うときも、プロンプトの考え方は同じです。

## プロンプトの書き方

画像を作る AI に渡す、頼む文を**プロンプト**と呼びます。言語モデルへの頼み方（第2部 第2回「LLM で文章を整理する」）と同じで、**何をどう作ってほしいか**を、具体的に書くほど、狙いに近づきます。ただし、画像のモデルは、言語モデルのように「指示を理解して従う」というより、**言葉の並びから連想される画像**を作る傾向があります。長い指示文より、**見えるものを、短い言葉で並べる**ほうが向く場合が多いです（モデルによって違います）。

プロンプトは、次の4つに分けて考えると組み立てやすくなります。

- **主題**：何を描くか（「三毛猫」「古い灯台」）
- **様子**：何をしているか、どんな状況か（「窓辺で眠っている」「嵐の夜」）
- **画風**：写真か、水彩か、イラストか、どんな光か（「水彩画」「やわらかい朝の光」）
- **構図**：どう切り取るか（「真上から」「全身が入る」「背景は広く空けて」）

ほかに、**否定のプロンプト**（negative prompt）があります。「入れたくないもの」を別に書く欄で、多くの公開モデルで使えます（「ぼやけている」「文字」など）。この仕組みは、第1部 第18回「画像生成の仕組み」の「条件の強さを変える」で見た「ラベルなしの答え」のところに入ります。文から画像を作るモデルでは、「ラベルなし」にあたるのは空の文（モデルによっては、全部 0 の数）で、その代わりに否定のプロンプトを入れて、「否定のプロンプトの答え」から「プロンプトの答え」の向きへ強める、という形です（`diffusers` というライブラリの Stable Diffusion の仲間は、この形です。ほかのモデルやサービスでは違うこともあります）。そのため、ガイダンス（あとの節）を使わない設定では、否定のプロンプトは効きません。サービスによっては、否定のプロンプトの欄が無く、「〜は入れないで」と普通の文で頼む形のものもあります。

まず、4つの部品から、プロンプトを組み立てる関数を作ります。

```python
def build_prompt(subject, state="", style="", composition=""):
    # 主題・様子・画風・構図を、コンマでつないだ1つの文にする（空の部品は飛ばす）
    parts = [subject, state, style, composition]
    return ", ".join(p for p in parts if p)   # 空でない部品だけを、", " でつなぐ

simple = build_prompt("a cat")
detailed = build_prompt(
    subject="a calico cat",
    state="sleeping on a windowsill",
    style="watercolor painting, soft morning light",
    composition="close-up, shallow depth of field",
)
negative = "blurry, low quality, text, watermark"   # 否定のプロンプト（入れたくないもの）

print("簡単:", simple)
print("詳しい:", detailed)
print("否定:", negative)
```

`", ".join(...)` は、文字列を並べたもの（リストなど）を、間に `, ` をはさんで1つの文字列にします（文字列の扱いは、教材1 第2部 第1回「文字列の処理と正規表現」で詳しく扱います）。`(p for p in parts if p)` は、`parts` の中の空でない文字列だけを取り出す書き方（ジェネレータ式。リストの内包表記の `[` と `]` を外した形で、第2部 第2回「LLM で文章を整理する」でも使いました。内包表記は教材1 第1部 第7回「繰り返し」で習いました。ジェネレータをもっと知りたい人は教材1 第2部 第7回「イテレータとジェネレータ（for の裏側と内包表記）」）で、`if p` は、空の文字列（`""`）だと偽になることを使っています。

### 日本語と英語

公開モデルの多くは、英語の文と画像の組で学習されていて、**英語のプロンプトのほうが、狙いに近い画像になりやすい**傾向があります（モデルによります）。日本語に対応したモデルや、日本語を受け付けるサービスもあります。第6回「画像と言葉をつなぐ」で、CLIP が日本語を苦手とすることを見ました。Stable Diffusion の仲間のうち、言葉を読む部分に CLIP を使っているものでは、同じことが起こり得ます。使うモデルが、日本語に対応しているかは、説明を読んで確かめてください。迷ったら、**日本語で考えて、英語に直して**（AI に訳してもらうのも手です）、両方で試します。

### プロンプトには長さの上限がある

言葉を読む部分に CLIP の文のモデルを使うモデルでは、プロンプトの長さに**上限**があります（第6回「画像と言葉をつなぐ」で見たとおり、77 トークンまで。トークンは、単語や単語の一部くらいの区切りです）。上限を超えた分は、切られるのがふつうです。どのくらいの長さが、上限に近づくのかを、CLIP の文の区切り方（トークナイザ）で数えてみます。

```python
MODEL_NAME = "openai/clip-vit-base-patch32"
model = CLIPModel.from_pretrained(MODEL_NAME).eval()   # eval() は、使う状態にする呼び方
processor = CLIPProcessor.from_pretrained(MODEL_NAME)  # 画像の大きさをそろえたり、文を数に直したりする係

def count_tokens(text):
    # CLIP の文の区切り方で、何トークンになるか（文の始まりと終わりの印を含む）
    return len(processor.tokenizer(text)["input_ids"])

long_prompt = detailed + ", " + ", ".join(["highly detailed", "sharp focus", "intricate texture",
                                          "vivid colors", "beautiful lighting", "masterpiece"] * 4)
for name, text in [("簡単", simple), ("詳しい", detailed), ("詰め込みすぎ", long_prompt)]:
    print(f"{name}: {count_tokens(text)} トークン")
```

モデルを読み込むときに、`HF_TOKEN`（Hugging Face に登録した人の鍵）についての注意が赤い字で出ることがあります。鍵なしで動くので、気にしなくて構いません。この回では、API キーのような鍵は使いません。また、`詰め込みすぎ` の文で、「長さが 77 を超えている（96 > 77）」という注意が出ることがあります。これが、まさに上限を超えたという知らせです（ここでは数えているだけなので、エラーにはなりません）。

結果を見ます。`簡単` は 4 トークン、`詳しい` は 28 トークンで、上限の 77 には余裕があります。`詰め込みすぎ`（同じような飾りの言葉を何度も足した文）は 96 トークンで、上限を超えます。上限を超えた後ろの部分は、**読まれない**ことになります。大事な言葉を**前に**置く、同じ意味の言葉を重ねない、が基本です（新しい系統のモデルには、もっと長い文を読めるものもあります）。

### 「品質を上げる言葉」が効くかは、モデルしだい

ここまでの文は、作者が考えた例です。「品質を上げる呪文」のような言葉（`masterpiece` など）が効くかどうかは、**モデルによって違います**。効くという人もいますが、私は確かめていません。**自分のモデルで試して決める**のが基本です。

### やってみよう

`build_prompt("a cat", style="pencil sketch")` のように、部品の一部だけを入れると、空の部品が飛ばされて、どんな文になるかを確かめてみましょう。また、`long_prompt` を作る行の `* 4`（飾りの言葉を4回くり返す）を `* 2` に変えると、上限の 77 に収まるでしょうか。

## 生成の設定

公開モデルで画像を作るとき、プロンプトのほかに、次の設定を決めます。名前はライブラリによって違いますが、考え方は共通です。

- **歩数**（steps）：ノイズを取り除く繰り返しの回数（第1部 第18回「画像生成の仕組み」の `T` と同じ考え方）。多いほど、1枚にかかる時間が増える。ある程度から先は、画像があまり変わらなくなる傾向がある。モデルや、ノイズの取り除き方（**スケジューラ**）によって、向く歩数が違う（十数歩〜50歩くらいがよく使われる）
- **ガイダンスの強さ**（guidance scale）：プロンプトにどれだけ従うか（第1部 第18回「画像生成の仕組み」の「条件の強さを変える」）。大きいほど従うが、大きすぎると、画像が不自然になったり、似たような画像ばかりになったりする傾向がある。ソフトでは、5〜10 くらいの数がよく使われる
- **乱数の種**（seed）：出発点のノイズを決める数。**同じプロンプト、同じ設定、同じ種なら、（同じ環境では）ほぼ同じ画像**ができる。種を変えると、同じプロンプトでも、別の画像になる。気に入った画像の種を控えておけば、あとで、設定だけ変えて比べられる（環境や版が違うと、同じ種でも同じにならないことがある）
- **画像の大きさ**（幅と高さ）：大きいほど、細かく作れそうだが、時間もメモリーも大きく増える。モデルが学習した大きさから外れると、画像が崩れる傾向がある

### 種と、画像の大きさを、数で見る

種が「出発点のノイズ」を決める、ということを、小さな例で見ます。Stable Diffusion の系統（SD 1.x と SDXL）は、画像をそのまま作るのではなく、画像を縦横それぞれ 1/8 に縮めた空間（**潜在**の空間。第1部 第18回「画像生成の仕組み」の「文章から画像を作る仕組み」）で、チャンネル数 4 の数の並びとして作ります。出発点は、この空間のノイズです。

```python
def make_start_noise(seed, height, width):
    # 種から、出発点のノイズ（チャンネル 4、縦横は画像の 1/8）を作る
    rng = np.random.default_rng(seed)
    return rng.standard_normal((4, height // 8, width // 8))

a = make_start_noise(seed=42, height=512, width=512)
b = make_start_noise(seed=42, height=512, width=512)
c = make_start_noise(seed=43, height=512, width=512)
print("同じ種で同じノイズか:", np.array_equal(a, b))
print("種を変えると同じか:", np.array_equal(a, c))
print("ノイズの形:", a.shape)

rows = []
for size in [256, 512, 768, 1024]:
    latent_numbers = 4 * (size // 8) * (size // 8)   # 潜在の空間の数の個数
    pixel_numbers = 3 * size * size                  # 画像そのものの数の個数（RGB の3色）
    rows.append({"画像の大きさ": f"{size}x{size}", "潜在の数の個数": latent_numbers,
                 "画像の数の個数": pixel_numbers, "画像÷潜在": pixel_numbers / latent_numbers,
                 "512 を 1 とした比": latent_numbers / (4 * 64 * 64)})
print(pd.DataFrame(rows).round(2).to_string(index=False))
```

`np.random.default_rng(seed)` は、種を決めた乱数の作り手で、教材1 第1部 第10回「NumPy」でも使います。`standard_normal` は、平均 0、ばらつき 1 の正規分布の乱数を出します。`np.array_equal(a, b)` は、2つの数の並びが、全部同じかを `True` か `False` で返します。

結果を見ます。同じ種なら、ノイズは完全に同じ（`True`）で、種を変えると別のノイズ（`False`）です。512x512 の画像は、潜在の空間では `4 x 64 x 64 = 16384` 個の数で、画像そのものの 786432 個の 48 分の 1 です。縮めてあるので、重い計算が大きく軽くなっています。画像の大きさを 1024x1024 にすると、縦横が 2 倍なので、数の個数は **4 倍**です。実際の計算の重さは、画像のあらゆる場所が注意（第1部 第13回「Transformer の考え方」）でつながるため、数の個数より速く増える傾向があります。GPU のメモリーが足りなくなって、エラーで止まることもあります。なお、SD 1.x は 512x512 くらい、SDXL は 1024x1024 くらいの画像で学習されているので、SDXL では 1024x1024 がふつうの大きさです。

### ガイダンスの強さを、数で見る

第1部 第18回「画像生成の仕組み」で見た、ガイダンスの計算を、2 つの数だけの小さなベクトルで見ます。「ラベルなしの答え」を `uncond`、「プロンプトありの答え」を `cond` として、使う答えは、`uncond + g * (cond - uncond)` です（`g` がガイダンスの強さ。ライブラリの `guidance_scale` は、多くがこの形です。否定のプロンプトを使うときは、`uncond` が「否定のプロンプトの答え」に置き換わります）。第1部 第18回のコードの `guidance` は、`cond + guidance * (cond - uncond)` の形だったので、ここの `g` は、それに 1 を足した数にあたります（第18回の「条件の強さを変える」の最後の段落）。

```python
uncond = np.array([0.0, 0.0])   # プロンプトなしの答え（ここでは原点）
cond = np.array([1.0, 0.5])     # プロンプトありの答え

rows = []
for g in [0, 1, 3, 7.5, 15]:
    used = uncond + g * (cond - uncond)
    rows.append({"ガイダンス g": g, "使う答え": np.round(used, 2), "長さ": np.linalg.norm(used)})
print(pd.DataFrame(rows).round(2).to_string(index=False))
```

`np.linalg.norm` は、ベクトルの長さ（原点からの距離）を求める関数です。

結果を見ます。`g = 0` は、プロンプトを使わない答え（原点）、`g = 1` は、プロンプトありの答えそのものです。`g` を大きくすると、プロンプトありの向きへ**行き過ぎる**ようになり、`g = 15` では、長さが `16.77` と、`g = 1` の `1.12` の 15 倍です。「強く従う」と「やり過ぎで不自然になる」が、同じ仕組みの表と裏であることが、この数から想像できます（これは、2つの数だけの例で、画像で何が起こるかの証明ではありません）。

また、`g` が 1 より大きいとき（多くのライブラリでは、1 を超えたとき）は、**1歩ごとに、モデルを2回**（プロンプトありと、なし）動かします。ガイダンスを使うと、同じ歩数でも、計算がおよそ 2 倍になる傾向があるのは、このためです（ライブラリの作りによります）。

### Colab の GPU で動かす見本（実行しません）

次は、`diffusers`（Hugging Face が公開している、画像生成のライブラリ）で、上の設定を使って画像を作る見本です。**このノートブックでは実行しません**。Colab で GPU を選んで、新しいコードセルに貼って動かします。最初に、ライブラリを入れます（これも見本です）。

```text
!pip install -q diffusers transformers accelerate safetensors matplotlib-fontja
```

```text
import torch
from diffusers import AutoPipelineForText2Image

# モデルの名前（Hugging Face Hub の名前。例）。重みは数 GB ある。
# 名前や、使えるかどうかは変わることがあるので、モデルのページで、ライセンスと使い方を確かめる
MODEL_ID = "stabilityai/stable-diffusion-xl-base-1.0"

pipe = AutoPipelineForText2Image.from_pretrained(
    MODEL_ID,
    torch_dtype=torch.float16,   # 数を半分の細かさにして、メモリーと時間を減らす（GPU 用）
    variant="fp16",              # 半分の細かさで保存された重みをダウンロードする（ダウンロードが小さくなる）
).to("cuda")                     # GPU に載せる

prompt = "a calico cat, sleeping on a windowsill, watercolor painting, soft morning light, close-up"
negative_prompt = "blurry, low quality, text, watermark"

generator = torch.Generator("cuda").manual_seed(42)   # 乱数の種を決める
image = pipe(
    prompt=prompt,
    negative_prompt=negative_prompt,
    num_inference_steps=30,    # 歩数
    guidance_scale=7.0,        # ガイダンスの強さ
    height=1024, width=1024,   # 画像の大きさ（モデルが学習した大きさに近い値を選ぶ）
    generator=generator,
).images[0]
image   # Colab では、最後の行に書くと、画像が表示される
```

見本の読み方です。

- `AutoPipelineForText2Image.from_pretrained(...)`：モデルの重みをダウンロードして、「言葉から画像」を作る一式（**パイプライン**。言葉を数にする部分、ノイズを取り除く網、画像に戻す部分のまとまり）を作る。モデルの名前から、合う種類のパイプライン（ここでは SDXL 用の `StableDiffusionXLPipeline`）を選んでくれる。最初の1回は、ダウンロードに時間がかかる
- `torch.float16`：数を半分の細かさで持つ指定。GPU のメモリーを節約するために使う。`variant="fp16"` は、モデルのページに、もともと半分の細かさで保存された重みがあるときに、それを選ぶ指定
- `.to("cuda")`：パイプラインを GPU に載せる。Colab で GPU を選んでいないと、エラーになる。GPU のメモリーが足りずに止まるときは、`.to("cuda")` の代わりに、`from_pretrained(...)` の後で `pipe.enable_model_cpu_offload()` を呼ぶと、使う部品だけを GPU に載せるので、遅くはなるが、メモリーが少なくて済む
- `torch.Generator("cuda").manual_seed(42)`：乱数の種を決める。第1部 第5回「PyTorch の基本」の `torch.manual_seed` の、画像生成用の形
- `pipe(...)` の返り値の `.images` は、PIL の画像（第6回「画像と言葉をつなぐ」でも使った形式）のリスト

歩数、ガイダンス、種を変えて、結果を並べて比べるには、次のように、種を固定したまま、1つずつ設定を変えます（これも見本です）。

```text
import matplotlib.pyplot as plt
import matplotlib_fontja   # 図の題に日本語を使うため

def make(steps=30, guidance=7.0, seed=42):
    # 設定を1つずつ変えて、同じ種で作る
    generator = torch.Generator("cuda").manual_seed(seed)
    return pipe(prompt=prompt, negative_prompt=negative_prompt,
                num_inference_steps=steps, guidance_scale=guidance,
                height=1024, width=1024, generator=generator).images[0]

settings = [("歩数 10", dict(steps=10)), ("歩数 30", dict(steps=30)), ("歩数 50", dict(steps=50)),
            ("ガイダンス 2", dict(guidance=2.0)), ("ガイダンス 7", dict(guidance=7.0)),
            ("ガイダンス 15", dict(guidance=15.0))]
fig, axes = plt.subplots(2, 3, figsize=(12, 8))
for ax, (title, kwargs) in zip(axes.ravel(), settings):
    ax.imshow(make(**kwargs))
    ax.set_title(title)
    ax.axis("off")
plt.show()
```

`dict(steps=10)` は、`{"steps": 10}` と同じ辞書を作る書き方で、`make(**kwargs)` は、辞書の中身を、`make(steps=10)` のような名前付きの引数として渡す書き方です。`axes.ravel()` は、2行3列に並んだ図の枠を、1列に並べ直します。

実行すると（私は確かめていません）、次のような**傾向**が見られると期待されます。実際の画像は、モデルや版で変わります。

- **歩数**：10 歩だと、細かい所が粗かったり、ぼやけたりしがちで、30 歩と 50 歩の差は、小さいことが多い。歩数を増やしても、画像の「何を描くか」の大筋は、あまり変わらない
- **ガイダンス**：2 くらいだと、プロンプトの言葉が、ゆるく反映される。15 くらいだと、色が濃くなる、コントラストが強い、不自然な見え方になる、などが起こりがち
- **種**：種を変えると、猫の向きや、背景の細部が変わる。プロンプトが同じでも、画像は**毎回違う**

ここで、1枚の画像を見て「この設定が良い」と決めないでください。種が違えば、結果が変わるからです。**種を何通りか変えて、数枚ずつ比べて**から決める、のが基本です。

### やってみよう

上の `make_start_noise` で、画像の大きさを `768 x 768` にして、ノイズの形と、`512 x 512` に対する数の個数の比を確かめてみましょう。また、ガイダンスの `g` を `0.5` にすると、「使う答え」はどうなるでしょうか。1 を下回ると、何が起こりそうか考えてみましょう。

## 画像の一部を描き直す、画像から画像を作る

言葉だけから作るのではなく、**もとの画像**を使う作り方もあります。名前を覚えておくと、サービスや AI に頼みやすくなります。

- **画像から画像（image-to-image、img2img）**：もとの画像に、ノイズを**途中まで**足して、そこから、プロンプトに合うように、ノイズを取り除く。もとの画像の、大まかな形や色が残る。**変える強さ**（strength）で、どのくらいノイズを足すかを決める。強さが小さいと、もとの画像に近く、大きいと、もとの画像から離れる
- **画像の一部を描き直す（inpainting）**：画像と、描き直す場所を示す**マスク**（白い所が描き直す場所、黒い所は残す場所、という画像）を渡す。マスクの外は残し、中だけを、プロンプトに合うように描き直す。「背景の人を消す」「服の色を変える」のような使い方
- **画像の外へ広げる（outpainting）**：もとの画像の外側に、続きを描く

### 画像から画像：途中までノイズを足す

「途中までノイズを足す」様子を、第1部 第18回「画像生成の仕組み」と同じ、本物の画像にノイズを足していく計算で見ます。ノイズを足す式は、`x_t = sqrt(ab) * x0 + sqrt(1 - ab) * ノイズ` の形です（`ab` は、段階 `t` までの、残す割合の積。`x0` は、もとの画像）。ここでは、段階を 1000 にして、各段階で足すノイズの大きさ（`betas`）を、Stable Diffusion の仲間（SD 1.x や SDXL）が使う設定（0.00085 から 0.012 まで、平方根が一定に増える形）にします。ただし、本物の Stable Diffusion は、画像そのものではなく、縮めた潜在の空間でノイズを足します。ここでは、見て分かるように、画像そのものに足しています。

```python
cat = Image.fromarray(data.chelsea()).resize((240, 160))
x0 = np.asarray(cat) / 127.5 - 1   # 画素を -1〜1 の範囲に直す
T = 1000
betas = np.linspace(0.00085 ** 0.5, 0.012 ** 0.5, T) ** 2   # 各段階で足すノイズの大きさ
alpha_bar = np.cumprod(1 - betas)          # 段階 t までの、残す割合の積（cumprod は、掛け算を順に重ねる）

rng = np.random.default_rng(0)
noise = rng.standard_normal(x0.shape)

strengths = [0.0, 0.3, 0.5, 0.7, 0.9]
fig, axes = plt.subplots(1, len(strengths), figsize=(14, 3))
for ax, s in zip(axes, strengths):
    t = max(int(s * T) - 1, 0)   # strength を、段階の番号に直す
    ab = alpha_bar[t] if s > 0 else 1.0
    x_t = np.sqrt(ab) * x0 + np.sqrt(1 - ab) * noise
    ax.imshow(np.clip((x_t + 1) / 2, 0, 1))
    ax.set_title(f"strength {s}\nもとの絵の割合 {np.sqrt(ab):.2f}")
    ax.axis("off")
plt.tight_layout()
plt.show()
```

`** 0.5` は 0.5 乗（平方根）、`** 2` は 2 乗です。`np.clip(値, 0, 1)` は、0 より小さい値を 0 に、1 より大きい値を 1 にそろえます（図に描ける範囲に収めるため）。

結果を見ます。`strength` を 0.3 にしても、猫の目や顔の形は、まだ見えます（もとの絵の割合 `0.77`）。0.5 では、形がぼんやりして（`0.53`）、0.7 では、ほとんど見えなくなり（`0.29`）、0.9 では、ほぼノイズだけです（`0.12`）。実際の img2img では、ここから、プロンプトに合うようにノイズを取り除きます。ノイズが少ない（強さが小さい）出発点からは、もとの絵に近い画像が、ノイズが多い出発点からは、もとの絵から離れた画像が、できる傾向があります。

また、`strength` は、**実際に行う歩数**も決めます。多くのライブラリの img2img では、`歩数 x strength` の分だけ、取り除く繰り返しを行います（たとえば `diffusers` では、歩数 30、強さ 0.5 なら 15 回。指定した歩数の後半の 15 歩だけを行います。ほかのライブラリでは、作りが違うことがあります）。強さが小さいほど、短い時間で終わります。

Colab の GPU で動かす、img2img の見本です（実行しません）。

```text
from diffusers import AutoPipelineForImage2Image
from PIL import Image

# 先に作ったパイプラインの部品を使って、画像から画像のパイプラインを作る（重みを読み直さないので、メモリーが増えない）
img2img = AutoPipelineForImage2Image.from_pipe(pipe)

init_image = Image.open("my_photo.png").convert("RGB").resize((1024, 1024))   # もとの画像（自分で用意する）
result = img2img(
    prompt="the same scene as an oil painting",
    image=init_image,
    strength=0.5,             # 0.0 に近いほどもとの画像に近く、1.0 に近いほど離れる
    num_inference_steps=30,
    guidance_scale=7.0,
).images[0]
```

### 画像の一部を描き直す：マスクの考え方

inpainting では、**マスク**が大事です。マスクは、画像と同じ大きさの白黒の画像で、白い所（描き直す所）と黒い所（残す所）を示します。マスクを作って、描き直す所だけを、別の値に置き換える様子を、図で見ます（本物の描き直しは、ノイズからプロンプトに合う絵を作りますが、ここでは、考え方だけを見るために、描き直す所をただのノイズで置き換えます）。

```python
coffee_small = Image.fromarray(data.coffee()).resize((160, 108))
img = np.asarray(coffee_small).astype(float) / 255

mask = np.zeros(img.shape[:2])        # 全部 0（残す）で始める
mask[30:80, 50:120] = 1.0             # 縦 30〜80、横 50〜120 の四角を 1（描き直す）にする

rng = np.random.default_rng(1)
filled = img.copy()
filled[mask == 1] = rng.random(img[mask == 1].shape)   # 描き直す所だけを、ノイズで置き換える

fig, axes = plt.subplots(1, 3, figsize=(12, 3))
for ax, (title, im, cmap) in zip(axes, [("もとの画像", img, None), ("マスク（白 = 描き直す）", mask, "gray"),
                                        ("描き直す所だけノイズに", filled, None)]):
    ax.imshow(im, cmap=cmap)
    ax.set_title(title)
    ax.axis("off")
plt.tight_layout()
plt.show()
print("描き直す割合:", round(float(mask.mean()), 3))
```

`mask[30:80, 50:120] = 1.0` は、配列の縦と横の範囲を指定して、まとめて値を入れる書き方です（教材1 第1部 第10回「NumPy」のスライスと同じ形で、2次元に使います）。`img[mask == 1]` は、`mask` が 1 の所の画素だけを取り出します（条件で取り出す書き方）。

結果を見ます。真ん中の四角の所だけがノイズになり、そのまわりは、もとの画像のままです。描き直す割合は、画像全体の約 `0.20` です（`0.203`）。実際の inpainting では、マスクの外の画像を手がかりにしながら、マスクの中だけを、ノイズから取り除いていくので、境目が自然につながる（つながるように作られている）傾向があります。ただし、うまくつながらないことも、よくあります。

Colab で動かす、inpainting の見本です（実行しません）。inpainting 用には、マスクを読めるように学習し直したモデルが、ふつうのモデルと別に用意されていることが多いので、ここでは SDXL の inpainting 用のモデルを使います（2026年12月に、Hugging Face にあることを確かめました。名前やライセンスは、モデルのページで確かめてください）。上の `pipe` を GPU に載せたままだと、メモリーが足りなくなることがあるので、そのときは、ランタイムを再起動して、`import torch` と `from PIL import Image` から実行し直します。

```text
from diffusers import AutoPipelineForInpainting

# SDXL の inpainting 用のモデル（名前は変わることがあるので、モデルのページで確かめる）
inpaint = AutoPipelineForInpainting.from_pretrained(
    "diffusers/stable-diffusion-xl-1.0-inpainting-0.1", torch_dtype=torch.float16, variant="fp16").to("cuda")

image = Image.open("my_photo.png").convert("RGB").resize((1024, 1024))
mask = Image.open("my_mask.png").convert("L").resize((1024, 1024))   # 白い所を描き直す

result = inpaint(prompt="a red umbrella", image=image, mask_image=mask,
                 strength=0.85, num_inference_steps=30, guidance_scale=7.0).images[0]
```

`mask_image` にマスクを渡します。`convert("L")` は白黒の画像にする指定です。`strength` は img2img と同じで、マスクの中に、どのくらいノイズを足してから描き直すかを決めます（1.0 に近いほど、もとの絵が残りにくくなります）。

### やってみよう

画像から画像の図で、`strengths` を `[0.0, 0.2, 0.4, 0.6, 0.8]` に変えて、猫の形が、いつごろ見分けにくくなるかを確かめてみましょう。マスクの図では、`mask[30:80, 50:120]` の範囲を、画像の下半分全部に変えると、どうなるでしょうか。

## 作った画像を確かめる：CLIP で近さを測る

プロンプトどおりの画像ができたかを、**目で見て確かめる**のが基本です。たくさん作ったときに、まず、プロンプトに近そうな画像を**絞り込む**目安として、第6回「画像と言葉をつなぐ」の CLIP が使えます。プロンプトの文と、画像のベクトルの近さ（コサイン類似度）を測って、近い順に並べる、という使い方です。実際、画像生成の研究では、CLIP の近さが、プロンプトとの合い具合を測る目安の一つとして、よく使われます。

ここでは、作った画像の代わりに、手元の見本の画像（scikit-image と scikit-learn に入っている写真。猫、コーヒー、ロケット、寺、花、月、星空、レンガ）を使います。**これらは、AI が作った画像ではありません**。「候補の画像が何枚かあって、プロンプトに一番近いものを選ぶ」という流れを、軽い計算で見るための代用です。人が写った写真は使いません。

```python
temple, flower = load_sample_images().images   # scikit-learn の見本（寺と花）

def to_rgb(array):
    # 白黒（高さ x 幅）の写真を、カラー（高さ x 幅 x 3）の形にそろえる
    return np.stack([array, array, array], axis=-1) if array.ndim == 2 else array

candidates = {
    "猫": data.chelsea(), "コーヒー": data.coffee(), "ロケット": data.rocket(), "寺": temple,
    "花": flower, "月": to_rgb(data.moon()), "星空": data.hubble_deep_field(), "レンガ": to_rgb(data.brick()),
}
cand_names = list(candidates)

def normalize(vectors):
    # 各ベクトルの長さが 1 になるように割る（長さが 1 なら、内積がそのままコサイン類似度になる）
    return vectors / np.linalg.norm(vectors, axis=1, keepdims=True)

def to_tensor(output):
    # 版によって、返り値の形が違うので、そろえる（第6回と同じ）
    return output if isinstance(output, torch.Tensor) else output.pooler_output

def embed_images(image_list):
    pil_images = [Image.fromarray(image) for image in image_list]
    inputs = processor(images=pil_images, return_tensors="pt")
    with torch.no_grad():
        return normalize(to_tensor(model.get_image_features(**inputs)).numpy())

def embed_texts(text_list):
    inputs = processor(text=text_list, return_tensors="pt", padding=True, truncation=True)   # 長すぎる文は切る
    with torch.no_grad():
        return normalize(to_tensor(model.get_text_features(**inputs)).numpy())

cand_vectors = embed_images(list(candidates.values()))
print("候補の画像のベクトルの形:", cand_vectors.shape)
```

`embed_images` と `embed_texts` は、第6回「画像と言葉をつなぐ」の関数と同じ形です（`truncation=True` を付けて、長すぎる文は切るようにしました）。

次に、プロンプトを3つ用意して、候補の画像との近さを測ります。

```python
prompts = ["a photo of a cat", "a photo of a rocket launching", "a night sky full of stars"]
prompt_vectors = embed_texts(prompts)
scores = prompt_vectors @ cand_vectors.T   # 行がプロンプト、列が候補の画像

table = pd.DataFrame(scores, index=prompts, columns=cand_names)
print(table.round(3).to_string())
print()
for i, p in enumerate(prompts):
    order = np.argsort(-scores[i])
    print(f"{p!r}: 1位 {cand_names[order[0]]}（{scores[i, order[0]]:.3f}）、"
          f"2位 {cand_names[order[1]]}（{scores[i, order[1]]:.3f}）、差 {scores[i, order[0]] - scores[i, order[1]]:.3f}")
```

`@` は、行列の掛け算です。長さ 1 にそろえたベクトルどうしなので、全部の組のコサイン類似度が、まとめて求まります（第6回「画像と言葉をつなぐ」と同じ）。`enumerate(prompts)` は、番号と要素を組にして1つずつ出します。`{p!r}` は、文字列を、引用符を付けた形で表示する指定です。

結果を見ます。3つとも、狙った画像（猫、ロケット、星空）が 1 位になります。`a photo of a cat` は猫が `0.283` で、2 位の星空（`0.206`）との差が `0.077` あります。`a photo of a rocket launching` は、ロケット `0.260`、2 位の月との差が `0.064`、`a night sky full of stars` は、星空 `0.254`、2 位の月との差が `0.049` です。近さの数の絶対値は、第6回「画像と言葉をつなぐ」で見たとおり、正しい組でも `0.25`〜`0.3` くらいで、**同じプロンプトの中で、どの画像が大きいか**を比べるのが基本です。

実際に画像を作ったときは、同じプロンプトで、種を変えて何枚か作り、CLIP の近さが大きい順に並べて、**人が見る順番を決める**、という使い方ができます。ただし、CLIP の近さには限界があります。

- 近さが高くても、**画像が崩れている**（指の数がおかしい、顔がゆがんでいる）かどうかは、CLIP では分からない（第6回「画像と言葉をつなぐ」で見たとおり、数や細かい形は苦手）
- 否定（「猫がいない」）は、うまく読めない（第6回）。否定のプロンプトの効き目を、CLIP の近さで測ることはできない
- 近さが高いのは、「プロンプトの言葉と、画像の雰囲気が近い」ということで、**良い画像**、**狙いどおりの画像**であることではない
- CLIP を作るのに使った画像と文の偏りが、そのまま近さの測り方に入る（第6回）

ですから、CLIP の近さは、**目で確かめる前の、ざっくりした絞り込み**にとどめて、最後は人の目で確かめます。

### やってみよう

`prompts` を、日本語の `"猫の写真"`、`"ロケットの打ち上げ"`、`"星がいっぱいの夜空"` に変えて、1位の画像と、2位との差を見てみましょう。英語のときと比べて、どうなるでしょうか。`count_tokens("猫の写真")` と `count_tokens("a photo of a cat")` も比べてみてください（この節の前の「日本語と英語」を思い出してください）。

## 実例：プロンプトを練って、候補を CLIP で絞る

ここまでを組み合わせて、**手順だけ**を作ります。「同じ場面を、プロンプトを少しずつ変えた3つの文で頼み、候補の画像のうち、それぞれのプロンプトに一番近い画像と、その差を表にする」という流れです。実際には、候補の画像は、Colab の GPU で作った数十枚になりますが、ここでは、手元の見本の画像で、手順を確かめます。

```python
variants = {
    "短い": build_prompt("a rocket"),
    "様子まで": build_prompt("a rocket", "launching into the sky"),
    "画風まで": build_prompt("a rocket", "launching into the sky", "photo, blue sky"),
}

rows = []
variant_vectors = embed_texts(list(variants.values()))
variant_scores = variant_vectors @ cand_vectors.T
for i, (label, text) in enumerate(variants.items()):
    order = np.argsort(-variant_scores[i])
    rows.append({"プロンプト": label, "文": text, "トークン数": count_tokens(text),
                 "1位の画像": cand_names[order[0]], "近さ": variant_scores[i, order[0]],
                 "2位との差": variant_scores[i, order[0]] - variant_scores[i, order[1]]})
print(pd.DataFrame(rows).round(3).to_string(index=False))
```

結果を見ます。3つとも、ロケットの写真が 1 位になります。2 位との差は、`短い` が `0.050`、`様子まで` が `0.069`、`画風まで` が `0.108` と、言葉を足すほど開いています（候補が8枚だけの小さな例なので、いつもそうなるとは言えません）。ここでの「短い」「様子まで」「画風まで」は、**候補を絞るための文**です。実際の画像生成では、プロンプトを変えると、**作られる画像そのもの**が変わるので、近さの数の変化は、別の意味を持ちます。この表は、手順の見本としてだけ見てください。

実際に作るときの流れは、次のとおりです。

1. 主題・様子・画風・構図で、プロンプトを組み立てる
2. 種を変えて、同じ設定で何枚か作る（歩数とガイダンスは、まず初期値のまま）
3. CLIP の近さで並べて、上位を人が見る
4. 気に入らなければ、プロンプトを直す、否定のプロンプトを足す、ガイダンスや歩数を少し変える（1つずつ）
5. 使う画像を決めたら、**そのプロンプトと設定、種、モデルの名前を、記録しておく**。あとで、同じものを作り直したり、説明したりするときに要る

### やってみよう

`variants` に、4つ目として、`"構図まで"`（`build_prompt` の `composition` に `"close-up"` を足した文）を足して、表を作り直してみましょう。

## 注意：著作権、肖像権、偽の画像、表示、偏り、規約

画像を作る AI は、手軽で、面白く、役に立ちます。同時に、**人や社会に影響する**ことがあります。以下は、**言い過ぎないよう**にまとめたもので、法律の解釈は、国や時期で変わります。実際の判断が要るときは、大学の窓口や、最新の公的な資料で確かめてください。

### 著作権

- **学習に使われた画像**：学習データには、著作権のある画像が含まれていることがあります。そのことへの考え方は、国や、裁判の結果で、まだ変わっています。モデルを使ったからといって、学習データの画像を、自由に使えるようになるわけではありません
- **作った画像が、既存の作品に似てしまう**ことがあります。日本では、一般に、作った画像が既存の作品に**似ている**（類似性）うえに、既存の作品に**基づいて作られた**（依拠性）と言える場合に、著作権の侵害になり得る、と説明されています。AI が作ったからといって、免れることにはなりません
- 依拠性については、使った人がその作品を知らなくても、AI の学習データにその作品が入っていれば、依拠性があると推認され得る、という考え方が、文化庁の資料（「AI と著作権に関する考え方について」、2024年）で示されています
- 画風（タッチや作風）そのものは、一般に著作権では守られないとされます。それでも、「**特定の作家や作品の名前を入れて、そっくりに作る**」使い方は、特定の作品に似た画像ができやすく、作家とのトラブルにもなりやすいので、避けてください。キャラクターのそっくりな絵は、特に問題になりやすいです
- **作った画像に、著作権が生じるか**、誰が権利を持つか、も、国や、人がどれだけ関わったかで、考え方が違います。そのため、**画像の使い方は、サービスの規約と、課題や仕事の決まり**に従います（授業のレポートなどでは、使ってよいかを、先生の決まりで確かめる）

### 肖像権、実在の人

- 実在の人の**顔や姿**を、本人の許可なく、画像に作ることは、肖像権や、有名人の名前や顔が持つ経済的な価値（パブリシティ権）に関わります。**実在の人（有名人も、身近な人も）の画像を作る、似せて作る**ことは、避けてください
- 他人の写真を、img2img や inpainting に入れるときも、同じです。**自分の写真でも、人の顔が写った写真は、サービスの会社に送られる**ことを考えて入れます（第2部 第1回「Colab 組み込みの Gemini を使う」、第6回「画像と言葉をつなぐ」）

### 偽の画像（ディープフェイク）

画像を作る AI は、**本物の写真に見える偽の画像**を作れます。偽の画像で、人をだます、評判を傷つける、本人が望まない姿の画像を作るなどは、**被害が大きい**使い方で、法律に触れることもあります。**本物らしく見えるから、本当だと信じる**ことも、反対に、**本物の写真を、AI が作ったと決めつける**ことも、どちらも危険です。ニュースや SNS の画像は、**出どころ**（誰が、いつ、どこで出したか）を確かめます。

### AI で作ったことを示す

- 作った画像を、レポート、資料、SNS などに使うときは、**AI で作ったことを書く**のが望ましいとされることが多いです（使ったサービスやモデルの名前、日付、頼んだ文）。授業や、提出先に決まりがあれば、その決まりに従います
- サービスによっては、作った画像に、見えない**透かし**や、作った記録（来歴の情報）を入れることがあります。ただし、画像を加工したり、サービスを経由したりすると、消えることがあり、付いていないことが、本物の証拠にもなりません。**透かしに頼らず、自分で書く**のが確実です

### 学習データの偏り

学習データの偏りは、作られる画像にも出ます。**職業や役割を頼むと、特定の性別や人種、年齢の人ばかりが作られる**、**国や文化の描かれ方が、決まりきったものになる**、といった傾向が、研究や報道で指摘されています。どのくらい出るかは、モデルやプロンプトで違います。使う側の対策として、次のことができます。

- 人を作る必要があるときは、**どういう人かを、プロンプトで具体的に書く**（それでも、思ったとおりにならないことがある）
- 作った画像を並べて見て、**偏っていないか**を確かめる
- 偏りのある画像が出たら、そのまま使わない

人の属性（性別、人種、年齢など）を、見た目から AI に決めさせるような使い方は、第6回「画像と言葉をつなぐ」で書いたとおり、避けてください。

### 利用規約とライセンスを確かめる

- **サービス**：利用規約に、商用で使ってよいか、作った画像の権利は誰のものか、入れた文や画像を、サービスが学習に使うか、使ってはいけない題材は何か、が書かれています（サービスや、プランで違います。変わることもあります）。使う前に、自分で読んでください
- **公開モデル**：モデルのページ（Hugging Face のモデルカードなど）に、ライセンスと、使ってはいけない使い方が書かれています。商用利用に制限があるもの、使い方を制限するもの、収入の規模で条件が変わるもの、などがあります。名前が似たモデルでも、版でライセンスが違うことがあります。たとえば、この回の見本の `stabilityai/stable-diffusion-xl-base-1.0` は、CreativeML Open RAIL++-M というライセンスで、商用でも使えますが、使ってはいけない使い方（法律に反する使い方、人を傷つける使い方、偽の情報を広める使い方など）が並んでいて、作った画像の使い方も、その制限に反してはいけないとされています（モデルのページで、全文を確かめてください）
- **学習した画像のライセンス**と、**モデルのライセンス**は、別の話です（第6回「画像と言葉をつなぐ」）

## 例題

例題は3問です。前半は、本文のコードを少し変えます。後半は、自分で書きます。実際に画像を作る問題はありません（作るコードは、Colab の GPU で動かす見本として、本文にあります）。

### 問1

本文の `build_prompt` を使って、プロンプトを**3つ**作ります。次のコードは、主題を `"a lighthouse"` にした1つ目です。主題は変えずに、様子・画風・構図を変えて、あと2つ作り、3つとも `count_tokens` でトークン数を数えて、表にしてください。そのうえで、一番短いものと一番長いものの差を、確かめてください。

```python
p1 = build_prompt("a lighthouse", "standing on a cliff at sunset", "oil painting", "wide shot")
print(p1, "->", count_tokens(p1), "トークン")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。3つの文のトークン数を、1つの表（pandas の DataFrame）にまとめるには、どんなデータの形から作ればよいですか。」

### 問2

次のコードの `best_candidate` は、プロンプトを渡すと、候補の画像（猫、コーヒー、ロケット、寺、花、月、星空、レンガ）のうち、近さが最も大きい画像の名前を返す関数です（下では `"a photo of a cat"` で試しています）。

```python
def best_candidate(prompt_text):
    vector = embed_texts([prompt_text])[0]
    scores = cand_vectors @ vector
    return cand_names[int(scores.argmax())]

print(best_candidate("a photo of a cat"))
```

この関数を、**1位の名前、1位の近さ、2位の名前、2位との差**を、辞書にして返す関数 `top_two(prompt_text)` に変えてください。そして、自分で考えた、**うまくいきそうなプロンプト2つと、うまくいかなそうなプロンプト（曖昧な言葉）2つ**を渡して、2位との差を表にしてください。うまくいかなそうなプロンプトで、2位との差は、小さくなりましたか。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。NumPy の配列を、大きい順に並べたときの、元の番号を知るには、どの関数を使いますか。」

### 問3

画像を作るときの**設定の組み合わせ**を、表にして数える関数 `make_plan(seeds, guidances, steps_list)` を書いてください。種、ガイダンス、歩数のそれぞれのリストを渡すと、**全部の組み合わせを1行ずつ**にした表（列は `seed`、`guidance`、`steps`）を返します。さらに、表に、`model_runs`（その設定で、モデルを動かす回数）の列を足します。本文で見たとおり、ガイダンスが 1 より大きいとき、1歩ごとにモデルを 2 回動かすので、`model_runs` は、`steps x 2`（ガイダンスが 1 以下のときは `steps`）です。

`seeds = [1, 2, 3]`、`guidances = [1.0, 7.0]`、`steps_list = [20, 40]` で作って、**全部で何枚の画像を作ることになるか**と、`model_runs` の合計を出してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。複数のリストの、全部の組み合わせを作るには、Python のどの書き方（またはどの標準ライブラリの関数）がありますか。」

## この回のポイント

- 言葉から画像を作るには、サービスを使う方法と、公開モデルを自分で動かす方法がある。使い方、費用、設定の自由度、入れた文や画像の扱いが違い、どちらも規約やライセンスを自分で確かめる。プロンプトは、主題・様子・画風・構図に分け、大事な言葉を前に置く。歩数、ガイダンス、乱数の種、画像の大きさは、1つずつ変えて、種を変えて何枚か見て決める
- 画像の一部を描き直す（inpainting）、画像から画像（img2img）は、ノイズの足し方と、マスクで決まる。作った画像は、CLIP の近さで絞り込めるが、画像の崩れや否定は分からないので、最後は人の目で確かめる
- 著作権、肖像権、偽の画像、AI で作ったことの表示、学習データの偏り、利用規約とライセンスに気をつける。実在の人や、特定の作家・作品をまねて作らない。個人情報や他人の写真を入れない

## 解答

### 問1の解答

```python
p1 = build_prompt("a lighthouse", "standing on a cliff at sunset", "oil painting", "wide shot")
p2 = build_prompt("a lighthouse", "in a storm at night", "black and white photo", "low angle")
p3 = build_prompt("a lighthouse", "surrounded by flowers in spring", "flat illustration, pastel colors",
                  "view from above, lots of empty space around")

rows = [{"文": p, "トークン数": count_tokens(p)} for p in [p1, p2, p3]]
table = pd.DataFrame(rows)
print(table.to_string(index=False))
print("最大と最小の差:", table["トークン数"].max() - table["トークン数"].min())
```

辞書のリストから `pd.DataFrame` を作るのは、第6回「画像と言葉をつなぐ」でも使った形です。3つのトークン数は、それぞれ違います。部品を増やしたり、言葉を長くしたりすると、トークン数は増えます。3つとも、上限の 77 には届きません。

### 問2の解答

```python
def top_two(prompt_text):
    vector = embed_texts([prompt_text])[0]
    scores = cand_vectors @ vector
    order = np.argsort(-scores)   # 近い順の番号
    return {"プロンプト": prompt_text,
            "1位": cand_names[order[0]], "近さ": scores[order[0]],
            "2位": cand_names[order[1]], "2位との差": scores[order[0]] - scores[order[1]]}

tests = ["a photo of a flower", "a photo of a brick wall",     # うまくいきそう
         "something beautiful", "a place to relax"]           # 曖昧
print(pd.DataFrame([top_two(t) for t in tests]).round(3).to_string(index=False))
```

結果は、うまくいきそうな2つは、`a photo of a flower` が花（`0.301`、2 位との差 `0.098`）、`a photo of a brick wall` がレンガ（`0.249`、差 `0.032`）が 1 位です。曖昧な2つは、`something beautiful` が花（差 `0.012`）、`a place to relax` が寺（差 `0.012`）で、2 位との差が、どちらも `0.012` と小さくなります。ただし、`a photo of a brick wall` の差も `0.032` と小さいので、2 位との差だけでは、うまくいったかは決められません（第6回「画像と言葉をつなぐ」と同じく、目安にとどまります）。`np.argsort(-scores)` は、近い順に並べたときの、元の番号を返します。

### 問3の解答

```python
import itertools

def make_plan(seeds, guidances, steps_list):
    # 全部の組み合わせを1行ずつにして、モデルを動かす回数を足す
    rows = []
    for seed, guidance, steps in itertools.product(seeds, guidances, steps_list):
        runs = steps * 2 if guidance > 1 else steps   # ガイダンスが 1 を超えると、1歩に2回
        rows.append({"seed": seed, "guidance": guidance, "steps": steps, "model_runs": runs})
    return pd.DataFrame(rows)

plan = make_plan([1, 2, 3], [1.0, 7.0], [20, 40])
print(plan.to_string(index=False))
print("画像の枚数:", len(plan))
print("モデルを動かす回数の合計:", plan["model_runs"].sum())
```

`itertools.product` は、複数のリストの、全部の組み合わせを順に出します（標準ライブラリで、教材1 第1部 第9回「ライブラリを使う」の使い方と同じです）。3 x 2 x 2 で、画像は **12枚**、`model_runs` の合計は **540** 回です。ガイダンスを 1.0 にした 6 行は、`steps` の分だけ、7.0 の 6 行は、その 2 倍の回数になります。ガイダンスを使う設定が、計算を増やすことが、数で分かります。時間は、GPU やモデルで違うので、この回数は、**相対的な重さの目安**として使います。

次の回：第8回「通してやってみる」
