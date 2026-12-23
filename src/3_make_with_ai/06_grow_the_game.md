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

# 教材3「AI と作る」第6回　ゲームを育てる

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/3_make_with_ai/06_grow_the_game.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- 動くゲームに、機能を**1つずつ**足して、育てていける
- 足すたびに、前の版を残して、版に名前を付けられる
- 足しすぎを避けて、壊れたら前の版に戻れる

## 先に済ませておく回

教材3 第5回「動かして確かめ、直してもらう」（確かめる項目を決めて、順に確かめる回です）。第4回「頼み方のコツ」のコツ3「一度に頼みすぎない」も、ここで使います。

この回のノートブックも Google Colab で動かします。`extract_code`、`show_game`、サイコロ勝負のコードは、この回の中でも、もう一度実行します（この回だけで、上から順に動くようにしてあるためです）。Colab を初めて使う人は、教材1 第1部 第1回「Colab の使い方」を先に見ると、画面の見方が分かります（ここでは「セルの左にある実行ボタン（三角の印。見た目は変わることがあります）を押す」ことだけ分かれば足ります）。

## この回の流れ

動くゲームができると、「得点も付けたい」「もっと難しくしたい」「見た目もよくしたい」と、足したくなります。ここで、**全部を一度に頼む**と、どこで壊れたのか分からなくなります。この回では、**1回に1つだけ**足して、そのたびに確かめて、前の版を残しながら、ゲームを育てます。

1. **育て方の決まり**：足す前に決めること、足したあとにすること
2. **足していく**：第3回「最初のゲーム」のサイコロ勝負に、記録、難しさ、見た目を、1つずつ足す
3. **足しすぎ・壊れたとき**：前の版に戻る。足さない、という決め方
4. **例題**：次に足すものの頼みを書く、足したら壊れた所を見つける、AI が頼んでいない所まで変えていないか見る

この回の返事は、どれも**AI が返したという設定の例**です（実際に AI を呼んだものではありません。本物の返事は、AI やそのときごとに違います）。

## 準備：第2回の仕組みと、サイコロ勝負を用意する

第2回「道具の準備」で作った `extract_code`（返事からコードだけを取り出す仕組み）と `show_game`（コードを Colab の中で動かす仕組み）を用意します。次の2つのセルを、上から順に実行してください。**中身は分からなくて構いません。実行ボタンを押すだけです**。

```python
def extract_code(reply):
    """AI の返事から、HTML のコードだけを取り出す。見つからなければ空の文字を返す"""
    fence = "`" * 3
    parts = reply.split(fence)
    blocks = []
    # 囲みで区切ると、1番目、3番目…がコードブロックの中身になる
    for i in range(1, len(parts), 2):
        first_line, _, rest = parts[i].partition("\n")
        # 最初の行が「html」のような名前だけなら、その行は捨てる
        body = rest if "<" not in first_line else parts[i]
        blocks.append(body.strip())
    # 1. ページ全体（<!DOCTYPE や <html）が入ったコードブロック
    for body in blocks:
        if "<html" in body.lower() or "<!doctype" in body.lower():
            return body
    # 2. 囲みが無いとき：<!DOCTYPE（または <html）から </html> まで
    low = reply.lower()
    start = low.find("<!doctype")
    if start < 0:
        start = low.find("<html")
    if start >= 0:
        end = low.rfind("</html>")
        end = end + len("</html>") if end > start else len(reply)
        return reply[start:end].strip()
    # 3. ページの一部だけのとき：「<」を含む最初のコードブロック
    for body in blocks:
        if "<" in body:
            return body
    return ""
```

```python
import html
from IPython.display import HTML, display


def show_game(code, height=360):
    """HTML のコードを、ノートブックの中の小さな窓（iframe）で動かす"""
    if not code.strip():
        print("コードが見つかりません。AI の返事のコードを貼ってから、実行してください")
        return
    # iframe の中に入れるため、特殊な文字を置き換える
    inside = html.escape(code, quote=True)
    frame = (
        '<div><iframe srcdoc="' + inside + '" '
        'style="width: 100%; height: ' + str(height) + 'px; '
        'border: 2px solid #667; border-radius: 8px;"></iframe></div>'
    )
    display(HTML(frame))
