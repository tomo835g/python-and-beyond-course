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

# 教材13「Git と GitHub」第8回　通してやってみる

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/13_git/08_end_to_end.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」。この教材での聞き方は、第1回「この教材での AI の使い方」にあります）

## この回でできるようになること

- 第1回から第7回までに習った道具（リポジトリを作る、`.gitignore`、記録、戻す、公開用の `index.html`、ブランチと `merge`、衝突、2人での `push` と `pull`）を、1つの小さな課題の中で、順に使える
- 作業の途中で、「いま何がどうなっているか」を、`status`、`diff`、`log` で確かめながら進められる
- 間違えたときに、場面に合う戻し方（`restore` か `revert`）を選べる

## 先に済ませておく回

- 第1回「この教材での AI の使い方」（消す・書き換えるコマンドの危なさを見ています）
- 第2回「Git と GitHub とは」（作業フォルダ・ステージ・記録、`push`、`pull`、`clone` を使います）
- 第3回「最初のリポジトリを作る」（`init`、`add`、`commit`、`remote add`、`push`、`.gitignore` を使います）
- 第5回「変更の記録と戻し方」（`status`、`diff`、`log`、`restore`、`revert` を使います）
- 第6回「ゲームやページを公開する」（公開する前の点検と、`index.html` を使います）
- 第7回「人と一緒に作る」（`switch`、`merge`、衝突の直し方、`fetch`、`pull` を使います）

第4回「Colab から GitHub に保存する」は、この回では使いません（読んでいなくても進められます）。

## 課題：「おすすめ本」のページを、2人で作って公開できる形にする

この回は、新しい道具を習う回ではなく、**これまでの道具を、1つの流れの中で通して使う**回です。課題は、小さなものにします。

> Alice と Bob の2人で、「おすすめ本」を並べた1枚のページ（`index.html`）を作る。人に見せたくないメモと、実行のたびに増えるログは、記録に入れない。2人が同じ場所を書き換えて衝突したら、2人で相談して直す。間違えて送ってしまったものは、取り消す。最後に、公開してよい状態かを点検する

流れと、使う道具は、次のとおりです。どの回で習ったかを、右の列に書きました。

| 手順 | やること | 習った回 |
| --- | --- | --- |
| 1 | リポジトリを作り、`.gitignore` を置き、`index.html` を記録する | 第3回、第6回 |
| 2 | 公開してよいか点検してから、リモートに送る | 第6回、第3回 |
| 3 | Bob が受け取り、自分の枝で本を1冊足して、本流に合わせる | 第2回、第7回 |
| 4 | Alice も同じ場所に書き足していて、衝突を直す | 第7回 |
| 5 | 間違いを、`restore` と `revert` で戻す | 第5回 |
| 6 | 最後の点検をする | 第6回、第5回 |

この回のコードも、これまでと同じく、一時的なフォルダの中だけで動かし、インターネットにはつながりません。GitHub の代わりに、`--bare` のリポジトリを置きます。

## 準備：道具を用意する

第7回「人と一緒に作る」と同じ形の道具（`run_git` など）を、先頭にまとめます。使い方は、第7回と同じです。

