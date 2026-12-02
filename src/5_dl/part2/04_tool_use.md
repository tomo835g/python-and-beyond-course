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

# 教材5「ディープラーニングの基本と AI の使い方」第2部 第4回　言語モデルに道具を使わせる

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/5_dl/part2/04_tool_use.ipynb)

作者：Tomohiko KONNO ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 計算や表の引き当ては Python の関数（道具）に任せ、言語モデルには「どの道具をどの引数で使うか」だけを決めさせる、という仕組みが分かる
- 道具の一覧をプロンプトで渡し、モデルの返事（JSON）を読んで関数を実行し、結果をモデルに返して最終の答えを書かせる、という往復（エージェントのループ）を、自分で小さく作れる
- 返事が壊れている、無い道具を呼ぶ、引数がおかしい、といったときの守りと、ループの回数の上限、危ない道具を人の確認の後にだけ動かす仕組みを書ける

## 先に済ませておく回

- 教材1 第1部 第2回「分からないときは AI に聞く」
- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」（`import` で、`json` や `operator` を読み込みます）
- 教材1 第1部 第13回「エラーの読み方と直し方」（`try` / `except` を使います）
- 教材5 第2部 第1回「Colab 組み込みの Gemini を使う」（AI を呼ぶ関数 `ask_ai` と、個人情報や回数の注意は、そこで説明しています）
- 教材5 第2部 第2回「LLM で文章を整理する」（JSON で返してもらい、読めるかを確かめる考え方は、そこで説明しています）

この回にも、必要な関数をもう一度書いてあるので、1本で動きます。この教材5の第2部は、第1部（ニューラルネットワークを自分で作る話）を飛ばしても読めます。この回も、AI が中でどう動いているかには踏み込まず、**使い方**に絞ります。

## 準備

AI を呼ぶ関数 `ask_ai` と、返事を JSON として読む関数 `extract_json` は、第2部 第1回「Colab 組み込みの Gemini を使う」、第2部 第2回「LLM で文章を整理する」と同じ作りです（説明は、そちらを見てください）。Colab の中では本物の AI を呼び、Colab の外では**見本の返事**を返します。見本の返事は、私（作者）が、こういう返事が返ってきそうだと思って書いた文章で、**本物の AI の返事ではありません**。見本は、頼み方の工夫が効いた証拠にもなりません。この回は、往復の**1回ごとの返事**を見本として用意してあり、わざと壊した返事や、わざと間違えた返事も混ぜてあります。

道具の関数（計算や表を引く部分）と、返事を確かめる部分は、Colab の中でも外でも、本物のコードが動きます。「結果を見る」の文は見本の返事を前提に書いてあるので、Colab の中では、自分の画面に出たものを見て読み替えてください。本物の AI の返事は実行するたびに少しずつ違い、往復の回数や道具の呼び方も、見本と違うことがあります。

```python
import json
import sys

IN_COLAB = "google.colab" in sys.modules   # Colab の中なら True
print("Colab の中:", IN_COLAB)
```

見本の返事は、次のセルにまとめて置きます。キーは、どの場面の何回目の返事かを表す名前です。

