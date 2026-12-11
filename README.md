# Phishing Email Analysis

## Objective
Identify phishing characteristics in a suspicious email sample.

**Note:** The email and header used here are simulated samples created for practice.

## Tools Used
- Text editor (Notepad)
- Google Admin Toolbox Messageheader

## Files
- [Email sample](phishing_sample.txt)

## Phishing Indicators Found

| # | Indicator | Evidence |
|---|-----------|----------|
| 1 | Spoofed sender address | "amaz0n" uses the number 0 instead of the letter "o" |
| 2 | Reply-To mismatch | Replies go to a different free email address |
| 3 | Urgent and threatening language | "URGENT", "blocked", "within 24 hours" |
| 4 | Mismatched URL | Shows amazon.example but opens 203.0.113.10 |
| 5 | Spelling and grammar errors | "account have", "Verify you password" |
| 6 | Generic greeting | "Dear Customer" instead of the user's name |
| 7 | Failed authentication | SPF fail, DKIM none, DMARC fail |
| 8 | Return-Path mismatch | mailer-notify.example differs from the From domain |

No attachment was found in this email.

## Header Analysis Screenshot
![Header analysis result](header_analysis.png)

## Conclusion
This is a phishing email. It uses a fake sender address, a misleading link, urgent language and fails email authentication. Users should not click the link or reply. They should report and delete the email.
