### **Curses which affect the player:**
* Exhaustion: 
  * For each floor climbed after obtaining this curse, increase its severity by 1.
  * Randomly decreases either your Strength (damage dealt) or Dexterity (block power) by a random amount between 1 and its severity.
* Toxins:
  * Deals damage during combat and when climbing floors. Damage is amplified if the player has Exhaustion.
    * During combat, damage dealt by Toxins is reduced by 25%.
    * Each floor you climb, the Toxins' severity decrease by 1. Removes itself when it reaches 0.
* Hubris:
  * Allows impossible rooms to naturally occur on the map.
* Stupidity:
  * Causes combat encounters to randomly select a choice between Attacking, Defending, and using Magic, but increases the power of your [Swords of Stupidity](https://github.com/ShadowLugia650/coding_club_game/wiki/Items#offensive-items-items-that-deal-damage-through-the-attack-command-in-battle) threefold.
  * When removed, the strength of your [Swords of Stupidity](https://github.com/ShadowLugia650/coding_club_game/wiki/Items#offensive-items-items-that-deal-damage-through-the-attack-command-in-battle) decrease.
* Madness
  * Yes yes yes yes yes yes yes.
  * Each time you climb a floor, randomly take 3-6 damage, lose a random item, or gain a random item(not implemented yet)

### **Curses which affect items:**
* Ephemeral:
  * After climbing 10 floors, the item this curse is afflicting vanishes from your inventory.