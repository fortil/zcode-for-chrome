# Arquitectura Chrome MV3 y puente WebSocket

- Mantén cumplimiento estricto de Chrome Manifest V3: sin código remoto ejecutable y usando *offscreen document* para operaciones que no corren en el *service worker*.
- El puente WebSocket local usa el rango `127.0.0.1:8765-8785`. Evita el puerto `8766` porque colisiona con OmniVoice en `video-animado`.
- Conserva las 22 herramientas MCP expuestas en `:8899` y sincroniza esquemas/tipos entre paquetes del monorepo.
- No incluyas artefactos internos de proceso en el repositorio (revisa `AGENTS.md`).
