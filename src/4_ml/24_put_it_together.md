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

# 教材4「機械学習」第24回　通してやってみる

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/24_put_it_together.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 1つの問い（会員の退会の予測）を、「問いと基準を決める → データを眺める → 分け方を決める → 前処理をつなぐ → 候補を交差検証で比べる → 確かめ用で1回だけ測る → モデルの中を見る → 使う前に確認する → 報告する」の順に、最初から最後まで通して進められる
- 第14回から第23回で習った道具（前処理の `Pipeline`、ランダムフォレストと勾配ブースティング、交差検証、重要度、注意点の一覧）を、どの場面でどう組み合わせるかを選べる
- 結果を、言い過ぎない短い文章にまとめられる。AI に分析を頼んだときに、何を確かめればよいかが分かる

## 先に済ませておく回

- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材4 第6回「分類の評価」
- 教材4 第13回「通してやってみる」
- 教材4 第14回「データの前処理」
- 教材4 第15回「決定木とランダムフォレスト」
- 教材4 第16回「勾配ブースティング」
- 教材4 第17回「交差検証とパラメータの調整」
- 教材4 第18回「モデルの中を見る」
- 教材4 第19回「時系列の予測」
- 教材4 第23回「機械学習の注意点」

## この回で扱うこと

この回は、後半の「モデルを保存して、新しいデータに使う」のほかは、新しい道具を習いません。第13回「通してやってみる」は、基礎の回（第2回から第12回）の道具で、1つの課題を通しました。この回は、応用の回（第14回から第23回）の道具を、**1つの問いの中でつなげて**使います。各道具の説明は、ここで一から繰り返さず、「第N回『…』」と案内するだけにします。見てほしいのは、**どの順番で、何のために、何を決めるか**です。

問いは、次のものにします。

> ある会員制のサービスで、**これから3か月以内に退会しそうな会員**を、早めに見つけたい。見つけた会員には、スタッフが連絡して、使い方の案内をする

データは疑似データ（乱数で作った、架空のデータ）で、実在のサービスのものではありません。作り方も、あとで種明かしできるように、本文に書きます。

流れは、次の表のとおりです。各節は、この順に並んでいます。

| 手順 | やること | 関係する回 |
| --- | --- | --- |
| 1 | 問いと、評価の物差しと、基準を決める | 第6回「分類の評価」、第13回「通してやってみる」 |
| 2 | データを眺める | 第3回「データを眺める」 |
| 3 | 確かめ用を取り分け、分け方を決める | 第17回「交差検証とパラメータの調整」、第19回「時系列の予測」、第23回「機械学習の注意点」 |
| 4 | 前処理を `Pipeline` と `ColumnTransformer` で組む | 第14回「データの前処理」 |
| 5 | いくつかのモデルを交差検証で比べ、設定を少し調整する | 第15回、第16回、第17回 |
| 6 | 選んだ1つを、確かめ用で1回だけ測る | 第17回 |
| 7 | モデルの中を見る。使う前に確認する | 第18回「モデルの中を見る」、第23回 |
| 8 | 結果を報告する | 第13回 |
| 9 | モデルを保存して、新しいデータに使う | （この回で扱う） |

まず、準備をします（`matplotlib-fontja` は、グラフの中で日本語を使うためで、数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

from sklearn.compose import ColumnTransformer
from sklearn.pipeline import make_pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier, HistGradientBoostingClassifier
from sklearn.dummy import DummyClassifier
from sklearn.model_selection import TimeSeriesSplit, cross_val_score, GridSearchCV
from sklearn.metrics import roc_auc_score
from sklearn.inspection import permutation_importance
```

## 問いを決める

データを見る前に、次の3つを決めます。見たあとで物差しを選ぶと、都合のよい結果を選んでしまうことがあるためです（第13回「通してやってみる」）。

- **何を予測するか**：会員の様子（利用回数など）を記録した時点から、3か月以内に退会したか（退会＝1、続けた＝0）。2つのうちどちらかを当てるので、分類です
- **何に使うか**：スタッフが連絡できる人数には限りがあります。そこで、会員を「退会しそうな順」に並べて、**上から20%に連絡する**ことにします。使うのは確率そのものではなく、**順番**です
- **何で評価するか**：順番が良いかを、`ROC AUC`（以下 AUC）で見ます。AUC は、「退会した人と続けた人を1人ずつ選んだとき、退会した人のほうを、より上に並べている確率」で、でたらめに並べると 0.5、完全に当てると 1.0 です。あわせて、「上から20%に連絡したとき、退会した人のうち何割に連絡が届くか」も見ます（第6回「分類の評価」の再現率を、上から20%に連絡した場合で数えたものです。この回では、**連絡が届いた割合**と呼びます。でたらめに20%を選ぶと、およそ 0.2 です）

次に、**基準**を決めます。基準は、「何も学習しなかったら、どのくらいか」です（第13回「通してやってみる」）。今回は2つ使います。

- 何も学習しない予測（全員に同じ値を出す）：AUC は 0.5
- 素朴な決まり：「最後に利用してからの日数が長い人ほど、退会しそう」と並べる。学習はなく、列を1つ使うだけです

機械学習のモデルは、少なくとも、この2つより良くなければ、使う意味がありません。

## データを作る

疑似データを作ります。2000人の会員で、列は次のものです。

- `signup_month`：登録した月（0 から 35 の番号。小さいほど昔）。**時間の列**です
- `age`：年齢（数の列。一部が欠けている）
- `plan`：プラン（`free`・`standard`・`premium` の3種類。**種類の列**）
- `region`：地域（`東`・`西`・`南`。種類の列）
- `visits`：月あたりの利用回数（数の列。一部が欠けている）
- `last_visit_days`：最後に利用してからの日数（数の列）
- `contacts`：問い合わせの回数（数の列）
- `churn`：上の列を記録した時点から、3か月以内に退会したか（予測したいもの）

作り方のうち、新しい書き方を、先に説明します。`np.clip(値, 下限, 上限)` は、範囲からはみ出した値を、下限や上限にそろえます。`np.where(条件, A, B)` は、条件が成り立つ所は A、そうでない所は B にします。`gamma`・`exponential`・`poisson` は、乱数の出し方の種類です（0 以上で右に長く伸びる数や、回数のような 0, 1, 2, … の数を作るのに向いています）。細かい仕組みは気にしなくて構いません。

退会のしやすさは、「利用回数が少ない」「最後の利用から日数が長い」「問い合わせが多い」「`free` プラン」で高くなるように、式で決めました（あとで、この式とモデルの読み取りを比べます）。また、**登録が新しい会員ほど、`free` プランの割合が高くなる**ようにしてあります（時間がたつと、会員の顔ぶれが変わる、という設定です）。

```python
rng = np.random.default_rng(0)
n = 2000

