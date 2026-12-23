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

# 教材13「Git と GitHub」第6回　ゲームやページを公開する

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/13_git/06_publish_pages.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」。この教材での聞き方は、第1回「この教材での AI の使い方」にあります）

## この回でできるようになること

- GitHub Pages が何をするものか（リポジトリに置いた HTML のファイルを、Web ページとして公開する）を説明できる
- 公開するフォルダ（`index.html` を含む）を作り、公開する前に「入れてはいけないもの」が無いかを、コードで点検できる
- 公開の手順（記録して `push` し、GitHub の画面で Pages をオンにする）と、直したときの更新のしかたを、順に説明できる

## 先に済ませておく回

- 第1回「この教材での AI の使い方」（公開すると世界中の人に見えること、トークンを書かないことを、見ています）
- 第2回「Git と GitHub とは」（作業フォルダ・ステージ・記録、`push` を使います）
- 第3回「最初のリポジトリを作る」（`init`、`add`、`commit`、`remote add`、`push`、公開にするときの注意を使います）

第4回「Colab から GitHub に保存する」と第5回「変更の記録と戻し方」は、この回では使いません（読んでいなくても進められます）。ただし、公開した後に「間違えた」と気づいたときは、第5回「変更の記録と戻し方」の考え方が役に立ちます。

## 公開すると、何が起きるか

HTML で作ったゲームやページは、ファイルを開けば、自分のコンピューターの中では動きます。でも、ほかの人は、そのファイルを持っていないので、見られません。ほかの人に遊んでもらうには、Web のサーバー（ネットにつながったコンピューターで、ページを配る役目のもの）に置く必要があります。

**GitHub Pages**（ギットハブ・ページズ）は、GitHub のリポジトリに置いた HTML・CSS・JavaScript・画像などのファイルを、そのまま Web ページとして配ってくれるサービスです。ファイルは、動き方の仕組み（サーバー側のプログラム）を持たない、決まった形のものだけです。ゲームのような「ブラウザの中だけで動くもの」には、それで足ります。

流れは、第3回「最初のリポジトリを作る」で覚えた手順の続きです。

| 順番 | やること | どこで |
| --- | --- | --- |
| 1 | 公開するファイル（`index.html` など）を、リポジトリのフォルダに置く | 手元 |
| 2 | 公開してよいものだけか、点検する | 手元 |
| 3 | `add`、`commit`、`push` で、GitHub に送る | 手元 → GitHub |
| 4 | GitHub の画面で、Pages をオンにする（どのブランチの、どのフォルダを公開するかを選ぶ） | GitHub の画面 |
| 5 | 発行されたアドレス（URL）を開いて、自分の目で確かめる | ブラウザ |
| 6 | 直したくなったら、手元で直して、`commit` と `push` をやり直す | 手元 → GitHub |

アドレスは、ふつう `https://<あなたのユーザー名>.github.io/<リポジトリの名前>/` の形になります（`<…>` は、自分のものに読み替えます。正しいアドレスは、Pages の画面に出るものを使います）。ページの名前を付けなければ、最初に開かれるのが `index.html` です。だから、**公開するページの入口のファイルは、`index.html`（全部小文字）という名前**にします。

この回の練習は、これまでの回と同じように、使い捨ての一時フォルダの中だけで動かします。インターネットにはつながりません。そのため、手順4と5（GitHub の画面での操作と、アドレスを開くこと）は、コードではなく、文章で説明します。

## まず、気をつけること

**公開すると、インターネットの誰でも、そのページを見られます。** 検索サービスに載ることもあります。公開したものは、あとから消したつもりでも、ほかの人が保存したり、記録（コミット）の過去の分に残ったりして、完全には消せないことがあります（第3回「最初のリポジトリを作る」の「公開にするときに気をつけること」と同じです）。

次のものは、**公開するフォルダに入れません**。

