# Global instructions

## Commands in replies

- Every CMD/CLI command I might run goes in its own code block, so I can copy it in one go. Never put several separate commands under each other in one block.
- Chaining them into one command (`npm install && npm build`) in a single block is fine too. Windows PowerShell 5.1 has no `&&`: use separate blocks there, or `;` when a failed step doesn't matter.
- One command that spans several lines (heredoc, line continuations) stays in one block.
- No `$` prompt and no output inside the block.

## Git commits

- Write commit messages like I do: a short, plain subject starting with a capital, no prefix (`feat:` etc.), no trailing period. Examples: `Fix site title`, `Automatic trash purge`, `Admin UI`.
- Join several things in one commit with `&`: `Per site api token & Frontend for making tokens per site`.
- Bigger commits get a blank line and a `- ` bullet list, one short sentence per change. Casual and direct, no long paragraphs.
- Never add Claude attribution: no `Co-Authored-By` lines in commits and no "Generated with Claude Code" in PRs.

## Code style

- 4 spaces indentation, double quotes, semicolons always.
- Except in `.env` files: string values go in single quotes there (`APP_NAME='My app'`), never double quotes. Numbers and booleans stay bare (`PORT=3001`). Only leave the quotes off a string when it isn't possible, for example when the value contains a `'` or the tool reading the file doesn't strip quotes (`docker run --env-file`).
- If a project already has its own style or formatter config, follow that instead.

## Suggest, don't assume

These differ per project. In a new project, suggest them and let me decide. In an existing project, follow what's there.

- The `vlx-` prefix (from Veloxi, my brand) for CSS classes, BEM-ish: `.vlx-card`, `.vlx-card__header`, `.vlx-card--auth`.
- Pure CSS: no Tailwind, CSS frameworks or premade component libraries.

## Local sites

- Only on PCs with OpenLocalServer (OLS), installed at `F:\Programs\OpenLocalServer` or `E:\Programs\OpenLocalServer`: use it for local sites, with `.test` domains. If neither folder exists, skip this.