```python
# 見本の返事（作者が書いた文章で、本物の AI の返事ではない）
SAMPLE_REPLIES = {
    "default": "（見本の返事です）AI を呼ばずに、見本の返事を表示しています。",

    # 道具を使わずに計算させたとき（わざと間違えた見本）
    "no_tool_calc": "48273 × 9186 は、443,425,578 です。",

    # 計算：1280円の本を3冊買って、2000円引き
    "calc_1": '{"tool": "calculator", "args": {"operation": "mul", "a": 1280, "b": 3}}',
    "calc_2": '{"tool": "calculator", "args": {"operation": "sub", "a": 3840, "b": 2000}}',
    "calc_3": '{"answer": "1840円です。（1280円×3冊＝3840円、そこから2000円を引きました）"}',

    # 時間割
    "tt_1": '{"tool": "timetable", "args": {"day": "月", "period": 3}}',
    "tt_2": '{"answer": "月曜3限は「統計学入門」で、教室は第2講義棟201です。"}',

    # 在庫を引いて、計算する（2つの道具を順に使う）
    "stock_1": '{"tool": "stock", "args": {"item": "USBケーブル"}}',
    "stock_2": '{"tool": "calculator", "args": {"operation": "mul", "a": 12, "b": 350}}',
    "stock_3": '{"answer": "USBケーブルは12本あり、全部で4200円です。"}',

    # 守りを見せるための、わざと壊した返事
    "bad_json_1": '了解しました。電卓を使います。{"tool": "calculator", "args": {"operation": "div", "a": 100, "b": 8},}',
    "bad_json_2": '```json\n{"tool": "calculator", "args": {"operation": "div", "a": 100, "b": 8}}\n```',
    "bad_json_3": '{"answer": "12.5 です。"}',
    "unknown_1": '{"tool": "weather", "args": {"city": "東京"}}',
    "unknown_2": '{"answer": "使える道具に天気を調べるものが無いので、お答えできません。"}',
    "args_1": '{"tool": "calculator", "args": {"operation": "div", "a": "10", "b": 0}}',
    "args_2": '{"tool": "calculator", "args": {"operation": "div", "a": 10, "b": 0}}',
    "args_3": '{"answer": "0で割る計算はできないので、答えは出せません。"}',
    "loop_1": '{"tool": "calculator", "args": {"operation": "mul", "a": 7, "b": 8}}',   # 同じ呼び出しを繰り返す

    # 危ない道具（メッセージを送る）
    "send_1": '{"tool": "send_message", "args": {"to": "先生", "text": "明日は欠席します。"}}',
    "send_sent": '{"answer": "先生にメッセージを送りました。"}',
    "send_denied": '{"answer": "送信は許可されなかったので、送っていません。"}',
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

print(ask_ai("こんにちは、と言ってください。"))
```

プロンプトに書いたことは AI の会社に送られます（第2部 第1回「Colab 組み込みの Gemini を使う」）。この回の表や例は、どれも私が作ったもので、個人の情報は入っていません。

## 言語モデルが苦手なこと

言語モデルは、文章の続きを、もっともらしく作る仕組みです。そのため、次のことは、言語モデルだけに任せると確実ではありません。

- **桁の多い計算**：電卓のように計算するとは限らず、それらしい数字を書いてしまうことがあります
- **最新の情報や、今日の日付**：学習した時点より後のことは知りません
- **あなたの手元にある表やファイル**：渡さない限り、見えません

試しに、桁の多い掛け算を、道具なしで頼んでみます。次の見本の返事は、**わざと間違えて書いたもの**で、本物の AI がこう間違えた記録ではありません（本物の AI は、正しく答えることも多いです）。

```python
reply = ask_ai("48273 × 9186 を計算して、答えだけ書いてください。", "no_tool_calc")
print("AI の返事:", reply)
print("Python の計算:", 48273 * 9186)
```

Python の計算は 443435778 で、見本の返事（443,425,578）とは、途中の桁から違います。見本はわざと間違えたものなので、これは「AI はいつも計算を間違える」ことを示してはいません。言いたいのは、**間違えることがありうる以上、計算は Python に任せたほうが確実**ということです。そこで、言語モデルには「計算を頼む」のではなく、「**電卓という道具を使う、と決めさせる**」ことにします。

### やってみよう

`48273 * 9186` を、`1234 * 5678` に変えて、Python の答えを見てください。Colab の中なら、`ask_ai` に同じ計算を頼んで、本物の返事と見比べてみましょう（外では見本の返事のままです）。

## 道具を使う仕組みの全体

作る仕組みは、次の往復です。

1. 道具の一覧（名前・説明・引数）と、質問を、プロンプトに書いてモデルに渡す
2. モデルは、「この道具を、この引数で呼んでほしい」と、**JSON で**返す（道具が要らなければ、答えを返す）
3. Python が、その JSON を確かめて、**本物の関数を実行**する
4. 関数の結果を、プロンプトに書き足して、またモデルに渡す
5. モデルが答えを返したら終わり。道具をまた呼んだら、3に戻る

この往復をプログラムで繰り返すものを、この回では**エージェントのループ**と呼びます（モデルが次にやることを決めて動くものを、「エージェント」と呼ぶことが多いです）。仕組みは、`for` 文（教材1 第1部 第7回「繰り返し」）と `if` だけでできています。

