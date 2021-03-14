# Resources

The game has a handful of resources that the player has to manage. These resources are as follows:

- Food
- Wood
- Stone
- Gold
- Population
- Favor

## Food

There is a number of ways to get food. How fast and efficient the generation of food is, depends on where it is gathered from. In the following list they are ranked from fastest to slowest. Different Relics might alter the order of these for a player, but with no relics, this is the order that counts.

- From Hunted Wild Animals
- From Herded Friendly Animals
- From Berry Bushes
- From Fishing
- From Farming
- From Passive generation from Relics

Food is always part of the cost, when the players wants to train units, and as such is a very important part of the economy. As Food can be gotten from Fishing, Farming and relics it is possible to get infinite of it.

Wild and Friendly animals will as long as two or more live, slowly multiply, as such these are also infinite sources of food. This however does require a lot more manually managing to maintain the needed numbers to continue multiplying, and are therefore not something that is recommended to use all game long.

Berry Bushes are another infinite source of food, as the food in a berry bush slowly grows up to three times the starting value of 300. Each second of game time, will have the bush grow another two food. If the berry bush is standing in an area where it is raining this growth is increased by 50%

If an Farm is in an area where it is raining, then the rate of gathering food from the farm is increased by 25%

## Wood

Wood is gathered by chopping trees. If three trees stand close by one another, they will grow a new one every minute of game time. As such Wood is a Semi-Infinite resource. It is only Semi, because given enough workers, the amount of trees will decline. Some Divine Powers, can alter how fast trees grow, but as a default, it is one tree per three trees tightly grouped together

Wood is used to build buildings together with stone and sometimes gold and favor. Some amount of wood is also needed to train many types of human soldiers and artillery. The training of mythological monster might also cost wood, but it is uncommon.

### Trees

All trees are not equal, meaning some have more wood in them than others. The longer time a tree has lived the more wood it will contain, up to a maximum of three times its starting wood. The starting wood depends on the tree species, which is dependent on where in the world the map takes place. If a tree has been felled by a Village, or any other way, then it will stop increasing the wood contained within, along with not counting towards spawning more trees. How fast the wood contained in a tree grows follows the formula below. If a Tree stands in an area where it is Raining, then it will grow 25% faster.

- Amount of Wood in Tree  
  `Starting Wood * (1 + 0,075) ^ Minutes Since the Tree Spawned`

Trees do not block unit pathing, instead units passing through trees will simply be slowed by 20%. Units passing through trees lose 10% of their Line of Sight,  and archers arrows or siege weapon fire, might strike the trees instead of their target, reducing their accuracy. All of this can be altered, if a player is worshiping a God that does so, but as a default, this is the rules that apply to trees.

By default trees block placement of buildings. This however can be altered, like the other limitations, depending on the gods that are worshiped. If a god allow placement on trees, then the worker will chop the trees in the way, before building the building. They will not gather the resources from the trees, but the trees will be removed, to make room for the building. Due to this, building on trees are slightly slower, but is possible in the right circumstances, if space is running low.

## Stone

Stone is gathered by quarrying from a Stone Quarry. Stone Quarries commonly spawns around mountainous terrain, but can spawn anywhere on a map. Stone Quarries come in three sizes; Small, Medium and Large. How much each Quarry hold, is dependent on the amount of players in the map.

- Small Quarry  
  `3000 * (1 + 0.08) ^ Amount of Players + 80 * Amount of Players`
- Medium Quarry  
  `4000 * (1 + 0.10) ^ Amount of Players + 100 * Amount of Players`
- Large Quarry  
 `5000 * (1 + 0.12) ^ Amount of Players + 120 * Amount of Players`

Stone is a limited resource, meaning after all has been collected from the map, the only other source is by buying it from the Market, which is a very costly way of getting stone.

Stone is mostly used to build buildings along with wood, but is also used in the training of artillery.

## Gold

Gold can be gotten from a few sources. The most common way is to mine it, from Gold Mines scattered on the map. Gold Mines spawn slightly more commonly close to mountainous terrain, much like stone, but each mine holds a lower amount of gold compared to Stone Quarries. Much like Stone Quarries, Gold Mines also come in the same sizes; Small, Medium and Large, scaling in gold quantity with the amount of players in the game.

- Small Mine  
  `1500 * (1 + 0.08) ^ Amount of Players + 80 * Amount of Players`
- Medium Mine  
  `2000 * (1 + 0.10) ^ Amount of Players + 100 * Amount of Players`
- Large Mine  
 `2500 * (1 + 0.12) ^ Amount of Players + 120 * Amount of Players`

Another source of gold, is from Caravans running between a players Market and a Town Center, owned by the player or an Ally. The amount of gold gained when the caravan returns, scale with the distance between the Market and Town Center, that is being traded with, plus a 50% bonus, if its an ally Town Center.

- Caravan Gold (without bonus)  
     `30 * Ln(Meters Traveled by the Caravan)`
- Caravan Gold (with bonus)  
    `(30 * Ln(Meters Traveled by the Caravan)) * 1.5`

## Population

Population is gained by building certain buildings. It is needed to house any human units that is being trained, or has been trained. Most mythological monster also require Population, but not all.

Population is a fixed value, meaning if you have buildings to support 20 units, units build will only fill up to the limit. Should a unit die, it will free up the used population.

If somehow a player manages to have more units than their cap, they will be penalized, by reducing the effectiveness of gathering all other resources. Because of this, it can be valuable for players wishing to hurt others, to destroy buildings that supply the enemy with population, to in turn hurt the economy.

## Favor

The last collectable resource is Favor, which is also the most unique of the resources, as each Civilization has their own way of generating it. As such how it gets produced will be described under each civilization instead of here.

How much Favor a player can keep stored isn't infinite, unlike Food, Wood, Stone and Gold. The Favor capacity scales with the amount of Major and Minor Gods worshiped, along with a starting amount. The following equation determines how much Favor can be stored.

- Favor Capacity  
    `100 + 100 * Major Gods Worshiped + 50 * Minor Gods Worshiped`

## Productivity

Each unit, with the capability of constructing, training or gathering, and building, with the capability of researching and training, generates a set amount of Productivity.
Productivity is measured in how much is generated every one sec of game time, and is generated from units and building, under the limitation above.

If the unit or building is not performing a task, that requires the Productivity at the moment it is generated, it is simply gone.

Productivity is consumed, on generation, when a unit or building is performing a task that uses it.
Tasks that makes use of Productivity, is not limited too, but does includes the following.

- Gathering Food/Wood/Stone/Gold/Favor
- Constructing buildings
- Training Units
- Researching Improvements

Units and Buildings all have a Baseline Productivity, which then can get, flat and multiplicative modifications, targeting different tasks, to improve it.
Some examples of this could be as follows.

- +1 Productivity for _Villagers_ when Gathering Wood
- +15% Productivity for _Villagers_ when Constructing Buildings

Many Improvements and Relics effect the Productivity of units and buildings.
