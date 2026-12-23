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

# 教材13「Git と GitHub」第1回　この教材での AI の使い方

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/13_git/01_ai_in_this_book.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- Git や GitHub の用語、エラーメッセージの意味を、AI に聞いて理解できる
- AI が出した Git のコマンドを、実行する前に「何が変わるか」を確かめられる
- 消す・書き換えるコマンド（`reset --hard`、`push --force` など）の危なさと、トークン（合い言葉のようなもの）を AI や他人に渡してはいけない理由が分かる

## 先に済ませておく回

なし

## この教材で AI を使う場面

この教材は、コードを**保存して記録し、公開し、人と一緒に作る**ための道具、Git と GitHub を、使う側の目で学ぶ教材です。Git や GitHub は、画面や用語、コマンドが多く、初めてだと「何をしているのか」が分かりにくい道具です。そこで、AI に聞きながら進めることになります。

AI に聞きたくなる場面は、だいたい次の3つです。

1. 言葉の意味が分からない（リポジトリ、コミット、ブランチ、など）
2. エラーや、見慣れない表示が出た
3. 「こうしたいが、どのコマンドを打てばよいか」を教えてほしい

この回では、AI の返事の例を `text` のブロックで見せます。**実際に AI を呼び出してはいません**。AI の返事は、聞くたびに、また AI の種類によって変わります。ここに載せているのは「例えばこう返ってくることがある」という見本です。Git や GitHub の画面や機能は変わることがあるので、画面の細かい説明は、この回では扱いません。

この回に出てくる Git や GitHub の言葉の中身は、第2回「Git と GitHub とは」から説明します。ここでは、意味が分からなくても、動かして進められるようにしてあります。

## 言葉の意味を聞く

Git の言葉は、日常の言葉と少し違う使い方をされます。分からない言葉が出たら、次の点を伝えて聞くと、深さの合った説明が返ってきやすくなります。

- 自分がどこまで分かっているか（例：「Python は書けるが、Git は初めてです」）
- どこで出てきた言葉か
- 例え話がほしいか、実際の画面や操作で見たいか

```text
Git の初心者です。教材で「コミット」という言葉が出てきました。
Python は書けますが、Git は初めてです。
「コミット」とは何か、身近な例を1つ使って説明してください。
そのあとで、「保存」とは何が違うのかも教えてください。
```

例えば、次のような返事が返ってくることがあります（見本です）。

```text
コミットとは、「ここまでの変更を、1つの記録として残すこと」です。
例えば、レポートを書いていて、「第1章を書き終えた」ところで
日付とひと言のメモを付けて写しを残すイメージです。
普通の保存は、いまの状態で前の状態を上書きしますが、
コミットは前の記録も残るので、あとから見返したり戻したりできます。
```

読んだら、**自分の言葉で言い直して**、AI に合っているかを見てもらいます（教材1 第1部 第14回「AI を先生として使いこなす」の「自分の理解を確かめてもらう」と同じ形です）。

## 実際に動かして確かめる（使い捨てのフォルダの中で）

AI の説明は、**動かして確かめる**のがいちばんです。Git は、練習用の使い捨てのフォルダを作れば、何度失敗しても困りません。ここでは Python の `tempfile` で一時的なフォルダを作り、その中だけで Git を動かします。このフォルダは、プログラムが終わると消えます。

ノートブックのコードは Python で書いてあります。Python を習っていなくても、上から順に動かして表示を見れば進められます（Colab が初めてなら、教材1 第1部 第1回「Colab の使い方」を見てください）。書き方の細かい所が気になったら、AI に「この行は何をしていますか」と聞いてください。

次のセルは、Git のコマンドを Python から呼ぶ小さな道具 `run_git` を作ります。`def` は、まとめた手順に名前を付ける書き方（関数）です。`subprocess.run` は、Python から別のコマンド（ここでは `git`）を動かす関数です。`cwd=repo_dir` は「このフォルダの中で動かす」という指定なので、**必ず練習用のフォルダの中だけで**動きます。名前やメールアドレスは、練習用のダミーを、その場だけで渡します（自分のコンピューターの Git の設定には触れません）。

