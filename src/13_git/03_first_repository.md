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

# 教材13「Git と GitHub」第3回　最初のリポジトリを作る

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/13_git/03_first_repository.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」。この教材での聞き方は、第1回「この教材での AI の使い方」にあります）

## この回でできるようになること

- GitHub にリポジトリを作るときの項目（名前、公開か非公開か、README）が何を意味するか説明できる
- 手元で、名前の設定、`git init`、最初の記録（コミット）、`.gitignore` までを一通りやれる
- 手元のリポジトリを、リモートに登録して `push` し、届いたことを確かめられる

## 先に済ませておく回

第2回「Git と GitHub とは」（Git と GitHub の違い、作業フォルダ・ステージ・記録の3つの場所、`push` と `clone` の流れを使います）

## 最初のリポジトリを作る道は2つある

第2回「Git と GitHub とは」で、リポジトリは「Git が記録を取る場所（フォルダ）」、GitHub は「インターネット上に、Git のリポジトリを置いておける場所」だと見ました。最初のリポジトリを作る道は、2つあります。

1. **GitHub で先に作って、手元に複製する**（`clone`）
2. **手元で先に作って、GitHub に送る**（`git init` のあと、`remote add` と `push`）

どちらでも、できあがるものは同じです。この回では、2つとも流れを見ます。GitHub の画面の操作は、この回では実際には動かさず、文章で説明します。手元の操作は、第2回と同じように、一時的なフォルダの中だけで動かして確かめます。GitHub の代わりには、同じコンピューターの中の別のフォルダを使うので、インターネットにはつながりません。

## GitHub で、最初のリポジトリを作る

GitHub のアカウントがまだなら、まず GitHub のサイトでアカウントを作ります（無料で作れます）。アカウントを作るとき、メールアドレスの確認などが求められます。これは、画面の案内に沿って、自分で進めてください。パスワードは、他人や AI には教えません。

アカウントができたら、画面の上のほうにある「新しいリポジトリを作る」ためのボタン（「＋」の印や、「New」と書かれたボタンなど。見た目は変わることがあります）から、作成の画面を開きます。画面には、次のような項目があります（名前や並び順は変わることがあります）。

| 項目 | 何を決めるか | この教材での目安 |
| --- | --- | --- |
| リポジトリの名前 | 英数字とハイフンで、中身が分かる名前を付ける。後から変えられるが、アドレスも変わる | 例：`reading-notes` |
| 説明（Description） | 1行の説明。空でもよい | 例：本の感想を書きためる |
| 公開か非公開か（Public / Private） | Public は、誰でも見られる。Private は、自分と、許可した人だけが見られる | 迷ったら Private |
| README を追加する（Add a README file） | `README.md`（そのリポジトリの説明を書くファイル）を、最初から入れるか | 道1（GitHub で先に作る）なら、入れておくと `clone` してすぐ使える。道2（手元で先に作る）なら入れない（下の注意） |
| `.gitignore` や、ライセンスの選択 | 入れないファイルの一覧、他の人にどう使ってよいかの決まり | この回は、選ばなくてよい |

道2（手元で先に作って送る）のときは、README も `.gitignore` もライセンスも入れずに、**空のリポジトリ**として作ります。GitHub の側に最初から記録があると、手元の記録とつながらず、`push` が断られるからです。

作成のボタンを押すと、リポジトリのページが開きます。そこに、このリポジトリの**アドレス**（URL）が出ています。たとえば、次のような形です。

```text
https://github.com/<あなたのユーザー名>/reading-notes.git
```

`<あなたのユーザー名>` は、自分の GitHub のユーザー名に読み替えてください。画面の「Code」と書かれたボタン（見た目は変わることがあります）を押すと、このアドレスをコピーできます。手元に複製するときは、このアドレスを `git clone` に渡します。

```text
git clone https://github.com/<あなたのユーザー名>/reading-notes.git
```

### 公開にするときに気をつけること

Public にしたリポジトリは、**インターネットの誰でも**見られます。記録（コミット）も、過去の分まで全部です。次のものは、公開のリポジトリに入れないでください。

