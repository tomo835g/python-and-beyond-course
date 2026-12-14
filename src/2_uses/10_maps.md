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

# 教材2「Python の使い道」第10回　地図

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/2_uses/10_maps.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 地球上の場所が、緯度と経度の 2 つの数で表せることを説明し、地点を Python の辞書に入れて扱える
- 2 点間の距離（大円距離）を、関数にして計算できる。緯度・経度を、そのまま平面の座標として距離を測ると、なぜずれるのかを説明できる
- matplotlib で地点と線を描き、`folium` ライブラリで、拡大・縮小できる地図に、印と線を置ける

## 先に済ませておく回

- 教材2 第1回「この教材での AI の使い方」
- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」（`while` と `enumerate` も使います）
- 教材1 第1部 第8回「関数」（`min` の `key=` に関数を渡す書き方も使います）
- 教材1 第1部 第9回「ライブラリを使う」（`math` を使います）
- 教材1 第1部 第12回「グラフ」

## この回で作るもの

スマートフォンの地図アプリは、「ここからあそこまで何 km か」「いちばん近いお店はどこか」を、すぐに答えてくれます。その裏では、場所を**数**で表して、計算しています。この回では、次の順に進みます。

1. 準備：ライブラリを入れる
2. 緯度と経度：場所を 2 つの数で表す
3. 2 点間の距離：地球は丸い
4. 点と線を、グラフとして描く
5. folium で、動かせる地図を作る
6. 実例：全部の都市を、近いほうから順にまわる旅の計画
7. 注意すること

データは、ノートに直接書いた、少数の地点だけを使います。インターネット上のデータを読み込む必要はありません（ただし、地図の背景の画像は、表示するときに、インターネットから読み込まれます）。

## 準備

`folium` は、地図を作るライブラリです。Colab には最初から入っていないことがあるので、次のセルで入れます（数十秒かかることがあります。`Successfully installed ...` や `Requirement already satisfied ...` と出れば成功です）。日本語をグラフに使うための `matplotlib-fontja` も、一緒に入れます。自分のパソコンでは、`pip install folium matplotlib-fontja` と同じことです。

```python
!pip install folium matplotlib-fontja
```

必要なものを読み込みます。

```python
import math
import matplotlib.pyplot as plt
import matplotlib_fontja
import folium
```

## 緯度と経度：場所を 2 つの数で表す

地球上の場所は、**緯度**（いど）と**経度**（けいど）の 2 つの数で表せます。

- 緯度：赤道を 0 度として、北に行くほど大きくなる（北緯）。南は負の数で、南緯。北極が 90 度
- 経度：イギリスのグリニッジを 0 度として、東に行くほど大きくなる（東経）。西は負の数で、西経。日本は、おおよそ 123〜146 度（那覇は約 128 度。離れた島の南鳥島だけは約 154 度）

地点の名前と、（緯度, 経度）を、辞書（教材1 第1部 第5回「辞書と集合」）に入れます。値の `(35.68, 139.77)` はタプル（教材1 第1部 第4回「リストとタプル」）で、緯度が先、経度があとの順です。

```python
cities = {
    "札幌": (43.06, 141.35),
    "東京": (35.68, 139.77),
    "名古屋": (35.17, 136.91),
    "大阪": (34.70, 135.50),
    "福岡": (33.59, 130.40),
    "那覇": (26.21, 127.68),
}

for name, (lat, lon) in cities.items():
    print(name, "緯度", lat, "経度", lon)
```

`for name, (lat, lon) in ...` は、辞書の 1 つ分を、名前と、タプルの中の 2 つの数に、一度に分けて取り出す書き方です。値は、実際の都市の、おおよその位置です。

### やってみよう

辞書に、自分の好きな場所（たとえば「京都」は `(35.01, 135.77)`）を 1 つ足して、もう一度、上のセルを動かしてみましょう。緯度が大きいほど北、経度が大きいほど東にあることを、手持ちの地図と見比べて、確かめてみてください。

## 2 点間の距離：地球は丸い

2 つの都市のあいだは、何 km でしょうか。まず、いちばん単純な考え方を試します。緯度・経度を、ふつうの平面の座標（x と y）だと思って、ピタゴラスの定理で距離を出します（数のままの距離なので、単位は「度」です）。

