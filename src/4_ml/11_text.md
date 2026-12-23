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

# 教材4「機械学習」第11回　文章を扱う

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/11_text.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 文章を「単語の出てくる回数の表」（Bag of Words）に直す考えと、よく出る語の重みを下げる TF-IDF の考えが説明でき、`CountVectorizer` と `TfidfVectorizer` を動かせる
- 文章の表をロジスティック回帰に渡して、好き・嫌いのレビューを分類できる。コサイン類似度で、似た文章を探せる
- 日本語は単語の区切りが無いので、文字の n-gram で代えられると分かる。単語の数え方の限界（語順を見ない、意味の近い別の語を区別できない）を言える

## 先に済ませておく回

- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材4 第2回「機械学習とは」
- 教材4 第4回「回帰」
- 教材4 第5回「分類」
- 教材4 第10回「たくさんの列を少なくまとめる（次元削減）」

## 文章を、数にする

これまでの回では、特徴量は最初から数でした（花の寸法、成績の点数など）。しかし、世の中のデータには、レビュー、メール、アンケートの自由記述のような、**文章**がたくさんあります。機械学習のモデルは数しか受け取れないので、文章をそのままは渡せません。**文章を、数の並びに直す**ことが、最初の仕事になります。

この回では、いちばん素朴で、いまでもよく使われる直し方を見ます。

1. 文章を、単語に分ける
2. 単語が何回出てきたかを数える（Bag of Words）
3. どこにでも出る語の重みを下げる（TF-IDF）
4. できた数の表を、第5回「分類」のロジスティック回帰に渡して、文章を分類する
5. 数の並び同士の近さで、似た文章を探す（コサイン類似度）

最後に、このやり方でできないこと（限界）を見ます。

まず、準備をします（`matplotlib-fontja` は、グラフの中で日本語を使うためで、数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

from sklearn.feature_extraction.text import CountVectorizer, TfidfVectorizer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics.pairwise import cosine_similarity
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
```

## 文章を単語に分ける

英語の文章は、単語と単語の間に空白があるので、空白で区切れば単語に分かれます。文字列の `split()` で試します。

```python
print("I like this movie".split())
print("今日は天気がよい".split())
```

英語は `['I', 'like', 'this', 'movie']` の4語に分かれました。日本語は、空白が無いので、`['今日は天気がよい']` と、1つのままです。日本語を単語に分けるには、「今日 / は / 天気 / が / よい」のように、辞書を使って切り分ける**分かち書き**（形態素解析）という処理が要ります。そのためのライブラリがありますが、Colab には最初から入っているとは限らず、使うには `!pip install` が要ります。この回では使いません。代わりに、あとの節で、文字の並びをそのまま数える方法（文字の n-gram）を使います。分かち書きのライブラリに興味があれば、「Python 日本語 形態素解析 ライブラリ」を AI に聞いてみてください。

まず、英語で、数え方の考えを見ます。

## 単語を数える：Bag of Words

4つの短い英語の文章（ここでは**文書**と呼びます）を用意します。

```python
english_docs = [
    "I like this movie",
    "I like this book",
    "This movie is boring",
    "I like the music in this movie",
]
```

`CountVectorizer` は、文書を単語に分けて、**どの文書に、どの単語が何回出たか**を数える道具です（vectorizer は「ベクトルにするもの」、ベクトルは数の並びのことです）。使い方は、第2回「機械学習とは」などと同じ「作って、`fit`」の形で、`fit_transform` は、`fit` と変換を一度にします。

```python
counter = CountVectorizer()
count_matrix = counter.fit_transform(english_docs)   # 文書の数 × 単語の数 の表

