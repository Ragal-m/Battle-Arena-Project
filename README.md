# Battle Arena

**Two players · One keyboard · JavaFX**

**Mahmoud Elragal** · Team project · December 19, 2025

Battle Arena is a local 2D duel. Each player starts with **100 HP**. Dodge projectiles, switch weapons mid-fight, and bring your opponent’s health to zero to win.

<p align="center">
  <img src="assets/archer.png" height="128" alt="Archer">
  &nbsp;&nbsp;&nbsp;
  <img src="assets/gunner.png" height="128" alt="Gunner">
  &nbsp;&nbsp;&nbsp;
  <img src="assets/mage.png" height="128" alt="Mage">
</p>

## My contributions

I built the weapon system for the original team project. In [Weapon.java](Weapon.java), I wrote the firing logic that checks how much time has passed since the last shot. Each weapon creates its own projectile and sets its damage, speed, color, and cooldown.

- [Bow](Bow.java) fires every 400 ms, the shortest cooldown of the three.
- [Spear](Spear.java) launches the fastest projectile but takes 800 ms to recharge.
- [Fireball](Fireball.java) deals the most damage at 20 HP per hit.

In this repository, I also fixed [character selection for both players](https://github.com/Ragal-m/Battle-Arena-Project/pull/1) and [Player 2’s right-arrow control](https://github.com/Ragal-m/Battle-Arena-Project/pull/2).

## Play a match

Choose a character and a weapon for each player, then select **Start Game**. Hold a direction while firing to aim. If you fire while standing still, the shot travels right.

| Action | Player 1 | Player 2 |
| :--- | :--- | :--- |
| Move and aim | W A S D | Arrow keys |
| Fire | F | L |
| Open weapon menu | R | U |

Select a new weapon from the menu to switch during a duel. After a win, **Restart** returns both players to character selection.

### Choose a weapon

| Weapon | Damage per hit | Cooldown | Best use |
| :--- | ---: | ---: | :--- |
| Bow | 10 | 400 ms | Fire frequently to keep your opponent moving. |
| Spear | 18 | 800 ms | Use the fastest projectile to catch a moving target. |
| Fireball | 20 | 700 ms | Land five hits to win from full health. |

## Run on Windows

I used **Code::Blocks** to run this project. The repository includes the Java source and artwork, but no Code::Blocks project file. To run it from PowerShell, use **JDK 25** and **JavaFX SDK 25.0.1**.

Install the JDK, extract the JavaFX SDK, and open PowerShell in the repository root. Adjust `$fx` to point to the SDK’s `lib` directory.

The game looks for images under `src`. The first two setup commands after `$fx` copy the bundled artwork into the expected folders.

```powershell
$fx = "$HOME/Downloads/javafx-sdk-25.0.1/lib"
New-Item -ItemType Directory -Force src | Out-Null
Copy-Item assets,resources -Destination src -Recurse -Force

javac --module-path $fx --add-modules javafx.controls,javafx.media -d out *.java
java --module-path $fx --add-modules javafx.controls,javafx.media -cp out battlearena.Main
```

## How the game works

- [GameController](GameController.java) reads keyboard input, updates player positions, checks projectile collisions, and decides when the match ends.
- [Player](Player.java) tracks movement, health, and the equipped weapon. [PlayerView](PlayerView.java) draws the character.
- [Weapon](Weapon.java) enforces the cooldown. Each weapon subclass creates its own [Projectile](Projectile.java) with a specific speed and damage value.