# 登録月は小さい順に並べておく（時間の順）
signup_month = np.sort(rng.integers(0, 36, n))
age = np.clip(rng.normal(38, 12, n), 18, 80).round()

# 登録が24か月目より前か後かで、プランの割合を変える
plan_names = ["free", "standard", "premium"]
early_plan = rng.choice(plan_names, n, p=[0.4, 0.4, 0.2])
late_plan = rng.choice(plan_names, n, p=[0.6, 0.3, 0.1])
plan = np.where(signup_month < 24, early_plan, late_plan)

region = rng.choice(["東", "西", "南"], n)
visits = np.clip(rng.gamma(2.0, 2.5, n), 0, 30) * np.where(plan == "premium", 1.3, 1.0)
last_visit_days = np.clip(rng.exponential(12, n), 0, 90).round()
contacts = rng.poisson(0.8, n)

# 退会のしやすさ（式の形は、疑似データを作る側が決めたもの）
score = (-1.0 - 0.25 * visits + 0.035 * last_visit_days + 0.3 * contacts
         + np.where(plan == "free", 0.6, 0.0) + np.where(plan == "premium", -0.5, 0.0)
         - 0.01 * (age - 38) + 0.5 * ((visits < 2) & (last_visit_days > 20)))
churn = (rng.random(n) < 1 / (1 + np.exp(-score))).astype(int)

df = pd.DataFrame({
    "signup_month": signup_month, "age": age, "plan": plan, "region": region,
    "visits": visits.round(1), "last_visit_days": last_visit_days,
    "contacts": contacts, "churn": churn,
})

# 値が欠けた状態にする（入力もれを、わざと作る）
df.loc[rng.random(n) < 0.12, "visits"] = np.nan
df.loc[rng.random(n) < 0.05, "age"] = np.nan
print(df.head())
```

## データを眺める

ここは、モデルを作る前の、第3回「データを眺める」の手順です。まず、欠けた値の数と、退会の割合を見ます。

```python
print("欠けた値の数")
print(df.isna().sum())
print("退会した割合：", round(df["churn"].mean(), 3))
```

`visits`（利用回数）が `233` 個、`age`（年齢）が `104` 個欠けています。退会した割合は `0.224` で、およそ5人に1人です。「全員が退会しない」と答える予測でも、正解率は約 0.78 になります。ですから、この問いでは、**正解率だけで良し悪しを決めてはいけません**（第6回「分類の評価」。それが、AUC を使う理由の1つです）。

次に、プランごとの退会の割合と、利用回数の様子を、グラフで見ます。

```python
fig, axes = plt.subplots(1, 2, figsize=(9, 3.5))

# プランごとの退会の割合
plan_rate = df.groupby("plan")["churn"].mean().reindex(plan_names)
axes[0].bar(plan_rate.index, plan_rate.values)
axes[0].set_ylabel("退会した割合")
axes[0].set_title("プランごとの退会の割合")

# 退会した人と続けた人の、利用回数の分布
axes[1].hist(df.loc[df["churn"] == 0, "visits"].dropna(), bins=20, alpha=0.6, label="続けた")
axes[1].hist(df.loc[df["churn"] == 1, "visits"].dropna(), bins=20, alpha=0.6, label="退会した")
axes[1].set_xlabel("月あたりの利用回数")
axes[1].set_ylabel("人数")
axes[1].set_title("利用回数の分布")
axes[1].legend()
plt.tight_layout()
plt.show()

print(plan_rate.round(3))
```

プランごとの退会の割合は、`free` が `0.273`、`standard` が `0.214`、`premium` が `0.099` です。右のグラフでは、退会した人の分布は、利用回数が少ないほうに寄っています。ただし、2つの分布の重なりも大きいので、1つの列だけで見分けるのは難しそうです。

### やってみよう

`df.groupby("region")["churn"].mean()` を出して、地域ごとの退会の割合を見てみましょう。差は大きいでしょうか。

```python
print(df.groupby("region")["churn"].mean().round(3))
```

出力は、`東` が `0.203`、`西` が `0.243`、`南` が `0.225` です。差は小さく、1地域が 650 人ほどなので、この程度の差は偶然でも出ます（疑似データの作り方でも、地域は退会に関係させていません）。

## 分け方を決める

次に、**確かめ用を最初に取り分けます**。取り分けたあとは、最後まで見ません（第17回「交差検証とパラメータの調整」）。

分け方は、データの性質で決めます。第23回「機械学習の注意点」の確認の一覧に沿って、2つを考えます。

- **時間**：このデータは、時間の順に会員が増えていく設定です。使う場面は、「これから登録した、新しい会員」に連絡するので、**未来のデータを、練習のために使ってはいけません**（第19回「時系列の予測」）。そこで、登録が古い80%を「練習と選ぶ用」、新しい20%を「確かめ用」にします
- **グループ**：1人の会員は1行だけです。同じ人が何行も入っていれば、人ごとに分ける必要があります（`GroupKFold`。第23回「機械学習の注意点」）が、このデータでは、その心配はありません

`signup_month` で並べてあるので、前から1600人と、残りの400人に分けます。境目の登録月 29 の会員は、7人が練習と選ぶ用に、51人が確かめ用に入ります（下の出力で、両方の範囲に 29 が出ます）。同じ月の中では、どちらが先に登録したかは分からないので、厳密に時間の順を守るなら、月の境目で切ります。ここでは重なりが1か月分だけなので、このまま進めます。`iloc` は、行を位置で取り出す書き方です。

```python
feature_names = ["age", "plan", "region", "visits", "last_visit_days", "contacts"]