```python
import os
import subprocess
import tempfile

# 練習用の一時フォルダ（終わると消える）
tmp = tempfile.TemporaryDirectory()
repo_dir = tmp.name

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

def run_git(*args):
    """練習用フォルダの中で git を動かし、出力を表示する"""
    result = subprocess.run(
        ["git", *args], cwd=repo_dir, env=git_env,
        capture_output=True, text=True,
    )
    print("$ git " + " ".join(args))
    print((result.stdout + result.stderr).strip())

run_git("init", "-b", "main")
```

`Initialized empty Git repository ...` のような表示が出ます（フォルダの名前は、動かすたびに違います）。これで、練習用のフォルダが、Git が記録を取る場所（**リポジトリ**）になりました。リポジトリの意味は、第2回「Git と GitHub とは」で説明します。

ファイルを1つ作って、記録（コミット）を1つ残してみます。`with open(ファイルの場所, "w") as f:` は、ファイルを書き込み用に開く書き方で、`"w"` は新しく書く（前の中身は消える）、後で出てくる `"a"` は末尾に書き足す、という意味です。`os.path.join` は、フォルダの名前とファイルの名前をつなげて、ファイルの場所を作ります。

```python
# ファイルを1つ作る
with open(os.path.join(repo_dir, "memo.txt"), "w") as f:
    f.write("first line\n")

run_git("add", "memo.txt")                       # 記録に入れるファイルを選ぶ
run_git("commit", "-m", "first memo")            # 記録を1つ残す
run_git("log", "--oneline")                      # 記録の一覧を見る
```

`log` の表示に、`first memo` という記録が1行出ます（行頭の英数字は、記録ごとの印で、動かすたびに違います）。

### やってみよう

`memo.txt` に1行足して、もう1つ記録を残してみましょう。次のセルを動かします。

```python
with open(os.path.join(repo_dir, "memo.txt"), "a") as f:
    f.write("second line\n")

run_git("add", "memo.txt")
run_git("commit", "-m", "add second line")
run_git("log", "--oneline")
```

記録が2行になれば成功です。やり直したいときは、上の、`tempfile.TemporaryDirectory()` を使ったセルから実行し直すと、新しい空のフォルダで始められます（練習用なので、元に戻す必要のあるものはありません）。

## AI が出したコマンドを、実行する前に確かめる

AI に「Git でこうしたい」と頼むと、コマンドが返ってきます。**そのまま貼り付けて実行しない**で、まず次の3つを確かめます。

1. **何をするコマンドか**：AI に「このコマンドは、何をしますか。ファイルや記録は消えますか」と聞く
2. **戻せるか**：実行したあと、元に戻せるのか
3. **どこで動かすか**：練習用のフォルダか、大事なデータの入ったフォルダか

```text
次のコマンドを実行しようと思っています。Git の初心者です。
  git reset --hard HEAD~1
1. このコマンドは何をしますか。
2. ファイルの中身や、記録は、消えますか。あとから戻せますか。
3. 実行する前に、安全に確かめる方法はありますか。
```

例えば、次のような返事が返ってくることがあります（見本です）。

```text
このコマンドは、直前の記録を取り消し、ファイルの中身もその前の状態に戻します。
まだ記録していない変更（コミットしていない編集）は、消えて戻せなくなります。
実行する前に `git status` と `git log --oneline` で、いまの状態を確かめてください。
```

返事を読んだら、**使い捨てのフォルダで実際に動かして、本当にそうなるか**を確かめます。次のセルは、記録していない編集が、`reset --hard` で消えることを見せます。

```python
memo_path = os.path.join(repo_dir, "memo.txt")

# 記録していない編集を、わざと加える
with open(memo_path, "a") as f:
    f.write("unsaved line\n")

print("--- reset の前 ---")
print(open(memo_path).read())

run_git("status", "--short")          # M は「記録していない変更あり」の印

run_git("reset", "--hard")            # 記録していない変更を、すべて捨てる

print("--- reset の後 ---")
print(open(memo_path).read())         # unsaved line が消えている
```

