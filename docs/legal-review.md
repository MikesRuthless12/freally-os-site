# Legal review — the Freally OS website

Kept under the owner's rule *Always legal, always disclosed* (2026-11-30). Claude is not a lawyer: this records
what was checked, against which licence or rule, and what was done. Freally OS itself keeps its own register in
its repository (`freally-os`, `docs/legal-review.md`); this one is the website's, which until 2026-12-05 had none.

## The register (2026-12-05)

| What | Verdict | Why |
|---|---|---|
| The pages and their text (`index.html`, `features.html`, `documentation.html`, `changelog.html`, `src/`, `i18n/`, `search-index.js`, `site.json`, `ladder.json`) | cleared | the owner's own words and code, written with Claude at his direction; the changelog is built from Freally OS's own changelog |
| The site kit (`kit/`: its styles, scripts, strings and the drawings in `kit/art/`) | cleared | the fleet's own kit, made in Freally Bugs (`site-kit`) and synced here, never edited here |
| The typefaces (`kit/fonts/`: Inter, JetBrains Mono) | cleared | SIL Open Font License 1.1, each with its licence beside it (`OFL-Inter.txt`, `OFL-JetBrainsMono.txt`); served from this site, never from a font service |
| The pictures (`os-icon.png`, `apple-touch-icon.png`, `favicon*`, `kit/family/*.png`) | cleared | the owner's own Freally icons; the brand is kept out of the licence (`TRADEMARKS.md`, AGPL-3.0 § 7(e)) |
| Other products' names | cleared | none is used as a mark of this site's; plain factual mentions only |
| Visitors' data | cleared | the pages load nothing from any other site (each page's Content-Security-Policy allows only its own files); no tracker, no analytics, no cookie; the only outside links are to freallyproducts.com |
| Paid wording | cleared | free, forever: no paid tier, no subscription, no account. Checked 2026-12-05 in the English text at the tip (an English word scan: "private", "proprietary", "trial", "subscription", "licence key", "purchase", "pricing"); the other 17 languages are translations of the same strings, and were not scanned word by word |
| Hosting | cleared | GitHub Pages, through the fleet's publisher into freallyproducts.com's own repository; free, nothing to renew |

## The history (2026-12-05)

- **Read in full on 2026-12-05** (every commit GitHub holds: one branch, `main`, 16 commits; no tags, no releases, no
  Actions artifacts, no forks, no pull requests): no secret, key or key file; no media file; no sample-pack name; none
  of the names of MIDI Master's former roster; no paid wording at the tip.
- **The owner's personal address rewritten out, 2026-12-05, at his word** (his rule of that morning: only
  freallyproducts@gmail.com appears in any repository). The commits' author and committer address had been his
  GitHub account's personal one (30 entries); it is now freallyproducts@gmail.com. The files of every commit are
  unchanged; every commit id changed. The old history is kept as a verified bundle on the owner's PC
  (`_rewrite-backups\2026-12-05\address-scrub\`), never published, with a map from old ids to new. GitHub may keep the
  old commits reachable by their exact id for a while; nothing links to them.
- **Authorship:** every commit is the owner's, or Claude's at his direction; no outside contribution was ever merged.

## The licence: AGPL-3.0-only, with a commercial licence on request (2026-12-04)

- **What changed.** From 2026-12-04 the website's own code and text are under the GNU Affero General Public License,
  version 3 only (`LICENSE`). Versions published from 2026-12-01 until then stay GPL-3.0-only, as they were
  published. The author also offers a closed-source commercial licence on request (freallyproducts@gmail.com) for
  anyone who wants to keep their changes closed; the site itself stays free for everyone.
- **Who can relicense.** Only the copyright holder: every commit is the owner's or written by Claude at his direction.
- **Outside contributions.** None accepted without a contributor licence agreement (the commercial licence needs the
  author to hold the copyright of all of the code). There is no CLA yet.
- **AI-written code (an open question, disclosed).** Much of it was written by Claude (an AI) at the owner's
  direction. Copyright needs human authorship (the US Copyright Office's report of 29 January 2025; *Thaler v.
  Perlmutter*, D.C. Cir., March 2025); how far his own authorship reaches is unsettled. It bears on how far the AGPL
  or a commercial licence can be enforced, never on anyone's right to use the code.
- **Third-party parts** keep their own licences (the two typefaces, above); a commercial licence covers the
  author's own code only, and never the Freally names or icons (`TRADEMARKS.md`).
