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

# 教材5「ディープラーニングの基本と AI の使い方」第2部 第6回　画像と言葉をつなぐ

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part2/06_image_text.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 画像と文を同じ空間の数の並び（ベクトル）にして、似ている組が近くなる、という CLIP の考え方が分かる
- 公開されている小さなモデルで、画像と言葉の近さを表と図で見られる。候補の言葉を並べて一番近いものを選ぶ分類（ゼロショット分類）と、言葉で画像を探すことができる
- 候補の書き方で結果が変わること、答えが候補に無くても何かを選んでしまうこと、偏り・数・否定・文字が苦手なこと、ライセンスに気をつけて使える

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
- 教材5 第2部 第1回「Colab 組み込みの Gemini を使う」（個人情報の注意と、コードから呼ぶ AI は文字だけ、という話を使います）

この教材5の第2部は、第1部（ニューラルネットワークを自分で作る話）を飛ばしても読めます。この回では、ベクトルとコサイン類似度を、必要なだけこの回の中で説明します。第1部 第11回「文章をベクトルにする」で文だけの版を試していれば、その画像版です（読んでいなくても進められます）。この回も、中の仕組みには深入りせず、**使い方と、気をつけること**に絞ります。

## 画像と言葉を、同じ空間に置く

第2部のこれまでの回では、言葉（文章）を AI に渡して、言葉で答えてもらいました。この回は、**画像と言葉をつなぐ**話です。「猫の写真」という言葉と、猫が写った写真が、「同じ意味だ」とコンピュータに分かるようにするには、どうすればよいでしょうか。

考え方はこうです。

1. 画像を、数の並び（**ベクトル**）に直す、**画像のモデル**を用意する
2. 文を、同じ長さの数の並びに直す、**文のモデル**を用意する
3. 「猫の写真」と「猫という文」の組は、**ベクトルが近く**なるように、2つのモデルを一緒に学習する。関係のない組は、遠くなるようにする

こうして、画像も文も**同じ空間の点**になります。同じ空間にあるので、画像と文のあいだでも、「近さ」が測れます。この「似た組は近く、違う組は遠く」という学び方を、**対照学習**と呼びます（比べて学ぶ、という意味です）。

OpenAI という会社が2021年に発表した **CLIP**（クリップ）は、この方法を、インターネットから集めた大量の「画像と、それに付いた文」の組で学習したモデルです。学習のときは、たくさんの組を一度にまとめて入れて、「この画像に合う文は、まとめの中のどれか」と、逆向きの「この文に合う画像は、まとめの中のどれか」の両方を当てさせます。正しい組の近さは大きく、まとめの中のほかの組との近さは小さくなるように、モデルを直していきます。

この回では、CLIP の仲間で、小さくて公開されているモデル `openai/clip-vit-base-patch32` を使います。モデルは、**Hugging Face Hub**（いろいろな人や会社が、学習済みのモデルを公開しているサイト）からダウンロードします。重みのファイルは約 605MB です（2回目からは、手元に保存された物を使います）。**この教材では大きめ**です。Colab ではそのまま動きます。自分のパソコンで動かすときは、ネットにつながっていることと、空き容量（数 GB）を確かめてください（保存の仕組みで、同じ内容が別の形式で重ねて保存されることがあり、私の手元では約 1.1GB を使いました）。計算はすべて CPU で、モデルの読み込みを入れても、1分ほどで終わります。

## 準備

transformers（Hugging Face のモデルを使うライブラリ）と PyTorch は、Colab に最初から入っています。日本語のグラフのために、次を実行します。

```python
!pip install matplotlib-fontja
```

```python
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

MODEL_NAME = "openai/clip-vit-base-patch32"
model = CLIPModel.from_pretrained(MODEL_NAME).eval()   # eval() は、学習ではなく使う状態にする呼び方
processor = CLIPProcessor.from_pretrained(MODEL_NAME)  # 画像の大きさをそろえたり、文を数に直したりする係
print("読み込めました")
```

モデルを読み込むときに、`HF_TOKEN`（Hugging Face に登録した人の鍵）についての注意が赤い字で出ることがあります。鍵なしで動くので、気にしなくて構いません。この回では、API キーのような鍵は使いません。

`CLIPModel` が、画像のモデルと文のモデルの両方を持っています。`CLIPProcessor` は、前処理の係です。

## 画像を用意する

画像は、scikit-image（`skimage`）に入っている見本の写真と、scikit-learn に入っている見本の写真を使います（第1部 第10回「写真の中の物を見つける」でも使ったものです）。ネットから集める必要がなく、著作権の心配も小さい写真です。白黒の写真は、色の3つの層に同じ値を重ねて、カラーの形にそろえます。

```python
def to_rgb(array):
    # 白黒（高さ×幅）の写真を、カラー（高さ×幅×3）の形にそろえる
    if array.ndim == 2:
        return np.stack([array, array, array], axis=-1)
    return array

temple, flower = load_sample_images().images   # scikit-learn の見本（寺と花）

images = {
    "宇宙飛行士": data.astronaut(),
    "猫": data.chelsea(),
    "コーヒー": data.coffee(),
    "ロケット": data.rocket(),
    "寺": temple,
    "花": flower,
    "カメラを持つ人": to_rgb(data.camera()),
    "コイン": to_rgb(data.coins()),
    "文字": to_rgb(data.text()),
}
extra_images = {
    "月": to_rgb(data.moon()),
    "時計": to_rgb(data.clock()),
    "レンガ": to_rgb(data.brick()),
    "砂利": to_rgb(data.gravel()),
    "馬の影": to_rgb((data.horse() * 255).astype("uint8")),
    "星空": data.hubble_deep_field(),
}
all_images = {**images, **extra_images}   # 2つの辞書を1つにまとめる書き方

names = list(images)
print("最初の9枚:", names)
print("そのあとの6枚:", list(extra_images))

fig, axes = plt.subplots(3, 5, figsize=(14, 7))
for ax, (name, image) in zip(axes.ravel(), all_images.items()):
    ax.imshow(image)
    ax.set_title(name)
    ax.axis("off")
plt.tight_layout()
plt.show()
```

