# stack-deploy — manifiesto de instalación de la familia `stack-*`

Punto de entrada para que un LLM instale e integre las herramientas `stack-*`
en un sistema nuevo (equipo propio o de cliente). **Este repo no contiene
código**: contiene el contrato de instalación, el estado real de cada
componente y las reglas de integración MCP.

- Repo: `https://github.com/nestorPons/stack-deploy`
- Documento para LLM: `https://raw.githubusercontent.com/nestorPons/stack-deploy/main/AGENTS.md`

Si este documento contradice el `README.md` o el código del componente, gana el
componente: verifica y actualiza este fichero.

## Cómo usarlo (agente)

1. Confirmar sistema operativo, arquitectura, ruta del proyecto y **qué
   componentes** se piden. No instalar toda la familia por defecto.
2. Comprobar prerequisitos y que el repo remoto existe (`git ls-remote`).
3. Instalar solo lo pedido, en el orden indicado.
4. Integrar MCP **solo** si la tabla de estado dice que está implementado.
5. Ejecutar la verificación de cada componente.
6. Reportar: instalado, no instalado, pasos manuales pendientes.

## Estado real (2026-12-11)

| Componente | Repo | Binario | Estado | MCP | Para qué |
|---|---|---|---|---|---|
| `stack-docs` | `github.com/nestorPons/stack-docs` | `stackdocs` | MVP (F1–F5) | **sí**, 10 tools | Documentación/RAG por repositorio |
| `stack-anonymizer` | `github.com/nestorPons/stack-anonimizador` | `anonimizador` | 0.1.0 | no; proxy HTTP | Anonimizar PII hacia el LLM |
| `stack-approvals` | previsto `nestorPons/stack-approvals` | `stackapprovals` | F0–F1 | no (F3) | Aprobación humana antes de escribir |
| `stack-bench` | previsto `nestorPons/stack-bench` | `stackbench` | F0–F2 | no (F4) | Medir velocidad, coste y capacidad |
| `stack-memory` | previsto `nestorPons/stack-memory` | `mem` | F0 | no (F4) | Memoria tipada de hechos/reglas |

- Publicados hoy: `stack-docs` y `stack-anonimizador`.
- `stack-approvals`, `stack-bench` y `stack-memory` aún no tienen remoto. Su URL
  canónica prevista es la de la tabla; **verificar antes de clonar**. Si falla,
  no inventes otra: pide el repo o copia el checkout local.
- Solo `stack-docs` se puede integrar como MCP hoy. Los demás son CLI.

## Convención cerrada

| Elemento | Regla | Excepciones |
|---|---|---|
| Repo/carpeta | `stack-<herramienta>` | `stack-anonimizador` (repo) |
| Ejecutable | `stack<herramienta>` | `anonimizador`, `mem` |
| Estado oculto | `.stack<herramienta>/` | `stack-anonymizer`: sin estado; `mem`: `~/.local/share/stack-memory/` |
| Clave MCP | `stack<herramienta>` | solo `stackdocs` existe |

- Un repo por herramienta; binario en `PATH` (`~/.local/bin`).
- Cada herramienta escribe solo en su estado; no comparten base de datos.
- Local-first, loopback, sin telemetría ni servicios externos obligatorios.

## Prerequisitos

- Linux x86_64 (probado). `git`, `make`, `curl`, `sha256sum`.
- **Go 1.27.1+** para `stack-docs`, `stack-approvals` y `stack-bench`.
  Comprobar con `go version`; una versión menor falla al compilar.
- **Rust stable** para `stack-anonymizer` y `stack-memory`.
- `~/.local/bin` en `PATH`; si el harness se lanza desde GUI, el `PATH` puede
  no incluirlo (usar ruta absoluta en la config MCP).
- OpenCode V2 (probado con v2.2.7) si se va a consumir MCP.
- Sin cgo, sin Node ni Python para el núcleo de la familia.

```bash
mkdir -p ~/.local/bin
export PATH="$HOME/.local/bin:$PATH"   # persistir en el rc del shell

# Preflight de repos: no clonar a ciegas los que aún no están publicados.
# FAIL puede ser "no publicado" o "privado sin credenciales".
for r in stack-docs stack-anonimizador stack-approvals stack-bench stack-memory; do
  GIT_TERMINAL_PROMPT=0 git ls-remote "https://github.com/nestorPons/$r.git" >/dev/null 2>&1 \
    && echo "ok   $r" || echo "NO   $r"
done
```

Si el repo es privado, clonar por SSH:
`git clone git@github.com:nestorPons/<repo>.git`.

## Qué instalar según necesidad

| Necesidad | Componente |
|---|---|
| Documentación/RAG del proyecto | `stack-docs` (siempre) |
| PII o datos de cliente en los prompts | `stack-anonymizer` |
| Elegir modelo/endpoint por coste y capacidad | `stack-bench` |
| El agente escribe en ERP, correo, WhatsApp… | `stack-approvals` |
| Memoria entre sesiones | `stack-memory` (F1+; MCP en F4) |

