[Tilesets](http://en.wikipedia.org/wiki/Tile-based_video_game#Tile_set) are images used to create backgrounds for levels in 2D video games. We use tilesets to design all the levels in Journey to the Center of Hawkthorne.

## Anatomy of Tileset

Individual tiles are 24 x 24 pixels. They can overlap each other; however, they can't be offset. Tiles must be placed at intervals of 24 pixels. Tiles can be rotated by 90 degrees as well as flipped over both the X and Y axis. Take a look at the Town level to get an idea of how this plays out:

![Town Level](https://github.com/hawkthorne/hawkthorne-journey/raw/master/docs/sprites/town.png)

The above image is not a tileset. A tileset consists of the unique tiles required to make a level. The Town tileset looks like this:

![Town Tileset](https://github.com/hawkthorne/hawkthorne-journey/raw/master/src/images/tilesets/town.png)

Note how few tiles actually are used. By rotating and flipping tiles, we can create a large number of different looking levels from a small set of tiles.

### Animated Tiles

Certain levels have animated backgrounds (such as waterfalls or quicksand). Each frame for these animations should be included in the tileset.

## Tools of the Trade

Please use one of the following tools. I've seen many people create tilesets only to find out later their tiles don't line up exactly on a 24 x 24 grid.

I use [Tiled](http://www.mapeditor.org/) to lay out all of the levels (as well as [create the levels themselves](https://github.com/hawkthorne/hawkthorne-journey/wiki/Level-creation-guide)). Tiled requires an external editor such as Photoshop or MSPaint. 

You may also find [Pyxeledit](http://pyxeledit.com/) useful, as it combines Tiled and Photoshop into one application.

## Submission

When submitting tilesets to [/r/hawkthorne](http://www.reddit.com/r/hawkthorne), please make a self post that includes a link to both a preview image and the actual tileset. The [Valley of Laziness submission](http://www.reddit.com/r/hawkthorne/comments/whgqz/submission_wip_valley_of_laziness_tileset/) is a perfect example.

## Examples

Here are all the tilesets currents used in the game

### Town
![Town Tileset](https://github.com/hawkthorne/hawkthorne-journey/raw/master/src/images/tilesets/town.png)

### Forest
![Forest Tileset](https://github.com/hawkthorne/hawkthorne-journey/raw/master/src/images/tilesets/forest2.png)

### Tavern and Blacksmith
![Tavern Tilset](https://github.com/hawkthorne/hawkthorne-journey/raw/master/src/images/tilesets/inside.png)

### Potion Lab
![Blacksmith Tileset](https://github.com/hawkthorne/hawkthorne-journey/raw/master/src/images/tilesets/lab.png)

### Valley of Laziness
![Blacksmith Tileset](https://github.com/hawkthorne/hawkthorne-journey/raw/master/src/images/tilesets/valley.png)

### Greendale
![Blacksmith Tileset](https://github.com/hawkthorne/hawkthorne-journey/raw/master/src/images/tilesets/tiles.png)

### New Abedtown
![Town Tileset](https://github.com/hawkthorne/hawkthorne-journey/raw/master/src/images/tilesets/new-abedtown.png)