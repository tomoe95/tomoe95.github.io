# Checker-chan（チェッカーちゃん）

DRAFT — not published.

[日本語](../ja/)

**Checker-chan helps you spot fake emails: it marks likely scams in red and suspicious mail in yellow.**

![Gmail: the Checker-chan panel shows "🔴 Likely fake", score 130 and four reasons](../images/gmail-danger-en.png)

![Gmail: a genuine Google security email marked "✅ Verified official"](../images/gmail-official-en.png)

![Mac Mail: likely fakes in red, suspicious mail in yellow; the banner above the email and the "Why" panel show the reasons](../images/mac-danger-en.png)

![A real phishing email that pretended to be Amazon.co.jp, caught by Checker-chan: the display name says Amazon, but the sender address is not Amazon's (score 65)](../images/mac-real-scam.png)

*A real scam email from the developer's own inbox — it imitates Amazon.co.jp; it was not sent by Amazon.*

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
- Gmail add-on: TODO(owner): Google Workspace Marketplace link
- Mac app: TODO(owner): download link / Mac App Store link — then Mail → Settings… → Extensions → tick Checker-chan

## Privacy
Everything happens inside your Google account or on your Mac. Checker-chan has no server, stores nothing and sends your emails
nowhere. Read the [privacy policy](privacy.md).

## Contact
Contact: [mikiwame.mailcheck@gmail.com](mailto:mikiwame.mailcheck@gmail.com) · Security problems: see [security policy](security.md)
