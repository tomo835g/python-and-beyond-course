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

# 教材1「Python」第2部 第2回　日付と時刻

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/1_python/part2/02_datetime.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- `datetime` モジュールで、日付や時刻を、文字列ではなく「日付そのもの」として扱う
- 「あと何日」「10 日後は何曜日」のような日付の計算と、日付どうしの比較、並べ替えをする
- 日付と文字列を、`strftime` と `strptime` で、思い通りの書式に相互変換する
- タイムゾーン（時間帯）の違いに気をつけ、pandas の表にある日付を月ごとに集計する

## 先に済ませておく回

- 第1部 第3回「変数と型」
- 第1部 第4回「リストとタプル」
- 第1部 第5回「辞書と集合」
- 第1部 第6回「条件分岐」
- 第1部 第7回「繰り返し」
- 第1部 第8回「関数」
- 第1部 第9回「ライブラリを使う」
- 第1部 第11回「pandas」（最後の「pandas の日付」の節だけで使います）

第2部は、興味のある回だけを読む作りです。この回も、第1部だけを済ませていれば、単独で読めます。

## 日付は、文字列ではなく「日付」として扱う

`"2026-12-01"` は、見た目は日付ですが、Python から見ると、ただの文字の並びです（第1部 第3回「変数と型」）。文字列のままだと、「この日の 30 日後は？」「どちらが先？」といった計算ができません。

```python
a = "2026-12-01"
b = "2026-01-15"
print(a + b)       # 足すと、ただつながるだけ
print(a > b)       # 比べるのは、文字の順番
```

Python には、日付を表すための専用の型が用意されています。標準ライブラリの `datetime` モジュールです（第1部 第9回「ライブラリを使う」で、`import` の使い方を見ました）。この回では、次の 3 つを使います。

|  型  | 表すもの | 例 |
| --- | --- | --- |
| `date` | 日付（年・月・日） | 2026 年 12 月 1 日 |
| `datetime` | 日付と時刻 | 2026 年 12 月 1 日 9 時 30 分 |
| `timedelta` | 時間の長さ（差） | 30 日、2 時間 |

## date：日付を作る

```python
from datetime import date

d = date(2026, 12, 1)    # 年、月、日の順に書く
print(d)
print(type(d))
print(d.year, d.month, d.day)
```

`d.year` のように、日付から、年・月・日を取り出せます。存在しない日付は、エラーになります。

```python tags=["raises-exception"]
date(2026, 2, 30)
```

`ValueError` が出ました。2 月 30 日は無いので、Python は受け付けません。「うるう年かどうか」のような面倒なことも、Python が知っています。

```python
print(date(2024, 2, 29))   # 2024 年はうるう年なので、2 月 29 日がある
```

### やってみよう

自分の誕生日（でも、好きな日付でもかまいません）で `date(...)` を作り、`.year`、`.month`、`.day` を表示してみましょう。`date(2025, 2, 29)` が、エラーになることも確かめてみましょう。

## datetime：日付と時刻

時刻まで扱うときは `datetime` を使います。紛らわしいのですが、モジュール（ライブラリ）の名前も `datetime`、その中にある型の名前も `datetime` で、同じ名前です。`from datetime import datetime` は、「`datetime` モジュールから、`datetime` 型を取り出す」という意味です。

```python
from datetime import datetime

dt = datetime(2026, 12, 1, 9, 30, 15)   # 年、月、日、時、分、秒
print(dt)
print(dt.hour, dt.minute, dt.second)
print(dt.date())    # 日付の部分だけを取り出す
```

秒を省くと、秒は 0 になります。

### 「今」を取る：now と today

今の日付や時刻は、`datetime.now()` や `date.today()` で取れます。

```python
now = datetime.now()
today = date.today()
print(type(now), type(today))
```

実行した時刻によって結果が変わるので、ここでは、型だけを表示しました。自分のセルで `print(now)` を実行して、見てみてください。