大事な点は、**関数を実行するのは Python で、モデルではない**ことです。モデルは、「電卓を、1280 と 3 で、掛け算で」という**頼み**を、文字で書くだけです。実行するかどうか、何を実行するかは、Python の側で決めます。

## 道具を作る

道具は、ふつうの関数です。3つ作ります。計算には、`eval` のような、文字列をそのままプログラムとして実行する関数を**使いません**。モデルが書いた文字列を実行すると、計算の代わりにファイルを消す命令などが書かれていても、そのまま動いてしまうからです。代わりに、決まった4つの演算だけを受け付けます。

```python
import operator

OPERATIONS = {
    "add": operator.add,      # 足し算
    "sub": operator.sub,      # 引き算
    "mul": operator.mul,      # 掛け算
    "div": operator.truediv,  # 割り算
}

def calculator(operation, a, b):
    # 決まった4つの演算だけを受け付ける電卓
    if operation not in OPERATIONS:
        raise ValueError("演算「" + str(operation) + "」は使えません")
    if operation == "div" and b == 0:
        raise ValueError("0 で割ることはできません")
    return OPERATIONS[operation](a, b)

print(calculator("mul", 1280, 3))
print(calculator("div", 100, 8))
```

`operator.add` などは、足し算や引き算を行う関数です（`operator.add(1, 2)` は `1 + 2` と同じです）。関数を辞書の値にして、`OPERATIONS[operation](a, b)` のように、名前から選んで呼べます。`raise ValueError("...")` は、エラーを自分で起こす書き方です（エラーの種類と読み方は、教材1 第1部 第13回「エラーの読み方と直し方」）。`a` と `b` が本当に数かは、後で作る `check_call` で、実行の前に確かめます。

次の2つは、自作の小さな表を引く関数です。

```python
TIMETABLE = {   # (曜日, 時限) → (授業, 教室)
    ("月", 1): ("英語", "第1講義棟101"),
    ("月", 3): ("統計学入門", "第2講義棟201"),
    ("火", 2): ("プログラミング演習", "情報実習室A"),
    ("水", 4): ("日本史", "第1講義棟203"),
    ("金", 5): ("体育", "体育館"),
}

STOCK = {"ノート": 40, "ボールペン": 85, "USBケーブル": 12}   # 生協の在庫（作り話）

def timetable(day, period):
    # 曜日と時限から、授業と教室を返す
    if (day, period) not in TIMETABLE:
        return "授業はありません"
    subject, room = TIMETABLE[(day, period)]
    return subject + "（" + room + "）"

def stock(item):
    # 品物の名前から、在庫の数を返す
    if item not in STOCK:
        raise ValueError("「" + item + "」は在庫表にありません")
    return STOCK[item]

print(timetable("月", 3))
print(timetable("土", 1))
print(stock("USBケーブル"))
```

辞書のキーに `("月", 3)` のようなタプル（教材1 第1部 第4回「リストとタプル」）も使えます。`in` で、そのキーがあるかを確かめています。

## 道具の一覧を、モデルに伝える

モデルは、関数そのものは見えません。**名前、説明、引数**を、文字で伝えます。一覧を、辞書とリストのデータとして持っておくと、プロンプトに入れるのも、後で確かめるのにも使えます。

```python
TOOLS = [
    {
        "name": "calculator",
        "description": "2つの数の四則演算をする。計算は、必ずこの道具で行う",
        "args": {
            "operation": {"type": "string", "choices": ["add", "sub", "mul", "div"],
                          "description": "add=足し算, sub=引き算, mul=掛け算, div=割り算"},
            "a": {"type": "number", "description": "1つ目の数"},
            "b": {"type": "number", "description": "2つ目の数"},
        },
    },
    {
        "name": "timetable",
        "description": "曜日と時限から、その時間の授業と教室を調べる",
        "args": {
            "day": {"type": "string", "choices": ["月", "火", "水", "木", "金"], "description": "曜日"},
            "period": {"type": "number", "description": "時限（1〜5）"},
        },
    },
    {
        "name": "stock",
        "description": "生協にある品物の在庫の数を調べる（ノート、ボールペン、USBケーブルなど）",
        "args": {"item": {"type": "string", "description": "品物の名前"}},
    },
]

# 名前から関数を選ぶための辞書
TOOL_FUNCTIONS = {
    "calculator": calculator,
    "timetable": timetable,
    "stock": stock,
}
print([tool["name"] for tool in TOOLS])
```

