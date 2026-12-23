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

# 教材4「機械学習」第10回　たくさんの列を少なくまとめる（次元削減）

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/10_dim_reduction.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 次元削減（特徴量の数を減らして、見やすく・扱いやすくすること）の考えと、主成分分析（PCA）の考え（ばらつきが一番大きい向きを探す）が説明できる
- `PCA` を動かし、標準化してから使う理由と、`explained_variance_ratio_` の読み方が分かる。特徴量を何個に減らすかを、累積の図から考えられる
- 64個の特徴量をもつデータを2次元にして、種類で色分けして眺められる。第9回「似たもの同士をまとめる（クラスタリング）」や第8回「近いものの多数決（k 近傍法）」と組み合わせられる。主成分の意味は、読み取れることも読み取れないこともある、と言える

## 先に済ませておく回

- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材4 第2回「機械学習とは」
- 教材4 第5回「分類」
- 教材4 第7回「過学習と正則化」
- 教材4 第8回「近いものの多数決（k 近傍法）」
- 教材4 第9回「似たもの同士をまとめる（クラスタリング）」

## 特徴量の数を減らす：次元削減とは

第8回「近いものの多数決（k 近傍法）」では、種類と関係のないでたらめな列を足していくと、近いものが近くに来なくなり、正解率が下がる様子を見ました。そこでは、特徴量が多いときの助けとして、特徴量の数を減らすことに触れました。この回では、その一つの方法を扱います。

特徴量の数のことを、**次元**といいます（特徴量が4つなら4次元、64個なら64次元）。**次元削減**とは、特徴量の数を減らして、できるだけ大事な情報を残したまま、少ない数で表し直すことです。減らす目的は、おもに次の2つです。

- 見やすくする：2つか3つまで減らせば、グラフに描けます（特徴量が64個あるデータは、そのままでは描けません）
- 扱いやすくする：特徴量が減ると、計算が軽くなり、第8回「近いものの多数決（k 近傍法）」で見た「役に立たない特徴量が混ざって、近さが当てにならない」状況も、和らぐことがあります

第2回「機械学習とは」の表では、次元削減を、答えのないデータから構造を見つける**教師なし学習**の仲間として紹介しました。この回でも、答え（ラベル）は使わずに特徴量を減らします（あとで、色分けや確かめのためにだけ、ラベルを使います）。

次元削減には、元の特徴量から**いくつかを選んで残す**やり方と、元の特徴量を**組み合わせて、新しい少数の特徴量を作る**やり方があります。この回で扱う主成分分析は、後者です。

まず、準備をします（`matplotlib-fontja` は、グラフの中で日本語を使うためで、数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

from sklearn.datasets import load_wine, load_digits, load_iris
from sklearn.decomposition import PCA
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier
from sklearn.cluster import KMeans
```

## 主成分分析の考え：ばらつきが一番大きい向きを探す

**主成分分析**（PCA。Principal Component Analysis）は、データのばらつきが**一番大きい向き**を探して、その向きに沿った新しい特徴量を作る方法です。まず、2次元の点を1次元に落とす例で、考え方をつかみます。

60人分の身長（cm）と体重（kg）を、その場で作ります（実際の記録の代わりです。身長が高い人ほど、体重が重くなりやすいデータにしてあります）。

```python
rng = np.random.default_rng(0)
height = rng.normal(165, 6, 60)                                        # 身長
weight = 0.9 * (height - 165) + 60 + rng.normal(0, 3, 60)              # 体重：身長に比例＋ばらつき
people = np.column_stack([height, weight])                             # 60行2列の表にする

pca_toy = PCA(n_components=2).fit(people)
print("平均：", pca_toy.mean_.round(1))
print("向き（1行が1つの向き）：")
print(pca_toy.components_.round(3))
print("ばらつきの割合：", pca_toy.explained_variance_ratio_.round(3))
```

`PCA(n_components=2)` の `n_components` は、「新しい特徴量を何個作るか」です。`fit` すると、次のことが分かります。

- 平均は `[165.5  60.7]` です。主成分分析は、まず平均を引いて、点の集まりの中心を原点に合わせます
- 向き（`components_`）は、1行が1つの向きで、長さは1にそろっています。1行目 `[0.705 0.709]` が、**ばらつきが一番大きい向き**（第1主成分）です。身長が1増えると体重もほぼ1増える、右上がりの斜めの向きです。2行目は、それと直角の向き（第2主成分）です（向きの正負は、環境によって逆になることがあります）
- ばらつきの割合（`explained_variance_ratio_`）は、`[0.916 0.084]` です。ここでの「ばらつき」は、**分散**（標準偏差の2乗）で測ります。全体のばらつきのうち、第1主成分の向きだけで 91.6% を説明できる、という意味です

特徴量が3つ以上あるときも同じです。それまでに決めた向きのすべてと直角な向きの中から、ばらつきが一番大きい向きを選ぶことを繰り返して、第3主成分、第4主成分、…を順に決めます。

図にします。点を第1主成分の向きの直線に垂直に落とした（射影した）様子も描きます。

```python
center = pca_toy.mean_
direction = pca_toy.components_[0]                                   # 第1主成分の向き
along = (people - center) @ direction                                # 各点の、直線の上での位置（1次元の値）
projected = center + along[:, None] * direction                      # 直線の上に落とした点（元の2次元の座標）