```

次のセルは、育てるもとの、サイコロ勝負のコードです。第3回「最初のゲーム」と同じもので、「先に3勝した方が優勝」「同じ目は引き分け」「もう一度で初めから」のとおりに動きます。

```python
# AI が書いたという設定の、サイコロ勝負のコード（HTML と JavaScript）
DICE_GAME = """<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<title>サイコロ勝負</title>
<style>
  body { font-family: sans-serif; padding: 16px; }
  button { font-size: 16px; padding: 6px 14px; }
  .dice { font-size: 28px; }
  #message { font-size: 20px; font-weight: bold; min-height: 1.5em; }
</style>
</head>
<body>
<h2>サイコロ勝負</h2>
<p>あなたとコンピュータが、サイコロを1回ずつ振ります。大きい目を出した方が1勝です。先に<span id="goal">3</span>勝した方が優勝です。</p>
<button id="roll">サイコロを振る</button>
<button id="again">もう一度</button>
<p class="dice">あなた：<span id="me">-</span>　コンピュータ：<span id="cpu">-</span></p>
<p id="message"></p>
<p>あなた <span id="myWins">0</span> 勝 ／ コンピュータ <span id="cpuWins">0</span> 勝</p>
<script>
  var GOAL = 3;
  var FACES = ["", "⚀", "⚁", "⚂", "⚃", "⚄", "⚅"];
  var myWins, cpuWins, finished;

  function throwDice() {
    return Math.floor(Math.random() * 6) + 1;
  }

  function show() {
    document.getElementById("myWins").textContent = myWins;
    document.getElementById("cpuWins").textContent = cpuWins;
  }

  function start() {
    myWins = 0;
    cpuWins = 0;
    finished = false;
    document.getElementById("goal").textContent = GOAL;
    document.getElementById("me").textContent = "-";
    document.getElementById("cpu").textContent = "-";
    document.getElementById("message").textContent = "「サイコロを振る」を押してください";
    show();
  }

  document.getElementById("roll").onclick = function () {
    if (finished) return;
    var a = throwDice();
    var b = throwDice();
    document.getElementById("me").textContent = FACES[a] + " " + a;
    document.getElementById("cpu").textContent = FACES[b] + " " + b;
    var msg = document.getElementById("message");
    if (a > b) {
      myWins = myWins + 1;
      msg.textContent = "あなたの勝ち！";
    } else if (a < b) {
      cpuWins = cpuWins + 1;
      msg.textContent = "コンピュータの勝ち";
    } else {
      msg.textContent = "引き分け";
    }
    show();
    if (myWins >= GOAL) {
      msg.textContent = "優勝！ あなたが先に " + GOAL + " 勝しました";
      finished = true;
    } else if (cpuWins >= GOAL) {
      msg.textContent = "コンピュータの優勝です。もう一度、挑戦してみましょう";
      finished = true;
    }
  };

  document.getElementById("again").onclick = start;
  start();
</script>
</body>
</html>"""
```

最後に、返事の形を作る道具と、コードを置き換える道具を用意します。これも、実行するだけです。

```python
# 囲みの記号（バッククォート3つ）。教材のファイルの都合で、直接書かずに組み立てる
FENCE = "`" * 3


def make_reply(comment, code):
    """AI の返事の形（説明の文章 ＋ コードブロック）を作る"""
    return comment + "\n\n" + FENCE + "html\n" + code + "\n" + FENCE + "\n"


def make_variant(code, old, new):
    """コードの中の old を new に置き換えた、別の版を作る。old が見つからなければ止める"""
    if old not in code:
        raise ValueError("置き換えたい文字が、コードの中に見つかりません")
    return code.replace(old, new)
```

では、出発点の版を動かしてみます。ゲームが出ることを確かめてください。

```python
show_game(DICE_GAME, height=380)
```

## 育て方の決まり

ゲームを育てるときは、毎回、同じ流れを回します。

| 手順 | やること |
|---|---|
| 1. 足すものを1つ決める | 「記録を出す」のように、**1つ**。一言で言える大きさにする |
| 2. 今のコードを貼って頼む | 足してほしいことと、**変えないでほしいこと**を書く（第4回「頼み方のコツ」のコツ3） |
| 3. 前の版との違いを見る | 頼んでいない所まで変わっていないかを、見る（あとで見ます） |
| 4. 動かして確かめる | 足したものと、**前から動いていたもの**の両方を、第5回「動かして確かめ、直してもらう」の確かめ方の一覧で確かめる |
| 5. 名前を付けて残す | 確かめて、よければ、その版を**名前を付けて**取っておく |

5 が、この回の主役です。次の節で見ます。

## 前の版を残す、版に名前を付ける

AI に頼んで直してもらうと、ゲームのコードは**書き換わります**。書き換わった版が、前より悪くなっても、**前の版が手元に無ければ、戻れません**。そこで、動くことを確かめた版は、そのたびに残します。

名前は、あとで見て分かるように付けます。たとえば、次のような形です。

- `dice_v1_first.html`（第3回の、最初の版）
- `dice_v2_record.html`（記録を足した版）
- `dice_v3_level.html`（難しさを足した版）

**版の番号 ＋ 足したこと**、という形です。日本語の名前でもよいですが、英数字にしておくと、トラブルが少ないことがあります。

本物の残し方は、AI の返事のコードを、パソコンのメモ帳などに貼って、`.html` で終わる名前を付けて保存することです。保存したファイルは、ダブルクリックなどで、ブラウザで開くと、遊べます。名前の最後の `.html` や `.txt` の部分を**拡張子**といいます。開き方や、拡張子が画面に見えるかどうかは、パソコンによって違います。保存するときは、次の2つに気をつけます。

- 飾りのない文字だけのファイル（「テキスト」「標準テキスト」などと呼ばれる形）で保存する。文字の大きさや色を付けられる形で保存すると、ブラウザでゲームになりません
- 名前の最後が `.html` になっているかを見る。`dice_v2_record.html.txt` のように、後ろに `.txt` が付いてしまうことがあります

このノートブックでは、練習として、**版を名前で入れておく入れ物**と、**一覧を出す仕組み**を作ります。

```python
versions = {}      # 版の名前 → コード
version_log = []   # 版の記録（名前、足したこと）


def save_version(name, code, note):
    """動くことを確かめた版に、名前を付けて残す"""
    versions[name] = code
    version_log.append((name, note))


def list_versions():
    """残してある版の一覧を出す"""
    for name, note in version_log:
        print(name + "：" + note)


