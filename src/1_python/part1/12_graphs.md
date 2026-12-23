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

# 教材1「Python」第1部 第12回　グラフ

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/1_python/part1/12_graphs.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- matplotlib で、折れ線グラフ・棒グラフ・散布図・ヒストグラムを描き、題・軸のラベル・凡例を付けられる
- 複数のグラフを1枚の中に並べて描ける
- NumPy の配列や pandas の表のデータからグラフを描き、画像のファイルとして保存できる

## 先に済ませておく回

- 第3回「変数と型」
- 第4回「リストとタプル」
- 第5回「辞書と集合」
- 第7回「繰り返し」
- 第8回「関数」
- 第9回「ライブラリを使う」
- 第10回「NumPy」
- 第11回「pandas」

## グラフを描く道具：matplotlib

数の並びは、表で見るよりグラフにしたほうが、大きさや変化の様子が一目で分かります。Python でグラフを描く定番のライブラリが **matplotlib**（マットプロットリブ）です。Colab には最初から入っています。

ただし、そのままではグラフの中の日本語（題や軸の名前）が、四角い「□」になって読めないことがあります。第9回「ライブラリを使う」で予告したとおり、この回では、日本語を表示するための小さなライブラリ **matplotlib-fontja** を追加で入れます。次のセルが、第9回「ライブラリを使う」で見た `!pip install` です。数秒から数十秒かかることがあります。

```python
!pip install matplotlib-fontja
```

インストールできたら、使うライブラリを読み込みます。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja
```

`matplotlib.pyplot` は、matplotlib の中のグラフを描く部品で、`plt` という短い別名を付けるのが、広く使われている書き方です。`import matplotlib_fontja` は、読み込むだけで、日本語が表示されるようになります。この回のノートブックは、上から順に実行してください。Colab の接続が切れたあとは、`!pip install` のセルから、もう一度実行します。

## 折れ線グラフ：変化を見る

まず、1 週間の最高気温の変化を、折れ線グラフにします。日付と気温を、第4回「リストとタプル」のリストで用意します。

```python
days = [1, 2, 3, 4, 5, 6, 7]
high_temps = [18, 20, 19, 23, 25, 24, 22]

plt.plot(days, high_temps)
plt.show()
```

`plt.plot(横軸のデータ, 縦軸のデータ)` で、点を結ぶ線を描きます。`plt.show()` で、描いたグラフを画面に出します。Colab では、`plt.show()` が無くても出ることがありますが、この教材では書くことにします。グラフを描くたびに、最後に `plt.show()` を書きます。

線だけでは、点の位置が分かりにくいので、点に印を付けます。

```python
plt.plot(days, high_temps, marker="o")
plt.show()
```

`marker="o"` で、各データの位置に丸が付きます。`marker` は、`"s"`（四角）や `"^"`（三角）にもできます。

### やってみよう

`marker="o"` を `marker="s"` に変えたり、`color="red"` を足して（`plt.plot(days, high_temps, marker="o", color="red")`）、線の色を変えたりしてみましょう。

## 題・軸のラベル・凡例を付ける

グラフには、何のグラフかが分かるように、**題**（タイトル）、**軸のラベル**（横軸・縦軸が何か）、複数の線があるときは**凡例**（どの線が何か）を付けます。最低気温の線を足して、すべて付けてみます。

```python
low_temps = [10, 12, 11, 14, 16, 15, 13]

plt.plot(days, high_temps, marker="o", label="最高気温")
plt.plot(days, low_temps, marker="s", label="最低気温")
plt.title("1 週間の気温")
plt.xlabel("日")
plt.ylabel("気温（度）")
plt.legend()
plt.grid(True)
plt.show()
```

使った部品は、次のとおりです。

- `label="…"`：その線の名前。凡例に使われる
- `plt.title("…")`：グラフの題
- `plt.xlabel("…")`・`plt.ylabel("…")`：横軸・縦軸の名前
- `plt.legend()`：凡例を出す（`label` を付けた線が、一覧になる）
- `plt.grid(True)`：目盛りの線（方眼）を引く

日本語が正しく表示されていれば、`matplotlib_fontja` が働いています。もし「□」になっていたら、`!pip install` のセルと `import matplotlib_fontja` のセルを、もう一度実行してみてください。

NumPy の配列からも、同じように描けます。第10回「NumPy」の配列を使って、波の形の曲線を描きます。

```python
xs = np.linspace(0, 2 * np.pi, 100)