cut = int(n * 0.8)   # 前から80%の位置
train_valid = df.iloc[:cut]   # 練習と選ぶ用（古い会員）
test = df.iloc[cut:]          # 確かめ用（新しい会員。最後まで使わない）

X = train_valid[feature_names]
y = train_valid["churn"]

print("練習と選ぶ用：", len(train_valid), "人（登録月", train_valid["signup_month"].min(), "〜", train_valid["signup_month"].max(), "）")
print("確かめ用　　：", len(test), "人（登録月", test["signup_month"].min(), "〜", test["signup_month"].max(), "）")
```

`signup_month` は、並べて分けるためだけに使い、予測の手がかり（特徴量）には入れません。理由は、時間の番号は、新しい会員では、練習のときに見たことのない大きな値になるため、考えずに入れると扱いにくいからです。

「練習と選ぶ用」の中は、**時間の順を守る交差検証**（`TimeSeriesSplit`。練習用が、いつも確かめる部分より前になる）で、さらに分けます。`TimeSeriesSplit` は、行の**並び順**だけを見て、前の行を練習用、後ろの行を確かめる部分にします。行を登録月の順に並べてあるので、時間の順が守られます（ここでも、境目の月が両側に入ることがありますが、上と同じ理由で気にしません）。基準もここで作っておきます。

```python
cv = TimeSeriesSplit(n_splits=5)

# 基準1：何も学習しない（全員に同じ値）
dummy_scores = cross_val_score(DummyClassifier(), X, y, cv=cv, scoring="roc_auc")
print("基準1（何も学習しない） AUC：", dummy_scores.mean().round(3))

# 基準2：最後に利用してからの日数が長い順（学習しない決まり）
rule_auc = roc_auc_score(y, X["last_visit_days"])
print("基準2（日数が長い順）   AUC：", round(rule_auc, 3))
```

基準1は `0.5`、基準2は `0.592` です。基準2は学習していない決まりなので、「練習と選ぶ用」の全体で出しても、確かめ用を見たことにはなりません。**機械学習のモデルは、少なくとも 0.592 を超えたい**、というのが目標です。

## 前処理を組む

数の列には、欠けた値を中央値で埋めて（`SimpleImputer`）、標準化します（`StandardScaler`）。種類の列は、種類ごとの列に分けます（`OneHotEncoder`）。これを `ColumnTransformer` で列ごとに割り当てて、`make_pipeline` でモデルにつなぎます（第14回「データの前処理」）。

```python
numeric_columns = ["age", "visits", "last_visit_days", "contacts"]
category_columns = ["plan", "region"]

def make_preprocess():
    """前処理の組み立て（呼ぶたびに新しいものを作る）"""
    numeric_part = make_pipeline(SimpleImputer(strategy="median"), StandardScaler())
    return ColumnTransformer([
        ("numeric", numeric_part, numeric_columns),
        ("category", OneHotEncoder(), category_columns),
    ])

# 動作の確認：前処理だけを練習と選ぶ用に当てて、形を見る
check_array = make_preprocess().fit_transform(X)
print(check_array.shape)
print("欠けた値が残っているか：", bool(np.isnan(check_array).any()))
```

列の数は、数の列4つと、種類の列（3種類と3種類）の6つで、`10` 列になります。欠けた値は残っていません。

`Pipeline` にしておくと、交差検証の中で、**練習用の部分だけで中央値や平均を決め、確かめる部分には当てるだけ**になります。データ漏れを、意識しなくても防げます（第14回「データの前処理」）。

### やってみよう

`make_preprocess` の中の `SimpleImputer(strategy="median")` を `strategy="mean"`（平均で埋める）に変えて、セルを実行し、`check_array.shape` を見てみましょう。列の数は変わるでしょうか。確かめたら、`median` に戻して、セルをもう一度実行しておきます（あとの節の数を、本文と合わせるためです）。

## 候補を比べる

候補は3つです。ロジスティック回帰（線形）、ランダムフォレスト（第15回「決定木とランダムフォレスト」）、勾配ブースティング（`HistGradientBoostingClassifier`。第16回「勾配ブースティング」）。前処理は同じものを使い、`TimeSeriesSplit` の5回の AUC の平均と標準偏差で比べます（第17回「交差検証とパラメータの調整」）。

比べる前に、選び方を決めておきます。**設定を少し調整したあとも、いちばん良いモデルとの差が標準偏差より小さければ、単純で説明しやすい、ロジスティック回帰にする**。結果を見てから決めると、好みに合う結果を選んでしまうことがあるためです。

```python
candidates = {
    "ロジスティック回帰": make_pipeline(make_preprocess(), LogisticRegression(max_iter=1000)),
    "ランダムフォレスト": make_pipeline(
        make_preprocess(),
        RandomForestClassifier(n_estimators=200, min_samples_leaf=10, random_state=0)),
    "勾配ブースティング": make_pipeline(
        make_preprocess(),
        HistGradientBoostingClassifier(max_iter=100, learning_rate=0.05, max_depth=3, random_state=0)),
}

rows = []
for name, model in candidates.items():
    scores = cross_val_score(model, X, y, cv=cv, scoring="roc_auc")
    rows.append({"モデル": name, "AUC の平均": scores.mean(), "標準偏差": scores.std()})