save_version("v1_first", DICE_GAME, "第3回の、最初のサイコロ勝負")
list_versions()
```

ノートブックの中の入れ物（`versions`）は、Colab の接続が切れると、中身が消えます（ページを閉じたときや、しばらく操作しなかったときなどに、接続は切れます）。この回の版は、上から実行し直せば作り直せますが、自分で AI に頼んで受け取った版は、作り直せません（セルに貼った文字は、ノートブックを保存すれば残ります）。Colab の画面の左にある「ファイル」の場所（見た目は変わることがあります）に置いたファイルも、接続が切れると消えます。本当に取っておきたい版は、上のように、**自分のパソコンに、ファイルにして保存**してください。

## 版の違いを見る道具

版を残すと、「前の版と、どこが違うか」を見られます。AI に頼んだとき、**頼んだ所だけが変わっているか**を見るのに使います。次のセルで、2つのコードの違う行だけを出す仕組みを作ります。

```python
import difflib


def show_diff(old, new):
    """2つのコードの違いを、行ごとに出す。「+」は足された行、「-」は消された行"""
    for line in difflib.unified_diff(old.splitlines(), new.splitlines(), lineterm="", n=0):
        if line.startswith(("---", "+++")):
            continue
        if line.startswith("@@"):
            print("...")
        else:
            print(line)


# 試しに、同じコードを比べる（違いが無いと、何も出ない）
show_diff(DICE_GAME, DICE_GAME)
print("（違いは、ありません）")
```

実行すると、何も出ずに、最後の1行だけが出ます。違うところがあれば、次のような行が出ます。

| 行の始まり | 意味 |
|---|---|
| `+` | 新しい版で、足された行 |
| `-` | 前の版にあって、新しい版で消された行 |
| `-` の行のすぐ後に `+` の行 | その行が、書き換えられた（`-` が前の形、`+` が新しい形） |
| `...` | ここで、コードの離れた場所に飛ぶ（違わない行は、出さずに飛ばす） |

## 1つ目を足す：記録

最初に足すのは、**記録**です。今は、「もう一度」を押すと、勝ち数が 0 に戻ります。それとは別に、「これまでに、何回優勝したか」を数えて、ゲームを何度か遊んだときの、通算の成績を出します。

頼みの文章は、第4回「頼み方のコツ」で見た、**足してほしいこと**と**変えないでほしいこと**を分ける形です。次のセルは、その形を作る道具です。

```python
def grow_request(add_lines, keep_lines):
    """「足してほしいこと」と「変えないでほしいこと」から、頼みの文章を作る"""
    text = "次のサイコロ勝負のゲームに、機能を足してください。\n"
    text += "（ここに、今のコードを貼る）\n\n"
    text += "足してほしいこと\n"
    for line in add_lines:
        text += "- " + line + "\n"
    text += "\n変えないでほしいこと\n"
    for line in keep_lines:
        text += "- " + line + "\n"
    text += "\n全体のコードを、最初から最後まで、1つのコードブロックで出してください。"
    return text


# 変えないでほしいこと（足すたびに、同じものを書く）
keep_rules = [
    "先に3勝した方が優勝。引き分けは勝ち数に数えない",
    "優勝が決まったら、「サイコロを振る」を押しても何も起きない",
    "「もう一度」のボタンで、勝ち数を 0 にして、初めからやり直せる",
    "画面の言葉は日本語のまま。知らせは、ページの中の文字で出す",
    "外のファイルや画像は使わず、HTML と JavaScript を1つのファイルにまとめる",
]

request_v2 = grow_request(
    ["優勝した回数を、あなたとコンピュータで別々に数えて、「これまでの優勝：あなた 〇 回 ／ コンピュータ 〇 回」とページの中に出す",
     "この回数は、「もう一度」を押しても 0 に戻さない（ページを開き直したときだけ、0 に戻ってよい）"],
    keep_rules,
)
print(request_v2)
```

**足してほしいこと**は、2行ありますが、どちらも「記録」という**1つのこと**の話です。「もう一度で戻さない」を書くのは、AI が、「もう一度」で全部を初めに戻してしまいがちなためです。**変えないでほしいこと**は、これまでに作った決めごとです。この一覧は、足すたびに、そのまま使い回せます。

この頼みの返事が、次のとおりだった、という設定です。

```python
# 記録を足した版。「もう一度」でも記録が残るように、記録の数は、ゲームを開いたときに 0 にして、「もう一度」では戻さない
V2_CODE = make_variant(
    DICE_GAME,
    '<p>あなた <span id="myWins">0</span> 勝 ／ コンピュータ <span id="cpuWins">0</span> 勝</p>\n',
    '<p>あなた <span id="myWins">0</span> 勝 ／ コンピュータ <span id="cpuWins">0</span> 勝</p>\n'
    '<p>これまでの優勝：あなた <span id="myTitles">0</span> 回 ／ コンピュータ <span id="cpuTitles">0</span> 回</p>\n',
)
V2_CODE = make_variant(
    V2_CODE,
    "  var myWins, cpuWins, finished;\n",
    "  var myWins, cpuWins, finished;\n  var myTitles = 0, cpuTitles = 0;   // 優勝の回数。「もう一度」では戻さない\n",
)
V2_CODE = make_variant(
    V2_CODE,
    '    document.getElementById("cpuWins").textContent = cpuWins;\n',
    '    document.getElementById("cpuWins").textContent = cpuWins;\n'
    '    document.getElementById("myTitles").textContent = myTitles;\n'
    '    document.getElementById("cpuTitles").textContent = cpuTitles;\n',
)
V2_CODE = make_variant(
    V2_CODE,
    '      msg.textContent = "優勝！ あなたが先に " + GOAL + " 勝しました";\n      finished = true;\n',
    '      msg.textContent = "優勝！ あなたが先に " + GOAL + " 勝しました";\n      finished = true;\n'
    '      myTitles = myTitles + 1;\n      show();\n',
)
V2_CODE = make_variant(
    V2_CODE,
    '      msg.textContent = "コンピュータの優勝です。もう一度、挑戦してみましょう";\n      finished = true;\n',
    '      msg.textContent = "コンピュータの優勝です。もう一度、挑戦してみましょう";\n      finished = true;\n'
    '      cpuTitles = cpuTitles + 1;\n      show();\n',
)

