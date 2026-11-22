# Notifications and browser push

EveSynapse tells you when something happens to your characters: a
skill finishes, new mail, a new in-game calendar event, a new op
planned for one of your corporations, a reminder before an op you
signed up to starts (10 minutes to 2 hours ahead, your
choice), a new killmail, planetary extractors
stopping, an industry job finishing, and watch list alerts.

They show under the bell in the top bar with no setup at all.
Under **bell, then Settings** (`/notifications/settings`), each
kind can be switched off altogether, or for some of your
characters: the list beside a kind has a tick box per character
and can be searched by name. A character linked later starts
with everything on.

Browser push delivers the same notifications while no EveSynapse
tab is open, including to a phone with the site installed to its
home screen. It is off until the server has a key pair, and each
browser has to be switched on by hand. Nothing asks for
permission on its own: not opening the site, and not installing
it as an app.

## Timing

* Notifications are worked out after each background sync, so one
  arrives some minutes after the thing happened in game.
* How soon depends on whether anyone has the site open, from every
  minute for a character somebody is looking at, to every 2 hours
  for a week-idle account with no push subscription and no Discord
  linked. Things that come with the clock (a skill or a job
  finishing, an extractor running out) are checked at least every
  5 minutes for everyone, and new ops and op reminders every
  minute.
* The first sync of a character only records what is already
  there. Mail that was in the inbox before then is not announced,
  and neither is mail already read, or mail a character sends to
  itself.
* When more than three things happen at once, push sends a single
  message with a count instead of one each.
* A kind switched off in Settings is switched off for push too.

## Install it as an app

The site can be installed to a phone's home screen or a computer's
desktop, where it opens in its own window with its own icon.

* **Chrome and Edge**: an **Install app** link appears at the foot
  of the menu once the browser says the site can be installed. It
  is not there if the app is already installed.
* **Android**: install from Chrome. An app installed from Samsung
  Internet has been seen never to ask for notification permission,
  so push cannot be turned on in it.
* **iPhone and iPad**: Safari gives a page no way to offer this.
  Use **Share, then Add to Home Screen**; push only works from the
  installed app there.
* **Firefox**: installs on desktop with working notifications; on
  Android it is in the browser's menu. Its notifications are not
  properly paired with the app's icon and use the default Firefox
  icon.

## The Android app

The repository's `android/` is an Android app that opens the site
full screen: a Trusted Web Activity. It has no code of its own and
runs in the phone's browser, so sign-ins, push, and everything else
behave as they do there. It exists for people who would rather
install an app than use Add to Home Screen, and so the site can be
put on Google Play.

The pipeline's `android` job builds it. Run it by hand from the
project's pipelines page and download `evesynapse-android` from
the job's artifacts:

* With no signing key set up it makes a debug build, signed with
  a throwaway key. That installs and works, but shows the
  browser's address bar, because the site cannot vouch for a key
  that changes.
* With a signing key it makes a release `.apk` (to install
  directly) and `.aab` (for Google Play).

To set up the signing key, once, in Git Bash or any shell with
OpenSSL (pick your own password; it is typed twice below). The
base64 line's output goes into the project's CI secrets as
`ANDROID_KEYSTORE_B64`, and the password as
`ANDROID_KEYSTORE_PASSWORD`:

```bash
MSYS_NO_PATHCONV=1 openssl req -x509 -newkey rsa:2048 -sha256 -days 10000 -nodes -subj "/CN=EveSynapse" -keyout android-key.pem -out android-cert.pem
openssl pkcs12 -export -name evesynapse -inkey android-key.pem -in android-cert.pem -out android.p12
base64 -w0 android.p12
openssl x509 -in android-cert.pem -noout -fingerprint -sha256
```

Keep `android.p12` and its password somewhere safe and out of
the repository: an app can only be updated by a build signed
with the same key. The last command prints the fingerprint. Put
it, and the package name, in the site's `.env` and restart:

```
ANDROID_APP_PACKAGE=app.evesynapse.twa
ANDROID_APP_FINGERPRINTS=AB:CD:…
```

`https://<your site>/.well-known/assetlinks.json` then names the
app, and the app opens without the address bar. If Google Play
signs the app for you (Play App Signing), add the fingerprint
Play Console shows under "App integrity" as well, separated by
a comma.

A site other than evesynapse.app builds its own app: run the
workflow with its host and its own package name.

## Turn push on for the server (once, operator)

1. Make a key pair on the server:

   ```sh
   evesynapse -push-keys
   ```

   It prints three lines starting `VAPID_PUBLIC_KEY=`,
   `VAPID_PRIVATE_KEY=`, and `VAPID_SUBJECT=`. Nothing is saved
   anywhere; the lines are only printed.

2. Paste those three lines into the server's `.env`, and change
   `VAPID_SUBJECT` to an address you can be reached at, such as
   `mailto:you@example.org`.

3. Restart: `sudo systemctl restart evesynapse`.

Keep the private key secret, and do not replace the pair later:
every browser that switched push on would have to do it again. The
site has to be served over https (see
[Installation](Installation)).

## Turn push on in a browser (each browser, each device)

1. Sign in, click the bell, then **Settings**.
2. Under **Browser notifications**, click **Turn on in this
   browser**, and choose **Allow** when the browser asks.
3. Click **Send a test**. A notification reading "Browser
   notifications are working." should appear within a few seconds.

On iPhone or iPad, first add EveSynapse to the Home Screen and do
these steps in the app that opens from there; Safari does not
offer push to an ordinary tab.

## If it does not work

| What you see | What it means |
|--------------|---------------|
| "Browser notifications are not set up on this server." | The server did not find a usable key pair. Check the three lines are in the `.env` the service reads and that it was restarted. A pair that is set but wrong is reported in the log as `browser push is off` |
| "This browser cannot receive push notifications." | The browser has no push support. On iOS, open the installed app, not a Safari tab |
| "…the address is not a known browser push service (it is at …)" | The browser subscribed with a push service this server does not send to. The server only sends to the services browsers are known to use (Google's, Mozilla's, Microsoft's and Apple's), so that nobody can make it send requests to an address of their choosing. The message names the host: report it, with the browser, so it can be added |
| "Notifications from this site are blocked in this browser." | Permission was refused earlier. Allow notifications for the site in the browser's site settings, then reload the page |
| "The test could not be sent: no browser took the test message" | The push service refused the message. The reason is in the server log (`journalctl -u evesynapse`), on a line starting `push:` |
| The test says sent, but nothing appears | The operating system is hiding it: check its notification settings for the browser, and Do Not Disturb / Focus |
