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

# 教材3「AI と作る」第7回　アクションゲーム

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/3_make_with_ai/07_action_game.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- キーで動かす、時間とともに動くゲームを、AI に頼んで作ってもらえる（頼み方の注意点が分かる）
- 「キーの受け取り」「時間で動く」「当たり判定」「速さの調整」が、ゲームの中でどう効いているかを、動かして確かめられる
- 動かし方の不具合（キーが効かない、画面が動く、壁を抜ける、など）を、第5回の考え方で伝えて、直してもらえる

## 先に済ませておく回

教材3 第5回「動かして確かめ、直してもらう」（確かめ方の一覧と、伝え方の3つを使います）。第6回「ゲームを育てる」の、版を残す、違いを見る、の考え方も使います。ここでは案内だけで、一から説明し直しません。

この回のノートブックも Google Colab で動かします。`extract_code`、`show_game` などの道具は、この回の中でも、もう一度実行します（この回だけで、上から順に動くようにしてあるためです）。Colab を初めて使う人は、教材1 第1部 第1回「Colab の使い方」を先に見ると、画面の見方が分かります（ここでは「セルの左にある実行ボタン（三角の印。見た目は変わることがあります）を押す」ことだけ分かれば足ります）。

## この回の流れ

第3回から育ててきたサイコロ勝負は、ボタンを押すと、1回ずつ進みました。この回のゲームは違います。**何も押さなくても、画面の中のものが勝手に動き続け**、遊ぶ人は**キー**で、自分の持ち物を動かします。落ちてくる実を受け止めて、岩をよける、というような、よくある形の、**アクションゲーム**です。

1. **準備**：道具を用意して、先に注意すること（クリックしてからでないとキーが効かない、など）を知る
2. **頼んで、動かす**：頼みの文章を見て、返事の例のゲームを遊ぶ
3. **中で効いている4つの仕組み**：キー、時間、当たり判定、調整。動かして確かめる
4. **スマホのタッチ**：扱うか、断るか
5. **うまく動かないとき**：第5回の考え方の応用
6. **実例**：次に足すものを決めて、頼み直す
7. **例題**：値を変える、不具合を伝える、次に足す機能を頼む

この回の返事は、どれも**AI が返したという設定の例**です（実際に AI を呼んだものではありません。本物の返事は、AI やそのときごとに違います）。

## 準備：道具を用意する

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

次は、返事の形を作る道具、コードの一部を置き換えて別の版を作る道具、違いを出す道具です。第6回「ゲームを育てる」で使ったものと同じです。これも、実行するだけです。違いの出力の読み方（`+`、`-`、`...`）は、第6回の表を見てください。

```python
import difflib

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


def show_diff(old, new):
    """2つのコードの違いを、行ごとに出す。「+」は足された行、「-」は消された行"""
    for line in difflib.unified_diff(old.splitlines(), new.splitlines(), lineterm="", n=0):
        if line.startswith(("---", "+++")):
            continue
        if line.startswith("@@"):
            print("...")
        else:
            print(line)
```

## キーで動かすゲームで、先に知っておくこと

キーで動かすゲームには、これまでのゲームに無かった、注意が2つあります。

| 注意 | どういうことか | 対処 |
|---|---|---|
| **先に、ゲームの枠の中をクリックする** | Colab の出力の窓は、クリックして**選んだ状態**にしないと、キーの入力が届きません。選んでいないと、キーを押しても何も起きません | 遊ぶ前に、ゲームの枠の中を**1回クリック**する。この回のゲームは、ゲームの画面をクリックすると、そのまま始まる（スペースキーでも始まる） |
| **矢印キーやスペースで、ページが動いてしまう** | ブラウザは、矢印キーやスペースキーを「ページを上下にスクロールする」操作にも使います。ゲームで使うと、ゲームと一緒に、ノートブックのページまで動いてしまうことがあります | AI に「矢印キーとスペースキーを押したとき、ページが動かないようにしてください」と頼む（プログラムの用語では `preventDefault` といいます。名前は覚えなくて構いません） |

この2つは、AI が作ったゲームでも、うっかり抜けていることがあります。**頼みの文章に、書いておく**のが、いちばん確実です。

## 頼む：アクションゲームの頼みの文章

第1回で見た、頼みの4つの要素（どこで動かすか・何をするか・ルール・自分の状況）で書きます。今回は、「ルール」に、**キー・時間・当たり判定**の決めごとを入れるのが、ポイントです。次のセルは、頼みの文章を組み立てて出します。

```python
request_action = """Colab のノートブックの中で動かす、ブラウザのゲームを作ってください。
外のファイルや画像は使わず、HTML と JavaScript を1つのファイルにまとめてください（canvas で絵を描いてください）。

【ゲーム】
かごを左右に動かして、落ちてくる実を受け止める、アクションゲームです。落ちてくる岩に当たってはいけません。

【ルール】
- 操作：左右の矢印キー（A キーと D キーでも）でかごが動く。かごは画面の外に出ない
- 矢印キーとスペースキーを押したとき、ページが動かないようにする
- スペースキーか、ゲーム画面のクリックで、ゲームが始まる
- 実を受け止めたら 1 点。岩に当たったらライフが 1 減る。ライフは 3 つで、0 になったら、ゲームオーバー
- ゲームオーバーのあと、スペースキーかクリックで、もう一度遊べる
- 実も岩も、一定の時間ごとに、上のランダムな位置から落ちてくる
- 動きは「1秒あたりに進む量」で決めて、パソコンによって速さが変わらないようにする
- 遊んでいる時間が長くなるほど、落ちてくる速さが少しずつ上がる（上がる量には上限を付ける）
- 速さ、落ちてくる間隔、ライフの数は、ファイルの先頭の「設定」の所にまとめて、あとから変えやすくする
- 画面の言葉は日本語。知らせは alert ではなく、画面の中の文字で出す

【私の状況】
プログラミングは初心者です。コードを、最初から最後まで、1つのコードブロックで出してください。
"""
print(request_action)
```

