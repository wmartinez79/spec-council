# spec-council

*[English](README.md) | Español*

**[Spec Kit](https://github.com/github/spec-kit) te dice qué construir. No te dice qué está mal en tu plan antes de construirlo.**

spec-council ejecuta el mismo pipeline spec → plan → tasks —usando el CLI `specify` cuando está instalado, o escribiendo los mismos artefactos directamente cuando no lo está— y luego agrega cuatro revisores adversariales (Domain, Architecture, Security, QA) que leen el plan e intentan romperlo antes de que exista una sola línea de código. Cada uno asume que su área está rota hasta que los artefactos demuestren lo contrario. Los bloqueos (blockers) aparecen automáticamente como nuevas tareas, no solo como texto que tienes que recordar atender.

### Míralo detectar algo

> TODO: reemplazar con un extracto real de una transcripción — un spec/plan que parecía listo, y el `BLOCKER` específico que un revisor realmente encontró en él. Aún no está escrito; no publicar esta sección con un ejemplo inventado.

**La contrapartida honesta:** cuatro pasadas de revisión extra cuestan más tokens que saltarse la revisión por completo — ese es el precio de detectar un chequeo de aislamiento de tenant faltante o un caso límite sin probar antes de lanzarlo, no después. Ejecutar el consejo de forma secuencial, que es lo que pasa en Cursor porque no tiene una primitiva de subagentes aislados, cuesta *más* que eso, no menos: cada revisor arrastra todo el hilo cada vez más largo en lugar de empezar de cero como hacen los subagentes bifurcados (forked) de Claude Code. Si alguien te dice que la revisión secuencial ahorra tokens, está equivocado — el aislamiento es la ventaja de eficiencia, no la secuenciación.

## Agentes compatibles

Una sola skill, un solo destino de instalación — `.claude/skills/spec-council/` — funciona de forma nativa en ambos:

- **Claude Code** — su propio formato de skill.
- **Cursor** — la función Skills de Cursor lee el mismo formato `SKILL.md`, incluyendo `.claude/skills/` como ruta de descubrimiento heredada (legacy) documentada. Confirmado funcionando de extremo a extremo (2026-08-29): Cursor descubrió la skill, leyó las personas incluidas, y ejecutó la Fase 0 correctamente contra un proyecto real.

No existe un adaptador específico para Cursor por separado — hubo uno antes (un comando personalizado autocontenido con todo incluido en línea), pero resultó estar resolviendo un problema que la función nativa de Skills de Cursor en realidad no tiene. Eliminado en favor de la skill compartida única.

La única brecha de capacidad confirmada: Cursor no tiene equivalente a la herramienta de subagentes bifurcados de Claude Code, así que las cuatro revisiones del consejo se ejecutan secuencialmente en el mismo hilo ahí en vez de como subagentes aislados — mismos hallazgos, menos aislamiento de contexto entre ellos. Todo lo demás (ejecución de shell, preguntas aclaratorias en texto plano, preguntas de opción múltiple estructuradas) está confirmado funcionando de forma idéntica en ambos.

## Cómo funciona

1. **Spec** — escribe `.specify/spec.md` a partir de tu descripción de la funcionalidad.
2. **Plan** — escribe `.specify/plan.md`.
3. **Tasks** — escribe `.specify/tasks.md`, una tarea atómica por línea.
4. **Council** — cuatro revisores leen los artefactos en secuencia y cada uno escribe un reporte:
   - Domain Reviewer
   - Architecture Guardian
   - Security Auditor
   - QA Planner

   Cada revisor es adversarial por diseño — cada persona tiene instrucciones de asumir que su área está rota hasta que los artefactos demuestren lo contrario (reglas de dominio, encaje arquitectónico, seguridad/aislamiento, cobertura de pruebas). No hay un rol separado de "abogado del diablo"; el escepticismo es la postura por defecto de los cuatro, no un añadido.

   Cualquier revisor puede emitir `BLOCK`; un bloqueo pausa la ejecución y muestra el hallazgo antes de continuar.
5. **Synthesis** — combina los hallazgos en `.specify/council/REPORT.md` y agrega los bloqueos del consejo a `tasks.md` como nuevas tareas.

No se toca nada fuera de `.specify/`.

## Instalación

### Claude Code

Instalación local/dev — clona este repo y apunta Claude Code hacia él:
```
claude --plugin-dir /ruta/a/spec-council
```

Instalación vía marketplace: este repo funciona también como su propio marketplace.
```
claude plugin marketplace add wmartinez79/spec-council
claude plugin install spec-council@spec-council
```

### Cursor

Cualquiera de estas dos opciones:
- **Remote Rule** — Customize → Rules → Add Rule → Remote Rule (GitHub), apuntando a este repo.
- **Copia local** — copia `.claude/skills/spec-council/` dentro del directorio `.claude/skills/` (o `.cursor/skills/`) de tu propio proyecto.

## Personalizar los revisores

Las cuatro personas de revisión vienen con checklists genéricos en [`personas/`](personas/). Son deliberadamente agnósticas de stack — cada una lee el `CLAUDE.md` (o `AGENTS.md`) de tu proyecto para obtener los detalles específicos (stack, modelo de tenancy, reglas de manejo de dinero, etc.) en lugar de asumirlos. Reemplaza o extiende un archivo de persona para ajustar el enfoque de revisión a tu proyecto.

`personas/` en la raíz del repo es la copia canónica — edítala ahí. `.claude/skills/spec-council/personas/*.md` es una copia duplicada empaquetada dentro de la skill para que se instale de forma autocontenida (un instalador de plugin/skill no tiene garantizado poder traer archivos de fuera del propio directorio de la skill). Si cambias una persona, cópiala en ambos lugares.

## Licencia

[MIT](LICENSE)