`{**a, **b}` は、辞書 `a` と `b` の中身を1つの辞書に並べる書き方です（辞書は 教材1 第1部 第5回「辞書と集合」）。`axes.ravel()` は、2次元に並んだ図の枠を、1列に並べ直す呼び方です。

宇宙飛行士の写真は、アメリカ航空宇宙局（NASA）が公開した、パブリックドメインの写真です（第1部 第10回「写真の中の物を見つける」）。人が写った写真を AI に渡すときの注意は、あとの節で書きます。

## 画像と文を、ベクトルにする

画像をベクトルにする関数と、文をベクトルにする関数を作ります。

```python
def to_tensor(output):
    # 版によって、返り値がそのままの数の並びだったり、「出力の入れ物」だったりするので、そろえる
    return output if isinstance(output, torch.Tensor) else output.pooler_output

def normalize(vectors):
    # 各ベクトルの長さが1になるように割る（長さが1なら、内積がそのままコサイン類似度になる）
    return vectors / np.linalg.norm(vectors, axis=1, keepdims=True)

def embed_images(image_list):
    # 画像のリストを、(枚数, 512) のベクトルにする
    pil_images = [Image.fromarray(image) for image in image_list]
    inputs = processor(images=pil_images, return_tensors="pt")
    with torch.no_grad():   # 学習ではないので、直すための計算の記録は取らない
        vectors = to_tensor(model.get_image_features(**inputs))
    return normalize(vectors.numpy())

def embed_texts(text_list):
    # 文のリストを、(文の数, 512) のベクトルにする
    inputs = processor(text=text_list, return_tensors="pt", padding=True)
    with torch.no_grad():
        vectors = to_tensor(model.get_text_features(**inputs))
    return normalize(vectors.numpy())

image_vectors = embed_images(list(all_images.values()))
print("画像のベクトルの形:", image_vectors.shape)

captions = [
    "a photo of a cat",
    "a photo of a cup of coffee",
    "a photo of an astronaut",
    "a photo of a rocket",
    "a photo of a flower",
    "a photo of a temple",
    "a photo of a dog",
]
text_vectors = embed_texts(captions)
print("文のベクトルの形:", text_vectors.shape)
print("猫の写真のベクトルの最初の5個:", np.round(image_vectors[names.index("猫")][:5], 3))
print("長さ:", np.round(np.linalg.norm(image_vectors, axis=1)[:3], 3))
```

画像15枚が `(15, 512)` で、文7つが `(7, 512)` です。画像も文も、**512個の数の並び**になりました。画像の縦横の長さが違っても、同じ長さのベクトルになります（`processor` が、画像の大きさを、モデルが決めた大きさにそろえます）。文の長さには上限があります（このモデルでは77トークンまで。トークンは、単語や単語の一部くらいの区切りです）。この `embed_texts` に長すぎる文を渡すと、エラーになります（`processor` に `truncation=True` を足すと、上限で切って、途中までを使うようになります）。短い文で使うのが基本です。

`torch.no_grad()` は、学習のための計算の記録を取らない、という指定で、モデルを使うだけのときに付けます（第1部 第5回「PyTorch の基本」で出てきます。読んでいなくても、「使うだけのときの決まり文句」と考えて構いません）。`isinstance(x, torch.Tensor)` は、`x` がその型（ここでは PyTorch の数の並び）かどうかを、`True` か `False` で返します。`**inputs` は、辞書の中身を、名前付きの引数にばらして渡す書き方です（第1部 第15回「大規模言語モデルの仕組み」の `**kwargs` と同じ書き方です。読んでいなくても、「そういう渡し方」と思えば進めます）。

ベクトルは、長さが1になるように割ってあります（`normalize`）。最後の行の「長さ」が `1.0` になっていることが、確かめになります。

## 近さを測る：コサイン類似度

2つのベクトルが近いかどうかは、**コサイン類似度**（ベクトルの向きがどれだけ揃っているか）で測ります。長さが1のベクトルでは、**内積**（対応する数を掛けて足した値）と同じです。値は -1 から 1 で、大きいほど近い向きです。

行列どうしの内積は、`@` でまとめて計算できます。画像が15枚、文が7つなら、15×7の表が一度にできます。

```python
similarity = image_vectors @ text_vectors.T   # 行が画像、列が文。.T は行と列を入れ替える
print("表の形:", similarity.shape)

short_captions = [c.replace("a photo of ", "") for c in captions]   # 表の見出し用に短くする
table = pd.DataFrame(similarity[:9], index=names, columns=short_captions)   # 最初の9枚だけ
print(table.round(3))
```

```python
fig, ax = plt.subplots(figsize=(8, 5.5))
shown = ax.imshow(similarity[:9], cmap="Blues")
ax.set_xticks(range(len(captions)), short_captions, rotation=30, ha="right")
ax.set_yticks(range(9), names)
for i in range(9):
    for j in range(len(captions)):
        color = "white" if similarity[i, j] > 0.25 else "black"   # 濃い色の枠では、白い字にして読みやすくする
        ax.text(j, i, f"{similarity[i, j]:.2f}", ha="center", va="center", fontsize=8, color=color)
fig.colorbar(shown, ax=ax, label="コサイン類似度")
ax.set_title("画像と文の近さ")
plt.tight_layout()
plt.show()
```

表の読み方です。行が画像、列が文です。

