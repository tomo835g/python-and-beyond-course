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

# 教材12「つながりを分析する」第8回　言葉のつながり

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/12_network/08_word_network.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 短い文の集まりを言葉に分けて、「同じ文に一緒に出た言葉」の組を数え、言葉のネットワーク（共起ネットワーク）を作れる
- 回数だけでなく、関係の強さ（Jaccard 係数）で線を選び、しきい値や言葉の選び方で図がどう変わるかを確かめられる
- 中心にある言葉（第5回）と言葉のグループ（第6回）から話題のまとまりを読み、図から言えることと言えないことを分けられる

## 先に済ませておく回

- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材12 第1回「この教材での AI の使い方」
- 教材12 第2回「ネットワークとは」
- 教材12 第3回「データからネットワークを作る」
- 教材12 第4回「ネットワークを描く」
- 教材12 第5回「中心にいるのは誰か」
- 教材12 第6回「グループを見つける」

教材11 第10回「自由記述をまとめる」を読んでいると、日本語を言葉に分ける部分が分かりやすくなります。読んでいなくても、この回だけで最後まで進められます。

## この回で作るもの

授業の感想や商品の口コミのような、短い文がたくさんあるとき、どんな話題が語られているかを知りたくなります。1件ずつ読むのは大変なので、**同じ文に一緒に出てくる言葉**に注目します。「課題」と「量」が何度も一緒に出てくるなら、そこに話題のまとまりがありそうです。言葉を点、一緒に出たことを線にすれば、第2回「ネットワークとは」からの道具が、そのまま使えます。これを**共起ネットワーク**と言います。

教材11 第10回「自由記述をまとめる」では、自由記述を人が読んで、分けて、数える進め方を扱い、「よく一緒に出る言葉」を数えるところまで進みました。この回は、その先の、**ネットワークとして描いて、中心やグループを読む**ところに絞ります。

この回の感想の文は、実在の文章ではなく、この回の中で乱数を使って作ります。数値は、この回の作り物のデータの上での結果で、実際の授業の感想について言えることではありません。

## 準備

図の中で日本語を使うために `matplotlib-fontja` を、日本語を言葉に分けるために `janome` を入れます（数秒から数十秒かかることがあります）。第4回「ネットワークを描く」と同じく、ネットワークのラベルには `font_family` を指定します。

```python
!pip install matplotlib-fontja janome
```

```python
import math
import random
from collections import Counter
from itertools import combinations

import matplotlib.pyplot as plt
import matplotlib_fontja   # 図で日本語を表示するため
import networkx as nx
import pandas as pd
from janome.tokenizer import Tokenizer   # 日本語を言葉に分ける

jp_font = plt.rcParams["font.family"][0]   # 第4回「ネットワークを描く」と同じ、日本語の書体の名前
```

`Counter` は、数え上げの道具です（教材1 第1部 第5回「辞書と集合」の辞書の仲間で、言葉の出た回数を数えるのに便利です）。`combinations` は、リストから2つずつ選ぶ組み合わせを順に出します。どちらも、使うところで説明します。

## 元の文を読む

授業の感想を120件、作ります。「課題」「説明」「先生」「試験」の4つの話題があり、1件は、そのどれかの話題を中心に、30% の確率で別の話題もひとこと足し、40% の確率で「授業全体」の感想も足します。実際の感想の集まりを真似た、**わざと単純な作り物**です。

```python
topics = {
    "課題": (["課題", "宿題", "レポート", "締切", "量", "提出"],
             ["多くて大変でした", "難しかったです", "厳しかったです", "きつかったです"]),
    "説明": (["説明", "資料", "スライド", "板書", "例"],
             ["わかりやすかったです", "丁寧でした", "見やすかったです", "わかりにくかったです"]),
    "先生": (["先生", "教員", "質問", "雰囲気", "対応"],
             ["親切でした", "優しかったです", "話しやすかったです", "明るかったです"]),
    "試験": (["試験", "テスト", "範囲", "復習", "形式"],
             ["不安です", "心配です", "広かったです", "厳しかったです"]),
}
general = ["全体として、授業は楽しかったです", "授業の内容は興味深かったです", "授業に出てよかったです"]

def make_clause(topic, rng):
    """話題の言葉を2つ選んで、1つの句にする"""
    nouns, evaluations = topics[topic]
    first, second = rng.sample(nouns, 2)     # 重ならないように2つ選ぶ
    return first + "と" + second + "が" + rng.choice(evaluations)

def make_sentences(n, seed):
    rng = random.Random(seed)
    names = list(topics)
    sentences = []
    for _ in range(n):
        main = rng.choice(names)
        parts = [make_clause(main, rng)]
        if rng.random() < 0.3:                       # 別の話題も足す
            others = [t for t in names if t != main]
            parts.append(make_clause(rng.choice(others), rng))
        if rng.random() < 0.4:                       # 授業全体の感想も足す
            parts.append(rng.choice(general))
        rng.shuffle(parts)
        sentences.append("。".join(parts) + "。")
    return sentences

sentences = make_sentences(120, 0)
print(len(sentences))
for s in sentences[:5]:
    print(s)
```

