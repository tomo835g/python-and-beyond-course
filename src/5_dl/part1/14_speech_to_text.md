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

# 教材5「ディープラーニングの基本と AI の使い方」第1部 第14回　音声を文字にする

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part1/14_speech_to_text.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 音が、**数の並び**（波形）として表されることを、NumPy で音を作って確かめられる。**サンプリング周波数**が何を表すかを説明できる
- 音を**スペクトログラム**（時間ごとの、音の高さの成分の図）に直して、図から読み取れる。音声認識のモデルが、どんな形の入力を受け取るかを説明できる
- 学習済みの小さな音声認識モデルで、音を文字にできる。うまくいかない場合（雑音・速さ・固有名詞・音のない入力）を、実際に動かして見分けられる

## 先に済ませておく回

- 教材1 第1部 第8回「関数」
- 教材1 第1部 第10回「NumPy」
- 教材1 第1部 第12回「グラフ」
- 教材5 第1部 第9回「学習済みモデルを使う」
- 教材5 第1部 第13回「Transformer の考え方」

第9回「学習済みモデルを使う」では、ほかの人が学習させたモデルを、自分のデータに使いました。この回も同じです。ほかの人が作った音声認識のモデルを、`transformers` の `pipeline`（前処理から後処理までを1つにまとめた部品）で動かします。中身は、第13回「Transformer の考え方」で見た Transformer が土台です。

文章の次は、**音**です。音は、画像や文章と同じく、最後は数の並びになります。まず音の正体を見て、そのあと、声を文字にするモデルを動かして、得意なことと苦手なことを確かめます。

大規模な言語モデルの仕組みは、第15回「大規模言語モデルの仕組み」で扱います。この回の音声認識モデルも、文字を1つずつ作っていきますが、その話は一言だけにします。

計算はすべて CPU で終わります（最初に、モデルのダウンロードに少し時間がかかります）。

## 準備

```python
!pip install matplotlib-fontja espeakng-loader
```

`espeakng-loader` は、**eSpeak NG**（イースピーク・エヌジー）という、文字を読み上げる声を作る（**音声合成**）無料の道具を、`pip` で入れられるようにまとめた部品です。この回では、**外のサービスに文章を送らず、自分の計算機の中だけで**音声を作るために使います。

```python
import numpy as np
import matplotlib.pyplot as plt
import matplotlib_fontja   # グラフで日本語を表示するため
from scipy import signal
from IPython.display import Audio
import transformers
from transformers import pipeline, WhisperFeatureExtractor

transformers.logging.set_verbosity_error()   # 毎回出る注意書き（警告）を表示しない
rng = np.random.default_rng(0)   # 乱数を固定する
```

`transformers.logging.set_verbosity_error()` は、`transformers` が文字起こしのたびに出す、長い英語の注意書き（警告）を出さないようにする行です。警告はエラーではなく、結果には影響しません。

`Audio(音の数の並び, rate=...)` は、Colab の画面に再生ボタンを出します。スピーカーかイヤホンで、聞いてみてください（音が出ない環境でも、動作は同じです）。

## 音は数の並びになる

音は、空気の振動です。マイクは、その振動の強さを、電気の強さに変えます。計算機は、その強さを、**一定の時間ごと**に測って、数の並びにします。この測る作業を**サンプリング**、1秒間に測る回数を**サンプリング周波数**と呼びます（単位は Hz、ヘルツ）。CD は 44100 Hz、電話は 8000 Hz ほどです。この回では、音声認識でよく使う **16000 Hz**（1秒に16000回）を使います。

NumPy で、**ラ**の音（440 Hz、1秒間に440回振動する音）を作ってみます。`np.sin` は、教材1 第1部 第12回「グラフ」で使ったものです。

```python
sr = 16000                             # サンプリング周波数（1秒に測る回数）
t = np.arange(sr) / sr                 # 0 秒から 1 秒まで、1/16000 秒ごとの時刻
tone = 0.3 * np.sin(2 * np.pi * 440 * t)   # 440 Hz の正弦波。0.3 は音の大きさ

print(len(tone))
print(tone[:5])
Audio(tone, rate=sr)
```

1秒の音が、16000個の数の並びです。波形を、最初の 0.01 秒だけ描いてみます。