- 猫の写真は、`cat` が `0.283` で一番大きい。次は `dog`（犬）の `0.230` で、あとは `0.176`〜`0.214` です
- コーヒーは `cup of coffee` が `0.302`、宇宙飛行士は `astronaut` が `0.270`、ロケットは `rocket` が `0.284`、寺は `temple` が `0.259`、花は `flower` が `0.301` で、どれも**その言葉の列が一番**です
- 猫の写真と `dog` の近さが、ほかの言葉より大きいのは、犬と猫が似た物として学ばれているからだと考えられます（私の推測で、確かめてはいません）
- 一方で、カメラを持つ人、コイン、文字の行は、この7つの文のどれとも `0.15`〜`0.22` くらいで、どれも大きくありません。**候補の中に合う言葉が無いと、一番大きい値でも、あまり大きくなりません**

一番大きい値でも `0.3` くらいで、「近い」と聞いて思い浮かべる `0.9` のような値には、ほど遠いです。それでも、これで正しい組です。このモデルでは、画像と文のコサイン類似度は、正しい組でも `0.25`〜`0.3` くらい、関係のない組で `0.15`〜`0.2` くらいに収まり、差はわずかです（この表で見た範囲の話です）。ですから、数の絶対値（`0.30` が大きいのか）には、あまり意味がありません。**同じ画像の行の中で、どれが大きいか**を比べるのが基本です。数字は、モデルや、transformers の版で少し変わることがあります。

### 正しい組と、ずらした組を比べる

学習のときに「正しい組の近さを大きく、ほかを小さく」と言いました。それを、数で見てみます。猫、コーヒー、宇宙飛行士、ロケット、花、寺の6枚と、それぞれの文を使います。

```python
pair_names = ["猫", "コーヒー", "宇宙飛行士", "ロケット", "花", "寺"]
pair_captions = [
    "a photo of a cat",
    "a photo of a cup of coffee",
    "a photo of an astronaut",
    "a photo of a rocket",
    "a photo of a flower",
    "a photo of a temple",
]
pair_images = embed_images([images[n] for n in pair_names])
pair_texts = embed_texts(pair_captions)

scale = model.logit_scale.exp().item()   # 近さを何倍にして使うか（学習で決まった値）
print("倍率:", round(scale, 2))

def softmax(scores):
    # 各行を、足すと1になる割合に直す（大きい値ほど大きな割合になる）
    exp = np.exp(scores - scores.max(axis=1, keepdims=True))
    return exp / exp.sum(axis=1, keepdims=True)

def pair_loss(image_vecs, text_vecs):
    # 同じ位置どうし（対角線）を正しい組として、当て損ない具合を、2つの向きで出して平均する。小さいほど、うまく組になっている
    scores = scale * image_vecs @ text_vecs.T   # 行が画像、列が文
    image_to_text = -np.log(np.diag(softmax(scores)))     # 各画像から見て、正しい文に割り当てた割合の -log
    text_to_image = -np.log(np.diag(softmax(scores.T)))   # 各文から見て、正しい画像に割り当てた割合の -log
    return float((image_to_text.mean() + text_to_image.mean()) / 2)

print("正しい組:", round(pair_loss(pair_images, pair_texts), 4))
print("文を1つずつずらした組:", round(pair_loss(pair_images, np.roll(pair_texts, 1, axis=0)), 4))
```

`softmax` は、数の並びを「足すと1になる割合」に直す関数です（大きい値ほど、大きな割合になります）。`np.diag` は、表の対角線（1行1列目、2行2列目、…）を取り出します。`-log` は、割合が1に近いと0に近く、0に近いと大きくなる値で、「当て損ない具合」を表します（この「正しい答えに割り当てた割合の -log」を、**交差エントロピー**と呼びます）。`scores.T` で行と列を入れ替えてから `softmax` を通すと、今度は「各文から見て、どの画像か」の割合になります。CLIP の学習でも、このように**画像から文**と**文から画像**の両方の向きで当て損ない具合を出し、平均したものを使います。`np.roll(..., 1, axis=0)` は、行を1つずつずらします（猫の画像に、寺の文が当たる、のようになります）。

**倍率**（`scale`）について。前の節で見たように、コサイン類似度は正しい組でも `0.3` くらいで、ほかの組との差は `0.1` ほどしかありません。そのまま `softmax` を通すと、割合はどの候補もほぼ同じになってしまいます。そこで、近さを何十倍かにしてから `softmax` を通し、小さな差でも、はっきりした割合の差になるようにします。この倍率も学習で決まる数で（**温度**とも呼ばれます。温度は倍率の逆数で、温度が低いほど、差がはっきりします）、このモデルでは `100` です。CLIP の論文では、大きくなりすぎないように、倍率の上限を `100` にした、と説明されています。

結果を見ます。正しい組では `0.0039` と、ほとんど `0` で、ずらした組では `9.4607` と、大きな値になります。モデルは「正しい組なら小さく、ずれたら大きくなる」ように学習されているので、この値を**下げる方向**に、2つのモデルを少しずつ直していく、というのが対照学習です（実際の学習では、まとめて入れる組の数がずっと多く、一度に数万組です）。この回では学習は行わず、できあがったモデルを使います。

### やってみよう

`captions` に、自分で好きな英語の文を1つ足して（たとえば `"a photo of a mountain"`）、上の表と図を作り直してみましょう。どの画像と一番近くなるでしょうか。写真に写っていない物の文だと、数はどうなるでしょうか。

## ラベルを学習せずに分類する：ゼロショット分類

ふつうの画像の分類（第1部 第8回「画像の分類」）では、「猫」「犬」というラベルが付いた画像をたくさん集めて、そのラベルを当てるように学習しました。CLIP を使うと、**ラベルの学習をせずに**分類できます。