`topics` は、話題ごとに「言葉のリスト」と「評価のリスト」を組にした辞書です。`random.Random(seed)` は、`seed` を決めた乱数の道具を1つ作ります（`seed` が同じなら、毎回同じ文ができます。教材1 第1部 第9回「ライブラリを使う」の `random.seed` と同じ考え方です）。`rng.sample(リスト, 2)` は重ならないように2つ選び、`rng.choice(リスト)` は1つ選び、`rng.shuffle(リスト)` は順番を混ぜます。`"。".join(parts)` は、リスト `parts` の文字列を、間に「。」をはさんで1つにつなげます。`[t for t in names if t != main]` は、リスト内包表記で、「`names` の中から `main` と違うものだけを集めたリスト」を作っています（`for` 文でリストに足していく書き方を、1行にしたものです）。

`120` のあとに、5件の文が出ます。「復習と試験が広かったです。」「雰囲気と質問が優しかったです。全体として、授業は楽しかったです。」のような文です。日本語としては少し不自然な文もありますが、練習には十分です。1件の感想には、「。」で区切られた文が2つ、3つ入ることもありますが、この回では**1件の感想を1つの「文」として**数えます（「同じ文に出た」は「同じ感想に出た」という意味です）。1文ずつに区切って数える方法もあり、区切り方でも結果は変わります。「宿題」と「課題」、「先生」と「教員」、「試験」と「テスト」のように、**同じ意味を別の書き方で書いた言葉**も、わざと混ぜてあります。

実際のデータでも、数える前に、**まず元の文を読む**ことが大切です。どんな書き方があるか、どんな言葉が目立つかが分かり、あとで図を読むときの手がかりになります。

### やってみよう

`sentences[:5]` を `sentences[5:10]` に変えて、別の5件を読んでみましょう。「わかりにくかったです」のような、良くない感想も混ざっているか、探してみてください。

## 文を言葉に分ける

数える前に、文を言葉に分けます。日本語は言葉の区切りが無いので、`janome` で分かち書きにします（教材11 第10回「自由記述をまとめる」と同じ道具です）。`Tokenizer().tokenize(文)` が言葉（形態素）を順に出し、それぞれ `surface`（文に出てきた形）、`base_form`（辞書の基本の形）、`part_of_speech`（品詞）を持っています。

ここでは、名詞・動詞・形容詞だけを残し、基本の形にそろえる関数を作ります。「が」「です」などは、数えても話題が分からないからです。さらに、2つの調整を足します。

- **ストップワード** `stop`：話題を表さない言葉を除く（どんな文にも出る「する」「できる」など）。数えて決めることも、読んで決めることもあります
- **表記ゆれ** `fix`：「教員」と「先生」のように、同じ意味の別の書き方を、1つにそろえる

```python
tk = Tokenizer()

def tokenize(text, stop=(), fix=None):
    """文を言葉に分けて、名詞・動詞・形容詞の基本の形のリストを返す"""
    if fix is None:
        fix = {}
    words = []
    for token in tk.tokenize(text):
        pos = token.part_of_speech.split(",")        # 品詞は「名詞,一般,*,*」のようにコンマ区切り
        if pos[0] in ["名詞", "動詞", "形容詞"] and pos[1] not in ["非自立", "代名詞", "数", "接尾"]:
            word = token.base_form
            word = fix.get(word, word)               # fix に載っていれば、そろえた言葉に置き換える
            if word not in stop:
                words.append(word)
    return words

print(sentences[1])
print(tokenize(sentences[1]))
```

`fix.get(word, word)` は、辞書 `fix` に `word` があればその値を、無ければ `word` のままを返す書き方です（教材1 第1部 第5回「辞書と集合」）。`stop=()` と `fix=None` は、何も指定しなければ「除かない」「そろえない」という意味です。

`['雰囲気', '質問', '優しい', '全体', '授業', '楽しい']` と出ます。「優しかっ」ではなく、基本の形の「優しい」になっています。「全体」は、どの話題の言葉でもないので、ストップワードにしたくなります。実際のデータでは、何度か試して、`stop` と `fix` を決めます。ここでは、次のようにします。

```python
stop = ["する", "できる", "なる", "全体", "出る"]          # 話題を表さない言葉
fix = {"教員": "先生", "テスト": "試験", "宿題": "課題"}    # 表記ゆれをそろえる

docs = [tokenize(s, stop, fix) for s in sentences]      # 文ごとの、言葉のリスト
docs_raw = [tokenize(s, stop) for s in sentences]       # 比べるための、表記ゆれをそろえない版

print(docs[:3])
print(sum(1 for d in docs_raw if "先生" in d), sum(1 for d in docs if "先生" in d))
```

