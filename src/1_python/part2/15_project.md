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

# 教材1「Python」第2部 第15回　通してやってみる

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/1_python/part2/15_project.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 第2部で習った道具（正規表現、日付、ファイル、ジェネレータ、デコレータ、クラス、型ヒント、モジュール、テスト、グラフ）を、1 つの小さなツールの中で組み合わせて使える
- 乱雑な文字の記録を、きれいな記録に直す部分（読み取り）、まとめる部分（集計）、見せる部分（グラフ）に分けて、ファイルに分けて作れる
- テストを書いて、作ったものを確かめ、正直なグラフにして画像に保存できる

## 先に済ませておく回

- 第1部 第3回「変数と型」
- 第1部 第4回「リストとタプル」
- 第1部 第5回「辞書と集合」
- 第1部 第6回「条件分岐」
- 第1部 第7回「繰り返し」
- 第1部 第8回「関数」
- 第1部 第9回「ライブラリを使う」（`import`、`!pip install`）
- 第1部 第12回「グラフ」
- 第1部 第13回「エラーの読み方と直し方」（`try` / `except`）

第2部は、興味のある回だけを読む作りです。この回は、その**まとめ**です。第2部の第1回から第13回までの道具を使いますが、**全部を読んでいなくても、この回だけで読めます**。使う道具には、その場で一言の説明を付け、どの回で習うかを書きます。気になった道具は、その回に戻って読んでください（読み飛ばして、動かして眺めるだけでも構いません）。

## 課題：学習記録の分析ツールを作る

作るのは、「勉強の記録のメモを読み込んで、科目ごと・日ごとにまとめ、グラフにする」小さなツールです。

記録のメモは、手で書いたものを想定しています。同じ日付でも、`2026/11/02`、`2026-11-03`、`2026年11月4日` のように書き方がバラバラで、時間も `90分` や `1時間30分` と混ざり、全角の文字や、記録ではない行も混ざっています。これを、プログラムで使える形に直すところから始めます。メモは、乱数で作った**架空のデータ**です（結果に意味はありません。流れを練習するための題材です）。

進め方は、次の 9 段階です。各段階の題名の横に、使う道具を習った回を書きます。

1. 乱雑な記録のメモを作る（第2部 第2回「日付と時刻」、第3回「ファイルの読み書き」、第4回「便利な標準ライブラリ」）
2. 1 行を読み解く（第2部 第1回「文字列の処理と正規表現」、第2回「日付と時刻」）
3. 記録 1 件を入れる箱を作る（第2部 第5回「クラス」、第9回「型ヒント（型を書いて間違いを防ぐ）」、第10回「自分のモジュールを作る」）
4. 記録をまとめるクラスを作る（第2部 第6回「クラスをもっと（継承など）」）
5. かかった時間を測る道具を作る（第2部 第8回「デコレータ（@ で関数に機能を足す）」）
6. ファイルから少しずつ読み込む（第2部 第7回「イテレータとジェネレータ（for の裏側と内包表記）」）
7. テストで確かめる（第2部 第11回「テストを書く」）
8. 正直なグラフにして、保存する（第2部 第12回「グラフをもっと」、第13回「伝わるグラフ、だますグラフ」）
9. ふり返る

この回は長いので、段階ごとに区切って、休み休み進めてください。上から順に動かすと、最後まで動きます。

## 準備

この回では、`%%writefile` で作ったファイル（段階3 以降）を、あとのセルで使います。Colab の接続が切れて作り直しになると、作ったファイルも消えるので、そのときは、このノートブックを上から順に動かし直してください。

次のセルは、Colab では何も変えません。手元のパソコンの Jupyter などで、このあとの `!pip` や `!pytest` が「command not found」（命令が見つからない）になるときのための準備です（第2部 第11回「テストを書く」と同じセルです）。いま動いている Python のある場所を、命令を探す場所（`PATH`）の最後に足しています。中身は分からなくても構いません。

```python
import os
import sys

os.environ["PATH"] += os.pathsep + os.path.dirname(sys.executable)
```

テストの道具 `pytest` と、グラフに日本語を出すための `matplotlib-fontja` を入れます（`!` で始まる命令と `!pip install` は、第1部 第9回「ライブラリを使う」で、`matplotlib-fontja` は第1部 第12回「グラフ」で見ました。`-q` は、表示を少なくする指定です）。すでに入っていれば、すぐ終わります。

```python
!pip install -q pytest matplotlib-fontja
```

## 段階1：乱雑な記録のメモを作る（第2部 第2回・第3回・第4回）

まず、練習用のメモを作ります。ふつうの分析では、ここは「誰かが書いたメモが、すでにある」ところです。

使う道具を、一言ずつ説明します。

- `random.seed(0)`：乱数の出方を固定します（第1部 第9回「ライブラリを使う」、第2部 第4回「便利な標準ライブラリ」の `random`）。`0` は「種」で、同じ種なら、いつ動かしても同じ乱数になります。`random.random()` は 0 以上 1 未満の小数、`random.choice(リスト)` はリストから 1 つ選びます
- `date` と `timedelta`：日付と、日数の長さです（第2部 第2回「日付と時刻」）。`date(2026, 11, 2) + timedelta(days=1)` で、次の日になります
- `with open(ファイル名, "w", encoding="utf-8") as f:`：ファイルを書き込み用に開き、ブロックが終わったら自動で閉じる書き方です（第2部 第3回「ファイルの読み書き」）。`encoding="utf-8"` は文字コードの指定で、日本語を入れるときは、書くときも読むときも、そろえて UTF-8 にします。`f.write(文字)` で書き込みます

