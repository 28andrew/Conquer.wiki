By default Conquer will attempt to use its built in implementations. If you want to write your own, you can either have it be part of Conquer itself (you'll have to open a pull request) or if you have own factions plugin, you can have the implementation be part of your factions plugin.

# Writing an implementation inside of Conquer

First you'll want to make a new folder named name of your factions plugin with `-impl` appended to the end (e.g `factionsuuid-impl`). Then you'll want to add `include 'name-of-folder'` to [settings.gradle](https://github.com/xXAndrew28Xx/Conquer/blob/master/settings.gradle). In addition to that, you have to make a `build.gradle` file in the folder that you made. 

If your plugin can be found on a repository, add a `repositories` closure to the build.gradle file with the repository inside it and that dependency in a `dependencies` closure (also add the project(':api') dependency). Also you'll need to add a `shadowJar` closure specifying to shadow in nothing (if you do actually need to shadow in a dependency, do that).
Example:
```groovy
repositories {
    maven {
        url 'https://repo.myurl.com'
    }
}

dependencies {
    compile project(':api')
    compile group: 'my.package', name: 'Factions', version: '1.7.8-A'
}

shadowJar {
    archiveName = "yourimplname-impl-${version}.${extension}"
    dependencies {
        exclude project(':api')
        exclude dependency('my.package:Factions:1.7.8-A')
    }
}
```
If it isn't in a repository, you can add it to the https://github.com/xXAndrew28Xx/Conquer/tree/master/libs folder and use it as a dependency: `compile name: 'NameOfTheJarWithoutTheExtension'`.

Next you have to make the `src/main/java` folder inside the impl folder. The `java` folder is where you'll write your code. Start off by making a package named `me.andrew28.addons.conquer.impl.<yourimplnamewithoutimpl>` (e.g me.andrew28.addons.conquer.impl.factionsuuid). All the classes in this package should have a short prefix in front of htem unique to your implementation (e.g FactionsUUID = `FU`, and MassiveCraft Factions = `MS`). To start off, make a class named <yourprefix>Plugin and have it extend `ConquerPlugin`.

Then make an empty constructor, `super`ing the name of your implementation.
Example:
```java
public MSPlugin() {
    super("Massivecraft Factions");
}
```

Then you need to implement `boolean canUse()`, return `true` if your factions plugin is running. Be sure to make the check specific enough that it will only be true if your plugin is the one being ran, here are some examples:
```java
/* The one used for FactionsUUID 
   I have to look at the size of the authors and make sure the last one is `drtshock`
   because there are some FactionsUUID forks
*/
@Override
public boolean canUse() {
    Plugin plugin = getPlugin("Factions");
    return plugin != null &&
            plugin.getDescription() != null &&
            plugin.getDescription().getAuthors() != null &&
            plugin.getDescription().getAuthors().size() == 3 &&
            plugin.getDescription().getAuthors().get(2).equals("drtshock") &&
            plugin.getDescription().getWebsite() == null;
}

/* The one used for Massivecraft Factions */
@Override
public boolean canUse() {
    Plugin factionsPlugin = getPlugin("Factions");
    return factionsPlugin != null &&
            factionsPlugin.getDescription() != null &&
            factionsPlugin.getDescription().getWebsite() != null &&
            factionsPlugin.getDescription().getWebsite().contains("massivecraft");
}
```

Now you will need to write the rest of the implementation, refer to the current implementation folders (e.g factionsuuid-impl, mfactions-impl, factionsone-impl) in this repository for guidance. If you ever need further assistance, feel free to contact xXAndrew28Xx (Email: `andrewtran312@gmail.com`, Discord: `Andrew°#1763`). You will see that some of the implementation classes use a WeakHashMap as a cache, this is to reuse the same instance of an implementation class retrieved stored in the WeakHashMap. Once a reference is lost to the key (ex: the key will be an OfflinePlayer/FPlayer for a `FUPlayer` (Factions UUID implementation for `ConquerPlayer`), the cached object will disappear also.

# Writing an implementation inside your own factions plugin
If you're writing an implementation inside your own factions plugin, you can follow similar steps above excluding the steps about `gradle` but you'll still need to somehow include the Conquer jar as a dependency (the steps will be different depending on your dependency manager, if you even have one). To register your implementation, call [Conquer](https://github.com/xXAndrew28Xx/Conquer/blob/master/plugin/src/main/java/me/andrew28/addons/conquer/Conquer.java).setFactions(FactionsPlugin) in your [onEnable](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/plugin/Plugin.html#isEnabled--).