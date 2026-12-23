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

# 教材5「ディープラーニングの基本と AI の使い方」第2部 第2回　LLM で文章を整理する

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part2/02_organize_text.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- LLM（大規模言語モデル。文章を読んで、文章を返す AI）に、要約、箇条書き、表や JSON での取り出し、分類、言い換え、複数の文書のまとめを頼める
- 役割、形の指定、例を見せる、手順を分ける、といったプロンプトの工夫が分かる
- 返事が JSON として読めるか、必要な項目があるか、元の文章に無い数字や固有名が入っていないかを、コードで確かめられる

## 先に済ませておく回

- 教材1 第1部 第2回「分からないときは AI に聞く」
- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第13回「エラーの読み方と直し方」（`try` / `except` を使います）
- 教材5 第2部 第1回「Colab 組み込みの Gemini を使う」（AI を呼ぶ関数 `ask_ai` と、個人情報や回数の注意は、そこで説明しています。この回にも、必要な関数をもう一度書いてあるので、1本で動きます）

この教材5の第2部は、第1部（ニューラルネットワークを自分で作る話）を飛ばしても読めます。この回は、AI が中でどう動いているかには踏み込まず、**使い方**に絞ります。

## 準備

まず、第2部 第1回「Colab 組み込みの Gemini を使う」で見たのと同じ形で、AI を呼ぶ関数 `ask_ai` を作ります。Colab の中では本物の AI を呼び、Colab の外では**見本の返事**を返します。見本の返事は、私（作者）が、こういう返事が返ってきそうだと思って書いた文章で、**本物の AI の返事ではありません**。この回では、確かめる関数がきちんと働くところを見せるために、見本の中に、わざと誤りを入れた返事も混ぜてあります。本物の AI が、いつもそう間違えるわけではありません。

Colab の中では、本物の返事が返ってきます。本物の返事は、実行するたびに少しずつ違い、見本と同じにはなりません。この回の「結果を見る」の文は、見本の返事を前提に書いてあるので、Colab の中では、自分の画面に出たものを見て読み替えてください。

```python
import sys

IN_COLAB = "google.colab" in sys.modules   # Colab の中なら True
print("Colab の中:", IN_COLAB)
```

見本の返事は、次のセルにまとめてあります。長いので、いまは読み飛ばして、後で各節に出てきたときに見てください。キー（`"summary_when"` など）は、どの頼みに対する見本かを表す名前です。

```python
# 見本の返事（作者が書いた文章で、本物の AI の返事ではない）
SAMPLE_REPLIES = {
    "default": "（見本の返事です）AI を呼ばずに、見本の返事を表示しています。",

    # 要約
    "summary_when": "12月16日から1月10日まで、本館2階の学習スペースが午後9時まで使えます。12月28日から1月4日は休館です。",
    "bullets_rules": (
        "- 学生証を入口のカードリーダーにかざす\n"
        "- 飲み物は、ふた付きのものだけ持ち込める\n"
        "- 荷物だけ置いて、長く席を離れてはいけない"
    ),

    # JSON で取り出す（良い例、誤りを含む例、JSON として読めない例）
    "json_good": (
        '{"件名": "図書館の学習スペース利用", "開始日": "12月16日", "終了日": "1月10日", '
        '"閉館時刻": "午後9時", "休館期間": "12月28日から1月4日", "問い合わせ先": "図書館カウンター"}'
    ),
    "json_wrong": (
        "```json\n"
        '{"件名": "図書館の学習スペース利用", "開始日": "12月16日", "終了日": "1月10日", '
        '"閉館時刻": "午後8時", "休館期間": "12月28日から1月4日"}\n'
        "```"
    ),
    "json_broken": (
        "以下が、取り出した結果です。\n"
        '{"件名": "図書館の学習スペース利用", "開始日": "12月16日", "終了日": "1月10日",}'
    ),

    # 会議メモから、決まったことを取り出す
    "memo_good": (
        '[{"内容": "合宿の申し込みを取りまとめる", "担当": "B さん", "期限": "2月10日"},\n'
        ' {"内容": "ゼミ誌の原稿を集める", "担当": "C さん", "期限": "1月20日"},\n'
        ' {"内容": "ゼミ誌の目次を議題にして会議を開く", "担当": "なし", "期限": "12月19日"}]'
    ),
    "memo_wrong": (
        '[{"内容": "合宿の申し込みを取りまとめる", "担当": "B さん", "期限": "2月15日"},\n'
        ' {"内容": "ゼミ誌の原稿を集める", "期限": "1月20日"},\n'
        ' {"内容": "ゼミ誌の目次を議題にして会議を開く", "担当": "なし", "期限": "12月19日"}]'
    ),

    # アンケートの分類（1件ずつ頼む。番号は comments の並びの順）
    "label_0": "授業の進め方",
    "label_1": "課題の量",
    "label_2": "設備",
    "label_3": "質問への対応",
    "label_4": "音声の問題です",           # わざと、候補に無い答え
    "label_5": "授業の進め方",

    # 言い換え
    "plain": (
        "大学は、勉強しやすくするために、試験の期間は、図書館の本館の学習スペースを、"
        "いつもより長く開けます。"
    ),

    # 複数の文書をまとめる
    "merge_good": (
        "- 12月16日〜1月10日：図書館の学習スペースが午後9時まで利用できる（12月28日〜1月4日は休館）\n"
        "- 1月15日：奨学金の説明会（午後3時、第2講義棟201教室、申し込み不要）\n"
        "- 3月25日〜3月28日：春学期の履修登録（学生ポータル、午前9時〜午後5時）"
    ),
    "merge_wrong": (
        "- 12月16日〜1月10日：図書館の学習スペースが午後9時まで利用できる\n"
        "- 1月15日：奨学金の説明会（午後3時、学生ラウンジ、申し込み不要）\n"
        "- 3月25日〜3月30日：春学期の履修登録（学生ポータル）"
    ),

}

