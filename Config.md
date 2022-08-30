# Configuration file

The configuration file is very important to customize the plugin.

In GameLibrary, there is two class who helps creating a configuration file: `Config` and `ConfigAPI`.

## Setup the system

To setup the system, you must create a new instance of `ConfigAPI`.
Personally, I put it into a private static variable with a getter to have access to this in other class.
```java
class MyPlugin extends JavaPlugin {
  private static ConfigAPI CONFIG_API;

  public void onEnable() {
    CONFIG_API = new ConfigAPI(this);
  }
  
  public static ConfigAPI getConfigAPI() { return CONFIG_API; }
}
```

## Create a config

To create a config, you must create the base file inside the `resources` folder of your project.
If you do not create this, the `ConfigAPI` will throw a `NullPointerException` when you'll try to access to this file.

In that file, put the base config.
```yml
version: 0.3
changelog: Bruh, this is just a sample text
```

Now, you can access to this config with the method `ConfigAPI::getConfig(name)`.
- `name`: name of the file in the `resources` folder

This method give you a config object.
Now, you can get the `FileConfiguration` with the method `Config::get()`.

Do what do you want with the `FileConfiguration` and save the config with the method `Config::save()`.

You can also reload the config with `Config::reload()`.
```java
final ConfigAPI configAPI = MyPlugin.getConfigAPI();
final Config config = configAPI.get("file"); // here, the file in the resources folder is "file"
final FileConfiguration section = config.get();

final double version = section.getDouble("version");
section.set("version", double + 0.2);

config.save();

```