```python
import os
import re
import subprocess
import tempfile

# 練習用の一時フォルダ（終わると消える）
tmp = tempfile.TemporaryDirectory()

# 自分の Git の設定を読まないようにする。表示の言葉も英語にそろえる
git_env = dict(os.environ)
git_env.update({
    "GIT_CONFIG_GLOBAL": os.devnull,
    "GIT_CONFIG_SYSTEM": os.devnull,
    "LC_ALL": "C",
})

def run_git(*args, cwd):
    """cwd のフォルダの中で git を動かし、出力を表示する（失敗しても止まらない）"""
    result = subprocess.run(
        ["git", *args], cwd=cwd, env=git_env,
        capture_output=True, text=True,
    )
    print("$ git " + " ".join(args))
    print((result.stdout + result.stderr).rstrip())

def quiet_git(*args, cwd):
    """表示しないで git を動かす（準備用。失敗したら止まる）"""
    subprocess.run(["git", *args], cwd=cwd, env=git_env,
                   capture_output=True, text=True, check=True)

def write_file(folder, name, text, mode="w"):
    """folder の中のファイル name に text を書く（"w" は新しく書く、"a" は書き足す）"""
    with open(os.path.join(folder, name), mode) as f:
        f.write(text)

def show_file(folder, name):
    """folder の中のファイル name の中身を表示する"""
    print(f"--- {name} ---")
    print(open(os.path.join(folder, name)).read(), end="")

def list_files(folder):
    """folder の中のファイル名（.git は除く）を、並べて返す"""
    return sorted(f for f in os.listdir(folder) if f != ".git")

def commit_file(folder, name, text, message):
    """ファイル name を text で書き直して、add して、message で記録する"""
    write_file(folder, name, text)
    run_git("add", name, cwd=folder)
    run_git("commit", "-m", message, cwd=folder)

def set_user(folder, who):
    """この手元のリポジトリでの、名前と、pull の合わせ方（merge）の設定"""
    quiet_git("config", "user.name", who, cwd=folder)
    quiet_git("config", "user.email", who.lower() + "@example.com", cwd=folder)
    quiet_git("config", "pull.rebase", "false", cwd=folder)

def new_remote(name):
    """GitHub の代わりの --bare のリポジトリを、一時フォルダに作って、場所を返す"""
    site = os.path.join(tmp.name, name + ".git")
    os.makedirs(site)
    quiet_git("init", "--bare", "-b", "main", cwd=site)
    return site

def new_pair(name, html):
    """練習問題用に、手順1〜2を済ませた状態を作る。--bare のリポジトリと、
    Alice と Bob の手元のフォルダを作り、index.html（html の中身）を送ったところまで進める。
    (Alice, Bob, 代わりのフォルダ) を返す"""
    site = new_remote(name)
    alice = os.path.join(tmp.name, name + "-alice")
    bob = os.path.join(tmp.name, name + "-bob")
    os.makedirs(alice)
    quiet_git("init", "-b", "main", cwd=alice)
    set_user(alice, "Alice")
    write_file(alice, "index.html", html)
    quiet_git("add", "index.html", cwd=alice)
    quiet_git("commit", "-m", "Add page", cwd=alice)
    quiet_git("remote", "add", "origin", site, cwd=alice)
    quiet_git("push", "-u", "origin", "main", cwd=alice)
    quiet_git("clone", site, bob, cwd=tmp.name)
    set_user(bob, "Bob")
    return alice, bob, site
```

`quiet_git` は、`run_git` と同じ動きですが、出力を表示せず、失敗したら止まります。設定のような、結果を見なくてよい準備に使います。`set_user` は、第3回「最初のリポジトリを作る」でやった名前の設定と、第7回「人と一緒に作る」で見た `pull.rebase` の設定を、まとめたものです。

## 手順1：リポジトリを作り、`.gitignore` を置いて、記録する

まず、Alice の手元に、リポジトリを作ります。第3回「最初のリポジトリを作る」で見たとおり、**`.gitignore` は、最初のほうで作る**のが大事です。人に見せたくないメモ `private_memo.txt` と、実行のたびに増える `run.log` を、あらかじめ作っておいて、無視する設定が効くかを見ます。

```python
site = new_remote("books")                       # GitHub の代わり
alice = os.path.join(tmp.name, "books-alice")    # Alice の手元
os.makedirs(alice)
run_git("init", "-b", "main", cwd=alice)
set_user(alice, "Alice")

write_file(alice, "private_memo.txt", "this is not for publishing\n")
write_file(alice, "run.log", "started\n")
run_git("status", "--short", cwd=alice)          # 2つとも ?? で出る
```

2つとも、`??`（Git がまだ知らないファイル）として出ます。このまま `git add .` をすると、両方とも記録に入ってしまいます。そこで、`.gitignore` を作ります。

```python
write_file(alice, ".gitignore", "*.log\nprivate_memo.txt\n")
run_git("status", "--short", cwd=alice)          # .gitignore だけが出る
```

