# Morning Circuit

A cozy, mobile-friendly corkboard for your daily puzzles, with 56 games, optional scores, a separate Scorebook, and private cross-device synchronization.

**Current release:** `v2.3.2`  
**Website:** https://cleanfel.github.io/MorningCircuit/  
**Version history:** [CHANGELOG.md](CHANGELOG.md)

## Deploying to GitHub Pages

1. Open the `cleanfel/MorningCircuit` GitHub repository.
2. Upload the contents of this ZIP to the **repository root**, replacing matching files such as `index.html`. Keep `assets/` and `manifest.webmanifest` in their existing locations.
3. Commit the changes. GitHub Pages will republish from the configured branch.
4. Reopen the site on desktop and mobile. You may need to close and reopen the phone's Home Screen app to load the new version.

The root `favicon.ico` and `assets/favicon-32.png` support browser tabs and bookmarks. Database migrations are separate from the GitHub Pages files; this UI cleanup needs no migration.

## Daily use

- **Play:** Opens the linked game. **Done:** Marks it complete; an optional score can be added afterward. Desk Settings also offers optional **Complete on Play**, disabled by default.
- **Skip for Today:** Temporarily sets a game aside without counting it as completed.
- **Search:** Finds a game within the board; press `/` to focus search on desktop.
- **Show Unfinished / Show All:** Controls visibility without deleting history.
- **Scorebook:** Shows score history, comparable averages, trends, and activity.
- **Arrange Games:** Open the gear in the sticky header, then choose **Arrange games** at the bottom of Desk Settings; the dialog closes automatically and jumps to the organizer. Hidden results remain saved.
- **Desk Settings:** Tap the gear beside Stats and the account button. Light, Dark, or System appearance, compact notes, Complete on Play, adjustable-on/off desk sounds, and Reduce Motion all live in a small, dismissible dialog. Close it with ×, Escape, or by tapping the backdrop.
- **App and browser icons:** Matching daytime and nighttime variants are available; iOS may cache an icon installed before a theme change.

## Accounts and data

The static website is hosted by GitHub Pages. Supabase handles account authentication and synced account data. Guest use is supported through local browser storage. Completed and skipped statuses begin fresh each day based on the device's local date.

Never commit a Supabase database password, service role key, or secret API key. The site's publishable browser key is intentionally public; account data must remain protected by Supabase Row Level Security policies.

## Scoring

All 56 games have a scoring definition: guided input, multi-part result, or completion-only. Score input is optional, and the Scorebook averages comparable results. Add further scoring formats or update maxima using the `SCORE_TYPES` registry in `index.html`.

The Parseword guided field records solve time plus optional assists/hints; past time-only entries remain valid.

## Recently added games

- **Farflung** — https://farflung.game/ — guided points out of 500, placed after Globle.
- **Kabloom** — https://kabloom.io/ — guided correct questions out of 7, placed after Jeopardium.

Previously customized circuits automatically include these games in the appropriate section without resetting existing choices.

## Interface details

- **Compact notes:** The Done check expands across available room while keeping the same button height as Play, Skip, and Edit.
- **Desk Sounds:** The stamp and pencil sounds have a slightly stronger, brief volume envelope. Toggle sounds in Desk Settings.
