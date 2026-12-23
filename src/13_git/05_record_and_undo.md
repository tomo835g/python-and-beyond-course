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

# 教材13「Git と GitHub」第5回　変更の記録と戻し方

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/13_git/05_record_and_undo.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」。この教材での聞き方は、第1回「この教材での AI の使い方」にあります）

## この回でできるようになること

- `git status`、`git diff`、`git log` で、「いま何が変わっているか」「これまでに何を記録したか」を見られる
- `restore`、`revert`、`reset` の違い（何を戻すか、何が消えるか）を、使い捨てのフォルダで確かめて説明できる
- `push` した後の記録を書き換えてはいけない理由と、`reset --hard` で消えるものが分かる

## 先に済ませておく回

- 第1回「この教材での AI の使い方」（`reset --hard` で、記録していない編集が消えることを、一度見ています）
- 第2回「Git と GitHub とは」（作業フォルダ・ステージ・記録の3つの場所、`git diff`、`push` を使います）
- 第3回「最初のリポジトリを作る」（`init`、`add`、`commit`、`remote add`、`push` を使います）

第4回「Colab から GitHub に保存する」は、この回では使いません（読んでいなくても進められます）。

## 見る道具と、戻す道具

Git を使っていると、「間違えた。戻したい」という場面がよくあります。ところが、Git の「戻す」コマンドは1つではなく、**何を戻したいのか**によって、使うものが違います。そして、**消えるもの**も違います。

まず、戻す前に「いま、どうなっているか」を見る道具から見ましょう。次に、戻す道具を、1つずつ、使い捨てのフォルダで動かして確かめます。この回のコードも、第3回「最初のリポジトリを作る」と同じように、一時的なフォルダの中だけで動かします。インターネットにはつながりません。

```python
import os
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

def new_repo(name):
    """練習用のリポジトリと、GitHub の代わりの --bare のリポジトリを作る。
    memo.txt に apple と書いた最初の記録を作って、送ったところまで進める。
    (手元のフォルダ, 代わりのフォルダ) を返す"""
    work = os.path.join(tmp.name, name)
    site = os.path.join(tmp.name, name + ".git")
    os.makedirs(work)
    os.makedirs(site)
    run = lambda *args, cwd: subprocess.run(
        ["git", *args], cwd=cwd, env=git_env, capture_output=True, text=True, check=True)
    run("init", "--bare", "-b", "main", cwd=site)
    run("init", "-b", "main", cwd=work)
    run("config", "user.name", "Practice", cwd=work)
    run("config", "user.email", "practice@example.com", cwd=work)
    write_file(work, "memo.txt", "apple\n")
    run("add", "memo.txt", cwd=work)
    run("commit", "-m", "Add apple", cwd=work)
    run("remote", "add", "origin", site, cwd=work)
    run("push", "-u", "origin", "main", cwd=work)
    return work, site

def add_line(folder, text):
    """memo.txt に1行書き足して、その行の名前で記録する"""
    write_file(folder, "memo.txt", text + "\n", mode="a")
    run_git("commit", "-am", "Add " + text, cwd=folder)

work_dir, site_dir = new_repo("example")
add_line(work_dir, "banana")
add_line(work_dir, "cherry")
run_git("log", "--oneline", cwd=work_dir)
```

`new_repo` は、第3回「最初のリポジトリを作る」でやった手順（`init`、名前の設定、`add`、`commit`、`remote add`、`push`）を、1つの関数にまとめたものです。`lambda` は、短い関数をその場で作る書き方で、ここでは「失敗したら止まる git の実行」を作るのに使っています。`commit -am` の `-a` は、すでに記録している（Git が見ている）ファイルの変更を、`add` せずにまとめて記録する指定です。

`git log --oneline` は、記録の一覧を、新しいものが上になるように、1行ずつ表示します。行の頭の短い英数字は、記録の名前（ハッシュ。動かすたびに違います）です。`Add cherry`、`Add banana`、`Add apple` の3行が並びます。

`HEAD` は、「いまいる場所の、一番新しい記録」を指す名前です。`HEAD~1` はその1つ前、`HEAD~2` は2つ前です。このあと、何度も出てきます。

## 変更を見る：status、diff、log

