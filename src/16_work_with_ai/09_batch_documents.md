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

# 教材16「AI と一緒に仕事をする」第9回　決まった形の書類やメールを、まとめて作る

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/16_work_with_ai/09_batch_documents.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）。教材1 を読んでいない人は、第1回「この教材での AI の使い方」の「AI に頼むときの基本」をそのまま使ってください。

## この回でできるようになること

- 参加者の表から、案内メールや証明書のような決まった形の文書を、全員分まとめて作る流れが分かる。文面の元（雛形）は LLM に頼み、名前・日付・金額は表からコードで差し込む
- 雛形に穴を作って埋める方法（`format`・`Template`）が分かり、LLM が作った雛形を、使う前にコードで点検できる
- 作った文書を、「全員分あるか」「空欄や穴の残りが無いか」「金額が表と合うか」でコードで確かめられる。送信はせず、下書きまでで止める

## 先に済ませておく回

第3回「頼み方のコツ（目的・材料・形を渡す）」の、目的・材料・形と、雛形を使い回す考え方を使います。第4回「長い文書やメールを要約して、返事の下書きを作る」の、「自分が決めたことだけ書く（決まっていないことは約束しない）」も使います。第7回「LLM の分析を確かめる（数字・グラフ・言いすぎ）」の、数字をコードで照らし合わせる考え方が、この回の確かめの元になっています。ファイルを一時フォルダの中だけに作るやり方は、第8回「たくさんのファイルの整理を LLM に頼む」と同じです。どの回も、読んでいなくても、この回の中で言い直すので進められます。Python は知らなくて構いません。コードは「AI が書きそうなコードの見本」として載せるので、実行ボタンを押して結果を見れば進められます（コードを読めるようになりたい人は、教材1「Python」第1部へ）。

## 先に、この回の見取り図

勉強会やゼミの案内、請求のお願い、参加証明書。「宛名と日付と金額だけが違って、あとは同じ」という書類を、何十通も作る仕事があります。1通ずつ LLM に頼むこともできますが、それには困ったことが2つあります。

- 名前や金額を、LLM が**書き間違える**ことがある。第2回「仕事で LLM に頼めること、頼めないこと」で見たとおり、数字や固有名詞の間違いは、今も残っています
- 参加者の名前、メールアドレス、金額を、**1人ずつ LLM に渡す**ことになる。人数が多いほど手間が増え、個人情報も多く渡すことになる

そこで、この回では、仕事を3つに分けます。

| 役 | やること | 理由 |
| --- | --- | --- |
| LLM | 文面の**雛形**を作る。宛先の種類ごとに、言い回しを変えた雛形を作る | 文章を整えるのは得意 |
| コード | 表から、名前・日付・金額を**雛形の穴に差し込む**。全員分を作る。作ったものを確かめる | 同じ処理を間違えずに繰り返すのは、コードの得意なこと |
| 人 | 雛形を読んで直す。確かめの結果を見る。送るかどうかを決める | 責任を持てるのは人だけ |

「**数字や名前は LLM に書かせず、コードで差し込む**」。これが、この回でいちばん伝えたいことです。LLM が書くのは雛形の1回だけで、全員分の名前と金額は、表のとおりに入ります。

また、この回では、**メールを送ることはしません**。作るのは下書きまでです。送るのは、人が下書きを読んでからです。

## 参加者の表を作る

この回では、「冬の Python 勉強会」の案内を、12人の参加者に出す、という作り話で進めます。人の名前も、メールアドレスも、すべて架空のものです（メールアドレスの `example.com` は、例に使うために取っておかれた名前で、実際の誰かには届きません）。この回に出てくる LLM の返事（雛形）とコードも、これまでの回と同じく**見本**で、実際に LLM を呼び出してはいません。実際の返事は、聞くたびに、また LLM の種類によって変わります。

最初のセルは、**参加者の表と、勉強会の情報を作る**ものです。表を扱うための pandas（教材1「Python」第1部 第11回で習います）を使いますが、中身が分からなくても構いません。実行して、表示された表を見てください。