```python
plt.figure(figsize=(6, 2.5))
plt.plot(t[:160] * 1000, tone[:160])
plt.xlabel("時刻（ミリ秒）")
plt.ylabel("振れ幅")
plt.title("440 Hz の音の波形（最初の 0.01 秒）")
plt.show()
```

0.01 秒の間に、波がおよそ4.4回繰り返しています（440 Hz なので、1秒に440回、0.01 秒なら4.4回です）。**周波数が大きいほど、高い音**になります。

サンプリング周波数にも、限りがあります。1秒に16000回しか測らないので、その半分の 8000 Hz より高い音は、数の並びでは正しく表せません（教科書では**ナイキスト周波数**と呼ばれます）。音声認識で 16000 Hz を使うのは、人の声の大事な部分が、8000 Hz までに入っているからです。

### やってみよう

周波数を、`880`（1オクターブ上のラ）に変えて、波形と音がどう変わるか見てみましょう。

```python
tone_high = 0.3 * np.sin(2 * np.pi * 880 * t)

plt.figure(figsize=(6, 2.5))
plt.plot(t[:160] * 1000, tone_high[:160])
plt.xlabel("時刻（ミリ秒）")
plt.show()
Audio(tone_high, rate=sr)
```

## 音を重ねる

実際の音は、いろいろな高さの音が**重なった**ものです。数の並びどうしを**足す**と、音が重なります。

```python
chord = 0.2 * np.sin(2 * np.pi * 440 * t) + 0.2 * np.sin(2 * np.pi * 660 * t)   # 440 Hz と 660 Hz

plt.figure(figsize=(6, 2.5))
plt.plot(t[:480] * 1000, chord[:480])
plt.xlabel("時刻（ミリ秒）")
plt.title("440 Hz と 660 Hz を足した波形（最初の 0.03 秒）")
plt.show()
Audio(chord, rate=sr)
```

波形は複雑な形になって、元の2つの音が、見ただけでは分かりません。声は、もっと多くの高さの音が重なり、しかも時間とともに変わります。そこで、「**どの高さの音が、どれだけ含まれているか**」を、時間ごとに調べて、図にします。

## スペクトログラム：音を、時間と高さの図にする

短い時間（ここでは 512 点、約 0.03 秒）ごとに区切って、その中に含まれる音の高さの成分を調べます（**フーリエ変換**という計算です。中身は、この回では使うだけにします）。時間を横、高さ（周波数）を縦、強さを色にした図が、**スペクトログラム**です。`scipy.signal.spectrogram` で作れます。

まず、高さが 200 Hz から 3000 Hz へ、2秒かけて上がっていく音（`signal.chirp`）で、図の見方を確かめます。

```python
t2 = np.arange(2 * sr) / sr
sweep = 0.3 * signal.chirp(t2, f0=200, f1=3000, t1=2)   # 200 Hz から 3000 Hz へ上がる音

f, tt, S = signal.spectrogram(sweep, fs=sr, nperseg=512)
print(S.shape)   # （周波数の数, 時間の数）

plt.figure(figsize=(6, 3))
plt.pcolormesh(tt, f, 10 * np.log10(S + 1e-10), shading="auto")   # 強さを対数（デシベル）にして色で表す
plt.xlabel("時刻（秒）")
plt.ylabel("周波数（Hz）")
plt.title("だんだん高くなる音のスペクトログラム")
plt.colorbar(label="強さ（dB）")
plt.show()
Audio(sweep, rate=sr)
```

右上がりの線が、音がだんだん高くなる様子を表しています。`S.shape` の1つ目は周波数の数、2つ目は時間の数です。`plt.pcolormesh(横の値, 縦の値, 2次元の配列)` は、2次元の配列の値を、色のついたマス目で描く関数です（`shading="auto"` は、マス目の位置を自動で合わせる指定です）。`10 * np.log10(...)` で対数にするのは、強さの違いが大きすぎて、そのままでは色の差が見えないからです。

### やってみよう

上の `chord`（440 Hz と 660 Hz を足した音）のスペクトログラムを、同じ形で描いてみましょう。波形では見分けにくかった2つの音が、図ではどう見えるでしょうか。

