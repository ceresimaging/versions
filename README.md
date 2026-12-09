# versions

Version checks for various apps.

Each app reads one JSON file from this repo's `master` branch over `raw.githubusercontent.com`.
There is no deploy step: **a merge to `master` reaches every device within its poll interval.**

## `avian.json`, `customer-facing-app-mobile.json`, `pegasus.json`

`production[]` is the list of versions allowed to run. A client whose own version is **not** in the
list raises a blocking force-upgrade dialog that cannot be dismissed.

**For avian, do not remove a version that is still installed in the field.** The force-upgrade dialog
covers the side nav, which is the only route to the button that uploads the Cordova app's offline
queue — markers and photos saved while offline are lost if a user cannot reach it. The usual
"keep only the current and new version" tidy-up is unsafe until the legacy app is retired.

## `avian-sunset.json`

Drives the in-app retirement notice in **Ceres AI (Legacy)** (the avian Cordova app). Edited by
whoever runs the avian release.

Deliberately separate from `avian.json`: the force-upgrade getter reads `production[]` without a
guard, so a copy edit here must never be able to break it.

**Every stage reads this one file** — there is no staging copy, because a second file would have to
repeat this one on every day except a rehearsal and nothing here would verify that it did. The
consequence: **rehearse a phase flip before the notice is live in production.** Once it is live,
every edit is visible to customers within the poll interval, so there is no safe surface left to
test on.

| Field | Meaning |
|---|---|
| `phase` | `off` (renders nothing — this is the kill switch) \| `notice` \| `reminder` \| `final`. Authoritative; anything unrecognised reads as `off`. |
| `cutoffDate` | `YYYY-MM-DD`. Optional, and absent while `phase` is `notice` — that message names no date. Added with the `reminder` flip. Past it, the client escalates to `final` on its own, so a forgotten flip cannot leave the app in reminder mode. |
| `storeLinks` | `ios` / `android` links to the replacement app. Overrides what the binary ships with, so a wrong link is fixable without a store release. |
| `copy` | Optional per-locale `{ title, body }` for `en`, `es`, `pt`. Absent — the normal case — falls back to the strings bundled in the app. |

Unknown keys are ignored. The schema is additive-only: never remove or rename a field a shipped
build reads.

### Dates

| Date | Change |
|---|---|
| on store approval | `phase` → `notice` |
| 2027-01-12 | `phase` → `reminder`, add `cutoffDate` (AVIAN-2660) |
| 2027-01-26 | `phase` → `final` (AVIAN-2660) |

To turn the notice off at any point, set `phase` back to `off`. That is the rollback — it needs no
app release.
