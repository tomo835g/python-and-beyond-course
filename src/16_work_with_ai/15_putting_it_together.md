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

# 教材16「AI と一緒に仕事をする」第15回　通してやってみる

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/16_work_with_ai/15_putting_it_together.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）。教材1 を読んでいない人は、第1回「この教材での AI の使い方」の「AI に頼むときの基本」をそのまま使ってください。

## この回でできるようになること

- 1つの仕事（催しの準備）を、受け取ったメールの要約、打ち合わせメモの宿題、参加者の表の点検、案内メールの作成、調べものの出どころの確認、別の AI による点検、の順に、これまでの回の道具をつないで通せる
- どの段で、LLM に任せ、どの段で、コードが確かめ、どの段で、人が決めるのかを、自分の仕事に当てはめて分けられる
- 外の AI に文を渡す前に、名前や連絡先を伏せ、返事を元に戻し、送る前の最後の確かめまで、一通りやれる

## 先に済ませておく回

この回は、教材16 のまとめです。次の回で習ったことを、順に使います。どの回も、読んでいなくても、この回の中で言い直すので進められますが、読んでから来るほうが、何をしているかが分かりやすくなります。

- 第2回「仕事で LLM に頼めること、頼めないこと」と第3回「頼み方のコツ（目的・材料・形を渡す）」
- 第4回「長い文書やメールを要約して、返事の下書きを作る」
- 第5回「会議のメモから、決まったことと宿題をまとめる」
- 第7回「LLM の分析を確かめる（数字・グラフ・言いすぎ）」
- 第9回「決まった形の書類やメールを、まとめて作る」
- 第10回「調べものを頼んで、出どころを確かめる」
- 第13回「作ったものを、別の AI に点検させる」
- 第14回「気をつけること（個人情報・会社の決まり）」

Python は知らなくて構いません。コードは「AI が書きそうなコードの見本」として載せるので、実行ボタンを押して結果を見れば進められます（コードを読めるようになりたい人は、教材1「Python」第1部へ）。この回は、これまでの回に出てきたコードを、**この回の中に書き直して**あるので、この回だけで、上から順に動きます。

## 先に、この回の見取り図

この回の作り話は、**写真サークルの冬の撮影合宿**の準備です。宿からメールが届き、サークルの打ち合わせがあり、参加者12人に案内を出す、という流れです。出てくる人も、宿も、メールアドレス（`example.com` は、例に使うために取っておかれた名前です）も、電話番号（実在しない形です）も、**すべて作り話**です。自分や他の人の本物の情報を、このノートブックに入れないでください。

先に、3つ書いておきます。

- この回の LLM の返事は、すべて**作り話の見本の文字列**で、**実際に LLM を呼び出してはいません**。実際の返事は、聞くたびに、また AI の種類によって変わります
- 見本の返事には、**わざと誤りを入れた所があります**。どこに入れたかは、先には書きません。コードが見つけるところを、見てください
- 書いた時点（2026年12月）の話です。サービスの機能や設定、会社や大学の決まり、法律は変わります。この回は、製品名も機能名も法律の条文も、断定して書きません。使うサービスの説明と、自分の所属の決まりは、自分で確かめてください。この回の流れは、「こうすれば安全」という保証ではなく、**気をつけて減らす**ためのものです

通す順番は、次のとおりです。

| 段 | 仕事 | 使う回 |
| --- | --- | --- |
| 1 | 何を任せ、何を自分でやるかを分け、頼み方の型を決める | 第2回、第3回 |
| 2 | 宿から届いたメールを要約させ、数字を原文と照らす | 第4回 |
| 3 | 打ち合わせのメモから、宿題の表を作らせ、担当と期限を元のメモと照らす。宿のメールの期限とも照らす | 第5回 |
| 4 | 参加者の表を点検して、直す | 第7回、第9回 |
| 5 | 案内メールを、12人分まとめて作り、確かめる | 第9回 |
| 6 | 調べものの出どころを確かめて、使える一文だけ案内に足す | 第10回 |
| 7 | 案内の1通から名前や連絡先を伏せ、別の AI に点検させ、元に戻す | 第13回、第14回 |
| 8 | 全部をまとめて、送る前の最後の確かめをする | 第14回 |

人が決める所と、コードが確かめる所と、LLM に任せる所は、段ごとに違います。それが見えるように、各段の最後に、**その段で何が見つかったか**を、記録に残していきます。

## 段1　何を任せ、何を自分でやるか

仕事を始める前に、第2回「仕事で LLM に頼めること、頼めないこと」の「任せる・一緒にやる・自分でやる」で、全体を分けておきます。この合宿の準備を、次のように分けました。

| 仕事 | 分け方 | 理由 |
| --- | --- | --- |
| メールの要約、宿題の洗い出し | 一緒にやる | LLM は速いが、数字や担当を取り違えることがある。原文と照らす |
| 案内メールの雛形（ひながた。穴埋めの型）の下書き | 一緒にやる | 文面を考えるのは得意。ただし言いすぎを入れることがあるので、人が読んで直す |
| 12人分の宛名・金額の差し込み | コードに任せる | 同じ手順の繰り返しは、コードのほうが間違えない |
| 参加費を、いくらにするか、誰に声をかけるか | 自分でやる | 責任のある判断。LLM は、事情を知らない |
| 手付金の振込、メールを送る操作 | 自分でやる | 取り消せない。人が最後に押す |

頼み方は、第3回「頼み方のコツ（目的・材料・形を渡す）」の、目的・材料・形を使います。この回で使う頼み方の型を、1つ書いておきます（実行しないので、`text` で囲んであります）。

```text
【目的】写真サークルの合宿の案内メールを、参加者12人に出します。読むのは、サークルの部員です
【材料】（ここに、宿からのメールの要約や、日時・集合場所などの決まったことを貼る）
【形】本文だけ。宛名と金額は、あとで私が差し込むので、{name}、{fee_text} のように穴にしてください
【守ってほしいこと】材料に無いことは書かない。分からないことは「未定」と書く
```

