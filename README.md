# Backrooms Chase

A small first-person horror prototype made in **Unity 6** and **C#**. You are in a Backrooms-style maze with a zombie that follows you.

This is an early learning project about NavMesh pathfinding. For my current horror game, see [The Endless Hallway](https://github.com/Basit0012/Game/tree/feat/production-vertical-slice).

## What it does

- First-person movement, looking, jumping and crouching
- A zombie that finds a path to the player on a baked NavMesh ([`EnemyFollow.cs`](Assets/Scary%20Zombie%20Pack/EnemyFollow.cs))

**Tech:** Unity 6 (6000.3), C#, URP, AI Navigation (NavMesh), Git LFS

## Known issues and planned fixes

- [ ] **The enemy always knows where you are.** It needs sight and hearing checks, and patrol and search states.
- [ ] **No win or lose state.** Being caught does nothing yet.
- [ ] **The path is recalculated every frame.** It should update on a timer.
- [ ] **No menu, sound design or downloadable build.**

## Run it

1. Install [Git LFS](https://git-lfs.com), then clone this repository.
2. Open it in Unity 6000.3.10f1 or a later 6000.3 version.
3. Open `Assets/Scenes/SampleScene.unity` and press Play.

## Credits

The Backrooms model, zombie character and animations, and Mini First Person Controller are third-party assets and belong to their creators. My own code is the enemy follow script.
