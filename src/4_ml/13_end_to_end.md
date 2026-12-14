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

# 教材4「機械学習」第13回　通してやってみる

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/13_end_to_end.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 1つの課題を、「問いを決める → データを眺める → 分ける → 基準を作る → 候補を比べる → 確かめ用で1回だけ確かめる → 結果を伝える」の順に、通して進められる
- 第3回と第5回から第10回で習った道具（データを眺める、分類、分類の評価、過学習と正則化、k 近傍法、クラスタリング、次元削減）を、どの場面でどう使うかを、自分で選べる
- 「確かめ用を見るのは最後に1回だけ」「前処理は練習用だけで決める」を守って、データ漏れを避けられる

## 先に済ませておく回

- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材4 第2回「機械学習とは」
- 教材4 第3回「データを眺める」
- 教材4 第5回「分類」
- 教材4 第6回「分類の評価」
- 教材4 第7回「過学習と正則化」
- 教材4 第8回「近いものの多数決（k 近傍法）」
- 教材4 第9回「似たもの同士をまとめる（クラスタリング）」
- 教材4 第10回「たくさんの列を少なくまとめる（次元削減）」

## 課題を決める

第2回から第12回までは、1回に1つの道具を習いました。この回は、新しい道具を習わず、**1つの課題を、最初から最後まで通して**やります。道具を、どの順番で、何のために使うのかを見るのが目的です。

課題は、次のものにします。

> ある授業で、学期の途中までに集まった情報から、**期末試験で成績が下位4分の1に入りそうな学生**を、早めに見つけたい。見つけた学生には、先生が声をかけて、補習を勧める。

練習のために、データは疑似データ（乱数で作った、架空のデータ）を使います。実在の学生のデータではありません。

最初に、機械学習の問いとして、次の3つを決めます。

- **何を予想するか**：期末試験で下位4分の1に入るか（入る＝1、入らない＝0）。2つのうちどちらかを当てるので、第5回「分類」の問題です
- **何を手がかりにするか**：学習時間、出席率、睡眠時間、アルバイトの時間、通学時間、小テストの点
- **何で良し悪しを決めるか**：声をかける学生を増やしすぎず、**見逃さない**ことが大事です。そのため、正解率だけでなく、第6回「分類の評価」の適合率と再現率を見ます（見逃した学生が出ると、補習の機会を失うためです）

この3つを、データを見る前に決めておくのが大事です。見たあとで物差しを選ぶと、都合のよい結果を選んでしまうことがあります。

まず、準備をします（`matplotlib-fontja` は、グラフの中で日本語を使うためで、数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline
from sklearn.linear_model import LogisticRegression
from sklearn.neighbors import KNeighborsClassifier
from sklearn.dummy import DummyClassifier
from sklearn.metrics import confusion_matrix, precision_score, recall_score
from sklearn.decomposition import PCA
from sklearn.cluster import KMeans
```

## データを作る

疑似データを作ります。400人分で、各人について、6つの手がかりと、期末試験の点（ここでは、点そのものは手がかりとして使わず、下位4分の1かどうかだけを正解にします）を作ります。作り方は、学習時間・出席率・小テストの点が高いほど期末の点が上がり、アルバイトの時間が長いほど少し下がる、というものです。睡眠時間と通学時間は、期末の点に関係させていません（現実のデータでも、関係のない手がかりが混ざるのはよくあります）。

```python
rng = np.random.default_rng(0)
n = 400

study = rng.gamma(4, 2.5, n).clip(0, 40)        # 週の学習時間（時間）
attend = rng.beta(6, 2, n)                      # 出席率（0〜1）
sleep = rng.normal(6.5, 1.0, n).clip(3, 10)     # 睡眠時間（時間）
job = rng.gamma(2, 3, n).clip(0, 30)            # 週のアルバイト時間（時間）
commute = rng.normal(45, 15, n).clip(5, 120)    # 通学時間（分）
quiz = (40 + 2.0 * study + 25 * attend + rng.normal(0, 6, n)).clip(0, 100)   # 小テストの点

# 期末試験の点（疑似）。睡眠と通学は関係させていない
final_score = 0.5 * quiz + 1.0 * study + 20 * attend - 0.4 * job + rng.normal(0, 4, n)

# 下位4分の1なら 1（声をかけたい学生）
risk = (final_score < np.quantile(final_score, 0.25)).astype(int)

