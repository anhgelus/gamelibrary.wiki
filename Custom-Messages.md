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

## Adding custom replacer

To add custom replacer, you must create a new class who extends of the asbtract class MessageParser.

In the method `parseMessage()`, you must put the logic of the parser. 
You should not include the verification "if (message.contains(placeholder))" because the main parser do it for you.

In the `super`, you must put the placeholder inside if you don't want to create a generic class, else you can add this parameters to the constructor of the class.

:warning: Your custom replacer arrive after the base parser!

After creating this class, you can now register in the MessageManager with the static method `MessageManager::addCustomMessageParser(parser)`.

```java
class GameStateParser extends MessageParser {
  public MessageParser() {
    super("%game_state%")
  }
  public String parseMessage(String message, Player player, Game game) {
    message.replace("%game_state%", game.getEngine().getState().toString());
  }
}
```
```java
MessageManager.addCustomMessageParsers(new GameStateParser());
```