# Career Quest

**Live site: https://mnhemon357-cyber.github.io/website/**

A game-style roadmap with two tracks: **Enterprise Architect** and **Firmware Writer**. Tick quests to earn XP, level up, unlock the next stage, and beat each stage’s boss, which is a certification or open-source proof of work. Open-source and vendor-neutral credentials (Linux Foundation, CNCF, RISC-V, The Open Group, iSAQB) are marked on every boss.

Single file, no build step, no dependencies. Progress is saved in your browser only.

## Tracks

- **Enterprise Architect:** Rookie Dev, Engineer, Tech Lead, Solution Architect, Enterprise Architect, then the Open CA final boss.
- **Firmware Writer:** Blinky Novice, Peripheral Wrangler, RTOS Tinkerer, Linux and Bootloaders, Silicon Scholar, Firmware Master.

## Run locally

Open `index.html` in any browser.

## Publish on GitHub Pages

1. Put `index.html` (this exact name) in the root of the repository.
2. Open Settings, then Pages. Under Build and deployment choose “Deploy from a branch”, pick `main` and `/ (root)`, then Save.
3. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Customize

Edit the `T` array near the bottom of `index.html` to change stages, quests and bosses. Each boss is `[name, 1 if open or vendor-neutral, official URL]`.

## Disclaimer

Certification requirements, prices and exam codes change. Always confirm on the official page before you book. This project is not affiliated with any certification body.

## License

MIT, see `LICENSE`. Pull requests that fix outdated certification info are welcome.