```python
import random
from datetime import date, timedelta

random.seed(0)
subjects = ["数学", "英語", "Python", "物理"]
python_spellings = ["Python", "python", "Ｐｙｔｈｏｎ"]     # Python は書き方がバラバラ（最後は全角）
minutes_choices = [30, 45, 60, 90, 120, 150]

lines = []
start = date(2026, 11, 2)
for offset in range(28):
    day = start + timedelta(days=offset)
    if random.random() < 0.2:
        continue                                      # 勉強しなかった日は、記録なし
    for _ in range(random.choice([1, 1, 2])):            # 1 日に 1 件か 2 件
        subject = random.choice(subjects)
        if subject == "Python":
            subject = random.choice(python_spellings)
        minutes = random.choice(minutes_choices)

        # 日付の書き方を、ばらばらにする
        style = random.choice([0, 1, 2])
        if style == 0:
            date_text = f"{day.year}/{day.month:02d}/{day.day:02d}"
        elif style == 1:
            date_text = f"{day.year}-{day.month:02d}-{day.day:02d}"
        else:
            date_text = f"{day.year}年{day.month}月{day.day}日"

        # 時間の書き方も、ばらばらにする
        if minutes % 60 == 0 and random.random() < 0.5:
            duration_text = f"{minutes // 60}時間"
        elif minutes >= 60 and random.random() < 0.5:
            duration_text = f"{minutes // 60}時間{minutes % 60}分"
        else:
            duration_text = f"{minutes}分"

        separator = random.choice([" ", "  ", ",", "\t"])
        lines.append(date_text + separator + subject + separator + duration_text)

# 手書きのメモにありそうな、記録として読めない行や、全角の行も混ぜる
lines.append("２０２６／１１／１０　数学　６０分")        # 全角の数字と記号
lines.append("メモ：今日は休み")                          # 記録ではない
lines.append("")                                          # 空の行
lines.append("2026/11/12 英語")                           # 時間が無い
lines.append("  2026-11-15   物理   1時間30分  ")         # 前後に余計な空白
lines.append("2026/13/45 数学 30分")                      # 存在しない日付

with open("studylog_raw.txt", "w", encoding="utf-8") as f:
    for line in lines:
        f.write(line + "\n")

print(len(lines), "行を書き出しました")
```

どんなメモができたか、最初の 12 行を見ます。`repr` は、文字を「見えない文字（タブ `\t` など）も含めて」見せる関数です。

```python
for line in lines[:12]:
    print(repr(line))
```

日付の書き方が 3 通り、区切りが空白やコンマやタブ、時間が `45分` や `2時間` や `1時間0分` と、確かに乱雑です。

### やってみよう

`random.seed(0)` の `0` を `1` に変えて、セルをもう一度動かし、メモの中身が変わることを確かめましょう。確かめたら `0` に戻して動かし直してください（このあとの数字は、`0` の場合のものです）。

## 段階2：1 行を読み解く（第2部 第1回・第2回）

乱雑な 1 行を、「日付」「科目」「分」に分けます。ここで、**正規表現**を使います。正規表現は、「数字が 4 つ、そのあとに区切り」のような、文字の並びの**型**を書く方法です（第2部 第1回「文字列の処理と正規表現」）。

実験用に、1 行を用意します。最初に、全角の文字を半角にそろえます。`unicodedata.normalize("NFKC", 文字)` は、全角の数字や記号を半角に直す標準ライブラリの関数です（`NFKC` は、直し方の名前です）。

```python
import unicodedata

raw = "２０２６／１１／１０　数学　６０分"
fixed = unicodedata.normalize("NFKC", raw)
print(repr(fixed))
```

全角の数字と `／`、空白が、半角になりました。次に、日付の部分の型を書きます。

```python
import re

date_pattern = re.compile(r"^\s*(\d{4})[/.\-年]\s*(\d{1,2})[/.\-月]\s*(\d{1,2})日?")

for text in ["2026/11/02 数学 90分", "2026-11-03 英語 60分", "2026年11月4日 物理 45分"]:
    m = date_pattern.search(text)
    print(m.groups(), "→ 残り:", repr(text[m.end():]))
```

型の読み方です。`re.compile` は、型をあらかじめ用意する書き方です。`\d{4}` は「数字が 4 つ」、`\d{1,2}` は「数字が 1〜2 個」、`[/.\-年]` は「`/`、`.`、`-`、`年` のどれか 1 文字」、`日?` は「`日` があってもなくてもよい」です。`( )` で囲んだ部分は**グループ**で、`m.groups()` で取り出せます。`m.end()` は、マッチした部分が終わる位置で、`text[m.end():]` で、そこから先の文字（残り）を取れます。

時間の部分は、「何時間」と「何分」を、別々に探します。

```python
hour_pattern = re.compile(r"(\d+)\s*時間")
minute_pattern = re.compile(r"(\d+)\s*分")

for rest in [" 数学 90分", ",英語,1時間30分", "\t物理\t2時間"]:
    h = hour_pattern.search(rest)
    mi = minute_pattern.search(rest)
    hours = int(h.group(1)) if h else 0
    minutes = int(mi.group(1)) if mi else 0
    print(hours * 60 + minutes, "分")
```

`h` が `None`（見つからなかった）なら 0 にする、という判断を `A if 条件 else B`（条件が成り立てば A、そうでなければ B になる書き方）で 1 行にしています。