plt.plot(xs, np.sin(xs), label="sin")
plt.plot(xs, np.cos(xs), label="cos")
plt.title("sin と cos")
plt.xlabel("角度（ラジアン）")
plt.legend()
plt.show()
```

`np.linspace(0, 2 * np.pi, 100)` は、0 から 2π までに、両端を含めて 100 個の数を等間隔に並べた配列です（`np.pi` は円周率）。`np.sin(xs)` は、100 個の全部の値に、まとめて sin を計算します（第10回「NumPy」のまとめて計算です）。点を細かく取ると、折れ線がなめらかな曲線に見えます。

### やってみよう

`plt.plot(xs, np.sin(xs) * 2, label="sin の 2 倍")` を足して、`label` が凡例に出ることを確かめましょう。

## 棒グラフ：大きさを比べる

項目ごとの大きさを比べるには、棒グラフです。第11回「pandas」のクラスごとの平均点（クラス A の数学は `65.75`、クラス B は `72.0`）を、グラフにしてみます。

```python
classes = ["A", "B"]
math_means = [65.75, 72.0]

plt.bar(classes, math_means)
plt.title("クラスごとの数学の平均点")
plt.xlabel("クラス")
plt.ylabel("平均点")
plt.show()
```

`plt.bar(横軸の項目, 棒の高さ)` で描きます。横軸が数ではなく、「A」「B」のような文字（項目の名前）のときは、棒グラフがよく使われます。項目の名前が長いときは、横向きの `plt.barh` も使えます。

```python
names = ["りんご", "みかん", "バナナ", "ぶどう"]
prices = [120, 80, 100, 300]

plt.barh(names, prices, color="orange")
plt.title("果物の値段")
plt.xlabel("値段（円）")
plt.show()
```

### やってみよう

`plt.barh` を `plt.bar` に変えて（`xlabel` は `ylabel` に変えます）、縦向きの棒にしてみましょう。

## 散布図：2つの量の関係を見る

2つの量の関係を見たいときは、1つ1つのデータを点で打つ**散布図**です。気温と、アイスクリームの売上のように、2つの量を組にして点にします。

```python
temps = [22, 25, 28, 30, 33, 35]
ice_sales = [30, 42, 55, 70, 88, 95]

plt.scatter(temps, ice_sales)
plt.title("気温とアイスの売上")
plt.xlabel("気温（度）")
plt.ylabel("売上（個）")
plt.show()
```

`plt.scatter(横軸のデータ, 縦軸のデータ)` です。気温が高いほど、売上も大きい、右上がりの並びが見えます。

## ヒストグラム：ばらつきを見る

たくさんのデータが、どのあたりに集まっているかを見るには、**ヒストグラム**です。値を区間（たとえば 40 点台、50 点台）に区切って、各区間に何個入るかを、棒の高さにします。第10回「NumPy」の乱数で、200 人分の疑似の点数を作って描きます。

```python
rng = np.random.default_rng(0)
exam_scores = rng.normal(60, 10, size=200).round()
print(exam_scores.min(), exam_scores.max(), exam_scores.mean())