**注意：Colab の「今」は、日本時間ではありません。** Colab は、協定世界時（UTC。日本の時刻より 9 時間遅れています）で動いていることが多く、その場合、`datetime.now()` は、日本の時刻より 9 時間前の時刻を返します。日本の朝 8 時には、Colab の `date.today()` は、まだ「昨日」です。詳しくは、後の「タイムゾーン」の節で見ます。

この教材では、結果を毎回同じにするために、これ以降の例では、`now()` ではなく、決めた日付を使います。

### やってみよう

`now.year` や `now.weekday()` を表示してみましょう。`weekday()` は、後で説明します。

## timedelta：時間の長さ

`timedelta` は、「30 日」「2 時間」のような、時間の**長さ**を表す型です。日付に足したり引いたりできます。

```python
from datetime import timedelta

d = date(2026, 12, 1)
print(d + timedelta(days=30))     # 30 日後
print(d - timedelta(days=1))      # 1 日前
print(d + timedelta(weeks=2))     # 2 週間後
```

月末をまたいでも、年をまたいでも、正しく計算されます。

`timedelta` には、`days`、`weeks`、`hours`、`minutes`、`seconds` などが使えます。**`months` や `years` はありません**。1 か月の長さは、月によって違うからです。「1 か月後」を求めたいときは、後の節で、別の方法を見ます。

### 2 つの日付の差

日付から日付を引くと、`timedelta` になります。

```python
start = date(2026, 4, 1)
end = date(2026, 12, 1)

diff = end - start
print(diff)
print(type(diff))
print(diff.days)       # 日数だけを整数で取り出す
```

`diff.days` で、日数が整数として取れます。「今日から締め切りまであと何日」のような計算は、これでできます。

```python
deadline = date(2027, 1, 31)
print((deadline - date(2026, 12, 1)).days)
```

`datetime` 同士の差も `timedelta` です。この場合は、秒まで含みます。

```python
t1 = datetime(2026, 12, 1, 9, 0)
t2 = datetime(2026, 12, 1, 17, 45)
span = t2 - t1
print(span)
print(span.total_seconds() / 3600)   # 全体を時間の単位で
```

`.days` は「日」の部分だけ、`.total_seconds()` は「全体を秒にした値」を返します。時間の長さを、時間や分で知りたいときは、`total_seconds()` を使うのが確実です。

### やってみよう

2026 年 12 月 1 日の、100 日後はいつでしょうか。また、2027 年の元日（`date(2027, 1, 1)`）まで、あと何日でしょうか。

## 曜日

`weekday()` は、曜日を数字で返します。月曜日が 0、日曜日が 6 です。

```python
d = date(2026, 12, 1)
print(d.weekday())
```

数字では分かりにくいので、日本語の曜日の一覧を作って、番号で引くのが定番です（第1部 第4回「リストとタプル」のインデックスです）。

```python
days_jp = ["月", "火", "水", "木", "金", "土", "日"]
print(days_jp[d.weekday()])

for i in range(5):
    day = d + timedelta(days=i)
    print(day, days_jp[day.weekday()])
```

`isoweekday()` というメソッドもあり、こちらは月曜日が 1、日曜日が 7 です。どちらを使ったか、間違えないようにしましょう。

### やってみよう

2026 年 12 月 25 日は、何曜日でしょうか。自分の誕生日が、今年は何曜日かも調べてみましょう。

## 日付と文字列の変換：strftime と strptime

日付を、`2026年12月01日` のような好みの書式の文字列にしたり、逆に、文字列から日付を作ったりしたいことがよくあります。

### 日付 → 文字列：strftime

`strftime`（string format time）は、日付を、指定した書式の文字列にします。書式は、`%` の付いた記号を使って書きます。

```python
dt = datetime(2026, 12, 1, 9, 5, 7)

print(dt.strftime("%Y-%m-%d"))
print(dt.strftime("%Y年%m月%d日"))
print(dt.strftime("%H:%M:%S"))
print(dt.strftime("%Y/%m/%d %H:%M"))
```

よく使う記号は、次の通りです。