def ask_ai(prompt, sample_key="default"):
    # Colab の中なら AI を呼ぶ。外なら見本の返事を返す
    if IN_COLAB:
        try:
            from google.colab import ai
            return ai.generate_text(prompt)
        except Exception as error:
            # 呼べなかったときは、エラーの文を見せて、見本の返事で先に進む
            print("AI を呼べませんでした:", error)
            print("（ここからは見本の返事を使います）")
    return SAMPLE_REPLIES.get(sample_key, SAMPLE_REPLIES["default"])

print(ask_ai("こんにちは、と言ってください。"))
```

第2部 第1回「Colab 組み込みの Gemini を使う」で書いたとおり、プロンプトに書いたことは AI の会社に送られます。この回の題材は、どれも私が作った短い文章で、個人の情報は入っていません。自分の文章（授業の感想、メモ、アンケートなど）を使うときは、名前や学籍番号などを書き換えてから頼んでください。

## 題材の文章

この回では、次の3つの文章を使います。どれも、この回のために作った文章です。

```python
# 大学のお知らせ（作った文章）
notice = """図書館の学習スペース利用についてのお知らせ。12月16日から1月10日まで、本館2階の学習スペースを、試験期間中の延長開館にあわせて、午後9時まで利用できます（通常は午後7時まで）。ただし、12月28日から1月4日までは休館です。利用するときは、学生証を入口のカードリーダーにかざしてください。飲み物は、ふた付きのものだけ持ち込めます。席の予約は不要ですが、荷物だけを置いて長く席を離れることはできません。問い合わせは、図書館カウンター（内線1234）まで。"""

# ゼミの会議のメモ（作った文章）
memo = """12月5日 ゼミ運営会議のメモ。出席は4人（A さん、B さん、C さん、D さん）。
1. 春の合宿の日程：3月9日から11日で決定。会場は、学内のセミナーハウス。申し込みの取りまとめは B さんが、2月10日までに行う。
2. ゼミ誌の原稿：締め切りを1月20日とする。字数は4000字以内。集めるのは C さん。
3. 次回の会議は12月19日。議題はゼミ誌の目次。"""

# 授業アンケートの自由記述（作った文章）
comments = [
    "オンデマンドの授業は、自分のペースで見られて助かった。",
    "課題が多すぎて、週末がつぶれた。",
    "教室のコンセントが足りない。",
    "質問したいときに、先生にメールを送っても、返事が遅い。",
    "動画の音が小さくて、聞き取りにくかった。",
    "先生の説明が丁寧で、例が分かりやすかった。",
]

