---
title: Checker-chan（チェッカーちゃん）
---

<section class="hero" markdown="0">
<h1>Checker-chan</h1>
<p class="reading">チェッカーちゃん</p>
<p class="lead">このメール、本物？ フィッシング詐欺によくある危険なサインをチェックし、判定を<em>理由と一緒に</em>表示します。</p>
<div class="chips">
<span class="chip danger">🔴 偽物の可能性が高い</span>
<span class="chip caution">🟡 要注意</span>
<span class="chip normal">⚪ 通常</span>
<span class="chip official">✅ 公式確認済み</span>
</div>
<p class="platforms">Gmail（Web・スマホ）と Mac のメール App に対応 ・ 日本語と英語</p>
</section>

<div class="gallery" markdown="0">
<figure><a href="../images/gmail-danger-ja.png"><img src="../images/gmail-danger-ja.png" alt="Gmail：Checker-chan のパネルに偽物の可能性が高い、スコア 130 と4つの理由" loading="lazy"></a>
<figcaption><strong>Gmail</strong> — メールを開くと、どこが怪しいのかをパネルで説明します。</figcaption></figure>
<figure><a href="../images/gmail-official-ja.png"><img src="../images/gmail-official-ja.png" alt="Gmail：本物の Google のセキュリティ通知に公式確認済み" loading="lazy"></a>
<figcaption><strong>Gmail</strong> — よく知られた会社からの本物のメールには「公式確認済み」と表示します。</figcaption></figure>
<figure><a href="../images/mac-danger-ja.png"><img src="../images/mac-danger-ja.png" alt="Mac のメール：偽物の可能性は赤、要注意は黄色。バナーと判定の理由のパネル" loading="lazy"></a>
<figcaption><strong>Mac のメール</strong> — 詐欺メールは赤、怪しいメールは黄色に。バナーと「判定の理由」で理由がわかります。</figcaption></figure>
<figure><a href="../images/mac-official-ja.png"><img src="../images/mac-official-ja.png" alt="Mac のメール：本物の Google のメールに緑の公式確認済みのバナーとパネル" loading="lazy"></a>
<figcaption><strong>Mac のメール</strong> — 本物のメールには緑の「公式確認済み」のバナー。</figcaption></figure>
<figure class="wide"><a href="../images/mac-real-scam-ja.png"><img src="../images/mac-real-scam-ja.png" alt="Amazon.co.jp になりすました本物のフィッシングメールを Checker-chan がスコア 65 で検出" loading="lazy"></a>
<figcaption><strong>本物の詐欺メールを検出</strong> — 開発者の受信トレイに実際に届いたメールです。Amazon.co.jp を装っていますが、Amazon が送ったものではありません。表示名は「Amazon」でも、アドレスは違います。</figcaption></figure>
</div>

## どうやって判断するか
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

## 使える場所

| | Gmail アドオン | Mac のメール拡張機能 |
|---|---|---|
| どこで | Web 版 Gmail と、iPhone / Android の Gmail アプリ | Mac のメール App（iCloud・Gmail・Outlook のアカウント） |
| 表示 | メールを開くと、結果と理由のパネル | 新着メールに赤／黄色の背景と旗。開くと理由付きのバナー |
| スマホでは | Gmail アプリで表示 | iPhone のメールに旗が表示（背景色は表示されない） |

## 制限

- **Gmail：** メールは**開いたときに**判定されます。受信トレイの一覧そのものには色は付きません。
- **Mac：** **受信トレイ**に届く**新しい**メールだけを、Mac の電源が入ってメール App が動いている間に判定します。
  すでに届いていたメールは判定し直しません。
- 認証結果の確認に対応しているのは Gmail・iCloud・Outlook / Microsoft 365 です。ほかのメールサービスでも、それ以外のチェックは働きます。

## インストール

Checker-chan は現在**テスト期間中**で、まだダウンロードできません。

- **Gmail アドオン：** テスト後に Google Workspace Marketplace で公開予定です。今すぐ試したい方は [checkerchan2027@gmail.com](mailto:checkerchan2027@gmail.com) までご連絡ください。
- **Mac アプリ：** Xcode と自分の Apple ID があれば、無料で自分でビルドできます（[ソースコードと手順](https://github.com/tomoe95/phishing-mail-checker#build-it-yourself)）。その後 メール → 設定… → 機能拡張 → Checker-chan にチェック。

## プライバシー
すべてあなたの Google アカウントの中か、あなたの Mac の中で行われます。Checker-chan にはサーバーがなく、何も保存せず、
メールをどこにも送りません。詳しくは[プライバシーポリシー](privacy.md)をご覧ください。

## 連絡先
連絡先：[checkerchan2027@gmail.com](mailto:checkerchan2027@gmail.com) ・ セキュリティ上の問題は [セキュリティポリシー](security.md) をご覧ください
