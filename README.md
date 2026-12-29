# agent-skills

Colección de skills personales para [Claude Code](https://docs.claude.com/en/docs/claude-code).

## Estructura

```
agent-skills/
└── skills/
    └── <nombre-del-skill>/
        ├── SKILL.md
        └── references/   # opcional
```

Cada skill vive en su propia carpeta dentro de `skills/`, con un `SKILL.md` que define cuándo y cómo se activa (frontmatter `name` + `description`) seguido de las instrucciones en markdown.

## Configuración con Claude

Hay dos formas de cargar estos skills. Elegí una sola por skill, para no tenerlo duplicado:

| Opción | Dónde funciona | Cómo se actualiza |
|---|---|---|
| [A. Local](#opción-a-local-claude-code) | Claude Code en tu máquina | Sola, al cambiar los archivos del repo |
| [B. Cuenta de Claude](#opción-b-cuenta-de-claude) | claude.ai, Cowork, sesiones cloud y Claude Code con tu cuenta | Subiendo de nuevo el skill |

### Opción A: local (Claude Code)

Cloná el repo y creá un symlink por cada skill que quieras usar:

```bash
git clone git@github.com:ecaminero/agent-skills.git
cd agent-skills
mkdir -p ~/.claude/skills
ln -s "$(pwd)/skills/no-edit-code" ~/.claude/skills/no-edit-code
ln -s "$(pwd)/skills/commit-convention" ~/.claude/skills/commit-convention
```

Quedan disponibles en todos tus proyectos. Si ya tenías una copia del skill en `~/.claude/skills/`, borrala antes de crear el symlink.

Para usar un skill en un solo proyecto y compartirlo con tu equipo, copiá su carpeta en el `.claude/skills/` de ese proyecto y commiteala. Ahí no uses un symlink: apuntaría a una ruta de tu máquina.

### Opción B: cuenta de Claude

1. En claude.ai, activá la ejecución de código y creación de archivos en **Settings > Capabilities**.
2. Desde la raíz del repo, comprimí la carpeta del skill:

   ```bash
   (cd skills && zip -r ~/Downloads/commit-convention.zip commit-convention)
   ```

3. Entrá a [claude.ai/plugins](https://claude.ai/plugins), elegí **Add > Upload plugin** y subí el ZIP. Si en la barra lateral ves **Customize**, la ruta es **Customize > Skills > + > Create skill > Upload a skill**.

Claude Code descarga estos skills al iniciar sesión con tu cuenta y los muestra como `anthropic-skills:<nombre>`. No edites los archivos de `~/.claude/skills/synced/`: la próxima sincronización puede pisarlos.

### Verificar que funciona

En Claude Code:

1. Ejecutá `/skills` y buscá el skill en la lista. Los de tu cuenta aparecen bajo `claude.ai sync`.
2. Invocalo a mano con `/commit-convention`, o `/anthropic-skills:commit-convention` si viene de tu cuenta.
3. Probá que se active solo, por ejemplo: "escribime el mensaje de commit para lo que tengo en staging".

### Problemas comunes

- **No aparece en la lista**: ejecutá `/reload-skills` y revisá que el symlink apunte a una carpeta con `SKILL.md`.
- **Aparece, pero no se activa solo**: ajustá la `description` con las palabras que usás al pedirlo.
- **Aparece dos veces**: está cargado por las dos opciones. Quitá el symlink o desactivá el skill en tu cuenta.
- **Querés apagarlo sin desinstalarlo**: en `/skills`, seleccionalo, cambiá su estado con `Espacio` y guardá con `Esc`.

Más detalles en la documentación oficial: [skills en Claude Code](https://code.claude.com/docs/en/skills) y [skills en claude.ai](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Skills disponibles

| Skill | Qué hace | Cuándo se activa |
|---|---|---|
| [`no-edit-code`](./skills/no-edit-code/SKILL.md) | Responde con una propuesta corta y con fuentes, sin editar el código. | Ante cualquier pregunta sobre código, salvo que autorices el cambio explícitamente. |
| [`commit-convention`](./skills/commit-convention/SKILL.md) | Escribe y corrige mensajes de commit con una convención propia: resumen imperativo, sin prefijos `feat:` o `fix:`. | Al pedir, revisar o validar un mensaje de commit, o al estar por commitear. |

## Agregar un nuevo skill

1. Creá una carpeta con el nombre del skill (kebab-case) dentro de `skills/`.
2. Agregá `SKILL.md` con frontmatter:

```markdown
---
name: mi-skill
description: Cuándo debe activarse este skill (esto decide el trigger).
---

Instrucciones del skill...
```

3. Si las instrucciones son largas, movés el contenido extra a una carpeta `references/` dentro del skill y lo linkeás desde `SKILL.md` para que se cargue solo cuando haga falta.
4. Agregá una fila a la tabla de [Skills disponibles](#skills-disponibles).