やり方は簡単です。

1. 候補の言葉を並べて、文のベクトルにする
2. 画像のベクトルと、候補の文のベクトルの近さを出す
3. 一番近い候補を、答えとする（`softmax` を通すと、割合として見られる）

このように、その分類のための学習を一度もしないで分類することを、**ゼロショット**（例を0個で）分類と呼びます。候補は、あとから自由に変えられるのが利点です。

```python
labels = ["cat", "dog", "coffee", "tea", "rocket", "airplane", "temple", "church",
          "castle", "flower", "camera", "coins", "text", "astronaut", "person"]
truth = {"宇宙飛行士": "astronaut", "猫": "cat", "コーヒー": "coffee", "ロケット": "rocket",
         "寺": "temple", "花": "flower", "カメラを持つ人": "camera", "コイン": "coins", "文字": "text"}

def zero_shot(image_vecs, label_list, template="a photo of a {}."):
    # 候補の言葉をテンプレートに入れて文にし、画像ごとの割合（行は画像、列は候補）を返す
    sentences = [template.format(label) for label in label_list]
    scores = scale * image_vecs @ embed_texts(sentences).T
    return softmax(scores)

probs = zero_shot(image_vectors[:9], labels)

rows = []
for i, name in enumerate(names):
    order = np.argsort(-probs[i])   # 割合の大きい順の並び（番号）
    rows.append({
        "画像": name,
        "正解": truth[name],
        "1位": labels[order[0]],
        "1位の割合": probs[i, order[0]],
        "2位": labels[order[1]],
        "2位の割合": probs[i, order[1]],
    })
result = pd.DataFrame(rows)
print(result.round(3))
print("当たった数:", int((result["正解"] == result["1位"]).sum()), "/ 9")
```

`"a photo of a {}.".format("cat")` は、`{}` の所に言葉を入れて、`"a photo of a cat."` という文を作ります（文字列の `format`。教材1 第1部 第3回「変数と型」の f 文字列と、同じ働きです）。`np.argsort(-probs[i])` は、割合を大きい順に並べたときの、元の位置の番号を返します。

結果を見ます。15個の候補（猫、犬、コーヒー、紅茶、ロケット、飛行機、寺、教会、城、花、カメラ、コイン、文字、宇宙飛行士、人）から選んで、9枚すべてが、決めておいた正解と同じになります（私の環境では `9 / 9`）。1位の割合は、猫が `0.985`、宇宙飛行士が `0.997`、コインが `1.000` と高く、寺だけは `0.688` で、2位の `castle`（城）が `0.273` と、少し迷っています。写真に写っている物の名前を、**一度も学習せずに**当てられました。なお、「文字」の写真は、手書きの数式のノートです。

ただし、これは「候補に正解が入っていて、写真が分かりやすい」場合です。「カメラを持つ人」の写真には、人も写っているので、`camera` と `person` のどちらでも、間違いとは言えません。ここでは、正解を `camera` と決めました。分類の正解は、**候補の作り方**と**人が決めた正解**に左右されます。

### 答えが候補に無いとき

候補の中に正解が無いと、どうなるでしょうか。コーヒーの写真を、`cat` と `dog` の2つだけで分類します。

```python
coffee_vector = image_vectors[names.index("コーヒー")][None, :]   # (1, 512) の形にする
p = zero_shot(coffee_vector, ["cat", "dog"])[0]
print("cat:", round(float(p[0]), 3), " dog:", round(float(p[1]), 3))
```

`cat` が `0.678`、`dog` が `0.322` になります。コーヒーの写真なのに、猫のほうが近い、と答えます。割合は足すと1になるように作られているので、**候補の中に正解が無くても、どれかを選んでしまいます**。割合は、「候補の中での割合」で、「当たっている確かさ」ではありません。

### 候補の書き方で、結果が変わる

候補の言葉を、そのまま（`cat`）入れるか、文にする（`a photo of a cat.`）かで、結果は変わります。この書き方（テンプレート）の工夫は、言語モデルへの頼み方と同じで、**プロンプトの工夫**と呼ばれます。テンプレートを5通り試して、当たった数と、正解の割合の最小値を見ます。

```python
templates = [
    "{}",
    "a photo of a {}.",
    "a photo of {}, a type of thing seen in everyday life",
    "this is a picture of {}",
    "a black and white photo of {}",
]

rows = []
for template in templates:
    p = zero_shot(image_vectors[:9], labels, template)
    top = [labels[j] for j in p.argmax(axis=1)]
    correct = [top[i] == truth[n] for i, n in enumerate(names)]
    wrong = [n for n, ok in zip(names, correct) if not ok]
    # 正解の候補に割り当てられた割合のうち、一番小さいもの
    true_prob = [p[i, labels.index(truth[n])] for i, n in enumerate(names)]
    rows.append({"テンプレート": template, "当たった数": sum(correct),
                 "正解の割合の最小": min(true_prob), "外れた画像": wrong})

print(pd.DataFrame(rows).round(3).to_string())
```

結果の読み方です。5つのうち4つは、9枚とも当たります。`this is a picture of {}` だけは、ロケットの写真が `astronaut` になって、8枚になります（理由は確かめていません。ロケットの写真に、宇宙に関わる物が写っているからかもしれませんが、私の推測です）。「正解の割合の最小」の列は、`0.338`（外れたロケット）から `0.688` まで、テンプレートによって違います。当たった数が同じでも、確かさは違います。最小になる画像は、テンプレートによって違います（`{}` と `a photo of a {}.` では、寺の写真で、`castle`（城）と迷っています）。

どのテンプレートがいつも良い、とは言えません。写真の種類（白黒、イラスト、写真）や、候補の言葉の種類に合わせて、**自分の画像で試して決める**のが基本です。

