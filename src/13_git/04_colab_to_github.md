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

# 教材13「Git と GitHub」第4回　Colab から GitHub に保存する

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/13_git/04_colab_to_github.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」。この教材での聞き方は、第1回「この教材での AI の使い方」にあります）

## この回でできるようになること

- Colab のノートブック（`.ipynb`）が何でできているか、GitHub に保存すると何が起きるかを説明できる
- Colab の画面から GitHub にコピーを保存する流れと、GitHub のノートブックを Colab で開く流れを、順に説明できる
- トークン（個人用アクセストークン）をノートブックに書いてはいけない理由と、Colab の「シークレット」を使う考え方が分かる

## 先に済ませておく回

- 第1回「この教材での AI の使い方」（トークンを AI やコードに書かない理由を使います）
- 第2回「Git と GitHub とは」（記録・`push`・`clone` の流れと、`git diff` を使います）
- 第3回「最初のリポジトリを作る」（`git init`、`git add`、`git commit`、`remote add`、`push`、`.gitignore` を使います）

## Colab のノートブックは、どこにあるのか

Colab で書いたノートブックは、ふつう、自分の Google ドライブに保存されます（画面の「ファイル」のメニューにある保存、または自動保存。見た目は変わることがあります）。これは**Google ドライブの中**の話で、GitHub とは別の場所です。GitHub に置いておくには、自分で「GitHub に送る」操作をします。自動では送られません。

GitHub に送ると、ノートブックは、リポジトリの中の1つのファイル（`.ipynb`）として記録されます。第2回「Git と GitHub とは」で見た、ファイルを記録してリモートに送る流れの、ノートブック版です。

では、`.ipynb` というファイルは、何でできているのでしょうか。中身を見てみましょう。この回のコードは、第3回「最初のリポジトリを作る」と同じように、一時的なフォルダの中だけで動かします。インターネットにはつながりません。

```python
import json
import os
import subprocess
import tempfile

# 練習用の一時フォルダ（終わると消える）
tmp = tempfile.TemporaryDirectory()

def make_notebook(cells):
    """(種類, 中身, 出力) の並びから、ノートブックの形（辞書）を作る。
    種類は "markdown" か "code"。出力は、code のときだけ使う（無ければ None）"""
    nb_cells = []
    for kind, source, output in cells:
        if kind == "markdown":
            nb_cells.append({"cell_type": "markdown", "metadata": {}, "source": source})
        else:
            outputs = []
            if output is not None:
                outputs.append({"output_type": "stream", "name": "stdout", "text": output})
            nb_cells.append({
                "cell_type": "code", "metadata": {}, "source": source,
                "execution_count": 1 if output is not None else None,
                "outputs": outputs,
            })
    return {"cells": nb_cells, "metadata": {}, "nbformat": 4, "nbformat_minor": 4}

nb = make_notebook([
    ("markdown", "# 1から10の合計", None),
    ("code", "print(sum(range(1, 11)))", "55\n"),
])
print(json.dumps(nb, ensure_ascii=False, indent=1))
```

`def` は、まとめた手順に名前を付ける書き方（関数）、`json` は、辞書やリストを文字の形（JSON）に直す道具です。細かい書き方が気になったら、AI に「この行は何をしていますか」と聞いてください。

表示を見ると、ノートブックは**ただの文字のファイル**（JSON という形式）だと分かります。Markdown のセルの文章、コードのセルのコード、そして、**コードを動かした結果（出力）**が、全部その中に書かれています。この `"outputs"` の部分に注目してください。ここに、実行した結果が入っています。

つまり、出力を残したまま GitHub に送ると、**出力も一緒に送られます**。`print` した文字、表、グラフの画像（画像は文字に直されて入ります）、うっかり表示してしまった個人的な情報、すべてです。

### やってみよう

上のセルで、`("code", "print(sum(range(1, 11)))", "55\n")` の `"55\n"` を `"こんにちは\n"` に変えて動かし、`"outputs"` の中に `こんにちは` が入ることを確かめましょう。確かめたら、`"55\n"` に戻します。