```python
def flat_distance_deg(p, q):
    # 緯度・経度を平面の座標とみなした距離（単位は度）
    return math.sqrt((p[0] - q[0]) ** 2 + (p[1] - q[1]) ** 2)

print("東京と大阪:", flat_distance_deg(cities["東京"], cities["大阪"]), "度")
```

「度」のままでは、何 km か分かりません。そこで、緯度 1 度は約 111 km、と決めて掛ければよさそうです。ところが、これでは正しく測れません。理由は 2 つあります。

1. 経度 1 度の長さは、場所によって違う。赤道では約 111 km ですが、北へ行くほど短くなり、北極では 0 になる（経線が、北極に集まるため）。東京の近くで、約 90 km
2. 地球は丸いので、地図の上の直線が、いちばん短い道とは限らない

地球を球とみなしたときの、2 点間のいちばん短い道（球の表面に沿った道）の長さを、**大円距離**（だいえんきょり）といいます。球の中心を通る平面で球を切ったときの切り口の円を「大円」といい、2 点を通る大円の、短いほうの弧が、いちばん短い道だからです。ふつうの世界地図の上で、遠くへ行く飛行機の航路が曲がって見えるのは、このためです。

大円距離は、**ハーバーサイン（haversine）の式**で計算できます。式の意味を全部理解する必要はありません。「緯度と経度を、ラジアン（円周を 2π とする角度の単位）にして、三角関数を使って、球の上の角度を求め、地球の半径を掛ける」と読めれば十分です。関数（教材1 第1部 第8回「関数」）にします。

```python
EARTH_RADIUS_KM = 6371  # 地球の平均の半径（km）

def great_circle_km(p, q):
    # 2 点 p, q（どちらも (緯度, 経度)）の大円距離を、km で返す
    lat1, lon1 = math.radians(p[0]), math.radians(p[1])
    lat2, lon2 = math.radians(q[0]), math.radians(q[1])
    dlat = lat2 - lat1
    dlon = lon2 - lon1
    a = math.sin(dlat / 2) ** 2 + math.cos(lat1) * math.cos(lat2) * math.sin(dlon / 2) ** 2
    return 2 * EARTH_RADIUS_KM * math.asin(math.sqrt(a))

print("東京と大阪:", round(great_circle_km(cities["東京"], cities["大阪"])), "km")
print("東京と札幌:", round(great_circle_km(cities["東京"], cities["札幌"])), "km")
print("東京と那覇:", round(great_circle_km(cities["東京"], cities["那覇"])), "km")
```

`math.radians` は、度をラジアンに直します。東京と大阪は約 400 km です。新幹線の東京〜新大阪の距離（運賃の計算に使う距離で、約 550 km）より短いのは、線路が曲がっているのに対し、これは、まっすぐな「空を飛ぶ道」の距離だからです。

先ほどの「度のまま」の考え方と、どのくらいずれるか、比べてみます。度のままの距離に 111 km を掛けたものと、大円距離を、大阪・札幌・那覇について並べます。

```python
for other in ["大阪", "札幌", "那覇"]:
    rough = flat_distance_deg(cities["東京"], cities[other]) * 111
    exact = great_circle_km(cities["東京"], cities[other])
    print(f"東京と{other}: 度のまま {rough:.0f} km, 大円距離 {exact:.0f} km")
```

ほぼ真北にある札幌は、ほとんどずれません。東西の差が大きい大阪や那覇ほど、ずれが大きくなります。緯度・経度をそのまま平面だと思うと、経度 1 度も 111 km として数えてしまうので、東西の差があるほど、距離を、実際より長く見積もってしまいます。

### やってみよう

`cities["東京"]` と、自分で足した地点（または `cities["福岡"]`）の大円距離を、`great_circle_km` で出してみましょう。調べた地図アプリの、直線距離の表示と、近い数字になるでしょうか。

## 点と線を、グラフとして描く

地点を、matplotlib のグラフ（教材1 第1部 第12回「グラフ」）に、点として描きます。横軸を経度、縦軸を緯度にすると、地図のような絵になります。

