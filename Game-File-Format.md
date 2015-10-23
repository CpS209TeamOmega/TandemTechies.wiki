# Game File Format

Tandem Techies is composed of multiple levels containing a player, blocks, and enemies. After the save function is activated, the level and the location of each entity, except the static blocks, will be saved. When the player saves, his level, his position, and the position of all the other entities will be saved. When he loads back in, the game will resume to that point.

For example, say the player is on level 5 at the position (50, 150). Then, there are three movable block entities at the positions (5, 5), (50, 100), and (20, 30). Here is what the save file would look like:

- Level=5
- Player=50 150
- Blocks
- 5 5
- 50 100
- 20 30