## Colab の画面から、GitHub に保存する

Colab には、開いているノートブックを GitHub に保存する機能があります。この回では、実際の GitHub にはつながないので、操作の流れを文章で説明します。画面の名前や並び順は、変わることがあります。

1. 画面の左上の「ファイル」のメニュー（見た目は変わることがあります）から、「GitHub にコピーを保存」のような項目を選ぶ。英語の画面では「Save a copy in GitHub」のような名前です
2. 初めて使うときは、GitHub のアカウントと Colab をつなぐための許可の画面が出る。画面の案内に沿って、自分で進める。**許可する範囲は、画面に書かれたことをよく読んでから**決める。パスワードは、Colab の側に入力するものではなく、GitHub の画面の中でだけ入力する
3. 保存先のリポジトリ、ブランチ（記録の流れの名前。ここでは `main` のことが多い）、フォルダを含むファイルの名前を選ぶ
4. 「記録のメッセージ」（コミットメッセージ）の欄に、何を保存したかを一言書く
5. 「Colab へのリンクを入れる」のような項目があれば、チェックを入れると、ノートブックの冒頭に Colab で開くボタンが入る（あるかどうか、名前は変わることがあります）
6. 「OK」のようなボタンを押すと、GitHub のリポジトリに、そのノートブックが1回分の記録（コミット）として保存される

この操作の中で起きているのは、第3回「最初のリポジトリを作る」でやった、`git add`、`git commit`、`push` と同じことです。違うのは、コマンドを自分で打たず、Colab が代わりにやってくれることです。同じファイルをもう一度保存すると、新しい記録が1つ増えます。

注意が3つあります。

- **これは自動ではありません**。Colab で書き換えたあと、GitHub のコピーは、もう一度保存するまで古いままです
- **保存先のリポジトリが Public なら、誰でも見られます**。ノートブックに入れたものは、出力も含めて全部です。迷ったら、Private のリポジトリに保存します
- **許可は、あとから取り消せます**。GitHub の設定の中に、つないだアプリの一覧があります（場所や名前は変わることがあります）。使わなくなったら、取り消しておきましょう

## 保存する前に、出力を消す

ノートブックに出力が入ったままだと、問題が2つあります。

- 見せたくないものが、出力に入っていることがある（たとえば、読み込んだデータの一部の表示）
- 出力が長いと、ファイルが大きくなり、第2回「Git と GitHub とは」で見た `git diff`（何が変わったかの表示）が読みにくくなる

そこで、保存する前に、出力を消してしまう方法があります。Colab の画面には、出力を消すメニューがあります（「編集」のメニューなどにあります。見た目は変わることがあります）。ここでは、文字のファイルだと分かったので、コードでも消せることを見ましょう。

```python
import copy

def clear_outputs(notebook):
    """出力と実行番号を消した、コピーを返す（もとの辞書は変えない）"""
    new_nb = copy.deepcopy(notebook)
    for cell in new_nb["cells"]:
        if cell["cell_type"] == "code":
            cell["outputs"] = []
            cell["execution_count"] = None
    return new_nb

def count_outputs(notebook):
    """出力が入っているコードセルの数を数える"""
    return sum(1 for cell in notebook["cells"]
               if cell["cell_type"] == "code" and cell["outputs"])

clean_nb = clear_outputs(nb)
print("消す前:", count_outputs(nb))
print("消した後:", count_outputs(clean_nb))
```

`copy.deepcopy` は、辞書やリストを、中身ごと完全にコピーする関数です。コピーを使うので、もとの `nb` には出力が残っています。

消した後は、`0` と出ます。出力を消すと、「ノートブックを開き直したときに、結果がすぐ見えない」という不便もあります。Colab で開いて上から動かせば、結果は出ます。どちらにするかは、読む人のことを考えて決めます。結果を見せたい（授業の資料など）ときは残し、データなどに見せられないものが入っていないかを確かめます。