| 記号 | 意味 | `2026-12-01 09:05:07` の場合 |
| --- | --- | --- |
| `%Y` | 西暦 4 桁 | `2026` |
| `%y` | 西暦下 2 桁 | `26` |
| `%m` | 月（2 桁） | `12` |
| `%d` | 日（2 桁） | `01` |
| `%H` | 時（24 時間制、2 桁） | `09` |
| `%M` | 分（2 桁） | `05` |
| `%S` | 秒（2 桁） | `07` |
| `%A` | 曜日の名前（英語） | `Tuesday` |
| `%a` | 曜日の略称（英語） | `Tue` |
| `%B` | 月の名前（英語） | `December` |
| `%j` | 年の初めから数えた日（1 月 1 日が 001） | `335` |

```python
print(dt.strftime("%A, %B %d"))
print(dt.strftime("%j"))
```

`%M`（分）と `%m`（月）は、大文字小文字で意味が違います。間違えやすいので、注意してください。

`strftime` と似たものとして、f文字列（第1部 第3回「変数と型」）の中で、書式を指定する方法もあります。

```python
print(f"{dt:%Y年%m月%d日}")
```

### 文字列 → 日付：strptime

`strptime`（string parse time）は、逆に、文字列を読み取って `datetime` にします。**文字列の形に合わせた書式を、第 2 引数で教える**必要があります。

```python
text = "2026/12/01 09:30"
dt = datetime.strptime(text, "%Y/%m/%d %H:%M")
print(dt)
print(type(dt))
```

書式が文字列の形と合わないと、エラーになります。

```python tags=["raises-exception"]
datetime.strptime("2026-12-01", "%Y/%m/%d")
```

`ValueError` で、「書式に合わない」と言われました。区切りが `-` なのに、書式で `/` を指定したからです。

日付だけが欲しいときは、`.date()` を付けます。

```python
d = datetime.strptime("2026年12月1日", "%Y年%m月%d日").date()
print(d)
```

`%m` や `%d` は、`1` のような 1 桁の数も受け付けます。読み取るときは、そこまで厳しくありません。

`2026-12-01` のように、年・月・日をハイフンで区切った形（ISO 形式といいます）の場合は、もっと簡単な方法もあります。

```python
print(date.fromisoformat("2026-12-01"))
print(date(2026, 12, 1).isoformat())
```

### やってみよう

`"2026-07-04"` を `date` にして、`strftime` で `7月4日` のような形（月と日だけ）の文字列にしてみましょう。0 を付けない `7` にするのは、少し面倒です。`date` の `.month` と `.day` を、f文字列（第1部 第3回「変数と型」）に埋め込むのが簡単です。

## 比べる、並べ替える

`date` や `datetime` は、`<`、`>`、`==` で比べられます。早い日付が、小さい値です。

```python
a = date(2026, 12, 1)
b = date(2027, 1, 15)

print(a < b)
print(a == date(2026, 12, 1))
print(max(a, b))
```

リストの並べ替え（`sorted`）や、最大・最小（`max`、`min`）も、そのまま使えます。日付を文字列のまま並べ替えると、`"2026-9-5"` と `"2026-10-1"` のように、桁数が違うとき順番が狂います。日付にしておけば、安全です。

```python
dates_text = ["2026-10-1", "2026-9-5", "2026-12-24"]
print(sorted(dates_text))      # 文字として並べると、9 月が一番後ろに来てしまう

dates = [datetime.strptime(s, "%Y-%m-%d").date() for s in dates_text]
for x in sorted(dates):
    print(x)
```

`[... for s in ...]` は、リストを作る短い書き方（内包表記。第1部 第7回「繰り返し」）です。ここでは、「`dates_text` の 1 つ 1 つを日付にしたリストを作る」と読んでください。

### 期間に入っているかを調べる

```python
term_start = date(2026, 9, 21)
term_end = date(2027, 1, 31)

target = date(2026, 12, 24)
print(term_start <= target <= term_end)
```

`a <= x <= b` と、数学の式のように書けます（第1部 第6回「条件分岐」で見た `60 <= score < 70` と同じ書き方です）。

