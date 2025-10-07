# TrapCraft‑Royale — MVP jugable

Juego para Roblox donde cada ronda alterna roles: Builder (coloca trampas con presupuesto/tiempo) y Runner (intenta escapar). Este MVP incluye 3 trampas, validación anti “soft‑lock” y ciclo de rondas completo.

## Requisitos
- Roblox Studio actualizado.
- (Opcional) VS Code + Rojo para editar como proyecto de código: https://rojo.space/

## Estructura
```
src/
  ReplicatedStorage/
    Shared/
      Constants.lua
      TrapCatalog.lua
  ServerScriptService/
    GameInit.server.lua
    RoundManager.server.lua
    TrapPlacement.server.lua
    TrapValidator.module.lua
    ScoreSystem.server.lua
    PlayerData.server.lua
  StarterPlayer/
    StarterPlayerScripts/
      BuilderUI.client.lua
      TrapPlacer.client.lua
      RunnerHUD.client.lua
default.project.json
```

## Uso sin Rojo
1) En Roblox Studio, creá (si faltan):
- ReplicatedStorage/Shared (Folder)
- ServerScriptService
- StarterPlayer/StarterPlayerScripts

2) Creá cada script con los nombres de arriba y pega su contenido.

3) Presioná Play:
- Verás el ciclo Lobby → Build → Run → Results.
- Si sos Builder, verás presupuesto y selección de trampas (1, 2, 3).
- Click para colocar: 1) Pinchos, 2) Trampolín, 3) Campo Lento.

## Notas rápidas
- El juego crea “BuildZone” y la carpeta “PlacedTraps” si no existen.
- Parámetros (tiempos, presupuesto, distancias) en Shared/Constants.lua.
- Anti soft‑lock: no deja poner trampas cerca del SpawnLocation ni de “ExitZone” (agregá un Part llamado ExitZone para activar esa protección).

## Roadmap inmediato
- Multi‑builder por ronda y balanceo.
- Más trampas y efectos.
- Checkpoints y power‑ups extra.
- UI final de resultados y ranking.
- Persistencia (DataStore) para skins/coleccionables.

Licencia: MIT