## トークンをノートブックに書かない

パスワードや鍵を守る一般の決まりは、教材10「ネットワークとセキュリティ」第3回「Web と API」・第4回「パスワードと鍵を守る」にあります。ここでは、Git と Colab で気をつけることを見ます。

第1回「この教材での AI の使い方」で、トークン（パスワードの代わりに使う、長い文字列）は、AI にも、コードにも書かない、と見ました。ここでは、Colab とのつながりで、もう少し詳しく見ます。

実際の GitHub に、Colab のコードの中から `git push` したいときがあります。そのとき、GitHub は「本人であること」を確かめるために、**個人用アクセストークン**（GitHub の設定で作る、長い文字列。名前や場所は変わることがあります）を求めます。トークンは、持っている人が、あなたのアカウントでリポジトリを書き換えられる鍵です。次のことを守ります。

- **ノートブックのコードの中に、トークンを書かない**。コードの中の文字は、そのまま `.ipynb` に入り、GitHub に送ると、リポジトリに記録されます。Public なら、世界中の人に見えます
- **コードで表示（`print`）しない**。表示した結果は、出力として `.ipynb` に入ります。上で見たとおりです
- **AI のチャットに貼らない**
- もし、うっかり送ってしまったら、**そのトークンを GitHub の設定で削除して、作り直す**。ファイルから消しても、記録には残るからです

では、どこに置けばよいのでしょうか。Colab には、**シークレット**という機能があります（画面の左側の鍵のマークなど。見た目は変わることがあります）。名前と値（トークン）を、Colab の側に保存しておく場所です。ノートブックの中には、値は入らず、「この名前の値をください」と頼む1行だけを書きます。たとえば、次のような形です（Colab の中でだけ動くので、この回では動かしません）。

```text
from google.colab import userdata

token = userdata.get("GITHUB_TOKEN")   # 値は、コードにも出力にも出ない
```

初めて使うときは、「このノートブックに、そのシークレットを使わせるか」を聞かれます（見た目は変わることがあります）。許すと、`userdata.get` で値が取り出せます。このコードを `.ipynb` に保存して GitHub に送っても、入っているのは `"GITHUB_TOKEN"` という名前だけで、値は入りません。

トークンを作るときの注意もあります。

- 使えるリポジトリを、必要なものだけに絞る（GitHub のトークンの設定には、範囲を絞る項目があります。名前や場所は変わることがあります）
- 有効な期間を、短く決める
- 使わなくなったら、削除する

この回では、実際のトークンは作りません。ここから先のコードでも、トークンは出てきません。

もう1つ、よくある落とし穴があります。トークンを、`git clone` や `git remote add` のアドレスの中に埋め込む書き方が、ネットの記事で紹介されていることがあります。そうすると、トークンが、リポジトリの設定ファイル（`.git/config`）や画面の表示に残ります。AI に勧められても、そのまま使わず、「トークンが記録や出力に残らない方法は？」と聞き直しましょう。初めてのうちは、上の「Colab の画面から、GitHub に保存する」の方法を使えば、トークンを自分で扱わずに済みます。

## うっかり入った秘密を、保存の前に見つける

コードのセルに、トークンのような文字列が入っていないかを、保存する前に確かめるコードを書いてみましょう。GitHub のトークンは、`ghp_` や `github_pat_` で始まる形が多いので、それを探します（形は変わることがあります。見つからなくても、安全とは限りません）。

下のコードで、本物ではない、ダミーの文字列（`ghp_` のあとに `x` が並ぶだけ）を使います。

