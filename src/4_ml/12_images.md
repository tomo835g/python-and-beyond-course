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

# 教材4「機械学習」第12回　画像を数として扱う

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/12_images.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 画像が「画素（マス）の明るさを並べた数の表」であること（白黒は2次元、カラーは3次元の配列）が分かり、`load_digits` の 8×8 の画像を、数として見たり、64個の1列に並べ替えたりできる
- 画素をそのまま特徴量にして、第5回「分類」のロジスティック回帰や、第8回「近いものの多数決（k 近傍法）」で数字を分類できる。間違えた画像を並べて見ることと、混同行列で間違えやすい組を調べることができる
- 画像が1画素ずれるだけで、画素の数が大きく変わり、予想が当たらなくなることを確かめ、画素をそのまま使うやり方の弱さを言える

## 先に済ませておく回

- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材4 第2回「機械学習とは」
- 教材4 第5回「分類」
- 教材4 第6回「分類の評価」
- 教材4 第7回「過学習と正則化」
- 教材4 第8回「近いものの多数決（k 近傍法）」
- 教材4 第10回「たくさんの列を少なくまとめる（次元削減）」

## 画像を、数として見る

第10回「たくさんの列を少なくまとめる（次元削減）」では、`load_digits` の手書きの数字の画像を、10枚並べて表示し、「1枚が64個の数の並び」とだけ捉えました。そのとき、画像を数として扱う話は、この回で扱うと書きました。

この回では、まず**画像とは何か**を、数の側から見ます。そのあと、画像を、これまでの回で使った分類の道具にそのまま渡して、数字を読み取らせます。最後に、そのやり方の弱さを見ます。

1. 画像は、明るさを並べた数の表（白黒は2次元、カラーは3次元の配列）
2. 8×8 の表を、64個の1列に並べ替える
3. 並べ替えた数を特徴量にして、ロジスティック回帰と k 近傍法で分類する
4. 間違えた画像を並べて見る。混同行列で、間違えやすい組を調べる
5. 位置が1画素ずれるだけで、予想がどう変わるかを見る

まず、準備をします（`matplotlib-fontja` は、グラフの中で日本語を使うためで、数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

from sklearn.datasets import load_digits
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline
from sklearn.linear_model import LogisticRegression
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import confusion_matrix
```

## 白黒の画像：明るさの2次元の表

画像は、小さなマス（**画素**、ピクセル）が縦横に並んだものです。1つの画素には、明るさを表す数が1つ入っています。白黒の画像なら、画素の数を縦×横に並べた、**2次元の表**です。

`load_digits` には、8×8 画素の手書き数字が1797枚入っています。画素の値は 0 から 16 の整数です。このデータは、もとは 32×32 の白黒の点の画像を、4×4 の点ごとに1つのマスにまとめ、マスの中の黒い点の数（0 から 16 個）を数えたものです。そのため、数が大きいほど、インクが濃い（黒い）ことを表します（第10回「たくさんの列を少なくまとめる（次元削減）」では「明るさ」と呼びましたが、正確には、インクの濃さです。写真などでは、ふつう、数が大きいほど明るい（白い）ので、向きが逆です）。これは、scikit-learn に最初から入っているデータなので、ネットから取ってくる必要はありません。

```python
digits_data = load_digits()
digit_images = digits_data.images    # 画像の形のまま：（枚数, 縦, 横）の3次元の配列
digit_labels = digits_data.target    # 何の数字か（正解）

print(digit_images.shape)
print(digit_images.dtype)
print("最小と最大：", digit_images.min(), digit_images.max())
print("最初の画像の正解：", digit_labels[0])
print(digit_images[0])
```

`digit_images` の形は `(1797, 8, 8)` です。1797枚の 8×8 の表が重なった、3次元の配列です。値の型は `float64`（小数）ですが、中身は 0 から 16 の整数で、最小は `0.0`、最大は `16.0` です。最初の画像の正解は `0` で、`print(digit_images[0])` を見ると、0 の形（輪のように大きい値が並ぶ）が、数の並びからうかがえます。

この表を画像として描くのが `imshow` です（`imshow` は、配列を、値の大きさに応じた色で塗って、画像として表示する関数です）。`cmap="gray_r"` は、色の付け方で、大きい値を黒、小さい値を白にします（`_r` は、白黒を逆にする印です）。各マスに、その画素の値も書き込んでみます。

```python
first_image = digit_images[0]