## 日付を計算する：実用的なテクニック

### 来週の同じ曜日、次の月曜日

「来週の同じ曜日」は、`timedelta(days=7)` を足すだけです。「次の月曜日」は、`weekday()` を使って求めます。月曜日が 0 なので、今の曜日の番号を 7 から引くと、次の月曜までの日数になります。

```python
d = date(2026, 12, 1)           # 火曜日（weekday は 1）
days_ahead = 7 - d.weekday()
print(d + timedelta(days=days_ahead))
```

2026 年 12 月 7 日の月曜日が出ます。`d` が月曜日のときは `7 - 0 = 7` なので、翌週の月曜日になります。

### 月の最初の日、最後の日

月末は、月によって違います。「来月の 1 日の、1 日前」が、今月の最終日です。

```python
d = date(2026, 2, 10)
first = d.replace(day=1)                  # 日だけ 1 に置き換える
next_first = date(2026, 3, 1)             # 来月の 1 日（この例では決め打ち）
last = next_first - timedelta(days=1)
print(first, last)
```

`replace` は、日付の一部分だけを置き換えた、新しい日付を返すメソッドです。元の `d` は変わりません。

標準ライブラリの `calendar` モジュールを使うと、月の日数がすぐ分かります。`monthrange` の `[1]` が、その月の日数です（`[0]` は、その月の 1 日の曜日の番号です）。

```python
import calendar

print(calendar.monthrange(2026, 2)[1])   # 2026 年 2 月の日数
print(calendar.monthrange(2024, 2)[1])   # 2024 年 2 月の日数（うるう年）
```

### 「1 か月後」は自分で決める

`timedelta` に `months` が無いのは、「1 月 31 日の 1 か月後」が、決まらないからです（2 月 31 日は無い）。次のような関数（第1部 第8回「関数」）を作って、「その月の最終日を超えたら、最終日にする」のように、自分で決めます。

```python
def add_months(d, n):
    """日付 d の n か月後を返す。その月に同じ日が無ければ、月末にする。"""
    total = d.year * 12 + (d.month - 1) + n     # 月を通し番号にする
    year, month = divmod(total, 12)             # 12 で割って、年と月に戻す
    month += 1
    last_day = calendar.monthrange(year, month)[1]
    return date(year, month, min(d.day, last_day))

print(add_months(date(2026, 1, 31), 1))
print(add_months(date(2026, 11, 15), 3))
```

関数の最初の行の `"""..."""` は、関数の説明を書いておくための文字列で、動きには関係しません。`divmod(a, b)` は、`a` を `b` で割った商と余りを、まとめて返す関数です（`divmod(24316, 12)` は `(2026, 4)`）。月を「年 × 12 + (月 - 1)」の通し番号にしておくと、`n` を足した後、12 で割った商が年、余りに 1 を足したものが月になります。

AI に、「Python で、日付の n か月後を求めたい」と聞くと、`dateutil` というライブラリの `relativedelta` を教えてくれることがあります。それを使うのも一つの方法です。ここでは、考え方を見るために、自分で書きました。

## タイムゾーン（時間帯）に気をつける

ここまでの `datetime` は、「どこの時刻か」（タイムゾーン）の情報を持っていませんでした。このような日時を「ナイーブ（naive）」な日時、タイムゾーンの情報を持つ日時を「アウェア（aware）」な日時といいます。世界には時差があるので、時刻を正確に扱うには、タイムゾーンが必要です。標準ライブラリの `zoneinfo` を使います。

```python
from zoneinfo import ZoneInfo

tokyo = ZoneInfo("Asia/Tokyo")
utc = ZoneInfo("UTC")

meeting = datetime(2026, 12, 1, 9, 0, tzinfo=tokyo)   # 東京の 12 月 1 日 9 時
print(meeting)
print(meeting.astimezone(utc))                          # 同じ瞬間を、UTC で表す
print(meeting.astimezone(ZoneInfo("America/New_York")))
```