ファイルを書き換えて、`git status --short`、`git diff` を動かします。`git diff` は、第2回「Git と GitHub とは」で見たとおり、まだステージに置いていない変更を、行ごとの差として表示します。

```python
write_file(work_dir, "memo.txt", "durian\n", mode="a")    # 1行書き足す（まだ記録しない）
run_git("status", "--short", cwd=work_dir)
run_git("diff", cwd=work_dir)
```

`status --short` には ` M memo.txt` と出ます（`M` は、記録から変わったという印。左の列が空いている（先頭に空白がある）のは、まだステージに置いていないという意味です）。`diff` には、`+durian` の行が見えます。

次に、`git add` でステージに置いてから、同じものを見ます。今度は、`diff` に出るものが変わります。

```python
run_git("add", "memo.txt", cwd=work_dir)
run_git("status", "--short", cwd=work_dir)
run_git("diff", cwd=work_dir)                # 何も出ない
run_git("diff", "--staged", cwd=work_dir)    # ステージに置いたものと、記録との差
```

`status --short` は `M  memo.txt` に変わりました（今度は、左の列に `M`）。ふつうの `git diff` は、「**作業フォルダ**と、ステージの差」を見せるので、`add` した後は、何も出ません。`git diff --staged` は、「**ステージ**と、最後の記録との差」を見せるので、`+durian` が出ます。第2回「Git と GitHub とは」で見た、3つの場所（作業フォルダ・ステージ・記録）のどの間を見ているか、と考えると分かりやすくなります。

記録のほうは、`git log` と `git show` で見ます。

```python
run_git("log", "--oneline", "-2", cwd=work_dir)    # 新しい方から2つだけ
run_git("show", "HEAD", cwd=work_dir)              # 一番新しい記録の、メッセージと差
```

`-2` は「2つだけ」という指定です。`git show HEAD` は、一番新しい記録の、作った人、日時、メッセージと、その記録で何が変わったかを、まとめて表示します（日時は、動かすたびに違います）。

### やってみよう

`write_file(work_dir, "memo.txt", "eggplant\n", mode="a")` を動かしてから、`git diff` と `git diff --staged` を、それぞれ動かしてみましょう。どちらに `+eggplant` が出るかを見ます（`durian` はステージに置いてあり、`eggplant` はまだ置いていないので、2つは別々に出ます）。見たら、`git restore memo.txt` で、`eggplant` を元に戻します（この道具は、次の節で説明します）。

## まだ記録していない編集を戻す：restore

`git restore` は、**作業フォルダ**（またはステージ）を、記録している状態に戻す道具です。2つの使い方があります。

```python
# 1. ステージから降ろす（ファイルの中身は、そのまま）
run_git("restore", "--staged", "memo.txt", cwd=work_dir)
run_git("status", "--short", cwd=work_dir)
print(open(os.path.join(work_dir, "memo.txt")).read())
```

`--staged` を付けると、`add` で置いたものを、ステージから降ろします。ファイルの中身は変わらず、`durian` の行は残っています。`status --short` は ` M memo.txt` に戻ります。

```python
# 2. 編集を捨てて、最後の記録の状態に戻す
run_git("restore", "memo.txt", cwd=work_dir)
run_git("status", "--short", cwd=work_dir)
print(open(os.path.join(work_dir, "memo.txt")).read())
```

`--staged` を付けずに `restore` すると、ファイルが、最後に記録した状態に戻ります。`durian` の行は消え、`status --short` には何も出ません。

なお、最後の記録まで戻ったのは、先に `durian` をステージから降ろしておいたからです。`restore` が戻す先は、正確には**ステージの内容**です。`add` した変更があるときは、ステージに置いたときの状態に戻ります（上の「やってみよう」で、`eggplant` だけが消えて `durian` が残るのは、このためです）。

**ここが危ないところです**。記録していない編集は、Git の記録にも（ここでは、先にステージからも降ろしたので）ステージにも無いので、`restore` で消えると、**もう戻せません**。第1回「この教材での AI の使い方」で見た `reset --hard` と同じ種類の危なさです（古い資料では、同じことを `git checkout` で書いてあることがあります。いまは `restore` が、この用途の名前です）。`restore` の前には、`git diff` で、何が消えるかを見ましょう。

## 記録を取り消す道具：revert と reset

