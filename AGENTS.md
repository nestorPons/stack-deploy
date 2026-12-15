# stack-deploy — índice e instalación de la familia `stack-*`

Punto de entrada único para que **una persona o un LLM** sepa qué herramientas
existen, dónde están y cómo se instalan. Este repo **no contiene código**.

- Repo: `https://github.com/nestorPons/stack-deploy`
- Uso previsto: «instala `stack-docs` en este proyecto», «mide estos modelos con
  `stack-bench`», «monta `stack-assistant` en el VPS».

## Catálogo

| Repo | Qué resuelve | Binario | Lenguaje | Versión |
|---|---|---|---|---|
| [`stack-assistant`](https://github.com/nestorPons/stack-assistant) | Capa para pymes: correo, clasificación, extracción, corpus, aprobación, ejecución e informe | `stackassistant` | Go | `v0.3.0` |
| [`stack-approvals`](https://github.com/nestorPons/stack-approvals) | Propuesta → decisión humana → token de un uso → auditoría | `stackapprovals` | Go | `v0.1.1` |
| [`stack-anonimizador`](https://github.com/nestorPons/stack-anonimizador) | Redactar PII antes del modelo y restaurarla después | `anonimizador` | Rust | `v0.1.0` |
| [`stack-bench`](https://github.com/nestorPons/stack-bench) | Velocidad, coste y capacidad de modelos, misma suite | `stackbench` | Go | `v0.4.0` |
| [`stack-docs`](https://github.com/nestorPons/stack-docs) | Documentación indexada por proyecto y servidor MCP | `stackdocs` | Go | `v0.8.0` |
| [`stack-memory`](https://github.com/nestorPons/stack-memory) | Memoria tipada: hechos, eventos y reglas | `mem` | Rust | `v0.1.0` |

Cada repo versiona por su cuenta: no hay versión común de la familia.

## Estado y rutas

| Repo | Estado en disco | Se integra por |
|---|---|---|
| `stack-assistant` | `$STACKASSISTANT_HOME/tenants/<slug>/` | CLI |
| `stack-approvals` | `.stackapprovals/` en el proyecto | CLI y librería Go |
| `stack-docs` | `.stackdocs/` en el proyecto | CLI y **MCP** |
| `stack-bench` | `.stackbench/` en el proyecto | CLI |
| `stack-memory` | `~/.local/share/stack-memory/` | CLI |
| `stack-anonimizador` | sin estado persistente | proxy HTTP local |

## Instalación

Requisitos: Linux, `git`, `make`; **Go 1.27.1+** para las piezas Go y **Rust
stable** para las de Rust. `~/.local/bin` en `PATH`.

```bash
# Go
git clone git@github.com:nestorPons/stack-docs.git && cd stack-docs && make install

# Rust
git clone git@github.com:nestorPons/stack-anonimizador.git && cd stack-anonimizador
cargo build --release && install -m755 target/release/anonimizador ~/.local/bin/
```

`stack-assistant` importa el paquete de `stack-approvals` con `replace`, así que
**ambos deben estar clonados al lado**:

```bash
git clone git@github.com:nestorPons/stack-assistant.git
git clone git@github.com:nestorPons/stack-approvals.git   # mismo directorio padre
cd stack-assistant && make build        # → bin/stackassistant
```

## Recetas para un LLM

| Petición | Qué hacer |
|---|---|
| «Documenta este repositorio para que un agente lo entienda» | Instalar `stack-docs`, `stackdocs init`, `stackdocs index`, registrar MCP |
| «Mide este modelo contra el que ya uso» | Instalar `stack-bench`, `stackbench init`, editar `config.yaml`, `stackbench run` |
| «Que el agente no escriba sin que yo lo apruebe» | Instalar `stack-approvals`, `stackapprovals init`, integrar por CLI |
| «No quiero que mis datos salgan a un LLM» | Instalar `stack-anonimizador`, apuntar la `baseURL` al proxy |
| «Quiero que recuerde hechos entre sesiones» | `stack-memory` (F0: solo `doctor`) |
| «Monta la capa de IA de una pyme» | Instalar `stack-assistant` + `stack-approvals` + `stack-anonimizador` |

## Reglas

- No instalar todo por defecto: cada repo resuelve un problema.
- Verificar siempre con el `doctor` de cada pieza antes de darla por instalada.
- Secretos por variable de entorno; nunca en `opencode.json` ni en un repo.
- Si un repo es privado, clonar por SSH.
- No duplicar aquí la documentación de cada pieza: este repo solo indexa.

## Mantenimiento

- Actualizar el catálogo cuando cambie una ruta, un binario o un estado.
- Registrar cambios en `docs/logs/AAAA-MM-DD-tema.md`.
- Español, tablas y bullets.
