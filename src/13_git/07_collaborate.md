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

# 教材13「Git と GitHub」第7回　人と一緒に作る

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/13_git/07_collaborate.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」。この教材での聞き方は、第1回「この教材での AI の使い方」にあります）

## この回でできるようになること

- ブランチ（記録の枝）を作って切り替え、`merge` で本流に合わせられる
- 同じ場所を2人が変えたときに起きる**衝突**（conflict）を読み取り、自分の手で直して、`merge` を完成させられる
- `pull` が何をするか（`fetch` と `merge` の組み合わせ）を説明し、`push` が拒否されたときに、`pull` してから送り直せる
- プルリクエスト、レビュー、Issue が何のためのもので、どう進むかを、文章で説明できる

## 先に済ませておく回

- 第1回「この教材での AI の使い方」（消す・書き換えるコマンドの危なさを見ています）
- 第2回「Git と GitHub とは」（作業フォルダ・ステージ・記録、`push`、`pull`、`clone` を使います）
- 第3回「最初のリポジトリを作る」（`init`、`add`、`commit`、`remote add`、`push` を使います）
- 第5回「変更の記録と戻し方」（`push` が `rejected` になる場面を見ています。この回は、その続きです）

第4回「Colab から GitHub に保存する」と第6回「ゲームやページを公開する」は、この回では使いません（読んでいなくても進められます）。

## 人と一緒に作ると、何が起きるか

ひとりで作るときは、記録は一直線に並びます。ところが、2人以上で同じリポジトリを使うと、**同じ時間に、別々の場所で、記録が増えていきます**。第5回「変更の記録と戻し方」では、`push` 済みの記録を `reset --hard` で巻き戻してから送ろうとして、`push` が `rejected`（拒否）になる場面を見ました。あのとき、`hint` には「`git pull` してから」とありましたが、「他の人の記録を取り込むやり方は、第7回『人と一緒に作る』で扱う予定です」と書いて、`pull` はしませんでした。この回で、それを扱います。

この回で覚えるのは、次の3つの道具です。

| 道具 | 何のためのものか |
| --- | --- |
| ブランチと `merge` | 本流（`main`）を汚さずに、別の枝で作業して、あとで合わせる |
| 衝突の直し方 | 同じ場所を別々に変えたとき、どちらを残すかを人が決める |
| `pull` | 仲間の記録を受け取って、自分の記録と合わせる |

最後に、GitHub の画面で行う、プルリクエストとレビュー、Issue の流れを、文章で説明します（インターネットにつながないと動かせないので、コードでは動かしません）。

この回のコードも、これまでと同じく、一時的なフォルダの中だけで動かし、インターネットにはつながりません。GitHub の代わりに、`--bare` のリポジトリを置き、**Alice** と **Bob** の2人が、それぞれ自分の手元に `clone` を持つ、という形を作ります。

```python
import os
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

def new_team(name):
    """2人分の練習環境を作る。GitHub の代わりの --bare のリポジトリと、
    Alice と Bob の手元のフォルダを作り、menu.txt（curry と ramen の2行）の
    最初の記録を、送ったところまで進める。(Alice, Bob, 代わりのフォルダ) を返す"""
    site = os.path.join(tmp.name, name + ".git")
    alice = os.path.join(tmp.name, name + "-alice")
    bob = os.path.join(tmp.name, name + "-bob")
    os.makedirs(site)
    os.makedirs(alice)
    run = lambda *args, cwd: subprocess.run(
        ["git", *args], cwd=cwd, env=git_env, capture_output=True, text=True, check=True)
    run("init", "--bare", "-b", "main", cwd=site)
    run("init", "-b", "main", cwd=alice)
    write_file(alice, "menu.txt", "curry\nramen\n")
    run("add", "menu.txt", cwd=alice)
    run("remote", "add", "origin", site, cwd=alice)
    # 名前の設定。pull.rebase は、pull のときに「merge で合わせる」と決める設定
    for who, folder in [("Alice", alice)]:
        run("config", "user.name", who, cwd=folder)
        run("config", "user.email", who.lower() + "@example.com", cwd=folder)
        run("config", "pull.rebase", "false", cwd=folder)
    run("commit", "-m", "Add menu", cwd=alice)
    run("push", "-u", "origin", "main", cwd=alice)
    run("clone", site, bob, cwd=tmp.name)      # Bob は、clone で受け取る
    run("config", "user.name", "Bob", cwd=bob)
    run("config", "user.email", "bob@example.com", cwd=bob)
    run("config", "pull.rebase", "false", cwd=bob)
    return alice, bob, site

alice, bob, site = new_team("example")
run_git("log", "--oneline", cwd=bob)    # Bob の手元にも、最初の記録がある
```