words = counter.get_feature_names_out()              # 見つけた単語の一覧
print(words)
print(count_matrix.shape)
```

見つかった単語は9個で、形は `(4, 9)` です（4文書 × 9単語）。`count_matrix` は、0 が多い表を省スペースで持つ形（疎行列）になっているので、`toarray()` で普通の表にして、`DataFrame` で見ます。

```python
print(pd.DataFrame(count_matrix.toarray(), columns=words))
```

1行が1つの文書で、1列が1つの単語です。たとえば最初の文書 "I like this movie" は、`like`、`movie`、`this` の列が 1 で、ほかは 0 です。このように、**語の順番を捨てて、出てきた回数だけを袋に入れたように数える**ので、**Bag of Words**（単語の袋）と呼びます。

気づきにくい点が2つあります。

- 大文字は小文字にそろえられます（`This` と `this` は同じ語）
- 初期設定では、2文字以上の文字（英字や数字など）の並びだけを1つの語として取り出します。1文字だけの語は数えられないので、`I` は表にありません

つまり、文章は、「単語の数」という特徴量の並びになりました。これで、第5回「分類」などで使った、普通の表と同じ形です。

### やってみよう

`CountVectorizer(lowercase=False)` にすると、大文字と小文字が別の語になります。やってみて、単語の数（`shape` の2つ目）がいくつになるか見てください。`10` になるはずです（`This` と `this` が別の語になるため）。見終わったら、元の `CountVectorizer()` に戻して先へ進みます。

## どこにでも出る語の重みを下げる：TF-IDF

単語の回数をそのまま使うと、`this` のような、どの文章にも出てくる語が大きな数になります。ところが、`this` は、文章の中身を見分ける手がかりにはなりません。むしろ、`boring`（つまらない）のような、一部の文書にしか出ない語のほうが、手がかりになります。

そこで、次の2つを掛け合わせます。

- **TF**（Term Frequency）：その文書の中で、その語が何回出たか
- **IDF**（Inverse Document Frequency）：その語が出てくる文書が少ないほど大きく、多いほど小さくなる数

TF が大きく、IDF も大きい語（その文書によく出て、ほかの文書には出ない語）が、大きな値になります。これを **TF-IDF** と呼びます。`TfidfVectorizer` で作れます。

```python
tfidf = TfidfVectorizer()
tfidf_matrix = tfidf.fit_transform(english_docs)

print(pd.DataFrame(tfidf_matrix.toarray(), columns=tfidf.get_feature_names_out()).round(2))
print(dict(zip(tfidf.get_feature_names_out(), tfidf.idf_.round(2).tolist())))   # 各語の IDF
```

1つ目の表で、2行目（"I like this book"）を見ると、`book` が `0.77` と大きく、`this` が `0.40` と小さくなっています。`book` は4文書のうち1つにしか出ず、`this` は全部に出るからです。IDF を見ると、全部の文書に出る `this` は `1.0` で最も小さく、1つにしか出ない `book` や `boring` は `1.92` です。

もう一つ、行ごとに、数の並びの長さが 1 になるように整えられています（各行の2乗の合計が 1 です）。長い文書ほど回数が大きくなってしまうのを、そろえるためです（この整え方は、あとの「コサイン類似度」の節でも関わります）。

なお、IDF の式の細部（scikit-learn は、0 での割り算を避けるための補正と、全部の文書に出る語でも 0 にならないように 1 を足す工夫をしています。`this` が `1.0` なのはそのためです）は、ここでは追いません。「多くの文書に出る語ほど、軽く扱う」と受け取れば十分です。

### やってみよう

`TfidfVectorizer(use_idf=False)` にすると、IDF を掛けない（語の出た回数だけを整える）形になります。やってみて、2行目の `this` と `book` の値が、どう変わるか見てください。2行目では `book`、`like`、`this` が、どれも `0.58` で同じ値になるはずです（IDF を掛けないと、語の珍しさの差が消えます）。見終わったら、`TfidfVectorizer()` に戻します。

## 日本語を数える：文字の n-gram

日本語は、分かち書きをしないと、単語に分けられません。そこで、**文字の n-gram**という方法で代えます。n-gram は、文章の中の「n 文字ずつの並び」を、1文字ずつずらしながら取り出したものです。`ngram_range=(2, 2)` なら、2文字の並びだけを取ります。

```python
char_counter = CountVectorizer(analyzer="char", ngram_range=(2, 2))   # analyzer="char" は、文字を単位にする指定
char_counter.fit(["おいしかった"])
print(char_counter.get_feature_names_out())
```

「おいしかった」から、`おい`、`いし`、`しか`、`かっ`、`った` の5つが取れます（並びは文字の番号の順で、ひらがなではほぼ五十音順です）。単語の辞書が無くても、文字の並びで、文章の特徴を数にできます。`ngram_range=(1, 2)` なら、1文字と2文字の両方を使います。

この方法は、単語として正しく切れているわけではない（「かっ」は単語ではない）、特徴量の数が増えやすい、という弱点があります。それでも、簡単で、日本語の文章でも、そこそこ動きます。

## 文章を分類する：好き・嫌いのレビュー

文字の n-gram で、日本語のレビューを分類してみます。ネットから取ったデータは使わず、その場で、200件の短いレビューを作ります（実際のレビューの代わりの、作り物です）。好きなレビュー（ラベル 1）と嫌いなレビュー（ラベル 0）の言い回しを用意し、組み合わせます。約4分の1は、「また来たいです。でも、量が少なくて不満です」のように、反対の言い回しを先に入れ、**最後に書いたほうの気持ち**をラベルにします。

```python
positive_phrases = ["おいしかった", "とても好きな味です", "また来たいです",
                    "店員さんが親切でした", "量も多くて満足です", "雰囲気が良かったです"]
