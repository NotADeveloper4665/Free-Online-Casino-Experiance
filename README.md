# The Sicilian's Palace

Self-contained static web app ready for GitHub Pages, plus a Linux x86_64 AppImage build under `releases/`.

## Games Included
- **Originals:** Blackjack, European Roulette, Slots (5 paylines, from `$0.25`), Baccarat, Craps & Target Dice, Plinko, Cockfights, Crash, Mines, and Limbo
- **Table Games:** 4-seat Blackjack Table and 4-seat No-Limit Texas Hold'em Poker
- **Low Stakes:** Scratch Cards (from `$0.50`) and Bonus Wheel (free spin every 60s)

## Deploy to GitHub Pages
1. Create a new GitHub repository and push the contents of this folder to the `main` branch.
2. In the repo, open **Settings > Pages**.
3. Under **Build and deployment**, select **GitHub Actions** (uses `.github/workflows/pages.yml`) or **Deploy from a branch** (`main` / `/ (root)`).
4. Once deployed, your site is live at `https://<your-username>.github.io/<repo-name>/`.

## Run the Linux AppImage
```bash
chmod +x releases/The-Sicilians-Palace-x86_64.AppImage
./releases/The-Sicilians-Palace-x86_64.AppImage
```