fig, ax = plt.subplots(figsize=(6.5, 5))
ax.scatter(people[:, 0], people[:, 1], color="tab:blue", edgecolor="black", alpha=0.7, label="元の点")
for original, dropped in zip(people, projected):
    ax.plot([original[0], dropped[0]], [original[1], dropped[1]], color="gray", linewidth=0.6)
ax.scatter(projected[:, 0], projected[:, 1], color="tab:orange", s=14, label="直線に落とした点")
line_ends = np.array([center - 20 * direction, center + 20 * direction])
ax.plot(line_ends[:, 0], line_ends[:, 1], color="red", linewidth=2, label="第1主成分の向き")
ax.set_aspect("equal")                                               # 縦横の目盛りの長さをそろえる（直角が直角に見える）
ax.set_xlabel("身長（cm）")
ax.set_ylabel("体重（kg）")
ax.set_title("点を、ばらつきが一番大きい向きに落とす")
ax.legend()
plt.show()
```

（コードの `@` は、各点の座標と向きを、成分ごとに掛けて足し合わせる計算を、まとめて行う記号です。第7回「過学習と正則化」でも出てきた、行列の積の書き方です。`along[:, None]` は、60個の数の並びを60行1列の形にする書き方で、各点の位置に向きを掛けられるようにしています。どちらも、分からなければ AI に聞いてみましょう。）

赤い直線が、ばらつきが一番大きい向きです。灰色の線は、各点を直線に垂直に落とす様子で、落とした点（橙）は、直線の上に並びます。2次元の点が、直線の上の位置という**1つの数**で表せるようになりました。落とすときに失われるのは、灰色の線の長さ（直線から外れていた分）です。直線がデータの伸びている向きに合っているので、失われる分が少なくて済みます。逆に、ばらつきの小さい向き（赤い線と直角の向き）に落とすと、点が重なって、元の情報の多くが失われます。

実際に1次元の値を取り出すには、`n_components=1` にして `fit_transform` します。

```python
pca_one = PCA(n_components=1)
one_dim = pca_one.fit_transform(people)   # 60行1列の表になる
print(one_dim.shape)
print(one_dim[:3].round(2))
```

`(60, 1)` と出て、最初の3人は `[[-0.72] [-4.36] [ 8.06]]` です（符号は逆になることがあります）。これが、各人の「直線の上の位置（平均からの距離）」です。2つの特徴量が1つに減りました。

### やってみよう

身長と体重のデータを作るセルの `0.9`（体重が身長にどのくらい比例するか）を `0.0` に変えて、そのセル（`ばらつきの割合` も、同じセルで表示されます）と、その次の図を描くセルを実行し直してみましょう。点が丸っぽく広がり、第1主成分の割合が下がります（身長のばらつきのほうが大きいので、半々にはなりません）。見終わったら `0.9` に戻して、2つのセルを実行し直しておきます（後のセルで、元のデータを使います）。

## 標準化してから PCA する

主成分分析は、「ばらつきの大きさ」で向きを決めます。ということは、第7回「過学習と正則化」や第8回「近いものの多数決（k 近傍法）」で見たのと同じ問題が起きます。**単位が違う特徴量が混ざっていると、数の桁が大きい特徴量のばらつきが、そのまま「一番大きいばらつき」になってしまいます**。

ワインのデータ（`load_wine`、178本のワインの13個の成分の測定値）で確かめます。第8回「近いものの多数決（k 近傍法）」・第9回「似たもの同士をまとめる（クラスタリング）」でも使ったデータです。まず、特徴量ごとの標準偏差（ばらつき）を見ます。

```python
wine_data = load_wine()
wine_features = wine_data.data
wine_labels = wine_data.target
print(wine_features.shape)

