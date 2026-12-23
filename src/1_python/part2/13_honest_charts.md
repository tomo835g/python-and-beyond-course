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

# 教材1「Python」第2部 第13回　伝わるグラフ、だますグラフ

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/1_python/part2/13_honest_charts.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 同じデータなのに、見せ方しだいで印象が変わってしまう代表的な「だましのパターン」（縦軸の切り方、2 つの縦軸、期間の切り取り、円グラフ、面積、分母の抜け、色づかいなど）を見分けられる
- 同じデータを、正直に伝わる形に描き直せる（`fig, ax = plt.subplots(1, 2)` で、悪い例と良い例を並べて確かめる）
- 「グラフを見るときに確かめること」のチェックリストを使い、AI にグラフを批評してもらうときの聞き方も分かる

## 先に済ませておく回

- 第1部 第10回「NumPy」（乱数、配列）
- 第1部 第11回「pandas」（表、列の取り出し）
- 第1部 第12回「グラフ」（`plt.plot`、`plt.bar`、`plt.scatter`、`plt.subplots` の初歩）

第2部は、興味のある回だけを読む作りです。この回も、上の回が分かれば、単独で読めます。第2部 第12回「グラフをもっと」で扱った、`fig, ax = plt.subplots(…)` の書き方（図 `fig` と、グラフ 1 枚ぶんの軸 `ax` を、自分の変数で持つ書き方）は、この回でも使いますが、必要なところで、その都度説明します。

この回の会社や店、数字は、すべて架空のものです。**グラフを「だます」ために使うのではなく、だまされない・だまさないために**、悪い例を並べて見ます。

## 準備：ライブラリ

第1部 第12回「グラフ」と同じく、日本語を表示するための `matplotlib-fontja` を入れます（`-q` は、表示を少なくする指定です）。Colab の接続が切れたあとは、このセルから、もう一度実行します。

```python
!pip install -q matplotlib-fontja
```

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja
```

この回では、悪い例を左、良い例を右に並べて描く場面が、何度も出てきます。`fig, (left, right) = plt.subplots(1, 2)` と書くと、1 行 2 列の図ができ、左のグラフが `left`、右のグラフが `right` という変数に入ります（`layout="constrained"` は、グラフどうしが重ならないよう、間隔を自動で整える指定です）。`left.` や `right.` で始まる命令は、それぞれの側にだけ効きます。

## 縦軸を途中から始めた棒グラフ

架空の書店「ひまわり書店」の 3 店舗の、ある月の売上（万円）です。

```python
shops = ["駅前店", "東店", "西店"]
sales = [102, 105, 108]

fig, (left, right) = plt.subplots(1, 2, figsize=(9, 3.5), layout="constrained")

left.bar(shops, sales)
left.set_ylim(100, 110)           # 縦軸を 100 から始める
left.set_title("よくない例：縦軸が 100 から")

right.bar(shops, sales)
right.set_ylim(0, 120)            # 縦軸を 0 から始める
right.set_title("よい例：縦軸が 0 から")

for ax in (left, right):
    ax.set_ylabel("売上（万円）")
plt.show()
```

左を見ると、西店の棒は、駅前店の棒の 4 倍の長さがあります（100 から上の部分が、2 と 8 なので）。右では、3 店舗はほとんど同じ高さです。実際の差は、`108 / 102` で、約 6% です。

**棒グラフは、棒の長さ（面積）が、値の大きさを表します。** だから、縦軸は **0 から始める**のが、基本です。0 から始めないと、棒の長さの比が、値の比と一致しなくなり、見る人は、差を実際より大きく感じます。`ax.set_ylim(下, 上)` は、縦軸の範囲を決める命令です。

### 折れ線グラフなら、0 から始めなくてよいことも多い

折れ線グラフ（や散布図）は、**位置**で値を読むグラフです。長さを読むのではないので、0 から始める決まりはありません。むしろ、0 から始めると、動きが見えなくなることがあります。

```python
months = np.arange(1, 13)
temp = np.array([5.1, 5.8, 9.5, 14.6, 19.2, 22.8, 26.7, 28.1, 24.0, 18.2, 12.1, 7.0])   # 架空の都市の月ごとの平均気温（℃）

fig, (left, right) = plt.subplots(1, 2, figsize=(9, 3.5), layout="constrained")

left.plot(months, temp, marker="o")
left.set_ylim(0, 100)
left.set_title("縦軸を 0〜100 にすると")

right.plot(months, temp, marker="o")
right.set_title("データの範囲に合わせると")

for ax in (left, right):
    ax.set_xlabel("月")
    ax.set_ylabel("平均気温（℃）")