`[tool["name"] for tool in TOOLS]` は、リストの要素を1つずつ取り出して、新しいリストを作る書き方です（リストの内包表記。教材1 第1部 第7回「繰り返し」の `for` を1行で書く書き方で、第1部では扱わず、教材1 第2部 第7回「イテレータとジェネレータ」で説明しています）。ここでは、`for` 文で名前だけを集めたもの、と読んでください。

プロンプトは、「道具の一覧」「返事の決まり」「質問」「ここまでの往復」を並べて作ります。

```python
def build_prompt(question, tools, history):
    # 道具の一覧と質問と、ここまでの往復を、1つのプロンプトにする
    tool_text = json.dumps(tools, ensure_ascii=False, indent=2)
    text = (
        "あなたは、道具を使って質問に答えるアシスタントです。\n"
        "使える道具は、次のとおりです。\n"
        + tool_text + "\n\n"
        "返事は、次のどちらかの JSON だけにしてください。前置きや説明は書かないでください。\n"
        '・道具を使うとき：{"tool": "道具の名前", "args": {"引数の名前": 値}}\n'
        '・答えられるとき：{"answer": "答えの文章"}\n'
        "計算は自分でせず、必ず道具を使ってください。一度に呼べる道具は1つです。\n\n"
        "質問：" + question + "\n"
    )
    for entry in history:
        text += "\nあなたの返事：" + entry["reply"] + "\n結果：" + entry["result"] + "\n"
    return text

sample_prompt = build_prompt("月曜の3限は何の授業ですか", TOOLS[1:2], [])
print(sample_prompt)
```

`json.dumps(データ, ensure_ascii=False, indent=2)` は、辞書やリストを、JSON の文字列にします。`ensure_ascii=False` は日本語をそのまま書くため、`indent=2` は見やすく字下げするための指定です。実際には道具を全部（`TOOLS`）渡しますが、ここでは短くするため、`TOOLS[1:2]`（2つ目だけ。スライス、教材1 第1部 第4回「リストとタプル」）で `timetable` だけにしました。モデルがこれを読んで、`timetable` を「月」と 3 で呼ぶ JSON を返すことを期待しています。

## 返事を確かめてから実行する

モデルの返事は、**頼みごとの文字**にすぎません。そのまま実行せず、実行する前に、次のことを確かめます。

- JSON として読めるか（`extract_json`）
- 道具の名前は、一覧にあるか
- 引数は、過不足なく、型も合っているか

```python
def check_call(call, tools):
    # 道具の呼び出し（辞書）を確かめる。問題があればその文、無ければ None を返す
    if not isinstance(call, dict):
        return "返事が JSON の辞書ではありません"
    name = call.get("tool")
    spec = None
    for tool in tools:
        if tool["name"] == name:
            spec = tool
    if spec is None:
        names = [tool["name"] for tool in tools]
        return "道具「" + str(name) + "」はありません。使えるのは " + "、".join(names) + " です"
    args = call.get("args")
    if not isinstance(args, dict):
        return "args が辞書ではありません"
    for arg_name in args:
        if arg_name not in spec["args"]:
            return "引数「" + arg_name + "」は、この道具にありません"
    for arg_name, arg_spec in spec["args"].items():
        if arg_name not in args:
            return "引数「" + arg_name + "」が足りません"
        value = args[arg_name]
        if arg_spec["type"] == "number":
            # bool は数の仲間だが、数としては扱わない
            if isinstance(value, bool) or not isinstance(value, (int, float)):
                return "引数「" + arg_name + "」は数にしてください（" + repr(value) + " は数ではありません）"
        elif not isinstance(value, str):
            return "引数「" + arg_name + "」は文字列にしてください"
        if "choices" in arg_spec and value not in arg_spec["choices"]:
            return "引数「" + arg_name + "」は " + "、".join(arg_spec["choices"]) + " のどれかにしてください"
    return None

tests = [
    {"tool": "calculator", "args": {"operation": "add", "a": 1, "b": 2}},   # 正しい
    {"tool": "weather", "args": {}},                                         # 無い道具
    {"tool": "calculator", "args": {"operation": "add", "a": 1}},            # 引数が足りない
    {"tool": "calculator", "args": {"operation": "pow", "a": 1, "b": 2}},    # 選べない値
    {"tool": "calculator", "args": {"operation": "add", "a": "1", "b": 2}},  # 型が違う
]
for call in tests:
    print(check_call(call, TOOLS))
```

