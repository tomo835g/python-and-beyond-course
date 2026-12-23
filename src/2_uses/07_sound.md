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

# 教材2「Python の使い道」第7回　音を作る

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/2_uses/07_sound.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 音が「数の並び」だと分かり、NumPy で正弦波（サイン波）を作って、ノートブックの中で鳴らし、波形をグラフにできる
- 音の高さ（周波数）、大きさ（振幅）、音色（波の形）、音の出だしと消え方（エンベロープ）を、数で変えられる
- 音名からメロディを作り、和音・うなり・ドラムのような音も作れる。WAV ファイルとして保存できる

## 先に済ませておく回

- 教材2 第1回「この教材での AI の使い方」
- 教材2 第6回「絵とアニメーション」（`cos` と `sin` の見方を使います）
- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」

## この回で作るもの

コンピューターに、音を作らせます。録音ではなく、**数の並びから音を作ります**。教材2 第6回「絵とアニメーション」では、`cos` と `sin` で、円の上を回る点の位置を作りました。その `sin` が、そのまま「ピー」という音になります。次の順に進みます。

1. 音とは何か：数の並びと、サンプリング周波数
2. 最初の音：440 Hz のサイン波
3. 波形を見る
4. 高さと大きさ
5. 音色：波の形と倍音
6. エンベロープ：音の出だしと消え方
7. メロディ：音名から音を作る
8. 和音とうなり
9. ノイズとドラム
10. WAV ファイルに保存する
11. 実例：短い曲（メロディ・ベース・ドラム）

### 音を出す前の注意

この回では、パソコンやスマホのスピーカー、イヤホンから実際に音を出します。

- **最初は音量を小さくしておいてください**。ノートブックの音は、思ったより大きいことがあります
- **イヤホンやヘッドホンで聞くときは、特に注意してください**。高い音は耳に刺さりやすく、大きな音を聞き続けると耳を傷めます
- 図書館や電車の中など、音を出してはいけない場所では、実行しないでください
- この回の音は、どれも 3 秒以内の短いものです

## 準備

必要なものを読み込みます。

```python
import numpy as np
import matplotlib.pyplot as plt
from IPython.display import Audio, display
```

`Audio` は、数の並びを、ノートブックの中で鳴らす道具です（`from A import B` の書き方は、教材2 第6回「絵とアニメーション」の準備で説明したとおりです）。`display` は、1 つのセルの中で複数の音のプレーヤーを出すときに使います。

この回のグラフの文字は英語にします。日本語を出したいときは、教材1 第1部 第12回「グラフ」の日本語表示の準備が必要です。

## 音とは何か

音の正体は、**空気の圧力の波**です。スピーカーの膜が前後に震えると、空気が押されたり引かれたりして、その波が耳の鼓膜を震わせます。

コンピューターの中では、その震え方を、**数の並び**で表します。「膜をこの位置に」「次はこの位置に」という数を、1 秒間に何万回も、順に並べたものです。スピーカーは、その数のとおりに膜を動かします。

- 数が大きい：膜が前に出る
- 数が 0：真ん中
- 数が小さい（負）：膜が後ろに引く

1 秒間に何個の数を並べるかを、**サンプリング周波数**（サンプリングレート）と言います。単位は Hz（ヘルツ、1 秒あたりの回数）です。CD は 44100 Hz です。この回では、ノートブックを軽くするために、半分の **22050 Hz** にします。22050 Hz でも、人の声や楽器の音は、十分聞き取れます。

```python
RATE = 22050     # 1 秒間に並べる数の個数（サンプリング周波数）
```

変数の名前を大文字にしているのは、「この値はあとで変えない」という目印です（Python の決まりではなく、広く使われている書き方です）。

## 最初の音：440 Hz のサイン波

まず、1 秒分の「時刻」の並びを作ります。`np.arange(n)` は `0, 1, 2, ..., n-1` を作る NumPy の関数です（教材1 第1部 第10回「NumPy」）。これを `RATE` で割ると、0 秒から 1 秒の手前までの時刻になります。

```python
seconds = 1.0
t = np.arange(int(RATE * seconds)) / RATE   # 時刻の並び（単位は秒）
print("数の個数:", len(t))
print("最初の 5 個:", t[:5])
print("最後の 1 個:", t[-1])
```

22050 個の時刻が、約 0.0000454 秒（1 / 22050）の間隔で並びました。この時刻に `sin` を使います。

教材2 第6回「絵とアニメーション」で、`sin(t)` は円を回る点の縦の位置でした。**1 秒間に `f` 周する**なら、角度は `2π × f × t` です。つまり、周波数 `f` Hz の音は、次の式で作れます。

```python
freq = 440                                  # 周波数（Hz）：1 秒間に 440 回、波が繰り返す
wave = np.sin(2 * np.pi * freq * t)         # -1 から 1 の間を行き来する数の並び
print(wave[:5])
print("最小:", wave.min(), " 最大:", wave.max())
```

`wave` は、-1 から 1 の間の数が 22050 個並んだものです。これが音の正体です。鳴らしてみましょう。**音量に注意して**、再生ボタンを押してください。

```python
Audio(wave, rate=RATE)
```

「ピー」という音（ラの音）が聞こえたはずです。`Audio(数の並び, rate=サンプリング周波数)` で、プレーヤーが出ます。`rate` を忘れると、1 秒に何個の数を鳴らせばよいか分からないので、エラーになります。

### Audio は、音量を自動でそろえます

`Audio` には、**`normalize=True` が初期設定**として入っています。これは、「一番大きい数が最大音量になるように、全体を拡大する」という働きです。そのため、`wave * 0.1`（とても小さい波）を渡しても、`wave` と**同じ大きさで**聞こえます。音量が勝手に変わると困る場面（音の大小を比べるとき）には、`normalize=False` を付けます。この場合、数は -1 から 1 の間に収めておく必要があります。次の「高さと大きさ」で、実際に試します。

