# STATUS — best-open-world-game-20261224-0000

Entry: **GRAVITY TAXI: The City Falls Sideways Every Dawn**
Prize $175, 50 places paid (1st $35). Deadline **2026-12-27T00:00:00Z**
(27 Dec 07:00 WIB). Next blind round cutoff 2026-12-25T12:00:00Z.
Max 10 submissions/day, 20 total; latest before deadline counts.

## Kit integrated (2026-12-25)
- Official kit extracted to `~/workspace/makefun-work/open-world-kit`.
- `vendor/makefun-game.ts` copied byte-for-byte from kit starter
  (sha256 dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129,
  verified identical both sides).
- `main.ts` rewritten: copies `game/` + `screenshots/` to `/output`
  (`MAKEFUN_OUTPUT_DIR` outside grader), writes `dossier.json` via
  `buildDossier` from `./vendor/makefun-game.ts` with kit scorer caps.
- Structure per brief: `game/index.html` single self-contained file
  (14.8 KB, zero network refs, well under caps), `README.md` with 3 live
  make.fun badges (tirtobono1-a11y/open-world-fresh), `LICENSE` MIT (OSI,
  SPDX declared), `screenshots/` (empty — see below).
- Revision pass in a separate message: mouse click drops a route pin
  (keyboard+mouse per brief), help text updated.

## Official check (kit CLI, 2026-12-25, no transcripts yet)
`node cli/makefun.mjs check --kit . --repo ~/workspace/makefun-work/open-world-fresh`
Result on pre-integration commit: **4 passed, 2 failed, 18 skipped,
5 checked at submission**.
- pass: competition_open, snapshot, license_osi, entrypoint.
- FAIL screenshot_caps: screenshots/ holds no image (need ≥3, ≤4,
  each ≤256 KiB, real browser renders, first = cover).
- FAIL transcripts_present: no bundle yet (parent bundles all sessions).
- entry_vendor advisory was against the old commit without vendor/;
  fixed by this integration commit — recheck after commit.
- `MAKEFUN_OUTPUT_DIR=/tmp/ow-out node main.ts` reaches buildDossier and
  refuses only on empty screenshots, as expected.

## Exact submit chain (parent, one chain)
1. Take 3–4 real screenshots in desktop Chrome (map+route, character+
   vehicle, landmark district, big map) into `screenshots/`, chmod 0644,
   commit; `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` writes
   dossier.json with no refusal.
2. Create public GitHub repo `tirtobono1-a11y/open-world-fresh` (created
   after 2026-12-24T00:00:00Z), push the single commit, verify remote;
   set About website to the bounty page + topic `makefun`;
   `git remote add origin https://github.com/tirtobono1-a11y/open-world-fresh`.
3. Link payout wallet on make.fun @tirto-bono if not linked
   (or `.makefun/owner.json` naming a linked wallet).
4. From top-level agent, bundle all sessions:
   `cd ~/workspace/makefun-work/open-world-kit && node cli/makefun.mjs bundle --repo ~/workspace/makefun-work/open-world-fresh --system-prompt <file> --effort <level> --out transcripts.tar.gz --redact "<personal detail>"`
5. Check to 0 FAIL:
   `node cli/makefun.mjs check --kit . --repo ~/workspace/makefun-work/open-world-fresh --transcripts transcripts.tar.gz`
   (fix thinking_revised with a real revision + rebundle if it FAILs).
6. Submit free:
   `node cli/makefun.mjs submit --competition best-open-world-game-20261224-0000 --repo-url https://github.com/tirtobono1-a11y/open-world-fresh --commit <sha> --title "GRAVITY TAXI: The City Falls Sideways Every Dawn" --bundle transcripts.tar.gz --keypair <wallet file>`
7. Verify stage/quota on make.fun; save claim code without displaying it.

No push, no submit, no fee paid by this builder.
