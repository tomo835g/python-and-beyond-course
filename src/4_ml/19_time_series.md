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

# 教材4「機械学習」第19回　時系列の予測

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/4_ml/19_time_series.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 時間の順に並んだデータを、折れ線・移動平均・曜日ごとの平均で眺め、「前日の値」「先週の同じ曜日の値」という素朴な予測を、比べる基準として作れる
- 遅れ（ラグ）・移動平均・曜日や月の特徴量を、未来の値を混ぜずに作り、時間で前後に切って（`TimeSeriesSplit` も使って）、線形回帰と勾配ブースティングの誤差を素朴な予測と比べられる
- 何日も先を予測するときの難しさと、リーク（未来の情報の漏れ）、木のモデルが長い伸びを外へ伸ばせないこと、急な変化に弱いことを、数で確かめて説明できる

## 先に済ませておく回

- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第11回「pandas」
- 教材1 第1部 第12回「グラフ」
- 教材4 第4回「回帰」
- 教材4 第7回「過学習と正則化」
- 教材4 第14回「データの前処理」
- 教材4 第16回「勾配ブースティング」
- 教材4 第17回「交差検証とパラメータの調整」

## 「先」を当てるデータ

これまでの回では、データの行は、どの順に並べても同じものとして扱ってきました。この回で扱うのは、**時間の順に並んだデータ**（**時系列**といいます）です。毎日の売り上げ、毎時の気温、毎月の来場者数などがそうです。ここでは、**過去の値から、これから先の値を予測する**ことを考えます。

時系列で、いつもの手順と違うのは、次の2点です。

- 行の順番に意味がある。「昨日」の値は、「今日」の値の手がかりになる
- 予測する時点では、**未来の値は手に入らない**。練習も確かめも、この決まりを守らないと、実際より良い点数が出てしまう

第17回「交差検証とパラメータの調整」の最後の節で見た「時系列のデータは、ランダムに分けない」を、この回で具体的にやります。

まず、準備をします（`matplotlib-fontja` は、グラフの中で日本語を使うためで、数秒から数十秒かかることがあります）。

```python
!pip install matplotlib-fontja
```

```python
import math
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため

from sklearn.linear_model import LinearRegression
from sklearn.ensemble import GradientBoostingRegressor
from sklearn.model_selection import KFold, TimeSeriesSplit
from sklearn.metrics import mean_absolute_error
```

使うデータは、**あるお店の、日ごとの売り上げ**の疑似データです。本物のデータではなく、次の4つを足して作ります（乱数は固定します）。

- ゆっくりした伸び（1日に `0.05` ずつ増える）
- 曜日の波（金・土・日が高い）
- 1年の波（夏に高く、冬に低い）
- 揺れ（その日だけの、ランダムなずれ）

さらに、年始、お盆、年末の「休日」の印（`holiday`、休日なら `1`）を付け、休日は売り上げが `12` 高いことにします。

```python
rng = np.random.default_rng(0)
dates = pd.date_range("2022-01-01", periods=1096, freq="D")    # 2022-01-01 から 1096 日（2024-12-31 まで）
day_number = np.arange(len(dates))                              # 0, 1, 2, ... の通し番号
weekday = dates.day_of_week.to_numpy()                          # 曜日の番号（月曜が 0、日曜が 6）

long_trend = 100 + 0.05 * day_number                            # ゆっくりした伸び
weekday_wave = np.array([0, 0, 2, 3, 8, 20, 15])[weekday]       # 曜日ごとの上乗せ（月〜日の順に並べた値を、番号で取り出す）
year_wave = 6 * np.sin(2 * np.pi * (dates.day_of_year.to_numpy() - 80) / 365.25)   # 1年周期の波
is_holiday = (
    ((dates.month == 1) & (dates.day <= 3))                     # 年始
    | ((dates.month == 8) & (dates.day >= 13) & (dates.day <= 16))   # お盆
    | ((dates.month == 12) & (dates.day >= 29))                 # 年末
).astype(int)
noise = rng.normal(0, 4, len(dates))                            # 揺れ（標準偏差 4）

sales = pd.DataFrame(
    {"sales": long_trend + weekday_wave + year_wave + 12 * is_holiday + noise, "holiday": is_holiday},
    index=dates,
)
print(sales.shape)
print(sales.head(3).round(1))
print(sales["sales"].describe().round(1))
```

1096 日分のデータです。売り上げは、平均が約 `134`、最小が約 `89`、最大が約 `178` です（単位は、たとえば千円と考えてください）。

日付の扱いを、ここでまとめておきます。`pd.date_range("2022-01-01", periods=1096, freq="D")` は、2022年1月1日から1日ずつ（`freq="D"` は「日ごと」）1096 個の日付を並べたものです。これを表の行の名前（インデックス）にしたので、表の1行が1日です。日付の並びからは、`.day_of_week`（曜日の番号、月曜が `0`）、`.month`（月）、`.day`（日）、`.day_of_year`（1月1日から数えて何日目か）を取り出せます。`.date()` は、1つの日付を「年-月-日」だけの形で表示するために使います。

## 時系列の見方：折れ線、移動平均、曜日ごとの平均

まず折れ線グラフにします。日ごとの値は揺れが大きいので、**移動平均**も重ねます。移動平均は、「その日を含む、直近の何日かの平均」を、1日ずつずらして出したものです。pandas では `rolling(window=28).mean()` と書きます（`window` が、平均する日数です）。ここでは28日で出します。

