**Tailscale is optional.** You need it only for `ask.py serve <set> --remote`, which lets named people answer a set from their own devices. Pages on your own computer work without it. The setup and its safety rules are in [Server and security](Server-and-Security).

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
tailscale version
```

If it prints a version number, skip to [Sign in](#sign-in). If it prints `'tailscale' is not recognized` or `command not found`, install it below. On Windows, `ask.py` also finds it in `C:\Program Files\Tailscale` when it is not on the PATH.

## Windows

1. Go to the official download page, <https://tailscale.com/download/windows>, and download the installer.
2. Run it and keep the default choices.
3. Tailscale opens in the system tray. Close the terminal and open a new one.

## macOS

Not tested on macOS; written from <https://tailscale.com/download/mac>, read 2026-12-06. Install it from the Mac App Store or the download on that page, then open it from Applications.

## Linux

Not tested on Linux; written from <https://tailscale.com/download/linux>, read 2026-12-06. That page gives the package steps for each distribution. Use your distribution's packages; do not pipe a downloaded script into the shell.

## Sign in

Click the Tailscale icon and choose **Log in**, or run:

```sh
tailscale up
```

It opens a browser to sign in. Sign in yourself; the agent never types passwords. Each person who answers from another device installs Tailscale and joins the same tailnet, or you share the machine with them from the Tailscale admin page.

## Check the install

```sh
tailscale version
tailscale status
```

```text
1.104.5
```

That is the first line of `tailscale version` from Windows 11 on 2026-12-06. `tailscale status` lists this computer and the others on your tailnet.

## If something goes wrong

- `Tailscale is not installed; see references/remote.md` from `ask.py`: install it as above, then open a new terminal.
- `tailscale serve is waiting on a person`: Tailscale wants you to turn on HTTPS certificates or Serve for the tailnet. Open the link it printed and approve it yourself.
- More in [Troubleshooting](Troubleshooting).
