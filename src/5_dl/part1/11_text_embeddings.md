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

# 教材5「ディープラーニングの基本と AI の使い方」第1部 第11回　文章をベクトルにする

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/11_text_embeddings.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 学習済みの文章用モデルで、文章を「数の並び」（**埋め込み**、ベクトル）に直し、単語を数えるだけの方法との違いを説明できる
- 2つの文章の「意味の近さ」を、**コサイン類似度**で測り、自分で関数に書ける
- 問い合わせの文に近い文を探す小さな検索と、文章の分類を作り、うまくいかない場合（打ち消し、日本語）も知る

## 先に済ませておく回

- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」
- 教材5 第1部 第3回「ニューラルネットワークの仕組み」
- 教材5 第1部 第5回「PyTorch の基本」
- 教材5 第1部 第9回「学習済みモデルを使う」

第9回「学習済みモデルを使う」では、画像の分類モデルの最後の手前の出力を「特徴量」として取り出し、似た画像を探しました。この回は、その**文章版**です。文章を、モデルに通して、長さの決まった数の並びにし、その数の並びが近いかどうかで、文章の意味が近いかどうかを調べます。

学習済みのモデルは、最初に、モデルの公開場所の **Hugging Face Hub**（ハギング・フェイス・ハブ。いろいろな人や会社が、学習済みのモデルを公開しているサイト）からダウンロードします（`all-MiniLM-L6-v2` という小さなモデルで、約 90MB です。2回目からは、手元に保存された物を使います）。Colab では、そのまま動きます。自分のパソコンで動かすときは、ネットにつながっている必要があります。計算はすべて CPU で、数十秒で終わります。文章は、このモデルが得意な**英語**で用意しています。英語の文には、`#` のあとに日本語の訳を付けてあるので、英語が苦手でも、訳を見ながら進めて構いません（日本語の文での様子は、あとの「うまくいかない場合」の節で見ます）。

## 準備

```python
!pip install sentence-transformers matplotlib-fontja
```

`sentence-transformers` は、文章を数の並びに直すモデルを、数行で使えるようにしたライブラリです（中では、第5回「PyTorch の基本」の PyTorch が動いています）。

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため
from sentence_transformers import SentenceTransformer
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.decomposition import PCA
```

## 文章を数の並びにするには：単語を数える方法

コンピュータは、文章をそのままでは計算できません。まず思いつくのは、**文章の中に、どの単語が何回出てくるかを数える**方法です。`scikit-learn` の `CountVectorizer` が、それをしてくれます。次の3つの文章で試します。

```python
sentences = [
    "The cat sat on the sofa.",            # 猫がソファーに座った
    "A kitten was resting on the couch.",  # 子猫がソファーで休んでいた（上と、ほぼ同じ意味）
    "The stock market fell sharply today.",  # 株価が今日、大きく下がった（全く違う話）
]
cv = CountVectorizer()
counts = cv.fit_transform(sentences).toarray()   # 文章 × 単語 の、出現回数の表
print(cv.get_feature_names_out())
print(counts)
```

`fit_transform` は、3つの文章に出てくる単語の一覧を作り、それぞれの文章で各単語を数える、という2つのことを一度にします。`toarray()` で、NumPy の配列（表）にしています。1行が1つの文章で、1列が1つの単語です（`The` と `the` は、大文字を小文字にそろえて同じ単語として数えるので、`the` は1つ目の文章に2回出て、`2` と出ます。`A` のような1文字の単語は、数えない決まりになっています）。文章が、**単語の種類の数だけの長さの、数の並び**になりました。

2つの文章が近いかどうかは、数の並びの「向きが似ているか」で測れます。その測り方（**コサイン類似度**）は、第9回「学習済みモデルを使う」で似た画像を探すときにも使いました。あとの節で詳しく見るので、ここでは関数を先に使います。

```python
def cosine(u, v):
    """2つの数の並びの、向きの近さ（-1 〜 1）。近いほど 1 に近い"""
    return float(u @ v / (np.linalg.norm(u) * np.linalg.norm(v)))