fig, ax = plt.subplots(figsize=(5, 5))
ax.imshow(first_image, cmap="gray_r")
for row in range(8):
    for col in range(8):
        value = int(first_image[row, col])
        text_color = "white" if value > 8 else "black"   # 濃いマスは白い字にする
        ax.text(col, row, str(value), ha="center", va="center", color=text_color)
ax.set_title(f"正解：{digit_labels[0]}")
ax.axis("off")
plt.show()
```

濃いマスが輪の形に並んだ、数字の `0` が見えます。**画像を見る**ことと、**画素の数を見る**ことは、同じものを、色で見るか、数字で見るかの違いです。

### やってみよう

`first_image = digit_images[0]` の `0` を、`1`、`5`、`100` などに変えて動かしてみましょう。タイトルの正解の数字と、画像の形が合っていることを確かめます。確かめたら、`0` に戻します。

## カラーの画像：3次元の表

カラーの画像では、1つの画素に、明るさが**3つ**入っています。赤、緑、青（RGB）それぞれの強さです。そのため、カラーの画像は、縦×横×3 の**3次元の配列**になります。

小さなカラー画像を、ノートブックの中で作ってみます。ここでは、縦2×横4画素で、各色の強さは 0 から 255 の整数です（0 が暗い、255 が最も明るい）。

```python
# 縦2 × 横4 の画素。1つの画素は [赤, 緑, 青] の3つの数
color_image = np.array([
    [[255, 0, 0],     [0, 255, 0], [0, 0, 255],   [255, 255, 0]],     # 1行目：赤、緑、青、黄
    [[255, 255, 255], [0, 0, 0],   [0, 255, 255], [128, 128, 128]],   # 2行目：白、黒、水色、灰色
])

print(color_image.shape)
print("左上の画素（赤、緑、青の順）：", color_image[0, 0])
print("赤の強さだけを取り出した表：")
print(color_image[:, :, 0])

fig, ax = plt.subplots(figsize=(4, 2))
ax.imshow(color_image, interpolation="nearest")   # 画素の境目をぼかさず、マスのまま表示する
ax.axis("off")
plt.show()
```

形は `(2, 4, 3)` です。並びは、**縦（行）、横（列）、色**の順で、縦2、横4、色3つ、という意味です。左上の画素は `[255 0 0]`（赤が最大、緑と青が 0 なので、赤）です。図では、2行目の左端の白い画素は、まわりの白と同じ色なので見分けにくくなっています。`color_image[:, :, 0]` は、3つ目の添字が 0 のもの、つまり赤の強さだけを取り出した、縦2×横4 の2次元の表です。同じように、`1` なら緑、`2` なら青が取り出せます。

カラーの画像を白黒にしたいときは、3つの色の平均を取る、という素朴なやり方があります（実際の写真の白黒化では、色ごとに重みを付けることが多いですが、ここでは平均にします）。

```python
gray_image = color_image.mean(axis=2)   # 3つ目の方向（色）で平均を取る。形は（2, 4）になる
print(gray_image.shape)
print(gray_image.round(0))
```

白黒にすると、形は `(2, 4)` の2次元の表に戻ります。赤、緑、青は、どれも平均が `85` になり、白黒では同じ灰色になってしまいます。以降は、白黒の画像（2次元）だけを扱います。カラーの画像を扱うときは、1つの画素に数が3つあるので、同じ画素数の白黒の画像と比べて、数の個数が3倍になる、と考えておいてください。

## 8×8 の表を、64個の1列に並べ替える

第5回「分類」や第8回「近いものの多数決（k 近傍法）」で使ったモデルは、1つのデータを、**特徴量を一続きに並べたもの**（表の1行）として受け取ります。画像は 8×8 の表なので、そのままでは渡せません。表を**1列に並べ替える**必要があります（ここでの「1列」は、数を一続きに並べたもののことで、表の縦の列のことではありません）。`reshape` を使います（`reshape` は、配列の中身の順番を変えずに、形だけを変える関数です）。

```python
flat_image = first_image.reshape(64)   # 8×8 の表を、64個の1列にする（1行目、2行目、…の順に並ぶ）