- パスワード、トークン（合い言葉のようなもの）、API キー
- 住所や電話番号など、個人的な情報
- 他の人が書いたもので、載せてよいか分からないもの

一度 GitHub に送ったものは、あとから消したつもりでも、記録に残っていることがあります。「入れてしまってから消す」のではなく、**入れない**ようにするのが大事です。もしパスワードやキーを送ってしまったら、ファイルを消すだけでは足りないので、そのパスワードやキーを変える（使えなくする）ことを先にします。この回の後半の `.gitignore` が、その助けになります。

## 手元の準備：自分の名前を Git に教える

記録（コミット）には、「誰が記録したか」として、名前とメールアドレスが付きます。これを Git に教えるのが、`git config` です。自分のコンピューターで使うときは、次のように1回だけ設定します（`--global` は、そのコンピューターの全部のリポジトリに使う、という意味です）。

```text
git config --global user.name "あなたの名前（ニックネームでもよい）"
git config --global user.email "あなたのメールアドレス"
```

注意があります。公開のリポジトリでは、記録に付いた名前とメールアドレスも、誰でも見られます（`clone` して `git log` を見れば分かります）。メールアドレスを公開したくないときは、GitHub の設定にある、メールアドレスを隠すための仕組み（GitHub が用意した、`noreply` を含む代わりのメールアドレスを使える機能。名前や場所は変わることがあります）を調べ、その代わりのアドレスを `user.email` に設定してください。設定は、これから作る記録にだけ効きます。すでに送った記録のメールアドレスは、変わりません。分からなければ、AI に「GitHub で、コミットに自分のメールアドレスを載せない方法は？」と聞いてみましょう。

この回の練習では、`--global` ではなく、**練習用のフォルダの中だけ**に効く設定をします。自分のコンピューターの設定は、書き換えません。

## 手元で、最初のリポジトリを作る

第2回と同じ道具（`run_git` と `write_file`）を用意します。今回は、名前の設定を自分で練習するので、第2回のように環境変数でダミーの名前を渡すことは、しません。`GIT_CONFIG_GLOBAL` と `GIT_CONFIG_SYSTEM` に `os.devnull`（何も書かれていない空の場所）を渡して、自分のコンピューターの Git の設定を読まないようにしています。

`def` は、まとめた手順に名前を付ける書き方（関数）です。`subprocess.run` は、Python から別のコマンド（ここでは `git`）を動かす関数です。細かい書き方が気になったら、AI に「この行は何をしていますか」と聞いてください。

```python
import os
import subprocess
import tempfile

# 練習用の一時フォルダ（終わると消える）
tmp = tempfile.TemporaryDirectory()
work_dir = os.path.join(tmp.name, "reading-notes")
os.makedirs(work_dir)

# 自分の Git の設定を読まないようにする
git_env = dict(os.environ)
git_env.update({
    "GIT_CONFIG_GLOBAL": os.devnull,
    "GIT_CONFIG_SYSTEM": os.devnull,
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

# フォルダを、リポジトリにする（記録の流れの名前を main にする）
run_git("init", "-b", "main")
```

`Initialized empty Git repository in ...` のような表示が出ます（フォルダの場所は、動かすたびに違います）。これで、`reading-notes` フォルダがリポジトリになりました。フォルダの中には、Git が記録を入れておくための `.git` という隠しフォルダができています。この中身は、自分で触らないようにします。

次に、練習用のフォルダの中だけで効く、名前の設定をします。`--global` を付けずに `git config` を使うと、いま開いているリポジトリの中だけに設定が保存されます。

```python
run_git("config", "user.name", "Practice")
run_git("config", "user.email", "practice@example.com")

run_git("config", "user.name")     # 設定した名前を表示する
run_git("config", "user.email")
```

`Practice` と `practice@example.com` が表示されます。練習用のダミーです。

### 最初の記録を作る

最初のファイルとして、`README.md` を作ります。`README.md` は、リポジトリの入り口に置く、説明のファイルです。GitHub では、リポジトリのページを開くと、この中身が最初に表示されます。`.md` は Markdown という書き方のファイルで、`#` で始まる行は見出しになります。