print("猫と子猫      ", round(cosine(counts[0], counts[1]), 2))
print("猫と株価      ", round(cosine(counts[0], counts[2]), 2))
```

猫と子猫が `0.43`、猫と株価が `0.29` と出ます。意味はほぼ同じ文と、全く違う文なのに、差が小さいのです。理由は、単語を数えるだけだと、**同じ単語を使っているか**しか見えないからです。2つ目の文章は「猫」を `kitten`、「ソファー」を `couch` と、別の言葉で言っているので、同じ意味でも、一致する単語は `on` と `the` だけです。そして、その `the` が、3つ目の文章とも一致して、差を縮めています。

もう1つの欠点は、数の並びが、**単語の種類の数だけ長くなる**ことです。英語の辞書の単語は何万もあるので、数の並びの大部分は 0 になります。

## 埋め込みモデルを読み込む

そこで、**ニューラルネットワークが、文章の意味を表すように学習した数の並び**を使います。これを**埋め込み**（embedding）、または**ベクトル**と呼びます（ベクトルは、ここでは「数を並べたもの」と考えて構いません）。大量の文章で、「意味が近い文章は、近い数の並びになる」ように学習したモデルが、公開されています。

```python
model = SentenceTransformer("sentence-transformers/all-MiniLM-L6-v2")

print(sum(p.numel() for p in model.parameters()))
print(model.max_seq_length)
```

読み込むときに、`HF_TOKEN` についての注意（Warning）が赤い字で出ることがあります。これは、Hugging Face Hub に登録した人の鍵を使うと、ダウンロードの回数の制限がゆるくなる、というお知らせです。この回では、鍵なしで動くので、気にしなくて構いません。

このモデルは、`sentence-transformers` を作っているチームが Hugging Face Hub で公開しているもので、ライセンスは Apache 2.0（商品に組み込むことも含めて、条件を守れば使ってよい、というライセンス）と書かれています。もとになったのは、Microsoft が発表した MiniLM という小さな言語モデル（を、さらに小さくしたもの）で、それを、掲示板のコメントとその返事、論文の題名と要約、質問と答えなど、たくさんの公開データから集めた「意味が近い文の組」（合わせて 10 億組あまり）で学習し直しています。学習に使ったデータには、それぞれの利用条件があります。モデルのページ（モデルカード）を読み、自分の使い方で使ってよいかを確かめる、という考え方は、第9回「学習済みモデルを使う」の「注意」と同じです。

重みは約 2270 万個です（第9回「学習済みモデルを使う」の `resnet18` は約 1170 万個でした）。`max_seq_length` は、1回に読める長さで、`256`（単語を細かく切った**トークン**で 256 個まで。それより長い文章は、後ろが無視されます）です。トークンについては、第13回「Transformer の考え方」で、もう少し詳しく見ます。

文章を数の並びに直すには、`model.encode` に、文章のリストを渡します。

```python
embeddings = model.encode(sentences)
print(type(embeddings), embeddings.shape, embeddings.dtype)
print(embeddings[0][:5].round(3))
print(np.linalg.norm(embeddings, axis=1))
```

`(3, 384)` と出ます。**文章の長さや単語の数に関係なく**、文章1つが、384 個の数の並びになりました。数の1つ1つには、ふつう「これは動物を表す」のような、人が読める意味はありません（モデルが、学習の中で、自分で決めたものです）。大事なのは、384 個の並び**全体**が、文章の意味を表している点です。

最後の `np.linalg.norm` は、数の並びの「長さ」（各数を2乗して足して、平方根を取ったもの）です。このモデルは、**長さがちょうど 1 になる**ようにして返すので、3つとも `1.` と出ます。長さが揃っているので、あとは向きだけを比べればよいことになります。

### やってみよう

`sentences` に文章を1つ足したり（例：`"My dog loves long walks."`）、1つだけにしたりして、`embeddings.shape` の最初の数がどう変わるか、2つ目の数（384）が変わらないことを、確かめましょう。変えたら、元に戻しておきます。

## 意味の近さを測る：コサイン類似度

数の並びの「向きの近さ」を測るのが、**コサイン類似度**です。2つの並び `u`、`v` について、`u` と `v` の**内積**（同じ位置の数どうしを掛けて、全部足したもの）を、2つの長さの積で割ります。

- 向きが同じなら 1
- 直角（無関係）なら 0
- 反対向きなら -1

さきほどの `cosine` は、この式をそのまま書いたもので、`u @ v` が内積です。長さが 1 のベクトルなら、割る部分は 1 なので、**内積だけ**でコサイン類似度になります。埋め込みで比べてみます。

```python
print("猫と子猫      ", round(cosine(embeddings[0], embeddings[1]), 2))
print("猫と株価      ", round(cosine(embeddings[0], embeddings[2]), 2))
print("内積だけでも   ", round(float(embeddings[0] @ embeddings[1]), 2))