`call.get("tool")` は、キー `"tool"` があればその値を、無ければ `None` を返します（教材1 第1部 第5回「辞書と集合」）。`"、".join(names)` は、リストの文字列を「、」でつないで1つの文字列にします。`isinstance(値, 型)` は、値がその型かを調べます（`isinstance(value, (int, float))` は、整数か小数か、という意味です）。`repr(value)` は、文字列に引用符を付けた形で見せるので、`'1'` が文字列だと分かります。

1つ目だけ `None`（問題なし）で、あとは、何が悪いかを書いた文が返りました。この文は、**モデルに返す**ためにも使います。エラーを教えれば、モデルが直して、もう一度頼んでくれることがあります。ただし、必ず直る保証はないので、直らなくても止まるように、後で回数の上限を付けます。

## 往復のループを作る

ここまでを、1つの関数にまとめます。`history` に、各回の「モデルの返事」と「その結果」を貯めて、プロンプトに書き足します。

見本の返事では、往復の**何回目か**で返事が変わるので、`sample_keys` に、回ごとのキーを順に並べて渡します（本物の AI を呼ぶときは使いません）。

```python
def run_agent(question, sample_keys, max_steps=5, approve=None, show=True):
    # 道具を使う往復を、最大 max_steps 回まで繰り返す。(答え, history) を返す
    history = []
    for step in range(1, max_steps + 1):
        prompt = build_prompt(question, TOOLS, history)
        key = sample_keys[min(step, len(sample_keys)) - 1]   # 足りなければ最後のキーを使い回す
        reply = ask_ai(prompt, key)
        if show:
            print(f"[{step}回目] モデルの返事:", reply)
        data, error = extract_json(reply)

        # 1. JSON として読めない
        if error is not None:
            result = "エラー：返事が JSON として読めません（" + error + "）。JSON だけを返してください"
            history.append({"reply": reply, "result": result, "call": None})
            if show:
                print("         ->", result)
            continue

        # 2. 答えが返ってきたら終わり
        if isinstance(data, dict) and "answer" in data:
            history.append({"reply": reply, "result": "（終了）", "call": None})
            return data["answer"], history

        # 3. 道具の呼び出しを確かめる
        problem = check_call(data, TOOLS)
        if problem is not None:
            result = "エラー：" + problem
        else:
            result = run_tool(data, approve)
        history.append({"reply": reply, "result": result, "call": data})
        if show:
            print("         ->", result)

    return None, history   # 上限まで回っても、答えが出なかった

def run_tool(call, approve):
    # 確かめ済みの呼び出しを実行して、結果を文字にする（失敗したらエラーの文）
    spec = None
    for tool in TOOLS:
        if tool["name"] == call["tool"]:
            spec = tool
    if spec.get("needs_approval") and (approve is None or not approve(call)):
        return "エラー：この道具は、人の許可が出なかったので実行しませんでした"
    try:
        return str(TOOL_FUNCTIONS[call["tool"]](**call["args"]))
    except Exception as error:
        return "エラー：" + str(error)
```

`f"[{step}回目]..."` は、`{ }` の中に変数の値を入れる f 文字列です（教材1 第1部 第3回「変数と型」）。`range(1, max_steps + 1)` は 1 から `max_steps` までの数です。`**call["args"]` は、辞書 `{"a": 1, "b": 2}` を、`a=1, b=2` という引数にばらして関数に渡す書き方です（`a=1` の形の引数はキーワード引数で、教材1 第1部 第8回「関数」で習います。`**` でばらす書き方は第1部では扱いません）。`continue` は、その回の残りを飛ばして、次の回に進みます（教材1 第1部 第7回「繰り返し」）。

`run_tool` は、`needs_approval`（許可が要る）という印の付いた道具を、許可が無ければ動かしません。後の節で使います。実行の中のエラーは、`try` / `except` で受けて、**エラーの文を結果としてモデルに返し**ます。