negative_phrases = ["まずかった", "二度と行きません", "待ち時間が長すぎました",
                    "店員の態度が悪かった", "量が少なくて不満です", "うるさくて落ち着きません"]
fillers = ["昼に行きました。", "友達と行きました。", "雨の日でした。",
           "初めて入りました。", "駅の近くの店です。", ""]

rng = np.random.default_rng(0)
review_texts = []
review_labels = []
for _ in range(200):
    label = int(rng.integers(0, 2))                 # 1 なら好き、0 なら嫌い
    # 好きなら own に好きの言い回し、other に嫌いの言い回しを入れる（嫌いなら逆）
    own, other = (positive_phrases, negative_phrases) if label == 1 else (negative_phrases, positive_phrases)
    sentence = str(rng.choice(own))
    if rng.random() < 0.25:                         # 約4分の1は、反対の言い回しを先に入れる
        sentence = str(rng.choice(other)) + "。でも、" + sentence
    review_texts.append(str(rng.choice(fillers)) + sentence + "。")
    review_labels.append(label)

reviews = pd.DataFrame({"text": review_texts, "label": review_labels})
print(reviews.head(6).to_string())
print(reviews["label"].value_counts())
```

先頭の6件を見ると、「友達と行きました。店員さんが親切でした。」（1）や、「また来たいです。でも、量が少なくて不満です。」（0）のようなレビューが並んでいます。ラベルは 1 が101件、0 が99件です。

第5回「分類」と同じく、練習用と確かめ用に分けます。そして、`make_pipeline` で、文章を数に直す `TfidfVectorizer` と、`LogisticRegression` を1本につなぎます（第10回「たくさんの列を少なくまとめる（次元削減）」でも使いました）。つなぐと、文章を渡すだけで、数への変換から予想まで、まとめてできます。

```python
text_train, text_test, label_train, label_test = train_test_split(
    reviews["text"], reviews["label"], test_size=0.3, random_state=0, stratify=reviews["label"]
)

review_model = make_pipeline(
    TfidfVectorizer(analyzer="char", ngram_range=(1, 2)),   # 文字の1〜2文字の並びを TF-IDF にする
    LogisticRegression(max_iter=1000),
)
review_model.fit(text_train, label_train)   # 練習用だけで学習する

