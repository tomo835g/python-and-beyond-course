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

# 教材10「ネットワークとセキュリティ」第14回　記録から怪しいログインを見つける

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tomo835g/python-and-beyond-course/blob/main/10_security/14_suspicious_login.ipynb)

作者：紺野友彦（Tomohiko KONNO） ／ 出典：https://github.com/tomo835g/python-and-beyond-course ／ ライセンス：文章 CC BY 4.0、コード MIT

分からないところは AI に聞いてみよう（やり方は 教材1 第1部 第2回「分からないときは AI に聞く」）

## この回でできるようになること

- サーバーの認証ログ（ログインの成功と失敗の記録）の 1 行を読み、pandas の表にして、時刻・結果・ユーザー名・IP アドレスに分けられる
- 失敗の数え上げから、総当たり（短時間の連続失敗）、パスワードスプレー（多くのユーザーに少しずつ）、失敗の山のあとの成功、ふだんと違う時刻や場所からの成功を、見つけられる
- 見つけたあとの対応（鍵でのログイン、多要素認証、fail2ban のような仕組み）と、記録だけでは分からないことを説明できる

## 先に済ませておく回

- 教材1 第1部 第3回「変数と型」
- 教材1 第1部 第4回「リストとタプル」
- 教材1 第1部 第5回「辞書と集合」
- 教材1 第1部 第6回「条件分岐」
- 教材1 第1部 第7回「繰り返し」
- 教材1 第1部 第8回「関数」
- 教材1 第1部 第9回「ライブラリを使う」
- 教材1 第1部 第10回「NumPy」（乱数で見本を作るのに少し使います）
- 教材1 第1部 第11回「pandas」（表の読み書き、絞り込み、`groupby` を使います）
- 教材10 第4回「パスワードと鍵を守る」（総当たりと二段階認証の話。この回はその続きです）

文字の形で探す `re`（正規表現）と、日時の計算（`pd.Timestamp`・`pd.Timedelta`）も少し使いますが、教材1 第1部では扱っていないので、この回の説明どおりに書き写して使えば十分です（くわしくは、教材1 第2部 第1回「文字列の処理と正規表現」と第2回「日付と時刻」で習います）。

教材10 の第1〜7回は「基本」で、第8回「名前から IP アドレスを調べる（DNS）」からが、Python で実際に確かめる「手を動かして確かめる」です。基本の回を読んでいなくても、教材1 第1部を終えていれば進められますが、第4回「パスワードと鍵を守る」と第6回「だまされないために」は、先に読んでおくと分かりやすくなります。

## 外への通信は、しません

この回では、**外（インターネット）への通信を、いっさいしません**。ほかのコンピュータに接続することも、調べて回ること（スキャン）もしません。使うのは、この教材の中で Python が作った**ログの見本**だけです。

見本に出てくる IP アドレスは、説明用に取ってある `192.0.2.0/24`・`198.51.100.0/24`・`203.0.113.0/24` の中のもの（文書用のアドレス）だけで、ユーザー名も作り話です。実在の誰かの記録ではありません。

自分が管理していないサーバーの記録を、勝手に集めたり、読んだりしてはいけません。この回で身につけるのは、**自分（または自分の組織）が守っているサーバーの記録を、自分で点検する**ための考え方です。

## 認証ログとは

ログインできるサーバー（遠隔操作に使う SSH など）は、**ログインを試みるたびに、1 行の記録を残します**。これを**認証ログ**といいます。Linux のサーバーでは、`/var/log/auth.log` などのファイルに、`sshd`（SSH を受け付ける係）が書いた行が並びます。

```text
Dec 10 09:12:03 server1 sshd[2301]: Failed password for hanako from 192.0.2.10 port 51234 ssh2
Dec 10 09:12:21 server1 sshd[2301]: Accepted password for hanako from 192.0.2.10 port 51234 ssh2
Dec 11 02:14:07 server1 sshd[2650]: Failed password for invalid user admin from 198.51.100.23 port 40188 ssh2
```

1 行には、次のことが入っています。

- 日時（`Dec 10 09:12:03`。**年は書かれていません**。1けたの日は `Dec  1` のように空白で詰めます。また、新しいサーバーでは `2026-12-10T09:12:03` のような、年の入った書き方になっていることもあります）
- 結果：`Accepted`（成功）か `Failed`（失敗）
- どのユーザー名で試したか。`invalid user` は「そんなユーザーは、このサーバーにいない」という意味
- どこから来たか（`from` の後ろの IP アドレス）

ウェブサービスのログイン記録も、形は違っても、「いつ・誰が・どこから・成功か失敗か」が残る点は同じです。この回で覚える見方は、そのまま使えます。

## ログの見本を作る

