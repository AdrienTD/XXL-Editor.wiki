# XXL1 Squads

A Squad is a group of enemies in the game.

Enemies are grouped to allow them to cooperate with each other and share the same goal.

Squads also are responsible for the placement of its enemies, which are called Choreographies. The Choreographies can be animated with Choreography Keys, meaning you can make enemies do interesting movement such as walking through a path, turn around the hero, approach the hero and flee from the hero periodically, etc.

This guide will show the basic steps needed to create a new squad of enemies in XXL 1.

**NOTE**: Currently, squads editing work only on XXL1, including the original and Romastered.

## Single enemy squad demo

1. Load a level in the editor. In this guide we will take Greece.
2. Open the **Squads** window, by clicking its *sword* icon in the toolbar.
3. Click somewhere in the 3D view to place the cursor (small white box) to the place where you would like to place the squad.
4. In the Squads window, click the **New** button at the top-left. Now you should see a giant sword appearing at the cursor.

Demo:
[![](images/SquadCreation1.gif)](images/SquadCreation1.gif)

Now let's try to add an enemy to the squad:

5. Click the new sword to select the new squad.
6. In the Squads window, at the right panel, select the **Choreographies** tab. You will see that the new squad already has one Choreography and one Choreography Key.
7. Click the **Add spot** button at the bottom. This will add a new enemy position in the squad. You will see a red wired square at the sword.
8. Now select the **Pools** tab.
9. Click the **Add** button. A menu appears letting you choose from which pool of enemies you want to take enemies. Each enemy pool corresponds to a type of enemy (simple roman, centurion, lion, pirate, turtle, ...). Once added, you will see that the red square now will hold an enemy inside.
10. Save then test the level, and see your new enemy alive!

Demo: 
[![](images/SquadCreation2.gif)](images/SquadCreation2.gif)

## More enemies

Of course one enemy is boring. If you need more:
 - You can add more enemy positions by clicking **Add spot** again.
 - You can also duplicate enemy positions by clicking its box to select it, then press **Alt+C** and move it.
 - You also need to configure the number of romans that will be spawned. This can be done for every pool in the **Pools** tab:
    * **Enemy Count** is a total number of enemies that you will be spawned during combat from the pool.
    * **U1** and **U2** are the maximal of enemies initially spawned and deduced from the Enemy Count, often set to the number of enemy positions using the pool.
 - Every time you add an enemy spot, remember to update the Enemy Count and U1/U2 !!

 Also it is possible to use multiple pools in a squad (e.g. you can have a normal Roman and a Centurion in the same squad).
  - Simply add new pools with the **Add** button in the **Pools** tab.
  - You can specify for every enemy position from which pool it should spawn the enemy. For this, in the **Choreography** tab, in the enemy positions list at the bottom, just set the **Enemy pool** values (0 is the first pool, 1 is second, ..., and -1 is any pool).
  - The enemy positions are rendered red if the Enemy pool index is -1, otherwise it will be white.

## Enemy stats

It is possible to set per squad and per pool the stats of the enemies (health, damage, shield points, speed, etc.).

- You can access them in the **Pools** tab in the list of values at the bottom.
- The default stats are often weak enemies with 3 health points and no shield.
- Because changing the stats for every pool can be tedious, look forward to the Import, Export, Copy and Paste buttons.
- For example, if you want to reuse the stats of a strong Centurion in a squad:
  * select the squad that contains that strong Centurion,
  * locate its corresponding pool in the **Pools** tab,
  * click the **Copy** button,
  * select your new squad,
  * select the new pool,
  * click the **Paste** button.
- Use the **Import/Export** buttons to load/save the stats in a file. This allows you to exchange stats between levels.