```python
fig, ax = plt.subplots(figsize=(6, 6))
for name, (lat, lon) in cities.items():
    ax.scatter(lon, lat, color="tab:red")
    ax.annotate(name, (lon, lat), textcoords="offset points", xytext=(5, 5))
ax.set_xlabel("経度（度）")
ax.set_ylabel("緯度（度）")
ax.set_title("日本の主な都市")
ax.grid(True)
plt.show()
```

`annotate` は、点のそばに文字を置く命令です（`textcoords="offset points", xytext=(5, 5)` は、点から右上に少しずらして置く指定です）。ところで、matplotlib は、点が枠いっぱいに収まるように、縦と横の目盛りの幅を自動で決めます。この絵では、経度 1 度が、緯度 1 度より長く描かれています。実際には、上で見たとおり、経度 1 度は緯度 1 度より短いので、この絵は、本物の日本地図より、東西に引き伸ばされています。縦横の比を直すには、`ax.set_aspect(...)` を使います。緯度 35 度あたりでは、経度 1 度は、緯度 1 度の約 `cos(35度)` 倍（約 0.82 倍）の長さなので、「縦の 1 度を、横の 1 度の `1 / cos(35度)` 倍の長さで描く」と指定します。

```python
lats = []
for lat, lon in cities.values():
    lats.append(lat)
mid_lat = sum(lats) / len(lats)   # 全部の都市の、緯度の平均
fig, ax = plt.subplots(figsize=(6, 6))
for name, (lat, lon) in cities.items():
    ax.scatter(lon, lat, color="tab:red")
    ax.annotate(name, (lon, lat), textcoords="offset points", xytext=(5, 5))
ax.set_aspect(1 / math.cos(math.radians(mid_lat)))   # 緯度の平均の高さでの、縦横の比に合わせる
ax.set_xlabel("経度（度）")
ax.set_ylabel("緯度（度）")
ax.set_title("縦横の比を直した版")
ax.grid(True)
plt.show()
```

先ほどの絵と比べると、東西が狭まって、日本列島の形に近づいたはずです。次に、地点どうしを線でつなぎます。「東京 → 名古屋 → 大阪 → 福岡」の順に、線を引き、区間ごとの距離を出します。

```python
route = ["東京", "名古屋", "大阪", "福岡"]

fig, ax = plt.subplots(figsize=(6, 6))
total = 0
for i in range(len(route) - 1):
    a, b = cities[route[i]], cities[route[i + 1]]
    ax.plot([a[1], b[1]], [a[0], b[0]], color="tab:blue")   # 横が経度、縦が緯度
    d = great_circle_km(a, b)
    total += d
    print(f"{route[i]} → {route[i + 1]}: {d:.0f} km")
for name in route:
    lat, lon = cities[name]
    ax.scatter(lon, lat, color="tab:red", zorder=3)
    ax.annotate(name, (lon, lat), textcoords="offset points", xytext=(5, 5))
ax.set_aspect(1 / math.cos(math.radians(mid_lat)))
ax.set_title(f"合計 {total:.0f} km")
ax.grid(True)
plt.show()
```

`ax.plot([x1, x2], [y1, y2])` は、2 点を結ぶ線です。`zorder=3` は、点を線より手前に描く指定です。

### やってみよう

`route` を `["札幌", "東京", "那覇"]` に変えて、もう一度動かしてみましょう。合計は何 km になるでしょうか。

## folium で、動かせる地図を作る

グラフでは、背景の地図がありません。`folium` を使うと、本物の地図の上に、印や線を置けます。作った地図は、画面の上でドラッグして動かしたり、拡大・縮小したりできます。背景の地図の画像は、表示するときに、インターネットから読み込まれます（インターネットにつながっていないと、背景は出ません）。

まず、東京を中心に、地図を出します。`location` は、（緯度, 経度）の順です。

```python
m = folium.Map(location=cities["東京"], zoom_start=5)
m
```

`zoom_start` は、最初の拡大の度合いで、大きいほど細かく見えます（1 が世界全体、15 くらいが街の中）。セルの最後に変数 `m` だけを書くと、地図が表示されます。地図を、HTML のファイル（ふつうの Web ページ）として保存することもできます。

```python
m.save("japan_map.html")
print("保存しました")
```

