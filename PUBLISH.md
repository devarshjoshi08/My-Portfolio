# Publishing — two things to do first

## 1. Set your GitHub URL (30 seconds)

Open `index.html`, find this block near the bottom (search for `CONFIG`):

```js
const CONFIG = {
  github: "https://github.com/devarshjoshi",     // ← replace with your real GitHub URL
  cv:     "Devarsh_Joshi_Resume.pdf"
};
```

Replace the `github` line with your actual profile URL. That's the only placeholder in the whole site — everything else is real.

## 2. Push to GitHub Pages

I couldn't push this for you: there's no GitHub connector available in this session, and I don't handle account credentials. Two options, both quick.

### Option A — browser only, no terminal

1. Go to github.com and create a new **public** repo named exactly `<your-username>.github.io`
2. Click **uploading an existing file**
3. Drag in `index.html`, `Devarsh_Joshi_Resume.pdf`, and `Devarsh_Joshi_Resume_Engineering.pdf`
4. Commit
5. Settings → Pages → Source: `main`, folder: `/ (root)` → Save
6. Live at `https://<your-username>.github.io` within about a minute

### Option B — terminal

```bash
cd ~/Claude/Projects/My\ Portfolio
git init
git add index.html Devarsh_Joshi_Resume.pdf Devarsh_Joshi_Resume_Engineering.pdf
git commit -m "Portfolio site"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
git push -u origin main
```

Then enable Pages in Settings → Pages.

**Do not commit** `PROJECTS.md`, `RESUME_PORTFOLIO_PLAN.md`, `PUBLISH.md` or the `.docx` files — they're working documents, not public ones. The commands above only stage the three files that should go public.

## 3. Then tell me the live URL

The CVs currently print `devarshjoshi.github.io` as the portfolio link. Once the real URL exists, send it to me and I'll regenerate both CVs with it — it's a one-command rebuild.

---

## What's in this folder

| File | What it is | Publish? |
|---|---|---|
| `index.html` | The portfolio site — single file, no dependencies, no build step | **Yes** |
| `Devarsh_Joshi_Resume.pdf` / `.docx` | Primary CV — analytics, automation, project management | PDF yes |
| `Devarsh_Joshi_Resume_Engineering.pdf` / `.docx` | Engineering-leaning variant — projects lead, experience follows | PDF yes |
| `PROJECTS.md` | Master dossier every claim traces back to | No |
| `RESUME_PORTFOLIO_PLAN.md` | The annotated plan | No |
| `PUBLISH.md` | This file | No |

## Privacy check — done

No student names, UIDs, school-level identifiers, API keys, `config.ini` contents or `.env` values appear in any published file. Every number is an aggregate. I checked this specifically because the source folders do contain all of the above.

## Two things to correct if I got them wrong

1. **Promotion date.** You said you became Lead — Project Management "last July." I wrote **July 2026**, with Senior Executive running July 2024 – July 2026. If it was July 2025, tell me and I'll shift it.
2. **BEI Retention Model.** You marked it `[?]`. I included it — it's strong and non-sensitive. Say the word and I'll pull it from both the CV and the site.
