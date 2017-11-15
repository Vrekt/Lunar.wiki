# Worlds
Worlds are essential for handling entities, tiles, etc.
Lets create a new World.

```java
public class MyWorld extends World {

	public MyWorld(String name, int width, int height) {
		super(name, width, height);
	}

	@Override
	public void onDraw(Graphics graphics) {

	}

	@Override
	public void onTick() {

	}
}
```
* `name` is the name of the world.
* `width`, height is the dimensions of it.

The World class holds many useful methods.
These include:
* adding/removing entities.
* Drawing all entities/tiles at once.
* etc.

# Tiles/Sprites
Tiles are also essential for the game. 
Tiles hold many values which gives it characteristics. 
These include the unique ID, texture, dimensions, if its solid, etc.

Lets start by creating a new tile with a custom texture.
First we must load our SpriteSheet.

```java
SpriteManager sm = new SpriteManager(SpriteManager.load("pathToSheet.png"));
```

Now we can get our custom texture. My texture is at 0, 0 and its 64x64.
```java
BufferedImage myTexture = sm.getSectionAt(0, 0, 64, 64);
```

Now lets create the tile.
```java
Tile tile = new Tile(myTexture, 0, true);
```

Now we have a tile with the ID 0 and our custom texture we loaded.
If we want to store all our tiles we can use the ` AssetManager `.
```java
AssetManager am = new AssetManager();
```

Lets store our tile:

```java
am.addTile(tile);
```