```python
write_file(work_dir, "README.md", "# reading-notes\n\n本の感想を書きためるリポジトリです。\n")

run_git("status", "--short")       # ?? README.md（Git はまだ知らない）
run_git("add", "README.md")
run_git("commit", "-m", "Add README")
run_git("log", "--oneline")        # 記録が1行
```

`-m` の後ろの文は、**コミットメッセージ**です。後から履歴を見たときに、「その記録で何をしたか」が分かる短い文を書きます。「`Add README`」（README を足した）のように、何をしたかを一言で書くと、後で自分も他の人も助かります。「あれ」「修正」だけでは、後で何のことか分からなくなります。

### やってみよう

`notes.txt` というファイルを作り、`add` して、`Add first note` というメッセージで記録しましょう。最後に `git log --oneline` で、記録が2行になったことを確かめます。

```python
write_file(work_dir, "notes.txt", "1冊目：面白かった\n")
run_git("add", "notes.txt")
run_git("commit", "-m", "Add first note")
run_git("log", "--oneline")        # 記録が2行
```

この後の説明は、このセルを動かして記録が2行になった前提で進みます。やり直したいときは、`tempfile.TemporaryDirectory()` のセルから実行し直します（練習用の一時フォルダなので、元に戻す必要のあるものはありません）。

## 記録に入れないファイル：`.gitignore`

作業をしていると、**記録に入れたくないファイル**ができます。たとえば、次のようなものです。

- パスワードやトークンを書いたファイル（公開のリポジトリに入れると、誰にでも見えてしまう）
- プログラムが自動で作る、一時的なファイルやログ
- 自分だけのメモで、他の人に見せたくないもの

こうしたファイルを、Git に「**無視してください**」と伝えるのが、`.gitignore` というファイルです。リポジトリの一番上のフォルダに置き、無視したいファイルの名前や、名前の形を1行ずつ書きます。`*` は「何でも」の意味なので、`*.log` は「`.log` で終わるファイル全部」になります。

まず、無視したいファイルを2つ作って、Git がどう見るかを確かめます。パスワードのファイルは、本物は絶対に作らず、練習ではダミーの文字を入れます。

```python
write_file(work_dir, "debug.log", "dummy log\n")
write_file(work_dir, "secret.txt", "dummy-password-not-real\n")

run_git("status", "--short")       # ?? debug.log と ?? secret.txt が見える
```

`debug.log` と `secret.txt` が `??`（Git がまだ知らない）として出ます。このまま `git add .`（今のフォルダの全部をステージに置く）をすると、2つとも記録に入ってしまいます。そうならないように、`.gitignore` を作ります。

```python
write_file(work_dir, ".gitignore", "*.log\nsecret.txt\n")

run_git("status", "--short")       # debug.log と secret.txt が消え、.gitignore が出る
```

`debug.log` と `secret.txt` は、もう表示されません。かわりに、`.gitignore` というファイル自体が `??` で出ます。`.gitignore` は、みんなに共有するもの（「これは入れない」という決まり）なので、記録に入れます。

```python
run_git("add", ".gitignore")
run_git("commit", "-m", "Add .gitignore")
run_git("status", "--short")       # 何も出ない（無視しているファイルは出ない）
run_git("log", "--oneline")        # 記録が3行
```

注意：`.gitignore` は、**まだ記録に入れていないファイル**にしか効きません。すでに記録に入れてしまったファイルを、あとから `.gitignore` に書いても、記録から消えるわけではありません。だから、`.gitignore` は、**最初のほうで作る**のが良いのです。

### やってみよう

`.gitignore` に、`*.tmp` の行を足してみましょう。`work.tmp` を作って、`git status --short` に出ないことを確かめます。確かめたあとは、`.gitignore` を元の2行に戻しておきます。

```python
write_file(work_dir, ".gitignore", "*.tmp\n", mode="a")
write_file(work_dir, "work.tmp", "dummy\n")
run_git("status", "--short")       # work.tmp は出ない。.gitignore は " M"（変更あり）で出る

# 元に戻す：.gitignore を2行に戻し、work.tmp を消す
write_file(work_dir, ".gitignore", "*.log\nsecret.txt\n")
os.remove(os.path.join(work_dir, "work.tmp"))
run_git("status", "--short")       # 何も出ない
```

