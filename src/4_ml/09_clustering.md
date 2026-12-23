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

# 教材4「機械学習」第9回　似たもの同士をまとめる（クラスタリング）

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/09_clustering.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 答え（ラベル）のないデータを似たものどうしのまとまりに分けるクラスタリングの考えと、k-means の手順（中心を置く、近い中心に割り当てる、中心を平均に動かす、の繰り返し）が説明できる
- `KMeans` で動かし、初めの中心で結果が変わること（`n_init`、`random_state`）、番号に意味が無いこと、特徴量の大きさをそろえる必要を、実際に確かめられる
- グループの数の決め方の入口（エルボー法、シルエット係数）が分かり、k-means が苦手な形があることも言える。買い物の記録のような身近なデータで、グループに分けて読み取れる

## 先に済ませておく回

- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材4 第2回「機械学習とは」
- 教材4 第8回「近いものの多数決（k 近傍法）」

## 答えのないデータを、まとまりに分ける：クラスタリング

第2回「機械学習とは」の表で、**教師なし学習**を「答えのないデータから、まとまりや構造を見つける」ものとして紹介しました（例：似たお客さんをグループに分ける）。これまでの回（第4回「回帰」、第5回「分類」、第8回「近いものの多数決（k 近傍法）」など）は、どれも**答え（ラベル）つき**のデータで練習する、教師あり学習でした。

この回の**クラスタリング**（clustering）は、答えのないデータを、**似たものどうしのまとまり（クラスタ）**に分ける方法です。クラスタは「房」「かたまり」という意味ですが、この回では、分けた1つ1つのまとまりを「グループ」とも呼びます。

分類との違いは、「正解の種類」が最初から決まっていないことです。たとえば、買い物の記録だけがあって、お客さんが何種類いるのかも分かっていないとき、「似た買い方をする人たち」をデータから見つけます。

この回では、いちばん基本的な **k-means**（ケーミーンズ）法を使います。まず準備をします（`matplotlib-fontja` は、グラフの中で日本語を使うためで、数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

from sklearn.datasets import make_blobs, make_moons, load_wine, load_iris
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score
from sklearn.preprocessing import StandardScaler
```

練習用のデータは、`make_blobs`（点が何か所かに固まって散らばったデータを、その場で作る関数）で作ります。点は2つの特徴量（横と縦の位置）をもちます。`make_blobs` は、作るときに「本当はどの塊から作った点か」も一緒に返してくれます。これは**この回の練習のためだけ**に使います。k-means には渡しません。

```python
# 3つの塊から、点を150個作る（乱数は固定）
blob_points, blob_true = make_blobs(n_samples=150, centers=3, cluster_std=1.0, random_state=0)
print(blob_points.shape)
print(np.bincount(blob_true))   # 塊ごとの点の数（np.bincount は 0, 1, 2 が何個ずつあるかを数える）

fig, ax = plt.subplots(figsize=(5.5, 4.5))
ax.scatter(blob_points[:, 0], blob_points[:, 1], color="gray", edgecolor="black")
ax.set_xlabel("特徴量1（横）")
ax.set_ylabel("特徴量2（縦）")
ax.set_title("答え（色）のないデータ")
plt.show()
```

`(150, 2)` と `[50 50 50]` が出ます。図の点は、すべて同じ灰色です。人の目には、いくつかの塊が見えます。これを、計算で分けるのがクラスタリングです。

## k-means の考え：中心を置いて、動かして、繰り返す

k-means は、グループの数 k を**先に決めて**、次の手順を繰り返します。

1. 中心を k 個、適当に置く（初めは、データの点の中から k 個を選ぶことが多い）
2. どの点も、**いちばん近い中心**のグループに入れる（割り当てる）
3. 各グループの中心を、そのグループの点の**平均の位置**に動かす
4. 2 と 3 を、中心がほとんど動かなくなるまで繰り返す

ここでの k は、第8回「近いものの多数決（k 近傍法）」の k（近いものを何個見るか）とは別のもので、「グループの数」です。名前は似ていますが、別の方法です。

この手順を、NumPy で書いて、数回分を図にします。点と中心の距離の計算は、第8回「近いものの多数決（k 近傍法）」と同じ、差の2乗の合計の平方根です。次のコードの `blob_points[:, None, :] - centers[None, :, :]` は、「150個の点」と「3個の中心」のすべての組み合わせの差を、一度に出す書き方です。`None` を置いた位置に長さ1の軸が増えて、150×1×2 と 1×3×2 の形になり、引き算すると、NumPy が長さ1の軸を自動で広げて、150×3×2 の差ができます（教材1 第1部 第10回「NumPy」では扱っていない、新しい書き方です。分からなければ AI に聞いてみましょう）。最後の軸（横と縦の2つ）で足すので、結果は、150行3列の距離の表になります。

また、**距離の2乗の合計**（各点と、その点が入ったグループの中心との距離の2乗を、全部足した数）も出します。中心の近くに点が集まっているほど小さくなる数で、あとで使います。

```python
rng = np.random.default_rng(1)
# 1. 初めの中心：点の中から3個を選ぶ
centers = blob_points[rng.choice(len(blob_points), 3, replace=False)]   # rng.choice：0〜149 の番号から、重ならずに3個選ぶ
print("初めの中心：")
print(centers.round(2))