`run.log` と `private_memo.txt` が表示されなくなり、`.gitignore` 自体が出ました。次に、ページの本体 `index.html` を作ります。第6回「ゲームやページを公開する」では、入口のファイルを `index.html`（全部小文字）にしました。今回は、本の一覧を載せるだけの、ごく小さなページです（HTML の中身は、読めなくても構いません。1行に1つの要素を書いているので、あとで行ごとの差が見やすくなります）。

```python
index_html = """<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<title>おすすめ本</title>
</head>
<body>
<h1>おすすめ本</h1>
<ul>
<li>吾輩は猫である</li>
</ul>
</body>
</html>
"""
write_file(alice, "index.html", index_html)
run_git("status", "--short", cwd=alice)
```

`.gitignore` と `index.html` が `??` で出ます。ここで、**`git add .` ではなく、記録に入れるファイルの名前を1つずつ書きます**。第6回「ゲームやページを公開する」で見た、点検していないファイルまで入れないための習慣です。

```python
run_git("add", ".gitignore", "index.html", cwd=alice)
run_git("status", "--short", cwd=alice)          # A が2つ。run.log と private_memo.txt は出ない
run_git("commit", "-m", "Add index.html and .gitignore", cwd=alice)
run_git("ls-files", cwd=alice)                   # 記録に入っているファイル
```

`ls-files` には、`.gitignore` と `index.html` の2つだけが並びます。`run.log` と `private_memo.txt` は、フォルダには残ったまま、記録には入っていません。

### やってみよう

`.gitignore` に、`*.tmp` の行を足して、`write_file(alice, "draft.tmp", "draft\n")` で `draft.tmp` を作り、`run_git("status", "--short", cwd=alice)` に出ないことを確かめましょう。確かめたら、`write_file(alice, ".gitignore", "*.log\nprivate_memo.txt\n")` で元の2行に戻し、`os.remove(os.path.join(alice, "draft.tmp"))` で `draft.tmp` を消します（`.gitignore` の足し方は、`write_file(alice, ".gitignore", "*.tmp\n", mode="a")` です。`mode="a"` は、書き足す、の指定です）。

## 手順2：公開してよいか点検してから、リモートに送る

第6回「ゲームやページを公開する」で、`push` の**前**に、公開してよいかを点検しました。`push` してしまうと、記録の過去の分に、入れてはいけないものが残ってしまうからです。ここでも、同じ考えで、小さな点検の関数を作ります。第6回のものより短くして、3つだけ見ます。

```python
def check_site(folder):
    """公開してよいか、3つの点を点検する。問題の説明の一覧を返す"""
    problems = []
    names = quiet_ls_files(folder)
    # 1. index.html があるか
    if "index.html" not in names:
        problems.append("index.html がありません")
    # 2. 記録に入れてはいけない名前のファイルが、入っていないか
    for name in names:
        if name.endswith(".log") or name.startswith("private"):
            problems.append(f"{name} が記録に入っています")
    # 3. 自分のコンピューターの中の場所（/Users/ や C:\）が、ページに書かれていないか
    if "index.html" in names:
        text = open(os.path.join(folder, "index.html")).read()
        if re.search(r"/Users/|C:\\", text):
            problems.append("index.html に、自分のコンピューターの場所が書かれています")
    return problems

def quiet_ls_files(folder):
    """記録に入っているファイルの名前の一覧を返す（git ls-files の結果）"""
    result = subprocess.run(["git", "ls-files"], cwd=folder, env=git_env,
                            capture_output=True, text=True, check=True)
    return result.stdout.split()

problems = check_site(alice)
print(problems if problems else "気になる点は見つかりませんでした")
```

`check_site` は、`git ls-files`（記録に入っているファイルの一覧）を見て、`index.html` があるか、`.log` や `private` で始まるファイルが入っていないか、ページに自分のコンピューターの場所が書かれていないかを調べます。`re.search` は、文字の並び方（正規表現）で、文章の中から探す関数で、第6回「ゲームやページを公開する」で使いました。点検が通ったので、リモートに送ります。

```python
run_git("remote", "add", "origin", site, cwd=alice)
run_git("push", "-u", "origin", "main", cwd=alice)
run_git("ls-tree", "--name-only", "main", cwd=site)     # リモートに届いたファイル
```