# 3つ全部の組を、一度に求める（行列の掛け算）
print((embeddings @ embeddings.T).round(2))
```

猫と子猫が `0.7`、猫と株価が `0.07` と出ます。単語を数える方法（`0.43` と `0.29`）では小さかった差が、はっきり開きました。モデルは、`cat` と `kitten`、`sofa` と `couch` が近い意味だと、学習の中で身につけているのです。

下の表は、`embeddings @ embeddings.T`（文章どうしの、すべての組のコサイン類似度）で、対角線（自分自身）は、いつも 1 です。`@` は、第3回「ニューラルネットワークの仕組み」で使った行列の掛け算で、`embeddings.T` は、表の縦と横を入れ替えたものです。

### やってみよう

`sentences` の3つ目を `"The kitten slept on the couch."` に変えて、`embeddings` を作り直し、猫と3つ目の類似度がどうなるか見ましょう（変えたあと、`sentences = [...]` から `embeddings = ...` のセルを、上から順に実行し直します）。3つ目も猫の話にすると、猫と3つ目の類似度が高くなることを確かめたら、元に戻します。

## 実例：問い合わせに近い文を探す

埋め込みの身近な使い道が、**意味で探す検索**です。単語が一致しなくても、意味が近い文を見つけられます。文章を、料理・スポーツ・コンピュータ・動物の4つの話題について、4つずつ用意します。

```python
topics = {
    "料理": [
        "I boiled pasta and made a tomato sauce for dinner.",   # 夕食に、パスタをゆでてトマトソースを作った
        "She baked a chocolate cake for the party.",            # 彼女はパーティーのためにチョコレートケーキを焼いた
        "The soup needs more salt and a little pepper.",        # このスープは、塩をもっと、こしょうを少し足すとよい
        "Fry the onions in butter until they turn golden.",     # 玉ねぎを、きつね色になるまでバターで炒める
    ],
    "スポーツ": [
        "The striker scored in the last minute of the match.",  # フォワードが、試合の最後の1分で点を取った
        "Our team won the basketball game by ten points.",      # 私たちのチームは、バスケットボールの試合に10点差で勝った
        "He runs five kilometers every morning before work.",   # 彼は毎朝、仕事の前に5キロ走る
        "The tennis player served an ace to win the set.",      # テニスの選手が、サービスエースでセットを取った
    ],
    "コンピュータ": [
        "The new laptop has a fast processor and a long battery life.",  # 新しいノートパソコンは、処理が速く、電池が長持ちする
        "I fixed the bug in my Python program this afternoon.",          # 今日の午後、Python のプログラムの誤りを直した
        "The software update made the app run faster.",                  # ソフトの更新で、アプリが速くなった
        "Save your files to the cloud before you reinstall the system.", # システムを入れ直す前に、ファイルをクラウドに保存しよう
    ],
    "動物": [
        "My cat sleeps on the sofa all day.",      # うちの猫は、一日中ソファーで寝ている
        "The dog barked at the mailman.",          # 犬が郵便配達の人にほえた
        "A small bird sat on the fence.",          # 小さな鳥が、柵にとまった
        "The horses ran across the green field.",  # 馬たちが、緑の野原を走り抜けた
    ],
}
docs = [text for texts in topics.values() for text in texts]            # 16 文を1つのリストにする
doc_topics = [name for name, texts in topics.items() for _ in texts]    # 各文の話題（料理など）
doc_embeddings = model.encode(docs)
print(len(docs), doc_embeddings.shape)
```

`[... for texts in topics.values() for text in texts]` は、`for` を2重にして、辞書の中のリストを1つのリストにつなぐ書き方です（リスト内包表記。教材1 第1部 第7回「繰り返し」の `for` の応用です）。分かりにくければ、`for` を2段重ねて `append` する形に直して読んでみましょう。

問い合わせの文も、同じモデルで数の並びにし、16 文との類似度が高い順に3つ見せる関数を作ります。`model.encode` は文章のリストを受け取るので、問い合わせ1つでも `[query]` とリストにして渡し、返ってきた表の 0 行目（`[0]`）を取り出します。`np.argsort` は、値の小さい順に並べたときの番号を返す関数です。`-scores` と符号を反対にしてから使うと、もとの値の大きい順の番号になります。

```python
def search(query, top_k=3):
    """query に意味が近い文を、類似度の高い順に top_k 個、話題と類似度つきで表示する"""
    q = model.encode([query])[0]
    scores = doc_embeddings @ q                    # 16 文との類似度（長さ 1 なので内積でよい）
    order = np.argsort(-scores)[:top_k]            # 値の大きい順の番号
    print("問い合わせ：", query)
    for i in order:
        print(f"  {scores[i]:.2f}  [{doc_topics[i]}]  {docs[i]}")