見てほしいのは、次の3つです。

- ルールが**箇条書き**で、1行に1つのことだけが書いてあること（第4回「頼み方のコツ」の、あいまいさを減らす、です）
- 「**1秒あたり**に進む量」と書いたこと。理由は、あとの「時間で動く」の節で分かります
- 「設定の所にまとめて」と書いたこと。あとから、**自分で値を変えて**、難しさを調整できるようにするためです

2行目の canvas（キャンバス）は、ブラウザの中で、絵を描くための場所の名前です。動く絵を描くゲームでは、よく使われます。

次のセルは、この頼みに、AI が返したという設定の、例の返事です。中身（コード）は、見なくて構いません。この回では、これを動かして、確かめます。

```python
# AI が書いたという設定の、アクションゲームのコード（HTML と JavaScript）
ACTION_GAME = """<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<title>みかんキャッチ</title>
<style>
  body { font-family: sans-serif; margin: 0; padding: 8px; }
  #info { font-size: 14px; text-align: center; margin: 2px 0 6px; }
  canvas { display: block; margin: 0 auto; max-width: 100%; background: #eef6ff;
           border: 2px solid #667; border-radius: 8px; outline: none; }
</style>
</head>
<body>
<p id="info">左右の矢印キー（A・D でも）で動く。下の枠をクリックすると始まる（スペースキーでも始まる）</p>
<canvas id="screen" width="480" height="320" tabindex="0"></canvas>
<script>
  // ===== 設定（ここの数字を変えると、ゲームの難しさが変わる） =====
  var CONFIG = {
    playerSpeed: 300,   // かごの速さ（1秒に進む量）
    fallSpeed: 120,     // 落ちてくる速さの、最初の値（1秒に進む量）
    speedUp: 4,         // 1秒たつごとに、落ちる速さに足す量
    maxFallSpeed: 360,  // 落ちる速さの上限
    spawnEvery: 0.8,    // 新しいものが出る間隔（秒）
    rockRatio: 0.3,     // 出るもののうち、岩の割合（0.3 なら 3 割）
    lives: 3,           // ライフの数
    hitPad: 0           // 当たり判定を、内側に縮める量（プラスで甘く、マイナスで厳しく）
  };
  var DEBUG = false;    // true にすると、当たり判定の枠を赤い線で出す
  // ==================================================================

  var canvas = document.getElementById("screen");
  var ctx = canvas.getContext("2d");
  var W = canvas.width, H = canvas.height;
  var state = "ready";   // ready（開始前）／ playing（遊んでいる）／ over（ゲームオーバー）
  var player, items, score, lives, elapsed, spawnTimer;
  var best = 0;
  var keys = {};
  var lastTime = null;

  function resetGame() {
    player = { x: W / 2 - 30, y: H - 36, w: 60, h: 20 };
    items = [];
    score = 0;
    lives = CONFIG.lives;
    elapsed = 0;
    spawnTimer = 0;
  }

  function startGame() {
    resetGame();
    state = "playing";
    window.focus();
    canvas.focus();
  }

  // ----- キーの受け取り -----
  var GAME_KEYS = ["ArrowLeft", "ArrowRight", "ArrowUp", "ArrowDown", " ", "Enter"];
  document.addEventListener("keydown", function (e) {
    if (GAME_KEYS.indexOf(e.key) >= 0) e.preventDefault();   // ページが動かないようにする
    keys[e.key] = true;
    if ((e.key === " " || e.key === "Enter") && state !== "playing") startGame();
  });
  document.addEventListener("keyup", function (e) {
    keys[e.key] = false;
  });
  window.addEventListener("blur", function () { keys = {}; });
  canvas.addEventListener("pointerdown", function () {
    if (state !== "playing") startGame();
  });

  function direction() {
    var left = keys["ArrowLeft"] || keys["a"] || keys["A"];
    var right = keys["ArrowRight"] || keys["d"] || keys["D"];
    return (right ? 1 : 0) - (left ? 1 : 0);
  }

  // ----- 当たり判定（2つの四角が重なっているか） -----
  function isHit(a, b) {
    var p = CONFIG.hitPad;
    return a.x + p < b.x + b.w - p && b.x + p < a.x + a.w - p &&
           a.y + p < b.y + b.h - p && b.y + p < a.y + a.h - p;
  }

  function currentFallSpeed() {
    return Math.min(CONFIG.fallSpeed + CONFIG.speedUp * elapsed, CONFIG.maxFallSpeed);
  }

  function spawnItem() {
    var kind = Math.random() < CONFIG.rockRatio ? "rock" : "fruit";
    items.push({ x: Math.random() * (W - 24), y: -24, w: 24, h: 24, kind: kind });
  }

  // ----- 1コマ分の更新（dt は、前のコマからの経過秒） -----
  function update(dt) {
    elapsed += dt;
    player.x += direction() * CONFIG.playerSpeed * dt;
    if (player.x < 0) player.x = 0;
    if (player.x > W - player.w) player.x = W - player.w;

    spawnTimer += dt;
    while (spawnTimer >= CONFIG.spawnEvery) {
      spawnTimer -= CONFIG.spawnEvery;
      spawnItem();
    }

    for (var i = items.length - 1; i >= 0; i--) {
      var it = items[i];
      it.y += currentFallSpeed() * dt;
      if (isHit(player, it)) {
        if (it.kind === "fruit") { score = score + 1; } else { lives = lives - 1; }
        items.splice(i, 1);
      } else if (it.y > H) {
        items.splice(i, 1);
      }
    }
    if (lives <= 0) {
      state = "over";
      if (score > best) best = score;
    }
  }

  // ----- 絵を描く -----
  function outline(r) {
    ctx.strokeStyle = "red";
    ctx.lineWidth = 1;
    ctx.strokeRect(r.x, r.y, r.w, r.h);
  }

  function draw() {
    ctx.clearRect(0, 0, W, H);
    for (var i = 0; i < items.length; i++) {
      var it = items[i];
      if (it.kind === "fruit") {
        ctx.fillStyle = "#f59e0b";
        ctx.beginPath();
        ctx.arc(it.x + it.w / 2, it.y + it.h / 2, it.w / 2, 0, Math.PI * 2);
        ctx.fill();
      } else {
        ctx.fillStyle = "#6b7280";
        ctx.fillRect(it.x, it.y, it.w, it.h);
      }
      if (DEBUG) outline(it);
    }
    ctx.fillStyle = "#2563eb";
    ctx.fillRect(player.x, player.y, player.w, player.h);
    if (DEBUG) outline(player);

    var hearts = "";
    for (var k = 0; k < lives; k++) hearts += "♥";
    ctx.fillStyle = "#223";
    ctx.font = "16px sans-serif";
    ctx.textAlign = "left";
    ctx.fillText("得点 " + score + "　最高 " + best, 10, 22);
    ctx.textAlign = "right";
    ctx.fillText("ライフ " + hearts, W - 10, 22);

    if (state !== "playing") {
      ctx.fillStyle = "rgba(255, 255, 255, 0.8)";
      ctx.fillRect(0, 90, W, 120);
      ctx.fillStyle = "#223";
      ctx.textAlign = "center";
      ctx.font = "bold 24px sans-serif";
      ctx.fillText(state === "over" ? "ゲームオーバー　得点 " + score : "みかんキャッチ", W / 2, 140);
      ctx.font = "16px sans-serif";
      ctx.fillText("スペースキーか、クリックで始まります", W / 2, 175);
    }
  }

  // ----- 時間で動かす：画面を描き直すたびに、経過時間 dt を使って更新する -----
  function loop(now) {
    if (lastTime === null) lastTime = now;
    var dt = Math.min((now - lastTime) / 1000, 0.05);   // 止まっていた後に、飛びすぎないよう上限
    lastTime = now;
    if (state === "playing") update(dt);
    draw();
    requestAnimationFrame(loop);
  }

  resetGame();
  requestAnimationFrame(loop);
</script>
</body>
</html>"""

REPLY_ACTION = make_reply(
    "かごで実を受け止めて、岩をよけるゲームを作りました。全体のコードは、次のとおりです。",
    ACTION_GAME,
)
print("返事の最初の部分：")
print(REPLY_ACTION[:60])
```