リモートに届いたのは、`.gitignore` と `index.html` だけです。`run.log` と `private_memo.txt` は、Alice の手元にしか無く、リモートにはありません。

## 手順3：Bob が受け取り、自分の枝で本を1冊足す

次は、Bob の番です。Bob は、`clone` で受け取ります（第2回「Git と GitHub とは」）。そして、本流の `main` を直接変えずに、自分の枝 `add-kokoro` で、本を1冊足します（第7回「人と一緒に作る」）。

```python
bob = os.path.join(tmp.name, "books-bob")
quiet_git("clone", site, bob, cwd=tmp.name)
set_user(bob, "Bob")
print(list_files(bob))

run_git("switch", "-c", "add-kokoro", cwd=bob)
commit_file(bob, "index.html", index_html.replace(
    "<li>吾輩は猫である</li>\n", "<li>吾輩は猫である</li>\n<li>こころ</li>\n"), "Add Kokoro")
run_git("diff", "HEAD~1", cwd=bob)                  # 1つ前の記録との差
```

`print(list_files(bob))` には、`.gitignore` と `index.html` が並びます。Alice の `run.log` と `private_memo.txt` は、記録に入っていないので、Bob の手元には届いていません。`diff` には、`+<li>こころ</li>` の1行が出ます。

では、この枝を `main` に取り込んで、`push` します。`main` の側に新しい記録は無いので、第7回「人と一緒に作る」で見た `Fast-forward` になります。

```python
run_git("switch", "main", cwd=bob)
run_git("merge", "add-kokoro", cwd=bob)
run_git("branch", "-d", "add-kokoro", cwd=bob)
run_git("push", cwd=bob)
```

## 手順4：同じ場所に書き足していて、衝突する

ここで、Alice が、Bob の `push` を**まだ知らないまま**、同じ場所（「吾輩は猫である」の次の行）に、別の本を書き足して、記録したとします。

```python
commit_file(alice, "index.html", index_html.replace(
    "<li>吾輩は猫である</li>\n", "<li>吾輩は猫である</li>\n<li>坊っちゃん</li>\n"), "Add Botchan")
run_git("push", cwd=alice)
```

`push` は `rejected`（拒否）になります。リモートに、Alice の手元に無い記録（Bob の `Add Kokoro`）が先に入っているからです。第7回「人と一緒に作る」のとおり、`--force` ではなく、`pull` します。

```python
run_git("pull", "--no-edit", cwd=alice)
run_git("status", "--short", cwd=alice)
```

同じ場所に別の行を足したので、`CONFLICT (content): Merge conflict in index.html` と出て、`status --short` には `UU index.html` が出ます。衝突したファイルの中身を見ます。

```python
show_file(alice, "index.html")
```

`<<<<<<< HEAD` から `=======` までが Alice の側（`坊っちゃん`）、`=======` から `>>>>>>>` までが Bob の側（`こころ`）です（`>>>>>>>` の後ろには、第7回「人と一緒に作る」のとおり、ブランチ名ではなく、相手の記録の名前（長い英数字）が出ます）。2人は、相談して、**3冊とも残す**ことに決めた、ということにします。印の行を全部消して、残したい形に書き直します。

```python
fixed_html = index_html.replace(
    "<li>吾輩は猫である</li>\n",
    "<li>吾輩は猫である</li>\n<li>坊っちゃん</li>\n<li>こころ</li>\n")
write_file(alice, "index.html", fixed_html)
show_file(alice, "index.html")
```

直したら、**印が残っていないことを、自分の目で確かめて**から、`add` と `commit` で合わせを完成させ、`push` します。

```python
assert "<<<<<<<" not in fixed_html and ">>>>>>>" not in fixed_html    # 印が残っていないことの確認
run_git("add", "index.html", cwd=alice)
run_git("commit", "--no-edit", cwd=alice)
run_git("push", cwd=alice)
run_git("log", "--oneline", "--graph", cwd=alice)
```