```python
sales["moving_avg_28"] = sales["sales"].rolling(window=28).mean()   # 直近28日の平均（最初の27日は日数が足りず NaN）

plt.figure(figsize=(9, 3.5))
plt.plot(sales.index, sales["sales"], lw=0.6, color="gray", label="日ごとの売り上げ")
plt.plot(sales.index, sales["moving_avg_28"], lw=2, label="28日の移動平均")
plt.ylabel("売り上げ"); plt.legend()
plt.show()
```

日ごとの値は上下に細かく揺れて、傾向が見えにくいのですが、移動平均にすると、**ゆっくりした伸びと、1年の波**（夏に高く、冬に低い）が見えます。最初の27日は、平均する日数が足りないので `NaN`（欠けた値）です。

次に、曜日ごとの平均を見ます。`groupby` は、同じ値ごとにまとめて計算する関数です（教材1 第1部 第11回「pandas」で少し見ました）。

```python
weekday_names = ["月", "火", "水", "木", "金", "土", "日"]
weekday_mean = sales["sales"].groupby(sales.index.day_of_week).mean()
weekday_mean.index = weekday_names
print(weekday_mean.round(1))

plt.figure(figsize=(5, 3))
plt.bar(weekday_mean.index, weekday_mean.values)
plt.ylim(100, 160); plt.ylabel("売り上げの平均")
plt.show()
```

月・火が約 `128`、土が約 `147`、日が約 `143` と、**曜日で、約 `20` 違います**。この「1週間のくり返し」は、予測の大きな手がかりになります（この平均には、伸びや休日の効果も少し混ざっています）。

### やってみよう

移動平均の `window=28` を `window=7` と `window=90` に変えて、グラフの様子がどう変わるか見てみましょう。日数が小さいほど、元の揺れが残り、大きいほどなめらかになります。

## 比べる基準：素朴な予測

機械学習のモデルで予測する前に、**とても単純な予測**を用意します。モデルの点数が良いか悪いかは、これと比べないと判断できません。次の2つを使います。

- 前日の値を、そのまま明日の予測にする（**前日と同じ**）
- 先週の同じ曜日の値を、そのまま予測にする（**先週の同じ曜日**）

`shift(1)` は、値を1行ぶん下へずらします。「昨日の値」を、今日の行に持ってくる操作です。`shift(7)` なら、7日前の値が今日の行に来ます。

```python
table = sales[["sales", "holiday"]].copy()
table["lag1"] = table["sales"].shift(1)    # 1日前の値
table["lag7"] = table["sales"].shift(7)    # 7日前（先週の同じ曜日）の値
print(table.head(9).round(1))
```

最初の1日（`lag1`）と最初の7日（`lag7`）は、さかのぼる先が無いので `NaN` です。以降、`NaN` のある行を取り除いて使います。

誤差は、第4回「回帰」で見た MAE（予測と本当の値の差の大きさの平均。小さいほど良い）で測ります。確かめる期間は、データの**最後の180日**（2024年7月〜12月）にします。それより前を、モデルの練習用にします（分け方は、後の節で詳しく見ます）。

```python
valid_rows = table.dropna(subset=["lag1", "lag7"])        # lag7 が NaN でない行（先頭の7日を除く）
test_days = 180
train_part = valid_rows.iloc[:-test_days]
test_part = valid_rows.iloc[-test_days:]
print("練習用", train_part.index[0].date(), "〜", train_part.index[-1].date(), len(train_part), "日")
print("確かめ用", test_part.index[0].date(), "〜", test_part.index[-1].date(), len(test_part), "日")

mae_lag1 = mean_absolute_error(test_part["sales"], test_part["lag1"])
mae_lag7 = mean_absolute_error(test_part["sales"], test_part["lag7"])
print("前日と同じ           MAE", round(mae_lag1, 2))
print("先週の同じ曜日と同じ MAE", round(mae_lag7, 2))
```

MAE は、前日と同じが `7.79`、先週の同じ曜日と同じが `5.19` です。曜日の波が大きいので、**前日より、先週の同じ曜日のほうが、ずっと近い**ことが分かります。この `5.19` が、これからの基準です。機械学習のモデルは、まず、これに勝てるかを見ます。

なお、この疑似データの揺れは標準偏差 `4` で、その日だけの揺れは、どんなモデルでも当てられません。揺れだけでも MAE は約 `3.2` 残ります（正規分布の MAE は、標準偏差の約 `0.8` 倍です）。ですから、`3.2` あたりが、この疑似データで出せる一番良い値の目安です。

### やってみよう

`lag7` の代わりに、`shift(14)` で14日前の値を作り、MAE を出してみましょう。7日前と比べて、良くなるでしょうか、悪くなるでしょうか。

## 特徴量を作る：遅れ、移動平均、カレンダー

機械学習のモデルには、**予測する日より前に分かっている情報**を、特徴量として渡します。ここで作るのは、次の3種類です。

- **遅れ（ラグ）**：1日前の値（`lag1`）、7日前の値（`lag7`）。先ほど作ったものです
- **移動平均**：直近7日の平均。**予測する日の前日までで**作ります
- **カレンダーの特徴量**：曜日と月。休日の印（`holiday`）も、前もって分かるので使えます

移動平均には、落とし穴があります。`rolling(7).mean()` は、「その日を含む」直近7日の平均です。その日の売り上げを予測したいのに、その日の値が平均に入っていたら、**答えを特徴量に混ぜた**ことになります。そこで、**先に `shift(1)` で1日ずらしてから、`rolling` します**。こうすると、その日の行の移動平均は、前日までの7日の平均になります。

