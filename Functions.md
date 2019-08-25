CombatDetectorAPI comes with 4 different functions
## Functions
* initialize(Long frequency, int duration, boolean isPotionFighting, boolean anyPotion, List<String> potionList, boolean isSplashFighting, boolean isLingeringFighting)
This function is a bit different and is explained in the initialize section of the wiki
* isInCombat(Player player)
Returns true if the player is in combat
* getPlayers()
Returns all the player in combat
* removePlayer(Player player)
Remove the player from combat (calling the PlayerLeaveCombatEvent for this player)

Here are examples of these functions:
```java
@EventHandler
private void onPlayerLeave(PlayerQuitEvent event) {

	final Player player = event.getPlayer();

	if(CombatDetectorAPI.isInCombat(player))
	        Punishment.punishPlayer(player, "You left while in combat");

}
```