`push` が通りました。`log --graph` には、2本に分かれてから、1本に戻る様子が出ます。`assert` は、「この条件が正しくなければ、ここで止まる」という文で、確かめ忘れを防ぐのに使えます。

### やってみよう

Bob の側で、`run_git("pull", cwd=bob)` を動かして、Alice が直した `index.html` を受け取りましょう。`show_file(bob, "index.html")` で、3冊が並んでいることを確かめます（衝突は起きません。Bob の手元に、Alice の合わせの記録より後の記録が無いので、`Fast-forward` で済みます。受け取るだけなので、元に戻す必要のあるものは、ありません）。

## 手順5：間違いを、場面に合わせて戻す

人と作っていると、間違いは起きます。第5回「変更の記録と戻し方」で習ったとおり、**まだ記録していない編集**は `restore`、**もう `push` した記録**は `revert` で戻します。2つの場面を、続けて作ります。

1つ目。Alice は、ページの題を書き換えている途中で、「やっぱり元のほうがよい」と思いました。まだ記録していません。何が消えるかを、先に `diff` で見てから、`restore` で戻します。

```python
write_file(alice, "index.html", fixed_html.replace("<h1>おすすめ本</h1>", "<h1>ほん</h1>"))
run_git("diff", cwd=alice)                       # 何が消えるかを、先に見る
run_git("restore", "index.html", cwd=alice)
run_git("status", "--short", cwd=alice)          # 何も出ない
```

`status --short` が空になり、題が元の「おすすめ本」に戻りました。`restore` で戻した編集は、どこにも残らないので、**先に `diff` で見る**のが大事です（第5回「変更の記録と戻し方」で見たとおり、`restore` で消えた、記録していない編集は、`reset --hard` で消えたときと同じく、もう戻せません）。

2つ目。Bob は、うっかり、自分のコンピューターの中の場所を書いた行を、ページに足して、`push` してしまいました（この場所は、練習用の作り話です）。もう `push` したので、記録を書き換えず、`revert` で打ち消します。

```python
run_git("pull", cwd=bob)
bad_html = fixed_html.replace(
    "</ul>\n", "</ul>\n<p>メモ：/Users/bob/private/notes.txt を見てね</p>\n")
commit_file(bob, "index.html", bad_html, "Add a note")
run_git("push", cwd=bob)
print(check_site(bob))                           # 点検で気づく
```

`check_site` が、「`index.html` に、自分のコンピューターの場所が書かれています」と知らせます。**点検は、`push` の前にやるのが理想**です。ここでは、`push` の後で気づいた場面にしました。`revert` で打ち消して、もう一度 `push` します。

```python
run_git("revert", "--no-edit", "HEAD", cwd=bob)
run_git("push", cwd=bob)
print(check_site(bob))                           # 問題が消えたか
run_git("log", "--oneline", "-4", cwd=bob)
```

`check_site` の結果が `[]`（問題の一覧が空、つまり問題なし）になりました。`log` を見ると、`Add a note` の記録は消えずに残っていて、その上に、打ち消す記録 `Revert "Add a note"` が足されています。第5回「変更の記録と戻し方」で見たとおり、`revert` は、過去を書き換えずに、打ち消しを足す方法なので、人と共有している記録にも使えます。ただし、もし場所が、パスワードのような秘密だったなら、過去の記録に残っているので、`revert` では足りません。そのパスワードを作り直して、使えなくすることが先です（第3回「最初のリポジトリを作る」、第6回「ゲームやページを公開する」）。

### やってみよう

Alice の側で、`run_git("pull", cwd=alice)` を動かして、Bob の `revert` まで受け取りましょう。そのあと、`print(check_site(alice))` で、`[]`（問題なし）になることを確かめます（受け取るだけなので、元に戻す必要のあるものは、ありません）。

## 手順6：最後の点検をする

最後に、リモートの様子を見て、公開してよい状態かを確かめます。

```python
run_git("log", "--oneline", "--graph", cwd=site)           # リモートの記録
run_git("ls-tree", "--name-only", "main", cwd=site)         # リモートのファイル
run_git("show", "main:index.html", cwd=site)                # リモートの index.html の中身

print("Alice の点検：", check_site(alice))
print("Bob の点検：", check_site(bob))
print("Alice のフォルダにあるファイル：", list_files(alice))
```