### やってみよう

`freq = 440` を `220`、`880`、`1000` に変えて、鳴らしてみましょう。数が大きいほど、音が高くなります。確かめたら、`440` に戻しておきましょう。

## 波形を見る

音の形を、グラフにして見ます。1 秒分を全部描くと、波が詰まりすぎて見えないので、**最初の 10 ミリ秒（0.01 秒）だけ**を描きます。

```python
n = int(RATE * 0.01)          # 0.01 秒ぶんの個数
plt.figure(figsize=(7, 3))
plt.plot(t[:n] * 1000, wave[:n])          # 横軸はミリ秒にする
plt.xlabel("time (ms)")
plt.ylabel("value")
plt.title("440 Hz sine wave (first 10 ms)")
plt.grid(True)
plt.show()
```

10 ミリ秒の間に、波が 4 回と少し繰り返しています。440 Hz は 1 秒に 440 回なので、0.01 秒なら 4.4 回です（5 回目の波は、山のてっぺんを過ぎたところで切れています）。1 回の長さ（**周期**）は、`1 / 440` 秒、約 2.3 ミリ秒です。

次は、点を打ってみます。これが、コンピューターの中の音の本当の姿です。

```python
n = int(RATE * 0.003)         # 0.003 秒ぶんだけ
plt.figure(figsize=(7, 3))
plt.plot(t[:n] * 1000, wave[:n], "o-", markersize=4)    # 点（o）と線（-）
plt.xlabel("time (ms)")
plt.ylabel("value")
plt.title("each dot is one number (first 3 ms)")
plt.grid(True)
plt.show()
```

なめらかな波に見えても、実際は、1 つ 1 つの点（数）の並びです。1 周期あたり、`22050 / 440` で約 50 個の点があります。

### やってみよう

`freq` を 2000 にして、最初の 3 ミリ秒を描いてみましょう。1 周期あたりの点の数が、約 11 個に減ります。点が少なくなると、波の形が角張って見えます。サンプリング周波数に比べて周波数が高すぎると、波が正しく表せなくなります（目安は、サンプリング周波数の半分、ここでは 11025 Hz までです）。確かめたら、`440` に戻しておきましょう。

## 高さと大きさ

### 高さは周波数

音の高さは、**周波数**で決まります。決まりは 2 つだけです。

- ラの音（A4）は **440 Hz** で、これが基準
- **1 オクターブ上がると、周波数は 2 倍**（880 Hz）。1 オクターブ下がると半分（220 Hz）

では、ドレミは、どう決まるのでしょう。ピアノのように、1 オクターブを 12 個の音（半音）に等しく分ける方法を、**平均律**と言います。半音 1 つ上がるたびに、同じ倍率をかけて、12 回かけるとちょうど 2 倍になる倍率です。

```python
ratio = 2 ** (1 / 12)         # 半音 1 つぶんの倍率
print("半音の倍率:", ratio)
print("12 回かけると:", ratio ** 12)
```

倍率は約 1.0595 です。**基準の 440 Hz から、半音で `n` 個上の音の周波数**は、`440 * 2 ** (n / 12)` で求まります（`n` が負なら下の音です）。

```python
for n in [-12, -9, -5, 0, 3, 12]:
    freq = 440 * 2 ** (n / 12)
    print("ラから", n, "個ずれた音:", round(freq, 1), "Hz")
```

`-12` は 1 オクターブ下（220 Hz）、`-9` はその上のド（約 261.6 Hz）、`12` は 1 オクターブ上（880 Hz）です。

音を作る関数を作っておきます。今後、何度も使います（教材1 第1部 第8回「関数」）。

```python
def sine(freq, seconds, amp=1.0):
    # 周波数 freq（Hz）、長さ seconds（秒）、大きさ amp のサイン波を作る
    t = np.arange(int(RATE * seconds)) / RATE
    return amp * np.sin(2 * np.pi * freq * t)

# ドの音（ラの 9 半音下）を鳴らす
do_freq = 440 * 2 ** (-9 / 12)
print("ドの周波数:", round(do_freq, 2), "Hz")
Audio(sine(do_freq, 1.0), rate=RATE)
```

`amp=1.0` のように、`=` で値を決めてある引数は、省略できます（省略すると、その値になります）。

### 大きさは振幅

音の大きさは、波の**振幅**（波の高さ）で決まります。波に数をかけると、振幅が変わります。同じ 440 Hz で、振幅が 0.2 の波と 0.8 の波を比べます。

```python
quiet = sine(440, 0.02, amp=0.2)
loud = sine(440, 0.02, amp=0.8)

plt.figure(figsize=(7, 3))
plt.plot(quiet[:200], label="amp 0.2")
plt.plot(loud[:200], label="amp 0.8")
plt.xlabel("sample number")
plt.ylabel("value")
plt.legend()
plt.grid(True)
plt.show()
```

高さ（周波数）は同じで、波の高さだけが違います。聞き比べてみましょう。`normalize=False` を付けて、自動調整をやめます。**小さめの音量から**始めてください。

```python
display(Audio(sine(440, 1.0, amp=0.2), rate=RATE, normalize=False))
display(Audio(sine(440, 1.0, amp=0.8), rate=RATE, normalize=False))
```

上が小さい音、下が大きい音です。では、`normalize=False` を外して、同じことをやってみましょう。

```python
display(Audio(sine(440, 1.0, amp=0.2), rate=RATE))
display(Audio(sine(440, 1.0, amp=0.8), rate=RATE))
```

今度は、2 つが同じ大きさに聞こえます。`Audio` が、どちらも最大音量にそろえたからです。以降のセルでは、特に断らないかぎり、初期設定（`normalize=True`）のままにします。

### やってみよう