記録（コミット）してしまった後に「あれは間違いだった」と気づくこともあります。取り消す道具は、2つあります。**記録を打ち消す新しい記録を足す**道具（`revert`）と、**記録を巻き戻す**道具（`reset`）です。この2つは、似て見えて、まったく違う考え方です。次の表で、さきほどの `restore` も並べて、先に違いを見ておきましょう。

| 道具 | やること | 記録の一覧は | 使ってよい場面 |
| --- | --- | --- | --- |
| `git restore` | まだ記録していない編集を戻す | 変わらない | 自分の作業フォルダだけの話 |
| `git revert` | 指定した記録を**打ち消す新しい記録**を足す | **増える**（もとの記録も残る） | すでに `push` した記録を取り消すとき |
| `git reset` | 記録の一覧を**巻き戻す**（新しい記録を無かったことにする） | **減る** | まだ `push` していない、自分だけの記録のとき |

「`push` した後は、記録を書き換えない」。この回の一番大事な決まりです。理由は、あとの節で、実際に動かして見ます。

## まだ push していない記録を巻き戻す：reset

`git reset` は、「いまの場所（`HEAD`）を、前の記録に動かす」道具です。動かした後で、ステージと作業フォルダをどうするかを、3つの種類で決めます。

| 種類 | 記録 | ステージ | 作業フォルダの中身 |
| --- | --- | --- | --- |
| `--soft` | 巻き戻す | そのまま（変更はステージに残る） | そのまま |
| `--mixed`（何も付けない） | 巻き戻す | 巻き戻した記録に合わせる（置いた変更は降りる） | そのまま |
| `--hard` | 巻き戻す | 巻き戻した記録に合わせる | **記録の状態に戻す（編集が消える）** |

3つとも、同じ状況から試します。まず、まだ送っていない記録 `Add durian` を作ります。`add_line` は、上で作った関数です。

```python
add_line(work_dir, "durian")
run_git("log", "--oneline", "-1", cwd=work_dir)

# --soft：記録だけを巻き戻す。変更はステージに残る
run_git("reset", "--soft", "HEAD~1", cwd=work_dir)
run_git("log", "--oneline", "-1", cwd=work_dir)
run_git("status", "--short", cwd=work_dir)
print(open(os.path.join(work_dir, "memo.txt")).read())
```

`log` の一番上が `Add cherry` に戻り（`Add durian` の記録は一覧から消え）、`status --short` は `M  memo.txt`（ステージに置いた状態）、`memo.txt` には `durian` が残っています。「記録のやり直し」に向いています（メッセージを書き間違えたときなど）。

```python
# --mixed：記録を巻き戻し、ステージに置いた変更も降ろす。ファイルの中身は残る
run_git("commit", "-m", "Add durian", cwd=work_dir)     # いったん記録し直す
run_git("reset", "HEAD~1", cwd=work_dir)
run_git("status", "--short", cwd=work_dir)
print(open(os.path.join(work_dir, "memo.txt")).read())
```

今度は ` M memo.txt`（変更はステージから降りた）になり、`durian` の行は、ファイルに残っています。何も付けない `reset` は、この `--mixed` です。

```python
# --hard：記録も、ステージも、ファイルの中身も、巻き戻す
run_git("commit", "-am", "Add durian", cwd=work_dir)    # いったん記録し直す
run_git("reset", "--hard", "HEAD~1", cwd=work_dir)
run_git("status", "--short", cwd=work_dir)
print(open(os.path.join(work_dir, "memo.txt")).read())
```

`status --short` は何も出ず、`memo.txt` からは `durian` の行が**消えました**。記録の一覧からも、ファイルからも、ありません。

`reset --hard` の危なさは、**記録していない編集まで、いっしょに消える**ことです（第1回「この教材での AI の使い方」で見たとおり、戻せません）。なお、一度も `add` していない新しいファイル（`status --short` で `??` と出るもの）は、`reset --hard` では消えずに残ります。いま消えたのは、記録していた `Add durian` で、こちらは、少し事情が違います。

```python
run_git("reflog", "-4", cwd=work_dir)
```

`git reflog` は、「`HEAD` がどこに動いたか」の、手元だけの履歴を見せるコマンドです。巻き戻す前の記録の名前が残っていることがあり、それを使えば、戻せる場合があります（`reflog` を覚えておく、という程度で十分です）。ただし、これは手元にしかなく、いつまでも残る保証もありません。**消えたものは、戻せるかもしれない、と当てにしない**ようにします。