曜日は、`0`〜`6` の数のままだと、線形回帰では「水曜（`2`）は火曜（`1`）の2倍」のように、数の大きさに意味があるものとして扱われ、曜日の効き方を、月曜から日曜へ一直線に増える（または減る）形でしか表せません。そこで、第14回「データの前処理」のワンホットと同じ考え方で、曜日ごとに `0` か `1` の列を作ります（`pd.get_dummies` が、その列を作る pandas の関数です）。

```python
table["ma7"] = table["sales"].shift(1).rolling(window=7).mean()    # 前日までの7日の平均（先に shift、あとで rolling）
table["month"] = table.index.month                                 # 月（1〜12）
weekday_columns = pd.get_dummies(table.index.day_of_week, prefix="weekday").astype(int)   # 曜日ごとの 0/1 の列
weekday_columns.index = table.index

features_all = pd.concat([table[["lag1", "lag7", "ma7", "holiday", "month"]], weekday_columns], axis=1)
features_all["target"] = table["sales"]
features_all = features_all.dropna()
print(features_all.shape)
print(features_all.head(3).round(1))
```

`ma7` が作れるのは、`lag7` と同じ、8日目からです。

ここで、確かめておきます。`ma7` の最初の行は、本当に、その前日までの7日の平均になっているでしょうか。`pd.Timedelta(days=7)` は「7日間」という長さで、日付から引くと7日前の日付になります。`loc[始めの日: 終わりの日]` は、行の名前が日付の表で、その期間の行を取り出します（終わりの日も含みます）。

```python
first_day = features_all.index[0]
print(first_day.date())
previous_week = sales["sales"].loc[first_day - pd.Timedelta(days=7): first_day - pd.Timedelta(days=1)]
print(previous_week.index[0].date(), "〜", previous_week.index[-1].date())
print(round(previous_week.mean(), 3), round(features_all.loc[first_day, "ma7"], 3))     # 直接の平均と、ma7 の値
```

2つが同じ値になれば、未来の値は混ざっていません（`shift` を忘れると、その日の値が入ってしまいます）。

### やってみよう

`rolling(window=7)` の `7` を `3` に変えて、`ma7` の最初の行の値が、どう変わるか見てみましょう。見終わったら、`7` に戻して、そのセルを実行し直しておきます（このあとの数値は、`7` のときのものです）。

## 分け方：時間で前後に切る

第17回「交差検証とパラメータの調整」で見たとおり、時系列を**ランダムに分ける**と、確かめ用の日より未来の日が、練習用に混ざります。時系列では、**ある日を境に、前を練習用、後ろを確かめ用**にします。先ほど、最後の180日を確かめ用にしたのは、これです。

1回の切り方では、確かめた期間による運に左右されるので、**切る位置を何か所か変えて、くり返し確かめる**方法が `TimeSeriesSplit` です。練習用が、**いつも確かめ用より前**で、少しずつ長くなっていきます。図で確かめます。

```python
n_rows = len(features_all)
time_split = TimeSeriesSplit(n_splits=5, test_size=90)      # 90日ずつ確かめる。5回

split_table = np.zeros((5, n_rows))
for fold_number, (train_index, valid_index) in enumerate(time_split.split(features_all)):
    split_table[fold_number, train_index] = 1       # 1 が練習用
    split_table[fold_number, valid_index] = 2       # 2 が確かめ用
    print(f"{fold_number + 1}回目  練習用 {len(train_index)} 日  確かめ用 {len(valid_index)} 日"
          f"（{features_all.index[valid_index[0]].date()} 〜 {features_all.index[valid_index[-1]].date()}）")

plt.figure(figsize=(9, 2.6))
plt.imshow(split_table, cmap="Blues", aspect="auto", interpolation="nearest", vmin=0, vmax=2.5)
plt.yticks(range(5), [f"{i}回目" for i in range(1, 6)])
plt.xlabel("日（左が過去。薄い青が練習用、濃い青が確かめ用、白は使わない）")
plt.show()
```

確かめ用の90日が、右へずれていき、練習用は、いつもその左側です。

### やってみよう

`TimeSeriesSplit(n_splits=5, test_size=90)` を `n_splits=3, test_size=180` に変えて、図と表示がどうなるか見てみましょう（図の行数は `np.zeros((5, n_rows))` の `5` と、`yticks` も合わせて `3` に変えます）。

## 線形回帰と勾配ブースティングで予測する

ここまでの特徴量で、線形回帰と、勾配ブースティングで、予測します。勾配ブースティングには、`GradientBoostingRegressor` を使います。第16回「勾配ブースティング」で使った `HistGradientBoostingRegressor` と同じ考え方の、scikit-learn の別の道具で、木の数は、`max_iter` ではなく `n_estimators` で決めます。最後の180日を確かめ用にして、素朴な予測と並べます。

```python
feature_names = [name for name in features_all.columns if name != "target"]
train_features = features_all.iloc[:-test_days][feature_names]
train_target = features_all.iloc[:-test_days]["target"]
test_features = features_all.iloc[-test_days:][feature_names]
test_target = features_all.iloc[-test_days:]["target"]

linear_model = LinearRegression().fit(train_features, train_target)
boosting_model = GradientBoostingRegressor(n_estimators=100, max_depth=2, random_state=0)
boosting_model.fit(train_features, train_target)

linear_pred = linear_model.predict(test_features)
boosting_pred = boosting_model.predict(test_features)

results = {
    "前日と同じ": test_features["lag1"],
    "先週の同じ曜日": test_features["lag7"],
    "線形回帰": linear_pred,
    "勾配ブースティング": boosting_pred,
}
for name, pred in results.items():
    print(f"{name} MAE {mean_absolute_error(test_target, pred):.2f}")
```

