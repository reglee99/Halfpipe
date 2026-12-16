# Halfpipe

A one-button skateboarding game you play in the browser. A little skater rides back and forth in a halfpipe. Time your pumps to build speed and go higher above the edge of the ramp, then land tricks in the air for points.

It's one `index.html` file with no build step and nothing to install.

## How to play

| Action | Keyboard | Touch |
| --- | --- | --- |
| Drop in / pump | `Space` or `Enter` | Tap the game |
| Backflip (press again for double, triple…) | `↑` or `W` | **Flip** button |
| Kickflip (stackable) | `←` / `→` or `A` / `D` | **Kickflip** button |
| Grab | Hold `↓` or `S` | Hold **Grab** button |

- **Pumping:** a glowing zone appears on the curve he's rolling toward. Pump in the bright middle for a *Perfect* (most speed), near the edges for *Good*. Mistime it and you lose speed. One pump per pass.
- **Tricks:** flip 500, kickflip 250, grab 100 + 400 per second held. Points are multiplied by how high you went, and mixing trick types adds 50%. Every trick you land also adds speed.
- **Bails:** land before a trick finishes and you lose half your speed and your streak.
- Your best air and best score are saved in your browser.

## Run it locally

Open `index.html` in any modern browser.

## Put it on GitHub Pages

1. Create a new repository on GitHub (for example `halfpipe`).
2. Upload `index.html` and this `README.md` (drag them onto the repo page, or use git):
   ```sh
   git init
   git add .
   git commit -m "Halfpipe game"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/halfpipe.git
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**, set **Source** to *Deploy from a branch*, pick `main` and `/ (root)`, and save.
4. After a minute the game is live at `https://YOUR-USERNAME.github.io/halfpipe/`.

## License

MIT — see [LICENSE](LICENSE).