plt.show()
```

左は、縦軸を広く取りすぎて、図の上の 7 割ほどが空き、季節の変化が、小さく、なだらかに見えます。右のように、データの範囲に合わせてよいのです。ただし、**縦軸の範囲を読む人が分かるようにする**（目盛りの数字を、はっきり出す）ことと、**差を大きく見せたいから範囲を切る、ということをしない**ことが、条件です。

まとめると、こうなります。

| グラフ | 0 から始める？ | 理由 |
|---|---|---|
| 棒グラフ | 始める | 棒の長さで、値を読むから |
| 折れ線・散布図 | 必ずではない | 位置と動きで、値を読むから。ただし範囲は、はっきり示す |

### やってみよう

上の棒グラフで、`left.set_ylim(100, 110)` を `left.set_ylim(95, 110)` に変えて、見え方が変わることを確かめましょう。

## 2 つの縦軸：関係がないのに、関係があるように見える

第2部 第12回「グラフをもっと」で見た `ax.twinx()` は、横軸は同じで、縦軸だけが別の「双子の軸」を作る命令です。2 つの量を 1 枚に重ねられますが、**2 本の縦軸の範囲を、自分で好きに決められる**ので、見かけを操作できてしまいます。

架空のデータで見てみます。ある町の、5 年間（60 か月）の「アプリ『ひまわりリーダー』の利用者数」と、「カラスの目撃数」です。どちらも、まったく別の理由で、少しずつ増えているだけです。

```python
rng = np.random.default_rng(1)
t = np.arange(60)

app_users = 1000 + 25 * t + rng.normal(0, 60, size=t.size)     # 毎月ほぼ一定のペースで増える
crows = 200 + 3 * t + rng.normal(0, 15, size=t.size)           # こちらも、別の理由でゆっくり増える

print("相関係数：", round(np.corrcoef(app_users, crows)[0, 1], 3))
```

`np.corrcoef` は、2 つのデータが、**そろって増えたり減ったりする度合い**（相関係数）を求めます。-1 から 1 までの値で、1 に近いほど、「一方が大きいとき、もう一方も大きい」という関係が強いことを表します。上の結果は 0.965（丸める前は 0.9645… なので、小数第 2 位までなら 0.96）で、とても強い相関です。しかし、アプリの利用者数が、カラスを呼んでいるわけではありません（この点は、このあとの「相関と因果」の節で、もう一度触れます）。

```python
fig, (left, right) = plt.subplots(1, 2, figsize=(10, 3.8), layout="constrained")

# 左：縦軸を 2 本にして、2 本の線がぴったり重なるように範囲を決める
left.plot(t, app_users, color="tab:blue")
left.set_ylabel("アプリの利用者数（人）", color="tab:blue")
left.set_ylim(900, 2600)
left2 = left.twinx()
left2.plot(t, crows, color="tab:red")
left2.set_ylabel("カラスの目撃数（羽）", color="tab:red")
left2.set_ylim(180, 420)
left.set_title("よくない例：縦軸 2 本で重ねる")

# 右：縦軸 2 本のまま、両方とも 0 から始める
right.plot(t, app_users, color="tab:blue", label="アプリの利用者数（人）")
right.set_ylabel("アプリの利用者数（人）")
right.set_ylim(0, 3000)
right2 = right.twinx()
right2.plot(t, crows, color="tab:red", label="カラスの目撃数（羽）")
right2.set_ylabel("カラスの目撃数（羽）")
right2.set_ylim(0, 600)
right.set_title("両方を 0 から始めると")

for ax in (left, right):
    ax.set_xlabel("月")
plt.show()
```

左は、2 本の線を、重なって見えるように、範囲を調整しています。実際は、2 本の線の動きが似ているのは、「どちらも、時間とともに増えているだけ」だからです。時間に沿って増えるデータどうしは、関係がなくても、相関係数が高く出やすいのです。

右は、縦軸 2 本のまま、両方を 0 から始めたものです。2 本の線は、始まりの近くでは重なっていますが、だんだん離れて、利用者数の線が上になります。それでも、2 本とも右上がりで、似た動きに見えます。つまり、**縦軸 2 本の重ね描きは、「関係がありそう」という印象を、簡単に作れてしまう**ので、どうしても必要なとき以外は、避けます。普通は、**上下に 2 枚のグラフを並べる**（`plt.subplots(2, 1, sharex=True)`）ほうが、安全です（`sharex=True` は、上下のグラフで横軸の範囲をそろえる指定です）。

## 期間の切り取り：都合のいい期間だけを見せる

架空の会社「みどり商事」の株価を、1 年（250 日）の疑似データで作ります。そのあとで、**どの 40 日間を切り出すか**で、印象が変わることを見ます。

```python
rng = np.random.default_rng(3)
days = np.arange(250)
price = 100 + 8 * np.sin(days / 25) + 0.05 * days + rng.normal(0, 1.2, size=days.size)

# 40 日間の変化が、一番大きい上がり方・下がり方になる開始日を探す
best_up_start = 0
best_down_start = 0
for start in range(0, 250 - 40):
    change = price[start + 39] - price[start]
    if change > price[best_up_start + 39] - price[best_up_start]:
        best_up_start = start
    if change < price[best_down_start + 39] - price[best_down_start]:
        best_down_start = start

print("一番上がる 40 日間の開始日：", best_up_start)
print("一番下がる 40 日間の開始日：", best_down_start)
```

`for start in range(0, 210)` で、開始日を 1 日ずつずらしながら、40 日間の最初の日と最後の日の差を比べています（開始日を 1 日目と数えると、`price[start + 39]` は、40 日目の値です）。

```python
fig, axes = plt.subplots(1, 3, figsize=(11, 3.2), layout="constrained")

