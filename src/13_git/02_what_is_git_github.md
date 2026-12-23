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

# 教材13「Git と GitHub」第2回　Git と GitHub とは

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/13_git/02_what_is_git_github.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」。この教材での聞き方は、第1回「この教材での AI の使い方」にあります）

## この回でできるようになること

- Git が何のための道具で、GitHub とは何が違うのかを、自分の言葉で説明できる
- 「作業フォルダ」「ステージ」「記録（コミット）」の3つの場所の違いが分かり、`git status` で今どこにあるかを読める
- 手元のリポジトリと、離れた場所のリポジトリ（リモート）の間で、記録を送る・受け取る流れが分かる

## 先に済ませておく回

なし（第1回「この教材での AI の使い方」を読んでいると、ノートブックの動かし方が分かりやすくなります）

## ファイルの「最終版」問題

レポートや卒論を書いていると、こんなファイル名が並んだことはないでしょうか。

```text
report.docx
report_最終.docx
report_最終_修正.docx
report_最終_修正_本当に最終.docx
```

どれが新しいのか、前のどこを直したのか、1つ前の版に戻したいときはどれか、分からなくなります。プログラムでは、ファイルの数も、直す回数も、もっと多くなります。

そこで使うのが、**バージョン管理**（変更の履歴を残す仕組み）です。その代表的な道具が **Git**（ギット）です。Git を使うと、ファイルを1つだけ置いたまま、「いつ、何を、どう変えたか」を記録として積み重ねられます。記録は後から見返せますし、前の状態に戻すこともできます。

## Git とは

Git は、あなたのコンピューターの中で動く、**変更の記録係**です。インターネットにつながっていなくても動きます。Git が記録を取る場所（フォルダ）を**リポジトリ**と呼びます。

Git には、ファイルの置き場所が3つあります。

```text
作業フォルダ  ──(git add)──>  ステージ  ──(git commit)──>  記録（コミット）
 いま編集している         次の記録に入れる         変更をまとめて残した、
 ファイル                 ファイルの置き場           あとから見返せる履歴の1つ分
```

- **作業フォルダ**：ふだんファイルを編集している場所
- **ステージ**：「次の記録に、このファイルの、この状態を入れます」と選んで置いておく場所
- **記録（コミット）**：ステージに置いたものを、メッセージを付けて残したもの。1つずつ、順番に積み重なり、あとから見返したり、その時の状態に戻したりできる

「いきなり記録せず、ステージを挟む」のは、いくつか直したうち、まとまった分だけを1つの記録にするためです。

動かして確かめましょう。第1回「この教材での AI の使い方」と同じように、Python の `tempfile` で一時的なフォルダを作り、その中だけで Git を動かします。このフォルダは、プログラムが終わると消えます。自分のコンピューターの Git の設定には触れません。

次のセルは、Git のコマンドを Python から呼ぶ小さな道具 `run_git` を作ります。`def` は、まとめた手順に名前を付ける書き方（関数）です。`subprocess.run` は、Python から別のコマンド（ここでは `git`）を動かす関数です。`cwd=` は「このフォルダの中で動かす」という指定です。`write_file` は、ファイルに文字を書く道具です（`os.path.join` はフォルダの名前とファイルの名前をつなげてファイルの場所を作り、`with open(...) as f:` はファイルを開いて書く書き方です）。名前やメールアドレスは練習用のダミーです。Python を習っていなくても、上から順に動かして表示を見れば進められます。細かい書き方が気になったら、AI に「この行は何をしていますか」と聞いてください。

```python
import os
import subprocess
import tempfile

# 練習用の一時フォルダ（終わると消える）
tmp = tempfile.TemporaryDirectory()
work_dir = os.path.join(tmp.name, "myproject")
os.makedirs(work_dir)

# 自分の Git の設定を読まないようにして、練習用のダミーの名前を渡す
git_env = dict(os.environ)
git_env.update({
    "GIT_CONFIG_GLOBAL": os.devnull,
    "GIT_CONFIG_SYSTEM": os.devnull,
    "GIT_AUTHOR_NAME": "Practice",
    "GIT_AUTHOR_EMAIL": "practice@example.com",
    "GIT_COMMITTER_NAME": "Practice",
    "GIT_COMMITTER_EMAIL": "practice@example.com",
})

def run_git(*args, cwd=work_dir):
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

run_git("init", "-b", "main")
```

`Initialized empty Git repository ...` のような表示が出ます。`myproject` フォルダが、リポジトリになりました（フォルダの場所は、動かすたびに違います）。`-b main` は、これから積み重ねる記録の流れに、`main` という名前を付ける指定です。この名前は、あとで記録を送るときに使います。

