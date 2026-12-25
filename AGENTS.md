# Cableworld EPG — instrucciones del proyecto

Lee la parrilla de Cableworld Crevillent y genera una guía XMLTV para Dispatcharr. Un solo fichero de Python 3.9 o superior, sin dependencias, en un contenedor. Todo en español.

- `cableworld_epg.py`: descarga, interpreta y sirve la guía. `tests/`: pruebas con una página guardada. `Dockerfile` y `docker-compose.yml`.

## Quién hace qué

Se trabaja desde T3 Code con dos papeles:

- **Claude, orquestador**: habla con el usuario, decide y encarga con la skill `tarea`. No escribe código, ni usa subagentes de Claude salvo que el usuario los pida.
- **DeepSeek, `programador`** (`.opencode/agents/programador.md`, en OpenCode Go): hace la tarea entera, de buscar a abrir la PR.

Para un cambio evidente, el usuario puede hablar directamente con el `programador`, sin Claude. Delicado, a revisar entero: el tratamiento de errores o las horas.

## Skills

Viven en `.claude/skills/` y las leen Claude Code y OpenCode. Quien hace el trabajo carga las que toquen antes de editar, y solo esas.

Las de la tabla son comunes a varios proyectos: enlaces a la copia del servidor donde se trabaja (`/home/dev/skills-comunes`), y se cambian allí. Fuera de él no están: sigue `CONTRIBUTING.md`.

| Tema | Skill |
|---|---|
| Encargar una tarea de principio a fin (solo Claude) | `tarea` |
| Investigar un fallo (solo Claude) | `fallo` |
| Apuntar una idea como issue (solo Claude) | `idea` |
| Pruebas manuales pendientes (solo Claude) | `probar` |
| Documentación (y al cerrar cualquier cambio) | `docs-proyecto` |
| Rama, commit y PR | `git-pr` |
| Release, versión, tag, subir a `main` | `release` |

Crea una skill técnica cuando un tema tenga reglas que se repiten o un fallo que ya ha pasado dos veces, no antes. Añade aquí su fila.

## Dónde mirar

- `docs/SIGUIENTES_PASOS.md`: estado, prioridades y decisiones abiertas. `docs/planificacion/ERRORES.md` y `DEUDA_TECNICA.md`: problemas conocidos. `TAREAS.md`: lo que hay que hacer o probar a mano.
- `docs/CHANGELOG.md`: qué ha cambiado. `CONTRIBUTING.md`: ramas, PR y releases.
- `README.md`: uso, Docker y configuración en Dispatcharr.

Si un dato importa, compruébalo en el código: la documentación puede ir por detrás.

## Reglas

- Solo librería estándar.
- Si la web falla o cambia, se conserva la última guía válida: nunca se sirve una vacía.
- Horas en `Europe/Madrid`, con cuidado en el cambio de hora y a medianoche.
- Una petición por refresco: es la web de otros.

## Comprobar

`python3 -m unittest discover -s tests` (un segundo).

## Si algo falla

`docker logs --since 48h cableworld-epg 2>&1 | tail -40` y la guía que sirve en `/epg.xml`.

## Release

La versión vive solo en el tag. Subir a `main` no despliega: se actualiza desde Portainer.

## Antes de dar un cambio por terminado

- ¿Qué pasa si la web no responde o cambia el HTML?
- ¿Y el último programa del día o el cambio de hora?
- Un test con la página guardada, sin llamar a la web real.
- El cambio, en `docs/CHANGELOG.md`.
- En la PR, una línea por cada punto que aplique.

## Seguridad

- Está en marcha en este servidor (contenedor `cableworld-epg`, desde Portainer): no lo toques sin que te lo pidan.
- No leas, imprimas ni subas secretos: `.env` no, `.env.example` sí.
- Nada de `git reset --hard`, `git clean`, borrados recursivos ni publicar paquetes sin permiso explícito.
- Nunca push directo a `main` ni a `developer`. No despliegues si no te lo piden.
