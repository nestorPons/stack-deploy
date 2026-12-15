# stack-pyme — manifiesto de instalación

Punto de entrada para que un agente instale e integre la familia `stack-*`.
Desde **2026-12-14** todo vive en un solo repositorio: `stack-pyme`.

> Este directorio no contiene código: es el contrato de instalación, el estado
> real de cada componente y las reglas de integración MCP. Si contradice al
> `README.md` o al código del componente, gana el componente.

- Repo: `https://github.com/nestorPons/stack-pyme`
- Manifiesto para LLM: `tools/deploy/AGENTS.md` (repo privado: requiere acceso)
- Producto: `stackpyme` (raíz del repo)
- Herramientas: `tools/<nombre>`

## Cómo usarlo (agente)

1. Confirmar sistema operativo, arquitectura y **qué perfil** se instala
   (`bundle/profiles/`). No instalar todo por defecto.
2. Clonar el monorepo y comprobar prerequisitos.
3. `make build` (Go) y `make rust` solo si el perfil lo pide.
4. Instalar binarios en `~/.local/bin`.
5. Integrar MCP **solo** si la tabla de estado lo permite.
6. Ejecutar `stackpyme doctor --tenant <slug>` y los `doctor` de cada pieza.
7. Reportar: instalado, no instalado, pasos manuales pendientes.

## Estado real (2026-12-14)

| Componente | Ruta | Binario | Estado | MCP |
|---|---|---|---|---|
| `stackpyme` | `cmd/stackpyme` | `stackpyme` | `init`, `doctor`, bucle, aprobación y correo IMAP (solo lectura) | no |
| `stack-approvals` | `tools/approvals` | `stackapprovals` | F0-F1 + librería (`pkg/model`, `pkg/store`) | no (F3) |
| `stack-anonymizer` | `tools/anonymizer` | `anonimizador` | 0.1.0 | proxy HTTP |
| `stack-bench` | `tools/bench` | `stackbench` | v1 | no (F4) |
| `stack-docs` | `tools/docs` | `stackdocs` | MVP (F1-F5) | **sí**, 10 tools |
| `stack-memory` | `tools/memory` | `mem` | F0 | no (F4) |
| `stack-deploy` | `tools/deploy` | — | este manifiesto | — |

## Convención cerrada

| Elemento | Regla | Excepciones |
|---|---|---|
| Directorio | `tools/<herramienta>` | producto en la raíz |
| Ejecutable | `stackpyme`, `stack<herramienta>` | `anonimizador`, `mem` |
| Estado oculto | `.stack<herramienta>/` | `stackpyme`: `~/.local/share/stack-pyme/tenants/<slug>/` |
| Base de datos | una por herramienta | el producto no comparte base con las piezas |

- Un binario por herramienta; sin base de datos compartida.
- Local-first, loopback, sin telemetría ni servicios externos obligatorios.
- Un módulo Go por herramienta (`go.work` en la raíz), Rust aparte.

## Prerequisitos

- Linux x86_64 (probado). `git`, `make`, `curl`, `sha256sum`.
- **Go 1.27.1+** para `stackpyme`, `stack-docs`, `stack-approvals` y `stack-bench`.
- **Rust stable** para `stack-anonymizer` y `stack-memory`.
- `~/.local/bin` en `PATH`.
- Sin cgo, sin Node ni Python para el núcleo de la familia.

```bash
git clone git@github.com:nestorPons/stack-pyme.git
cd stack-pyme
make build          # producto + herramientas Go → bin/
make rust           # solo si el perfil lo pide
make test
```

## Instalación por componente

```bash
# producto
./bin/stackpyme init --tenant <slug>
./bin/stackpyme doctor --tenant <slug>

# approvals (por proyecto donde escriba el agente)
cd /ruta/al/proyecto && stackapprovals init && stackapprovals doctor

# bench
cd /ruta/al/proyecto && stackbench init && stackbench doctor

# docs
cd /ruta/al/proyecto && stackdocs init --name "…" && stackdocs index && stackdocs doctor

# anonymizer
cp tools/anonymizer/config.example.toml config.toml && anonimizador --config config.toml
curl -fsS http://127.0.0.1:8787/health

# memory (F0: solo doctor/embed-test)
mem doctor
```

## Integración MCP (reglas comunes)

- Forma canónica: `mcp.servers.<clave>`; no mezclar con `mcp.<clave>`.
- Servidor `stdio`; `protocol: "legacy"` en servidores sin negociación reciente.
- `disabled: true` en `mcp.servers`; `enabled` es de la forma antigua.
- Sin `cwd` el servidor corre en el workspace actual: correcto para bases por proyecto.
- Si el binario no está en el `PATH` del harness, usar ruta absoluta.
- Nunca secretos en `opencode.json`; usar `environment`.
- Verificar con `opencode mcp list`.

## Checklist de aceptación

- [ ] `stackpyme doctor --tenant <slug>` sin fallos.
- [ ] `stackdocs doctor` sin fallos y `opencode mcp list` con `stackdocs` connected.
- [ ] Si hay anonymizer: `/health` responde y la `baseURL` apunta al proxy.
- [ ] Si hay approvals/bench/memory: `doctor` limpio y **sin** entrada MCP.
- [ ] Estados sensibles fuera de git: `.stackapprovals/`, `.stackbench/`,
      `config.toml`, `.env`, `~/.local/share/stack-pyme/`.

## Errores frecuentes

| Síntoma | Causa | Arreglo |
|---|---|---|
| MCP no arranca | binario fuera del `PATH` del GUI | ruta absoluta en `command` |
| `go: requires go >= 1.27` | toolchain antigua | actualizar Go |
| `no Go files in ./cmd/...` | binario no construido | `make tools` |
| `anonimizador` no responde | puerto ocupado | revisar `config.toml` y `/health` |
| `tenant ya existe` | config previa | `--force` solo si se quiere reiniciar |
| MCP de approvals/bench/memory | no implementado | usar CLI |

## Límites de la familia

- No ejecutar acciones de negocio sin aprobación humana.
- No exponer servicios en `0.0.0.0`; todo local por defecto.
- No crear GitHub Actions: releases manuales.
- No duplicar documentación de componentes aquí: enlazar su README.
- No presentar un plan como funcionalidad: manda la columna «Estado».
- `opencode-rag`, `sessions-control` y `sftui` no son `stack-*`.

## Mantenimiento

- Actualizar la tabla «Estado real» y la fecha al cambiar de fase.
- Registrar cada cambio en `docs/logs/AAAA-MM-DD-tema.md` (este repo usa
  StackDocs en `tools/docs`).
- Español, tablas y bullets; sin tutoriales largos.