wine_std = pd.Series(wine_features.std(axis=0), index=wine_data.feature_names)
print(wine_std.sort_values(ascending=False).head(4).round(1))
```

形は `(178, 13)` です。標準偏差は、`proline` が `314.0`、`magnesium` が `14.2` で、3番目の `alcalinity_of_ash` は `3.3` です。`proline` だけが桁違いに大きいことが分かります。

標準化しないで PCA をかけた場合と、標準化（各特徴量を平均0、ばらつき1にそろえる。`StandardScaler`）してから PCA をかけた場合で、ばらつきの割合を比べます。

```python
pca_raw = PCA().fit(wine_features)   # n_components を省くと、特徴量の数と同じだけ主成分を作る
print("標準化なし：", pca_raw.explained_variance_ratio_[:3].round(4))
biggest = np.abs(pca_raw.components_[0]).argmax()   # 第1主成分で、絶対値が一番大きい特徴量の番号
print("第1主成分でいちばん効いている特徴量：", wine_data.feature_names[biggest])

wine_scaled = StandardScaler().fit_transform(wine_features)
pca_scaled = PCA().fit(wine_scaled)
print("標準化あり：", pca_scaled.explained_variance_ratio_[:3].round(4))
```

標準化なしでは、`[9.981e-01 1.700e-03 1.000e-04]` と出ます。`e-01` は「10 のマイナス1乗を掛ける」という意味の書き方で、0.9981、0.0017、0.0001 のことです。第1主成分だけで 99.8% になり、いちばん効いている特徴量は `proline` です。つまり、この第1主成分は、ほとんど `proline` そのものです。標準化ありでは、`[0.362  0.1921 0.1112]` と、ばらつきが複数の主成分に分かれます。

どちらが良いかは、目的しだいです。ただし、単位がばらばらの特徴量を同じ土俵で比べたいときは、標準化してから PCA にかけるのが基本です。`StandardScaler` は、第7回「過学習と正則化」・第8回「近いものの多数決（k 近傍法）」・第9回「似たもの同士をまとめる（クラスタリング）」で使ってきたものです。なお、標準化しなくてよい場合もあります。特徴量が同じ単位で、ばらつきの大きさにも意味があるとき（次の節の、画像の明るさの値など）です。

### やってみよう

上のセルの `[:3]`（2か所）を `[:6]` に変えて、標準化なし・ありで、6番目までの主成分の割合を見比べてみましょう。標準化ありでは、4番目以降にも、ばらつきが少しずつ残っています（表示を変えるだけなので、戻さなくても後のセルには影響しません）。また、アヤメのデータ（`load_iris()`。4つの特徴量は、どれも cm の長さ）ではどうなるかを、問3で確かめます。

## 説明できるばらつきの割合：何個に減らすか

特徴量を何個に減らせばよいかは、`explained_variance_ratio_`（各主成分が説明するばらつきの割合）を、**足し合わせた累積**で見て考えます。

ここでは、手書きの数字の画像データ `load_digits` を使います。1797枚の画像があり、1枚は縦8×横8の64マスで、各マスは明るさを0〜16の数で表します。つまり、**特徴量は64個**（64次元）です。ラベルは、書かれた数字（0から9）です。

```python
digits_data = load_digits()
digit_features = digits_data.data        # 1枚を64個の数に並べた表
digit_labels = digits_data.target        # 書かれた数字
print(digit_features.shape)
print(digit_features.min(), digit_features.max())

fig, axes = plt.subplots(1, 10, figsize=(10, 1.6))
for digit_number, ax in enumerate(axes):
    ax.imshow(digits_data.images[digit_number], cmap="gray_r")   # 8×8 の明るさを、画像として描く
    ax.set_title(str(digit_labels[digit_number]))
    ax.axis("off")
plt.show()
```

形は `(1797, 64)`、最小は `0.0`、最大は `16.0` です。最初の10枚は、数字の `0` から `9` の順に並んでいます。画像を数として扱う話は、第12回「画像を数として扱う」で扱います。この回では、「1枚が64個の数の並び」とだけ捉えます。

どのマスも同じ単位（明るさ）なので、ここでは標準化せずにそのまま使います。すべての主成分を作って、累積の割合を図にします。

```python
pca_digits = PCA().fit(digit_features)
ratio = pca_digits.explained_variance_ratio_
cumulative = np.cumsum(ratio)   # 先頭から足し合わせた割合

print("最初の5つの主成分の割合：", ratio[:5].round(3))
for target in [0.8, 0.9, 0.95]:
    n_needed = np.argmax(cumulative >= target) + 1   # 累積が初めて target 以上になる個数
    print(f"累積 {target:.0%} に必要な主成分の数：{n_needed}")