次に、ファイルを1つ作って、3つの置き場所を順に見ていきます。`git status --short` は、状態を短く表示します。行頭の2文字が、ファイルの今の状態の印です（`??` は「Git がまだ知らない」、`A` は「新しいファイルをステージに置いた」）。2文字のうち、1文字目はステージの状態、2文字目は作業フォルダの状態を表します。

```python
write_file(work_dir, "memo.txt", "first line\n")

print("--- 作業フォルダにあるだけ ---")
run_git("status", "--short")       # ?? memo.txt（まだ Git は知らない）

run_git("add", "memo.txt")         # ステージに置く
print("--- ステージに置いた ---")
run_git("status", "--short")       # A  memo.txt

run_git("commit", "-m", "first memo")   # 記録として残す
print("--- 記録した ---")
run_git("status", "--short")       # 何も出ない（記録していない変更が無い）
run_git("log", "--oneline")        # 記録が1行
```

最後の `status` に何も出ないのは、「記録されていない変更が無い」という意味です。`log` には `first memo` の記録が1行出ます（行頭の英数字は記録ごとの印で、動かすたびに違います）。

### やってみよう

`memo.txt` に1行足して、`git status --short` の表示がどう変わるかを、`add` の前・後・`commit` の後で見てみましょう。

```python
write_file(work_dir, "memo.txt", "second line\n", mode="a")

run_git("status", "--short")       # " M"（2文字目に M）：変更したが、ステージには無い
run_git("add", "memo.txt")
run_git("status", "--short")       # "M "（1文字目に M）：変更をステージに置いた
run_git("commit", "-m", "add second line")
run_git("status", "--short")       # 何も出ない
run_git("log", "--oneline")        # 記録が2行
```

やり直したいときは、`tempfile.TemporaryDirectory()` のセルから実行し直すと、新しい空のフォルダで始められます（練習用なので、元に戻す必要のあるものはありません）。

## 何が変わったかを見る

記録が積み重なる良さは、「前と比べて何が変わったか」が見られることです。`git diff` は、まだステージに置いていない変更を、行ごとの差として表示します（`git add` した後は、何も出ません）。`+` で始まる行が足された行、`-` で始まる行が消えた行です。

```python
# 1行目を書き換えて、diff を見る
write_file(work_dir, "memo.txt", "first line (edited)\nsecond line\n")
run_git("diff")
```

`-first line` と `+first line (edited)` のような行が出ます。1行目が書き換えられたことが分かります。

記録した後なら、`git log` で履歴を、`git show` で、ある記録で何が変わったかを見られます。

```python
run_git("add", "memo.txt")
run_git("commit", "-m", "edit first line")
run_git("log", "--oneline")        # 記録が3行
run_git("show", "--stat", "HEAD")  # 一番新しい記録（HEAD）で、変わったファイル
```

`HEAD` は、「いま手元で見ている記録」を指す名前です（ここでは、一番新しい記録）。

## GitHub とは

ここまでの Git は、あなたのコンピューターの中だけの話でした。**GitHub**（ギットハブ）は、インターネット上に、Git のリポジトリを**置いておける場所**（サービス）です。

| | Git | GitHub |
| --- | --- | --- |
| 何か | 変更を記録する道具（プログラム） | リポジトリを置く、インターネット上のサービス |
| どこで動くか | 自分のコンピューター | インターネット上（ブラウザで見られる） |
| 無いとどうなるか | 記録が取れない | 手元だけで記録は取れる（ただし他の人と共有しにくい） |

名前が似ているので、同じものと思われがちですが、**別のものです**。Git だけでも使えます。GitHub のほかにも、Git のリポジトリを置けるサービスはあります。

GitHub に置く利点は、次のようなものです。

- 手元のコンピューターが壊れても、**置いた分は残る**
- ほかの人に**見せる・使ってもらう**ことができる（公開するか、限られた人にだけ見せるかを選べる）
- **ほかの人と一緒に**同じものを作れる

GitHub のようにインターネット上にあるリポジトリを、Git では**リモート**（離れた場所のリポジトリ）と呼びます。手元のリポジトリとリモートの間で、記録をやり取りします。

```text
  あなたのコンピューター                    インターネット上
 ┌──────────────────────┐              ┌────────────────────┐
 │ 作業フォルダ         │              │ リモート           │
 │   ↓ add / commit     │   push →     │ （GitHub に        │
 │ 手元のリポジトリ     │ ← pull       │  置いたリポジトリ）│
 └──────────────────────┘              └────────────────────┘
```

- **push**（プッシュ）：手元の記録を、リモートへ送る
- **pull**（プル）：リモートにある、まだ手元に無い記録を受け取り、作業フォルダのファイルにも反映する
- **clone**（クローン）：リモートのリポジトリを、まるごと手元に複製する