`new_team` は、第3回「最初のリポジトリを作る」と第2回「Git と GitHub とは」でやった手順（`init`、`add`、`commit`、`remote add`、`push`、`clone`）を、1つの関数にまとめたものです。`pull.rebase` は、`pull` のときの合わせ方の設定で、ここでは `false`（`merge` で合わせる）にしています。設定しないと、手元とリモートの記録が枝分かれしているときに、新しい版の Git では、`pull` が合わせ方を決めてほしいと言って止まります（古い版では、注意を出したうえで `merge` で合わせます。枝分かれしていないときは、どちらの版でも止まりません。`rebase` という別の合わせ方もありますが、この回では扱いません）。

## ブランチ：記録の枝を作る

**ブランチ**（branch、枝）は、記録の流れに付ける、名前付きの「しおり」のようなものです。これまでは、`main` というブランチだけを使ってきました。新しいブランチを作ると、そこから先の記録は、`main` とは別の流れとして積めます。実験や、新しい機能の追加を、本流を壊さずにできるのが利点です。

```python
run_git("branch", cwd=alice)                       # いまあるブランチの一覧（* がいまいる所）
run_git("switch", "-c", "add-salad", cwd=alice)    # add-salad を作って、そこへ移る
run_git("branch", cwd=alice)
```

`git switch` は、いるブランチを切り替える道具です。`-c`（create、作る）を付けると、新しく作ってから移ります。`git branch` の一覧では、いまいるブランチに `*` が付きます。

では、この `add-salad` で、新しいファイル `salad.txt` を作って記録し、`main` に戻ってみます。

```python
commit_file(alice, "salad.txt", "caesar\n", "Add salad")
print("add-salad のファイル：", list_files(alice))

run_git("switch", "main", cwd=alice)
print("main のファイル：", list_files(alice))
```

`add-salad` では `salad.txt` が見えていたのに、`main` に戻ると、**消えています**。ファイルが本当に消えたわけではなく、`switch` で、作業フォルダが、そのブランチの最後の記録の状態に入れ替わったのです。もう一度 `add-salad` に切り替えれば、また現れます。

### やってみよう

`run_git("switch", "add-salad", cwd=alice)` で `add-salad` に切り替えて、`list_files(alice)` を見てから、`run_git("switch", "main", cwd=alice)` で `main` に戻しましょう。ファイルの出入りが見えれば成功です（この後は、`main` にいる状態で進みます）。

## merge：枝を本流に合わせる

別の枝で作った記録を、本流に取り込むのが **`merge`**（マージ、合わせる）です。「**いる**ブランチに、指定したブランチの記録を取り込む」と覚えます。いまは `main` にいるので、`add-salad` を取り込みます。

```python
run_git("merge", "add-salad", cwd=alice)
print(list_files(alice))
run_git("branch", "-d", "add-salad", cwd=alice)    # 取り込み済みの枝を消す（記録は消えない）
```

出力に `Fast-forward`（ファスト・フォワード）と出ます。`main` の側に新しい記録が無かったので、`main` の「しおり」を、`add-salad` の先頭まで、そのまま前に進めるだけで済んだ、という意味です。`branch -d` の `-d` は、取り込み済みのブランチを消す指定です（まだ取り込んでいないブランチは、Git が断ってくれます）。

