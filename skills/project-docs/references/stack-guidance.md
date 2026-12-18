# Guía de stack

Usa este archivo solo en el paso 2 (decidir stack) y al escribir `CODE_STYLE` y `TESTING`. **Nada de aquí es un valor por defecto**: son criterios para recomendar y una tabla de convenciones para consultar una vez que el usuario confirmó su stack.

## Cómo recomendar cuando el usuario no sabe

Pregúntate, en este orden:

1. **¿Qué ya domina el usuario?** Un stack conocido avanza más que uno "mejor" desconocido. Si el proyecto es para aprender algo concreto, esa tecnología gana.
2. **¿Para qué es el proyecto?** Portafolio para una línea de trabajo (backend, datos, frontend): favorece tecnologías que aparecen en ofertas de esa línea. Cliente o producto real: favorece lo mantenible y con buen despliegue. Aprendizaje: favorece lo que enseñe el concepto que quiere practicar.
3. **¿Qué pide el producto?** Tiempo real, procesamiento de datos, panel con muchos formularios, pagos, archivos. El tipo de problema descarta opciones.
4. **¿Dónde se despliega y con cuánto presupuesto?** Muchos servicios gestionados tienen capa gratuita; un servidor propio cuesta tiempo.
5. **Menos piezas es mejor.** Si dos opciones cubren el caso, recomienda la que tenga menos servicios que mantener.

Formato de la recomendación: máximo 2 opciones, cada una con una línea de porqué y una línea de contra. Nunca presentes tres o más; el usuario no puede comparar tantas. Indica cuál recomiendas y por qué, pero deja claro que decide él.

## Convenciones por tecnología (consulta, no predeterminado)

Úsalas para rellenar `CODE_STYLE.md` y `TESTING.md` **después** de confirmar el stack. Si la tecnología del usuario no está aquí, complétalo con lo que sea habitual en ese ecosistema y marca como duda abierta lo que no sepas con seguridad.

| Tecnología | Formato y lint | Pruebas | Nombres | Migraciones |
|---|---|---|---|---|
| Python (FastAPI, Django, scripts) | `ruff` (lint + formato) o `black` + `flake8`; `mypy` opcional | `pytest` (FastAPI: `TestClient`/`httpx`; Django: `pytest-django`) | funciones y variables `snake_case`, clases `PascalCase`, constantes `MAYUSCULAS`, archivos `snake_case.py` | Alembic (FastAPI + SQLAlchemy), migraciones de Django |
| Java (Spring Boot, JPA) | Spotless o Checkstyle | JUnit 5 + Mockito; pruebas de integración con Spring Boot Test | métodos y variables `camelCase`, clases `PascalCase`, constantes `MAYUSCULAS` | Flyway o Liquibase |
| JavaScript / TypeScript (React, Next.js, Node) | ESLint + Prettier; TypeScript estricto si aplica | Vitest o Jest; Playwright para pruebas de punta a punta | componentes `PascalCase`, funciones `camelCase`, archivos `kebab-case` | Prisma, Drizzle o el ORM elegido |
| SQL (cualquier motor) | convención de mayúsculas para palabras reservadas, una cláusula por línea | pruebas con datos de ejemplo y casos límite | tablas y columnas `snake_case`; `id` como clave; `created_at` para fechas | scripts versionados |

## Capas que conviene fijar siempre en ARCHITECTURE

Aunque el stack cambie, estas decisiones deben quedar escritas: dónde vive la lógica de negocio, qué capa puede hablar con la base de datos, cómo se manejan los errores de servicios externos y qué pasa cuando uno falla. Son las que más rompen proyectos cuando la IA las decide sola.