実際の GitHub の画面での操作は、第3回「最初のリポジトリを作る」以降で説明します。この回では、インターネットにつながず、**同じコンピューターの中の別のフォルダを、リモートの代わりに使って**、この流れを動かして確かめます。

## リモートの代わりを作って、送る・受け取る

GitHub の代わりに、一時フォルダの中に、記録を置いておくためだけのリポジトリ（`--bare` を付けて作る、作業フォルダを持たないリポジトリ。直接ファイルを編集せず、`push` で送られた記録を受け取り、`clone` や `pull` で渡す）を作ります。これを、リモートの代わりに使います。

```python
remote_dir = os.path.join(tmp.name, "remote.git")
os.makedirs(remote_dir)
run_git("init", "--bare", "-b", "main", cwd=remote_dir)

# 手元のリポジトリに「origin という名前で、この場所をリモートにする」と登録する
run_git("remote", "add", "origin", remote_dir)
run_git("remote", "-v")            # 登録した場所が表示される
```

`origin`（オリジン）は、リモートに付ける、いちばん普通の名前です（ほかの名前でも付けられます）。次に、手元の記録を送ります。

```python
run_git("push", "-u", "origin", "main")   # 手元の main を、origin に送る
```

`-u` は、以降 `git push` や `git pull` だけで、この送り先と受け取り先が分かるようにする指定です。送った記録は、リモート側から見ても確かめられます。

```python
run_git("log", "--oneline", cwd=remote_dir)   # 手元と同じ記録が3行見える
```

### やってみよう

`memo.txt` にもう1行足して記録し、もう一度 `git push` で送ってみましょう。リモート側の `log` が4行になれば成功です。

```python
write_file(work_dir, "memo.txt", "third line\n", mode="a")
run_git("add", "memo.txt")
run_git("commit", "-m", "add third line")
run_git("push")
run_git("log", "--oneline", cwd=remote_dir)
```

やり直したいときは、`tempfile.TemporaryDirectory()` のセルから実行し直します（練習用なので、元に戻す必要のあるものはありません）。

## 実例：二人で同じリポジトリを使う

もう1人（ここでは Bob）が、このリポジトリをもらって、自分のコンピューターで作業する場面を、別のフォルダで再現します。`clone` で、リモートのリポジトリを、まるごと複製します。

```python
bob_dir = os.path.join(tmp.name, "bob")
run_git("clone", remote_dir, bob_dir, cwd=tmp.name)

run_git("log", "--oneline", cwd=bob_dir)   # あなたの記録が、そのまま届いている
```

Bob の手元にも、あなたの記録が、そのまま入っています。Bob がファイルに書き足して記録し、リモートに送ります。そのあと、あなたの側で `pull` して受け取ります。

```python
# Bob がファイルに書き足して、記録して、送る
write_file(bob_dir, "memo.txt", "line from Bob\n", mode="a")
run_git("add", "memo.txt", cwd=bob_dir)
run_git("commit", "-m", "Bob adds a line", cwd=bob_dir)
run_git("push", cwd=bob_dir)

# あなたの側：pull する前は、Bob の記録が無い
print("--- pull の前 ---")
run_git("log", "--oneline")

run_git("pull")                    # リモートの新しい記録を受け取る

print("--- pull の後 ---")
run_git("log", "--oneline")        # Bob の記録が増える
print(open(os.path.join(work_dir, "memo.txt")).read())
```

`pull` の前は `Bob adds a line` が見えず、後には増えています。`memo.txt` の最後に `line from Bob` が入っていることも確かめられます。これが、「リモートを間に挟んで、記録を共有する」流れの全体です。実際の GitHub を使う場合も、リモートの場所が、同じコンピューターのフォルダから、インターネット上の GitHub のアドレスに変わるだけで、使うコマンドは同じです。ただし、実際の GitHub では、自分のアカウントでの認証（本人であることの確認）が必要になります。自分のコンピューターから送るときの手順は第3回「最初のリポジトリを作る」で、Colab から送るときのやり方とトークンの扱い方は第4回「Colab から GitHub に保存する」で説明します。

流れを振り返ります。

1. 手元で、編集して、`add` して、`commit` して、記録を積む
2. `push` で、リモートへ送る
3. ほかの人（や別のコンピューター）が、`clone` で複製する。すでに複製してあれば、`pull` で新しい記録を受け取る

## 例題

### 問1（コードを少し変える）

次のコードは、新しい練習用のフォルダに `a.txt` を作り、`git add` までします。動かしたあと、下の空のセルで、`git status --short` を見て（`A` の印が付いているはずです）、`git commit` で記録し、もう一度 `git status --short` で何も出なくなることを確かめてください。