up_slice = slice(best_up_start, best_up_start + 40)
down_slice = slice(best_down_start, best_down_start + 40)

axes[0].plot(days[up_slice], price[up_slice])
axes[0].set_title("切り取り A：上がり続けている？")
axes[1].plot(days[down_slice], price[down_slice])
axes[1].set_title("切り取り B：下がり続けている？")
axes[2].plot(days, price)
axes[2].set_title("全体：250 日間")

for ax in axes:
    ax.set_xlabel("日")
    ax.set_ylabel("株価（円）")
plt.show()
```

`slice(a, b)` は、「a 番目から b 番目の手前まで」を表す部品で、`days[up_slice]` は、`days[a:b]` と同じです。

A だけを見せられると「急に伸びている会社」、B だけを見せられると「危ない会社」に見えます。全体を見ると、上がったり下がったりを、くり返しながら、ゆるやかに上がっているだけです。**期間を選ぶのは、描く人の自由なので**、グラフを見るときは、次を確かめます。

- 期間は、なぜ、その範囲なのか（もっと前や後ろは、どうなっているのか）
- 始まりや終わりの日が、たまたま山や谷になっていないか

自分でグラフを描くときは、期間を決めた理由を、説明できるようにします（「直近 1 年」「年度の初めから」など、グラフを見る人にも分かる区切り方にします）。

## 円グラフ・面積・立体：長さで比べられる形に

人は、**長さ**（棒の長さ、点の位置）の比べ方は得意ですが、**角度や面積**の比べ方は、苦手です。

### 円グラフと棒グラフ

架空の飲料会社「あおぞら飲料」の、8 つの商品の売上の割合（%）です。

```python
products = ["緑茶", "麦茶", "コーヒー", "紅茶", "炭酸", "オレンジ", "水", "スポーツ"]
share = [17, 15, 14, 13, 12, 11, 10, 8]       # 合計は 100

order = np.argsort(share)[::-1]               # 大きい順の並び（番号）
sorted_products = [products[i] for i in order]
sorted_share = [share[i] for i in order]
```

`np.argsort` は、小さい順に並べたときの「元の番号」を返します。`[::-1]` で、並びを逆にして、大きい順にしています。`[… for i in order]` は、`order` の番号ごとに、その商品名（値）を取り出して、リストに並べる書き方です（`for` で `append` するのと、同じ結果になります）。

```python
fig, (left, right) = plt.subplots(1, 2, figsize=(10, 4), layout="constrained")

left.pie(share, labels=products, startangle=90)
left.set_title("よくない例：円グラフ（8 つ）")

right.barh(sorted_products, sorted_share)
right.invert_yaxis()                          # 大きいものが上に来るようにする
right.set_xlabel("売上の割合（%）")
right.bar_label(right.containers[0], fmt="%d%%")   # 棒の端に、数字を書く
right.set_title("よい例：大きい順の横棒グラフ")
plt.show()
```

円グラフでは、「緑茶」と「麦茶」と「コーヒー」のどれが一番大きいか、ぱっと分かりません。横棒グラフなら、一目で順番が分かります。`barh` は、横向きの棒グラフ、`invert_yaxis()` は、上下を逆さにする命令（そのままだと、最初のデータが一番下に描かれるため）、`bar_label` は、棒の端に数字を書く命令です。`right.containers[0]` は、その軸に描いた 1 組目の棒のまとまり、`fmt="%d%%"` は、数字の書き方の指定で、`%d` が整数、`%%` が「%」の文字を表します。円グラフが向いているのは、主に、**「全体のうち、ほぼ半分」「ほぼ 4 分の 1」のように、2〜3 個の大きな割合だけを見せたいとき**です。

### 3D は避ける

棒や円を「立体」にすると、奥行きや角度のせいで、手前のものが大きく見え、値が読み取れなくなります。立体にしても、情報は増えないので、使いません。

### 大きさを表すとき：半径ではなく面積

円の大きさで値を表すとき（バブルチャート）、**円の面積が値に比例する**ようにします。人は、円の大きさを、半径よりも面積に近い形で感じるからです（実際には、面積の差も、少し小さめに感じがちです）。`ax.scatter` の `s=` は、点の**面積**を指定します（単位は「ポイントの 2 乗」）。そのため、「半径を値に比例させよう」として、`s` に値の 2 乗を渡すと、面積が値の 2 乗に比例して、差がとても大きく見えます。

架空の 3 社の売上（億円）が、10、20、40 の場合です。

```python
companies = ["A 社", "B 社", "C 社"]
values = np.array([10, 20, 40])

fig, (left, right) = plt.subplots(1, 2, figsize=(9, 3.2), layout="constrained")

left.scatter([1, 2, 3], [1, 1, 1], s=values ** 2 * 1.2, color="tab:orange")        # 半径に比例（面積は 2 乗）
left.set_title("よくない例：半径が値に比例")
right.scatter([1, 2, 3], [1, 1, 1], s=values * 30, color="tab:blue")              # 面積に比例
right.set_title("よい例：面積が値に比例")