REPLY_V2 = make_reply("記録を足しました。全体のコードは、次のとおりです。", V2_CODE)
show_game(extract_code(REPLY_V2), height=420)
```

まず、**前の版との違い**を見ます。頼んだ所（記録）だけが変わっているか、確かめます。

```python
show_diff(DICE_GAME, extract_code(REPLY_V2))
```

`+` の行が、足された行です。「優勝の回数」（`myTitles`、`cpuTitles`）に関する行と、優勝したあとに画面を出し直す `show();` の行だけが増えていて、**勝ち数の数え方や、引き分けの所は、変わっていません**。読めなくても、「+ の行に、頼んでいないことが混ざっていなさそうか」を見るだけで構いません（第9回「AI が書いたコードを少し読む」で、コードの読み方を扱います）。

次に、動かして確かめます。第5回「動かして確かめ、直してもらう」の一覧から、次を試します。

1. 優勝まで遊ぶと、「これまでの優勝」が 1 増える（足したもの）
2. 「もう一度」を押しても、「これまでの優勝」が残る（頼んだ、大事な所）
3. 優勝のあとは振れない、引き分けは勝ち数が増えない（**前から動いていたもの**）

遊ぶのが大変なときは、設定の `var GOAL = 3;` の `3` を `1` にすると、1勝で優勝になるので、確かめやすくなります。次のセルは、v2 の設定だけを変えて出します（残す版は、3勝で優勝のままです）。

```python
# 確かめやすいように、1勝で優勝にした v2（試すだけ。残す版は変えない）
show_game(make_variant(extract_code(REPLY_V2), "var GOAL = 3;", "var GOAL = 1;"), height=420)
```

全部よければ、名前を付けて残します。

```python
save_version("v2_record", extract_code(REPLY_V2), "優勝の回数の記録を足した")
list_versions()
```

### やってみよう

上の `request_v2` の「足してほしいこと」を、自分の言葉に変えてみましょう。たとえば、「これまでの優勝」を、「通算の優勝」という言い方に変えてほしい、と書けます。次のセルの文字を変えて、実行してください（AI には、まだ送りません。頼みの文章が、どう組み立てられるかを見ます）。

```python
my_v2 = grow_request(
    ["優勝した回数を、「通算の優勝」として、ページの中に出す"],   # 自分の言葉に変えてみる
    keep_rules,
)
print(my_v2)
```

## 2つ目を足す：難しさ

次に足すのは、**難しさ**です。コンピュータの強さを、「かんたん」「ふつう」「むずかしい」から選べるようにします。足すときは、**今の版は、記録を足した v2_record**です。頼みの文章には、**v2 のコードを貼ります**（v1 ではありません）。

```python
request_v3 = grow_request(
    ["「かんたん」「ふつう」「むずかしい」から選べる、難しさの選択を、ページの中に出す",
     "「ふつう」は今までどおり。「むずかしい」は、コンピュータがサイコロを2回振って、大きい方の目を使う。「かんたん」は、2回振って、小さい方の目を使う"],
    keep_rules + ["「これまでの優勝」の記録と、その数え方（「もう一度」では 0 に戻さない）"],
)
print(request_v3)
```

「変えないでほしいこと」に、**前に足した記録**を足したことに注目してください。足すたびに、前に足したものも、「変えないで」の一覧に入れていきます。そうしないと、AI が、足している途中で、前に足したものを忘れたり、変えたりすることがあります。

返事は、次のとおりだった、という設定です。

```python
V3_CODE = make_variant(
    V2_CODE,
    '<button id="roll">サイコロを振る</button>\n',
    '<p>難しさ：<select id="level">'
    '<option value="easy">かんたん</option>'
    '<option value="normal" selected>ふつう</option>'
    '<option value="hard">むずかしい</option>'
    '</select></p>\n'
    '<button id="roll">サイコロを振る</button>\n',
)
V3_CODE = make_variant(
    V3_CODE,
    "  button { font-size: 16px; padding: 6px 14px; }\n",
    "  button { font-size: 16px; padding: 6px 14px; }\n  select { font-size: 16px; }\n",
)
V3_CODE = make_variant(
    V3_CODE,
    "  function show() {",
    "  // コンピュータの目。難しさに合わせて、2回振って、大きい方（むずかしい）か小さい方（かんたん）を使う\n"
    "  function cpuThrow() {\n"
    '    var level = document.getElementById("level").value;\n'
    "    var x = throwDice();\n"
    '    if (level === "hard") {\n'
    "      x = Math.max(x, throwDice());\n"
    '    } else if (level === "easy") {\n'
    "      x = Math.min(x, throwDice());\n"
    "    }\n"
    "    return x;\n"
    "  }\n\n"
    "  function show() {",
)
V3_CODE = make_variant(V3_CODE, "    var b = throwDice();\n", "    var b = cpuThrow();\n")