まず、見本のログを作ります。次のコードは、3 日分（2026年12月10日〜12日）の記録を、乱数で作ります。**中身は、ふつうのログインに、いくつかの怪しい動きを混ぜたもの**です。何が混ざっているかは、あとで自分の手で見つけるので、ここでは読み飛ばしてかまいません（乱数は固定してあるので、いつも同じ見本になります）。

```python
import numpy as np
import pandas as pd

rng = np.random.default_rng(0)
base = pd.Timestamp("2026-12-10")
events = []   # (時刻, 結果, ユーザー名, IP アドレス)

def add(ts, result, user, ip):
    events.append((ts, result, user, ip))

# 1. ふだんのログイン：4 人が、決まった場所から、昼間に入る
home = {"hanako": "192.0.2.10", "taro": "192.0.2.11",
        "jiro": "192.0.2.25", "sato": "192.0.2.40"}
for day in range(3):
    for user, ip in home.items():
        for _ in range(rng.integers(3, 6)):
            t = base + pd.Timedelta(days=day, hours=int(rng.integers(9, 18)),
                                    minutes=int(rng.integers(0, 60)),
                                    seconds=int(rng.integers(0, 60)))
            if rng.random() < 0.3:   # たまに打ち間違える
                add(t - pd.Timedelta(seconds=15), "Failed", user, ip)
            add(t, "Accepted", user, ip)

# 2. 総当たり：12月11日 午前2時台に、5 分間で 240 回
names = ["root", "admin", "ubuntu", "test", "oracle", "postgres"]
for i, sec in enumerate(sorted(rng.integers(0, 300, size=240))):
    t = base + pd.Timedelta(days=1, hours=2, minutes=14, seconds=int(sec))
    add(t, "Failed", names[i % len(names)], "198.51.100.23")

# 3. パスワードスプレー：12月11日 午後、14 人に 1 回ずつ、ゆっくり、2 周
targets = ["hanako", "taro", "jiro", "sato", "yamada", "suzuki", "tanaka",
           "ito", "watanabe", "kato", "nakamura", "kobayashi", "yoshida", "abe"]
for round_no in range(2):
    for i, user in enumerate(targets):
        t = base + pd.Timedelta(days=1, hours=14 + 2 * round_no, minutes=4 * i + int(rng.integers(0, 3)))
        add(t, "Failed", user, "203.0.113.77")

# 4. 失敗の山のあとの成功：12月12日 午前3時台、taro さんのパスワードを当てた
for k in range(35):
    t = base + pd.Timedelta(days=2, hours=3, minutes=5, seconds=12 * k)
    add(t, "Failed", "taro", "198.51.100.99")
add(base + pd.Timedelta(days=2, hours=3, minutes=13), "Accepted", "taro", "198.51.100.99")

# 5. 失敗なしで入った、深夜のログイン（hanako さんが、いつもと違う場所から）
add(base + pd.Timedelta(days=2, hours=3, minutes=41), "Accepted", "hanako", "203.0.113.200")

# 6. 出張先から夜に入った、本人のログイン（悪意はない）
add(base + pd.Timedelta(days=1, hours=21, minutes=30), "Accepted", "jiro", "198.51.100.5")

print(len(events), "件の出来事を作りました")
```

```text
363 件の出来事を作りました
```

次に、これを**ログの文字**（sshd が書くのと同じ形の行）にします。`sshd` は、ログイン以外のこと（接続が閉じた、など）も書くので、関係のない行も少し混ぜます。

```python
valid_users = {"root", "hanako", "taro", "jiro", "sato"}   # このサーバーにいるユーザー

lines = []
for ts, result, user, ip in sorted(events):
    pid = int(rng.integers(1000, 9000))
    port = int(rng.integers(30000, 60000))
    if result == "Accepted":
        msg = f"Accepted password for {user} from {ip} port {port} ssh2"
    elif user in valid_users:
        msg = f"Failed password for {user} from {ip} port {port} ssh2"
    else:
        msg = f"Failed password for invalid user {user} from {ip} port {port} ssh2"
    lines.append(f"{ts:%b %d %H:%M:%S} server1 sshd[{pid}]: {msg}")
    if rng.random() < 0.1:   # 関係のない行も混ぜる
        lines.append(f"{ts:%b %d %H:%M:%S} server1 sshd[{pid}]: Connection closed by {ip} port {port}")

log_text = "\n".join(lines)
print(len(lines), "行")
print(log_text[:420])
```

```text
387 行
Dec 10 09:00:10 server1 sshd[7373]: Accepted password for hanako from 192.0.2.10 port 51438 ssh2
Dec 10 09:07:00 server1 sshd[2802]: Accepted password for taro from 192.0.2.11 port 50842 ssh2
Dec 10 09:45:28 server1 sshd[4339]: Failed password for taro from 192.0.2.11 port 47381 ssh2
Dec 10 09:45:43 server1 sshd[1900]: Accepted password for taro from 192.0.2.11 port 35263 ssh2
Dec 10 09:50:46 server1 sshd[1002]: Fail
```