for ax in (left, right):
    ax.set_xlim(0.4, 3.6)
    ax.set_ylim(0.5, 1.5)
    ax.set_xticks([1, 2, 3], labels=companies)
    ax.set_yticks([])
plt.show()
```

C 社は A 社の 4 倍です。右は、円の面積が 4 倍で、そう見えます。左は、面積が 16 倍になっていて、C 社が、とても大きく見えます。そもそも、円の面積の比べ方は難しいので、**数字を円のそばに書く**か、棒グラフにするほうが、安全です。

## 区間の幅がそろっていないグラフ・累計のグラフ

### 区間の幅が違うヒストグラム

年齢を、「20〜24 歳」「25〜29 歳」「30〜39 歳」「40〜59 歳」のように、**幅がばらばらの区間**に分けて、人数を数えたとします。区間の人数を、そのまま同じ幅の棒で並べると、幅の広い区間が、多く見えます。

```python
edges = np.array([20, 25, 30, 40, 60])           # 区間の境目
counts = np.array([30, 30, 70, 85])              # 各区間の人数（架空のアンケート回答者）
labels = ["20〜24", "25〜29", "30〜39", "40〜59"]
widths = np.diff(edges)                          # 各区間の幅（歳）
print("区間の幅：", widths)
print("1 歳あたりの人数：", counts / widths)

fig, (left, right) = plt.subplots(1, 2, figsize=(9, 3.5), layout="constrained")

left.bar(labels, counts)
left.set_ylabel("人数")
left.set_title("よくない例：幅の違いを無視")

right.bar(edges[:-1], counts / widths, width=widths, align="edge", edgecolor="white")   # 棒の境目に白い線を入れる
right.set_xlabel("年齢")
right.set_ylabel("1 歳あたりの人数")
right.set_title("よい例：棒の面積が人数")
plt.show()
```

`np.diff` は、隣どうしの差を求めます（ここでは、区間の幅になります）。`right.bar` では、`edges[:-1]`（最後を除いた境目）が各区間の左端で、`align="edge"` で、棒の左端をそこに合わせ、`width=widths` で、棒の幅を区間の幅にしています。左では、40〜59 歳が一番多く見えます。しかし、その区間は 20 歳ぶんもあります。1 歳あたりで見ると、一番多いのは 30〜39 歳です（右）。ヒストグラムでは、**棒の面積が人数を表す**ように、幅が違うときは、幅で割った高さにします（第2部 第12回「グラフをもっと」の `density=True` と、同じ考え方です）。いちばん簡単なのは、区間の幅を、そろえることです。

### 累計のグラフは、ほぼ必ず右上がりになる

足し合わせていく**累計**のグラフは、値が 0 以上なら、下がることがなく、右上がり（か水平）になります。「ずっと増えている」ように見せるのは、とても簡単です。

```python
months = np.arange(1, 13)
complaints = np.array([40, 38, 35, 33, 30, 28, 24, 22, 20, 18, 15, 12])   # 架空の店のクレーム件数（毎月減っている）

fig, (left, right) = plt.subplots(1, 2, figsize=(9, 3.5), layout="constrained")

left.plot(months, np.cumsum(complaints), marker="o")
left.set_title("よくない例：累計だけ見せる")
left.set_ylabel("クレーム件数の累計（件）")

right.bar(months, complaints)
right.set_title("よい例：月ごとの件数")
right.set_ylabel("クレーム件数（件／月）")

for ax in (left, right):
    ax.set_xlabel("月")
plt.show()
```

`np.cumsum` は、先頭から順に足していった値（累計）を作ります。左は、「クレームが増え続けている」ように見えますが、月ごとの件数は、1 年間、ずっと減っています（右）。左の線の傾きが、だんだんゆるやかになっているのが、減っているしるしですが、ぱっと見では気づきにくいです。累計が見せたいのなら、月ごとのグラフも、**一緒に**見せます。

## 分母の抜け：件数と、割合（率）

「件数」だけを比べると、人口や店の数が多いところが、いつも一番になります。**分母（その件数が出てくる、もとの大きさ）で割った割合**（率）で比べるのが、基本です。

架空の 3 つの町で、1 年間に起きた「自転車の盗難」の件数です。

```python
towns = pd.DataFrame({
    "町": ["北町", "中央町", "南町"],
    "件数": [120, 60, 20],
    "人口": [200000, 30000, 4000],
})
towns["1万人あたり"] = towns["件数"] / towns["人口"] * 10000
print(towns)

fig, (left, right) = plt.subplots(1, 2, figsize=(9, 3.5), layout="constrained")

left.bar(towns["町"], towns["件数"])
left.set_ylabel("盗難の件数（件）")
left.set_title("件数で比べると")