最後に、グループで取り出した数字を、本物の日付にします。`date(年, 月, 日)` に、存在しない日付（13 月など）を渡すと `ValueError` になるので、`try` / `except`（第1部 第13回「エラーの読み方と直し方」）で受け止められます。

```python
try:
    date(2026, 13, 45)
except ValueError as e:
    print("日付として読めません:", e)
```

エラーの文は、Python の版によって少し違います。実験が済んだので、これらを 1 つの関数にします。関数は、段階3 以降で、モジュールに入れます。

### やってみよう

`date_pattern` で、`"2026.11.5 数学 30分"`（区切りが `.`）の日付が読めるか、確かめましょう。そのあと、`"11月4日 物理 45分"`（年が無い）で試すと、`m` は `None` になります。そのとき `m.groups()` を呼ぶと、どんなエラーになるでしょうか。

## 段階3：記録 1 件を入れる箱を作る（第2部 第5回・第9回・第10回）

読み取った 1 件は、「日付、科目、分」の 3 つ組です。これを、1 つのまとまりとして持つために、**クラス**を使います。クラスは、データと、そのデータを扱う関数（メソッド）をひとまとめにした、自分で作る型です（第2部 第5回「クラス」）。データを持たせるだけなら、`@dataclass` を付けると、`__init__`（作るときの設定）などが自動で作られます。

`day: date` のような `: 型` は**型ヒント**で、「この属性には日付が入る予定」という目印です（第2部 第9回「型ヒント（型を書いて間違いを防ぐ）」）。Python は、実行のときにチェックしませんが、読む人や道具への説明になります。`def hours(self) -> float:` の `-> float` は、「戻り値は小数の予定」という型ヒントです。`@property` は、`()` なしで、属性のように読めるメソッドを作ります（第2部 第6回「クラスをもっと（継承など）」）。

そして、このクラスを、**自分のモジュール**（`.py` のファイル）に書きます（第2部 第10回「自分のモジュールを作る」）。セルの 1 行目に `%%writefile ファイル名` と書くと、2 行目以降が、いまのフォルダのそのファイルに保存されます（`%%` で始まる行は、Colab の特別な命令で「マジックコマンド」といいます）。ファイルを分けると、あとで他のノートブックからも（同じフォルダにファイルを置けば）`import` して使えます。

標準ライブラリと同じ名前を避けるため、ファイル名は `studylog_` で始めます。

```python
%%writefile studylog_record.py
"""学習記録 1 件を表す、データの箱。"""
from dataclasses import dataclass
from datetime import date


@dataclass
class Record:
    """日付、科目、勉強した分。"""

    day: date
    subject: str
    minutes: int

    @property
    def hours(self) -> float:
        """勉強した時間（時間の単位）。"""
        return self.minutes / 60
```

`import` して使います。

```python
from datetime import date

from studylog_record import Record

r = Record(date(2026, 11, 2), "数学", 90)
print(r)
print(r.hours)
print(r == Record(date(2026, 11, 2), "数学", 90))
```

`@dataclass` が、きれいな表示（`__repr__`）と、中身で比べる `==`（`__eq__`）も作ってくれました。`hours` は `()` なしで読めます。

### やってみよう

`Record(date(2026, 11, 3), "英語", 45)` を作って、`hours` を表示しましょう（`0.75` になります）。

## 段階4：記録をまとめるクラスを作る（第2部 第6回）

記録は、たくさんあります。これをまとめて持ち、合計や、科目ごとの集計を出す、**`StudyLog` クラス**を作ります。次の道具を使います。

- `@property`：`log.total_minutes` のように、`()` なしで読める、計算した値（第2部 第6回）
- `__len__`：自分のクラスを `len(log)` で数えられるようにする、特別なメソッドです（第2部 第6回の「特殊メソッド」）
- `list[Record]`、`dict[str, int]`：中身の型まで書く型ヒント（第2部 第9回）
- `timedelta`：日数の足し算（第2部 第2回）。勉強しなかった日（記録の無い日）も、0 分として並べるために使います

```python
%%writefile studylog_log.py
"""記録をまとめて持ち、集計するクラス。"""
from datetime import date, timedelta

from studylog_record import Record


class StudyLog:
    """Record を集めて、合計や科目別・日別の集計を出す。"""

    def __init__(self) -> None:
        self.records: list[Record] = []

    def add(self, record: Record) -> None:
        """記録を 1 件足す。"""
        self.records.append(record)

    def __len__(self) -> int:
        return len(self.records)

    @property
    def total_minutes(self) -> int:
        """勉強した分の、全部の合計。"""
        total = 0
        for record in self.records:
            total += record.minutes
        return total

    @property
    def days_studied(self) -> int:
        """記録のあった日の数。"""
        days = set()
        for record in self.records:
            days.add(record.day)
        return len(days)

    def by_subject(self) -> dict[str, int]:
        """科目ごとの合計（分）。"""
        totals: dict[str, int] = {}
        for record in self.records:
            totals[record.subject] = totals.get(record.subject, 0) + record.minutes
        return totals

    def daily_minutes(self, fill_gaps: bool = True) -> dict[date, int]:
        """日ごとの合計（分）を、日付の順で返す。

        fill_gaps が True なら、記録の無い日も 0 分として入れる。
        """
        totals: dict[date, int] = {}
        for record in self.records:
            totals[record.day] = totals.get(record.day, 0) + record.minutes
        if not totals:
            return {}
        if not fill_gaps:
            return {day: totals[day] for day in sorted(totals)}
        result: dict[date, int] = {}
        day = min(totals)
        last = max(totals)
        while day <= last:
            result[day] = totals.get(day, 0)
            day += timedelta(days=1)
        return result
```