```python
f, tt, S = signal.spectrogram(chord, fs=sr, nperseg=512)

plt.figure(figsize=(6, 3))
plt.pcolormesh(tt, f, 10 * np.log10(S + 1e-10), shading="auto")
plt.ylim(0, 1500)
plt.xlabel("時刻（秒）")
plt.ylabel("周波数（Hz）")
plt.show()
```

## 声を作って、図にする

声のスペクトログラムも見たいのですが、ネットから音声を勝手に取ってくると、使ってよい条件が分からなくなります。そこで、この回では、**自分で作る**ことにします。`espeakng-loader` を使って、文字を読み上げる音声を作る関数 `speak` を用意します。

下のコードは、音声合成の部品を呼び出すための部分で、読めなくても大丈夫です（使い方は、次のセルの `speak(文, 声, 速さ)` だけ分かれば進めます）。

```python
import ctypes
import espeakng_loader

_lib = ctypes.CDLL(espeakng_loader.get_library_path())   # Mac 用・Linux（Colab）用のどちらでも、部品の場所はここから取る
_lib.espeak_Synth.argtypes = [ctypes.c_char_p, ctypes.c_size_t, ctypes.c_uint, ctypes.c_int,
                              ctypes.c_uint, ctypes.c_uint, ctypes.c_void_p, ctypes.c_void_p]
_Callback = ctypes.CFUNCTYPE(ctypes.c_int, ctypes.POINTER(ctypes.c_short), ctypes.c_int, ctypes.c_void_p)
SYNTH_RATE = _lib.espeak_Initialize(2, 0, espeakng_loader.get_data_path().encode(), 0)   # 作られる音のサンプリング周波数
if SYNTH_RATE <= 0:
    raise RuntimeError("音声合成の準備に失敗しました")
_chunks = []

def _collect(wav, n, events):
    if wav and n > 0:
        _chunks.append(np.ctypeslib.as_array(wav, (n,)).copy())
    return 0

_callback = _Callback(_collect)
_lib.espeak_SetSynthCallback(_callback)

def speak(text, voice="en", speed=175):
    """文を読み上げた音を、16000 Hz の数の並び（-1〜1）で返す。voice は "en"（英語）か "ja"（日本語）"""
    _chunks.clear()
    if _lib.espeak_SetVoiceByName(voice.encode()) != 0:
        raise ValueError(f"声 {voice} が見つかりません")
    _lib.espeak_SetParameter(1, speed, 0)          # 1 は「速さ」。1分間の語数のめやす
    data = text.encode("utf-8")
    _lib.espeak_Synth(data, len(data) + 1, 0, 0, 0, 1, None, None)
    _lib.espeak_Synchronize()
    if not _chunks:
        raise RuntimeError("音が作られませんでした")
    wave = np.concatenate(_chunks).astype(np.float32) / 32768
    return signal.resample_poly(wave, 16000, SYNTH_RATE).astype(np.float32)   # 16000 Hz に直す

print("作られる音の元のサンプリング周波数：", SYNTH_RATE)
```

作られる音は、そのままだと 22050 Hz です。最後の `signal.resample_poly` で、音声認識で使う 16000 Hz に直しています（点の数を、16000 / 22050 倍に作り直す計算です）。`np.concatenate([配列1, 配列2, …])` は、いくつかの配列を、順につないで1つの配列にする関数です。

このセルは、Mac で動かして確かめました。Colab（Linux）向けに配られている部品も、中のライブラリとデータの置き場所が同じ作りになっていることは確かめましたが、Colab の上で実際に動かしての確認は、まだしていません。このセルでエラーが出たら、エラーの文をそのまま AI に見せて、原因を聞いてみてください。

英語の文を読み上げさせて、聞いてみます。

```python
text_en = "The weather is nice today, so I will take a walk in the park."
voice_en = speak(text_en)

print(len(voice_en), "点", round(len(voice_en) / 16000, 2), "秒")
Audio(voice_en, rate=16000)
```

機械的な声ですが、読めます（声の細かな揺れは、実行のたびに少し違うことがあります。そのため、このあとの文字起こしの結果も、本文に書いたものと、少し違うことがあります）。波形とスペクトログラムを並べて描きます。