```python
import re

def find_secret_like(text):
    """トークンらしい文字列（ghp_... や github_pat_...）を探して、見つかった数を返す"""
    pattern = r"(ghp_[A-Za-z0-9]{20,}|github_pat_[A-Za-z0-9_]{20,})"
    return len(re.findall(pattern, text))

dummy = "ghp_" + "x" * 36     # ダミー。本物のトークンではない

nb_bad = make_notebook([
    ("markdown", "# 悪い例", None),
    ("code", f'token = "{dummy}"\nprint("ok")', "ok\n"),
])

# セルごとに調べて、見つかったセルの番号を表示する
for index, cell in enumerate(nb_bad["cells"]):
    found = find_secret_like(json.dumps(cell, ensure_ascii=False))
    if found:
        print(f"セル {index} に、トークンらしい文字列が {found} 個あります")

print("きれいな方:", find_secret_like(json.dumps(nb, ensure_ascii=False)))
```

`re` は、文字の「形」で文字列を探す道具です。`[A-Za-z0-9]{20,}` は「英数字が20文字以上」という意味です。`enumerate` は、リストの順番（0 から）と中身を、一緒に取り出す書き方です。

`セル 1 に、…` のように、悪い例のコードのセルが見つかり、きれいな方は `0` になります。実際には、`.ipynb` ファイルの文字全体を、同じように調べることもできます。

### やってみよう

`dummy` の `"x" * 36` を `"x" * 5` に変えて動かし、見つからなくなることを確かめましょう（形が合わないので、見つからなくなります。このことが、「見つからなくても安全とは限らない」の意味です）。確かめたら、`36` に戻します。

## GitHub のノートブックを、Colab で開く

反対向きの流れ（GitHub に置いてあるノートブックを、Colab で開く）も見ておきましょう。この教材のノートブックの冒頭にある「Open in Colab」のボタンが、これです。仕組みは、アドレスの形にあります。

GitHub のノートブックの場所を、次の形にすると、Colab で開けます。

```text
https://colab.research.google.com/github/<ユーザー名>/<リポジトリ名>/blob/<ブランチ名>/<ファイルのパス>
```

コードで、アドレスを組み立ててみましょう。

```python
def colab_url(user, repo, path, branch="main"):
    """GitHub のノートブックを Colab で開くアドレスを作る"""
    return f"https://colab.research.google.com/github/{user}/{repo}/blob/{branch}/{path}"

print(colab_url("your-name", "reading-notes", "notebooks/analysis.ipynb"))
```

`your-name` は、自分の GitHub のユーザー名に読み替える例の名前です。ボタンを作りたいときは、ノートブックの冒頭に、この教材と同じ形の Markdown（`[![Open In Colab](...)](アドレス)`）を書きます。画面の「ファイル」のメニューには、GitHub のタブから探して開く方法もあります（名前や場所は変わることがあります）。

開いたノートブックは、**GitHub 上のものと切り離された、あなたのコピー**です。書き換えても、GitHub の側は変わりません。また、そのままでは自分の Google ドライブにも保存されないことがあります（そのときは、画面に「ドライブにコピー」のような案内が出ます。見た目は変わることがあります）。変えたものを GitHub に戻すには、上で見た「GitHub にコピーを保存」をもう一度します。Private のリポジトリのノートブックを開くには、GitHub との許可が必要です（画面の案内に沿って、自分で進めます）。

## 実例：ノートブックを記録して、送る

ここまでの流れを、Colab の代わりにコードで再現します。GitHub の代わりには、同じコンピューターの中の別のフォルダ（`--bare` のリポジトリ）を使います。第3回「最初のリポジトリを作る」と同じ道具（`run_git` と `write_file`）を用意します。`GIT_CONFIG_GLOBAL` と `GIT_CONFIG_SYSTEM` に `os.devnull` を渡して、自分のコンピューターの Git の設定は読みません。

```python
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

def save_notebook(folder, name, notebook):
    """ノートブックを .ipynb の文字のファイルとして保存する"""
    write_file(folder, name, json.dumps(notebook, ensure_ascii=False, indent=1) + "\n")

base = os.path.join(tmp.name, "example")
site_dir = os.path.join(base, "site.git")        # GitHub の代わり
work_dir = os.path.join(base, "reading-notes")   # 手元
os.makedirs(site_dir)
os.makedirs(work_dir)

run_git("init", "--bare", "-b", "main", cwd=site_dir)
run_git("init", "-b", "main", cwd=work_dir)
run_git("config", "user.name", "Practice", cwd=work_dir)
run_git("config", "user.email", "practice@example.com", cwd=work_dir)
run_git("remote", "add", "origin", site_dir, cwd=work_dir)
```

