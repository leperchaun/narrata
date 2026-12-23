# Privacy Policy — Narrata

**Effective 8 August 2026** (supersedes the version effective 28 July 2026)

Narrata is an audiobook player for Audiobookshelf servers that you host yourself.

**The developer of Narrata collects nothing from this app automatically.** There is no account to
create, no analytics, no advertising, no tracking, and no third-party SDKs of any kind in the
app. Narrata has no backend service. It communicates only with the Audiobookshelf server whose
address you enter.

The one way anything reaches the developer is if you deliberately send it: the Diagnostics screen
can email a crash report, and it only sends what you choose, when you tap send. That path is
described under [Crash reports and diagnostics](#crash-reports-and-diagnostics) below.

## Where your data goes

Everything Narrata sends leaves your device for one destination: **your own server**. That
includes your sign-in credentials, your listening progress, bookmarks, and playback sessions.
The developer operates no server, cannot see that traffic, and has no access to your library or
your listening history.

If the server you connect to is run by someone else, their privacy practices apply to the data
you send it. Narrata is not involved in that relationship.

## What is stored on your device

**Sign-in credentials** — your server address, access token, refresh token, and username are
stored in the iOS Keychain, protected so they are readable only after you first unlock the
device following a restart, and marked so they never sync to iCloud Keychain. Signing out
deletes them.

**Downloaded audiobooks** — stored in the app's private container and excluded from iCloud and
iTunes backups. Deleting a download, or deleting the app, removes them.

**Playback and download preferences** — playback speed, skip-back and skip-forward intervals,
what the progress bar measures, library view mode, series grouping, and whether downloads are
allowed to use cellular data. Stored locally.

**Cover artwork** — covers fetched from your server are kept in the app's cache directory so the
app does not re-download them every time it opens. iOS may clear this cache on its own when the
device is short of space, and deleting the app removes it.

**A random installation identifier** — a randomly generated UUID created the first time you run
the app. It is not derived from your device, your hardware, or anything about you, and it is not
shared with the developer or any third party. It is sent only to your own server so that server
can distinguish playback sessions. Deleting the app deletes it; reinstalling generates a new,
unrelated one.

**Continue Listening widget data** — the title, author, cover image, and progress of your current
book are written to a shared container so the Home Screen widget can display them. This stays on
your device.

## Permissions

**Siri** — Narrata asks for permission to work with Siri so you can start a book by voice,
including from CarPlay while driving. When you ask Siri to play something, Siri passes Narrata
the title you said; Narrata matches it against your own library and starts playback. Nothing
about your library or your listening is sent to the developer, and declining costs you only the
voice shortcuts.

Narrata does not request access to your location, contacts, photos, microphone, camera, health
data, or calendar, and it contains no code that reads any of them. Voice recognition is Siri's,
not Narrata's — the app never records audio and holds no microphone permission.

## Device information the app reads

**Available storage** — before downloading a book, Narrata checks how much free space the device
has, so it can tell you the book will not fit instead of failing halfway through the download.
The figure is used for that decision and nothing else. It is never sent anywhere.

## Children

Narrata is not directed at children and does not knowingly collect information from anyone. The
app collects nothing automatically, so there is nothing gathered from a child user.

## Your rights

Data protection laws such as the GDPR and CCPA give you rights to access, correct, export, or
delete personal data a company holds about you. The developer of Narrata holds no data about you
unless you have emailed a diagnostic report — in which case the only data held is that email and
its attachments. Write to the address below and it will be deleted. Data on your own
Audiobookshelf server remains entirely under your control, and you can delete it there at any
time.

## Crash reports and diagnostics

**Collected on your device, automatically.** Narrata uses MetricKit, Apple's own diagnostics
framework, to record crash, hang, and performance reports about itself — things like how long the
app was playing audio, how much memory it used, and where it crashed. These are written to the
app's private storage. **They stay on your device.** Nothing is uploaded, and there is no
analytics service behind the app to upload them to. You can read them yourself in
**Settings › Diagnostics**, and deleting the app deletes them.

**Sent only if you choose to send them.** That same screen offers to email a report to the
developer, and the app will prompt you to do so after a crash. Nothing is sent unless you tap
send. If you do, the message contains the diagnostic reports you selected, your device model
(for example "iPhone"), your iOS version, the app version, and whatever you type in the message.
The reports themselves contain no library contents, no server address, no credentials, and no
listening history. Mail is sent by iOS from your own email account, so the developer sees your
email address, and the reports are used only to fix bugs.

**Apple's own reports.** Separately, if you have enabled sharing analytics with app developers in
**Settings › Privacy & Security › Analytics & Improvements**, Apple may send the developer
aggregated crash and performance reports. These come from Apple, not from the app, contain no
personal information, and are used only to fix bugs. You can turn this off in iOS Settings at any
time.

## Changes

If this policy changes, the revised version will be posted here with an updated effective date.

## Contact

Questions about this policy: **support@leonfamily.net**
