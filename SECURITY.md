# Security Policy / セキュリティポリシー

DRAFT — not published. / 下書き（未公開）

[English](#en) · [日本語](#ja)

---

<a id="en"></a>

## English

This page is about security problems **in Checker-chan itself** — for example a way to make Checker-chan show "✅ Verified
official" or "⚪ Normal" for a scam, to make it crash on purpose, or to make it read or reveal more than it should.

To report a scam email that Checker-chan missed, or a genuine email it marked as fake, email [mikiwame.mailcheck@gmail.com](mailto:mikiwame.mailcheck@gmail.com) with the subject
"Checker-chan feedback" — that is not a security report.

### How to report
Send an email to **[mikiwame.mailcheck@gmail.com](mailto:mikiwame.mailcheck@gmail.com)** with the subject "Checker-chan security".
Please do not open a public issue or post about it before it is fixed.

Please include:
- which part is affected: the Gmail add-on, the Mac app / Mail extension, or both — and the version or date you used,
- what an attacker can do, and the steps to reproduce it,
- **a made-up example email** that shows the problem (`.eml` file or the relevant headers / HTML), using example domains
  such as `example.com`.

### Please do not
- send real emails, screenshots of real inboxes, or anything containing other people's data, passwords or personal
  information. A synthetic example is always enough;
- test against accounts or mailboxes that are not your own;
- send phishing or spam to other people, or run denial-of-service tests.

### What happens next
- You will get a first reply within **7 days**.
- I will confirm the problem, fix it and tell you when the fix is released. Please give me **90 days**
  before publishing details, or until the fix is out if that is sooner.
- If you want, I will credit you in the release notes.

Checker-chan is developed by one person in their free time, so there is no bug bounty.
**Good-faith research that follows these rules is welcome, and I will not take legal action against it.**

---

<a id="ja"></a>

## 日本語

このページは **Checker-chan 自体のセキュリティ上の問題**についてです。たとえば、詐欺メールを Checker-chan に「✅ 公式確認済み」や
「⚪ 通常」と表示させる方法、わざと判定を止めさせる方法、本来より多くの情報を読ませたり漏らさせたりする方法などです。

Checker-chan が見逃した詐欺メールや、本物なのに偽物と判定されたメールの報告は、[mikiwame.mailcheck@gmail.com](mailto:mikiwame.mailcheck@gmail.com) に件名「Checker-chan feedback」で送ってください
（セキュリティ報告ではありません）。

### 報告のしかた
**[mikiwame.mailcheck@gmail.com](mailto:mikiwame.mailcheck@gmail.com)** に、件名「Checker-chan security」でメールを送ってください。
修正されるまで、公開の issue や SNS などに書かないでください。

含めてほしいこと：
- 影響を受ける部分：Gmail アドオン、Mac アプリ／メール拡張機能、またはその両方 — と、使ったバージョンや日付
- 攻撃者に何ができるか、再現の手順
- 問題を示す**架空の例のメール**（`.eml` ファイル、または関係するヘッダーや HTML）。ドメインは `example.com` などの例示用を使ってください

### しないでほしいこと
- 本物のメール、実際の受信トレイのスクリーンショット、他人のデータ・パスワード・個人情報を含むものを送ること（架空の例で十分です）
- 自分のものではないアカウントやメールボックスでテストすること
- 他人にフィッシングやスパムを送ること、サービス妨害（DoS）のテストをすること

### その後の流れ
- **7日** 以内に最初の返信をします。
- 問題を確認して修正し、修正版の公開時にお知らせします。詳細を公開するのは **90日** 後、または修正版の公開後の早い方まで待ってください。
- 希望があれば、リリースノートにお名前を載せます。

Checker-chan は個人が空き時間に開発しているため、報奨金制度はありません。
**このルールに沿った善意の調査は歓迎します。法的措置をとることはありません。**
