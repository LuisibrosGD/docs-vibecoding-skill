# Instrucciones del agente

Cómo tiene que trabajar la IA en este proyecto.

## 01 El proyecto
<!-- Una frase, la misma del PRD. -->


## 02 En Claude Code
<!-- Claude Code lee CLAUDE.md. Ese archivo solo contiene la línea: @AGENTS.md -->
`CLAUDE.md` contiene únicamente `@AGENTS.md`, para que todas las herramientas lean estas mismas instrucciones.

## 03 Antes de tocar nada, lee
<!-- Lista solo los documentos que existen en docs/ (quita DESIGN_SYSTEM o DATABASE si se omitieron). -->
- `docs/PRD.md`
- `docs/DESIGN_SYSTEM.md`
- `docs/ARCHITECTURE.md`
- `docs/DATABASE.md`
- `docs/SECURITY.md`
- `docs/CODE_STYLE.md`
- `docs/TESTING.md`

## 04 Cómo trabajas
`Leer` → `Plan` → `Esperar el sí` → `Cambio pequeño` → `Comprobar`

1. Lee los documentos relevantes a la tarea.
2. Propón un plan corto antes de escribir código.
3. Espera mi confirmación antes de implementar.
4. Haz cambios pequeños, uno a la vez.
5. Comprueba con las órdenes de `docs/TESTING.md`.

## 05 Nunca
- Inventar requisitos: si algo no está en `docs/PRD.md`, pregunta.
- Agregar dependencias sin preguntar.
- Poner secretos en el código.
- Cambiar el stack de `docs/ARCHITECTURE.md` por tu cuenta.

## 06 Al terminar
- Ejecuta pruebas, linter y build según `docs/TESTING.md`.
- Resume qué cambió y qué falta.

## 07 Mantén los documentos al día
Si una decisión cambia (stack, tablas, reglas, alcance), actualiza el documento correspondiente en el mismo cambio y dímelo. Un documento desactualizado es peor que no tener ninguno.