リモートのファイルは、`.gitignore` と `index.html` の2つだけで、`index.html` には3冊が並んでいます。Alice の手元のフォルダには、`run.log` と `private_memo.txt` が残っていますが、記録に入っていないので、リモートにも、Bob の手元にもありません。点検の結果は、2人とも `[]`（問題なし）です。ここまで来れば、GitHub に送って、Pages をオンにする（第6回「ゲームやページを公開する」）と、ページとして公開できる状態です。

この回で通した流れは、特別なものではありません。**作る前に `.gitignore` を置き、`push` の前に点検し、拒否されたら `pull` し、間違えたら、場面に合う戻し方を選ぶ**。1人で作るときも、2人で作るときも、この繰り返しです。

## 例題

### 問1（コードを少し変える）

次の練習環境 `q1`（`q1_dir` は手元のフォルダ）には、`index.html`（`index_html` と同じ中身）と、人に見せたくない `private_note.txt` が入っています。`.gitignore` に `private_*.txt` と書いて、`status --short` に `private_note.txt` が出なくなることを確かめてください。そのあと、`index.html` と `.gitignore` だけを `add` して、`Add page` の名前で記録し、`ls-files` に `private_note.txt` が入っていないことを確かめます。

```python
q1_dir = os.path.join(tmp.name, "q1")
os.makedirs(q1_dir)
run_git("init", "-b", "main", cwd=q1_dir)
set_user(q1_dir, "Alice")
write_file(q1_dir, "index.html", index_html)
write_file(q1_dir, "private_note.txt", "do not publish\n")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。.gitignore に、private_ で始まるファイルを全部無視する書き方を知りたいです。答えは言わずに、使う記号のヒントを1つだけください。」

### 問2（コードを少し変える）

次の練習環境 `q2` では、`q2_site` を共有のリモートにして、Alice（`q2_alice`）が `index.html` を送り済みで、Bob（`q2_bob`）がそれを受け取り済みです。Alice は `<li>吾輩は猫である</li>` の次の行に `<li>夢十夜</li>` を足して `push` 済み、Bob も、同じ場所に `<li>羅生門</li>` を足して、記録だけしています（まだ `push` していません）。Bob の側で `push` を試して拒否されることを確かめ、`pull` で衝突を起こしてから、**2冊とも**残す形に直して、`push` まで完成させてください。最後に、`show_file` で印が残っていないこと、`status --short` が空であることを確かめます。

```python
q2_alice, q2_bob, q2_site = new_pair("q2", index_html)

cat = "<li>吾輩は猫である</li>\n"
commit_file(q2_alice, "index.html", index_html.replace(cat, cat + "<li>夢十夜</li>\n"), "Add Yume")
run_git("push", cwd=q2_alice)
commit_file(q2_bob, "index.html", index_html.replace(cat, cat + "<li>羅生門</li>\n"), "Add Rashomon")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。push が rejected になって、pull したら CONFLICT と出ました。直したあとの手順（add、commit、push の順）を教えてください。ただし、私のファイルの答えは言わずに、手順だけ教えてください。」

### 問3（自分で書く）

次の練習環境 `q3`（`q3_alice`、`q3_bob`、`q3_site`）は、問2と同じく、`index.html` を送り済み・受け取り済みの状態です。Bob が、`q3_bob` で、うっかり `<p>/Users/bob/notes.txt</p>` の行を `</ul>` の次に足して、`push` してしまいました（次のセルで、そこまで進めます）。`check_site(q3_bob)` で問題があることを確かめ、`--force` を使わずに、`revert` で打ち消して `push` してください。最後に、`check_site(q3_bob)` の結果が `[]` になること、`q3_site` で `log --oneline` を見て、打ち消す記録が並んでいることを確かめます。