print(len(notice), "字")
print(len(memo), "字")
print(len(comments), "件")
```

## 要約する：長さと観点を決める

要約は、LLM によく頼まれる仕事のひとつです。ただし「要約して」だけだと、長さも、何を大事にするかも、AI が勝手に決めます。**長さ**と**観点**（何について知りたいのか）を決めて頼みます。

プロンプトを毎回手で書くのは大変なので、材料、長さ、観点を渡すと、プロンプトの文字列を返す関数を作ります。関数は、教材1 第1部 第8回「関数」で習いました。

```python
def build_summary_prompt(text, max_chars, viewpoint):
    # 長さと観点を決めた、要約の頼み方を作る
    return f"""次の文章を、{max_chars}字以内で要約してください。
観点：{viewpoint}
条件：文章に書いていないことは足さないでください。分からないことは「分からない」と書いてください。

文章：{text}"""

prompt = build_summary_prompt(notice, 80, "学生が、いつまで使えるのか")
print(prompt)
```

呼んで、返事の字数が頼んだとおりかを、コードで確かめます。

```python
def check_length(reply, max_chars):
    # 返事の字数が、指定以内かを調べる
    return len(reply) <= max_chars

reply = ask_ai(prompt, sample_key="summary_when")
print(reply)
print("字数:", len(reply), "／ 80字以内:", check_length(reply, 80))
```

Colab の外では、見本の返事が出ます。

### やってみよう

`build_summary_prompt` の観点を、「学生が、気をつけること」に変えて、プロンプトを作り直してみてください。Colab の中なら、返事の内容が変わります。外では見本の返事のままなので、`print(prompt)` で、プロンプトの文面が変わったことだけ確かめてください。

## 箇条書きにする

箇条書きは、読みやすく、コードでも扱いやすい形です。「各行は『- 』で始める」と決めておくと、行を数えたり、分けたりできます。

```python
bullets_prompt = f"""次のお知らせから、学生が守ること（利用のルール）を、箇条書き3つにしてください。
形：各行は「- 」で始め、1つは30字以内。
条件：お知らせに書いていないことは足さないでください。

お知らせ：{notice}"""

bullets_reply = ask_ai(bullets_prompt, sample_key="bullets_rules")
print(bullets_reply)
```

第2部 第1回「Colab 組み込みの Gemini を使う」でも作った、個数と字数を確かめる関数を、もう一度書きます。

```python
def check_bullets(reply, count, max_chars):
    # 「- 」で始まる行を集めて、個数と字数が頼んだとおりか調べる
    bullets = [line for line in reply.splitlines() if line.startswith("- ")]
    return {
        "個数": len(bullets),
        "個数が合っている": len(bullets) == count,
        "長すぎる行": [b for b in bullets if len(b) - 2 > max_chars],
    }

print(check_bullets(bullets_reply, count=3, max_chars=30))
```

`reply.splitlines()` は、文字列を1行ずつに分けたリストを返します。`line.startswith("- ")` は、`line` が「- 」で始まるかを `True` か `False` で返します。`[... for line in ... if ...]` は、条件に合うものだけを集めてリストを作る書き方です（リストの内包表記。教材1 第1部 第7回「繰り返し」で習いました。第2部 第1回「Colab 組み込みの Gemini を使う」でも説明しました）。文字列の扱いは、教材1 第2部 第1回「文字列の処理と正規表現」で詳しく扱います。

## 決まった形で取り出す：JSON

文章から、日付や担当者などを**取り出して**、決まった形にしたいことがあります。そのときは、**JSON**（ジェイソン）という形で返してもらうと、Python で読めて便利です。JSON は、辞書とリストを文字で書いたような形式です（辞書とリストは、教材1 第1部 第4回「リストとタプル」、第5回「辞書と集合」で習いました）。例えば、`{"名前": "A さん", "年齢": 20}` のような文字列です。Python の `json` ライブラリの `json.loads` を使うと、JSON の文字列を、辞書やリストに変えられます。

```python
import json

text = '{"名前": "A さん", "年齢": 20}'
data = json.loads(text)
print(data)
print(type(data))
print(data["名前"])
```

JSON として正しくない文字列を渡すと、`json.JSONDecodeError` というエラーになります。AI の返事は、JSON として正しいとは限らないので、`try` / `except` で受けます（教材1 第1部 第13回「エラーの読み方と直し方」）。

```python
def extract_json(reply):
    # 返事を JSON として読む。読めたら (データ, None)、読めなければ (None, エラーの文) を返す
    text = reply.strip()
    # AI は、返事を ```json ... ``` で囲むことがある。そのときは、中身だけにする
    if text.startswith("```"):
        lines = text.splitlines()[1:]        # 1行目（```json）を外す
        if lines and lines[-1].strip() == "```":
            lines = lines[:-1]               # 最後の行（```）を外す
        text = "\n".join(lines)
    try:
        return json.loads(text), None
    except json.JSONDecodeError as error:
        return None, str(error)
