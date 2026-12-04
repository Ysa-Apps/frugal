# Changelog

## 0.3.2 — frugal (Claude) 0.2.8: tema nuevo → chat nuevo
- Pasado el umbral, y ya dado el aviso, cada mensaje nuevo del usuario lleva una línea solo para Claude (~110
  tokens; el usuario no ve nada): si el mensaje empieza una tarea nueva sin relación, Claude no la empieza ahí;
  dice en una frase que costará menos en un chat nuevo y deja el pedido listo para pegar. Una pregunta corta sin
  herramientas se responde ahí. Si sigue con la misma tarea (o es «guardar»), Claude continúa sin mencionarlo.
  No se añade en los avisos de sesiones laterales.
- Por qué: en la auditoría de 60 días (49 sesiones), el 62 % del contexto leído en las sesiones avisadas ocurrió
  después del primer aviso, casi todo con temas nuevos en el mismo chat. Ahorro estimado: ~11 % del total.

## 0.3.1 — skill de Claude al día (frugal 0.2.7)
- Publica en el repo los cambios 0.2.2 a 0.2.7 de `skills/frugal/`, que hasta ahora solo estaban en la copia
  instalada (`~/.claude/skills/frugal`). También actualiza `tests/test_frugal.py`.
- Sin cambios en `skills/frugal-dsh/`.

### 0.2.7
- Warnings in plain words: the user sees a short notice with a title, one line on why and "What do I do?
  Type **save**" (Spanish: **guardar**). No commands, no "tokens", no HANDOVER.md, nothing to copy. The
  technical steps (run `handover --write`, fill it in, keep the rule) go to Claude only, and Claude does them
  when the user types the word.
- After saving, Claude ends with "Your progress is saved: open a new chat and type *Continue where we left
  off*" (Spanish: *Sigue donde quedamos*). SessionStart tells every new session what that phrase and the save
  word mean, so they work in any chat.
- Times read as words ("3 days", "4 hours") instead of "3 d" / "4 h". No more "/clear" in the notices.
- `handover --write` uses the session's language (`--lang`) instead of always Spanish; 12 unused Spanish
  strings removed.

### 0.2.6
- "Handover already written" no longer fires for another session's HANDOVER.md: only Claude's own tool calls
  count (running `frugal.py handover --write`, or Write/Edit on HANDOVER.md). The SessionStart hook and the
  warnings put the words `handover --write` in every transcript, so the old text search always matched.