`reset` の前には `unsaved line` が見えて、後には消えています。この消えた行は、**記録していなかったので、Git でも戻せません**。見本の説明のうち「記録していない変更は消える」という所が合っていることを、練習用のフォルダで確かめられました。ここでは `HEAD~1` を付けずに動かしたので、記録は取り消していません。`HEAD~1` は「いまの記録の1つ前」という意味で、これを付けると、さらに直前の記録も取り消されます（くわしくは、第5回「変更の記録と戻し方」で説明します）。そちらも、確かめるなら使い捨てのフォルダで動かします。

### やってみよう

`unsaved line` を足すセルを、`reset --hard` の**前に** `git add memo.txt` と `git commit -m "keep it"` を入れて動かし直してみましょう。今度は、記録してあるので、`reset --hard` は何も消しません（`git log --oneline` で記録が残っていることを確かめます）。やり直したいときは、`tempfile.TemporaryDirectory()` のセルから実行し直します。

## 消す・書き換えるコマンドは、特に気をつける

Git のコマンドには、記録や変更を**消す・書き換える**ものがあります。AI が「これでうまくいきます」と出してくることもあるので、名前を覚えておきましょう。

| コマンド | 起きること |
| --- | --- |
| `git reset --hard` | 記録していない変更を捨て、前の状態に戻す（上で確かめました） |
| `git push --force` | GitHub 上の記録を、手元の記録で**上書き**する。ほかの人の記録が消えることがある |
| `git clean -fd` | Git が管理していないファイルを、まとめて削除する |
| `git checkout .` や `git restore .` | まだ `git add` していない編集を、すべて元に戻す（編集が消える） |

次の3つの習慣をつけます。

- **実行する前に `git status` を見る**。何が変わっているかが分かる
- **大事な変更は、先にコミットしておく**。コミットした記録は、あとで探せば戻せることが多い
- 意味が分からないコマンドは、**実行しないで、先に AI に聞く**。聞いても不安なら、使い捨てのフォルダで先に動かす

AI に「エラーを消して」と頼むと、`--force` を付けた命令が返ってくることがあります。**エラーは、何かを守るための知らせであることが多い**ので、消す前に、何と言っているのかを AI に聞きます。

```text
git push したら、次のエラーが出ました。Git の初心者です。
  ! [rejected] main -> main (fetch first)
このエラーは、何を知らせていますか。
--force を付けると解決すると言われましたが、付けると何が起きますか。
付けずに解決する方法はありますか。
```

## トークンやパスワードを AI に渡さない

GitHub を使うと、自分のアカウントを守るための**トークン**（パスワードの代わりに使う、長い文字列）を使う場面が出てきます。トークンは、持っている人が、あなたのアカウントでリポジトリを書き換えられる鍵です。次のことを守ります。

- **トークン、パスワード、鍵のファイルの中身は、AI のチャットに貼らない**。エラーの文を貼るときも、中に入っていないか確かめて、入っていたら `xxxx` のように隠してから貼る
- **コードやノートブックの中に、トークンを書かない**。GitHub で公開すると、世界中の人に見えてしまう。一度公開したら、削除しても写しが残るかもしれないので、そのトークンは**作り直す**
- AI が「トークンを、このコードの中に書いてください」と言ってきても、書かずに、別の安全な置き方（Colab の「シークレット」などの機能。くわしくは、第4回「Colab から GitHub に保存する」で扱う予定です）を聞く
- 誰かが「トークンを教えて」と言ってきたら、断る。AI も、人も、同じ

```text
次のエラーを貼ります。トークンらしい文字列は、xxxx に置き換えてあります。
  remote: Invalid username or password.
  fatal: Authentication failed for 'https://github.com/xxxx/xxxx.git/'
何が起きていますか。トークンを作り直す手順は、どこで確かめればよいですか。
```

## この教材の進め方

この教材の各回は、次の順で進みます。

1. 短い説明
2. コードや操作
3. 結果を見る
4. 「やってみよう」（少し変えて動かす）

その後に、実例、例題、「この回のポイント」、解答、の順に並んでいます。

