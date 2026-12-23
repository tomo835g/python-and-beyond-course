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

# 教材1「Python」第2部 第3回　ファイルの読み書き

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/1_python/part2/03_files.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- ファイルとパス（ファイルの場所を表す文字列）の考え方が分かり、`open()` と `with` で、テキストファイルを読み書きする
- 文字コード（`encoding`）の指定が必要な理由が分かり、日本語の CSV で文字化けやエラーが出たときに対処する
- `pathlib`、`csv`、`json` の基本を使って、複数のファイルを読み、集計する

## 先に済ませておく回

- 第1部 第3回「変数と型」
- 第1部 第4回「リストとタプル」
- 第1部 第5回「辞書と集合」
- 第1部 第7回「繰り返し」
- 第1部 第8回「関数」
- 第1部 第9回「ライブラリを使う」
- 第1部 第11回「pandas」（最後の「pandas との関係」の節だけで使います）
- 第1部 第13回「エラーの読み方と直し方」（`FileNotFoundError` を見るときに役立ちます）

第2部は、興味のある回だけを読む作りです。この回も、第1部だけを済ませていれば、単独で読めます。

## ファイルとパス

パソコンの中のデータは、ほとんどが**ファイル**に入っています。レポートの文書も、写真も、成績の表（CSV や Excel）もファイルです。ファイルは**フォルダ**（ディレクトリ）の中に整理され、フォルダの中にまたフォルダがあります。

ファイルの場所を文字で表したものを**パス**といいます。たとえば、次のような形です。

```text
/content/lesson_files/memo.txt
```

`/` で区切って、「`content` フォルダの中の `lesson_files` フォルダの中の `memo.txt`」という意味です（Windows のパソコンでは、`C:\Users\...` のように、ドライブの名前から始まり、区切りに `\` を使う形がふつうです）。`/` から始まるパスは、一番上のフォルダからの道のりで、**絶対パス**といいます。`memo.txt` や `lesson_files/memo.txt` のように、`/` から始まらないものは、「今いるフォルダ（カレントフォルダ）から見た道のり」で、**相対パス**といいます。

この回では、ほとんど相対パスを使います。相対パスで書くと、Python は、カレントフォルダから見た場所を探します。Colab では、カレントフォルダは、ふつう `/content` です。なので、`lesson_files/memo.txt` は、`/content/lesson_files/memo.txt` のことになります。

### Colab のファイルの画面

Colab では、画面の左側にあるフォルダのアイコン（見た目は変わることがあります）を押すと、今の Colab の中にあるファイルが見られます。この回で作るファイルも、そこに現れます（画面の更新が必要なことがあります）。

大切なことが 2 つあります。

- Colab の中のファイルは、**実行環境（ランタイム）が切れると、消えます**。しばらく操作しなかったとき、長い時間使い続けたとき、メニューの「ランタイムを接続解除して削除」（名前は変わることがあります）を選んだときなどです。第1部 第11回「pandas」で書き出した CSV も、同じです。残したいファイルは、自分のパソコンにダウンロードするか、次に書く Google ドライブに保存します。なお、「セッションを再起動」（Python だけをやり直す操作。名前は変わることがあります）では、変数は消えますが、ファイルは残ります
- Colab の最初のフォルダには、`sample_data` という見本のフォルダが入っていることがあります。触らなくて大丈夫です

Google ドライブの中のファイルを読み書きしたいときは、Colab に Google ドライブを「つなぐ（マウントする）」ことができます。次のコードは、**この回では実行しません**（自分のドライブへのアクセスの許可を求められるため）。必要になったときに、自分のセルに書き写して使ってください。

```text
from google.colab import drive
drive.mount("/content/drive")

# つないだあとは、ドライブの中のファイルを、次のようなパスで読み書きできる
# /content/drive/MyDrive/フォルダ名/ファイル名
```

つないだあとのパス（`/content/drive/MyDrive/...`）を使う以外は、この回の内容と同じです。

### 作業用のフォルダを作る

この回で作るファイルは、どれも小さいものです。散らからないように、`lesson_files` という専用のフォルダを作って、その中に置きます。`pathlib`（あとで詳しく見ます）の `mkdir` で、フォルダを作ります。

```python
from pathlib import Path

folder = Path("lesson_files")
folder.mkdir(exist_ok=True)     # すでにあってもエラーにしない
print(folder.exists())
```

`exists()` は、「その名前のファイルやフォルダがあるか」を `True` か `False` で返します。左のファイルの画面にも、`lesson_files` が増えているはずです。

## ファイルに書く：open と with

テキストファイルを作ってみます。`open()` でファイルを開き、`write()` で文字を書き込みます。

```python
with open("lesson_files/memo.txt", "w", encoding="utf-8") as f:
    f.write("今日の記録\n")
    f.write("数学を 60 分勉強した\n")