```

`strip()` は、文字列の前後の空白や改行を取り除きます。`[1:]` や `[:-1]` は、リストの一部を取り出すスライスです（教材1 第1部 第4回「リストとタプル」）。`"\n".join(リスト)` は、リストの中の文字列を、改行でつないで1つの文字列にします（`"、".join(...)` なら「、」でつなぎます）。

2つの値を返す書き方は、教材1 第1部 第4回「リストとタプル」のタプルです。`data, error = extract_json(...)` のように、2つの変数で受け取れます。

では、お知らせから、決まった項目を取り出してもらいます。項目の名前（キー）をプロンプトの中で決めておくのが、コツです。

```python
notice_keys = ["件名", "開始日", "終了日", "閉館時刻", "休館期間", "問い合わせ先"]

json_prompt = f"""次のお知らせから、次の項目を取り出して、JSON だけを返してください。前置きや説明は書かないでください。
項目：{", ".join(notice_keys)}
条件：すべて文字列にする。お知らせに書いていない項目は、「不明」とする。お知らせに書いていないことは足さない。

お知らせ：{notice}"""

reply = ask_ai(json_prompt, sample_key="json_good")
print(reply)

data, error = extract_json(reply)
print(data)
print(error)
```

見本の返事（`json_good`）は、きちんと読めました。次に、見本の中に用意した、**誤りを含む返事**（`json_wrong`）と、**JSON として読めない返事**（`json_broken`）を試します。実際の AI でも、こういうことは起こります。

```python
for key in ["json_wrong", "json_broken"]:
    data, error = extract_json(SAMPLE_REPLIES[key])
    print(key, "→", data, "／ エラー:", error)
```

`json_wrong` は、```` ``` ```` で囲まれていても読めました（`extract_json` が外したからです）。ただし、読めることと、**正しいこと**は別です。`json_broken` は、前置きの文と、最後の余計なカンマのせいで、読めません。

### 必要な項目があるか、元に無い数字や固有名が無いか

JSON として読めたら、次の3つを確かめます。

1. **必要な項目がそろっているか**：頼んだキーが、全部あるか
2. **元の文章に無い数字が入っていないか**：日付、時刻、人数などは、特に間違えやすい
3. **元の文章に無い固有名が入っていないか**：人名、場所の名前、組織の名前など

数字は、`re.findall(r"\d+", 文字列)` で取り出せます（`re` は、文字の並びの形（正規表現）で調べるライブラリで、第2部 第1回「Colab 組み込みの Gemini を使う」でも使いました。教材1 第2部 第1回「文字列の処理と正規表現」で詳しく扱います）。固有名は、きちんと見つけるのは難しいので、ここでは**目安**として、「カタカナの並び」「英字」「〜館・〜棟・〜室・〜課・〜センターで終わる語」を拾います。見つけすぎたり、見逃したりするので、見つかったものは「確かめてください」の印にして、人が読んで判断します。

```python
import re

def numbers_not_in_source(reply, source):
    # 返事に出てくる数字のうち、元の文章に無いものを返す
    source_numbers = re.findall(r"\d+", source)
    return [n for n in re.findall(r"\d+", reply) if n not in source_numbers]

# 固有名らしいもの（カタカナ、英字、〜館・〜棟・〜室などで終わる語）の形
NAME_PATTERN = r"[ァ-ヴー]{2,}|[A-Za-z][A-Za-z0-9]*|[一-龥々]{1,6}(?:棟|館|室|課|学部|学科|センター)"

def names_not_in_source(reply, source):
    # 返事に出てくる固有名らしいもののうち、元の文章に無いものを返す
    source_names = re.findall(NAME_PATTERN, source)
    return [n for n in re.findall(NAME_PATTERN, reply) if n not in source_names]

print(numbers_not_in_source("開始は12月16日、終了は2月10日", notice))
print(names_not_in_source("学生ラウンジの利用は、カードリーダーで", notice))
```

1つ目は、元に無い日付「2月10日」を入れたのに、何も見つかりませんでした。「2」は元の「本館2階」に、「10」は「1月10日」に、それぞれ別の場所で出てくるからです。**数字の並び（`\d+`）を1つずつ調べているので、元に無い日付でも、それぞれの数字が元のどこかにあれば、見逃します**。これも、確かめる道具の限界です。目安として使います。2つ目は、元に無い「ラウンジ」が見つかりました（「カードリーダー」は元にあるので、出ません）。

