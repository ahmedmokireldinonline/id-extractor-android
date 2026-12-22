# ID Extractor (Android)

Android app that collects Facebook IDs from a post: the people who commented on it, the people who reacted to it, and the members of a group.

- **Package:** `com.ahmedelsayed.fxids`
- **Version:** 1.4.1 (versionCode 7)
- **Released:** 22 December 2026
- **Requires:** Android 5.0 (API 21) or newer

## What it does

- Works alongside the Facebook app on the phone (Facebook Lite and Instagram are also recognised).
- Reads the commenters, reactors or group members shown on a post or group page, and collects their names, profile links and numeric IDs.
- Shows the collected rows in the app, with the comment text and phone number where the page shows one.
- Exports the results from the app.

## Install

1. Open the [Releases](../../releases) page and download `ID-Extractor-1.4.1.apk`.
2. Open the downloaded file on the phone and allow installs from this app when Android asks, then tap **Install**.
3. Open ID Extractor and turn on its accessibility service when it asks. That opens Android's accessibility settings: find **ID Extractor** in the list and switch it on.
4. Open Facebook, go to the post or group, and start a collection from the app.

## Updating from 1.4.0

The signing key changed in 1.4.1, so Android will refuse to install it over a 1.4.0 build. **Uninstall the old 1.4.0 app first**, then install 1.4.1. Your data in the app is cleared by the uninstall.

## Notes

- No account and no activation serial are needed. The app runs as installed.
- APK download only. The source code is not published.
- Developed by Ahmed El Sayed

## More apps

Everything I build is on my GitHub profile: [github.com/ahmedmokireldinonline](https://github.com/ahmedmokireldinonline)

- [Safqa](https://github.com/ahmedmokireldinonline/safqa) - CRM for real-estate brokers: properties, clients, offers and deals.
- [Call Book](https://github.com/ahmedmokireldinonline/call-book) - Contacts app that reads the Truecaller name for a number and keeps your notes, tasks and reminders.
- [Hisabaty](https://github.com/ahmedmokireldinonline/hisabaty) - Turns bank and InstaPay SMS into financial reports, plus ride earnings from the driver apps.
- [MADAR](https://github.com/ahmedmokireldinonline/madar) - A one-thumb arcade game for Android.