「材料に無いことは書かない」と頼んでも、LLM が、書き足すことはあります。だから、このあとの各段に、**確かめ**があります。

最初のセルは、この回の準備です。表を扱う pandas（教材1「Python」第1部 第11回「pandas」で習います）と、文字の形で探す `re`（正規表現）を読み込み、記録を入れる入れ物を作ります。`re` は、教材1 では扱っていないので、書いてあるとおりに使えば十分です（くわしくは、教材1 第2部 第1回「文字列の処理と正規表現」で習います）。

```python
import datetime
import json
import re

import pandas as pd

# 各段で見つかったことを、ここに記録していく（最後に表にまとめる）
report = []


def date_text(d):
    """日付を「2027年1月23日(土)」の形の文字にする。曜日は、コードで決める"""
    weekdays = "月火水木金土日"
    return f"{d.year}年{d.month}月{d.day}日({weekdays[d.weekday()]})"


print(date_text(datetime.date(2027, 1, 23)))
print(date_text(datetime.date(2027, 1, 24)))
```

## 段2　届いたメールを要約させて、数字を照らす

宿から、予約の確定のメールが届きました（作り話です）。第4回「長い文書やメールを要約して、返事の下書きを作る」のとおり、要約は、LLM に頼んで速くなる一方、**数字や日付を取り違える**ことがあります。要約の数字を、コードで原文と照らします。

```python
# 宿から届いたメール（作り話）
MAIL = """件名：冬の撮影合宿のご予約について
写真サークル ご担当者様
ご予約ありがとうございます。1月23日(土)〜24日(日)、1泊2日、12名様で承りました。
宿泊料金は、1名様 1泊2食付きで 9,800 円です。
ご予約の確定には、1月8日(金)までに、手付金（宿泊料金の総額の3割）をお振込みください。
人数が10名未満になる場合は、1月15日(金)までのご連絡で、キャンセル料はかかりません。
送迎バスは、駅前を午後2時に出発します。
アレルギーのある方は、1月12日(火)までにお知らせください。
やまなみ荘"""

# 【LLM の返事の見本】作り話。わざと誤りを入れてある（実際に LLM を呼び出してはいない）
SUMMARY = """・1月23日(土)〜24日(日)、1泊2日、12名で予約が確定した
・料金は、1名 9,800 円（1泊2食付き）
・手付金は、総額の 5 割。1月8日(金)までに振込
・人数が10名未満になるときは、1月15日(金)までの連絡でキャンセル料なし
・送迎バスは、駅前を午後2時に出発
・アレルギーは、1月12日(火)までに連絡"""


def numbers_in(text):
    """文の中の数字（9,800 のような、カンマ付きも1つとして）を集める"""
    return set(re.findall(r"\d+(?:,\d{3})*", text))


def check_numbers(summary, original):
    """要約にあって、原文に無い数字を返す"""
    return sorted(numbers_in(summary) - numbers_in(original))


odd = check_numbers(SUMMARY, MAIL)
print("原文に無い数字：", odd or "なし")
report.append(("2 要約", "第4回", f"原文に無い数字 {odd}"))
```

要約にあって原文に無い数字は、`5` でした。原文は「3割」なのに、要約が「5割」になっています。手付金の割合を間違えたまま、会計の担当に回していたら、困ったところです。この確かめは、数字の**有無**を見るだけで、「どの数字が、どの項目の数字か」までは見ません（たとえば、日付どうしを入れ替えても、気づきません）。だから、コードの確かめのあとに、**元の文を、自分の目で読む**ことも、第4回と同じように必要です。

### やってみよう

`SUMMARY` の `5 割` を、`3 割` に直して、もう一度実行してください。「なし」になります（確かめたら、元の `5 割` に戻します）。

要約から、**自分たちがすること**を、メールの日付とあわせて出しておきます。次の段で、宿題の表と照らします。

- 1月8日(金)までに、手付金を振り込む
- 1月12日(火)までに、参加者のアレルギーを集めて、宿へ知らせる
- 1月15日(金)までに、人数が10名未満になりそうかを、決める

## 段3　打ち合わせのメモから、宿題の表を作る

次の日、サークルで打ち合わせをしました。第5回「会議のメモから、決まったことと宿題をまとめる」と同じように、**メモを LLM に渡して、宿題（担当と期限）の表にしてもらい**、元のメモと照らします。

```python
# 打ち合わせのメモ（作り話）。1行が1つの話題
MEMO_LINES = [
    "宿は、やまなみ荘（12名で予約済み）に決める",
    "手付金の振込は、上田が、1月8日までに行う",
    "アレルギーの聞き取りは、井上が、1月12日までに行う",
    "撮影場所の下見は、やる人が未定",
    "案内メールは、青木が作り、12月27日までに参加者へ送る",
]

# 【LLM の返事の見本】作り話。わざと誤りを入れてある（実際に LLM を呼び出してはいない）
# line は、元のメモの行の番号（0 から数える）
TASKS = [
    {"line": 1, "task": "手付金を振り込む", "owner": "上田", "due": "1月8日"},
    {"line": 2, "task": "アレルギーを聞き取る", "owner": "井上", "due": "1月12日"},
    {"line": 3, "task": "撮影場所を下見する", "owner": "遠藤", "due": "未定"},
    {"line": 4, "task": "案内メールを送る", "owner": "青木", "due": "12月27日"},
]


def check_tasks(tasks, memo_lines):
    """担当と期限が、元のメモの行に書いてあるか。無いものの一覧を返す"""
    problems = []
    for t in tasks:
        line = memo_lines[t["line"]]
        if t["owner"] != "未定" and t["owner"] not in line:
            problems.append(f"{t['task']}：担当「{t['owner']}」は、メモの「{line}」に書かれていない")
        if t["owner"] == "未定" and "未定" not in line:
            problems.append(f"{t['task']}：メモの「{line}」では担当が決まっているのに、「未定」になっている")
        if t["due"] != "未定" and t["due"] not in line:
            problems.append(f"{t['task']}：期限「{t['due']}」は、メモの「{line}」に書かれていない")
    return problems


problems = check_tasks(TASKS, MEMO_LINES)
for p in problems:
    print("・", p)
```

