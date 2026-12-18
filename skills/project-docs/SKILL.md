---
name: project-docs
description: Genera el set de documentos de proyecto para vibecoding (PRD, DESIGN_SYSTEM, ARCHITECTURE, DATABASE, SECURITY, CODE_STYLE, TESTING, más AGENTS.md y CLAUDE.md) en la carpeta docs/ a partir de una entrevista corta. Úsala siempre que el usuario quiera arrancar un proyecto nuevo con ayuda de IA, pida "documentos para vibecoding", "docs del proyecto", un PRD, definir la arquitectura o el stack antes de programar, o quiera tener control sobre lo que la IA va a construir, aunque no nombre la skill. También cuando pida completar o actualizar documentos que ya existen en docs/.
---

# project-docs

Genera los documentos que le dicen a una IA **qué construir, con qué y bajo qué reglas**, antes de escribir código. El resultado son archivos `.md` en `docs/` más `AGENTS.md` y `CLAUDE.md` en la raíz del proyecto. Sirven en cualquier proyecto y con cualquier herramienta de IA para programar.

Los documentos se leen en cada sesión de trabajo con la IA, así que cada línea gasta contexto y compite con el código. Por eso son **cortos, concretos y verificables**: secciones numeradas, viñetas y tablas, sin párrafos largos.

## Principios

1. **El stack no se asume.** Lo define el usuario o lo recomienda la skill y el usuario lo confirma. Ningún stack es el predeterminado, porque un stack equivocado se arrastra a ARCHITECTURE, DATABASE, CODE_STYLE y TESTING a la vez.
2. **No inventes requisitos.** Lo que el usuario no dijo y no se puede deducir con seguridad va a la sección "Dudas abiertas" del PRD, no se rellena con suposiciones. Una duda visible es útil; una invención parece un hecho y la IA la tratará como tal.
3. **Escribe en el idioma del usuario** (por defecto español) y con su nivel técnico. Si es estudiante, evita jerga innecesaria.
4. **Coherencia entre documentos.** Los nombres de tablas en DATABASE coinciden con lo que dice el PRD; las herramientas de CODE_STYLE y TESTING corresponden al stack de ARCHITECTURE. Revisa esto antes de entregar.
5. **Comandos y versiones reales.** Si no estás seguro de un comando o una herramienta para el stack elegido, no lo inventes: márcalo como duda abierta.

## Flujo

### 0. Revisa lo que ya existe
Si ya hay `docs/`, `AGENTS.md` o `CLAUDE.md`, léelos primero. No sobrescribas nada sin preguntar: ofrece completar solo lo que falta o actualizar lo que cambió (si es un cambio de decisión, sigue la sección "Cuando una decisión cambia después de generar"). Si hay código, lee el manifiesto (`package.json`, `pyproject.toml`, `pom.xml`, etc.) para detectar el stack real en lugar de preguntarlo.

### 1. Entrevista corta
Haz las preguntas en **un solo mensaje**, numeradas, y omite las que ya puedas responder con el contexto o el código:

1. ¿Qué vas a construir, en una frase, y para quién?
2. ¿Qué problema resuelve?
3. ¿Qué hace la primera versión y qué **no** hace (todavía)?
4. ¿Ya tienes stack elegido? (sí / no / parcial: dime qué parte)
5. ¿Para qué es el proyecto (portafolio, cliente, aprendizaje, producto real) y hay restricciones (dónde se despliega, presupuesto, plazo)?
6. ¿Quién usa el sistema (roles) y qué datos delicados maneja (contacto, pagos, documentos)?

No alargues la entrevista: con esto se puede escribir un primer borrador y el resto queda como duda abierta.

### 2. Decide el stack (siempre con confirmación)

| El usuario... | Qué haces |
|---|---|
| Ya eligió el stack | Úsalo tal cual. Solo avisa si hay una incompatibilidad clara entre piezas. |
| Eligió una parte (ej. solo el backend) | Respeta lo elegido y recomienda lo que falta. |
| No sabe qué usar | Propón 1 o 2 opciones, cada una con el porqué en una línea, ajustadas a lo que contó en la pregunta 5. Lee `references/stack-guidance.md` para los criterios. |

Antes de escribir nada, muestra un **resumen para confirmar**: una tabla con el stack (frontend, backend, base de datos, login, pagos/servicios externos, hosting, pruebas) y las 2 o 3 decisiones más importantes. Espera el "ok" del usuario. Esperar aquí es lo que hace que el stack sea suyo y no tuyo.

### 3. Genera los documentos
Lee la plantilla de cada archivo en `assets/templates/` y rellénala con lo recogido. Orden recomendado, porque cada uno se apoya en el anterior:

`PRD` → `ARCHITECTURE` → `DATABASE` → `SECURITY` → `DESIGN_SYSTEM` → `CODE_STYLE` → `TESTING` → `AGENTS` → `CLAUDE`