print("書き終わりました")
```

書き方を、1 つずつ見ましょう。

- `open("lesson_files/memo.txt", "w", encoding="utf-8")` は、ファイルを開く命令です。1 つ目はパス、2 つ目は**モード**（読むのか書くのか）、3 つ目は文字コード（あとで説明します）です
- `with ... as f:` は、「開いたファイルを `f` という名前で使い、字下げした部分が終わったら、自動で閉じる」という書き方です。ファイルは、使い終わったら閉じる必要があります。書いた内容は、いったん Python の中にためておかれ、まとめてファイルに書き込まれます。そのため、閉じ忘れると、書いたはずの内容がまだファイルに入っていなかったり、ほかの処理がそのファイルを使えなかったりします。`with` を使えば、字下げした部分の途中でエラーが起きたときも含めて、必ず閉じてくれます。**ファイルを開くときは、いつも `with` を使う**と決めておきましょう
- `f.write("...")` は、文字をファイルに書きます。`print` と違って、**改行は自動では入りません**。改行したいところには、`\n`（改行を表す特別な文字）を自分で書きます

### 読む

作ったファイルを、読んでみます。モード `"r"` は、読む（read）という意味です。

```python
with open("lesson_files/memo.txt", "r", encoding="utf-8") as f:
    text = f.read()      # 全部を、1 つの文字列として読む

print(text)
print(type(text))
print(len(text))
```

`read()` は、ファイルの中身全部を、1 つの文字列（第1部 第3回「変数と型」）として返します。`text` の中の `\n` は、`print` すると本物の改行になって、表示されます。

### やってみよう

`memo.txt` に、もう 1 行（たとえば `英語を 30 分勉強した`）を足して書き直してみましょう。`write` を 1 回増やして、セルをもう一度実行します。ファイルの中身が、どうなるでしょうか。（`"w"` で開き直すと、前の中身は消えて、新しく書き直されます。次の節で、そのことを確かめます）

## モード：r、w、a

`open` の 2 つ目の引数は、ファイルを何に使うかを決めます。

| モード | 意味 | ファイルが無いとき | ファイルがあるとき |
| --- | --- | --- | --- |
| `"r"` | 読む（省略すると、これ） | エラー | そのまま読む |
| `"w"` | 書く | 新しく作る | **中身を全部消して**、最初から書く |
| `"a"` | 書き足す（append） | 新しく作る | 中身は残して、**末尾に足す** |

`"w"` は、既存のファイルを黙って消してしまうので、注意が必要です。大事なファイルの名前を、うっかり `"w"` で開かないようにしましょう。確かめてみます。

```python
# "a" で書き足す
with open("lesson_files/memo.txt", "a", encoding="utf-8") as f:
    f.write("英語を 30 分勉強した\n")

with open("lesson_files/memo.txt", encoding="utf-8") as f:    # モードを省略すると "r"
    print(f.read())
```

3 行になりました（上の「やってみよう」で行を足した人は、そのぶん多くなります）。次に、同じファイルを `"w"` で開いてみます。

```python
with open("lesson_files/memo.txt", "w", encoding="utf-8") as f:
    f.write("やり直し\n")

with open("lesson_files/memo.txt", encoding="utf-8") as f:
    print(f.read())