まとめると、`reset --hard` で消えて戻せないのは、**記録していない編集**です。記録済みのものは、`reflog` で探せる可能性がありますが、保証はありません。

### やってみよう

`add_line(work_dir, "durian")` のあとに、`reset --soft` の代わりに `reset --mixed HEAD~1` と書いて動かし、`status --short` が、`reset HEAD~1` と同じになることを確かめましょう。確かめたら、`git commit -am "Add durian"` で記録し直し、`git reset --hard HEAD~1` で、`durian` の行が無い状態に戻します（このあとの節は、`durian` が無い状態で進みます）。

## push した後の記録を、書き換えてはいけない

ここまでの `reset` は、**まだ `push` していない**記録に使いました。では、`push` した後の記録に `reset` を使うと、何が起きるでしょうか。実験してみます。

まず、間違った記録（`Add eggplant`）を作って、`push` します。

```python
add_line(work_dir, "eggplant")
run_git("push", cwd=work_dir)
run_git("log", "--oneline", cwd=site_dir)     # GitHub の代わりの側
```

次に、もう1人（別のコンピューターの、チームの仲間）が、そのリポジトリを `clone` して、記録を受け取った、という場面を作ります。そして、その人が、`reset --hard` で `Add eggplant` を消してから、別の記録を足して `push` しようとします。

```python
other_dir = os.path.join(tmp.name, "other")
run_git("clone", site_dir, other_dir, cwd=tmp.name)
run_git("config", "user.name", "Other", cwd=other_dir)
run_git("config", "user.email", "other@example.com", cwd=other_dir)

run_git("reset", "--hard", "HEAD~1", cwd=other_dir)    # push 済みの記録を、巻き戻す
add_line(other_dir, "fig")
run_git("push", cwd=other_dir)
```

`push` は、`rejected`（拒否された）と出て、失敗します。GitHub の側にある記録の一覧と、手元の一覧が、枝分かれしてしまったからです（`non-fast-forward` は、「一直線に足すだけでは、送れない」という意味です）。Git は、**他の人の記録を消してしまうかもしれない**ので、止めてくれています。表示の `hint` には「`git pull` してから」とありますが、ここでは `pull` しません（他の人の記録を取り込むやり方は、第7回「人と一緒に作る」で扱う予定です）。

ここで、`git push --force`（`--force` は「強制」という意味）を使えば、送れてしまいます。でも、強制すると、GitHub の側の記録が、手元のものに**上書き**されます。もし、仲間が、`Add eggplant` の後ろに自分の記録を足して送っていたら、その仲間の記録が、リモートから**消えます**。仲間の手元には、記録が残っていても、次に `push` や `pull` をするときに、食い違いで混乱します。

だから、`--force` は、他の人と共有している場所では、使いません（第1回「この教材での AI の使い方」の、消す・書き換えるコマンドの表にあったとおりです）。AI が「エラーを消すには `--force` を」と勧めてきても、使わずに、「他の人の記録が消えませんか」と聞き返します。

```python
run_git("log", "--oneline", cwd=site_dir)    # GitHub の代わりの側は、変わっていない
```

**共有した記録を取り消したいときは、書き換えずに、打ち消す記録を足します**。それが `revert` です。

## push した後の記録を取り消す：revert

`git revert` は、指定した記録の**逆の変更**を作って、**新しい記録**として足す道具です。もとの記録は、消えずに残ります。

```python
run_git("revert", "--no-edit", "HEAD", cwd=work_dir)     # 一番新しい記録（Add eggplant）を打ち消す
run_git("log", "--oneline", cwd=work_dir)
print(open(os.path.join(work_dir, "memo.txt")).read())
```

`--no-edit` は、「記録のメッセージを、Git が自動で付けたものにする（編集の画面を開かない）」という指定です。付けないと、メッセージを編集する画面が開いて、このコードの実行が止まってしまいます。

`log` の一番上には、`Revert "Add eggplant"` という新しい記録が増え、`Add eggplant` も残っています。`memo.txt` からは、`eggplant` の行が消えています。**一覧は減らず、増えました**。これなら、そのまま `push` しても、一直線に足すだけなので、受け付けられます。