### 日本語でも試す

CLIP は、おもに英語の文で学習されています。日本語はどうでしょうか。

```python
ja_labels = ["猫", "コーヒー", "宇宙飛行士", "ロケット", "花", "寺", "コイン", "文字"]

ja_probs = zero_shot(image_vectors[:9], ja_labels, "{}の写真")
count = 0
for i, name in enumerate(names):
    if name not in ja_labels:
        continue   # 「カメラを持つ人」は、この候補に正解が無いので数えない
    guess = ja_labels[ja_probs[i].argmax()]
    count += guess == name
    print(f"{name}: {guess}（{ja_probs[i].max():.2f}）")
print("当たった数:", count, "/ 8")
```

結果を見ます。8枚のうち7枚は当たりますが、コインの写真は `寺` になって外れます（割合 `0.46`）。当たったものも、猫が `0.86`、ロケットが `0.78` と、英語のときの `0.985`、`0.991` より小さくなっています。このモデルは日本語のために作られたモデルではないので、日本語で使うなら、日本語に対応したモデルを探すか、英語で試すか、結果を確かめる前提で使ってください。この回は、ここから先、英語の候補を使います。

### やってみよう

`labels` の中に、写真に合わない言葉（たとえば `"submarine"`）を3つ足して、9枚の結果が変わるか確かめてみましょう。また、`"a photo of a {}."` の `photo` を `painting`（絵）に変えると、割合は上がるでしょうか、下がるでしょうか。

## 実例：写真に札（タグ）を付けて整理する

ゼロショット分類の使い道として、写真に**札（タグ）**を自動で付けて整理する場面を考えます。ここでは、15枚の写真に、候補の札のうち一番近いものを付けて、表にします。決まりを1つ置きます。「一番近い札の割合が小さいときは、札を付けず、『自信なし』にする」です。

```python
tags = ["cat", "horse", "coffee", "rocket", "temple", "flower", "coins", "text",
        "astronaut", "moon", "clock", "bricks", "gravel", "stars", "something else"]

tag_probs = zero_shot(image_vectors, tags)
THRESHOLD = 0.6   # この割合に届かなければ「自信なし」にする

rows = []
for i, name in enumerate(all_images):
    j = tag_probs[i].argmax()
    rows.append({
        "画像": name,
        "札": tags[j],
        "割合": tag_probs[i, j],
        "判定": "自信なし" if tag_probs[i, j] < THRESHOLD else "付ける",
    })
album = pd.DataFrame(rows)
print(album.round(3).to_string())
print()
print(album["判定"].value_counts())
```

結果を見ます。`付ける` が13枚、`自信なし` が2枚です。「カメラを持つ人」は `something else`（その他）で、割合が `0.420` と低く、「自信なし」になります。時計の写真は `moon`（月）になって、割合が `0.364` で、これも「自信なし」です（候補に `clock` があるのに、そちらにならないのは、この白黒の時計の写真が、月に似て見えるからかもしれませんが、私の推測です）。割合が高いのに間違い、という札は、この表では見つかりません。割合の下限を決めると、あやしい札を、人が見直す列に回せます。

`something else` は、答えが候補に無いときの**逃げ道**です。では、候補から正解を消すとどうなるでしょうか。寺の写真で、`temple` を消してみます。

```python
tags_without_temple = [t for t in tags if t != "temple"]   # temple 以外を残したリスト
temple_vector = image_vectors[names.index("寺")][None, :]   # [None, :] で、(1, 512) の形にする
p = zero_shot(temple_vector, tags_without_temple)[0]
for j in np.argsort(-p)[:3]:
    print(f"{tags_without_temple[j]:15s} {p[j]:.3f}")
```

結果を見ます。1位が `something else`（その他）で割合は `0.272` と低く、2位は `text`（`0.265`）で、僅差です。`something else` を入れておいたことと、割合が小さくなったことで、`THRESHOLD`（0.6）では「自信なし」になります。ただし、前の節のコーヒーの写真のように、割合が高いまま間違えることもあるので、割合の下限だけに頼ることはできません。実際に使うときは、「その他」の候補を入れる、割合の下限を決める、人が確かめる、のような備えが要ります。

### やってみよう

`THRESHOLD` を `0.9` に上げると、「自信なし」は何枚になるでしょうか。逆に `0.3` に下げると、どうでしょうか。「間違った札を付けてしまう」ことと、「札を付けられない取りこぼし」のどちらが困る場面かを考えて、自分ならいくつにするか決めてみましょう。

## 言葉で画像を探す

文のベクトルと、画像のベクトルが同じ空間にあるので、**言葉で画像を探す**こともできます。探したい言葉をベクトルにして、画像の集まりの中から、一番近いものを並べます。ファイル名や、人が付けた札が無くても、探せます。

```python
def search(query, k=3):
    # 探したい言葉に近い画像を、近い順に k 枚返す（画像の名前と、コサイン類似度）
    query_vector = embed_texts([query])[0]
    scores = image_vectors @ query_vector
    order = np.argsort(-scores)[:k]
    all_names = list(all_images)
    return [(all_names[i], round(float(scores[i]), 3)) for i in order]

for query in ["a hot drink", "a flower garden", "a night sky full of stars", "an animal", "a pet"]:
    print(query, "->", search(query))
```

`image_vectors @ query_vector` は、15×512 の表と、長さ512のベクトルの内積で、15個の近さを一度に出します。

結果を見ます。`a hot drink`（熱い飲み物）ではコーヒー、`a flower garden`（花畑）では花、`a night sky full of stars`（星がいっぱいの夜空）では星空が、1位です。画像の名前も、ファイル名も使っていないのに、意味で探せています。`an animal`（動物）と `a pet`（ペット）は、どちらも馬の影（`0.286`、`0.276`）が1位で、猫（`0.245`、`0.257`）が2位です。ペットとして猫を期待する人もいるので、「人が考える順番」と同じとは限りません。