print("練習用の正解率：", round(review_model.score(text_train, label_train), 3))
print("確かめ用の正解率：", round(review_model.score(text_test, label_test), 3))
```

パイプラインにしておくと、`fit` のとき、`TfidfVectorizer` が数える文字の並びの一覧と IDF も、練習用だけから決まります。分ける前の全部の文章で `TfidfVectorizer` の `fit` をすると、確かめ用にしか出ない文字の並びや、確かめ用を含めた IDF が練習の側に入り込みます。第7回「過学習と正則化」の `StandardScaler` と同じ、データの漏れの話です。

練習用が `0.936`、確かめ用が `0.917` です。確かめ用は60件なので、1件の違いで `0.017` ほど変わります。「でも」を含む、紛らわしいレビューがあるため、100% にはなりません。

新しい文章を渡して、予想させます。`predict_proba` は、第5回「分類」で見た、確率を返すメソッドです（列は、`[嫌い(0)の確率, 好き(1)の確率]` の順です）。

```python
new_texts = ["とてもおいしかったです", "待ち時間が長くて、まずかった", "量が多くて、また来たいです", "今日は雨でした"]
print(review_model.predict(new_texts))
print(review_model.predict_proba(new_texts).round(3))
```

予想は `[1 0 1 1]` です。最初の3つは妥当ですが（好きの確率は `0.87`、`0.123`、`0.633`）、4つ目の「今日は雨でした」は、好きでも嫌いでもない文章なのに、好きの確率が `0.644` で、「好き」と予想されています。このモデルは、学習したのが「好き」と「嫌い」の2種類だけなので、どちらかには入れてしまいます。確率が 0.5 に近いときは、自信が無いと読むほうが安全です。

モデルは、どの n-gram を手がかりにしているのでしょうか。ロジスティック回帰の係数（`coef_`）が大きい（プラス）ほど「好き」の手がかり、小さい（マイナス）ほど「嫌い」の手がかりです。

```python
vectorizer = review_model.named_steps["tfidfvectorizer"]      # パイプラインの中の部品を取り出す
classifier = review_model.named_steps["logisticregression"]
gram_names = vectorizer.get_feature_names_out()
coefficients = classifier.coef_[0]
print(len(gram_names))

order = np.argsort(coefficients)                       # 係数の小さい順
picked = np.concatenate([order[:8], order[-8:]])       # 小さい8個と大きい8個を、1つの並びにつなげる
fig, ax = plt.subplots(figsize=(6, 5))
ax.barh([gram_names[i] for i in picked], coefficients[picked],
        color=["tab:red" if coefficients[i] < 0 else "tab:blue" for i in picked])
ax.axvline(0, color="gray", linewidth=0.6)
ax.set_xlabel("係数（プラスは「好き」、マイナスは「嫌い」の手がかり）")
ax.set_title("モデルが手がかりにした文字の並び")
plt.show()
```

特徴量（n-gram）の数は `187` です。図の下側（赤）には、`まず`・`ずか`（「まずかった」の一部）や `せん`・`ませ`（「行きません」「落ち着きません」の一部）、`度` など、嫌いのレビューの言い回しの一部が並びます。上側（青）には、`おい`・`いし`・`しか`（「おいしかった」の一部）や `満足`・`多く` が並びます。単語に分けていなくても、言い回しの一部が、手がかりとして拾われていることが分かります（作り物のデータなので、決まった言い回しがはっきり効いています。実際のレビューは、もっとばらつきます）。

### やってみよう

`TfidfVectorizer` を `CountVectorizer` に替えて（`analyzer="char", ngram_range=(1, 2)` は同じ）、確かめ用の正解率を見てみましょう。このデータでは `0.933` になり、TF-IDF の `0.917` より1件分だけ高くなります。1件の違いなので、どちらが良いとは言えません。いつも TF-IDF のほうが良いとは限らないので、使うデータで試して決めます。試したら、元に戻します。

## 似た文章を探す：コサイン類似度

文章が数の並び（ベクトル）になったので、**2つの文章がどのくらい似ているか**を、数で測れます。よく使うのが**コサイン類似度**です。2つの数の並びの「向き」が、どのくらい同じかを測ります。同じ向きなら `1`、まったく重ならないなら `0` です（回数や TF-IDF のように、マイナスの数が無いときは、0 から 1 の間に入ります）。「向き」を見るので、文章の長さの違いに左右されにくくなります。

計算は、`2つの内積 ÷ (それぞれの長さの積)` です（内積は、同じ位置の数を掛けて足したもの、長さは、2乗の合計の平方根です。コードでは、内積を `@` で書きます。第7回「過学習と正則化」で出てきた記号です）。最初の2つの文書で、手で計算します。

```python
a = count_matrix.toarray()[0]   # "I like this movie" の数の並び
b = count_matrix.toarray()[1]   # "I like this book" の数の並び