MAE は、前日と同じが `7.79`、先週の同じ曜日が `5.19`、線形回帰が `3.46`、勾配ブースティングが `4.29` です。**どちらのモデルも、素朴な予測より良く**、線形回帰が最も良くなりました。揺れだけで残る約 `3.2` に、線形回帰は近いところまで来ています。

勾配ブースティングのほうが線形回帰より悪いのは、意外かもしれません。この疑似データは、曜日・休日・水準を足し算して作ったので、足し算で表す線形回帰に向いていると考えられます。いつも複雑なモデルが勝つわけではありません（負けた理由は、この回では詰めませんが、後の節で候補を1つ見ます）。

最後の60日分を、グラフで見ます。

```python
last_days = 60
plt.figure(figsize=(9, 3.5))
plt.plot(test_target.index[-last_days:], test_target.values[-last_days:], "o-", color="gray", ms=3, lw=1, label="本当の売り上げ")
plt.plot(test_target.index[-last_days:], test_features["lag7"].values[-last_days:], lw=1, ls="--", label="先週の同じ曜日")
plt.plot(test_target.index[-last_days:], linear_pred[-last_days:], lw=1.5, label="線形回帰")
plt.ylim(130, 190)                 # 上を空けて、凡例が線に重ならないようにする
plt.xticks(rotation=30)            # 日付の文字が重ならないように、斜めにする
plt.ylabel("売り上げ"); plt.legend(ncol=3)
plt.show()
```

先週の同じ曜日（破線）は、先週の揺れまでそのまま写すので、本当の値から、ずれやすくなります。線形回帰は、曜日の波と最近の水準を使って、ならした値を出します。

### 切り方を変えて、何度か確かめる

1回の切り方の点数は、確かめた期間によって変わります。`TimeSeriesSplit` の5回で、3つの方法を比べます。比較のために、**ランダムに分けたとき**（`KFold(shuffle=True)`）の勾配ブースティングも出します。

```python
all_features = features_all[feature_names]
all_target = features_all["target"]

rows = []
for train_index, valid_index in TimeSeriesSplit(n_splits=5, test_size=90).split(all_features):
    fold_train, fold_valid = all_features.iloc[train_index], all_features.iloc[valid_index]
    fold_train_target, fold_valid_target = all_target.iloc[train_index], all_target.iloc[valid_index]
    fold_linear = LinearRegression().fit(fold_train, fold_train_target)
    fold_boosting = GradientBoostingRegressor(n_estimators=100, max_depth=2, random_state=0).fit(fold_train, fold_train_target)
    rows.append({
        "先週の同じ曜日": mean_absolute_error(fold_valid_target, fold_valid["lag7"]),
        "線形回帰": mean_absolute_error(fold_valid_target, fold_linear.predict(fold_valid)),
        "勾配ブースティング": mean_absolute_error(fold_valid_target, fold_boosting.predict(fold_valid)),
    })
time_split_table = pd.DataFrame(rows, index=[f"{i}回目" for i in range(1, 6)])
print(time_split_table.round(2))
print("平均")
print(time_split_table.mean().round(2))

# 比較：ランダムに分けたときの、勾配ブースティング
random_scores = []
for train_index, valid_index in KFold(n_splits=5, shuffle=True, random_state=0).split(all_features):
    random_model = GradientBoostingRegressor(n_estimators=100, max_depth=2, random_state=0)
    random_model.fit(all_features.iloc[train_index], all_target.iloc[train_index])
    random_scores.append(mean_absolute_error(all_target.iloc[valid_index], random_model.predict(all_features.iloc[valid_index])))
print("ランダムに分けた勾配ブースティング 5回の平均 MAE", round(float(np.mean(random_scores)), 2))
```

`TimeSeriesSplit` の5回の平均は、先週の同じ曜日が `4.72`、線形回帰が `3.42`、勾配ブースティングが `4.56` です。どの回でも、線形回帰が、素朴な予測より良くなっています。勾配ブースティングは、回によって `4.05`〜`5.45` と、揺れが大きく、2回目（`5.01`）と3回目（`5.45`）は、先週の同じ曜日（`4.55` と `3.76`）に勝てていません。**1回の切り方だけでは、この揺れが見えません**。

一方、ランダムに分けた勾配ブースティングの平均 MAE は `4.03` で、時間で切ったときの `4.56` より、小さく（良く）出ています（確かめる日が違うので、きっちりした比較ではありません）。ランダムに分けると、確かめ用の日の**前後の日が、練習用に入ります**。前後の日は、似た水準を持っているので、実際に予測するときより易しい問題になり、点数が良く出やすくなります。実際の予測は、「練習用より後の日」を当てるので、**時間で切った点数のほうが、本番に近い**と考えます。

## 実例：最後の1週間を、表で見る

使い道に近い形で、見てみます。お店が、毎晩、「あした」の売り上げを予測して、仕入れの量を決める場面です。最後の7日の、本当の売り上げ・先週の同じ曜日・線形回帰の予測を、表にします。

```python
last_week = pd.DataFrame({
    "曜日": [weekday_names[d] for d in test_target.index[-7:].day_of_week],
    "休日": test_features["holiday"].iloc[-7:],
    "本当の売り上げ": test_target.iloc[-7:],
    "先週の同じ曜日": test_features["lag7"].iloc[-7:],
    "線形回帰の予測": linear_pred[-7:],
}).round(1)
last_week["線形回帰の誤差"] = (last_week["線形回帰の予測"] - last_week["本当の売り上げ"]).round(1)
print(last_week)
```