fig, ax = plt.subplots(figsize=(6.5, 4.2))
ax.plot(range(1, 65), cumulative, marker="o", markersize=3, label="累積の割合")
ax.axhline(0.9, color="red", linestyle="--", label="90%")
ax.set_xlabel("主成分の数")
ax.set_ylabel("説明できるばらつきの割合（累積）")
ax.set_title("digits：主成分を増やしたときの累積の割合")
ax.legend(loc="lower right")
plt.show()
```

`np.cumsum` は、先頭から順に足し合わせた値を並べる関数です。`np.argmax` は第8回「近いものの多数決（k 近傍法）」で出てきた、いちばん大きい値の番号を返す関数で、ここでは「累積が target 以上か」の True／False の並びに使うので、最初に True になる番号が返ります（番号は0から数えるので、1を足して個数にします）。

最初の5つの主成分の割合は `[0.149 0.136 0.118 0.084 0.058]` です。累積の割合が 80% に届くのは `13` 個、90% は `21` 個、95% は `29` 個です。64個の特徴量が、20個ほどまで減らしても、ばらつきの9割は残ります。

図は、左のほうで急に上がり、右へ行くほどゆるやかになります。最初のうちは、1つ足すごとに大きく増えますが、あとのほうの主成分は、足してもほとんど増えません。

何個で止めるかに、決まった答えはありません。「9割を残す」と決める方法もありますが、目的（図に描く、予想に使う、計算を軽くする）に合わせて決めます。次の節以降で、2個の場合と、予想に使う場合を見ます。

### やってみよう

`for target in [0.8, 0.9, 0.95]:` の並びを `[0.5, 0.99]` に変えて、必要な主成分の数がどう変わるかを見てみましょう（問2で、もう少し詳しく扱います）。

## 高次元のデータを2次元にして眺める

次に、64次元の digits を**2次元**まで落として、散布図にします。64個の特徴量はそのままでは描けませんが、2個の主成分なら描けます。数字の種類（`digit_labels`）は PCA には渡さず、**色分けにだけ**使います。

`transform` は、`fit` で決めた向きに従って、データを新しい特徴量に変える関数です（`fit_transform` は、その2つを一度にする書き方で、第9回「似たもの同士をまとめる（クラスタリング）」でも出てきました）。

```python
pca_two = PCA(n_components=2)
digits_2d = pca_two.fit_transform(digit_features)   # 1797行2列の表になる
print(digits_2d.shape)
print("2つで説明できる割合：", pca_two.explained_variance_ratio_.sum().round(3))

fig, ax = plt.subplots(figsize=(8, 5.5))
colors = plt.cm.tab10.colors   # 10色の見分けやすい色
for digit in range(10):
    mask = digit_labels == digit   # この数字の画像だけを選ぶ
    ax.scatter(digits_2d[mask, 0], digits_2d[mask, 1], color=colors[digit], s=14, alpha=0.7, label=str(digit))
ax.set_xlabel("第1主成分")
ax.set_ylabel("第2主成分")
ax.set_title("digits を2次元にして、数字の種類で色分けする")
ax.legend(title="数字", bbox_to_anchor=(1.02, 1), loc="upper left")   # 凡例は、図の右の外に置く
plt.show()
```

形は `(1797, 2)`、2つで説明できる割合は `0.285` です。

図を見ると、数字ごとに、ある程度かたまっています。`0` は下に、`1` は上に、`6` は右下に、`4` は右に、`3` は左にまとまっています（向きの正負が逆になる環境では、図が上下や左右に反転します）。ただし、中央あたりでは、`2`、`5`、`7`、`8`、`9` などが混ざり合っていて、はっきり分かれていません（色の見分けにくい所は、`mask` で1つの数字だけを描いてみると分かります）。2つの主成分で残せるのは、全体のばらつきの28.5% だけだからです。2次元の図で重なっていても、64次元では分けられる可能性は残っています（次の節で、確かめます）。図は、データの様子をつかむための眺めで、分けられるかどうかの判定ではありません。

### やってみよう

`n_components=2` と書いたセルの色分けを、数字の種類（`digit_labels`）ではなく、画像全体の明るさの合計（`digit_features.sum(axis=1)`）に変えてみましょう。`for digit in range(10):` から始まる3行を、次の1行に置き換え、`ax.legend(...)` の行を、その次の1行に置き換えます（`c=` は、数の大きさで色を付ける指定で、`plt.colorbar` は、色と数の対応を横に描きます）。

```text
points = ax.scatter(digits_2d[:, 0], digits_2d[:, 1], c=digit_features.sum(axis=1), s=14)
plt.colorbar(points, label="明るさの合計")
```

明るさの合計は、第1主成分や第2主成分と、関係がありそうでしょうか、なさそうでしょうか（言い切れなくても構いません。眺めて気づいたことを言葉にします）。見終わったら、元の3行と `ax.legend(...)` の行に戻しておきます。

## 減らしても、予想はできるか：第8回の k 近傍法に戻る

第8回「近いものの多数決（k 近傍法）」では、特徴量の数を減らすことが助けになることがある、と書きました。実際に、digits の64個を、PCA で減らしてから k 近傍法にかけて、確かめ用の正解率を見ます。

ここでは、**確かめ用を取っておいて、予想の正解率を測る**ので、第7回「過学習と正則化」・第8回「近いものの多数決（k 近傍法）」と同じ注意が要ります。PCA の `fit` も、練習用のデータだけで行います。確かめ用の情報が練習の側に混ざらないよう、`make_pipeline` でつなぎます（`fit` のときは練習用だけで、`predict` や `score` のときは、その向きを使って確かめ用を変えてくれます）。

```python
d_train, d_test, l_train, l_test = train_test_split(
    digit_features, digit_labels, test_size=0.3, random_state=0, stratify=digit_labels
)

