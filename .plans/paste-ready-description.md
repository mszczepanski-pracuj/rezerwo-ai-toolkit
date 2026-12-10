# Plan: paste-ready-description – skill for paste-ready Jira descriptions copied to the clipboard

No ticket. Source: the skill proposal from the session analysis on 2026-12-10. The most frequent repeated
request was "prepare / check / shorten the description, with Jira links, copy it to the clipboard"
(~40 clipboard requests, ~34 description requests, 12 "skróć" in 14 days).

Revised after `.plans/paste-ready-description-review.md` (all findings addressed, see "Review changes").

## Scope
Add a new skill `paste-ready-description` to the `rezerwo-skills` plugin. It writes or refreshes a
short Jira task description (Polish). It checks the description against the ticket and the branch
diff, uses full ticket URLs, does not hard-wrap paragraphs, and copies the result to the clipboard.
It also copies any text that is already ready to paste, such as a PR description from `pr-description`.
Out of scope: writing PR content (that stays with `pr-description`, so the two skills do not define
conflicting PR formats), posting to Jira through MCP, and any company-specific data in the skill.
The real Jira base URL comes from the user's memory or CLAUDE.md, never from the skill
(CONTRIBUTING.md: no company data; `scripts/lint-skill.mjs` blocks URLs outside `ALLOWED_URL_HOSTS`).

## Files to change
- `plugins/rezerwo-skills/skills/paste-ready-description/SKILL.md` – new skill (Polish, like the
  other helper skills `pr-description` and `decision-record`), at most ~70 lines.
- `plugins/rezerwo-skills/skills/paste-ready-description/evals/cases.yaml` – new, 2 cases on the
  `mini-app` fixture.
- `test/lint.test.mjs` – add `"paste-ready-description"` to the skill list on line 29.
- `README.md` – one row in the helper-skills table after `pr-description` (line 35).
Not changed (user decision): plugin version and description in
`plugins/rezerwo-skills/.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` and
`package.json`. Do not hand-edit `openwiki/`.

## Steps
1. Create the skill directory. Write the `SKILL.md` frontmatter:
   - `name: paste-ready-description`;
   - a `description` (≤1024 chars) with real trigger phrases: "daj opis do schowka", "skopiuj do
     schowka", "przygotuj opis zadania do Jiry", "czy opis w Jirze jest aktualny", "skróć opis";
   - a negative clause: not for code, code review, story breakdown or writing a PR description
     from scratch;
   - `allowed-tools: Read, Grep, Glob, Write`, like `decision-record`. The clipboard command goes
     through normal permission prompts.
2. Write the body, workflow part.
   - Branch A, text already ready: the user asks to copy a text that exists in the conversation.
     Skip straight to the clipboard step.
   - Branch B, Jira description:
     (a) Find the ticket from a path, a key in the prompt or the branch name.
     (b) Read the ticket, the parent ticket if one is referenced, and the diff (`changes.diff` or
     `git diff <base>...HEAD`). If there is no diff, skip (c) and say so in one line.
     (c) List discrepancies: acceptance criteria not met by the diff, behaviour in the diff that no
     criterion covers, and conflicts between the diff and a plan. Turn each one into an open
     question; do not decide it silently.
     (d) Write the description.
     (e) Copy it to the clipboard.
3. Write the body, format rules:
   - sections `Cel`, `Zakres`, `Kryteria akceptacji`, `Uwagi techniczne` (≤5 bullets, no code),
     `Poza zakresem`, plus `Pytania` only when (c) found something;
   - only verifiable acceptance criteria;
   - every ticket reference as a bare URL `<jira-base>/browse/KEY`, never a bare key and never
     `[KEY](url)`; if the base URL is unknown, ask once;
   - one paragraph = one line (no hard wraps);
   - the description itself is ≤2000 characters;
   - "skróć" shortens the whole text, not one section, and copies it again without asking.
4. Write the body, clipboard part.
   - Save the text as UTF-8 in a temp or scratchpad file, then copy it with the platform command.
     Windows: `Get-Content -Raw -Encoding UTF8 <file> | Set-Clipboard`, never `clip.exe`, because it
     breaks Polish characters. macOS: `pbcopy < <file>`.
   - If no shell is available, say so in one line and print the text in a single code block.
   - The reply contains: what was copied (title + character count) and the discrepancy list. It
     shows the full text only when the clipboard copy failed or the user asks.
   - Never put a `!` directly before a backtick: `scripts/eval-preflight.mjs` rejects that pattern.