```python
import pandas as pd
import datetime

# 参加者の表（作り話）。区分ごとに参加費が違う
rows = [
    # id, 名前, メール, 区分, 参加費（円）, 参加する回, 会場, 参加費を払ったか
    ("P01", "青木 さくら", "aoki@example.com", "学生", 1000, "午前の部（10:00〜12:00）", "会議室A", True),
    ("P02", "井上 健太", "inoue@example.com", "学生", 1000, "午前の部（10:00〜12:00）", "会議室A", True),
    ("P03", "上田 美咲", "ueda@example.com", "学生", 1000, "午後の部（13:30〜15:30）", "会議室B", False),
    ("P04", "遠藤 大輔", "endo@example.com", "学生", 1000, "午後の部（13:30〜15:30）", "会議室B", True),
    ("P05", "岡田 結衣", "okada@example.com", "学生", 1000, "午前の部（10:00〜12:00）", "会議室A", False),
    ("P06", "加藤 翔", "kato@example.com", "学生", 1000, "午後の部（13:30〜15:30）", "会議室B", True),
    ("P07", "木村 直子", "kimura@example.com", "教員", 2000, "午前の部（10:00〜12:00）", "会議室A", True),
    ("P08", "工藤 誠", "kudo@example.com", "教員", 2000, "午後の部（13:30〜15:30）", "会議室B", True),
    ("P09", "小林 洋平", "kobayashi@example.com", "教員", 2000, "午前の部（10:00〜12:00）", "会議室A", False),
    ("P10", "斎藤 圭", "saito@example.com", "外部", 3000, "午後の部（13:30〜15:30）", "会議室B", True),
    ("P11", "佐々木 彩", "sasaki@example.com", "外部", 3000, "午前の部（10:00〜12:00）", "会議室A", False),
    ("P12", "島田 悠", "shimada@example.com", "外部", 3000, "午後の部（13:30〜15:30）", "会議室B", True),
]
people = pd.DataFrame(
    rows, columns=["id", "name", "email", "group", "fee", "session", "room", "paid"]
)


def date_text(d):
    """日付を「2026年12月19日(土)」の形の文字にする。曜日も、コードで決める"""
    weekdays = "月火水木金土日"
    return f"{d.year}年{d.month}月{d.day}日({weekdays[d.weekday()]})"


# 勉強会の情報（全員に共通）
EVENT = {
    "event": "冬の Python 勉強会",
    "date": date_text(datetime.date(2026, 12, 19)),
    "deadline": date_text(datetime.date(2026, 12, 16)),
    "organizer": "勉強会事務局",
}
print(EVENT)
people
```

`EVENT` に入っている日付の曜日は、**LLM に書かせず、コードで日付から決めています**。第4回「長い文書やメールを要約して、返事の下書きを作る」で、「日付と曜日の組み合わせを取り違えることがある」と書いたとおり、曜日は間違えやすいところです。日付を1つ決めれば、曜日はコードが間違いなく出します。

### やってみよう

1. `date_text(datetime.date(2026, 12, 25))` を実行して、12月25日が何曜日か見てください
2. `people["group"].value_counts()` を実行して、区分ごとの人数を数えてください（学生6、教員3、外部3 になります）

## 雛形の穴を、コードで埋める

雛形（ひながた）は、**変わる所を穴にした文章**です。たとえば、「{name} 様、勉強会のご案内です。」のようにです。`{name}` の所に、1人ずつ違う名前が入ります。Python では、文字の前に `f` を付ける f 文字列（教材1「Python」第1部 第3回「変数と型」で習います）か、`format` で、穴を埋められます。この回は、**雛形を先に文字として作っておき、あとで埋める**ので、`format` を使います。

```python
sample = "{name} 様、{event}のご案内です。参加費は {fee_text} 円です。"

# 穴の名前（name など）に、値を渡して埋める
print(sample.format(name="青木 さくら", event="冬の Python 勉強会", fee_text="1,000"))
print(sample.format(name="木村 直子", event="冬の Python 勉強会", fee_text="2,000"))
```

同じ雛形から、人ごとに違う文ができました。穴が1つでも埋まらないと、`format` は**エラーで止まります**。止まってくれるのは、むしろ良いことです。穴が空いたまま、気づかずに送ってしまう、という事故が防げます。

```python tags=["raises-exception"]
# 穴（fee_text）に渡す値を、わざと1つ忘れる
print(sample.format(name="青木 さくら", event="冬の Python 勉強会"))
```

`KeyError: 'fee_text'` は、「`fee_text` という穴に入れる値が無い」という意味です。

もう1つ、`string.Template` という道具もあります。穴を `{name}` ではなく `$name` と書きます。文章の中に `{` や `}` がたくさん出てくるとき（たとえば、プログラムの例を載せる文書）は、こちらが扱いやすいことがあります。

```python
from string import Template

t = Template("$name 様、参加費は $fee_text 円です。")
print(t.substitute(name="青木 さくら", fee_text="1,000"))
```

`substitute` も、値が足りなければ `KeyError` で止まります。似た名前の `safe_substitute` は、エラーを出さず、**足りない穴を `$fee_text` のまま文に残して**進みます。止まらないぶん、**穴が残ったことに気づきにくい**ので、この回では、止まってくれる `format` と `substitute` を使います。

### やってみよう

1. `sample.format(...)` の `fee_text="1,000"` を `fee_text="5,000"` に変えて、実行してください
2. `Template` の中の `$fee_text` を `$fee` に書き換えて実行すると、どうなるでしょうか。エラーの名前を見てください

## LLM に、雛形を作ってもらう

では、雛形の文面を LLM に頼みます。第3回「頼み方のコツ（目的・材料・形を渡す）」の、目的・材料・形に加えて、**穴の名前と意味**を材料として渡します。そして、いちばん大事な一文を「守ってほしいこと」に入れます。