- パスワード、トークン、API キー（ページにも、コードにも、`.env` のようなファイルにも）
- 自分や他の人の、本名、住所、電話番号、メールアドレス、学籍番号、顔が分かる写真など、個人が特定できる情報
- 他の人が作った文章・画像・音で、載せてよいか分からないもの
- 公開するつもりのない、作業用のメモやデータ（授業の成績表、アンケートの回答など）

「入れてしまってから消す」のでは遅いので、**公開する前に、フォルダの中身を、自分の目で全部見る**ことが大事です。この回では、その確認を助ける小さな点検のコードも作ります。ただし、コードで全部は見つけられません。最後に判断するのは、自分です。

ほかの回との関係を、一言ずつ書いておきます。

- 教材2 第13回「ホームページ」は、Python で HTML を組み立てて `homepage.html` を作る回です。その「公開のしかた」の節に公開の方法の種類が、「公開するときの注意」の節に公開前の注意（個人情報・著作権）が書いてあります。この回は、その続きで、公開の道具（GitHub Pages）の使い方の側です
- 教材3 第8回「人に遊んでもらう」は、AI と作ったゲームを、1つのファイルにして人に渡したり、Web に公開したりする回です。その「Web に公開する（最小の考え方）」の節で、GitHub の画面からアップロードするだけで GitHub Pages に公開する例と、「公開してよいもの・いけないもの」を扱っています。この回は、AI が作ったかどうかに関係なく、HTML のファイルを Git で記録して公開するときに共通する部分を扱います

## 公開するフォルダを作る

まず、使い捨てのフォルダの中に、ごく小さな HTML のゲーム（ボタンを押すとおみくじが出るもの）を、`index.html` として作ります。この回の HTML や JavaScript の中身は、読めなくても構いません。大事なのは、**1つの `index.html` に全部入っていれば、そのファイルだけで公開できる**ことです。

ここでは、これまでの回と同じ道具（`run_git` と `write_file`）を用意します。

```python
import os
import re
import subprocess
import tempfile

# 練習用の一時フォルダ（終わると消える）
tmp = tempfile.TemporaryDirectory()

# 自分の Git の設定を読まないようにする
git_env = dict(os.environ)
git_env.update({
    "GIT_CONFIG_GLOBAL": os.devnull,
    "GIT_CONFIG_SYSTEM": os.devnull,
})

def run_git(*args, cwd):
    """cwd のフォルダの中で git を動かし、出力を表示する"""
    result = subprocess.run(
        ["git", *args], cwd=cwd, env=git_env,
        capture_output=True, text=True,
    )
    print("$ git " + " ".join(args))
    print((result.stdout + result.stderr).rstrip())

def write_file(folder, name, text, mode="w"):
    """folder の中のファイル name に text を書く（"w" は新しく書く、"a" は書き足す）"""
    with open(os.path.join(folder, name), mode) as f:
        f.write(text)

# 公開するフォルダ（手元のリポジトリ）
site_work = os.path.join(tmp.name, "my-game")
os.makedirs(site_work)

index_html = """<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>おみくじ</title>
</head>
<body>
  <h1>おみくじ</h1>
  <button id="draw">引く</button>
  <p id="result"></p>
  <script>
    const fortunes = ["大吉", "中吉", "小吉", "凶"];
    document.getElementById("draw").addEventListener("click", () => {
      const i = Math.floor(Math.random() * fortunes.length);
      document.getElementById("result").textContent = fortunes[i];
    });
  </script>
</body>
</html>
"""
write_file(site_work, "index.html", index_html)
print(os.listdir(site_work))
```

`<script>` から `</script>` の間が、ブラウザで動く JavaScript（ボタンを押したときの動き）です。ここでは、4つの言葉からランダムに1つを選んで、画面に出しています。このファイルをブラウザで開くと、ボタンを押すたびに結果が変わります（ここでは開きません）。

## 公開する前の点検

公開するフォルダの中身を、コードで確かめる関数を作ります。見るのは、次の4つです。