次に、すべての都市に、印（マーカー）を置きます。マーカーを押すと、名前が出るように、`popup` を付けます。

```python
m = folium.Map(location=cities["名古屋"], zoom_start=5)
for name, (lat, lon) in cities.items():
    folium.Marker(location=(lat, lon), popup=name, tooltip=name).add_to(m)
m
```

`tooltip` は、マウスを重ねたとき、`popup` は、押したときに出る文字です。さらに、さきほどの旅の線を、地図に描きます。`PolyLine` は、点を順に結ぶ折れ線です。そして、`CircleMarker` は、円の印です。

```python
m = folium.Map(location=cities["名古屋"], zoom_start=5)

points = []   # 旅の順の、(緯度, 経度) のリスト
for name in route:
    points.append(cities[name])
folium.PolyLine(points, color="blue", weight=3).add_to(m)

for name in route:
    folium.CircleMarker(
        location=cities[name], radius=8, color="red", fill=True, popup=name, tooltip=name
    ).add_to(m)
m
```

折れ線は、`points` の順に、点を、この地図の上での直線で結んでいます。本当にいちばん短い道（大円）は、この地図の上では、少し曲がった線になります（日本の中くらいの距離では、ほとんど違いは見えません）。

### やってみよう

上のセルで、`color="blue"` を `"green"` に、`radius=8` を `15` に変えて、動かしてみましょう。`zoom_start` を `4` や `7` に変えると、どうなるでしょうか。

## 実例：全部の都市を、近いほうから順にまわる旅の計画

実例です。札幌から出発して、6 つの都市を、すべて 1 回ずつまわります。いつも、「いま居るところから、いちばん近い、まだ行っていない都市」へ進む、という、単純な決め方（**最近傍法**といいます）で、順番を決めます。最短の順番が、必ず見つかる方法ではありませんが、考え方が分かりやすい方法です。

```python
def nearest_tour(cities, start):
    # start から出発して、近い順に全部の都市をまわる順番（名前のリスト）を返す
    remaining = list(cities)   # 辞書のキー（都市の名前）のリスト
    remaining.remove(start)
    tour = [start]
    while len(remaining) > 0:
        here = cities[tour[-1]]   # いま居る都市（旅の最後の都市）の座標
        # まだ行っていない都市のうち、いちばん近いものを探す
        nxt = remaining[0]
        for name in remaining:
            if great_circle_km(here, cities[name]) < great_circle_km(here, cities[nxt]):
                nxt = name
        tour.append(nxt)
        remaining.remove(nxt)
    return tour

tour = nearest_tour(cities, "札幌")
print(tour)
```

`list(cities)` は、辞書のキー（都市の名前）を並べたリストです。`tour[-1]` は、リストの最後の要素（いま居る都市）です。いちばん近い都市は、「とりあえず先頭の都市を候補 `nxt` にして、それより近い都市が見つかったら、候補を入れ替える」という形で探しています。`while len(remaining) > 0:` は、まだ行っていない都市が残っているあいだ、繰り返します。

順番と、区間ごとの距離、合計を出し、地図に描きます。

```python
total = 0
for i in range(len(tour) - 1):
    d = great_circle_km(cities[tour[i]], cities[tour[i + 1]])
    total += d
    print(f"{tour[i]} → {tour[i + 1]}: {d:.0f} km")
print(f"合計: {total:.0f} km")

m = folium.Map(location=cities["名古屋"], zoom_start=5)
tour_points = []
for name in tour:
    tour_points.append(cities[name])
folium.PolyLine(tour_points, color="purple", weight=3).add_to(m)
for number, name in enumerate(tour, start=1):
    folium.Marker(
        location=cities[name], popup=f"{number}. {name}", tooltip=f"{number}. {name}"
    ).add_to(m)
m
```

`enumerate(tour, start=1)` は、リストの中身に、1 から始まる番号を付けて取り出します（教材1 第1部 第7回「繰り返し」の `enumerate(names, 1)` と同じです）。マーカーに、旅の順番が出ます。