```python
run_git("push", cwd=work_dir)
run_git("log", "--oneline", cwd=site_dir)
```

GitHub の代わりの側にも、`Revert "Add eggplant"` が届きました。ほかの人が `pull` すれば、`eggplant` が取り消されたことが、普通の変更として伝わります。

`revert` は、打ち消す相手の記録のあとで、同じ場所が書き換えられていると、うまく打ち消せないことがあります。そのときは、Git が止まって知らせます（そういうときの直し方は、この回では扱いません。AI に聞くときは、止まった画面の表示を、そのまま見せましょう）。

### やってみよう

新しいセルで `run_git("revert", "--no-edit", "HEAD", cwd=work_dir)` を動かし、`print(open(os.path.join(work_dir, "memo.txt")).read())` で中身を見てみましょう。打ち消した記録を、さらに打ち消すので、`eggplant` の行が戻ります。`revert` も、ただの記録なので、打ち消せることが分かります。確かめたら、同じセルをもう一度動かして、`eggplant` の行を、また消しておきます（この2つの記録は `push` していないので、手元だけの話です）。

## 実例：間違いに気づいたときの、選び方

使い方を、場面で整理しましょう。それぞれ、新しい練習用のリポジトリ（`new_repo` で作ります）で、順に確かめます。

**場面1：まだ記録していない編集を、やめたい**（`restore`）

```python
w1, s1 = new_repo("scene1")
write_file(w1, "memo.txt", "oops\n", mode="a")
run_git("diff", cwd=w1)                    # 何が消えるかを、先に見る
run_git("restore", "memo.txt", cwd=w1)
run_git("status", "--short", cwd=w1)       # 何も出ない
```

**場面2：記録したが、まだ `push` していない。やり直したい**（`reset`）

```python
w2, s2 = new_repo("scene2")
add_line(w2, "wrong")
run_git("reset", "--soft", "HEAD~1", cwd=w2)    # 変更はステージに残る
write_file(w2, "memo.txt", "apple\nright\n")    # 中身を直す
run_git("commit", "-am", "Add right", cwd=w2)
run_git("log", "--oneline", cwd=w2)
```

`Add wrong` は、一度も `push` していないので、一覧から消えても、誰にも迷惑がかかりません。

**場面3：すでに `push` した記録を、取り消したい**（`revert`）

```python
w3, s3 = new_repo("scene3")
add_line(w3, "wrong")
run_git("push", cwd=w3)
run_git("revert", "--no-edit", "HEAD", cwd=w3)
run_git("push", cwd=w3)
run_git("log", "--oneline", cwd=s3)
```

`Add wrong` と、それを打ち消す `Revert` の、両方が残ります。どの場面でも、使う前に、`git status` と `git log --oneline` を見る習慣をつけましょう。何を戻すのか、まだ `push` していないのかが、そこで分かります。

## 例題

### 問1（コードを少し変える）

次のリポジトリ `q1` で、`memo.txt` に `fig` の行を書き足し、`git diff` で `+fig` が見えることを確かめてから、`restore` で戻してください。最後に、`memo.txt` の中身が `apple` だけに戻ったことを、`print` で確かめます。

```python
q1, _ = new_repo("q1")    # _ は、使わない値（ここでは代わりのフォルダ）を受け取るための名前
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。まだ記録していないファイルの編集を、元に戻したいです。ただし、実行する前に、何が消えるのかを見たいです。答えは言わずに、ヒントを1つだけください。」

### 問2（コードを少し変える）

次のリポジトリ `q2` は、`Add apple`、`Add banana`、`Add cherry` と、記録が3つ並んでいます（`Add banana` と `Add cherry` は、まだ `push` していません）。`reset --soft HEAD~1` で、一番新しい記録を取り消し、`log --oneline` の行が2つになること、`status --short` に `M  memo.txt` と出ること、`memo.txt` に `cherry` の行が残っていることを確かめてください。確かめたら、`git commit -m "Add cherry"` で、記録し直します。

```python
q2, _ = new_repo("q2")
add_line(q2, "banana")
add_line(q2, "cherry")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。直前の記録だけを取り消して、変更はステージに残したいです。答えは言わずに、使うコマンドの名前のヒントを1つだけください。」