## 手元のリポジトリを、リモートに送る

手元で記録を作ったので、リモートに送ります。GitHub では、リモートのリポジトリは、先ほどの画面で（道2なので、README などを入れずに空で）作ります。ここでは、第2回「Git と GitHub とは」と同じく、同じコンピューターの中の別のフォルダ（`--bare` のリポジトリ）を、GitHub の代わりに使います。

```python
remote_dir = os.path.join(tmp.name, "remote.git")
os.makedirs(remote_dir)
run_git("init", "--bare", "-b", "main", cwd=remote_dir)   # GitHub の代わり

# 手元に「origin という名前で、この場所がリモート」と登録する
run_git("remote", "add", "origin", remote_dir)
run_git("remote", "-v")            # 登録した場所が表示される
```

`origin`（オリジン）は、リモートに付ける名前です。慣習として、最初に登録するリモートは、この名前にします。本物の GitHub なら、`remote_dir` のところに、先ほどの `https://github.com/<あなたのユーザー名>/reading-notes.git` のようなアドレスが入ります。

```python
run_git("push", "-u", "origin", "main")
```

`-u`（`--set-upstream` の略）は、「手元の `main` は、これから `origin` の `main` とつなげて使います」と覚えさせる指定です。1回付けておけば、次からは `git push` だけで送れます。

送れたかどうか、`status` と、リモートの側の `log` で確かめます。

```python
run_git("status", "-sb")           # ## main...origin/main（手元とリモートが同じ）
run_git("log", "--oneline", cwd=remote_dir)   # 手元の3つの記録が、リモートにもある
```

`status -sb` の1行目に `## main...origin/main` と出て、「手元の `main` と、リモートの `main` が同じ」ことが分かります（`-s` は短い表示、`-b` はブランチの情報を付ける指定です。ブランチは、記録の流れに付ける名前です。ここでは `main` という名前だけ覚えておけば十分です）。リモートの側の `log` には、手元と同じ3つの記録が並びます。`debug.log` と `secret.txt` は、無視していたので、送られていません。

```python
run_git("ls-tree", "--name-only", "main", cwd=remote_dir)   # リモートに届いたファイルの一覧
```

`.gitignore`、`README.md`、`notes.txt` の3つが並びます。無視したファイルは、ありません。

## 本物の GitHub に `push` するとき：最初の1回だけ、サインインする

ここまでの練習では、送り先が同じコンピューターの中のフォルダだったので、すぐに送れました。本物の GitHub に `push` するときは、自分のアカウントであることの確認（**認証**）が必要です。この節は、自分のコンピューターから送るときの手順です。この回では動かさないので、実際に送るときに、ここへ戻ってきてください。

先に知っておくことが1つあります。**GitHub のアカウントのパスワードを、`git push` の画面に打ち込んでも、送れません**。Git の操作では、パスワードでの認証が廃止されているからです。代わりに、**Git Credential Manager**（GCM。サインインを手伝い、その結果を覚えておいてくれる無料の道具）を使います。ブラウザーでいつものようにサインインすれば、あとは GCM が引き受けてくれます。

### 準備をする

- **Windows**：Git の公式サイト（https://git-scm.com/downloads ）から Git for Windows を入れます。途中の選択は、分からなければ最初の選択のままで進めます。GCM は、その中に入っています。前に入れた人も、古い版だとうまくいかないことがあるので、新しい版を入れ直しておきます
- **Mac**：先に Git、次に GCM の順で入れます
  1. 「ターミナル」というアプリを開き、`git --version` と打ちます。版の番号が出れば、Git は入っています。出ないときは、開発用の道具（Command Line Tools）を入れるかを聞く窓が開くので、案内に沿って入れます
  2. GCM の配布ページ（https://github.com/git-ecosystem/git-credential-manager/releases/latest ）から、名前が `.pkg` で終わるファイルをダウンロードして開きます。名前に `osx-arm64` とあるのが Apple シリコン（M1 など）の Mac 用、`osx-x64` とあるのが Intel の Mac 用です。2026年12月の時点では、macOS 14 以降が対象です

