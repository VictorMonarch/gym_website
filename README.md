# Forge India — Hosting Bundle

Ready-to-host static website containing the complete Forge India Gym Exercise Library & Indian Nutrition Hub.

## Folder Structure
- `index.html` — Lightweight main page referencing optimized images in `assets/images/` (use this for web hosting).
- `assets/images/` — All 20 exercise, warm-up, and Indian meal images extracted as separate cacheable files.
- `standalone/forge_india_single_file.html` — Single self-contained HTML file with all images embedded (great for opening offline directly in a browser).

## Quick Deployment Options
1. **Netlify Drop (Fastest, Free)**: Visit `https://app.netlify.com/drop` and drag-and-drop this extracted folder.
2. **GitHub Pages (Free)**: Push the contents (`index.html` + `assets/`) to a GitHub repo, then enable **Settings → Pages → Deploy from branch (main / root)**.
3. **Vercel / Cloudflare Pages (Free)**: Import the folder/repo with framework preset set to **Other / Static** and output directory `.` (root).
4. **Local Preview**: Run `python3 -m http.server 8000` inside this folder and open `http://localhost:8000`.