```python
def show_voice(wave, title=""):
    """波形（上）とスペクトログラム（下）を描く"""
    fig, axes = plt.subplots(2, 1, figsize=(7, 5), sharex=True)
    axes[0].plot(np.arange(len(wave)) / 16000, wave)
    axes[0].set_ylabel("振れ幅")
    axes[0].set_title(title)
    f, tt, S = signal.spectrogram(wave, fs=16000, nperseg=512)
    axes[1].pcolormesh(tt, f, 10 * np.log10(S + 1e-10), shading="auto", vmin=-100)
    axes[1].set_ylabel("周波数（Hz）")
    axes[1].set_xlabel("時刻（秒）")
    plt.tight_layout()
    plt.show()

show_voice(voice_en, "英語の合成音声")
```

波形からは、音の大きさの変化や、言葉の切れ目（振れ幅がほぼ 0 の所）は分かりますが、どの高さの音が含まれているかは分かりません。スペクトログラムでは、横縞のような模様（声の高さの成分）が、時間とともに動いているのが分かります。声を文字にする、とは、この模様を読み取る作業です。

## 音声認識のモデルは、何を受け取るか

この回で使うモデルは、`openai/whisper-tiny` です。Whisper（ウィスパー）は、OpenAI が公開した音声認識モデルで、`tiny`（「極小」の意味）は、いちばん小さいものです。パラメータは約3800万個です。まず、このモデルが受け取る入力の形を見ます。

```python
extractor = WhisperFeatureExtractor.from_pretrained("openai/whisper-tiny")
features = extractor(voice_en, sampling_rate=16000, return_tensors="np")["input_features"]
print(features.shape)
```

`(1, 80, 3000)` は、「音声1つ、80個の周波数の帯、3000個の時刻」です。モデルは、音の数の並びを**そのまま**ではなく、**メルスペクトログラム**という図に直して受け取ります。先ほどのスペクトログラムとの違いは2つです。

- 周波数を、人の耳の感じ方に合わせて並べ直した、80個の帯にまとめる（**メル尺度**。人の耳は、低い音の違いには敏感で、高い音の違いには鈍いので、低い方を細かく、高い方を粗くまとめます）
- 時間は 0.01 秒（160 点）ごと。モデルは、30秒分の長さに決まっているので、足りない分は 0 でうめる（3000 × 0.01 秒 = 30 秒）

声のある部分だけを、図にします。`features[0, :, :n_frames]` は、3次元の配列から「1つ目の音声の、80個の帯すべての、最初の `n_frames` 個の時刻」を取り出す書き方です。

```python
n_frames = len(voice_en) // 160    # 0.01 秒ごとの時刻の数

plt.figure(figsize=(7, 3))
plt.imshow(features[0, :, :n_frames], origin="lower", aspect="auto", extent=[0, n_frames / 100, 0, 80])
plt.xlabel("時刻（秒）")
plt.ylabel("メルの帯（低い音 → 高い音）")
plt.title("モデルが受け取る入力（対数メルスペクトログラム）")
plt.colorbar()
plt.show()
```

`plt.imshow` で描くと、ふつうは配列の0行目が上に来ますが、`origin="lower"` で低い音（0番目の帯）を下にし、`extent=[左, 右, 下, 上]` で、軸の目盛りを秒と帯の番号に合わせています。

このあとの処理は、第13回「Transformer の考え方」で見た仕組みです。この図を Transformer が読み（BERT 型のように、前後の両方を見ます）、別の Transformer が、読んだ結果と、1つ前までに作った文字を見ながら、**文字（トークン）を1つずつ**作っていきます。次の文字を、それまでの文字から決めていく作り方です（GPT 型と同じで、第15回「大規模言語モデルの仕組み」で扱います）。

## 文字にしてみる

`pipeline` に、仕事の名前（`"automatic-speech-recognition"`、自動音声認識）とモデルの名前を渡します。第9回「学習済みモデルを使う」のように、初めて使うときは、モデルがダウンロードされます。

