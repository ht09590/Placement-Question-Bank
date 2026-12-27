# The DSE Interview Bank

A question bank and practice trainer for Delhi School of Economics placement
interviews in credit, data, risk, analytics and consulting roles.

Compiled by Abhinav Alok and Hardik Tomar.

4,584 past questions from DSE interview transcripts and question sheets,
de-duplicated and ranked by how often each one came up, with 2,392 of them
attached to a worked answer. Plus case frameworks, worked guesstimates,
puzzles, SQL drills, company briefs and a timed drill.

## What is here

Three files. No backend, no build step, no dependencies.

| File | What it is |
|---|---|
| `index.html` | the whole app |
| `content.json` | answers, cases, guesstimates, puzzles, SQL, companies, prompts |
| `bank.json` | the full question bank |

## Putting it on GitHub Pages

1. Create a new **public** repository on GitHub. Call it whatever you like,
   for example `dse-interview-bank`.
2. Upload `index.html`, `content.json`, `bank.json` and this `README.md` to
   the root of the repository. The web uploader at **Add file, Upload files**
   handles all of them in one go.
3. Go to **Settings, Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*,
   **Branch** to `main` and the folder to `/ (root)`. Save.
5. Wait about a minute, then open
   `https://<your-username>.github.io/<repository-name>/`.

The page loads the two JSON files with `fetch()`, so it has to be served over
http or https. Opening `index.html` straight off your disk will show an empty
page. If you need a single file you can email or open locally, use the
standalone build instead.

### Updating it later

Replace the changed file through **Add file, Upload files** and commit. Pages
redeploys by itself within a minute. A hard refresh (Ctrl+Shift+R, or Cmd+Shift+R
on a Mac) clears the cached copy in your browser.

## Other free hosts

Cloudflare Pages and Netlify both work the same way: connect the repository, set
the build command to none and the output directory to the repository root.
Cloudflare Pages allows commercial use and has no bandwidth cap, which GitHub
Pages does not.

## A note on the answers

Nothing here is authoritative. Cross-check anything you are going to say in an
interview against a textbook, your own notes and at least one other source.