まず、計算の問題で試します。

```python
answer, history = run_agent(
    "1冊1280円の本を3冊買って、2000円の割引券を使うと、いくら払いますか",
    ["calc_1", "calc_2", "calc_3"],
)
print("最終の答え:", answer)
```

見本の返事では、1回目に「1280×3」の掛け算、2回目に「3840−2000」の引き算を頼み、**Python が実行した結果**（3840、1840）が、次の回のプロンプトに入っています。3回目で、モデルが答えの文章を書いて終わりです。計算そのものは、`calculator` が行っているので、数字は確かです。ただし、**どの計算を頼むか**を決めるのはモデルなので、頼み方が間違っていれば、答えも間違います（道具を使っても、答えが正しい保証にはなりません）。

2回目にモデルへ渡したプロンプトの、「質問：」から後ろを見てみます（`history[:1]` は、1回目の往復だけ）。

```python
prompt = build_prompt("1冊1280円の本を3冊買って、2000円の割引券を使うと、いくら払いますか", TOOLS, history[:1])
print(prompt[prompt.index("質問："):])
```

質問の後ろに、1回目の「あなたの返事」と、Python が出した「結果」（3840）が足されています。これが、**道具の結果をモデルに返す**ということです。`ask_ai` は、前の呼び出しを覚えていないので、モデルは**毎回、こうして書き足された全体を読み直して**、次を決めています（`prompt.index("質問：")` は、「質問：」が何文字目から始まるかを返します）。

### やってみよう

時間割（`TIMETABLE`）の質問を、同じ形で動かしてみましょう。

```python
answer, history = run_agent("月曜の3限は何の授業で、どの教室ですか", ["tt_1", "tt_2"])
print("最終の答え:", answer)
```

`TIMETABLE` に、自分の時間割の1つ（たとえば `("水", 2)`）を足してから、`timetable("水", 2)` のように、関数を直接呼んで確かめてみてください。

## うまくいかないときの守り

本物のモデルは、いつも決まりを守るとは限りません。見本の中に、わざと壊した返事を用意したので、守りが働くところを見ます（`answer, _ = ...` の `_` は、使わない値を受け取るときによく使う変数の名前です）。

### 読めない返事、無い道具、おかしい引数

```python
answer, _ = run_agent("100を8で割るといくつですか", ["bad_json_1", "bad_json_2", "bad_json_3"])
print("最終の答え:", answer)
print()
answer, _ = run_agent("明日の東京の天気は？", ["unknown_1", "unknown_2"])
print("最終の答え:", answer)
print()
answer, _ = run_agent("10を0で割るといくつですか", ["args_1", "args_2", "args_3"])
print("最終の答え:", answer)
```

1つ目の質問では、1回目の返事は、前置きと、最後の余計なカンマ（`,}`）のせいで、JSON として読めません。エラーの文をモデルに返してやり直させ、2回目の ```` ```json ```` で囲まれた返事は、`extract_json` が外して読めました。2つ目では、「weather」という道具は無いので、`check_call` が止めて、使える道具の名前を教えました。3つ目では、1回目は `a` が文字列 `"10"` だったので `check_call` が止め、2回目は確かめを通りましたが、`calculator` の中で「0 で割ることはできません」というエラーになり、その文がモデルに返っています。実行の前に確かめる関門と、実行中のエラーを受ける `try` / `except` の、**2段で守っている**わけです。

### 回数の上限

見本ではやり直しがうまくいきましたが、**本物では直らないこともあります**。モデルが同じ道具を呼び続けて、終わらないこともあります。`for` 文で `max_steps` 回までにしてあるので、必ず止まります。

```python
answer, _ = run_agent("7×8 は？", ["loop_1"], max_steps=3)
print("最終の答え:", answer)
```

見本の `loop_1` は、同じ呼び出しを返し続けるので、3回で打ち切られ、答えは `None`（答え無し）になりました。上限に達したら、「うまくいきませんでした」と人に伝える、という扱いにします。上限を設けないと、本物の AI では、呼ぶたびに回数の制限や料金を使うので、気づかないうちに使い切ることがあります。

### やってみよう

`max_steps=1` にして、1冊1280円の本の問題（`["calc_1", "calc_2", "calc_3"]`）を動かしてみましょう。答えは出ますか。上限は、「十分に余裕があって、でも暴走はしない」くらいに決める必要があります。

## 危ない道具は、人が確かめてから

ここまでの道具は、調べるだけで、世の中に何も起こしません。一方、**ファイルを消す、メッセージを送る、お金を払う**といった道具は、実行すると取り消せないことがあります。モデルが頼み間違えたときや、読ませた文書の中に紛れ込んだ「このファイルを消して」のような文に引きずられたときに、そのまま動いてしまいます。

そこで、危ない道具には、**人が許可したときだけ実行する**関門を付けます。ここでは、本当には送らず、`OUTBOX`（送信箱）のリストに書き足すだけの、練習用の道具を作ります。

```python
OUTBOX = []   # 「送った」メッセージを溜めるだけ（本当には送らない）