right.bar(towns["町"], towns["1万人あたり"])
right.set_ylabel("人口 1 万人あたりの件数（件）")
right.set_title("率で比べると")
plt.show()
```

件数では、北町が一番多く、南町は少ないです。人口 1 万人あたりで見ると、順番は逆になり、南町が一番高いです。どちらが「正しい」というより、**何を知りたいか**によります（「どの町に、警察の人手が要るか」なら件数、「どの町が、危ない（起きやすい）か」なら率）。ただ、**割合で比べるべき話を、件数で見せられている**ことは、よくあります。グラフを見たら、「分母は何か」を、確かめます。また、南町のように分母が小さいと、件数が少し変わるだけで、率が大きく動くことにも、気をつけます。

## 対数目盛り：差と比

縦軸を**対数目盛り**にする（第2部 第12回「グラフをもっと」で見た `ax.set_yscale("log")`）と、「10 倍ごとに、同じ間隔」の目盛りになります。そのため、**足し算の差ではなく、掛け算の比（何倍か）**が、グラフの上の距離になります。

架空の 2 つのアプリで、どちらも、1 年間で、利用者が「ちょうど 100 人」増えました。A は 100 人から 200 人に、B は 10000 人から 10100 人にです。

```python
months = np.arange(0, 13)
app_a = 100 + 100 * months / 12
app_b = 10000 + 100 * months / 12

fig, (left, right) = plt.subplots(1, 2, figsize=(9, 3.5), layout="constrained")

for ax in (left, right):
    ax.plot(months, app_a, label="アプリ A")
    ax.plot(months, app_b, label="アプリ B")
    ax.set_xlabel("月")
    ax.set_ylabel("利用者数（人）")
    ax.legend()

left.set_title("普通の目盛り")
right.set_yscale("log")
right.set_title("縦軸が対数目盛り")
plt.show()
```

左では、A はほぼ水平な線で、「増えていない」ように見えますが、実際は **2 倍**になっています。右の対数目盛りでは、A の線が、はっきり上がり、B はほとんど水平です。**どちらが誤り、ということはなく、問いが違います。** 「何人増えたか」は普通の目盛り、「何倍になったか（成長率）」は対数目盛りが向きます。対数目盛りには、次の注意があります。

- 読む人が、対数目盛りに慣れていないことが多い。**「縦軸は対数目盛り」と、必ず書き添える**
- 棒グラフを対数目盛りにすると、「棒の長さ＝値」でなくなる（0 は対数目盛りに載らない）ので、避ける

## 色づかい

### 虹色（rainbow）は避ける

量の大小を色で表すとき（ヒートマップなど）、赤・黄・緑・青の「虹色」（`jet`）は、避けます。明るさの変わり方が不均一で、実際にはなだらかな変化なのに、境目があるように見えたり、色覚の違いがある人には、読み取りにくかったりします。**明るさが、一定の割合で変わるカラーマップ**（`viridis` など。`viridis` は matplotlib の初期設定です）を使います。

```python
x = np.linspace(-3, 3, 200)
xx, yy = np.meshgrid(x, x)
z = np.exp(-(xx ** 2 + yy ** 2) / 4)       # 真ん中が高い、なだらかな山の形

fig, (left, right) = plt.subplots(1, 2, figsize=(9, 3.8), layout="constrained")

image_left = left.imshow(z, cmap="jet", extent=(-3, 3, -3, 3))
left.set_title("よくない例：jet（虹色）")
fig.colorbar(image_left, ax=left)

image_right = right.imshow(z, cmap="viridis", extent=(-3, 3, -3, 3))
right.set_title("よい例：viridis")
fig.colorbar(image_right, ax=right)
plt.show()
```

`np.meshgrid` は、格子状の点の座標を作り、`ax.imshow` は、その値を、色の濃淡で描く命令です。この山は、なだらかに変化しているのですが、`jet` では、輪のような境目が見えます。`viridis` では、中心に向かって、一様に明るくなっていきます。

### 色の数は少なく、色覚の違いに気をつける

- 日本人男性の約 20 人に 1 人、日本人女性の約 500 人に 1 人は、赤と緑が見分けにくい色覚（色覚の多様性の 1 つ）だと言われています。**赤と緑だけで、区別を付けない**ようにします
- 色で区別するのは、5 色くらいまで。それ以上は、見分けにくくなります
- 色の違いに加えて、**線の種類（実線・破線）や、点の形**でも、区別が付くようにする
- 強調したい 1 本だけ色を付けて、ほかは**灰色**にすると、「見てほしいところ」が、はっきりします

色覚の違いがあっても、見分けやすい色の組み合わせとして、よく使われるものに、「Okabe-Ito（オカベ・イトウ）のパレット」があります。色の 16 進数の書き方（`#E69F00` など）で、matplotlib に渡せます。

```python
okabe_ito = ["#E69F00", "#56B4E9", "#009E73", "#0072B2", "#D55E00"]    # オレンジ、空色、青みの緑、青、朱色
steps = np.arange(5)

fig, (left, right) = plt.subplots(1, 2, figsize=(9, 3.5), layout="constrained")

for i, name in enumerate(["製品 1", "製品 2", "製品 3"]):
    left.plot(steps, np.array([3, 4, 5, 6, 7]) + i * 0.8, color=["red", "green", "orange"][i], label=name)
left.set_title("よくない例：赤と緑で区別")
left.legend()

for i, name in enumerate(["製品 1", "製品 2", "製品 3"]):
    right.plot(steps, np.array([3, 4, 5, 6, 7]) + i * 0.8, color=okabe_ito[[3, 0, 4][i]],
               linestyle=["-", "--", ":"][i], label=name)
right.set_title("よい例：色と線の種類を変える")
right.legend()
plt.show()
```