`[... for s in sentences]` は、さきほどと同じリスト内包表記で、「`sentences` の1つ1つ `s` について `tokenize(s, stop, fix)` を計算して、リストに集める」という意味です。`sum(1 for d in docs if "先生" in d)` は、条件に合う文ごとに1を足して、合計を出しています（条件に合う文の数を数える書き方です）。

「先生」が出る文は、そろえる前は `20` 件、「教員」を「先生」にそろえたあとは `32` 件です。そろえないと、同じ意味の言葉が2つに割れて、数が少なく見えます。

### やってみよう

`stop` に `"授業"` を足して、`tokenize(sentences[1], stop + ["授業"], fix)` を動かしてみましょう。「授業」が消えます。ただし、**ストップワードの決め方で、あとの図が変わります**。この回の後半で、実際に確かめます。

## 一緒に出た言葉の組を数える

各文について、「同じ文に一緒に出た言葉の組」を数えます。1つの文に同じ言葉が2回出ても1回と数えたいので、`set` で重複を除きます（教材1 第1部 第5回「辞書と集合」）。組は `(a, b)` と `(b, a)` が別物にならないように、並べ替えてからつくります。あとで別のデータでも使うので、関数にしておきます。

```python
def count_words(docs):
    """言葉が出た文の数と、2つの言葉が一緒に出た文の数を数える"""
    word_count = Counter()    # その言葉が出た文の数
    pair_count = Counter()    # その2つの言葉が一緒に出た文の数
    for words in docs:
        unique_words = sorted(set(words))          # 重複を除いて、並びをそろえる
        word_count.update(unique_words)
        for pair in combinations(unique_words, 2):
            pair_count[pair] += 1
    return word_count, pair_count

word_count, pair_count = count_words(docs)
print(len(docs), len(word_count), len(pair_count))
print(word_count.most_common(5))
print(pair_count.most_common(5))
```

`.update(リスト)` は、リストの言葉を1つずつ数に足します。`most_common(5)` は、多い順に5つを出します。

文は120件、言葉は `37` 種類、一緒に出た組は `434` 通りです。もっとも多く出た言葉は「授業」で `51` 件（文の約 `43%`）、次が「試験」「先生」です。一緒に出た組の多い順は、「授業」と「楽しい」が `22` 回、「授業」と「試験」が `17` 回、「授業」と「雰囲気」が `15` 回…と続きます。

「授業」が上位に並ぶのは、「授業全体」の感想が、どの話題の文にも、ランダムに足されるからです。**よく出る言葉は、何と組んでも、組になる回数が多くなる**ことを、覚えておいてください。この性質が、次の節以降で効いてきます。

### やってみよう

`pair_count.most_common(5)` を `pair_count.most_common(15)` に変えて、「授業」を含まない組が、いくつ入っているかを数えてみましょう。

## 回数で線を作る

組の回数が `min_count` 以上のものを線にして、ネットワークにします。第3回「データからネットワークを作る」と同じく、線の一覧を `add_edge` で足していきます。あとで使う「一緒に出る割合」も、線の属性として入れておきます。

その割合が **Jaccard 係数**です。「言葉 a が出た文」と「言葉 b が出た文」を考えて、`両方に出た文の数 ÷ どちらかに出た文の数` で計算します。0 から 1 までの値で、1 なら、いつも一緒に出ます。くわしくは次の節で扱います。

```python
def build_word_graph(pair_count, word_count, min_count=1, min_jaccard=0):
    """回数と Jaccard 係数がしきい値以上の組を線にして、言葉のネットワークを作る"""
    g = nx.Graph()
    for (a, b), c in pair_count.items():
        jaccard = c / (word_count[a] + word_count[b] - c)    # 両方 ÷ どちらか
        if c >= min_count and jaccard >= min_jaccard:
            g.add_edge(a, b, count=c, jaccard=jaccard)
    return g

g_count = build_word_graph(pair_count, word_count, min_count=5)    # 回数だけで選ぶ
print(g_count.number_of_nodes(), g_count.number_of_edges(), nx.number_connected_components(g_count))

degrees = pd.Series(dict(g_count.degree)).sort_values(ascending=False)
print(degrees.head(5))
```

「どちらかに出た文の数」は `word_count[a] + word_count[b] - c` です。両方に出た文を2回数えているので、1回分を引きます。`pd.Series(dict(g_count.degree))` は、点ごとの次数を、言葉を名前にした1列の表にして、多い順に並べています。

回数が5以上の組だけで、言葉 `35` 個、線 `79` 本、連結成分は `1` 個です。次数は、「授業」が `22`、「課題」が `13`、「試験」が `12`、「先生」が `10` と続きます。「授業」は、ほかの34個の言葉のうち22個とつながっています。「授業」は、**どの話題とも組になる回数が多い**ので、回数だけで線を選ぶと、すべてをつなぐ中心になってしまいます。これは、授業全体の感想を、どの話題の文にもランダムに足したために起きたことで、「授業」が話題の中心という意味ではありません。

### やってみよう

