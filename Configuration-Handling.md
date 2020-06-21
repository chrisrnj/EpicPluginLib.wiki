With PluginConfig you can add default comments and values to your configurations and save them. EpicPluginLib uses [yaml-handler](https://github.com/Epicnicity322/yaml-handler).

## Creating and populating a default config
Firstly, you have to define a path to configuration, lets say mine is in `plugins/Example/config.yml`. Then you instantiate [PluginConfig](https://github.com/Epicnicity322/EpicPluginLib/blob/master/src/main/java/com/epicnicity322/epicpluginlib/core/config/PluginConfig.java) and use the methods `PluginConfig#addDefault(String, Object)` 
and `PluginConfig#addDefaultComment(String)` to populate your config.

```java
Path configPath = Paths.get("plugins/Example/config.yml");
PluginConfig pluginConfig = new PluginConfig(configPath);

pluginConfig.addDefaultComment("This will be printed when the configuration is saved.");
pluginConfig.addDefault("An Example Of.Configuration.Section", "value");
```
A PluginConfig holds a [Configuration](https://github.com/Epicnicity322/yaml-handler/blob/master/src/main/java/com/epicnicity322/yamlhandler/Configuration.java) inside with your default values.
Once you populated your PluginConfig, you can save it or load it using a [ConfigLoader](https://github.com/Epicnicity322/EpicPluginLib/blob/master/src/main/java/com/epicnicity322/epicpluginlib/core/config/ConfigLoader.java). To do that, you need to instantiate a ConfigLoader and register your PluginConfigs. Take a note that PluginConfigs with the same name may change to not have duplicates.
```java
ConfigLoader configLoader = new ConfigLoader();

configLoader.registerConfiguration(pluginConfig);
try {
    configLoader.loadConfigurations();
} catch (IOException ex) {
    // Could not save or update your PluginConfig.
    ex.printStackTrace();
}
```
The ConfigLoader will save your PluginConfig to its path if it doesn't exist or it will update the values of Configuration object inside PluginConfig to match the ones in the path. You can get the Configuration object in PluginConfig with `PluginConfig#getConfiguration()`.

A ConfigLoader can also restore your Configuration to its defaults if you set a version. `ConfigLoader#registerConfiguration(PluginConfig pluginConfig, String[] allowedVersions)`. If the key "Version" in the Configuration is not in the allowed versions, ConfigLoader will automatically restore it for you.