`enumerate` は、「番号と値」を 1 組ずつ取り出す書き方です（第1部 第7回「繰り返し」）。`["-", "--", ":"][i]` は、リストの `i` 番目を取り出しているので、製品ごとに、実線、破線、点線になります。`okabe_ito[[3, 0, 4][i]]` も同じ仕組みで、パレットの 3 番、0 番、4 番の色（青、オレンジ、朱色）を、順に使います。右は、色が見分けにくくても、線の種類で区別できます。

## 飾りを減らして、情報を足す

### 飾りは減らす

3D、背景の模様、影、必要のない太い枠や目盛り線は、「**グラフの飾り**」（チャートジャンク）です。情報を増やさないで、読む人の注意を奪います。反対に、次のものは、**足します**。

- 題（何についてのグラフか。できれば、「何が言えるのか」）
- 軸のラベルと**単位**（人、万円、% など）
- データの**出典**と、**調べた期間・人数**
- 注意書き（「縦軸は対数目盛り」「一部の値を除く」など）

### 並べ方を考え、凡例（はんれい）をなくす

カテゴリ（種類）を並べるときは、**意味のある順**にします。名前の五十音順やデータが入った順では、比べにくくなります。大きい順（小さい順）に並べると、一番多いものや、順位が、すぐ分かります。

また、折れ線が何本もあるとき、「凡例」（どの線が何かを、グラフの隅に書いた表）があると、目を線と凡例の間で、行ったり来たりさせることになります。**線の端に、直接名前を書く**（直接ラベル）ほうが、読みやすくなります。

```python
rng = np.random.default_rng(5)
quarters = np.arange(1, 9)
names = ["コーヒー", "紅茶", "緑茶", "麦茶"]
growth = {"コーヒー": 3.0, "紅茶": 1.5, "緑茶": 0.5, "麦茶": -0.3}
sales_by_product = {}
for name in names:
    sales_by_product[name] = 100 + growth[name] * quarters + rng.normal(0, 1.0, size=quarters.size)

fig, (left, right) = plt.subplots(1, 2, figsize=(10, 3.8), layout="constrained")

for name in names:
    left.plot(quarters, sales_by_product[name], label=name)
left.legend()
left.set_title("よくない例：凡例を見に行く")

for name in names:
    right.plot(quarters, sales_by_product[name], color="lightgray")
right.plot(quarters, sales_by_product["コーヒー"], color="tab:blue")      # 強調したい 1 本だけ色を付ける
for name in names:
    right.text(quarters[-1] + 0.1, sales_by_product[name][-1], name, va="center")   # 線の端に名前を書く
right.set_xlim(1, 9.2)                                                    # 名前を書く余白を作る
right.set_title("よい例：直接ラベルと強調")

for ax in (left, right):
    ax.set_xlabel("四半期（架空）")
    ax.set_ylabel("売上指数")
plt.show()
```

`ax.text(x, y, "文字")` は、グラフの座標に文字を置く命令で、`va="center"` は、文字の縦の中心を、`y` に合わせる指定です。ここでは、「コーヒー」が一番伸びていることを、色で強調しました。強調する線を決めるのは、描く人なので、**何を伝えたいのか**を決めてから、描きます。

## 相関と因果

先ほど、アプリの利用者数とカラスの目撃数は、相関係数が 0.96 くらいありました。しかし、アプリがカラスを呼んでいるわけでも、カラスがアプリを使わせているわけでもありません。**グラフで 2 つの量が、似た動きをしていることから、「一方が原因で、もう一方が結果」とは言えません。** 2 つとは別の理由（ここでは、どちらも時間とともに増えていること）で、似た動きになることが、よくあります。因果についての、ちゃんとした考え方は、教材6「因果推論」の、第2回「相関と因果の違い」で扱います（教材6 の第1回は、「この教材での AI の使い方」です）。

## グラフを見るときに確かめること

描くときも、見るときも、次の順で確かめます。

1. **題と軸のラベル、単位**はあるか。何のデータか分かるか
2. **出典、期間、人数**（n）は書いてあるか。データは、どこから来たか
3. **棒グラフの縦軸は、0 から**か。折れ線の縦軸の範囲は、分かるか
4. **縦軸が 2 本**ある場合、範囲の取り方で、印象が操作されていないか
5. **期間**は、なぜ、その範囲か。前後は、どうなっているか
6. **分母**は何か。件数ではなく、率で比べるべきではないか
7. **対数目盛り**ではないか。そうなら、書いてあるか
8. **円・面積・立体**で、比べにくくなっていないか。長さで比べる形に、直せないか
9. **区間の幅**は、そろっているか。**累計**だけを見せられていないか
10. **色**は、意味があるか（赤と緑だけの区別、虹色、色が多すぎ）
11. **並べ方**は、意味のある順か。凡例を見に行かなくて、読めるか
12. 結論は、**グラフから言えること**か。「相関」を、「原因」と言っていないか