ここまでで、ゲームの部品が用意できました。次の節で、遊びます。

## 動かして、確かめる

ゲームを出します。**最初に、ゲームの枠の中を1回クリック**してください。クリックで、ゲームが始まります（キーが届くようになるのも、このクリックのおかげです）。左右の矢印キー（または A・D キー）で、かごが動きます。

```python
show_game(extract_code(REPLY_ACTION), height=440)
```

第5回「動かして確かめ、直してもらう」の確かめ方の一覧に、このゲームの確かめ方を当てはめます。

| 確かめ方（第5回の一覧） | このゲームでは |
|---|---|
| 1. ふつうに遊ぶ | クリックして始めて、実を5個くらい受け止める |
| 2. ルールを1つずつ見る | 頼みの文章の箇条書きを、**1行ずつ**。実で 1 点、岩でライフが減る、ライフ 0 でゲームオーバー、など |
| 3. 端っこのときを試す | かごを、**画面の左端・右端**にぶつけ続ける。ライフが 0 になった**あと**に、キーを押す。ゲームオーバーのあとに、もう一度遊ぶ |
| 4. 初めからやり直す | ゲームオーバーのあとにスペース（またはクリック）で、得点とライフが初めに戻るか。最高点だけは残る |
| 5. 何回か繰り返す | 実も岩も、出る場所は偶然。1回で「動いた」と決めず、何回か遊ぶ |
| 6. 前に動いていたところを見直す | 直してもらったあとは、直した所以外（左右の動き、数え方）も、もう一度見る |
| 7. ブラウザのエラーを見る | 画面に出ない失敗が無いか。コンソールの開き方は、第5回「ブラウザのエラーを見る」の節 |