まず、出力が入ったままのノートブックを、記録して送ります（Colab で、何も考えずに保存したときに当たります）。

```python
save_notebook(work_dir, "analysis.ipynb", nb)
run_git("add", "analysis.ipynb", cwd=work_dir)
run_git("commit", "-m", "Add notebook with outputs", cwd=work_dir)
run_git("push", "-u", "origin", "main", cwd=work_dir)
```

次に、出力を消したノートブックを保存し直して、何が変わったかを見ます。`git diff` は、第2回「Git と GitHub とは」で見たとおり、まだステージに置いていない変更を、行ごとの差として表示します。

```python
save_notebook(work_dir, "analysis.ipynb", clean_nb)
run_git("diff", cwd=work_dir)
```

`-` で始まる行が消えた行、`+` で始まる行が増えた行です。`"55\n"` の出力が消え、`"execution_count": 1` が `null` に変わっているのが見えます。ノートブックの変更は、文字のファイルの、行ごとの変更として見えます。

```python
run_git("add", "analysis.ipynb", cwd=work_dir)
run_git("commit", "-m", "Clear outputs", cwd=work_dir)
run_git("push", cwd=work_dir)

run_git("log", "--oneline", cwd=site_dir)     # GitHub の代わりに、記録が2つ
```

`log` には、`Clear outputs` と `Add notebook with outputs` の2つが並びます。Colab から保存を2回したときも、同じように、記録が2つ増えます。

最後に、GitHub の代わりのフォルダに届いたノートブックに、トークンらしい文字列が入っていないかを、上で作った `find_secret_like` で確かめます。`git show` は、記録された中身を表示するコマンドです。`main:analysis.ipynb` は、「`main` の一番新しい記録の中の `analysis.ipynb`」という指定です。

```python
result = subprocess.run(
    ["git", "show", "main:analysis.ipynb"], cwd=site_dir, env=git_env,
    capture_output=True, text=True,
)
print("トークンらしい文字列:", find_secret_like(result.stdout))
```

`0` と出ます。

## 例題

### 問1（コードを少し変える）

次のノートブック `nb_q1` から、出力を消したコピーを作り、出力が入っているセルの数が、消す前は `2`、消した後は `0` になることを `count_outputs` で確かめてください。

```python
nb_q1 = make_notebook([
    ("code", "print('a')", "a\n"),
    ("code", "print('b')", "b\n"),
    ("markdown", "メモ", None),
])
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python 初心者です。辞書の中のリストの中の辞書の値を変えたコピーを作りたいです。もとの辞書は変えたくありません。答えは言わずに、ヒントを1つだけください。」

### 問2（コードを少し変える）

次のノートブック `nb_q2` のうち、トークンらしい文字列が入っているセルの番号を、`find_secret_like` を使って全部表示してください。（`dummy` は、上で作ったダミーです。）

```python
nb_q2 = make_notebook([
    ("markdown", "# 準備", None),
    ("code", 'name = "reading-notes"', None),
    ("code", f'print("{dummy}")', f"{dummy}\n"),
    ("code", "print(name)", "reading-notes\n"),
])
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Python 初心者です。リストの中の辞書を、番号付きで順に調べたいです。答えは言わずに、ヒントを1つだけください。」

### 問3（自分で書く）