```text
【役割】勉強会の事務局の担当者
【目的】勉強会の参加者12人に、開催の案内メールを出します。宛名や金額が人ごとに違うので、
        メールの雛形を作ってほしいです。
【材料】穴の名前と、入る内容（この名前だけを使ってください）
・{name}：宛名（例：青木 さくら）
・{event}：勉強会の名前
・{date}：開催日（曜日つき）
・{session}：参加する回の名前と時間
・{room}：会場
・{fee_text}：参加費（円の前の数字だけ。例：1,000）
・{deadline}：返事の締め切り日
・{organizer}：差出人の名前
・参加費は、当日、会場の受付で払う（全員同じなので、穴にしない）
【形】社内のメールのような、丁寧でやわらかい口調。件名を1行目に「件名：」から書く。本文は200字くらい
【守ってほしいこと】
・穴は {name} のように波かっこで書く。上に挙げた名前以外の穴は作らない
・名前・日付・時間・場所・金額は、文に直接書かず、必ず穴にする（数字は1つも書かない）
・材料にないことは書かない。決まっていないこと（席の確保、キャンセルの扱いなど）は約束しない
```

「数字は1つも書かない」が、雛形を頼むときの肝です。LLM が、たとえば「参加費は 1,500 円」と**勝手に数字を書いてしまう**と、全員に同じ金額が入ってしまいます。数字は、全部穴にしてもらいます。

次のセルは、LLM が返してきた**雛形の見本**です。

```python
# 【LLM が返した雛形の見本】学生向け
TEMPLATE_STUDENT = """件名：【{event}】{date}のご案内（{name} さん）

{name} さん

こんにちは。{organizer}です。
{event}を、{date}に開きます。
{name} さんは「{session}」に参加の予定です。会場は {room} です。
参加費は {fee_text} 円です。当日、受付でお支払いください。
都合が悪くなった方は、{deadline}までにこのメールへ返信してください。

当日、お会いできるのを楽しみにしています。
{organizer}"""

print(TEMPLATE_STUDENT)
```

LLM が作った雛形は、**使う前に、人が読みます**。そして、コードでも点検できます。次のセルは、雛形を点検するコードの見本です。

- 雛形の中の穴の名前を取り出して、**渡した名前の中にあるか**を調べる（`{fee_amount}` のように、LLM が名前を作ってしまうことがあります）
- 「1,000 円」のような**金額、「12月19日」のような日付が、文に直接書かれていないか**を調べる。コードの中の `re` は、正規表現（「数字の並びのあとに『円』」のような文字の形を、記号で書いたもの）を使うための道具です

```python
# 【AI が書きそうなコードの見本】雛形を点検する
import re
import string

ALLOWED = ["name", "event", "date", "session", "room", "fee_text", "deadline", "organizer"]


def check_template(text, allowed=ALLOWED):
    """雛形の問題を、文字の一覧で返す（問題が無ければ空）"""
    problems = []
    # 穴の名前を取り出す
    fields = {f for _, f, _, _ in string.Formatter().parse(text) if f}
    unknown = fields - set(allowed)
    if unknown:
        problems.append(f"決めていない穴の名前：{sorted(unknown)}")
    # 金額や日付が、文に直接書かれていないか
    for money in re.findall(r"[\d,]+\s*円", text):
        problems.append(f"金額が直接書かれている：{money}")
    for day in re.findall(r"\d+月\d+日", text):
        problems.append(f"日付が直接書かれている：{day}")
    return problems


print("学生向け：", check_template(TEMPLATE_STUDENT) or "問題なし")

# 悪い例（練習のために、問題をわざと3つ入れて作った見本）：勝手な穴の名前、直接書いた日付と金額
bad = "{name} 様\n{event}は12月19日です。参加費は 1,500 円です。お支払いは {pay_method} で。"
for problem in check_template(bad):
    print("  ・", problem)
```

見本の雛形は問題なし、悪い例では3つの問題が見つかりました。ただし、この点検でも**見つけられない問題**があります。たとえば、「席を必ず確保します」のような、決めていない約束です。これは、人が読んで見つけます。

### やってみよう

`bad` の文を `"{name} 様\n参加費は {fee_text} 円です。"` に変えて、もう一度 `check_template(bad)` を実行してください。何も問題が出なくなります

## 全員分を作る

雛形ができたら、表の1行ずつに、穴を埋めて、全員分の下書きを作ります。次のセルは、AI が書きそうなコードの見本です。**ファイルを書き換えたり、どこかへ送ったりはしません**。表を読んで、下書きの表を作るだけです。

やっていることは、3つです。

- 表の1行（1人分）を、穴の名前と値の組にする。ここで、`fee`（数）を `1,000` のような文字にする（`{fee:,}` が、3けたごとのコンマを付ける書き方です）
- 雛形の穴に、`format` で値を入れる
- 1行目の「件名：」の行を、件名と本文に分ける

