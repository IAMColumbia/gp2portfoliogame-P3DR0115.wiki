Welcome to the gp2portfoliogame-P3DR0115 wiki!

Inspiration for the game: I've played a handful of roguelikes such as D**mRL (formerly DoomRL), Enter the Gungeon, and another that I don't know the name of but was used text-based graphics (akin to my project). I've known of other rogue-like games that have used text-based graphics (Henceforth referred to as TBG) and decided to take a stab at doing that myself.

First, I began with implementing the command pattern on the player to handle movement. Once I tested that the values were moving correctly within an input loop, I began working on the world generation.

For the world generation, I took some inspiration from 'Enter The Gungeon'. I wanted my game to have procedurally generated 'rooms' but since my project uses TBG, I needed rooms to be comrised of 'tiles'. I opted for a 'world' that contains a two-dimensional array of rooms. Each room contains a two-dimensional array of tiles. The tiles have an enum value that dictates which type of tile it is (such as floor, wall, etc). The first challenge was being able to display the world to the console window. Since the console window only allows writing horizontally (As in, if I write to the first line and use a newline, I can't write to the first line anymore), I had to output the rooms in rows at a time. 

After getting the rooms to display right, I rewrote how the coordinate of each tile is calculated to ensure each tile was in the right location in 'world space'. Previously, each tile knew it's coordinate in relation to the room, not to the world.
