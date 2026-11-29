# frugal (DeepSeek Harness)

Ahorro de contexto y tokens para sesiones de [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (DSH).

Es la misma idea que la skill `frugal` de Claude Code —medir el contexto, trabajar en modo barato,
y no perder el hilo al cambiar de sesión— reescrita para lo que DSH sí tiene: la proyección de sesión
en disco, subagentes y el selector de effort.

## Qué trae

| Pieza | Qué hace |
|---|---|
| `SKILL.md` | umbrales por % de ventana, palancas ordenadas por impacto y reglas de lectura |
| `scripts/estado_contexto.py` | lee la proyección de la sesión y resume consumo, presión, desglose y tokens facturados |

## Instalación

```bash
git clone <este-repo> ~/.dsh/skills/frugal
```

O copia la carpeta a `~/.dsh/skills/frugal`. DSH escanea `~/.dsh/skills` y `~/.agents/skills`
(y las carpetas del proyecto: `.dsh/skills`, `.agents/skills`).

## Uso

```bash
python ~/.dsh/skills/frugal/scripts/estado_contexto.py
```

```
Sesión   : session-d6965694… · Plan de contenido IG
Ventana  : 1,048,576 tokens
Consumo  : 158.801 (15 %)   presión: 193.888 (18 %)
Desglose : sistema 1.448 · herramientas 7.364 · mensajes 157.353
Facturado: input 126.178 · output 74.500 · caché 8.369.792
Turnos   : 7 · pasos: 79
Veredicto: normal (<25 %): no hace falta hacer nada
```

Opciones: `--json` (objeto crudo), `--file RUTA` (una sesión concreta).
Solo lectura: no escribe ni modifica nada.

## Por qué no es un port literal

La `frugal` original engancha hooks de Claude Code, `/compact` y `settings.json`. Nada de eso existe
en DSH, así que aquí el equivalente es distinto:

| Claude Code | DSH |
|---|---|
| hook que avisa al pasar 150 k | leer la proyección de sesión y aplicar umbrales |
| `/compact` con foco | sesión nueva + `ESTADO.md` + bitácora |
| `HANDOVER.md` | el estado del proyecto ya hace de handover |
| `doctor` / `audit` | `estado_contexto.py` (una sola fuente de verdad: el disco) |

## Requisitos

Python 3.9+ (solo biblioteca estándar). DSH con la proyección de sesión activada (por defecto).

## Roadmap

- [ ] `--history`: serie temporal de consumo por turno.
- [ ] Aviso automático por encima del umbral (si DSH expone hooks).
- [ ] Comparar dos sesiones (`--diff`).

## Licencia

MIT.