```python
# 【AI が書きそうなコードの見本】全員分の下書きを作る（送らない）
def make_drafts(targets, templates, event):
    """targets の1行ごとに、区分に合った雛形を埋めて、下書きの表にする"""
    drafts = []
    for p in targets.to_dict("records"):
        values = {**event, **p, "fee_text": f"{p['fee']:,}"}
        text = templates[p["group"]].format(**values)
        subject, body = text.split("\n", 1)
        drafts.append({
            "id": p["id"],
            "email": p["email"],
            "subject": subject.removeprefix("件名："),
            "body": body.strip(),
        })
    return pd.DataFrame(drafts)


# まず、全員に学生向けの雛形を使って作ってみる
templates = {"学生": TEMPLATE_STUDENT, "教員": TEMPLATE_STUDENT, "外部": TEMPLATE_STUDENT}
drafts = make_drafts(people, templates, EVENT)
print("下書きの数：", len(drafts))
print(drafts.loc[2, "subject"])
print(drafts.loc[2, "body"])
```

3番目の人（上田さん）の下書きを表示しました。名前、回、会場、金額が、**表のとおりに**入っています。

ただし、全員に同じ「さん」の雛形を使ったので、教員の木村さんにも、学生と同じ「木村 直子 さん」の宛名と口調で出てしまいます。これは、次の「宛先ごとに言い回しを変える」で直します。その前に、**作ったものを確かめる**やり方を見ます。

### やってみよう

`print(drafts.loc[6, "body"])` を実行して、教員の木村さん（7番目の人）の下書きを読んでください。宛名も口調も、学生と同じになっています

## 作ったものを確かめる

見本の下書きを1通読んで、「よさそうだ」と思っても、**12通全部が正しい**とは限りません。人数が増えるほど、目では確かめきれません。そこで、第7回「LLM の分析を確かめる（数字・グラフ・言いすぎ）」と同じように、**確かめを、コードにします**。

確かめることは、5つです。

1. **全員分あるか**：下書きの数が、宛先の人数と同じか。誰か抜けていないか、同じ人が2通ないか
2. **穴や空欄が残っていないか**：`{` や `}` が残っていないか。`nan`（空欄が文字になったもの）や `None` が入っていないか
3. **宛先が合っているか**：本文の宛名が、その人の名前か。メールアドレスが、表と同じか
4. **金額が表と合うか**：本文に出てくる「〇〇 円」が、その人の表の金額と同じか
5. **元の表に、空欄が無いか**：穴に入れる元のデータが空だと、「空欄の文書」ができます。作る前に、表を点検します

```python
# 【AI が書きそうなコードの見本】下書きを確かめる
def check_table(table):
    """元の表に、空欄や、おかしなメールアドレスが無いか"""
    problems = []
    for col, n in table.isna().sum().items():
        if n > 0:
            problems.append(f"表の「{col}」に空欄が {n} 個ある")
    for p in table.itertuples():
        if "@" not in str(p.email):
            problems.append(f"{p.id}：メールアドレスがおかしい（{p.email}）")
    return problems


def check_drafts(drafts, targets):
    """下書きが、宛先の表と合っているか。問題の一覧を返す（無ければ空）"""
    problems = []
    # 1. 全員分あるか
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
        # 2. 穴や空欄が残っていないか
        if re.search(r"[{}]", text):
            problems.append(f"{d.id}：穴（波かっこ）が残っている")
        if re.search(r"nan|NaN|None", text):
            problems.append(f"{d.id}：空欄を表す文字（nan・None）が入っている")
        # 3. 宛先が合っているか
        if row["name"] not in d.body:
            problems.append(f"{d.id}：本文に、宛名（{row['name']}）が無い")
        if d.email != row["email"]:
            problems.append(f"{d.id}：メールアドレスが表と違う")
        # 4. 金額が表と合うか（本文の「〇〇 円」をすべて取り出して比べる）
        amounts = {int(a.replace(",", "")) for a in re.findall(r"([\d,]+)\s*円", d.body)}
        if amounts != {row["fee"]}:
            problems.append(f"{d.id}：金額が表と違う（本文 {sorted(amounts)}、表 {row['fee']}）")
    return problems


print("表の点検：", check_table(people) or "問題なし")
print("下書きの点検：", check_drafts(drafts, people) or "問題なし")
```

「問題なし」と出ました。でも、**確かめのコードが、本当に間違いを見つけられるか**は、別の問題です。いつも「問題なし」と言うコードは、役に立ちません。**わざと間違いを入れて**、見つけられるか試します。

```python
# わざと壊した下書きで、確かめのコードを試す
broken = drafts.copy()
broken.loc[0, "body"] = broken.loc[0, "body"].replace("1,000 円", "1,500 円")  # 金額を変える
broken.loc[1, "body"] = broken.loc[1, "body"].replace("井上 健太", "{name}")  # 穴を残す
broken = broken.drop(index=5)  # 1人分を抜く

for problem in check_drafts(broken, people):
    print("・", problem)

# 表の側も、わざと壊す（会場を空欄にする）
broken_table = people.copy()
broken_table.loc[3, "room"] = None
print()
print("表の点検：", check_table(broken_table))
```