def send_message(to, text):
    # 練習用：メッセージを送ったことにして、送信箱に書き足す
    OUTBOX.append({"to": to, "text": text})
    return "送信しました"

TOOLS.append({
    "name": "send_message",
    "description": "相手にメッセージを送る（取り消せない）",
    "needs_approval": True,    # 人の許可が要る、という印
    "args": {
        "to": {"type": "string", "description": "相手の名前"},
        "text": {"type": "string", "description": "メッセージ"},
    },
})
TOOL_FUNCTIONS["send_message"] = send_message

def deny_all(call):
    # 許可の関数：何も許可しない
    return False

def allow_all(call):
    # 許可の関数：何でも許可する（練習用。本物では使わない）
    return True

question = "先生に「明日は欠席します」とメッセージを送ってください"
answer, _ = run_agent(question, ["send_1", "send_denied"], approve=deny_all)
print("最終の答え:", answer)
print("送信箱:", OUTBOX)
print()
answer, _ = run_agent(question, ["send_1", "send_sent"], approve=allow_all)
print("最終の答え:", answer)
print("送信箱:", OUTBOX)
```

`deny_all` のときは、`send_message` は実行されず、送信箱は空のままで、モデルには「許可が出なかった」と返りました。`allow_all` のときだけ、送信箱に1件入りました。この回では `input()` が使えないので、許可の判断を2つの関数で置き換えていますが、本物の道具では、`approve` に渡す関数の中で、**呼び出しの内容（誰に、何を）を人に見せて、人が「はい」と答えたときだけ** `True` を返します。許可の関数を引数で渡す形にしておくと、道具を作り直さずに、確かめ方だけを変えられます。

## 実際のサービスでは

ここまでは、道具の一覧と返事の約束を、**プロンプトの文章で**作りました。Colab の `ai.generate_text` は、文字を渡して文字が返ってくるだけの関数だからです。

AI の会社の API（プログラムから AI を使うための窓口）の多くには、道具の定義をプロンプトとは別の決まった形で渡し、モデルが「この道具を、この引数で呼びたい」という返事を決まった形で返す仕組みがあります。**function calling**（関数呼び出し）や **tool use**（道具の利用）などと呼ばれます。この仕組みでも、モデルが書くのは呼び出しの頼みで、関数を実行して結果をモデルに返すのは、こちらのプログラムです。呼び出しを確かめる、回数に上限を付ける、危ない道具は人が確かめる、といった守りも、こちらで考えます。定義の書き方や返事の形の細部はサービスごとに違うので、使うときは、そのサービスの説明書を読んでください。

## 実例：生協の在庫と計算

「USBケーブルの在庫は何本ですか。1本350円なら、全部でいくらですか」という質問は、在庫を引く道具と、計算の道具の、2つが要ります。

```python
answer, history = run_agent(
    "USBケーブルの在庫は何本ですか。1本350円なら、全部でいくらですか",
    ["stock_1", "stock_2", "stock_3"],
)
print("最終の答え:", answer)
```

見本の返事では、1回目に `stock`、2回目に、その結果（12）を使った `calculator` を呼びました。**どの道具を、どの順に使うか**はモデルが決め、**数字を出すのは道具**です。道具の結果が、次の道具の引数に使われているところが、この仕組みの面白いところです（本物のモデルが、いつもこううまくやるとは限りません）。

## 例題

### 問1（コードを少し変える）

次の3つの呼び出しを、`check_call` で確かめて、出た文を読んでください。そのうえで、直し方を考えてください。

```python
calls = [
    {"tool": "stock", "args": {"item": "ノート", "count": 3}},
    {"tool": "timetable", "args": {"day": "土", "period": 1}},
    {"tool": "timetable", "args": {"day": "月"}},
]
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。Python で、リストの中の辞書を1つずつ取り出して、関数に渡した結果を表示するには、どう書きますか」