1. `index.html` があるか
2. HTML の中の、画像やリンクの行き先が、フォルダの中に本当にあるか（自分のコンピューターの中の場所を書いていないか）
3. パスワード、キー、メールアドレスのような文字が、書かれていないか
4. HTML・CSS・JavaScript・画像以外の、見慣れないファイルが入っていないか

```python
# 公開してよさそうなファイルの種類（拡張子）
ok_types = {".html", ".css", ".js", ".png", ".jpg", ".jpeg", ".gif", ".svg", ".ico", ".mp3", ".wav"}

def exists_exactly(folder, path):
    """folder の中に path のファイルが、大文字・小文字も含めて、書いたとおりにあるか"""
    here = folder
    for part in path.split("/"):
        if part == ".":          # "./style.css" の "." は「いまのフォルダ」の意味なので、飛ばす
            continue
        if part not in os.listdir(here):
            return False
        here = os.path.join(here, part)
    return True

def check_site(folder):
    """公開する folder の中身を点検して、気になる点を表示する（.git の中は見ない）"""
    problems = []
    names = []
    for root, dirs, files in os.walk(folder):
        dirs[:] = [d for d in dirs if d != ".git"]      # .git は見ない
        for f in files:
            names.append(os.path.relpath(os.path.join(root, f), folder))

    # 1. index.html があるか
    if "index.html" not in names:
        problems.append("index.html がありません（入口のページが無いと、最初に開かれるものがありません）")

    for name in sorted(names):
        # 4. 見慣れないファイル
        if os.path.splitext(name)[1].lower() not in ok_types:
            problems.append(f"{name}：ふつうの Web ページのファイルではありません。公開してよいか確かめてください")
        if not name.endswith((".html", ".css", ".js")):
            continue
        text = open(os.path.join(folder, name), encoding="utf-8").read()

        # 2. 画像やリンクの行き先
        for link in re.findall(r'(?:src|href)="([^"]+)"', text):
            if link.startswith(("http://", "https://", "#", "mailto:")):
                continue
            if link.startswith(("/", "file:")) or ":\\" in link:
                problems.append(f"{name}：行き先 {link} は、自分のコンピューターの中の場所のようです。公開すると見えません")
            elif not exists_exactly(folder, link.split("#")[0]):
                problems.append(f"{name}：行き先 {link} のファイルが、フォルダの中にありません")

        # 3. 秘密や個人情報らしい文字
        if re.search(r"api[_-]?key|password|token|secret", text, re.IGNORECASE):
            problems.append(f"{name}：パスワードやキーに関係しそうな言葉があります（key、password、token、secret）")
        if re.search(r"[\w.+-]+@[\w-]+\.[\w.]+", text):
            problems.append(f"{name}：メールアドレスのような文字があります")

    if problems:
        for p in problems:
            print("要確認：" + p)
    else:
        print("気になる点は見つかりませんでした（見つけられるのは一部だけです。自分の目でも確かめましょう）")

check_site(site_work)
```

`index.html` だけのフォルダなので、「気になる点は見つかりませんでした」と出ます。`re.search` と `re.findall` は、文字の並び方（正規表現）で、文章の中から探す関数です。細かい書き方が気になったら、AI に「この正規表現は何を探していますか」と聞いてみましょう。

この点検は、あくまで**一部の失敗を見つける手伝い**です。「見つからなかった」から安全、ではありません。たとえば、画像に写り込んだ個人情報や、他人の文章を、コードは見つけられません。

では、わざと問題のあるフォルダを作って、点検が何を見つけるかを見ましょう。

```python
# わざと問題を入れたフォルダ
bad_dir = os.path.join(tmp.name, "bad-site")
os.makedirs(bad_dir)
write_file(bad_dir, "index.html", """<html><body>
<img src="/home/taro/photo.png">
<img src="images/cat.png">
<p>連絡先：taro@example.com</p>
<script>const API_KEY = "abc123";</script>
</body></html>
""")
write_file(bad_dir, "grades.csv", "name,score\nHanako,80\n")    # 公開するつもりの無いデータ
check_site(bad_dir)
```