- **Colab で開いて、上から順に実行します**。途中のセルを飛ばすと、エラーになることがあります。エラーになったら、上のセルから実行し直します
- Git を試すときは、この回のように**使い捨てのフォルダ**か、練習用に作ったリポジトリで動かします。自分の大事なフォルダや、すでにあるリポジトリで、いきなり試さないようにします
- GitHub のサイトでの操作は、画面が変わることがあります。画面の細かい位置よりも、「何をしたいか」を覚えておき、見つからないときは AI に聞きます
- 分からない所は、この回で見た聞き方で、AI に聞きます。**答えを先に聞かず、まず自分で動かして、予想と比べます**
- 例題は、まず自分で解きます。詰まったら、各問に付けた「詰まったら AI にこう聞いてみよう」を使い、ヒントを1つだけもらいます
- 授業や課題のルールで AI の使い方が決まっているときは、それに従ってください

## 実例：AI の出したコマンドを、使い捨てのフォルダで確かめる

「間違えて記録した内容を、ひとつ前に戻したい。ただし、ファイルは残したい」と AI に頼んだら、次のような返事が返ってきたとします（見本です）。

```text
git reset --soft HEAD~1 を使ってください。
直前の記録だけを取り消し、ファイルの中身は、そのまま残ります。
```

`--hard` と `--soft` は、名前が似ていますが、結果が違います。この返事が本当かを、新しい使い捨てのフォルダで確かめます。

```python
# 新しい練習用フォルダ（上のフォルダとは別）
tmp2 = tempfile.TemporaryDirectory()
repo_dir = tmp2.name            # run_git は、この名前のフォルダの中で動く

run_git("init", "-b", "main")

note_path = os.path.join(repo_dir, "note.txt")
with open(note_path, "w") as f:
    f.write("version 1\n")
run_git("add", "note.txt")
run_git("commit", "-m", "version 1")

with open(note_path, "w") as f:
    f.write("version 2 (typo)\n")
run_git("add", "note.txt")
run_git("commit", "-m", "version 2")

print("--- soft reset の前 ---")
run_git("log", "--oneline")

run_git("reset", "--soft", "HEAD~1")    # 直前の記録だけを取り消す

print("--- soft reset の後 ---")
run_git("log", "--oneline")             # 記録が1つに減る
print(open(note_path).read())           # ファイルの中身は version 2 のまま残る
```

記録は2つから1つに減りますが、`note.txt` の中身は `version 2 (typo)` のまま残っています。AI の説明のとおりでした。もし返事が `--hard` だったら、この中身は消えていました。**説明を読むだけでなく、使い捨てで動かして確かめる**と、間違いに気づけます。

流れを振り返ります。

1. AI にコマンドを出してもらう
2. 何が起きるか（消えるか、戻せるか）を、AI に聞く
3. 使い捨てのフォルダで、同じ操作を動かして確かめる
4. 確かめてから、本物のリポジトリで実行する

## 例題

### 問1（コードを少し変える）

次のコードは、使い捨てのフォルダに `a.txt` を作り、記録を1つ残します。動かしたあと、下の空のセルで、`b.txt`（中身は `hello`）を作って、同じように記録を残し、`git log --oneline` で記録が2行になることを確かめてください。

```python
tmp3 = tempfile.TemporaryDirectory()
repo_dir = tmp3.name

run_git("init", "-b", "main")
with open(os.path.join(repo_dir, "a.txt"), "w") as f:
    f.write("first\n")
run_git("add", "a.txt")
run_git("commit", "-m", "add a")
run_git("log", "--oneline")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。Python から、すでにあるフォルダの中に新しいファイルを作って、git add と git commit をしたいです。答えは言わずに、ヒントを1つだけください。」

### 問2（コードを少し変える）

問1のフォルダ（`tmp3`）で、`a.txt` に、記録せずに1行足してから `git status --short` を動かし、`M` の印が付くことを見てください。そのあと `git reset --hard` を動かして、足した行が消えることを `print(open(...).read())` で確かめます。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。記録していない編集を、git reset --hard で捨てたときに、ファイルの中身がどうなるかを確かめたいです。答えは言わずに、確かめる手順のヒントを1つだけください。」

### 問3（自分で書く）

次の文は、AI の返事の例（見本）です。この返事のとおりに動くかを、新しい使い捨てのフォルダで確かめてください。

```text
git commit --amend -m "new message" を使うと、直前の記録のメッセージを書き換えられます。
```

手順は、(1) 新しい練習用フォルダを作る、(2) `c.txt` を作って、`old message` というメッセージで記録する、(3) 上のコマンドで、メッセージを `new message` に変える、(4) `git log --oneline` でメッセージが変わったか確かめる、です。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。git commit --amend で直前の記録のメッセージを変えたいです。答えは言わずに、run_git を使った書き方のヒントを1つだけください。」

### 問4（自分で書く）

次の文章を読んで、考えたことを、下のセルのコメントに2〜3行で書いてください（コードは動かしません）。

> AI に、`git push` のエラーを貼って相談したら、「次のコマンドで解決します。`git push --force https://user:ghp_abc123...@github.com/user/sample.git`」と返ってきた。