`min_count=5` を `min_count=8` に変えて、言葉と線の数がどう変わるかを見てみましょう。言葉が `35` 個から `26` 個に、線が `79` 本から `31` 本に減ります。回数のしきい値を上げると、少数の言葉だけが残ります。

## 関係の強さで線を選ぶ

「授業」と「課題」は、一緒に出た文が11件あります。ところが、「授業」は51件、「課題」は27件の文に出ているので、**無関係でも、これくらいは一緒に出ます**。「授業」は120件中51件、「課題」は120件中27件に出ています。2つの言葉の出方が無関係なら、両方が出る文は、120 × (51÷120) × (27÷120) で、約11.5 件になる計算だからです。回数だけで見ると、よく出る言葉どうしがつながってしまいます。

そこで、回数だけでなく、**それぞれの言葉が出た文の数も考えに入れた値**で選びます。使うのは、次の2つです。

- **Jaccard 係数**：`両方に出た文の数 ÷ どちらかに出た文の数`。0 から 1。1 なら、いつも一緒に出る。よく出る言葉は、分母（どちらかに出た文）が大きくなるので、組になる回数が多いだけでは値が大きくならない
- **PMI（点ごとの相互情報量）**：`log2（両方に出る割合 ÷ 無関係だと考えたときに両方に出る割合）`。0 なら、無関係な場合と同じくらい。正なら、無関係な場合より、よく一緒に出る。負（マイナス）なら、無関係な場合より、一緒に出にくい。`log2` は、2を何乗すると、その数になるかを表す関数です（`math.log2` で計算できます）。**めったに出ない言葉の組は、値が大きくなりやすい**ので、回数が少ない組を除いてから使います。この回では、見て比べるだけにして、線の選び方には Jaccard 係数を使います

2つを、いくつかの組で計算して、並べてみます。

```python
n_docs = len(docs)

def pair_stats(a, b):
    """2つの言葉の、一緒に出た回数・Jaccard 係数・PMI を、辞書で返す"""
    pair = tuple(sorted([a, b]))
    c = pair_count[pair]
    jaccard = c / (word_count[a] + word_count[b] - c)
    pmi = math.log2(c * n_docs / (word_count[a] * word_count[b]))
    return {"言葉1": a, "言葉2": b, "回数": c, "Jaccard": round(jaccard, 2), "PMI": round(pmi, 2)}

pairs = [("授業", "課題"), ("授業", "楽しい"), ("課題", "多い"), ("多い", "大変"), ("先生", "質問")]
print(pd.DataFrame([pair_stats(a, b) for a, b in pairs]))
```

結果は、次のようになります。

| 言葉1 | 言葉2 | 回数 | Jaccard | PMI |
|---|---|---|---|---|
| 授業 | 課題 | 11 | 0.16 | -0.06 |
| 授業 | 楽しい | 22 | 0.43 | 1.23 |
| 課題 | 多い | 9 | 0.27 | 1.42 |
| 多い | 大変 | 15 | 1.00 | 3.00 |
| 先生 | 質問 | 11 | 0.27 | 1.04 |

「授業」と「課題」は、11回と回数は多いのに、PMI はほぼ0（`-0.06`）です。無関係な場合と同じくらいしか一緒に出ていない、ということです。「多い」と「大変」は、どちらも15件で、15件とも同じ文に出ているので、Jaccard 係数は1、PMI は3です。回数は「授業」と「課題」より少ないのに、強い関係を示しています。

PMI の弱点も、このデータで見えます。「丁寧」と「資料」は、一緒に出たのが3件だけですが、どちらもあまり出ない言葉なので、PMI は `2.58` と、「多い」と「大変」（15件で `3.00`）に近い値になります（`pair_stats("丁寧", "資料")` で確かめられます）。3件なら、偶然でも起こりえます。そのため、PMI は回数が少ない組を除いてから使います。Jaccard 係数は、このような組では `0.2` くらいにとどまります。

では、回数が3以上で、Jaccard 係数が `0.2` 以上の組だけを線にしてみます。`0.2` は、ここでは見やすさで決めた値で、正解のしきい値ではありません。しきい値を変えた結果は、あとで比べます。

```python
g_j = build_word_graph(pair_count, word_count, min_count=3, min_jaccard=0.2)
print(g_j.number_of_nodes(), g_j.number_of_edges(), nx.number_connected_components(g_j))

top = pd.Series(dict(g_j.degree)).sort_values(ascending=False)
print(top.head(5))
```

言葉 `35` 個、線 `49` 本、連結成分は `3` 個です。回数だけで選んだとき（線 `79` 本、連結成分 `1` 個）より線が減り、いくつかのまとまりに分かれました。次数は「試験」と「先生」が `7`、「授業」が `6` で、「授業」だけが突出することは無くなりました。

### やってみよう