壊した所が、すべて見つかりました（P02 は、宛名を穴に戻したので、「穴が残っている」と「宛名が無い」の2つで出ます）。**確かめるコードは、わざと間違いを入れて試してから**使います。

この確かめは、頼まれたとおりの**形**になっているかを見るものです。「文面が失礼でないか」「約束しすぎていないか」は、コードでは分かりません。そこは、人が読みます（このあと、もう一度出てきます）。

### やってみよう

1. `broken.loc[2, "email"] = "ueda@example.org"` を、壊す所に足してから実行して、「メールアドレスが表と違う」と出るか見てください
2. `people` の氏名を1つ変える（たとえば `people.loc[0, "name"] = "青木 桜"`）と、下書きの点検は何を言うでしょうか。試したら、`people.loc[0, "name"] = "青木 さくら"` で元に戻してください

## 宛先ごとに、言い回しを変える

学生には「〜さん」で少しくだけた口調、教員には「〜先生」で丁寧に、外部の方には、さらに丁寧に。宛先ごとに言い回しを変えたいときは、やり方が3つあります。

| やり方 | よいところ | 困るところ |
| --- | --- | --- |
| 1. 宛先の種類ごとに、雛形を分ける | 全部の雛形を、先に読める。数字はコードが入れる | 種類が増えると、雛形も増える |
| 2. 1人ずつ、LLM に文面を書かせる | 一人ひとりに合わせられる | 名前・金額の書き間違いが起きる。個人情報を渡す。人数分の時間がかかる。**送る前に全部を読む**ことになる |
| 3. 雛形は1つで、書き出しと結びだけを、種類ごとに差し替える | 雛形が少なくて済む | 差し替える部分以外は、全員同じ文面 |

この回は、**1のやり方**にします。人数が多くても、**LLM に頼むのは、種類の数（ここでは3つ）だけ**です。種類ごとの頼みごとは、先ほどの頼みごとに、次の1行を足せば済みます。

```text
【形】（学生向け）のところを、教員向け、外部の方向けに変えて、3つの雛形を作ってください。
・学生向け：宛名は「{name} さん」。やわらかい口調
・教員向け：宛名は「{name} 先生」。丁寧な口調。ただし、かたくなりすぎない
・外部の方向け：宛名は「{name} 様」。初めての方にも通じるよう、場所や持ち物の説明を足す（ただし、材料にあることだけ）
```

次のセルは、LLM が返した、教員向けと外部の方向けの**雛形の見本**です。学生向けは、先ほどのものを使います。

```python
# 【LLM が返した雛形の見本】教員向けと外部の方向け
TEMPLATE_TEACHER = """件名：【{event}】{date}のご案内

{name} 先生

いつもお世話になっております。{organizer}です。
{event}を、{date}に開催いたします。
{name} 先生には、「{session}」にご参加いただく予定です。会場は {room} です。
参加費は {fee_text} 円です。当日、受付にてお支払いくださいますようお願いいたします。
ご都合が合わなくなった場合は、{deadline}までにご連絡ください。

どうぞよろしくお願いいたします。
{organizer}"""

TEMPLATE_GUEST = """件名：【{event}】ご参加のご案内（{date}）

{name} 様

このたびは、{event}にお申し込みいただき、ありがとうございます。{organizer}です。
開催日は {date}、「{session}」にご参加いただく予定です。
会場は {room} です。会場では、受付でお名前をお伝えください。
参加費は {fee_text} 円です。当日、受付にてお支払いください。
ご都合が合わなくなった場合は、{deadline}までにこのメールへご返信ください。

当日お目にかかれますことを、楽しみにしております。
{organizer}"""

TEMPLATES = {"学生": TEMPLATE_STUDENT, "教員": TEMPLATE_TEACHER, "外部": TEMPLATE_GUEST}

# まず、雛形そのものを点検する
for group, text in TEMPLATES.items():
    print(group, "：", check_template(text) or "問題なし")
```

雛形を、全員分に使います。そして、下書きを確かめます。

```python
drafts = make_drafts(people, TEMPLATES, EVENT)
print("下書きの数：", len(drafts))
print("下書きの点検：", check_drafts(drafts, people) or "問題なし")

# 外部の人の下書きを1通、読んでみる
guest = people[people["group"] == "外部"].index[0]
print()
print(drafts.loc[guest, "subject"])
print(drafts.loc[guest, "body"])
```

外部の方への下書きは、「様」で、丁寧な書き方になりました（教員向けは「先生」です。`drafts.loc[6, "body"]` で読めます）。

ここで、**人が読む**番です。コードの確かめは「形」を見ました。人が見るのは、たとえば次の点です。

