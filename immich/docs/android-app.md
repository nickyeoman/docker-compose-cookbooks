# Using the Immich Android App

[← Back to README](../README.md)

Written for Immich v4. The app must be v3 or newer to connect to a v4 server.

## 1. Install

Pick one source:

* [Google Play](https://play.google.com/store/apps/details?id=app.alextran.immich)
* [FUTO F-Droid repository](https://get.immich.app/fdroid)
* [APK from GitHub releases](https://github.com/immich-app/immich/releases)

## 2. Log in

You need an account first; the admin creates it (see [Multiple users](multiple-users.md)).

1. Open the app and enter the **Server Endpoint URL**: `https://<your-domain>`
2. Log in with your email and password
3. Allow access to **all** photos and videos when Android asks. With limited access, the app can only back up the items you picked
4. Allow notifications; they make background backup more reliable

On the home network without a domain, use `http://<server-ip>:8000` (or your `IMMICH_PORT`).

## 3. Turn on backup

1. Tap the **cloud icon** at the top right
2. Under **Backup Albums**, choose what to back up. Tap an album to include it, double tap to exclude it. `Camera` is a good start
3. Tap **Enable Backup**

The first backup can take hours. Keep the phone charging, on Wi-Fi, with the app open. Files already on your account are skipped, so nothing is uploaded twice.

### Backup options

| Option | What it does |
|---|---|
| Use cellular data to backup photos / videos | Off by default, so uploads wait for Wi-Fi |
| Charging | Background backup only runs while charging |
| Delay new assets backup | How long to wait after a photo is taken |
| Sync albums | Creates matching albums on the server. One-way: deleting or moving photos on the phone doesn't change the server album |

> If **Sync albums** matches a server album that is already shared, new photos added to it are shared too.

### Make background backup reliable

Many phones stop background apps to save battery. In Android settings, set Immich's battery usage to **Unrestricted** (the name varies by brand). See [dontkillmyapp.com](https://dontkillmyapp.com/) for your model. Opening the app also resumes the backup.

### Upload only a few photos

Leave backup off, select photos in the timeline or under **Library → On this device**, then tap **Upload**.

To see what is uploaded, turn on **Settings → Photo Grid → Show storage indicator on asset tiles**. A cloud with a check mark is on the server; a crossed-out cloud is only on the phone.

## 4. Free up space on the phone

**Free Up Space** removes local copies of photos that are already on the server.

1. Make sure the server itself is backed up. Afterwards it may hold your only copy
2. Open **Free Up Space** and set the cutoff date, plus any albums or favorites to keep
3. Review the list, then confirm
4. Empty the trash in your gallery app to actually reclaim the space

> **WhatsApp:** removed media appears blurry or missing in your chats. Keep the WhatsApp albums under **Keep albums** (the default), and check the review list.

## 5. Different URLs at home and away

Optional. If your domain doesn't work from inside your network, go to **Settings → Networking → Automatic URL switching**. Enter your home Wi-Fi name with the local URL, and list `https://<your-domain>` under **External network**. The app needs permanent, precise location permission to read the Wi-Fi name.

## Read-only mode

Handy when handing the phone to a child: long-press your profile icon to allow viewing only. Do the same to turn it off.

## Troubleshooting

| Problem | Try |
|---|---|
| Can't connect to the server | Open the same URL in the phone's browser. If that fails, it's the proxy, DNS or network, not the app |
| Large videos fail to upload | Check the Nginx Proxy Manager Advanced settings in the [README](../README.md#getting-started). A Cloudflare proxy also limits upload size |
| Backup only runs when the app is open | Remove battery restrictions (see above) |
| Upload stops with a quota error | Ask the admin to raise your storage quota |

More: [Mobile app](https://docs.immich.app/features/mobile-app) · [Mobile backup](https://docs.immich.app/features/mobile-backup)