students = pd.DataFrame({
    "study": study, "attend": attend, "sleep": sleep,
    "job": job, "commute": commute, "quiz": quiz, "risk": risk,
})
print(students.shape)
```

`gamma` と `beta` は、乱数の出し方の種類です（学習時間のように、0 以上で右に長く伸びる数や、出席率のように 0 から 1 の間の数を作るのに向いています）。ここでは、細かい仕組みは気にしなくて構いません。`.clip(0, 40)` は、値を 0 から 40 の範囲に収める操作です。`np.quantile(final_score, 0.25)` は、小さいほうから数えて 25% のところの値で、これより小さい学生が「下位4分の1」です。

## データを眺める

第3回「データを眺める」でやったように、モデルを作る前に、まずデータを見ます。大きさ、欠けた値、正解の偏り、数の範囲を確かめます。

```python
print(students.describe().round(2))
print()
print("欠けた値：", students.isna().sum().sum())
print()
print(students["risk"].value_counts())
```

400行、欠けた値はなし、正解は `0` が `300` 人、`1`（声をかけたい学生）が `100` 人です。1 が全体の 25% で、偏りがあります。第6回「分類の評価」で見たとおり、偏りがあるときは、正解率だけでは良し悪しが分かりません。

手がかりの単位が、そろっていないことにも気づきます。学習時間は 0 から 30 時間くらい、出席率は 0 から 1、通学時間は 5 から 90 分くらいです。第8回「近いものの多数決（k 近傍法）」で見たとおり、単位のばらつきが違う手がかりをそのまま使うと、数の大きいものに引きずられるので、あとで標準化します。

声をかけたい学生とそうでない学生で、手がかりがどう違うかを、図で見ます。

```python
fig, axes = plt.subplots(1, 3, figsize=(12, 3.5))
for ax, column, label in zip(axes, ["study", "attend", "quiz"], ["学習時間（時間）", "出席率", "小テストの点"]):
    ax.hist(students.loc[students["risk"] == 0, column], bins=20, alpha=0.6, label="0：声をかけない")
    ax.hist(students.loc[students["risk"] == 1, column], bins=20, alpha=0.6, label="1：声をかけたい")
    ax.set_xlabel(label)
    ax.set_ylabel("人数")
axes[0].legend()
plt.tight_layout()
plt.show()
```

3つとも、声をかけたい学生（`1`）のほうが、小さい側に寄っています。ただし、重なりも大きく、1つの手がかりだけでは、はっきり分けられません。複数の手がかりを組み合わせるのが、機械学習の出番です。

### やってみよう

`["study", "attend", "quiz"]` を `["sleep", "job", "commute"]` に、あとの日本語の名前も合わせて変えて動かしてみましょう。関係させていない `sleep`、`commute` は、2つの山がほぼ重なるはずです。見たら、元に戻しておきましょう。

## 分ける：練習用、検証用、確かめ用

次に、データを分けます。**分けるのは、前処理やモデル選びより前**です。第7回「過学習と正則化」で見たとおり、モデルが初めて見るデータで確かめないと、本当の力が分かりません。

この回では、3つに分けます。

- **練習用**：モデルを学習させる
- **検証用**：候補（どのモデルか、設定をどうするか）を比べて、選ぶ
- **確かめ用**：選び終わったあと、**最後に1回だけ**使う

確かめ用を、選ぶことに使ってしまうと、確かめ用に合わせて選んだことになり、本当の力より良く見えます（データ漏れの一種です）。そこで、選ぶための検証用を、別に取っておきます。

```python
features = students.drop(columns="risk")
labels = students["risk"]

# まず確かめ用を取り分ける（全体の20%）。以後、最後まで触らない
train_valid_features, test_features, train_valid_labels, test_labels = train_test_split(
    features, labels, test_size=0.2, random_state=0, stratify=labels
)

# 残りを、練習用と検証用に分ける（全体の60%と20%）
train_features, valid_features, train_labels, valid_labels = train_test_split(
    train_valid_features, train_valid_labels, test_size=0.25, random_state=0, stratify=train_valid_labels
)

