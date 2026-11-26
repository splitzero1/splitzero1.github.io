---
title: SplitZero Privacy Policy
---

# SplitZero Privacy Policy

**Effective date:** 26 November 2026 · **Version:** 1.1

## 1. Who I am, and what SplitZero is

SplitZero is a **personal side project**. It is built and run by one independent developer (me), not a company, and it was built with the help of AI coding tools. It is free, has no business model, and is offered to friends and testers as-is.

Because it is a hobby project:

- **There may not be updates.** I may fix bugs, add features, or do nothing for long periods. Nobody is on call.
- **The service may stop.** If I ever shut it down, I will try to give notice in the app or by email, so you can download your data first (§9). Keep your own copy of anything important.
- **It is not a bank or payment service.** SplitZero never holds or moves money (§2).

Even so, I take your data seriously. This policy says exactly what the app does with it, and nothing here is softened because the project is small.

## 2. The short version

- **I never hold or move your money.** Payments happen in your own UPI app (Google Pay, PhonePe, Paytm, BHIM and others), directly between bank accounts. SplitZero never sees your bank account, card, UPI PIN or balance.
- **The app collects only what it needs:** your email, a display name, an optional UPI ID, and the expenses and payments you record with friends.
- **I don't sell, rent or share your data for money or ads.** There are no ads, and no advertising or analytics trackers.
- **I don't manually look at or edit the database.** Everything you can do with your data (view, change, download, delete) is done by you, in the app. No change to your data is made by hand from my side (§5).
- **Several features run only on your phone:** bill scanning, bank-SMS detection, the spending forecast, your monthly cap and the error log. Their data never leaves the phone unless you choose to send it.
- **Sensitive values are encrypted** (your email and UPI ID), and your password is stored only as a one-way hash.

## 3. What the app collects

### 3.1 What you give it

| Data | Why | Notes |
|---|---|---|
| Email address | Signing in, verification codes, password reset, account-deletion and data-export emails | Stored encrypted (AES-256-GCM). A keyed hash is used to find your account without storing the email in readable form. |
| Display name | Shown to people in your rooms | Up to 60 characters; you choose it and can change it. |
| Password | Signing in | Stored only as a salted one-way hash (BCrypt). Nobody, including me, can see or recover it. |
| UPI ID (optional) | So friends can pay you from their UPI app | Stored encrypted and sealed with a keyed hash; if anyone tampered with it, payments to it are blocked. Shown to room members only inside a verified payment link or QR. |
| Pictures (optional) | Your avatar or a room's picture | A built-in avatar, or a photo you upload (up to 1 MB). |
| Rooms, expenses, splits, notes, categories, comments | The point of the app: tracking shared costs | Visible to members of that room who joined before the item was created. |
| Bill photos (optional) | Attached to an expense by you | Up to 6 per expense, 5 MB each; visible to the room's members. |
| Payment records and reports | Recording who paid whom | Amounts, people, dates, and what your UPI app reported back (status, transaction reference, app name). |
| Bug reports | Fixing problems | Only what you choose to send by email (§3.4). |

### 3.2 What the app records automatically

| Data | Why | Notes |
|---|---|---|
| Signed-in devices | Keeping you signed in; letting you see and remove devices | Device name, platform, a hashed random device identifier, sign-in time and expiry. Session tokens are stored only as hashes. |
| IP address and app identifier ("user agent") | Security: spotting suspicious sign-ins, rate limiting, your security log | Recorded with sign-ins and security events (password or UPI ID changes, device removal). |
| Security and activity log | Showing you your account's security history and each room's activity | An append-only log; never contains passwords, codes, emails or UPI IDs in readable form. |
| Push notification token | Sending notifications you allowed | Deleted when you sign out or delete your account. |
| One-time codes | Confirming your email and sensitive actions | Only a keyed hash is stored; codes expire after 10 minutes and are deleted after use. |
| Duplicate-prevention records | Making sure a payment or expense is not saved twice when the network retries | For those requests, the request and response are kept for 24 hours, then deleted automatically. |
| Rate-limit counters | Protecting the service from abuse | Short-lived counters per IP address or account. |
| Crash reports (only if I switch it on) | Fixing crashes | Error type, app version, device model and OS version, sent to a crash-reporting service with personal data excluded. |