search("What should I make for lunch?")        # 昼食に何を作ろう？
search("The goalkeeper made a great save.")    # ゴールキーパーが好セーブをした
search("Which computer should I buy for programming?")   # プログラミング向けのパソコンは？
```

1つ目の問い合わせでは、1位が `I boiled pasta ...`（`0.43`）、2位が `The soup needs ...`（`0.35`）で、どちらも料理です。問い合わせに `pasta` も `soup` も入っていないのに、「昼食を作る」という意味から、料理の文が上に来ています。2つ目では、1位が `The striker scored ...`（`0.47`）で、`goalkeeper`（キーパー）と `striker`（点を取る選手）という違う単語を、サッカーの話として結び付けています。3つ目では、1位が `The new laptop ...`（`0.28`）ですが、2位には料理の文（`0.14`）が来ています。16 文の中に、パソコン選びの文が無いので、どの文とも類似度が低く、低い値の中での順位は、偶然に左右されやすくなります。

この検索の類似度は、**いちばん高くても 0.5 前後**で、1 には、ほど遠い値です。問い合わせと文は、同じ話題でも、言っている内容（何を作るか、誰が何をしたか）が違うからです。類似度の値がどのくらいになるかは、モデルや文の長さで変わるので、**数字の大きさより、順位**を見るのが、ふつうの使い方です。

### やってみよう

`search(...)` の問い合わせを、いろいろな英語の文に変えて、上位に来る文が納得できるか見ましょう。たとえば、`"My puppy loves to play in the garden."`（子犬は庭で遊ぶのが好き）や、`"I am hungry."`（お腹が空いた）です。納得できない結果が出たら、なぜそうなったのか、考えてみましょう。

## 2次元にして眺める

384 個の数の並びは、そのままでは、人間が見られません。**数を、2個まで減らして**、点として描きます。使うのは、`scikit-learn` の `PCA`（主成分分析）です。点の散らばりが、いちばん大きい向きを1つ目の軸に、それと直角な向きのうち散らばりがいちばん大きい向きを2つ目の軸に選び、各点を、その2本の軸の上の位置（2個の数）で表し直す方法です。第12回「縮めて戻す網（オートエンコーダ）」では、ニューラルネットワークで同じようなこと（情報を少ない数に縮める）をします。

```python
points = PCA(n_components=2).fit_transform(doc_embeddings)
print(points.shape)

fig, ax = plt.subplots(figsize=(7, 5))
colors = {"料理": "tab:orange", "スポーツ": "tab:green", "コンピュータ": "tab:blue", "動物": "tab:red"}
for name in topics:
    idx = [i for i, t in enumerate(doc_topics) if t == name]
    ax.scatter(points[idx, 0], points[idx, 1], label=name, color=colors[name], s=80)
ax.set_title("16 文の埋め込みを、2次元にして描いた図")
ax.legend()
plt.show()
```

同じ話題の点（同じ色）が、ある程度かたまって見えます。ただし、2個に減らす間に、多くの情報が失われているので、完全には分かれません。**近い点どうしは、意味も近い傾向がある**、くらいに受け取りましょう。

### やってみよう

`PCA(n_components=2)` を、`n_components=3` に変えると、`points.shape` は、どうなるでしょうか（`(16, 3)` と出ます）。`ax.scatter` の `points[idx, 0], points[idx, 1]` は、0 列目と 1 列目を使う書き方なので、`points[idx, 1], points[idx, 2]` に変えると、別の向きから見た図になります。変えたら、元に戻します。

## うまくいかない場合

埋め込みは便利ですが、万能ではありません。2つの場合を見ます。

**1つ目は、打ち消しや、反対の意味です。**

```python
movie = ["I love this movie.",           # この映画が大好き
         "I do not love this movie.",    # この映画は好きではない
         "I hate this movie.",           # この映画が大嫌い
         "The film was wonderful.",      # その映画は素晴らしかった
         "The train leaves at noon."]    # 電車は正午に出る