### AI にグラフを批評してもらう

AI（Gemini、ChatGPT、Claude など）に、グラフの画像（`fig.savefig("名前.png")` で保存したもの）を渡して、聞く方法があります。そのとき、「いい感じにして」ではなく、**確かめる観点を伝える**と、役に立つ答えが返ってきます。

```text
添付した画像は、〇〇のデータの棒グラフです。次の観点で、読み手が誤解しそうな点を、
箇条書きで指摘してください。
- 縦軸の範囲、軸のラベルと単位、題、出典
- 色づかい（色覚の違いがある人にも読めるか）
- 並べ方、凡例
直す案も 1 つずつ書いてください。コードは、まだ書かなくて構いません。
```

ただし、AI も、画像の数字を、読み間違えることがあります。**指摘された点は、自分の目と、元のデータで、確かめてください**。また、AI に渡す前に、画像に、個人が特定できる情報が、写っていないかを、確かめます。

## 実例：アンケートのグラフを、描き直す

架空の「あおぞらカフェ」が、お客さん 120 人に、6 つのメニューの満足度を、5 段階（1：不満〜5：満足）で聞きました。ここでは、「4 または 5 と答えた人の割合（%）」を、メニューごとに比べます。

```python
rng = np.random.default_rng(7)
menu = ["ブレンド", "カフェラテ", "紅茶", "ケーキ", "サンドイッチ", "季節のパフェ"]
prob_high = [0.78, 0.71, 0.55, 0.66, 0.50, 0.62]      # 「4 か 5」と答える確率（疑似データを作るための設定）

n = 120
satisfied_pct = []
for p in prob_high:
    answers = rng.choice([1, 2, 3, 4, 5], size=n, p=[0.05, 0.05, 1 - 0.1 - p, p * 0.5, p * 0.5])
    satisfied_pct.append((answers >= 4).sum() / n * 100)

survey = pd.DataFrame({"メニュー": menu, "満足の割合": np.round(satisfied_pct, 1)})
print(survey)
```

`rng.choice([1, 2, 3, 4, 5], size=n, p=[…])` は、1〜5 の中から、決めた確率で、n 回、選ぶ命令です。`(answers >= 4).sum()` は、4 以上の回答の数です。

まず、悪い例です。この 1 枚に、これまでの「だましパターン」を、まとめて詰め込みました。

```python
fig, ax = plt.subplots(figsize=(7, 4))

colors = ["red", "green", "blue", "orange", "purple", "cyan"]
bars = ax.bar(survey["メニュー"], survey["満足の割合"], color=colors, label=survey["メニュー"])
ax.set_ylim(40, 90)
ax.legend(bars, survey["メニュー"], loc="upper right")
ax.set_title("グラフ")
plt.show()
```

問題点を、チェックリストで確かめます。縦軸が 40 から始まっていて、差が大きく見えます。軸のラベルと単位がありません。題は「グラフ」だけで、何の調査か分かりません。メニューが、データの順で、並べ替えてありません。色が 6 色もあって、意味がなく、赤と緑も入っています。凡例を見に行かないと、どの棒が何か分かりません。出典も、人数も、ありません。

次は、描き直した例です。大きい順に並べ替え（`sort_values`）、横棒にして、棒の端に数字を書き、色は 1 色にします。

```python
survey_sorted = survey.sort_values("満足の割合", ascending=False)     # 大きい順に並べ替える

fig, ax = plt.subplots(figsize=(7, 4), layout="constrained")

ax.barh(survey_sorted["メニュー"], survey_sorted["満足の割合"], color="tab:blue")
ax.invert_yaxis()                                  # 大きいものが上に来るように
ax.bar_label(ax.containers[0], fmt="%.0f%%", padding=3)
ax.set_xlim(0, 100)                                # 割合は 0〜100%
ax.set_xlabel("「満足」「やや満足」と答えた人の割合（%）")
ax.set_title("ブレンドの満足度が最も高い", loc="left")
fig.text(0.01, -0.02, "出典：あおぞらカフェのアンケート（架空のデータ）、回答者 120 人", fontsize=8, ha="left")
ax.spines[["top", "right"]].set_visible(False)     # 枠の上と右の線を消す
plt.show()
```

`ax.spines` は、グラフを囲む枠の線のことで、`set_visible(False)` で、上と右の線を消しています。直したところは、次のとおりです。

- 横軸は 0〜100%、棒は 1 色で、大きい順
- 棒の端に数字が書いてあるので、目盛りを読まなくても、値が分かる
- 題で、「何が言えるか」を書き、単位と出典、人数も書いた
- 凡例は、いらなくなった

ただし、「ブレンドが最も高い」と言えるのは、**この 120 人の中での話**です。2 位の「ケーキ」（約 74%）とは、差が 3 ポイントほどしかありません。人数が 120 人と限られている以上、「ほんの少しの差で、順位を断言しない」ことも、正直に伝えるうえで大切です。

## 例題

### 問1