plt.hist(exam_scores, bins=10)
plt.title("テストの点数の分布")
plt.xlabel("点数")
plt.ylabel("人数")
plt.show()
```

`rng.normal(60, 10, size=200)` は、平均が 60、ばらつきの大きさ（標準偏差）が 10 くらいの、正規分布という山の形に従う乱数を 200 個作ります。`.round()` で小数を四捨五入しています。最小は `36.0`、最大は `80.0`、平均は約 `60.1` です。

`plt.hist(データ, bins=10)` の `bins` は、区間の数です。真ん中の 60 点前後が高く、両端のほうが低い、おおよそ山の形になります。`bins` の数を変えると、見え方が変わります。

### やってみよう

`bins=10` を `bins=5` や `bins=30` に変えて、棒の細かさが変わることを確かめましょう。

## 複数のグラフを並べる

ここまでは、1 回に 1 枚のグラフでした。何枚かを横や縦に並べて、1 つの画像にまとめるには、`plt.subplots` を使います。

```python
fig, axes = plt.subplots(1, 3, figsize=(12, 3.5))

axes[0].plot(days, high_temps, marker="o")
axes[0].set_title("折れ線")

axes[1].bar(classes, math_means)
axes[1].set_title("棒")

axes[2].hist(exam_scores, bins=10)
axes[2].set_title("ヒストグラム")

fig.tight_layout()
plt.show()
```

`plt.subplots(1, 3)` は、「1 行 3 列」に 3 枚分の枠を作ります。返ってくる値は 2 つで、`fig` は、画像全体（図）、`axes` は、各グラフの枠（軸）が並んだものです。`figsize=(12, 3.5)` は、画像全体の大きさ（横、縦。単位はインチ）です。

`axes[0]`、`axes[1]`、`axes[2]` に、0 番目から順に描きます（第4回「リストとタプル」の番号と同じです）。`plt.plot` の代わりに `axes[0].plot` のように書き、題や軸のラベルは、`set_title`・`set_xlabel`・`set_ylabel` という名前になります（`plt.title` ではありません）。`fig.tight_layout()` は、グラフどうしが重ならないよう、間隔を整えます。

縦横に並べるときは、`plt.subplots(2, 2)` のように行と列を指定します。このとき `axes` は 2 次元になり、`axes[0, 1]` のように行と列で指定します。

### やってみよう

`plt.subplots(1, 3, …)` を `plt.subplots(3, 1, figsize=(5, 9))` に変えて、縦に並べてみましょう（`axes[0]` などの書き方は、そのままです）。

## 表のデータからグラフを描く（pandas）

第11回「pandas」の表からも、グラフを描けます。第10回「NumPy」・第11回「pandas」の実例と同じ、ゼミ生 8 人のデータ（乱数の種も同じ）を作ります。

```python
rng_seminar = np.random.default_rng(2026)
grades = rng_seminar.integers(40, 101, size=(8, 3))

seminar = pd.DataFrame(grades, columns=["数学", "英語", "情報"])
seminar.insert(0, "名前", ["青木", "伊藤", "上田", "江口", "小川", "加藤", "木村", "佐藤"])
seminar["クラス"] = ["A", "B", "A", "B", "A", "B", "A", "B"]
seminar["合計"] = seminar["数学"] + seminar["英語"] + seminar["情報"]
seminar
```

表の列は Series なので、そのまま matplotlib に渡せます。数学と英語の散布図です。

```python
plt.scatter(seminar["数学"], seminar["英語"])
plt.title("数学と英語の点数")
plt.xlabel("数学")
plt.ylabel("英語")
plt.show()
```

8 人だけなので、点の並びに、はっきりした傾向は見えません。

pandas の表や Series には、`plot` という、グラフを描く機能も付いています。内部では matplotlib が使われています。

```python
seminar.set_index("名前")["合計"].plot.bar(title="ゼミ生の合計点")
plt.ylabel("合計（点）")
plt.show()
```

`set_index("名前")` は、名前の列を、行の番号（インデックス）の代わりにする書き方です。インデックスが、棒グラフの横軸の項目になります。`.plot.bar(…)` は、棒グラフです（`plot.line`、`plot.hist`、`plot.scatter` などもあります）。このあとに `plt.ylabel` などを足して、`plt.show()` で出せます。

第11回「pandas」の `groupby` の結果も、そのまま棒グラフにできます。

```python
class_means = seminar.groupby("クラス")[["数学", "英語", "情報"]].mean()
print(class_means)