group_colors = ["tab:blue", "tab:orange", "tab:green"]
fig, axes = plt.subplots(1, 4, figsize=(15, 3.8), sharex=True, sharey=True)
for step, ax in enumerate(axes):
    # 2. 150個の点と3個の中心の距離（150行3列）。いちばん近い中心の番号が、その点のグループ
    distances = np.sqrt(((blob_points[:, None, :] - centers[None, :, :]) ** 2).sum(axis=2))
    assigned = distances.argmin(axis=1)
    # 各行（各点）から、割り当てた中心の列の距離だけを取り出して、2乗して足す
    total = (distances[np.arange(len(blob_points)), assigned] ** 2).sum()   # 距離の2乗の合計
    print(f"{step + 1}回目の割り当て：距離の2乗の合計 {total:.1f}、各グループの点の数 {np.bincount(assigned, minlength=3)}")

    # 図：点を、いまのグループの色で塗る。星が、そのときの中心
    for group in range(3):
        ax.scatter(blob_points[assigned == group, 0], blob_points[assigned == group, 1],
                   color=group_colors[group], edgecolor="black", alpha=0.7, label=f"グループ {group}")
    ax.scatter(centers[:, 0], centers[:, 1], marker="*", s=300, color="red", edgecolor="black", label="中心")
    ax.set_title(f"{step + 1}回目の割り当て（合計 {total:.1f}）")
    ax.set_xlabel("特徴量1（横）")

    # 3. 中心を、各グループの点の平均の位置に動かす
    centers = np.array([blob_points[assigned == group].mean(axis=0) for group in range(3)])
axes[0].set_ylabel("特徴量2（縦）")
axes[0].legend(fontsize=7)
plt.show()
```

出力の `初めの中心` は、2つが近くに並び、もう1つが離れた位置です。距離の2乗の合計は、`542.7`、`285.3`、`266.4`、`263.3` と、回を重ねるたびに小さくなります。手順2（いちばん近い中心に入れ直す）も、手順3（中心を平均の位置に動かす）も、この合計を増やさない動きなので、合計は、回ごとに小さくなるか、同じままです。

図は、左から1回目、2回目、3回目、4回目の割り当てです。色の点がグループ（青、橙、緑）、赤い星がそのときの中心です。1回目は、近くに並んだ2つの中心（青と橙）が右側の点を分け合うので、青のグループは上の狭い範囲だけです。2回目で、青と橙の中心が大きく動いて、塗り分けが変わります。3回目、4回目の動きは小さくなります。この例では、3回目から4回目へ、合計は `266.4` から `263.3` へ、ほとんど変わっていません。

手順を続けると、中心は、ある所で動かなくなります（収束と言います）。次のように、あと2回分を続けて、合計の変化を確かめます。

```python
for step in range(4, 6):
    distances = np.sqrt(((blob_points[:, None, :] - centers[None, :, :]) ** 2).sum(axis=2))
    assigned = distances.argmin(axis=1)
    total = (distances[np.arange(len(blob_points)), assigned] ** 2).sum()
    print(f"{step + 1}回目の割り当て：距離の2乗の合計 {total:.1f}")
    centers = np.array([blob_points[assigned == group].mean(axis=0) for group in range(3)])
```

`263.0`、`263.0` と出て、5回目と6回目は同じ値です。ここで止めてよいことになります（`KMeans` は、動きが十分に小さくなったところで止まります）。

### やってみよう

`rng = np.random.default_rng(1)` の `1` を `2`、`3` などに変えて（初めの中心を変えて）、最後の `距離の2乗の合計` がどう変わるかを見てみましょう（図のセルと、続きの2回分のセルを、順に実行し直します）。初めの中心によって、途中の様子や、最後の値が変わることがあります。

## scikit-learn の `KMeans` で動かす

手順を自分で書かなくても、scikit-learn の `KMeans` が全部やってくれます。使い方は、第2回「機械学習とは」の `fit` と同じ形ですが、**ラベルは渡しません**（`fit` に、特徴量だけを渡します）。

```python
kmeans_model = KMeans(n_clusters=3, n_init=10, random_state=0)
kmeans_model.fit(blob_points)

print(kmeans_model.labels_[:10])           # 最初の10個の点が、どのグループに入ったか（番号）
print(np.bincount(kmeans_model.labels_))   # グループごとの点の数
print(kmeans_model.cluster_centers_.round(2))   # 3個の中心の位置（行が1グループ）
print(round(kmeans_model.inertia_, 1))     # 距離の2乗の合計（inertia：慣性と訳される名前）
```

`n_clusters` が、グループの数 k です。`n_init` と `random_state` は、次の節で説明します。結果の `inertia_` は `262.7`、グループごとの点の数は `[48 50 52]` です（先ほど自分で書いた手順の最後は `263.0` で、少し違います。初めの中心が違うためです）。

新しい点がどのグループに近いかも、`predict` で出せます。

```python
new_points = np.array([[0.0, 4.5], [2.0, 1.0]])   # 新しい点を2個（2次元の形のまま）
print(kmeans_model.predict(new_points))
```

2つの番号が出ます。k-means は「いちばん近い中心の番号」を返しているだけです。

分けた結果を、グループごとに色を変えて図にします。

```python
fig, ax = plt.subplots(figsize=(5.5, 4.5))
for group in range(kmeans_model.n_clusters):   # グループの数だけ繰り返す（いまは 3）
    mask = kmeans_model.labels_ == group   # このグループの点だけ選ぶ
    ax.scatter(blob_points[mask, 0], blob_points[mask, 1], edgecolor="black", alpha=0.7, label=f"グループ {group}")