```python
asr = pipeline("automatic-speech-recognition", model="openai/whisper-tiny")

def transcribe(wave, language="en", model=None):
    """16000 Hz の音の数の並びを、文字にして返す"""
    model = model or asr
    out = model({"raw": wave, "sampling_rate": 16000},
                generate_kwargs={"language": language, "task": "transcribe", "max_new_tokens": 60})
    return out["text"].strip()

print(transcribe(voice_en))
```

`model = model or asr` は、`model` を渡さなかったとき（`None` のとき）は `asr` を使う、という書き方です。`out["text"].strip()` の `.strip()` は、文字列の前後の空白を取り除きます。`language` は、何語で話しているかの指定です（`"en"` は英語、`"ja"` は日本語）。`task="transcribe"` は「聞こえた言葉を、そのまま文字にする」の指定です。`max_new_tokens=60` は、作る文字（トークン）の数の上限で、あとで見る「同じ言葉の繰り返し」を、長くなりすぎる前に止めるために付けています。

元の文は `The weather is nice today, so I will take a walk in the park.` でした。動作確認では、元の文のとおりに文字になりました。自分の画面の出力も、元の文と見比べてください。

次は、日本語です。日本語の読み上げ（`"ja"`）を作って、聞いて、文字にします。この合成音声は、漢字まじりの文だと読み間違えやすいので、ひらがなで書いた文を読ませます。

```python
text_ja = "きょうは てんきが いいので、こうえんを さんぽします。"
voice_ja = speak(text_ja, voice="ja", speed=150)

print(round(len(voice_ja) / 16000, 2), "秒")
print(transcribe(voice_ja, language="ja"))
Audio(voice_ja, rate=16000)
```

日本語は、英語より間違いが増えます。同じ文を、サイズが約2倍の `whisper-base` でも試してみます（`tiny` より大きいモデルです）。

```python
asr_base = pipeline("automatic-speech-recognition", model="openai/whisper-base")
print(transcribe(voice_ja, language="ja", model=asr_base))
```

動作確認では、`tiny` は `きょうは天気がいのね、これをサウコフいます。`、`base` は `よんはぜんぴがいので、お礼をさうぽきます。` で、`base` のほうが元の文に近くなる、とは言えませんでした。モデルを大きくしても、完璧にはなりません。どこまでがモデルの力不足で、どこからが、音声合成の声の不自然さによるものかは、この実験だけでは分けられません。

### やってみよう

ひらがなで、自分で考えた日本語の文を作り、`speak(..., voice="ja", speed=150)` で読ませて、`tiny` と `base` の両方で文字にしてみましょう。どちらが近いか、どこが違うかを見てください。

```python
my_text = "あしたは としょかんが ごぜん くじに あきます。"
my_voice = speak(my_text, voice="ja", speed=150)
print("tiny:", transcribe(my_voice, language="ja"))
print("base:", transcribe(my_voice, language="ja", model=asr_base))
```

## うまくいかない場合

音声認識は、いつもうまくいくわけではありません。うまくいかない場合を知っておくと、結果を鵜呑みにしないで済みます。4つ、実際に起こしてみます。

### 雑音が多いとき

きれいな声に、ランダムな雑音を足して、聞こえにくくします。`rng.standard_normal(個数)` は、平均が 0、ばらつきの大きさ（標準偏差）が 1 の、正規分布の乱数を作ります（教材1 第1部 第12回「グラフ」の `rng.normal` と同じ種類の乱数です）。それに `level` を掛けて、雑音の大きさを変えます。足す雑音の大きさを変えて、結果を比べます。

```python
print("声の振れ幅（標準偏差）：", round(float(voice_en.std()), 3))

for level in [0.0, 0.05, 0.2, 0.5]:
    noisy = voice_en + level * rng.standard_normal(len(voice_en)).astype(np.float32)
    print(f"雑音 {level}：", transcribe(noisy)[:100])
```

声の振れ幅（標準偏差、約 0.1）に対して、動作確認では、雑音 `0.05` で、数語が聞き違いになりました。`0.2` では、元の文とは違う文になり、`0.5` では、同じ言い回しの繰り返しになりました（`[:100]` は、長い出力を最初の100文字だけにする書き方です。上限の `max_new_tokens=60` がなければ、さらに長く続くことがあります）。雑音が大きくなるほど、元の文からはずれ、ときには関係のない文が出てくる、という傾向を見てください。

聞いてみましょう。

