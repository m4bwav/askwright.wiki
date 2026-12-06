Errors a missing or wrong prerequisite gives, and their fixes. For errors from `ask.py` itself, see [Lint rules and errors](Lint-Rules-and-Errors).

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `ask.py` starts.** The Python is older than 3.9. Install a newer one.

## ffmpeg

- **`lint` gives no video codec warnings for a clip that will not play.** `ffprobe` is missing, so the check was skipped. See [Install ffmpeg](Install-Ffmpeg).

## Tailscale

- **`Tailscale is not installed`.** Only `--remote` needs it. See [Install Tailscale](Install-Tailscale), or serve the set on this computer only.
- **`tailscale ... is waiting on a person`.** Open the link Tailscale printed and approve it ([Sign in](Install-Tailscale#sign-in)).

## Browser

- **The page does not open.** `serve --open` uses the default browser. Copy the printed `http://127.0.0.1:...` address into Chrome, Edge or another browser.
