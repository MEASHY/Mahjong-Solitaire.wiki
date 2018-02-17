## Layouts

Layout files will be JSON format files with the details about a layout, including number of tiles, depth, difficulty, number of unique tiles, maximum number of duplicated tiles as well as a name. In addition to these details the file will also include the exact positions of every tile in the layout separated by layer. This means there will be a section storing the positional data of the first layer with additional sections for every layer above this original layer. All layout files must have at least one layer and all data about the layout stored in the file must be correct.

## Structure

Each layer will be stored in its own 2-Dimensional array (a n x m grid). This data structure will allow us to easily check if the tile has any neighbours as well as a simple way to generate the tiles on the game board. While using arrays we will also generate a tree structure (hierarchy of parents and children) for the tiles that will allow for a simpler implementation of games with a depth greater than 1. The tree structure is efficient since the children of the root node (every top tile) also happen to be the only clickable tiles. This also allows us to easily find tiles uncovered by the removal of one tile since the children (tiles covered by the removed tile) are now clickable (but not necessarily selectable).

## Generation

To ensure solvability of the puzzle the tiles will be systematically placed onto the board. The algorithm is as follows:

1. Determine which positions can have tiles placed into them. These positions will be in the first layer or the leaf nodes(bottom) of the tree. These positions will also not have empty positions on either side of them(they are on the edge or have a tile beside them). These tiles will be placed in a list to be selected randomly.

2. Randomly select a tile from our tileset so long as it doesn’t violate the restrictions on number of unique tiles or number of duplicate tiles.

3. Select two unique positions from our list and then remove them from the list of possible positions.

4. Place the selected tile in both positions. This ensures that there is a matching pair on  the board.

5. Look at the direct neighbors of the positions we just filled. If they exist(not off the board) and do not already have a tile placed in them add them to our list of possible positions.

6. Look at the parents(positions above) the positions we just filled. If the children(positions below) of these positions are filled then add the parent position to the list of possible positions.

7. Repeat steps 2-6 until we have placed tiles equal to the number of positions in our layout.