# Kingdom Principles: Interactive Edition 👑

*The Constitution, Culture, and Governance of Heaven on Earth*, by **Engr. (Dr.) Joseph Yusuf ONNI**.

🌐 **https://onnijoseph.github.io/kingdom-principles/**

## Launch 📅

The site shows a countdown until **Thursday, 31 December 2026, 00:00 West Africa Time**. From then, readers create a free account or sign in, and the book opens.

The book (`book.enc`) and the printable edition (`pdf.enc`) are encrypted. The key is released only to signed-in readers, and only from launch. The database rules enforce this, not the page.

## Accounts 👤

Sign-in uses the same Firebase project as the author's CCC study guide (`celestial-constitution`). One account opens both books. This book's progress is saved under `progress.kp` in each reader's own record, so the two books never overwrite each other. The database rules live in the CCC study guide repository; this site needs no extra rules.

## Files 📁

| File | Purpose |
|---|---|
| `index.html` | Page shell with the launch gate |
| `gate.js` | Countdown, sign-in and sign-up, decrypts the book |
| `account.js` | My account page and progress sync |
| `book.enc`, `pdf.enc` | The encrypted book and printable edition |
| `firebase-config.js` | Public Firebase web settings (not secret) |
| `share.jpg` | Preview image shown when the link is shared |
| `vendor/` | Firebase web libraries |

© Engr. (Dr.) Joseph Yusuf ONNI. All rights reserved.