print(flat_image.shape)
print("1行目の8個：", first_image[0])
print("1列にしたときの、最初の8個：", flat_image[:8])
print("2行目の8個：", first_image[1])
print("1列にしたときの、9個目から16個目：", flat_image[8:16])
```

1行目、2行目、…の順に、横に読んでつなげた並びになります。`digits_data.data` には、全部の画像が、最初から64個の1列に並べ替えた形で入っています。確かめます。

```python
digit_features = digit_images.reshape(len(digit_images), -1)   # -1 は「残りの大きさを自動で決める」
print(digit_features.shape)
print("data と同じか：", np.array_equal(digit_features, digits_data.data))
```

形は `(1797, 64)` で、`digits_data.data` と同じです（`True` と表示されます）。この `(1797, 64)` の表は、第10回「たくさんの列を少なくまとめる（次元削減）」でも使った、「1行が1枚の画像、1列が1つの画素」の表です。64個の画素が、64個の特徴量になります。

### やってみよう

`flat_image = first_image.reshape(64)` を、`first_image.reshape(4, 16)` に変えて、形と中身を `print` してみましょう。表の形だけが変わって、並びの順番は同じです。確かめたら、`reshape(64)` に戻します。

## 画素をそのまま特徴量にして、分類する

準備ができたので、第5回「分類」のロジスティック回帰に、64個の画素をそのまま渡して、どの数字かを予想させます。第7回「過学習と正則化」・第8回「近いものの多数決（k 近傍法）」と同じく、**練習用と確かめ用に分け**、確かめ用の正解率を見ます（`stratify=digit_labels` は、第8回「近いものの多数決（k 近傍法）」と同じく、数字の割合を練習用と確かめ用でそろえる指定です）。

標準化については、次の節で考えます。ここではまず、第8回「近いものの多数決（k 近傍法）」と同じように、標準化を `make_pipeline` でつないで、練習用だけで平均とばらつきを決めます。

```python
train_features, test_features, train_labels, test_labels = train_test_split(
    digit_features, digit_labels, test_size=0.3, random_state=0, stratify=digit_labels
)
print("練習用：", train_features.shape, " 確かめ用：", test_features.shape)

pixel_model = make_pipeline(StandardScaler(), LogisticRegression(max_iter=2000))
pixel_model.fit(train_features, train_labels)

print("練習用の正解率：", round(pixel_model.score(train_features, train_labels), 3))
print("確かめ用の正解率：", round(pixel_model.score(test_features, test_labels), 3))
```

練習用は `1257` 枚、確かめ用は `540` 枚です。練習用の正解率は `0.998`、確かめ用は `0.972` です。10種類の中から選ぶのに、画素をそのまま渡しただけで、確かめ用の約97%が当たりました。練習用との差は、小さいですが、あります。

これだけの画像の分類が、特別な道具なしで、いままでの回の道具だけでできる、というのが大事な点です。

## 標準化は必要か

第8回「近いものの多数決（k 近傍法）」では、単位や大きさの違う特徴量を標準化しないと、大きい値の特徴量だけで距離が決まってしまう、と見ました。画素は、どれも同じ単位（明るさ）で、0 から 16 までの同じ範囲なので、標準化しなくても、その心配はありません。標準化の有無で、実際にどう変わるかを、ロジスティック回帰と k 近傍法の両方で見ます。

```python
models = {
    "ロジスティック回帰（標準化なし）": LogisticRegression(max_iter=2000),
    "ロジスティック回帰（標準化あり）": make_pipeline(StandardScaler(), LogisticRegression(max_iter=2000)),
    "k 近傍法（標準化なし）": KNeighborsClassifier(n_neighbors=5),
    "k 近傍法（標準化あり）": make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=5)),
}
for name, model in models.items():
    model.fit(train_features, train_labels)
    print(f"{name}  確かめ用の正解率：{model.score(test_features, test_labels):.3f}")

# 様子を見るためだけに、練習用を標準化してみる（56番は左下の画素、28番は真ん中あたりの画素）
scaled_train = StandardScaler().fit_transform(train_features)
for pixel in [56, 28]:
    print(f"{pixel}番の画素：0 でない画像 {(train_features[:, pixel] > 0).sum()} 枚、標準化した後の最大値 {scaled_train[:, pixel].max():.1f}")