では、取り出した JSON を調べる関数を作ります。JSON の中の**値だけ**を文字列にまとめて、元の文章と照らし合わせます（キーの名前は、こちらが決めたものなので、調べません）。`isinstance(data, list)` は、`data` がリストかを調べます。

```python
def values_text(data):
    # JSON のデータ（辞書、または辞書のリスト）から、値だけを集めて1つの文字列にする
    items = data if isinstance(data, list) else [data]
    parts = []
    for item in items:
        for value in item.values():
            parts.append(str(value))
    return "\n".join(parts)

def check_extraction(reply, source, required_keys):
    # 返事を JSON として読み、項目・数字・固有名を確かめて、問題の一覧を返す
    data, error = extract_json(reply)
    if data is None:
        return [f"JSON として読めません（{error}）"]

    problems = []
    items = data if isinstance(data, list) else [data]
    for number, item in enumerate(items, start=1):
        missing = [key for key in required_keys if key not in item]
        if missing:
            problems.append(f"{number}件目に、足りない項目があります：{missing}")

    values = values_text(data)
    extra_numbers = numbers_not_in_source(values, source)
    if extra_numbers:
        problems.append(f"元に無い数字があります：{extra_numbers}")
    extra_names = names_not_in_source(values, source)
    if extra_names:
        problems.append(f"元に無い固有名らしいものがあります：{extra_names}")
    return problems

for key in ["json_good", "json_wrong", "json_broken"]:
    print(key, "→", check_extraction(SAMPLE_REPLIES[key], notice, notice_keys))
```

`json_good` は、問題の一覧が空（`[]`）です。`json_wrong` は、「問い合わせ先」が足りないことと、「午後8時」の「8」が元に無いことが、見つかりました。`json_broken` は、JSON として読めないことが、見つかりました。ここでも、問題が見つからなくても、**中身が正しいことの保証にはなりません**。

### やってみよう

`SAMPLE_REPLIES["json_good"]` の「午後9時」を、「午後7時」に変えた文字列を作って、`check_extraction` に渡してみてください。問題は見つかるでしょうか。見つからなければ、それはなぜでしょうか（お知らせの中の「午後7時」は、何の時刻でしょうか）。

## 実例：会議のメモから、決まったことを取り出す

ここまでの道具を使って、会議のメモから、決まったこと（内容、担当、期限）を取り出して、表のように並べる、という場面を見ます。頼むところから、確かめるところまでを、関数にまとめます。

```python
memo_keys = ["内容", "担当", "期限"]

def extract_decisions(memo, sample_key):
    # メモから、決まったことを取り出して、確かめる。(データか None, 問題の一覧) を返す
    prompt = f"""次の会議のメモから、これから行うこと（決まったこと）を取り出して、JSON だけを返してください。前置きや説明は書かないでください。
形：[{{"内容": "...", "担当": "...", "期限": "..."}}, ...] の、辞書のリスト。
条件：すべて文字列にする。担当や期限がメモに無いときは、「なし」とする。メモに書いていないことは足さない。

メモ：{memo}"""
    reply = ask_ai(prompt, sample_key=sample_key)
    problems = check_extraction(reply, memo, memo_keys)
    data, _ = extract_json(reply)      # 読めなかったときは None
    return data, problems

def show_decisions(data, problems):
    # 取り出した結果と、確かめの結果を表示する
    if data is not None:
        for item in data:
            print(f"{item.get('期限', '?'):>8} | {item.get('担当', '?'):<5} | {item.get('内容', '?')}")
    print("確かめ:", "問題なし（中身は自分で確かめてください）" if not problems else problems)

data, problems = extract_decisions(memo, "memo_good")
show_decisions(data, problems)
```

プロンプトの中の `{{` と `}}` は、f 文字列の中で `{` と `}` そのものを書くための書き方です（1つだけだと、変数を埋め込む印になってしまいます）。`item.get('担当', '?')` は、辞書に `'担当'` のキーがあればその値を、無ければ `'?'` を返します。キーが無くてもエラーで止まらないようにするためです。`data, _ = ...` の `_` は、使わない値を受け取るときによく使う変数の名前です。`{...:>8}` や `{...:<5}` は、表示の幅をそろえる書き方で、右そろえ、左そろえです（見た目だけのことで、分からなければ飛ばして構いません）。