Instalación mínima útil: **solo `stack-docs`**. Si se instalan varios, orden:
docs → anonymizer → bench → approvals → memory.

## stack-docs

```bash
git clone https://github.com/nestorPons/stack-docs.git
cd stack-docs
make install                 # ~/.local/bin/stackdocs
stackdocs version
```

En cada proyecto que vaya a consultar el agente:

```bash
cd /ruta/al/proyecto
stackdocs init --name "Mi Proyecto" --description "Una frase"
stackdocs index
stackdocs doctor
```

- `init` falla si ya existe `.stackdocs/config.yaml`; usar `--force` solo para
  reinicializar de verdad.
- `init` añade un aviso a `README.md` y registra el MCP en `opencode.json` si
  el fichero es JSON válido; si no existe, lo crea. No reescribe `.jsonc` con
  comentarios.
- `knowledge.db` se versiona; `.stackdocs/generated/` se ignora y se reconstruye
  con `stackdocs rebuild`. No crear ficheros `.md` de log: van a la BD.
- Búsqueda local: SQLite FTS5 + embeddings locales; no requiere servicio
  vectorial externo. Para adoptar Markdown existente: `stackdocs import docs/`
  (o `-consume` para borrar las fuentes ya guardadas).

MCP canónico (`.json` o `.jsonc` sin comentarios):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "stackdocs": {
        "type": "local",
        "command": ["stackdocs", "mcp"],
        "protocol": "legacy"
      }
    }
  }
}
```

Alternativa por CLI:

```bash
opencode mcp add stackdocs -- stackdocs mcp
opencode mcp list            # debe aparecer connected
```

Si el servidor falla al arrancar, comprobar en este orden: `stackdocs` está en
el `PATH` del proceso, se añadió `protocol: "legacy"`, y el JSON es válido.

Herramientas MCP: `list_documents`, `search_knowledge`, `get_document`,
`get_section`, `get_symbol`, `get_project_overview`, `get_related_context`
(lectura); `write_document`, `write_log`, `delete_document` (escritura).
Flujo del agente: `list_documents` → `search_knowledge` → `get_section`, y citar
`documento > sección`. No cargar documentos completos sin necesidad.

## stack-anonymizer

```bash
git clone https://github.com/nestorPons/stack-anonimizador.git
cd stack-anonimizador
cargo build --release
install -m755 target/release/anonimizador ~/.local/bin/
cp config.example.toml config.toml
```

Terminal 1:

```bash
anonimizador --config config.toml
```

Terminal 2:

```bash
curl -fsS http://127.0.0.1:8787/health
```

En el harness, cambiar solo la `baseURL` a `http://127.0.0.1:8787`. Las rutas
son las del proveedor (`/v1/messages` o `/v1/chat/completions`). Ajustar en
`config.toml` `upstream` y `proveedor` (`anthropic` | `openai`) al LLM real. Un
puerto y un `config.toml` por proyecto si hace falta.

- No es MCP. No lo registres en `opencode.json`.
- Escucha solo en `127.0.0.1`; fallo cerrado: si no puede anonimizar, no reenvía.
- No persiste equivalencias; viven en memoria con TTL.
- Las cabeceras de autenticación pasan intactas; no se registran.
- Las imágenes se bloquean por defecto. Los nombres sueltos solo se sustituyen
  si están en los diccionarios de `config.toml`.
- `config.toml` puede contener datos sensibles y está en `.gitignore`.
- Actualizar con `./actualizar.sh` (verifica SHA-256 y hace rollback).

## stack-approvals

```bash
# URL prevista: comprobar con el preflight antes de clonar.
git clone https://github.com/nestorPons/stack-approvals.git
cd stack-approvals
make install                 # ~/.local/bin/stackapprovals

cd /ruta/al/proyecto
stackapprovals init          # crea .stackapprovals/ y lo añade a .gitignore
stackapprovals doctor
```

Ciclo CLI: `propose` → `approve`/`reject` → `token` → `consume` → `audit`.
No hay API HTTP (F2) ni MCP (F3) todavía: **no añadir a `opencode.json`**.

- Sin aprobación no hay token; el token va ligado a `sha256(payload)` y es de un
  solo uso.
- Editar `identity.approver` en `config.yaml`; las decisiones guardan esa
  identidad.
- Base SQLite `0600`, directorio `0700`; no commitear `.stackapprovals/`.
- `config.example.yaml` documenta identidad, TTL, límites y auditoría.

## stack-bench

```bash
# URL prevista: comprobar con el preflight antes de clonar.
git clone https://github.com/nestorPons/stack-bench.git
cd stack-bench
make install                 # ~/.local/bin/stackbench

cd /ruta/al/proyecto
stackbench init              # crea .stackbench/ y config.yaml
$EDITOR config.yaml          # endpoints, tarifas, repeticiones
stackbench doctor
stackbench run
stackbench report            # HTML autocontenido
```