では、`main` の側にも、別の記録が増えていたら、どうなるでしょうか。枝を作ってから、`main` と枝の両方に記録を足し、そのあとで合わせます。

```python
run_git("switch", "-c", "add-drink", cwd=alice)
commit_file(alice, "drink.txt", "tea\n", "Add drink")

run_git("switch", "main", cwd=alice)
commit_file(alice, "dessert.txt", "pudding\n", "Add dessert")    # main にも別の記録を足す

run_git("merge", "--no-edit", "add-drink", cwd=alice)
run_git("log", "--oneline", "--graph", cwd=alice)
```

今度は `Fast-forward` ではなく、`Merge made by ...` と出ます。2つの流れが分かれていたので、Git は、両方を受け継ぐ**新しい記録**（`Merge branch 'add-drink'`）を作って、流れを1つにつなぎました。`--no-edit` は、第5回「変更の記録と戻し方」で見たとおり、メッセージの編集画面を開かせない指定です。`--graph` は、枝分かれと合流を、`*`、`|`、`/` の線で描いて見せます。2本に分かれてから、1本に戻っている様子が見えます。

別々のファイルを足しただけなので、Git は人に聞かずに、自動で合わせられました。

### やってみよう

`run_git("branch", "-d", "add-drink", cwd=alice)` で、取り込み済みの枝を消し、`run_git("branch", cwd=alice)` で、`main` だけが残ったことを確かめましょう。そのあと、`run_git("log", "--oneline", cwd=alice)` で、`Add drink` の記録が、消えずに残っていることを見ます。

## 衝突：同じ場所を別々に変えたとき

自動で合わせられないことも、あります。**同じファイルの同じ行**を、2つの枝が別々に書き換えたときです。Git には、どちらが正しいのか決められないので、「ここは人が決めてください」と、止まります。これが**衝突**（conflict、コンフリクト）です。間違いではなく、複数人で作れば、いつか必ず起きることです。慌てずに、順に直せば大丈夫です。

`menu.txt` の1行目（`curry`）を、2つの枝で、別々に書き換えてみます。

```python
run_git("switch", "-c", "change-curry", cwd=alice)
commit_file(alice, "menu.txt", "curry rice\nramen\n", "Rename curry to curry rice")

run_git("switch", "main", cwd=alice)
commit_file(alice, "menu.txt", "spicy curry\nramen\n", "Make curry spicy")

run_git("merge", "--no-edit", "change-curry", cwd=alice)
run_git("status", "--short", cwd=alice)
```

`CONFLICT (content): Merge conflict in menu.txt` と出て、`Automatic merge failed; fix conflicts and then commit the result.`（自動の合わせは失敗。衝突を直して、記録してください）と言われます。`status --short` には、`UU menu.txt`（両側で変更された、という印）が出ます。いまは、合わせの**途中で止まっている**状態です。

衝突したファイルの中身を、見てみましょう。

```python
show_file(alice, "menu.txt")
```

Git が、ファイルの中に、次のような**印**を書き込んでいます。

```text
<<<<<<< HEAD
spicy curry
=======
curry rice
>>>>>>> change-curry
ramen
```

- `<<<<<<< HEAD` から `=======` までが、**いるブランチ**（ここでは `main`）の側の内容
- `=======` から `>>>>>>> change-curry` までが、**取り込もうとした枝**の側の内容
- 印の外（`ramen`）は、衝突していない行

直し方は、「**印の行を全部消して、残したい内容に書き直す**」だけです。どちらか片方を選んでも、両方を混ぜてもかまいません。ここでは、両方の考えを混ぜて、`spicy curry rice` にします。直したら、`add` で「直しました」と知らせ、`commit` で、合わせを完成させます。

```python
write_file(alice, "menu.txt", "spicy curry rice\nramen\n")    # 印を消して、残したい形に
show_file(alice, "menu.txt")
run_git("add", "menu.txt", cwd=alice)
run_git("status", "--short", cwd=alice)
run_git("commit", "--no-edit", cwd=alice)
run_git("log", "--oneline", "--graph", cwd=alice)
```