`daily_minutes` の `{day: totals[day] for day in sorted(totals)}` は、「`sorted(totals)`（日付の並べ替えた順）の日ごとに、`日: 合計` の組を作って辞書にする」書き方（辞書の内包表記）です。ここでは「日付の順に並べた辞書を作っている」と読めれば十分です。

小さな記録で、動きを確かめます。

```python
from studylog_log import StudyLog

small = StudyLog()
small.add(Record(date(2026, 11, 2), "数学", 90))
small.add(Record(date(2026, 11, 2), "英語", 30))
small.add(Record(date(2026, 11, 5), "数学", 60))

print(len(small), small.total_minutes, small.days_studied)
print(small.by_subject())
print(small.daily_minutes())
```

3 件、合計 180 分、記録のあった日は 2 日です。`daily_minutes()` は、11 月 3 日と 4 日が 0 分で入っています。

### やってみよう

`small.daily_minutes(fill_gaps=False)` を表示して、0 分の日が入らないことを確かめましょう。

## 段階5：かかった時間を測る道具を作る（第2部 第8回）

読み込みにどれくらい時間がかかるか、測れるようにします。関数のはじめと終わりに、毎回「時間を測るコード」を書く代わりに、**デコレータ**を作ります。デコレータは、関数の上に `@名前` と 1 行書くだけで、その関数に機能を付け足す仕組みです（第2部 第8回「デコレータ（@ で関数に機能を足す）」）。

`wrapper` は、元の関数を包む関数です。`*args, **kwargs` は「どんな引数でも、そのまま受け取って、そのまま渡す」書き方、`@wraps(func)` は、元の関数の名前や説明を保つための付け足しです。時間は、`time.perf_counter()`（呼んだ時点の時計の読みを秒で返す関数）の差で測ります。

測った結果は、画面に出さず、辞書 `elapsed_seconds` に、関数の名前をキーにしてしまっておきます（実行のたびに値が変わる数字を、画面に出さないためです）。

```python
%%writefile studylog_tools.py
"""関数にかかった時間を測るデコレータ。"""
import time
from collections.abc import Callable
from functools import wraps
from typing import Any

# 関数の名前 → 直近の実行にかかった秒数
elapsed_seconds: dict[str, float] = {}


def timer(func: Callable[..., Any]) -> Callable[..., Any]:
    """func の実行にかかった時間を、elapsed_seconds に記録するデコレータ。"""

    @wraps(func)
    def wrapper(*args: Any, **kwargs: Any) -> Any:
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed_seconds[func.__name__] = time.perf_counter() - start
        return result

    return wrapper
```

`Callable[..., Any]` は、「関数（引数は何でもよく、戻り値も何でもよい）」の型ヒントです（第2部 第9回「型ヒント（型を書いて間違いを防ぐ）」）。試します。

```python
from studylog_tools import elapsed_seconds, timer


@timer
def add_up(n: int) -> int:
    total = 0
    for i in range(n):
        total += i
    return total


print(add_up(100000))
print(add_up.__name__)
print(elapsed_seconds["add_up"] >= 0)
```

`4999950000` と、関数の名前 `add_up`（`@wraps` のおかげで、包まれても名前が保たれます）、`True` が出ます。かかった時間そのものは、実行のたびに変わるので、ここでは表示しません。

### やってみよう

`add_up(100000)` を `add_up(10000000)` に変えて動かし、そのあと `print(round(elapsed_seconds["add_up"], 1))` で秒数を見てみましょう（機械によって値は違います）。数が 100 倍になると、時間もだいたい 100 倍に近づきます。

## 段階6：ファイルから少しずつ読み込む（第2部 第7回）

いよいよ、メモのファイルを読んで、`StudyLog` に入れます。ここで**ジェネレータ**を使います。ジェネレータは、`return` の代わりに `yield` を使う関数で、呼ぶと値を**1 つずつ**、必要になったときに出します（第2部 第7回「イテレータとジェネレータ（for の裏側と内包表記）」）。大きなファイルを、全部をメモリーに読み込まず、1 行ずつ処理できます。部品をつなげて、「行を読む → 記録に直す」と流れ作業にします。

作るモジュールには、段階2 で実験したものと、次の部品が入ります。

- `read_lines`：ファイルから、空でない行を 1 行ずつ出す（ジェネレータ）
- `parse_line`：1 行を、`Record` に直す。読めない行は `None`（「無い」という値）を返す
- `read_records`：`read_lines` の出力を `parse_line` に通して、読めた記録を 1 つずつ出す。読めなかった行は、渡された `bad_lines` のリストに集める
- `load_log`：全部を `StudyLog` に入れる。段階5 の `@timer` を付ける

型ヒントの `Record | None` は「`Record` か `None`」です（第2部 第9回「型ヒント（型を書いて間違いを防ぐ）」の `X | None`）。`Iterator[str]` は「文字を 1 つずつ出すもの」（ジェネレータが返すもの）の型ヒントで、第2部 第9回の `list[int]` と同じように、`[ ]` の中に、出てくる値の型を書きます（`Iterator` は、`Callable` と同じ `collections.abc` から読み込みます）。読めない行は、エラーで止めずに、**とばして、とばした行を覚えておく**ことにします。後で見直せるようにするためです。

