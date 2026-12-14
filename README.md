# business-decisions

Decisiones y contexto del negocio, en Markdown. Es la fuente de verdad: en temas de negocio manda lo que hay aquí.

Este repositorio es público. Todo lo que se sube, incluidas las propuestas rechazadas y los comentarios de los pull requests, lo puede leer cualquiera.

## Cómo se usa

Se lee y se escribe a través del plugin [business-memory](https://github.com/rubenmontoro-garaje/business-memory), en Claude Code o en GitHub Copilot CLI. Las reglas están en [AGENTS.md](AGENTS.md).

- **Leer:** el plugin mantiene una copia local y genera en ella `INDEX.md`, que no está en el repositorio.
- **Proponer:** cada decisión nueva es un archivo en `decisions/`, enviado por pull request.
- **Aprobar:** una decisión existe cuando su pull request se fusiona en `main`.

## Estructura

| Carpeta | Contenido |
| --- | --- |
| `decisions/` | Una decisión por archivo |
| `context/` | Empresa, producto, clientes, glosario |
| `policies/` | Reglas vigentes derivadas de decisiones |
| `inbox/` | Propuestas sin aprobar |
| `templates/` | Plantilla de una decisión |
