class Dungeon - Започнато 
class Hero - Започнато

I think thath dungeon can be modified a little bit. Treasures could be implemented as a dictionary. 
We can use 'weapon' and 'spell' as keys and different types of weapons and spells could be enumerated in lists 
as values: For example:
**self.treasures = ['mana', 'health', 'weapon', 'spell']**
could be changed this way: 
> **self.treasure = ['mana', 'health', ** 
>                  **{'weapon':['sword', 'pike', 'axe', etc...]}, **
>                  **{'spell':['fireball', 'meteorshower', etc...]} ]**