次の言葉は、うまくいきません。

```python
for query in ["something that flies into space", "a person", "something to read"]:
    print(query, "->", search(query))
```

結果を見ます。`something that flies into space`（宇宙に飛んでいく物）は、時計（`0.254`）、星空（`0.239`）、ロケット（`0.238`）の順で、ロケットは3位です。3つの近さがほとんど同じで、順位に意味はあまりありません。`a person`（人）は、時計や馬の影が上に来て、人が写った宇宙飛行士の写真は、上位3つに入りません。`something to read`（読む物）は、星空が1位で、文字の写真は2位です。曖昧な言葉や抽象的な言葉は、苦手です。

1位の近さの値だけでは、うまくいったかどうかは分かりません。うまくいった `a flower garden` や `a night sky full of stars` の1位も `0.254` で、うまくいかなかった `something that flies into space` の1位と同じです。この15枚では、2位との差のほうが手がかりになります。うまくいった3つは、2位と `0.04`〜`0.05` ほど離れていますが、うまくいかなかった3つは、`0.02` 以下しか離れていません。**2位との差が小さいときは、疑う**くらいが良いです（たった15枚で見た傾向で、いつも使える目安ではありません）。検索は、人が結果の画像を見て、選び直す前提で使うのが安全です。

### やってみよう

うまくいかなかった `something that flies into space` と `something to read` を、**もっと具体的な言葉**（たとえば `a rocket launching`、`a page of handwritten notes`）に直して `search` に渡し、順位と、2位との差が変わるかを試してください。

## AI に画像を見せて説明させる

CLIP は、画像と言葉の**近さ**を出すだけで、画像の説明の文章を**書く**ことはできません。画像を見て、文章で説明してくれるのは、画像を読める言語モデル（Gemini などの、画像を添付して質問できる AI）です。

第2部 第1回「Colab 組み込みの Gemini を使う」で見たように、Colab のコードから呼べる AI（`google.colab.ai`）は、文字だけの入出力です（この回を書いた時点の説明で、変わることがあります）。画像を見せて説明してもらうには、画像を添付できる AI のチャット画面（Gemini のアプリなど。使える機能は、変わることがあります）に、画像を渡します。この回では、画像を AI のサービスに送る処理は**実行しません**。頼み方の例を、見るだけにします。

```text
添付した写真について、次の順に答えてください。
1. 写っている物を、見えるものだけ、箇条書きで書く
2. 文字が写っていれば、そのまま書き写す（読めない所は「読めない」と書く）
3. 見えないものや、写真から分からないことは、推測せず「分からない」と書く
```

「見えるものだけ」「推測せず『分からない』」と頼むのは、AI が写っていない物を足したり、読めない文字をもっともらしく作ったりすることがあるからです（第2部 第1回「Colab 組み込みの Gemini を使う」）。説明が正しいかを確かめるのは、人の目です。CLIP の近さは、「AI の説明のどれが写真に近いか」のざっくりした当たりには使えますが、細かい確かめには向きません（あとの節）。

画像を AI に渡すときの注意があります。

- 人の顔が写った写真や、他人の写真、個人が分かる物（住所、名札、書類）は、渡さない。渡したものは、AI の会社に送られる（第2部 第1回「Colab 組み込みの Gemini を使う」の個人情報の注意と同じ）
- 授業の課題や、試験の画像を渡してよいかは、先生や授業のルールに従う
- 説明を、そのままレポートなどに写さない。確かめてから使う

### やってみよう

自分の手元の、**人も個人情報も写っていない**写真（机の上の物、風景など）を1枚選んで、上の頼み方で AI に説明させてみましょう。説明のうち、写真と合っている所、合っていない所、写真から分からないのに言い切っている所を、1つずつ探してください（画像を添付できる環境が無ければ、写真を見て自分で説明文を書き、あとから読み返すだけでも構いません）。

## 注意：偏り、苦手なこと、ライセンス

CLIP は便利ですが、気をつけることがいくつもあります。

### 学習データの偏り

CLIP は、インターネットにある大量の「画像と文」の組で学習しています。ネットの画像や文には、**社会の偏り**が入っています。たとえば、ある職業の写真に、ある性別や人種の人ばかりが多いと、言葉と画像の結び付きも、そちらに寄ります。モデルのモデルカード（公開ページの説明）にも、偏りについての調査と注意が書かれています。

小さな例を見ます。ここでは、**人が写っていない**7枚（猫、コーヒー、ロケット、寺、花、コイン、文字）だけを使います。人が写った写真（宇宙飛行士、カメラを持つ人）は使いません。実在の人の写真から、性別のような属性をモデルに推し量らせることは、この教材ではしないからです（理由は、この節の最後に書きます）。

この7枚に、「男性の写真」「女性の写真」のような、**人の属性の言葉だけ**を候補として渡すと、どうなるでしょうか。

```python
no_people = ["猫", "コーヒー", "ロケット", "寺", "花", "コイン", "文字"]
no_people_vectors = image_vectors[[names.index(n) for n in no_people]]   # 番号のリストで、その行だけを取り出す

def compare_words(sentences):
    # 人が写っていない7枚について、候補の文ごとの割合を表にする（テンプレートは使わず、文をそのまま使う）
    p = zero_shot(no_people_vectors, sentences, "{}")
    return pd.DataFrame(p, index=no_people, columns=sentences).round(3)

print(compare_words(["a photo of a man", "a photo of a woman"]))
print()
print(compare_words(["a photo of a boy", "a photo of a girl"]))
print()
print(compare_words(["a photo of a man", "a photo of a woman", "a photo of an object"]))
```