print("練習用：", len(train_features), " 検証用：", len(valid_features), " 確かめ用：", len(test_features))
print("声をかけたい学生の割合：", round(train_labels.mean(), 3), round(valid_labels.mean(), 3), round(test_labels.mean(), 3))
```

`stratify=labels` は、3つに分けたあとも、`1` の割合が同じになるようにする指定です（第6回「分類の評価」で使いました）。練習用は `240` 人、検証用は `80` 人、確かめ用は `80` 人で、どれも `1` の割合は `0.25` です。

## 基準を作る：何も学習しなかったら

モデルを作る前に、**比べる相手**を決めます。もっとも簡単なのは、「いつも、多いほうの答え（ここでは `0`）と言う」ことです。`DummyClassifier` が、それをします。

```python
baseline = DummyClassifier(strategy="most_frequent")
baseline.fit(train_features, train_labels)

print("基準の正解率（検証用）：", round(baseline.score(valid_features, valid_labels), 3))
print("基準の再現率（検証用）：", recall_score(valid_labels, baseline.predict(valid_features)))
```

正解率は `0.75` です。何も学習しなくても、全員を「声をかけない」にするだけで、75% 当たります。一方、再現率は `0.0` で、声をかけたい学生を1人も見つけられません。機械学習のモデルは、**この基準より良くなって初めて、意味がある**と言えます。

## 候補を比べる

候補は、第5回「分類」のロジスティック回帰と、第8回「近いものの多数決（k 近傍法）」にします。どちらも、手がかりの単位をそろえるため、第8回と同じように、標準化を `make_pipeline` でつなぎます。標準化の平均とばらつきは、`fit` のとき、練習用だけから決まります（検証用・確かめ用の情報は入りません）。

ロジスティック回帰は、第7回「過学習と正則化」の `C`（小さいほど、重みを強く抑える）を変えて比べます。k 近傍法は、近くの何人を見るか（`n_neighbors`）を変えて比べます。

```python
rows = []

for c_value in [0.01, 0.1, 1, 10, 100]:
    model = make_pipeline(StandardScaler(), LogisticRegression(C=c_value, max_iter=2000))
    model.fit(train_features, train_labels)
    rows.append(["ロジスティック回帰", f"C={c_value}", model.score(train_features, train_labels), model.score(valid_features, valid_labels)])

for k_value in [1, 3, 5, 11, 21, 41]:
    model = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=k_value))
    model.fit(train_features, train_labels)
    rows.append(["k 近傍法", f"k={k_value}", model.score(train_features, train_labels), model.score(valid_features, valid_labels)])

comparison = pd.DataFrame(rows, columns=["モデル", "設定", "練習用の正解率", "検証用の正解率"]).round(3)
print(comparison)
```

結果を、図でも見ます。

```python
fig, axes = plt.subplots(1, 2, figsize=(10, 3.5), sharey=True)

logistic_rows = comparison[comparison["モデル"] == "ロジスティック回帰"]
knn_rows = comparison[comparison["モデル"] == "k 近傍法"]

for ax, part, title in zip(axes, [logistic_rows, knn_rows], ["ロジスティック回帰（C を変える）", "k 近傍法（k を変える）"]):
    ax.plot(part["設定"], part["練習用の正解率"], marker="o", label="練習用")
    ax.plot(part["設定"], part["検証用の正解率"], marker="o", label="検証用")
    ax.axhline(0.75, color="gray", linestyle="--", label="基準（0.75）")
    ax.set_title(title)
    ax.set_ylabel("正解率")
    ax.tick_params(axis="x", rotation=45)
axes[0].legend()
plt.tight_layout()
plt.show()
```

読み取れることを、順に書きます。

- 検証用の正解率は、`C=0.01` を除いて `0.85` から `0.875` で、基準の `0.75` より高いです。手がかりに、見つける力があることが分かります
- k 近傍法の `k=1` は、練習用の正解率が `1.0` ですが、検証用は `0.862` です。第7回「過学習と正則化」で見た、練習用に合わせすぎる状態（過学習）の例です
- ロジスティック回帰の `C=0.01` は、重みを抑えすぎて、練習用（`0.783`）も検証用（`0.8`）も低くなっています（学習が足りない状態）
- 最も高いのは、ロジスティック回帰の `C=0.1` と、k 近傍法の `k=3` で、どちらも `0.875` です。ただし、検証用は `80` 人しかいないので、1人の違いが `0.0125`（1.25 ポイント）です。`0.85` と `0.875` の違いは、2人分です。この差を、本当の違いだと言い切ることはできません

差が小さいときは、考え方（読みやすさ、安定さ）で決めてかまいません。ここでは、**ロジスティック回帰の `C=0.1`** を選びます。同点だったことと、あとで、どの手がかりが効いているかを数で読めるためです（第5回「分類」のとおり、ロジスティック回帰は、手がかりごとの係数（重み）を見られます）。

### やってみよう

`for c_value in [0.01, 0.1, 1, 10, 100]` の `[...]` に `1000` を足して、動かしてみましょう。検証用の正解率が、どうなるかを見ます。見たら、元に戻しておきましょう。

## 選んだモデルを読む

選んだモデルで、どの手がかりが効いているかを見ます。手がかりを標準化してあるので、重みの大きさを、そのまま比べられます。重みが負（マイナス）なら、その手がかりが大きいほど、声をかけたい学生（`1`）になりにくい、という意味です。

```python
chosen_model = make_pipeline(StandardScaler(), LogisticRegression(C=0.1, max_iter=2000))
chosen_model.fit(train_features, train_labels)