次に、誤りを含む見本の返事（`memo_wrong`）で試します。期限が元に無い日付になっていて、1件は「担当」が抜けています。Colab の中でも同じ結果になるように、AI は呼ばずに、見本の返事を直接使います。

```python
wrong_memo_reply = SAMPLE_REPLIES["memo_wrong"]   # Colab の中でも、見本の返事を使う
data, _ = extract_json(wrong_memo_reply)
show_decisions(data, check_extraction(wrong_memo_reply, memo, memo_keys))
```

「担当」が抜けたことと、期限の「2月15日」の「15」が元のメモに無いことが、見つかりました。

見つかった問題は、人が元のメモと見比べて直します。人が直す、もう一度頼む、などの対応を、あらかじめ決めておくとよいです。**見つからなかったことは、正しいことの保証ではありません**。重要な日付や担当は、必ず元のメモで確かめます。

## 分類する、タグを付ける

アンケートの自由記述のように、たくさんの短い文章に、**ラベル**（種類の名前）を付けて、数えたいことがあります。ラベルの候補を、こちらで決めて、そこから選んでもらいます。

### 例を見せる（few-shot）

頼み方の工夫として、**例を見せる**方法があります。「こういう入力には、こう答える」という例を、プロンプトに2、3個入れると、AI が答えの形をまねしやすくなります。例を見せる方法を、**few-shot**（フューショット。少数の例、という意味）といいます。例を見せずに頼むのは、zero-shot です。

```python
labels = ["授業の進め方", "課題の量", "設備", "質問への対応", "その他"]

# 例（作った文章）。入力と、答えの組
examples = [
    ("レポートの課題が毎週あって、大変だった。", "課題の量"),
    ("プロジェクターの映りが悪かった。", "設備"),
]

def build_label_prompt(comment, labels, examples):
    # ラベルの候補と例を見せて、1件の感想を分類する頼み方を作る
    example_text = "\n".join(f"感想：{text}\n答え：{label}" for text, label in examples)
    return f"""あなたは、授業アンケートの自由記述を分類する係です。
次のラベルから1つだけ選んで、ラベルの文字だけを答えてください。説明は書かないでください。
ラベル：{"、".join(labels)}

{example_text}

感想：{comment}
答え："""

print(build_label_prompt(comments[0], labels, examples))
```

`"\n".join(f"..." for text, label in examples)` は、例を1組ずつ文字列にして、改行でつなぎます（かっこの中は、内包表記の `[` と `]` を外した形です）。

プロンプトの最初の「あなたは、〜する係です」は、**役割**を与える書き方です。役割を書くと、返事の調子や、見る観点がそろうことがあります。ただし、役割を与えれば正確になる、というものではありません。役割、例、次に出てくる「手順を分ける」などの工夫が、どれくらい効くかは、AI と頼む内容によって違います。

### 1件ずつ分類して、数える

6件の感想を、1件ずつ頼みます。返事が、ラベルの候補のどれかになっているかを、コードで確かめます。候補に無い返事（説明が付いた、言い方が変わった、など）は、「要確認」に回します。

```python
def normalize_label(reply, labels):
    # 返事がラベルの候補のどれかなら、そのラベルを返す。違えば「要確認」
    answer = reply.strip()
    return answer if answer in labels else "要確認"

counts = {}
for i, comment in enumerate(comments):
    prompt = build_label_prompt(comment, labels, examples)
    reply = ask_ai(prompt, sample_key=f"label_{i}")
    label = normalize_label(reply, labels)
    counts[label] = counts.get(label, 0) + 1
    print(f"{label:<8} | {comment}")

print(counts)
```

見本の中の `label_4` は、わざと、候補に無い返事（「音声の問題です」）にしてあるので、「要確認」になります。見本の返事は私が書いたものなので、ほかの5件がきちんと分類できているのは、例や役割が効いたからではありません。効き目を見たいときは、Colab の中で、`examples` を空のリスト `[]` にした頼み方（zero-shot）と、返事を見比べてください。`counts.get(label, 0) + 1` は、辞書の中の数に1を足す書き方です（まだ無ければ0から数えます）。

ここで、頼んだ回数に注意してください。6件で、6回 AI を呼んでいます。第2部 第1回「Colab 組み込みの Gemini を使う」で書いたとおり、無料で使える回数には上限があるので、何百件もあるときは、1回で何件かをまとめて頼む（JSON の辞書のリストで返してもらう）、などの工夫が要ります。まず、少ない件数で試してください。

### やってみよう