```

前の 3 行は消えて、「やり直し」の 1 行だけになりました。

## 文字コード（encoding）

コンピュータは、文字を数のならびで記録します。どの文字をどの数にするかの決まりが**文字コード**です。文字コードには種類があり、**書いたときと読むときで違うと、文字化けやエラーになります**。

- **UTF-8**：世界で最もよく使われる文字コード。この教材は、すべて UTF-8 です。Colab や、Python のコード、ウェブ上のデータは、たいてい UTF-8 です
- **Shift_JIS**：日本で古くから使われてきた文字コード。Windows では、これに Windows 独自の文字（`①` など）を足した **cp932** が使われ、Python でも `encoding="cp932"` と書くのがふつうです

`open(..., encoding="utf-8")` と、文字コードを必ず書くことをおすすめします。書かないと、動かす環境によって、読み方が変わるからです。たとえば Colab や Mac では UTF-8 になりますが、日本語の Windows では、Python 3.14 までは cp932 になります（2026 年 10 月に出た Python 3.15 からは、Windows でも UTF-8 になりましたが、古い版の Python もまだ多く使われています）。

### Excel が CSV を保存するとき

表を CSV でやりとりするとき、相手が Excel だと、文字コードでつまずきやすくなります。日本語の Windows の Excel では、保存するときに選ぶ種類によって、文字コードが変わります（Mac の Excel や、Excel の版によって違うことがあります）。

- 「CSV（コンマ区切り）」：cp932 で保存されます
- 「CSV UTF-8（コンマ区切り）」：UTF-8 で保存され、ファイルの先頭に **BOM**（ボム）という、「これは UTF-8 です」という印（3 バイト）が付きます

また、Excel で CSV をダブルクリックして開くとき、BOM の無い UTF-8 のファイルは、cp932 だと思って読まれ、文字化けすることがよくあります。

### cp932 の CSV を読む

日本語の Excel で「CSV（コンマ区切り）」として保存したファイルは cp932 です。それを UTF-8 として読もうとすると、エラーになります。実物がなくても、確かめられます。cp932 で書いたファイルを作って、読んでみましょう。

```python
# 日本語の Excel が「CSV（コンマ区切り）」で保存したのと同じ文字コード（cp932）の CSV を、わざと作る
with open("lesson_files/from_excel.csv", "w", encoding="cp932") as f:
    f.write("名前,点数\n")
    f.write("佐藤,80\n")

print("cp932 で書きました")
```

何も考えずに、UTF-8 で読んでみます。次のセルは**わざとエラーを出します**。

```python tags=["raises-exception"]
with open("lesson_files/from_excel.csv", encoding="utf-8") as f:
    print(f.read())
```

`UnicodeDecodeError` が出ました。「UTF-8 としては読めない並びだった」という意味です。ファイルが壊れているのではなく、**文字コードが違うだけ**です。読むときに、書いたときと同じ文字コードを指定します。

```python
with open("lesson_files/from_excel.csv", encoding="cp932") as f:
    print(f.read())
```

読めました。

反対向きの間違い（UTF-8 のファイルを cp932 で読む）は、もっとやっかいです。エラーにならずに、文字化けした文字列のまま読めてしまうことがあるからです。

```python
# 同じ中身を UTF-8 で書いて、cp932 で読んでみる
with open("lesson_files/utf8.csv", "w", encoding="utf-8") as f:
    f.write("名前,点数\n")
    f.write("佐藤,80\n")

with open("lesson_files/utf8.csv", encoding="cp932") as f:
    print(f.read())
```

エラーは出ずに、意味の分からない文字の並びになりました（中身によっては、エラーになることもあります）。なので、「どの文字コードなのか分からない」日本語のファイルは、まず UTF-8 で読み、エラーになったら cp932 を試す、という順番にします。

### BOM 付きの UTF-8（utf-8-sig）

Excel で「CSV UTF-8」として保存したファイルには、先頭に BOM が付いています。これを `encoding="utf-8"` で読むと、エラーにはなりませんが、BOM が `\ufeff` という見えない文字として、最初の見出しにくっついてしまいます。確かめてみます。`encoding="utf-8-sig"` で書くと、BOM 付きの UTF-8 になります。

```python
with open("lesson_files/from_excel_utf8.csv", "w", encoding="utf-8-sig") as f:
    f.write("名前,点数\n")
    f.write("佐藤,80\n")

with open("lesson_files/from_excel_utf8.csv", encoding="utf-8") as f:
    first_line = f.readline()     # 1 行目だけを読む（あとで詳しく見ます）

print(first_line)
print(repr(first_line))
```

`print` では見えませんが、`repr(...)`（特別な文字も、見える形で表示する関数）で見ると、先頭に `\ufeff` があります。このままだと、見出しが `"名前"` ではなく `"\ufeff名前"` になり、あとで見出しの名前で取り出そうとしたときに、うまくいきません。読むときに `encoding="utf-8-sig"` を指定すると、BOM を取り除いてくれます。BOM が無い、ふつうの UTF-8 のファイルも、そのまま読めます。

```python
with open("lesson_files/from_excel_utf8.csv", encoding="utf-8-sig") as f:
    print(repr(f.readline()))