`add` のあと、`status --short` には `M  menu.txt` と出て、衝突が解けたことが分かります（`UU` が消えます）。`commit --no-edit` で、`Merge branch 'change-curry'` の記録ができて、合わせが完成します。

**やってはいけないこと**は、印（`<<<<<<<`、`=======`、`>>>>>>>`）を残したまま `add` と `commit` をすることです。印は、ただの文字として、ファイルに入ってしまいます。直したあとは、`show_file` で、印が残っていないことを、必ず自分の目で確かめます。

途中で「やっぱり、合わせるのをやめたい」ときは、`git merge --abort` で、合わせる前の状態に戻れます（衝突の最中だけ使えます）。

### やってみよう

別の練習環境 `trial` で、また衝突を起こして、`merge --abort` を試しましょう。まず、次のコードで、衝突の途中まで進めます（`trial` は、ここまでの `alice` とは別のフォルダなので、このあとの節には影響しません）。

```python
t_alice, t_bob, t_site = new_team("trial")
run_git("switch", "-c", "try-abort", cwd=t_alice)
commit_file(t_alice, "menu.txt", "curry rice\nramen\n", "Rename curry to curry rice")
run_git("switch", "main", cwd=t_alice)
commit_file(t_alice, "menu.txt", "spicy curry\nramen\n", "Make curry spicy")
run_git("merge", "--no-edit", "try-abort", cwd=t_alice)
run_git("status", "--short", cwd=t_alice)
```

衝突したことを確かめたら、新しいセルで `run_git("merge", "--abort", cwd=t_alice)` と `run_git("status", "--short", cwd=t_alice)` を動かして、`status` が空になること、`show_file(t_alice, "menu.txt")` が `spicy curry` と `ramen` の2行に戻っていることを見ます。もう一度試したいときは、`new_team("trial2")` から、やり直します。

## pull：仲間の記録を受け取る

ここからは、Alice と Bob の2人の話です。Alice は、ここまでの記録を `push` します。Bob は、まだ受け取っていないので、`pull` で受け取ります。

```python
run_git("push", cwd=alice)
run_git("pull", cwd=bob)
print(list_files(bob))
```

`pull` の出力には `Fast-forward` と、増えたファイルが出ます（そのほか、`From` で始まる行に、一時フォルダの場所が出ますが、動かすたびに違います）。Bob の手元にも、Alice の記録がそろいました。

次に、Bob が新しい記録を作って `push` します。そして、Alice の側で、**受け取る前に、何が来ているか**を見てみます。

```python
commit_file(bob, "bob.txt", "hello\n", "Bob adds file")
run_git("push", cwd=bob)

run_git("fetch", cwd=alice)
run_git("log", "--oneline", "main..origin/main", cwd=alice)
run_git("status", "-sb", cwd=alice)
print(list_files(alice))
```

`git fetch`（フェッチ、取ってくる）は、リモートの新しい記録を、**手元に取ってくるだけ**で、作業フォルダのファイルは変えません。取ってきた記録は、`origin/main`（リモートの `main` の様子を、手元で覚えている名前）として見えます。`log main..origin/main` は、「`origin/main` にあって、手元の `main` に無い記録」を見せる書き方で、`Bob adds file` が出ます。`status -sb` には `behind 1`（リモートより1つ遅れている）と出ます。ファイルの一覧には、まだ `bob.txt` がありません。

ここから先が `pull` です。

```python
run_git("pull", cwd=alice)
print(list_files(alice))
```

`pull` は、**`fetch` をして、そのあとに `merge`（`origin/main` を、いるブランチに取り込む）をする**、という2つを、続けてやる道具です。だから、`pull` のあとには、`bob.txt` が現れます。「何が来るか、先に見たい」ときは `fetch` と `log` を使い、「見なくてよいから、受け取りたい」ときは `pull` を使えばよい、と覚えておきましょう。

### やってみよう