`pair_stats("課題", "量")` と `pair_stats("課題", "締切")` を動かして、回数と Jaccard 係数を比べてみましょう。「課題」と「量」は、同じ話題の言葉なのに、回数も Jaccard 係数もそれほど大きくありません。理由は、この回のデータでは、1件の感想が、話題の言葉を6つの中から2つだけ選んで作られているからです。

## 描く

図に描きます。第4回「ネットワークを描く」と同じく、点の大きさ、線の太さ、ラベルに意味を持たせます。ここでは、**点の大きさはその言葉が出た文の数、線の太さは線の属性の値**にします。線の太さに使う属性（`count` か `jaccard`）は、関数に渡します。

```python
def draw_words(g, word_count, ax, width_key, width_scale, colors="lightyellow", seed=0):
    """言葉のネットワークを描く。点の大きさは出た文の数、線の太さは width_key の値"""
    pos = nx.spring_layout(g, k=0.2, weight=width_key, seed=seed)   # seed を固定する
    sizes = [100 + 25 * word_count[w] for w in g.nodes]
    widths = [width_scale * g.edges[e][width_key] for e in g.edges]
    nx.draw_networkx_edges(g, pos, width=widths, edge_color="gray", alpha=0.6, ax=ax)
    nx.draw_networkx_nodes(g, pos, node_size=sizes, node_color=colors, edgecolors="gray", ax=ax)
    nx.draw_networkx_labels(g, pos, font_family=jp_font, font_size=9, ax=ax)
    ax.axis("off")

fig, axes = plt.subplots(1, 2, figsize=(16, 8))
draw_words(g_count, word_count, axes[0], "count", 0.25)
draw_words(g_j, word_count, axes[1], "jaccard", 6)
axes[0].set_title("回数が5以上の組")
axes[1].set_title("回数が3以上で Jaccard 係数が 0.2 以上の組")
plt.show()
```

`k=0.2` は、点どうしの間の距離の目安です（指定しないと、点の数から自動で決まり、この図では約 `0.17` です）。大きくすると点どうしが広がりますが、このデータで `0.6` 以上にすると、線が絡まった読みにくい図になりました。見やすい値は、データによって変わるので、いくつか試して決めます。`weight=width_key` は、線の値が大きいほど、点を近くに置く、という指定です（第4回「ネットワークを描く」）。

左の図は、「授業」を中心に、ほとんどの言葉がつながった、1つの塊になります。右の図は、「説明」の周り、「課題」の周り、そして「試験」「授業」「先生」の周りの、3つの塊に分かれます。ただし、「授業」と「先生」の周りは、点が重なって、ラベルが読みにくいところがあります。点の置き場所は、`seed` を変えると変わるので、近さだけでなく、**線がつながっているか**で読みます。

### やってみよう

`draw_words(g_j, ...)` の `width_scale` を `6` から `12` に変えて、線の太さがどう変わるかを見てみましょう。太さを変えても、図の形（どの点とどの点がつながっているか）は変わりません。

## 中心にある言葉と、言葉のグループ

第5回「中心にいるのは誰か」の中心性と、第6回「グループを見つける」のグループ分けを、言葉のネットワークで使います。

```python
cent = pd.DataFrame({
    "次数中心性": nx.degree_centrality(g_j),
    "媒介中心性": nx.betweenness_centrality(g_j),
})
print(cent.sort_values("媒介中心性", ascending=False).head(5).round(3))
```

媒介中心性は、**線の数**で数えています（`weight` を渡していません）。第5回「中心にいるのは誰か」のとおり、重みを渡すと、重みを距離として使うので、Jaccard 係数のように「大きいほど強い」値は、そのまま渡せないからです。

上位は、「授業」`0.184`、「試験」`0.152`、「先生」`0.123` です。次数中心性は「試験」と「先生」が `0.206`、「授業」が `0.176` です。「授業」は、「試験」の周りと「先生」の周りをつないでいるので、媒介中心性が最も大きくなっています。ただし、これは言葉の「重要さ」ではありません。**多くの文に出て、ほかの言葉と組になっている言葉**が、ネットワークの中で目立っているだけです。

次に、言葉のグループを見つけます。線の強さに Jaccard 係数を使い、第6回「グループを見つける」の `louvain_communities` を使います。`weight` を、毎回自分で渡します。

```python
groups = nx.community.louvain_communities(g_j, weight="jaccard", seed=0)
groups = sorted(groups, key=len, reverse=True)           # 大きいグループから並べる

print(len(groups), round(nx.community.modularity(g_j, groups, weight="jaccard"), 3))
for group in groups:
    print(len(group), sorted(group, key=word_count.get, reverse=True))   # よく出る言葉から並べる
```

`key=word_count.get` は、「`word_count` の値（出た文の数）で並べる」という指定です。

5つのグループ（モジュラリティは `0.738`）に分かれます。出た文の数が同じ言葉どうしの並び順は、動かすたびに入れ替わることがあります（グループの中身は変わりません）。