```python
tmp1 = tempfile.TemporaryDirectory()
q1_dir = tmp1.name
run_git("init", "-b", "main", cwd=q1_dir)
write_file(q1_dir, "a.txt", "first\n")
run_git("add", "a.txt", cwd=q1_dir)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。git add をしたあとの状態を git status --short で確かめ、git commit で記録したあと、もう一度確かめたいです。Python から run_git(..., cwd=フォルダ) で呼んでいます。答えは言わずに、ヒントを1つだけください。」

### 問2（コードを少し変える）

問1のフォルダ（`q1_dir`）で、`a.txt` の中身を `first` から `changed` に書き換えます（`write_file(q1_dir, "a.txt", "changed\n")`）。記録する前に `git diff` を動かし、`-first` と `+changed` が出ることを確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。ファイルを書き換えたあと、記録する前に、何が変わったかを見るコマンドを知りたいです。答えは言わずに、ヒントを1つだけください。」

### 問3（自分で書く）

この回の「実例」と同じように、新しい練習用のフォルダの中に、次の3つを作り、記録がリモートの代わりを通って届くことを確かめてください。

1. リモートの代わり（`--bare` のリポジトリ）
2. あなたの作業フォルダ（`git init`、`origin` の登録、`c.txt` を作って記録し、`push`）
3. Bob の作業フォルダ（`clone`）

最後に、Bob の側で `git log --oneline` を動かし、あなたの記録が見えることを確かめます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。同じコンピューターの中のフォルダを、リモートの代わりにして、push と clone を練習したいです。答えは言わずに、最初の1歩のヒントを1つだけください。」

### 問4（自分で書く）

次の4つの文は、Git のこと、GitHub のこと、どちらのことでしょうか。下のセルのコメントに、`# 1: Git` のように書いてください（コードは動かしません）。

1. インターネットにつながっていなくても、記録を取れる
2. ブラウザで、リポジトリの中身を見られる
3. 手元で `git commit` をすると、記録が1つ増える
4. 手元のコンピューターが壊れても、置いた分は残る

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git と GitHub の違いを、初心者向けに教えてください。ただし、答えは言わずに、私が4つの文を分けるためのヒントを1つだけください。」

## この回のポイント

- Git は、手元で変更を記録する道具、GitHub は、リポジトリをインターネット上に置いておくサービス。別のもので、Git だけでも使える
- 記録は、作業フォルダ、ステージ（`git add`）、記録（`git commit`）の順に進む。`git status` で、今どこにあるかが分かる
- 手元とリモートの間は、`push`（送る）、`pull`（受け取る）、`clone`（まるごと複製する）でやり取りする
- 練習は、使い捨てのフォルダ（`tempfile`）の中で行えば、失敗しても困らない

## 解答

### 問1の解答

```python
run_git("status", "--short", cwd=q1_dir)       # A  a.txt
run_git("commit", "-m", "add a", cwd=q1_dir)
run_git("status", "--short", cwd=q1_dir)       # 何も出ない
```

最初の `status` では `A  a.txt` と出て、「ステージに置いた」状態だと分かります。`commit` のあとは、記録していない変更が無いので、何も出ません。

### 問2の解答

```python
write_file(q1_dir, "a.txt", "changed\n")
run_git("diff", cwd=q1_dir)
```

`-first` と `+changed` が出ます。まだステージに置いていない変更の差を見るのが、`git diff` です。`git add` した後に動かすと何も出ないので、`add` の前に見ます。

### 問3の解答

```python
tmp3 = tempfile.TemporaryDirectory()
base = tmp3.name
remote3 = os.path.join(base, "remote.git")
mine3 = os.path.join(base, "mine")
bob3 = os.path.join(base, "bob")
os.makedirs(remote3)
os.makedirs(mine3)

run_git("init", "--bare", "-b", "main", cwd=remote3)    # 1. リモートの代わり

run_git("init", "-b", "main", cwd=mine3)                # 2. あなたの作業フォルダ
run_git("remote", "add", "origin", remote3, cwd=mine3)
write_file(mine3, "c.txt", "c\n")
run_git("add", "c.txt", cwd=mine3)
run_git("commit", "-m", "add c", cwd=mine3)
run_git("push", "-u", "origin", "main", cwd=mine3)

run_git("clone", remote3, bob3, cwd=base)               # 3. Bob の作業フォルダ
run_git("log", "--oneline", cwd=bob3)                   # add c が見える
```

Bob の `log` に `add c` が1行出ます。あなたの記録が、リモートの代わりを通って、Bob の手元に届きました。

### 問4の解答

```text
1: Git      （手元で動く道具なので、インターネットは要らない）
2: GitHub   （インターネット上のサービスで、ブラウザで見られる）
3: Git      （手元の操作）
4: GitHub   （インターネット上に置いてあるから残る）
```

ただし、4は、`push` で送っておいた分だけです。送っていない記録は、手元にしかありません。

次の回：第3回「最初のリポジトリを作る」