12月25日から31日の7日間です。最後の3日（29〜31日）は年末の休日（`休日` が `1`）で、先週の同じ曜日では、休日の上乗せが当てられず、`13`〜`23` ほど低く出ています（29日は、`164.8` に対して本当は `177.5`）。線形回帰は、休日の印を使うので、近い値を出しています。ただし、7日のうち6日は予測が本当の値より低く（誤差がマイナス。28日だけ `+0.1`）、30日は `-10.4` ずれました。揺れは当てられないので、**1日ごとの予測は、これくらいずれる**ものとして使います。誤差が同じ向きに続くときは、水準の変化など、別の原因を疑います。

## 何日も先を予測するときの難しさ

ここまでは、「前日までの値が分かっていて、あしたを予測する」（1日先）でした。仕入れや人の手配では、「**7日先**」や「**14日先**」を予測したいことがあります。1日先と7日先では、何が変わるでしょうか。

7日先の日を予測するとき、**手元にある一番新しい値は、7日前のもの**です。1日先のときの `lag1`（昨日の値）は、その時点では分かりません。特徴量は、「予測する日から、先の日数ぶん以上さかのぼった値」に限られます。そこで、特徴量の作り方を、先の日数（`horizon`）を変えられる関数にまとめます。

- `last_known`：手元にある一番新しい値（`horizon` 日前の値）
- `same_weekday`：同じ曜日の値。`horizon` 日以上前で、7の倍数の日数だけ前（`horizon` が 1〜7 なら 7日前、8〜14 なら 14日前）
- `ma7`：手元にある一番新しい値までの、7日の移動平均

曜日・月・休日の印は、先の日でも前もって分かるので、そのまま使えます。

```python
def make_table(horizon):
    # horizon 日先を予測するための特徴量の表と、正解（その日の売り上げ）を作る
    weekday_lag = 7 * math.ceil(horizon / 7)              # horizon 以上で、一番小さい7の倍数
    out = pd.DataFrame(index=sales.index)
    out["last_known"] = sales["sales"].shift(horizon)
    out["same_weekday"] = sales["sales"].shift(weekday_lag)
    out["ma7"] = sales["sales"].shift(horizon).rolling(window=7).mean()
    out["holiday"] = sales["holiday"]
    out["month"] = sales.index.month
    for day_index in range(7):
        out[f"weekday_{day_index}"] = (sales.index.day_of_week == day_index).astype(int)
    out = out.iloc[35:]                                   # どの horizon でも、同じ日から始める
    out = out.dropna()
    return out, sales["sales"].loc[out.index]

horizon_rows = []
for horizon in [1, 3, 7]:
    horizon_features, horizon_target = make_table(horizon)
    h_train, h_test = horizon_features.iloc[:-test_days], horizon_features.iloc[-test_days:]
    h_train_target, h_test_target = horizon_target.iloc[:-test_days], horizon_target.iloc[-test_days:]
    h_linear = LinearRegression().fit(h_train, h_train_target)
    h_boosting = GradientBoostingRegressor(n_estimators=100, max_depth=2, random_state=0).fit(h_train, h_train_target)
    horizon_rows.append({
        "何日先": horizon,
        "最後の値と同じ": mean_absolute_error(h_test_target, h_test["last_known"]),
        "同じ曜日の値": mean_absolute_error(h_test_target, h_test["same_weekday"]),
        "線形回帰": mean_absolute_error(h_test_target, h_linear.predict(h_test)),
        "勾配ブースティング": mean_absolute_error(h_test_target, h_boosting.predict(h_test)),
    })
print(pd.DataFrame(horizon_rows).set_index("何日先").round(2))
```

線形回帰の MAE は、1日先で `3.47`、7日先で `3.72` と、少し悪くなります（1日先が、前の節の `3.46` とわずかに違うのは、`make_table` で最初の35日を除いたので、練習用の日数が少し減ったためです）。素朴な「最後の値と同じ」は、3日先で `12.46` と大きく外れ、7日先では `5.19` になります。これは、7日先の「最後の値」が、たまたま「同じ曜日の値」と同じものになるためです（1日先の `7.79` より良くなっても、意味のある改善ではありません）。この疑似データは、曜日・休日・年の波が規則的で、揺れが日ごとに独立なので、先が遠くなっても、モデルはそう悪くなりません。**現実のデータでは、直近の水準が先の値を決める部分が大きいことが多く、先が遠いほど、誤差は大きくなりやすい**です。

さらに先を予測するやり方は、大きく2つあります。

- 1日先を予測するモデルを1つだけ作り、**予測した値を、次の日の入力（`lag1` など）に使って、1日ずつ先へ進める**。モデルが1つで済みますが、予測の誤差が、次の入力に混ざるので、**日が進むほど誤差がたまっていきやすくなります**
- 先の日数ごとに、別のモデルを作る（今の `make_table(horizon)` のやり方）。誤差は、そのようにはたまりませんが、日数ぶんのモデルが要ります

どちらがよいかは、データと目的で変わります。この回では、後者の形を使いました。

### やってみよう

`for horizon in [1, 3, 7]:` を `[1, 2, 4, 7]` に変えて、線形回帰の MAE が、先が遠くなるにつれてどう変わるか見てみましょう。

## 注意：未来の情報の漏れ（リーク）

時系列では、**予測する時点では分からない情報を、特徴量に混ぜてしまう**間違いが、起きやすくなります。これを**リーク**（漏れ）といいます。点数は良く出ますが、実際には使えません。例を3つ見ます。

