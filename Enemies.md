### **Easy Enemies:**
* Zombo-Man:
  * Health: 10
  * Possible Attacks: 
    * Punch: Deal 1 damage. 
    * Block: Gain 1 block.
* Treasure Goblin:
  * Health: 1
  * Possible Attacks: 
    * Stab: Deal 25 damage.
* Ohgur:
  * Health: 45
  * Possible Attacks:
    * Kick: Deal 24 damage.
    * Slash: Deal 27 damage.
This guy here needs some nerfing or needs to be moved to medium.

### **Medium Enemies:**
* Ghoul: (May attack in hordes of 4 Ghouls)
  * Health: 40
  * Possible Attacks:
    * Swipe: Deal 7 damage.
    * Rob: Deal 5 damage. Steal 3-6 gold. Gold is not returned at the end of combat.
    * Siphon: Deal 4 damage. Heal for unblocked damage dealt.
* Bog Giant:
  * Health: 200
  * Possible Attacks:
    * Stab: Deal 15 damage.
    * Slash: Deal 30 damage.
* Jabberwocky: (The [Vorpal Blade](https://github.com/ShadowLugia650/coding_club_game/wiki/Items#offensive-items-items-that-deal-damage-through-the-attack-command-in-battle) from the Stranger event is necessary to defeat this enemy.)
  * Health: 1000
  * Possible Attacks:
    * Eviscerate: Deal 89 damage.
* Grenlim: 
  * Health: 35
  * Possible Attacks:
    * Slash: Deal 15 damage.
    * Strike: Deal 13 damage.
* Snak:
  * Health: 20
  * Possible Attacks:
    * Dry Strike: Deal 20 damage.
    * Venomous Bite: Deal 15 damage. Add the "[Toxins](https://github.com/ShadowLugia650/coding_club_game/wiki/Curses#curses-which-affect-the-player)" curse to the player's curses with a severity of 3.
      * Snak may not use Venomous bite twice in a row.
* Sorserer:
  * Health: 25
  * Possible Attacks:
    * Thunder Strike: Deal 18 damage.
    * Siphon: Deal 12 damage. Heal for unblocked damage dealt.
* Gargoyle:
  * Health: 200
  * Possible Attacks:
    * Whack: Deal 10 damage.
    * Thwack: Deal 15 damage.
    * Smack: Deal 5 damage.
    * Crack: Deal 10 damage.
* Mosstrosity:
  * Health: 85
  * This enemy only attacks every other turn. 
  * Possible Attacks:
    * Smack: Deal 20 damage.
    * Colossal Punch: Deal 50 damage.
      * When using Colossal Punch, this enemy has to charge up for one turn first.

### **Hard Enemies:**
* Collector:
  * Health: 100. Gains 30 health for each item in your inventory.
  * Base Damage: Deals a base damage equal to twice the number of items in your inventory + 1
  * Possible Attacks:
    * Stab: Deals damage equal to this enemy's base damage.
    * Siphon: Deals damage equal to this enemy's base damage - 3. Heals for unblocked damage dealt.
    * Slash: Deals damage equal to this enemy's base damage + 1.
* Demonic Warrior:
  * Health: 300
  * Base Damage: Starting at 10, this enemy's damage increases by 3 each turn.
  * Upon reaching half health or below, switches into phase two and begins using different attacks.
  * Phase 1 Attacks:
    * Slash: Deals damage equal to this enemy's base damage.
    * Strike: Deals damage equal to this enemy's base damage + 5.
    * Double Strike: Deals damage equal to this enemy's base damage - 10. Hits twice.
    * Amplify: Doubles this enemy's base damage.
  * Phase 2 Attacks:
    * Strike: Deals damage equal to this enemy's base damage + 5.
    * Double Strike: Deals damage equal to this enemy's base damage - 6. Hits twice.
    * Combo Slash: Hits three times.
      1. Deals damage equal to this enemy's base damage.
      2. Deals damage equal to this enemy's base damage - 5.
      3. Deals damage equal to this enemy's base damage + 10.
* Heart:
  * Health: 550
  * Base Damage: 2 (Increased by Reap every 3 turns).
  * Possible Attacks:
    * Pummel: Each time this enemy uses pummel, the number of times it hits increases by 5. Deals damage equal to this enemy's base damage multiple times.
    * Siphon: Deals damage equal to this enemy's base damage + 18. Heals for unblocked damage dealt.
    * Reap: Increases this enemy's base damage by five times the number of times this move has been used, including the current use.
    * This enemy has a preset attack pattern. Every three turns, it uses Reap. On the first turn, or if it has just used Reap, it randomly selects one of the other two attacks. On the next turn, it uses the other attack.

### **Impossible Enemies:**
* Time Eater:
  * Health: 450
  * Base Damage: 
    * If the player has more than 50 items in their inventory, this enemy gains damage equal to the number of items they have divided by 3.
    * This enemy gains damage based on the amount of time the player has spent during the current run.
  * Upon reaching half health or below, switches into phase two and begins using different attacks.
  * Phase 1 Attacks:
    * Consume: Heals itself based on its current base damage.
    * Strike: Deals damage equal to this enemy's base damage.
    * Future Doom: In 3 turns, deals damage equal to this enemy's base damage + 30.
    * Stall: Waits 10 seconds. Increases its damage tenfold.
  * Phase 2 Attacks:
    * Minute Spear: Deals damage equal to this enemy's base damage + 5.
    * Hour Skewer: Deals damage equal to this enemy's base damage * 2. Has a 25% chance to miss.
    * Future Doom: In 2 turns, deals damage equal to this enemy's base damage * 5.