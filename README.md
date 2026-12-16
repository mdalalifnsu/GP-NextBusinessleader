# NBL Prep Hub

A free, independent study website for candidates preparing for the Grameenphone Next Business Leader (NBL) assessment centre. It is not affiliated with or endorsed by Grameenphone or Telenor.

It has:
- 11 modules shown as 253 illustrated pages, each with a written explanation
- Search across every page
- Flashcards and quizzes
- Exercise timers
- AI drill prompts
- An AC-day kit

It is a plain static site: no build step, no server code and no database.

## What's in this folder

| Path | What it is |
|---|---|
| `index.html` | The whole app: layout, styles and code |
| `data.json` | Module titles, sections, page explanations and flashcards |
| `img/` | 253 page images, named `m<module>-<page>.jpg` (for example `m5-06.jpg`) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Publish on GitHub Pages

### Option A: GitHub Desktop (easiest for 256 files)
1. Create a new public repository on github.com, for example `nbl-prep-hub`.
2. In GitHub Desktop, clone it to your computer.
3. Copy everything in this folder into the cloned folder. That includes the hidden `.nojekyll` file.
4. Commit everything with a message such as "First version", then click **Push origin**.

### Option B: command line
```bash
cd nbl-prep-hub
git init
git add .
git commit -m "First version"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/nbl-prep-hub.git
git push -u origin main
```

### Option C: upload in the browser
The browser uploader accepts a limited number of files per upload. Upload in batches:
1. `index.html`, `data.json`, `README.md` and `.nojekyll`
2. The `img` folder, in two or three batches

### Turn on Pages
1. In the repository, go to **Settings > Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Pick branch `main` and folder `/ (root)`, then save.
4. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/nbl-prep-hub/`.

### Use your own subdomain (optional)
For example, to use `nbl.alifhossain.site`:
1. At your domain provider, add a DNS record: type `CNAME`, name `nbl`, value `YOUR-USERNAME.github.io`.
2. In **Settings > Pages > Custom domain**, enter `nbl.alifhossain.site`, save, and tick **Enforce HTTPS** once it becomes available.

## Test it on your computer
Don't double-click `index.html`. Browsers block the data file when a page is opened straight from disk. Run a small local server instead:
```bash
cd nbl-prep-hub
python -m http.server 8000
```
Then open http://localhost:8000.

## Update the content
- **Text:** edit the explanations, titles or flashcards in `data.json`.
  - `modules[n].slides[i].n` is the explanation for page `i + 1` of module `n`.
  - `rapid` and `selftests` hold the flashcards.
- **Images:** replace a file in `img/` with the same name. Images are 1280 × 720 JPEGs.

Commit and push; GitHub Pages republishes automatically.

## Privacy
Reading progress, flashcard scores, quiz scores, the AC date and the checklist are saved only in each visitor's own browser. They are stored in localStorage under the key `nblhub.v1`. Nothing is sent anywhere.

## Notes
- Fonts (Poppins and Inter) load from Google Fonts. Everything else is in this folder.
- Company and market figures come from public sources up to December 2026, and each page cites its sources. Refresh them before each new NBL cycle.