- 「わかる」「説明」「スライド」「板書」「例」「資料」「見やすい」「丁寧」
- 「課題」「多い」「大変」「提出」「締切」「レポート」「量」「きつい」
- 「先生」「雰囲気」「質問」「話す」「優しい」「対応」「明るい」「親切」
- 「試験」「厳しい」「形式」「復習」「心配」「不安」「広い」
- 「授業」「楽しい」「興味深い」「内容」

言葉の並びを読んで、グループに名前を付けるのは、人の仕事です。たとえば順に、「説明のわかりやすさ」「課題の負担」「先生と、質問・雰囲気」「試験の不安」「授業全体の感想」と読めます。この名前は、**読んだ人が付けた解釈**で、計算が出した結論ではありません。なお、グループ分けの方法や `seed` で、結果が変わることがあります（第6回「グループを見つける」）。

グループごとに色を付けて、もう一度描きます。

```python
group_colors = ["lightblue", "lightgreen", "lightpink", "gold", "lightgray"]
color_of = {}
for i, group in enumerate(groups):
    for word in group:
        color_of[word] = group_colors[i]
node_colors = [color_of[w] for w in g_j.nodes]

fig, ax = plt.subplots(figsize=(9, 8))
draw_words(g_j, word_count, ax, "jaccard", 6, colors=node_colors)
ax.set_title("言葉のグループ（色）")
plt.show()
```

### やってみよう

`group_colors` の色を、好きな色に変えて描き直してみましょう。色の名前は `"orange"`、`"violet"` などが使えます。

## 同じデータで、2通りに描く

しきい値や言葉の選び方を変えると、図がどれくらい変わるかを確かめます。まず、Jaccard 係数のしきい値を `0.1`、`0.2`、`0.3` にして、ネットワークの大きさを比べます。

```python
rows = []
for min_jaccard in [0.1, 0.2, 0.3]:
    g = build_word_graph(pair_count, word_count, min_count=3, min_jaccard=min_jaccard)
    found = nx.community.louvain_communities(g, weight="jaccard", seed=0)
    rows.append({"しきい値": min_jaccard, "言葉": g.number_of_nodes(), "線": g.number_of_edges(),
                 "連結成分": nx.number_connected_components(g), "グループ": len(found)})
print(pd.DataFrame(rows))
```

結果は、次のようになります。

| しきい値 | 言葉 | 線 | 連結成分 | グループ |
|---|---|---|---|---|
| 0.1 | 37 | 120 | 1 | 5 |
| 0.2 | 35 | 49 | 3 | 5 |
| 0.3 | 15 | 8 | 7 | 7 |

`0.1` では、言葉37個が線120本で、1つにつながります。`0.3` では、言葉は15個しか残らず、線8本で、2〜3個の言葉の小さな組が7つ並ぶだけです。グループの数も、同じとは限りません。`0.1` と `0.3` を、並べて描きます。

```python
fig, axes = plt.subplots(1, 2, figsize=(16, 7))
for ax, min_jaccard in zip(axes, [0.1, 0.3]):
    g = build_word_graph(pair_count, word_count, min_count=3, min_jaccard=min_jaccard)
    draw_words(g, word_count, ax, "jaccard", 6)
    ax.set_title("Jaccard 係数が " + str(min_jaccard) + " 以上")
plt.show()
```

左は、線が多くて、「授業」の周りが込み合います。右は、2〜3個の言葉の組がばらばらに並び、話題のまとまりが見えません。**どちらが「正しい」図かは、決まりません**。目的に合わせて、複数のしきい値で見て、変わらないところ（たとえば「多い」と「大変」の組）を信頼し、しきい値で変わるところには、慎重になります。

次に、言葉の選び方を変えます。「授業」は、どの感想も授業の話なので、ストップワードに加えることもできます。

```python
docs_no_lesson = [tokenize(s, stop + ["授業"], fix) for s in sentences]
word_count2, pair_count2 = count_words(docs_no_lesson)
g_j2 = build_word_graph(pair_count2, word_count2, min_count=3, min_jaccard=0.2)
found2 = nx.community.louvain_communities(g_j2, weight="jaccard", seed=0)

print(g_j2.number_of_nodes(), g_j2.number_of_edges(), nx.number_connected_components(g_j2), len(found2))
```

言葉 `33` 個、線 `43` 本、連結成分 `5` 個、グループ `5` 個になります。「授業」を除くと、「試験」の周り、「先生」の周り、「興味深い」と「内容」の組の3つを、つないでいた言葉が無くなり、連結成分が `3` 個から `5` 個に増えました。「授業」とだけ線でつながっていた「楽しい」も、図から消えます（言葉が35個から33個に減ったのは、このためです）。言葉の選び方だけで、図の形も、読み取れる話題も変わります。

### やってみよう

`stop` を使わずに数え直して、多く出た言葉の上位8個を見てみましょう。`docs_all = [tokenize(s, (), fix) for s in sentences]` と `word_count_all, pair_count_all = count_words(docs_all)` のあとで、`word_count_all.most_common(8)` を表示します（`word_count` と `pair_count` を上書きすると、あとのセルの結果が変わるので、新しい名前にします）。「全体」が、「楽しい」「雰囲気」と同じ `22` 件で、5位に入ります（「する」「できる」は、この回のデータには出てきませんが、実際の文章ではよく出ます）。