centers_now = kmeans_model.cluster_centers_
ax.scatter(centers_now[:, 0], centers_now[:, 1], marker="*", s=300, color="red", edgecolor="black", label="中心")
ax.set_xlabel("特徴量1（横）")
ax.set_ylabel("特徴量2（縦）")
ax.legend()
plt.show()
```

3つの色のグループと、3つの赤い星（中心）が見えます。塊の境目あたりの点は、どちらの塊に入るかが微妙で、本当の塊（`blob_true`）とは、少しだけずれる点があります。

### やってみよう

`KMeans(n_clusters=3, ...)` の `3` を `2` と `5` に変えて（`fit` のセルから、図のセルまでを実行し直します）、図がどう変わるかを見てみましょう。k-means は、k を決められたら、その数に分けようとします。データに合っているかは、別の話です（次の節以降で扱います）。

## グループの番号に、意味は無い

k-means が付ける番号（`0`、`1`、`2`）は、3つの中心を区別するために付けた名前にすぎません（どの中心が何番になるかは、初めの中心の選ばれ方などで決まります）。「`0` が大きいグループ」「`2` が特別なグループ」といった意味は、ありません。

確かめます。今は、作ったときの本当の塊（`blob_true`）が手元にあるので、k-means の番号との対応表（行が本当の塊、列が k-means の番号）を作ります。`pd.crosstab` は、2つの並びの組み合わせが何個ずつあるかを数えて、表にする pandas の道具です（教材1 第1部 第11回「pandas」では扱っていない、新しい道具です）。乱数の種（`random_state`）だけを変えて、2回やります。

```python
for seed in [0, 2]:
    model = KMeans(n_clusters=3, n_init=10, random_state=seed).fit(blob_points)
    table = pd.crosstab(blob_true, model.labels_, rownames=["本当の塊"], colnames=["k-means の番号"])
    print(f"random_state={seed}")
    print(table)
```

`random_state=0` は、本当の塊 `0` の点のうち43個が番号 `0` に、塊 `1` のうち48個が番号 `2` に、塊 `2` のうち45個が番号 `1` に入ります。`random_state=2` は、塊 `0` のうち43個が番号 `2`、塊 `1` のうち48個が番号 `1`、塊 `2` のうち45個が番号 `0` です。

分け方はほぼ同じなのに、番号の付き方が入れ替わっています。したがって、次のことに気をつけます。

- 番号が同じかどうかで、2回の結果を比べてはいけない（同じ分け方でも、番号は入れ替わりうる）
- 「このグループは何者か」は、番号からは分からない。グループの中の点の平均を見るなど、**自分で読んで名前を付ける**（この回の最後の実例で、やってみます）

なお、本当の塊に入るはずの点が、別のグループに入ることもあります（上の表の `5`、`2`、`3` などの小さい数）。点の散らばりが重なっているところは、どちらの塊か決まらないためです。

### やってみよう

`seed` に `1` や `3` を入れて、表を見てみましょう。番号の入れ替わりかたは変わりますが、各行でいちばん大きい数（43、48、45 に近い数）は、どの `random_state` でもあまり変わらないはずです。

## 初めの中心で、結果が変わる

k-means は、初めの中心の置き方によって、最後にたどり着く分け方が変わることがあります。確かめるために、4つの塊のデータを作ります。塊ははっきり離れています。

```python
four_points, four_true = make_blobs(n_samples=300, centers=4, cluster_std=0.9, random_state=3)
print(np.bincount(four_true))
```

`[75 75 75 75]` と出ます。

初めの中心を、点の中から無作為に選ぶ設定（`init="random"`）にして、`n_init=1`（初めの中心を1回だけ試す）で、`random_state` を `0` から `9` まで変えて、距離の2乗の合計（`inertia_`）を並べます。`random_state` を変えると、初めの中心の選び方が変わります。

```python
for seed in range(10):
    model = KMeans(n_clusters=4, init="random", n_init=1, random_state=seed).fit(four_points)
    print(seed, round(model.inertia_, 1))
```

10回のうち、`random_state` が `0`、`1`、`4`、`5`、`6` の5回は `503.3`、残りの5回は `1915.6` から `2163.2` の間の値です。**同じデータなのに、約4倍も違います**。距離の2乗の合計は、小さいほど「中心の近くに点が集まっている」ので、ふつうは小さいほうが良い分け方です。

大きかった `random_state=2` と、小さかった `random_state=0` を、並べて図にします。

```python
fig, axes = plt.subplots(1, 2, figsize=(10, 4.2), sharex=True, sharey=True)
for ax, seed in zip(axes, [2, 0]):
    model = KMeans(n_clusters=4, init="random", n_init=1, random_state=seed).fit(four_points)
    ax.scatter(four_points[:, 0], four_points[:, 1], c=model.labels_, cmap="tab10", edgecolor="black", alpha=0.7)
    ax.scatter(model.cluster_centers_[:, 0], model.cluster_centers_[:, 1],
               marker="*", s=300, color="gold", edgecolor="black")
    # \n は、タイトルをそこで改行する印
    ax.set_title(f"random_state={seed}（合計 {model.inertia_:.1f}）\nグループの点の数 {np.bincount(model.labels_)}")
    ax.set_xlabel("特徴量1（横）")