class_means.plot.bar(title="クラスごとの教科の平均点")
plt.ylabel("平均点")
plt.show()
```

表の列が複数あるときは、列ごとに棒が並び、凡例も自動で付きます。クラス B のほうが、英語と情報の平均が高い（`82.0` と `82.75`、A は `66.25` と `63.25`）ことが、棒の高さの違いで、すぐ分かります。第11回「pandas」の実例で予告した、「グラフにして見比べる」方法です。

### やってみよう

`seminar.set_index("名前")["数学"].plot.bar()` を実行して、数学の点数の棒グラフを描いてみましょう。

## 画像として保存する

グラフは、画像のファイルとして保存して、レポートやスライドに貼れます。`savefig` を使います。

```python
fig, ax = plt.subplots(figsize=(6, 4))
ax.bar(seminar["名前"], seminar["合計"])
ax.set_title("ゼミ生の合計点")
ax.set_ylabel("合計（点）")

fig.savefig("seminar_total.png", dpi=150)
plt.show()
```

`plt.subplots()` に数を渡さないと、枠が 1 つの図になり、`ax` は 1 つの枠です。`fig.savefig("seminar_total.png", dpi=150)` で、`seminar_total.png` という名前の画像のファイルができます。`dpi` は、画像の細かさです（大きいほど細かく、ファイルも大きくなります）。

**`savefig` は、`plt.show()` より前に書きます。** 後ろに書くと、空のグラフが保存されることがあります。

Colab の画面の左側にあるファイルのアイコン（見た目は変わることがあります）を開くと、`seminar_total.png` を見られます。ファイルの名前のところのメニューから、自分のコンピュータにダウンロードもできます。第11回「pandas」の CSV と同じく、Colab を閉じたり、しばらく経ったりすると、このファイルは消えます。拡張子を `.pdf` にすれば、PDF でも保存できます。

### やってみよう

`fig.savefig("seminar_total.png", dpi=150)` を `fig.savefig("seminar_total.pdf")` に変えて、PDF のファイル `seminar_total.pdf` ができることを、ファイルのアイコンから確かめましょう。

## 実例：ゼミ生の成績を、グラフで見比べる

使う場面を1つ見てみましょう。上で作った、ゼミ生 8 人の成績の表 `seminar` を、1 枚の画像に 2 つのグラフで見せます。左は、学生ごとの 3 教科の点数を並べた棒グラフ、右は、数学と英語の散布図で、クラスごとに色を分けます。

```python
fig, (left, right) = plt.subplots(1, 2, figsize=(12, 4))

# 左：学生ごとの 3 教科の点数
seminar.set_index("名前")[["数学", "英語", "情報"]].plot.bar(ax=left)
left.set_title("学生ごとの点数")
left.set_ylabel("点数")
left.set_ylim(0, 140)  # 凡例が棒に重ならないように、上を空ける

# 右：数学と英語の散布図（クラスごとに色を分ける）
for class_name, color in [("A", "tab:blue"), ("B", "tab:orange")]:
    members = seminar[seminar["クラス"] == class_name]
    right.scatter(members["数学"], members["英語"], color=color, label=f"クラス {class_name}")
right.set_title("数学と英語の点数")
right.set_xlabel("数学")
right.set_ylabel("英語")
right.legend()