ここまでで、`log_text` に、本物の認証ログと同じ形の文字が入りました。以降は、**この文字だけを手がかりに**調べます。

## ログを pandas の表にする

1 行ずつ人が読むのは大変なので、pandas の表（`DataFrame`）にします。行を「日時」「結果」「ユーザー名」「IP アドレス」に切り分けるのに、`re`（文字の「形」で探す道具。教材10 第1回「この教材での AI の使い方」と第5回「個人情報と AI」でも使いました）の考え方を、pandas の `str.extract` で使います。`( )` で囲んだ部分が、取り出す欄になります。形の細かい書き方は、分からなくても読み進められます（この形は、日が 2 けたの `Dec 10` のような行だけに合わせてあります。1けたの日が空白で詰められた `Dec  1` の行には合わないので、実際のログでは形を少し変えます）。

```python
pattern = (r"^(\w{3} \d{2} \d{2}:\d{2}:\d{2}) \S+ sshd\[\d+\]: "
           r"(Accepted|Failed) password for (?:invalid user )?(\S+) from (\S+) port")

raw = pd.Series(log_text.split("\n"))
df = raw.str.extract(pattern)
df.columns = ["time", "result", "user", "ip"]
print("行の数:", len(df), "／ 形に合わなかった行:", df["time"].isna().sum())
```

```text
行の数: 387 ／ 形に合わなかった行: 24
```

形に合わなかった行（`Connection closed` など）は、欄が全部 `NaN`（空）になっています。ログインの記録ではないので、取り除きます。

さらに、`time` は年のない文字なので、**年を足して日時の型に直します**。ログには年が書かれていないので、ここでは 2026 年だと、自分で決めて補います（年をまたぐログでは、この決め方は通用しません）。

```python
df = df.dropna().copy()
df["time"] = pd.to_datetime("2026 " + df["time"], format="%Y %b %d %H:%M:%S")
# invalid user（このサーバーにいないユーザー）かどうかも、元の行から拾っておく
df["invalid"] = raw[df.index].str.contains("invalid user")
df = df.reset_index(drop=True)
print(df.head())
print(df.dtypes)
```

```text
                 time    result    user          ip  invalid
0 2026-12-10 09:00:10  Accepted  hanako  192.0.2.10    False
1 2026-12-10 09:07:00  Accepted    taro  192.0.2.11    False
2 2026-12-10 09:45:28    Failed    taro  192.0.2.11    False
3 2026-12-10 09:45:43  Accepted    taro  192.0.2.11    False
4 2026-12-10 09:50:46    Failed    taro  192.0.2.11    False
time       datetime64[us]
result                str
user                  str
ip                    str
invalid              bool
dtype: object
```

これで、表になりました（型の名前は、pandas の版によって、`str` が `object`、`datetime64[us]` が `datetime64[ns]` と出ることもあります）。まず全体を眺めます。成功と失敗の数、見える IP アドレスの数を数えます。

```python
print(df["result"].value_counts())
print()
print("IP アドレスの種類:", df["ip"].nunique())
```

```text
result
Failed      311
Accepted     52
Name: count, dtype: int64

IP アドレスの種類: 9
```

### やってみよう

`df["user"].value_counts()` を表示して、試されたユーザー名のうち、回数が多いものを見てみましょう。「このサーバーにいない名前」が、上のほうに混じっていないでしょうか。

## 失敗を数える

ログイン失敗は、人が打ち間違えただけでも起きます。**1 回の失敗は、ふつうのこと**です。見るべきは、**数と、集中のしかた**です。まず、IP アドレスごとの失敗の数を数えます。

```python
failed = df[df["result"] == "Failed"]
per_ip = failed.groupby("ip").size().sort_values(ascending=False)
print(per_ip)
```

```text
ip
198.51.100.23    240
198.51.100.99     35
203.0.113.77      28
192.0.2.11         5
192.0.2.40         2
192.0.2.10         1
dtype: int64
```

失敗の数は、IP アドレスによって、大きく違います。ここでは、ふだんのログインの打ち間違いは、数回しかありません。数が飛び抜けている IP アドレスが、まず目に付きます。

ただし、**数が多い = 怪しい、とは限りません**。大学や会社の中では、多くの人が同じ IP アドレスを通ってくる（同じ出口を共有している）こともあるからです。次の節から、数だけでなく**時間と相手**を見ます。

### やってみよう

`failed.groupby("user").size().sort_values(ascending=False)` で、ユーザー名ごとの失敗の数を見てみましょう。実際にいるユーザー（`hanako`・`taro` など）と、いない名前（`admin`・`ubuntu` など）で、どう違いますか。

## 短時間の連続失敗：総当たり