axes[0].set_ylabel("特徴量2（縦）")
plt.show()
```

図の色は、グループの番号を表します（凡例は付けていません）。金色の星が中心です。左の `random_state=2` では、点の数が `[150 30 45 75]` で、真ん中の2つの塊が1つのグループにまとめられ、右上の1つの塊が2つに割れています。右の `random_state=0` は、`[75 75 75 75]` で、4つの塊がそのまま4つのグループになっています。

k-means は、中心を動かして距離の2乗の合計を**少しずつ小さくする**手順です。合計は回ごとに小さくなっていきますが、それは「いまの位置から少し動かしても、もう小さくならない」所で止まるというだけで、いちばん小さい分け方にたどり着く保証はありません。悪い初めの位置からだと、左の図のような所で止まってしまうことがあるのです。対策は、**初めの中心を変えて何回もやり直し、いちばん良かった結果を選ぶ**ことです。これが `n_init` です。

```python
for seed in [2, 3, 7]:
    model = KMeans(n_clusters=4, init="random", n_init=10, random_state=seed).fit(four_points)
    print(seed, round(model.inertia_, 1))
```

`n_init=10` にすると、さきほど大きかった `random_state` の `2`、`3`、`7` も、全部 `503.3` になります。10回のうち、どれかは良い初めの位置にあたったためです。

- `n_init`：初めの中心を変えて、何回やり直すか。多いほど安心だが、かかる時間も、おおよそ回数に比例して増える
- `random_state`：乱数を固定する数。同じ数なら、何度動かしても同じ結果になる（結果を、あとで同じように確かめられる）
- `init`：初めの中心の選び方。この回のここまでの `KMeans` では、設定を書かずに、scikit-learn の初期設定（`"k-means++"`。初めの中心がなるべく離れるように選ぶ工夫）を使っています。上のコードは、違いを見せるために、わざと `"random"` にしました

`n_init` の初期設定は、scikit-learn の版によって違うことがあるので、書いておくほうが安全です（この回の `KMeans` は、`n_init=1` で違いを見せる所のほかは、`n_init=10` と書いています）。ただし、やり直しても、いつも最良の分け方が見つかるとは限りません。「初めの中心で結果が変わりうる」と覚えておいてください。

### やってみよう

`random_state` を `0` から `9` まで変えて10回並べたセルで、`init="random"` を消して（初期設定の `"k-means++"` に戻して）、`n_init=1` のままのとき、`inertia_` がどうなるか見てみましょう。

## グループの数 k を、どう決めるか（入口）

ここまでは k を先に決めていました。しかし、答えのないデータでは、本当に何グループがよいのかは、分かりません。決め方の入口として、2つの目安を見ます。どちらも**目安**で、これで k が決まる、というものではありません。

### エルボー法：距離の2乗の合計が、あまり減らなくなる所

k を `1`、`2`、`3`、… と増やすと、距離の2乗の合計（`inertia_`）は、ほぼ必ず小さくなります（グループが増えれば、中心の近くに点が集まるため。k を点の数と同じにすれば、`0` になります）。そこで、**小さくなり方が急に鈍る所**を探します。グラフにすると、ひじ（elbow）のように曲がって見えるので、エルボー法と呼びます。

### シルエット係数：グループの分かれ具合

シルエット係数は、点ごとに、次の2つの数から出します。

- a：同じグループの、ほかの点までの距離の平均
- b：いちばん近い別のグループの点までの距離の平均

点のシルエット係数は `(b − a) ÷ (a と b の大きいほう)` で、`-1` から `1` の値になります。`1` に近いほど「自分のグループにまとまっていて、ほかのグループから離れている」、`0` あたりは「境目にいる」、負は「別のグループのほうが近い」ことを表します。全部の点の平均が `silhouette_score` です（大きいほどよい目安）。

4つの塊のデータで、k を `1`〜`8`（シルエット係数は `2`〜`8`。グループが1つのときは決められません）に変えて、両方を出します。

```python
n_list = list(range(1, 9))
inertia_list = []
silhouette_list = []
for n_clusters in n_list:
    model = KMeans(n_clusters=n_clusters, n_init=10, random_state=0).fit(four_points)
    inertia_list.append(model.inertia_)
    if n_clusters >= 2:
        silhouette_list.append(silhouette_score(four_points, model.labels_))

for n_clusters, value in zip(n_list, inertia_list):
    print(f"k={n_clusters}  距離の2乗の合計 {value:.1f}")
for n_clusters, value in zip(n_list[1:], silhouette_list):
    print(f"k={n_clusters}  シルエット係数 {value:.3f}")