```

まとめると、次のようになります。

- Excel から来た CSV を読む：まず `encoding="utf-8-sig"`（BOM があってもなくても読める）、`UnicodeDecodeError` になったら `encoding="cp932"`
- Excel で開いてもらう CSV を書く：`encoding="utf-8-sig"`（BOM が付くので、日本語の Excel でダブルクリックしても、文字化けしないことが多い）

### やってみよう

`from_excel.csv` を、`encoding="shift_jis"` でも読んでみましょう。この中身なら、`cp932` と同じ結果になります。ただし、`①` のような Windows 独自の文字は、`shift_jis` では扱えずエラーになるので、ふだんは `cp932` を使います。

## 読み方いろいろ：read、readline、行ごと

ファイルを読む方法は、1 つではありません。行が何行かあるファイルを作って、試します。

```python
with open("lesson_files/fruits.txt", "w", encoding="utf-8") as f:
    f.write("りんご\n")
    f.write("みかん\n")
    f.write("ぶどう\n")
```

### read：全部まとめて 1 つの文字列

```python
with open("lesson_files/fruits.txt", encoding="utf-8") as f:
    text = f.read()

print(repr(text))
```

文字コードの節でも使った `repr(...)` で、`\n` のような特別な文字も、見える形で表示しています。`'りんご\nみかん\nぶどう\n'` と、改行が文字として並んでいます。

### readline：1 行ずつ

```python
with open("lesson_files/fruits.txt", encoding="utf-8") as f:
    first = f.readline()
    second = f.readline()

print(repr(first))
print(repr(second))
```

`readline()` は、呼ぶたびに、次の 1 行を読みます。行の最後の `\n` も付いてきます。

### for で、行ごとに繰り返す

一番よく使うのが、ファイルをそのまま `for` に渡す書き方です（第1部 第7回「繰り返し」）。

```python
with open("lesson_files/fruits.txt", encoding="utf-8") as f:
    for line in f:
        print(line.strip())
```

`line.strip()` は、文字列の前後の空白や改行を取り除くメソッドです。付けないと、`print` が自分で改行を足すため、1 行おきに空行が入ってしまいます。`for` なら 1 行ずつ読むので、大きなファイルでも、一度に全部をメモリに読み込まずに済みます。

行を全部、リストにしたいときは、`read()` の結果を `splitlines()` で分けるのが簡単です。

```python
with open("lesson_files/fruits.txt", encoding="utf-8") as f:
    lines = f.read().splitlines()      # 改行を除いた、行のリスト

print(lines)
print(len(lines))
```

### やってみよう

`fruits.txt` を `"a"` で開いて、`"もも\n"` を足してみましょう。そのあと、`for line in f:` で、行番号付きで表示してみましょう。`for i, line in enumerate(f, start=1):` と書くと、1 から数えた番号 `i` が付きます。

## ファイルが無いとき

存在しないファイルを、読むために開こうとすると、エラーになります（第1部 第13回「エラーの読み方と直し方」）。

```python tags=["raises-exception"]
with open("lesson_files/no_such_file.txt", encoding="utf-8") as f:
    print(f.read())
```

`FileNotFoundError` です。よくある原因は 3 つです。

- ファイルの名前（綴りや拡張子）の間違い
- パスの間違い（フォルダの名前が違う、カレントフォルダが思っていた場所ではない）
- Colab がリセットされて、前に作ったファイルが消えた

まず、ファイルが本当にあるのか、左のファイルの画面か、`Path("名前").exists()` で確かめましょう。エラーが出ても止まらないようにするには、`try` / `except` が使えます（第1部 第13回「エラーの読み方と直し方」）。`try:` の下に字下げして書いた部分を実行してみて、そこで `except` に書いた種類のエラー（ここでは `FileNotFoundError`）が起きたら、止まらずに `except` の下の部分を実行する、という書き方です。

```python
try:
    with open("lesson_files/no_such_file.txt", encoding="utf-8") as f:
        text = f.read()
except FileNotFoundError:
    text = ""
    print("ファイルが無いので、空として扱います")

print(repr(text))
```

## pathlib：パスを扱う

ここまでは、`"lesson_files/memo.txt"` のように、パスを文字列で書いてきました。標準ライブラリの `pathlib` の `Path` を使うと、パスを、**パスという専用の型**で扱えて、確かめたり、作ったり、検索したりが、すっきり書けます。

```python
from pathlib import Path

p = Path("lesson_files") / "memo.txt"     # / でパスをつなぐ
print(p)
print(p.name)       # ファイル名
print(p.stem)       # 拡張子を除いた名前
print(p.suffix)     # 拡張子
print(p.parent)     # 1 つ上のフォルダ
print(p.exists())
```

`/` は、割り算ではなく、パスをつなぐ記号として使えます。`/` や `\` の違いを気にしなくて済むのが、利点です。

### read_text と write_text

小さなテキストファイルなら、`open` を使わず、1 行で読み書きできます。

```python
note = Path("lesson_files") / "note.txt"
note.write_text("メモ 1\nメモ 2\n", encoding="utf-8")     # 書く（"w" と同じ）