print("主成分の数  確かめ用の正解率")
base_model = KNeighborsClassifier(n_neighbors=5).fit(d_train, l_train)
print(f"減らさない（64個） {base_model.score(d_test, l_test):.3f}")
for n_comp in [2, 5, 10, 20, 30]:
    model = make_pipeline(PCA(n_components=n_comp), KNeighborsClassifier(n_neighbors=5))
    model.fit(d_train, l_train)
    print(f"{n_comp:<16} {model.score(d_test, l_test):.3f}")
```

減らさない64個では `0.980` です。主成分を `2` 個に減らすと `0.606`、`5` 個で `0.922`、`10` 個で `0.969`、`20` 個で `0.974`、`30` 個で `0.983` です。

2個までは大きく下がります。さきほどの2次元の図で、重なりが多かったとおりです。ところが、10個から20個まで減らすと、64個のときとほとんど変わらない正解率です（30個で `0.983` と、わずかに上回りますが、このくらいの差は、データの分け方でも変わります）。特徴量が64個から20個に減っても、予想の力はほぼ保たれる、ということです。

ただし、次元削減がいつも予想の助けになるわけではありません。たとえば、第8回「近いものの多数決（k 近傍法）」の、でたらめな列を足した例を考えます。PCA は、答えのラベルを見ずに、ばらつきだけで向きを決めます。標準化すると、でたらめな列も、役に立つ列と同じ大きさのばらつきを持つので、主成分にはでたらめな列の分も混ざります。そのため、PCA で減らしても、でたらめな列だけを都合よく落としてくれるとは限りません（役に立つ列どうしがよく連動していれば、少し助けになることはあります）。減らして悪くならないかは、毎回、確かめ用で確かめます。

## 主成分の意味は、読み取れることも、読み取れないこともある

主成分は、元の特徴量の**足し算と引き算の組み合わせ**です（`components_` の1行が、その係数です）。係数の絶対値が大きい特徴量ほど、その主成分に強く効いています。この係数から、主成分に「名前」を付けられることがあります。ワインのデータで見ます。

```python
loadings = pd.DataFrame(pca_scaled.components_[:2].T, index=wine_data.feature_names, columns=["第1主成分", "第2主成分"])
for column in loadings.columns:
    top = loadings[column].abs().sort_values(ascending=False).head(3).index   # 絶対値の大きい上位3つ
    print(column, "に強く効く特徴量：")
    print(loadings.loc[top, column].round(2))
```

第1主成分では、`flavanoids`（`0.42`）、`total_phenols`（`0.39`）、`od280/od315_of_diluted_wines`（`0.38`）の係数が大きく、第2主成分では、`color_intensity`（`0.53`）、`alcohol`（`0.48`）、`proline`（`0.36`）が大きく出ます（全体の正負が逆になることがあります）。

第1主成分は、「フェノール類に関わる成分が多い（少ない）向き」と読めそうです。ただし、13個の係数は、どれも0ではなく、上位3つだけでは全体を言い切れません。第2主成分も、色の濃さ・アルコール・プロリンが一緒に動く向き、としか言えず、ひと言の名前を付けにくいところです。

さらに、画像の digits のように、元の特徴量が1マスずつの明るさだと、主成分の係数を見ても、意味はほとんど読み取れません。主成分は、「ばらつきを一番よく説明する向き」として、**数学的に決まる**ものです。人間にとって意味のある軸になるとは限りません。意味を読めたときは、「そう読める」ことは言えても、「その主成分は〇〇を表している」と言い切るのは避けます。読み取りは、データについての知識と合わせて、仮説として扱います。

## 第9回のクラスタリングと組み合わせる

次元削減したあとの座標で、第9回「似たもの同士をまとめる（クラスタリング）」の k-means をかける組み合わせは、よく使われます。標準化したワインを、PCA で2次元にして、k-means で3グループに分けます。品種のラベルは、k-means には渡さず、あとで対応表を作るのにだけ使います。

```python
wine_2d = pca_scaled.transform(wine_scaled)[:, :2]   # 13次元の標準化データを、最初の2つの主成分の座標にする
print("2つで説明できる割合：", pca_scaled.explained_variance_ratio_[:2].sum().round(3))