```

確かめ用の正解率は、ロジスティック回帰は、標準化なしが `0.961`、ありが `0.972` です。k 近傍法は、標準化なしが `0.980`、ありが `0.970` です。標準化は、ロジスティック回帰では少し上がり、k 近傍法では少し下がりました。ただし、確かめ用は540枚なので、1枚の違いが `0.002` ほどで、`0.972` と `0.961` の差は6枚、`0.980` と `0.970` の差は5枚です。この程度の差で、どちらが良いとは言い切れません（分け方を変えれば、値は変わります）。

標準化は、いつも必要ではありません。画素のように、どの特徴量も同じ単位で、範囲がそろっているときは、標準化しなくても動きます。標準化すると、変化の小さい画素（ほとんどの画像で 0 の端のほう）が、大きく引き伸ばされる、ということも起きます。左下の56番の画素は、練習用1257枚のうち、0 でない画像が `1` 枚だけで、標準化した後の最大値は `35.4` です。真ん中あたりの28番の画素（最大値 `1.0`）と比べて、ずっと大きな値になります。56番の画素は、もとは、たまたま1枚だけインクが入っていた画素です（k 近傍法で標準化すると正解率が下がった理由が、これだと確かめたわけではありません）。どちらを使うかは、確かめ用で確かめて決めます。いずれの場合も、標準化の平均とばらつきは、練習用だけから決める（`make_pipeline` でつなぐ）ことは同じです。

この回では、これ以降、標準化ありのロジスティック回帰 `pixel_model` を使います。

### やってみよう

上の `n_neighbors=5` を、`1` や `15` に変えて、k 近傍法の正解率がどう変わるかを見てみましょう。確かめたら、`5` に戻します。

## 間違えた画像を並べて見る

正解率は `0.972` でしたが、残りの `0.028`、つまり 540 枚のうち 15 枚は、間違えています。数字だけでは、どんな画像で間違えたのか分かりません。**間違えた画像を、実際に並べて見る**ことは、モデルの弱点を知る、基本の作業です。

```python
test_pred = pixel_model.predict(test_features)
wrong_numbers = np.where(test_pred != test_labels)[0]   # 予想が正解と違った画像の番号
print("間違えた枚数：", len(wrong_numbers))

test_images = test_features.reshape(-1, 8, 8)   # 表示するために、8×8 の形に戻す

fig, axes = plt.subplots(2, 5, figsize=(10, 4.5))
for ax, number in zip(axes.ravel(), wrong_numbers[:10]):
    ax.imshow(test_images[number], cmap="gray_r")
    ax.set_title(f"正解 {test_labels[number]} → 予想 {test_pred[number]}")
    ax.axis("off")
plt.show()
```

`np.where(条件)` は、条件が成り立つ要素の番号を返します。ここでは、予想と正解が違った画像の番号です。間違えた枚数は `15` 枚で、図には、そのうち最初の10枚を並べました（`wrong_numbers[:10]`）。

それぞれの画像の上には、正解と予想を書きました。8×8 しかない小さな画像なので、形がつぶれたり崩れたりして、人間が見ても迷いそうなものがあります。たとえば、右下の「正解 8」の画像は、縦の1本線に近い形で、「1」と予想されたのも、うなずけなくはありません。「どれも、人間なら迷わず読める」とは限らない、という点を、自分の目で確かめてください（ここでは見た目の印象を述べただけで、読みにくい画像を数えてはいません）。残りの5枚は、図に出していません。`wrong_numbers[:10]` を `wrong_numbers[5:15]` に変えると、後ろの5枚も見られます（見たら `[:10]` に戻します）。

## 混同行列で、間違えやすい組を見る

間違いが全体で15枚あるとき、**どの数字を、どの数字と間違えたのか**を調べるのが、混同行列です。第5回「分類」と第6回「分類の評価」で使った `confusion_matrix` を、10種類の分類に使います。行が**正解**、列が**予想**で、どちらも小さい順に並びます。対角線（左上から右下）は当たった枚数、それ以外が間違いです。

```python
cm = confusion_matrix(test_labels, test_pred)
cm_table = pd.DataFrame(cm, index=[f"正解{i}" for i in range(10)], columns=[f"予想{i}" for i in range(10)])
print(cm_table)
```

対角線の数が大きく、そこから外れた数が、間違いです。間違いだけを見やすくするために、対角線を 0 にして、図にします。

```python
error_table = cm.copy()
np.fill_diagonal(error_table, 0)   # 対角線（当たった分）を 0 にして、間違いだけを残す

fig, ax = plt.subplots(figsize=(6, 5))
ax.imshow(error_table, cmap="Reds")
for row in range(10):
    for col in range(10):
        if error_table[row, col] > 0:
            text_color = "white" if error_table[row, col] >= 3 else "black"   # 濃いマスは白い字にする
            ax.text(col, row, str(error_table[row, col]), ha="center", va="center", color=text_color)
ax.set_xticks(range(10))
ax.set_yticks(range(10))
ax.set_xlabel("予想")
ax.set_ylabel("正解")
ax.set_title("間違いだけの混同行列")
plt.show()