**総当たり**（ブルートフォース）は、パスワードを片っ端から試す攻撃です（教材10 第4回「パスワードと鍵を守る」）。人間には打てない速さで、失敗が並びます。そこで、**時間を 5 分ごとの区切りに分け、IP アドレスごとに、区切りの中の失敗を数えます**。

```python
failed = failed.copy()
failed["window"] = failed["time"].dt.floor("5min")   # 5 分ごとの区切りに切り捨てる
burst = failed.groupby(["ip", "window"]).size()
print(burst.sort_values(ascending=False).head())
```

```text
ip             window             
198.51.100.23  2026-12-11 02:15:00    193
               2026-12-11 02:10:00     47
198.51.100.99  2026-12-12 03:05:00     25
               2026-12-12 03:10:00     10
203.0.113.77   2026-12-11 14:40:00      2
dtype: int64
```

人が打ち間違えるのは、1 区切りに 1〜2 回ほどです。**しきい値**（これ以上なら怪しいとする数）を、たとえば 10 回にして、超えたものを拾います。

```python
THRESHOLD = 10
suspects = burst[burst >= THRESHOLD]
print(suspects)
```

```text
ip             window             
198.51.100.23  2026-12-11 02:10:00     47
               2026-12-11 02:15:00    193
198.51.100.99  2026-12-12 03:05:00     25
               2026-12-12 03:10:00     10
dtype: int64
```

見つかった IP アドレスは、どんなユーザー名を試しているでしょうか。

```python
ip = "198.51.100.23"
tried = failed[failed["ip"] == ip]
print("期間:", tried["time"].min(), "〜", tried["time"].max())
print(tried["user"].value_counts())
print("存在しない名前の割合:", round(tried["invalid"].mean(), 2))
```

```text
期間: 2026-12-11 02:14:01 〜 2026-12-11 02:18:58
user
root        40
admin       40
ubuntu      40
oracle      40
test        40
postgres    40
Name: count, dtype: int64
存在しない名前の割合: 0.83
```

`root`・`admin`・`ubuntu` のような、**よくある名前を、次々に試しています**。存在しない名前が多いのも、この種の攻撃の特徴です。このような攻撃は、インターネットにつながったサーバーには、毎日のように来ます。

区切りのまたぎ方によっては、1 つの集中が 2 つの区切りに割れます（上でも、`198.51.100.23` の 240 回が、47 回と 193 回に割れています）。割れ方しだいでは、しきい値に届かないことがあります。厳密にやるなら、`rolling("5min")` という「時間の窓をずらしながら数える」道具があります（この回では使いません）。しきい値も 10 回が正解というわけではなく、**サーバーのふだんの様子に合わせて決める**ものです。

### やってみよう

`THRESHOLD` を 3 に下げて、もう一度 `suspects` を表示してみましょう。見つかるものは変わりますか。次に 2 まで下げると、どの IP アドレスが増えるでしょうか。増えた分は、総当たりでしょうか、それとも別の動きでしょうか（次の節につながります）。

## ゆっくり広く：パスワードスプレー

総当たりは速く目立ちます。そこで、**見つかりにくくするために、ゆっくり、多くのユーザーに、1〜2 回ずつ試す**やり方もあります。これを**パスワードスプレー**といいます。よくあるパスワード 1 つを、多くのユーザーに順番に試す、というやり方です。1 つのユーザーへの失敗は少ないので、「何回失敗したらロックする」という仕組みにはかかりにくいのが、ねらいです。

この場合、**IP アドレスごとの失敗の数**だけを見ても、目立ちません。見るのは、**何人（何種類のユーザー名）に試したか**です。

```python
spray = failed.groupby("ip").agg(
    failures=("user", "size"),
    users=("user", "nunique"),
    span=("time", lambda s: s.max() - s.min()),
)
spray["per_user"] = (spray["failures"] / spray["users"]).round(1)
print(spray.sort_values("users", ascending=False))
```

```text
               failures  users            span  per_user
ip                                                      
203.0.113.77         28     14 0 days 02:53:00       2.0
198.51.100.23       240      6 0 days 00:04:57      40.0
192.0.2.10            1      1 0 days 00:00:00       1.0
192.0.2.11            5      1 2 days 01:23:12       5.0
192.0.2.40            2      1 0 days 06:52:02       2.0
198.51.100.99        35      1 0 days 00:06:48      35.0
```

`203.0.113.77` は、失敗の総数は多くないのに、**14 人のユーザー名**に試していて、1 人あたり 2 回ほどです。しかも、期間が数時間にわたっています。人が打ち間違えただけなら、ふつうは**自分のユーザー名**で失敗するだけです。1 つの IP アドレスから、何人分ものユーザー名で、少しずつ失敗が並ぶのは不自然です（ただし、多くの人が同じ出口を共有している場所なら、ありえます。そこは、ふだんの様子と比べて判断します）。