print(pd.DataFrame(rows).round(3).to_string(index=False))
```

平均は、ロジスティック回帰が `0.728`、ランダムフォレストが `0.714`、勾配ブースティングが `0.719` です。標準偏差は `0.02` から `0.03` くらいで、**3つの差は、標準偏差より小さい**です。つまり、「この3つは、このデータでは、ほぼ同じ」と読むのが、言い過ぎない読み方です（第17回「交差検証とパラメータの調整」）。3つとも、基準2（`0.592`）よりは高く、基準1（`0.5`）よりはずっと高くなっています。

比べる前に決めた選び方に沿って、次に、設定を少し調整します。ロジスティック回帰は、正則化の強さ `C`（小さいほど強い。第7回「過学習と正則化」）を、勾配ブースティングは、学習率と木の深さを、練習と選ぶ用の中の交差検証で比べます。

```python
# ロジスティック回帰：C を変えて比べる
for c in [0.01, 0.1, 1, 10]:
    model = make_pipeline(make_preprocess(), LogisticRegression(C=c, max_iter=1000))
    scores = cross_val_score(model, X, y, cv=cv, scoring="roc_auc")
    print("C =", c, " AUC", scores.mean().round(3), " 標準偏差", scores.std().round(3))

# 勾配ブースティング：学習率と木の深さを、GridSearchCV で比べる
grid = GridSearchCV(
    make_pipeline(make_preprocess(), HistGradientBoostingClassifier(max_iter=100, random_state=0)),
    param_grid={
        "histgradientboostingclassifier__learning_rate": [0.03, 0.1],
        "histgradientboostingclassifier__max_depth": [2, 3, None],
    },
    cv=cv, scoring="roc_auc",
)
grid.fit(X, y)
print("勾配ブースティングの最良：", grid.best_params_, round(grid.best_score_, 3))
```

ロジスティック回帰は、`C` が `0.01` で `0.722`、`0.1`・`1`・`10` で `0.728` です（`C` が小さすぎると少し下がりますが、`0.1` 以上は、小数第3位までで同じです）。勾配ブースティングは、最良でも `0.72` で、ロジスティック回帰を上回りませんでした。差は標準偏差より小さいので、比べる前に決めた選び方どおり、**ロジスティック回帰（`C=1`）を選びます**。`C` は、同じ点数のうち、標準の値にしました。

`GridSearchCV` で選んだ設定の点数は、選ぶ作業の分だけ、やや甘くなることがあります（第17回「交差検証とパラメータの調整」）。だから、最後に、確かめ用で測ります。

### やってみよう

ランダムフォレストの `min_samples_leaf=10` を `3` や `30` に変えて、AUC の平均と標準偏差を出してみましょう。差は、標準偏差より大きいでしょうか。

## 確かめ用で、1回だけ測る

選んだモデルを、「練習と選ぶ用」の全体で学習し直して、確かめ用に**1回だけ**当てます。確かめ用を見るのは、これが最初で、これで最後です。

```python
final_model = make_pipeline(make_preprocess(), LogisticRegression(C=1, max_iter=1000))
final_model.fit(X, y)

test_probability = final_model.predict_proba(test[feature_names])[:, 1]   # 退会の確率
test_labels = test["churn"].to_numpy()

test_auc = roc_auc_score(test_labels, test_probability)
rule_test_auc = roc_auc_score(test_labels, test["last_visit_days"])
print("確かめ用の AUC：モデル", round(test_auc, 3), " 基準2（日数が長い順）", round(rule_test_auc, 3))

# 上から20%に連絡したときの、連絡が届いた割合
def reached_share(labels, ranking_score, top_share=0.2):
    """ranking_score の大きい順に上から top_share の人に連絡したとき、退会した人のうち連絡が届いた割合"""
    number = int(len(labels) * top_share)
    top_index = np.argsort(-ranking_score)[:number]   # 大きい順に並べたときの位置の、上から number 個
    return labels[top_index].sum() / labels.sum()

print("連絡が届いた割合：モデル", round(reached_share(test_labels, test_probability), 3),
      " 基準2", round(reached_share(test_labels, test["last_visit_days"].to_numpy()), 3),
      " でたらめ（目安）0.2")
print("確かめ用の退会した人数：", test_labels.sum(), "／", len(test_labels))
```

確かめ用（400人）の AUC は、モデルが `0.756`、基準2が `0.611` です。交差検証の `0.728` と近い値で、基準より高くなりました。上から20%（80人）に連絡すると、退会した 96 人のうち、モデルは `0.438`（42人）、基準2は `0.281`、でたらめなら 0.2 くらいです。モデルの順番は、でたらめの2倍ほど、退会した人を拾えます。ただし、上から20%の80人のうち、実際に退会した人は 42 人で、**連絡した人の約半分は、退会しなかった人**です。

確かめ用は 400 人で、退会した人は 96 人です。退会した人が1人違うだけで、連絡が届いた割合は約 0.01（1 / 96）動きます。数字には、偶然による幅があります（第13回「通してやってみる」でも、確かめ用が小さいときに、数を言い切らないことを見ました）。

### やってみよう

`reached_share` の `top_share` を `0.1` や `0.3` に変えて、モデルの連絡が届いた割合を出してみましょう。連絡する人を増やすと、届く割合も、連絡した人の中の当たりの割合も、どう動くでしょうか（当たりの割合は、届いた割合 × 96 で届いた人数を出し、連絡した人数で割ります）。

ただし、ここで確かめ用を見て、連絡する割合を選び直してはいけません（選ぶなら、練習と選ぶ用の中でやります）。ここは、動きを見るだけです。

## モデルの中を見る

モデルが、何を手がかりにしているかを見ます（第18回「モデルの中を見る」）。ここでは、**並べ替えによる重要度**（`permutation_importance`）を使います。1つの列の値を並べ替えて、点数がどれだけ下がるかを見る方法です。

重要度は、学習に使っていないデータで計ります。学習に使った行で計ると、「練習用を覚えるのに使った度合い」も混ざるためです（第18回「モデルの中を見る」）。ただし、確かめ用は使いません（確かめ用を、何度も見ないためです）。そこで、「練習と選ぶ用」の中を時間で前後に切った最後の1組で、前の部分で学習し、後ろの部分で計ります。`TimeSeriesSplit` の `split` は、練習用と確かめる部分の、行の位置の組を順に返します。`list(...)[-1]` で、最後の組を取ります。

```python
train_index, valid_index = list(cv.split(X))[-1]   # 時間で前後に切った、最後の1組
inspect_model = make_pipeline(make_preprocess(), LogisticRegression(C=1, max_iter=1000))
inspect_model.fit(X.iloc[train_index], y.iloc[train_index])