- No hay MCP (F4) todavía: **no añadir a `opencode.json`**.
- `config.yaml` y `.stackbench/` están en `.gitignore`: la config es local.
- `stackbench run` consume tokens reales; usar `--only`/`--reps 1` para una
  prueba y `demo` para ver el informe sin gastar.
- Claves solo por variables de entorno (`OPENROUTER_API_KEY`, etc.).
- `stackbench demo` genera datos simulados marcados; no mezclar con mediciones.
- En modelos híbridos, `params: {reasoning_effort: none}` evita que el
  razonamiento consuma `max_tokens`.

## stack-memory

```bash
# URL prevista: comprobar con el preflight antes de clonar.
git clone https://github.com/nestorPons/stack-memory.git
cd stack-memory
cargo build --release
install -m755 target/release/mem ~/.local/bin/
cp .env.example .env         # editar STACK_MEMORY_API_KEY
mem doctor
mem embed-test               # descarga/carga el modelo (~913 MB)
```

- Estado **F0**: solo existen `doctor`, `embed-test`, `provider-check` y
  `version`. No hay `add`/`search` (F1), `daemon` (F4) ni MCP (F4); no lo
  instales como memoria de cliente hasta F1.
- Datos en `~/.local/share/stack-memory/`; no van al repo.
- `mem` es un nombre genérico: comprobar que no pisa otro binario `mem` en
  `PATH` antes de instalarlo.
- Sin `STACK_MEMORY_API_KEY`, `doctor` funciona pero no hay extracción.
- Requiere `libonnxruntime` y modelo de embeddings local.
- El RAG personal de documentos es otro producto (`opencode-rag`, servidor MCP
  `conocimiento`), fuera de la familia `stack-*`; no forma parte de este
  manifiesto.

## Integración MCP (reglas comunes)

- Forma canónica: `mcp.servers.<clave>`. El mapa antiguo `mcp.<clave>` sigue
  aceptándose pero está deprecado; no mezclar estilos nuevos y viejos.
- El servidor es `stdio`; el JSON de ejemplo es de OpenCode. En otro harness,
  configurar el comando `stackdocs mcp` con el mismo criterio.
- En `mcp.servers` se usa `disabled: true`; `enabled` pertenece a la forma
  antigua.
- Servidores `stack-*` sin negociación 2026-07-28: `protocol: "legacy"`.
- Si se omite `cwd`, el servidor se ejecuta en el workspace actual; es lo
  correcto para bases de conocimiento por proyecto.
- Si el binario no está en el `PATH` del harness, usar ruta absoluta:
  `["/home/<usuario>/.local/bin/stackdocs", "mcp"]`.
- Nunca poner secretos en `opencode.json`; usar `environment` o variables del
  sistema.
- Verificar siempre con `opencode mcp list` antes de dar la integración por
  terminada.

## Checklist de aceptación

- [ ] `stackdocs version` responde y `stackdocs doctor` no da fallos.
- [ ] `opencode mcp list` muestra `stackdocs` como `connected`.
- [ ] Si hay anonymizer: `/health` responde y la `baseURL` apunta al proxy.
- [ ] Si hay approvals/bench: `doctor` limpio y **sin** entrada MCP.
- [ ] Los estados sensibles (`.stackapprovals/`, `.stackbench/`, `config.toml`,
      `.env`) no están en git.

## Errores frecuentes

| Síntoma | Causa | Arreglo |
|---|---|---|
| MCP `stackdocs` no arranca | `stackdocs` fuera del `PATH` del GUI | ruta absoluta en `command` |
| MCP conecta o falla al listar | falta `protocol: "legacy"` | añadirlo y reiniciar sesión |
| `init` no registró el MCP | `opencode.jsonc` con comentarios o JSON inválido | añadir el bloque a mano |
| `init: already exists` | `.stackdocs/config.yaml` ya existe | omitir `init` o usar `--force` |
| `go: requires go >= 1.27` | toolchain antigua | actualizar Go |
| `anonimizador` no responde | puerto ocupado o config distinta | revisar `config.toml` y `/health` |
| «MCP de approvals/bench/memory» | no implementado | usar CLI; esperar F3/F4/F1 |

## Límites de la familia

- No ejecutar acciones de negocio ni guardar credenciales de terceros.
- No exponer servicios en `0.0.0.0`; todo es local por defecto.
- No crear GitHub Actions: releases y publicación son manuales.
- No duplicar documentación de componentes aquí: enlazar su README/docs.
- No presentar un plan como funcionalidad implementada; la columna «Estado»
  manda.
- `opencode-rag`, `sessions-control` y `sftui` no son `stack-*`: no se instalan
  desde este manifiesto.

## Mantenimiento de este documento

- Actualizar la tabla «Estado real» y la fecha cuando un componente cambie de
  fase o se publique un repo.
- Si cambia un comando de instalación o una ruta, corregirlo aquí y en el README
  del componente.
- Registrar cada cambio en `docs/logs/AAAA-MM-DD-tema.md` (este repo no usa
  StackDocs).
- Mantener español, tablas y bullets; sin tutoriales largos.