fig.tight_layout()
fig.savefig("seminar_summary.png", dpi=150)
plt.show()
```

`fig, (left, right) = plt.subplots(1, 2)` は、返ってきた 2 つの枠を、すぐ `left` と `right` という名前に分けて受け取る書き方です。`plot.bar(ax=left)` の `ax=` で、pandas のグラフを、`left` の枠に描いています。`left.set_ylim(0, 140)` は、縦軸の範囲を 0 から 140 までにします。

右のグラフは、第7回「繰り返し」の `for` で、クラスごとに 1 回ずつ、合わせて 2 回描いています。`for class_name, color in [("A", "tab:blue"), ("B", "tab:orange")]:` は、クラスの名前と色の組を 1 つずつ取り出し、`class_name` と `color` に分けて入れます（`"tab:blue"` と `"tab:orange"` は、matplotlib に用意されている青とオレンジの名前です）。繰り返しの中では、まず、第11回「pandas」で見た条件の取り出し（`seminar["クラス"] == class_name`）で、そのクラスの人だけの表 `members` を作ります。次に、その人たちの点を、`color` の色で `scatter` で打ちます。`label=f"クラス {class_name}"` は、凡例に出る名前です（`f"…"` は、第3回「変数と型」の文字列に、変数の値を埋め込む書き方です）。できあがった画像は、`seminar_summary.png` という名前で保存されます。

グラフを見ると、クラス B の 4 人は、英語が 62 点から 92 点の範囲に、クラス A の 4 人は 50 点から 95 点の範囲に散らばっていて、クラスごとの点の散らばり方の違いが、見て分かります。表の数値だけでは、気づきにくい違いです。ただし、各クラス 4 人だけなので、「この 8 人はそうだった」という以上のことは言えません。

### やってみよう

右のグラフの `("A", "tab:blue"), ("B", "tab:orange")` の色の名前を、`"red"` と `"green"` に変えて、色が変わることを確かめましょう。

## 例題

### 問1（コードを少し変える）

次のコードは、1 月から 6 月の売上（万円）を、折れ線グラフにするための準備です。`plt.plot` で、点に丸の印を付けた折れ線を描き、題（`月ごとの売上`）、横軸のラベル（`月`）、縦軸のラベル（`売上（万円）`）を付けて、表示してください。

```python
import matplotlib.pyplot as plt
import matplotlib_fontja

months = [1, 2, 3, 4, 5, 6]
monthly_sales = [120, 135, 150, 140, 170, 190]
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「matplotlib で折れ線グラフを描き、題と軸のラベルを付ける方法を、ヒントだけ教えてください。答えのコードは書かないでください。使う関数の名前だけお願いします。」

### 問2（コードを少し変える）

次の辞書は、商品ごとの金額です。`plt.bar` で棒グラフを描いて、題（`商品ごとの金額`）を付け、表示してください。商品の名前は `.keys()`、金額は `.values()` で取り出せて、`list(…)` で囲むとリストになります（第5回「辞書と集合」）。

```python
import matplotlib.pyplot as plt
import matplotlib_fontja

amounts = {"りんご": 360, "みかん": 800, "バナナ": 500, "ぶどう": 600, "もも": 250}
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の辞書のキーと値を、それぞれリストにする方法と、そのリストを matplotlib の棒グラフに渡す方法を、ヒントだけ教えてください。答えのコードは書かないでください。」

### 問3（自分で書く）

気温と、飲み物の売れた本数の組が、次のようにあります。散布図を描き、題・横軸のラベル・縦軸のラベルを付けて表示してください。気温が上がると、売上はどうなるように見えますか。グラフを見て、文章でも答えてください。

```python
import matplotlib.pyplot as plt
import matplotlib_fontja

drink_temps = [18, 21, 24, 27, 30, 33]
drink_sales = [15, 22, 31, 48, 60, 82]
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「matplotlib で散布図を描く方法と、題や軸のラベルの付け方を、ヒントだけ教えてください。答えのコードは書かないでください。」

### 問4（自分で書く）

次の表は、2つのお店の日ごとの売上です。お店ごとの売上の平均を `groupby` で求め、棒グラフにして、題（`お店ごとの平均売上`）を付けてください。さらに、そのグラフを `store_mean.png` という名前の画像に保存してから、表示してください。