**例1：その日の終わりにならないと分からない値を使う。** たとえば、その日の来店客数は、閉店後にしか分かりません。「あしたの売り上げを予測するために、あしたの来店客数を使う」のは、答えをのぞいているのと同じです。疑似データで、来店客数（売り上げの約半分に、小さな揺れを足したもの）を特徴量に足してみます。

```python
customer_rng = np.random.default_rng(1)
customers = 0.5 * sales["sales"].loc[features_all.index] + customer_rng.normal(0, 1, len(features_all))   # その日の来店客数

leak_features = features_all[feature_names].copy()
leak_features["customers_today"] = customers
leak_train, leak_test = leak_features.iloc[:-test_days], leak_features.iloc[-test_days:]
leak_linear = LinearRegression().fit(leak_train, train_target)
print("来店客数を使った線形回帰 MAE", round(mean_absolute_error(test_target, leak_linear.predict(leak_test)), 2))
print("使わない線形回帰         MAE", round(mean_absolute_error(test_target, linear_pred), 2))
```

MAE が `3.46` から `1.5` まで下がります。「すごく良くなった」ように見えますが、あしたの来店客数は、予測の時点では分かりません。**点数が急に良くなったときは、特徴量の中身を疑います**。

**例2：全体の平均で、標準化する。** 第14回「データの前処理」で、標準化の平均やばらつきは、**練習用だけで求める**と学びました。時系列では、確かめ用は「これから起きる未来」です。全体の平均には、その未来の値が入っています。

```python
print("全期間の平均          ", round(sales["sales"].mean(), 1))
print("練習用の期間だけの平均", round(sales["sales"].loc[:train_part.index[-1]].mean(), 1))
```

全期間の平均は約 `134.4`、練習用の期間だけの平均は約 `130.1` で、違います。この差が、まさに未来の情報です（伸びのあるデータなので、確かめ用の期間の値が高く、全体の平均を押し上げています）。標準化や欠けた値の補完は、練習用の期間だけで求めます（`Pipeline` に入れて、`fit` するのは練習用だけにします）。

**例3：移動平均を、`shift` せずに作る。** 前の節で見たとおり、`rolling(7).mean()` を `shift(1)` なしで使うと、その日の値が平均に入ります。さらに、`rolling(7, center=True)` のように、**日の前後で平均を取る書き方**は、先の日の値を平均に入れます。眺めるのには便利ですが、特徴量には使えません。

## 注意：長い伸びは、木のモデルが外へ伸ばせない

勾配ブースティング（木のモデル）には、もう1つ弱点があります。木は、「練習用のこの範囲なら、この値」と答えを区切って覚えるので、**練習用の範囲の外へ、値を伸ばせません**。練習用の期間より後にも伸び続ける傾向（**トレンド**）があるデータでは、予測が、練習用の最後の水準で、**横ばい**になります。

確かめるために、売り上げが、毎日 `0.1` ずつ増え続ける、単純な疑似データを作ります。日の番号だけを特徴量にして、最初の300日で練習し、次の100日を予測します。

```python
trend_rng = np.random.default_rng(2)
trend_day = np.arange(400).reshape(-1, 1)                       # 日の番号（特徴量は1列だけ）
trend_value = 100 + 0.1 * trend_day.ravel() + trend_rng.normal(0, 2, 400)

trend_linear = LinearRegression().fit(trend_day[:300], trend_value[:300])
trend_boosting = GradientBoostingRegressor(n_estimators=100, max_depth=2, random_state=0).fit(trend_day[:300], trend_value[:300])

plt.figure(figsize=(8, 3.5))
plt.plot(trend_day.ravel(), trend_value, lw=0.8, color="gray", label="本当の値")
plt.plot(trend_day[300:].ravel(), trend_linear.predict(trend_day[300:]), lw=2, label="線形回帰")
plt.plot(trend_day[300:].ravel(), trend_boosting.predict(trend_day[300:]), lw=2, label="勾配ブースティング")
plt.axvline(300, color="black", ls=":"); plt.xlabel("日の番号（点線より右が予測）"); plt.legend()
plt.show()

print("確かめ用の MAE 線形回帰", round(mean_absolute_error(trend_value[300:], trend_linear.predict(trend_day[300:])), 2))
print("確かめ用の MAE 勾配ブースティング", round(mean_absolute_error(trend_value[300:], trend_boosting.predict(trend_day[300:])), 2))
print("勾配ブースティングの予測の最大値", round(trend_boosting.predict(trend_day[300:]).max(), 1),
      "（練習用の期間の本当の最大値", round(trend_value[:300].max(), 1), "）")
```

線形回帰は、直線を延ばすので、伸びについていきます（MAE は `1.69`）。勾配ブースティングは、300日目以降、**ほぼ一定の値**になります（MAE は `4.78`）。予測の最大値は `130.6` で、練習用の期間の本当の最大値（`134.4`）にも届きません。練習用の期間の終わりごろの水準（約 `130`）で、止まっています。

ですから、伸びのあるデータで木のモデルを使うときは、次のような工夫があります（ここでは名前だけ）。

- 伸びは線形回帰などで表し、残りを木のモデルに任せる
- 値そのものではなく、**変化量**（たとえば、先週の同じ曜日との差）を予測する

なお、先ほどの売り上げの例で、勾配ブースティングが線形回帰に負けた理由は、この回では詰めていません。長い伸びが木のモデルの苦手なことは、原因の候補の1つですが、特徴量の選び方や、木の設定でも変わります。

## 注意：急な変化には弱い

ここまでのモデルは、**過去にあったパターンが、これからも続く**ことを前提にしています。新しい出来事（近くに競合店ができた、天災、制度の変更など）で水準が急に変わると、そのあとしばらくは、外れます。