### 3.3 From Google or Apple, if you use them to sign in

- **What the app receives:** a verified token confirming who you are, your email address (and whether the provider verified it), and your name if you allow it.
- **What it keeps:** only a keyed hash of the provider's account identifier. The token itself is never stored.

### 3.4 Only on your phone (never collected)

| Feature | What happens |
|---|---|
| Bill scanning | The text is read from the photo **on your phone**. The photo is uploaded only if you attach it to an expense. |
| Bank-SMS detection (Android, off by default) | If you turn it on and allow SMS access, the app reads bank and UPI **debit** messages **on your phone** to suggest expenses. **SMS content is never uploaded**; only an expense you choose to save is sent. You can turn it off any time. |
| Spending forecast and monthly cap | Calculated on your phone; the cap is stored only on your phone. |
| Biometric lock | Handled by your phone's operating system. The app never receives fingerprints or face data, only whether unlocking succeeded. |
| Offline cache | Rooms and expenses you opened are cached so the app works offline. Emails, UPI IDs and tokens are not cached. The cache is deleted when you sign out. |
| Error log | The last 25 app errors (personal data masked) stay on your phone. They are sent to me only if you tap **Report a bug** and send the email yourself; you see everything first. |
| Preferences | Theme, biometric-lock settings and similar stay on your phone. |

### 3.5 Phone permissions

| Permission | For | Needed? |
|---|---|---|
| Internet | Using the app | Yes |
| Camera | Scanning bills, taking photos | Only when you use it |
| Photos | Choosing a picture or bill photo | Only when you use it |
| Notifications | Room and payment updates | Optional |
| SMS (Android) | Bank-SMS detection | Only if you turn it on |
| Biometrics / Face ID | Biometric lock | Only if you turn it on |

The app does **not** access your contacts, location, call logs, phone number or advertising ID.

## 4. Why the data is used

The data is used only to:

1. **Run the app:** your account, rooms, expenses, balances, settle-up plans, payment links and records.
2. **Send you what you asked for:** codes, password resets, notifications you enabled, and replies to your messages.
3. **Keep accounts and money safe:** detecting tampering with payment details, preventing abuse, rate limiting and the security log.
4. **Fix bugs:** crash reports and the bug reports you send.

It is never used for advertising, profiling or selling. No automated decisions are made about you; the spending forecast is a calculation shown only to you, on your phone.

Your data is processed on the basis of your **consent** (when you create an account and when you turn on optional features), and where the law allows, to keep the service secure and to comply with the law.

## 5. My commitment: no manual access to your data

- **Everything is done through the app.** You view, change, download and delete your data yourself, in the app. There is no back-office tool, and I don't edit, add or delete anyone's data by hand in the database.
- **I don't browse your data.** The database is used only by the app itself. The only exceptions:
  - automatic, data-preserving maintenance by the hosting providers, such as backups and upgrades
  - a legal obligation that leaves no other option, which I would tell you about where the law allows
- **Changes to how the app stores data** (new features or fixes) are made as reviewed code changes that the app applies, never as hand edits to individual people's records.
- **Sensitive fields stay encrypted** with keys that are not stored in the database, so even the hosting providers cannot read your email or UPI ID in plain form.

## 6. Who can see your data

- **People in your rooms** see:
  - your display name and picture
  - the expenses, comments, photos and payments in shared rooms (from when they joined)
  - balances between you
  - your UPI ID, only inside a verified payment link when they pay you
- **Nobody outside a room** can see it.
- **Service providers** run the app's infrastructure, under their own security and privacy terms:

| Provider | What for | Data | Where |
|---|---|---|---|
| Render Services, Inc. | Running the app's server | All service data while it is processed | Singapore |
| Supabase, Inc. | Database | Stored service data (sensitive fields encrypted by the app) | Singapore |
| Brevo (Sendinblue SAS) | Sending emails | Your email address and the email content | European Union |
| Expo, Google Firebase Cloud Messaging, Apple Push Notification service | Notifications | Push token, notification text | United States / global |
| Functional Software, Inc. (Sentry), only if enabled | Crash reports | Error details, app version, device model; no personal data | United States |
| Google, Apple | Sign-in, only if you use it | As in §3.3 | Global |