Ubicación: los siete primeros en `docs/`; `AGENTS.md` y `CLAUDE.md` en la raíz del proyecto.

Adapta el set al proyecto en lugar de rellenar por rellenar:
- **Sin interfaz** (API, pipeline de datos, script): omite `DESIGN_SYSTEM.md` y quítalo de la lista de lectura de `AGENTS.md`.
- **Sin persistencia**: omite `DATABASE.md` de la misma forma.
- **Sin cuentas de usuario**: deja `SECURITY.md` pero reduce "Quién entra" a una línea que lo diga.
- Una sección que no aplica se elimina; no se deja vacía.

En las plantillas, el texto entre `<!-- -->` es una guía para ti: bórralo al rellenar. Los ejemplos entre corchetes son orientativos; sustitúyelos por lo real.

Cuando algo sea una propuesta tuya que el usuario no confirmó (métricas, plazos, valores), dilo con texto visible en el documento, por ejemplo "(propuesta)" en la tabla o una línea que lo explique, y añade la pregunta a "Dudas abiertas". No uses comentarios `<!-- -->` para esto: quien lea el documento, o la IA que lo cargue, no debe tener que adivinar qué es dato y qué es sugerencia.

### 4. Revisa antes de entregar
Antes de resumir, comprueba los documentos generados (con `grep` si hay terminal):
- No queda ningún `<!--` de las plantillas.
- Los nombres de tablas, roles y herramientas coinciden entre documentos.
- Todo archivo que `AGENTS.md` pide leer existe, y ninguno de los omitidos aparece mencionado.
- Cada documento sigue corto; si una sección se alargó, recórtala.
Corrige lo que falle antes de seguir.

### 5. Cierra con un resumen
Al terminar, entrega:
- La lista de archivos creados y dónde están.
- Las **Dudas abiertas** reunidas, para que el usuario las resuelva.
- El siguiente paso: revisar primero `PRD.md`, porque un error ahí contamina todo lo demás.

## Cuando una decisión cambia después de generar

Es normal que el usuario resuelva una duda abierta o cambie una decisión cuando los documentos ya existen (el stack, dónde se despliega, si debe funcionar sin internet, qué entra en la v1). Una decisión rara vez vive en un solo archivo: si cambias solo el documento donde aparece primero, los demás quedan contradiciéndolo y la IA seguirá el que lea antes.

1. **Busca todo lo que toca.** Piensa qué documentos dependen de esa decisión y haz `grep` del término viejo en `docs/` y `AGENTS.md`. Guía de partida:
   - *Stack:* ARCHITECTURE, DATABASE, CODE_STYLE, TESTING, AGENTS.
   - *Alcance:* PRD, DATABASE, TESTING, AGENTS.
   - *Dónde corre o conectividad (nube, servidor local, sin internet):* ARCHITECTURE, SECURITY, CODE_STYLE, TESTING, AGENTS, y DESIGN_SYSTEM si cambia cómo se cargan fuentes o recursos.
2. **Piensa en las consecuencias que el usuario no mencionó.** Una decisión trae efectos indirectos: que funcione sin internet obliga a incluir las fuentes en el proyecto y a vigilar el reloj del servidor; que corra en un equipo local obliga a pensar en copias de seguridad y en una dirección fija. Agrégalos como reglas o como dudas abiertas.
3. **Actualiza todos los archivos en el mismo cambio**, no solo el principal.
4. **Limpia las dudas abiertas.** Quita del PRD la que se resolvió y añade las nuevas que la decisión generó.
5. **Repite el paso 4 del flujo** ("Revisa antes de entregar") sobre el conjunto completo.
6. **Dile al usuario qué archivos cambiaron y por qué**, en una línea cada uno, para que pueda comprobar que nada quedó fuera.

## Calidad de las reglas

Las reglas de `SECURITY`, `CODE_STYLE`, `TESTING` y `AGENTS` las seguirá una IA al pie de la letra. Para que funcionen:
- Escríbelas en imperativo y que se puedan comprobar ("Validar entrada en el servidor", no "ser cuidadoso con los datos").
- Incluye el motivo cuando no sea obvio; una regla con razón se aplica bien en casos que no preveías.
- Cada "Nunca" debe ser algo que de verdad pueda salir mal en ese proyecto, no una lista genérica.

`AGENTS.md` define cómo trabaja la IA: leer los docs, proponer un plan, esperar el "sí", hacer cambios pequeños, comprobar. Incluye siempre la regla de **mantener los documentos al día** cuando cambie una decisión: documentos desactualizados engañan a la IA peor que no tener ninguno.
`CLAUDE.md` contiene solo `@AGENTS.md`, para que Claude Code cargue las mismas instrucciones que las demás herramientas.
