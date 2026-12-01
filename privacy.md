# Privacy Policy / プライバシーポリシー

DRAFT — not published. / 下書き（未公開）

[English](#en) · [日本語](#ja)

---

<a id="en"></a>

## English

**Product:** Checker-chan（チェッカーちゃん）
**Developer and data controller:** Tomoe Tezuka, based in Hungary (EU)
**Contact:** [mikiwame.mailcheck@gmail.com](mailto:mikiwame.mailcheck@gmail.com)
**Last updated:** 30 November 2026

### In short
Checker-chan checks whether an email looks genuine or like a scam. **It does all of this inside your Google account
(Gmail) or on your own Mac. The developer does not receive, store or share your emails or any other personal data.**

### Gmail add-on

**What it reads, and when.** Only when you open an email in Gmail, Checker-chan reads **that one email**: its sender,
reply-to address, subject, text, and its technical headers (including the "Authentication-Results" that show whether the
sender passed Gmail's checks). It also reads your own email address (only to recognise emails you sent yourself) and your
Gmail language (to show Japanese or English). It cannot read any other email, and it cannot change, move, label, send or
delete anything.

**Permissions it asks Google for:**
| Permission | Why |
|---|---|
| Run as a Gmail add-on | to show the Checker-chan panel in Gmail |
| View your email messages when the add-on is running | to check the email you have open — only that one, only while it is open |
| See your primary email address | to recognise emails you sent yourself |
| Know your language / locale | to show the panel in your language |

**What happens to it.** The check runs once, in memory, and the result is shown to you in the panel.
- **Nothing is stored** — no copies, no history, no settings.
- **Nothing is sent** to the developer or anyone else. Checker-chan has no server of its own and makes no internet requests.
- **No tracking, no advertising, no analytics.**

**Google's processing.** The add-on is built with Google Apps Script. Its code runs on Google's servers, as you, inside
your own Google account — your email is checked where it already is. Google's processing is covered by Google's own
Privacy Policy (https://policies.google.com/privacy).

### Mac app (Mail extension)

**What it reads, and when.** When the Mail app on your Mac downloads a new message into an Inbox, Mail gives that message
to the Checker-chan extension. Checker-chan reads the sender, recipients, subject, text and technical headers. It also checks an email
**when you open it** (in any mailbox), to show the warning banner described below. It skips only copies of emails you
sent to yourself, and it never looks into encrypted or digitally signed emails.

**What happens to it.**
- The check runs **entirely on your Mac**. The extension is not allowed to use the internet (macOS sandbox), so it cannot
  send anything anywhere.
- Nothing is stored: no copies, no history. A short technical line (the result, e.g. "caution, score 35") is written to
  your Mac's own system log; it contains no subject, sender or text and stays on your Mac.
- **Banner:** when you open an email that looks fake, suspicious or verified official, Mail shows a short Checker-chan
  banner above it; "Why" shows the reasons. The email itself is never changed, and Checker-chan never signs or encrypts
  emails you send.
- **Marks:** likely fakes get a red background and red flag, suspicious mail a yellow background and yellow flag.
  The background colour stays on your Mac. **The flag is saved by Mail on your mail server** (iCloud, Gmail or Outlook)
  so that it also appears on your iPhone — the same as when you flag an email yourself.
- "Check an .eml file…" in the Checker-chan app reads only the file you choose, in the same way, and saves nothing.

### What we do not do
We do not sell, rent or share data. We do not use your emails to train AI or for anything other than showing you the result.
This website uses no cookies, analytics or third-party scripts. The website host (GitHub Pages) may keep
technical access logs such as IP addresses; see the [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

### How to stop using Checker-chan and remove its access
- **Gmail:** open https://workspace.google.com/marketplace → ⚙️ "Manage apps" → Checker-chan → "Uninstall".
  (Test installs: Apps Script editor → Deploy → Test deployments → Uninstall.)
  Then remove its access at https://myaccount.google.com/permissions → Checker-chan → "Delete all connections".
- **Mac:** Mail → Settings… → Extensions → untick Checker-chan. Then drag "Checker-chan" from Applications to the Bin.
  Flags already set stay on your emails; you can remove them in Mail like any other flag.

### Your rights (EU / GDPR)
The developer is the data controller for Checker-chan. Because Checker-chan does not collect or store personal data, we
normally hold no data about you that we could show, correct or delete. You can still contact us with any question or
request ([mikiwame.mailcheck@gmail.com](mailto:mikiwame.mailcheck@gmail.com)), and you have the right to complain to a data-protection authority — in
Hungary this is the National Authority for Data Protection and Freedom of Information (NAIH, [naih.hu](https://naih.hu)), or the authority
of the EU country where you live.

### Children
Checker-chan is a general tool and does not knowingly collect data from anyone, including children.

### Changes
If this policy changes, the new version will be published on this page with a new date. Important changes will be
announced on this website.

### Limited Use (Google)
Checker-chan's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including
the Limited Use requirements.

---

<a id="ja"></a>

## 日本語

**製品名：** Checker-chan（チェッカーちゃん）
**開発者・データ管理者：** Tomoe Tezuka（ハンガリー在住・EU）
**連絡先：** [mikiwame.mailcheck@gmail.com](mailto:mikiwame.mailcheck@gmail.com)
**最終更新日：** 2026年11月30日

### 要約
Checker-chan は、メールが本物か詐欺っぽいかを確かめるツールです。**判定はすべてあなたの Google アカウント（Gmail）の中か、
あなたの Mac の中で行われます。開発者があなたのメールやその他の個人データを受け取ったり、保存したり、共有したりすることはありません。**

### Gmail アドオン

**何を、いつ読むか。** Gmail でメールを開いたときだけ、**そのメール1通**を読みます：差出人、返信先、件名、本文、
技術的なヘッダー（送信元が Gmail の認証を通ったかを示す「Authentication-Results」など）。また、あなた自身のメールアドレス
（自分が送ったメールを見分けるためだけ）と Gmail の表示言語（日本語か英語で表示するため）を読みます。
ほかのメールは読めず、メールの変更・移動・ラベル付け・送信・削除もできません。

**Google に求める権限：**
| 権限 | 理由 |
|---|---|
| Gmail アドオンとして実行 | Gmail に Checker-chan のパネルを表示するため |
| アドオンの実行中にメールを表示 | 開いているメールを判定するため（そのメールだけ、開いている間だけ） |
| メインのメールアドレスの表示 | 自分が送ったメールを見分けるため |
| 言語・地域の設定 | パネルをあなたの言語で表示するため |

**読んだ内容の扱い。** 判定はメモリ上で1回だけ行われ、結果がパネルに表示されます。
- **何も保存しません**（コピー・履歴・設定なし）。
- **開発者にもほかの誰にも何も送りません。** Checker-chan には独自のサーバーがなく、インターネットへの通信もしません。
- **追跡・広告・アクセス解析はありません。**

**Google による処理。** このアドオンは Google Apps Script で作られています。コードは Google のサーバー上で、
あなたとして、あなた自身の Google アカウントの中で動きます。つまりメールは、もともとある場所（Google）で判定されます。
この処理には Google のプライバシーポリシー（https://policies.google.com/privacy）が適用されます。

### Mac アプリ（メール拡張機能）

**何を、いつ読むか。** Mac のメール App が新しいメールを受信トレイにダウンロードしたとき、メール App がそのメールを
Checker-chan 拡張機能に渡します。Checker-chan は差出人・宛先・件名・本文・技術的なヘッダーを読みます。
また、メールを**開いたとき**にも（どのメールボックスでも）、下で説明するバナーを出すために判定します。
自分から自分に送ったメールの控えだけは判定せず、暗号化・電子署名されたメールの中は見ません。

**読んだ内容の扱い。**
- 判定は**すべてあなたの Mac の中**で行われます。拡張機能はインターネットを使うことを許可されていない（macOS のサンドボックス）ため、
  どこにも何も送れません。
- 何も保存しません（コピー・履歴なし）。結果の短い技術的な記録（例：「要注意、スコア 35」）が Mac のシステムログに書かれますが、
  件名・差出人・本文は含まれず、Mac の外には出ません。
- **バナー：** 偽物の可能性・要注意・公式確認済みのメールを開くと、メール App がその上に Checker-chan の短いバナーを表示します。
  「判定の理由」で理由を確認できます。メールそのものは変更せず、送信するメールに署名や暗号化をすることもありません。
- **マーク：** 偽物の可能性が高いメールは赤い背景と赤い旗、要注意のメールは黄色の背景と黄色の旗が付きます。
  背景色はその Mac だけに残ります。**旗はメール App がメールサーバー（iCloud・Gmail・Outlook）に保存する**ため、
  iPhone にも表示されます（自分で旗を付けたときと同じです）。
- Checker-chan アプリの「.eml ファイルを判定…」は、あなたが選んだファイルだけを同じように読み、何も保存しません。

### 行わないこと
データの販売・貸与・共有はしません。メールを AI の学習など、結果を表示する以外の目的に使いません。このウェブサイトは Cookie・アクセス解析・外部スクリプトを使いません。
サイトのホスティング事業者（GitHub Pages）は IP アドレスなどの技術的なアクセスログを保存することがあります（[GitHub のプライバシーに関する声明](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)）。

### 利用をやめる・アクセスを取り消す方法
- **Gmail：** https://workspace.google.com/marketplace → ⚙️「アプリを管理」→ Checker-chan →「アンインストール」。
  （テスト版：Apps Script エディタ → デプロイ → デプロイをテスト → アンインストール）
  その後 https://myaccount.google.com/permissions → Checker-chan →「すべての接続を削除」でアクセスを取り消します。
- **Mac：** メール → 設定… → 機能拡張 → Checker-chan のチェックを外す。その後、アプリケーションフォルダの「Checker-chan」をゴミ箱へ。
  すでに付いた旗はメールに残りますが、ほかの旗と同じようにメール App で外せます。

### あなたの権利（EU・GDPR）
Checker-chan のデータ管理者は開発者です。Checker-chan は個人データを収集・保存しないため、通常、開示・訂正・削除できるあなたのデータを
私たちは持っていません。それでも質問や請求はいつでも連絡先（[mikiwame.mailcheck@gmail.com](mailto:mikiwame.mailcheck@gmail.com)）へどうぞ。
また、データ保護監督機関（ハンガリーでは国家データ保護・情報自由機関 NAIH、[naih.hu](https://naih.hu)、またはお住まいの EU 加盟国の監督機関）に苦情を申し立てる権利があります。

### 子ども
Checker-chan は一般向けのツールで、子どもを含め誰からも意図的にデータを集めることはありません。

### 変更
このポリシーを変更した場合は、新しい日付とともにこのページで公開します。重要な変更はこのウェブサイトでお知らせします。

### 限定使用（Google）
Checker-chan による Google API から受け取った情報の使用は、限定使用の要件を含む [Google API サービスのユーザーデータに関するポリシー](https://developers.google.com/terms/api-services-user-data-policy)に準拠します。