`amp` を 0.05 や 1.0 にして、`normalize=False` で聞き比べましょう。1.0 は、波の高さが限界いっぱいです。`normalize=False` のまま 1 を超える数を渡すと、`Audio` はエラーを出します。WAV ファイルなどで 1 を超えた部分は、ふつう 1 で切り落とされ（クリッピング）、波の山が平らにつぶれて、音が割れます。

## 音色：波の形と倍音

同じ 440 Hz のラでも、ピアノとバイオリンは違う音です。この違いを**音色**と言います。音色の違いは、**波の形**の違いです。

波の形が違っても、1 秒間に繰り返す回数が同じなら、高さは同じに聞こえます。3 つの形を作って、比べましょう。

- **サイン波**：なめらかな波。丸くて素直な音
- **矩形波（くけいは）**：+1 と -1 を交互にとる、四角い波。ファミコンのようなゲームの音
- **ノコギリ波**：だんだん上がって、ストンと落ちる波。ブザーのような、明るくて太い音

```python
def make_wave(kind, freq, seconds, amp=1.0):
    # kind は "sine"（サイン波）、"square"（矩形波）、"saw"（ノコギリ波）のどれか
    t = np.arange(int(RATE * seconds)) / RATE
    if kind == "sine":
        y = np.sin(2 * np.pi * freq * t)
    elif kind == "square":
        y = np.sign(np.sin(2 * np.pi * freq * t))      # 正なら +1、負なら -1
    elif kind == "saw":
        y = 2 * ((freq * t) % 1) - 1                    # 0 から 1 を繰り返し、-1 から 1 に直す
    else:
        raise ValueError("kind は sine / square / saw のどれかです")
    return amp * y

n = int(RATE * 0.01)
fig, axes = plt.subplots(1, 3, figsize=(10, 2.8), sharey=True)
for ax, kind in zip(axes, ["sine", "square", "saw"]):
    ax.plot(make_wave(kind, 440, 0.01)[:n])
    ax.set_title(kind)
    ax.grid(True)
plt.show()
```

`np.sign` は、正の数を `1`、負の数を `-1` にする関数です。`%` は、割った余りです（`(freq * t) % 1` は、周波数 × 時刻の小数部分で、0 から 1 未満を繰り返します）。`zip(軸のリスト, 名前のリスト)` は、2 つのリストを順に組にして取り出す書き方です。`raise ValueError(...)` は、想定外の値のときに、わざとエラーにする書き方です。

聞き比べてみましょう。

```python
for kind in ["sine", "square", "saw"]:
    print(kind)
    display(Audio(make_wave(kind, 440, 1.0), rate=RATE))
```

同じ高さなのに、音の雰囲気が違います。サイン波が一番おとなしく、矩形波とノコギリ波は、にぎやかな音がします。

### 倍音：サイン波を足して音色を作る

実は、どんな形の波も、**周波数が 1 倍、2 倍、3 倍、…のサイン波を足し合わせたもの**で作れます。元の周波数の整数倍の音を**倍音**と言います。倍音の混ざり方が、音色の正体です。

ノコギリ波は、倍音を `1/1, 1/2, 1/3, …` の大きさで足したものに近くなります（矩形波は、奇数倍の倍音だけを `1/1, 1/3, 1/5, …` の大きさで足したものです）。実際に足してみましょう。

```python
def harmonics(freq, seconds, count):
    # 1 倍から count 倍までの倍音を、1/k の大きさで足し合わせる
    y = np.zeros(int(RATE * seconds))
    for k in range(1, count + 1):
        y = y + sine(freq * k, seconds, amp=1 / k)
    return y

fig, axes = plt.subplots(1, 3, figsize=(10, 2.8), sharey=True)
for ax, count in zip(axes, [1, 3, 10]):
    y = harmonics(440, 0.01, count)
    ax.plot(y[:int(RATE * 0.01)])
    ax.set_title(str(count) + " harmonics")
    ax.grid(True)
plt.show()
```

倍音を足すほど、サイン波から、ノコギリ波に近い形へ変わっていきます。上の `make_wave` のノコギリ波とは向きが逆（だんだん下がって、ストンと上がる）ですが、左右を裏返しただけなので、同じ音に聞こえます。足した波の山は 1 を超えます（10 個足したときで約 1.7）が、`Audio` が音量をそろえる（`normalize=True`）ので、そのまま鳴らせます。聞いてみましょう。

```python
for count in [1, 3, 10]:
    print(count, "個の倍音")
    display(Audio(harmonics(440, 1.0, count), rate=RATE))
```

倍音が増えるほど、音が明るく、とがってきます。楽器の音は、倍音の混ざり方がそれぞれ違うので、違う音に聞こえるのです。

### やってみよう

`harmonics(440, 1.0, 10)` の `1 / k` を、`1 / k ** 2`（倍音を、もっと急に小さくする）に変えてみましょう（`sine(...)` の `amp=` の中です）。音がどう変わるでしょうか。確かめたら、元に戻しておきましょう。

## エンベロープ：音の出だしと消え方

ここまでの音は、いきなり始まって、いきなり終わっていました。実は、これには問題があります。音を**途中で切ると、波が急にとぶ**ことがあるのです。その瞬間に「プツッ」というクリック音が出ます。

試しに、2 つの音をつなげて、つなぎ目を拡大してみましょう。

```python
a = sine(440, 0.205)       # 0.205 秒。波の途中で終わる長さ
b = sine(660, 0.205)
joined = np.concatenate([a, b])      # 2 つの数の並びを、つなげる

center = len(a)                       # つなぎ目の位置
plt.figure(figsize=(7, 3))
plt.plot(range(center - 60, center + 60), joined[center - 60:center + 60], "o-", markersize=3)
plt.axvline(center - 0.5, color="red", linestyle="--")    # つなぎ目
plt.xlabel("sample number")
plt.ylabel("value")
plt.title("a jump at the joint")
plt.grid(True)
plt.show()
```