「ユーザーの種類の多さ」と「1 人あたりの少なさ」を組み合わせて、拾う条件にします。

```python
spray_suspects = spray[(spray["users"] >= 5) & (spray["per_user"] <= 3)]
print(spray_suspects.index.tolist())
```

```text
['203.0.113.77']
```

総当たりの IP アドレスは、`users` が 6 種類ありますが、`per_user` が 40 回ほどあるので、この条件には入りません。**同じ見方を変えただけで、別の攻撃が見えてくる**わけです。

### やってみよう

`users >= 5` を `users >= 10` に変えて、結果が変わるか調べてみましょう。変わらないなら、なぜ変わらないのか、`spray` の表を見て説明してみましょう。

## 成功の直前の失敗の山

一番心配なのは、**失敗の山のあとに、成功が来ている**ことです。攻撃が成功して、パスワードを当てられたかもしれません。成功した記録のそれぞれについて、**直前の 30 分間に、同じ IP アドレスから同じユーザーへ、何回失敗していたか**を数えます。

```python
def failures_before(row, minutes=30):
    # row の成功の、直前 minutes 分間の、同じ IP・同じユーザーへの失敗を数える
    start = row["time"] - pd.Timedelta(minutes=minutes)
    mask = ((df["result"] == "Failed") & (df["ip"] == row["ip"]) &
            (df["user"] == row["user"]) &
            (df["time"] >= start) & (df["time"] < row["time"]))
    return int(mask.sum())

accepted = df[df["result"] == "Accepted"].copy()
accepted["prior_failures"] = accepted.apply(failures_before, axis=1)
print(accepted["prior_failures"].value_counts().sort_index())
print()
print(accepted[accepted["prior_failures"] >= 5].to_string())   # to_string() は、列を折り返さずに表示する
```

```text
prior_failures
0     40
1     10
2      1
35     1
Name: count, dtype: int64

                   time    result  user             ip  invalid  prior_failures
341 2026-12-12 03:13:00  Accepted  taro  198.51.100.99    False              35
```

ふつうの成功は、直前の失敗が 0〜2 回です。35 回失敗してから成功している `taro` のログインは、**パスワードを当てられた可能性が高い**ものです。成功した、という記録だけを見ていたら、気づけません。**失敗の記録も、一緒に見る**のが大切です。

## ふだんと違う時刻と場所

失敗が 1 回もなくても、怪しいログインはあります。パスワードが何かの理由で漏れていれば、攻撃者は**1 回で成功します**。そのときは、失敗の山は残りません。手がかりになるのは、**ふだんと違うこと**です。

- **時刻**：その人は、ふだん、いつ入っているか
- **場所**：その人は、ふだん、どこから入っているか

まず、ふだんの様子を知ります。ここでは、成功したログインを、ユーザーごとに集計します。

```python
accepted["hour"] = accepted["time"].dt.hour
print(accepted.groupby("user").agg(
    count=("hour", "size"),
    first_hour=("hour", "min"),
    last_hour=("hour", "max"),
    ips=("ip", "nunique"),
))
```

```text
        count  first_hour  last_hour  ips
user                                     
hanako     13           3         17    2
jiro       13          11         21    2
sato       12           9         17    1
taro       14           3         16    2
```

ふだんのログインは 9 時〜17 時台で、`hanako` と `taro` の 3 時台、`jiro` の 21 時台が、目立ちます（何を「ふだん」とするかは、記録を見て**自分で決める**ものです）。次に、「場所」です。この見本では、ふだんのログイン元は `192.0.2.0/24` というネットワーク（たとえば、大学や会社の中）です。Python の標準の `ipaddress` で、**IP アドレスが、そのネットワークの中か**を調べられます。

```python
import ipaddress

known_net = ipaddress.ip_network("192.0.2.0/24")

def is_known(ip):
    return ipaddress.ip_address(ip) in known_net

print(is_known("192.0.2.10"), is_known("203.0.113.200"))
```

```text
True False
```

これを使って、**ふだんと違う成功**を拾います。時間は、朝 8 時から夜 8 時まで（20 時より前）を「ふだん」とします。

```python
accepted["known_place"] = accepted["ip"].apply(is_known)
accepted["usual_time"] = accepted["hour"].between(8, 19)
odd = accepted[~accepted["known_place"] | ~accepted["usual_time"]]
print(odd[["time", "user", "ip", "known_place", "usual_time", "prior_failures"]].to_string())
```

```text
                   time    user             ip  known_place  usual_time  prior_failures
305 2026-12-11 21:30:00    jiro   198.51.100.5        False       False               0
341 2026-12-12 03:13:00    taro  198.51.100.99        False       False              35
342 2026-12-12 03:41:00  hanako  203.0.113.200        False       False               0
```

3 件、見つかりました。