- 決めていない約束が、書かれていないか（「席は必ず確保します」「領収書を発行します」など。見本では、外部向けの「受付でお名前をお伝えください」も、**勉強会の運営として本当にそうするのか**を、事務局が確かめる必要があります）
- 口調が、宛先に合っているか。失礼な言い方が無いか
- 種類ごとに、**1通ずつは必ず読む**。全部が同じ雛形から作られているので、1通が正しければ、同じ種類の残りも、穴の中身以外は同じ文面です

LLM が1人ずつ書く場合は、全部を読まないと、どこかに間違いが混ざっているかが分かりません。雛形の方式は、**読む量が、雛形の数で済む**のも、良いところです。

### やってみよう

`TEMPLATE_TEACHER` の「参加費は {fee_text} 円です。」を、`"参加費は {fee_text} 円です（領収書は、当日お渡しします）。"` に変えて、もう一度 `make_drafts` と `check_drafts` を実行してください。コードの点検は「問題なし」でも、**この一文は、事務局が決めていない約束**かもしれません。コードの確かめと、人が読むことの、役割の違いを感じてください

## 実例：参加費をまだ払っていない人にだけ、お願いを出す

ここまでは、全員に同じ種類の案内を出しました。次は、**条件で相手を絞る**例です。最初の案内には「当日、受付でお支払いください」と書きましたが、そのあと、当日を待たずに払った人もいました。その人には、表の `paid` の列に `True` と書き込んである、という設定です。この列が `False` の人（まだ払っていない人）にだけ、お願いのメールを出します。

絞り込みは、表のコードで行います。**LLM に「払っていない人を探して」と頼むと、名前や人数を間違えることがあります**。表のとおりに絞るのは、コードの仕事です。

```python
# まだ払っていない人だけに絞る
unpaid = people[~people["paid"]]
print("まだの人：", len(unpaid), "人／全員：", len(people), "人")
print(unpaid[["id", "name", "group", "fee"]].to_string(index=False))
```

雛形は、LLM に頼みます。第4回「長い文書やメールを要約して、返事の下書きを作る」の「催促」と同じで、**責める言い方にしない**、そして**決まっていないこと（遅れた場合の扱いなど）は書かない**、と頼みます。区分ごとに分けず、**1つの雛形を全員に使う**よう頼んだとします。次のセルが、返ってきた見本です。**この見本には、わざと1か所、直すべき所を残してあります**（あとで見ます）。

```python
# 【LLM が返した雛形の見本】参加費のお願い（全区分で共通）
TEMPLATE_REMINDER = """件名：【{event}】参加費のお支払いのお願い

{name} さん（様）

{organizer}です。{event}（{date}）に、お申し込みいただきありがとうございます。
参加費 {fee_text} 円のお支払いが、まだ確認できていません。
当日、{room}の受付でお支払いいただけると助かります。
すでにお支払い済みでしたら、行き違いですので、このメールは気にしないでください。

どうぞよろしくお願いします。
{organizer}"""

print("雛形の点検：", check_template(TEMPLATE_REMINDER) or "問題なし")

reminder_templates = {"学生": TEMPLATE_REMINDER, "教員": TEMPLATE_REMINDER, "外部": TEMPLATE_REMINDER}
reminders = make_drafts(unpaid, reminder_templates, EVENT)

# 確かめの相手は「全員」ではなく、「払っていない人」
print("下書きの数：", len(reminders))
print("下書きの点検：", check_drafts(reminders, unpaid) or "問題なし")
print()
print(reminders.loc[0, "body"])
```

確かめの相手（`targets`）を、全員ではなく、`unpaid`（絞った表）にしている所に注目してください。**作る相手と、確かめる相手を、同じ表にしておく**ことで、「払っていない人に漏れ」「払った人に誤って送る」が起きていないかを、確かめられます。ただし、分かるのは、下書きが `unpaid` の表と合っているかだけです。**絞り込みそのものが間違っていると、この点検では見つかりません**。上で表示した4人が、元の表の `paid` が `False` の人と同じかは、自分の目で見比べます。

もう1つ、わざと残した所があります。宛名の「{name} さん（様）」です。下書きでは「上田 美咲 さん（様）」となり、このままでは送れません。1つの雛形を学生にも教員にも外部の方にも使おうとしたため、LLM が呼び方を決めきれず、両方を書いた形です。コードの点検は「問題なし」でしたが、これは**人が読んで見つける**所です。直し方は、雛形を区分ごとに分けるか、「さん（様）」を消して、呼び方（さん・先生・様）を表から入れる穴にするかで、どちらにするかは人が決めます。

ここでも、**送信はしません**。`reminders` は、送るための材料に過ぎません。

### やってみよう

`unpaid` の代わりに、`unpaid[unpaid["group"] == "外部"]` を使って、まだ払っていない外部の人だけのお願いの下書きを作り直してください（1通になります）。作る相手と確かめる相手の両方を、同じ表にします

