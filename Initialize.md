## What is it ?
CombatDetectorAPI uses a special function, initialize, to register the API parameters. With this system you can customize the API without the need of a configuration file that would have to be edited by the final user

This step is essential for the plugin to work. Without calling this function, the API listener is not registered and nothing will occur

## How to use
The most common and simple way to use the function is to call it in the onEnable() function in your main file of your plugin

There are 3 ways of calling the initialize function:
1. initialize(Long frequency, boolean isPotionFighting)
2. initialize(Long frequency, int duration, boolean isPotionFighting)
3. initialize(Long frequency, int duration, boolean isPotionFighting, boolean anyPotion, List<String> potionList, boolean isSplashFighting, boolean isLingeringFighting)

### API parameters
* (Long) frequency will set how often (in ticks) the API will check for players in combat. This value will decide how accurate the PlayerLeaveCombatEvent event is
* (int) duration will set how many seconds are required for a player to leave combat
* (boolean) isPotionFighting will set if potion interactions will but players in combat (depending on the other parameters)
* (boolean) anyPotion will set if drinking/using any Minecraft potion will set players in combat
* (List<String>) potionList contains all the potion that put players in combat if anyPotion is set to false
* (boolean) isSplashFighting will set if throwing a splash potion will put players in combat
* (boolean) isLingeringFighting will set if throwing a lingering potion will but players in combat

### Default values
* duration: 10 secs
* anyPotion: true
* isPotionFighting, isLingeringFighting, isSplashFighting: false
* potionList: empty (not null)

### Example
```java
@Override
public void onEnable() {

        /*
        * Put the rest of your
        * stuff wherever you want
        */

        CombatDetectorAPI.initialize(1L, false);

}
```
In this example, the players in combat are check every tick and potion interactions wont set players in combat