- `taro`：失敗の山のあとの成功。時刻も場所も、ふだんと違う
- `hanako`：失敗はないのに、午前 3 時に、知らない場所から。**パスワードが漏れていたのかもしれません**
- `jiro`：夜 9 時台に、知らない場所から。**実は、出張先からの本人のログイン**です（見本の作りで、はじめから決めてあります）

3 つ目のように、**ふだんと違う = 怪しい、とは限りません**。記録だけでは、本人か、攻撃者かは分かりません。だから、記録は「**確かめる候補を挙げる**」ためのものです。最後は、**本人に聞く**（別の連絡手段で）ことが必要です。

実際のサービスでは、IP アドレスから「どの国・どの地域か」を推定する専用のデータベース（GeoIP）を使って、「いつもは日本なのに、今回は別の国」という見方もします。この回では、外のデータを使わないので、ネットワークの範囲だけで見ました。ただし、IP アドレスからの場所の推定は**あいまい**で、VPN（通信を別の場所を経由させる仕組み）を使えば、簡単に変わります。

### やってみよう

`usual_time` の範囲を、`between(8, 19)` から `between(10, 16)` に変えて、`odd` を表示し直してみましょう。件数は変わりますか。変わったとしたら、増えた分は、怪しいものですか。

## 実例：1 つのレポートにまとめる

ここまでの見方を、1 つの関数にまとめて、**ログの文字を渡すと、気になる点を書き出す**ようにします。ログを表にする部分を、関数 `load_log` に、見つけた結果を書き出す部分を、`report` にします。

```python
def load_log(text, year=2026):
    # ログの文字を、表にする（年はログにないので、引数で補う）
    raw = pd.Series(text.split("\n"))
    t = raw.str.extract(pattern)
    t.columns = ["time", "result", "user", "ip"]
    t["invalid"] = raw.str.contains("invalid user")
    t = t.dropna(subset=["time"]).copy()
    t["time"] = pd.to_datetime(str(year) + " " + t["time"], format="%Y %b %d %H:%M:%S")
    return t.reset_index(drop=True)

def report(table, net, burst_limit=10):
    # 気になる点を、文のリストにして返す
    notes = []
    fails = table[table["result"] == "Failed"].copy()

    # 1. 総当たり：5 分の区切りの中の失敗が、しきい値以上
    fails["window"] = fails["time"].dt.floor("5min")
    counts = fails.groupby(["ip", "window"]).size()
    for (ip, window), n in counts[counts >= burst_limit].items():
        notes.append(f"総当たりの疑い：{ip} が {window:%m/%d %H:%M} からの 5 分で {n} 回失敗")

    # 2. パスワードスプレー：多くのユーザーに、少しずつ
    per_ip = fails.groupby("ip").agg(n=("user", "size"), users=("user", "nunique"))
    for ip, row in per_ip.iterrows():
        if row["users"] >= 5 and row["n"] / row["users"] <= 3:
            notes.append(f"スプレーの疑い：{ip} が {row['users']} 人のユーザー名に、計 {row['n']} 回失敗")

    # 3. 成功：直前の失敗の山、ふだんと違う時刻と場所
    for _, row in table[table["result"] == "Accepted"].iterrows():
        start = row["time"] - pd.Timedelta(minutes=30)
        prior = ((table["result"] == "Failed") & (table["ip"] == row["ip"]) &
                 (table["user"] == row["user"]) &
                 (table["time"] >= start) & (table["time"] < row["time"])).sum()
        reasons = []
        if prior >= 5:
            reasons.append(f"直前 30 分に {prior} 回失敗")
        if ipaddress.ip_address(row["ip"]) not in net:
            reasons.append("ふだんの場所の外")
        if not 8 <= row["time"].hour < 20:
            reasons.append("ふだんの時間の外")
        if reasons:
            notes.append(f"要確認の成功：{row['time']:%m/%d %H:%M} {row['user']} ({row['ip']})：" + "、".join(reasons))
    return notes

for note in report(load_log(log_text), known_net):
    print("・", note)
```

```text
・ 総当たりの疑い：198.51.100.23 が 12/11 02:10 からの 5 分で 47 回失敗
・ 総当たりの疑い：198.51.100.23 が 12/11 02:15 からの 5 分で 193 回失敗
・ 総当たりの疑い：198.51.100.99 が 12/12 03:05 からの 5 分で 25 回失敗
・ 総当たりの疑い：198.51.100.99 が 12/12 03:10 からの 5 分で 10 回失敗
・ スプレーの疑い：203.0.113.77 が 14 人のユーザー名に、計 28 回失敗
・ 要確認の成功：12/11 21:30 jiro (198.51.100.5)：ふだんの場所の外、ふだんの時間の外
・ 要確認の成功：12/12 03:13 taro (198.51.100.99)：直前 30 分に 35 回失敗、ふだんの場所の外、ふだんの時間の外
・ 要確認の成功：12/12 03:41 hanako (203.0.113.200)：ふだんの場所の外、ふだんの時間の外
```

