# Phone Menace joke feed

The content feed for the Phone Menace app, served by GitHub Pages at:

https://scottocs11.github.io/phonemenace-feed/feed.json

It is **content only, never code**: jokes, events, extra buildings, hobbies, names and main
character types. Apps check it about once a day, validate it, and ignore it if anything is wrong,
keeping the last good copy.

## How to update

Don't edit this repo by hand. The source of truth is `content-feed/feed.json` in the app repo:

1. Edit `content-feed/feed.json` in the app repo.
2. Run `npm run feed:check` there to validate it.
3. Run `npm run feed:publish -- "Add Halloween jokes"` to validate, copy it here, commit and push.

## What goes in it

- `templates`: lines added to a pool (same `id` appends; `"mode": "replace"` replaces).
  Slots in `[BRACKETS]` are filled in by the app, for example `[TOWN]`, `[NAME]`, `[DISASTER]`,
  `[MAIN_NAME]`, `[MAIN_TITLE]`, `[HOUSEGUEST_NAME]`. A line using a slot the app doesn't have
  is skipped. Write disasters and list items in lowercase ("a goose"); all-caps lines are headlines.
  Add `"lang": "es"` to a line for other languages (untagged lines are English).
- `events`: dated events (`YYYY-MM-DD`, or `MM-DD` with `repeatsYearly`). Templates inside an
  event only appear while it's on. Optional `visitor`, `challenge`, `modifiers`, `newspaperMode`.
- `data`: extra list items, e.g. `ghostTown.buildings`, `houseguest.hobbies`, `main.types`.
- `reactions`: characters reacting to each other's moments.
- `names`: extra preset names for the town or a character.
- `minAppVersion`: apps older than this ignore the whole feed.