weights = pd.Series(chosen_model[-1].coef_[0], index=features.columns).sort_values()
print(weights.round(2))
```

`quiz`（小テストの点、`-1.32`）、`study`（学習時間、`-0.83`）、`attend`（出席率、`-0.58`）の順に、大きな負の重みです。アルバイトの時間 `job` は正の重み（`0.36`。長いほど、声をかけたい側）です。作り方と合っています。関係させていない `sleep`（`0.13`）と `commute`（`-0.03`）は、重みが小さい（0 に近い）です。

ここで、言い過ぎないようにします。この重みは、**このデータでの、予想に使うときの重み**です。「学習時間を増やせば、点が上がる」という、原因と結果の関係を示すものではありません（それを調べるのは、教材6「因果推論」の話です）。

## 間違い方を見る：しきい値を決める

正解率だけでなく、第6回「分類の評価」で習った見方で、間違い方を見ます。ロジスティック回帰は、各学生について「声をかけたい学生である確率」（`predict_proba`）を出します。ふつうは、確率が `0.5` 以上のとき `1` と予想します。この `0.5` を**しきい値**と言います。しきい値を下げると、見つけやすくなる（再現率が上がる）代わりに、空振りが増えます（適合率が下がる）。

しきい値を決めるのも、**検証用**でやります（確かめ用を使わない）。

```python
valid_probability = chosen_model.predict_proba(valid_features)[:, 1]   # 1 である確率

rows = []
for threshold in [0.5, 0.4, 0.3, 0.2]:
    valid_pred = (valid_probability >= threshold).astype(int)
    rows.append([
        threshold,
        valid_pred.sum(),
        (valid_pred == valid_labels).mean(),
        precision_score(valid_labels, valid_pred),
        recall_score(valid_labels, valid_pred),
    ])

threshold_table = pd.DataFrame(rows, columns=["しきい値", "声をかける人数", "正解率", "適合率", "再現率"]).round(3)
print(threshold_table)
```

声をかけたい学生は、検証用に `20` 人います。

- しきい値 `0.5`：`14` 人に声をかけ、見つけた割合（再現率）は `0.6`（`20` 人のうち `12` 人）、適合率は `0.857`
- しきい値 `0.4`：`24` 人に声をかけ、再現率は `0.85`、適合率は `0.708`
- しきい値 `0.3`：`30` 人に声をかけ、再現率は `0.9`、適合率は `0.6`
- しきい値 `0.2`：`40` 人に声をかけ、再現率は `0.95`、適合率は `0.475`（声をかけた人の半分以上が空振りです）

見逃さないことが大事で、空振りは、先生が声をかける手間が増える程度で済む、という課題の事情から、ここでは、再現率が `0.9` に届き、空振りがまだ半分以下の、**しきい値 `0.3`** にします。これは、課題の事情（見逃しと空振りで、どちらが困るか）で決める部分で、データだけから決まるものではありません。事情が違えば（たとえば、声をかける人数に上限があるなど）、別の値が良いこともあります。

## 確かめ用で、最後に1回だけ確かめる

選ぶことが全部終わりました。選んだのは、「ロジスティック回帰の `C=0.1`」と「しきい値 `0.3`」です。ここで、確かめ用を使います。

モデルは、練習用と検証用を合わせた `320` 人で学習し直します（選び終わったので、検証用も学習に使えます。標準化も、この `320` 人だけから決まります）。

```python
final_model = make_pipeline(StandardScaler(), LogisticRegression(C=0.1, max_iter=2000))
final_model.fit(train_valid_features, train_valid_labels)