- **Exchange rates** come from a public rate service; no personal data is sent.
- **Your UPI app and bank** handle the payment under their own terms when you tap Pay. The app hands them only the payee's UPI ID, name, the amount and a note.
- **Authorities:** data is disclosed only if the law requires it, and only what is required.

## 7. Data outside India

The providers above process data in Singapore, the European Union and the United States. If the Government of India restricts transfers to any country under the Digital Personal Data Protection Act, 2023, I will follow that.

## 8. How long data is kept

| Data | Kept |
|---|---|
| Account, rooms, expenses, payments | Until you delete your account (see below) |
| Signed-in devices | Until you sign out or remove the device, at most 90 days; then deleted automatically about 7 days later |
| One-time codes | 10 minutes; deleted after use or soon after expiry |
| Duplicate-prevention records | 24 hours |
| Push tokens | Until sign-out, account deletion, or the provider says the token is no longer valid |
| Security and activity log | While the account exists, for security; after deletion, it stays linked only to the anonymised record |
| Bug-report emails | In my inbox only as long as needed to fix the problem |

**When you delete your account** (in the app):
1. You are signed out everywhere.
2. Your password, sign-in identities, UPI ID, pictures, push tokens and codes are deleted.
3. Your email is replaced with a meaningless placeholder and your name with "Deleted user".
4. Expenses and payments shared with others stay in those rooms as "Deleted user", because your friends' balances depend on them.

You can delete your account once you are settled up in every room, so nobody else's balances change.

**If the service shuts down,** I intend to delete the database and its backups at the hosting providers once a notice period has passed. Download your data before then.

## 9. Your rights, all self-service

Under the Digital Personal Data Protection Act, 2023 you can:

1. **Access your data:** **Account → Privacy & data → Download my data** emails you a complete copy (JSON).
2. **Correct it:** change your display name, picture and UPI ID in **Account**.
3. **Erase it:** **Account → Privacy & data → Delete my account** (§8).
4. **Withdraw consent:**
   - Turn off notifications, bank-SMS detection or the biometric lock at any time.
   - Withdrawing consent for the whole service means deleting your account.
5. **Raise a concern:** email me (§12). If you are not satisfied, you may complain to the Data Protection Board of India.
6. **Nominate someone:** you can nominate a person to exercise these rights if you die or become unable to; email me to set this up.

Email changes are the only thing the app cannot do yet; email me for that. If you live elsewhere (for example the EU/UK under the GDPR), you have equivalent rights, including portability and objection, and you can contact your local data-protection authority.

## 10. Security

- **Encryption:** HTTPS for every connection. AES-256-GCM encryption for emails and UPI IDs. Keyed-hash lookups.
- **Payment details:** an HMAC seal on every UPI ID, checked before any payment link is created.
- **Passwords and sessions:**
  - BCrypt password hashing, with temporary lockout after repeated wrong passwords
  - short-lived sessions with rotating, hashed refresh tokens; token theft is detected and revoked
- **Account checks:** email verification, re-confirmation for payout changes, account deletion and data export, and an optional biometric lock.
- **Integrity and abuse prevention:** an append-only ledger and security log, plus rate limits.

No system is perfectly secure, and this is a one-person project. If a breach affecting your personal data happens, I will tell affected users and the Data Protection Board of India as the law requires, and do what I can to limit the harm.

## 11. Children

SplitZero is **not for anyone under 18**. If you believe a child has an account, email me and it will be deleted.

## 12. Contact

- **Privacy questions, concerns and grievances:** splitzero.dev@gmail.com (put "Privacy" or "Grievance" in the subject). I'm one person and this is a side project, so replies may take a few days, but every request covered by law will be answered within the time the law allows.
- **Bugs:** **Account → Help & support → Report a bug** in the app.

## 13. Changes to this policy

If this policy changes, the new version will be in the app (**Account → Help & support → Privacy policy**) with a new effective date. For important changes, I will tell you in the app or by email before they apply, and ask for consent again if the law requires it.