result = permutation_importance(
    inspect_model, X.iloc[valid_index], y.iloc[valid_index],
    scoring="roc_auc", n_repeats=20, random_state=0)

importance = pd.DataFrame({
    "列": feature_names, "AUC の下がり": result.importances_mean, "ばらつき": result.importances_std,
}).sort_values("AUC の下がり", ascending=False)
print("練習用", len(train_index), "人、確かめる部分", len(valid_index), "人")
print(importance.round(3).to_string(index=False))
```

AUC の下がりが大きい順に、`visits`（利用回数）が `0.127`、`plan`（プラン）が `0.052`、`last_visit_days` が `0.051`、`contacts` が `0.025` で、`region`（`0.006`）と `age`（`0.003`）は、ばらつきと同じくらいの大きさです。つまり、モデルは、**利用回数、プラン、最後の利用からの日数**を主に使い、地域と年齢は、ほとんど使っていません。疑似データの作り方（利用回数、最後の利用からの日数、プランなどで退会のしやすさを決め、地域は使っていない）と、おおむね合っています。ただし、年齢は、式の中では小さく効かせてあります。この大きさ（確かめる部分は 266 人）では、見つけにくい、という読み方になります。

ここで、**言い過ぎない**ために、1つ確認します。この表は、「モデルが予測に何を使っているか」を示すだけで、「利用回数を増やせば、退会が減る」とは言えません。たとえば、利用回数の少なさは、サービスに満足していないことの**結果**かもしれません（第18回「モデルの中を見る」。原因と結果を調べる方法は、教材6「因果推論」で扱います）。

## 使う前の確認

第23回「機械学習の注意点」の一覧を、この問いに当てはめます。コードで確かめられるものは、確かめます。

| 確認すること | この回の問いでは |
| --- | --- |
| 分ける前に、全体で前処理していないか | 前処理は `Pipeline` の中。分けたあとに、練習用だけで学習している |
| 設定は練習用の中で選び、確かめ用は1回か | 選ぶのは交差検証で、確かめ用は1回だけ |
| 手順の点数が、甘くなっていないか | 選んだ設定の交差検証の点数は見込みに使わず、選ぶ作業に使っていない確かめ用で測った |
| 予測する時点で分からない情報が入っていないか | 列は、登録後の利用の様子や問い合わせ。**使う列が、退会を決めたあとに作られる値（たとえば「退会手続きの画面を開いた回数」）でないか**は、データの作り方を、現場の人に聞いて確かめる必要がある |
| 同じ人が、練習用と確かめ用の両方に入っていないか | 1人1行で、時間で切っているので、入っていない |
| 使う場面のデータは、練習したデータと似ているか | 下で確かめる |
| グループごとに、当たり方に差が無いか | 下で確かめる |
| 評価は、困り方に合っているか | 連絡できる人数に限りがあるので、順番（AUC と、上から20%に連絡が届いた割合）で見た |
| 確率をそのまま使うなら、確率は当たっているか | 使うのは順番だけなので、ここでは確かめない。確率の値を使うなら、`calibration_curve`（第23回）で確かめる |
| 基準より良いか | 基準1・基準2より高い |
| 当たることを、変えられることと取り違えていないか | 重要度は、原因ではない。報告にもそう書く |

答えをでたらめに付け直して、点数が 0.5 前後に戻るか（第23回「機械学習の注意点」）も、確かめます。戻らなければ、手順のどこかに穴があります。

```python
# 答え（退会したか）を、でたらめに並べ替えて、同じ手順で交差検証する
shuffled_y = y.sample(frac=1, random_state=0).to_numpy()
shuffled_scores = cross_val_score(final_model, X, shuffled_y, cv=cv, scoring="roc_auc")
print("答えをでたらめにしたときの AUC：", shuffled_scores.mean().round(3))
```

`y.sample(frac=1, random_state=0)` は、全部の行を、でたらめな順に取り出します。`.to_numpy()` で値だけにすると、`X` の行と、でたらめに組み合わさります。`cross_val_score` は、渡したモデルの写しで学習するので、`final_model` 自体は変わりません。

出力は `0.505` で、0.5 前後に戻りました。穴が1つも無い、という証明ではありませんが、答えをのぞき見るような、分かりやすい穴は無さそうです。

次に、**分布の変化**と、**グループごとの当たり方**を、確かめ用で確かめます（ここでは、モデルや設定を選び直すためではなく、使う前の確認として見ます）。

```python
# 分布の変化：練習と選ぶ用と、確かめ用で、列の様子を比べる
print("数の列の平均")
print(pd.DataFrame({"練習と選ぶ用": train_valid[numeric_columns].mean(),
                    "確かめ用": test[numeric_columns].mean()}).round(2))
print()
print("プランの割合")
print(pd.DataFrame({"練習と選ぶ用": train_valid["plan"].value_counts(normalize=True),
                    "確かめ用": test["plan"].value_counts(normalize=True)}).round(2))