入れ終わったら、コマンドを打つ画面を開き直します。Windows では、Git と一緒に入る「Git Bash」、Mac では「ターミナル」です。次の2つを1行ずつ打って、どちらも版の番号が出れば、準備はできています。

```text
git --version
git credential-manager --version
```

### 送る

まず、GitHub の画面で `reading-notes` というリポジトリを作ります。README などは入れず、**空**のままにします（この回の道2）。

次に、手元のフォルダで記録を作ります。練習のフォルダは一時的なもので消えるので、自分のコンピューターに新しく作ります。名前の設定（「手元の準備：自分の名前を Git に教える」の `--global` の2行）がまだなら、先に済ませます。そのあと、次を1行ずつ打ちます。

```text
mkdir reading-notes
cd reading-notes
echo "# reading-notes" > README.md
git init -b main
git add README.md
git commit -m "Add README"
```

`mkdir` はフォルダを作るコマンド、`cd` はそのフォルダの中へ移るコマンドです。`echo` の行は、1行だけの `README.md` を作ります。もうファイルの入ったフォルダがあるなら、`mkdir` と `echo` の行は要りません。`cd` と空白を打ち、そのフォルダをこの画面にドラッグすると場所が入るので、Enter キーを押して移ります。`git add` には、入れたいファイルの名前を書きます。

最後に、同じ画面で、GitHub に送ります。練習で動かした `remote add` と `push` の、送り先を GitHub のアドレスに変えただけです。

```text
git remote add origin https://github.com/<あなたのユーザー名>/reading-notes.git
git push -u origin main
```

最初の `push` で、サインインの窓が開きます。ブラウザーでのサインインを選び、GitHub の画面で自分のアカウントに入って、案内に沿って許可します（見た目や順番は変わることがあります。2段階認証を使っている人は、その確認もあります）。終わると、止まっていた `push` が続きから進みます。サインインの結果は、Windows の資格情報マネージャーや Mac のキーチェーンという、パスワードなどをしまう場所に保管されるので、次からは、ふつうは聞かれません。

### 送れたかを確かめる

`git status -sb` の1行目に `## main...origin/main` と出ることを確かめます。次に、ブラウザーで GitHub のリポジトリのページを開き直します。`README.md` など、自分のファイルが並んでいれば成功です。

### うまくいかないとき

| 出てくるもの | よくある原因 | すること |
| --- | --- | --- |
| 窓が開かず、`Username` や `Password` を文字で聞かれる | GCM が入っていないか、使われていないことが多い | Ctrl キーと C キーを同時に押して止め、上の「準備をする」からやり直す |
| `Authentication failed`（認証の失敗） | パスワードを打ち込んだ。または、保管された情報が古い | GCM が入っているかを「準備をする」の2行で確かめ、もう一度 `push` して、ブラウザーでサインインする。Windows で直らなければ、「資格情報マネージャー」を開いて GitHub の項目を消してから、もう一度 `push` する |
| `Repository not found` | アドレスの打ち間違い、リポジトリをまだ作っていない、見る権限の無い別のアカウントで入っている | `git remote -v` でアドレスを見る。違っていたら `git remote set-url origin <正しいアドレス>` で直す。合っていたら、下の `403` の行も見る |
| `403` を含むエラー | そのリポジトリに送る権限が無いアカウントで入っている | 自分のリポジトリのアドレスかを見る。別のアカウントで入っていたら、`git credential-manager github list` で名前を見て、`git credential-manager github logout <その名前>` で外し、もう一度 `push` する |
| `remote origin already exists` | `origin` を、もう登録してある | `git remote -v` で見て、違っていたら、上と同じ `git remote set-url` で直す |

エラーが出ても、手元の記録は消えません。原因を直して、もう一度 `git push -u origin main` を打てば大丈夫です。AI に聞くときは、エラーの文をそのまま貼ります。ただし、パスワードやトークンが入っていないか、先に確かめます。

ほかの方法に、GitHub CLI、SSH 鍵、個人用アクセストークン（パスワードの代わりに使う長い文字列）もありますが、初めてなら GCM だけで足ります。トークンを使うことになったら、**パスワードと同じ扱い**にします。コードにも、リポジトリのファイルにも、`https://…` のアドレスの中にも書きません。