「撮影場所の下見」は、メモに「やる人が未定」とあるのに、見本は、担当を `遠藤` にしています。**決まっていないことを、LLM が決めて埋めた**形です。第5回で見た、よくある誤りです。担当は、本人に確かめるまで、`未定` にしておきます。直して、もう一度調べます。

```python
# 人が直す：担当は、決まっていないので「未定」
TASKS[2]["owner"] = "未定"
print("直したあと：", check_tasks(TASKS, MEMO_LINES) or "問題なし")
```

次に、段2で出した、宿のメールの期限（自分たちがすること）と、宿題の表を照らします。メモは、打ち合わせで話したことしか残らないので、**宿のメールにだけある宿題**が、抜けていることがあります。

```python
# 段2で出した、宿のメールの期限
INN_DUES = [
    ("手付金を振り込む", "1月8日"),
    ("アレルギーを聞き取る", "1月12日"),
    ("人数が10名未満になりそうかを決める", "1月15日"),
]
missing_tasks = []
for task, due in INN_DUES:
    same = [t for t in TASKS if t["task"] == task]
    if not same:
        print(f"宿題の表に無い：{task}（宿の期限 {due}）")
        missing_tasks.append({"task": task, "owner": "未定", "due": due})
    elif same[0]["due"] != due:
        print(f"期限が食い違う：{task}（宿 {due}、表 {same[0]['due']}）")
    else:
        print(f"合っている：{task}（{due}）")

# 人が足す：宿のメールにだけある宿題（担当は、まだ決めていないので「未定」）
tasks_table = pd.concat([pd.DataFrame(TASKS), pd.DataFrame(missing_tasks)], ignore_index=True)
tasks_table = tasks_table[["task", "owner", "due"]]
print()
print(tasks_table.to_string(index=False))
report.append(("3 宿題の表", "第5回", f"元のメモと合わない {len(problems)} 件、宿のメールにだけある宿題 {len(missing_tasks)} 件"))
```

手付金とアレルギーの期限は、宿のメールとメモで同じでした。「人数が10名未満になりそうかを決める」（1月15日まで）は、打ち合わせで話に出ず、メモにありませんでした。担当を決めるのは人なので、ここでは `未定` のまま表に足し、次の打ち合わせで決めます。

### やってみよう

`TASKS` の最初の行の `"due": "1月8日"` を、`"1月9日"` に書き換えて、`check_tasks(TASKS, MEMO_LINES)` を実行してください。元のメモに無い期限として、知らせてくれます。続けて、宿のメールと照らすセルも実行すると、「期限が食い違う」も出ます（確かめたら、元に戻します）。

## 段4　参加者の表を点検して、直す

参加者12人の表です。メールに「12名で予約」とあったので、**人数も、合計も、メールと合うか**を、コードで確かめます。第7回「LLM の分析を確かめる（数字・グラフ・言いすぎ）」の行数・欠けた値・合計の見方と、第9回「決まった形の書類やメールを、まとめて作る」の表の点検を合わせたものです。表は、LLM が作ったものではなく、人が集めたものですが、**元の表が間違っていれば、作ったものも全部間違います**。作る前に、点検します。

```python
# 参加者の表（作り話）。わざと、入力の誤りを3つ入れてある
rows = [
    ("P01", "青木 さくら", "aoki@example.com", 9800, "なし"),
    ("P02", "井上 健太", "inoue@example.com", 9800, "卵"),
    ("P03", "上田 美咲", "ueda@example.com", 9800, "未回答"),
    ("P04", "遠藤 大輔", "endo@example.com", 9800, "なし"),
    ("P05", "岡田 結衣", "okada@example.com", 9800, "未回答"),
    ("P06", "加藤 翔", "kato@example.com", 9800, "そば"),
    ("P07", "木村 直子", "kimura@example.com", 980, "なし"),
    ("P08", "工藤 誠", "kudo@example.com", 9800, "なし"),
    ("P09", "小林 洋平", None, 9800, "未回答"),
    ("P10", "斎藤 圭", "saito@example.com", 9800, "なし"),
    ("P11", "佐々木 彩", "okada@example.com", 9800, "なし"),
    ("P12", "島田 悠", "shimada@example.com", 9800, "なし"),
]
people = pd.DataFrame(rows, columns=["id", "name", "email", "fee", "allergy"])

UNIT_FEE = 9800     # 1名の料金（宿のメールより）
HEADCOUNT = 12      # 予約の人数（宿のメールより）


def check_table(table, headcount, unit_fee):
    """表に、おかしな所が無いか。問題の一覧を返す（無ければ空）"""
    problems = []
    if len(table) != headcount:
        problems.append(f"人数が違う：表 {len(table)} 人、予約 {headcount} 人")
    for col, n in table.isna().sum().items():
        if n > 0:
            ids = list(table.loc[table[col].isna(), "id"])
            problems.append(f"「{col}」に空欄が {n} 個ある（{', '.join(ids)}）")
    filled = table.dropna(subset=["email"])
    for mail, group in filled.groupby("email"):
        if len(group) > 1:
            problems.append(f"メールアドレスが重複：{mail}（{', '.join(group['id'])}）")
    for p in table.itertuples():
        if p.fee != unit_fee:
            problems.append(f"{p.id}：参加費が {p.fee:,} 円（{unit_fee:,} 円のはず）")
    expected = headcount * unit_fee
    if table["fee"].sum() != expected:
        problems.append(f"参加費の合計が合わない：表 {table['fee'].sum():,} 円、メールから {expected:,} 円")
    return problems


problems = check_table(people, HEADCOUNT, UNIT_FEE)
for p in problems:
    print("・", p)
report.append(("4 参加者の表", "第7回・第9回", f"表の問題 {len(problems)} 件"))
```