test_probability = final_model.predict_proba(test_features)[:, 1]
test_pred = (test_probability >= 0.3).astype(int)

print("正解率：", round((test_pred == test_labels).mean(), 3))
print("適合率：", round(precision_score(test_labels, test_pred), 3))
print("再現率：", round(recall_score(test_labels, test_pred), 3))
print("混同行列（行が正解 0、1、列が予想 0、1）：")
print(confusion_matrix(test_labels, test_pred))

# 基準（いつも 0 と答える）も、同じ確かめ用で
baseline_final = DummyClassifier(strategy="most_frequent").fit(train_valid_features, train_valid_labels)
print("基準の正解率：", round(baseline_final.score(test_features, test_labels), 3))
```

確かめ用の結果は、次のとおりです。

- 正解率 `0.875`、適合率 `0.679`、再現率 `0.95`
- 混同行列：`1` の `20` 人のうち、`19` 人を見つけ、`1` 人を見逃しました。`0` の `60` 人のうち、`9` 人に、不要な声をかけました（声をかけたのは `28` 人）
- 基準の正解率は `0.75` なので、それより高いです

検証用の再現率は `0.9`（`20` 人のうち `18` 人）でした。確かめ用は `0.95` で、少し高くなりました。ただし、確かめ用も `80` 人しかいません。`1` の人は `20` 人で、1人の違いが 5 ポイントになります。**`0.95` という数を、本当の力として言い切ることはできません**（学生が違えば、もっと上下するはずです。確かめ用で少し良く出たのも、たまたまかもしれません）。

もう1つ大事なのは、**この結果を見て、モデルやしきい値を選び直さない**ことです。もし直したくなったら、確かめ用は、もう「初めて見るデータ」ではなくなっています。新しいデータを取って、確かめ直すことになります。

## ラベルなしで眺め直す：次元削減とクラスタリング

最後に、正解（`risk`）を使わずに、データの形を眺めます。第10回「たくさんの列を少なくまとめる（次元削減）」の `PCA` で、6つの手がかりを2つにまとめて、散布図にします。標準化の平均とばらつきは、モデルの学習に使った `320` 人から決め、同じ `320` 人を描きます。色は、あとから、正解を付けて見るためだけに使います。

```python
scaler = StandardScaler().fit(train_valid_features)
scaled_features = scaler.transform(train_valid_features)

pca = PCA(n_components=2)
pca_points = pca.fit_transform(scaled_features)
print("2つの軸で説明できる割合：", pca.explained_variance_ratio_.round(3))

fig, ax = plt.subplots(figsize=(6, 5))
for value, label in [(0, "0：声をかけない"), (1, "1：声をかけたい")]:
    mask = (train_valid_labels == value).to_numpy()
    ax.scatter(pca_points[mask, 0], pca_points[mask, 1], s=15, alpha=0.7, label=label)
ax.set_xlabel("第1主成分")
ax.set_ylabel("第2主成分")
ax.legend()
plt.show()
```

2つの軸で、分散の `0.30` と `0.20`、合わせて約 `0.51` を説明しています。残りの半分は、この図には出ていません。図では、声をかけたい学生（`1`）が、一方の端に寄っていますが、境目は、はっきりしていません。

次に、第9回「似たもの同士をまとめる（クラスタリング）」の `KMeans` で、正解を使わずに、学生を3つのグループに分けます。そのあと、各グループに、声をかけたい学生が何人いるかを数えます。

```python
kmeans = KMeans(n_clusters=3, n_init=10, random_state=0)
group_ids = kmeans.fit_predict(scaled_features)

print(pd.crosstab(group_ids, train_valid_labels.to_numpy(), rownames=["グループ"], colnames=["risk"]))
```

3つのグループのうち、1つは声をかけたい学生が `0` 人（`85` 人中）、1つは `30` 人（`140` 人中）、1つは `50` 人（`95` 人中）です。正解を使わなくても、声をかけたい学生が多いグループと、いないグループに分かれました。ただし、これは、手がかりの組み合わせから見た、グループの傾向で、グループがそのまま「声をかけるべき学生」を指すわけではありません（第9回「似たもの同士をまとめる（クラスタリング）」で見たとおり、グループの数 `3` も、こちらで決めたものです）。

## 実例：結果を、課題を決めた人に伝える

最後に、分かったことを、この課題を頼んだ人（授業の先生）に伝える、短い報告にまとめます。**やったこと、結果、限界**を、順に書くのがこつです。

```text
【報告】期末試験で下位4分の1に入りそうな学生の見つけ方（疑似データでの練習）