日本時間の朝 9 時は、UTC では、同じ日の 0 時です。日本の朝 8 時なら、UTC では前の日の 23 時になります。`astimezone` は、「同じ瞬間を、別のタイムゾーンの表し方に直す」メソッドです。`+09:00` のような末尾は、UTC との差（9 時間進んでいる）を表します。

### Colab での落とし穴

`datetime.now()` は、タイムゾーンの情報を持たない（ナイーブな）、その環境の時刻を返します。Colab のように UTC で動いている環境では、UTC の時刻です。日本時間にしたいときは、タイムゾーンを指定します。こうすると、タイムゾーンの情報を持つ日時になります。

```python
now_tokyo = datetime.now(tokyo)
print(now_tokyo.tzinfo)         # 日本時間で、今を取っている
print(now_tokyo.utcoffset())    # UTC との差（9 時間）
```

結果の見た目は、実行するたびに変わらない部分だけを表示しました。`print(now_tokyo)` で、今の日本時間が見られます。**日本の「今日」を知りたいときは、`datetime.now(tokyo).date()` と書く**のが安全です。

また、**タイムゾーンの情報を持つ `datetime` と、持たない `datetime` は、引き算や大小の比較（`<` など）ができません**。

```python tags=["raises-exception"]
meeting - datetime(2026, 12, 1, 8, 0)
```

`TypeError` になりました。どちらかに合わせる必要があります（なお、`==` で比べたときはエラーにならず、いつも `False` になります）。この教材のような、日本の日付だけを扱うときは、タイムゾーンなしの `date` で通すのが、いちばん簡単です。

## pandas の日付

第1部 第11回「pandas」で、表（`DataFrame`）を扱いました。表の日付の列も、文字列のままだと、計算できません。`pd.to_datetime` で、日付の型に変えます。

```python
import pandas as pd

df = pd.DataFrame({
    "date": ["2026-04-03", "2026-04-20", "2026-05-02", "2026-05-15", "2026-05-30", "2026-06-10"],
    "minutes": [60, 90, 45, 120, 30, 75],
})
print(df.dtypes)                      # date は文字列（str か object と表示される）

df["date"] = pd.to_datetime(df["date"])
print(df.dtypes)                      # datetime64[...] になった
```

`date` の列の型は、文字列のときは、pandas のバージョンによって `str` か `object` と表示されます（第1部 第11回「pandas」）。日付の型にした後は `datetime64[ns]` や `datetime64[us]` のように表示されます。`[ ]` の中は時刻の細かさの単位で、バージョンによって違いますが、どちらも日付と時刻の型です。

日付の型にすると、`.dt` という入り口から、年・月・曜日などを取り出せます。

```python
df["month"] = df["date"].dt.month
df["weekday"] = df["date"].dt.day_of_week    # 月曜日が 0（Python 標準の weekday と同じ）
print(df)
```

月ごとの合計は、第1部 第11回「pandas」の `groupby` で出せます。

```python
print(df.groupby("month")["minutes"].sum())
```

年をまたぐデータでは、`month` だけだと、別の年の同じ月が混ざります。年と月の組にするには、`dt.to_period("M")` を使います。

```python
df["ym"] = df["date"].dt.to_period("M")
print(df.groupby("ym")["minutes"].sum())
```

日付どうしの引き算も、列全体にできます。

```python
df["days_from_first"] = (df["date"] - df["date"].min()).dt.days
print(df[["date", "days_from_first"]])
```

`pd.to_datetime` は、`"2026/04/03"` のような別の区切りも読めます。ただし、列の中で書き方がそろっていないとエラーになったり、`"04/03/2026"` のような形で月と日を取り違えたりすることがあります。確実にしたいときは、`format="%Y-%m-%d"` のように、`strptime` と同じ書式を指定します。

### やってみよう

上の `df` で、曜日ごとの勉強時間の合計（`groupby("weekday")`）を出してみましょう。

## 実例：勉強記録の集計と、締め切りまでの計算

文字列の勉強記録から、(1) 日付ごとの記録を作り、(2) 連続して勉強した日数を調べ、(3) 提出期限までの日数を出します。データは、その場で作った疑似データです。