次のコードは、4 つの工場の、1 日あたりの生産量（個）の棒グラフです。縦軸が 480 から始まっていて、差が大きく見えます。縦軸を 0 から始めて、軸のラベル（単位は「個」）を付けてください。

```python
factories = ["第 1 工場", "第 2 工場", "第 3 工場", "第 4 工場"]
output = [500, 512, 508, 520]

fig, ax = plt.subplots(figsize=(5, 3.5))
ax.bar(factories, output)
ax.set_ylim(480, 530)
plt.show()
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「matplotlib の棒グラフで、縦軸を 0 から始めるには、どの命令を使いますか。なぜ棒グラフは 0 から始めるのが基本なのかも、一言で教えてください。答えのコードは書かないでください。」

### 問2

架空の 3 つの店の、1 か月のクレーム件数と、来店客数が次の表のとおりです。1000 人あたりのクレーム件数を求めて、件数のグラフ（左）と、率のグラフ（右）を並べて描いてください。どちらの店が、率では一番高いでしょうか。

```python
stores = pd.DataFrame({
    "店": ["大型店", "中型店", "小型店"],
    "クレーム件数": [90, 36, 24],
    "来店客数": [60000, 12000, 4000],
})
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「pandas の表で、ある列を別の列で割って、新しい列を作るにはどう書きますか。1000 人あたりの割合にする計算の考え方も、ヒントだけ教えてください。答えのコードは書かないでください。」

### 問3

次のコードは、7 種類のデータを、円グラフにしたものです。比べにくいので、大きい順の横棒グラフに描き直してください。棒の端に数字を書き、題、横軸のラベル（単位は「%」）、出典（「架空のデータ」でよい）も付けてください。

```python
hobbies = ["読書", "映画", "料理", "散歩", "ゲーム", "音楽", "旅行"]
ratio = [18, 16, 15, 14, 13, 12, 12]

fig, ax = plt.subplots(figsize=(5, 5))
ax.pie(ratio, labels=hobbies)
plt.show()
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「matplotlib で、値の大きい順に並べた横棒グラフを描いて、棒の端に数字を表示するには、どの命令を組み合わせればよいですか。ヒントだけ教えてください。答えのコードは書かないでください。」

## この回のポイント

- 同じデータでも、**縦軸の切り方（棒は 0 から）、期間の切り取り、2 つの縦軸、円や面積、累計、件数と率、対数目盛り、色**で、印象はいくらでも変えられる。だから、グラフを見るときは、チェックリストで確かめ、描くときは、読む人がだまされない形を選ぶ
- 比べるときは、長さや位置で読める形（棒グラフ、折れ線）を使い、大きい順に並べ、凡例の代わりに直接ラベルを使い、題・単位・出典・人数を書く。色は少なく、赤と緑だけで区別しない
- グラフの動きが似ていても、原因と結果とは限らない（教材6 第2回「相関と因果の違い」）。AI に批評してもらうときは、確かめる観点を伝え、指摘は自分でも確かめる

## 解答

### 問1の解答

```python
fig, ax = plt.subplots(figsize=(5, 3.5))
ax.bar(factories, output)
ax.set_ylim(0, 600)
ax.set_ylabel("1 日あたりの生産量（個）")
plt.show()
```

`ax.set_ylim(0, 600)` で、縦軸が 0 から始まります。4 つの工場の差は、実際は、最大でも約 4% で、ほとんど同じ高さに見えます。

### 問2の解答

```python
stores["1000人あたり"] = stores["クレーム件数"] / stores["来店客数"] * 1000
print(stores)

fig, (left, right) = plt.subplots(1, 2, figsize=(8, 3.5), layout="constrained")

left.bar(stores["店"], stores["クレーム件数"])
left.set_ylabel("クレーム件数（件）")
left.set_title("件数")

right.bar(stores["店"], stores["1000人あたり"])
right.set_ylabel("来店客 1000 人あたりの件数（件）")
right.set_title("率")
plt.show()
```

率は、大型店が 1.5、中型店が 3.0、小型店が 6.0 で、小型店が一番高くなります。件数では、大型店が一番多いのに、順番は逆になります。

### 問3の解答

```python
order = np.argsort(ratio)[::-1]
sorted_hobbies = [hobbies[i] for i in order]
sorted_ratio = [ratio[i] for i in order]

fig, ax = plt.subplots(figsize=(6, 4), layout="constrained")
ax.barh(sorted_hobbies, sorted_ratio, color="tab:blue")
ax.invert_yaxis()
ax.bar_label(ax.containers[0], fmt="%d%%", padding=3)
ax.set_xlabel("趣味の割合（%）")
ax.set_title("趣味は読書が最も多い")
fig.text(0.01, -0.02, "出典：架空のデータ", fontsize=8, ha="left")
plt.show()
```

`np.argsort` で、大きい順の番号を作り、それで、名前と値を並べ替えています（`pandas` の `sort_values` を使っても、同じです）。`invert_yaxis` で、一番大きい「読書」が、上に来ます。

次の回：第14回「pandas をもっと（欠けた値・表をつなぐ・ピボット）」
