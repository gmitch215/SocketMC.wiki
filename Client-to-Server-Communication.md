SocketMC provides an **event api** for clients to report information to the server. This utilizes the Bukkit Event API.

**All Events are asynchronous**. 

## Prerequisites

To enable the Event API for a specific player, a SocketPlayer instance must be created for a player. For example, you can do this whenever a player joins:

```java
@EventHandler
public void onJoin(PlayerJoinEvent event) {
    new SocketPlayer(event.getPlayer());
}

```

The constructor sends an instruction to the mod, enabling events to be sent over to the server.

## Example: `AsyncPlayerClickMouseEvent`

This event fires whenever a player clicks their mouse.

```java

@EventHandler
public void onClick(AsyncPlayerClickMouseEvent event) {
    Player p = event.getPlayer();
    SocketPlayer sp = event.getSocketPlayer();

    if (event.isCtrlPressed() && event.getButton() == MouseButton.LEFT) {
        p.sendMessage("Left Ctrl Click");
    }
}

```

## Conclusion

This was a short page explaining how the SocketMC Event API functions, and how it can be turned on. Feel free to look at the [JavaDocs](https://socketmc.gmitch215.xyz) to learn all the events you can listen to.