```python
records = [
    "2026/11/02,数学,60",
    "2026/11/03,英語,45",
    "2026/11/04,数学,90",
    "2026/11/07,実験,120",
    "2026/11/08,英語,30",
    "2026/11/09,数学,75",
    "2026/11/10,英語,50",
]

# (1) 文字列を、日付と数字に直して、辞書のリストにする
study = []
for line in records:
    date_text, subject, minutes = line.split(",")
    study.append({
        "date": datetime.strptime(date_text, "%Y/%m/%d").date(),
        "subject": subject,
        "minutes": int(minutes),
    })

print(study[0])
```

`line.split(",")` は、文字列を `,` のところで切り分けて、リストにするメソッドです（`"2026/11/02,数学,60".split(",")` は `["2026/11/02", "数学", "60"]`）。それを `date_text, subject, minutes` の 3 つの変数に、順に分けて入れています。

```python
# (2) 連続して勉強した日数の最長記録を調べる
dates = sorted([item["date"] for item in study])   # 日付だけのリストを作って並べ替える

longest = 1
current = 1
for prev, curr in zip(dates, dates[1:]):         # 隣り合う 2 つの日付を順に取る
    if (curr - prev).days == 1:                  # 翌日なら、連続している
        current += 1
    else:
        current = 1
    longest = max(longest, current)

print("最長の連続日数：", longest)
```

`zip` は、2 つのリストを並べて、1 つずつ組にして取り出す関数です（第1部 第7回「繰り返し」の `for` と組み合わせました）。`dates[1:]` は、先頭を 1 つ飛ばしたリストなので、「前の日」と「次の日」の組が作れます。

```python
# (3) レポートの提出期限までの日数と、期限の曜日
report_deadline = date(2026, 11, 20)
last_study = dates[-1]
days_jp = ["月", "火", "水", "木", "金", "土", "日"]

remain = (report_deadline - last_study).days
print(f"提出期限は {report_deadline:%Y年%m月%d日}（{days_jp[report_deadline.weekday()]}曜日）")
print(f"最後に勉強した日から、あと {remain} 日です")

# 期限の 7 日前に、ひとまず下書きを仕上げる予定にする
draft = report_deadline - timedelta(days=7)
print("下書きの目標日：", draft, days_jp[draft.weekday()])
```

最後に、pandas で、曜日ごとの勉強時間を出してみます。

```python
df2 = pd.DataFrame(study)
df2["date"] = pd.to_datetime(df2["date"])
df2["weekday"] = df2["date"].dt.day_of_week.map(lambda i: days_jp[i])
print(df2.groupby("weekday")["minutes"].sum())
```

`lambda i: ...` は、短い関数をその場で書く書き方です（第1部 第8回「関数」の「その場で書く短い関数：lambda」）。`.map(...)` は、列の値の 1 つ 1 つに、その関数を当てはめるメソッドです。ここでは、曜日の番号を、日本語の曜日に直しています。

結果の並び順が「土、日、月、水、火」と、曜日の順になっていないことに気づいたでしょうか。`groupby` は、グループの名前（ここでは「月」「火」などの文字）の順に並べるので、文字の並び順になります。曜日の順にしたいときは、番号のまま `groupby` してから、表示のときに日本語に直すのが簡単です。

## 例題

### 問1

2026 年 12 月 1 日から、ちょうど 45 日後の日付と、その曜日（日本語）を表示してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python で、ある日付の 45 日後の日付と曜日を出したいです。答えは言わずに、使う型とメソッドのヒントを 1 つだけください。」

### 問2

次の文字列のリストを、日付の早い順に並べ替えて、`2026年06月03日` の形で 1 行ずつ表示してください。

