# spec-council

*por [MarCor Solutions](https://marcorsolutions.com/?ref=spec-council)*

![resumen de spec-council](assets/spec-council-overview.es.jpg)

*[English](README.md) | Español*

**[Spec Kit](https://github.com/github/spec-kit) te dice qué construir. No te dice qué está mal en tu plan antes de construirlo.**

spec-council ejecuta el mismo pipeline spec → plan → tasks —delegando en las skills propias de Spec Kit cuando tu proyecto las tiene, o escribiendo los mismos artefactos directamente cuando no— y luego agrega cuatro revisores adversariales (Domain, Architecture, Security, QA) que leen el plan e intentan romperlo antes de que exista una sola línea de código. Cada uno asume que su área está rota hasta que los artefactos demuestren lo contrario. Los revisores trabajan uno tras otro (cada uno construye sobre el anterior) o todos a la vez con un Devil's Advocate que los une y los cuestiona. Los bloqueos (blockers) aparecen automáticamente como nuevas tareas, no solo como texto que tienes que recordar atender, y los hallazgos que rechazas se recuerdan para que la siguiente ejecución no los repita.

### Míralo detectar algo

Los revisores verifican afirmaciones contra tu código real, no solo contra el texto que tienen enfrente. Ejemplo del tipo de cosa que aparece: un plan dice que un campo se renderiza "tal cual", copiando un patrón de otra parte del código — el Security Auditor revisa el código real de renderizado de plantillas, encuentra que no escapa automáticamente, confirma que el precedente que el plan dice seguir escapa cada valor interpolado sin excepción, y bloquea: una ruta XSS real, no teórica. La solución (un requisito explícito de escape más un caso de prueba de inyección) queda especificada en el mismo reporte. Un BLOCKER corregido recibe una nueva ejecución del mismo revisor para verificar la corrección contra el código real antes de continuar — no solo una relectura del texto nuevo.

**La contrapartida honesta:** cuatro pasadas de revisión extra (cinco en modo paralelo) cuestan más tokens que saltarse la revisión por completo — ese es el precio de detectar un chequeo de aislamiento de tenant faltante o un caso límite sin probar antes de lanzarlo, no después. En Claude Code cada revisor se ejecuta como subagente bifurcado (forked), así que empieza de cero en vez de arrastrar todo el hilo cada vez más largo. Úsalo en funcionalidades donde un plan equivocado sale caro (dinero, permisos, migraciones de datos, trabajo en varios repos); un arreglo de una línea no necesita un consejo.

## Uso

```
/spec-council agregar recuperación de contraseña por correo
/spec-council --mode parallel facturas en varias monedas
/spec-council --auto exportar cotizaciones a PDF
```

| Opción | Efecto |
|---|---|
| *(ninguna)* | Revisión secuencial, se detiene para mostrarte el spec y pregunta por los hallazgos al final |
| `--mode parallel` | Los cuatro revisores a la vez, luego el Devil's Advocate |
| `--auto` | Sin pausas ni preguntas; los hallazgos se guardan como lecciones *sin revisar* |

También funciona en lenguaje natural: "run spec council on …", "council review this spec".

**¿Qué modo?** Secuencial cuando un enfoque debe moldear a otro (una regla de seguridad que QA debe probar). Paralelo para specs grandes donde importan más la velocidad y las opiniones independientes.

## Cómo funciona

1. **Spec** — escribe `specs/<NNN>-<feature-slug>/spec.md`. Si [GitHub Spec Kit](https://github.com/github/spec-kit) está instalado en el proyecto (y su propia skill nativa `speckit-specify` está presente), esta fase delega en ella por completo — numeración real, hooks de rama de git reales, validación real del checklist de calidad, sin reimplementar nada. De lo contrario, esta skill resuelve su propio directorio nuevo `specs/NNN-slug/` y escribe una plantilla genérica — nunca una ruta plana propensa a colisiones.
2. **Plan** — escribe `plan.md` en el mismo directorio de la funcionalidad, con la misma lógica de delegar si está presente.
3. **Tasks** — escribe `tasks.md`, una tarea atómica por línea, misma lógica.
4. **Council** — cuatro revisores leen los artefactos y cada uno escribe un reporte:
   - Domain Reviewer
   - Architecture Guardian
   - Security Auditor
   - QA Planner

   Cada revisor es adversarial por diseño — cada persona tiene instrucciones de asumir que su área está rota hasta que los artefactos demuestren lo contrario (reglas de dominio, encaje arquitectónico, seguridad/aislamiento, cobertura de pruebas).

   **Secuencial (por defecto):** cada revisor lee los reportes anteriores y construye sobre ellos. Cualquier revisor puede emitir `BLOCK`; un bloqueo pausa la ejecución y muestra el hallazgo antes de continuar.

   **Paralelo (`--mode parallel`):** los cuatro revisores corren a la vez sin ver los reportes de los demás (más rápido, sin anclarse en el enfoque del primero). Un quinto revisor, el **Devil's Advocate**, luego une duplicados, resuelve conflictos y ataca aquello en lo que los cuatro coincidieron. Todos los bloqueos se muestran juntos al final.
5. **Synthesis** — combina los hallazgos en `council/REPORT.md` dentro del directorio de la funcionalidad y agrega los bloqueos del consejo a `tasks.md` como nuevas tareas.
6. **Lessons** — pregunta qué hallazgos no aplicaban a tu proyecto y por qué, y los guarda en `specs/council-lessons.md`. Cada ejecución posterior le pasa esa lista a los revisores para que dejen de repetir falsos positivos conocidos. Los hallazgos que no evalúas (si saltas la pregunta o usas `--auto`) se guardan como *sin revisar*: los revisores los ven como contexto, nunca como razón para callarse, y la siguiente ejecución vuelve a preguntar por ellos. Es la única "memoria" del skill: un archivo de texto que puedes leer, editar y versionar.

No se toca nada fuera del propio directorio `specs/<NNN>-<slug>/` de la funcionalidad (además de `council/` dentro de él, que esta skill posee incluso cuando Spec Kit generó todo lo demás), salvo el archivo compartido `specs/council-lessons.md`. Nunca se modifica código fuente.

## Agentes compatibles

Una sola skill, un solo destino de instalación — `.claude/skills/spec-council/` — funciona de forma nativa en ambos:

- **Claude Code** — su propio formato de skill.
- **Cursor** — la función Skills de Cursor lee el mismo formato `SKILL.md`, incluyendo `.claude/skills/` como ruta de descubrimiento heredada (legacy) documentada.

Los revisores del council se ejecutan como subagentes realmente aislados en ambos — la herramienta `Agent` de Claude Code (`subagent_type: "fork"`) y la herramienta `Task` de Cursor (`subagent_type: "generalPurpose"`, sin necesidad de registro previo) — confirmado que ambos aíslan genuinamente a cada revisor del resto de la conversación. El modo paralelo lanza los cuatro revisores en un solo paso; aún no se ha verificado en Cursor.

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

Las cinco personas de revisión (los cuatro revisores más el Devil's Advocate del modo paralelo) vienen con checklists genéricos en [`personas/`](personas/). Son deliberadamente agnósticas de stack — cada una lee el `CLAUDE.md` (o `AGENTS.md`) de tu proyecto para obtener los detalles específicos (stack, modelo de tenancy, reglas de manejo de dinero, etc.) en lugar de asumirlos. Reemplaza o extiende un archivo de persona para ajustar el enfoque de revisión a tu proyecto.

`personas/` en la raíz del repo es la copia canónica — edítala ahí. `.claude/skills/spec-council/personas/*.md` es una copia duplicada empaquetada dentro de la skill para que se instale de forma autocontenida (un instalador de plugin/skill no tiene garantizado poder traer archivos de fuera del propio directorio de la skill). Si cambias una persona, cópiala en ambos lugares.

## Historial de cambios

[CHANGELOG.md](CHANGELOG.md)

## Quién está detrás

Creado por [MarCor Solutions](https://marcorsolutions.com/?ref=spec-council). Usamos Spec Council para planificar cada funcionalidad de [MarCor ERP](https://marcorerp.com/?ref=spec-council), nuestro ERP multiempresa para negocios de manufactura e impresión, antes de escribir una sola línea de código.

## Licencia

[MIT](LICENSE)