`np.concatenate([a, b])` は、2 つの数の並びを、1 本につなげる関数です。赤い線のところで、値が大きくとんでいます。これが「プツッ」の原因です。

```python
Audio(joined, rate=RATE)
```

音を出して、つなぎ目を聞いてみてください（耳によっては、聞き取りにくいです）。

解決策は、音の**出だしを少しずつ大きく**（フェードイン）、**終わりを少しずつ小さく**（フェードアウト）して、0 から始まって 0 で終わるようにすることです。音の大きさの変わり方を、**エンベロープ**（包み紙）と言います。

```python
def fade(y, attack=0.01, release=0.05):
    # 出だしの attack 秒でだんだん大きく、終わりの release 秒でだんだん小さくする
    y = y.copy()                                    # 元の数の並びを壊さないように、コピーする
    na = int(RATE * attack)
    nr = int(RATE * release)
    y[:na] = y[:na] * np.linspace(0, 1, na)         # 0 から 1 へ、なめらかに
    y[-nr:] = y[-nr:] * np.linspace(1, 0, nr)       # 1 から 0 へ
    return y

smooth = np.concatenate([fade(a), fade(b)])
plt.figure(figsize=(7, 3))
plt.plot(range(center - 600, center + 600), smooth[center - 600:center + 600])
plt.xlabel("sample number")
plt.ylabel("value")
plt.title("fade out, then fade in")
plt.grid(True)
plt.show()
```

`np.linspace(0, 1, na)` は、0 から 1 まで等間隔に `na` 個の数を作る関数です。`y[:na]` は、先頭の `na` 個、`y[-nr:]` は、最後の `nr` 個です。

つなぎ目が 0 を通るので、とびがなくなりました。

### ADSR：楽器らしい音の形

楽器の音は、出だしが強く、そのあと落ち着いて、鍵盤を離すと消えます。これを 4 つの段階で表す方法が **ADSR** です。

- **A（アタック）**：音が出てから、最大になるまで
- **D（ディケイ）**：最大から、落ち着いた大きさまで下がる
- **S（サステイン）**：鍵盤を押している間の、落ち着いた大きさ
- **R（リリース）**：鍵盤を離してから、消えるまで

```python
def adsr(n, attack=0.02, decay=0.1, sustain=0.6, release=0.15):
    # 長さ n 個のエンベロープ（0 から 1 の数の並び）を作る
    na = int(RATE * attack)
    nd = int(RATE * decay)
    nr = int(RATE * release)
    ns = n - na - nd - nr                           # 残りがサステインの長さ
    return np.concatenate([
        np.linspace(0, 1, na),                      # A：0 から 1
        np.linspace(1, sustain, nd),                # D：1 から sustain
        np.full(ns, sustain),                       # S：一定
        np.linspace(sustain, 0, nr),                # R：sustain から 0
    ])

env = adsr(int(RATE * 1.0))
plt.figure(figsize=(7, 3))
plt.plot(np.arange(len(env)) / RATE, env)
plt.xlabel("time (s)")
plt.ylabel("volume")
plt.title("ADSR envelope")
plt.grid(True)
plt.show()
```

`np.full(ns, sustain)` は、同じ値を `ns` 個並べる関数です。エンベロープは、波に**かけ算**して使います。

```python
note = sine(440, 1.0) * adsr(int(RATE * 1.0))
Audio(note, rate=RATE)
```

「ポーン」と、鍵盤を押したような音になりました。`ns` が負になるほど短い音には使えないので、このあとの関数では、十分な長さで使います。

### やってみよう

`adsr` の引数を変えて、音の感じがどう変わるか聞いてみましょう。たとえば `attack=0.3`（ゆっくり立ち上がる）、`decay=0.5, sustain=0.1`（すぐ弱くなる、木琴のような音）などです。

## メロディ：音名から音を作る

ドレミを、周波数に直す表を作ります。ラ（440 Hz）から、半音でいくつずれているかを、**辞書**で持ちます（教材1 第1部 第5回「辞書と集合」）。

```python
NOTES = {
    "ド": -9, "レ": -7, "ミ": -5, "ファ": -4, "ソ": -2, "ラ": 0, "シ": 2,
    "高ド": 3, "高レ": 5, "高ミ": 7,
    "低ソ": -14, "低ラ": -12, "低シ": -10,
    "休": None,
}

def note_freq(name):
    # 音名から周波数を返す。休符なら 0 を返す
    n = NOTES[name]
    if n is None:
        return 0
    return 440 * 2 ** (n / 12)

for name in ["ド", "レ", "ミ", "ファ", "ソ", "ラ", "シ", "高ド"]:
    print(name, round(note_freq(name), 1), "Hz")
```

ド（約 261.6 Hz）から高いドまでで、周波数がちょうど 2 倍（523.3 Hz）になっています。休符は、周波数 0 の `sin(0)` が 0 だけの並びになるので、無音になります。

**音を 1 つ作る関数**と、**楽譜を鳴らす関数**を作ります。楽譜は、`(音名, 拍の数)` のタプルのリストで書きます（教材1 第1部 第4回「リストとタプル」）。

```python
BEAT = 0.3        # 1 拍の長さ（秒）

def make_note(name, beats):
    # 音名と拍の数から、1 つの音を作る（音色は、倍音を 4 つ足したもの）
    seconds = BEAT * beats
    y = harmonics(note_freq(name), seconds, 4)
    y = y * adsr(len(y), attack=0.01, decay=0.08, sustain=0.6, release=0.08)
    return y

def play_score(score):
    # (音名, 拍の数) のリストを、順につなげて 1 本の音にする
    pieces = []
    for name, beats in score:
        pieces.append(make_note(name, beats))
    return np.concatenate(pieces)

scale = [("ド", 1), ("レ", 1), ("ミ", 1), ("ファ", 1), ("ソ", 1), ("ラ", 1), ("シ", 1), ("高ド", 2)]
melody = play_score(scale)
print("長さ:", len(melody) / RATE, "秒")
Audio(melody, rate=RATE)
```