4つの問題（自分のコンピューターの中の場所、フォルダの中に無い画像、メールアドレス、キーらしい言葉）と、`.csv` のファイルが、「要確認」として並びます。**公開する前に、こういうものを直す（または取り除く）のが、この回の中心です**。なお、コードの中の `taro@example.com` や `abc123` は、練習用の作り物です。

### やってみよう

`bad_dir` の中の `index.html` を、問題の無い形に書き直して、`grades.csv` を消してみましょう。`write_file(bad_dir, "index.html", index_html)` で `index.html` を直し、`os.remove(os.path.join(bad_dir, "grades.csv"))` で `grades.csv` を消してから、もう一度 `check_site(bad_dir)` を動かします。「気になる点は見つかりませんでした」になれば、確認できました（`bad_dir` は一時フォルダの中なので、消しても何も困りません）。

## 記録して、GitHub に送る

点検が済んだら、第3回「最初のリポジトリを作る」と同じ手順で、記録して送ります。ここでは、GitHub の代わりに、同じコンピューターの中の `--bare` のリポジトリを使います（第3回「最初のリポジトリを作る」と同じやり方です）。

```python
site_remote = os.path.join(tmp.name, "my-game.git")      # GitHub の代わり
os.makedirs(site_remote)
run_git("init", "--bare", "-b", "main", cwd=site_remote)

run_git("init", "-b", "main", cwd=site_work)
run_git("config", "user.name", "Practice", cwd=site_work)
run_git("config", "user.email", "practice@example.com", cwd=site_work)
run_git("add", "index.html", cwd=site_work)
run_git("commit", "-m", "Add omikuji game", cwd=site_work)
run_git("remote", "add", "origin", site_remote, cwd=site_work)
run_git("push", "-u", "origin", "main", cwd=site_work)
```

「`git add .`（いまのフォルダの全部を足す）」は便利ですが、**何が入るかを見ないで使うと、点検していないファイルまで入ります**。ここでは、`add` に、ファイルの名前（`index.html`）を1つずつ書きました。`git status --short` を見てから `add` する習慣も、役に立ちます。

送った先に何が入っているかは、次のコマンドで見られます。

```python
run_git("ls-tree", "-r", "--name-only", "main", cwd=site_remote)
```

`index.html` だけが並びます。**GitHub Pages が配るのは、この、リポジトリの中のファイルです**。一番上のフォルダを公開するように選ぶと、リポジトリに入っているものは、ページとして配られることがあると考えておきます（Public のリポジトリなら、そもそもリポジトリの中身は誰でも見られます）。

## GitHub の画面で、Pages をオンにする

ここからは、コードでは動かせない、GitHub の画面での操作です。実際の画面や言葉は、変わることがあるので、大まかな流れだけを書きます。

1. 自分のリポジトリのページを開き、画面の上のほうにある「Settings」（設定）を開く
2. 左の一覧から「Pages」を探して開く
3. 公開する元（Source）として、「ブランチから公開する」という意味の項目（Deploy from a branch）を選ぶ
4. ブランチは `main`、フォルダは「`/ (root)`」（リポジトリの一番上）を選んで、保存する
5. しばらく待つ（数分かかることもあります）。ページの上のほうに、「サイトが公開されました」という意味の表示と、アドレスが出る
6. そのアドレスを開き、ゲームが動くことを、自分の目で確かめる

うまくいかないときは、公式の説明を見るか、画面の言葉を AI に見せて聞いてみましょう。「Pages を設定しているのですが、画面に『〜』と出ます」と、画面の文を**そのまま**伝えると、答えが正確になります（トークンやパスワードが映っていないか、見せる前に確かめます）。

次の点に気をつけてください。