print(note.read_text(encoding="utf-8"))
```

`write_text` は `"w"` と同じで、既存の中身は消えます。1 行ずつ処理したいときや、書き足したいときは、`with open(...)` を使います。

### glob：名前の型で、ファイルを探す

`glob` は、`*`（何でも）を使った名前の型に合うファイルを、まとめて探します。

```python
txt_files = sorted(Path("lesson_files").glob("*.txt"))
for path in txt_files:
    print(path)
```

`sorted(...)` を付けているのは、`glob` の結果の並び順が、環境によって違うことがあるからです。`*.txt` は「`.txt` で終わる名前のもの全部」という意味です。`glob("*")` なら、フォルダの中のすべてです。

### mkdir と exists

フォルダを作るのが `mkdir` です。`exist_ok=True` で、すでにあってもエラーにしません。`parents=True` を付けると、途中のフォルダもまとめて作ります。

```python
Path("lesson_files/sub/deep").mkdir(parents=True, exist_ok=True)
print(Path("lesson_files/sub/deep").exists())
print(Path("lesson_files/memo.txt").is_file())     # ファイルか
print(Path("lesson_files/sub").is_dir())           # フォルダか
```

### やってみよう

`Path("lesson_files").glob("*")` で、今あるものの一覧を表示してみましょう。`.name` を付けて、名前だけを出してみましょう。

## csv モジュール：表のデータを読み書きする

CSV は、「コンマ（`,`）で区切って、1 行が 1 件」のデータを入れた、テキストファイルです。Excel でも開けて、データのやりとりによく使われます。`split(",")` でも分けられますが、**値の中にコンマや改行が入っている場合**（`"東京, 千代田区"` のような）に、うまくいきません。標準ライブラリの `csv` モジュールは、そうしたところも正しく扱います。

### csv.writer：書く

```python
import csv

rows = [
    ["名前", "学部", "点数"],
    ["佐藤", "文学部", 80],
    ["鈴木", "理学部", 72],
    ["田中", "文学部", 65],
]