`for name, beats in score:` は、リストの中のタプルを、2 つの変数に分けて取り出す書き方です。`pieces.append(...)` は、リストに 1 つ足す書き方です。1 拍 0.3 秒で、全部で 9 拍（最後の音が 2 拍、ほかの 7 つが 1 拍）なので、2.7 秒です。

最後の `play_score` で音名を並べ替えれば、好きなメロディが作れます。`BEAT` を小さくすると、テンポが速くなります。

### やってみよう

`scale` を、逆向きに降りてくる音（`"高ド"`、`"シ"`、`"ラ"`、…）に変えてみましょう。`休` を入れて、間を空けることもできます（`("休", 1)`）。`BEAT = 0.25` にして、速さを変えるのも楽しいです。長さが 3 秒を超えないようにしてください。

## 和音とうなり

### 和音は、波を足し算する

2 つ以上の音を同時に鳴らすと、**和音**です。音は、波を**足し算**するだけで混ざります（空気の中でも、波は足し算になっています）。ド・ミ・ソを同時に鳴らすと、ハ長調の和音（C のコード）です。

```python
def chord(names, beats):
    # 音名のリストを、同時に鳴らす（足して、音の数で割る）
    total = None
    for name in names:
        y = make_note(name, beats)
        if total is None:
            total = y
        else:
            total = total + y
    return total / len(names)        # 足しすぎで、大きくなりすぎないように割る

c_chord = chord(["ド", "ミ", "ソ"], 2)
print("長さ:", len(c_chord) / RATE, "秒")
Audio(c_chord, rate=RATE)
```

`if total is None:` は、「まだ何も入っていなければ」という意味です。`None` は「まだ値が無い」を表す特別な値です。

比べるために、同じ 3 音を、1 つずつ順に鳴らして（**分散和音**、アルペジオ）みます。

```python
arpeggio = play_score([("ド", 1), ("ミ", 1), ("ソ", 1), ("高ド", 1)])
Audio(arpeggio, rate=RATE)
```

和音は「同時に足す」、メロディは「順につなぐ」です。この 2 つが、音楽の作り方の基本です。

### うなり：近い 2 つの音

近い高さの 2 つの音を同時に鳴らすと、音が**ウォンウォン**と、大きくなったり小さくなったりします。これを**うなり**と言います。440 Hz と 444 Hz を足してみます。

```python
beat_wave = sine(440, 2.0) + sine(444, 2.0)
Audio(beat_wave / 2, rate=RATE)
```

1 秒間に 4 回（444 - 440）、音が強まったり弱まったりしたはずです。うなりの回数は、**2 つの周波数の差**です。波形を見てみましょう。

```python
n = int(RATE * 1.0)
plt.figure(figsize=(8, 3))
plt.plot(np.arange(n) / RATE, beat_wave[:n], linewidth=0.5)
plt.xlabel("time (s)")
plt.ylabel("value")
plt.title("beats: 440 Hz + 444 Hz")
plt.show()
```

1 秒の間に、波の高さが大きくなって小さくなる「ふくらみ」が 4 回あります。2 つの波が、揃って山になるとき（強め合う）と、山と谷になるとき（打ち消し合う）が、交互に来るからです。ギターのチューニング（調弦）では、このうなりが無くなるように、弦の高さを合わせます。

### やってみよう

2 つ目の周波数を 442 や 450 に変えて、うなりの速さが変わるのを聞いてみましょう。差が 2 なら 1 秒に 2 回、差が 10 なら 1 秒に 10 回のはずです。

## ノイズとドラム

### ノイズ

波の形を決めずに、**でたらめな数**を並べると、「ザー」という雑音（**ノイズ**）になります。乱数は、教材2 第6回「絵とアニメーション」の星空のように、種を固定して、毎回同じ音にします。

```python
rng = np.random.default_rng(0)               # 種を 0 に固定
noise = rng.uniform(-1, 1, int(RATE * 1.0))  # -1 から 1 の乱数を 1 秒ぶん
Audio(noise * 0.3, rate=RATE, normalize=False)
```

雨や風、ラジオの「ザー」という音です。これだけでは楽しくないので、このノイズの**音量を急に減らして**みましょう。

### ドラムのような音：減っていくノイズ

太鼓やシンバルは、叩いた瞬間が一番大きく、あとは急に小さくなります。**指数関数的に減っていく**エンベロープ `np.exp(-k * t)` を、ノイズにかけます。`np.exp` は指数関数で、`np.exp(-k * t)` は、`t` が 0 のとき 1 で、そこから同じ時間がたつごとに同じ割合で小さくなり、0 に近づいていきます。`k` が大きいほど、早く消えます。

```python
def noise_hit(seconds, decay, seed=0):
    # 減っていくノイズ（decay が大きいほど、短く消える）
    rng = np.random.default_rng(seed)
    t = np.arange(int(RATE * seconds)) / RATE
    return rng.uniform(-1, 1, len(t)) * np.exp(-decay * t)

snare = noise_hit(0.3, 20)         # スネアドラム風：少し長く、ザッと
hihat = noise_hit(0.1, 60)         # ハイハット風：短く、チッと

plt.figure(figsize=(7, 3))
plt.plot(np.arange(len(snare)) / RATE, snare, linewidth=0.5)
plt.xlabel("time (s)")
plt.ylabel("value")
plt.title("noise multiplied by exp(-20 t)")
plt.show()

display(Audio(snare, rate=RATE))
display(Audio(hihat, rate=RATE))
```

ハイハットは、もう少し高くて軽い音のほうが、それらしくなります。隣り合う数との**差**を取ると、ゆっくりした変化が弱まって、細かい変化が強く残り、高い音が目立つようになります。