- **Public のリポジトリなら、Pages のアドレスは、誰でも開けます**。非公開（Private）のリポジトリで Pages が使えるかどうかは、プランによって違うことがあります。使えたとしても、公開された**ページそのもの**は、アドレスを知っている人なら誰でも見られることがあります。「リポジトリを非公開にしたから、ページも隠れている」と考えないでください。どうなるかは、GitHub の公式の説明で確かめましょう
- アドレスの中のファイル名の部分は、**大文字・小文字**が区別されます。`Index.html` と `index.html` は、別のものです。パソコンの上では動いたのに、公開すると見つからない、という失敗の原因になります
- 画像などは、`index.html` から見た**相対的な場所**（`images/cat.png` のような書き方）で書きます。`/home/…` や `C:\…` のような、自分のコンピューターの中の場所は、公開した先には無いので、表示されません（上の点検のコードが、見つける場所です）
- 公開して、アドレスを開く前に、**反映に少し時間がかかる**ことがあります。すぐに出なくても、あわてずに待ちます

## 直したくなったら：更新する

公開したページを直すには、手元で直して、記録して、もう一度 `push` します。GitHub が自動で作り直して、少し待つと、同じアドレスの中身が変わります。

```python
new_html = index_html.replace("<title>おみくじ</title>", "<title>おみくじ（改良版）</title>")
write_file(site_work, "index.html", new_html)
check_site(site_work)                                 # 直したら、もう一度点検
run_git("diff", cwd=site_work)
run_git("commit", "-am", "Change the page title", cwd=site_work)
run_git("push", cwd=site_work)
run_git("log", "--oneline", cwd=site_remote)
```

`git diff` に、タイトルの行の変更が出ます。`log` には、記録が2つ並びます。これで、GitHub の側にも、新しい記録が届きました（本物の GitHub なら、ここから少し待つと、公開されたページも変わります）。

もし、間違えたものを公開してしまったら、どうするでしょうか。まず、**ページの中身を直した記録を `push` します**（`index.html` から取り除いた記録を、もう一度送ります）。次に、パスワードやキーを公開してしまったときは、**それを作り直して、古いものを使えなくします**。記録の過去の分には、古い中身が残っているので、ファイルを直すだけでは足りません。共有した記録を取り消したいときの考え方（`revert`）は、第5回「変更の記録と戻し方」にあります。

## 実例：自己紹介のページを、公開する前に点検する

ここまでの流れを、1つの例でやってみましょう。友達に見せる、小さな自己紹介のページを作って、公開の前に点検し、直して、記録して送ります。

```python
profile_dir = os.path.join(tmp.name, "profile")
os.makedirs(os.path.join(profile_dir, "images"))
run_git("init", "-b", "main", cwd=profile_dir)
run_git("config", "user.name", "Practice", cwd=profile_dir)
run_git("config", "user.email", "practice@example.com", cwd=profile_dir)

# 最初の下書き：うっかり、個人的な情報と、存在しない画像を入れている
write_file(profile_dir, "index.html", """<!DOCTYPE html>
<html lang="ja"><head><meta charset="utf-8"><title>自己紹介</title></head>
<body>
<h1>はじめまして</h1>
<img src="images/me.png" alt="自分の顔写真">
<p>好きなもの：散歩、料理</p>
<p>連絡はこちら：hanako@example.com</p>
</body></html>
""")
check_site(profile_dir)
```

「メールアドレスのような文字」と、「`images/me.png` が、フォルダの中に無い」の2つが、要確認として出ます。

直します。メールアドレスの行は、書かないことにします（連絡を取る方法を載せたいときも、公開のページに、そのまま書くかどうかは、よく考えます）。顔写真は、載せないことにして、行ごと消します。