出てきた項目の**順番や数**は、見本の作り方で決まっています。どの項目も、**「見つけた」ではなく「疑い」「要確認」**です。記録は、攻撃者が何をしたかの全部ではなく、**サーバーが見たこと**だけです。次のようなことは、この記録だけでは分かりません。

- 攻撃者が、成功したあとに、何をしたか（これは別の記録を見ます）
- 攻撃者が、ほかのサーバーからも来ていないか（ログには、**自分のサーバーに来たものだけ**が残ります）
- 記録そのものが、書き換えられていないか（乗っ取られたサーバーでは、攻撃者が記録を消すことがあります。記録を、別のサーバーにも送って残しておく方法があります。教材10 第9回「ハッシュで改ざんを見つける」の考え方も使えます）

## 見つけたあと、どうするか

見つけたあとにすることは、**自分の持ち物を守ること**です。仕返し（相手のコンピュータに入る、調べて回る）は、してはいけません。法律に反することがあるうえ、攻撃元は、乗っ取られた無関係の機械であることも多いからです。

まず、**成功の疑いがあるとき**（上の `taro` と `hanako`）は、その場で次のことをします。

1. 該当のアカウントの**パスワードを、すぐに変える**。実際のサービスでは、ログイン中の状態（セッション）も、全部切る
2. **本人に、別の連絡手段で確かめる**（「午前 3 時に、ログインしましたか」）
3. そのアカウントで、**何をしたか**を調べる。ほかのアカウントや、ほかのサービスで、同じパスワードを使っていなかったか確かめる
4. 組織の場合は、**担当者（情報システム部門など）にすぐ知らせる**。自分だけで抱えない

次に、**これからの対策**です。記録の点検は、あとから気づく仕組みです。そもそも**成功させない仕組み**が大切です。

- **鍵でログインする**：パスワードの代わりに、教材10 第11回「暗号の仕組み2：公開鍵と電子署名」で見た公開鍵の仕組みで、本人かどうかを確かめます。SSH では、サーバー側で**パスワードでのログインをやめる**ことができます。そうすれば、総当たりやスプレーが来ても、パスワードを当てて入ることはできません（秘密鍵のファイルは、パスワードと同じく、盗まれないように守ります）
- **多要素認証（二段階認証）**：パスワードに加えて、もう 1 つの確認を付けます（教材10 第4回「パスワードと鍵を守る」）。パスワードが漏れても、すぐには入れません
- **fail2ban のような道具**：認証ログを自動で見張り、**短時間に何度も失敗した IP アドレスを、一定時間、締め出します**。考え方は、この回の「総当たり」の見つけ方と同じです（区切りではなく、ずらしながらの時間の窓で数えます）。ただし、スプレーのようにゆっくり来るものや、たくさんの IP アドレスに分けて来るものには、効きにくいので、鍵と多要素が土台になります
- **使い回さない・長いパスワード**：スプレーで当たるのは、短くてよくあるパスワードです（教材10 第4回）
- **見る習慣**：記録は、取っておくだけでは、役に立ちません。自動で通知する、定期的に見る、という仕組みと一緒に使います

fail2ban のような仕組みの、ごく小さな見本を作ってみます。「失敗がしきい値以上の IP アドレス」を、**締め出し候補の一覧**にするだけです（実際に通信を止めはしません）。

```python
def ban_candidates(table, limit=10):
    fails = table[table["result"] == "Failed"].copy()
    fails["window"] = fails["time"].dt.floor("5min")
    counts = fails.groupby(["ip", "window"]).size()
    return sorted(set(ip for (ip, window), n in counts.items() if n >= limit))

print(ban_candidates(load_log(log_text)))
```

```text
['198.51.100.23', '198.51.100.99']
```

`198.51.100.99`（`taro` さんを狙った 35 回）と `198.51.100.23`（240 回）が挙がります。一方、`203.0.113.77`（スプレー）は、1 区切りの失敗が少ないので、挙がりません。**1 つの道具だけでは、見逃す攻撃がある**ことが分かります。

## 例題

### 問1（コードを少し変える）

`df` を使って、**成功したログインの数を、ユーザーごとに**数えてください。多い順に表示します。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。pandas の表から、`result` が `Accepted` の行だけを取り出して、`user` ごとの行数を数えるには、どの順で何を書けばよいですか。」

### 問2（コードを少し変える）

`failed` を使って、**失敗の数が多い時間帯**を調べます。`failed["time"].dt.hour` を使って、**1 時間ごと（0 時台〜23 時台）の失敗の数**を数え、多い順に上位 3 つを表示してください。深夜〜早朝に、集中していますか。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。pandas の日時の列から『時』だけを取り出して、その値ごとに行を数え、多い順に並べるには、どう書けばよいですか。」