## 実例：グループごとに、元の文を読む

図は、**元の文に戻って読む入り口**です。グループごとに、そのグループの言葉を2つ以上含む文を探して、読んでみます。

```python
def show_sentences(group, k=3):
    """グループの言葉を2つ以上含む文を、k 件まで表示する"""
    shown = 0
    for sentence, words in zip(sentences, docs):
        if len(set(words) & set(group)) >= 2:      # & は、2つの集合に共通する言葉
            print("  ", sentence)
            shown += 1
            if shown == k:
                break

for group in groups:
    print(sorted(group, key=word_count.get, reverse=True)[:3])
    show_sentences(group)
```

`zip(sentences, docs)` は、元の文と言葉のリストを、1件ずつ組にして取り出します（教材1 第1部 第7回「繰り返し」）。`set(words) & set(group)` は、2つの集合に共通する言葉の集まりです（教材1 第1部 第5回「辞書と集合」）。

グループごとに3件ずつ、元の文が出ます。たとえば、「説明」のグループには「スライドと説明がわかりやすかったです。」、「課題」のグループには「提出と締切が多くて大変でした。」、「試験」のグループには「復習と試験が広かったです。」のような文が並びます。図から読んだ話題の名前（「説明のわかりやすさ」「課題の負担」「試験の不安」）が、元の文と合っているかを確かめられます。

読むと、図だけでは分からないことが、見つかります。「厳しい」は、「試験」のグループに入りました。でも、元の文には、「レポートと宿題が厳しかったです。」のように、課題の話で使われている文もあります。1つの言葉が、複数の話題で使われることがあります。

### やってみよう

`show_sentences(groups[1], k=5)` に変えて、「課題」のグループの文を5件読んでみましょう。グループの言葉が、文の中でどう使われているかを、自分の言葉で説明してみてください。

## 注意すること

- **「よく一緒に出る」は、原因や理由ではありません**。「課題」と「大変」が一緒に出ても、課題が大変だったのか、大変だった人が課題の話をしたのか、図からは分かりません。この回のデータは、乱数で作ったので、「授業」が多くの言葉と一緒に出たのは、作り方の結果です。
- **意味の向きを区別しません**。「わかりやすい」と「わかりにくい」は、どちらも「わかる」に集められます（「やすい」「にくい」は、言葉に分けるときに外した「非自立」の言葉だからです）。この回のデータで、「わかる」が出た文は `20` 件ですが、そのうち `11` 件は「わかりにくかった」、`9` 件は「わかりやすかった」です。ネットワークの「わかる」は、肯定と否定を混ぜて数えています。
- **しきい値と言葉の選び方で、図が大きく変わります**。回数、Jaccard 係数のしきい値、ストップワード、表記ゆれのそろえ方を変えて、複数の図を見て、変わらないところを頼りにします。「この図が正しい」と、1つの図だけで言い切りません。
- **点の置き場所と大きさに、意味を読みすぎません**。置き場所は `seed` で変わります。大きさは、出た文の数です。グループの名前も、人が付けた解釈です。
- **もとの文を読むことは、省けません**。図は、読む場所を探すための道具です。引用するときの配慮（個人情報が含まれていないか）は、教材11 第10回「自由記述をまとめる」を見てください。
- 係数の数値は、乱数で作った疑似データの上での結果で、実際の授業の感想について言えることではありません。

## 例題

### 問1（コードを少し変える）

次のコードの `min_jaccard` を `0.25` に変えて、言葉の数・線の数・連結成分の数を、確かめてください。しきい値を `0.2` から `0.25` に上げると、どれくらい減るかを、本文の数値（言葉 `35`、線 `49`、連結成分 `3`）と比べてください。

```python
g = build_word_graph(pair_count, word_count, min_count=3, min_jaccard=0.2)
print(g.number_of_nodes(), g.number_of_edges(), nx.number_connected_components(g))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「関数の呼び出しの引数で、しきい値を表している名前はどれですか。答えは言わずに、どこを変えればよいか、ヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、「課題」と組になる言葉を、回数の多い順と Jaccard 係数の大きい順で、上位5個ずつ出します。言葉を「授業」に変えて動かし、2つの並びを比べてください。回数順と Jaccard 係数順で、上位に出る言葉は、どう違いますか。

コードの中の `b if a == word else a` は、「`a` が `word` なら `b`、そうでなければ `a`」という1行の条件分岐で、組の中の「`word` ではない方の言葉」を取り出しています。

```python
def partners(word):
    """word と一緒に出た言葉を、回数と Jaccard 係数の表にする"""
    rows = []
    for (a, b), c in pair_count.items():
        if word in (a, b):
            other = b if a == word else a
            rows.append({"言葉": other, "回数": c, "Jaccard": round(c / (word_count[a] + word_count[b] - c), 2)})
    return pd.DataFrame(rows)

