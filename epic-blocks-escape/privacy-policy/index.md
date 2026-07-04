# Privacy Policy — Epic Block Escape

**App:** Epic Block Escape
**Developer / Publisher:** Warren Row
**Contact:** feedback@warrenrow.com
**Privacy policy URL (to be hosted before Play Console submission):** https://warrenrow.com/privacy/epic-block-escape
**Last updated:** [DATE — replace before hosting]

> **Draft notice:** This document is a draft prepared for Play Store submission review.
> It accurately reflects the app's behaviour as inspected at Phase 6 of development.
> It is not legal advice. Review with a qualified adviser before publishing if needed.

---

## Plain-English Summary

Epic Block Escape is an offline sliding block puzzle game. It does not connect to the internet. It does not collect personal information. It does not have accounts, advertising, analytics, or in-app purchases.

The only data the app stores is your own puzzle progress, saved game state, achievements, daily challenge results, and theme preference — all stored locally on your device.

---

## 1. Data Stored Locally on Your Device

The following information is stored in the app's local Room database and SharedPreferences on your device only. It is never transmitted to Warren Row or any third party by the app.

| Data | Purpose | Storage |
|---|---|---|
| Puzzle progress (solved, best moves, best stars, perfect solve) | Track your progress through puzzles | Room database |
| Saved game state (current board, move history) | Allow save and resume | Room database |
| Achievement progress and unlock timestamps | Local achievement tracking | Room database |
| Daily Challenge results (date, moves, stars, perfect flag) | Record daily completion | Room database |
| Daily streak (current and best) | Track consecutive daily completions | Room database |
| Theme preference (Light / Dark / System default) | Remember your display preference | SharedPreferences |

This data exists only on your device. Warren Row does not have access to it.

---

## 2. Data We Do Not Collect

Warren Row does not collect, receive, or process any of the following:

- Personal information (name, email address, date of birth)
- Account credentials — the app has no accounts or login
- Analytics or usage telemetry — there is no analytics SDK in the app
- Advertising identifiers — there are no ads
- Location data — no location permission is requested
- Contacts — no contacts permission is requested
- Photos, files, or media — no storage permission is requested
- Microphone or camera input — no microphone or camera permission is requested
- Device identifiers transmitted to a server — the app has no internet permission
- Crash reports — there is no crash reporting SDK
- Any data from children — see Section 7

The app requests no permissions from the Android operating system beyond those implicit in its package declaration.

---

## 3. Internet and Network Access

Epic Block Escape declares **no internet permission** in its Android manifest. The app cannot make outbound network requests. All game functionality works entirely offline.

---

## 4. User-Triggered Sharing

When you tap the **Share** button inside the game (on the completion dialog or Daily Challenge screen), the app passes a plain-text result string to Android's system share sheet. You choose which app receives that text. Warren Row does not receive or process the shared text.

The shared text contains:
- The app name ("Epic Block Escape")
- Your result for the puzzle or daily challenge (date, moves, stars, perfect flag, streak)

This action is entirely user-initiated. The app never shares text automatically.

---

## 5. User-Triggered Feedback Email

When you tap **Send Feedback** on the About & Support screen, the app opens your device's mail client with a pre-filled draft. The draft contains:

**Pre-filled subject:** "Epic Block Escape Feedback"

**Pre-filled body (template):**
```
Hi Epic Block Escape team,

Feedback, idea or issue:

[blank lines for you to type your feedback]

---
App Version: [your app version, e.g. 1.0.0]
Android Version: [your Android OS version and API level]
Device: [device manufacturer and model]
```

The body is pre-filled to help with support. **No email is sent until you choose to send it from your mail app.** Warren Row only receives information you choose to include and send. The app version, Android version, and device model are included in the template to assist with troubleshooting; you may delete them before sending.

---

## 6. User-Triggered Rating / Play Store Link

When you tap **Rate Epic Block Escape** on the About & Support screen, the app opens the Google Play Store listing (or a browser fallback). No data is passed from Epic Block Escape to the Play Store beyond the app's package identifier, which is the standard mechanism for opening a Play Store listing.

---

## 7. Children and Target Audience

Epic Block Escape is a general-audience puzzle game. It is not specifically directed at children under 13. It contains no advertising, no in-app purchases, no social features, and no user-generated content.

If you are a parent or guardian and have questions about the app's data practices, contact feedback@warrenrow.com.

---

## 8. Android System Backup

The app sets `allowBackup="true"` in its Android manifest. This means Android may include the app's local database (puzzle progress, achievements, daily results) in the device's standard Google account backup, if you have device backup enabled in your Android settings. This backup is managed entirely by Android and Google — Warren Row does not initiate, access, or control it.

If you do not want the app's data included in Android backups, you can disable device backup in your Android settings or clear the app's data in your device's app settings.

---

## 9. Data Retention

All data stored by Epic Block Escape is kept on your device for as long as the app is installed. You can delete all app data at any time by:
- Uninstalling the app
- Clearing app data via Android Settings → Apps → Epic Block Escape → Storage → Clear Data

Warren Row does not store any data on its own servers, so there is no server-side data to delete.

---

## 10. Security

Epic Block Escape stores all data locally on your device using Android's standard application storage. The app does not transmit any data over a network. Security of the local data is subject to your device's standard Android OS protections (lock screen, app sandboxing).

We do not claim any specific encryption of local data beyond what Android provides by default.

---

## 11. Changes to This Policy

If Warren Row releases a version of Epic Block Escape that changes how data is handled, this policy will be updated and re-hosted before the updated app version is submitted to the Play Store. The "Last updated" date at the top of this document will reflect the revision date.

---

## 12. Contact

For questions about this privacy policy or the app's data practices:

**Email:** feedback@warrenrow.com
**Subject line:** Privacy — Epic Block Escape

---

*This privacy policy applies to Epic Block Escape on Android, published by Warren Row.*
*It must be hosted at a public URL before submitting to the Play Store. Placeholder URL: https://warrenrow.com/privacy/epic-block-escape*
