class Dungeon:
    def __init__(self, level_file):
        f = open(level_file, "r")
        dungeon_list = f.readlines()
        f.close()
        self.dungeon_map = [list(x.rstrip('\n')) for x in dungeon_list]
        self.hero_possition = None
        self.treasures = ['mana', 'health', 'weapon', 'spell']
        self.weapon_names = ['weapon name']
        self.spell_names = ['spell name']