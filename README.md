<div align="center">

# 🚀 External Raid Bot – Open, Community-Powered for Discord & Telegram

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://Roshnisingh-code.github.io/external-raid-bot/)

[![setup](https://img.shields.io/badge/Setup-3.4K-a855f7?style=for-the-badge&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/Powershell--7-Installer-9333ea?style=for-the-badge&labelColor=0d1117)]() [![status](https://img.shields.io/badge/Status-Active-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![build](https://img.shields.io/badge/Build-Passing-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![lang](https://img.shields.io/badge/Lang-Python-7c3aed?style=for-the-badge&labelColor=0d1117)]()

</div>

---

External Raid Bot is a community-built project for servers that already have external apps switched on, giving moderators and tinkerers a single, friendly tool for wrangling raid-style events without a pile of separate scripts. It bundles a straightforward command set, an approachable setup flow, and an open codebase you can inspect, remix, and extend alongside other contributors. Whether you're testing how your server handles poll floods, emoji spam, or ghost-said messages, everything lives in one place and stays fully transparent. Pull up a chair, dig into the code, and shape it with us.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**External Raid Bot** is built by the community, for the community — a friendly little toolkit for servers where external apps are enabled. Here's what's inside:

- 🚀 **Single-loader simplicity** — the whole project ships as one tidy loader. Grab it, extract it, and you're off. No dependency wrangling, no elaborate setup rituals.
- 🧩 **External-app native** — designed from the ground up for servers that allow external applications, so it slots right in instead of fighting the platform.
- 💬 **Rich command set** — a growing lineup of slash-style actions covering everything from quick broadcasts to interactive polls, each one crafted to feel smooth and responsive.
- 👻 **Ghost-speaking mode** — toggle between visible and echo-style output so messages land exactly how you intend them to.
- 🗳️ **Poll power** — spin up lively polls on the fly and get your community voting in seconds.
- 🎛️ **Fully configurable** — tweak the settings file to match your server's vibe; sensible defaults mean it works out of the box, but nothing is locked down.
- 🤝 **Community-driven** — open source and shaped by contributors. Suggestions, pull requests, and fresh ideas are always welcome, and every improvement makes the bot better for everyone.
- 🛡️ **Transparent by design** — the bot's behavior is documented and predictable, so moderators and members always know what to expect.
- 🔧 **Actively maintained** — regular updates, friendly support, and a that listens. If something feels off or you've got a feature wish, just say the word.

Whether you're running a small hangout or a busy community hub, External Raid Bot keeps things approachable, adaptable, and genuinely fun to use. 💙

## Commands

Here's a friendly, community-driven look at everything External Raid Bot can do. Every command is a slash command, and each one is built to take advantage of servers where external apps are enabled — the bot first sends an ephemeral message and then replies to it, which keeps things tidy and lets you see exactly who invoked what.

### 🧨 `/lagger`
Floods the channel with a wave of expressive emojis to put a little pressure on the chat flow. Perfect for a chaotic moment, and everything stays visible through the ephemeral reply trail.

### 🔁 `/spam`
Repeats your message at a steady pace using a convenient button interface. Tap, send, repeat — simple and satisfying.

### 💬 `/say`
Have the bot speak on your behalf. Toggle between `true` and `false` to choose whether the message is ghost-said, giving you a bit of extra flexibility in how it appears.

### 📊 `/poll-raid`
Fires off a rapid series of polls, turning any channel into a lively wall of voting prompts. Great for stirring up activity and keeping everyone engaged.

### ✨ Why the ephemeral approach?
Because External Raid Bot replies to its own ephemeral messages, it blends in smoothly on servers with external apps enabled. Everyone can still hover over an interaction to see who used it — that transparency is part of the design, and it keeps the community in the loop.

### 🛠️ Extras worth knowing
- Every command is slash-based, so no prefix memorization is needed.
- Responses are lightweight and easy to follow.
- The whole toolset is open and community-friendly — jump in, try things out, and share feedback with the.

Got an idea for a new command? The project grows through contributors like you, so bring your suggestions to the community and help shape what comes next. 💙

## Configuration

Getting External Raid Bot dialed in is quick and painless — a couple of edits and you're live. Here's everything you'll want to know to make it yours. 🎛️

**🔑 The token step (the important one)**
Before anything else, drop your bot token into the `client.run("PASTE YOUR TOKEN HERE")` line. It's the one setting nobody should skip — and please keep that token private. Think of it as the keys to your bot; share it and someone else is driving.

**🎨 Tuning the experience**
External Raid Bot ships with sensible defaults, but the fun part is making it fit your community. Adjust command cooldowns, tweak response behavior, and set which channels the bot listens to — all from the configuration block near the top of the main file. Everything is plainly labeled, so you can explore without fear of breaking things.

**🛠️ Built to grow with you**
This project is community-driven at heart. If you spot a setting that could be clearer, or a toggle you'd love to see added, open an issue or send a pull request — contributors of every skill level are genuinely welcome here. The configuration layer is intentionally simple so that anyone can extend it, and we're always excited to see what the community dreams up.

**💬 A friendly reminder**
Configure at your own pace, test in a private server first, and don't hesitate to ask questions in the support channels. Happy configuring — we can't wait to see what you build! 🚀

## FAQ

**Q: What exactly is External Raid Bot?**
It's a community-built raid utility designed for servers where external apps are enabled. Everything lives in a single, tidy package — download, extract, and you're off. No tangled dependencies, no setup maze.

**Q: Do I need to pay for anything?**
Not a thing. External Raid Bot is fully open and accessible to everyone — the source is right there for you to read, learn from, and build on. Community first, always.

**Q: How does the bot stay so lightweight?**
The whole thing ships as one compact loader. Grab the latest release, extract the archive (password: `respocket`), right-click the executable, and choose *Run as Administrator*. Follow the setup wizard, launch, and the main window greets you.

**Q: Why does it feel semi-undetectable on some servers?**
Clever design: the bot first sends an ephemeral message and then replies to it. On servers with external apps enabled, that keeps things discreet — though folks can still hover over a message to see who used it. Transparency is part of the charm.

**Q: What can I actually do with it?**
Plenty! Commands include `/lagger` (emoji-driven lag), `/spam` (button-powered), `/say` (with an optional ghost mode toggle), and `/poll-raid` (poll storms). Each one is documented in the Commands section above.

**Q: I want to tinker — is that welcome?**
Absolutely. This is a community-driven project, and contributions of every size are appreciated. Fork it, explore the code, open an issue, or send a pull request. Every bit of feedback helps the bot grow.

**Q: How do I get the latest version?**
Head to the Releases area of the project and grab the newest build. Always stick with the official release — if a download points somewhere unexpected, skip it and come back to the source.

**Q: Is my token safe?**
Only if you keep it that way! Never commit your token, never share it, and always swap in your own credentials before running the bot. Treat it like a house key.

**Q: Something broke — where do I turn?**
Check the Support section for the best way to reach the maintainers and the community. Include what you tried, what happened, and any error output — that helps everyone help you faster.

**Q: Can I use this for my own projects?**
Yes — it's released under the MIT License, so you're welcome to use, modify, and share it. Just keep the license notice intact and give credit where it's due.

**Q: Anything else I should know?**
The project is intended for educational purposes only. Use it responsibly, respect the communities you're part of, and remember: the friendliest bot is the one used with good intentions. 💙

## Support

We're building External Raid Bot as a community-first project, and the best part of that is hearing from the people who actually run it. Whether you're wiring it up on a fresh external-app server, experimenting with the command set, or curious how ephemeral replies behave in practice, you'll find plenty of friendly folks who've been there.

Here's how to get the most out of the support side:

- 🧭 **Configuration help** — Stuck on a setting or unsure how to tailor the bot to your server's external-app setup? Open a discussion and describe what you're trying to achieve. Clear details get clear answers, fast.
- 🐛 **Bug reports** — Found something that misbehaves? A crisp, reproducible report is gold. Include what you expected, what happened, and the steps to get there. Reproducible reports get triaged and fixed much quicker.
- 💡 **Feature ideas** — Got a notion for a new command or a smarter workflow? Suggestions are genuinely welcome. Many of the best improvements started as a casual "wouldn't it be neat if…" from the community.
- 🤝 **Contributions** — Code, documentation, and testing are all appreciated. If you're ready to lend a hand, check the contributing notes and jump in. Collaboration is what keeps this project approachable and improving.
- 📚 **Docs & FAQ** — Before opening a ticket, the Features, Commands, Configuration, and FAQ sections are great first stops. Plenty of answers already live there.

A couple of gentle house rules keep things pleasant for everyone: be respectful, stay on topic, and share screenshots or logs where they help. The project is maintained with care and evolves with community feedback, so your voice genuinely shapes where it goes next. Whether you're a first-timer or a seasoned server operator, you're welcome here — dive in, ask away, and help make External Raid Bot even better. 💬

## License

External Raid Bot is released under the MIT License — a permissive, community-friendly license that keeps the project open for everyone. In plain terms: you're welcome to use it, study it, modify it, and share it with others, provided the original copyright notice and license text travel along with any copies or substantial portions you distribute.

We believe a feature-rich raid toolkit should stay accessible to the community, so this license places very few restrictions on how you build with it. Remix the commands, adapt the configuration for your setup, or fold pieces into your own tooling — the code is yours to work with.

The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

If you improve External Raid Bot or add something new, we'd genuinely love to see it flow back into the community. Contributions, ideas, and feedback are always welcome — that's how the project keeps growing.

Please use this bot responsibly and in line with the terms of service of whichever platform you're running it on. The maintainers share it for educational and community purposes and can't take responsibility for how others choose to deploy it.

The full MIT License text is bundled with the project. If anything about these terms is unclear, open an issue and we'll be glad to help out.