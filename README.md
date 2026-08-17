# GridStat 2.0 — Offline High School Football Statistics

GridStat 2.0 is an offline-first, touch-oriented progressive web app prototype for high-school American football statistics. It is NFHS-oriented and designed for beginner sideline operators.

## What's new in 2.0

- Event-sourced game engine: statistics are derived from editable plays.
- Down / distance / line-to-gain state.
- Absolute field position with offense-aware yard-line labels.
- Drive creation, drive totals, drive ending reasons and drive analytics.
- Automatic replay/rebuild after edit, delete or undo so cross-category statistics stay synchronized.
- Beginner quick-entry buttons for run, completion, incomplete pass, interception, sack, fumble, punt, field goal, penalty, kickoff and return.
- Live scoreboard, field-position display and current-drive summary.
- Game box-score dashboard and player dashboard.
- Season accumulation is derived from all completed games rather than manually copied totals.
- Roster editing and offline Excel/CSV roster import.
- JSON full backup/restore and season CSV export.
- User-defined custom stat categories.
- Local persistence with no server or account.

## iPad deployment

1. Host this folder on an HTTPS static site. GitHub Pages, Cloudflare Pages, Netlify or any similar static host works.
2. Open the HTTPS address once on the iPad while connected.
3. Use Safari Share -> Add to Home Screen.
4. Launch GridStat from the Home Screen. The service worker caches the app shell for offline use.
5. Export a JSON backup after each game and before clearing Safari website data.

Opening index.html directly as a file is useful for development but does not provide full service-worker/PWA behavior in iPad Safari.

## Data model

Season -> Teams -> Games -> Drives -> Play events.

Every visible stat is calculated from play events. Editing a play rebuilds the game's state and derived statistics. This avoids stale totals after corrections.

## NFHS note

The app is designed around the categories taught by the NFHS football statistics curriculum/statistics manual, including rushing, passing, first downs, kickoffs/returns, fumbles, punts/returns, field goals, PATs, blocked kicks, safeties, tackles/sacks, penalties, touchdowns, total offense and all-purpose yardage. It is not an official NFHS product and should be checked against the current NFHS manual and the applicable state-association reporting rules before official submission.
