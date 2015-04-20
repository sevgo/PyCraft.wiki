I think thath dungeon can be modified a little bit. Treasures could be implemented as a dictionary. 
We can use 'weapon' and 'spell' as keys and different types of weapons and spells could be enumerated in lists 
as values: For example:

    self.treasures = ['mana', 'health', 'weapon', 'spell']

could be changed this way: 

    self.treasure = ['mana', 'health', 
                    {'weapon':['sword', 'pike', 'axe', etc...]},
                    {'spell':['fireball', 'meteorshower', etc...]} ] 

What do you thunk about it [nikpet](https://github.com/nikpet)?

P.S.: We can even create some kinds of healt and mana potions as dictionary again.\n 
'mana': [10, 20, 30];  'health':[10, 30, 45, 50] 