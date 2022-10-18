# API
The Superverse API is extremely capable since the entire plugin acts as a framework for superheroes. Please see the table of contents below in order to get started with making your very own addon.

It is important to know that it is not necessary to program your own saving/loading/serialization for superheroes, as this is all managed internally to save you the hassle of doing so.
# Table of Contents
* [Adding your own custom ability](#Adding-your-own-custom-ability)
* [Adding your own custom superhero](#Adding-your-own-custom-superhero)
* [Registering your custom superhero](#Registering-your-custom-superhero)

# Adding your own custom ability
Adding your own ability is as simple as extending the Ability class, and providing the required arguments to instantiate it. 
* All functions retaining the boss bar and cooldowns are procedurally generated.
* Abilities abide by polymorphism, and therefore any variables declared within your class will be local to the user, meaning they are per-player and not global for the whole ability.
* When the player leaves the game, or the server restarts/reloads, both onAbilityEnd() and onCooldownEnd() are called to clean-up.
* It is not necessary to register an ability. This is done automatically once it is added to a superhero.
## Example ability
```java
public class CustomAbility extends Ability {

	private static String abilityName = "My Custom Ability"; // The name of our ability
	private static String description = "This ability does nothing yet, what will you make it do?"; // The description of our ability
	private static int cooldownTicks = 200; // The total amount of ticks between uses of the ability
	private static int abilityDuration = 100; // How long the ability will last for once activated
	private static int unlockLevel = 1; // The superhero level required to use the ability (Default: 0)

	public CustomAbility() {
		super(abilityName, description, cooldownTicks, abilityDuration, unlockLevel);
	}

	// Code to be called when the ability is activated. "player" refers to the player who activated the ability.
	@Override
	public void onPerform(Player player) {
	}

	// Code to be called when the ability ends (After abilityDuration ticks)
	@Override
	public void onAbilityEnd(Player player) {
	}

	// Code to be called when the cooldown ends (After cooldownTicks ticks)
	@Override
	public void onCooldownEnd(Player player) {
	}
}
```
## Other internal methods inherited by the Ability class
```java
getBar(Player player);
```
Returns the BossBar object displayed for the player. 
* Please only touch this if you absolutely know what you are doing, all boss bar calculations are done internally.

```java
isRefreshed(Player player);
```
Returns a boolean of whether or not the ability is refreshed.
* This should only be called provided getBar(Player player) is not null.

```java
getAbilityDuration();
```
Returns an integer of the ability duration, measured in ticks.

```java
getName();
```
Returns a String of the ability name.

```java
getDescription();
```
Returns a String of the ability description.

```java
getCooldownTicks();
```
Returns an integer of the ability cooldown, measured in ticks.

```java
getUnlockLevel();
```
Returns an integer of the required superhero level to use the ability

# Adding your own custom superhero
Adding your own superhero is even easier. Since all special characteristics of superheroes are managed through abilities, all you need to do is register them to a class extending Superhero.

It is also worth noting while we only supply CustomAbility to the superhero in the example below, it can take an ArrayList of abilities, or you can manually add unlimited ability arguments for the superhero to use.
## Example superhero
```java
import org.bukkit.Color;

public class CustomSuperhero extends Superhero {
  
	private static String name = "My First Superhero"; // The name of our superhero
	private static Color potionColor = Color.fromRGB(100, 255, 0); // The color our potion item will appear in game (For the primary GUI and sryinges)

	public CustomSuperhero() {
		super(name, potionColor, new CustomAbility());
	}
}
```

# Registering your custom superhero
Registering a superhero for Superverse to use is super simple, all you need to do is instantiate your class within your plugins onEnable() method.
### Example
```java
new CustomSuperhero();
```