### 問3（自分で書く）

表 `table` と、ユーザー名 `user` を受け取り、**そのユーザーに対して、失敗が最も多かった IP アドレスと、その回数**を返す関数 `worst_ip(table, user)` を書いてください。失敗が 1 件もなければ `None` を返します。`worst_ip(df, "taro")` と、`worst_ip(df, "nobody")` で試します。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。pandas の表から、条件に合う行を取り出して、`ip` ごとの行数を数え、最大のものを取り出すには、どう書けばよいですか。0 件のときの扱いも考えたいです。」

### 問4（自分で書く）

**1 回の成功**の行（`accepted` の 1 行、辞書のようにアクセスできるもの）を受け取り、**「ふだんの場所の外か」「ふだんの時間の外か」を見て、`"要確認"` か `"ふつう"` の文字を返す**関数 `judge(row)` を書いてください。場所の判定は本文の `is_known`、時間は朝 8 時から夜 8 時前までを「ふだん」とします。`accepted.apply(judge, axis=1).value_counts()` で、何件ずつか数えてください。

```python
# ここに書いてみよう
```

詰まったら AI にこう聞いてみよう：「答えは言わずに、ヒントを 1 つだけください。pandas の `apply(関数, axis=1)` で、行ごとに関数を呼んだとき、その関数の中で、行の列の値は、どう取り出せますか。」

## この回のポイント

- 認証ログの 1 行には、日時・結果・ユーザー名・IP アドレスが入っている。pandas の表にすれば、数える・絞る・まとめるで調べられる。年がない、関係のない行が混ざるなど、**ログの癖**に気をつける
- 見る観点は、**数**（失敗の多さ）、**時間の集中**（総当たり）、**広がり**（何人に試したか。スプレー）、**順番**（失敗の山のあとの成功）、**ふだんとの違い**（時刻・場所）。1 つの見方だけでは、見逃す攻撃がある
- 見つかるのは「疑い」で、本人か攻撃者かは記録だけでは決まらない。成功の疑いがあれば、パスワードを変え、別の連絡手段で本人に確かめ、担当者に知らせる。仕返しや、ほかのコンピュータを調べることはしない
- 土台の対策は、**鍵でのログイン、多要素認証、使い回さない長いパスワード**。fail2ban のような道具は、短時間の連続失敗を自動で止めるが、ゆっくり来るものには効きにくい。記録は、取るだけでなく、**見る仕組み**と一緒に使う

## 解答

### 問1の解答

```python
accepted_all = df[df["result"] == "Accepted"]
print(accepted_all.groupby("user").size().sort_values(ascending=False))
```

```text
user
taro      14
hanako    13
jiro      13
sato      12
dtype: int64
```

`accepted_all["user"].value_counts()` でも、同じ結果になります。

### 問2の解答

```python
by_hour = failed["time"].dt.hour.value_counts()
print(by_hour.head(3))
```

```text
time
2     240
3      35
14     15
Name: count, dtype: int64
```

2 時台（240 回）と 3 時台（35 回）が突出しています（総当たりと、`taro` さんを狙った攻撃のため）。3 番目の 14 時台は、ほとんどが、スプレーが昼間にゆっくり続いたぶんです。ふだんの打ち間違いは、昼間に、ばらばらに起きます。**時間帯の偏り**も、手がかりの 1 つです。

### 問3の解答

```python
def worst_ip(table, user):
    sub = table[(table["result"] == "Failed") & (table["user"] == user)]
    if sub.empty:
        return None
    counts = sub["ip"].value_counts()
    return counts.index[0], int(counts.iloc[0])

print(worst_ip(df, "taro"))
print(worst_ip(df, "nobody"))
```

```text
('198.51.100.99', 35)
None
```

`value_counts()` は、多い順に並べて返すので、先頭が最大です。`sub.empty` は、0 件かどうかを調べます。0 件の表に `counts.index[0]` と書くと、エラーになるので、先に調べて返しています。

### 問4の解答

```python
def judge(row):
    outside_place = not is_known(row["ip"])
    outside_time = not 8 <= row["time"].hour < 20
    if outside_place or outside_time:
        return "要確認"
    return "ふつう"

print(accepted.apply(judge, axis=1).value_counts())
```

```text
ふつう    49
要確認     3
Name: count, dtype: int64
```

`row["time"]` は、日時の型なので、`.hour` で「時」が取り出せます。「場所の外」か「時間の外」のどちらか一方でも当てはまれば `"要確認"` にしています（`or`）。両方を満たすときだけにしたいなら `and` にします。どちらが良いかは、**見逃しと誤報のどちらを避けたいか**で決まります。

次の回：第15回「通してやってみる」