```python
write_file(profile_dir, "index.html", """<!DOCTYPE html>
<html lang="ja"><head><meta charset="utf-8"><title>自己紹介</title></head>
<body>
<h1>はじめまして</h1>
<p>好きなもの：散歩、料理</p>
</body></html>
""")
check_site(profile_dir)
run_git("status", "--short", cwd=profile_dir)
run_git("add", "index.html", cwd=profile_dir)
run_git("commit", "-m", "Add profile page", cwd=profile_dir)
run_git("ls-files", cwd=profile_dir)
```

点検が通って、`index.html` だけが記録されました。`images` というフォルダは、中身が空なので、Git は記録に入れません。**公開されるのは、`ls-files` に出る、記録したファイルだけ**です。この後、GitHub に送って、Pages をオンにすれば、公開できます。

## 例題

### 問1（コードを少し変える）

次の `q1_dir` は、`index.html` を1つだけ記録したリポジトリです。`index.html` の見出し（`<h1>` の中身）を、`おみくじ` から `今日のおみくじ` に変えて、`git diff` で変更を見てから、記録（`commit -am`）してください。最後に、`git log --oneline` で、記録が2つになったことを確かめます。

```python
q1_dir = os.path.join(tmp.name, "q1")
os.makedirs(q1_dir)
run_git("init", "-b", "main", cwd=q1_dir)
run_git("config", "user.name", "Practice", cwd=q1_dir)
run_git("config", "user.email", "practice@example.com", cwd=q1_dir)
write_file(q1_dir, "index.html", index_html)
run_git("add", "index.html", cwd=q1_dir)
run_git("commit", "-m", "Add game", cwd=q1_dir)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。HTML ファイルの中の1か所の言葉を書き換えて、変更を確かめてから記録したいです。答えは言わずに、Python の `str.replace` の使い方のヒントを1つだけください。」

### 問2（コードを少し変える）

次の `q2_dir` の `index.html` には、`<link rel="stylesheet" href="Style.css">` という行があります。フォルダの中にあるのは `style.css`（小文字）です。`check_site(q2_dir)` を動かして、何が出るかを見てから、`index.html` の中の `Style.css` を `style.css` に直し、もう一度点検してください。

```python
q2_dir = os.path.join(tmp.name, "q2")
os.makedirs(q2_dir)
write_file(q2_dir, "index.html", """<!DOCTYPE html>
<html lang="ja"><head><meta charset="utf-8">
<link rel="stylesheet" href="Style.css"><title>練習</title></head>
<body><h1>練習</h1></body></html>
""")
write_file(q2_dir, "style.css", "h1 { color: darkgreen; }\n")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Web ページのファイル名の、大文字と小文字の違いで、公開したときに表示されないことがあるのはなぜですか。答えは言わずに、ヒントを1つだけください。」

### 問3（自分で書く）

次の `q3_dir` には、公開するつもりの `index.html` と、ほかに、`memo.txt`（作業用のメモ）と `.env`（キーを書いたファイル）が入っています。`check_site(q3_dir)` が、この2つを「要確認」と出すことを確かめてください。そのうえで、**記録するときに、`add` へ `index.html` だけを渡して**、`git ls-files` に `index.html` だけが出ることを確かめます（`.env` と `memo.txt` は、記録しません）。

