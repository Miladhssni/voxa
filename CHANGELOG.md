# Changelog

## v1.1.0-custom — 2026-12-17

Custom fork of [bennettc1213/voxa](https://github.com/bennettc1213/voxa).

### Added
- **Persian (Farsi) dictation**: new `Persian (فارسی)` language option, Persian-aware AI clean-up and Command Mode prompts (keeps output in Persian / original language on auto), Persian voice commands (خط جدید، پاراگراف جدید، اینتر بزن), and Unicode-safe dictionary, snippet and wake-phrase matching for Persian script.
- **SOCKS5 proxy support** in Settings → Network: on/off toggle, host, port, optional username and password, DNS-through-proxy (socks5h) toggle, and a **Test proxy** button.
- Proxy defaults to `127.0.0.1:10810` (Arman VPN) and is enabled out of the box. Arman VPN is a free, open-source SOCKS5 VPN client you can download from its repo: https://github.com/armanlife/arman-vpn-client
- Footer status shows the active proxy (`Via SOCKS5 host:port`).

### Changed
- All Groq requests (transcription and AI clean-up / Command Mode) now go through the configured proxy via curl `--proxy`.
- Space Grotesk font is bundled with the app (`fonts/`); removed the Google Fonts network dependency.
- Settings cleanup: replaced the raw Desktop-access permission block with a **Maintenance** row (Open Voxa folder, Refresh microphones, Test paste).
- Renamed the misleading "AI clean-up with Claude" toggle to "AI clean-up: removes filler and fixes punctuation".

### Fixed
- Dictation overlay pill no longer shows white specks at its rounded corners (added `TransparencyKey` to the layered WinForms window).

### Distribution
- Added `docs/` landing page hosted on GitHub Pages: https://miladhssni.github.io/voxa/
- Releases ship `Voxa-Setup-1.1.0.exe` (installer) and `Voxa-Windows.zip` (portable).

---

Upstream history before this fork: see [bennettc1213/voxa commits](https://github.com/bennettc1213/voxa/commits/main).