table = partners("課題")
print(table.sort_values("回数", ascending=False).head(5))
print(table.sort_values("Jaccard", ascending=False).head(5))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「回数の多い順に並べると上位に出るのに、Jaccard 係数の順では下がる言葉があります。どんな言葉がそうなりやすいかを、答えは言わずに、Jaccard 係数の分母に注目するヒントを 1 つだけください。」

### 問3（自分で書く）

PMI が `1.0` 以上で、一緒に出た回数が3以上の組を線にしたとき、線は何本になりますか。`pair_count` と `word_count`、`n_docs` を使って、数えてください。PMI の式は、`math.log2(c * n_docs / (word_count[a] * word_count[b]))` です（`c` は一緒に出た回数）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「辞書の (a, b) と値 c を for 文で取り出して、条件に合うものを数えるコードの、組み立て方のヒントを、答えは言わずに 1 つだけください。」

### 問4（自分で書く）

「厳しい」を含む文は、課題の話と試験の話の、どちらで使われているでしょうか。課題の話は、「課題」「レポート」「締切」「量」「提出」のどれかを含む文、試験の話は、「試験」「範囲」「復習」「形式」のどれかを含む文とします。「厳しい」を含む文のうち、それぞれの言葉を含む文の数を、`docs` から数えてください（どちらも含む文は、両方に数えます）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「文ごとの言葉のリストから、ある言葉を含む文だけを取り出し、さらに別の言葉のどれかを含むものを数える方法を、答えは言わずに、考え方のヒントを 1 つだけください。」

## この回のポイント

- 言葉のネットワークは、文を言葉に分け（名詞・動詞・形容詞に絞り、表記ゆれとストップワードを整える）、同じ文に一緒に出た組を数えて作る。回数だけで線を選ぶと、よく出る言葉が中心になる。回数だけでなく、関係の強さ（Jaccard 係数、PMI）を使って、しきい値で選ぶ
- 点の大きさ・線の太さ・日本語のラベルで描き、中心性とグループ分けで話題のまとまりを読む。名前を付けるのは人で、方法や `seed`、しきい値、言葉の選び方で、図は変わる
- よく一緒に出ることは、原因ではない。肯定と否定は区別されない。元の文を読むことが、いつも先にある

## 解答

### 問1の解答

```python
g = build_word_graph(pair_count, word_count, min_count=3, min_jaccard=0.25)
print(g.number_of_nodes(), g.number_of_edges(), nx.number_connected_components(g))
```

`27 30 3` と出ます。`0.2` のとき（`35 49 3`）より、言葉が8個、線が19本減りました。連結成分は、3個のままです。しきい値を少し上げただけで、線の数は4割近く減ります。

### 問2の解答

```python
table = partners("授業")
print(table.sort_values("回数", ascending=False).head(5))
print(table.sort_values("Jaccard", ascending=False).head(5))
```

回数順は、「楽しい」`22`、「試験」`17`、「雰囲気」`15`、「先生」`15`、「興味深い」`14` です。Jaccard 係数順は、「楽しい」`0.43`、「興味深い」`0.27`、「内容」`0.27`、「雰囲気」`0.26`、「試験」`0.25` です。回数順で2位の「試験」と4位の「先生」は、それ自体がよく出る言葉なので、回数が多くなります。Jaccard 係数順では、「先生」が上位5つから外れ、「内容」が入ります。「授業全体の感想」の言葉（「楽しい」「興味深い」「内容」）が、上位に並びます。

### 問3の解答

```python
count = 0
for (a, b), c in pair_count.items():
    pmi = math.log2(c * n_docs / (word_count[a] * word_count[b]))
    if c >= 3 and pmi >= 1.0:
        count += 1
print(count)
```

`73` と出ます。434通りの組のうち、回数が3以上で、PMI が1以上の組は、73本です。

### 問4の解答

```python
task_words = ["課題", "レポート", "締切", "量", "提出"]
exam_words = ["試験", "範囲", "復習", "形式"]

strict_docs = [d for d in docs if "厳しい" in d]
in_task = sum(1 for d in strict_docs if set(d) & set(task_words))
in_exam = sum(1 for d in strict_docs if set(d) & set(exam_words))
print(len(strict_docs), in_task, in_exam)
```

`if set(d) & set(task_words)` は、共通する言葉が1つでもあれば「真」、1つも無ければ（空の集合なら）「偽」として扱われることを使っています。`20 10 12` と出ます。「厳しい」を含む文は20件で、課題の言葉を含む文が10件、試験の言葉を含む文が12件です（合計が20を超えるのは、両方の話題を含む文が2件あるためです）。「厳しい」は、課題の話でも試験の話でも使われています。図では「試験」のグループに入りましたが、「厳しい」が試験の言葉とは言えません。

次の回：第9回「ネットワーク全体の形を見る」
