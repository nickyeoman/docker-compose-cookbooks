# Connect with a VNC Client (Debian XFCE)

VNC shows the same Firefox session as the web page, in its own window. It's
off by default. These steps use TigerVNC over an SSH tunnel, so the VNC port
is never open to your network.

VNC has no sound, microphone or file manager. Use the web page for those.

## 1. Turn on VNC on the Server

Set these in `.env` or Dockhand, then redeploy:

```bash
FIREFOX_VNC_LISTENING_PORT=5900
FIREFOX_VNC_PASSWORD=ChangeThisPassword
```

-   **Change the password.** VNC only uses the first 8 characters, so make
    those 8 random.
-   **Never leave it blank.** A blank password lets anyone who can reach the
    port straight in.

## 2. Install TigerVNC on Debian

```bash
sudo apt update
sudo apt install tigervnc-viewer openssh-client
```

## 3. Open the SSH Tunnel

In a terminal, and leave it open while you use Firefox:

```bash
ssh -N -L 5901:127.0.0.1:5900 user@your-server
```

It prints nothing when it works. Port 5901 on your computer now leads to VNC
on the server.

## 4. Connect

Open **TigerVNC Viewer** from the XFCE applications menu and enter
`localhost::5901` (two colons), or run:

```bash
xtigervncviewer localhost::5901
```

1. Accept the certificate warning. The container makes its own certificate,
   so the warning is expected.
2. Enter the VNC password. There is no username.

Press **F8** in the viewer for its menu, including full screen and disconnect.

## Optional: One-Click Launcher

Save this as `~/.local/bin/firefox-vnc` and change the `SERVER` line:

```bash
#!/bin/sh
SERVER=user@your-server
ssh -f -o ExitOnForwardFailure=yes -L 5901:127.0.0.1:5900 "$SERVER" sleep 15 || exit 1
exec xtigervncviewer localhost::5901
```

```bash
chmod +x ~/.local/bin/firefox-vnc
```

The tunnel closes by itself when you close the viewer. Connect within 15
seconds of it starting.

To add it to XFCE, right-click the desktop, choose **Create Launcher**, and
enter the full path, such as `/home/you/.local/bin/firefox-vnc`. Use SSH keys,
or tick **Run in terminal** so SSH can ask for your password.

## Optional: Connect Without SSH

Only on a network you trust. Set the server's LAN address, redeploy, and
connect to `192.168.1.10::5900`:

```bash
FIREFOX_VNC_BIND=192.168.1.10
```

The connection is still encrypted, but only the 8-character password protects
it. Never open this port to the internet. Nginx Proxy Manager's normal proxy
hosts can't carry VNC.

## Problems

-   **Connection refused:** check that `FIREFOX_VNC_LISTENING_PORT` is `5900`,
    the stack was redeployed and the tunnel is open.
-   **`Address already in use` from SSH:** something else uses port 5901. Use
    another number in both commands.
-   **`No matching security types`:** the viewer doesn't support encrypted
    (TLS) VNC. Use TigerVNC.
-   **Port 5900 is taken on the server:** set `FIREFOX_VNC_PORT` to another
    port and use it in place of `5900` in the SSH command.