## 書類のファイルにして、一時フォルダに書き出す

下書きを、1通ずつのファイルにして出したいことがあります。たとえば、**参加証明書**を、1人1枚のファイルにするような場面です。ここでは、文字だけのファイル（`.txt`）で作ります。ファイルは、第8回「たくさんのファイルの整理を LLM に頼む」と同じように、**一時フォルダの中だけ**に作ります。

証明書の雛形も、LLM に頼みます。見本を載せます。**証明書の番号と発行日は、LLM に書かせず、コードで作ります**。

```python
import tempfile
from pathlib import Path

# 使い捨ての作業用フォルダ（この回のファイルは、すべてこの中にだけ置く）
WORK = Path(tempfile.mkdtemp(prefix="ai_docs_"))
CERT_DIR = WORK / "証明書"
CERT_DIR.mkdir()

# 【LLM が返した雛形の見本】参加証明書
TEMPLATE_CERT = """参加証明書

証明書番号：{cert_no}

{name} 様

あなたが、{event}（{date}、{session}）に参加したことを、証明します。

発行日：{issued}
{organizer}
"""

issued = date_text(datetime.date(2026, 12, 19))  # 発行日も、コードで決める
for i, p in enumerate(people.to_dict("records"), start=1):
    text = TEMPLATE_CERT.format(**{**EVENT, **p, "cert_no": f"C-2026-{i:03}", "issued": issued})
    (CERT_DIR / f"{p['id']}_証明書.txt").write_text(text, encoding="utf-8")

files = sorted(CERT_DIR.iterdir())
print("証明書の数：", len(files))
print(files[0].name)
print(files[0].read_text(encoding="utf-8"))
```

作ったあとは、必ず確かめます。ファイルの数、ファイルの中の名前、穴や空欄の残り、証明書番号が重ならないこと、の4つです。

```python
# 証明書を確かめる
problems = []
if len(files) != len(people):
    problems.append("ファイルの数が、人数と違う")

cert_numbers = []
for p in people.to_dict("records"):
    f = CERT_DIR / f"{p['id']}_証明書.txt"
    if not f.exists():
        problems.append(f"{p['id']}：ファイルが無い")
        continue
    text = f.read_text(encoding="utf-8")
    if p["name"] not in text:
        problems.append(f"{p['id']}：宛名が違う")
    if re.search(r"[{}]|nan|None", text):
        problems.append(f"{p['id']}：穴や空欄が残っている")
    cert_numbers += re.findall(r"C-2026-\d+", text)

if len(set(cert_numbers)) != len(cert_numbers):
    problems.append("証明書番号が重なっている")

print("証明書の点検：", problems or "問題なし")
```

### やってみよう

`print(files[6].read_text(encoding="utf-8"))` を実行して、7番目の人の証明書を読んでください。証明書番号が `C-2026-007` になっているか見ます

なお、この見本は、表の12人全員に証明書を作りました。表には「当日、本当に参加したか」の列がありません。実際に出すのは、当日の出欠を確かめて、参加した人だけに絞ってからです。絞り方は、「実例」の `unpaid` と同じです。

Word のファイル（`.docx`）にして出したいときは、`python-docx` という道具が使えます。Colab に入っていないときは、`!pip install python-docx` で入れます。ここでは実行せず、書き方の形だけを載せます。雛形で作った文を、段落として書き足すだけです。

```text
from docx import Document

doc = Document()
for line in text.splitlines():      # 雛形で作った文を、1行ずつ段落にする
    doc.add_paragraph(line)
doc.save(CERT_DIR / "P01_証明書.docx")
```

どの形式でも、**雛形から作って、コードで確かめて、人が読む**流れは同じです。作ったファイルは一時フォルダの中にあるので、Colab の実行環境（ランタイム）が終われば消えます。実際に使うときは、保存場所と、**誰にどのファイルを送るか**を、人が決めます。

## 下書きを、一覧の表にして残す

最後に、下書きの全体を、1つの表（CSV）にして一時フォルダに書き出します。表計算ソフトで開いて、1通ずつ見たり、メールソフトの差し込み機能に使ったりできます。

```python
# 下書きの一覧を、CSV にする（Excel で文字化けしないよう、utf-8-sig にする）
out = WORK / "下書き一覧.csv"
drafts.to_csv(out, index=False, encoding="utf-8-sig")

back = pd.read_csv(out)
print("書き出した行数：", len(back), "／ 列：", list(back.columns))
print("書き出した表も、元の表と同じ点検に通るか：", check_drafts(back, people) or "問題なし")
```

書き出した後の表も、**もう一度、確かめます**。書き出しや読み込みの途中で、行が欠けたり、文字が崩れたりすることがあるからです。

## 例題

### 問1（コードを少し変える）