inner = a @ b                              # 内積：共通の語（like と this）の分で 2
length_a = np.sqrt(a @ a)                  # a の長さ
length_b = np.sqrt(b @ b)
print(inner, round(float(length_a), 3), round(float(length_b), 3))
print(round(float(inner / (length_a * length_b)), 3))
```

内積は `2`、長さはどちらも `1.732`（3の平方根）で、`2 ÷ (1.732 × 1.732) = 0.667` です。`sklearn` の `cosine_similarity` を使うと、全部の組をまとめて出せます。

```python
print(cosine_similarity(count_matrix).round(2))   # 回数のベクトル
print(cosine_similarity(tfidf_matrix).round(2))   # TF-IDF のベクトル
```

1つ目の表（回数）では、文書0と文書1の類似度は `0.67` で、手で求めた値と一致します。文書0と文書3は `0.71` で、最も似ています。2つ目の表（TF-IDF）では、同じ組が `0.5` と `0.52` に下がっています。`this` や `like` のような、どこにでもある語の分が減って、共通の語の効きが小さくなったからです。対角線（自分自身との類似度）は、どちらも `1` です。TF-IDF の行は、長さがすでに 1 に整えられているので、内積がそのままコサイン類似度になります。

### やってみよう

`english_docs` の文書0（"I like this movie"）と、文書2（"This movie is boring"）の類似度を、上の2つの表から読み取ってみましょう（回数では `0.58`、TF-IDF では `0.4` のはずです）。共通の語は何か、なぜ TF-IDF のほうが小さいか、考えてみてください。

## 実例：よくある質問（FAQ）を探す

実例です。お店の「よくある質問」が6つあり、お客さんの質問文に、いちばん近い項目を探して、答えのページへ案内します。データは、その場で作ります（作り物です）。FAQ の項目と質問文を、文字の n-gram の TF-IDF にして、コサイン類似度で比べます。

```python
faq_titles = [
    "荷物が届くまでの日数を知りたい",
    "商品を返品したときの返金について",
    "パスワードを忘れたときの再設定の方法",
    "支払い方法（クレジットカードなど）の一覧",
    "注文のキャンセルのしかた",
    "ポイントの貯め方と使い方",
]
questions = ["荷物は何日で届きますか", "返品したらお金は戻りますか", "パスワードを忘れました",
             "クレジットカードで払えますか", "今日の天気はどうですか"]

faq_vectorizer = TfidfVectorizer(analyzer="char", ngram_range=(2, 3))
faq_matrix = faq_vectorizer.fit_transform(faq_titles)       # FAQ で単語（n-gram）の辞書と IDF を決める
question_matrix = faq_vectorizer.transform(questions)       # 質問文は、同じ辞書で数にする（fit しない）

similarity = cosine_similarity(question_matrix, faq_matrix)  # 質問の数 × FAQ の数
for question, row in zip(questions, similarity):
    best = int(row.argmax())
    if row[best] < 0.1:                                       # 近いものが無いときは、案内しない
        print(f"{question} → 該当なし（最大の類似度 {row[best]:.2f}）")
    else:
        print(f"{question} → {faq_titles[best]}（類似度 {row[best]:.2f}）")
