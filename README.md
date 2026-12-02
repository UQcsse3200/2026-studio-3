# The Fall of the Pantheon

The gods still carry out their duties, unaware that corruption has twisted their orders. In this turn-based deckbuilder, you play a lesser angel sent to free them. Choose a path up the sanctum, build your deck along the way, and face Vitium, the champion who still guards the summit.

## How to play

Choose **New Game**. **Enter Tutorial** starts a practice fight against a Bone Crawler and teaches you to play cards by dragging them onto a target. **Skip Tutorial** takes you straight into a run.

- **Choose a route.** Click a connected room on the map. At a fork, taking one branch closes off the other. Look ahead for fights, elite enemies, shops, events, and campfires as you plan your way to the boss.
- **Read the enemy’s intent.** The icon above an enemy shows what it plans to do. Spend your Energy on cards from your hand, then select **End Turn** to let the enemies act. Strike deals 6 damage immediately. Poison Dagger deals 4 on impact and another 3 at the start of each of the next three enemy turns. If an attack is coming, Defend gives you 5 Block. Played cards return to your hand as their cooldowns expire.
- **Prepare for the next fight.** Battle rewards can add cards to your deck, and shops sell cards and items for gold. Events offer other bargains. A wandering healer, for example, can sell you healing or give you a Bandage card. At a campfire, choose whether to recover health or upgrade a card. Upgrading Strike doubles its damage for the same Energy cost.

## Run the desktop game

Install a Java 21 JDK. From the repository root, use the included Gradle wrapper to launch the game.

```sh
cd source
./gradlew :desktop:run
```

On Windows, run `gradlew.bat :desktop:run` from the `source` directory.

## Project

The game is built in Java with libGDX on the University of Queensland’s UQ Game Engine. The project uses the [MIT license](LICENSE).

[Engine JavaDoc](https://uqcsse3200.github.io/game-engine/) · [SonarCloud report](https://sonarcloud.io/project/overview?id=UQcsse3200_2026-studio-3)