### 問3（自分で書く）

次のリポジトリ `q3` は、`apple`、`banana`、`cherry` の3つの記録があり、すべて `push` 済みです（`q3_site` は、GitHub の代わりのフォルダです）。`banana` の記録（`HEAD~1`）を、**書き換えずに**取り消して、`push` してください。`HEAD~1` を指定する `revert` を使います。最後に、`q3_site` で `git log --oneline` を見て、記録が4つに増えていることを確かめます。

```python
q3, q3_site = new_repo("q3")
for name in ["banana", "cherry"]:
    write_file(q3, name + ".txt", name + "\n")
    run_git("add", name + ".txt", cwd=q3)
    run_git("commit", "-m", "Add " + name, cwd=q3)
run_git("push", cwd=q3)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。すでに push した、少し前の記録を、記録の一覧を書き換えずに取り消したいです。答えは言わずに、使うコマンドの名前と、記録の指定のしかたのヒントを1つだけください。」

### 問4（自分で書く）

次の3つの場面に、使う道具（`restore`、`revert`、`reset`）を選んで、下のセルのコメントに、理由を一言添えて書いてください（コードは動かしません）。

1. まだ記録していない編集を、全部捨てたい
2. すでに `push` した記録に誤りが見つかり、取り消したい
3. まだ `push` していない、直前の記録のメッセージを書き間違えたので、記録をやり直したい

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の restore、revert、reset の違いを、『まだ push していないか』『消えるものは何か』の2つの見方で、表にまとめてください。ただし、問題の答えは言わないでください。」

## この回のポイント

- 戻す前に、`git status`、`git diff`、`git log --oneline` で、いまの様子と、何が変わるかを見る
- `restore` は、記録していない編集を戻す（その編集は、戻せなくなる）。`revert` は、打ち消す新しい記録を足す（記録は減らない）。`reset` は、記録を巻き戻す（一覧が減る）
- `push` した後の記録は、書き換えない。取り消したいときは `revert` を使い、`reset` と `push --force` は、共有した記録には使わない
- `reset --hard` は、記録していない編集を消す。記録済みのものも、戻せるとは限らない

## 解答

### 問1の解答

```python
write_file(q1, "memo.txt", "fig\n", mode="a")
run_git("diff", cwd=q1)                       # +fig が見える
run_git("restore", "memo.txt", cwd=q1)
print(open(os.path.join(q1, "memo.txt")).read())    # apple だけ
```

`diff` に `+fig` が出て、`restore` のあとの `print` は `apple` だけになります。`fig` の行は、記録していなかったので、もう戻せません。

### 問2の解答

```python
run_git("reset", "--soft", "HEAD~1", cwd=q2)
run_git("log", "--oneline", cwd=q2)             # 2行
run_git("status", "--short", cwd=q2)            # M  memo.txt
print(open(os.path.join(q2, "memo.txt")).read())    # cherry が残っている
run_git("commit", "-m", "Add cherry", cwd=q2)   # 記録し直す
```

`log` は `Add banana` と `Add apple` の2行、`status --short` は `M  memo.txt`、`memo.txt` には `cherry` の行が残っています。`--soft` は、記録だけを巻き戻し、変更をステージに残すからです。

### 問3の解答

```python
run_git("revert", "--no-edit", "HEAD~1", cwd=q3)
run_git("push", cwd=q3)
run_git("log", "--oneline", cwd=q3_site)        # 4行
```

`Revert "Add banana"` が増えて、`log` は4行になります。`banana.txt` というファイルは、作業フォルダから消えています（`git ls-files` で確かめられます）。`banana` と `cherry` を別のファイルにしてあるので、`cherry` の記録とぶつからず、打ち消せます。

### 問4の解答

```text
1: restore  （まだ記録していない編集を戻す。その編集は消えて戻せないので、先に git diff で見る）
2: revert   （push 済みなので、書き換えずに、打ち消す記録を足す）
3: reset --soft  （まだ push していない自分だけの記録なので、巻き戻せる。変更を残すので --soft）
```

3 は、`reset --mixed`（何も付けない `reset`）でも、記録をやり直せます。`--hard` は、変更が消えるので、ここでは使いません。

次の回：第6回「ゲームやページを公開する」
