# Voxa (custom fork): free voice dictation for Windows

**Hold a key. Speak. Let go.** Clean text lands wherever your cursor is.
Use it for essays, code, and talking to your AI. You speak about 3x faster than you type.

This is a personal fork of [bennettc1213/voxa](https://github.com/bennettc1213/voxa) with a few additions:

- **Persian (Farsi) dictation** — pick `Persian (فارسی)` in Settings → Language, or use Auto-detect. AI clean-up keeps Persian text in Persian; say «خط جدید» / «پاراگراف جدید» / «اینتر بزن» for new lines and Enter.
- **SOCKS5 proxy support** — Settings → Network lets you route Groq transcription and AI clean-up through any SOCKS5 proxy (host, port, optional username/password, DNS-through-proxy toggle, Test proxy button). The default is set up for [Arman VPN](https://github.com/armanlife/arman-vpn-client), a free open-source client that exposes a local SOCKS5 proxy on `127.0.0.1:10810` — download and use it for free from its repo.
- **Offline-safe fonts** — Space Grotesk is bundled with the app instead of loaded from Google Fonts.
- **Tidier Settings** — Maintenance row replaces the raw permission block, clearer AI clean-up label, proxy status in the footer.
- **Overlay fix** — the floating dictation pill no longer shows white specks on its rounded corners.

## [⬇ Download for Windows](../../releases/latest)

Download **Voxa Setup 1.1.0.exe** under *Assets* to install, or **Voxa-Windows.zip** for a portable copy.
See [CHANGELOG.md](CHANGELOG.md) for what changed in this custom build.

## Features

Hold to talk · Hands-free (double-tap to lock) · Auto clean-up · Backtrack ("2, actually 3") · Smart lists · Voice commands ("new line", "press enter") · Command Mode ("Hey Voxa, make this formal") · Styles · Dictionary · Snippets · Any language (incl. Persian) · Mic picker · Usage bar · SOCKS5 proxy

## Setup (2 minutes)

1. **Install** `Voxa Setup 1.1.0.exe` (or unzip `Voxa-Windows.zip` and open `Voxa.exe`).
   If Windows shows a blue warning, click **More info**, then **Run anyway**. It shows because the app isn't code-signed.
2. **Paste a free Groq key** into Settings. Get one at [console.groq.com/keys](https://console.groq.com/keys).
3. **(Optional) SOCKS5 proxy:** Settings → Network, enable the proxy and enter host/port (e.g. `127.0.0.1:10810` for [Arman VPN](https://github.com/armanlife/arman-vpn-client)), then press **Test proxy**. Any SOCKS5 proxy works, or use the free, open-source Arman VPN client linked above.
4. **Pick your talk key.** Click the Talk key box and press the key you want. That key stops typing while it's bound, so choose one you never use.
5. **Hold the key, speak, release.** Your text pastes at the blinking cursor in any app.

Closing the window keeps Voxa running in the system tray. Right-click the tray icon to quit.

## Privacy

Voxa runs on your PC. Audio is sent to Groq only to be transcribed, using your own key. If a proxy is configured, all Groq requests go through that proxy.

## Build it yourself

```
npm install
npm start          # run
npm run dist       # build the installer into dist/ (run on Windows)
```