print()
print("退会した割合：練習と選ぶ用", round(train_valid["churn"].mean(), 3), " 確かめ用", round(test["churn"].mean(), 3))
```

数の列の平均は、ほとんど同じで（`last_visit_days` は `11.84` と `12.99` など）、大きく動いたのは、**プランの割合**です。`free` が `0.45` から `0.58` に増え、`premium` が `0.18` から `0.10` に減りました。登録が新しい会員ほど `free` が多い、という、作り方どおりの変化です。退会した割合は、`0.219` から `0.24` に上がりました。使い始めたあとも、列の割合や、予測が当たっているかを、測り続けることが大切です。

```python
# グループごとの当たり方：プラン別に、同じ評価を並べる
for plan_name in plan_names:
    part = test[test["plan"] == plan_name]
    part_probability = final_model.predict_proba(part[feature_names])[:, 1]
    print(plan_name, "人数", len(part), " 退会した人数", part["churn"].sum(),
          " 退会した割合", round(part["churn"].mean(), 3),
          " AUC", round(roc_auc_score(part["churn"], part_probability), 3))
```

プラン別の AUC は、`free` が `0.769`（232人）、`standard` が `0.75`（126人）、`premium` が `0.5`（42人）です。`premium` だけ 0.5 で、この問いでは順番がでたらめと同じに見えますが、退会した人が **4人しかいない**ので、**この数は言い切れません**（1人の並びで大きく変わります）。ただし、「少ないグループでは、点数が当てにならない」と伝えること自体が、大事な報告です。グループごとに並べて見る習慣が、こうした所に気づく助けになります（第23回「機械学習の注意点」）。

## 結果を報告する

分かったことを、短い文章にまとめます。**やったこと、結果、限界**の順に書きます（第13回「通してやってみる」）。

まず、言い過ぎない、良い見本です。

```text
【報告】3か月以内の退会が見込まれる会員の見つけ方（疑似データでの練習）

やったこと
- 2000人分の疑似データを、登録が古い順に、練習と選ぶ用1600人・確かめ用400人に分けた
- 前処理（欠けた値の中央値での補完、標準化、種類の列の変換）をつなぎ、3つのモデルを、時間の順を守る交差検証で比べた
- 差が標準偏差より小さかったので、比べる前に決めた決まりどおり、ロジスティック回帰（C=1）を選んだ
- 確かめ用は、最後に1回だけ使った

結果（確かめ用の400人）
- AUC は 0.756。「最後の利用からの日数が長い順」という素朴な決まり（0.611）より高い（交差検証では 0.728）
- 上から20%の80人に連絡すると、退会した96人のうち42人（0.438）に届く。でたらめに選ぶと、およそ0.2
- ただし、連絡した80人のうち、実際に退会したのは42人で、残りの38人には不要な連絡になる

限界
- 確かめ用の退会した人は96人で、1人違うだけで、届いた割合は約0.01動く。数には、偶然による幅がある。プラン別では、`premium` の退会が4人しかおらず、当たり方は評価できない
- 手がかりは、予測に使えることを示すだけで、原因を示さない。「利用回数を増やせば退会が減る」とは言えない
- 新しい会員ほど free プランが多く、退会の割合も上がっている。使い始めたあとも、点数を測り続ける必要がある
- 疑似データでの練習で、実在のサービスに当てはまるかは分からない
```

次は、言い過ぎた、**悪い見本**です。どこが言い過ぎでしょうか。

```text
【報告】退会予測モデルが完成しました
- このモデルは、退会する会員を 75.6% の確率で当てられます
- 利用回数が最も重要な要因と分かったので、利用回数を増やすキャンペーンをすれば、退会は確実に減ります
- 勾配ブースティングは最新の手法なので、ロジスティック回帰より優れています
- どのプランの会員にも、同じように使えます
```

言い過ぎの点は、次のとおりです。

- 「75.6% の確率で当てられる」：`0.756` は AUC で、「当たる確率」ではありません。AUC は、退会した人と続けた人を1人ずつ選んだとき、順番が合う確率です
- 「確実に減ります」：重要度は、予測に使っているだけで、原因ではありません。利用回数を増やして退会が減るかは、別の方法（教材6「因果推論」）で調べます
- 「優れています」：交差検証の点数の差は、標準偏差より小さく、確かめ用でも勾配ブースティングは測っていません。比べていないものを、優れているとは言えません
- 「どのプランにも同じように」：プラン別の点数は、人数が少ないグループでは言い切れません。会員の顔ぶれも、変わってきています

### やってみよう

良い見本の中の、「42人（0.438）」は、確かめ用の本文の出力と合っているでしょうか。自分で確かめましょう（`0.438` は `42 / 96` を丸めた値です）。

## モデルを保存して、新しいデータに使う

作ったモデルは、実際に使うときには、**ファイルに保存しておき、新しい会員のデータが来たら読み込んで予測する**、という形で使います。毎回、学習からやり直す必要はありません。保存には、scikit-learn と一緒に入っている `joblib` を使います。`joblib.dump(モデル, ファイル名)` で保存し、`joblib.load(ファイル名)` で読み込みます。

`final_model` は、前処理（欠けた値の補完、標準化、種類の列の変換）とモデルを `Pipeline` でつないだものなので、**前処理も一緒に保存されます**。新しいデータは、学習のときと同じ列の、そのままの形で渡せば、同じ前処理をしてから予測します。

```python
import joblib

joblib.dump(final_model, "churn_model.joblib")       # ファイルに保存する
loaded_model = joblib.load("churn_model.joblib")     # ファイルから読み込む

# 新しく来た会員3人のデータ（学習のときと同じ列。欠けた値があってもよい）
new_members = pd.DataFrame({
    "age": [25, 52, np.nan],
    "plan": ["free", "premium", "standard"],
    "region": ["東", "西", "南"],
    "visits": [0.5, 9.0, np.nan],
    "last_visit_days": [40, 2, 15],
    "contacts": [3, 0, 1],
})
new_members["退会の確率"] = loaded_model.predict_proba(new_members[feature_names])[:, 1].round(3)
print(new_members)