```

結果は、「荷物は何日で届きますか」が「荷物が届くまでの日数を知りたい」へ（`0.19`）、「返品したらお金は戻りますか」が返金の項目へ（`0.43`）、「パスワードを忘れました」が再設定の項目へ（`0.62`）、「クレジットカードで払えますか」が支払い方法の項目へ（`0.59`）、案内されます。「今日の天気はどうですか」は、どの FAQ とも共通の2〜3文字の並びが無く、類似度が `0.00` なので、「該当なし」になりました。

見てほしい点が3つあります。

- 質問文は、`fit` ではなく `transform` だけで数にします。辞書と IDF は、FAQ から決めたものを使います。
- 1つ目の質問は、正しい項目に当たってはいますが、類似度が `0.19` と低めです。質問は「届きますか」、FAQ は「届くまで」で、言い回しが少し違い、共通の文字の並びが少ないからです。数え方が、文字の並びに頼っていることの表れです。
- 「0.1 より小さければ該当なし」のしきい値は、この例のために決めた値です。実際には、使うデータで試して決めます。

## 単語の数え方の限界

ここまでの方法は、簡単で、ある程度は役に立ちます。しかし、限界もあります。

**限界1：語の順番を見ない。** 次の3つの文書で、文書0と文書1は、語の順番が違うだけで、意味は逆です（噛んだ側が入れ替わっています）。

```python
order_docs = ["the dog bites the man", "the man bites the dog", "the dog chased the cat"]
order_matrix = CountVectorizer().fit_transform(order_docs)
print(cosine_similarity(order_matrix).round(2))
```

文書0と文書1の類似度は `1.0` です。Bag of Words は、順番を捨てているので、2つの数の並びがまったく同じになるためです。文書0と文書2は、`0.71` です。意味の逆の文書のほうが、似ていると判定されました。

**限界2：意味が近くても、違う語は別物として数える。** 日本語の例で見ます。「美味しい」と「うまい」は、ほぼ同じ意味です。

```python
meaning_docs = ["このラーメンは美味しい", "この麺はうまい", "このラーメンは高い"]
meaning_matrix = TfidfVectorizer(analyzer="char", ngram_range=(1, 2)).fit_transform(meaning_docs)
print(cosine_similarity(meaning_matrix).round(2))
```

文書0と文書1（ほぼ同じ意味）の類似度は `0.15` と低く、文書0と文書2（「美味しい」と「高い」で、気持ちが違う）は `0.59` と高くなりました。「このラーメンは」という共通の文字の並びがあるからです。数えているのは、言葉の**見た目（並び）**で、意味ではないのです。

このほかにも、同じ語でも、文脈で意味が変わる（「かける」など）、「おいしくない」のような否定を、うまく扱えないことがある、といった限界があります。

では、今の言語モデル（チャットで使う AI など）は、どうなっているのでしょうか。それは、この回の「単語を数える」やり方とは、別のやり方です。この回では中身に立ち入りません。教材5「ディープラーニングの基本と AI の使い方」の第1部に、第11回「文章をベクトルにする」、第15回「大規模言語モデルの仕組み」という題名の回があります。興味があれば、そちらを見てください。この回で身につけた、文章を数の並びにして、分類や検索に使う、という見方は、そこを読むときの手がかりになるはずです。

なお、文字列を切る・探す・置き換える処理（正規表現）に興味があれば、教材1 第2部 第1回「文字列の処理と正規表現」もあります（この回の前提ではありません）。

## 例題

### 問1（コードを少し変える）

次のコードは、`english_docs` の単語を、1語ずつ数えます（9個です）。動かしたあと、下の空のセルで、`ngram_range=(1, 2)` を指定して（1語と、続く2語の組の、両方を数える）、特徴量の数と、最初の5個を表示してください。

```python
print(len(CountVectorizer().fit(english_docs).get_feature_names_out()))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。scikit-learn の CountVectorizer で、ngram_range=(1, 2) を指定して、特徴量の数と最初の5個の名前を表示したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、`english_docs` の IDF を表示します（`book` と `boring` は、どちらも `1.92` です）。動かしたあと、下の空のセルで、`english_docs` に `"this book is long"` と `"this book is dull"` の2文書を足して、同じ表示をしてください。`book` と `boring` の IDF は、それぞれどうなりますか。なぜですか。