3つの誤りが、4件の指摘になって出ました（合計の食い違いは、参加費の桁の誤りが原因です）。コードが見つけられるのは、ここまでです。**どう直すかは、人が決めます**。参加費の `980` は、桁の入力ミスらしいですが、本当に 9,800 円か、本人に確かめます。空欄の人には、連絡して聞きます。同じメールアドレスの2人は、どちらかが間違いです。ここでは、本人たちに聞いて分かったことにして、直します。

```python
# 人が本人に確かめたあとの直し（見本）
people.loc[people["id"] == "P07", "fee"] = 9800
people.loc[people["id"] == "P09", "email"] = "kobayashi@example.com"
people.loc[people["id"] == "P11", "email"] = "sasaki@example.com"

print("直したあと：", check_table(people, HEADCOUNT, UNIT_FEE) or "問題なし")

# アレルギーが「未回答」の人（宿への連絡は、1月12日まで）
pending = people[people["allergy"] == "未回答"]
print("アレルギー未回答：", ", ".join(pending["name"]))
```

「未回答」は、空欄ではなく、文字として入れてあるので、`check_table` は見つけません。**エラーにならないが、放っておいてはいけないもの**です。この3人には、案内メールの中で、アレルギーを知らせてもらうよう頼みます（次の段）。

### やってみよう

`HEADCOUNT = 12` を `HEADCOUNT = 13` に変えて、`check_table(people, HEADCOUNT, UNIT_FEE)` を実行してください。人数と合計が、予約と合わなくなります（確かめたら、`12` に戻します）。

## 段5　案内メールを、12人分まとめて作る

第9回「決まった形の書類やメールを、まとめて作る」のとおり、**雛形を1つ作り、穴を表の値で埋めて**、12通を作ります。雛形は、LLM に下書きを頼んだ返事の見本です。宛名と金額は、LLM に書かせず、**コードが表から差し込みます**。

```python
# 【LLM の返事の見本】雛形。作り話。わざと誤りを入れてある（実際に LLM を呼び出してはいない）
BODY_TEMPLATE = """{name} 様

{event}のご案内です。
日時：{date}〜{date_end}（1泊2日）
宿：{inn}
集合：{meet}（バスは午後2時に出発します）
参加費：{fee_text} 円（{deadline}までに、事務局へお支払いください）
雪の心配はないので、普通の靴で大丈夫です。
{extra}
当日の連絡先：090-0000-1234（事務局）
お問い合わせは {contact} までお願いします。

{organizer}"""

EVENT = {
    "event": "冬の撮影合宿",
    "date": date_text(datetime.date(2027, 1, 23)),
    "date_end": date_text(datetime.date(2027, 1, 24)),
    "inn": "やまなみ荘",
    "meet": "駅前",
    "deadline": date_text(datetime.date(2027, 1, 5)),
    "organizer": "写真サークル 事務局",
    "contact": "club@example.com",
}


def build_drafts(table, tip=""):
    """表の1行ごとに、案内メールを作って、一覧の表にする。tip は、全員に付ける一言"""
    out = []
    for p in table.itertuples():
        extra = []
        if tip:
            extra.append(tip)
        if p.allergy == "未回答":     # 未回答の人にだけ、お願いを足す
            extra.append("アレルギーの有無を、1月12日(火)までにお知らせください。")
        body = BODY_TEMPLATE.format(
            name=p.name, fee_text=f"{p.fee:,}", extra=" ".join(extra), **EVENT)
        out.append({"id": p.id, "email": p.email,
                    "subject": f"【{EVENT['event']}】のご案内", "body": body})
    return pd.DataFrame(out)


drafts = build_drafts(people)
print(len(drafts), "通を作った")
print(drafts.loc[2, "body"])     # 未回答の人（P03）の1通
```

`P03` の1通には、アレルギーのお願いの一文が入っています。次に、第9回の確かめ（全員分あるか、穴が残っていないか、宛名とアドレスが表と合うか、金額が表と合うか）を、12通全部にかけます。

```python
# 【AI が書きそうなコードの見本】下書きを確かめる（第9回と同じ形）
def check_drafts(drafts, targets):
    """下書きが、宛先の表と合っているか。問題の一覧を返す（無ければ空）"""
    problems = []
    if len(drafts) != len(targets):
        problems.append(f"件数が違う：下書き {len(drafts)} 通、宛先 {len(targets)} 人")
    if drafts["id"].duplicated().any():
        problems.append("同じ人への下書きが、2通以上ある")
    for missing in sorted(set(targets["id"]) - set(drafts["id"])):
        problems.append(f"{missing}：下書きが無い")

    t = targets.set_index("id")
    for d in drafts.itertuples():
        if d.id not in t.index:
            problems.append(f"{d.id}：宛先の表に無い人への下書き")
            continue
        row = t.loc[d.id]
        text = d.subject + "\n" + d.body
        if re.search(r"[{}]", text):
            problems.append(f"{d.id}：穴（波かっこ）が残っている")
        if re.search(r"nan|NaN|None", text):
            problems.append(f"{d.id}：空欄を表す文字（nan・None）が入っている")
        if row["name"] not in d.body:
            problems.append(f"{d.id}：本文に、宛名（{row['name']}）が無い")
        if d.email != row["email"]:
            problems.append(f"{d.id}：メールアドレスが表と違う")
        amounts = {int(a.replace(",", "")) for a in re.findall(r"([\d,]+)\s*円", d.body)}
        if amounts != {row["fee"]}:
            problems.append(f"{d.id}：金額が表と違う（本文 {sorted(amounts)}、表 {row['fee']}）")
    return problems


problems = check_drafts(drafts, people)
print("下書きの点検：", problems or "問題なし")
report.append(("5 案内メール", "第9回", f"{len(drafts)} 通、形の問題 {len(problems)} 件"))

# 確かめのコードが、間違いを見つけられるか試す（わざと壊す）
broken = drafts.drop(index=5).copy()
broken.loc[0, "body"] = broken.loc[0, "body"].replace("9,800 円", "8,800 円")
for p in check_drafts(broken, people):
    print("・", p)
```