```python
q3_dir = os.path.join(tmp.name, "q3")
os.makedirs(q3_dir)
write_file(q3_dir, "index.html", index_html)
write_file(q3_dir, "memo.txt", "公開用の作業メモ（公開しない）\n")
write_file(q3_dir, ".env", "KEY=dummy-value\n")        # 練習用の、作り物の中身
run_git("init", "-b", "main", cwd=q3_dir)
run_git("config", "user.name", "Practice", cwd=q3_dir)
run_git("config", "user.email", "practice@example.com", cwd=q3_dir)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git で、フォルダの中の特定のファイルだけを記録して、ほかのファイルは記録に入れないようにしたいです。答えは言わずに、使うコマンドのヒントを1つだけください。」

### 問4（自分で書く）

自分の作ったゲームを GitHub Pages で公開するときの手順を、次の6つの言葉を、正しい順番に並べて、下のセルのコメントに番号を付けて書いてください（コードは動かしません）。

- アドレスを開いて、ゲームが動くか確かめる
- 公開してよいものだけか点検する
- GitHub の画面で、Pages をオンにする
- `index.html` を含む、公開するファイルを作る
- `commit` して `push` する
- 直したくなったら、手元で直して、`commit` と `push` をやり直す

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「GitHub Pages でゲームを公開する流れを、初心者向けに、順番に説明してください。ただし、公開してよいかの確認は、どこに入るのかも教えてください。」

## この回のポイント

- GitHub Pages は、リポジトリに置いた HTML などのファイルを、Web ページとして配る。入口は `index.html`（小文字）で、画像などの行き先は、フォルダの中の相対的な場所で書く
- **公開すると、世界中の誰でも見られる。** パスワード、キー、個人情報、載せてよいか分からない他人のものは入れない。入れてしまってから消すのでは遅いので、公開する前に、フォルダの中身を全部見る
- 手順は、作る、点検する、`commit` して `push` する、GitHub の画面で Pages をオンにする、アドレスを開いて確かめる。直すときは、手元で直して、また `commit` と `push`

## 解答

### 問1の解答

```python
write_file(q1_dir, "index.html", index_html.replace("<h1>おみくじ</h1>", "<h1>今日のおみくじ</h1>"))
run_git("diff", cwd=q1_dir)
run_git("commit", "-am", "Change the heading", cwd=q1_dir)
run_git("log", "--oneline", cwd=q1_dir)
```

`diff` に、`-  <h1>おみくじ</h1>` と `+  <h1>今日のおみくじ</h1>` の行が出ます。`<title>` の中の「おみくじ」は、`<h1>` の中ではないので、変わりません。`log` は2行になります。

### 問2の解答

```python
check_site(q2_dir)                      # Style.css のファイルが、フォルダの中に無い、と出る
text = open(os.path.join(q2_dir, "index.html"), encoding="utf-8").read()
write_file(q2_dir, "index.html", text.replace("Style.css", "style.css"))
check_site(q2_dir)                      # 気になる点は見つかりませんでした
```

最初の点検は、`Style.css` のファイルが無い、と出ます。`Style.css` と `style.css` は、別のファイル名なので、直すと通ります。

なお、コンピューターの種類によっては、大文字・小文字を区別せずに、`Style.css` のままでも手元では動いてしまうものがあります。公開する側（GitHub）では区別されるので、そのまま公開すると表示されません。この点検のコードは、`exists_exactly` で、ファイル名を大文字・小文字も含めて比べているので、そういうコンピューターでも見つけられます。

### 問3の解答

```python
check_site(q3_dir)                                  # memo.txt と .env が、要確認として出る
run_git("add", "index.html", cwd=q3_dir)            # index.html だけを足す
run_git("commit", "-m", "Add game", cwd=q3_dir)
run_git("ls-files", cwd=q3_dir)                     # index.html だけ
```

`memo.txt` と `.env` は、`add` に渡していないので、記録に入りません。記録に入っていないファイルは、`push` しても、GitHub には送られません。ただし、`git add .` と書いていたら、この2つも入ってしまいます。何が入るかを見ないで、まとめて `add` しないことが大事です。ファイルを、いつも記録の対象から外しておく仕組み（`.gitignore`）は、第3回「最初のリポジトリを作る」にあります。

### 問4の解答

```text
1. index.html を含む、公開するファイルを作る
2. 公開してよいものだけか点検する
3. commit して push する
4. GitHub の画面で、Pages をオンにする
5. アドレスを開いて、ゲームが動くか確かめる
6. 直したくなったら、手元で直して、commit と push をやり直す
```

点検（2）は、`push` の**前**に入れます。`push` してしまうと、記録の過去の分に、入れてはいけないものが残ってしまうからです。

次の回：第7回「人と一緒に作る」
