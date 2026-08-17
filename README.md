# agent-skills

Colección de skills personales para [Claude Code](https://docs.claude.com/en/docs/claude-code).

## Estructura

```
agent-skills/
└── <nombre-del-skill>/
    └── SKILL.md
```

Cada skill vive en su propia carpeta en la raíz del repo, con un `SKILL.md` que define cuándo y cómo se activa (frontmatter `name` + `description`) seguido de las instrucciones en markdown.

## Instalación

Para usar un skill de este repo, copiá su carpeta a:

- `~/.claude/skills/` para que esté disponible en todos tus proyectos, o
- `.claude/skills/` dentro de un proyecto puntual.

```bash
cp -r no-edit-code ~/.claude/skills/
```

## Skills disponibles

### `no-edit-code`

Convierte cualquier pregunta sobre código (bugs, features, refactors, "cómo hago...") en una propuesta escrita corta en vez de aplicar la edición directamente. Mantiene al usuario en control del código: Claude investiga, pero no edita ni commitea salvo que se le pida explícitamente.

Ver [`no-edit-code/SKILL.md`](./no-edit-code/SKILL.md) para el detalle completo.

## Agregar un nuevo skill

1. Creá una carpeta con el nombre del skill (kebab-case) en la raíz.
2. Agregá `SKILL.md` con frontmatter:

```markdown
---
name: mi-skill
description: Cuándo debe activarse este skill (esto decide el trigger).
---

Instrucciones del skill...
```

3. Si las instrucciones son largas, movés el contenido extra a una carpeta `references/` dentro del skill y lo linkeás desde `SKILL.md` para que se cargue solo cuando haga falta.