for name, features in [("2次元（PCA 後）", wine_2d), ("13次元（標準化のみ）", wine_scaled)]:
    model = KMeans(n_clusters=3, n_init=10, random_state=0).fit(features)
    table = pd.crosstab(wine_labels, model.labels_, rownames=["品種"], colnames=["k-means の番号"])
    print(name)
    print(table)
```

2つで説明できる割合は `0.554` です。2次元（PCA 後）の対応表は、品種 `0` が番号 `1` に59本、品種 `1` が番号 `0` に65本・番号 `1` に5本・番号 `2` に1本、品種 `2` が番号 `2` に48本です。13次元の場合は、品種 `0` が番号 `2` に59本、品種 `1` が番号 `0` に65本・番号 `1` に3本・番号 `2` に3本、品種 `2` が番号 `1` に48本です。番号の付け方は違いますが（番号に意味が無いことは、第9回「似たもの同士をまとめる（クラスタリング）」で見ました）、分け方は、どちらも品種とよく合います。

13個を2個にしても、品種と合わない本数は、どちらも6本で、k-means の分け方は大きくは変わりませんでした（ただし、データによっては、減らすと結果が変わります）。2次元にしたので、結果を、次のように図にも描けます。

```python
model_2d = KMeans(n_clusters=3, n_init=10, random_state=0).fit(wine_2d)
fig, axes = plt.subplots(1, 2, figsize=(11, 4.5), sharex=True, sharey=True)
for ax, values, title in [(axes[0], wine_labels, "本当の品種"), (axes[1], model_2d.labels_, "k-means の分け方")]:
    for group in range(3):
        mask = values == group
        ax.scatter(wine_2d[mask, 0], wine_2d[mask, 1], color=plt.cm.tab10.colors[group], edgecolor="black", alpha=0.8, label=f"{group}")
    ax.set_title(title)
    ax.set_xlabel("第1主成分")
    ax.legend(title="品種" if title == "本当の品種" else "番号")
axes[0].set_ylabel("第2主成分")
plt.show()
```

左が本当の品種、右が k-means の分け方です。色の割り当ては、右のほうは番号で決まるので、左右で同じ色が同じ品種を指すとは限りません（形が似ているかを見ます）。3つの品種が、第1主成分と第2主成分の2次元の上で、おおむね分かれて並んでいます。

## t-SNE と UMAP：名前だけ

高次元のデータを2次元にして眺める道具には、PCA のほかに、**t-SNE**（ティー・スニー）や **UMAP**（ユーマップ）があります。PCA は直線的な組み合わせだけを使いますが、これらは、近いものどうしが近くに来るように、曲がった関係も含めて2次元に並べ直すので、種類ごとのかたまりが、PCA よりはっきり見えることがあります。

ただし、これらは、**見るための道具**です。2次元の図の上の距離や、かたまりの大きさ・離れ具合を、そのまま信じてはいけません。設定や乱数の種を変えると、見た目が変わります。また、scikit-learn の t-SNE（`TSNE`）には、PCA の `transform` のように、あとから来た新しいデータを同じやり方で並べる関数がありません。この回では、名前を知っておくだけにします。使いたくなったら、AI に聞きながら試してみましょう。

## 実例：6教科の成績を、2つの軸で眺める

実例です。200人の高校生の、6教科（数学、物理、化学、国語、英語、社会）の成績を、PCA で眺めます。データは、その場で作ります（実際の記録の代わりです）。全体の学力（みんなに共通する）と、理系が得意か、文系が得意か、を隠した要因として、成績に混ぜてあります。ただし、PCA は、この作り方を**知りません**。

```python
rng = np.random.default_rng(0)
n_students = 200
general = rng.normal(0, 1, n_students)   # 全体の学力
science = rng.normal(0, 1, n_students)   # 理系が得意な度合い
liberal = rng.normal(0, 1, n_students)   # 文系が得意な度合い

# (全体の学力の効き方, 理系の効き方, 文系の効き方)
recipe = {"数学": (8, 6, 0), "物理": (8, 6, 0), "化学": (8, 6, 0),
          "国語": (8, 0, 6), "英語": (8, 0, 6), "社会": (8, 0, 6)}