fig, axes = plt.subplots(1, 2, figsize=(10, 3.8))
axes[0].plot(n_list, inertia_list, marker="o")
axes[0].set_xlabel("グループの数 k")
axes[0].set_ylabel("距離の2乗の合計")
axes[0].set_title("エルボー法")
axes[1].plot(n_list[1:], silhouette_list, marker="o", color="tab:green")
axes[1].set_xlabel("グループの数 k")
axes[1].set_ylabel("シルエット係数")
axes[1].set_title("シルエット係数")
plt.show()
```

距離の2乗の合計は、k が `1` で `18296.0`、`2` で `4752.0`、`3` で `1966.0`、`4` で `503.3`、`5` で `449.3`、`8` で `313.2` です。k が `4` までは大きく減り、`4` を過ぎると、減り方がゆるやかです。左の図でも、`4` のあたりで折れ曲がっています。シルエット係数は、k が `4` のとき `0.750` で最も大きく、`5` で `0.646`、`8` で `0.344` と下がります。

どちらの目安も、このデータで本当の塊の数（4）を指しています。ただし、これは、塊をはっきり離して作ったデータだからです。

- 実際のデータでは、ひじがはっきりしないことが多い（どこで曲がっているか、人によって見方が変わる）
- シルエット係数が最大になる k が、目的に合う k とは限らない
- どちらも、点の散らばり方だけを見ている。「こういう人たちに分けたい」「3グループなら販促の計画を立てやすい」といった**使い道**は、考えに入っていない

目安を見て、複数の k で分けた結果を実際に見比べ、使い道に合うものを選ぶのが現実的です（最後の実例でもやります）。

### やってみよう

4つの塊のデータを作るセル（`make_blobs(n_samples=300, centers=4, cluster_std=0.9, ...)`）の `0.9` を `3.0` に変えて（塊が重なります）、そのセルと上のセルを実行し直し、同じ図を描いてみましょう。ひじとシルエット係数の山が、さっきほどはっきりするかを見てみます。見終わったら、`0.9` に戻して、2つのセルを実行し直しておきます（後の例題で、元のデータを使います）。

## 特徴量の大きさをそろえる

第8回「近いものの多数決（k 近傍法）」で、距離だけで決める方法は、特徴量の大きさ（単位）がそろっていないと、大きい特徴量だけで決まってしまうことを見ました。k-means も、点と中心の**距離**で決めるので、同じことが起きます。

第8回で使ったワインのデータ（`load_wine`、178本のワインの13個の成分の測定値）で確かめます。このデータには品種（3種類）のラベルがありますが、k-means には渡さず、**分けた結果の確かめ**にだけ使います。k-means に3グループへ分けさせて、品種との対応表を、標準化なしと標準化ありで作ります。

```python
wine_data = load_wine()
wine_features = wine_data.data
wine_true = wine_data.target
print(np.bincount(wine_true))   # 品種ごとの本数

wine_scaled = StandardScaler().fit_transform(wine_features)   # 各特徴量を、平均0、ばらつき1にそろえる

for name, features in [("標準化なし", wine_features), ("標準化あり", wine_scaled)]:
    model = KMeans(n_clusters=3, n_init=10, random_state=0).fit(features)
    table = pd.crosstab(wine_true, model.labels_, rownames=["品種"], colnames=["k-means の番号"])
    print(name)
    print(table)
```

品種ごとの本数は `[59 71 48]` です。

標準化なしの表では、品種 `0` の59本は、番号 `1` に46本、番号 `2` に13本に分かれます。品種 `1` の71本は、番号 `0` に50本、番号 `2` に20本などで、品種 `2` の48本は、番号 `0` と番号 `2` に分かれます。品種と、きれいには対応していません。

標準化ありの表では、品種 `0` の59本はすべて番号 `2`、品種 `2` の48本はすべて番号 `1`、品種 `1` の71本は65本が番号 `0` で、きれいに対応します。

大きさをそろえるだけで、k-means が見つける分け方が変わりました。標準化なしでは、第8回「近いものの多数決（k 近傍法）」と同じ理由で、桁の大きい特徴量（`proline`。ばらつきが約 `314`）が距離を決めて、ほかの特徴量が効きにくくなっています。なお、上のコードの `fit_transform` は、平均とばらつきを決めること（`fit`）と、それを使って値を変えること（`transform`）を、一度に済ませる書き方です。

- 練習用と確かめ用に分けて、練習用だけで標準化の平均とばらつきを決める、という注意（第8回「近いものの多数決（k 近傍法）」）は、この回のクラスタリングでは、同じ形では要りません。分類では、練習に使っていないデータで「答えを当てられるか」を確かめるために、確かめ用を取っておきました。この回のクラスタリングは、答えを当てるのではなく、持っているデータ全部を分けることが目的なので、取っておく確かめ用がありません。品種のラベルも k-means には渡していないので、品種との対応表は、分け方を眺めるためのもので、点数を競うものではありません（新しい点を分けたいときは、あとで同じ `StandardScaler` で変えてから `predict` します。分けた結果を、あとで答えを当てる予測に使うときは、確かめ用を作るので、第8回と同じ注意が要ります）
- 標準化すれば、いつも良いわけではありません。標準化は、どの特徴量も同じ重みで距離に効かせることです。単位が同じで、ばらつきの大きい特徴量ほど分けるのに大事、という場合には、そろえないほうがよいこともあります（問3で、アヤメのデータで見ます）

### やってみよう

標準化ありのデータで、`n_clusters` を `2` と `4` に変えて、品種との対応表がどう変わるかを見てみましょう。

## k-means が苦手な形

k-means は、「中心の近くに丸く固まったグループ」を見つけるのが得意です。点が、中心への近さで分けられるためです。次の2つのような形は、苦手です。

- 三日月のように、曲がった形のグループ
- 大きさ（点の数や広がり）が、グループによって大きく違うもの

三日月で確かめます。第8回「近いものの多数決（k 近傍法）」でも使った `make_moons` で、2つの三日月の形を作ります（今回は、ばらつきを小さく `noise=0.08` にして、形がはっきり見えるようにします）。

```python
moon_points, moon_true = make_moons(n_samples=300, noise=0.08, random_state=0)

moon_model = KMeans(n_clusters=2, n_init=10, random_state=0).fit(moon_points)

fig, axes = plt.subplots(1, 2, figsize=(10, 4.2), sharex=True, sharey=True)
for ax, colors, title in [(axes[0], moon_true, "本当の2つの三日月"), (axes[1], moon_model.labels_, f"k-means（k={moon_model.n_clusters}）の結果")]:
    ax.scatter(moon_points[:, 0], moon_points[:, 1], c=colors, cmap="coolwarm", edgecolor="black", alpha=0.8)
    ax.set_title(title)
    ax.set_xlabel("特徴量1（横）")