どこが危ないでしょうか。2つ以上、挙げてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。AI が出した git push のコマンドに、--force と、長い文字列が入っていました。答えは言わずに、危ないかもしれない所を見つけるヒントを1つだけください。」

## この回のポイント

- 言葉やエラーは、自分がどこまで分かっているかと、出てきた場所を伝えて聞く。聞いたら、自分の言葉で言い直す
- AI が出したコマンドは、そのまま実行せず、「何が変わるか、消えるか、戻せるか」を聞く。そして、使い捨てのフォルダ（`tempfile`）で動かして確かめる
- `reset --hard`、`push --force`、`clean -fd` のように、消す・書き換えるコマンドは、`git status` を見て、先にコミットしてから、慎重に使う。エラーは、`--force` で消す前に、意味を聞く
- トークン、パスワード、鍵は、AI のチャットにもコードにも書かない。うっかり公開したら、作り直す
- 各回は、Colab で開いて上から順に動かす。例題は、まず自分で考え、詰まったらヒントを1つだけもらう

## 解答

### 問1の解答

```python
with open(os.path.join(repo_dir, "b.txt"), "w") as f:
    f.write("hello\n")
run_git("add", "b.txt")
run_git("commit", "-m", "add b")
run_git("log", "--oneline")
```

`log` に `add b` と `add a` の2行が出ます。`run_git` は、変数 `repo_dir` のフォルダの中で動くので、問1のセルで `repo_dir = tmp3.name` に切り替えたあと、同じフォルダに記録が積み重なります。

### 問2の解答

```python
a_path = os.path.join(repo_dir, "a.txt")
with open(a_path, "a") as f:
    f.write("extra line\n")

run_git("status", "--short")     # M a.txt のように出る
run_git("reset", "--hard")
print(open(a_path).read())       # first だけに戻る
```

`status` に `M a.txt` のような行が出ます。`reset --hard` のあとは、`extra line` が消えて `first` だけに戻ります。記録していなかった行は、Git でも戻せません。

### 問3の解答

```python
tmp4 = tempfile.TemporaryDirectory()
repo_dir = tmp4.name

run_git("init", "-b", "main")
with open(os.path.join(repo_dir, "c.txt"), "w") as f:
    f.write("c\n")
run_git("add", "c.txt")
run_git("commit", "-m", "old message")
run_git("commit", "--amend", "-m", "new message")
run_git("log", "--oneline")
```

`log` には `new message` の1行だけが出て、`old message` は残りません。`--amend` は、直前の記録を**作り直す**コマンドなので、記録の印も変わります。すでに GitHub に送った記録に使うと、手元と GitHub の記録が食い違い、`--force` が必要になることがあります。ですから、送る前の記録にだけ使うのが安全です。

### 問4の解答

例えば、次のような点が危ないです。

- `--force` は、GitHub 上の記録を上書きするので、ほかの人の記録が消えることがある。エラーの意味を聞かずに付けてはいけない
- コマンドの中に、トークンらしい文字列（`ghp_...`）が入っている。そのまま実行すると、履歴に残ったり、画面を見せたときに漏れたりする。AI のチャットにも貼らない
- AI が出したコマンドを、何が起きるか確かめずに実行しようとしている。まず使い捨てのフォルダで試すか、AI に意味を聞く

次の回：第2回「Git と GitHub とは」