```python
hihat2 = np.diff(noise_hit(0.1, 60))     # 隣との差（高い音が目立つ）
Audio(hihat2, rate=RATE)
```

`np.diff(y)` は、`y[1] - y[0]`、`y[2] - y[1]`、… を並べる関数です。元より 1 個短くなります。

### バスドラム：下がっていく音

大きな太鼓（バスドラム）は、「ドン」と、**低い音に急に下がっていく**サイン波で作れます。周波数が時刻とともに変わるときは、`sin(2π f t)` に `f` を直接入れずに、**各時刻の周波数を足し合わせたもの**を使います。

```python
def kick(seconds=0.3):
    # 150 Hz から 40 Hz へ急に下がるサイン波（バスドラム風）
    t = np.arange(int(RATE * seconds)) / RATE
    f = 40 + 110 * np.exp(-t * 20)                   # 各時刻の周波数
    phase = 2 * np.pi * np.cumsum(f) / RATE          # 周波数を足し合わせて、角度にする
    return np.sin(phase) * np.exp(-t * 8)            # だんだん小さくもする

print(kick()[:3])
Audio(kick(), rate=RATE)
```

`np.cumsum(f)` は、先頭から順に足していった合計の並び（累積和）を作る関数です。周波数 `f` は「1 秒あたりの回転数」なので、数を 1 個進むごと（1 / RATE 秒ごと）に `f / RATE` 回転ずつ進みます。これを先頭から足していけば、それまでに回転した合計になり、`2π` をかけると角度になります。このやり方は、あとの問4でも使います。

### やってみよう

`noise_hit(0.3, 20)` の `20` を 5 や 100 に変えて、音の長さが変わるのを聞いてみましょう。5 は長いシャーッ、100 は短いチッです。

## WAV ファイルに保存する

作った音は、ファイルにして保存できます。ほとんどのパソコンやスマホのプレーヤーで鳴らせる形式が、**WAV** です。`scipy` の `wavfile` を使います（SciPy は、科学計算のライブラリで、Colab に入っています）。

WAV には小数のまま保存することもできますが、古いプレーヤーなどで鳴らないことがあります。ここでは、CD と同じ、いちばん広く使われている形にするため、-1 から 1 の数を、**整数（`int16`、-32768 から 32767）**に直します。

```python
from scipy.io import wavfile
import os

data = play_score(scale)                       # 保存する音
data = data / np.abs(data).max() * 0.8         # 一番大きい数が 0.8 になるようにそろえる
data16 = (data * 32767).astype(np.int16)       # 整数に直す

wavfile.write("my_scale.wav", RATE, data16)    # ファイル名、サンプリング周波数、データ
print("保存できたか:", os.path.exists("my_scale.wav"))
print("ファイルの大きさ:", os.path.getsize("my_scale.wav"), "バイト")
```

`np.abs(data).max()` は、絶対値の最大です。`.astype(np.int16)` は、数の種類を整数に変えます。`os.path.exists` は、ファイルがあるか調べる関数で、`os.path.getsize` は、大きさ（バイト）を返します。

保存した WAV を、もう一度読み込んで、中身を確かめます。

```python
rate_back, data_back = wavfile.read("my_scale.wav")
print("サンプリング周波数:", rate_back)
print("数の個数:", len(data_back), "（秒にすると", round(len(data_back) / rate_back, 2), "秒）")
print("数の種類:", data_back.dtype)
print("中身が同じか:", np.array_equal(data16, data_back))
```

保存したときと同じ数が戻ってきました（`np.array_equal(a, b)` は、2 つの並びの中身が全部同じなら `True` を返す関数です）。ファイルは、ノートブックのいま動いている場所（Colab なら、画面の左側のフォルダのアイコンで見られる場所）にできています。Colab では、**ノートブックを閉じるとファイルは消えます**。自分のパソコンへ持ち帰るには、次のセルを実行します（`google.colab` は Colab の中にしかないので、このセルは、ここでは実行しません）。

```text
from google.colab import files
files.download("my_scale.wav")
```

Python の標準の `wave` というモジュールでも保存できますが、ここでは、書き方が短い `scipy` を使いました。

### やってみよう

`data = play_score(scale)` の右側を、別の音（たとえば `chord(["ド", "ミ", "ソ"], 2)`）に変え、ファイル名も変えて保存し、`os.path.getsize` で大きさを調べてみましょう。1 秒は約 44 キロバイト（22050 個 × 2 バイト）のはずです。

## 実例：短い曲

ここまでの道具を組み合わせて、**メロディ・ベース・ドラム**の 3 つのパートで、2.4 秒の短い曲を作ります。曲は、この教材のために作った、ハ長調の短いフレーズです。

- メロディ：音色は、倍音を足した音
- ベース：低い音で、4 つ分の長さで 1 音
- ドラム：バスドラムとハイハット

1 つの音は 8 分音符（0.2 秒）を単位にして、パートごとに「どの時刻から、どの音を鳴らすか」を決め、**同じ長さの無音の上に足していきます**。

```python
EIGHTH = 0.2                      # 8 分音符の長さ（秒）
TOTAL = 12 * EIGHTH               # 全体の長さ：8 分音符 12 個ぶん = 2.4 秒

def add_at(track, sound, start):
    # track（無音の並び）の start 秒のところから、sound を足す
    i = int(round(start * RATE))
    end = min(i + len(sound), len(track))     # はみ出さないようにする
    track[i:end] = track[i:end] + sound[:end - i]

def make_note_with_length(name, eighths):
    # 8 分音符いくつぶんの音を作る
    y = harmonics(note_freq(name), EIGHTH * eighths, 4)
    return y * adsr(len(y), attack=0.01, decay=0.08, sustain=0.5, release=0.06)
```

`track[i:end] = ...` は、並びの一部分を、まとめて書き換える書き方です。`min(a, b)` は、小さいほうの数を返す関数です。

