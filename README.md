# docs-vibecoding-skill

Skill que genera los documentos de proyecto para *vibecoding* antes de escribir código:
`PRD`, `ARCHITECTURE`, `DATABASE`, `SECURITY`, `DESIGN_SYSTEM`, `CODE_STYLE` y `TESTING` en `docs/`,
más `AGENTS.md` y `CLAUDE.md` en la raíz del proyecto.

Hace una entrevista corta y **no asume ningún stack**: lo eliges tú, o te recomienda 1 o 2 opciones y espera tu confirmación.

## Instalación

```bash
npx skills add LuisibrosGD/docs-vibecoding-skill
```

## Uso

En la carpeta de tu proyecto nuevo, abre tu herramienta de IA (por ejemplo Claude Code) y escribe:

> Quiero armar los documentos del proyecto antes de programar

o llama a la skill con `/project-docs`.

## Qué contiene

- `skills/project-docs/SKILL.md`: el flujo (entrevista, decisión de stack, generación).
- `skills/project-docs/assets/templates/`: plantillas de los 9 archivos.
- `skills/project-docs/references/stack-guidance.md`: criterios para recomendar stack y convenciones por tecnología.