```python
idf_tool = TfidfVectorizer().fit(english_docs)
print(dict(zip(idf_tool.get_feature_names_out(), idf_tool.idf_.round(2).tolist())))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。TfidfVectorizer の IDF が、文書を足すと、どう変わるかを確かめたいです。答えは言わずに、ヒントを 1 つだけください。」

### 問3（自分で書く）

本文のレビュー（`text_train`、`text_test`、`label_train`、`label_test`）を使い、`TfidfVectorizer(analyzer="char", ngram_range=...)` の `ngram_range` を `(1, 1)`、`(2, 2)`、`(2, 3)` にしたときの、練習用と確かめ用の正解率を表示してください（`make_pipeline` と `LogisticRegression(max_iter=1000)` を使います）。確かめ用の正解率に、違いはありますか。違いがあっても無くても、その結果から言えることを答えてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。TfidfVectorizer の ngram_range をいくつか変えながら、make_pipeline で LogisticRegression につないで、練習用と確かめ用の正解率を表示したいです。答えは言わずに、for 文の形のヒントを 1 つだけください。」

### 問4（自分で書く）

3つの英語の文書 `"Alice thanked Bob"`、`"Bob thanked Alice"`、`"Alice thanked Carol"` を、`CountVectorizer` で数にして、3つの文書の間のコサイン類似度の表を表示してください。文書0と文書1の類似度は、いくつですか。それは、Bag of Words のどんな限界を表していますか。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。3つの英語の文書を CountVectorizer で数にして、cosine_similarity で、文書どうしの類似度の表を出したいです。答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- 文章は、そのままでは機械学習に渡せない。単語に分けて数える（Bag of Words）と、数の表になる。語の順番は捨てられる
- TF-IDF は、どの文書にも出る語の重みを下げ、一部にしか出ない語を目立たせる。いつも回数より良いとは限らないので、試して決める
- 日本語は、分かち書きをするか、文字の n-gram で代える。数の表にしたあとは、第5回「分類」のロジスティック回帰や、コサイン類似度（似た文章探し）がそのまま使える
- 数えているのは言葉の見た目なので、語の順番や、意味の近さは扱えない。今の言語モデルは、これとは別のやり方を使う

## 解答

### 問1の解答

```python
bigram_counter = CountVectorizer(ngram_range=(1, 2))
bigram_counter.fit(english_docs)
names = bigram_counter.get_feature_names_out()
print(len(names))
print(names[:5])
```

特徴量は `18` 個になります（1語だけのときは9個でした）。最初の5個は `['book' 'boring' 'in' 'in this' 'is']` です。`in this` のような、2語の組が加わりました。語の組を数えると、「語の順番」を少しだけ、数に入れられます。そのかわり、特徴量が増えます。

### 問2の解答

```python
more_docs = english_docs + ["this book is long", "this book is dull"]
idf_tool2 = TfidfVectorizer().fit(more_docs)
print(dict(zip(idf_tool2.get_feature_names_out(), idf_tool2.idf_.round(2).tolist())))
```

`book` は `1.92` から `1.56` に下がり、`boring` は `1.92` から `2.25` に上がります。`book` は、出てくる文書が1つから3つに増えたので、「どこにでも出る語」に近づき、重みが下がりました。`boring` は、出てくる文書は1つのままですが、全体の文書が4つから6つに増えたので、相対的に珍しくなり、重みが上がりました。IDF は、語そのものではなく、**集めた文書全体**によって決まる値です。

### 問3の解答

```python
for gram_range in [(1, 1), (2, 2), (2, 3)]:
    gram_model = make_pipeline(
        TfidfVectorizer(analyzer="char", ngram_range=gram_range),
        LogisticRegression(max_iter=1000),
    )
    gram_model.fit(text_train, label_train)
    print(gram_range, round(gram_model.score(text_train, label_train), 3), round(gram_model.score(text_test, label_test), 3))
```

出力は、`(1, 1) 0.936 0.917`、`(2, 2) 0.943 0.917`、`(2, 3) 0.95 0.917` です（左が練習用、右が確かめ用）。練習用は、文字の並びが長いほど少し上がりますが、確かめ用は、どれも `0.917` で、違いはありません。確かめ用は60件で、1件の違いが `0.017` ほどなので、この3つの間に差があるとは言えません。言えるのは、この作り物のデータでは、どの長さでも、同じくらいの精度で分類できた、ということです（本物のレビューでは、差が出ることがあります）。

### 問4の解答

```python
name_docs = ["Alice thanked Bob", "Bob thanked Alice", "Alice thanked Carol"]
name_matrix = CountVectorizer().fit_transform(name_docs)
print(cosine_similarity(name_matrix).round(2))
```

出力は次の表です。

```text
[[1.   1.   0.67]
 [1.   1.   0.67]
 [0.67 0.67 1.  ]]
```

文書0と文書1の類似度は `1.0` です。誰が誰に感謝したかは逆なのに、同じ語が同じ回数出ているので、数の並びがまったく同じになります。Bag of Words が、語の順番を見ない、という限界の例です。

次の回：第12回「画像を数として扱う」