まず、メロディです。`(音名, 8 分音符の数)` を書いて、順に足していきます。

```python
melody_score = [
    ("ミ", 1), ("ソ", 1), ("ラ", 1), ("ソ", 1),
    ("ミ", 1), ("レ", 1), ("ド", 2),
    ("レ", 1), ("ミ", 1), ("レ", 1), ("ド", 1),
]

melody_track = np.zeros(int(RATE * TOTAL))
position = 0                                      # いま、8 分音符何個目か
for name, eighths in melody_score:
    add_at(melody_track, make_note_with_length(name, eighths), position * EIGHTH)
    position = position + eighths

print("8 分音符の合計:", position, "個")
Audio(melody_track, rate=RATE)
```

次に、ベースとドラムを作ります。ベースは、4 つ分ずつ、ド → ラ（低い）→ ド と動かします。

```python
bass_track = np.zeros(int(RATE * TOTAL))
for i, name in enumerate(["ド", "低ラ", "ド"]):          # 4 つ分ずつ
    f = note_freq(name) / 2                              # 1 オクターブ下げる
    bass = sine(f, EIGHTH * 4) + 0.5 * sine(f * 2, EIGHTH * 4)     # サイン波と、2 倍音
    bass = bass * adsr(len(bass), attack=0.01, decay=0.1, sustain=0.7, release=0.1)
    add_at(bass_track, bass, i * 4 * EIGHTH)

drum_track = np.zeros(int(RATE * TOTAL))
for i in range(12):
    add_at(drum_track, np.diff(noise_hit(0.1, 60, seed=i)), i * EIGHTH)     # 8 分音符ごとにハイハット
    if i % 4 == 0:
        add_at(drum_track, kick(), i * EIGHTH)                              # 4 つ分ごとにバスドラム

print("ベース:", len(bass_track), "個 ／ ドラム:", len(drum_track), "個")
```

（`enumerate` は、番号と中身を一緒に取り出す書き方です。`i % 4 == 0` は、`i` を 4 で割った余りが 0、つまり 0、4、8 のときという意味です。）

最後に、3 つのパートを、**音量を決めて足し合わせます**。

```python
mix = 0.6 * melody_track + 0.5 * bass_track + 0.5 * drum_track
mix = fade(mix, attack=0.005, release=0.1)          # 最初と最後を、なめらかに
print("曲の長さ:", len(mix) / RATE, "秒")
print("一番大きい値:", round(np.abs(mix).max(), 2))
Audio(mix, rate=RATE)
```

短い曲が鳴ったはずです。足し合わせたので、一番大きい値は 1 を超えています（約 2）。`Audio` は初期設定（`normalize=True`）で全体を縮めてから鳴らすので、このままで音は割れません。ファイルに保存するときは、あとで一番大きい値で割ってそろえます。パートごとの足し方（`0.6`、`0.5`、`0.5`）を変えると、メロディを目立たせたり、ドラムを強くしたりできます。

波形全体も、見てみましょう。

```python
plt.figure(figsize=(8, 3))
plt.plot(np.arange(len(mix)) / RATE, mix, linewidth=0.4)
plt.xlabel("time (s)")
plt.ylabel("value")
plt.title("the whole song")
plt.show()
```

0.2 秒ごとに、ハイハットと音の出だしで波がふくらんでいます。バスドラムも鳴る 0 秒、0.8 秒、1.6 秒は、ほかより少し大きめです。

保存もしておきましょう。

```python
mix16 = (mix / np.abs(mix).max() * 0.8 * 32767).astype(np.int16)
wavfile.write("my_song.wav", RATE, mix16)
print("保存できたか:", os.path.exists("my_song.wav"), "／", os.path.getsize("my_song.wav"), "バイト")
```

### やってみよう

`melody_score` の音名や長さを変えて、自分の曲にしてみましょう（8 分音符の合計は、12 個のままにするか、`TOTAL` を変えます）。ドラムを、4 つ分ごと（`i % 4 == 0`）から、2 つ分ごと（`i % 2 == 0`）に変えるのも面白いです。ほかには、音色を `harmonics(..., 4)` の `4` から `1` にして（サイン波）、聞き比べてみましょう。

## 例題

### 問1（コードを少し変える）

440 Hz、880 Hz、220 Hz の 3 つのサイン波を作り、**最初の 10 ミリ秒を 3 つ並べて**描いてください。山の数を数えて、周波数との関係を、コメントに書いてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。NumPy でサイン波を作り、matplotlib で最初の 10 ミリ秒を 3 つ並べて描いています。答えは言わずに、周波数を変えた 3 つの波を、1 つの図に並べて描くときのヒントを 1 つだけください。」

### 問2（コードを少し変える）

「実例：短い曲」のメロディを、**自分で作った 12 個ぶんのフレーズ**に変えて、鳴らしてください。さらに、音色を変えて（`4` を `1` にする）、聞き比べましょう。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。(音名, 長さ) のタプルのリストで楽譜を書いて、音を足していくプログラムを書いています。答えは言わずに、楽譜のリストを書き換えるときの注意点を、ヒントとして 1 つだけください。」

### 問3（自分で書く）

「ハ長調の和音」を、**ド → ファ → ソ → ド**の順に、1 つの和音を 0.5 秒ずつ鳴らして、つなげてください（全部で 2 秒）。和音は、根音（いちばん下の音）に、その半音 4 つ上と 7 つ上の音を足したもの（長三和音）です。つまり、ドが `-9` なら、ド・ミ・ソは `-9`、`-5`、`-2` です。半音の数（`-9` など）から周波数を作る関数を、自分で作ってください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。440 Hz を基準に、半音の数から周波数を作る関数を作り、3 つの波を足して和音にしたいです。答えは言わずに、根音から 4 つ上と 7 つ上の半音を求める部分のヒントを 1 つだけください。」