grades = pd.DataFrame({
    subject: (60 + a * general + b * science + c * liberal + rng.normal(0, 4, n_students)).round(0)
    for subject, (a, b, c) in recipe.items()
})
print(grades.shape)
print(grades.describe().round(1).loc[["mean", "std", "min", "max"]])
```

形は `(200, 6)` です。どの教科も、平均が 59 から 60 点台で、標準偏差は 10 点台です。同じ点数の単位なので、標準化しなくても構いませんが、ここでは、基本どおり標準化してから PCA にかけます。

```python
grades_scaled = StandardScaler().fit_transform(grades)
pca_grades = PCA().fit(grades_scaled)
print("ばらつきの割合：", pca_grades.explained_variance_ratio_.round(3))
print(pd.DataFrame(pca_grades.components_[:2], index=["第1主成分", "第2主成分"], columns=grades.columns).round(2))
```

ばらつきの割合は `[0.73 0.178 0.031 0.024 0.02 0.019]` で、最初の2つで 90.8% です。

係数は、第1主成分が6教科すべてで `0.4` ほどの同じ符号です。6教科の点が**そろって高い（低い）**向きなので、「全体の学力」と読めそうです。第2主成分は、数学・物理・化学が `-0.4` ほど、国語・英語・社会が `0.4` ほどで、符号が反対です。理系の教科が高くて文系が低いか、その逆か、という**対比**の向きなので、「理系寄り・文系寄り」と読めそうです（全体の正負は逆になることがあります）。

この例は、作り方に理系と文系の要因を入れてあったので、読み取れました。実際のデータでは、こうきれいに読めるとは限りません（「主成分の意味は、読み取れることも、読み取れないこともある」の節のワインのように）。それでも、「全体の高低」と「教科による偏り」の2つの軸で、200人を2次元の散布図に描けば、データの様子を眺められます。

```python
grades_2d = pca_grades.transform(grades_scaled)[:, :2]
fig, ax = plt.subplots(figsize=(6, 5))
ax.scatter(grades_2d[:, 0], grades_2d[:, 1], color="tab:blue", edgecolor="black", alpha=0.7)
ax.axhline(0, color="gray", linewidth=0.6)
ax.axvline(0, color="gray", linewidth=0.6)
ax.set_xlabel("第1主成分（全体の高低）")
ax.set_ylabel("第2主成分（理系寄り・文系寄り）")
ax.set_title("200人の成績を、2つの軸で眺める")
plt.show()
```

右へ行くほど、全体の点が高い人（符号が逆になった場合は左）です。上下は、教科による偏りで、この図では、上へ行くほど文系の教科が、下へ行くほど理系の教科が高めの人です（符号が逆になった場合は、上下も逆）。軸の名前は、先ほどの係数からの**読み**で、PCA が付けたものではありません。

## 例題

### 問1（コードを少し変える）

次のコードは、身長と体重のデータを、体重が身長にどのくらい比例するかを表す数 `slope` を変えて作り、PCA の「ばらつきの割合」を表示します（`slope = 0.9` で `[0.916 0.084]` です）。動かしたあと、下の空のセルで、`slope` を `0.3` と `0.0` に変えて、それぞれの割合を表示してください。第1主成分の割合は、どう変わりますか。

```python
def make_people(slope):
    rng = np.random.default_rng(0)
    height = rng.normal(165, 6, 60)
    weight = slope * (height - 165) + 60 + rng.normal(0, 3, 60)
    return np.column_stack([height, weight])