```python
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja

sales = pd.DataFrame({
    "店": ["駅前", "駅前", "大学前", "大学前", "大学前"],
    "売上": [120, 150, 90, 110, 100],
})
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「pandas のグループごとの平均を棒グラフにして、画像のファイルに保存する方法を、ヒントだけ教えてください。plt.show と savefig の順番の注意点も教えてください。答えのコードは書かないでください。」

## この回のポイント

- `import matplotlib.pyplot as plt` で読み込み、日本語は `!pip install matplotlib-fontja` と `import matplotlib_fontja` で表示する。グラフは `plt.show()` で出す
- 折れ線は `plt.plot`、棒は `plt.bar`、散布図は `plt.scatter`、ヒストグラムは `plt.hist`。題は `plt.title`、軸のラベルは `plt.xlabel`・`plt.ylabel`、複数の線は `label=` と `plt.legend()` で区別する
- `fig, axes = plt.subplots(行, 列)` で複数のグラフを並べ、NumPy の配列や pandas の表・`groupby` の結果もグラフにできる。`fig.savefig("名前.png")` で、`plt.show()` の前に画像として保存する

## 解答

### 問1の解答

```python
import matplotlib.pyplot as plt
import matplotlib_fontja

months = [1, 2, 3, 4, 5, 6]
monthly_sales = [120, 135, 150, 140, 170, 190]

plt.plot(months, monthly_sales, marker="o")
plt.title("月ごとの売上")
plt.xlabel("月")
plt.ylabel("売上（万円）")
plt.show()
```

`marker="o"` で丸の印を付け、`plt.title`・`plt.xlabel`・`plt.ylabel` で題とラベルを付けます。1 月から 6 月にかけて、4 月に少し下がりますが、全体として右上がりの線になります。

### 問2の解答

```python
import matplotlib.pyplot as plt
import matplotlib_fontja

amounts = {"りんご": 360, "みかん": 800, "バナナ": 500, "ぶどう": 600, "もも": 250}

plt.bar(list(amounts.keys()), list(amounts.values()))
plt.title("商品ごとの金額")
plt.show()
```

`amounts.keys()` が商品の名前、`amounts.values()` が金額で、それぞれ `list(…)` でリストにして、`plt.bar` に渡します。棒が一番高いのは、みかん（`800`）です。

### 問3の解答

```python
import matplotlib.pyplot as plt
import matplotlib_fontja

drink_temps = [18, 21, 24, 27, 30, 33]
drink_sales = [15, 22, 31, 48, 60, 82]

plt.scatter(drink_temps, drink_sales)
plt.title("気温と飲み物の売上")
plt.xlabel("気温（度）")
plt.ylabel("売上（本）")
plt.show()
```

`plt.scatter(横軸, 縦軸)` で、点を打ちます。点は右上がりに並び、気温が上がるほど、売上も大きくなるように見えます。ただし、6 個のデータから見える傾向であって、気温が上がったことが売上の増えた原因だとまでは、このグラフだけでは言えません。

### 問4の解答

```python
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib_fontja

sales = pd.DataFrame({
    "店": ["駅前", "駅前", "大学前", "大学前", "大学前"],
    "売上": [120, 150, 90, 110, 100],
})

store_means = sales.groupby("店")["売上"].mean()
print(store_means)

store_means.plot.bar(title="お店ごとの平均売上")
plt.tight_layout()
plt.savefig("store_mean.png")
plt.show()
```

`sales.groupby("店")["売上"].mean()` で、お店ごとの平均（駅前は `135.0`、大学前は `100.0`）の Series ができ、`plot.bar(title=…)` で棒グラフになります。`plt.savefig("store_mean.png")` を、`plt.show()` より前に書いて、`store_mean.png` という名前の画像に保存します。`plt` は、いま描いているグラフを覚えているので、pandas の `plot.bar` で描いたグラフも、`plt.savefig` で保存できます。その前の `plt.tight_layout()` は、本文の `fig.tight_layout()` と同じく、間隔を整える命令です。これが無いと、保存した画像で、横軸の名前「店」が下の端で切れてしまいます。

次の回：第13回「エラーの読み方と直し方」
