Creating commands is very easy in GameLibrary because three classes help you to make this creation easier : `GeneralCommand`, `Subcommand` and `GeneralTabCompleter`.

# Creating a basic command

To create a basic command, you must create a class who extends of the class `GeneralCommands`.

Implements the method and create the constructor.

```java
class CustomCommands extends GeneralCommand {
  public CustomCommands(List<Subcommand> subcommands) {
    super(subcommands); // if you don't want to use subcommands, put null here and remove the parameter in the constructor
  }
  
  @Override
  protected boolean command(Player player, String[] args) {
    // Commands logic
    return false;
  }
}
```

The list of Subcommand is not required if you don't want to create subcommands for your command.

## Case "no subcommands"

If you're in this case, put `null` into and do not use the method `command(player, args)`: it's useless for you.

You must create this method:
```java
protected void helpCommands(Player player) {
  // logic here        
}
```

This method is used by default when there are no arguments.

You must put the logic of your command here.

# Create Subcommands

To create subcommands, you must create a class who extends of the class `Subcommand`.

In the super, you must include these information:
- `identifier`: identifier of the subcommand, e.g. : `create` for /customcommand create
- `description`: description of the subcommand
- `properties`: properties of the game, can be null

```java
class MySubcommand extends Subcommand {
  public MySubcommand() {
    super("my", "My personal subcommand", null);
  }
  
  @Override
  public boolean onCommand(Player player, String[] args) {
    // logic of the subcommand here
    return false;
  }

  @Override
  public List<String> getTabCompleter(Player player, String[] args) {
    return null;
  }
}
```

The method `onCommand` is called when the player want to use this.
In this example, it's when the player use `/customcommand my`.

The method `getTabCompleter` is called when the player hits the tab button to autocomplete its command.
You must return a list of string containing the auto completed values or null if there are nothing to return.
It's like the interface `TabCompleter` of Spigot.
In this example, we return null because there are nothing to place after the `my`.

The first key in `args` is the identifier of the subcommand.
After this, it's the spigot's basic args.
Example: `/customcommand <identifier> <args[1]> <args[2]>`

After putting the logic inside the method and complete the method `getTabCompleter`, the subcommand is ready to be registered!

# Create a command with subcommands

Here, we'll not speak about the creation of the basic command. 
See [Creating a basic command](#creating-a-basic-command) if you want to know how to create a basic command.

When you create your class, do not remove the parameters in the `constructor` and the variable in the `super`.
```java
class CustomCommands extends GeneralCommand {
  public CustomCommands(List<Subcommand> subcommands) {
    super(subcommands);
  }
  
  @Override
  protected boolean command(Player player, String[] args) {
    // Commands logic
    return false;
  }
}
```

Now implements the subcommands inside your logic with the method `onSubcommand(player, args)`
- `player`: player who executed the command
- `args`: args of the command

This method will give you the result in a boolean like the method `CommandsExecutor::onCommand` of Spigot.
```java
@Override
protected boolean command(Player player, String[] args) {
  if (!onSubcommand(player, args)) {
    SenderHelper.sendWarning(player, "Unknown subcommand: " + args[0]);
  }
  return true;
}
```

Here it will send a warning to the player if the subcommand do not work.

# Register the commands

To register the command, you just need to use the classic way to implements the command.

If you do not used subcommands, it's as simple as the classic way:
```java
// inside the main file
getCommand("customcommand").setExecutor(new CustomCommand());
```

But if you used subcommands, you must create a list of Subcommands and put it into the constructor:
```java
// inside the main file
final List<Subcommand> list = new ArrayList();
list.add(new MySubcommand());

getCommand("customcommand").setExecutor(new CustomCommand(list));
```

And don't forget to put it inside your plugin.yml file!

# Create tab completer

:warning: It only works with commands with subcommands!

To create a tab completer, you need to create a new class who extends of `GeneralTabCompleter`.
```java
class CustomCommandCompleter extends GeneralTabCompleter {
  public CustomCommands(List<Subcommand> subcommands) {
    super(subcommands);
  }
  
  @Override
  protected List<String> complete(Player player, Subcommand subcommand, String[] args) {
    return null;
  }
}
```

The method `complete(player, subcommand, args)` is called when the player hits the button tab when he wants to autocomplete its command.

## Complete automatically

If you want to complete its command automatically, return `onSubcommand(player, subcommand, args)`: it'll complete automatically with the subcommands' information.
```java
@Override
protected List<String> complete(Player player, Subcommand subcommand, String[] args) {
  return onSubcommand(player, subcommand, args);
}
```

## Complete manually

If you don't want to complete automatically, you can put your logic inside this method.
It's the same logic as the Spigot's `TabCompleter::onTabComplete(sender, command, alias, args)`.

:warning: This method is called only when a subcommand is found! So you can't modify the first autocomplete.

## Register tab completer

To register it, just register a new instance of your class with the method `PluginCommand::setTabCompleter(completer)`.
```java
// inside the main file
final List<Subcommand> list = new ArrayList();
list.add(new MySubcommand());

getCommand("customcommand").setTabCompleter(new CustomCommandCompleter(list));
```

# Register custom game subcommands

You can add more subcommands to the game command (`/game`).

First, you need to create subcommands and put your logic inside.

Secondly, put the tab autocomplete inside `getTabCompleter`.

Thirdly, register it with the GameCommandManager's method `GameCommandManager::registerSubcommand(subcommand)`
- `subcommand`: subcommand of the game command

```java
class StateSubcommand extends Subcommand {
  public MySubcommand(GameProperties properties) {
    super("state", "See the state of the game", properties);
  }
  
  @Override
  public boolean onCommand(Player player, String[] args) {
    // logic of the subcommand here
    return true;
  }

  @Override
  public List<String> getTabCompleter(Player player, String[] args) {
    return null;
  }
}
```

```java
// file were you have a game instance
final GameCommandManager gameCmdManager = game.getCommandManager();
gameCmdManager.registerSubcommand(new StateSubcommand(game.getProperties()));
```