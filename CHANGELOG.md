# Changelog

## 1.3.0, and earthspoken-lite 1.2.0 (2026-12-02)

- Say less, hide nothing that matters: Claude rereads each message once before sending and cuts what you don't need. The important part comes first. Risks, blockers and decisions are never cut. Longer answers only when you ask it to explain.
- Decisions from you come first: anything you must decide or do goes at the top. While Claude is waiting on your answer, it sends nothing else, even when helper agents or other sessions report. It holds their news until you answer, unless the news changes the decision itself.
- Progress report: "Decisions needed from you" is now the first section.
- Helper agents keep their final reports short and put decisions first.

## earthspoken-lite 1.1.1 (2026-11-17)

- Removed the `icon` field from `plugin.json`. Strict validation in CI rejected it as an unknown field. The icon still ships at `.claude-plugin/icon.png`, where the directory finds it.

## 1.2.0, and earthspoken-lite 1.1.0 (2026-11-17)

- New `focus` skill (`/earthspoken:focus`): keeps one main goal in view, parks side tasks on a Parked list instead of chasing or dropping them, and returns to the main goal after every detour. Nothing is discarded; you decide what gets dropped.
- Work spread across chats: with your OK, keeps the main goal, current step and Parked list in `FOCUS.md` so the next chat starts from the same place.
- Rules and helper agents: helpers stay on their given task and report side issues as parked items.
- Progress report starts with the main goal and adds a Parked section.

## earthspoken-lite 1.0.0 (2026-11-17)

- New skills-only edition in `plugins/earthspoken-lite`, for the Claude directory, which accepts hooks only from Verified organizations.
- The plain-language rules are a `plain-language` skill instead of a session-start hook. Helper-agent rules are part of that skill.
- Same `progress` skill, run as `/earthspoken-lite:progress`.
- Adds a listing icon. The full `earthspoken` plugin is unchanged.

## 1.1.0 (2026-11-17)

- Rules now work for developers too, not only product owners. Standard terms like PR, CI and API are no longer explained.
- Keeps IDs you and your project already use, and follows your repo's branch and commit conventions.
- Quotes errors, commands and file paths exactly. Replies in your language.
- Your own CLAUDE.md or style plugin wins on tone. Clear names and risks or blockers always stay.
- Helper agents now get a short version of the rules through a new `SubagentStart` hook.
- Progress report: shows how each item was verified, adds a Risks section, keeps small updates to two to four lines, and supports a focus area (`/earthspoken:progress checkout`).
- The report no longer triggers on "update the dependency" or "summarise this file".
- `/progress` command merged into the `progress` skill. Run it as `/earthspoken:progress`.
- Rules cut from about 420 words to about 280, so they cost fewer tokens each session.
- README: corrected the command name, the team install steps and the privacy note. Added Try it, Update, and Pause or remove sections.
- Added homepage, repository and description fields, a validation workflow, and trigger test cases.

## 1.0.0 (2026-11-17)

- First release: plain-language naming rules, progress report skill, `/progress` command.