```python
%%writefile studylog_parse.py
"""乱雑なメモを読み取って、StudyLog にするモジュール。"""
import re
import unicodedata
from collections.abc import Iterator
from datetime import date

from studylog_log import StudyLog
from studylog_record import Record
from studylog_tools import timer

DATE_PATTERN = re.compile(r"^\s*(\d{4})[/.\-年]\s*(\d{1,2})[/.\-月]\s*(\d{1,2})日?")
HOUR_PATTERN = re.compile(r"(\d+)\s*時間")
MINUTE_PATTERN = re.compile(r"(\d+)\s*分")


def parse_line(line: str) -> Record | None:
    """メモ 1 行を Record に直す。読めない行は None を返す。"""
    line = unicodedata.normalize("NFKC", line)        # 全角を半角にそろえる
    date_match = DATE_PATTERN.search(line)
    if date_match is None:
        return None
    try:
        day = date(int(date_match.group(1)), int(date_match.group(2)), int(date_match.group(3)))
    except ValueError:                                 # 13 月などの、存在しない日付
        return None

    rest = line[date_match.end():]
    hour_match = HOUR_PATTERN.search(rest)
    minute_match = MINUTE_PATTERN.search(rest)
    if hour_match is None and minute_match is None:
        return None                                    # 時間が書かれていない
    minutes = 0
    if hour_match is not None:
        minutes += int(hour_match.group(1)) * 60
    if minute_match is not None:
        minutes += int(minute_match.group(1))
    if minutes <= 0:
        return None

    # 日付と時間を取り除いた、残りが科目
    rest = HOUR_PATTERN.sub("", rest)
    rest = MINUTE_PATTERN.sub("", rest)
    subject = re.sub(r"[\s,、]+", " ", rest).strip().title()
    if subject == "":
        return None
    return Record(day, subject, minutes)


def read_lines(path: str) -> Iterator[str]:
    """ファイルから、空でない行を 1 行ずつ出す（ジェネレータ）。"""
    with open(path, encoding="utf-8") as f:
        for line in f:
            line = line.strip()
            if line != "":
                yield line


def read_records(path: str, bad_lines: list[str] | None = None) -> Iterator[Record]:
    """読めた記録を 1 件ずつ出す。読めなかった行は bad_lines に足す。"""
    for line in read_lines(path):
        record = parse_line(line)
        if record is not None:
            yield record
        elif bad_lines is not None:
            bad_lines.append(line)


@timer
def load_log(path: str) -> tuple[StudyLog, list[str]]:
    """ファイルを読んで、(StudyLog, 読めなかった行のリスト) を返す。"""
    log = StudyLog()
    bad_lines: list[str] = []
    for record in read_records(path, bad_lines):
        log.add(record)
    return log, bad_lines
```

`.title()` は、単語ごとに、最初の英字を大文字、残りを小文字にします（`python` も `Python` も `Python` にそろいます。日本語は変わりません）。`@timer` を付ける先を、`read_records`（ジェネレータ）ではなく、全部を読み切る `load_log` にしたのは、ジェネレータ関数に付けると、**ジェネレータを作るだけの一瞬**しか測れないからです。

`parse_line` を、段階1 のメモの、いろいろな行で試します。

```python
from studylog_parse import load_log, parse_line, read_lines

for text in ["2026/11/02 数学 90分",
             "２０２６／１１／１０　ｐｙｔｈｏｎ　６０分",
             "  2026-11-15   物理   1時間30分  ",
             "メモ：今日は休み",
             "2026/13/45 数学 30分"]:
    print(parse_line(text))
```

読める行は `Record` に、読めない行は `None` になります。全角の行も、`python` も、直されました。ファイル全体を読み込みます。

```python
from studylog_tools import elapsed_seconds

log, bad_lines = load_log("studylog_raw.txt")

print("読めた記録:", len(log), "件")
print("読めなかった行:", len(bad_lines), "行")
for line in bad_lines:
    print("  ", repr(line))
print("読み込みの時間を記録した:", "load_log" in elapsed_seconds)
```

空の行は、`read_lines` で最初から除かれるので、「読めなかった行」には入りません。入っているのは、記録に見えなかった 3 行です。

読み込んだ記録の集計を見ます。

```python
print("合計:", log.total_minutes, "分（", round(log.total_minutes / 60, 1), "時間）")
print("記録のあった日:", log.days_studied, "日")
print(log.by_subject())
```

### やってみよう

`read_lines("studylog_raw.txt")` を `for` で回して、行を 3 つ表示しましょう。ジェネレータは使い切ると空になるので、もう一度 `for` で回すには、`read_lines(...)` を作り直します。

## 段階7：テストで確かめる（第2部 第11回）

動いたように見えても、境目の値で間違えていないかは、別の話です。**テスト**を、ファイルに書いて残します。`pytest` は、`test_` で始まる名前の関数を自動で見つけて動かす道具で、`assert 条件` が成り立てば成功、成り立たなければ失敗です（第2部 第11回「テストを書く」）。

`@pytest.mark.parametrize` は、「入力と、期待する結果の組」を並べて、1 つの関数でまとめて確かめます（第2部 第11回の「入力を並べる」）。第2部 第11回の `pytest.raises`（エラーが出れば成功）は、今回は使いません。`parse_line` は、読めない行でエラーを出さず、`None` を返す作りにしたからです。