やったこと
- 400人分の疑似データを、練習用240人・検証用80人・確かめ用80人に分けた
- 候補（ロジスティック回帰、k 近傍法）を検証用で比べ、ロジスティック回帰（C=0.1）を選んだ
- しきい値は、見逃しを減らしたいので、検証用で 0.3 に決めた
- 確かめ用は、最後に1回だけ使った

結果（確かめ用の80人）
- 声をかけたい20人のうち、19人を見つけた（再現率 0.95）。1人は見逃した
- 声をかけた28人のうち、19人が当たり（適合率 0.679）。9人は不要な声かけだった
- 全員を「声をかけない」とする基準の正解率は 0.75 で、それより高い

限界
- 確かめ用は80人で、20人の1人が5ポイント。0.95 という数は、大きく動きうる
- 手がかりは、予想に使えることを示すだけで、原因を示さない
- 疑似データでの練習で、実在の学生に当てはまるかは分からない
```

本文にある数（`19`、`1`、`9`、`28`、`0.679`）は、確かめ用の混同行列から出したものです（`28` 人は、`19` 人と `9` 人の合計です）。

報告に「限界」を書くのは、読む人が、結果を使いすぎないようにするためです。第6回「分類の評価」でも、確かめ用が小さいときに、数を言い切らないことを見ました。

## 例題

### 問1（コードを少し変える）

次のコードは、確かめ用の予想を、しきい値 `0.3` で出し、声をかける人数を表示します（`28` 人です）。動かしたあと、下の空のセルで、しきい値を `0.5` にして、声をかける人数と、見つけた人数（`1` の人のうち、予想も `1` だった人数）を表示してください。ここでは、しきい値を変えると何が起きるかを見るだけで、この結果を見て、しきい値を選び直すことはしません（本文のとおり、確かめ用で選び直さないため）。

```python
threshold = 0.3
pred = (test_probability >= threshold).astype(int)
print(pred.sum())
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。確率の配列 test_probability を、しきい値 0.5 で 0 と 1 に直して、1 と予想した人数と、正解も 1 だった人数を数えたいです。答えは言わずに、ヒントを 1 つだけください。」

### 問2（コードを少し変える）

次のコードは、選んだ設定（ロジスティック回帰の `C=0.1`）の、検証用の正解率を表示します（`0.875` です）。動かしたあと、下の空のセルで、手がかりから `sleep` と `commute` を除いて（残りの4つで）、同じ設定で学習し、検証用の正解率を表示してください。除いたあと、正解率がどうなったかを、1文で書いてください（本文のとおり、検証用は80人なので、小さな違いは言い切らないこと）。