worst_row, worst_col = np.unravel_index(error_table.argmax(), error_table.shape)
print(f"いちばん多い間違い：正解 {worst_row} を、{worst_col} と予想（{error_table[worst_row, worst_col]} 枚）")
```

`np.unravel_index` は、`argmax`（いちばん大きい値の番号）が返す1つの番号を、（行, 列）の2つの番号に直す関数です。

いちばん多い間違いは、**正解 `8` を、`1` と予想**したもので、`3` 枚です。ほかの間違いは、どれも1枚ずつです。`8` は、輪が2つあるので、細く書かれると、縦の1本線の `1` に似る、という見方はできそうです。ただし、確かめ用の数が少なく、「3枚」と「1枚」の差は、分け方を変えれば入れ替わることがあります。そのため、「`8` と `1` は間違えやすい組だ」と言い切るのではなく、「このデータの、この分け方では、`8` を `1` と間違えた例が目立った。画像を見て確かめる価値がある」と読みます。

間違いやすい組が分かると、そこを重点的に、画像を見たり、データを足したり、別の特徴量を考えたりできます。

## 位置が少しずれるだけで、画素は大きく変わる

ここまでは、うまくいきました。しかし、「画素をそのまま特徴量にする」やり方には、大きな弱さがあります。**数字の位置が1画素ずれるだけで、64個の特徴量の値が、大きく変わる**ことです。

人間は、数字が少し右にずれても、同じ数字だと分かります。ところが、モデルにとって、「左から3番目の画素」と「左から4番目の画素」は、まったく別の特徴量です。位置がずれると、別の特徴量に値が移ってしまいます。

確かめ用の画像を、すべて**右へ1画素ずらして**、予想させてみます。ずらすとき、右へはみ出した分は捨て、空いた左側は 0（白）で埋めます。コードの `[:, :, amount:]` は「全部の枚数、全部の行の、左から `amount` 列を除いた残り」、`[:, :, :-amount]` は「同じく、右端の `amount` 列を除いた残り」を表します。元の画像の後者を、新しい配列の前者の場所に入れると、右へずれます。

```python
def shift_right(images, amount):
    """画像の形の配列（枚数, 縦, 横）を、右へ amount 画素ずらして返す（amount は 1 以上）。
    はみ出した分は捨て、空いた左側は 0（白）で埋める"""
    shifted = np.zeros_like(images)
    shifted[:, :, amount:] = images[:, :, :-amount]
    return shifted

shifted_images = shift_right(test_images, 1)
shifted_features = shifted_images.reshape(len(shifted_images), -1)

print("そのままの確かめ用の正解率：", round(pixel_model.score(test_features, test_labels), 3))
print("1画素ずらした確かめ用の正解率：", round(pixel_model.score(shifted_features, test_labels), 3))
print("右端の列の明るさが、全体の明るさに占める割合：", round(test_images[:, :, -1].sum() / test_images.sum(), 4))

fig, axes = plt.subplots(2, 5, figsize=(12, 4.5))
for col in range(5):
    axes[0, col].imshow(test_images[col], cmap="gray_r")
    axes[0, col].set_title(f"そのまま（正解 {test_labels[col]}）")
    axes[1, col].imshow(shifted_images[col], cmap="gray_r")
    axes[1, col].set_title(f"右へ1画素（予想 {pixel_model.predict(shifted_features[col:col + 1])[0]}）")
for ax in axes.ravel():
    ax.axis("off")
plt.show()
```

そのままの正解率は `0.972` ですが、1画素ずらすと、`0.389` まで下がります。人間の目には、ほとんど同じに見える画像なのに、10種類から当てる問題で、当たるのは4割弱になりました（でたらめに選んでも、およそ1割は当たります）。なお、ずらすときに、右端の列は捨てられますが、右端の列のインクは、全体の `0.0027`（約0.3%）で、ごくわずかです。正解率が大きく下がったのは、捨てた分のためではなく、**位置のずれ**のためです。図の下の段の「予想」を見ると、5枚のうち4枚で、ずらしただけで予想が外れています（たとえば、左端の `1` は `7` と予想されました）。

なぜそうなるのかを、数で見ます。「1」の画像について、**そのままの画像**と**1画素ずらした同じ画像**、**別の数字（7）の画像**、**別の「1」の画像**の間の距離を比べます。距離は、第8回「近いものの多数決（k 近傍法）」で使った、2点の間の距離と同じものです（64個の画素ごとの差を2乗して足し、平方根を取ります。`np.linalg.norm` は、これを計算する NumPy の関数です）。

```python
one_number = np.where(test_labels == 1)[0][0]            # 確かめ用の、最初の「1」
other_one_number = np.where(test_labels == 1)[0][1]      # 確かめ用の、2つ目の「1」
seven_number = np.where(test_labels == 7)[0][0]          # 確かめ用の、最初の「7」