Bob の側で、`write_file(bob, "bob.txt", "hello again\n")` のあとに、`run_git("commit", "-am", "Bob edits file", cwd=bob)` と `run_git("push", cwd=bob)` を動かしましょう。そのあと、Alice の側で `run_git("fetch", cwd=alice)` と `run_git("status", "-sb", cwd=alice)` を動かして、`behind 1` を確かめ、`run_git("pull", cwd=alice)` で受け取ります（動かしたあとで元に戻す必要のあるものはありません）。

## push が拒否されたとき：pull してから送り直す

第5回「変更の記録と戻し方」で見た `rejected` は、人と一緒に作っていると、ふつうの場面でも起きます。Alice と Bob が、**それぞれ別々に**記録を作ったあと、Bob が先に `push` し、Alice が後から `push` する、という場面を作ります。

```python
commit_file(alice, "alice.txt", "from Alice\n", "Alice adds file")
commit_file(bob, "bob2.txt", "from Bob\n", "Bob adds second file")

run_git("push", cwd=bob)       # Bob が先に送る
run_git("push", cwd=alice)     # Alice は拒否される
```

Alice の `push` は `rejected` になります。リモートに、Alice の手元に無い記録（Bob のもの）が先に入っていて、一直線に足せないからです。`hint` には、第5回「変更の記録と戻し方」のときと同じく、「`git pull` してから」とあります（`hint` の文は、場面によって少し違います）。第5回では `pull` しませんでしたが、ここでは `hint` のとおりにします。

```python
run_git("pull", "--no-edit", cwd=alice)     # Bob の記録を受け取って、合わせる
run_git("log", "--oneline", "--graph", cwd=alice)
run_git("push", cwd=alice)                  # こんどは送れる
```

`pull` のとき、2つの流れが分かれていたので、`merge` の記録（`Merge branch 'main' of ...`）ができました。これで、Alice の手元の流れは、Bob の記録を受け継ぐ形になり、`push` が、一直線に足すだけで済みます。**拒否されたら、`--force` ではなく、`pull`**、というのが、この場面の答えです。

もちろん、`pull` の合わせでも、**衝突は起きます**。それも、やってみましょう。Alice が `menu.txt` の2行目を書き換えて `push` し、Bob も、同じ行を別の内容に書き換えて記録します。そのあと、Bob が `pull` します。

```python
commit_file(alice, "menu.txt", "spicy curry rice\nmiso ramen\n", "Alice: miso ramen")
run_git("push", cwd=alice)

commit_file(bob, "menu.txt", "spicy curry rice\nsoy ramen\n", "Bob: soy ramen")
run_git("pull", "--no-edit", cwd=bob)       # Bob は、まず pull する
run_git("status", "--short", cwd=bob)
show_file(bob, "menu.txt")
```

`pull` が衝突で止まりました。`merge` のときと、まったく同じ形です（`status --short` の `A  alice.txt` は、Bob がまだ受け取っていなかった Alice のファイルが、衝突せずに取り込まれる途中であることを示します）。`>>>>>>>` の後ろには、ブランチ名ではなく、相手の記録の名前（長い英数字）が出ています。ここでは、Bob が、2人の案を相談して、`soy miso ramen` に決めた、ということにします。

```python
write_file(bob, "menu.txt", "spicy curry rice\nsoy miso ramen\n")
run_git("add", "menu.txt", cwd=bob)
run_git("commit", "--no-edit", cwd=bob)
run_git("push", cwd=bob)
run_git("log", "--oneline", "--graph", "-6", cwd=bob)
```

直して、`add`、`commit` で合わせを完成させ、`push` が通りました。ふつうは、どちらの内容を残すか、**書いた本人たちに聞いて決める**ものです。衝突を直すのは、ファイルを書く作業というより、「2人の考えをどう合わせるか」を決める作業です。AI に聞くときも、2人の意図を伝えて、案を出してもらい、決めるのは自分たちです。

### やってみよう

Alice の側で、`run_git("pull", cwd=alice)` を動かして、Bob が決めた `menu.txt` を受け取りましょう。`show_file(alice, "menu.txt")` で、`soy miso ramen` が入っていることを確かめます（衝突は起きません。Alice の手元の `main` には、Bob の合わせの記録より後の記録が無く、`Fast-forward` で済むからです）。