REPLY_V3 = make_reply("難しさの選択を足しました。全体のコードは、次のとおりです。", V3_CODE)
show_game(extract_code(REPLY_V3), height=460)
```

まず、前の版との違いを見ます。

```python
show_diff(versions["v2_record"], extract_code(REPLY_V3))
```

今度も、「難しさ」に関する行だけが、増えたり変わったりしています。`-    var b = throwDice();` のすぐ後の `+    var b = cpuThrow();` は、コンピュータの目の決め方が、難しさに合わせる形に**書き換えられた**行です。`cpuThrow` の所の最初の `+  }` のように、行の区切りが少しずれて見えることがありますが、違いを出す道具の並べ方の都合なので、気にしなくて構いません。

確かめるときは、足したもの（「むずかしい」にして遊ぶと、コンピュータが勝ちやすい。「かんたん」だと、あなたが勝ちやすい。サイコロは偶然なので、**何回か**遊びます。第5回の一覧の「5. 何回か繰り返す」です）に加えて、**前に足した記録**も、確かめます。優勝すると記録が増えるか、「もう一度」でも残るか、を、もう一度見ます。足したら前のものが壊れる、ということが、ここで起きやすいためです。

```python
save_version("v3_level", extract_code(REPLY_V3), "難しさの選択（かんたん・ふつう・むずかしい）を足した")
list_versions()
```

### やってみよう

「むずかしい」の強さを変えてみましょう。次のセルは、「むずかしい」のときに、2回ではなく**3回**振って、いちばん大きい目を使う版です。本当は AI に頼むところですが、ここでは、置き換えの道具で、1か所だけ書き換えて試します。実行して、「むずかしい」で遊び、さきほどより、コンピュータが強くなったかを見てみましょう。

```python
STRONG_CODE = make_variant(
    V3_CODE,
    "      x = Math.max(x, throwDice());\n",
    "      x = Math.max(x, throwDice(), throwDice());\n",
)
show_game(STRONG_CODE, height=460)
```

## 3つ目を足す：見た目

3つ目は、**見た目**です。勝ったときと負けたときで、メッセージの色を変えて、サイコロの目が出るときに、ぽんと動くようにします。音は使いません（AI に頼むと音のファイルを使うことがあり、1つのファイルで完結しなくなるためと、音が鳴ると困る場所があるためです）。

見た目は、「何を足したいか」が曖昧になりがちです。「かっこよくして」では、AI が、好きに決めてしまいます。**何を、どうしたいか**を、具体的に書きます。

```python
request_v4 = grow_request(
    ["勝ったときのメッセージは緑、負けたときは赤、引き分けは灰色の文字にする",
     "サイコロの目は、今より大きい文字にして、振るたびに、ぽんと出てくるような動き（CSS の動き）をつける"],
    keep_rules + ["難しさの選択と、その強さの違い", "「これまでの優勝」の記録"],
)
print(request_v4)
```

返事は、次のとおりだった、という設定です。

```python
V4_CODE = make_variant(
    V3_CODE,
    "  .dice { font-size: 28px; }\n",
    "  .dice { font-size: 36px; }\n"
    "  .dice span.pop { display: inline-block; animation: pop 0.3s; }\n"
    "  @keyframes pop { from { transform: scale(0.3) rotate(-40deg); } to { transform: scale(1) rotate(0deg); } }\n",
)
V4_CODE = make_variant(
    V4_CODE,
    "  #message { font-size: 20px; font-weight: bold; min-height: 1.5em; }\n",
    "  #message { font-size: 20px; font-weight: bold; min-height: 1.5em; }\n"
    "  #message.win { color: #1a7f37; }\n"
    "  #message.lose { color: #c62828; }\n"
    "  #message.draw { color: #666; }\n",
)
V4_CODE = make_variant(
    V4_CODE,
    "  function show() {",
    "  // サイコロの目を、ぽんと出す（動きを毎回やり直すために、いったん戻してから付け直す）\n"
    "  function popDice(id) {\n"
    "    var el = document.getElementById(id);\n"
    '    el.className = "";\n'
    "    void el.offsetWidth;\n"
    '    el.className = "pop";\n'
    "  }\n\n"
    "  function show() {",
)
V4_CODE = make_variant(
    V4_CODE,
    '    document.getElementById("cpu").textContent = FACES[b] + " " + b;\n',
    '    document.getElementById("cpu").textContent = FACES[b] + " " + b;\n    popDice("me");\n    popDice("cpu");\n',
)
V4_CODE = make_variant(
    V4_CODE, '      msg.textContent = "あなたの勝ち！";\n', '      msg.textContent = "あなたの勝ち！";\n      msg.className = "win";\n'
)
V4_CODE = make_variant(
    V4_CODE,
    '      msg.textContent = "コンピュータの勝ち";\n',
    '      msg.textContent = "コンピュータの勝ち";\n      msg.className = "lose";\n',
)
V4_CODE = make_variant(
    V4_CODE, '      msg.textContent = "引き分け";\n', '      msg.textContent = "引き分け";\n      msg.className = "draw";\n'
)
V4_CODE = make_variant(
    V4_CODE,
    '    document.getElementById("message").textContent = "「サイコロを振る」を押してください";\n',
    '    document.getElementById("message").className = "";\n'
    '    document.getElementById("message").textContent = "「サイコロを振る」を押してください";\n',
)