dist_shifted = np.linalg.norm(test_features[one_number] - shifted_features[one_number])
dist_seven = np.linalg.norm(test_features[one_number] - test_features[seven_number])
dist_other_one = np.linalg.norm(test_features[one_number] - test_features[other_one_number])

print("同じ「1」を、1画素ずらしたものとの距離：", round(dist_shifted, 1))
print("別の数字「7」との距離：", round(dist_seven, 1))
print("別の「1」との距離：", round(dist_other_one, 1))
```

この組では、同じ「1」を1画素ずらしただけの距離が `52.9` で、別の数字「7」との距離 `52.8` と、ほぼ同じです。別の「1」との距離 `33.5` よりも、ずっと遠くなっています。画素をそのまま使うと、「同じ数字を少しずらしたもの」が、「別の数字」と同じくらい違うものとして扱われる、ということです（この数は、選んだ3枚での値で、いつもこの大小になる、という意味ではありません）。

### やってみよう

`shift_right(test_images, 1)` の `1` を `2` に変えて、正解率がどう変わるかを見てみましょう。確かめたら、`1` に戻します。

### ずらした画像も、練習に混ぜてみる

弱さへの、素朴な手当ては、**ずらした画像も練習用に混ぜて学習する**ことです。位置のずれた画像も「この数字だ」と教えておけば、ずれにも対応できるかもしれません。練習用の画像を、右へ1画素ずらしたものを足して、元の2倍にし、学習し直します。

ずらした画像を作るのは、**練習用からだけ**です。確かめ用の画像をずらして練習に混ぜると、確かめ用の画像の中身が練習の側に入り込み（データの漏れ）、確かめ用の正解率が実際より良く見えてしまいます。

```python
train_images = train_features.reshape(-1, 8, 8)
shifted_train_features = shift_right(train_images, 1).reshape(len(train_images), -1)

mixed_features = np.vstack([train_features, shifted_train_features])   # 縦に重ねて、2倍の枚数にする
mixed_labels = np.concatenate([train_labels, train_labels])             # 正解も同じものを2回並べる

mixed_model = make_pipeline(StandardScaler(), LogisticRegression(max_iter=3000))
mixed_model.fit(mixed_features, mixed_labels)

print("そのままの確かめ用の正解率：", round(mixed_model.score(test_features, test_labels), 3))
print("1画素ずらした確かめ用の正解率：", round(mixed_model.score(shifted_features, test_labels), 3))
```

1画素ずらした確かめ用の正解率は、`0.389` から `0.933` に上がりました。一方で、そのままの確かめ用の正解率は、`0.972` から `0.943` に、少し下がりました。ここで手当てしたのは、「右へ1画素」のずれだけです。左へのずれや、上下のずれ、2画素以上のずれには、別に手当てが要ります。また、そのままの画像の正解率が少し下がったように、良くなる面と悪くなる面があるので、確かめて使います。この、画像を加工して練習用の数を増やす考え方（データ拡張と呼びます）は、機械学習でよく使われるので、頭の片隅に置いておいてください。

## 画像に強いやり方は、別の道具

画素をそのまま1列に並べると、「どの画素が隣り合っているか」という、画像の大事な情報が捨てられます。画像では、隣り合った画素のまとまり（線、角、輪など）が大事で、それが少しずれても、同じものとして扱いたくなります。

こうした画像の性質を生かした方法として、**畳み込みニューラルネットワーク**という名前のものが、画像の分類によく使われます。この回では、名前を挙げるだけにします。ディープラーニングで画像を分類する話は、教材5「ディープラーニングの基本と AI の使い方」の第1部 第8回「画像の分類」で扱います。

この回の、画素をそのまま使うやり方は、「画像を数として扱う」最初の一歩です。簡単な画像なら、第5回「分類」や第8回「近いものの多数決（k 近傍法）」の道具で、十分に動きます。ただし、画像が大きくなる（たとえば、写真1枚は何万、何百万個の画素です）と、特徴量の数が非常に多くなり、位置のずれにも弱いので、別のやり方が欲しくなります。

## 実例：自信のないものを、人に回す

画像の分類を、実際の仕事に使う場面を考えます。たとえば、手書きの数字を機械で読み取る仕事で、間違いを減らしたいとします。第5回「分類」で見た `predict_proba`（各種類である確率を返す）を使って、**モデルが自信を持てないものだけ、人が確認する**という使い方ができます。

モデルの確率のうち、いちばん大きいものが `0.9` 以上なら機械の答えをそのまま採用し、それ未満なら、人に回します。

```python
probabilities = pixel_model.predict_proba(test_features)
top_probability = probabilities.max(axis=1)       # 1枚ごとの、いちばん大きい確率
is_confident = top_probability >= 0.9             # 自信がある（機械に任せる）画像