e = model.encode(movie)
print((e @ e.T).round(2))
```

1行目を見ます。`I love this movie.` と、`not` で打ち消した `I do not love this movie.` の類似度は `0.74`、`I hate this movie.` とは `0.72` と、とても高く、同じ好意を述べる `The film was wonderful.`（`0.62`）よりも高い値です。**使う単語や話題が同じ文は、意味が反対でも、近くなる**ことがあります。「好きか嫌いか」を見分けたいときには、埋め込みの近さだけでは足りません。

**2つ目は、モデルが学習していない言語です。** このモデルは、おもに英語の文章で学習されています。さきほどの猫・子猫・株価の話を、日本語でやってみます。

```python
ja = ["猫がソファーで寝ています。",
      "子猫がソファの上で休んでいます。",
      "株価が大きく下がりました。"]
ej = model.encode(ja)
print((ej @ ej.T).round(2))
print(model.tokenizer.tokenize(ja[0]))   # 1つ目の文を、モデルがどう切ったか
```

英語のときは、猫と株価が `0.07` でしたが、日本語では、猫と株価が `0.63` と高く、猫と子猫（`0.70`）とあまり差がありません。最後の行は、モデルが1つ目の文をトークンに切った結果です。`[UNK]` は「知らない文字」の印で、`猫` も、`ソファー` を含む部分（`がソファーで`）も、`寝` も、`[UNK]` になっています。モデルには、肝心の「猫」や「ソファー」が見えておらず、`ています` のような、どの文にもありそうな部分ばかりが残るので、どの文も似た数の並びになってしまうのです。日本語の文章には、**多くの言語で学習した、多言語のモデル**を使います（このモデルより大きく、数百 MB あります）。モデルを選ぶときは、**自分の使う言語に対応しているか**を、必ず確かめましょう。

そのほか、埋め込みは、**学習に使われた文章の偏りを引き継ぐ**ことや、長い文章は 1 つの数の並びに押し込むと、細かい内容が薄まることも、覚えておきましょう。

## 実例：話題の平均を使って、新しい文を分類する

もう1つの使い道が、**分類**です。話題ごとに、4つの文の埋め込みの**平均**を求めておき（その話題の「中心」と考えます）、新しい文は、**中心がいちばん近い話題**だと判定します。第9回「学習済みモデルを使う」では、最後の層を取り替えて学習しましたが、ここでは、学習は要りません。

```python
names = list(topics)
centers = np.array([doc_embeddings[i * 4:(i + 1) * 4].mean(axis=0) for i in range(4)])   # 話題ごとの平均
print(centers.shape)

def classify(sentence):
    """sentence の埋め込みと、4つの話題の中心との類似度を比べて、いちばん近い話題の名前を返す"""
    q = model.encode([sentence])[0]
    scores = [cosine(c, q) for c in centers]   # 4つの話題の中心との、コサイン類似度
    return names[int(np.argmax(scores))]

for s in ["What should I make for lunch?", "The goalkeeper made a great save.", "The server crashed again."]:
    print(classify(s), "<-", s)