確かめるために、確かめ用の最後の60日に、競合店ができて、売り上げが `25` 下がる、という変化を足します（練習用の期間は変えません）。

```python
shocked_sales = sales["sales"].copy()
shocked_sales.iloc[-60:] -= 25                                  # 最後の60日だけ、売り上げが 25 下がる

shock_target = shocked_sales.loc[test_target.index]
shock_features = test_features.copy()
shock_features["lag1"] = shocked_sales.shift(1).loc[test_target.index]
shock_features["lag7"] = shocked_sales.shift(7).loc[test_target.index]
shock_features["ma7"] = shocked_sales.shift(1).rolling(window=7).mean().loc[test_target.index]
shock_pred = linear_model.predict(shock_features)               # 変化の前に練習したモデルで予測する

error_by_day = pd.Series(shock_pred - shock_target.values, index=shock_target.index)
print("変化の前の120日 MAE", round(error_by_day.iloc[:120].abs().mean(), 2))
print("変化の最初の7日 MAE", round(error_by_day.iloc[120:127].abs().mean(), 2))
print("変化の2週目以降 MAE", round(error_by_day.iloc[127:].abs().mean(), 2))

plt.figure(figsize=(9, 3.2))
plt.plot(shock_target.index[-90:], shock_target.values[-90:], color="gray", lw=1, label="本当の売り上げ")
plt.plot(shock_target.index[-90:], shock_pred[-90:], lw=1.5, label="線形回帰（変化の前に練習したもの）")
plt.axvline(shock_target.index[120], color="black", ls=":")
plt.ylabel("売り上げ"); plt.legend()
plt.show()
```

変化の前の120日の MAE は `3.22` ですが、変化の最初の7日は `13.17` と、大きく外れます。点線のあとの数日、予測は、昔の水準に引かれたままです。2週目以降は `3.87` と、また小さくなります。これは、前日の値、7日前の値、7日の平均を特徴量にしていて、**最近の値が下がれば、予測も下がる**からです（直近の値が、新しい水準を教えてくれます）。ただし、ここでは、変化が「水準が下がるだけ」の、いちばん易しい形です。変化のあとに、曜日の波や休日の効き方まで変わるような出来事は、モデルが学習していない新しい状況なので、練習し直しが要ります。

実際には、**出来事が起きたら、モデルの練習をやり直す**、そして、**予測が外れ続けていないか、誤差を日ごとに見続ける**ことが大切です。

## ほかの道具：名前だけ

時系列には、専用の方法もあります。たとえば、`statsmodels` というライブラリの **ARIMA** は、時系列のための古くからある方法の1つです。この回では、ふつうの回帰モデルに、遅れや移動平均を特徴量として渡す方法を使いました。専用の方法の中身は、この回では扱いません。必要になったときに、AI に聞きながら調べてください。

## 例題

### 問1（コードを少し変える）

先週の同じ曜日（`lag7`）のほかに、「14日前の値」と「7日前と14日前の平均」の素朴な予測も作って、確かめ用（`test_part`）で MAE を比べてください。どれが一番良いでしょうか。

```python
# 例：本文の7日前の素朴な予測を、shift で作り直して MAE を出す
example_lag7 = sales["sales"].shift(7)
print(round(mean_absolute_error(test_part["sales"], example_lag7.loc[test_part.index]), 2))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。pandas で、売り上げの列を7日ずらした列と14日ずらした列を作り、その2つの平均の列も作って、本当の値との MAE を比べたいです。答えは言わずに、ヒントを1つだけください。」

### 問2（コードを少し変える）

本文の `TimeSeriesSplit(n_splits=5, test_size=90)` で、線形回帰の MAE を5回出す例を、`n_splits=3, test_size=180` に変えてください。各回の線形回帰の MAE と、先週の同じ曜日の MAE を表示して、どの回でも線形回帰が勝つかを確かめます。

```python
# 例：本文の5回の分け方で、線形回帰の MAE を出す
example_scores = []
for train_index, valid_index in TimeSeriesSplit(n_splits=5, test_size=90).split(all_features):
    example_model = LinearRegression().fit(all_features.iloc[train_index], all_target.iloc[train_index])
    example_scores.append(mean_absolute_error(all_target.iloc[valid_index], example_model.predict(all_features.iloc[valid_index])))
print(np.round(example_scores, 2))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。TimeSeriesSplit の n_splits と test_size を変えて、各回の MAE を表示したいです。答えは言わずに、ヒントを1つだけください。」

### 問3（自分で書く）

本文の線形回帰（`train_features`、`test_features`）で、特徴量を**1つのグループずつ外して**、確かめ用（最後の180日）の MAE がどれだけ悪くなるかを調べてください。グループは、`lag1`、`lag7`、`ma7`、`holiday`、`month`、曜日（`weekday_` で始まる7列）の6つです。外して一番悪くなるのは、どれでしょうか。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。DataFrame の列のうち、特定の名前の列を除いて LinearRegression を学習し、確かめ用の MAE を出す作業を、除く列を変えて繰り返したいです。答えは言わずに、ヒントを1つだけください。」

### 問4（自分で書く）

本文の `make_table(horizon)` を使って、`horizon` が `14` と `28` のときの、線形回帰の MAE（最後の180日）と、`same_weekday`（同じ曜日の値）の素朴な予測の MAE を出してください。`horizon` が `14` のとき、`same_weekday` は何日前の値になっているでしょうか。また、先が遠いほど、誤差は大きくなっているでしょうか。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「機械学習の初心者です。先の日数を引数にして特徴量の表を作る関数があり、その関数で、先の日数を変えて、線形回帰の MAE を比べたいです。答えは言わずに、ヒントを1つだけください。」