with open("lesson_files/scores.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerows(rows)     # 行のリストを、まとめて書く

print(Path("lesson_files/scores.csv").read_text(encoding="utf-8"))
```

`newline=""` は、「改行を勝手に変換しない」という指定です。`csv` モジュールは、行の終わりの記号を自分で書くので、`open` の側で変換されると困ります。付けないと、Windows では、行の間に空行が入ってしまいます（Colab では見た目は変わりませんが、どこでも動くように付けておきます）。読むときも、値の中の改行を正しく扱うために付けるよう、Python の説明書（公式ドキュメント）で勧められています。`writer.writerow(行)` は 1 行、`writer.writerows(行のリスト)` は、複数行を書きます。

### csv.reader：読む

```python
with open("lesson_files/scores.csv", encoding="utf-8", newline="") as f:
    reader = csv.reader(f)
    for row in reader:
        print(row)
```

1 行が、**文字列のリスト**になって出てきます。数に見える `80` も、読み込むと文字列 `"80"` です。足し算するには、`int(...)` で整数にする必要があります（第1部 第3回「変数と型」）。

```python
with open("lesson_files/scores.csv", encoding="utf-8", newline="") as f:
    reader = csv.reader(f)
    header = next(reader)        # 最初の 1 行（見出し）だけを先に取り出す
    total = 0
    for row in reader:           # 残りの行
        total += int(row[2])

print(header)
print(total)
```

`next(reader)` は、「次の 1 行を取り出す」関数です。見出しの行を読み飛ばすのによく使います。`row[2]` のような番号での指定は、列の順番が変わると壊れます。

### csv.DictReader：見出しの名前で読む

`DictReader` は、1 行目の見出しを列の名前にして、1 行を**辞書**（第1部 第5回「辞書と集合」）として返します。

```python
with open("lesson_files/scores.csv", encoding="utf-8", newline="") as f:
    for row in csv.DictReader(f):
        print(row["名前"], row["点数"])
```

`row["点数"]` のように、名前で取り出せるので、列の順番が変わっても動きます。学部ごとの平均を出してみます。

```python
sums = {}
counts = {}

with open("lesson_files/scores.csv", encoding="utf-8", newline="") as f:
    for row in csv.DictReader(f):
        faculty = row["学部"]
        sums[faculty] = sums.get(faculty, 0) + int(row["点数"])
        counts[faculty] = counts.get(faculty, 0) + 1

for faculty in sums:
    print(faculty, sums[faculty] / counts[faculty])
```

`sums.get(faculty, 0)` は、辞書にその名前が無いときは `0` を返す書き方です（第1部 第5回「辞書と集合」）。最初のうちは、「最初は 0 から数え始める」ためのものと読んでください。

### csv.DictWriter：辞書で書く

```python
people = [
    {"name": "佐藤", "age": 19},
    {"name": "鈴木", "age": 20},
]

with open("lesson_files/people.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "age"])
    writer.writeheader()           # 見出しの行を書く
    writer.writerows(people)

print(Path("lesson_files/people.csv").read_text(encoding="utf-8"))
```

### やってみよう

`people` に 1 人足して、書き直してみましょう。`scores.csv` を `csv.DictReader` で読んで、点数が 70 以上の人の名前だけを表示してみましょう。

## json：入れ子のデータを、そのまま保存する

CSV は、行と列の「表」には向きますが、「1 人に、複数の科目の点数がある」のような、入れ子になったデータには向きません。そういうデータの保存には、**JSON** という形式がよく使われます。見た目は、Python の辞書とリストにそっくりです。標準ライブラリの `json` で、辞書やリストを、そのまま書き出し・読み込みできます。

```python
import json

data = {
    "name": "佐藤",
    "scores": {"数学": 80, "英語": 72},
    "clubs": ["テニス", "写真"],
}

with open("lesson_files/student.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=2)

print(Path("lesson_files/student.json").read_text(encoding="utf-8"))
```

- `json.dump(データ, ファイル)` は、Python のデータを、JSON の形式で、ファイルに書きます
- `ensure_ascii=False` は、日本語を、そのままの文字で書くための指定です。付けないと、`"\u4f50\u85e4"` のような、読めない並びになります。ファイルを読み直せば元に戻りますが、人が読むときに困ります
- `indent=2` は、見やすいように、字下げを付けて書く指定です

読み込みは、`json.load` です。

```python
with open("lesson_files/student.json", encoding="utf-8") as f:
    loaded = json.load(f)

print(loaded["name"])
print(loaded["scores"]["英語"])
print(loaded == data)       # 元と同じか
```

元の辞書と同じものが、読み込まれました。JSON は、辞書・リスト・文字列・数・`True`/`False`・`None` のような、基本のデータだけを保存できます。ファイルでなく文字列で扱いたいときは、`json.dumps(データ)`（文字列にする）と `json.loads(文字列)`（文字列から戻す）が使えます。

```python
text = json.dumps({"x": 1, "y": [2, 3]})
print(text)
print(type(text))
print(json.loads(text)["y"])
```

注意点が 1 つあります。タプル（第1部 第4回「リストとタプル」）は、JSON にはリストとして保存されるので、読み戻すとリストになります。また、辞書のキーは、文字列になります（`{1: "a"}` のキー `1` は、読み戻すと `"1"` です）。

### やってみよう

`data` に、`"age": 19` を足して、書き直してみましょう。`ensure_ascii=False` を外すと、ファイルの中身がどう変わるか、見比べてみましょう。

## pandas との関係

第1部 第11回「pandas」で、`pd.read_csv` と `to_csv` を使いました。表の形のデータなら、pandas のほうが、ずっと短く書けて、数値への変換や集計も楽です。

```python
import pandas as pd

df = pd.read_csv("lesson_files/scores.csv")
print(df)
print(df.groupby("学部")["点数"].mean())
```

`pd.read_csv` は、数に見える列を、自動で数にしてくれます。`csv` モジュールでは、自分で `int(...)` を書きました。ふつうに表を分析するなら、pandas を使うのがおすすめです。

では、`csv` モジュールは、いつ使うのでしょうか。

- 行を 1 つずつ処理して、条件に合うものだけ使いたい、ごく小さな処理（pandas を読み込むほどでもない）
- 行の形がそろっていない、見出しの前に説明の行がある、というような、不規則なファイルを、1 行ずつ読んで直したい
- pandas が入っていない環境で動かすプログラム

pandas でも、文字コードの問題は同じです。Excel の日本語 CSV は、`pd.read_csv("ファイル名", encoding="cp932")` と指定すると読めます。

```python
df_excel = pd.read_csv("lesson_files/from_excel.csv", encoding="cp932")
print(df_excel)
```

書き出しも、`df.to_csv("名前.csv", index=False, encoding="utf-8-sig")` のように、同じ `encoding` で指定します。

## 実例：複数の記録ファイルを、まとめて集計する

3 日分の勉強の記録が、それぞれ別のファイルに入っているとします。これを全部読んで、科目ごとの勉強時間を合計します。データは、その場で作った疑似データです。

まず、3 日分のファイルを作ります。1 日ごとに、CSV のファイルを 1 つ作る、という想定です。

```python
import csv
import json
from pathlib import Path

log_dir = Path("lesson_files/study_log")
log_dir.mkdir(parents=True, exist_ok=True)

daily = {
    "2026-11-02": [("数学", 60), ("英語", 45)],
    "2026-11-03": [("数学", 90), ("実験", 120)],
    "2026-11-04": [("英語", 30), ("数学", 75), ("英語", 50)],
}

for day, items in daily.items():
    with open(log_dir / f"{day}.csv", "w", encoding="utf-8", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["subject", "minutes"])
        writer.writerows(items)

for path in sorted(log_dir.glob("*.csv")):
    print(path.name)
```

`log_dir / f"{day}.csv"` のように、パスの `/` と、f文字列（第1部 第3回「変数と型」）を組み合わせています。次に、`glob` でファイルを全部探して、順に読み、科目ごとに合計します。

```python
totals = {}          # 科目 → 合計の分
days_count = 0       # 読んだファイルの数

for path in sorted(log_dir.glob("*.csv")):
    days_count += 1
    with open(path, encoding="utf-8", newline="") as f:
        for row in csv.DictReader(f):
            subject = row["subject"]
            totals[subject] = totals.get(subject, 0) + int(row["minutes"])

print(f"{days_count} 日分を読みました")
for subject, minutes in sorted(totals.items()):
    print(f"{subject}：{minutes} 分")
```

最後に、集計の結果を JSON で保存して、読み直せることを確かめます。

```python
summary = {"days": days_count, "totals": totals}

summary_path = Path("lesson_files/summary.json")
with open(summary_path, "w", encoding="utf-8") as f:
    json.dump(summary, f, ensure_ascii=False, indent=2)

print(summary_path.read_text(encoding="utf-8"))

with open(summary_path, encoding="utf-8") as f:
    print(json.load(f)["totals"]["数学"])
```

同じことを pandas でやるなら、`pd.concat` で、複数の表を縦につなげる方法があります。`pd.concat([pd.read_csv(p) for p in paths])` のように書き、そのあと `groupby` します（`[... for p in paths]` は、リストを作る短い書き方です）。

```python
import pandas as pd

paths = sorted(log_dir.glob("*.csv"))
all_logs = pd.concat([pd.read_csv(p) for p in paths], ignore_index=True)
print(all_logs.groupby("subject")["minutes"].sum())
```

`csv` モジュールで書いた結果と、同じ合計になります。ファイル作りに使った `lesson_files` は、いつでも、左のファイルの画面から消せます。消さなくても、ランタイムがリセットされれば、自然に消えます。

## 例題

### 問1

`lesson_files/hello.txt` というファイルを作って、次の 3 行を書き込んでください。そのあと、読み直して、**行ごとに行番号を付けて**（`1: こんにちは` のように）表示してください。

```text
こんにちは
Python を勉強中です
ファイルの読み書きを練習しています
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python でテキストファイルに 3 行書いて、読み直して行番号を付けて表示したいです。答えは言わずに、使う関数のヒントを 1 つだけください。」

### 問2

問1の `hello.txt` に、`"a"` モードで 1 行（`追記しました`）を足してください。そのあと、`Path` の `read_text` で全体を読み、行の数を表示してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、すでにあるテキストファイルの末尾に 1 行足す方法と、行数を数える方法を知りたいです。答えのコードは書かずに、モードの選び方のヒントだけください。」

### 問3

次の辞書のリストを、`lesson_files/books.csv` に、`csv.DictWriter` で書き出してください。そのあと、`csv.DictReader` で読み直して、**値段（`price`）が 1000 円以上の本のタイトルだけ**を表示してください。

```python
books = [
    {"title": "Python 入門", "price": 1800},
    {"title": "統計のはなし", "price": 950},
    {"title": "実験ノートの書き方", "price": 1200},
    {"title": "英語の辞書", "price": 780},
]
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「csv.DictWriter で辞書のリストをファイルに書いて、csv.DictReader で読み直す手順を、答えのコードなしで、箇条書きで教えてください。読み直した値が文字列になる点も注意として入れてください。」

### 問4

`lesson_files/shop/` というフォルダを作り、その中に `mon.json`、`tue.json`、`wed.json` の 3 つのファイルを作ってください。それぞれ、その日の売上を、`{"day": "月", "sales": {"コーヒー": 12, "紅茶": 5}}` のような形で書きます（数は自分で決めてかまいません。品目は、3 日とも同じにします）。そのあと、`glob` で 3 つのファイルを全部読み、品目ごとの、3 日間の合計を表示してください。日本語が、そのままの文字で保存されるようにしてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、フォルダの中の複数の JSON ファイルを全部読んで、同じキーの値を合計したいです。答えは言わずに、手順を 4 つくらいに分けて教えてください。」

## この回のポイント

- ファイルは、`with open(パス, モード, encoding="utf-8") as f:` で開く。`with` を使えば、自動で閉じる。モードは、読む `"r"`、書く `"w"`（**既存の中身は消える**）、足す `"a"`。Colab の中のファイルは、ランタイムがリセットされると消える
- 日本語の Excel の CSV は、cp932 か BOM 付きの UTF-8 のことが多い。まず `encoding="utf-8-sig"` で読み、`UnicodeDecodeError` になったら `encoding="cp932"` で読む。Excel に渡す CSV は `utf-8-sig` で書く。`pathlib` の `Path` は、パスの確認・作成・検索（`exists`、`mkdir`、`glob`）に便利
- 表なら `csv`（行ごとに処理）や pandas の `read_csv`、入れ子のデータなら `json`（`ensure_ascii=False` で日本語をそのまま保存）。ふつうの表の分析は、pandas が楽

## 解答

### 問1の解答

```python
lines = ["こんにちは", "Python を勉強中です", "ファイルの読み書きを練習しています"]

with open("lesson_files/hello.txt", "w", encoding="utf-8") as f:
    for line in lines:
        f.write(line + "\n")

with open("lesson_files/hello.txt", encoding="utf-8") as f:
    for i, line in enumerate(f, start=1):
        print(f"{i}: {line.strip()}")
```

`write` は改行を自動では付けないので、`line + "\n"` で改行を足しています。読むときは、`for i, line in enumerate(f, start=1)` で、1 から数えた番号を付けます。`line.strip()` で、行末の改行を取り除いて、表示しています。

### 問2の解答

```python
with open("lesson_files/hello.txt", "a", encoding="utf-8") as f:
    f.write("追記しました\n")

text = Path("lesson_files/hello.txt").read_text(encoding="utf-8")
print(len(text.splitlines()))
```

`"a"` なら、前の 3 行が残ったまま、末尾に足されます。全部で 4 行になります。`"w"` で開いてしまうと、前の 3 行が消えるので、注意してください。

### 問3の解答

```python
books = [
    {"title": "Python 入門", "price": 1800},
    {"title": "統計のはなし", "price": 950},
    {"title": "実験ノートの書き方", "price": 1200},
    {"title": "英語の辞書", "price": 780},
]

with open("lesson_files/books.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["title", "price"])
    writer.writeheader()
    writer.writerows(books)

with open("lesson_files/books.csv", encoding="utf-8", newline="") as f:
    for row in csv.DictReader(f):
        if int(row["price"]) >= 1000:     # 読み込んだ値は文字列なので int にする
            print(row["title"])
```

`Python 入門`、`実験ノートの書き方` の 2 冊が出ます。読み込んだ `row["price"]` は、`"1800"` のような文字列なので、そのまま `>= 1000` と比べると、エラーになります。`int(...)` で整数にしてから比べます。

### 問4の解答

```python
import json
from pathlib import Path

shop = Path("lesson_files/shop")
shop.mkdir(parents=True, exist_ok=True)

week = {
    "mon": {"day": "月", "sales": {"コーヒー": 12, "紅茶": 5}},
    "tue": {"day": "火", "sales": {"コーヒー": 8, "紅茶": 7}},
    "wed": {"day": "水", "sales": {"コーヒー": 15, "紅茶": 3}},
}

for name, data in week.items():
    with open(shop / f"{name}.json", "w", encoding="utf-8") as f:
        json.dump(data, f, ensure_ascii=False)

totals = {}
for path in sorted(shop.glob("*.json")):
    with open(path, encoding="utf-8") as f:
        day_data = json.load(f)
    for item, count in day_data["sales"].items():
        totals[item] = totals.get(item, 0) + count

print(totals)
```

この数の場合、コーヒーが `35`、紅茶が `15` になります。ファイルを作る部分は、`dict.items()` で、名前と中身を順に取り出して、1 つずつ `json.dump` しています。読む部分は、`glob` で見つけたファイルを 1 つずつ `json.load` し、`sales` の辞書の品目ごとに、`totals` へ足しています。

次の回：第4回「便利な標準ライブラリ」