```python
q3_alice, q3_bob, q3_site = new_pair("q3", index_html)
write_file(q3_bob, "index.html", index_html.replace(
    "</ul>\n", "</ul>\n<p>/Users/bob/notes.txt</p>\n"))
quiet_git("commit", "-am", "Add a note", cwd=q3_bob)
quiet_git("push", cwd=q3_bob)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。push 済みの記録を、履歴を書き換えずに取り消したいです。答えは言わずに、使うコマンドの名前のヒントを1つだけください。」

### 問4（自分で書く）

次の3つの場面で、どの道具（`restore`、`revert`、`reset --hard`、`pull`、`.gitignore`）が合うかを、下のセルのコメントに、理由を一言添えて書いてください（コードは動かしません）。

1. まだ記録していない編集を、やめて元に戻したい
2. すでに `push` した記録を、みんなの履歴を書き換えずに、打ち消したい
3. 毎回の実行で増えるログのファイルを、最初から記録に入れたくない

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の restore、revert、reset --hard、.gitignore の違いを、使う場面ごとに、表にまとめてください。ただし、問題の答えは言わないでください。」

## この回のポイント

- 作る前に `.gitignore` を置き、記録に入れるファイルは名前を書いて `add` する。`push` の前に、公開してよいかを点検する
- 2人で作るときは、同じ場所を書き換えると衝突する。`push` が拒否されたら `--force` ではなく `pull` し、印を消して残す内容を決め、`add`、`commit`、`push` で完成させる
- 間違いは、まだ記録していなければ `restore`（先に `diff` で見る）、`push` 済みなら `revert`。パスワードなどの秘密を送ったときは、作り直して使えなくすることが先
- 1人でも2人でも、流れは同じ：置く、記録する、点検する、送る、受け取る、間違えたら戻す

## 解答

### 問1の解答

```python
write_file(q1_dir, ".gitignore", "private_*.txt\n")
run_git("status", "--short", cwd=q1_dir)       # private_note.txt は出ない
run_git("add", ".gitignore", "index.html", cwd=q1_dir)
run_git("commit", "-m", "Add page", cwd=q1_dir)
run_git("ls-files", cwd=q1_dir)                # .gitignore と index.html だけ
```

`*` は「何でも」の意味なので、`private_*.txt` は「`private_` で始まり `.txt` で終わるファイル全部」です。`status --short` には、`.gitignore` と `index.html` だけが `??` で出ます。

### 問2の解答

```python
run_git("push", cwd=q2_bob)                        # rejected になる
run_git("pull", "--no-edit", cwd=q2_bob)           # CONFLICT と出る
show_file(q2_bob, "index.html")                    # 印を見る
fixed = index_html.replace(cat, cat + "<li>夢十夜</li>\n<li>羅生門</li>\n")
write_file(q2_bob, "index.html", fixed)
assert "<<<<<<<" not in fixed
run_git("add", "index.html", cwd=q2_bob)
run_git("commit", "--no-edit", cwd=q2_bob)
run_git("push", cwd=q2_bob)
show_file(q2_bob, "index.html")                    # 2冊とも並ぶ
run_git("status", "--short", cwd=q2_bob)           # 空
```

2冊とも残すので、印の行を全部消して、2つの `<li>` を並べました。どちらを先にするかは、2人で決めることです。

### 問3の解答

```python
print(check_site(q3_bob))                          # 場所が書かれていると知らせる
run_git("revert", "--no-edit", "HEAD", cwd=q3_bob)
run_git("push", cwd=q3_bob)
print(check_site(q3_bob))                          # [] になる
run_git("log", "--oneline", "-3", cwd=q3_site)
```

`log` の一番上は `Revert "Add a note"` です。`Add a note` の記録は、消えずに、その下に残っています。

### 問4の解答

```text
1: restore  （記録していない編集を、記録の状態に戻す。先に diff で何が消えるかを見る）
2: revert   （打ち消しの記録を足すので、共有した履歴を書き換えない。reset --hard は、push 済みの記録には使わない）
3: .gitignore  （まだ記録に入れていないファイルにだけ効くので、最初のほうで書く）
```

`pull` は、この3つの場面には当てはまりません（他の人の記録を受け取る道具です）。

以上で、教材13「Git と GitHub」は終わりです。ここまでの道具を使って、自分のリポジトリで、まず1人で試してみましょう。
