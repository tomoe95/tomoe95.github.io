# Checker-chan（チェッカーちゃん）

DRAFT — not published. / 下書き（未公開）

[English](#en) · [日本語](#ja)

---

<a id="en"></a>

## English

**Checker-chan helps you spot fake emails: it marks likely scams in red and suspicious mail in yellow.**

![Gmail: the Checker-chan panel shows "🔴 Likely fake", score 130 and four reasons](images/gmail-danger-en.png)

![Gmail: a genuine Google security email marked "✅ Verified official"](images/gmail-official-en.png)

![Mac Mail: likely fakes in red, suspicious mail in yellow; the banner above the email and the "Why" panel show the reasons](images/mac-danger-en.png)

![A real phishing email that pretended to be Amazon.co.jp, caught by Checker-chan: the display name says Amazon, but the sender address is not Amazon's (score 65)](images/mac-real-scam.png)

*A real scam email from the developer's own inbox — it imitates Amazon.co.jp; it was not sent by Amazon.*

### How it decides
Checker-chan gives each email points for warning signs and shows the result with the reasons:
- **Did the sender pass the email provider's checks?** Gmail, iCloud and Outlook record whether a message really came from
  the domain it claims (SPF, DKIM, DMARC). Checker-chan reads your own provider's result — and ignores fake results that
  scammers hide further down in the message.
- **Is the sender pretending to be a company?** Look-alike addresses such as `amaz0n-co-jp.com`, or a display name that says
  "Apple" while the address is something else.
- **Do the links go where they say?** A link that shows `https://www.apple.com` but really goes somewhere else, links to
  bare IP addresses, and look-alike domains.
- **Is it pushing you to hurry?** Words like "within 24 hours", "account suspended", 「本人確認」, in Japanese and English.

| Result | Meaning |
|---|---|
| ✅ Verified official | Passed the checks and sent from a known company's official domain |
| ⚪ Normal | No warning signs found |
| 🟡 Caution | Some warning signs — check through the official website or app before clicking |
| 🔴 Likely fake | Strong signs of a scam — don't click, don't reply |

**Checker-chan helps; it cannot guarantee.** A ⚪ or ✅ result means no warning signs were found — not that an email is safe.
A real account can be hacked, and new tricks appear all the time. If something feels wrong, check through the official
website or app instead of the link in the email.

### Where it works
| | Gmail add-on | Mac Mail extension |
|---|---|---|
| Where | Gmail on the web, and the Gmail app on iPhone / Android | The Mail app on a Mac (iCloud, Gmail and Outlook accounts) |
| What you see | A panel with the result and the reasons when you open an email | Red / yellow background and a flag on new emails; a banner with the reasons when you open one |
| On your phone | Yes, in the Gmail app | The flag appears in Mail on iPhone (the background colour does not) |

### Limits
- **Gmail:** an email is checked **when you open it**. The inbox list itself is not coloured.
- **Mac:** only **new** emails arriving in the **Inbox** are checked, and only while your Mac is on with Mail running.
  Emails that were already there are not re-checked.
- Supported providers for the authentication check: Gmail, iCloud, Outlook / Microsoft 365. With other providers the other
  checks still work.

### Install
- Gmail add-on: TODO(owner): Google Workspace Marketplace link
- Mac app: TODO(owner): download link / Mac App Store link — then Mail → Settings… → Extensions → tick Checker-chan

### Privacy
Everything happens inside your Google account or on your Mac. Checker-chan has no server, stores nothing and sends your emails
nowhere. Read the [privacy policy](privacy.md).

### Contact
Contact: [mikiwame.mailcheck@gmail.com](mailto:mikiwame.mailcheck@gmail.com) · Security problems: see [SECURITY.md](SECURITY.md)

---

<a id="ja"></a>

## 日本語

**Checker-chan は偽物のメールを見分ける手助けをします。詐欺の可能性が高いメールを赤、怪しいメールを黄色で示します。**

![Gmail：Checker-chan のパネルに「🔴 偽物の可能性が高い」、スコア 130 と4つの理由](images/gmail-danger-ja.png)

![Gmail：本物の Google のセキュリティ通知に「✅ 公式確認済み」](images/gmail-official-ja.png)

![Mac のメール：偽物の可能性は赤、要注意は黄色。メールの上のバナーと「判定の理由」のパネルに理由が表示される](images/mac-danger-ja.png)

![Mac のメール：本物の Google のメールに緑の「公式確認済み」のバナーとパネル](images/mac-official-ja.png)

![Amazon.co.jp になりすました本物のフィッシングメールを Checker-chan が検出：表示名は Amazon だが、送信元アドレスは Amazon のものではない（スコア 65）](images/mac-real-scam-ja.png)

*開発者の受信トレイに実際に届いた詐欺メールです。Amazon.co.jp を装っていますが、Amazon が送ったものではありません。*

### どうやって判断するか
Checker-chan は怪しい点ごとに点数を付け、結果と理由を表示します。
- **送信元はメールサービスの認証を通ったか？** Gmail・iCloud・Outlook は、メールが名乗っているドメインから本当に送られたか
  （SPF・DKIM・DMARC）を記録しています。Checker-chan はあなたのメールサービス自身の結果を読み、詐欺師がメールの下の方に
  仕込む偽の結果は無視します。
- **会社になりすましていないか？** `amaz0n-co-jp.com` のような似せたアドレスや、表示名は「Apple」なのにアドレスは別物、など。
- **リンクは表示どおりの場所に行くか？** `https://www.apple.com` と表示されているのに別の場所へ行くリンク、IP アドレスへのリンク、
  似せたドメインへのリンク。
- **急がせていないか？** 「24時間以内」「アカウントが停止」「本人確認」、英語の "urgent" など（日英どちらも）。

| 結果 | 意味 |
|---|---|
| ✅ 公式確認済み | 認証を通り、よく知られた会社の公式ドメインから送られている |
| ⚪ 通常 | 怪しい点は見つからなかった |
| 🟡 要注意 | 怪しい点がある。リンクを開く前に公式サイトやアプリで確認を |
| 🔴 偽物の可能性が高い | 詐欺の可能性が高い。リンクを開かず、返信もしないで |

**Checker-chan は手助けであり、保証ではありません。** ⚪ や ✅ は「怪しい点が見つからなかった」という意味で、安全を保証するものではありません。
本物のアカウントが乗っ取られることもあり、新しい手口も次々に生まれます。少しでもおかしいと感じたら、メールのリンクではなく
公式サイトやアプリから確認してください。

### 使える場所
| | Gmail アドオン | Mac のメール拡張機能 |
|---|---|---|
| どこで | Web 版 Gmail と、iPhone / Android の Gmail アプリ | Mac のメール App（iCloud・Gmail・Outlook のアカウント） |
| 表示 | メールを開くと、結果と理由のパネル | 新着メールに赤／黄色の背景と旗。開くと理由付きのバナー |
| スマホでは | Gmail アプリで表示 | iPhone のメールに旗が表示（背景色は表示されない） |

### 制限
- **Gmail：** メールは**開いたときに**判定されます。受信トレイの一覧そのものには色は付きません。
- **Mac：** **受信トレイ**に届く**新しい**メールだけを、Mac の電源が入ってメール App が動いている間に判定します。
  すでに届いていたメールは判定し直しません。
- 認証結果の確認に対応しているのは Gmail・iCloud・Outlook / Microsoft 365 です。ほかのメールサービスでも、それ以外のチェックは働きます。

### インストール
- Gmail アドオン：TODO(owner): Google Workspace Marketplace のリンク
- Mac アプリ：TODO(owner): ダウンロード／Mac App Store のリンク — その後 メール → 設定… → 機能拡張 → Checker-chan にチェック

### プライバシー
すべてあなたの Google アカウントの中か、あなたの Mac の中で行われます。Checker-chan にはサーバーがなく、何も保存せず、
メールをどこにも送りません。詳しくは[プライバシーポリシー](privacy.md)をご覧ください。

### 連絡先
連絡先：[mikiwame.mailcheck@gmail.com](mailto:mikiwame.mailcheck@gmail.com) ・ セキュリティ上の問題は [SECURITY.md](SECURITY.md) をご覧ください
