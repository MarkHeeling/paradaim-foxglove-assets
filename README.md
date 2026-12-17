# paradaim-foxglove-assets

Robotmodel (UR5e + Robotiq Hand-E) en celmodel voor Foxglove. De mappen `ur5e_hand_e/` en `cel/` worden
bij elke push naar `master` van `planner` automatisch bijgewerkt. Wijzig ze hier dus niet met de hand.

**In Foxglove:** 3D-paneel → Custom layers → Add URDF → Source "URL":

    https://raw.githubusercontent.com/MarkHeeling/paradaim-foxglove-assets/main/ur5e_hand_e/ur5e_hand_e_foxglove.urdf

De layout `configs/foxglove/paradaim_layout.json` uit `planner` doet dit al. De meshes van de UR5e komen uit
`ur_description` van Universal Robots (BSD-3-Clause).

De extensie zelf staat in `paradaim-foxglove-panel` en wordt via de Foxglove-organisatie verspreid.

## Vereisten en versies

Geen code, alleen bestanden. Nodig: de Foxglove-app (of een andere viewer die URDF en glTF leest).

## Architectuur

```
ur5e_hand_e/
  ur5e_hand_e_foxglove.urdf   UR5e met Hand-E voor Foxglove (verwijst naar de meshes en naar cel/)
  ur5e_hand_e.urdf            dezelfde robot zoals planner en cuRobo hem gebruiken
  *.xrdf                      botsbollen voor cuRobo
  ur_description/meshes/      meshes van de UR5e
cel/
  paradaim_cel.glb            het celmodel, ook zonder blad (paradaim_cel_zonder_blad.glb)
  blad_met_gaten.glb          het werkblad met het gatenraster
  hand_e*.glb                 Hand-E en de twee vingers
  cell.yaml                   het botsmodel van de cel (vormen en maten)
```

De bron is `assets/ur5e_hand_e/` en `assets/cell/` in `planner`. De workflow `sync-foxglove-assets` daar
kopieert ze naar deze repo.

## Referenties

| Wat | Waar | Bron | Licentie | Datum |
|---|---|---|---|---|
| UR5e-meshes en URDF | `ur5e_hand_e/` | <https://github.com/UniversalRobots/Universal_Robots_ROS2_Description> | BSD-3-Clause | 14-08-2026 |
| Celmodel en Hand-E | `cel/*.glb` | CAD van de PARADAIM-cel | intern | 26-08-2026 |
