## What is it ?

CombatDetectorAPI uses an event system providing you a very easy way to create functionalities based on the API. With such a system, you just have to call the event just like any other event; the rest is completely up to you.

## How to use ?
Please read the initialize section before

As explained above, you just have to call the event like any other. Here are the 2 different events:
* PlayerEnterCombatEvent
* PlayerLeaveCombatEvent

These 2 events are pretty self explanatory

### PlayerEnterCombatEvent
A player is, depending on the settings you chose in the initialize function, considered in combat when the following occurs:
* A player damages another entity by punching (with or without an item in main hand) it
* A player is punched by another entity (with or without an item in main hand)
* A player hits another entity with a projectile
* A player is hit by a projectile
* A player throws a lingering or a splash potion
* A player is damaged by any potion effect
* A player drinks a (specific) potion

***

* event.getPlayer() returns the player involved in this event
* PlayerEnterCombatEvent is cancellable, meaning that you can prevent the involved player to be considered in combat by the API

Here is an example of how to use this event:
```java
@EventHandler
private void onPlayerJoinCombat(PlayerEnterCombatEvent event) {

        final Player player = event.getPlayer();

	if(player.getGameMode() == GameMode.CREATIVE) {

		player.sendMessage(ChatColor.RED + "You are in creative mode you cheater");
		event.setCancelled(true);

	} else
		player.sendMessage(ChatColor.GREEN + "Fight, kill, but don't hurt yourself");

}
```

### PlayerLeaveCombatEvent
A player is considered out of combat when the following occurs:
* A player hasn't triggered the PlayerEnterCombatEvent for 10 secs (will be later customizable in the initialize function)
* A player has been manually removed from combat through the removePlayer(Player) function

***

* event.getPlayer() returns the player involved in this event
* PlayerLeaveCombatEvent is not cancellable

Here is an example of how to use this event:
```java
@EventHandler
private void onPlayerLeaveCombat(PlayerLeaveCombatEvent event) {

        event.getPlayer().sendMessage(ChatColor.GREEN + "Still alive ?");

}
```