axes[1].scatter(moon_model.cluster_centers_[:, 0], moon_model.cluster_centers_[:, 1],
                marker="*", s=300, color="gold", edgecolor="black", label="中心")
axes[1].legend()
axes[0].set_ylabel("特徴量2（縦）")
plt.show()

print(pd.crosstab(moon_true, moon_model.labels_, rownames=["本当の三日月"], colnames=["k-means の番号"]))
print("シルエット係数（k-means の分け方）：", round(silhouette_score(moon_points, moon_model.labels_), 3))
print("シルエット係数（本当の三日月で分けた場合）：", round(silhouette_score(moon_points, moon_true), 3))
```

左の図は、本当の2つの三日月（赤っぽい色と青っぽい色）で、右の図が、k-means の分け方（2色）と、2つの中心（金色の星）です。k-means は、三日月の形ではなく、**中心への近さ**で分けるので、2つの中心の真ん中あたりを通る線で、2つに分けます。結果として、それぞれの三日月の端の部分が、もう一方の三日月と同じグループに入ってしまいます。左右の図で、色が入れ替わって見えるのは、番号に意味が無いためです（前の節）。

対応表は、`[[40 110] [112 38]]` です。それぞれの三日月の点が、`40` と `110`、`112` と `38` に分かれます。どちらの三日月も、4分の1ほど（150個のうち40個ほど）が、もう一方のグループに入っています。

シルエット係数は、k-means の分け方で `0.485`、本当の三日月で分けた場合は `0.324` です。**本当の分け方のほうが、シルエット係数は小さくなっています**。シルエット係数は、同じグループの点どうしが近く、ほかのグループの点とは離れているかを見る数です。細長く曲がった三日月では、同じ三日月の両端の点どうしが遠く、もう一方の三日月の点のほうが近いこともあるので、本当の分け方でも、値が小さくなります。目安の数だけを信じると、本当の分け方を捨ててしまうことがあります。いつも図を見て、確かめましょう。

### やってみよう

`moon_model = KMeans(n_clusters=2, ...)` の `2` を `6` に変えて、右の図と対応表を見てみましょう。小さなグループに細かく分けると、1つ1つのグループが、片方の三日月の中に収まるかを見てみます。

### ほかの方法の名前だけ

k-means だけが、クラスタリングの方法ではありません。この回では、名前と一言だけ紹介します（この回では、使い方までは扱いません。必要になったら、AI に聞きながら調べてみましょう）。

- **階層的クラスタリング**：近い点や、近いまとまりどうしを、順番にくっつけて、木の形にまとめていく方法。木をどの高さで切るかで、グループの数を、あとから決められる
- **DBSCAN**（ディービースキャン）：点が密に集まっている所を1つのグループとして、広がりをたどっていく方法。グループの数を先に決めなくてよく、「どのくらい近ければ密と見るか」の設定が合えば、三日月のような曲がった形も見つけられる。まばらな所の点は、どのグループにも入れない（外れ値として扱う）

どの方法を使うかは、データの形や、何をしたいかで選びます。

## 実例：買い物の記録で、お客さんをグループに分ける

実例です。お店の会員の買い物の記録から、「似た買い方をする人たち」を見つけます。

データは、その場で作ります（実際の記録の代わりです）。買い方の違う3種類の人たち（毎日少しずつ買う人、週に1〜2回買う人、たまに高額を買う人）を100人ずつ混ぜて、300人分にします。ただし、k-means は、この3種類の情報を**知りません**。データには、各人の「月の来店回数」と「1回あたりの平均購入額（円）」の2列だけを入れます。

```python
rng = np.random.default_rng(0)
# 買い方の違う3種類の人たち：(人数、月の来店回数の目安、1回の購入額の目安)
styles = [(100, 20, 900), (100, 6, 2800), (100, 1.5, 9000)]

parts = []
for n_people, visit_mean, spend_mean in styles:
    visits = np.clip(rng.normal(visit_mean, visit_mean * 0.25, n_people), 0.5, None)   # np.clip：下限を0.5にそろえる
    spend = np.clip(rng.normal(spend_mean, spend_mean * 0.25, n_people), 300, None)
    parts.append(pd.DataFrame({"visits_per_month": visits.round(1), "avg_spend": spend.round(-1)}))   # round(-1)：10円の位に丸める
shop = pd.concat(parts, ignore_index=True)   # 3つの表を、縦につなぐ

print(shop.shape)
print(shop.describe().round(1))
```

`(300, 2)` に続いて、要約が出ます。`visits_per_month`（月の来店回数）は、平均 `9.2` 回、最小 `0.5`、最大 `30.0` です。`avg_spend`（1回あたりの平均購入額）は、平均 `4219.6` 円、最小 `300.0`、最大 `13330.0` です。2つの列は、大きさ（単位）が、桁違いに違います。

そこで、まず標準化します。そのうえで、k を `2` から `7` まで変えて、両方の目安を出します。

```python
feature_columns = ["visits_per_month", "avg_spend"]
scaler = StandardScaler()
shop_scaled = scaler.fit_transform(shop[feature_columns])

print("k   距離の2乗の合計  シルエット係数")
for n_clusters in range(2, 8):
    model = KMeans(n_clusters=n_clusters, n_init=10, random_state=0).fit(shop_scaled)
    print(f"{n_clusters}   {model.inertia_:>10.1f}      {silhouette_score(shop_scaled, model.labels_):.3f}")