```python
%%writefile test_studylog.py
from datetime import date

import pytest

from studylog_log import StudyLog
from studylog_parse import parse_line, read_records
from studylog_record import Record
from studylog_tools import timer


@pytest.mark.parametrize("line, expected", [
    ("2026/11/02 数学 90分", Record(date(2026, 11, 2), "数学", 90)),
    ("2026-11-03,英語,1時間30分", Record(date(2026, 11, 3), "英語", 90)),
    ("2026年11月4日\t物理\t2時間", Record(date(2026, 11, 4), "物理", 120)),
    ("２０２６／１１／１０　ｐｙｔｈｏｎ　６０分", Record(date(2026, 11, 10), "Python", 60)),
    ("  2026-11-15   物理   45分  ", Record(date(2026, 11, 15), "物理", 45)),
])
def test_parse_line_ok(line, expected):
    assert parse_line(line) == expected


@pytest.mark.parametrize("line", [
    "メモ：今日は休み",
    "2026/11/12 英語",            # 時間が無い
    "2026/13/45 数学 30分",       # 存在しない日付
    "2026/11/12 30分",            # 科目が無い
    "2026/11/12 数学 0分",        # 0 分
])
def test_parse_line_bad(line):
    assert parse_line(line) is None


def test_total_and_subjects():
    log = StudyLog()
    log.add(Record(date(2026, 11, 2), "数学", 90))
    log.add(Record(date(2026, 11, 2), "英語", 30))
    assert log.total_minutes == 120
    assert log.by_subject() == {"数学": 90, "英語": 30}
    assert log.days_studied == 1


def test_daily_minutes_fills_gaps():
    log = StudyLog()
    log.add(Record(date(2026, 11, 2), "数学", 60))
    log.add(Record(date(2026, 11, 4), "数学", 30))
    daily = log.daily_minutes()
    assert list(daily.values()) == [60, 0, 30]
    assert len(log.daily_minutes(fill_gaps=False)) == 2


def test_empty_log():
    log = StudyLog()
    assert log.total_minutes == 0
    assert log.daily_minutes() == {}


def test_read_records_collects_bad_lines(tmp_path):
    path = tmp_path / "memo.txt"
    path.write_text("2026/11/02 数学 60分\nメモ\n\n2026/11/03 英語 30分\n", encoding="utf-8")
    bad = []
    records = list(read_records(str(path), bad))
    assert len(records) == 2
    assert bad == ["メモ"]


def test_timer_keeps_result_and_name():
    @timer
    def double(n):
        return n * 2

    assert double(21) == 42
    assert double.__name__ == "double"
```

`tmp_path` は、pytest が用意してくれる、テスト用の一時フォルダです（テストが終われば不要になる、ファイルを置く場所）。`parse_line` の期待する値には、`Record` どうしを `==` で比べられる、`@dataclass` の機能を使っています。実行します。

```python
!pytest -q test_studylog.py
```

最後の行に `15 passed` と出れば、全部成功です（点が 15 個並びます。最後に出る `in 0.05s` のような時間は、実行のたびに変わります）。

境目の値のテストを入れておくと、あとで `parse_line` を書き換えたときに、前の動きが壊れていないか、すぐ分かります。

### やってみよう

わざとテストを失敗させて、報告の読み方を確かめましょう。

1. `test_studylog.py` のセルで、`test_parse_line_bad` の最後の行を `assert parse_line(line) is not None` に書き換える
2. そのセルをもう一度動かして、ファイルに保存し直す
3. `!pytest -q test_studylog.py` を動かし、`>` と `E` の行を見る（並べた 5 つの入力が全部失敗するので、`5 failed, 10 passed` と出ます）

確かめたら、元に戻して、2 つのセルを動かし直してください。

## 段階8：正直なグラフにして、保存する（第2部 第12回・第13回）

最後に、結果を 1 枚の画像にします。2 つのグラフを並べるため、`fig, axes = plt.subplots(1, 2)` の書き方を使います（図 `fig` と、軸 `axes` を自分で持つ書き方で、`axes[0]`、`axes[1]` が左右のグラフです。`layout="constrained"` は、グラフどうしが重ならないよう、間隔を自動で整える指定です。第2部 第12回「グラフをもっと」）。

**正直さ**のために、第2部 第13回「伝わるグラフ、だますグラフ」で見た、次のことを守ります。

- 棒グラフの縦軸（横棒なら横軸）は、**0 から始める**。途中から始めると、差が大きく見えてしまいます
- 記録の無い日を**飛ばさず、0 分として並べる**。飛ばすと、勉強した日ばかりが続いているように見えます
- 件数や期間と、**架空のデータ**であることを、図に書く（出どころを書く）

グラフに日本語を出すため、`matplotlib_fontja` を `import` します（第1部 第12回「グラフ」と同じです）。