## 実例：自分の枝で作って、取り込んでもらう

GitHub で、ほかの人のリポジトリや、仲間と共有するリポジトリに変更を加えるとき、いきなり `main` に `push` するのは、あまり行いません。**自分の枝を作って、その枝を `push` し、「この枝を `main` に取り込んでください」とお願いする**、という進め方が、よく使われます。このお願いが、次の節で説明する**プルリクエスト**です。

Alice が、枝 `add-soup` で、`soup.txt` を作って `push` するところまで、再現します。

```python
run_git("switch", "-c", "add-soup", cwd=alice)
commit_file(alice, "soup.txt", "corn\n", "Add soup")
run_git("push", "-u", "origin", "add-soup", cwd=alice)    # 枝を、リモートに送る
```

`push -u origin add-soup` は、「`add-soup` という枝を、リモートにも作って送る」という意味です。Bob の側では、`fetch` で、その枝が見えます。

```python
run_git("fetch", cwd=bob)
run_git("branch", "-r", cwd=bob)         # -r は、リモートにある枝の一覧
run_git("log", "--oneline", "main..origin/add-soup", cwd=bob)
```

Bob は、`main` には無い記録 `Add soup` が、`origin/add-soup` に入っているのを、中身を取り込む前に確かめられます。これが、レビュー（人に見てもらう）の出発点です。見て、よければ、取り込みます。

```python
run_git("switch", "main", cwd=alice)
run_git("pull", "--no-edit", cwd=alice)       # 本流に、仲間の新しい記録が無いかを、先に受け取る
run_git("merge", "--no-ff", "--no-edit", "add-soup", cwd=alice)
run_git("push", cwd=alice)
run_git("log", "--oneline", "--graph", "-4", cwd=alice)
```

`--no-ff` は、`Fast-forward` で済む場面でも、わざと「合わせの記録」を作る指定です。枝で作業していた、というまとまりが、記録に残ります。GitHub の画面で「Merge pull request」のボタンを押すと、これと考え方の同じ「合わせ」が、GitHub の側で行われます（合わせ方は、設定で選べます）。

## GitHub の画面で行うこと：プルリクエスト、レビュー、Issue

ここからは、コードでは動かさず、文章で説明します。GitHub の画面の細かい名前や位置は、見た目は変わることがあります。ボタンの場所よりも、「何をするための仕組みか」を、つかんでください。

**プルリクエスト**（Pull Request、略して PR）は、「自分の枝の変更を、本流（たとえば `main`）に取り込んでください」と、GitHub の上でお願いする仕組みです。次の順で進みます。

1. 自分の枝を作り、記録して、`push` する（さきほどの `add-soup` と同じです）
2. GitHub のリポジトリのページを開くと、枝を `push` した直後に、プルリクエストを作るための案内が出ます（出ないときは、「Pull requests」のタブから、新しく作ります）。タイトルと、「何を、なぜ変えたか」の説明を書きます
3. ほかの人が、変更の差を画面で読んで、行ごとにコメントを付けたり、「直してほしい」「これでよい」と答えたりします。これが**レビュー**（見てもらうこと）です
4. 直してほしいと言われたら、同じ枝に記録を足して `push` します。プルリクエストにも、自動で反映されます
5. 了承されたら、画面の「Merge」のボタン（見た目は変わることがあります）で、本流に取り込みます。取り込み済みの枝は、そのあとで消してかまいません

プルリクエストの利点は、**いきなり本流を変えずに済む**こと、そして、**変更の理由と、やり取りが、あとから読める形で残る**ことです。自分ひとりのリポジトリでも、練習のために使えます。

**Issue**（イシュー）は、「こんな問題がある」「これを作りたい」といった、**課題や提案を書いておく掲示板**のようなものです。バグの報告、したいことの相談、「あとでやること」のメモに使います。Issue には番号が付き、コメントでやり取りできます。プルリクエストの説明や、記録のメッセージに、`Fixes #3`（`#3` は Issue の番号）のように書いておくと、その変更が本流に取り込まれたときに、Issue が自動で閉じられる仕組みもあります。

