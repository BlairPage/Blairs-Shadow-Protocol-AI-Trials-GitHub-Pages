# Blair's Shadow Protocol — The AI Trials

**A complete, static, playable browser game by Blair Page.** Eight infrastructure-inspired side-scrolling sectors, autonomous local agents, reproducible agent experiments, sound, and a local high-score board.

## Launch

Open `index.html` in a modern desktop browser, or deploy this folder as a GitHub Pages repository. There is no build step, package installation, account, API key, external CDN, or paid dependency.

## Deploy on GitHub Pages

1. Create a public GitHub repository named `Blairs-Shadow-Protocol-AI-Trials`.
2. Upload **the contents of this folder** to the repository root (`index.html`, `game.js`, `style.css`, `assets/`, etc.).
3. Commit to the `main` branch.
4. Open repository **Settings → Pages → Build and deployment**.
5. Set **Deploy from a branch**, choose `main` and `/(root)`, and save.
6. Visit `https://YOUR-USERNAME.github.io/Blairs-Shadow-Protocol-AI-Trials/` once GitHub Pages finishes publishing.

For the GitHub account referenced in the website links, the intended address is `https://blairyfairy.github.io/Blairs-Shadow-Protocol-AI-Trials/` after you publish it. This address is not activated by the ZIP itself.

## Controls

- **A / D** or **← / →**: move
- **Space / W / ↑**: jump
- **E**: repair the terminal when nearby
- **P**: pause or resume
- Touchscreen buttons are provided for mobile.
- Collect fragments for points, repair the sector terminal, and reach the portal to finish.
- Choose any of the eight worlds from the sector directory.

## AI arena

Choose a **predictive**, **reactive**, or **cautious** agent. Run 10, 25, or 50 trials with a specified seed. All trials use the same platforming physics as the human game. The benchmark is an in-browser JavaScript policy simulation, **not** a hosted LLM or a trained neural model. The reactive and predictive agents are deterministic; the cautious agent can introduce seeded hesitation. The benchmark chart displays each trial's simulated tick count and completion status. You can also watch an agent control the playable game.

## Scores & privacy

High scores are stored in browser `localStorage`, not uploaded or shared. No tracking scripts, cookies, remote model requests, or external JavaScript dependencies. The clear button deletes the local high scores. Sound uses Web Audio and is off until enabled by the player.

## Folder contents

- `index.html`: all game and project sections
- `style.css`: responsive Blair Page-inspired interface
- `game.js`: canvas renderer, player physics, eight sectors, sound, bots, benchmarking, scores
- `assets/`: existing Blair Page gemstone logo, favicon, portrait
- `docs/BRAND_GUIDE.md`: colors and identity usage
- `docs/ARCHITECTURE.md`: design and extension notes
- `.nojekyll`: GitHub Pages compatibility
- `LICENSE`: MIT source-code license

## Brand & credits

**Designed and developed by Blair Page.** Includes supplied Blair Page visual assets reused from the provided Celestial Archive project. Third-party use of personal branding/portrait assets is not granted by the MIT source-code license.