「問題なし」でした。壊したほうでは、抜けた1人と、変えた金額が、見つかっています。**確かめのコードは、わざと壊して試してから**信じます。

ただし、この確かめは、**形**（宛名、金額、穴）を見るもので、**文面の中身**は見ません。雛形を読み返すと、「雪の心配はないので、普通の靴で大丈夫です。」という一文があります。材料にあったのは、「宿のメール」と「打ち合わせのメモ」だけで、天気のことは、どこにも書いてありません。LLM が、**材料に無いことを、言い切って書き足した**のです。コードの確かめは、これを通してしまいました。これを見つけるのは、段7（別の AI の点検と、人の読み直し）です。

### やってみよう

`drafts.loc[0, "body"]` を `print` して、頭から読んでください。上の一文のほかに、自分なら直したくなる所が、ほかにもあるか探してみましょう。

## 段6　調べものの出どころを確かめて、使える一文だけ足す

案内に、「寒い所では電池が早く減るので、予備を持ってきてください」という一言を足したくなりました。第10回「調べものを頼んで、出どころを確かめる」のとおり、LLM に調べものを頼むと、出どころ（URL）と引用を付けて返してくれることがありますが、**引用が原文に無かったり、数字が違ったり**します。人が、リンク先を開いて、**原文を写して**きたことにして、照らします。

```python
# 【LLM の返事の見本】調べものの結果。作り話。URL は例（example.com）。
# わざと誤りを入れてある（実際に LLM を呼び出してはいない）
CLAIMS = [
    {"claim": "低温では、電池の持ちが短くなる",
     "quote": "低温になると、電池の持ちは短くなる", "number": None,
     "url": "https://example.com/guide/battery"},
    {"claim": "氷点下の屋外では、持ちが5割ほど短くなる",
     "quote": "持ちが5割ほど短くなる", "number": "5割",
     "url": "https://example.com/guide/battery"},
    {"claim": "予備の電池は、体に近いポケットに入れておくとよい",
     "quote": "体に近いポケットに入れておくとよい", "number": None,
     "url": "https://example.com/guide/pocket"},
]

# 人がリンク先を開いて、写した原文（作り話）。pocket のほうは、まだ開いていない
SOURCES = {
    "https://example.com/guide/battery":
        "低温になると、電池の持ちは短くなる。氷点下の屋外では、持ちが3割ほど短くなることがある。"
        "予備の電池は、体に近いポケットに入れておくとよい。",
}


def check_claims(claims, sources):
    """引用と数字が、写した原文にあるか。1件ごとの結果の表を返す"""
    rows = []
    for c in claims:
        text = sources.get(c["url"])
        if text is None:
            status = "未確認（原文を写していない）"
        elif c["quote"] not in text:
            status = "引用が原文に無い"
        elif c["number"] and c["number"] not in text:
            status = "数字が原文に無い"
        else:
            status = "確認できた"
        rows.append({"claim": c["claim"], "status": status})
    return pd.DataFrame(rows)


result = check_claims(CLAIMS, SOURCES)
print(result.to_string(index=False))
report.append(("6 調べもの", "第10回", f"確認できた {(result['status'] == '確認できた').sum()} / {len(result)} 件"))
```

3件のうち、**確認できた**のは1件だけです。2件目は、LLM の言う「5割」が、原文では「3割」でした（引用も、原文にありません）。3件目は、LLM が挙げた出どころ（`pocket` のページ）を、まだ開いていないので、まだ使えません。実は、写した `battery` のページにも同じ文がありますが、それは LLM が挙げた出どころとは別のページです。使うなら、`pocket` のページを開いて原文を写して照らすか、`battery` のページを出どころとして挙げ直します。

案内に足すのは、**確認できた1件目だけ**を、言いすぎないように書いた一文です。数字は入れません。

```python
TIP = "寒い所では電池の持ちが短くなるので、予備の電池を持ってきてください。"

drafts = build_drafts(people, tip=TIP)
problems = check_drafts(drafts, people)
print("足したあとの下書きの点検：", problems or "問題なし")
print(drafts.loc[0, "body"])
```

数字の入った2件目は、原文の「3割ほど」に直せば使えますが、「氷点下の屋外」という条件つきの話で、この案内には要りません。**使えることと、使うべきことは、別**です。

### やってみよう

`CLAIMS` の2件目にある3つの `5割`（`claim`、`quote`、`number`）を、すべて `3割` に書き換えて、`check_claims(CLAIMS, SOURCES)` を実行してください。2件目が「確認できた」になります（確かめたら、元に戻します）。

## 段7　案内の1通を伏せて、別の AI に点検させる

形は合っていても、中身（言いすぎなど）は、コードでは分かりません。第13回「作ったものを、別の AI に点検させる」のとおり、**別の AI に、点検役を頼みます**。ただし、案内メールには、**名前、メールアドレス、電話番号、宿の名前**が入っています。外の AI に渡す前に、第14回「気をつけること（個人情報・会社の決まり）」のとおり、仮名に置き換えます。

そして、その前に、**会社や大学の決まり**を確かめます。決まりで、外の AI に文を渡すこと自体が禁止されているなら、置き換えてもだめです。この作り話では、サークルの決まりが無いので、窓口（部長）に聞いて、「伏せた文なら、点検に出してよい」と返事をもらった、ということにします。

置き換える道具は、第14回で作った `pseudonymize`（仮名に置き換える）と `restore`（元に戻す）、`check_left`（残りを調べる）です。この回の中に、書き直します。