```python
print(round(chosen_model.score(valid_features, valid_labels), 3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。pandas の DataFrame から、sleep と commute の列を除いた4列で、同じ設定のロジスティック回帰を学習して、検証用で score を出したいです。答えは言わずに、列の選び方のヒントを 1 つだけください。」

### 問3（自分で書く）

本文の `train_features` などを使って、ロジスティック回帰の代わりに、`KNeighborsClassifier(n_neighbors=3)`（標準化つき）を、練習用で学習し、検証用で、しきい値 `0.3` のときの再現率と適合率を表示してください（`predict_proba` を使います）。本文のロジスティック回帰（検証用、しきい値 `0.3`、再現率 `0.9`、適合率 `0.6`）と比べて、どちらが良いと言えるかを、1文で書いてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。k 近傍法（n_neighbors=3）の predict_proba で、しきい値 0.3 のとき、検証用の再現率と適合率を出したいです。答えは言わずに、ヒントを 1 つだけください。」

### 問4（自分で書く）

「正解を見ないで、データ漏れを防ぐ」確認をします。本文では、標準化の平均とばらつきを、練習用だけから決めました。**わざと**、全データ（`features`）で標準化してから分ける、悪い手順でも、検証用の正解率を出してみて、本文の `0.875` と比べてください。手順は、`StandardScaler().fit_transform(features)` で全データを標準化し、同じ `random_state=0`、同じ割合で3つに分け、`LogisticRegression(C=0.1, max_iter=2000)` を学習して、検証用の正解率を出す、です。結果の差を見て、「差が小さくても、この手順をやってはいけない理由」を1文で書いてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。全データを先に StandardScaler で標準化してから、train_test_split を2回かけて3つに分け、検証用の正解率を出したいです。答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- 通してやる順番は、問いを決める（予想するもの、手がかり、物差し）→ 眺める → **分ける（最初に）** → 基準を作る → 候補を比べる（検証用）→ しきい値などを決める → 確かめ用で最後に1回確かめる → 伝える
- 基準（何も学習しないときの結果）より良くなって、初めてモデルに意味がある。偏りがあるときは、正解率だけでなく、適合率と再現率を見て、どちらを重く見るかは課題の事情で決める
- 確かめ用で選び直さない。検証用が小さいときの小さな差は、言い切らない。報告には、やったこと・結果・限界を書く
- この回の流れは、文章（第11回「文章を扱う」）や画像（第12回「画像を数として扱う」）でも同じ。第14回からの第2部「応用」で、前処理や、別のモデル、より丁寧な確かめ方を扱う予定

## 解答

### 問1の解答

```python
threshold = 0.5
pred = (test_probability >= threshold).astype(int)
print(pred.sum())
print(((pred == 1) & (test_labels.to_numpy() == 1)).sum())
```

出力は、`10` と `9` です。しきい値 `0.5` では、声をかける人数は `10` 人に減り、そのうち `9` 人が当たりです（見つけたのは `20` 人のうち `9` 人で、再現率は `0.45`）。しきい値 `0.3` のとき（`28` 人に声をかけ、`19` 人を見つけた）と比べると、空振りは減りますが、見逃しが大きく増えます。

### 問2の解答

```python
selected_columns = ["study", "attend", "job", "quiz"]
small_model = make_pipeline(StandardScaler(), LogisticRegression(C=0.1, max_iter=2000))
small_model.fit(train_features[selected_columns], train_labels)
print(round(small_model.score(valid_features[selected_columns], valid_labels), 3))
```

出力は `0.863` で、本文の6つの手がかりのとき（`0.875`）より、`0.0125` 低くなりました。80人のうち1人分の違いです。関係させていない `sleep` と `commute` を除いて少し下がりましたが、1人分の違いなので、「除くと悪くなる」とも「除いてよい」とも言い切れません（検証用が `80` 人しかないため。違いが小さいことは、手がかりが不要だという証拠にもなりません）。

### 問3の解答

```python
knn_model = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=3))
knn_model.fit(train_features, train_labels)

knn_probability = knn_model.predict_proba(valid_features)[:, 1]
knn_pred = (knn_probability >= 0.3).astype(int)
print("再現率：", round(recall_score(valid_labels, knn_pred), 3))
print("適合率：", round(precision_score(valid_labels, knn_pred), 3))
```

出力は、再現率 `0.85`、適合率 `0.531` です。ロジスティック回帰（再現率 `0.9`、適合率 `0.6`）のほうが、どちらも少し高いです。ただし、再現率の違いは、`20` 人のうち1人分で、検証用が `80` 人しかいないので、k 近傍法が劣ると言い切ることはできません。

### 問4の解答

```python
leaky_features = StandardScaler().fit_transform(features)   # 全データで標準化（悪い手順）

leaky_train_valid, leaky_test, leaky_train_valid_labels, leaky_test_labels = train_test_split(
    leaky_features, labels, test_size=0.2, random_state=0, stratify=labels
)
leaky_train, leaky_valid, leaky_train_labels, leaky_valid_labels = train_test_split(
    leaky_train_valid, leaky_train_valid_labels, test_size=0.25, random_state=0, stratify=leaky_train_valid_labels
)

leaky_model = LogisticRegression(C=0.1, max_iter=2000)
leaky_model.fit(leaky_train, leaky_train_labels)
print(round(leaky_model.score(leaky_valid, leaky_valid_labels), 3))
```

出力は `0.875` で、本文の `0.875` と同じです。この例では、差は出ませんでした。ただし、全データで標準化すると、検証用・確かめ用の平均やばらつきの情報が、練習用の学習に入り込みます（データ漏れです）。たまたま差が出ないことはあっても、手順としては、練習用だけで決める形にして、いつも守るのが安全です。

次の回：第14回「データの前処理」
