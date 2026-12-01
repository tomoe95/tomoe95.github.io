---
title: Checker-chan
---

<section class="hero" markdown="0">
<h1>Checker-chan</h1>
<p class="reading">チェッカーちゃん</p>
<p class="lead">Is this email real? Checker-chan checks the common warning signs of phishing — and shows you the verdict <em>with the reasons</em>.</p>
<div class="chips">
<span class="chip danger">🔴 Likely fake</span>
<span class="chip caution">🟡 Caution</span>
<span class="chip normal">⚪ Normal</span>
<span class="chip official">✅ Verified official</span>
</div>
<p class="platforms">For Gmail (web and phone) and Mail on the Mac · Japanese and English</p>
</section>

<div class="gallery" markdown="0">
<figure><a href="../images/gmail-danger-en.png"><img src="../images/gmail-danger-en.png" alt="Gmail: the Checker-chan panel shows Likely fake, score 130, and four reasons" loading="lazy"></a>
<figcaption><strong>Gmail</strong> — open an email and the panel tells you what is wrong with it.</figcaption></figure>
<figure><a href="../images/gmail-official-en.png"><img src="../images/gmail-official-en.png" alt="Gmail: a genuine Google security email marked Verified official" loading="lazy"></a>
<figcaption><strong>Gmail</strong> — genuine mail from well-known companies is marked as verified.</figcaption></figure>
<figure><a href="../images/mac-danger-en.png"><img src="../images/mac-danger-en.png" alt="Mac Mail: likely fakes in red, suspicious mail in yellow; the banner and the Why panel show the reasons" loading="lazy"></a>
<figcaption><strong>Mac Mail</strong> — scams turn red and suspicious mail yellow; the banner and the “Why” panel explain why.</figcaption></figure>
<figure><a href="../images/mac-official-en.png"><img src="../images/mac-official-en.png" alt="Mac Mail: a genuine Google email with the green Verified official banner and panel" loading="lazy"></a>
<figcaption><strong>Mac Mail</strong> — genuine mail gets a green “Verified official” banner.</figcaption></figure>
<figure class="wide"><a href="../images/mac-real-scam.png"><img src="../images/mac-real-scam.png" alt="A real phishing email imitating Amazon.co.jp, caught by Checker-chan with score 65" loading="lazy"></a>
<figcaption><strong>A real scam, caught</strong> — this email from the developer’s own inbox imitates Amazon.co.jp; it was not sent by Amazon. The name says “Amazon”, the address does not.</figcaption></figure>
</div>

## How it decides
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

## Where it works

| | Gmail add-on | Mac Mail extension |
|---|---|---|
| Where | Gmail on the web, and the Gmail app on iPhone / Android | The Mail app on a Mac (iCloud, Gmail and Outlook accounts) |
| What you see | A panel with the result and the reasons when you open an email | Red / yellow background and a flag on new emails; a banner with the reasons when you open one |
| On your phone | Yes, in the Gmail app | The flag appears in Mail on iPhone (the background colour does not) |

## Limits

- **Gmail:** an email is checked **when you open it**. The inbox list itself is not coloured.
- **Mac:** only **new** emails arriving in the **Inbox** are checked, and only while your Mac is on with Mail running.
  Emails that were already there are not re-checked.
- Supported providers for the authentication check: Gmail, iCloud, Outlook / Microsoft 365. With other providers the other
  checks still work.

## Install

Checker-chan is in a **test period** and not yet available to download.

- **Gmail add-on:** coming to the Google Workspace Marketplace after testing. Want to try it now? Email [checkerchan2027@gmail.com](mailto:checkerchan2027@gmail.com).
- **Mac app:** you can build it yourself for free with Xcode and your own Apple ID — see the [source code and instructions](https://github.com/tomoe95/phishing-mail-checker#build-it-yourself). Then: Mail → Settings… → Extensions → tick Checker-chan.

## Privacy
Everything happens inside your Google account or on your Mac. Checker-chan has no server, stores nothing and sends your emails
nowhere. Read the [privacy policy](privacy.md).

## Contact
Contact: [checkerchan2027@gmail.com](mailto:checkerchan2027@gmail.com) · Security problems: see [security policy](security.md)