最近傍法で決めた順番が、本当に最短なのか、確かめてみましょう。都市が 6 つなら、出発点を札幌に固定すると、順番は `5 × 4 × 3 × 2 × 1 = 120` 通りしかありません。Python に最初から付いているライブラリ `itertools` の `permutations`（順列）を使うと、全部の並べ方を、1 つずつ取り出せます。

```python
from itertools import permutations

def tour_length(order):
    # 都市の名前のリスト order を、順にまわったときの合計の距離（km）
    total = 0
    for i in range(len(order) - 1):
        total += great_circle_km(cities[order[i]], cities[order[i + 1]])
    return total

others = list(cities)   # 札幌以外の 5 都市
others.remove("札幌")

best = tour   # いちばん短い順番の候補（最初は最近傍法の答え）
for p in permutations(others):
    order = ["札幌"] + list(p)
    if tour_length(order) < tour_length(best):
        best = order

print("最近傍法:", tour, round(tour_length(tour)), "km")
print("全部試す:", best, round(tour_length(best)), "km")
```

`permutations(others)` は、5 都市の並べ方を、`('東京', '名古屋', '大阪', '福岡', '那覇')` のようなタプルで、120 通り、1 つずつ出します。`["札幌"] + list(p)` で、先頭に札幌を付けたリストにして、合計の距離が、いまの候補より短ければ、候補を入れ替えています。

2 つが同じなら、今回の都市の並びでは、単純な決め方で、最短が見つかったことになります。ただし、都市の数が増えると、順番の数は、あっという間に増えます（20 都市なら、出発点を固定しても `19 × 18 × … × 1`、約 1.2 × 10 の 17 乗通り）。そのため、全部を試す方法は使えなくなり、「うまくやる決め方」が研究されています。

## 注意すること

- 緯度・経度の順番に注意しましょう。この教材の辞書と `folium` は、（緯度, 経度）の順ですが、グラフの横軸・縦軸は、（経度, 緯度）の順です。取り違えると、点が、全然違う場所（海の上や、地球の反対側）に出ます
- 大円距離は、地球を、きれいな球とみなした近似です。本当の地球は、赤道の方向に少しふくらんだ形なので、実際の距離と、最大で 0.5% くらい（1000 km で数 km）ずれます。また、道のりを知りたいときは、道路や線路の地図が要ります
- 地図に、個人の家や、いつもいる場所のような、**人の居場所が分かるデータ**を載せて公開しないようにしましょう。保存した HTML のファイルを人に渡すと、中の地点がそのまま見えます

## 例題

### 問1（コードを少し変える）

「やってみよう」で足した都市や、辞書にある都市から、好きな 2 つを選び、`great_circle_km` で距離を出して、`print` してください。`folium.Map` で、その 2 つの都市に `Marker` を置いて、線（`PolyLine`）でつないだ地図を出してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。folium で、2 つの地点にマーカーを置いて、線でつなぎたいです。答えは言わずに、PolyLine に渡す点のリストの作り方のヒントを 1 つだけください。」

### 問2（コードを少し変える）

`cities` の辞書にある、すべての都市のうち、「東京からの距離」が 1000 km 以上の都市の、名前と距離を、`print` してください（`for` と `if` を使います）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。辞書の都市の名前と座標を for で順に取り出して、東京からの距離が 1000 以上かを if で調べたいです。答えは言わずに、ヒントを 1 つだけください。」

### 問3（自分で書く）

`cities` のうち、**東京にいちばん近い都市**（東京自身は除く）の名前と距離を求めて、`print` してください。「やってみよう」で都市を足した場合は、足した都市も含めて構いません。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。辞書の中から、東京以外で、東京にいちばん近い都市を求めたいです。答えは言わずに、for と if で、いちばん小さいものを探す方法のヒントを 1 つだけください。」

### 問4（自分で書く）

新しい関数 `round_trip_km(order)`（都市の名前のリストを受け取り、順にまわって、最後に出発した都市へ戻る（一周する）ときの合計の距離を返す）を書いて、`["札幌", "東京", "大阪", "福岡", "那覇"]` の合計を出してください。続けて、同じ都市を逆の順にまわったときの合計も出して、同じ値になることを確かめてください（リストの逆順は `order[::-1]` で作れます）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。都市の名前のリストを受け取って、隣り合う都市の距離を足し合わせ、最後に出発点へ戻る分も足す関数を作りたいです。答えは言わずに、戻る分の足し方のヒントを 1 つだけください。」