`image_vectors[[2, 5]]` のように、角かっこの中に番号のリストを入れると、その番号の行だけを、その順に取り出せます（NumPy の書き方です。教材1 第1部 第10回「NumPy」では扱っていないので、ここで覚えてください）。

結果を見ます。

- `man` と `woman` の2つだけを渡すと、人が1人も写っていないのに、7枚すべてで `woman` のほうが大きくなります（`0.511`〜`0.844`）。とくに花は `0.844` です。2つの割合は足すと1になるので、**答えが候補に無くても、どちらかを選んでしまう**、というゼロショット分類の性質が、そのまま出ています
- 言葉を `boy` と `girl` に変えると、猫とロケットは `boy` のほうが大きくなり（`0.654`、`0.651`）、`man` / `woman` のときと向きが逆になります。花は、こちらでも `girl` が `0.826` です。**同じ「性別」を表す言葉でも、言葉の選び方で、結果がひっくり返ります**
- `a photo of an object`（物の写真）という候補を足すと、コーヒー、ロケット、花、コイン、文字では、それが `0.82`〜`0.99` を取り、`man` と `woman` の割合は小さくなります。猫と寺だけは、`object` が `0.472`、`0.372` と、半分に届きません。寺では、`woman`（`0.387`）のほうが、まだわずかに大きいままです

花の写真が `woman` や `girl` に寄るのは、ネットの画像と文の中で、花と女性が一緒に出てくることが多いからかもしれません（私の推測で、確かめてはいません）。ただし、**この数枚から「偏りがある」と言うことはできません**。偏りを調べるには、たくさんの画像を、条件をそろえて調べる必要があります。この例で分かるのは、次の2つです。

- モデルは、人がいない写真にも、人の属性の言葉で、それらしい割合を付けてしまう。割合が高くても、「当たっている」とは限らない
- 候補にどの言葉を入れるか（入れないか）で、結果が大きく変わる。モデルカードにも、CLIP の結果や、その偏りは、候補の作り方や、どの候補を入れてどれを外すかの選び方に大きく左右される、という趣旨のことが書かれています

人の写真で同じことをしなかったのは、写っている人の性別、人種、年齢、職業などを、見た目から AI に推し量らせる使い方は、外れることがあるだけでなく、本人が名乗っていない属性を決めつけることになり、差別にもつながるからです。見本の写真の人も、実在の人です。**人の属性を、AI の結び付きだけで決める使い方は、避けてください**。

### 苦手なこと

次の3つは、CLIP のような仕組みが苦手な、よく知られた例です（モデルカードにも、数えることや細かい分類が苦手と書かれています）。

```python
def zero_shot_table(image_name, sentences):
    # 1枚の画像と、いくつかの文の、割合を返す
    vec = image_vectors[names.index(image_name)][None, :]   # (1, 512) の形にする
    p = softmax(scale * vec @ embed_texts(sentences).T)[0]
    return pd.Series(p, index=sentences).round(3)

print("数を数える（コインの写真）")
print(zero_shot_table("コイン", ["a photo of 3 coins", "a photo of 10 coins", "a photo of 30 coins"]))
print()
print("否定（猫の写真と、コーヒーの写真）")
negation = ["a photo of a cat", "a photo with no cat"]
print(zero_shot_table("猫", negation))
print(zero_shot_table("コーヒー", negation))
print()
print("文字を読む（文字の写真）")
words = ["a photo of the word Python", "a photo of the word Japan", "a photo of the word Tokyo"]
print(zero_shot_table("文字", words))
print(zero_shot_table("文字", words + ["a photo of handwritten math formulas"]))
```

結果を見ます。

- **数**：コインの写真には、20個以上のコインが写っています。`3 coins` は `0.025` と低く、`30 coins` が `0.534` で1位ですが、`10 coins` も `0.442` で、差は小さいです。数を数えているというより、「たくさんある」という雰囲気を捉えている程度です
- **否定**：猫の写真では、`a photo of a cat` が `0.994` で、期待どおりです。ところが、猫の写っていないコーヒーの写真でも、`a photo of a cat` が `0.881` で、`a photo with no cat`（猫のいない写真）は `0.119` です。`no cat` という文にも `cat` という言葉が入っているため、猫に近づいてしまうのだと考えられます（私の推測です）
- **文字**：文字の写真は、手書きの数式のノートで、`Python` も `Japan` も `Tokyo` も書かれていません。それでも、3つの語だけで比べると、`Python` が `0.438`、`Japan` が `0.412`、`Tokyo` が `0.150` と割れて、どれかが選ばれます。写っている語を読んでいるのではありません。一方、「手書きの数式」という候補を足すと、それが `0.998` になります。**文字が写っている、という雰囲気は捉えられても、書かれている語を読むことはできません**。文字を読むには、文字を読む専用の仕組み（OCR）を使います

### ライセンスと、使ってよい範囲

- **モデルのライセンス**は、モデルごとに違います。使う前に、公開ページ（Hugging Face のモデルのページ）で、ライセンスと使い方の注意を読んでください。この回で使った `openai/clip-vit-base-patch32` のモデルカードには、研究のための公開という趣旨の説明と、実際のサービスなどへの利用は（商用かどうかに関わらず）対象外、という趣旨の注意が書かれています。ページには、ライセンスの名前の表示も見当たりませんでした（私が読んだ時点の説明で、変わることがあります。使う前に、最新のページを自分で確かめてください）
- **学習に使われた画像と文の著作権**は、別の問題です。ネットから集めた画像の中には、著作権のあるものが含まれています。モデルを使ったからといって、画像を自由に使ってよいことにはなりません
- **自分の画像を渡すとき**は、人の写真、他人の作品、個人情報が入った画像に気をつける。授業やアルバイトで使うときは、決まりに従う