# 読み込んだモデルは、保存する前のモデルと同じ予測をする
print(np.allclose(loaded_model.predict_proba(test[feature_names]), final_model.predict_proba(test[feature_names])))
```

1人目（利用が少なく、最後の利用から40日、`free`）は `0.863`、2人目（よく使う `premium`）は `0.019`、年齢と利用回数が欠けた3人目は `0.204` です。3人目のように値が欠けていても、保存した前処理が、学習のときと同じ中央値で埋めてから予測します。最後の `True` は、読み込んだモデルが、保存する前のモデルと、確かめ用の全員で同じ確率を出したことを表します。この確率をどう使うか（上から何人に連絡するか）は、確かめ用の節で見たとおり、練習と選ぶ用の中で決めておきます。

使うときに、気をつけることが3つあります。

- **Colab の中のファイルは、実行環境（ランタイム）が切れると消えます**。`churn_model.joblib` も同じです。残したいときは、Google ドライブをつないで（教材1 第2部 第3回「ファイルの読み書き」）、`joblib.dump(final_model, "/content/drive/MyDrive/churn_model.joblib")` のように、ドライブの中に保存します。ドライブに保存したファイルは、次に Colab を開いたときも、同じパスで `joblib.load` できます
- 新しいデータは、**学習のときと同じ列名で、同じ意味の値**にします。たとえば、学習に無かったプラン（`gold` など）が来ると、この `OneHotEncoder` はエラーを出します。列の意味や単位が変わっていないかも、確かめます
- 保存したファイルは、**同じ版の scikit-learn で読み込む**のが安全です。版が違うと、読み込めなかったり、注意の文が出たりします。また、`joblib.load` は、ファイルの中のプログラムを動かすことがあるので、**出どころの分からないファイルは読み込みません**

### やってみよう

`new_members` の1人目の `visits` を `0.5` から `8.0` に変えて、退会の確率がどう変わるかを見てみましょう。読み込み直す必要はなく、`loaded_model.predict_proba` をもう一度呼ぶだけです。

## AI に分析を頼むときの確かめ

AI に、「このデータで、退会を予測するコードを書いて」と頼むと、動くコードが出てきます。ですが、動くことと、正しいことは別です（第23回「機械学習の注意点」）。この回の流れは、AI が書いたコードを点検するときの、**物差し**にもなります。

- 問い（何を予測し、何に使い、何で評価するか）と、基準は、書いてあるか。正解率だけで「良い」と言っていないか
- 分ける前に、全体で標準化や欠けた値の補完をしていないか（`Pipeline` を使っているか）
- 確かめ用は、最後に1回だけか。時間やグループの順を無視して、ランダムに分けていないか
- 候補の差が、標準偏差と比べて、どのくらいか。「最も良い」と言い切っていないか
- 重要度を、原因のように説明していないか

AI に、こう頼むと、点検の観点を出してくれます。

- 「このコードで、確かめ用のデータは、どの行で、何回使われていますか。データ漏れが無いか、上から順に点検してください」
- 「この報告の文章の中で、数の根拠を超えて言い過ぎている所を、挙げてください」

AI の点検も、間違うことがあります。最後は、**自分で、確かめ用に何が入っているかと、数の意味**を確かめます。

## 例題

この節では、本文で作った `df`、`X`、`y`、`test`、`cv`、`final_model` などを使います。

### 問1（コードを少し変える）

次のコードは、ロジスティック回帰の AUC の平均を、「練習と選ぶ用」の交差検証で出します（本文の `0.728` と同じです）。動かしたあと、下の空のセルで、欠けた値の埋め方を `median`（中央値）から `mean`（平均）に変えて、同じ値を出し、`median` のときと比べてください。差を、標準偏差（本文では `0.024` くらい）と比べて、どう読むかを、1文で書いてください。

```python
numeric_part = make_pipeline(SimpleImputer(strategy="median"), StandardScaler())
preprocess = ColumnTransformer([
    ("numeric", numeric_part, numeric_columns),
    ("category", OneHotEncoder(), category_columns),
])
model = make_pipeline(preprocess, LogisticRegression(C=1, max_iter=1000))
print(cross_val_score(model, X, y, cv=cv, scoring="roc_auc").mean().round(3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。SimpleImputer の strategy を変えて、同じ Pipeline の交差検証の点数を比べたいです。答えは言わずに、どこを書き換えればよいか、ヒントを 1 つだけください。」

### 問2（コードを少し変える）

本文の「モデルの中を見る」で作った `inspect_model` は、「練習と選ぶ用」の前の 1334 人で学習し、最後の1組の確かめる部分（`valid_index`）に当てられます。次のコードは、その部分の AUC を出します。動かしたあと、下の空のセルで、`reached_share`（本文の関数）を使って、**この確かめる部分**で、上から10%、20%、30%に連絡したときの、連絡が届いた割合を出してください。連絡する人を増やすと、届く割合はどう動くかを、1文で書いてください（確かめ用 `test` は、ここでは使いません）。

```python
valid_probability = inspect_model.predict_proba(X.iloc[valid_index])[:, 1]
valid_labels = y.iloc[valid_index].to_numpy()
print(round(roc_auc_score(valid_labels, valid_probability), 3))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。上から top_share の割合の人に連絡したときに、退会した人のうち何割に届くかを出す関数を、top_share を 0.1、0.2、0.3 に変えながら呼びたいです。答えは言わずに、繰り返しの書き方のヒントを 1 つだけください。」

### 問3（自分で書く）

本文の「グループごとの当たり方」は、プラン別でした。同じことを、**地域別**（`region`）でやってください。`test` を地域ごとに分けて、人数、退会した割合、`final_model` による AUC を並べて表示します。地域による当たり方の差は、大きいと言えるでしょうか。人数も踏まえて、1文で書いてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。DataFrame を region の列の値ごとに分けて、それぞれで、学習済みの Pipeline の predict_proba から AUC を出したいです。答えは言わずに、ヒントを 1 つだけください。」

## この回のポイント

- 通してやる順番は、問いと物差しと基準を決める → 眺める → **分ける（最初に。時間やグループに合わせる）** → 前処理を `Pipeline` でつなぐ → 候補を交差検証で比べて、設定を少し調整する → 確かめ用で最後に1回だけ測る → モデルの中を見て、使う前に確認する → 報告する
- 基準（何も学習しない、素朴な決まり）より良くて、はじめて、モデルに意味がある。候補の差が標準偏差より小さければ、「ほぼ同じ」と読み、選ぶ決まり（単純なものにする、など）は、結果を見る前に決めておく
- 重要度は、「モデルが何を使っているか」で、原因ではない。報告には、やったこと、結果、限界を書き、数の意味（AUC は「当たる確率」ではない）と、人数の少なさを、言い過ぎない
- 作ったモデルは、`joblib.dump` でファイルに保存し、`joblib.load` で読み込めば、新しいデータに使える（`Pipeline` なら前処理ごと保存される）。Colab では、Google ドライブに保存しないと、ランタイムが切れたときに消える
- AI に頼んだコードも、この物差し（基準、データ漏れ、確かめ用の回数、時間やグループ、言い過ぎ）で、自分で確かめる

## 解答

### 問1の解答

```python
numeric_part = make_pipeline(SimpleImputer(strategy="mean"), StandardScaler())
preprocess = ColumnTransformer([
    ("numeric", numeric_part, numeric_columns),
    ("category", OneHotEncoder(), category_columns),
])
model = make_pipeline(preprocess, LogisticRegression(C=1, max_iter=1000))
print(cross_val_score(model, X, y, cv=cv, scoring="roc_auc").mean().round(3))
```

出力は `0.727` で、`median` のときの `0.728` とほとんど同じです（差は約 `0.001`）。標準偏差（`0.024` くらい）よりずっと小さい差なので、「平均で埋めると悪くなる」とは言えず、「どちらでもあまり変わらない」と読むのが、言い過ぎない読み方です。

### 問2の解答

```python
for top_share in [0.1, 0.2, 0.3]:
    print(top_share, round(reached_share(valid_labels, valid_probability, top_share), 3))
```

出力は、`0.1` が `0.164`、`0.2` が `0.356`、`0.3` が `0.479` です。連絡する人を増やすと、届く割合は増えますが、増え方はだんだん小さくなります（10% 増やすごとに、`0.192`、`0.123` 増える）。どれも、でたらめ（人数の割合と同じ `0.1`、`0.2`、`0.3` くらい）より高いです。この部分は 266 人で、退会した人は 73 人なので、1人違うと約 0.014 動きます。細かい差は言い切れません。

### 問3の解答

```python
for region_name in ["東", "西", "南"]:
    part = test[test["region"] == region_name]
    part_probability = final_model.predict_proba(part[feature_names])[:, 1]
    print(region_name, "人数", len(part), " 退会した割合", round(part["churn"].mean(), 3),
          " AUC", round(roc_auc_score(part["churn"], part_probability), 3))
```

出力は、`東` が 124 人・退会した割合 `0.218`・AUC `0.723`、`西` が 148 人・`0.236`・`0.848`、`南` が 128 人・`0.266`・`0.702` です。`西` の AUC が高く見えますが、1地域は 130 人ほどで、退会した人は 30 人前後なので、AUC は大きくゆれます。差があるとは言い切れません（疑似データの作り方では、地域は退会に関係させていないので、この差は偶然のゆれと考えられます）。現実のデータでは作り方は分からないので、差が出たら、人数と合わせて確かめ、必要なら、データを増やして見直します。

## 教材4「機械学習」の終わりに

24回で、教材4 は終わりです。最後に、各回の内容を、表でふり返ります。

| 回 | 内容 | この回の問いでは |
| --- | --- | --- |
| 第1回 | この教材での AI の使い方 | AI に頼んだコードも、この回の流れを物差しにして確かめる |
| 第2回から第5回 | 機械学習とは、データを眺める、回帰、分類 | 退会は「分類」の問い。眺めて、欠けた値と偏りを見た |
| 第6回、第7回 | 分類の評価、過学習と正則化 | 正解率ではなく、順番（AUC）で見た。`C` で正則化を調整した |
| 第8回から第12回 | k 近傍法、クラスタリング、次元削減、文章を扱う、画像を数として扱う | この回では使っていないが、同じ流れで、会員のグループ分けや、問い合わせ文の分析に使える |
| 第13回 | 通してやってみる（基礎） | 問い、基準、確かめ用は最後に1回、報告 |
| 第14回 | データの前処理 | `Pipeline` と `ColumnTransformer` |
| 第15回、第16回 | 決定木とランダムフォレスト、勾配ブースティング | 候補に入れた。この問いでは、差は出なかった |
| 第17回 | 交差検証とパラメータの調整 | 時間の順を守る交差検証で比べ、設定を選んだ |
| 第18回 | モデルの中を見る | 並べ替えによる重要度。原因とは読まない |
| 第19回 | 時系列の予測 | 時間で前後に切って分けた |
| 第20回から第22回 | おすすめの仕組み、異常を見つける、強化学習の入り口 | この回では使っていないが、考え方の道具として持っておく |
| 第23回 | 機械学習の注意点 | 使う前の確認の一覧を当てはめた |

機械学習は、「モデルを作る」ことより、**問いを決め、基準と比べ、言い過ぎずに伝える**ことが、大きな部分を占めます。この回の流れを、自分のデータで、くり返してみてください。

### 次に進む先

次に、読む先の案内です。順番に決まりはなく、関心のあるものからで構いません。

- 教材5「ディープラーニングの基本と AI の使い方」：ニューラルネットワークが学習する仕組みと、言語モデルや画像を作る AI の使い方。この教材の「予測する」を、より大きなモデルに広げます
- 教材6「因果推論」：この回で、「原因とは言えない」と書いた部分を、正面から扱います。介入したら結果が変わるか、を調べる考え方です
- 教材9「データで決める」：予測を、仕事の意思決定（たとえば、誰に連絡するか、いくらにするか）につなげる考え方を扱います