```python
Audio(voice_en + 0.2 * rng.standard_normal(len(voice_en)).astype(np.float32), rate=16000)
```

### 速すぎる、遅すぎるとき

読み上げの速さ（`speed`）を変えて、同じ文を文字にします。

```python
text_card = "Please bring your student card and a pen to the exam."
for speed in [120, 175, 260]:
    wave = speak(text_card, speed=speed)
    print(f"速さ {speed}（{len(wave) / 16000:.1f} 秒）：", transcribe(wave))
```

動作確認では、速さ `120` でも `and a` が `under` になるなどの聞き違いがあり、`175` と `260` では、後ろの言葉が、元の文とはかなり違う言葉になりました。ただし、どの速さで正解になるかは、この合成音声の癖にもよるので、「この速さが良い」とは言えません。人の早口や、ゆっくりした話し方でも、同じことが起こりえます。

### 固有名詞や、聞き慣れない言葉

人の名前、地名、製品名、専門用語は、ふだんの文章に出てくる回数が少なく、間違いやすくなります。

```python
names = "Please send the report to Doctor Nakamura at Kyoto before Friday."
print(transcribe(speak(names)))
print(transcribe(speak(names), model=asr_base))
```

動作確認では、`tiny` では、`Nakamura` や `Kyoto` が `Hakam Yolabat` や `Kaoto` のような、読みの近い別の言葉になりました。`base` では、名前も合っていました（`Doctor` は `Dr` に変わっています）。名前は、前後の言葉から予想しにくく、ふだんの文章に出てくる回数も少ないので、小さなモデルでは間違えやすいのだと考えられます。ただし、大きいモデルなら必ず合う、というわけではありません。固有名詞が大事な文章（議事録の名前など）では、人の目で確かめる必要があります。

### 音がない、声ではない音（幻の文字起こし）

最も気をつけたいのは、**話していない音から、文字が出てくる**ことです。3秒間の無音（0 だけの並び）を、日本語として文字にします。

```python
silence = np.zeros(3 * 16000, dtype=np.float32)
print(repr(transcribe(silence, language="ja")))
```

`repr(文字列)` は、文字列を引用符 `'…'` つきで表示します。もし何も出てこなかった（空の文字列だった）ときでも、`''` と表示されるので、見分けられます。

何も話していないのに、動作確認では `ご視聴ありがとうございました` という、もっともらしい言葉が出てきました。Whisper を発表した論文には、声の無い部分では「声が無い」という印を出すようにも学習させた、と書かれています。それでも、この回のような使い方（`pipeline` の既定の設定）では、無音から文字が出てきました。動画の字幕にありそうな決まり文句が出てくることがあり、学習に、そうした音声と字幕の組が含まれていたためではないか、と言われています（これは推測で、この回の実験だけでは、理由は確かめられません）。

ただし、これは**この回の小さなモデルと、この設定での**動作確認の結果です。モデルの大きさや、バージョンによって、出てくる言葉は変わります。大事なのは、出力が文字になっていても、**元の音に声があったとは限らない**ことです。

```python
print(repr(transcribe(0.1 * rng.standard_normal(4 * 16000).astype(np.float32), language="en")))
```

雑音だけを入れても、動作確認では、同じ言い回しを繰り返す英語の文が出てきました。

## 使うときの注意

音声認識は、便利な反面、使い方に気をつけることが多い道具です。

**1. 録音には、相手の同意が要る。** 友人との会話、授業中の先生の声、アルバイト先の客の声など、人の声を録音して文字にするときは、**録音してよいか、相手に確かめます**。授業の録音は、先生や大学の決まりを確かめます。録音する権利や、文字にしたものを人に見せてよいかは、国や場面で違います。迷ったら、先に聞くのが安全です。

**2. 声と文字には、個人情報が含まれる。** 名前、住所、病気や家族の話などが、声に入っていることがあります。声そのものも、個人を見分ける情報です。クラウドの文字起こしサービスに送ると、音声が相手の会社のサーバーに渡ります。この回の方法は、モデルを自分のパソコンや Colab の中に持ってきて動かすので、音声を、このモデルの作り手に送ってはいません（Colab 自体は、Google のサービスです。入れてはいけない音声を、Colab に上げてよいかも、同じ目で確かめます）。