```

距離の2乗の合計は、k が `2` で `224.6`、`3` で `63.0`、`4` で `43.8`、`5` で `26.9`、`7` で `16.1` です。`3` までで大きく減り、そのあとはゆるやかです。シルエット係数は、`3` で `0.681` と最も大きく、`4` で `0.635`、`7` で `0.587` です。どちらの目安も、`3` あたりを指しています（ここでも、目安にすぎません。このデータは、3つの塊を混ぜて作ったので、この結果になるのは自然です）。

k を `3` にして分けて、グループごとの平均を見ます。ここで、**番号の意味を自分で読みます**。

```python
shop_model = KMeans(n_clusters=3, n_init=10, random_state=0).fit(shop_scaled)
shop["group"] = shop_model.labels_   # グループの番号を、表の新しい列として足す

print(shop.groupby("group").size())            # グループごとの人数
print(shop.groupby("group").mean().round(1))   # グループごとの平均
```

グループの人数は、`0` が `110` 人、`1` が `92` 人、`2` が `98` 人です。平均は、次のとおりです。

| group | 月の来店回数（平均） | 1回あたりの平均購入額（平均） |
| --- | --- | --- |
| 0 | `5.5` 回 | `2924.3` 円 |
| 1 | `1.5` 回 | `9318.3` 円 |
| 2 | `20.6` 回 | `887.0` 円 |

この平均から、人間が名前を付けます（番号そのものには、意味がありません）。

- グループ `0`：週に1回ほど来て、中くらいの金額を買う人たち
- グループ `1`：めったに来ないが、来ると高額を買う人たち
- グループ `2`：ほぼ毎日来て、少しずつ買う人たち

人数が `110`、`92`、`98` で、混ぜた `100` 人ずつと完全には合わないのは、グループの境目あたりに、どちらとも言える人がいるためです。名前は、あくまで平均から**読んだ**ものです。グループの中にも、ばらつきがあります。

図にします。標準化の前の、元の単位で描きます（`scaler.inverse_transform` は、標準化した値を、元の単位に戻します）。

```python
centers_original = scaler.inverse_transform(shop_model.cluster_centers_)   # 中心を、元の単位に戻す

fig, ax = plt.subplots(figsize=(6.5, 4.8))
for group in range(3):
    part = shop[shop["group"] == group]
    ax.scatter(part["visits_per_month"], part["avg_spend"], edgecolor="black", alpha=0.7, label=f"グループ {group}")
ax.scatter(centers_original[:, 0], centers_original[:, 1], marker="*", s=300, color="red", edgecolor="black", label="中心")
ax.set_xlabel("月の来店回数")
ax.set_ylabel("1回あたりの平均購入額（円）")
ax.legend()
plt.show()
```

右下に、来店回数が多く購入額の小さいグループ、左上に、来店回数が少なく購入額の大きいグループ、左下寄りに、どちらも中くらいのグループが見えます。赤い星が、それぞれの中心です。

最後に、標準化しないで分けたらどうなるかも見ます。

```python
raw_model = KMeans(n_clusters=3, n_init=10, random_state=0).fit(shop[feature_columns])
print(np.bincount(raw_model.labels_))
```

人数は `[200 51 49]` と、偏ります。購入額（円）の桁が大きいので、来店回数の違いが、ほとんど効かなくなるためです。

実際の仕事では、分けたあとに「このグループには、どんなお知らせを送るか」のように、**使い道**に結びつけて考えます。そのとき、グループが何者かを決めるのは、k-means ではなく、人間です。

## 例題

### 問1（コードを少し変える）

次のコードは、本文の `blob_points` を k=3 に分けて、距離の2乗の合計（`inertia_`）を表示します（`262.7` です）。動かしたあと、下の空のセルで、`n_clusters` を `2`、`4`、`6` に変えて、それぞれの `inertia_` を表示してください。k を増やすと、どう変わりますか。

```python
model = KMeans(n_clusters=3, n_init=10, random_state=0).fit(blob_points)
print(round(model.inertia_, 1))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。KMeans の n_clusters を変えて、inertia_ を並べて表示したいです。答えは言わずに、for 文でどう書けばよいかのヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、4つの塊のデータ（`four_points`）で、初めの中心を1回だけ試して（`n_init=1`）、`random_state` が `2`、`3`、`7` のときの `inertia_` を表示します（`1927.9`、`2163.2`、`1915.6` です）。動かしたあと、下の空のセルで、`n_init` を `10` に変えて、同じ3つの `random_state` で表示してください。結果が、どう変わりますか。