REPLY_V4 = make_reply("見た目を整えました。全体のコードは、次のとおりです。", V4_CODE)
show_game(extract_code(REPLY_V4), height=480)
```

違いを見て、確かめます。確かめる所は、足したもの（色、動き）と、**前に足したもの**（記録、難しさ）、**一番最初から動いていたもの**（優勝のあとは振れない、など）です。版が増えるほど、確かめる所も増えます。確かめることを、**確認表**にして、毎回同じ表で確かめると、楽です（第5回「動かして確かめ、直してもらう」で作りました）。

```python
show_diff(versions["v3_level"], extract_code(REPLY_V4))
```

```python
save_version("v4_look", extract_code(REPLY_V4), "勝ち負けの色と、サイコロの動きを足した")
list_versions()
```

これで、4つの版が並びました。**どの版でも、遊べる**ことが大切です。気に入らなければ、いつでも前の版に戻れます。

### やってみよう

メッセージの色を変えてみましょう。次のセルの `"#1a7f37"` が、勝ったときの緑です。`"blue"` や `"orange"` のような、色の名前に変えて、実行してください。

```python
my_look = make_variant(V4_CODE, "#1a7f37", "blue")   # 色を自分で選んでみる
show_game(my_look, height=480)
```

## 足しすぎ・壊れたとき

ここまで、うまくいく例を見ました。ここからは、うまくいかない場合です。

### 一度にたくさん頼むと

次の頼みは、さきほどの3つ（記録、難しさ、見た目）に、さらに3つを加えて、**一度に**頼んだものです。

```python
request_all = """次のサイコロ勝負のゲームに、次のことを全部足してください。
（ここに、今のコードを貼る）
- 優勝の回数の記録を出す
- 難しさを選べるようにする
- 見た目をかっこよくする
- 効果音も付ける
- 最高記録を、ブラウザに保存する
- 2人で遊べるモードを付ける"""
print(request_all)
```

こう頼むと、起きやすいことが3つあります。

- **どれかが抜ける**：6つのうち、1つか2つが、黙って抜けることがあります（第4回「頼み方のコツ」の返事 C のように）
- **前のものが壊れる**：足した所のせいで、前から動いていたものが、動かなくなります。しかも、**何が原因か**が、分かりにくくなります
- **動かないものが混ざる**：「効果音」は音のファイルを使う形で返ってくることがあり、「ブラウザへの保存」は、Colab の中で思ったとおりに残るか、確かめにくいものです。AI は、動くか確かめないまま、「できました」と返すことがあります

1つずつ足せば、**今回足したものが原因**だと、すぐ分かります。だから、**1つずつ**にします。

### 足したら、前のものが壊れた（例）

「1つずつ」頼んでも、前のものが壊れることはあります。記録を足してもらったとき、**別の返事**が返ってきた、という設定です。

```python
# 別の返事（記録は出るが…。どこがおかしいかは、遊んで探す。中身は見なくてよい）
BAD_V2 = make_variant(
    V2_CODE, "    finished = false;\n", "    finished = false;\n    myTitles = 0;\n    cpuTitles = 0;\n"
)
REPLY_BAD_V2 = make_reply("記録を足しました。全体のコードは、次のとおりです。", BAD_V2)

# 1勝で優勝になるように、設定だけ変えて、確かめやすくしてある
show_game(extract_code(make_variant(REPLY_BAD_V2, "var GOAL = 3;", "var GOAL = 1;")), height=420)
```

優勝を2回して、「もう一度」を挟んでみてください。何が起きるでしょうか。

「これまでの優勝」が、「もう一度」を押すたびに、**0 に戻ります**。頼んだのは、「もう一度でも戻さない」でした。ふつうに1回遊ぶだけでは、気づきません。確かめ方の一覧の「2. ルールを1つずつ見る」で、頼みに書いたことを1行ずつ見て、初めて見つかります。

こういうとき、**今の版（BAD_V2）を、頑張って直してもらう**方法のほかに、**前の版に戻って、頼み直す**方法があります。頼み直すときは、残してあった v1 のコードを貼って、`request_v2` をもう一度送ります（「もう一度で戻さない」を、目立つように書き足してもよいです）。

```python
# 前の版（v1）に戻って、遊んでみる。確かめた版が残っているので、いつでも戻れる
show_game(versions["v1_first"], height=380)
```

今の版を直してもらうときは、第5回「動かして確かめ、直してもらう」の、「何をしたら・何が起きて・本当はどうなってほしいか」で伝えます。

```python
report_bad = (
    "次のサイコロ勝負のゲームに、直してほしいところがあります。\n\n"
    "【何をしたら】「これまでの優勝」が 1 以上になったあとで、「もう一度」を押した\n"
    "【何が起きた】「これまでの優勝」が、0 に戻った\n"
    "【本当はどうなってほしいか】「もう一度」を押しても、「これまでの優勝」は残る。0 に戻るのは、ページを開き直したときだけ\n\n"
    "直してほしいことは、この1つだけです。それ以外の動きは、変えないでください。\n"
    "直した、全体のコードを、1つのコードブロックで、最初から最後まで出してください。\n\n"
    "（ここに、今のコードを貼る）"
)
print(report_bad)
```

直してもらったら、もう一度、**直した所と、前から動いていた所**を確かめて、よければ、名前を付けて残します。

### AI が、頼んでいない所まで変えることがある

もう1つ、気をつけたいことがあります。AI は、頼んでいない所まで、**黙って**変えることがあります。難しさを足してもらったときの、**別の返事**です。

```python
# 難しさを足した、別の返事（難しさは付いている。ほかに、変わった所が無いか、違いを見て探す）
CHANGED_V3 = make_variant(V3_CODE, "var GOAL = 3;", "var GOAL = 5;")
CHANGED_V3 = make_variant(CHANGED_V3, '"引き分け"', '"あいこ"')
REPLY_CHANGED = make_reply("難しさを足しました。全体のコードは、次のとおりです。", CHANGED_V3)

