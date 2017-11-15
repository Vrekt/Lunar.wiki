GameStates are the base of your project. This is where you will store everything preferably. 
Things like worlds, entities, etc are stored here. GameStates also include two methods:
* ` onDraw(Graphics graphics); ` handles drawing things, not automatically though. Its up to you to handle what to call.
For example in the constructor of the drawing method you would draw the world.

* ` onTick(); ` handles updating things, stuff like entities, maybe the time, etc. This is also not automatic, its up to you.
For example in the constructor of the tick method you would update the world and its entities.

GameStates also include a priority field. This is the order in which GameStates are called.
If I had a GameState with a priority of 0, its getting called first. If I had another GameState with a priority of 3,
then everything before that is called first. This is useful for if your GameState isnt as important and doesn't need to be called
frequently. 

Here is an example of a basic GameState.

```java
public class MainState extends GameState {
	private Player myPlayer;
	private MyWorld world;

	public MainState(int priority) {
		super(priority);

		myPlayer = new Player(params);
		world = new MyWorld("world1", 600, 400);
		world.addEntity(player);

	}

	@Override
	public void onDraw(Graphics graphics) {
		world.onDraw(graphics);
	}

	@Override
	public void onTick() {
		player.updateEntity();
		world.onTick();
	}
}
```