```python
for seed in [2, 3, 7]:
    model = KMeans(n_clusters=4, init="random", n_init=1, random_state=seed).fit(four_points)
    print(seed, round(model.inertia_, 1))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。KMeans の n_init を 1 から 10 に変えると、結果がどう変わるかを確かめたいです。答えは言わずに、ヒントを 1 つだけください。」

### 問3（自分で書く）

アヤメのデータ（`load_iris()`。4つの特徴量は、どれも cm の長さで、単位がそろっています）を、k-means で3グループに分けて、種類（`target`）との対応表を、**標準化なし**と**標準化あり**で作ってください（`n_init=10`、`random_state=0`）。そのあと、どちらのほうが、種類とよく合っているかを、対応表から答えてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。アヤメのデータを KMeans で3つに分けて、本当の種類との対応表（pd.crosstab）を、標準化あり・なしで作りたいです。答えは言わずに、手順のヒントを 1 つだけください。」

### 問4（自分で書く）

本文の三日月のデータ（`moon_points`、`moon_true`）を、`KMeans(n_clusters=2, n_init=10, random_state=0)` で分けて、**本当の三日月と、k-means の分け方が、どのくらい一致したか**（一致した点の割合）を表示してください。ただし、k-means の番号 `0`、`1` と、本当の三日月 `0`、`1` の対応は、入れ替わっているかもしれません（番号に意味は無いためです）。そのため、「番号をそのまま比べた割合」と「`0` と `1` を入れ替えて比べた割合」を出して、大きいほうを答えにしてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。KMeans の分け方（0 と 1）と本当の種類（0 と 1）の一致する割合を、番号の付け方が入れ替わっていても大丈夫なように出したいです。答えは言わずに、考え方のヒントを 1 つだけください。」

## この回のポイント

- クラスタリングは、答え（ラベル）のないデータを、似たものどうしのまとまりに分ける教師なし学習。k-means は「中心を置く、近い中心に割り当てる、中心を平均に動かす」を繰り返す
- 初めの中心で結果が変わることがあるので、`n_init` でやり直して最良のものを選び、`random_state` で結果を固定する。グループの番号には意味が無いので、中身は平均などを見て自分で読む
- グループの数 k は先に決める。エルボー法とシルエット係数は目安で、使い道と図で確かめる。距離で決めるので、特徴量の大きさはそろえるのが基本（ただし、いつも良いとは限らない）
- k-means は、丸く固まったグループが得意で、三日月のような曲がった形は苦手。ほかの方法には、階層的クラスタリングや DBSCAN などがある

## 解答

### 問1の解答

```python
for n_clusters in [2, 4, 6]:
    model = KMeans(n_clusters=n_clusters, n_init=10, random_state=0).fit(blob_points)
    print(n_clusters, round(model.inertia_, 1))
```

出力は、`2 475.6`、`4 212.3`、`6 151.0` です（k=3 は `262.7`）。

k を増やすと、距離の2乗の合計は小さくなっていきます（グループが増えれば、中心の近くに点が集まるため）。だから、この数が小さいことだけでは、良い k とは言えません。小さくなり方が鈍る所（エルボー）や、シルエット係数などを、目安にします。

### 問2の解答

```python
for seed in [2, 3, 7]:
    model = KMeans(n_clusters=4, init="random", n_init=10, random_state=seed).fit(four_points)
    print(seed, round(model.inertia_, 1))
```

出力は、`2 503.3`、`3 503.3`、`7 503.3` です。

`n_init=1` のときは `1900` 台から `2100` 台だった値が、どれも `503.3` になります。初めの中心を10回変えて試し、そのなかで距離の2乗の合計がいちばん小さかった結果を選ぶためです。

### 問3の解答

```python
iris_data = load_iris()
iris_scaled = StandardScaler().fit_transform(iris_data.data)

for name, features in [("標準化なし", iris_data.data), ("標準化あり", iris_scaled)]:
    model = KMeans(n_clusters=3, n_init=10, random_state=0).fit(features)
    table = pd.crosstab(iris_data.target, model.labels_, rownames=["種類"], colnames=["k-means の番号"])
    print(name)
    print(table)
```

標準化なしの表は、`[[0 50 0] [48 0 2] [14 0 36]]`、標準化ありの表は、`[[0 50 0] [39 0 11] [14 0 36]]` です（行は、アヤメの種類 `0`、`1`、`2`）。

種類 `0` は、どちらの場合も50個が1つのグループにまとまります。種類 `1` と `2` の境目で、標準化なしは、種類 `1` の2個と種類 `2` の14個が、ほかの種類のほうに入ります。標準化ありは、種類 `1` の11個と種類 `2` の14個が入ります。

つまり、このデータでは、標準化したほうが、種類とは少し合わなくなっています。考えられる理由の1つは、次のとおりです（このデータでの結果から読んだもので、言い切れるものではありません）。4つの特徴量は単位がそろっていて、標準化しないと、ばらつきの大きい花びらの長さ（`petal length`。ばらつき約 `1.76`）が、距離に強く効きます。花びらの長さは、種類によって大きく違う特徴量です。標準化すると、ばらつきの小さいがくの幅（`sepal width`。約 `0.43`）なども同じ重みで効くようになりますが、がくの幅は、種類 `1` と `2` の間であまり違いません。そのため、種類 `1` と `2` の境目が、少しぼやけたのだと考えられます（ばらつきは `iris_data.data.std(axis=0)` で確かめられます）。標準化は、大きさが桁違いに違うデータ（ワインや買い物の記録）では効きますが、「いつも良くなる」とは限りません。

### 問4の解答

```python
moon_model = KMeans(n_clusters=2, n_init=10, random_state=0).fit(moon_points)

same_rate = np.mean(moon_model.labels_ == moon_true)      # 番号をそのまま比べる
swapped_rate = np.mean(moon_model.labels_ != moon_true)   # 0 と 1 を入れ替えて比べる（2種類なので、違う割合と同じ）
print(round(same_rate, 3), round(swapped_rate, 3))
print("一致の割合：", round(max(same_rate, swapped_rate), 3))
```

出力は、`0.26 0.74` と `一致の割合： 0.74` です。

番号をそのまま比べると `0.26` ですが、番号を入れ替えると `0.74` です。2つのグループの番号が、本当の三日月と入れ替わっていたためです（番号に意味は無いので、小さいほうの `0.26` を「26%しか合っていない」と読んではいけません。入れ替えた `0.74` が、一致の割合です）。それでも `0.74` で、4分の1ほどの点が、別の三日月に入っています。k-means は、三日月のような形を苦手とします。

次の回：第10回「たくさんの列を少なくまとめる（次元削減）」
