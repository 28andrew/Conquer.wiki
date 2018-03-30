# API Usage
Conquer, while it was originally created to be a Skript addon, also has an API that other plugins can use to easily hook into multiple different Factions plugins with the same code.

First make sure to either `depend` or `softdepend` on `Conquer` in your plugin's `plugin.yml`:
```yml
depend: [Conquer]
#or softdepend: [Conquer]
```
If you're using `softdepend`, then make sure to check if Conquer is enabled before accessing any of its APIs
```java
if (Bukkit.getServer().getPluginManager().isPluginEnabled("Conquer")) {
    // access Conquer APIs here
}
```
Then you'll need to get an instance of Conquer. You can either use the static getter:
```java
Conquer conquer = Conquer.getInstance();
```
or via the `PluginManager`:
```java
Conquer conquer = (Conquer) Bukkit.getServer().getPluginManager().getPlugin("Conquer");
```
With an instance of Conquer, you can get an instance of the `FactionsPlugin` which may be `null` if none have registered themselves yet:
```java
FactionsPlugin factions = conquer.getFactions();
```
If this is in your own Factions plugin, you can even set the FactionsPlugin:
```java
conquer.setFactions(new YourFactionsPluginImpl());
```
With an instance of the FactionsPlugin, you can now do factions related things!

Refer to the [javadoc](https://xxandrew28xx.github.io/Conquer/javadoc/index.html) for more detailed information on the API.