```python
# 【AI が書きそうなコードの見本】渡す前の文を、仮名に置き換える（第14回と同じ形）。外へは通信しない
FORMS = {
    "メール": r"[A-Za-z0-9._+-]+@[A-Za-z0-9-]+(?:\.[A-Za-z0-9-]+)+",
    "電話": r"(?<![\d-])0\d{1,4}-\d{1,4}-\d{4}(?![\d-])",
    "社員番号": r"(?<![A-Za-z0-9])E\d{6}(?!\d)",
}


def pseudonymize(text, roster):
    """text の中の、名簿の言葉と、FORMS の形のものを、仮名に置き換える。
    返すもの：（置き換えた文, 対応表 {仮名: 元の言葉}）"""
    words = sorted(roster, key=len, reverse=True)   # 長い言葉を先に探す
    kinds = []      # 探すものの種類（名簿は None）
    pieces = []     # 探す形
    if words:
        kinds.append(None)
        pieces.append("|".join(re.escape(w) for w in words))
    for kind, form in FORMS.items():
        kinds.append(kind)
        pieces.append(form)
    big = re.compile("|".join(f"(?P<g{i}>{p})" for i, p in enumerate(pieces)))

    table = {}      # 仮名 → 元の言葉（自分だけが持つ）
    seen = {}       # 元の言葉 → 仮名（同じ言葉は、同じ仮名にする）
    counts = {}     # 種類ごとの、仮名の通し番号

    def replace(m):
        original = m.group(0)
        if original not in seen:
            kind = kinds[int(m.lastgroup[1:])]
            if kind is None:
                kind = roster[original]
            counts[kind] = counts.get(kind, 0) + 1
            alias = f"【{kind}{counts[kind]}】"
            seen[original] = alias
            table[alias] = original
        return seen[original]

    return big.sub(replace, text), table


def restore(reply, table):
    """返事の中の仮名を元に戻す。対応表に無い仮名が残っていれば、それも返す"""
    left = []       # 対応表に無かった仮名

    def back(m):
        alias = m.group(0)
        if alias in table:
            return table[alias]
        left.append(alias)
        return alias            # 分からないものは、そのまま残す

    # 【…】を1回だけ左から見ていくので、戻した言葉が、もう一度書き換わることは無い
    return re.sub(r"【[^】]*】", back, reply), left


def check_left(text):
    """置き換えた後の文に、怪しいものが残っていないかを調べて、注意の一覧を返す"""
    warnings = []
    if "@" in text or "＠" in text:
        warnings.append("@ が残っている（メールアドレスかもしれない）")
    if re.search(r"[0-9０-９]{7,}", text):
        warnings.append("数字が7けた以上続く所が残っている（電話番号や番号かもしれない）")
    return warnings
```

点検に出すのは、`P01` の1通です。名簿は、参加者の名前と、宿の名前です（名前や宿の名前は、形では探せないので、一覧で渡します）。

```python
target_id = "P01"
original_body = drafts.loc[drafts["id"] == target_id, "body"].iloc[0]

roster = {name: "人" for name in people["name"]}
roster["やまなみ荘"] = "宿"

masked, table = pseudonymize(original_body, roster)
print(masked)
print()
for alias, original in table.items():
    print(alias, "←", original)
print()
print("残りの確認：", check_left(masked) or "怪しいものは見つからなかった")
report.append(("7 伏せる", "第14回", f"仮名 {len(table)} 個、残りの注意 {len(check_left(masked))} 件"))
```

名前、宿、電話番号、メールアドレスが、仮名になりました。`table`（対応表）は、**外の AI に渡さず**、手元だけに置きます。`check_left` が何も出さなかったことは、「安全」の保証ではありません。**置き換えた文を、人が頭から読み直して**から、渡します。この文には、「駅前」「1月23日」「参加費 9,800 円」が残っていますが、これらは、宿の人や参加者の誰かを特定する情報ではないので、点検に必要な情報として、渡すことにします（この判断は、人がします）。

次は、点検役の返事の見本です。第13回の点検の頼み方の雛形（見てほしいこと、場所と理由を挙げる、無ければ無いと言う、直さず指摘する）で頼んだ、という想定です。

```python
# 【点検役の返事の見本】作り話。わざと、間違った指摘を1つ入れてある（実際に AI を呼び出してはいない）
REVIEW = """点検しました。
[
  {"id": 1, "place": "雪の心配はないので、普通の靴で大丈夫です。", "kind": "言いすぎ",
   "reason": "天気は分からないはずなのに、雪の心配はないと言い切っている",
   "suggestion": "雪が降ることもあるので、滑りにくい靴で来てください。"},
  {"id": 2, "place": "午後2時", "kind": "数字",
   "reason": "バスの出発は、午後3時と案内されることが多い（自信がない）",
   "suggestion": "午後3時"}
]
"""

REQUIRED = {"id", "place", "kind", "reason", "suggestion"}


def load_review(text, draft):
    """返事から JSON の一覧を取り出して、表にする。形が違えばエラーにする"""
    start, end = text.find("["), text.rfind("]")
    if start == -1 or end == -1:
        raise ValueError("JSON の一覧が見つからない")
    items = json.loads(text[start:end + 1])
    for item in items:
        missing = REQUIRED - set(item)
        if missing:
            raise ValueError(f"指摘{item.get('id')}の項目が足りない {sorted(missing)}")
    df = pd.DataFrame(items)
    df["count"] = df["place"].apply(draft.count)   # 場所の文字が、下書きに何か所あるか
    return df[["id", "kind", "place", "count", "reason", "suggestion"]]


findings = load_review(REVIEW, masked)
print(findings[["id", "kind", "place", "count"]].to_string(index=False))
```

`count` は、どちらも `1` です。場所が、下書きの中に1か所だけあり、どこを指しているかが決まります。次に、**人が、指摘を採るかどうかを決めます**。

- 指摘1（言いすぎ）：段5で、人が気づいた所と同じです。材料に天気は無いので、採る
- 指摘2（バスの時刻）：点検役は、宿のメールを見ていません。宿のメール（`MAIL`）には、「午後2時」と書いてあります。理由は「ことが多い」という一般論なので、採らない

```python
print("宿のメールに「午後2時」がある：", "午後2時" in MAIL)

findings["decision"] = findings["id"].map({1: "採る", 2: "採らない"})
print(findings[["id", "kind", "decision"]].to_string(index=False))
```

「採る」にした指摘だけを、伏せた文に当てます。当てる前に、場所がちょうど1か所かを確かめます（第13回と同じです）。当てたあとの文を、**対応表で元に戻し**、戻せない仮名が残っていないかも調べます。

