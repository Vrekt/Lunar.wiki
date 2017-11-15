# Animations
The AnimationManager handles the animations.

Lets create a new SpriteManager with our character spritesheet.

```java
private SpriteManager characters = new SpriteManager(
			SpriteManager.load("C:\\Users\\Vrekt\\Desktop\\characters.png"));
```

Now we can start, lets create an animation for each direction.

```java
private Animation up;
private Animation down;
private Animation left;
private Animation right;
```

Now with the SpriteManager we can put the getMultipleSprites method to use.

```java
BufferedImage[] bup = characters.getMultipleSprites(0, 96, 32, 32, Direction.RIGHT, 3);
BufferedImage[] bdown = characters.getMultipleSprites(0, 0, 32, 32, Direction.RIGHT, 3);
BufferedImage[] bleft = characters.getMultipleSprites(0, 32, 32, 32, Direction.RIGHT, 3);
BufferedImage[] bright = characters.getMultipleSprites(0, 64, 32, 32, Direction.RIGHT, 3);
```

Now we can initialize the Animations.

```java
up = new Animation(bup, 20, true, 0);
down = new Animation(bdown, 20, true, 1);
left = new Animation(bleft, 20, true, 2);
right = new Animation(bright, 20, true, 3);
```

Lets add them to a list.

```java
List<Animation> animations = new ArrayList<Animation>();
animations.add(up);
animations.add(down);
animations.add(left);
animations.add(right);
```

Finally lets initialize the AnimationManager with the animations.

```java
am = new AnimationManager(animations);
```

In our player class we have a field named 'playerDirection' which keeps track of which way the player is facing, lets use this for our animation.

```java
Direction d = player.getDirectionFacing();
```

Now what we can do is start an animation based on which way we are facing.

```java
am.startAnimation(d == Direction.UP ? up : d == Direction.DOWN ? down : d == Direction.LEFT ? left : right);
```

Now lets draw the current frame of the animation.

```java
am.getCurrentPlayingAnimation().drawCurrentFrame(graphics, player.getX(), player.getY());
```

Now in our tick method we can update the animation.

```java
if (am.getCurrentPlayingAnimation() != null) {
	am.getCurrentPlayingAnimation().updateAnimation();
}
```