このゲームは、**止まらずに動き続ける**ので、今までと違う確かめが、1つ増えます。**手を止めたら、どうなるか**です。キーを押さずに、見ているだけでも、実と岩は落ちてきます。ライフが減っていって、ゲームオーバーになります。これが、「時間で動く」ゲームの、基本の形です。

### やってみよう

遊びながら、次を確かめてください。

- かごを、左端いっぱいまで動かして、キーを押し続ける。かごは、画面の外に出ますか
- キーを離すと、かごは止まりますか。左右のキーを**同時に**押すと、どうなりますか
- 遊んでいる時間が長くなると、落ちてくる速さは、どう変わりますか（ずっと遊んで、確かめます）
- ゲームオーバーのあと、もう一度遊んだら、最高点は残っていますか

## 中で効いている4つの仕組み

ここからは、さっきのゲームの中で、**何が動いているのか**を、見ていきます。コードは、全部は読みません（読み方は、第9回「AI が書いたコードを少し読む」で扱います）。**4つの仕組みの名前と、確かめ方**が分かれば足ります。AI に頼むときも、直してもらうときも、この名前が使えます。

### 仕組み1：キーの受け取り

ゲームは、ブラウザから、「**いま、このキーが押された**」「**このキーが離された**」という知らせを受け取ります。ゲームの中の、`keys` という入れ物に、「いま押されているキー」を覚えておき、コマ（画面の描き直しの1回分。次の仕組み2で説明します）ごとに、それを見て、かごを動かします。

```text
キーが押された（keydown） → 入れ物に「押されている」と書く
キーが離された（keyup）   → 入れ物に「押されていない」と書く
コマごとに                → 入れ物を見て、かごを動かす
```

「押された」と「離された」の**両方**を受け取るのが、大事なところです。片方が抜けると、不具合になります（あとの節で見ます）。

あと、**ページが動かないようにする**行（`preventDefault`）も、この仕組みの一部です。頼みの文章に書いたので、ゲームの中で、矢印キーを押しても、ページはスクロールしません。

### 仕組み2：時間で動く（requestAnimationFrame と、1秒あたり）

ボタンのゲームは、ボタンを押したときだけ、動きました。アクションゲームは、**画面を描き直す、を、1秒に何十回も繰り返す**ことで、動いているように見せます。この1回1回を**コマ**といいます。

ブラウザには、「**次のコマの描き直しの前に、これを呼んでください**」と頼む仕組みがあって、`requestAnimationFrame`（リクエスト・アニメーション・フレーム）といいます。ゲームは、これを使って、コマごとに、同じ処理（キーを見る、動かす、当たりを調べる、描く）を、繰り返します。名前は覚えなくて構いません。AI に頼むときは、「**`requestAnimationFrame` で、時間とともに動かして**」と書いても、「**画面を描き直し続けて、動かして**」と書いても、通じます。

ここで、**大事な落とし穴**があります。1秒に何コマ描き直すかは、**パソコンやスマホによって違います**（1秒に 60 回の画面もあれば、144 回の画面もあります）。「**1コマごとに、5 進む**」と決めると、描き直しの回数が多い画面ほど、速く動いてしまいます。そこで、頼みの文章に、「**1秒あたりに進む量**で決めて」と書きました。ゲームは、コマごとに、「前のコマから、何秒たったか」（`dt` と呼ばれることが多いです）を調べて、「1秒あたりの量 × dt」だけ、動かします。

違いを、数で見てみましょう。次のセルは、画面の描き直しの回数が違うパソコンで、**1秒たったあと、どこまで動いたか**を、2つの決め方で計算します（ノートブックの Python で、計算するだけです。中身は、分からなくて構いません）。

```python
def move_per_frame(fps, step=5):
    """「1コマごとに step 進む」と決めたとき、1秒で進む量"""
    return fps * step


def move_by_time(fps, speed=300):
    """「1秒あたり speed 進む」と決めて、コマごとに「speed × 経過秒」進むとき、1秒で進む量"""
    dt = 1 / fps               # 1コマにかかる時間（秒）
    total = 0
    for _ in range(fps):       # 1秒の間のコマの数だけ繰り返す
        total = total + speed * dt
    return round(total)


print("1秒の描き直しの回数 ／ 1コマごとに決めた場合 ／ 1秒あたりで決めた場合")
for fps in (30, 60, 144):
    print(fps, "回", move_per_frame(fps), move_by_time(fps))
```

「1コマごと」は、30 回の画面では 150、144 回の画面では 720 と、**画面によって、4倍以上違います**。「1秒あたり」は、どの画面でも、300 です。アクションゲームの頼みでは、**動きの速さは、必ず「1秒あたり」で決めてもらう**、と覚えておいてください。

もう1つ、ゲームの `loop` には、`Math.min(..., 0.05)` という行があります。ブラウザが、別のタブを見ている間などに止まって、戻ったときに、「前のコマから、何十秒もたった」と数えると、かごや実が、**一気に飛んで**しまいます。そこで、1コマで進める時間に、上限（0.05 秒）を付けています。

### 仕組み3：当たり判定

