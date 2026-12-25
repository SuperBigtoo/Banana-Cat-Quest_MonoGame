# Banana Catto Quest

![Banana Catto Quest](Content/ScreensUsed/I'm%20a%20bad%20boi.png)

A casual 2D side-scrolling adventure developed with MonoGame.

## Game Info

| Item | Details |
| --- | --- |
| Game Title | Banana Catto Quest |
| Type | Casual |
| Rating | Everyone |
| Target Audience | Kids and teenagers, ages 8-18 |
| Game Mode | Single player |
| Platform | PC |

## Game Outline

Banana Catto Quest is a 2D side-scrolling game. From the opening screen, the player can learn to control the main character, Banana Catto, using the key bindings shown beside the play area.

The player collects Banana Items for attack power, while Banana Bot is introduced as the starting enemy. Once the player begins the game, the enemies immediately move toward Banana Catto and attack.

## Character

![Banana Catto player](Content/Objects/Player/Banana_Idle_1.png)

The player controls **Banana Catto**, a Fruity Catto character who explores every section, defeats enemies, and fights the boss.

### Controls

| Action | Key |
| --- | --- |
| Move left | Left Arrow |
| Move right | Right Arrow |
| Jump | Up Arrow |
| Attack | Spacebar |

Banana Catto attacks enemies by throwing a character-themed shout or cry.

![Controls](Content/ScreensUsed/control_keys.png)

## Game Story

The player becomes Banana Catto, a resident of the Fruity Catto Planet. The Fruity Catto neighbors send Banana Catto to stop an invading conqueror named **Inc the Conqueror** and his transformed army.

Inc the Conqueror has kidnapped Banana Catto villagers and transformed some of them into Banana Bots, mechanical enemies that serve his invasion force.

Banana Catto must travel through the enemy-filled sections, reach the enemy research base, destroy the transformed troops, and drive Inc the Conqueror from the planet. The final objective is to defeat **Inc the Conqueror: Prime**, the leader of the invasion.

## Gameplay

The player advances through multiple sections and reaches a boss room. Each section contains enemies and useful dropped items that help Banana Catto continue the adventure.

The challenge increases from section to section through larger enemy numbers and stronger enemy abilities.

## Game World and Experience

The game begins with a bright, cheerful, and friendly adventure atmosphere. Fruit characters with cat faces, colorful backgrounds, and supportive background music create a lighthearted mood without a serious tone.

As the player reaches the Boss Room, the background music changes to a more intense and serious style for the final battle.

| World View | Visual |
| --- | --- |
| Overworld | ![Game background](Content/ScreensUsed/BG_game_1.png) |
| Later section | ![Later section](Content/ScreensUsed/BG_game_3.png) |

## Game Mechanics

### Movement and Combat

- Move left or right in a 2D side-scrolling view.
- Jump to avoid attacks and reach areas.
- Attack nearby enemies with Spacebar.

### Banana Item

![Banana Item](Content/Objects/items/banana_item.png)

Collecting Banana Items increases Banana Catto's attack power:

- Every 2 Banana Items increase player damage by 5.
- Certain collection milestones also increase the player's attack knockback level.
- Higher knockback levels push enemies farther away after being hit.

### Heart Item

![Heart Item](Content/Objects/items/health_item.png)

Collecting a Heart Item restores 10 HP. For example, collecting 2 Heart Items restores 20 HP. Collected HP has no maximum cap in the game design.

### Health Bar

| 100% | 80% | 60% | 40% | 20% |
| --- | --- | --- | --- | --- |
| ![Health 100](Content/ScreensUsed/UI/healthbar_100.png) | ![Health 80](Content/ScreensUsed/UI/healthbar_80.png) | ![Health 60](Content/ScreensUsed/UI/healthbar_60.png) | ![Health 40](Content/ScreensUsed/UI/healthbar_40.png) | ![Health 20](Content/ScreensUsed/UI/healthbar_20.png) |

### Puzzle Door

A special puzzle mechanic appears once in the game. The player must bring the door key, **Choco Milk**, close to the marked door position. The door then opens and allows the player to continue.

## Enemies

The game contains three enemies: two normal enemies and one boss.

### Banana Bot

![Banana Bot](Content/Objects/Enemies/BananaBot/BananaBot_Idle_1.png)

Banana Bot resembles Banana Catto. It is a transformed Fruity Catto forced to become part of Inc the Conqueror's army. It is generally less powerful than the other enemy types.

### Inc the Conqueror

![Inc the Conqueror](Content/Objects/Enemies/Inc_the_Conqueror/Inc_the_Conqueror_Idle_1.png)

Inc the Conqueror is a normal enemy with above-average speed and attack power. It is stronger than Banana Bot and requires more caution during combat.

### Inc the Conqueror: Prime

![Inc the Conqueror: Prime](Content/Objects/Enemies/Inc_the_Conqueror/Inc_the_Conqueror_floating.png)

Inc the Conqueror: Prime is the game's only boss and an upgraded form of Inc the Conqueror. It is larger and has two phases:

1. **Phase One:** Normal movement and attack speed.
2. **Phase Two:** Activated after enough damage is dealt. The boss becomes faster and more powerful.

## Original Game Design Document

The README content above is derived from the 10-page game design document.

- [Game Info and Game Outline](Doc/README-Images/page-1.png)
- [Game Story and Gameplay](Doc/README-Images/page-2.png)
- [Character and Game World](Doc/README-Images/page-3.png)
- [Game Mechanics](Doc/README-Images/page-4.png)
- [Puzzle Door Mechanic](Doc/README-Images/page-5.png)
- [Enemies](Doc/README-Images/page-6.png)