## この回のポイント

- 場所は、緯度と経度の 2 つの数で表せる。順番は、（緯度, 経度）。経度 1 度の長さは、北へ行くほど短くなるので、緯度・経度を、そのまま平面の座標として距離を測ってはいけない
- 2 点間のいちばん短い道の長さが大円距離で、ハーバーサインの式で計算できる。関数にしておくと、何度でも使える。`math` の `radians`・`sin`・`cos`・`asin`・`sqrt` を使う
- matplotlib では、点を `scatter`、線を `plot` で描く。`folium` では、`Map`、`Marker`、`PolyLine` で、動かせる地図を作れる。人の居場所が分かる地点は、公開しない

## 解答

### 問1の解答

```python
a_name, b_name = "東京", "福岡"
a, b = cities[a_name], cities[b_name]
print(a_name, "と", b_name, ":", round(great_circle_km(a, b)), "km")

m = folium.Map(location=a, zoom_start=5)
folium.Marker(a, tooltip=a_name).add_to(m)
folium.Marker(b, tooltip=b_name).add_to(m)
folium.PolyLine([a, b], color="red").add_to(m)
m
```

`PolyLine` には、（緯度, 経度）のリストを渡します。2 点でも、折れ線として描けます。

### 問2の解答

```python
tokyo = cities["東京"]
for name, pos in cities.items():
    d = great_circle_km(tokyo, pos)
    if d >= 1000:
        print(name, round(d), "km")
```

東京自身は、距離が 0 なので、条件に合わず、出ません。この辞書では、札幌（約 830 km）も福岡（約 890 km）も 1000 km に届かないので、那覇（約 1560 km）だけが出ます。

### 問3の解答

```python
tokyo = cities["東京"]
nearest = ""      # いちばん近い都市の名前（候補）
nearest_km = 0    # その都市までの距離
for name, pos in cities.items():
    if name == "東京":
        continue   # 東京自身は飛ばす
    d = great_circle_km(tokyo, pos)
    if nearest == "" or d < nearest_km:
        nearest = name
        nearest_km = d
print(nearest, round(nearest_km), "km")
```

東京以外の都市を順に調べ、まだ候補が無いとき（`nearest == ""`）か、候補より近いときに、候補を入れ替えています。`continue` は、繰り返しのその回の残りを飛ばして、次の回へ進む命令です。教材1 第1部 第8回「関数」で習った `key=` を使って、次のようにも書けます。

```python
def distance_from_tokyo(name):
    return great_circle_km(cities["東京"], cities[name])

others = list(cities)
others.remove("東京")
nearest = min(others, key=distance_from_tokyo)
print(nearest, round(distance_from_tokyo(nearest)), "km")
```

`min` は、`others` の名前ごとに `distance_from_tokyo` を呼び、その値が最小の名前を返します。「やってみよう」で都市を足した場合は、その都市が近ければ、答えが変わります。

### 問4の解答

```python
def round_trip_km(order):
    total = 0
    for i in range(len(order) - 1):
        total += great_circle_km(cities[order[i]], cities[order[i + 1]])
    total += great_circle_km(cities[order[-1]], cities[order[0]])   # 最後の都市から、出発点へ戻る
    return total

order = ["札幌", "東京", "大阪", "福岡", "那覇"]
print("順に:", round(round_trip_km(order)), "km")
print("逆順:", round(round_trip_km(order[::-1])), "km")
```

`range(len(order) - 1)` は、隣り合う 2 つの組の数が、都市の数より 1 つ少ないことに合わせています。最後に、`order[-1]`（最後の都市）から `order[0]`（出発点）へ戻る分を足します。本文の `tour_length` を使って、`return tour_length(order + [order[0]])`（出発点をリストの最後にもう一度付ける）と書いても同じです。A から B への距離と、B から A への距離は同じなので、逆順にまわっても、合計は同じになります。

もっと知りたい人は、教材9「データで決める」第8回「配送のルートを決める」で、回る順番を工夫して道のりを短くする問題を、さらに詳しく扱います。

次の回：第11回「うわさ・感染の広がり」
