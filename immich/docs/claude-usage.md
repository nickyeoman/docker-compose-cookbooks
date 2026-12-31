# Using Claude with Immich

[← Back to README](../README.md)

[Claude Code](https://code.claude.com/docs) can work with your library through the Immich API: give it a URL and an API key, then ask for what you want in plain language. No plugin or MCP server is needed. Written for Immich v4.

> **Privacy:** any photo Claude looks at is sent to Anthropic, along with the metadata it reads. Leave out anything you don't want to leave your server.

## 1. Create an API key

An API key only reaches what its user can reach. For testing, [create a separate user](multiple-users.md) without admin rights. To work on your own library, create the key on your own account.

1. Log in as that user and go to **Account Settings → API Keys → New API Key**
2. Select only the permissions you need:

| To let Claude | Permissions |
|---|---|
| Check the connection | `user.read` |
| Search and look at photos | `asset.read`, `asset.view` |
| Upload | `asset.upload` |
| Edit descriptions, dates and favorites | `asset.update` |
| Tag | `tag.read`, `tag.create`, `tag.asset` |
| Build albums | `album.read`, `album.create`, `albumAsset.create` |
| Review duplicates | `duplicate.read` |

Leave out `asset.delete` and Claude can't delete photos, whatever you ask it.

## 2. Save the key

Make a working folder and put the key in a file, so it never has to be pasted into the chat:

    mkdir -p ~/immich-claude && cd ~/immich-claude
    (umask 077; read -rsp 'API key: ' k; printf '%s' "$k" > .api-key-immich)

If the folder is a git repo, add `.api-key-immich` to `.gitignore`. Use `https://` unless you're on your home network, because plain `http://` sends the key unencrypted.

## 3. Connect

Run `claude` in that folder and ask:

> Connect to my Immich at `https://<your-domain>`. The API key is in `.api-key-immich`. Check that it works, using read-only requests.

To avoid repeating this every session, save the details in a `CLAUDE.md` file in the same folder:

    # Immich
    - URL: https://<your-domain> (the API is under /api)
    - API key: in .api-key-immich, sent as the x-api-key header. Never print it
    - View photos with /api/assets/{id}/thumbnail?size=preview, not the original
    - Show me the plan before changing more than 10 photos
    - Never delete anything. Put candidates in an album for me to review

These are instructions, not a lock. The key's permissions are what enforce the limits.

### Test it by hand

    URL=https://<your-domain>/api
    KEY=$(cat .api-key-immich)
    curl "$URL/server/ping"                          # {"res":"pong"}
    curl -H "x-api-key: $KEY" "$URL/users/me"        # the key's user

## Example workflows

Start with about 10 photos, check the result in Immich, then do the rest.

### Describe and tag photos

> Look at the 10 newest photos. Write a one-sentence description for each and add 2–5 tags. Reuse existing tags where they fit. Skip photos that already have a description.

Claude finds the photos, views the previews, and writes the text back. Descriptions are then searchable.

### Build an album

> Find my photos from 1–14 July 2026 and create an album called "Summer trip". Leave out screenshots and blurry shots, and list what you left out.

The album only points to the photos, so deleting it doesn't delete them.

### Import a folder

> Upload everything in `~/old-photos`. Check for duplicates first, use the date in each filename when there is no EXIF date, and give me a summary of uploaded, skipped and failed files.

Immich also detects exact duplicates itself, per user. For very large imports, use the [Immich CLI](https://docs.immich.app/features/command-line-interface) instead.

### Find photos to clean up

> Go through my photos from last month and put screenshots, receipts and blurry shots in an album called "To review". Don't delete anything.

Check the album and delete from there yourself.

## API requests used

All paths start with `/api`. See the [API documentation](https://api.immich.app/) for the rest.

| Task | Request |
|---|---|
| Search by date, filename, etc. | `POST /search/metadata` |
| Search by content ("dog on a beach") | `POST /search/smart` |
| View a photo | `GET /assets/{id}/thumbnail?size=preview` |
| Upload | `POST /assets` |
| Check for duplicates before uploading | `POST /assets/bulk-upload-check` |
| Set description, date, favorite | `PATCH /assets/{id}` |
| Create tags, then apply them | `PUT /tags`, `PUT /tags/assets` |
| Create an album, add photos | `POST /albums`, `PUT /albums/{id}/assets` |
| List duplicates | `GET /duplicates` |

## Gotchas

| Problem | Cause and fix |
|---|---|
| `401` | The key is wrong or was deleted |
| `403` | The key lacks a permission; the error message names it |
| `404` after an Immich upgrade | The API can change between major versions. Ask Claude to check the current API documentation |
| Search finds nothing | The photos belong to another user, or the thumbnail and Smart Search jobs haven't finished |
| Large uploads fail | Check the proxy settings in the [README](../README.md#getting-started) |

When you're done, delete the key under **Account Settings → API Keys**. Access stops immediately.