show_diff(versions["v2_record"], extract_code(REPLY_CHANGED))
```

遊んでいるだけだと、「あれ、勝つのが前より大変だな」と思う程度で、見過ごしがちです（説明の文の数も 5 に変わるので、おかしいと感じにくいのです）。**前の版との違い**を出すと、頼んでいない行（上の例では、2か所）が、見つかります。直してもらうなら、「頼んでいないのに、〇〇が変わっていた。元に戻してください」と、**見つけたとおりに**伝えます。

## 次に何を足すか、足さないか

足したい機能は、いくらでも思いつきます。**全部を足す必要は、ありません**。足す前に、次を考えます。

| 考えること | 目安 |
|---|---|
| 一言で言えるか | 「〇〇を足す」と、一言で言えないなら、**分ける**（記録と難しさは、別々に頼んだ） |
| 確かめられるか | 足したあとに、**自分で動かして確かめる**方法がある。確かめられないものは、足さない |
| ゲームの面白さが、増えるか | 足すこと自体が、目的になっていないか。足しても、遊びがよくならなければ、足さない |
| 外のファイルや、保存が要らないか | 音・画像・ブラウザへの保存などは、この教材のやり方では、うまく動かなかったり、確かめにくかったりする。この教材では、足さないでおく |
| 説明が、短く保てるか | ルールを、3行くらいで説明できなくなったら、**足しすぎ**のしるし |

「やめておく」「足さない」と決めるのも、育て方の一部です。上の「足しすぎ」のしるしが出たら、一度、遊ぶ人の気持ちになって、**今の版で十分か**を考えます。今の版を、v4 など、名前を付けて残して、そこで**いったん完成**にしてもよいのです。

## 例題

### 問1（次に足すものの頼みを書く）

v4 のサイコロ勝負に、**もう1つ**足すとしたら、何を足しますか。たとえば、「連勝（続けて勝った回数）を出す」「サイコロを振った回数を出す」などです。足すものを**1つ**決めて、`grow_request` の形で、頼みの文章を作ってください。「変えないでほしいこと」には、これまでに足したもの（記録、難しさ、見た目）も入れます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：

```text
サイコロ勝負のゲームに、機能をもう1つ足したいです。足してほしいことと、変えないでほしいことを書いて、AI に頼もうとしています。
答えは言わずに、「足してほしいこと」を、1つに絞るための質問を、2つだけください。
```

### 問2（頼みの文章と、動きを見比べる）

v4 に「連勝（続けて勝った回数）を出す」を足してもらった、という設定です。頼みの文章の「足してほしいこと」は、次のとおりです。

```python
streak_rules = [
    "続けて勝った回数を、「連勝：〇」として、ページの中に出す",
    "勝ったら 1 増える。負けたら 0 に戻る。引き分けのときは、変えない",
    "「もう一度」を押したときも、0 に戻る",
]
for rule in streak_rules:
    print("- " + rule)
```

次の返事は、この頼みと、**違う動きが1つ**あります。遊んで見つけて、**何をしたら・何が起きて・本当はどうなってほしいか**を、`#` の行に書いてください（ヒント：頼みを**1行ずつ**、実際に試します。偶然で決まる場面は、出るまで何回か振ります）。

```python
# 連勝を足した、例の返事（中身は見なくてよい）
STREAK = make_variant(
    V4_CODE,
    '<p>あなた <span id="myWins">0</span> 勝',
    '<p>連勝：<span id="streak">0</span></p>\n<p>あなた <span id="myWins">0</span> 勝',
)
STREAK = make_variant(STREAK, "  var myWins, cpuWins, finished;\n", "  var myWins, cpuWins, finished;\n  var streak = 0;\n")
STREAK = make_variant(STREAK, "    finished = false;\n", "    finished = false;\n    streak = 0;\n")
STREAK = make_variant(
    STREAK, '      msg.className = "draw";\n', '      msg.className = "draw";\n      streak = 0;\n'
)
STREAK = make_variant(
    STREAK,
    '    document.getElementById("cpuWins").textContent = cpuWins;\n',
    '    document.getElementById("cpuWins").textContent = cpuWins;\n'
    '    document.getElementById("streak").textContent = streak;\n',
)
STREAK = make_variant(
    STREAK, '      msg.className = "win";\n', '      msg.className = "win";\n      streak = streak + 1;\n'
)
STREAK = make_variant(
    STREAK, '      msg.className = "lose";\n', '      msg.className = "lose";\n      streak = 0;\n'
)
REPLY_STREAK = make_reply("連勝を足しました。全体のコードは、次のとおりです。", STREAK)

show_game(extract_code(REPLY_STREAK), height=480)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：

```text
サイコロ勝負に「連勝」を足してもらったゲームを、確かめています。連勝は、続けて勝った回数です。
答えは言わずに、連勝の数え方で、間違いが出やすい場面を、ヒントとして2つだけください。
```

### 問3（頼んでいない所まで変わっていないか、見る）

次は、問2とは別の依頼で、「サイコロを振った回数を出す」を足してもらった、という設定です。前の版（v4）との違いを出して、**頼んでいないのに変わった行**があるか、探してください。あったら、`#` の行に、書きます。

