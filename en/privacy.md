# Privacy Policy

**Product:** Checker-chan（チェッカーちゃん）
**Developer and data controller:** Tomoe Tezuka, based in Hungary (EU)
**Contact:** [checkerchan2027@gmail.com](mailto:checkerchan2027@gmail.com)
**Last updated:** 1 December 2026

## In short
Checker-chan checks whether an email looks genuine or like a scam. **It does all of this inside your Google account
(Gmail) or on your own Mac. The developer does not receive, store or share your emails or any other personal data.**

## Gmail add-on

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
- **Test period only:** while Checker-chan is being tested, if the add-on crashes in an unexpected way, Google sends a short
  technical error report (error message, time, possibly which account) to the developer's Google Cloud project, so the bug
  can be fixed. It is designed not to contain your emails, and it is used only to fix bugs. This is switched off before
  the public release.
- **No tracking, no advertising, no analytics.**

**Google's processing.** The add-on is built with Google Apps Script. Its code runs on Google's servers, as you, inside
your own Google account — your email is checked where it already is. Google's processing is covered by Google's own
Privacy Policy (https://policies.google.com/privacy).

## Mac app (Mail extension)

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

## What we do not do
We do not sell, rent or share data. We do not use your emails to train AI or for anything other than showing you the result.
This website uses no cookies, analytics or third-party scripts. The website host (GitHub Pages) may keep
technical access logs such as IP addresses; see the [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## How to stop using Checker-chan and remove its access

- **Gmail:** open https://workspace.google.com/marketplace → ⚙️ "Manage apps" → Checker-chan → "Uninstall".
  (Test installs: Apps Script editor → Deploy → Test deployments → Uninstall.)
  Then remove its access at https://myaccount.google.com/permissions → Checker-chan → "Delete all connections".
- **Mac:** Mail → Settings… → Extensions → untick Checker-chan. Then drag "Checker-chan" from Applications to the Bin.
  Flags already set stay on your emails; you can remove them in Mail like any other flag.

## Your rights (EU / GDPR)
The developer is the data controller for Checker-chan. Because Checker-chan does not collect or store personal data, we
normally hold no data about you that we could show, correct or delete. You can still contact us with any question or
request ([checkerchan2027@gmail.com](mailto:checkerchan2027@gmail.com)), and you have the right to complain to a data-protection authority — in
Hungary this is the National Authority for Data Protection and Freedom of Information (NAIH, [naih.hu](https://naih.hu)), or the authority
of the EU country where you live.

## Children
Checker-chan is a general tool and does not knowingly collect data from anyone, including children.

## Changes
If this policy changes, the new version will be published on this page with a new date. Important changes will be
announced on this website.

## Limited Use (Google)
Checker-chan's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including
the Limited Use requirements.