```

`The server crashed again.`（サーバーがまた止まった）も含めて、`料理`、`スポーツ`、`コンピュータ` と、3つとも正しく判定されます。`doc_embeddings[i * 4:(i + 1) * 4]` は、16 文のうち、`i` 番目の話題の4文（話題ごとに4文ずつ順に並んでいるので）を取り出す書き方です。平均したベクトルは、長さが 1 ではなくなり、しかも話題ごとに長さが違います。内積のままで比べると、長さの大きい中心が有利になってしまうので、ここでは長さで割る `cosine` で比べています。

学習した分類モデルを作るのとは違い、**話題を増やすのも、例の文を足すだけ**で済みます。ただし、例の文が少ないので、`classify` は、まだ粗い方法です。

## 例題

### 問1

`search` を使って、`"I want to go for a run."`（走りに行きたい）の問い合わせに、いちばん近い文を探しましょう。1位は、どの話題の、どの文でしょうか。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「文章の埋め込みで、問い合わせに近い文を探す関数 `search(query)` があります。使い方だけを、短い例で見せてください。答えそのものは、言わないでください。」

### 問2

`cosine` を使って、`"I love this movie."` と `"I like this film."`（この映画が好き）の類似度と、`"I love this movie."` と `"The train leaves at noon."` の類似度を、それぞれ求めましょう。どちらが高いでしょうか。予想を立ててから、確かめます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「`model.encode` に、文章を2つ入れたリストを渡すと、何が返りますか。2つの文章の類似度を求めるには、返ってきた物をどう取り出せばよいですか。コードは書かずに、考え方だけ教えてください。」

### 問3

`classify` に、4つの話題のどれかを言い表した新しい英語の文を渡して、判定が合うか確かめましょう。そのうえで、**わざと間違えやすい文**（2つの話題にまたがる文。例：`"The robot cooked dinner for the dog."`）を作って、何と判定されるか、各話題の中心との類似度も見ましょう。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「`centers` と、文の埋め込み `q` を使って、4つの話題それぞれの類似度を、話題の名前つきで表示したいです。答えは言わずに、ヒントを1つだけください。」

## この回のポイント

- 文章を、単語の数え上げではなく、学習済みのモデルで、決まった長さの数の並び（埋め込み）に直すと、**単語が違っても、意味が近い文章が近くなる**
- 近さは**コサイン類似度**（長さが 1 なら、内積）で測る。数の大きさより、**順位**を見る。使い道は、意味で探す検索や、話題の分類など
- 話題が同じなら、打ち消しや反対の意味でも近くなり、学習していない言語（このモデルでは日本語）は、うまく扱えない。**モデルの得意・不得意と、利用条件を確かめてから使う**

この回の数は、この教材の動作確認の環境での値です。乱数は使っていませんが、`sentence-transformers` や PyTorch のバージョン、CPU か GPU かで、数が少し変わることがあります。違う数が出ても、傾向（意味が近い文ほど類似度が高い、など）と合っていれば問題ありません。

## 解答

### 問1

```python
search("I want to go for a run.")
```

1位は、スポーツの `He runs five kilometers every morning before work.`（`0.28`）です。`run` と `runs` が同じ言葉なので、当たり前のようにも見えます。2位は、動物の `The horses ran across the green field.`（`0.19`）で、スポーツではありませんが、「走る」（`ran`）という点では、近い文です。1位と2位で話題が変わるので、上位の数件を見るときは、話題が混ざることも、ありえると覚えておきましょう。数字は、環境によって、少し違うことがあります。

### 問2

```python
pair = model.encode(["I love this movie.", "I like this film.", "The train leaves at noon."])
print("好きと好き ", round(cosine(pair[0], pair[1]), 2))
print("好きと電車 ", round(cosine(pair[0], pair[2]), 2))
```

`model.encode` に、文章のリストを渡すと、1行が1文の、表（行列）が返ります。`pair[0]`、`pair[1]`、`pair[2]` が、それぞれの埋め込みです。「好き」の2文（`love this movie` と `like this film`）のほうが、電車の文より、ずっと高くなります（前者は `0.81`、後者は `0.10` です）。共通の単語は `I` と `this` だけで、`love` と `like`、`movie` と `film` は違う単語なのに、意味が近いと分かるのが、埋め込みの強みです。

### 問3

```python
for s in ["My horse likes to eat apples in the field.",   # 私の馬は、野原でりんごを食べるのが好き
          "I need a faster computer for my homework.",    # 宿題のために、もっと速いパソコンが要る
          "The robot cooked dinner for the dog."]:        # ロボットが、犬のために夕食を作った
    q = model.encode([s])[0]
    print(s)
    for name, c in zip(names, centers):
        print(f"  {name}  {cosine(c, q):.2f}")
    print("  ->", classify(s))
```

最初の2つは、`動物`（`0.38`）と `コンピュータ`（`0.39`）と判定されます。3つ目の `The robot cooked dinner for the dog.` は、`料理` が `0.46` で1位ですが、`動物` も `0.28` と、2位に来ます。文の中に、2つの話題が入っているので、`classify` は、どれか1つに決めるしかなく、もう1つの話題の存在は、判定の結果からは見えなくなります。値を並べて見ると、それが分かります。こういう文は、1位の名前だけでなく、2位との差も見るほうが、安全です。数字は、環境によって、少し違うことがあります。

次の回：第12回「縮めて戻す網（オートエンコーダ）」
