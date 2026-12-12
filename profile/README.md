<div align="center">

<img src="https://raw.githubusercontent.com/Mistgate/mistgate/main/web/public/favicon.svg" width="80" height="80" alt="Mistgate logo">

<h2>Mistgate</h2>

<p><b>Your own VPN for your people, without babysitting servers.</b></p>

<p><sub><b>Beta</b> · until 1.0 the API, the stored settings and the node protocol may still change</sub></p>

<p><b>English</b> · <a href="https://github.com/Mistgate/.github/blob/main/profile/README.ru.md">Русский</a></p>

<p><a href="https://x.com/mistgateapp"><img alt="Follow @mistgateapp on X" src="https://img.shields.io/badge/X-%40mistgateapp-000000?logo=x&logoColor=white"></a></p>

</div>

Mistgate is an open-source panel for people who run a VPN for others: family, friends, a community or a small team. It runs Hysteria2, VLESS and AmneziaWG; several protocols can share one TCP 443 on a server. You add a server from the browser with its IP and the panel's SSH key or the root password, and each person gets one link. The panel checks every server the way an app does and tells you in Telegram when one breaks. To a stranger each server shows an ordinary small site that the panel builds from a template: ten kinds, seventeen countries, different every time. It is two static Go binaries with SQLite and systemd, no Docker, under the AGPL-3.0.

<img alt="A Mistgate demo: a node is added over SSH from the browser, comes online with a profile and appears at once on a person's page" src="https://raw.githubusercontent.com/Mistgate/mistgate/main/docs/images/video/hero-en.webp" width="100%">

### The panel

- **Code:** [Mistgate/mistgate](https://github.com/Mistgate/mistgate)
- **Documentation:** [mistgate.app](https://mistgate.app/)
- **News:** [@mistgateapp on X](https://x.com/mistgateapp)
- **Releases:** [signed Linux binaries for amd64 and arm64](https://github.com/Mistgate/mistgate/releases/latest)
- **Compared with** 3x-ui, Remnawave, Hiddify, PasarGuard and s-ui: [the table and its sources](https://github.com/Mistgate/mistgate/blob/main/docs/en/reference/comparison.md)

### The app for Windows

Mistgate for Windows is the panel's own app, and it also works with any plain subscription link. Hysteria2, AmneziaWG and VLESS in one window; it picks the server and the protocol that work on the network you are on, sends through the VPN only what you choose (by site, by list, by program), holds the traffic with a kill switch while the tunnel is down, and shows what is blocked from where you are. With a Mistgate panel it enrols the PC with its own key and shows the plan, the data used, the devices and the Telegram proxies.

<img alt="Mistgate for Windows: connected, the server list on the right" src="https://raw.githubusercontent.com/Mistgate/mistgate-client/main/docs/img/home.png" width="100%">

- **Code:** [Mistgate/mistgate-client](https://github.com/Mistgate/mistgate-client)
- **Download:** [the latest release for Windows 10 and 11, x64](https://github.com/Mistgate/mistgate-client/releases/latest)
- **Updates** come from those releases; the app installs only an installer signed with the project's key
- In English, Russian, Chinese, Persian and Turkish. Beta, like the panel

### How to help

- Run the panel on a spare VPS and [open an issue](https://github.com/Mistgate/mistgate/issues) for anything that breaks or reads unclear.
- Try the Windows app on your network and [tell us](https://github.com/Mistgate/mistgate-client/issues) what does not connect.
- Fix a documentation page: every page on mistgate.app has an edit link.
- Read [CONTRIBUTING.md](https://github.com/Mistgate/mistgate/blob/main/CONTRIBUTING.md) and send a pull request. Coding agents start with [AGENTS.md](https://github.com/Mistgate/mistgate/blob/main/AGENTS.md).
- Report vulnerabilities privately: [SECURITY.md](https://github.com/Mistgate/mistgate/blob/main/SECURITY.md).