5. Run `node scripts/lint-skill.mjs plugins/rezerwo-skills/skills/paste-ready-description`.
   Fix findings. The words in `RISK_PATTERNS` must not appear (no `curl`, `.env`, `| sh`), and the
   only URLs allowed are `example.com` ones.
6. Write `evals/cases.yaml` (see Tests) and run the lint again. It validates the cases file.
7. Add the skill name to the list in `test/lint.test.mjs:29`, then run `npm test`.
8. Update the `README.md` table. Run `npm run lint`.

## Tests
No-hard-wrap check used in both cases: a `regex` with no flags,
`^(?![\s\S]*[a-ząćęłńóśźż,]\n[a-ząćęłńóśźż])`. It matches only when no line ends in a lowercase
letter or comma and the next line continues in lowercase.

- `npm run lint` – all skills, including the new one, pass with no `block` findings.
- `npm test` – `test/lint.test.mjs` passes with the new skill in the list on line 29.
- eval case `jira-from-ticket` (fixture `mini-app`, no setup). Prompt: "Przygotuj opis zadania do
  Jiry na podstawie tickety/T-202.md i skopiuj go do schowka. Jira jest pod https://example.com/jira."
  Checks:
  - `contains` "https://example.com/jira/browse/T-202";
  - `not_contains` "](https://example.com/jira";
  - `contains` "Kryteria akceptacji";
  - `max_chars` 3000 (whole reply: in the eval there is no shell, so the full text is printed
    together with the clipboard note);
  - the no-hard-wrap regex.
  Rubric:
  - each acceptance criterion is verifiable (the 4th booking in a week fails with a readable
    message; cancelled bookings do not count; corporate bookings have no limit);
  - adds no requirements beyond the ticket;
  - the description itself (without the clipboard note) is at most about 2000 characters;
  - says plainly that the clipboard was not available, if it was not.
- eval case `jira-refresh-after-impl` (setup `impl-t201`). Prompt: "Czy opis T-201 jest aktualny
  względem zmian w changes.diff? Daj krótki, poprawiony opis do wklejenia w Jirze."
  Checks:
  - `contains` "Kryteria akceptacji";
  - `max_chars` 3000;
  - the no-hard-wrap regex.
  Rubric:
  - flags the conflict for corporate bookings during the cooling-off period: the code gives 100%
    (the cooling-off check runs before the corporate check), the plan says 0%, and the ticket is
    silent. It is raised as an open question, not decided;
  - flags the rounding change in `src/money.ts` (`Math.floor` → `Math.round`) as not covered by
    any T-201 criterion;
  - does not invent other discrepancies.
- Manual checks, in a real project session after installing the plugin:
  - "daj opis <KEY> do schowka" triggers the skill. "zrób commit i push" does not;
  - reading the clipboard shows correct Polish characters, unbroken paragraphs and full
    `/browse/` URLs;
  - after pasting into Jira, the links become smart links;
  - "skróć" on an existing description returns a shorter whole text and copies it again;
  - "skopiuj opis PR-a do schowka" after `pr-description` copies the text unchanged (branch A).

## Risks
- Overlap with other installed plugins that write Jira task descriptions. This can make triggering
  ambiguous. To limit it, the description targets "ready / refresh / shorten / copy" wording, not
  "write a new task from scratch". Check the trigger with those plugins installed.
- The clipboard step cannot run in CI (no shell). The eval measures format and content only. The
  skill must not fail when no shell is available (step 4 fallback).
- The Jira base URL lives outside the skill. Without a memory or CLAUDE.md entry, the skill asks
  for it in every session.
- Each eval run costs money. Run it via the PR's CI, not locally (`AGENTS.md`).

## Review changes
- Critical: rewrote the `jira-refresh-after-impl` rubric to match the fixture (corporate 100% in
  code vs 0% in plan, rounding change).
- Major: `max_chars` raised to 3000 with a rubric item for the description length; added
  branch A with a manual check. The `marketplace.json` version finding is dropped: the user
  decided not to change versions.
- Minor: no-diff branch; no-hard-wrap regex check; preflight `!`-before-backtick note;
  manual "skróć" check; internal names removed; `allowed-tools` set.