## この回のポイント

- 時系列は、行の順番に意味がある。まず折れ線・移動平均・曜日ごとの平均で眺め、素朴な予測（前日と同じ、先週の同じ曜日と同じ）を基準にする。モデルは、まずこれに勝てるかを見る
- 特徴量は、遅れ（`shift`）、移動平均（**`shift` してから `rolling`**）、曜日や月などのカレンダー。分けるときは時間で前後に切り（ランダムに分けない）、`TimeSeriesSplit` で何度か確かめる。何日も先を予測するときは、使える特徴量が減り、誤差が大きくなりやすい
- 予測する時点で分からない値を混ぜる（リーク）と、点数だけが良くなる。木のモデルは、練習用の範囲の外へ伸びを延ばせない。新しい出来事のあとは外れるので、練習し直しと、誤差を見続けることが要る

## 解答

### 問1の解答

```python
lag14 = sales["sales"].shift(14).loc[test_part.index]
lag7_14_mean = ((sales["sales"].shift(7) + sales["sales"].shift(14)) / 2).loc[test_part.index]
print("7日前              ", round(mean_absolute_error(test_part["sales"], test_part["lag7"]), 2))
print("14日前             ", round(mean_absolute_error(test_part["sales"], lag14), 2))
print("7日前と14日前の平均", round(mean_absolute_error(test_part["sales"], lag7_14_mean), 2))
```

出力は、`5.19`、`5.36`、`4.62` です。7日前と14日前の**平均**が、一番良くなりました。1日ぶんの値は揺れを含みますが、2日ぶんを平均すると、揺れが打ち消し合って、小さくなるからです。14日前だけは、7日前より、少し悪くなります（遠い分、水準が古くなります）。ただし、平均を使った素朴な予測（`4.62`）も、線形回帰（`3.46`）には及びません。

### 問2の解答

```python
rows = []
for train_index, valid_index in TimeSeriesSplit(n_splits=3, test_size=180).split(all_features):
    fold_model = LinearRegression().fit(all_features.iloc[train_index], all_target.iloc[train_index])
    rows.append({
        "線形回帰": mean_absolute_error(all_target.iloc[valid_index], fold_model.predict(all_features.iloc[valid_index])),
        "先週の同じ曜日": mean_absolute_error(all_target.iloc[valid_index], all_features.iloc[valid_index]["lag7"]),
    })
print(pd.DataFrame(rows, index=["1回目", "2回目", "3回目"]).round(2))
```

出力は、線形回帰が `3.65`、`3.38`、`3.46`、先週の同じ曜日が `5.22`、`4.16`、`5.19` で、3回とも線形回帰が勝ちます。5回のとき（`3.77`、`3.61`、`2.81`、`3.32`、`3.61`）と比べると、確かめる期間が長くなるので、1回ごとの値は、期間の中身の違いが平均されて、あまり揺れません。

### 問3の解答

```python
groups = {
    "lag1": ["lag1"], "lag7": ["lag7"], "ma7": ["ma7"], "holiday": ["holiday"], "month": ["month"],
    "曜日": [name for name in feature_names if name.startswith("weekday_")],   # startswith は「その文字で始まるか」
}
print("全部使う", round(mean_absolute_error(test_target, linear_pred), 2))
for group_name, removed in groups.items():
    kept = [name for name in feature_names if name not in removed]
    model_without = LinearRegression().fit(train_features[kept], train_target)
    print(f"{group_name} を外す", round(mean_absolute_error(test_target, model_without.predict(test_features[kept])), 2))
```

出力は、全部使うと `3.46`、`lag1` を外すと `3.48`、`lag7` を外すと `3.47`、`ma7` を外すと `4.03`、`holiday` を外すと `3.71`、`month` を外すと `3.46`、曜日を外すと `4.26` です。**一番悪くなるのは、曜日を外したとき**です。次が `ma7` で、休日の印も、`0.25` ほど悪くなります。`lag1`、`lag7`、`month` は、外してもほとんど変わりません。`ma7` が、直近の水準を教えているので、`lag1` と `lag7` は、重なっている情報が多いからです（この結果は、この疑似データの作り方を反映しています）。

### 問4の解答

```python
for horizon in [14, 28]:
    far_features, far_target = make_table(horizon)
    far_train, far_test = far_features.iloc[:-test_days], far_features.iloc[-test_days:]
    far_train_target, far_test_target = far_target.iloc[:-test_days], far_target.iloc[-test_days:]
    far_linear = LinearRegression().fit(far_train, far_train_target)
    print(horizon, "日先  線形回帰", round(mean_absolute_error(far_test_target, far_linear.predict(far_test)), 2),
          " 同じ曜日の値", round(mean_absolute_error(far_test_target, far_test["same_weekday"]), 2))
```

出力は、14日先で線形回帰が `3.78`、同じ曜日の値が `5.36`、28日先で `3.79` と `5.44` です。`horizon` が `14` のとき、`same_weekday` は `14` 日前（`7 * ceil(14 / 7)`）の値で、「2週間前の同じ曜日」です。7日前は、予測する時点ではまだ分からないので、使えません。誤差は、1日先の `3.47`、7日先の `3.72` から、`3.78`、`3.79` と、少しずつ大きくなりますが、この疑似データでは、あまり変わりません（規則的なデータだからです）。

予測した需要から、仕入れの量を決める話は、教材9 第9回「需要を予測して在庫を決める」で扱います。

次の回：第20回「おすすめの仕組み」
