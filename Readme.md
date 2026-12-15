# Lighthouse · Match-3 for Unity

**Follow one swap from player input to a chain reaction.** Lighthouse is a Unity sample with a seeded tile board, animated swaps and a tower defense prototype. Clearing tiles earns energy in their color. You can change the board rules separately from the visuals.

**[Try the sample](#try-the-sample)** · [How the simulation works](Docs/architecture.md) · [Tower defense setup](Docs/td_setup.md)

<a href="https://buymeacoffee.com/fernandosluz"><img src=".github/buy-me-a-coffee.png" alt="Buy Me a Coffee" width="154" align="middle"></a>

![The purple tile trades places with the yellow tile above it. Three yellow tiles clear horizontally, then three red tiles line up vertically.](Docs/first-move.svg)

*One legal opening move on seed 12345.* The diagram uses different shapes for each color. The sample scene uses its own sprites.

## Try the sample

1. Open this repository as a Unity project. [The project file](ProjectSettings/ProjectVersion.txt) specifies **Unity 2022.3.17f1**.
2. Open [test_scene.unity](Assets/_scenes/test_scene.unity) in the editor and press **Play**. Leave the [sample level](Assets/Resources/ScriptableObjects/Levels/Match3Config_1.asset) at six columns, five rows and seed `12345`.
3. In the **third column from the left**, click the middle purple tile, then the yellow tile directly above it. Three yellow tiles clear on the middle row. Gravity creates a second match of three red tiles in the second column.
4. Change the seed and play again to explore a different opening board. Restore the original seed to reproduce the example.

## Where to change the rules

- [SimulationRunner](Assets/_scripts/Match3/Tools/SimulationRunner.cs) creates the board, fills it from the seed and resolves any matches before the first move.
- [AdjacentSwapValidator](Assets/_scripts/Match3/Domain/MoveValidator/AdjacentSwapValidator.cs) checks a proposed swap. [ResolverPipeline](Assets/_scripts/Match3/Domain/Resolver/ResolverPipeline.cs) removes matches, applies gravity and refills until the board settles.
- [MagicEnergySystem](Assets/_scripts/Match3/Application/Systems/MagicEnergySystem.cs) adds one unit per cleared tile. [TowerDefenseIntegration](Assets/_scripts/TowerDefense/Application/Integration/TowerDefenseIntegration.cs) can spend that energy to damage enemies.
- [AnimatedBoardView](Assets/_scripts/Match3/Presentation/Views/AnimatedBoardView.cs) draws the changes. [SimpleClickInput](Assets/_scripts/Match3/Presentation/Input/SimpleClickInput.cs) handles the two clicks.

## Build another scene

Follow the [scene setup guide](Docs/usage.md) to create your own level, wire the runner to the board and fit the camera. See the [configuration guide](Docs/configs.md) for the available assets, [events and telemetry](Docs/events.md) for debugging and the [documentation index](Docs/README.md) for the other components.

The [roadmap](Docs/roadmap.md) lists planned extensions.