### 問4（自分で書く）

**周波数が 400 Hz から 800 Hz へ、1 秒かけてだんだん上がる音**（サイレンのような音）を作って、鳴らしてください。「バスドラム」で使った、`np.cumsum` を使います。`np.linspace(400, 800, n)` で、周波数の並びを作れます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python の初心者です。サイン波の周波数が、時間とともに 400 Hz から 800 Hz に上がる音を、NumPy で作りたいです。答えは言わずに、周波数が変わるときに、sin の中身をどう作ればよいか、ヒントを 1 つだけください。」

## この回のポイント

- 音は「数の並び」で、サンプリング周波数（この回では 22050 Hz）で 1 秒あたりの数の個数が決まる。`np.sin(2 * np.pi * freq * t)` で作り、`Audio(data, rate=RATE)` で鳴らす。`Audio` は音量を自動でそろえる（`normalize=True`）ので、大きさを比べるときは `normalize=False`
- 高さは周波数（ラ = 440 Hz、1 オクターブで 2 倍、半音で `2 ** (1 / 12)` 倍）、大きさは振幅、音色は波の形（倍音の混ざり方）。音の出だしと消え方（エンベロープ、ADSR）を付けると、クリック音が消えて、楽器らしくなる
- メロディは、音を `np.concatenate` でつなぐ。和音は、波を足して、音の数で割る。うなりは、近い 2 つの周波数の足し算。ドラムは、減っていくノイズと、下がっていくサイン波。ファイルには、`scipy.io.wavfile.write` で `int16` にして保存する

## 解答

### 問1の解答

```python
fig, axes = plt.subplots(1, 3, figsize=(10, 2.8), sharey=True)
for ax, freq in zip(axes, [220, 440, 880]):
    y = sine(freq, 0.01)
    ax.plot(np.arange(len(y)) / RATE * 1000, y)
    ax.set_title(str(freq) + " Hz")
    ax.set_xlabel("time (ms)")
    ax.grid(True)
plt.show()
# 10 ミリ秒の間に見える山の数は、220 Hz で 2 個、440 Hz で 5 個、880 Hz で 9 個
# 周波数が 2 倍になると、山の数もほぼ 2 倍になる（高い音ほど、細かく震えている）
```

10 ミリ秒（0.01 秒）の間に、波は `周波数 × 0.01` 回繰り返します。220 Hz なら 2.2 回、440 Hz なら 4.4 回、880 Hz なら 8.8 回で、ちょうど 2 倍ずつです。山の数がちょうど 2 倍にならないのは、最後の波が途中で切れていて、その山が入ることも、入らないこともあるからです。

### 問2の解答

```python
melody_score = [
    ("ド", 1), ("ミ", 1), ("ソ", 1), ("高ド", 1),
    ("ソ", 1), ("ミ", 1), ("ド", 2),
    ("ソ", 1), ("ミ", 1), ("レ", 1), ("ド", 1),
]     # 8 分音符の合計が 12 個

melody_track = np.zeros(int(RATE * TOTAL))
position = 0
for name, eighths in melody_score:
    add_at(melody_track, make_note_with_length(name, eighths), position * EIGHTH)
    position = position + eighths
display(Audio(melody_track, rate=RATE))

# 音色を、倍音 1 個（サイン波）にして、同じ楽譜を鳴らす
sine_track = np.zeros(int(RATE * TOTAL))
position = 0
for name, eighths in melody_score:
    y = sine(note_freq(name), EIGHTH * eighths)
    y = y * adsr(len(y), attack=0.01, decay=0.08, sustain=0.5, release=0.06)
    add_at(sine_track, y, position * EIGHTH)
    position = position + eighths
display(Audio(sine_track, rate=RATE))
```

音名と長さを変えるだけで、別の曲になります。`make_note_with_length` の中の `harmonics(..., 4)` を `1` にしたものが、2 つ目の音です。サイン波は、素直でやわらかい音です。

### 問3の解答

```python
def semitone_to_freq(n):
    # ラ（440 Hz）から半音 n 個ずれた音の周波数
    return 440 * 2 ** (n / 12)

def major_chord(root, seconds):
    # 根音 root（半音の数）から、長三和音（根音、+4、+7）を作る
    y = np.zeros(int(RATE * seconds))
    for step in [0, 4, 7]:
        y = y + sine(semitone_to_freq(root + step), seconds)
    y = y / 3
    return fade(y, attack=0.01, release=0.05)

roots = [-9, -4, -2, -9]            # ド、ファ、ソ、ド
pieces = []
for r in roots:
    pieces.append(major_chord(r, 0.5))
song = np.concatenate(pieces)
print("長さ:", len(song) / RATE, "秒")
Audio(song, rate=RATE)
```

根音を `-9`（ド）、`-4`（ファ）、`-2`（ソ）として、半音 4 つ上と 7 つ上を足しています。和音を足しすぎて大きくなりすぎないように、3 で割っています。

### 問4の解答

```python
seconds = 1.0
n = int(RATE * seconds)
f = np.linspace(400, 800, n)                 # 各時刻の周波数：400 から 800 へ
phase = 2 * np.pi * np.cumsum(f) / RATE      # 周波数を足し合わせて、角度にする
siren = np.sin(phase)
siren = fade(siren, attack=0.02, release=0.1)
Audio(siren, rate=RATE)
```

周波数が変わる音は、`sin(2π × f(t) × t)` と書いてもうまくいきません。この書き方だと、角度の進む速さが `f(t)` より速くなり（`t` が大きいほど、`f` の増え方の分だけ上乗せされる）、最後は 800 Hz でなく 1200 Hz まで上がってしまいます。各時刻の周波数を足し合わせた**累積和**を角度にすると、ちょうど 400 Hz から 800 Hz へ、なめらかに高くなります。

次の回：第8回「画像で遊ぶ」