**仲間を招く**ことも、ここで済ませておきます。第3回「最初のリポジトリを作る」で、「招き方は、この教材の第7回『人と一緒に作る』で扱う予定です」と書いたものです。自分のリポジトリを、Private のままでも、友人と一緒に使うには、リポジトリの「Settings」（設定）のページにある、共同作業者（Collaborators）の項目から、友人の GitHub のユーザー名を指定して招待します（見た目は変わることがあります）。招かれた人が、届いた招待を受け入れると、その人も `push` できるようになります。招かれた人は、あなたのリポジトリに書き込めるようになるので、信頼できる人だけを招きます。

招かれていない人（ほかの人のリポジトリ）が、変更を提案したいときは、まず**フォーク**（fork）で、そのリポジトリのコピーを、自分のアカウントの下に作り、そこで枝を作って変更して、元のリポジトリに、プルリクエストを出します。これも、画面の操作で行います。

まとめると、チームでの基本の流れは、次のとおりです。

1. 作業の前に、`pull` で、最新の状態にする
2. 自分の枝を作って、記録する
3. 枝を `push` して、プルリクエストを作り、レビューを受ける
4. 取り込まれたら、`main` を `pull` して、枝を消す

## 例題

### 問1（コードを少し変える）

次の練習環境 `q1`（`q1_alice` は Alice の手元）で、枝 `add-soup` を作り、`soup.txt`（中身は `corn`）を記録してください。そのあと、`main` に戻って `merge` し、`list_files(q1_alice)` に `soup.txt` が入っていること、`log --oneline` で `Add soup` が見えることを確かめます。このときの `merge` は、`Fast-forward` になるはずです（出力で確かめましょう）。

```python
q1_alice, q1_bob, q1_site = new_team("q1")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。新しいブランチを作って、そこで記録してから、main に取り込みたいです。答えは言わずに、使うコマンドの名前のヒントを1つだけください。」

### 問2（コードを少し変える）

次の練習環境 `q2` では、`main` と枝 `veggie` が、どちらも `menu.txt` の1行目を、別の内容に書き換えています（`main` は `curry with egg`、`veggie` は `vegetable curry`）。`veggie` を `main` に `merge` して衝突を起こし、1行目を `vegetable curry with egg` にして、合わせを完成させてください。最後に、`show_file` で、`<<<<<<<` の印が残っていないこと、`status --short` が空になっていることを確かめます。

```python
q2_alice, q2_bob, q2_site = new_team("q2")
run_git("switch", "-c", "veggie", cwd=q2_alice)
commit_file(q2_alice, "menu.txt", "vegetable curry\nramen\n", "Make curry vegetable")
run_git("switch", "main", cwd=q2_alice)
commit_file(q2_alice, "menu.txt", "curry with egg\nramen\n", "Add egg to curry")
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。merge で CONFLICT と出ました。ファイルの中の <<<<<<< や ======= の意味と、直したあとの手順を教えてください。ただし、私のファイルの答えは言わずに、手順だけ教えてください。」

### 問3（自分で書く）

次の練習環境 `q3` では、Alice が `a.txt` を記録して（まだ送っていません）、Bob は `b.txt` を記録して `push` 済みです。Alice の `push` を試して、拒否されることを確かめてください。そのあと、`--force` を使わずに、`pull` で Bob の記録を受け取り、`push` し直します。最後に、`q3_site` で `git log --oneline` を見て、`Add a`、`Add b`、`Merge ...` の3つと、最初の `Add menu` が並んでいることを確かめます。

```python
q3_alice, q3_bob, q3_site = new_team("q3")
commit_file(q3_alice, "a.txt", "a\n", "Add a")
commit_file(q3_bob, "b.txt", "b\n", "Add b")
run_git("push", cwd=q3_bob)
```

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git の初心者です。push が rejected になりました。他の人の記録を消さずに、送り直したいです。答えは言わずに、使うコマンドの名前のヒントを1つだけください。」