**3. モデルの使える条件を、確かめる。** 第9回「学習済みモデルを使う」で見たとおり、学習済みモデルには、使える範囲が決まっています。`openai/whisper-tiny` と `openai/whisper-base` の Hugging Face のページ（モデルカード）には、動作確認の時点で、ライセンスは Apache-2.0 と書かれていました。声を作るのに使った eSpeak NG は、GPL-3.0 というライセンスで配られている無料の道具です。授業や自分の勉強で動かすのとは別に、サービスに組み込むなどのときは、そのときのモデルカードを読み直しましょう。

**4. 文字になった結果を、そのまま信じない。** この回で見たとおり、聞き違い、固有名詞の間違い、幻の文字起こしがあります。重要な内容（議事録、証言、引用）は、音を聞き直して確かめます。

## 実例：読み上げた「お知らせ」を、文字にして確かめる

大学の授業で、先生が口頭でお知らせをする場面を考えます。英語のお知らせを作って、文字にし、**元の文と照らして、どれだけ合っているか**を測ります。元の文が分かっているので、正しさを数にできます。

```python
notice = ("Class will start at ten o'clock. "
          "Please bring your notebook and a pen. "
          "The report is due next Friday.")

def words_of(text):
    """文を、小文字の単語のリストにする（記号は取り除く）"""
    cleaned = "".join(ch.lower() if ch.isalnum() or ch == " " else " " for ch in text)
    return cleaned.split()

def match_rate(reference, hypothesis):
    """元の文の単語のうち、文字にした結果にも出てくるものの割合（語の順番は見ない、ざっくりした値）"""
    ref = words_of(reference)
    hyp = set(words_of(hypothesis))
    return sum(w in hyp for w in ref) / len(ref)

voice_notice = speak(notice)
result = transcribe(voice_notice)
print("元の文  ：", notice)
print("文字起こし：", result)
print("合っていた単語の割合：", round(match_rate(notice, result), 2))
```

`words_of` の中の `"".join(… for ch in text)` は、`text` の1文字ずつについて、英字か数字（`ch.isalnum()`）か空白ならそのまま小文字（`ch.lower()`）にし、それ以外（記号）は空白に置きかえて、つなぎ直す書き方です。`.split()` は、文字列を空白で区切って、単語のリストにします。`match_rate` の `set(…)` は集合（教材1 第1部 第5回「辞書と集合」）、`sum(w in hyp for w in ref)` は、「`w` が `hyp` に入っているか」の `True`（1 と数える）と `False`（0 と数える）を足して、入っていた単語の数を数える書き方です。

動作確認では、`ten` が `10` になり、`due` が `new` になって、割合は `0.9` でした。出力を、元の文と見比べてください。数字（`ten`）が `10` になるなど、**意味は同じで、書き方が違う**ものは、この測り方では「間違い」と数えられてしまいます。この割合は、ざっくりしためやすで、本格的に測るときは、**単語誤り率**（WER）という、語の順番や抜けまで数える指標を使います（この回では扱いません）。

もう1つ、文と文の間に、長い無音（3秒）をはさんだ場合を見ます。話の間の無音に、文字が出てくるかを調べます。

```python
pause = np.zeros(3 * 16000, dtype=np.float32)    # 3秒の無音
voice_with_pause = np.concatenate([speak("Class will start at ten o'clock."), pause,
                                   speak("Please bring your notebook and a pen.")])
print(transcribe(voice_with_pause))
```

動作確認では、無音の部分には何も出ず、前後の2文が文字になりました。ただし、前の節で見たように、無音から言葉が出ることもあるので、実際の録音を文字にするときは、無音や雑音の部分の出力にも気をつけます。

## 例題

### 問1（コードを少し変える）

サンプリング周波数 `8000` Hz で、**2秒**の、`330` Hz の音を作ってください。点の数がいくつになるかを、`len()` で調べ、その点の数と、1秒の音（16000 Hz）の点の数との関係を、一言で説明してください。

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。NumPy で、サンプリング周波数が違う音を作るときに、時刻の並び `t` をどう作ればいいか、考え方だけ知りたいです」

```python
# ここに書いてみよう
```