auto_correct = (test_pred[is_confident] == test_labels[is_confident]).mean()
human_correct = (test_pred[~is_confident] == test_labels[~is_confident]).mean()   # ~ は「True と False を入れ替える」記号

print(f"機械に任せる：{is_confident.sum()} 枚（{is_confident.mean():.1%}）、そのうち当たった割合 {auto_correct:.3f}")
print(f"人に回す：{(~is_confident).sum()} 枚、そのうち、機械の予想が当たっていた割合 {human_correct:.3f}")
print("全体の正解率：", round((test_pred == test_labels).mean(), 3))
```

機械に任せるのは `471` 枚（`87.2%`）で、その当たった割合は `0.992` です。人に回すのは `69` 枚で、機械の予想が当たっていた割合は `0.841` です。全体の正解率は `0.972` のままです（しきい値は、どの画像を人に回すかを決めるだけで、機械の予想そのものは変えません）。間違い15枚のうち、約11枚は人に回す側に入り、機械に任せる側に残る間違いは約4枚です。つまり、**人が全体の約13%を確認し、そこで正しく直せれば、確認されないまま残る間違いを、15枚から4枚ほどに減らせる**、ということです。

ただし、2つ注意があります。第1に、確率は、モデルの自信であって、**当たる確率そのもの**ではありません（モデルが自信過剰になることがあります）。第2に、`0.9` という値は、ここでは、きりの良い値を手で選んだだけです。確かめ用の結果を見ながら、いちばん良いしきい値を探すと、確かめ用に合わせて選んだことになり、確かめ用の結果が実際より良く見えてしまいます（第7回「過学習と正則化」で、alpha を確かめ用で選ぶときに見たのと同じ注意です）。実際に使うときは、練習用の一部を取り分けるなど、確かめ用とは別のデータでしきい値を決め、確かめ用は最後に確かめるだけに使います。選び方は、第17回「交差検証とパラメータの調整」で扱います。

## 例題

### 問1（コードを少し変える）

次のコードは、`digit_images` の `0` 番目の画像の形、正解、いちばん濃い画素の値、画素の値の合計を表示します（正解は `0`）。動かしたあと、下の空のセルで、番号を `100` と `1000` に変えて、それぞれ表示してください。画素の値の合計は、数字によって違いがあるように見えますか。

```python
for number in [0]:
    print(number, digit_images[number].shape, digit_labels[number], digit_images[number].max(), digit_images[number].sum())
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。for 文の [0] の部分に 100 と 1000 を入れて、同じ print を動かしたいです。答えは言わずに、ヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、`pixel_model` に、確かめ用の画像を**右へ1画素ずらしたもの**を渡して、正解率を表示します（`0.389` です）。動かしたあと、下の空のセルで、**左へ1画素ずらした**ときの正解率を表示してください。左へずらすには、`shift_right` と同じ考えで、ずらしたあとの配列の `[:, :, :-1]` に、元の配列の `[:, :, 1:]` を入れます。右へずらしたときと、同じくらい下がりますか。