- `status` reads the warning state saved since 0.2.4 (it read it as a number, so it always said "no warning is
  recorded yet" and told you to reopen Claude Code). It now says whether the threshold notice or the last notice
  was already given.
- `audit` adds each session's subagent logs (`<session>/subagents/*.jsonl`) to that session's cost and tool
  volume; before, their spend was not counted. Context figures stay the parent's own.
- `audit` counts a re-load only after 1 h idle, the same as the pause warning (it used 5 min, while the cache
  lasts 1 h, so normal growth was counted as re-loads).
- `__version__` is 0.2.6 again in step with this file (it had stayed at 0.2.2).

### 0.2.5
- `doctor` counts files a CLAUDE.md imports with `@path` (up to 5 hops, relative to the importing file) in what
  loads on every session, and warns when one is too big. Before, a CLAUDE.md with only `@AGENTS.md` looked almost
  empty. Code, HTML comments and words like `@someone` are not imports; a file imported twice counts once.

### 0.2.4
- Coordinator sessions: when a session started 3+ side sessions and passes the threshold, one notice says it
  re-loads everything each time one of them finishes, and gives a handover to paste (with the list of side
  sessions) so the results are checked from a new chat.
- Two warning levels only: one at the threshold and a "last notice" 100k later, then silence (was every +25k).
- Pause warning at most twice per session, and never on a side-session wake-up; it now gives the paste text.
- The pasted text runs `handover --write`, so every handover carries the "Rule for the next session".
- "Handover already written" fires only when this session wrote HANDOVER.md (another session's file used to trigger it).
- SessionStart always adds the one-task-per-session rule.

### 0.2.3
- `handover --write` opens with a "Rule for the next session" block: new chat, the next step (or what the user asks first; one task only), then a new
  handover and another new chat; plus a "why" line with the peak context and re-loads of the session that
  wrote it (shown when it passed 100k or was re-loaded after a pause).
- SessionStart: when a recent handover exists, it also reminds "one task per session".

### 0.2.2
- The prompt hook warns again every +25k tokens (was +50k), so a skipped warning comes back sooner.
- The warning adds: if the next request is a different task, skip the handover and just /clear.
- Pause warning: a prompt sent to a session over 100k after more than 1 hour idle (expired cache, so the
  whole context was re-loaded at full price) suggests a new chat, or a handover before the next break.
- Handover reminder: when HANDOVER.md was written during this session and the conversation goes on above
  the threshold, the hook says once "the handover is ready, type /clear".
- `doctor` measures what the latest session really loaded: context at the first reply, the skill list split
  by plugin (plugins were not counted before), standby tool names and connector instructions; it flags a
  plugin whose skill descriptions cost more than ~1.5k tokens per message.
- `audit` shows each session's start context and its re-loads after a pause, adds both to `--json`, and
  warns when re-loads are 10% or more of the cost.
- `status` reports the `--threshold` the installed prompt hook really uses (it showed 150k when the
  hook ran at 120k).

## 0.3.0 — variante DeepSeek Harness
- Nuevo `skills/frugal-dsh/`: adaptación para DSH (skill `frugal` 0.1.0).
- Mide con la proyección de sesión del harness (`~/.dsh/storages/session_projcache/`) en vez de hooks.
- No hay `/compact` equivalente: el traspaso es `ESTADO.md` + bitácora del proyecto.
- Sin cambios en `skills/frugal/` (Claude).
## 0.2.1
- `--lang` now works before or after the subcommand (`frugal.py doctor --lang es` used to fail).
- `doctor`, stale paths: the `frugal-ignore` marker inside an HTML comment now works (comments were
  removed before the marker was checked). Fewer false alarms: a bare file name counts as present when
  it exists anywhere in the project, and any path counts as present when it exists on another local
  git branch (one CLAUDE.md shared by several release branches). The warning says how to silence a
  path cited on purpose.

## 0.2.0 (beta)
- Automatic mode: `init-config --hooks` installs three hooks (dry run first, backup on apply):
  - UserPromptSubmit: when the context passes 150k tokens (`--threshold` / `FRUGAL_THRESHOLD`),
    Claude ends its reply with a short notice and a copy-paste handover prompt. Repeats only
    after +50k more.
  - PreCompact: saves the objective project state to `.frugal/STATE.md` (git-ignored).
  - SessionStart: a one-line reading rule on every fresh session (grep first, read ranges, do not
    re-read files, trim command output) plus a line when a fresh HANDOVER.md exists.
  - The 150k notice now says to do it right away instead of finishing the task first.
- `status`: shows the latest session's context, whether the hooks are installed, the last warning and a plain verdict.
- `audit`: new columns for average context per message.
- Hooks never raise and never block the session.
- Handover template gains an "Outside the repo" section (tools living in temp folders).
- `doctor`: lines containing `frugal-ignore` are skipped by the stale-path check.

## 0.1.0 (beta)
- `doctor`: static check of what loads on every session (CLAUDE.md, unscoped rules,
  skills, MCP servers, missing deny rules, stale paths, HANDOVER.md in .gitignore).
- `audit`: ranks sessions, tools and single results by context cost; reports peak context.
- `handover`: prints project state or writes/appends HANDOVER.md; keeps it out of git.
- `init-config`: detects the technology, proposes read-deny rules, dry run by default,
  merges into existing settings with a backup.
- English and Spanish output (`--lang`). Python 3.8+, standard library only.
- Differences from the original: logs are always read as UTF-8 (the platform default
  encoding can corrupt them on Windows), and project log folders are found by replacing every
  non-alphanumeric character with a hyphen, which also covers Windows drive letters
  (to be confirmed on a real Windows install: see MANUAL_CHECKS.md).