### 問2（コードを少し変える）

次の文を、速さ `120`、`175`、`260` で読み上げさせ、それぞれ文字にして、元の文と見比べてください。`room` の番号を、どう文字にしているかに注目します。

```python
exam = "The test will take place in room three fourteen on Monday morning."
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。`for` で複数の速さを順に試して、結果を表示するには、どう書けばいいでしょうか」

```python
# ここに書いてみよう
```

### 問3（自分で書く）

実例で作った `match_rate` を使って、雑音の大きさを `0.0`、`0.03`、`0.06`、`0.1`、`0.15` と変えたときの、合っていた単語の割合を調べてください。`rng` で雑音を作って、`speak(exam)` の音に足します。すべての雑音について調べたあと、割合が `0.7` 以上だった雑音のうち、最大のものを表示してください（1つもなければ「なし」と表示）。

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。ループの途中の結果を、あとで使うために、リストにためておく書き方を知りたいです」

```python
# ここに書いてみよう
```

## この回のポイント

- 音は、一定の時間ごとに測った**数の並び**で、1秒に測る回数が**サンプリング周波数**。音声認識では 16000 Hz がよく使われ、モデルには、**メルスペクトログラム**（時間ごとの、音の高さの成分の図）の形で渡る
- 学習済みの音声認識モデルは、`pipeline` で数行で動かせる。ただし、**雑音・速さ・固有名詞・無音**で、間違えたり、話していない文字を出したりする。文字になっていても、そのまま信じない
- 声の録音と文字起こしには、**相手の同意、個人情報、モデルの使える条件**の確認が要る

## 解答

### 問1の解答

```python
sr8 = 8000
t8 = np.arange(2 * sr8) / sr8                  # 2 秒分の時刻
tone8 = 0.3 * np.sin(2 * np.pi * 330 * t8)

print(len(tone8))
print(len(tone))
```

点の数は、「サンプリング周波数 × 秒数」で決まります。`8000` Hz の2秒なので `16000` 点で、偶然、16000 Hz の1秒（`tone` の `16000` 点）と同じ数です。点の数が同じでも、時刻の間隔が違うので、`Audio(tone8, rate=sr8)` と `Audio(tone, rate=sr)` で、再生される時間は違います（`rate` を間違えると、音の高さと長さが変わります）。

### 問2の解答

```python
exam = "The test will take place in room three fourteen on Monday morning."
for speed in [120, 175, 260]:
    wave = speak(exam, speed=speed)
    print(f"速さ {speed}：", transcribe(wave))
```

動作確認では、速さ `120` と `175` では `room 314` と数字になり、`260` では `room 340` になって、`test` も `best` に聞き違えていました。`room three fourteen` が、`room 314` のような数字になっているか、別の言葉になっているかを、見比べます。`314` は、意味は合っていても、元の文の綴り（`three fourteen`）とは違うので、**何をもって正解とするか**は、使う場面で決める必要があります。速さによる違いが出た場合も、出なかった場合も、この1文だけで「この速さが良い」とは言えません。

### 問3の解答

```python
rates = []
for level in [0.0, 0.03, 0.06, 0.1, 0.15]:
    voice = speak(exam)
    noisy = voice + level * rng.standard_normal(len(voice)).astype(np.float32)
    rate = match_rate(exam, transcribe(noisy))
    rates.append((level, rate))
    print(level, round(rate, 2))

good = [level for level, rate in rates if rate >= 0.7]
print("0.7 以上だった雑音の最大：", max(good) if good else "なし")
```

動作確認では、雑音 `0.0` でも割合が `0.83` までで、`1.0` にならないのは、`three fourteen` が `314` と文字になる（元の文と綴りが違う）ためです。`0.7` 以上だった最大の雑音は、`0.03` でした（声の揺れによって、環境ごとに少し変わります）。雑音を足すたびに、`rng` が次の乱数を使うので、このコードを2回続けて動かすと、2回目は違う雑音になり、結果も少し変わります。雑音の大きさと、割合の関係は、**1回の実験で決めない**ことが大切です。確かめるなら、雑音を作り直して何回か繰り返し、割合の平均を見ます。

次の回：第15回「大規模言語モデルの仕組み」
