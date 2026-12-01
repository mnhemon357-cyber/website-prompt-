# Career Quest
https://github.com/mnhemon357-cyber/website-prompt-/blob/965c0bcb7a70ef7b3a4aa5ccd446cb8c2e6be9e3/index.html
A game-style roadmap with two tracks: **Enterprise Architect** and **Firmware Writer**. Tick quests to earn XP, level up, unlock the next stage, and beat each stage's boss (a certification or open-source proof of work). Open-source and vendor-neutral credentials (Linux Foundation, CNCF, RISC-V, The Open Group, iSAQB) are marked on every boss.

Single file, no build step, no dependencies. Progress is saved in the browser only.

## Publish on GitHub Pages

1. Create a new public repository.
2. Upload `index.html`, `README.md` and `LICENSE` (Add file, then Upload files).
3. Open Settings, then Pages. Under Build and deployment choose "Deploy from a branch", pick `main` and `/ (root)`, then Save.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Customize

Edit the `T` array near the bottom of `index.html` to change stages, quests and bosses. Each boss is `[name, 1 if open or vendor-neutral, official URL]`.

## Disclaimer

Certification requirements, prices and exam codes change. Always confirm on the official page before you book. This project is not affiliated with any certification body.

## License

MIT, see `LICENSE`. Pull requests that fix outdated certification info are welcome.