```python
import matplotlib.dates as mdates
import matplotlib.pyplot as plt
import matplotlib_fontja

by_subject = log.by_subject()
daily = log.daily_minutes()

# 科目を、時間の少ない順に並べる（横棒の一番上に、多いものが来る）
pairs = []
for subject, minutes in by_subject.items():
    pairs.append((minutes / 60, subject))
pairs.sort()                                          # 組は、1 つ目（時間）の小さい順に並ぶ
subject_names = []
subject_hours = []
for hours, subject in pairs:
    subject_names.append(subject)
    subject_hours.append(hours)

days = list(daily.keys())
day_minutes = list(daily.values())
zero_days = day_minutes.count(0)                      # 0 分の日の数

fig, axes = plt.subplots(1, 2, figsize=(11, 4), layout="constrained")

# 左：科目ごとの合計時間（横棒。0 から始める）
ax = axes[0]
ax.barh(subject_names, subject_hours, color="tab:blue")
ax.set_xlim(0, max(subject_hours) * 1.15)            # 0 から。右に、数字を書く余白をとる
for i, hours in enumerate(subject_hours):
    ax.text(hours, i, f" {hours:.1f}", va="center")
ax.set_xlabel("勉強した時間（時間）")
ax.set_title(f"科目ごとの合計（記録 {len(log)} 件）")

# 右：日ごとの勉強時間（記録の無い日も 0 分で並べる。0 から始める）
ax = axes[1]
ax.bar(days, day_minutes, color="tab:blue")
ax.set_ylim(bottom=0)
ax.xaxis.set_major_locator(mdates.DayLocator(interval=7))
ax.xaxis.set_major_formatter(mdates.DateFormatter("%m/%d"))
ax.set_ylabel("勉強した時間（分）")
ax.set_title(f"日ごとの勉強時間（{len(days)} 日間のうち {zero_days} 日は記録なし）")

period = days[0].strftime("%Y/%m/%d") + "〜" + days[-1].strftime("%m/%d")
fig.text(0.01, -0.05, f"出典：乱数で作った架空の記録（{period}）。意味のある結果ではありません", fontsize=8, ha="left")
fig.savefig("studylog_summary.png", dpi=150, bbox_inches="tight")
plt.show()
```

`mdates` は、グラフの横軸に日付を出すときの部品で、`DayLocator(interval=7)` は「7 日おきに目盛りを付ける」、`DateFormatter("%m/%d")` は「`11/02` の形で表示する」指定です（`%m` は月、`%d` は日。第2部 第2回「日付と時刻」の `strftime` と同じ書き方です）。`ax.text(x, y, 文字)` は、グラフの中に文字を置きます（第2部 第12回の「注釈」）。`strftime` で、期間を `2026/11/02〜11/29` の形の文字にして、出典の行に書いています。

保存できたか、確かめます。

```python
import os

print(os.path.exists("studylog_summary.png"), os.path.getsize("studylog_summary.png") > 0)
```

`True True` なら、画像ができています。左の図では、科目ごとの時間の差が、そのまま長さの差として見えます（一番多い数学 15.5 時間は、一番少ない物理 7.0 時間の約 2.2 倍で、棒の長さも約 2.2 倍です）。右の図では、28 日間のうち、記録の無い 6 日が、0 の棒（棒が無い日）として、すき間に見えます。

### やってみよう

左のグラフの `ax.set_xlim(0, max(subject_hours) * 1.15)` の `0` を `5` に変えて、図を作り直してみましょう。数学と物理の棒の長さの比が、約 2.2 倍から約 5 倍（`(15.5 - 5) / (7.0 - 5)`）に広がり、科目の差が大きく見えることを確かめたら、`0` に戻します。第2部 第13回「伝わるグラフ、だますグラフ」の、「縦軸を途中から始めた棒グラフ」と同じ仕掛けです。

## 段階9：ふり返る

作ったものを、整理します。

- 段階1：乱雑なメモを、ファイルに書いた（UTF-8、`with open`）
- 段階2：正規表現と `unicodedata` で、日付と時間を取り出した。`try` / `except` で、存在しない日付を受け止めた
- 段階3・4：`@dataclass` の `Record`、`@property` と型ヒントを持つ `StudyLog` を、それぞれのファイル（モジュール）に書いた
- 段階5：`timer` デコレータを作った（ジェネレータ関数には付けない理由は、段階6 で見た）
- 段階6：ジェネレータで、行を 1 行ずつ読み、読めない行は、とばして覚えておいた
- 段階7：`pytest` で、境目の値（読めない行、0 分、記録の無い日）を確かめた
- 段階8：0 から始め、記録の無い日も並べ、件数と「架空」を書いたグラフを、画像に保存した

ここにあるのは、「小さく作って、動かして、確かめる」の、くり返しです。第1部で身につけた流れが、道具が増えても、同じように使えました。AI に手伝ってもらうなら、「`parse_line` に、`20261105` の形の日付も読めるようにしたい。答えの前に、直す場所だけ教えて」「このテストに足りない境目の値を、3 つ挙げて」のように、**部分を指して**聞くと、返事を確かめやすくなります。返ってきたコードは、これまでと同じく、**読んで、小さく動かして、テストに通してから**使います。

## 自分でやってみよう

ここから先は、自分の好みで広げます。1 つ選んで、AI に聞きながら試してみてください。

- 曜日ごとの合計を出して、どの曜日によく勉強しているかを調べる（`record.day.weekday()` は、月曜が `0` の曜日の番号です。第2部 第2回「日付と時刻」）
- 科目の名前に、`Python` のほかにも書き方の揺れ（`py` など）を足して、`parse_line` で同じ科目にそろえる。足したら、テストにも足す（`studylog_parse.py` を `%%writefile` で書き換えたあと、ノートブックの中で使うには、`importlib.reload` で読み直すか、再起動します。第2部 第10回「自分のモジュールを作る」。`!pytest` は毎回読み直すので、そのままで構いません）
- `read_records` のように、期間を指定して絞り込む、新しいジェネレータ（例：`records_between(log, 開始日, 終了日)`）を作る
- 結果を `json`（第2部 第3回「ファイルの読み書き」）か CSV に書き出して、別のノートブックで読み込む
- 第2部 第9回「型ヒント（型を書いて間違いを防ぐ）」の `mypy` で、今回のモジュールの型ヒントを、実際に点検する
- 自分の本当の記録のメモ（個人の情報は載せないこと）で、同じ流れを作る

