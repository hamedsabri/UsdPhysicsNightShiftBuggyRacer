# NightShift Buggy Racer - A UsdPhysics RigidBody Simulation using Box3D

![NightShift Buggy Racer: the whole course laid out on the workbench](images/overview.png)

NightShift is a USD scene in which a toy buggy races through an obstacle course on a toymaker's
workbench at midnight.The buggy drives itself around the
course, and everything it hits, from toy blocks and marbles to dominoes, skittles and a swinging
mallet, reacts through physics.

The physics setup is described entirely with the standard
[UsdPhysics schemas](https://openusd.org/release/api/usd_physics_page_front.html): rigid bodies,
colliders, joints and physics materials. The simulation runs on
[Box3D](https://github.com/erincatto/box3d), Erin Catto's open-source rigid body physics engine,
through the Box3D plugin in [OpenUsdEditor](https://openusd-editor.com). The plugin reads the
physics description from the USD stage, builds a Box3D world from it, runs the simulation and
writes the resulting motion back into USD, where it can be baked to keyframes. Because the
simulation is deterministic, every run produces exactly the same result, and the baked animation
plays back in any USD viewer.

![The buggy scattering marbles past the start gate](images/marbles.jpg) ![The buggy on the seesaw](images/seesaw.jpg) ![The buggy leaving the seesaw beside the chain of dominoes](images/dominoes.jpg)
![The buggy ploughing through the skittles](images/skittles.jpg) ![The buggy driving into the block tower](images/tower.jpg) ![Physics Debug](images/debug_macos.png)

## Demo Video

[Watch](https://youtu.be/cEQAxabaC6I?si=hSVcGl7K0rKFn3Pj)

## Get the scene

| | |
|---|---|
| [**Simulation scene**](NightShift.usda) | The live physics set-up: rigid bodies, colliders, joints and the buggy's drive settings. Press play to simulate it. Requires [OpenUsdEditor](https://openusd-editor.com) with the Box3D plugin. It loads its models and textures from the `assets` folder.|
| [**Baked simulation**](NightShift.usdz) | The same run baked to keyframes, with the cameras, in one self-contained file. Plays in any USD viewer; no physics engine needed. |

`NightShift.usdz` is stored with [Git LFS](https://git-lfs.com), you need to run `git lfs install` before
cloning.

You can also get the scene via [Hugging Face hub](https://huggingface.co/datasets/home3d2001/OpenUsd_Physics_Showcase/tree/main/openusd-physics-showcase/night_shift)

## The course

The buggy takes on these obstacles in order:

1. A slalom around cotton reels
2. A wall of toy blocks
3. A ramp jump into a pile of marbles
4. Pencil bumps and a seesaw
5. A row of falling dominoes
6. A swinging mallet that knocks the buggy aside
7. Skittles, a block tower and the finish line

## What it uses

| UsdPhysics feature | Where it is used |
|---|---|
| Rigid bodies with mass and centre of mass | The buggy and every moving piece |
| Box, cylinder and sphere colliders | Blocks, reels, dominoes, marbles and skittles |
| Triangle mesh colliders | The tools and props around the course |
| Revolute joint | The seesaw |
| Spherical joint | The mallet |
| Joints with suspension, motor and steering | The buggy's wheels |
| Physics materials (friction and bounce) | Tyres, wood, toy blocks and glass |
| Bodies that start asleep | The tower, which stays still until something hits it |

***NOTE***: The wheel and vehicle settings are an OpenUsdEditor extension built on top of plain
UsdPhysics joints. For now, the buggy only drives in OpenUsdEditor.

## How the buggy drives

[![Diagram of the buggy: an exploded view of its rigid bodies and wheel joints, its colliders, and how it steers and sets its wheel speeds](images/buggy_diagram.png)](images/buggy_diagram.png)

### Wheel joints

Each of the four wheels is connected to the chassis by a plain `UsdPhysics.Joint` marked with
`usde:joint:kind = "wheel"`. The Box3D plugin turns each one into a Box3D wheel joint, which
handles suspension, spinning and steering in a single joint. Each wheel joint has the following
settings:

| Attribute | What it does |
|---|---|
| `usde:wheel:radius` | The size of the wheel, used to work out how fast it should spin for a given speed |
| `usde:wheel:suspensionHertz`, `suspensionDamping` | The suspension spring: how stiff it is, and how quickly it stops bouncing |
| `usde:wheel:suspensionLower`, `suspensionUpper` | How far the wheel can travel up and down |
| `usde:wheel:drive`, `maxDriveTorque` | Whether the wheel has a motor, and how strong it is (all four wheels are driven) |
| `usde:wheel:steer`, `maxSteerAngle` | Which wheels steer, and how far they can turn (only the front wheels steer) |
| `usde:wheel:steerHertz`, `steerDamping`, `maxSteerTorque` | How firmly the steering holds its angle |

### Driving Mechanism

The wheels attached to a chassis together form a vehicle, which the plugin drives on every
simulation step:

- `usde:vehicle:path` on the chassis points to a curve, `/NightShift/Route`. The buggy follows this
  curve by always steering towards a point a short distance ahead of it.
- `usde:vehicle:lookAhead` sets how far ahead that point is. A longer distance gives smoother,
  wider turns.
- `usde:vehicle:speed` on the route sets a target speed for each point along the curve. This is
  how the buggy slows down before the hairpin turns and speeds up on the straights, wherever it
  happens to be at the time.
- A built-in differential lets the outer wheels spin faster than the inner ones when the buggy
  turns, just like on a real car.


## Licence

This project is released under the MIT licence; see [LICENSE](LICENSE). The scene uses third-party
models, textures and an HDRI under their own licences (CC BY 4.0 for the buggy and CC0 for
everything else); see [CREDITS.md](CREDITS.md).
