# Thorne

Thorne is a 2D action platformer prototype built in Godot 4.3 with GDScript. The same stretch arm can hit an enemy, catch a ledge or turn a jump into a swing. When the ledge moves, the hand travels with it.

![Path through the test scene. Jump, aim up and right with X, swing under the platform, then jump off.](docs/grapple-path.png)

## Try the swing

1. Import [project.godot](project.godot) in Godot 4.3. Open [levels/testing/main.tscn](levels/testing/main.tscn) and run the **current scene** (F6). This scene enables all four movement abilities. Running the project (F5) starts [level one](levels/1/level1.tscn) with abilities locked.
2. With no controller connected, run right and jump over the first enemy. Jump again as you approach the long overhead platform.
3. Hold **↑ + →** and press **X**. Keep **X** down until the hand catches the underside of the platform. Thorne starts swinging automatically.
4. Release **X**. Press **Space** on the upswing to jump off, or tap **X** again to drop.

The diagram traces a keyboard run through the test scene. The dotted line follows the jumps. The solid arc shows the part of the swing where the hand stays anchored.

## How the grapple works

- [Aiming and impact](characters/thorne/arm.gd) · The wrist checks straight ahead first. If the ray misses, it checks alternating angles on either side. A hit on an enemy deals damage and retracts the arm. A hit on a wall records an anchor.
- [Moving platforms](characters/thorne/arm.gd) · For a moving wall, the hand stores its offset from the wall's origin. Each physics step adds the offset to the wall's new position, so the hand stays on the same spot as the wall translates.
- [Swing motion](characters/thorne/swing.gd) · The player moves along the tangent to the swing circle, gaining speed on the way down and slowing on the way up. After collision handling, the controller projects the player back onto the circle to keep the swing radius fixed.
- [Landing and climbing](characters/thorne/grounded.gd) · The controller remembers jumps pressed just before landing and allows a short jump window after leaving a ledge. It samples the wall across the player's height before switching to [climb movement](characters/thorne/wall.gd).

## Controls

| Action | Keyboard | Controller |
| --- | --- | --- |
| Move or climb | Arrow keys | Left stick or D-pad |
| Jump or jump off | Space | South face button |
| Aim when firing | Arrow keys, including diagonals | Left stick, or right stick to override |
| Fire or detach | X | Right trigger |
| Pull toward an anchor | D | Left trigger |
| Start a swing while attached in midair | S | Left shoulder |
| Slash | A | West face button |

The controller takes priority for aiming when connected. Which moves are available depends on the scene.

<details>
<summary>More code and level details</summary>

- [Thorne](characters/thorne/Thorne.gd) handles health, hits and camera tracking. Movement scripts share a [state base](master/state.gd).
- The [test scene script](levels/testing/main-s.gd) enables the [global flags](master/global.gd) for the stretch arm (`rubber`), swing (`radian`), wall movement (`glue`) and pull (`hook`).
- The [ground enemy](characters/baddies/grongy/grongy.gd) chases the player and takes knockback. The [flying enemy](characters/baddies/fairy/fairy.gd) fires [projectiles](characters/baddies/fairy/puff.gd). The [moving hazard](characters/baddies/monkey/monkey.gd) interrupts movement.
- In scenes with a [teleport marker](levels/testing/teleport.gd), **K** moves the player to the marker and resets the spawn point.
- [Buttons](interactive/button.gd) drive [doors](interactive/door.gd). [Checkpoints](master/Checkpoint.gd) update the respawn location for [death zones](master/death%20zone.gd).
- [Level one](levels/1/level1-s.gd) handles water, the boss and the [scene transition](master/scene_master.gd). [Level two](levels/2/level_2.tscn) adds [flying enemies](levels/2/fairy_spawn.gd) and a [moving log](levels/2/log.gd).

</details>
