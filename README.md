# paradaim-foxglove-assets

Robotmodel (UR5e + Robotiq Hand-E) en celmodel voor Foxglove. De mappen `ur5e_hand_e/` en `cel/` worden
bij elke push naar `master` van `planner` automatisch bijgewerkt; wijzig ze hier niet met de hand.

**In Foxglove:** 3D-paneel → Custom layers → Add URDF → Source "URL":

    https://raw.githubusercontent.com/MarkHeeling/paradaim-foxglove-assets/main/ur5e_hand_e/ur5e_hand_e_foxglove.urdf

De layout `configs/foxglove/paradaim_layout.json` uit `planner` doet dit al. De meshes van de UR5e komen uit
`ur_description` van Universal Robots (BSD-3-Clause).

De extensie zelf staat in `paradaim-foxglove-panel` en wordt via de Foxglove-organisatie verspreid.
