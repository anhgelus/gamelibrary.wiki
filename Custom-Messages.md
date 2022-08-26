In many plugins, the administrator of the server can change the message to translate them.

GameLibrary support this feature.

# Base
## Create a new Message

To create a new Message, you must initialize a new Message's object.
The constructor take the name of the group of messages.

```java
final Message message = new Message("name-of-the-message");
```

## Set a value

To set a value, you just need to use the method `Message::setMessage(key, message)`.
- `key`: key of the message like a map
- `message`: message to save

```java
message.setMessage("join", "Welcome player to the server!");
```

## Get a value

To get a value, you just need to use the method `Message::getMessage(key)`;
- `key`: key of the message

```java
final String joinMessage = message.getMessage("join");
```

If the value of the key is null, it will throw a NullPointerException.

# Dynamic values

In many other plugins, you can use dynamic values like the name of the player.
Here it's possible with the standard "replacer" like `%player_name%`.

## Available replacer

Now, there are 3 replacers:
- `%game_name%`: name of the game
- `%player_name%`: name of the player

## Parsing values

To parse these messages, you can use the static method `MessageManager::parseMessage(message, player, game)`
- `message`: message to parse
- `player`: Player who send the message
- `game`: current game

```java
final String parsedMessage = MessageManager.parseMessage("Hey %player_name%, the game's name is %game_name%!", player, game);
```

## Adding values

Adding custom values is not possible yet, but I'm working on it!