「かごが実を受け止めた」「岩に当たった」は、どうやって決めているのでしょう。実は、**見た目の絵**ではなく、**四角い枠どうしが、重なっているか**で、決めています。これを**当たり判定**といいます。丸い実も、見えない四角い枠で、調べられています。

枠が見えるようにした版を、動かしてみます。ゲームの先頭の `var DEBUG = false;` を `true` にすると、赤い線で、枠が出ます（`make_variant` で、その1か所だけを置き換えます）。

```python
DEBUG_GAME = make_variant(ACTION_GAME, "var DEBUG = false;", "var DEBUG = true;")
show_diff(ACTION_GAME, DEBUG_GAME)
show_game(DEBUG_GAME, height=440)
```

違いは、`false` を `true` にした、1行だけです。遊ぶと、かごも、実も、岩も、**四角い赤い枠**が付いています。枠が少しでも重なった瞬間が、「当たった」です。丸い実の、四角の**角の所**は、絵が無いのに、当たったことになります。簡単なゲームでは、よくあるやり方です。

当たり判定は、遊びやすさを大きく変えます。設定の `hitPad` で、枠を**内側に縮める**と、甘くなります（ぎりぎりでは当たらない）。逆に、マイナスにすると、枠が広がって、厳しくなります。甘い・厳しいは、**岩**に当たるかどうかで見た言い方です。

```python
# hitPad を 6 にして、判定を甘くした版（枠は同じように出す）
SOFT_GAME = make_variant(DEBUG_GAME, "hitPad: 0 ", "hitPad: 6 ")
show_game(SOFT_GAME, height=440)
```

赤い枠は、元の大きさのまま出ます。本当の当たり判定は、その枠より、上下左右に 6 ずつ内側です。そのため、赤い枠どうしが少し重なっても、当たらない場面が出ます（岩が、かごに触れたように見えても、ライフが減りません）。**遊ぶ人は、ぎりぎりで当たらないと、うれしい**ので、少し甘い判定の方が、遊びやすいゲームになることが多いです。ただし、このゲームの `hitPad` は、**実にも同じように効きます**。大きくすると、岩をよけやすくなる代わりに、かごの端をかすめた実は、取れなくなります。

### 仕組み4：速さ・難しさの調整

ゲームの難しさは、**数字**で決まっています。先頭の `CONFIG`（設定）が、その数字の一覧です。

| 設定 | 意味 | 大きくすると |
|---|---|---|
| `playerSpeed` | かごの速さ | 動きやすい（簡単に） |
| `fallSpeed` | 落ちる速さの最初の値 | 最初から速い（難しく） |
| `speedUp` | 1秒ごとに、落ちる速さに足す量 | だんだん速くなるのが急になる（難しく） |
| `maxFallSpeed` | 落ちる速さの上限 | 最後は、もっと速くなる（難しく） |
| `spawnEvery` | 出る間隔（秒） | 間隔が長くなり、数が減る（簡単に） |
| `rockRatio` | 岩の割合 | 大きいほど、岩が多い（難しく） |
| `lives` | ライフの数 | 多いほど簡単 |
| `hitPad` | 当たり判定の縮め具合 | 岩をよけやすい（簡単に）。ただし、実も取りにくくなる |

ここで大事なのは、**難しさを、自分で調整する**ということです。AI に、「もう少し難しく」と頼むと、AI が自分で数字を決めて、あなたの感じ方と合わないことがあります。**数字を自分で変えて、遊んで決める**方が、早いのです（AI に頼むときも、「`fallSpeed` を 200 にして」と、数字で頼めます）。

### やってみよう

次のセルを動かして、**初心者向け**と**上級者向け**を遊び比べてください。数字を変えるのは、`make_variant` の行です。好きな数字に変えて、もう一度、実行してみましょう（`CONFIG` の、行の途中までを、そのまま写します。数字の後ろの、`,` も含めるのが、置き換えを間違えないコツです。いちばん最後の `hitPad` だけは、後ろに `,` が無いので、`"hitPad: 0 "` のように、後ろの空白まで写します。写した文字がコードに無いと、`make_variant` が「見つかりません」と止まって、知らせてくれます）。

```python
# 初心者向け：ゆっくり落ちる、岩は少ない、ライフは多い
EASY_GAME = ACTION_GAME
EASY_GAME = make_variant(EASY_GAME, "fallSpeed: 120,", "fallSpeed: 80,")
EASY_GAME = make_variant(EASY_GAME, "rockRatio: 0.3,", "rockRatio: 0.15,")
EASY_GAME = make_variant(EASY_GAME, "lives: 3,", "lives: 5,")
show_game(EASY_GAME, height=440)
```

```python
# 上級者向け：最初から速い、どんどん速くなる、岩が多い、ライフは少ない
HARD_GAME = ACTION_GAME
HARD_GAME = make_variant(HARD_GAME, "fallSpeed: 120,", "fallSpeed: 220,")
HARD_GAME = make_variant(HARD_GAME, "speedUp: 4,", "speedUp: 10,")
HARD_GAME = make_variant(HARD_GAME, "rockRatio: 0.3,", "rockRatio: 0.45,")
HARD_GAME = make_variant(HARD_GAME, "lives: 3,", "lives: 2,")
show_game(HARD_GAME, height=440)
```