print(PCA().fit(make_people(0.9)).explained_variance_ratio_.round(3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。slope の値を 0.3 と 0.0 に変えて、PCA の explained_variance_ratio_ を表示したいです。答えは言わずに、for 文でどう書けばよいかのヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、digits のデータで、累積の割合が 90% 以上になる、最小の主成分の数を求めます（`21` です）。動かしたあと、下の空のセルで、99% 以上になる最小の数を表示してください。また、その数は、全部の特徴量の数（64）の、およそ何割ですか。

```python
pca_check = PCA().fit(digit_features)
cumulative_check = np.cumsum(pca_check.explained_variance_ratio_)
print(np.argmax(cumulative_check >= 0.9) + 1)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。PCA の累積の割合が 0.99 以上になる最小の主成分の数を出したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問3（自分で書く）

アヤメのデータ（`load_iris()`。4つの特徴量は、どれも cm の長さ）に、**標準化なし**と**標準化あり**で PCA をかけて、それぞれの `explained_variance_ratio_` を表示してください。そのあと、第1主成分の割合が、どちらのほうが大きいかと、その理由として考えられることを答えてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。アヤメのデータに、標準化あり・なしで PCA をかけて、explained_variance_ratio_ を比べたいです。答えは言わずに、手順のヒントを 1 つだけください。」

### 問4（自分で書く）

ワインのデータ（`wine_features`、`wine_labels`）を、`train_test_split(..., test_size=0.3, random_state=0, stratify=wine_labels)` で練習用と確かめ用に分けます。`make_pipeline(StandardScaler(), PCA(n_components=n), KNeighborsClassifier(n_neighbors=5))` で、主成分の数 `n` を `2`、`5`、`13` にしたときの、確かめ用の正解率を表示してください。どの数がいちばん良いと言えますか（言い切れますか）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。標準化、PCA、k 近傍法を make_pipeline でつないで、PCA の主成分の数を変えながら、確かめ用の正解率を表示したいです。答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- 次元削減は、特徴量の数を減らして、見やすく・扱いやすくすること。PCA は、データのばらつきが一番大きい向きから順に、新しい特徴量（主成分）を作る
- 単位が違う特徴量が混ざるときは、標準化してから PCA にかける。予想に使うときは、`make_pipeline` で、PCA も練習用だけで `fit` する
- `explained_variance_ratio_` の累積を見て、何個に減らすかを考える。2次元に落とせば図に描けるが、図で重なっていても、元の次元では分けられることがある
- 主成分の意味は、読み取れることも読み取れないこともある。読んだ名前は仮説として扱う。t-SNE や UMAP は見るための道具で、図の上の距離をそのまま信じない

## 解答

### 問1の解答

```python
for slope in [0.3, 0.0]:
    print(slope, PCA().fit(make_people(slope)).explained_variance_ratio_.round(3))
```

出力は、`0.3 [0.788 0.212]` と `0.0 [0.765 0.235]` です（`0.9` のときは `[0.916 0.084]`）。

比例の度合いが小さくなるほど、第1主成分の割合は下がります。2つの特徴量が連動しなくなるにつれて、「斜めの1つの向き」にまとめる利点が減るためです。`slope` が `0.0` でも、半々にならないのは、身長のばらつき（標準偏差 6）のほうが、体重のばらつき（標準偏差 3）より大きいためです（標準化すれば、半々に近づきます）。

### 問2の解答

```python
print(np.argmax(cumulative_check >= 0.99) + 1)
```

出力は `41` です。`41 / 64` は、およそ 0.64、つまり6割ほどです。

90% なら `21` 個（3割ほど）で済みましたが、99% まで残そうとすると、`41` 個が必要で、減らせる量がかなり少なくなります。残す割合を上げるほど、必要な数が急に増えます。

### 問3の解答

```python
iris_data = load_iris()
iris_scaled = StandardScaler().fit_transform(iris_data.data)

print("標準化なし：", PCA().fit(iris_data.data).explained_variance_ratio_.round(3))
print("標準化あり：", PCA().fit(iris_scaled).explained_variance_ratio_.round(3))
```

出力は、標準化なしが `[0.925 0.053 0.017 0.005]`、標準化ありが `[0.73 0.229 0.037 0.005]` です。

標準化なしのほうが、第1主成分の割合が大きくなります。考えられる理由の1つは、次のとおりです（このデータでの結果から読んだもので、言い切れるものではありません）。標準化しないと、ばらつきの大きい特徴量（花びらの長さ `petal length`。標準偏差は約 `1.76`）が、そのままばらつきの大部分を占めるためです。標準化すると、どの特徴量も、ばらつきが 1 にそろうので、割合がほかの主成分にも分かれます。ワインの例ほど極端ではありませんが、標準化の有無で、主成分の割合が変わります。

### 問4の解答

```python
f_train, f_test, l_train2, l_test2 = train_test_split(
    wine_features, wine_labels, test_size=0.3, random_state=0, stratify=wine_labels
)
for n_comp in [2, 5, 13]:
    model = make_pipeline(StandardScaler(), PCA(n_components=n_comp), KNeighborsClassifier(n_neighbors=5))
    model.fit(f_train, l_train2)
    print(n_comp, round(model.score(f_test, l_test2), 3))
```

出力は、`2 0.926`、`5 0.981`、`13 0.963` です。

2個では `0.926` で、5個が `0.981` と最も高く、13個（減らさない）は `0.963` です。数字だけ見れば、5個がいちばん良いのですが、確かめ用は 54 本しかなく、1本の違いで `0.019` ほど変わります（`0.981` と `0.963` の差は、1本分です）。そのため、「5個がいちばん良い」とは言い切れません。言えるのは、13個を2個や5個に減らしても、この分け方では、正解率が大きくは下がらなかった、ということです（分け方を変えれば、値は変わります）。

次の回：第11回「文章を扱う」
