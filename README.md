# REBOUND

A 2.5D maze ball adventure game made in Unity (2021). Aim with the mouse, charge a shot and launch the ball, bouncing it off walls through mazes to reach the goal.

- ▶️ **Gameplay video:** https://www.youtube.com/watch?v=TaoZuNrTU3g
- 🎮 **Play it:** https://single-mark-desk.itch.io/rebound
- 🌐 **Portfolio:** https://panendraommina.github.io

## Team

| Who | Role |
|---|---|
| **Panendra Ommina** | Programmer: all gameplay code in C# |
| **Gaurav** | Level design, game design, art & assets, audio |

## How I built this

- **All gameplay code in this repository was written by me in 2021**, as the programmer in a team of two (Gaurav handled level design, game design, art and audio).
- In 2026 I went back and added comments and notes to my scripts myself.
- **This README was written with help from Claude** (Anthropic's AI assistant), which is why its commit lists Claude as a co-author. No game code in this repository was written by AI.

## Controls

| Input | Action |
|---|---|
| Mouse | Aim |
| Hold **Space** | Charge the shot (the power meter swings up and down) |
| Release **Space** | Launch the ball |
| **R** | Restart from the last checkpoint |
| **Esc** | Pause and open the upgrade menu |

## Systems I built

| System | What it does | Code |
|---|---|---|
| Charge-and-launch shot | Power meter loops while Space is held; release applies one impulse in the aimed direction | [`Sphere.cs`](Assets/Scripts/player/Sphere.cs) |
| Laser aim guide | Previews the shot with a line that reflects off mirrors (recursive raycast + `Vector3.Reflect`) | [`Laser_Beam.cs`](Assets/Scripts/player/Laser_Beam.cs), [`Shoot_Laser.cs`](Assets/Scripts/player/Shoot_Laser.cs) |
| Aiming | Rotates the ball smoothly toward the mouse | [`Rotation_Handler.cs`](Assets/Scripts/player/Rotation_Handler.cs), [`Movement.cs`](Assets/Scripts/player/Movement.cs) |
| Respawn | Spawns a new ball at the last checkpoint (or the start) and re-links it to the power meter, laser and score | [`Sphere_Maintainer.cs`](Assets/Scripts/player/Sphere_Maintainer.cs) |
| Checkpoints | Save the ball's position when touched | [`Checkpoint.cs`](Assets/Scripts/Prototypes/Checkpoint.cs) |
| Level objects | Bounce walls, stone walls, breakable walls, deadly obstacles, portals, collectible orbs, goal | [`Prototypes/`](Assets/Scripts/Prototypes) |
| Upgrade system | Spend orbs on a longer aim laser or a stronger launch, 3 levels each, rising cost | [`Upgrade_System.cs`](Assets/Scripts/Gameplay%20scenes%20mechanisms/Upgrades_system/Upgrade_System.cs) |
| Camera | Follows the ball within level bounds and pans to the finish at the start of each level | [`Camera_position.cs`](Assets/Scripts/Gameplay%20scenes%20mechanisms/Camera_position.cs) |
| Level unlocking | Unlocks levels as you complete them | [`Level_Mechanism.cs`](Assets/Scripts/Gameplay%20scenes%20mechanisms/Level_Mechanism.cs) |
| Menus, settings, audio | Menu flow, volume settings, sound playback by name | [`Menu_Manager.cs`](Assets/Scripts/Gameplay%20scenes%20mechanisms/Menu_Manager.cs), [`Audio_Manager/`](Assets/Scripts/Gameplay%20scenes%20mechanisms/Audio_Manager) |

## Core problem: the charge-and-launch shot

Every level is played through one action, so the shot had to feel right. While Space is held, the power meter fills and empties in a loop and the launch force follows it. On release, the ball gets a single impulse in the aimed direction and the meter resets. The force multiplier comes from the upgrade system, so a launch upgrade makes every shot stronger.

See `Add_Force()` and `Tune_the_force()` in [`Sphere.cs`](Assets/Scripts/player/Sphere.cs).

## Hardest problem: the laser reflecting off mirrors

The aim line had to bounce off mirrors to show where the ball would go. I used a recursive raycast: cast a ray from the ball; if it hits a mirror, reflect the direction with `Vector3.Reflect` using the surface normal and cast again from the hit point. Each point goes into a list that a LineRenderer draws, so the line can bounce any number of times.

See `Cast_Ray()` and `check_Hit()` in [`Laser_Beam.cs`](Assets/Scripts/player/Laser_Beam.cs).

## Open the project

1. Install **Unity 2020.3.49f1** (any 2020.3 LTS version should work).
2. In Unity Hub, choose **Add project from disk** and select this folder.
3. Open the **Main Menu** scene and press Play.

## Third-party assets

Art and effects packs from the Unity Asset Store, used under their licences: AS Magic Aura Construction Kit (Free), Cartoon Temple Building Kit, DL Fantasy RPG Effects, Free Asset – 2D Handcrafted Art, Hovl Studio effects, Magic Particles Lite, and SineVFX Post Processing.
