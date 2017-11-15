# Sound
Playing sounds is very easy.
First start we must create a new ` Sound ` object.

```java
Sound mySound = new Sound(int ID, File audioFile);
```
* `ID` is the ID of the sound.
* `audioFile` is the file which contains the audio.

Now to play our sound we must create new instance of SoundManager. Its best to have already created one and stored it.

```java
mySoundManager.playAudio(mySound);
```

If creating a new Sound object is not feasible you can just use:
```java
mySoundManager.playAudio(audioFile);
```

Stopping the playback is easy too.
```java
mySoundManager.stopPlayingSound(sound);
```

# Input
Lunar provides mouse and keyboard support.

To see if a key is pressed do:
```java
InputListener.isKeyPressed(KeyEvent.KEY);
```

Checking if the mouse is down is simple too.
```java
MouseInput.isMouseDown(); 
```
Getting the point of the last click goes like this:
```java
MouseInput.getLastClick();
```