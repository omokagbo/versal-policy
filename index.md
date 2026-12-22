---
title: Versal Privacy Policy
---
<!--
  privacy-policy.md
  Versal

  Created by Emmanuel Omokagbo on 10/20/26
  Copyright © 2026 Emmanuel Omokagbo. All rights reserved.

  Final text. Published at https://omokagbo.github.io/versal-policy/ and bundled in the iPhone and Android apps.
-->

# Versal Privacy Policy

**Effective date:** December 22, 2026

**Developer:** Emmanuel Omokagbo

**Contact:** emmanuel.omokagbo@gmail.com

Versal is a Bible verse app for iPhone and Android. You pick how you feel, and it suggests verses. This policy explains what Versal stores, what it sends off your device, and what you can do about it.

## The short version

- Your verses, collections, mood check-ins, journal entries, sermon notes, prayer requests and settings are stored on your device. On iPhone they can sync through your own iCloud. On Android they can be backed up to your own Google account, and you can bring two of your own phones up to date with nearby sync. I cannot see any of it.
- Versal has no accounts, no ads and no advertising tracking.
- Versal uses Firebase (Google) and Microsoft Clarity for app diagnostics, session recordings and notifications. They are described in section 3.

## 1. What stays on your device, in your iCloud and in your Google backup

Versal stores the following:

- Favorite verses, collections and their order.
- Mood check-ins, including the mood, the intensity and any text you typed.
- Journal entries, including mood journals and sermon notes, with their formatting, tables and linked verses.
- Prayer requests, and the answers and notes you add to them.
- Reading sessions, check-in history and streak data.
- Reminder, appearance and reading settings.

This data is saved on your device. Depending on your phone:

- **iPhone.** If iCloud sync is on, it syncs through **your private iCloud database** using Apple's CloudKit. Apple's iCloud privacy terms govern that sync.
- **Android.** If "Back up my data to Google" is on in Settings (it is on by default), Android's Auto Backup copies Versal's data to **your Google account** when Android runs a backup. Google's privacy terms govern that copy. Turning the switch off stops Versal writing its backup file and deletes that file, so Google has nothing from Versal to copy.
- **Nearby sync (Android).** You can start a sync on two of your own phones with Versal open on both and the phones close together. Both phones show the same short code, and you confirm it on each one before any data moves. The data is encrypted while it moves between the phones. It does not go through a server, and Versal keeps no copy of it.

I do not have access to your iCloud or your Google account, and I do not run a server that receives your content.

Three things are handled differently:

- **Drafts.** While you write a journal entry or a prayer request, Versal keeps what you haven't saved as a draft, so it isn't lost if the app closes. Drafts stay on the device where you wrote them. They do not sync through iCloud. On Android, drafts are included in the Google backup described above. A draft is removed when you save or discard it.
- **Journal lock.** If you turn on the Journal lock, Versal does not store your PIN. It stores a protected (salted and hashed) form of it. On iPhone, that protected form is kept in your iCloud Keychain, so the lock also works on your other devices. On Android, it is protected by the Android Keystore on that phone. Android may restore the lock's settings to a new phone, but not the key that opens it, so on a new phone you reset the PIN with your device screen lock.
- **Reminders.** Reminders are scheduled locally on your device. Versal does not use a server to schedule them.

The bundled Bible text, including its search index, is read-only and stored on your device.

## 2. What you control

- **Export.** The data section of Settings creates a file with your journal, prayer requests, favorites and collections. You choose where the file goes.
- **Delete.** The data section of Settings removes Versal's data from your device and from your private iCloud (on iPhone). On Android, the copy in your Google backup is replaced the next time Android backs up, so until then a reinstall can still restore the old copy. Settings says so.
- **Backup switch (Android).** "Back up my data to Google" turns Google backup on or off, as described in section 1.
- **Notifications.** Reminders and remote messages (section 3) use the notification permission. You can turn reminders off in Settings, and you can allow or block notifications for Versal in your phone's settings.
- **Permissions (Android).** Nearby sync asks for the nearby-devices permissions when you start a sync: Bluetooth and nearby Wi-Fi devices on Android 12 and later, or location on Android 8 to 11. Android requires location on those versions to find a nearby phone. Versal does not read your location. It asks for these permissions only when you start a sync.
- **Sharing.** When you share a verse or a note, Versal passes it to your phone's share sheet. What happens next depends on the app you share to. Shared verses and notes end with a link to get Versal.
- **Notes sent as a link.** If you choose **Send to a Versal user**, the note (its title, passages and text, but never its mood) is placed inside the link itself, after the "#". Whoever opens the link sees the note on a Versal web page, which reads it in their browser. Browsers don't send that part of a link to the web server, so the note isn't sent to or stored by Versal. Anyone you send the link to, or who they pass it on to, can read the note.

## 3. Third-party services

Versal uses the following third-party services. Each one receives only the data described here.

### Firebase (Google)

Versal uses Firebase for four things:

- **Crashlytics.** When the app crashes, it sends a crash report. The report includes technical details such as the device model, the operating system version, the app version and the time of the crash, plus an installation identifier that Firebase generates.
- **Performance Monitoring.** It measures app performance, such as startup time and network timing, and sends those measurements to Firebase.
- **Remote Config.** It fetches a small set of configuration values from Firebase. Firebase needs an identifier to deliver them.
- **Cloud Messaging.** It gives your phone a device token, so that messages I send from the Firebase console can reach it. I send messages to all installs through one topic, named "all-users." Firebase holds the device token. Versal doesn't send it to any server, and Versal runs none. Messages appear only if you have allowed notifications.

Firebase Analytics is turned off, so Versal does not send usage events to Google for analytics.

Google's handling of this data is described in the [Firebase privacy information](https://firebase.google.com/support/privacy).

### Microsoft Clarity

Versal uses Microsoft Clarity to record how screens are used. A session recording captures taps, scrolling, navigation and screen layout, along with basic device and app information, so that I can see where the app gets confusing.

Journal entries (including sermon notes), prayer requests, check-in notes and the Journal lock's PIN pad are hidden from these recordings. Verse text is not personal and is not hidden.

Clarity keeps session recordings for 90 days.

Clarity's handling of this data is described in the [Microsoft Clarity privacy statement](https://privacy.microsoft.com/privacystatement).

### App stores

Versal is available from the App Store on iPhone, and from Google Play on Android. The store you download from handles the purchase or download, and sends Versal's update information according to its own terms. On Android, Google Play's in-app update service checks for a newer version of Versal. Versal is free, so there is no purchase data.

## 4. Sensitive content

Mood check-ins, journal entries and prayer requests can reveal how you are doing. If you write about self-harm or crisis, Versal may show a card with crisis resources. Versal is not a substitute for professional help. If you are in immediate danger, contact your local emergency number.

## 5. Children

Versal is not intended for anyone under 14. I do not knowingly collect personal information from anyone under 14. If you believe someone under 14 has used Versal, contact me at **emmanuel.omokagbo@gmail.com** and I will help.

## 6. Changes to this policy

If this policy changes, I will update the effective date at the top and publish the new version at the same address. Material changes will also be noted in the app's release notes.

## 7. Contact

For questions about this policy or your data, email **emmanuel.omokagbo@gmail.com**.
