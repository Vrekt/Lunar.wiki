# Animations
Lets start with the `AnimationManager`. This handles storing and playing animations.
Below I have created new `SpriteManager` object that will load all of our character animations.

```java
private SpriteManager characters = new SpriteManager(
			SpriteManager.load("C:\\Users\\Vrekt\\Desktop\\characters.png"));
```

Now lets start by loading the characters in and assigning the animations.

```java
private Animation up;
private Animation down;
private Animation left;
private Animation right;
```

Now with the SpriteManager we can put the `getMultipleSprites` method to use.
`getMultipleSprites` is a method used to get multiple sections of a sprite-sheet all in one call.

```java
BufferedImage[] bup = characters.getMultipleSprites(0, 96, 32, 32, Direction.RIGHT, 3);
BufferedImage[] bdown = characters.getMultipleSprites(0, 0, 32, 32, Direction.RIGHT, 3);
BufferedImage[] bleft = characters.getMultipleSprites(0, 32, 32, 32, Direction.RIGHT, 3);
BufferedImage[] bright = characters.getMultipleSprites(0, 64, 32, 32, Direction.RIGHT, 3);
```

Now lets actually create the animation.

```java
up = new Animation(bup, 20, true, 0);
down = new Animation(bdown, 20, true, 1);
left = new Animation(bleft, 20, true, 2);
right = new Animation(bright, 20, true, 3);
```

Next we add them to a list for easy use.

```java
List<Animation> animations = new ArrayList<Animation>();
animations.add(up);
animations.add(down);
animations.add(left);
animations.add(right);
```

Finally we initialize a new `AnimationManager` with the animations we created. 

```java
am = new AnimationManager(animations);
```

# Playing the animation
Now that we have our animations ready lets play them. Usually your player will have a variable telling you what direction they are facing, use this.

```java
Direction d = player.getDirectionFacing();
```

Now lets play the animation based on what way we are facing.

```java
am.startAnimation(d == Direction.UP ? up : d == Direction.DOWN ? down : d == Direction.LEFT ? left : right);
```

Next, draw the current frame of the animation.

```java
am.getCurrentPlayingAnimation().drawCurrentFrame(graphics, player.getX(), player.getY());
```

Finally, in the tick method we update the animation.

```java
if (am.getCurrentPlayingAnimation() != null) {
	am.getCurrentPlayingAnimation().updateAnimation();
}
```