`labels` に、「良かった点」というラベルを足して、`build_label_prompt` の中身を `print` してみてください。ラベルの候補に、そのラベルの名前が入るでしょうか。

## 言い換える：やさしく書き直す

難しい文章を、やさしく書き直してもらうこともできます。**だれに向けて、どの程度やさしく**かを決めて頼みます。

```python
hard_text = "本学では、学習環境の充実を図るため、図書館本館の学習スペースについて、試験期間中の開館時間を延長いたします。"

plain_prompt = f"""次の文章を、高校生にも分かるように、やさしく書き直してください。
形：1文。短い言葉を使う。
条件：意味を変えない。文章に無い数字や名前を足さない。

文章：{hard_text}"""

plain_reply = ask_ai(plain_prompt, sample_key="plain")
print(plain_reply)
print("元に無い数字:", numbers_not_in_source(plain_reply, hard_text))
print("元に無い固有名らしいもの:", names_not_in_source(plain_reply, hard_text))
```

ここで「元に無い固有名らしいもの」に「図書館」と「本館」が出たのは、見つけすぎ（誤り）の例です。元の文章では「図書館本館」が1つの語として拾われたので、「図書館」と「本館」に分かれた返事は、別の語に見えたのです。見つかったものは、人が見て、本当に問題かを決めます。

言い換えでは、**意味が変わっていないか**が、いちばん大事です。例えば、「延長いたします」を「いつもより長く開けます」と言い換えるのは、意味が合っています。しかし、「長く」が、どれだけ長いのかは、元の文章に書いていません。こういう確かめは、コードではできないので、**人が読んで確かめます**。コードでできるのは、数字や固有名が増えていないか、という見張りまでです。

## 複数の文書をまとめる

複数の文書を、1つにまとめることもできます。ここでは、手順を分けて、まとめてもらいます。**手順を分ける**のは、AI に、一度に全部させずに、順番を示す頼み方です。順番を示すと、抜けや間違いが減ることがあります（いつも減るとは限りません）。

```python
notice_b = """春学期の履修登録のお知らせ。履修登録は、3月25日から3月28日まで、学生ポータルで行います。受付は毎日、午前9時から午後5時までです。登録を忘れると、その学期の授業を受けられないので、必ず期間内に行ってください。分からないときは、教務課の窓口（内線2345）で相談できます。"""

notice_c = """奨学金の説明会のお知らせ。1月15日の午後3時から、第2講義棟の201教室で、奨学金の説明会を開きます。参加は自由で、申し込みは不要です。資料は当日配ります。"""

notices = [notice, notice_b, notice_c]
all_text = "\n\n".join(f"【お知らせ{i}】{text}" for i, text in enumerate(notices, start=1))

merge_prompt = f"""次の3つのお知らせについて、次の手順で作業してください。
手順1：それぞれのお知らせの、日付（期間）と、何についてかを、見つける。
手順2：日付の早い順に、並べ替える。
手順3：1件を1行にして、「- 日付：内容（場所や時刻など）」の形で、箇条書きにする。
条件：お知らせに書いていないことは足さない。最後の結果の箇条書きだけを返し、手順の説明は書かない。

{all_text}"""

merge_reply = ask_ai(merge_prompt, sample_key="merge_good")
print(merge_reply)
print(check_bullets(merge_reply, count=3, max_chars=60))
print("元に無い数字:", numbers_not_in_source(merge_reply, all_text))
print("元に無い固有名らしいもの:", names_not_in_source(merge_reply, all_text))
```

次に、誤りを含む見本の返事（`merge_wrong`）で、同じ確かめをします。会場が元に無い名前になっていて、履修登録の終わりの日付が違います。

```python
wrong_reply = SAMPLE_REPLIES["merge_wrong"]
print(wrong_reply)
print("元に無い数字:", numbers_not_in_source(wrong_reply, all_text))
print("元に無い固有名らしいもの:", names_not_in_source(wrong_reply, all_text))
```

「30」と「ラウンジ」が見つかりました。なお、`merge_good` も `merge_wrong` も私が書いた見本なので、手順を分けたから良い返事になった、ということを示すものではありません。一方、「午前9時〜午後5時」などの情報が**抜けていること**は、見つかりません。足りないことを見つけるのは、コードには難しく、人が元の文章と見比べます。

## 例題

### 問1（コードを少し変える）

