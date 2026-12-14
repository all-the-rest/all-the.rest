# all-the.rest

- Hier nur projektweite Regeln. Entscheidungen, Begründungen, Messwerte und Historie in `docs/`, `features/` oder Projektdoku; offene Punkte in `Agents.todo.md`, Erledigtes in die Git-Historie.
- Verzeichnisregeln in die dortige `AGENTS.md` (beim Lesen einer Datei geladen).
- Pläne unter `docs/plans/` beginnen mit `**Status:** Plan | In Arbeit | Done | Empfehlung, nicht implementiert`.

## Entwicklung

- Projektlinks nur in `projects` in `src/pages/index.astro` pflegen (`title`, `description`, `href`, `badge`).
- Astro 7, Tailwind 4 und daisyUI 5: Theme in `src/styles/global.css`.
- Node laut `.nvmrc`, pnpm laut `packageManager`. `pnpm install`, `pnpm dev`, `pnpm build` (Astro-Check + Build nach `dist/`), `pnpm preview`. Keine separate Testsuite.
- Vor jedem Commit und in CI: `ratchet check` (Preset `agent-rules`).

## Veröffentlichung

- Für GitHub Pages die Trigger in `.github/workflows/deploy.yml` beachten.
- Manuelles VPS-Deployment nur auf Auftrag: `pnpm run deploy` baut und synchronisiert über `sync.sh`.
- GNU-rsync verwenden (`RSYNC_BIN`), nicht macOS-openrsync oder scp. Ziel, Lösch- und Rechteoptionen in `sync.sh` prüfen: `--delete` entfernt auch veraltete Assets.