Google Colab から GitHub に送るときは、ここの手順ではなく、第4回「Colab から GitHub に保存する」のやり方を使います。

## 実例：読書メモのリポジトリを、別の場所で受け取る

GitHub で最初のリポジトリを作る流れの、もう半分も試しましょう。「リモートのリポジトリを、手元にもらう」のが `clone` です。ここでは、先に GitHub で作る道（道1）を、別のフォルダで再現します。

まず、README だけが入った、新しいリモートの代わりを作ります（GitHub で「Add a README file」にチェックを入れて作った状態に当たります）。

```python
base = os.path.join(tmp.name, "example")
os.makedirs(base)
site_dir = os.path.join(base, "site.git")        # GitHub の代わり
seed_dir = os.path.join(base, "seed")            # README を入れるための作業場所
os.makedirs(site_dir)
os.makedirs(seed_dir)

run_git("init", "--bare", "-b", "main", cwd=site_dir)
run_git("init", "-b", "main", cwd=seed_dir)
run_git("config", "user.name", "Practice", cwd=seed_dir)
run_git("config", "user.email", "practice@example.com", cwd=seed_dir)
write_file(seed_dir, "README.md", "# movie-notes\n")
run_git("add", "README.md", cwd=seed_dir)
run_git("commit", "-m", "Initial commit", cwd=seed_dir)
run_git("remote", "add", "origin", site_dir, cwd=seed_dir)
run_git("push", "-u", "origin", "main", cwd=seed_dir)
```

ここまでが、GitHub の画面でボタンを押して作ったところに当たります。ここからが、あなたの手元の作業です。`clone` で複製し、ファイルを足して、記録し、送ります。

```python
my_dir = os.path.join(base, "movie-notes")
run_git("clone", site_dir, my_dir, cwd=base)

# 練習では --global を使っていないので、clone したリポジトリにも名前の設定はまだ無い。このリポジトリの中だけに設定する
run_git("config", "user.name", "Practice", cwd=my_dir)
run_git("config", "user.email", "practice@example.com", cwd=my_dir)

write_file(my_dir, "list.txt", "見たい映画：あとで書く\n")
run_git("add", "list.txt", cwd=my_dir)
run_git("commit", "-m", "Add movie list", cwd=my_dir)
run_git("push", cwd=my_dir)        # clone したので、origin は最初から登録されている

run_git("log", "--oneline", cwd=site_dir)   # リモートに、記録が2つ
```

`clone` で作った手元のリポジトリには、`origin` が**最初から**登録されています。だから、`remote add` は要りません。`push` のあと、リモートの `log` には、`Initial commit` と `Add movie list` の2つが並びます。

## 例題

### 問1（コードを少し変える）

新しい練習用のフォルダ（`q1_dir`）を作り、`git init -b main` でリポジトリにして、名前とメールアドレス（`Practice` と `practice@example.com`）を、そのフォルダの中だけに設定してください。最後に、設定した名前を `git config user.name` で確かめます。

```python
tmp1 = tempfile.TemporaryDirectory()
q1_dir = tmp1.name
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。作ったばかりのリポジトリの中だけで、記録者の名前とメールアドレスを設定したいです。Python から run_git(..., cwd=フォルダ) で呼んでいます。答えは言わずに、ヒントを1つだけください。」

### 問2（コードを少し変える）

問1のフォルダに、`todo.txt` を作って記録してください（メッセージは `Add todo`）。そのあと、`.env`（環境ごとの設定や、パスワードを書くのによく使われる名前のファイル）を、ダミーの中身 `dummy\n` で作ります。`.gitignore` に `.env` を書いて、`git status --short` に `.env` が出なくなることを確かめてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。.env というファイルを、記録に入れないようにしたいです。答えは言わずに、ヒントを1つだけください。」

### 問3（自分で書く）

問2のフォルダにある記録を、リモートの代わりに送ります。新しい `--bare` のリポジトリ（`remote1`。問1のフォルダの外、たとえば上の `tmp.name` の中に作ります）を作り、`origin` として登録して、`push -u origin main` で送ってください。`.gitignore` に書いた `.env` が、リモートに届いていないことを、`git ls-tree --name-only main` で確かめます（`.gitignore` と `todo.txt` だけが並べば成功です）。`.gitignore` も記録に入れてから送ること。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。同じコンピューターの中のフォルダを、リモートの代わりにして、手元のリポジトリを push したいです。答えは言わずに、最初の1歩のヒントを1つだけください。」

### 問4（自分で書く）

GitHub でリポジトリを作る場面を、考えてみましょう。次の3つの場合、Public と Private のどちらにするのが合っているでしょうか。下のセルのコメントに、`# 1: Private` のように、理由を一言添えて書いてください（コードは動かしません）。