遊んでみて、「簡単すぎる」「理不尽」「ちょうどよい」を、自分の感覚で決めます。**ちょうどよい**は、「何回か遊んで、最初は 10 点くらい、慣れると 30 点くらい」のように、**自分で目標を決める**と、調整しやすくなります。

## スマホのタッチは、扱うか

スマホやタブレットには、キーボードがありません。画面を、指でさわって遊ぶ形にするなら、画面に**左・右のボタン**を置いて、押している間だけ、動かす、という形が、いちばん簡単です。

ただし、この教材は、**扱うことと、扱わないことを、分けます**。

- **扱う**：画面のボタンで動かす形の頼み方と、確かめ方。ボタンを押している間だけ動いて、離すと止まる
- **扱わない**：スマホの Colab の中で、遊んで確かめること。スマホで Colab を開くのは、画面が小さくて、実行や貼り付けが大変なことが多く、この教材の流れに向きません。スマホで試すのは、**第8回「人に遊んでもらう」で、ゲームを公開したあと**が、現実的です

頼みの文章には、「画面の下に、左・右のボタンを置いて、押している間だけ、かごが動くようにする。指でボタンを押したとき、ページが動かないようにする」と足します。AI の返事の例を、動かしてみます。ボタンは、パソコンのマウスでも、押せます。

```python
# 画面のボタンを足した版（AI の返事の例。ボタンを押している間だけ、キーを押したことにする）
TOUCH_GAME = ACTION_GAME
TOUCH_GAME = make_variant(
    TOUCH_GAME,
    "</style>",
    "  #pad { display: flex; justify-content: center; gap: 16px; margin-top: 8px; }\n"
    "  #pad button { font-size: 20px; padding: 14px 32px; touch-action: none; user-select: none; }\n"
    "</style>",
)
TOUCH_GAME = make_variant(
    TOUCH_GAME,
    "</canvas>\n",
    '</canvas>\n<div id="pad"><button id="btnLeft">◀ 左</button><button id="btnRight">右 ▶</button></div>\n',
)
TOUCH_GAME = make_variant(
    TOUCH_GAME,
    "  resetGame();\n  requestAnimationFrame(loop);",
    "  // 画面のボタン：押している間だけ、キーが押されたことにする\n"
    "  function holdButton(id, key) {\n"
    "    var b = document.getElementById(id);\n"
    "    b.addEventListener(\"pointerdown\", function (e) {\n"
    "      e.preventDefault();\n"
    "      keys[key] = true;\n"
    "      if (state !== \"playing\") startGame();\n"
    "    });\n"
    "    [\"pointerup\", \"pointerleave\", \"pointercancel\"].forEach(function (name) {\n"
    "      b.addEventListener(name, function () { keys[key] = false; });\n"
    "    });\n"
    "  }\n"
    "  holdButton(\"btnLeft\", \"ArrowLeft\");\n"
    "  holdButton(\"btnRight\", \"ArrowRight\");\n\n"
    "  resetGame();\n  requestAnimationFrame(loop);",
)
show_game(TOUCH_GAME, height=520)
```

ボタンを押している間だけ、かごが動きます。ここで、**第6回の考え方**が使えます。足したのは、**ボタンの部分だけ**のはずです。前の版との違いを出して、確かめましょう。

```python
show_diff(ACTION_GAME, TOUCH_GAME)
```

`+` の行だけで、`-` の行が無いことを、確かめてください（前の版の行は、何も消えていません）。キーでの動きも、今までどおり動くはずなので、**前に動いていたところの見直し**（第5回の確かめ方の6）も、忘れずにやります。

## うまく動かないとき（第5回の応用）

アクションゲームは、動いていても、遊んでみて初めて分かる不具合が出ます。**キー**と**時間**が絡むので、第5回の伝え方の3つ（何をしたら・何が起きて・本当はどうなってほしいか）に、**どのキーを、どの順で、いつ**を、足すと、伝わりやすくなります。

まず、**ゲームの不具合ではないこと**を、先に、確かめます。

| 見えること | まず確かめること |
|---|---|
| キーを押しても、何も動かない | ゲームの枠の中を、**クリックした**か。日本語入力がオンのままだと、A・D キーが効かないことがあるので、矢印キーでも試す |
| ゲームと一緒に、ページまで上下に動く | 「ページが動かないようにする」を、頼みに入れたか。AI の返事の中に、`preventDefault` という文字があるか（無ければ、頼み直す） |
| ゲームが始まらない | ゲームの画面（色の付いた四角）の中をクリックしたか。上の説明の文字をクリックしたときは、スペースキーを押す。AI の返事に、何で始まるかが書いてあるか |
| 画面が出ない、ボタンが効かない | 第5回「ブラウザのエラーを見る」の節で、コンソールに、赤い文字が出ていないか |

これで解決しないときは、**ゲームの不具合**です。例を、見てみましょう。次の返事は、**キーを離しても、かごが止まらない**、という不具合があります（AI が返したという設定の見本です）。

```python
# キーを離しても止まらない、例の返事（どこが違うかは、遊んで探す。中身は見なくてよい）
BUG_KEYUP = make_variant(
    ACTION_GAME,
    "  document.addEventListener(\"keyup\", function (e) {\n    keys[e.key] = false;\n  });\n",
    "",
)
REPLY_KEYUP = make_reply("ゲームを作りました。", BUG_KEYUP)
show_game(extract_code(REPLY_KEYUP), height=440)
```