### 問4（自分で書く）

次の3つの場面に、ふさわしい道具（`fetch`、`pull`、`merge`、プルリクエスト、Issue）を選んで、下のセルのコメントに、理由を一言添えて書いてください（コードは動かしません）。

1. 仲間が何を `push` したかを、自分の作業フォルダを変えずに、先に見たい
2. 「このボタンの色を直したい」という提案を、まだ誰が直すか決めないまま、書き残しておきたい
3. 自分の枝で作った機能を、仲間に見てもらってから、`main` に取り込みたい

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「Git と GitHub の fetch、pull、プルリクエスト、Issue の違いを、使う場面ごとに、表にまとめてください。ただし、問題の答えは言わないでください。」

## この回のポイント

- ブランチは記録の枝。`switch -c` で作って移り、`merge` で、いるブランチに取り込む。別々のファイルなら、Git が自動で合わせる
- 同じ行を別々に変えると衝突する。`<<<<<<<`、`=======`、`>>>>>>>` の印を消して、残す内容を決め、`add` と `commit` で完成させる。やめたいときは `merge --abort`
- `pull` は `fetch` と `merge` の組み合わせ。`push` が拒否されたら、`--force` ではなく、`pull` してから送り直す。`pull` でも衝突は起きる
- プルリクエスト（変更を取り込んでもらうお願い）、レビュー（見てもらうこと）、Issue（課題や提案の掲示板）は、人と作るための GitHub の仕組み

## 解答

### 問1の解答

```python
run_git("switch", "-c", "add-soup", cwd=q1_alice)
commit_file(q1_alice, "soup.txt", "corn\n", "Add soup")
run_git("switch", "main", cwd=q1_alice)
run_git("merge", "add-soup", cwd=q1_alice)     # Fast-forward と出る
print(list_files(q1_alice))
run_git("log", "--oneline", cwd=q1_alice)
```

`main` には、枝を作ってから新しい記録が無いので、`Fast-forward` になり、`soup.txt` が `main` に現れます。`log` の一番上は `Add soup` です。

### 問2の解答

```python
run_git("merge", "--no-edit", "veggie", cwd=q2_alice)       # CONFLICT と出る
write_file(q2_alice, "menu.txt", "vegetable curry with egg\nramen\n")
show_file(q2_alice, "menu.txt")                              # 印が無い
run_git("add", "menu.txt", cwd=q2_alice)
run_git("commit", "--no-edit", cwd=q2_alice)
run_git("status", "--short", cwd=q2_alice)                   # 何も出ない
```

`merge` で `CONFLICT` と出ます。印を含めて、ファイルの中身を、残したい形に書き直してから、`add`、`commit` で完成させます。`status --short` が空になり、印も残っていなければ成功です。

### 問3の解答

```python
run_git("push", cwd=q3_alice)                       # rejected と出る
run_git("pull", "--no-edit", cwd=q3_alice)          # Bob の記録を受け取って、合わせる
run_git("push", cwd=q3_alice)                       # 送れる
run_git("log", "--oneline", cwd=q3_site)
```

最初の `push` は、リモートに、Alice の手元に無い `Add b` があるので、`rejected` になります。`pull` で、Bob の記録を受け取って合わせると（`a.txt` と `b.txt` は別のファイルなので、衝突しません）、`Merge branch 'main' of ...` の記録ができ、`push` が通ります。`q3_site` の `log` には、`Merge ...`、`Add a`、`Add b`、`Add menu` が並びます。

### 問4の解答

```text
1: fetch  （手元に取ってくるだけで、作業フォルダは変わらない。log main..origin/main で中身を見られる）
2: Issue  （提案や課題を書き残す掲示板。まだ変更そのものは作らなくてよい）
3: プルリクエスト  （自分の枝を push して、見てもらってから main に取り込む）
```

1 で、見たあとに受け取るなら、`pull`（または `merge`）を使います。3 の取り込みは、GitHub の画面の「Merge」のボタンのほか、手元で `merge` して `push` してもできます。

次の回：第8回「通してやってみる」
