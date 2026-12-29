---
name: mv3-ws-bridge
description: Valida cambios en la extensión Chrome MV3, offscreen document, puente WebSocket 127.0.0.1:8765-8785 (evitando 8766) y las 22 herramientas MCP en :8899.
---

# Verificación del puente MV3 y WebSocket

## Pasos
1. Revisa que los cambios en `packages/extension/` cumplan Chrome MV3 y mantengan la lógica dependiente de DOM/audio en el *offscreen document*.
2. Verifica la selección de puerto en `127.0.0.1:8765-8785`, evitando colisión con el puerto `8766` reservado/usado por OmniVoice.
3. Comprueba que el registro de las 22 herramientas MCP en `:8899` no rompa nombres ni esquemas de entrada/salida.
4. Ejecuta typecheck/build de los workspaces modificados (`npm run typecheck` o script equivalente en `package.json`).

## Checklist de verificación
- [ ] Cumplimiento MV3 y *offscreen document* intactos.
- [ ] Sin colisión con puerto `8766`.
- [ ] 22 tools MCP consistentes en `:8899`.
- [ ] Typecheck/tests en verde.