クリックして始めて、右の矢印キーを、**1回、押して離して**ください。かごが、右の端まで、止まらずに走ります。次のように、伝えます。

```python
# 何をしたら：ゲームを始めて、右の矢印キーを1回押して、すぐ離した
# 何が起きた：キーを離しても、かごが右に動き続けて、右の端で止まった。そのあと左の矢印キーを押したら、左に動かず、右の端のままだった
# どうなってほしいか：キーを押している間だけ動いて、離したら、その場で止まってほしい
```

「どのキーを、どう押したか」（押して離した）が、入っているのが、ポイントです。AI は、この伝え方なら、「**キーを離した知らせ（keyup）を、受け取っていない**」と、原因の見当を付けやすくなります。

もう1つの、気をつけたい見方は、**前の版との違い**を出すことです。直してもらった版を受け取ったら、第6回の `show_diff` で、直す前の版と比べて、**頼んでいない行が変わっていないか**を見ます。ここでは、直してもらった版が、`ACTION_GAME` と同じだったとして、比べてみます。

```python
show_diff(BUG_KEYUP, ACTION_GAME)
```

`+` の行だけが出て、キーを離したときの処理が**足された**ことが分かります（`});` の行が先に出るのは、違いを出す道具の並べ方のためで、中身は同じです）。`-` の行が無いので、ほかの行は変わっていません。

## 実例：もう一度、頼み直して、足していく

ゲームを育てる流れは、第6回と同じです。**足すものを1つ決めて、今のコードを貼って、変えないでほしいことを書き**、頼みます。この回のゲームなら、たとえば、次のようなものが、足せます。

| 足したいもの | 頼みの文章に入れるとよいこと |
|---|---|
| **ジャンプ**（スペースで跳ぶ） | 跳ぶ高さ、**空中での動き**、空中でもう一度跳べるか。時間で動くので、「1秒あたり」の量で書く |
| **回復アイテム**（ライフが1つ増える） | ライフの上限、出てくる割合、見た目（ほかの実と区別がつくか） |
| **敵が左右に動く** | 動く速さ、画面の端での向き、当たったときの扱い |
| **一定の得点ごとに、速くなる** | 何点ごとか、上限があるか |

足したあとは、これまで確かめたこと（左右の端、ゲームオーバー、もう一度、時間がたったときの速さ）を、**もう一度**確かめます。キーの数や、動くものが増えるほど、「前に動いていたところの見直し」が大事になります。

## 例題

### 問1（難しさを、自分で調整する）

この回の `ACTION_GAME` の `CONFIG` の数字を、2つ以上、変えて、**あなたにとって、ちょうどよい難しさ**にしてください。どの数字を、どう変えて、どんな遊び心地になったか（簡単すぎた、速すぎた、など）を、`#` の行に書いてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：

```text
アクションゲームの難しさを、設定の数字を変えて調整しています。落ちてくる速さと、出る間隔と、ライフの数を、設定にしています。
答えの数字は言わずに、「簡単すぎる」「理不尽に感じる」のそれぞれの原因になりやすい設定を、ヒントとして2つだけください。
```

### 問2（不具合を、伝わる形で書く）

次の返事には、頼んだルールと、**違う動きが1つ**あります。遊んで見つけて、**何をしたら・何が起きて・本当はどうなってほしいか**を、`#` の行に書いてください（ヒント：第5回の確かめ方の「3. 端っこのときを試す」を、キーを使うゲームで、やってみます）。