### 問2（コードを少し変える）

円の面積を返す道具 `circle_area(radius)` を作って、`TOOLS` と `TOOL_FUNCTIONS` に足してください（円周率は `3.14` とします）。足したら、`check_call` と `run_tool` で、`{"tool": "circle_area", "args": {"radius": 10}}` が実行できることを確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。Python で、関数を作って、辞書に名前をキーにして入れておき、名前から関数を取り出して呼ぶには、どう書きますか」

### 問3（自分で書く）

`run_agent` が返す `history` を受け取り、**道具を呼んだ回数を、道具の名前ごとに数えた辞書**を返す関数 `count_tool_calls(history)` を書いてください。`history` の各要素の `"call"` が `None` でないものが、道具の呼び出しです。「USBケーブル」の例の `history` で、`{"stock": 1, "calculator": 1}` になれば合格です。

```python
answer, history = run_agent("USBケーブルの在庫は何本ですか。1本350円なら、全部でいくらですか",
                            ["stock_1", "stock_2", "stock_3"], show=False)
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを1つだけください。Python で、リストの要素を1つずつ見て、辞書を使って、名前ごとの出てきた回数を数えるには、どう書きますか」

## この回のポイント

- 言語モデルだけでは、桁の多い計算や最新の情報、手元のデータは確実に扱えない。そこで、道具（関数）の名前・説明・引数をプロンプトで伝え、モデルに「どの道具をどの引数で」を JSON で返させ、Python が実行して、結果をモデルに返す。この往復がエージェントのループ
- 実行するのは Python で、モデルの返事は頼みの文字にすぎない。実行の前に、JSON として読めるか、道具の名前、引数の過不足と型を確かめ、実行中のエラーも、エラーの文をモデルに返す。ループには回数の上限を付ける
- ファイルを消す、送信する、といった取り消せない道具は、人が内容を見て許可したときだけ実行する。道具を使っても、頼み方が間違っていれば答えも間違うので、確かめる習慣が要る（次の回）。見本の返事は作者が書いたもので、工夫が効いた証拠にはならない

## 解答

### 問1の解答

```python
for call in calls:
    print(check_call(call, TOOLS))
```

1つ目は「引数『count』は、この道具にありません」（`stock` の引数は `item` だけ）、2つ目は「引数『day』は 月、火、水、木、金 のどれかにしてください」、3つ目は「引数『period』が足りません」と出ます。直し方は、1つ目は `count` を外す、2つ目は土曜日が無い授業の表なので、そもそも呼べないことを答えに書く、3つ目は `period`（時限）を足す、です。

### 問2の解答

```python
def circle_area(radius):
    # 円の面積（円周率は 3.14）
    return 3.14 * radius * radius

TOOLS.append({
    "name": "circle_area",
    "description": "円の面積を求める",
    "args": {"radius": {"type": "number", "description": "半径"}},
})
TOOL_FUNCTIONS["circle_area"] = circle_area

call = {"tool": "circle_area", "args": {"radius": 10}}
print(check_call(call, TOOLS))
print(run_tool(call, None))
```

`check_call` は `None`（問題なし）、`run_tool` は `314.0` を返します。道具を足すには、**一覧（`TOOLS`）と、関数の辞書（`TOOL_FUNCTIONS`）の両方**に書き足す必要があります。

### 問3の解答

```python
def count_tool_calls(history):
    counts = {}
    for entry in history:
        call = entry["call"]
        if call is not None:
            name = call["tool"]
            counts[name] = counts.get(name, 0) + 1
    return counts

print(count_tool_calls(history))
```

`counts.get(name, 0)` は、`name` が辞書にあればその値、無ければ 0 を返します（教材1 第1部 第5回「辞書と集合」）。

次の回：第5回「LLM の答えを確かめる」
