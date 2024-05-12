SocketMC uses a framework known as **Instructions** to send information to the client to process. Internally, this instruction is serialized and deserialized to a byte array for the mod to process.

This page will show you how to handle sending information from your plugin to the player client.

## Initializing a SocketPlayer

To send instructions to the client, create a SocketPlayer instance.

```java
Player p = Bukkit.getPlayer("your_player_name");

try {
    SocketPlayer sp = new SocketPlayer(p);
} catch (SocketMCNotInstalledException e) {
    // handle mod not installed
}

```

## Create an Instruction

Next, we need to describe what we want the client to do. As an example, this will demonstrate how to draw text on the screen.

```java
// Your X value on the screen
int x = 100;

// Your Y value on the screen
int y = 100;

Instruction draw = Instruction.drawText(x, y, "Hello World", 5, TimeUnit.SECONDS); // Provide duration for how long the text should be displayed
```

## Send an Instruction

Lastly, we need to send the instruction to the player, using the SocketPlayer instance created earlier.

```java
sp.sendInstruction(draw);
```

## Conclusion

This was a short tutorial on Server to Client Communication using SocketMC. Feel free to explore the [JavaDocs](https://socketmc.gmitch215.xyz) to figure out all the things you can do.