```python
# 例の返事（どこが違うかは、遊んで探す。中身は見なくてよい）
BUG_EDGE = ACTION_GAME
BUG_EDGE = make_variant(BUG_EDGE, "    if (player.x < 0) player.x = 0;\n", "")
BUG_EDGE = make_variant(BUG_EDGE, "    if (player.x > W - player.w) player.x = W - player.w;\n", "")
REPLY_EDGE = make_reply("ゲームを作りました。", BUG_EDGE)

show_game(extract_code(REPLY_EDGE), height=440)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：

```text
キーで動かすゲームを確かめています。頼んだルールと違う動きが1つあるはずですが、見つかりません。
答えは言わずに、「キーを使うゲームで、確かめるとよい場面」を、ヒントとして2つだけください。
```

### 問3（次に足す機能の頼みを書く）

この回のゲームに、**もう1つ**足すとしたら、何を足しますか。たとえば、上の表の「ジャンプ」や「回復アイテム」です。足すものを**1つ**決めて、頼みの文章を書いてください。次の3つを、入れてください。

- 足してほしいこと（動きは「1秒あたり」で、決めてほしい量も書く）
- 変えないでほしいこと（これまでの、ルールや操作。第6回の `grow_request` の考え方です）
- 足したあと、**自分が確かめること**（第5回の確かめ方の一覧から、2つ以上）

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：

```text
アクションゲームに、機能を1つ足したくて、頼みの文章を書いています。時間で動くゲームで、キーで動かします。
答えは言わずに、「頼みの文章に書き忘れやすいこと」を、質問の形で、3つだけください。
```

## この回のポイント

- 動き続けるゲームは、**キーの受け取り・時間で動く・当たり判定・調整**の4つでできている。頼みの文章に、**クリックしてからでないとキーが効かない**ことと、**ページが動かないようにする**ことを入れる
- 動きの速さは、必ず**1秒あたり**で決めてもらう（画面によって速さが変わらないようにするため）。難しさは**設定の数字**に出して、自分で変えて、遊んで決める
- 不具合は、**どのキーを、どう押したら、何が起きたか**まで書いて伝える。直してもらったあとは、前の版との違いと、前に動いていたところを、もう一度見る

## 解答

### 問1の解答

例です（あなたの感覚で決めた数字なら、どれも正解です）。

```python
# 「最初は簡単に、だんだん難しく」にしたい人の例
# fallSpeed: 120 → 100（最初はゆっくり）
# speedUp: 4 → 6（だんだん速くなるのを、少し急に）
# maxFallSpeed: 360 → 300（速くなりすぎて、理不尽にならないように、上限を下げた）
# lives: 3 → 4（ライフを1つ増やした）
# 遊び心地：最初の10秒くらいは余裕があって、30秒をすぎると、よけるのが忙しくなった（そのあとは上限の速さのまま）。最高は 25 点くらい
EXAMPLE_GAME = ACTION_GAME
EXAMPLE_GAME = make_variant(EXAMPLE_GAME, "fallSpeed: 120,", "fallSpeed: 100,")
EXAMPLE_GAME = make_variant(EXAMPLE_GAME, "speedUp: 4,", "speedUp: 6,")
EXAMPLE_GAME = make_variant(EXAMPLE_GAME, "maxFallSpeed: 360,", "maxFallSpeed: 300,")
EXAMPLE_GAME = make_variant(EXAMPLE_GAME, "lives: 3,", "lives: 4,")
show_game(EXAMPLE_GAME, height=440)
```

「簡単すぎる」ときは、`fallSpeed`・`speedUp`・`rockRatio` を上げて、`lives` と `hitPad` を下げます。「理不尽に感じる」ときは、**急に速くなりすぎていないか**（`speedUp` と `maxFallSpeed`）と、**よけられない並びが出ていないか**（`spawnEvery` が短すぎないか）を、まず疑います。数字を一度に何個も変えると、どれが効いたか分からなくなるので、**1つか2つずつ**変えるのが、コツです。

### 問2の解答

**かごが、画面の外に出ていきます**（左端や右端で止まらず、見えなくなります）。頼んだルールは、「かごは画面の外に出ない」でした。AI への伝え方の例です。

```python
# 何をしたら：ゲームを始めて、左の矢印キーを押し続けた（右でも同じ）
# 何が起きた：かごが画面の左端で止まらず、外に出て見えなくなった。右の矢印キーを押し続けないと、戻ってこない
# どうなってほしいか：かごは、画面の左端と右端で止まって、外に出ない
```

この不具合は、画面の**真ん中**で、ふつうに遊んでいるだけでは、見つかりません。「端っこのときを試す」（左端・右端に、ぶつけ続ける）を、**キーを押し続けて**やると、見つかります。かごが外に出ている間は、実も岩も、かごに届きません。得点は増えず、岩にも当たらないので、「外に隠れていれば、ずっと安全」という、遊びとしてもおかしな抜け道になります。

### 問3の解答

「ジャンプ」を足す頼みの例です（あなたの考えた機能なら、書き方の形だけ見比べてください）。

```text
先ほどのゲーム（下にコードを貼ります）に、機能を1つだけ足してください。

足してほしいこと
- スペースキーを押すと、かごが跳ぶ。跳ぶ高さは、地面から 80 の高さまで
- 跳んでいる間は、上向きの速さが、1秒あたり 600 ずつ減って、やがて落ちてくる（地面に着いたら止まる）
- 空中では、もう一度跳べない
- 跳んでいる間も、左右の矢印キーで動ける

変えないでほしいこと
- 実と岩の落ちる動き、当たり判定、ライフ、得点、最高点
- ゲームの始め方（スペースキーかクリック）と、もう一度のやり方。ただし、遊んでいる間のスペースは、跳ぶ操作にする
- 矢印キーとスペースキーで、ページが動かないようにすること
- 設定（CONFIG）を、ファイルの先頭にまとめていること。跳ぶ高さと速さも、そこに足す

全体のコードを、最初から最後まで、1つのコードブロックで出してください。

（ここに、今のコードを貼る）
```

```text
足したあとに、自分が確かめること
- 3. 端っこのとき：跳んでいる間に、左右の端にぶつけ続ける。空中で、もう一度スペースを押す
- 4. 初めからやり直す：跳んでいる最中にゲームオーバーになった。もう一度遊んだとき、かごが空中に浮いたままではないか
- 6. 前に動いていたところの見直し：実の受け止め、岩のダメージ、最高点が、これまでどおりか
```

ポイントは、次の3つです。**動きを「1秒あたり」の量で決めた**こと（時間で動くゲームなので）、**遊んでいる間のスペースは跳ぶ、と、始め方のスペースとの使い分けを書いた**こと（同じキーを2つの意味で使うと、AI が取り違えやすいため）、**確かめる場面を、先に決めた**ことです。跳ぶゲームは、「空中でゲームオーバーになったら」のような、**端っこ**で、不具合が出やすくなります。

次の回：第8回「人に遊んでもらう」