作った下書き `drafts` について、**本文に出てくる金額の合計**を計算して、表の参加費の合計（`people["fee"].sum()`）と同じか確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「初心者です。pandas の表の1列の文字から、正規表現で『〇〇 円』の数字を取り出して、合計する方法を、ヒントだけ教えてください。全部のコードは書かないでください。」

### 問2（自分で作って、確かめる）

`people` の中の、**教員だけ**に、下書きを作ってください（`make_drafts` と `TEMPLATES` を使う）。そして、`check_drafts` で、確かめてください。確かめの相手は、教員だけの表にします。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「初心者です。pandas の表から、ある列の値が『教員』の行だけを取り出す方法を、ヒントだけ教えてください。答えのコードの全部は書かないでください。」

### 問3（LLM が返した雛形を、点検する）

LLM が、次の雛形を返しました（練習のために、直すべき所をわざと詰め込んで作った見本です）。使ってよいでしょうか。**直すところを、3つ以上**書いてください。穴に使ってよい名前は、`name`、`event`、`date`、`session`、`room`、`fee_text`、`deadline`、`organizer` です。

```text
件名：【{event}】ご案内

{nama} 様

12月19日に開く {event} に、ご参加ください。
参加費は 1,000 円です。会場は {room} です。
席は必ず確保しますので、ご安心ください。

{organizer}
```

```python
# ここに書いてみよう（直すところを、コメントで）
```

詰まったら AI にこう聞いてみよう：「初心者です。メールの雛形を点検するとき、見る点の種類だけ教えてください。次の問題の答えは言わないでください。」

## この回のポイント

- 決まった形の書類は、「LLM が雛形を作る → コードが表から名前・日付・金額を差し込む → コードで確かめる → 人が読んで、送るかを決める」の分担で作る。**数字や名前は LLM に書かせず、コードで差し込む**ほうが、間違いが起きにくい。送信はせず、下書きまでで止める
- LLM が作った雛形は、使う前に点検する。決めていない穴の名前、文に直接書かれた金額や日付は、コードで見つかる。決めていない約束や口調は、人が読んで見つける。宛先ごとの言い回しは、種類ごとに雛形を作る（頼むのは種類の数だけ）
- 作ったものの確かめは、「全員分あるか」「穴や空欄が残っていないか」「宛先と金額が表と合うか」をコードにする。確かめのコードは、わざと間違いを入れて、見つけられるか試してから使う。絞り込んだときは、作る相手と確かめる相手を同じ表にする

## 解答

### 問1の解答

```python
total_in_drafts = 0
for body in drafts["body"]:
    # 1通の本文に出てくる金額は、どれも同じなので、先頭の1つだけ数える
    first = re.findall(r"([\d,]+)\s*円", body)[0]
    total_in_drafts += int(first.replace(",", ""))

print("下書きの金額の合計：", total_in_drafts)
print("表の参加費の合計：", people["fee"].sum())
print("同じか：", total_in_drafts == people["fee"].sum())
```

本文から取り出した金額の合計と、表の合計が合っています。1通ずつの確かめ（`check_drafts`）に加えて、**全体の合計**でも照らし合わせると、見落としが減ります。

### 問2の解答

```python
teachers = people[people["group"] == "教員"]
teacher_drafts = make_drafts(teachers, TEMPLATES, EVENT)

print("下書きの数：", len(teacher_drafts), "／ 教員の人数：", len(teachers))
print("点検：", check_drafts(teacher_drafts, teachers) or "問題なし")
print(teacher_drafts.loc[0, "body"])
```

作る相手（`teachers`）と、確かめる相手を、同じ表にします。3通できて、教員向けの雛形が使われ、金額は 2,000 円になっています。

### 問3の解答

直すところの例です（3つ以上）。

- **穴の名前が違う**：`{nama}` は、`{name}` の書き間違い。そのまま `format` に渡すと `KeyError` で止まります。`check_template` でも「決めていない穴の名前」として見つかります
- **日付が直接書かれている**：`12月19日` が文に入っている。開催日が変わると、全部の雛形を直さないといけません。`{date}` の穴にします（曜日もつきます）
- **金額が直接書かれている**：`1,000 円` は、全員が学生の金額になってしまう。教員は 2,000 円、外部の方は 3,000 円のはず。`{fee_text}` の穴にします
- **決めていない約束がある**：「席は必ず確保します」は、事務局が決めていない約束。材料にも無いので、消します
- **足りない情報**：参加する回（`{session}`）が無く、返事の締め切り（`{deadline}`）も無い。頼んだ材料のうち、入れ忘れているものが無いか、見ます

```python
bad = """件名：【{event}】ご案内

{nama} 様

12月19日に開く {event} に、ご参加ください。
参加費は 1,000 円です。会場は {room} です。
席は必ず確保しますので、ご安心ください。

{organizer}"""
print(check_template(bad))
```

コードの点検で見つかるのは、最初の3つです。4つ目（約束）と5つ目（足りない情報）は、人が読んで見つけます。

次の回：第10回「調べものを頼んで、出どころを確かめる」