```python
# 「振った回数」を足した、例の返事（中身は見なくてよい）
COUNT = make_variant(
    V4_CODE,
    '<p>あなた <span id="myWins">0</span> 勝',
    '<p>サイコロを振った回数：<span id="rolls">0</span></p>\n<p>あなた <span id="myWins">0</span> 勝',
)
COUNT = make_variant(COUNT, "  var myWins, cpuWins, finished;\n", "  var myWins, cpuWins, finished;\n  var rolls = 0;\n")
COUNT = make_variant(
    COUNT,
    '    document.getElementById("cpuWins").textContent = cpuWins;\n',
    '    document.getElementById("cpuWins").textContent = cpuWins;\n'
    '    document.getElementById("rolls").textContent = rolls;\n',
)
COUNT = make_variant(COUNT, "    var a = throwDice();\n", "    rolls = rolls + 1;\n    var a = throwDice();\n")
COUNT = make_variant(COUNT, "Math.random() * 6) + 1", "Math.random() * 5) + 2")
REPLY_COUNT = make_reply("振った回数を足しました。全体のコードは、次のとおりです。", COUNT)

show_diff(V4_CODE, extract_code(REPLY_COUNT))
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：

```text
AI にゲームのコードを直してもらったあと、前の版との違いの行を見ています。コードは読めません。
答えは言わずに、「頼んだことと関係なさそうな行」を見つけるコツを、ヒントとして2つだけください。
```

## この回のポイント

- 機能は、**1回に1つ**足す。足したら、足した所と、**前から動いていた所**の両方を、確かめる。足すたびに、「変えないでほしいこと」の一覧も、育てていく
- 確かめて動いた版は、**名前を付けて残す**（版の番号 ＋ 足したこと）。壊れたら、前の版に戻れる。前の版との**違い**を見ると、頼んでいない所が変わっていないかも分かる
- 足しすぎない。外のファイルや保存が要るもの、確かめられないもの、説明が長くなるものは、足さずに、いったん完成にしてよい

## 解答

### 問1の解答

答えは人によって違います。例を1つ見せます。

```python
request_streak = grow_request(
    ["続けて勝った回数（連勝）を、「連勝：〇」として、ページの中に出す",
     "引き分けのときは、連勝を変えない。負けたときは 0 に戻す。「もう一度」を押したときも 0 に戻す"],
    keep_rules + ["「これまでの優勝」の記録（「もう一度」では 0 に戻さない）",
                  "難しさの選択と、その強さの違い",
                  "勝ち負けの色と、サイコロの動き"],
)
print(request_streak)
```

見るところは、次の3つです。「足してほしいこと」が、**1つのこと**（連勝）の話になっているか。**引き分けのとき**のように、迷いそうな場面を、頼みに書いたか。「変えないでほしいこと」に、**これまでに足したもの**が、全部入っているか。

### 問2の解答

**引き分けのとき、連勝が 0 に戻ります**。頼んだのは、「引き分けのときは、変えない」でした。たとえば、2連勝したあとに引き分けが出ると、連勝が 2 から 0 になります。AI への伝え方の例です。

```python
# 何をしたら：2回続けて勝って、連勝が 2 になったあと、引き分け（同じ目）が出た
# 何が起きた：連勝が 2 から 0 に戻った
# どうなってほしいか：引き分けのときは、連勝を変えない（2 のまま）。次に勝ったら 3 になる
```

この間違いは、ふつうに遊ぶだけでは、なかなか見つかりません。頼みの文章を**1行ずつ**見て（確かめ方の一覧の「2. ルールを1つずつ見る」）、「引き分けのとき」という**端っこ**を、連勝が付いた状態で試すと、見つかります（「3. 端っこのときを試す」です）。引き分けは偶然なので、出るまで何回か繰り返します。

もう1つのルール（「もう一度」で 0 に戻る）は、正しく動いています。

### 問3の解答

頼んでいないのに変わった行は、サイコロの目を決める行です。

```python
# 変わっていた行：
#   -    return Math.floor(Math.random() * 6) + 1;
#   +    return Math.floor(Math.random() * 5) + 2;
# 起きること：サイコロの目が、1 ではなく 2 から 6 までになる（1 が出なくなった）。
# 頼んだのは、「振った回数を出す」だけなので、これは頼んでいない変更
# 伝え方：「頼んでいないのに、サイコロの目を決める行が変わっていた。元に戻してください」
```

「振った回数」を足すための行は、`rolls` が付いた行です。それ以外の行が変わっていたら、頼んでいない変更の疑いがあります。遊んでいるだけでは、「1 が出ない」ことには、なかなか気づきません。**違いを出して見る**と、見つけられます。

もっと知りたい人は、教材13「Git と GitHub」第5回「変更の記録と戻し方」で、版を残して前の版に戻すことを、Git という道具で行うやり方を扱います。

次の回：第7回「アクションゲーム」