`build_summary_prompt` を使って、`memo`（会議のメモ）を、50字以内、観点を「次の会議までに、やること」として要約するプロンプトを作り、`print` してください。AI は呼ばなくて構いません。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。Python で、関数に引数を3つ渡して、返ってきた文字列を表示するには、どう書きますか」

### 問2（コードを少し変える）

次の JSON の文字列は、担当が、元のメモにいない人になっています。`check_extraction` に、この文字列と、`memo`、`memo_keys` を渡して、問題の一覧に何が出るかを確かめてください。

    '[{"内容": "ゼミ誌の原稿を集める", "担当": "E さん", "期限": "1月20日"}]'


```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。Python で、関数に3つの引数を渡して、返ってきたリストを表示するには、どう書きますか」

### 問3（自分で書く）

AI の返事には、`json_broken` のように、JSON の前に「以下が、取り出した結果です。」のような前置きが付くことがあります。文字列 `text` の中で、最初の `{` より前を捨てて、`{` から後ろだけを返す関数 `cut_before_brace(text)` を書いてください。`{` が無いときは、`text` をそのまま返します。

- `text.find("{")` は、`text` の中で最初に `{` が出てくる位置（0から数えた番号）を返します。見つからないときは `-1` を返します
- 文字列も、リストと同じように、`text[位置:]` で、その位置から後ろを取り出せます（教材1 第1部 第4回「リストとタプル」のスライス）

`cut_before_brace('以下です：{"a": 1}')` が `'{"a": 1}'` に、`cut_before_brace("なし")` が `'なし'` になれば合格です。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。Python で、`find` が `-1` を返したときと、そうでないときで、返す値を分けるには、どう書きますか」

### 問4（自分で書く）

返事のリスト `replies` と、元の文章 `source` を受け取り、**元に無い数字を含む返事が、いくつあるか**を返す関数 `count_bad_replies(replies, source)` を書いてください。`numbers_not_in_source` を使ってよいです。`count_bad_replies(["出席は85%", "出席は58%"], "出席は85%")` が `1` になれば合格です。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。リストの要素を1つずつ見て、条件に合うものの個数を数えるには、どうしたらいいですか」

## この回のポイント

- 文章の整理（要約、箇条書き、JSON での取り出し、分類、言い換え、まとめ）は、長さ・観点・形・候補を決めて頼む。役割、例（few-shot）、手順の分け方は、頼み方の工夫になる
- 返事は、JSON として読めるか、必要な項目があるか、元に無い数字や固有名が無いかを、コードで確かめる。ただし、見つからなくても、中身が正しい保証にはならない。日付、人名、数字は、必ず元の文章で確かめる
- 見本の返事は作者が書いたもので、頼み方の工夫が効いた証拠にはならない。効き目は、本物の AI で、頼み方を変えた返事を見比べて確かめる

## 解答

### 問1の解答

```python
print(build_summary_prompt(memo, 50, "次の会議までに、やること"))
```

引数の順番は、`text`、`max_chars`、`viewpoint` です。

### 問2の解答

```python
reply = '[{"内容": "ゼミ誌の原稿を集める", "担当": "E さん", "期限": "1月20日"}]'
print(check_extraction(reply, memo, memo_keys))
```

「元に無い固有名らしいものがあります：['E']」が出ます。固有名の形のうち「英字」に当たる「E」が、元のメモ（A さん〜D さん）に無いからです。「1月20日」は元のメモにあるので、数字の問題は出ません。

### 問3の解答

```python
def cut_before_brace(text):
    position = text.find("{")
    if position == -1:      # { が無い
        return text
    return text[position:]

print(cut_before_brace('以下です：{"a": 1}'))
print(cut_before_brace("なし"))
print(extract_json(cut_before_brace(SAMPLE_REPLIES["json_broken"])))
```

最後の行では、`json_broken` の前置きを捨ててから `extract_json` に渡しています。それでも、最後の余計なカンマ（`,}`）があるので、まだ読めません。前置きを捨てる工夫で直るのは、問題の一部だけです。読めない返事は、もう一度頼むか、人が直します。

### 問4の解答

```python
def count_bad_replies(replies, source):
    count = 0
    for reply in replies:
        if numbers_not_in_source(reply, source):   # 空でなければ、元に無い数字がある
            count += 1
    return count

print(count_bad_replies(["出席は85%", "出席は58%"], "出席は85%"))
```

空のリストは、`if` の中で `False` として扱われるので、`numbers_not_in_source` が何かを返したときだけ、数えます。

次の回：第3回「文書を読ませて答えさせる」
