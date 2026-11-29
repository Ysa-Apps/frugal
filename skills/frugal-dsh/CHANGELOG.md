# Changelog

## 0.1.0 — 2026-11-05

Primera versión, adaptada de la skill `frugal` de Claude Code para DeepSeek Harness.

- `SKILL.md`: umbrales por porcentaje de ventana (25 / 45 / 70 %), cinco palancas ordenadas por
  impacto y reglas de lectura.
- `scripts/estado_contexto.py`: lee la proyección de sesión de DSH
  (`~/.dsh/storages/session_projcache/sessions/*.json`) y resume consumo, presión, desglose,
  tokens facturados y un veredicto.
- Decisión de diseño: el handover **no** es un archivo nuevo (`HANDOVER.md`); es el estado del
  proyecto (`ESTADO.md`) más la última entrada de la bitácora.
- Se descartó portar los hooks y `/compact` de la versión Claude: no existen en DSH.
