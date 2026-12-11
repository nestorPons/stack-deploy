# 2026-12-11 — Manifiesto inicial de stack-deploy

- Se crea `AGENTS.md` como punto de entrada para instalar e integrar la familia
  `stack-*` en sistemas nuevos.
- Estado verificado contra README y código: `stack-docs` MCP con 10 tools
  (el README dice 9; el código expone 10), `stack-anonymizer` 0.1.0,
  `stack-approvals` F0–F1, `stack-bench` F0–F2, `stack-memory` F0.
- Repos publicados: `stack-docs` y `stack-anonimizador`. Pendientes de remoto:
  `stack-approvals`, `stack-bench`, `stack-memory`.
- Verificado con `git ls-remote`: solo los dos primeros responden por HTTPS.
- Solo `stack-docs` se documenta como integración MCP operativa; el resto queda
  como CLI hasta que implementen sus fases MCP.
- Publicado en GitHub como repo público `nestorPons/stack-deploy`, rama `main`.