新しい練習用のリポジトリ（`q3_dir`）と、GitHub の代わりの `--bare` のリポジトリ（`remote3`）を作ってください（どちらも `tmp.name` の中に作ります）。`nb_q1` から出力を消したノートブックを `lesson.ipynb` として保存し、記録（メッセージは `Add lesson notebook`）して、`remote3` に `push -u origin main` で送ってください。最後に、`remote3` で `git log --oneline` を見て、記録が1つあることを確かめます。名前とメールアドレスは、`q3_dir` の中だけに設定すること。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。同じコンピューターの中のフォルダを、リモートの代わりにして、手元のリポジトリを push したいです。答えは言わずに、最初の1歩のヒントを1つだけください。」

### 問4（自分で書く）

次の3つのコードのうち、ノートブックに書いて GitHub に送ってよいのはどれでしょうか。下のセルのコメントに、`# 1: だめ` のように、理由を一言添えて書いてください（コードは動かしません）。

1. `token = "ghp_..."`（`...` は、本物のトークンの続き）
2. `token = userdata.get("GITHUB_TOKEN")`（Colab のシークレットから取り出す）
3. `print(userdata.get("GITHUB_TOKEN"))`（取り出して、画面に表示する）

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Colab のシークレットから取り出した値を使うコードを、ノートブックにそのまま保存しても大丈夫かを考えたいです。答えは言わずに、考えるためのヒントを1つだけください。」

## この回のポイント

- ノートブック（`.ipynb`）は文字のファイルで、コードを動かした結果（出力）も中に入っている。GitHub に送ると、出力も一緒に送られる
- Colab の「GitHub にコピーを保存」は、`add`、`commit`、`push` を代わりにやってくれる。自動ではなく、保存のたびに記録が増える。画面は変わることがある
- トークンは、ノートブックのコードにも、`print` の出力にも、AI のチャットにも書かない。Colab のシークレットから取り出す。うっかり送ったら、作り直す
- GitHub のノートブックを Colab で開くと、切り離されたコピーになる。戻すには、もう一度保存する

## 解答

### 問1の解答

```python
clean_q1 = clear_outputs(nb_q1)
print(count_outputs(nb_q1))      # 2
print(count_outputs(clean_q1))   # 0
```

`clear_outputs` はコピーを返すので、`nb_q1` の側には出力が残っています。

### 問2の解答

```python
for index, cell in enumerate(nb_q2["cells"]):
    if find_secret_like(json.dumps(cell, ensure_ascii=False)):
        print("トークンらしい文字列があるセル:", index)
```

`トークンらしい文字列があるセル: 2` と出ます。セル 2 は、コードの中と出力の両方に、ダミーの文字列が入っています。`print` で表示すると、出力にも残ることが分かります。

### 問3の解答

```python
q3_dir = os.path.join(tmp.name, "q3")
remote3 = os.path.join(tmp.name, "remote3.git")
os.makedirs(q3_dir)
os.makedirs(remote3)

run_git("init", "--bare", "-b", "main", cwd=remote3)
run_git("init", "-b", "main", cwd=q3_dir)
run_git("config", "user.name", "Practice", cwd=q3_dir)
run_git("config", "user.email", "practice@example.com", cwd=q3_dir)

save_notebook(q3_dir, "lesson.ipynb", clear_outputs(nb_q1))
run_git("add", "lesson.ipynb", cwd=q3_dir)
run_git("commit", "-m", "Add lesson notebook", cwd=q3_dir)
run_git("remote", "add", "origin", remote3, cwd=q3_dir)
run_git("push", "-u", "origin", "main", cwd=q3_dir)
run_git("log", "--oneline", cwd=remote3)     # Add lesson notebook が1つ
```

第3回「最初のリポジトリを作る」の「道2」と同じ流れです。

### 問4の解答

```text
1: だめ     （トークンの値そのものが、コードに入り、記録に残る）
2: よい     （入っているのは、名前だけ。値は Colab の側にある）
3: だめ     （表示した値が出力として保存され、GitHub に送られる）
```

2 でも、取り出した `token` を、そのあと `print` したり、エラーの文に入れて表示したりすれば、出力として残ります。取り出した値は、表示しないようにします。

次の回：第5回「変更の記録と戻し方」