```python
date_strings = ["2026/6/3", "2026/1/15", "2026/12/9", "2026/6/1"]
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「文字列の日付のリストを、日付の順に並べ替えたいです。文字として並べ替えるとなぜだめなのか、答えは書かずに、考え方だけ教えてください。」

### 問3

2026 年 4 月 1 日（水）から 2027 年 3 月 31 日までの間にある、「毎月 25 日」の日付を、すべて表示してください。そのうち、土曜日か日曜日にあたる日には、曜日を横に付けて表示してください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「毎月 25 日の日付を、`for` で 12 か月分作りたいです。年が変わるところで、どう書けばよいか、答えは言わずにヒントを 1 つください。」

### 問4

次のデータで、月ごとの、売上の合計を出してください。さらに、売上が最も多かった月を表示してください。pandas を使ってください。

```python
import pandas as pd

sales = pd.DataFrame({
    "date": ["2026-01-05", "2026-01-20", "2026-02-11", "2026-03-03", "2026-03-15", "2026-03-28"],
    "amount": [1200, 800, 1500, 700, 2000, 900],
})
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「pandas の表で、日付の文字列の列から、月ごとの合計を出したいです。答えのコードは書かずに、順番にやることを箇条書きで教えてください。」

## この回のポイント

- 日付は、文字列のままにせず、`date` や `datetime` にすると、差・足し算・比較・並べ替えができる。日付の差は `timedelta` で、日数は `.days` で取る
- 文字列と日付の変換は、`strftime`（日付から文字列）と `strptime`（文字列から日付）。書式の記号（`%Y`、`%m`、`%d` など）を覚えるより、AI や表に聞いて確かめるのが早い
- Colab の「今」は UTC で、日本より 9 時間遅いことがある。日本の今日は `datetime.now(ZoneInfo("Asia/Tokyo")).date()`。pandas では `pd.to_datetime` で日付にして、`.dt` で年・月・曜日を取り出す

## 解答

### 問1の解答

```python
d = date(2026, 12, 1) + timedelta(days=45)
days_jp = ["月", "火", "水", "木", "金", "土", "日"]
print(d, days_jp[d.weekday()])
```

12 月 1 日に 45 日を足すと、2027 年 1 月 15 日になり、金曜日です。`timedelta(days=45)` を足し、`weekday()` の番号で、曜日の一覧から日本語の曜日を引いています。

### 問2の解答

```python
date_strings = ["2026/6/3", "2026/1/15", "2026/12/9", "2026/6/1"]

dates = [datetime.strptime(s, "%Y/%m/%d").date() for s in date_strings]
for x in sorted(dates):
    print(x.strftime("%Y年%m月%d日"))
```

文字列のまま並べ替えると、`"2026/12/9"` が `"2026/6/1"` より前に来てしまいます。文字の順番では、`"1"` が `"6"` より小さいからです。先に `strptime` で日付にしてから `sorted` し、表示するときに `strftime` で書式を整えます。`%m` や `%d` は、`6` のような 1 桁の数も読み取れます。

### 問3の解答

```python
days_jp = ["月", "火", "水", "木", "金", "土", "日"]

for i in range(12):
    total = 2026 * 12 + 3 + i          # 2026 年 4 月（月の番号 3）から数える
    year, month0 = divmod(total, 12)
    d = date(year, month0 + 1, 25)
    if d.weekday() >= 5:               # 5 が土曜日、6 が日曜日
        print(d, days_jp[d.weekday()])
    else:
        print(d)
```

月の通し番号（`年 * 12 + 月 - 1`）を作って、`divmod` で年と月に戻すと、年またぎを気にせずに済みます。`weekday()` が 5 以上なら、土曜日か日曜日です。`for year, month in ...` のように、年と月の組を直接書き並べても、同じ結果になります。

### 問4の解答

```python
sales["date"] = pd.to_datetime(sales["date"])
sales["month"] = sales["date"].dt.month

monthly = sales.groupby("month")["amount"].sum()
print(monthly)
print("最も多かった月：", monthly.idxmax(), "月")
```

月ごとの合計は、1 月が 2000、2 月が 1500、3 月が 3600 になり、3 月が最も多くなります。`idxmax()` は、最大の値の、行の名前（ここでは月）を返します。

次の回：第3回「ファイルの読み書き」
