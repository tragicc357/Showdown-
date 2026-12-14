# Math Dive — handoff brief

Paste this whole file into the AI that will continue the project, and attach `index.html`.

## What it is

Math Dive is a homework helper game for two kids: one in 6th grade and one in 10th grade. A kid photographs a math problem (or types it). An AI reads it and breaks the solution into 3–6 steps. The game turns those steps into a deep-sea dive. Each step is one level deeper: the kid picks the right next move from four answer tiles, wrong picks cost oxygen and show a hint, and the treasure at the bottom shows the final answer plus a bonus practice problem. The goal is understanding each step, not just getting the answer.

## Goal for the next phase

**Host it publicly so the kids can use it with a plain link: no Claude, ChatGPT or other accounts.** They use an Android phone, an iPad and similar devices.

**Hard requirement: it must cost $0.** No paid plans and no card on file that could be charged. Only the parent sets anything up, and the kids never sign in.

Plan:
1. **Static site on GitHub Pages** (free): `index.html` as-is (a single self-contained file).
2. **A small backend relay on a free tier** (a Cloudflare Worker is a good fit) that holds an AI API key as a secret and forwards requests to a vision-capable model. **The key must never appear in `index.html`.**
3. **Pick an AI provider with a genuinely free tier that reads images.** Check current terms before choosing: options worth checking include Cloudflare Workers AI's free daily allowance (no separate key needed inside a Worker) and Google's Gemini API free tier. Prefer one where going over the free quota just returns an error instead of charging. Check whether the free tier uses submitted data for training, since the photos are kids' homework.
4. When the free quota runs out, the page should show a friendly "Out of free dives for today, try again tomorrow" message. The relay should return 429 so the page already handles it, and the sample dives keep working.
5. Set `AI_ENDPOINT` near the bottom of `index.html` to the relay's URL.

## The backend contract (already wired in index.html)

```
POST {AI_ENDPOINT}
Content-Type: application/json
{ "prompt": "<full instructions>", "image": "data:image/jpeg;base64,..." }   // image is optional

200 -> { "text": "<the model's raw reply>" }
429 -> rate limited (the page shows a 'wait a minute' message)
other non-200 -> generic error message
```

The page builds every prompt itself (see `promptFor()` and `another()` in the script). The relay should:
- Send `prompt` as the user message. If `image` is present, attach it as an image input.
- Return the model's text unchanged. The page pulls the JSON out of it itself.
- Add CORS headers for the GitHub Pages origin, and answer `OPTIONS` preflight requests.
- **Stay inside the free quota:** allow only the site's origin, cap request size (photos are already shrunk to ≤1600px JPEG on the device, roughly 300 KB), and rate-limit per IP (e.g. 30 requests per hour). Never enable billing on the provider account.
- Use a model that reads images well and is accurate at math. Problem-reading accuracy matters more than speed.

### What the main prompt asks the model to return

```json
{"ok":true,"problem":"...","topic":"...","bigIdea":"...",
 "steps":[{"title":"","question":"","choices":["","","",""],"answer":0,"hint":"","why":""}],
 "finalAnswer":"...","bonus":{"question":"","choices":["","","",""],"answer":0,"why":""}}
```
or `{"ok":false,"message":"..."}` when the photo has no readable problem. Math is written as LaTeX inside `\( ... \)` and rendered with KaTeX (loaded from cdnjs). The page shuffles the answer choices itself.

## How the page is built (so you don't break it)

- **One file** with no build step: plain HTML, CSS and JS. Loads Google Font Rubik and KaTeX 0.16.9 from CDNs.
- **Screens:** start (pick player → scan or type) → confirm photo + problem number → loading → intro (big idea) → one screen per step → treasure (score + bonus).
- **Players:** two editable profiles (name + grade 6–12). Grade is passed into the prompt so explanations fit the kid's level. Pearls and solved counts are saved in `localStorage` (per device).
- **Game mechanics:** 3 pearls for a first-try step, 1 after a miss, +5 for the bonus. Three oxygen bars; running out reveals the step and refills, so a kid can never fail a dive. Streak counter for first-try answers. Keyboard: A–D / 1–4 to answer, Enter to continue.
- **Sound:** short WebAudio tones, with a mute toggle.
- **Look:** dark deep-sea theme (`--abyss #04161e`, `--sea #0a3443`, aqua `--glow #5ee6d0`, coral `--coral #ff5a5f`, sand `#ffe2b0`). A submarine descends a side panel (desktop) or top band (phone) as levels are cleared. Built for teens: game-like, not babyish.
- **Safety:** all AI text goes into the page with `textContent`, never `innerHTML`, then KaTeX renders the math. Keep it that way.
- **Sample dives:** `DEMO6` (fractions) and `DEMO10` (factoring) work with no backend.

## Ideas the parent may want next
- Names for each kid and a weekly pearl leaderboard (would need shared storage, e.g. the same Worker with KV).
- More built-in practice dives per grade, so the app is useful offline.
- Install to home screen (add a web app manifest and icons).

## Deploy checklist
1. Create a GitHub repo, add `index.html`, enable **Settings → Pages** (deploy from the main branch, root folder). The site appears at `https://<user>.github.io/<repo>/`.
2. Create the Worker, store the API key as a secret (`wrangler secret put ...` or the dashboard), and restrict CORS to the Pages URL.
3. Put the Worker URL in `AI_ENDPOINT` and commit.
4. Test: the sample problem, a typed problem, a phone photo, then a blurry photo (it should show the friendly "couldn't read that" screen).
