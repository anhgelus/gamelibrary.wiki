Helpers in a library are not required but it simplifies so much the life of developer, this is why I decided to implements some useful helpers.

# Communications with the Players

To communicate with the players, you can use the class SenderHelper.
This class arrives with many static methods to communicate with one or all players.

## Communicate with one player

To communicate with one player, you can use every static methods starting with `send`.

These methods have always 2 parameters:
- `player`: player to send the message
- `message`: the message

The main distinction between these methods are the color used.
The suffix after the methods are just indicating the color used.

```java
// send a success message to the player
SenderHelper.sendSuccess(player, "Success!");

// send an information message to the player
SenderHelper.sendInfo(player, "Information!");

// send an error message to the player
SenderHelper.sendError(player, "Error!");

// send a warning message to the player
SenderHelper.sendWarning(player, "Warning!");


// send an example message to the player
SenderHelper.sendExample(player, "Example!");

// send a message to the player
SenderHelper.sendMessage(player, "Message!");
```

## Communicate with all players

To communicate with all players, you can use every static methods starting with `broadcast`.

These methods have always 1 parameter:
- `message`: the message

The main distinction between these methods are the color used.
The suffix after the methods are just indicating the color used.

For example, see the section [Communicate with one player](https://github.com/anhgelus/gamelibrary/wiki/Helpers#communicate-with-one-player).

## Change colors

To change the colors of these messages, you just need to set another value of the static variable in the class SenderHelper.
It must be color of ChatColor.

```java
// change the default color (green) to aqua of the success message
SenderHelper.SUCESS = ChatColor.AQUA;
```