## 例題

この回の例題は、本文で作ったものを、自分の手でもう少し使うものです。本文のセルを上から順に動かした、同じノートブックの中で解いてください。

### 問1（コードを少し変える）

`parse_line` を使って、次の 3 行を `Record` に直し、それぞれの `minutes` を表示してください。

- `"2026/12/01 国語 1時間15分"`
- `"2026.12.02　化学　45 分"`
- `"2026年12月3日,Python,2時間"`

2 行目の区切りの `.` が、`parse_line` で読めるかどうかも、確かめましょう。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python 初心者です。自分で作った関数 parse_line(line) に、文字列を渡して、返ってきた Record の minutes という属性を表示したいです。答えは言わずに、for で複数の文字列を順に試す書き方のヒントを 1 つだけください。」

### 問2（自分で書く）

「勉強が長かった記録」だけを 1 件ずつ出す、**ジェネレータ関数** `long_sessions(log, border)` を作ってください。`log.records` の中から、`minutes` が `border` 以上の `Record` を `yield` で出します。型ヒントも付けましょう（`log: StudyLog`、`border: int`、戻り値 `Iterator[Record]`）。作ったら、`border=120` で、何件あるかを表示してください（件数は、`count` に 1 つずつ足して数えます）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python 初心者です。リストの中から条件に合うものだけを、yield で 1 つずつ出すジェネレータ関数を書きたいです。答えは言わずに、関数の形（def、for、if、yield）の骨組みだけ見せてください。」

### 問3（自分で書く）

新しいテストのファイル `test_extra.py` を `%%writefile` で作り、`parse_line` の次の 2 つを確かめるテスト関数を書いてください。

- `"2026/12/01 国語 2時間"` は、`minutes` が `120`
- `"2026/12/01 国語 1時間30分"` と `"2026/12/01 国語 90分"` は、同じ `Record` になる

書いたら `!pytest -q test_extra.py` で動かして、成功するか確かめましょう（セルの 1 行目は `%%writefile test_extra.py` にします。`import` も忘れずに書きます）。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python 初心者です。pytest で、自分の関数 parse_line（studylog_parse.py にある）が、2 通りの入力で同じ結果を返すことを確かめるテストを書きたいです。答えは言わずに、test_ で始まる関数と assert の組み立て方のヒントを 1 つだけください。」

## この回のポイント

- 大きめの課題は、読み取る、持つ、集計する、見せる、のように役目で分けて、ファイル（モジュール）に分ける。各段階で動かして確かめ、テストに残しておくと、あとで直すときに安心できる
- 乱雑なデータは、全部を一度に直そうとせず、「読める行は直し、読めない行は、とばして、覚えておく」と決めると、扱いやすい。直した結果は、境目の値をテストに書いて確かめる
- グラフは、棒を 0 から始める、記録の無い日も並べる、件数と出どころを書く、で正直になる。数字をきれいに見せる前に、何を省いていないかを確かめる

## 解答

### 問1の解答

```python
for text in ["2026/12/01 国語 1時間15分",
             "2026.12.02　化学　45 分",
             "2026年12月3日,Python,2時間"]:
    record = parse_line(text)
    print(record.minutes, record)
```

`75`、`45`、`120` が出ます。2 行目の `.` 区切りは、日付の型 `[/.\-年]` に `.` が入っているので、読めます。`45 分` のように、数字と `分` の間に空白があっても、`\s*` が受け止めます。もし読めない行を渡すと `record` が `None` になり、`record.minutes` で `AttributeError` になります（読めない可能性があるときは、`if record is not None:` で確かめてから使います）。

### 問2の解答

```python
from collections.abc import Iterator

from studylog_log import StudyLog
from studylog_record import Record


def long_sessions(log: StudyLog, border: int) -> Iterator[Record]:
    """minutes が border 以上の記録を、1 件ずつ出す。"""
    for record in log.records:
        if record.minutes >= border:
            yield record


count = 0
for record in long_sessions(log, 120):
    count += 1
print(count)
```

件数は `12` です（段階1 の乱数のメモで、120 分以上の記録が 12 件あります）。`>=` にしているので、ちょうど 120 分の記録も数えます（第2部 第11回「テストを書く」の「境目の値」で見た、`>` と `>=` の違いです）。ジェネレータは、`for` で回すたびに 1 件ずつ作られるので、`list(...)` にしなくても数えられます。

### 問3の解答

```python
%%writefile test_extra.py
from studylog_parse import parse_line


def test_two_hours():
    assert parse_line("2026/12/01 国語 2時間").minutes == 120


def test_hours_and_minutes_equal_minutes():
    assert parse_line("2026/12/01 国語 1時間30分") == parse_line("2026/12/01 国語 90分")
```

```python
!pytest -q test_extra.py
```

`2 passed` と出ます。2 つ目のテストは、`Record` どうしを `==` で比べています（`@dataclass` が、中身で比べる `==` を作ってくれたからできます）。違う書き方の入力が、同じ結果になることは、乱雑なデータを扱う関数で、特に確かめたい性質です。

次の回：なし（教材1 はこれで終わりです。ほかの教材は、どれも 教材1 第1部 まで済んでいれば読めます。たとえば 教材4「機械学習」や 教材8「データベースと SQL」へ）
