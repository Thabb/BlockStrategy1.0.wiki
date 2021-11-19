# Building of Units
For building units, the AI follows a simple routine. In that routine a function that returns the next unit that should be build is called after every unit that was build. The AI then waits for the right amount of gold to build that new unit and calls the function again to get the next unit it should save its money towards.

## Which unit should be build next?
For this calculation the AI simply looks at the distance that the nearest enemy unit has to the own base. 
1. If this distance is really small (under 20) only close combat units will be build to fend of the attackers. Archers would die to quickly. So only lancers/soldiers are build. Lancers for tankiness, while the soldiers kill the attackers.
2. If there are only enemies outside of the 20 radius, the AI will build soldiers and archers for a fast attack.
3. And if there are no enemy units to be seen, only archers will be needed to box the enemy inside its own base.

All of those build decisions are a bit randomized with a possibility of 1/3 that the AI will build whatever unit instead of the units it would normally build in a situation. This is done so the AI isn't completly predictable.

# Command priorisation

## Usual priorisation
1. Clear a circle with a radius of 30 around the own base from all enemy units.
2. Conquer the near resource points (behind the own base and in the middle, in that order). But before just walking towards that point, kill the enemy units on it first.
3. Clear the danger zone (everything in front of the enemies base) from all enemy units.
4. Conquer the resource points behind the enemy base. But before just walking towards that point, kill the enemy units on it first.
5. Attack the enemy base.

## Special case: At the beginning of the game
At the beginning of the game it is most useful to send the first three units to the three resource points near the own base (two in the corners, one in the middle). After that the units should probably advance against the enemy, since a fight for the middle resource point is likely.
After this the normal routine should take over.