```python
right_shifted = shift_right(test_images, 1).reshape(len(test_images), -1)
print(round(pixel_model.score(right_shifted, test_labels), 3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。NumPy の（枚数, 8, 8）の配列を、左へ1画素ずらしたいです。空いた右端は 0 で埋めたいです。答えは言わずに、np.zeros_like を使った書き方のヒントを 1 つだけください。」

### 問3（自分で書く）

本文の `train_features` などを使って、`KNeighborsClassifier(n_neighbors=5)` に、練習用を `fit` し、**確かめ用の画像を右へ1画素ずらしたもの**（`shifted_features`）の正解率を表示してください。そのあと、ロジスティック回帰の `pixel_model` の正解率（`0.389`）と比べて、どちらが高いか、答えてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。KNeighborsClassifier を練習用で fit して、ずらした画像の特徴量の正解率を score で出したいです。答えは言わずに、手順のヒントを 1 つだけください。」

### 問4（自分で書く）

数字の `4` と `9` だけを取り出して、2種類の分類をします。`train_labels` と `test_labels` が `4` か `9` のものだけを選び、標準化なしの `LogisticRegression(max_iter=2000)` で学習して、確かめ用の混同行列を表示してください（`np.isin(配列, [4, 9])` で、`4` か `9` のところが `True` になります）。何枚、間違えましたか。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。np.isin で 4 か 9 の行だけを選んで、練習用と確かめ用を作り、LogisticRegression で学習して confusion_matrix を出したいです。答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- 画像は、画素の明るさを並べた数の表。白黒は2次元（縦×横）、カラーは3次元（縦×横×3色）の配列。`imshow` で数の表を画像として見られる
- 8×8 の画像は、`reshape` で64個の1列にすれば、特徴量として、第5回「分類」のロジスティック回帰や、第8回「近いものの多数決（k 近傍法）」にそのまま渡せる。画素は同じ単位なので、標準化は必須ではなく、確かめ用で確かめて決める
- 正解率だけでなく、間違えた画像を並べて見る。混同行列で、どの数字をどの数字と間違えたかを調べる。ただし、1枚2枚の違いで、間違えやすい組を言い切らない
- 画素をそのまま使うと、位置が1画素ずれるだけで、特徴量が大きく変わり、正解率が大きく下がる。ずらした画像を練習用だけに混ぜる手当てもあるが、画像に強い方法は別にある（畳み込みニューラルネットワーク）

## 解答

### 問1の解答

```python
for number in [0, 100, 1000]:
    print(number, digit_images[number].shape, digit_labels[number], digit_images[number].max(), digit_images[number].sum())
```

出力は、`0 (8, 8) 0 15.0 294.0`、`100 (8, 8) 4 16.0 269.0`、`1000 (8, 8) 1 16.0 268.0` です（番号、形、正解、いちばん濃い値、合計の順）。形は、どれも `(8, 8)` です。合計は、`294`、`269`、`268` で、少し違います。ただし、3枚を見ただけで、「数字ごとに合計がこう違う」とは言えません（書き方の濃さや太さでも変わります）。

### 問2の解答

```python
left_shifted = np.zeros_like(test_images)
left_shifted[:, :, :-1] = test_images[:, :, 1:]
left_shifted_features = left_shifted.reshape(len(left_shifted), -1)
print(round(pixel_model.score(left_shifted_features, test_labels), 3))
```

出力は `0.333` です。右へ1画素ずらしたときの `0.389` と同じくらい、大きく下がります。位置のずれは、右でも左でも、画素をそのまま使うモデルには大きな問題になる、ということです。

### 問3の解答

```python
knn_model = KNeighborsClassifier(n_neighbors=5)
knn_model.fit(train_features, train_labels)
print(round(knn_model.score(shifted_features, test_labels), 3))
```

出力は `0.596` です。ロジスティック回帰の `0.389` より高いですが、そのままの確かめ用での `0.980` からは、大きく下がっています。どちらも、位置のずれに弱いことに変わりはありません。なぜ k 近傍法のほうが高かったのかは、この結果だけからは分かりません。この差が、いつも成り立つとも言えません。

### 問4の解答

```python
train_mask = np.isin(train_labels, [4, 9])
test_mask = np.isin(test_labels, [4, 9])

pair_model = LogisticRegression(max_iter=2000)
pair_model.fit(train_features[train_mask], train_labels[train_mask])

pair_pred = pair_model.predict(test_features[test_mask])
print(confusion_matrix(test_labels[test_mask], pair_pred))
```

出力は、次の表です（行が正解 `4`、`9`、列が予想 `4`、`9` の順）。

```text
[[53  1]
 [ 0 54]]
```

確かめ用の `4` と `9` は合わせて `108` 枚で、間違えたのは `1` 枚（`4` を `9` と予想）です。正解率は `0.991` です。なお、本文の10種類の分類の混同行列では、`4` と `9` を取り違えた画像は0枚でした。2種類に絞った分類は、10種類の分類とは別の問題なので、正解率をそのまま比べることはできません。また、間違いが1枚だけなので、「`4` を `9` と間違えやすい」と言い切ることもできません。

次の回：第13回「通してやってみる」
