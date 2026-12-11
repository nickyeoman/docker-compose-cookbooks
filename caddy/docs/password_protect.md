# Password protect a site

Some apps have no login of their own. This guide uses **spotDL** as the
example: anyone who can open its page can start downloads.

There are two ways to add a login:

| Option | Best for |
|---|---|
| [Basic auth](#option-1-basic-auth) | One or two apps. Browser password popup, nothing else to run |
| [Tinyauth](#option-2-tinyauth) | Several apps. One login page for all of them, optional 2FA |

Both examples assume Caddy and spotDL are on the `proxy` network, and that the
site file is `/git/caddy/sites/HOSTNAME/com-example.caddy`.

## Option 1: Basic auth

1. Generate a password hash. It asks for the password twice:

   ```bash
   docker exec -it caddy-proxy-caddy-proxy-1 caddy hash-password
   ```

2. Edit the site file and paste in the hash:

   ```caddyfile
   spotdl.example.com {
   	basic_auth {
   		yourname PASTE_HASH_HERE
   	}
   	reverse_proxy spotdl:8800
   }
   ```

   Paste the hash exactly as printed. Don't double the `$` signs; that is only
   needed in compose and env files.

3. [Check and reload](#check-and-reload).

To add more users, add one `name hash` line each. To change a password, replace
its hash.

## Option 2: Tinyauth

1. Deploy the [tinyauth](../../tinyauth/) stack. Its login page and the apps
   it protects must share a parent domain, e.g. `tinyauth.example.com` and
   `spotdl.example.com`.

2. Edit the site file:

   ```caddyfile
   tinyauth.example.com {
   	reverse_proxy tinyauth:3000
   }

   spotdl.example.com {
   	forward_auth tinyauth:3000 {
   		uri /api/auth/caddy
   	}
   	reverse_proxy spotdl:8800
   }
   ```

   Don't put `forward_auth` on the Tinyauth site itself, or nobody can reach
   the login page.

3. [Check and reload](#check-and-reload).

## Check and reload

```bash
docker exec caddy-proxy-caddy-proxy-1 caddy validate --config /etc/caddy/Caddyfile
docker exec caddy-proxy-caddy-proxy-1 caddy reload --config /etc/caddy/Caddyfile
```

If you started Caddy with `docker run`, the container is named `caddy-proxy`
instead.

Then open https://spotdl.example.com in a private window. It should ask you to
log in.

## Close the back door

Caddy only protects the domain. `http://HOST-IP:8800` still opens spotDL without
a password. To close it, remove the `ports:` section from the app's compose file
and redeploy. Caddy doesn't need it, because it reaches the app over the `proxy`
network.

## Gotchas

- **Mobile and TV apps:** clients for apps like Jellyfin usually can't get past
  either login. Use the app's own login for those.
- **Only log in over HTTPS.** Basic auth sends the password with every request.