```python
def apply_findings(draft, findings):
    """採った指摘だけを当てた文章と、何をしたかの記録を返す（元の draft は変えない）"""
    text = draft
    log = []
    for row in findings[findings["decision"] == "採る"].itertuples():
        n = text.count(row.place)
        if n != 1:
            log.append(f"(指摘{row.id}) 場所が {n} か所なので、当てなかった")
            continue
        text = text.replace(row.place, row.suggestion)
        log.append(f"(指摘{row.id}) 「{row.place}」 → 「{row.suggestion}」")
    return text, log


revised, log = apply_findings(masked, findings)
for line in log:
    print(line)

final_body, left = restore(revised, table)
print()
print("戻せなかった仮名：", left or "なし")
print()
print(final_body)
```

`午後2時` は、そのままです。点検役の間違った指摘を採っていたら、正しい時刻が、間違った時刻に変わるところでした。第13回のとおり、**点検役の指摘も、AI の返事の1つ**で、理由が付いていても、正しいとは限りません。

```python
report.append(("7 別の AI の点検", "第13回", f"指摘 {len(findings)} 件、採った {(findings['decision'] == '採る').sum()} 件"))

# 採った直しは、点検に出した1通だけでなく、雛形に当てて、12通を作り直す
for row in findings[findings["decision"] == "採る"].itertuples():
    BODY_TEMPLATE = BODY_TEMPLATE.replace(row.place, row.suggestion)
drafts = build_drafts(people, tip=TIP)

# 形の確かめを、最後にもう一度
print("作り直した12通の点検：", check_drafts(drafts, people) or "問題なし")
print("「雪の心配はない」が残っている通数：", drafts["body"].str.contains("雪の心配はない").sum())
print("戻した1通と、作り直した", target_id, "が同じか：",
      final_body == drafts.loc[drafts["id"] == target_id, "body"].iloc[0])
```

点検に出したのは1通だけですが、言いすぎは雛形にあったので、**12通全部に入っていました**。直しは雛形に当てて、12通を作り直し、もう一度 `check_drafts` にかけます。戻した1通と、作り直した `P01` が同じなので、伏せて戻す間に、文が崩れていないことも分かります。

### やってみよう

1. `REVIEW` の指摘2の `"place": "午後2時"` を `"午後2時半"` に書き換えて、`load_review(REVIEW, masked)` を実行してください。`count` が `0` になります。点検役が、下書きに無い文字を挙げている（写し間違いか、作り話）、という知らせです（確かめたら、元に戻します）
2. `del roster["青木 さくら"]` で名簿から1人を消して、`print(pseudonymize(original_body, roster)[0])` を実行してください。名簿に無い名前は、置き換わらずに、残ってしまいます。`check_left` は、これを見つけません（確かめたら、`roster["青木 さくら"] = "人"` で名簿を元に戻します）

## 段8　全部をまとめて、送る前の最後の確かめをする

各段で記録しておいたものを、1つの表にします。

```python
summary = pd.DataFrame(report, columns=["段", "使った回", "見つかったこと"])
print(summary.to_string(index=False))
```

この表の「見つかったこと」が、**確かめずに進めていたら、そのまま出ていたもの**です。並べると、次のとおりです。

- 要約の数字の誤り（手付金の割合）
- 決まっていない担当を、LLM が埋めた誤り。宿のメールにだけあって、メモから抜けていた宿題
- 参加者の表の入力ミス（桁、空欄、重複したアドレス）
- 調べものの、原文に無い数字と、引用
- 案内メールの、言いすぎ（12通全部に入っていた）
- 点検役の、間違った指摘（バスの時刻）

そして、送る前の最後に、**人が、チェックリストで確かめます**。コードが「問題なし」と言ったことは、チェックリストの、一部にすぎません。

```python
checklist = [
    ("要約の数字を、原文と照らした", "段2"),
    ("宿題の担当と期限を、元のメモと宿のメールと照らした", "段3"),
    ("参加者の表を、人数・合計・アドレスで点検して、直した", "段4"),
    ("案内メールを、12通とも、宛名・金額・穴で確かめた", "段5"),
    ("調べものの数字と引用を、原文と照らした。確認できた分だけ使った", "段6"),
    ("外の AI に渡す前に、決まりを確かめ、名前と連絡先を伏せた", "段7"),
    ("点検役の指摘を、採る・採らないを決めて、採った分だけ雛形を直し、12通を作り直した", "段7"),
    ("直した文を、元に戻し、人が頭から読み直した", "段7"),
    ("送るのは、自分。LLM やコードには、送らせない", "段8"),
]
for i, (item, step) in enumerate(checklist, 1):
    print(f"[ ] {i}. {item}（{step}）")
```

最後の項目は、コードで確かめられません。**メールを送る、お金を振り込む、という取り消せない操作は、人が押します**。第2回「仕事で LLM に頼めること、頼めないこと」の「責任ある判断や決裁を、任せる」と「自分で確かめずに、そのまま送る」のとおりです。

## 通してみて分かること

- **LLM は、段のあちこちで使った**（要約、宿題の洗い出し、雛形、調べもの、点検）。どれも速く、役に立ちました。同時に、LLM の返事のどれにも、**誤りが入っていました**。誤りは、LLM を使う段にだけ入るものではなく、人が集めた表にも入っていました
- **コードの確かめは、人の確かめの代わりではなく、手伝い**です。コードは、数字の有無、宛名、金額、穴を、12通でも1200通でも同じように確かめます。ただし、「雪の心配はない」のような、中身の言いすぎは、見つけられませんでした
- **人が決める所は、どの段にもあった**：直し方（段4）、採る・採らない（段7）、渡してよいか（段7）、送るか（段8）。決める人が、最後に責任を持ちます
- この回で使わなかった回もあります。第6回「データの分析を LLM に任せる（Colab の Gemini に頼む）」は、参加者のアンケートの集計などに、第8回「たくさんのファイルの整理を LLM に頼む」は、合宿の写真の整理に、第11回「発表の資料の骨組みを作る」は、合宿の報告会に、使えます。仕事の流れは、場面で変わります。**段を全部入れる必要はなく、必要な段だけ**使ってください