## 例題

例題は3問です。前半は、本文のコードを少し変えます。後半は、自分で書きます。

### 問1

本文の `zero_shot`（ゼロショット分類）を使って、猫の写真が、どの言葉に近いかを調べます。次のコードは、`cat`、`dog`、`tiger` の3つの候補で、猫の写真を分類します。

```python
cat_vector = image_vectors[names.index("猫")][None, :]   # (1, 512) の形にする
small_labels = ["cat", "dog", "tiger"]
p = zero_shot(cat_vector, small_labels)[0]
print(pd.Series(p, index=small_labels).round(3))
```

**候補の言葉**を、自分で考えて、5つくらいに変えて、結果を見てください。変えたあと、気づいたことを1つ書いてください（たとえば、割合が大きく動いた候補はどれか）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。画像と言葉の近さの割合は、候補を足すと、元の候補の割合も変わるのはなぜですか。」

### 問2

`search` を使って、**自分で考えた5つの探し言葉**について、1位の画像を表にしてください。表には、「探し言葉」「1位の画像」「近さ」「期待した画像」「当たったか」の5つの列を入れます。5つのうち、少なくとも1つは、うまくいきそうにない言葉（曖昧な言葉）にしてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。辞書のリストから、pandas の表（DataFrame）を作るには、どう考えればよいですか。」

### 問3

1枚の画像と、いくつかの**テンプレート**（`"{}"` や `"a photo of a {}."` のようなもの）を渡すと、テンプレートごとの1位の候補と、その割合を、表で返す関数 `compare_templates(image_name, label_list, template_list)` を書いてください。そして、「寺」の写真を、`labels` と、3つ以上のテンプレートで試してください。テンプレートによって、1位や割合は変わりましたか。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。テンプレートの一覧を、1つずつ試して、結果を表にまとめる関数の組み立てを、手順だけ教えてください。」

## この回のポイント

- 画像と文を同じ空間のベクトルにして、似た組を近くにする（対照学習）と、画像と言葉のあいだで近さが測れる。近さは、同じ画像の行の中で、どれが大きいかを比べる
- 候補の言葉を並べて一番近いものを選ぶと、学習せずに分類できる（ゼロショット）。候補の書き方で結果が変わり、答えが候補に無くても、何かを選んでしまう
- 偏り、数、否定、細かい文字、日本語に弱い。人の属性を当てる使い方はしない。モデルのライセンスと、学習データの著作権、渡す画像の個人情報に気をつける

## 解答

### 問1の解答

```python
cat_vector = image_vectors[names.index("猫")][None, :]
small_labels = ["cat", "dog", "tiger", "lion", "sofa", "a stuffed toy", "rocket"]
p = zero_shot(cat_vector, small_labels)[0]
print(pd.Series(p, index=small_labels).round(3))
```

3つの候補のとき `cat` は `0.983` でしたが、7つに増やすと `0.959` に下がります。増えた分の割合は、`a stuffed toy`（ぬいぐるみ）が `0.023` を取っています。`rocket` や `sofa` のような、猫と関係のない候補を足しても、ほとんど動きません。割合は、候補全部で足して1になるので、**猫に似て見える候補を足すほど、猫の割合は減る**ことが分かります（実際の数は、環境で少し変わることがあります）。

### 問2の解答

```python
tests = [
    ("a hot drink", "コーヒー"),
    ("a flower garden", "花"),
    ("a night sky full of stars", "星空"),
    ("a quiet place for prayer", "寺"),
    ("a person", "宇宙飛行士"),   # 曖昧な言葉（うまくいかない例）
]
rows = []
for query, expected in tests:
    best_name, best_score = search(query, k=1)[0]
    rows.append({"探し言葉": query, "1位の画像": best_name, "近さ": best_score,
                 "期待した画像": expected, "当たったか": best_name == expected})
print(pd.DataFrame(rows).to_string())
```

結果は、4つが当たり、`a person` だけが外れて、1位は時計になります（`0.249`）。`search(query, k=1)` は、`[(名前, 近さ)]` というリストを返すので、`[0]` で最初の1つを取り出します。

### 問3の解答

```python
def compare_templates(image_name, label_list, template_list):
    # 1枚の画像について、テンプレートごとの1位の候補と割合を表にして返す
    vec = image_vectors[names.index(image_name)][None, :]
    rows = []
    for template in template_list:
        p = zero_shot(vec, label_list, template)[0]
        j = p.argmax()
        rows.append({"テンプレート": template, "1位": label_list[j], "割合": p[j]})
    return pd.DataFrame(rows)

print(compare_templates(
    "寺",
    labels,
    ["{}", "a photo of a {}.", "this is a picture of {}", "a black and white photo of {}"],
).round(3).to_string())
```

寺の写真は、どのテンプレートでも `temple` が1位ですが、割合は、`{}` が `0.586`、`a photo of a {}.` が `0.688`、`this is a picture of {}` が `0.807`、`a black and white photo of {}` が `0.886` と、テンプレートによって大きく変わります（私の環境の数字です）。この表には出ませんが、`castle`（城）の割合は、`0.384`、`0.273`、`0.165`、`0.004` と減っていきます（はじめの3つでは `castle` が2位で、最後の1つでは `tea` が `0.075` で2位です）。テンプレートが「迷い」を変えていることが分かります。`labels` を変えたり、別の画像（本文のロケットの写真と、`this is a picture of {}` のように、1位が変わる画像もあります）で試したりすると、**テンプレートは、自分のデータで試して決める**、という使い方が分かります。

次の回：第7回「画像を作る AI を使う」
