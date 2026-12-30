# Multiple Users: Own Libraries, Optional Sharing

[← Back to README](../README.md)

Every Immich user has a private library. Nobody else sees your photos in Immich, including the admin, until you share them. Written for Immich v4.

> "Private" means inside Immich. Files are not encrypted, so anyone with access to the server's disk can open them.

## 1. Create the users (admin)

The first account created on the server is the admin. Others can't sign up on their own.

1. In the web app, go to **Administration → Users → Create user**
2. Enter a name, email and temporary password
3. Keep **Require user to change password on first login** on
4. Optional: set a **quota** in GiB. Empty means unlimited
5. Send them the URL, email and password, plus the [Android app guide](android-app.md)

Give each person their own account rather than sharing one login. Otherwise all photos end up in one library and can't easily be separated later.

### Readable folder names (optional)

Files are stored under a random user ID by default. For names like `alice`, turn on **Administration → Settings → Storage Template** and give each user a **Storage label**. Do it before uploading; for existing files, run the **Storage Template Migration** job afterwards.

## 2. Choose how to share

| You want to share | Use | Others can add photos? |
|---|---|---|
| Everything, e.g. with your spouse | [Partner sharing](#partner-sharing) | No, view and download only |
| A trip or event, with people on this server | [Shared album](#shared-album) | Yes, as **Editor** |
| Something with people who have no account | [Shared link](#shared-link) | Only if you allow it |

A good family setup: partner sharing between the two parents, and shared albums for everyone else.

### Partner sharing

Shares your **whole library**, including future photos and their locations.

1. Go to **Account Settings → Partner Sharing → Add partner** and pick the user
2. It is one-way. For both to see each other's photos, the other person does the same
3. To mix their photos into your own timeline, turn on **Show in timeline** for them. Otherwise, find them on the **Sharing** page

Not shared: archived, deleted and locked photos, your favorites, and your named people and faces. Archive a photo to keep it from your partner.

If you both have the same photo, it can appear twice, because duplicates are only detected per user.

To stop, remove the partner on the same page. Anything they already downloaded stays with them.

### Shared album

1. Create an album and add photos
2. Tap the **share** icon and pick the users
3. Choose a role: **Viewer** (look only) or **Editor** (can add photos too)

Photos stay in their owner's library and count toward the owner's quota. The album only points to them.

### Shared link

1. Select photos, or open an album, and tap **share** to create a link
2. Set an expiry date and a password
3. Leave **Allow public user to upload** off unless you want guests to add photos; uploads go to your account
4. Turn off **Show metadata** if you don't want to reveal details such as location

Anyone with the link can open it, and it only works outside your home if the server is reachable from the internet.

## 3. Import existing photos per user

An external library belongs to **one** user, which can't be changed later. Use one folder per person in the existing import mount:

    ${VOL_PATH}/immich/import/alice
    ${VOL_PATH}/immich/import/bob

For each person, the admin goes to **Administration → External Libraries → Create Library**, selects the owner, adds the folder (`/import/alice`), then clicks **Scan**. Don't add plain `/import`, or that user gets everyone's photos.

External libraries don't count toward the quota.

## 4. Manage users (admin)

All under **Administration → Users**, in the menu next to the user:

* **Forgotten password:** **Reset password** creates a random one, which they must change at next login
* **Quota:** edit the user
* **Delete:** the account is disabled at once, and all its photos are **permanently deleted after 7 days** by default. Have them download their photos first; shared albums lose those photos too

Deleting a user is not a way to stop sharing. Remove them from the album or partner list instead.

More: [User management](https://docs.immich.app/administration/user-management) · [Sharing](https://docs.immich.app/features/sharing) · [Partner sharing](https://docs.immich.app/features/partner-sharing)
