# API
The Superverse API is extremely capable since the entire plugin acts as a framework for superheroes. Please see the table of contents below in order to get started with making your very own addon.

It is important to know that it is not necessary to program your own saving/loading/serialization for superheroes, as this is all managed internally to save you the hassle of doing so.
# Table of Contents
* [Creating an ability](#Creating-an-ability)
* [Creating a superhero](#Creating-a-superhero)
* [Registering your superhero](#Registering-your-superhero)

# Creating an ability
Adding your own ability is as simple as extending the `Ability` class, and providing the required arguments to instantiate it. 
* All functions retaining the boss bar and cooldowns are procedurally generated.
* Abilities abide by polymorphism, and therefore any variables declared within your class will be local to the user, meaning they are per-player and not global for the whole `Ability`.
* When the player leaves the game, or the server restarts/reloads, both `onAbilityEnd()` and `onCooldownEnd()` are called to clean-up.
* It is not necessary to register an `Ability`. This is done automatically once it is added to a superhero.
## Example Ability
```java
public class CustomAbility extends Ability {

	private static String abilityName = "My Custom Ability"; // The name of the ability
	private static String description = "This ability does nothing yet, what will you make it do?"; // The description of the ability
	private static int cooldownTicks = 200; // The total amount of ticks between uses of the ability
	private static int abilityDuration = 100; // How long the ability will last for once activated
	private static int unlockLevel = 1; // The superhero level required to use the ability (default: 0)

	public CustomAbility() {
		super(abilityName, description, cooldownTicks, abilityDuration, unlockLevel);
	}

	// Code to be called when the ability is activated. "player" refers to the player who activated the ability.
	@Override
	public void onPerform(Player player) {
	}

	// Code to be called when the ability ends (After abilityDuration ticks) "player" refers to the player who activated the ability.
	@Override
	public void onAbilityEnd(Player player) {
	}

	// Code to be called when the cooldown ends (After abilityDuration + cooldownTicks ticks) "player" refers to the player who activated the ability.
	@Override
	public void onCooldownEnd(Player player) {
	}

	// Code to be called periodically while the ability is selected (After Variables.Ambience-Refresh-Rate ticks in the config.yml) "player" refers to the player who has the ability selected.
	@Override
	public void onAmbience(Player player) {
	}

}
```
## Other internal methods inherited by the Ability class
```java
getBar(Player player);
```
Returns the `BossBar` object displayed for the player. 
* Please only touch this if you absolutely know what you are doing, all boss bar calculations are done internally.

```java
isRefreshed();
```
Returns a boolean of whether or not the `Ability` cooldown has ended.

```java
isActive();
```
Returns a boolean of whether or not the `Ability` is active currently.

```java
getAbilityDuration();
```
Returns an `int` of the `Ability` duration, measured in ticks.

```java
getName();
```
Returns a `String` of the `Ability` name.

```java
getDescription();
```
Returns a `String` of the `Ability` description.

```java
getCooldownTicks();
```
Returns an `int` of the `Ability` cooldown, measured in ticks.

```java
getUnlockLevel();
```
Returns an `int` of the required `Superhero` level to use the `Ability`

```java
getTotalDuration();
```
Return an `int` of the sum of `getAbilityDuration()` and `getCooldownTicks()`

```java
getAmbienceTicks();
```
Return an `int` of the sum of how frequently in ticks the `onAmbience()` method will be called

# Creating a superhero
Adding your own `Superhero` is even easier. Since all special characteristics of superheroes are managed through abilities, all you need to do is register them to a class extending `Superhero`.

It is also worth noting while we only supply CustomAbility to the `Superhero` in the example below, it can take an `ArrayList` of `Ability` objects, or you can manually add unlimited `Ability` arguments for the superhero to use.
## Example Superhero
```java
import org.bukkit.Color;

public class CustomSuperhero extends Superhero {
  
	private static String name = "My First Superhero"; // The name of the superhero
	private static Color potionColor = Color.fromRGB(100, 255, 0); // The color the potion item will appear in the primary GUI and syringes. Can be null.

	public CustomSuperhero() {
		super(name, potionColor, new CustomAbility());
	}

}
```
## Other internal methods inherited by the Superhero class
```java
getPotionColor();
```
Will return the color the potion uses for syringes and within GUI's
* If the color supplied was null, it will return Color.TEAL

```java
getAbility();
```
Will return the selected `Ability`
* If no `Ability` is selected, it will return null

```java
getSelectedAbility();
```
Will return the selected `Ability` index as an `int`

```java
setSelectedAbility(int selectedAbility);
```
Will set the `Ability` index

```java
hasCachedAbility();
```
Will return `true` provided an `Ability` is still cooling down. Do not use any other methods retaining to the cache, they are for internal use only and will cause issues.

```java
getName();
```
Returns the name of the superhero

```java
getAbilities();
```
Returns an `ArrayList` of the abilities the `Superhero` has

```java
getLevel();
```
Returns the level of the `Superhero`

```java
setLevel(int level);
```
Sets the level of the `Superhero`

# Registering your superhero
Registering a `Superhero` for Superverse to use is super simple, all you need to do is instantiate your class within your plugins `onEnable()` method.
### Example
```java
public class MyPlugin extends JavaPlugin {

	@Override
	public void onEnable() {
		new CustomSuperhero();
	}

}
```

---
[Back to top](#API)