## 例題

### 問1（コードを少し変える）

段2の要約に、LLM が、計算した金額の1行を足してきたとします。

```text
・手付金は、総額 117,600 円の 3 割で、35,280 円
```

`5 割` を `3 割` に直した `SUMMARY` に、この1行を足した要約を作って、`check_numbers` にかけてください。原文に無い数字として何が出るでしょうか。そして、その数字は、間違いなのでしょうか。

```python
# ここに書いてみよう
```

詰まったら、AI にこう聞いてみましょう。「答えは言わずに、ヒントを1つだけください。要約に、原文に無い数字が出てきたとき、それが間違いだと決めつけてよいかを、考えたいです。」

### 問2（自分で書く）

段3の `tasks_table`（宿題の表）から、**担当ごとの宿題の数**を数えてください。担当が `未定` のものが、いくつあるかも分かるようにします。

```python
# ここに書いてみよう
```

詰まったら、AI にこう聞いてみましょう。「答えは言わずに、ヒントを1つだけください。pandas の表から、ある列の値ごとの数を数えるには、どの道具を使うと考えやすいですか。」

### 問3（考える）

次の4つの場面で、外の AI に渡す前に、何をしますか。「そのまま渡す」「伏せて渡す」「渡さない」のどれかに分け、理由を書いてください。

1. 合宿のしおり（宿の名前、日程、持ち物。参加者の名前は無い）の、読みやすさの点検
2. 参加者12人の名前・メールアドレス・アレルギーの表を渡して、「アレルギーのある人に、特別な食事が出せるか、宿への問い合わせの文を作って」と頼む
3. 宿とやりとりしたメール（手付金の振込先の口座番号が書いてある）の要約
4. サークルの部長が書いた、会員の評価のメモ（個人的な感想が入っている）の言い回しの点検

```python
# ここに書いてみよう（考えたことを、コメントや print で書いてもよい）
```

詰まったら、AI にこう聞いてみましょう。「答えは言わずに、ヒントを1つだけください。外の AI に文を渡す前に、確かめることを、順に挙げてください。」

## この回のポイント

- 1つの仕事は、「任せる・一緒にやる・自分でやる」を最初に分け、各段で、LLM の返事を、コードか人が確かめてから次へ進める。要約は数字を、宿題は担当と期限を、表は人数と合計を、案内は宛名と金額を、調べものは引用と数字を、それぞれ元と照らす
- コードの確かめは、形や数字の食い違いに強く、言いすぎや文面の中身には弱い。そこは、別の AI の点検と、人の読み直しで補う。点検役の指摘も、採る・採らないは、人が決める
- 外の AI に渡す前は、決まりを確かめ、名前や連絡先を仮名に置き換える。戻した文も、送る前に、人が読む。メールを送る、振り込むといった、取り消せない操作は、人がする。書いた時点は2026年12月で、サービスや決まりは変わる

## 解答

### 問1の解答

```python
SUMMARY_Q1 = SUMMARY.replace("5 割", "3 割") + "\n・手付金は、総額 117,600 円の 3 割で、35,280 円"
print(check_numbers(SUMMARY_Q1, MAIL))

# 計算し直して、確かめる
print(HEADCOUNT * UNIT_FEE, HEADCOUNT * UNIT_FEE * 3 // 10)
```

出る数字は、`117,600` と `35,280` の2つです。どちらも、メールには書かれていない、**LLM が計算した数**です。間違いとは限りません（`12 × 9,800 = 117,600`、その3割は `35,280` で、合っています）。ただし、メールを写しただけの数字と違い、**原文と照らせません**。計算した数は、LLM に計算させたままにせず、コードで計算し直して、合うかを確かめます。合っていれば、使えます。

### 問2の解答

```python
counts = tasks_table["owner"].value_counts()
print(counts)
print("未定の数：", counts.get("未定", 0))
```

`value_counts` は、列の値ごとの個数を、多い順に数えます。`未定` が2件で、一番多くなります（撮影場所の下見と、宿のメールから足した人数の判断）。次の打ち合わせで、まず担当を決めるべきものです。`counts.get("未定", 0)` は、`未定` が無いときは `0` を返します。

### 問3の解答

1. **そのまま渡す**。参加者の名前も、個人的な情報も無く、人に知られて困る内容ではありません。ただし、宿の名前が非公開の取り決めなら、伏せます（先に、決まりを確かめます）
2. **渡さない（または、伏せて渡す）**。名前、メールアドレス、アレルギー（健康に関わる情報）は、特に気をつけたい情報です。問い合わせの文は、「参加者のうち、1人が卵、1人がそばのアレルギー」のように、**人数と種類だけ**にして、名前とメールアドレスは書きません。それでも、決まりを確かめて、伏せた文にしても出してよいか、窓口に聞きます
3. **伏せて渡す（口座番号は削る）**。口座番号は、要約に必要ないので、渡す前に削ります。宿の名前や担当者の名前は、仮名にします。形が決まっているものは、コードで探せますが、見落とすこともあるので、人が読み直します
4. **渡さない**。会員への評価は、個人的な内容を含み、仮名にしても、文章の流れや役職から、誰のことか分かります。言い回しの点検は、人に頼むか、自分で読み直します（決まりで認められていれば、誰のことでもない、一般化した例文に変えて頼む手もあります）

## 教材16 の終わり

これで、教材16「AI と一緒に仕事をする」は終わりです。LLM に何を任せ、どう頼み、返事をどう確かめ、何を渡さないかを、1つの仕事の流れで通しました。使い方の細かいところ（サービスの機能や設定）は変わっていくので、変わったあとも使えるように、「任せる前に分ける、返事は元と照らす、渡す前に伏せる、最後は人が決める」という順番を、手元に残しておいてください。次に進むなら、ほかの教材から、興味のあるものを選んでください。
