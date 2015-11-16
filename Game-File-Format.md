# Game File Format

Tandem Techies is composed of multiple levels containing a player, blocks, and enemies. After the save function is activated, the level and the location of each entity, except the static blocks, will be saved. When the player saves, his level, his position, his score, and the position of all the other entities will be saved. When he loads back in, the game will resume to that point.

Here is an example save file:

Level 4

Lives 8

Score 3000

Numblocks 1

Player 400 256 1

Collect 512 192

Collect 576 192

Collect 640 192

Collect 704 192

Collect 768 192

Collect 128 384

Collect 192 384

Collect 256 384

Collect 320 384

Collect 384 384

Collect 448 384

Collect 512 384

Collect 576 384

Collect 640 384

Collect 704 384

Collect 768 384

FlyingEnemy 92 512 1

FlyingEnemy 412 512 1

Enemy 100 640 -1

Enemy 348 640 1

Bullet n 556 256 1