1. 授業のレポートの下書きを置く（提出前で、他の人には見せたくない）
2. 自分で作った、誰でも使ってよい小さなプログラムを、みんなに見せたい
3. 友人 2 人と、課題を一緒に進めるための場所を作る（友人以外には見せたくない）

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「GitHub の Public と Private の違いを、初心者向けに教えてください。ただし、答えは言わずに、私が3つの場面を分けるためのヒントを1つだけください。」

## この回のポイント

- 最初のリポジトリを作る道は2つ。GitHub で先に作って `clone` する道と、手元で `git init` して `remote add` と `push` で送る道。できあがるものは同じ
- 記録には名前とメールアドレスが付く。`git config` で設定する。公開のリポジトリでは、見えることがある
- パスワードやトークンなど、人に見せたくないものは、`.gitignore` で最初から記録に入れない。すでに記録に入れたものには効かない
- `clone` で作った手元のリポジトリは、`origin` が最初から登録されている。手元で先に作ったときは、`remote add` で自分で登録する
- 本物の GitHub への最初の `push` では、認証が要る。アカウントのパスワードは使えないので、Git Credential Manager を入れて、ブラウザーでサインインする

## 解答

### 問1の解答

```python
run_git("init", "-b", "main", cwd=q1_dir)
run_git("config", "user.name", "Practice", cwd=q1_dir)
run_git("config", "user.email", "practice@example.com", cwd=q1_dir)
run_git("config", "user.name", cwd=q1_dir)     # Practice
```

`--global` を付けていないので、設定は `q1_dir` の中の `.git` にだけ保存されます。最後に `Practice` と表示されれば成功です。

### 問2の解答

```python
write_file(q1_dir, "todo.txt", "buy milk\n")
run_git("add", "todo.txt", cwd=q1_dir)
run_git("commit", "-m", "Add todo", cwd=q1_dir)

write_file(q1_dir, ".env", "dummy\n")
run_git("status", "--short", cwd=q1_dir)       # ?? .env

write_file(q1_dir, ".gitignore", ".env\n")
run_git("status", "--short", cwd=q1_dir)       # ?? .gitignore だけ（.env は出ない）
```

`.gitignore` を作る前は `?? .env` が出て、作ったあとは `.env` が消え、`.gitignore` 自体が `??` で出ます。

### 問3の解答

```python
run_git("add", ".gitignore", cwd=q1_dir)
run_git("commit", "-m", "Add .gitignore", cwd=q1_dir)

remote1 = os.path.join(tmp.name, "remote1.git")   # 問1のフォルダの外に作る
os.makedirs(remote1)
run_git("init", "--bare", "-b", "main", cwd=remote1)
run_git("remote", "add", "origin", remote1, cwd=q1_dir)
run_git("push", "-u", "origin", "main", cwd=q1_dir)
run_git("ls-tree", "--name-only", "main", cwd=remote1)   # .gitignore と todo.txt
```

`.env` は、`.gitignore` に書いてあったので記録に入らず、リモートにも届いていません。

### 問4の解答

```text
1: Private   （提出前の下書きは、他の人に見せない）
2: Public    （みんなに見せて、使ってもらいたいので）
3: Private   （見せたい相手が友人だけなので。友人を、見てよい人として招く）
```

Private でも、友人を招けば一緒に使えます。招き方は、この教材の第7回「人と一緒に作る」で扱う予定です。

次の回：第4回「Colab から GitHub に保存する」
