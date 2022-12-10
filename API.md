[![HuskTowns banner](https://raw.githubusercontent.com/WiIIiam278/HuskTowns/master/images/banner-graphic.png)](https://github.com/WiIIiam278/HuskTowns)
# HuskTowns API v1
![](https://jitpack.io/v/net.william278/HuskTowns.svg)

The HuskTowns API provides methods to get data from HuskTowns directly.

The API accesses cached data and can be used to check for things such as players being able to build on certain chunks, etc. This page contains how to use the API and provides example usages for developers.

### Table of Contents
- [HuskTowns API v1](#husktowns-api-v1)
    - [Table of Contents](#table-of-contents)
  - [Getting the API](#getting-the-api)
    - [Gradle](#gradle)
    - [Maven](#maven)
    - [HuskTownsAPI.getInstance()](#husktownsapigetinstance)
  - [Using the API](#using-the-api)
    - [Check if a location or block is in the wilderness](#check-if-a-location-or-block-is-in-the-wilderness)
      - [Method](#method)
      - [Example](#example)
    - [Get the name of a town at a location](#get-the-name-of-a-town-at-a-location)
      - [Method](#method-1)
      - [Example](#example-1)
    - [Get whether a player is in a town](#get-whether-a-player-is-in-a-town)
      - [Method](#method-2)
      - [Example](#example-2)
    - [Get the name of a town a player is in](#get-the-name-of-a-town-a-player-is-in)
      - [Method](#method-3)
      - [Example](#example-3)
    - [Get whether the player can build at a location. There are also methods for checking if a player can open containers / interact with the environment.](#get-whether-the-player-can-build-at-a-location-there-are-also-methods-for-checking-if-a-player-can-open-containers--interact-with-the-environment)
      - [Method](#method-4)
      - [Example](#example-4)
    - [Get a list of all the town names](#get-a-list-of-all-the-town-names)
      - [Method](#method-5)
      - [Example](#example-5)
    - [Get a list of all the town names who have a public spawn](#get-a-list-of-all-the-town-names-who-have-a-public-spawn)
      - [Method](#method-6)
      - [Example](#example-6)
    - [Get town bio / greeting / farewell message](#get-town-bio--greeting--farewell-message)
      - [Methods](#methods)
      - [Example](#example-7)

## Getting the API
HuskTownsAPI is available [from JitPack](https://jitpack.io/#WiIIiam278/HuskTowns).

### Gradle
Add the JitPack repository in your root build.gradle at the end of repositories:
```groovy
	allprojects {
		repositories {
			maven { url 'https://jitpack.io' }
		}
	}
```
Add the dependency, replacing `Tag` with the latest version of HuskTowns
```groovy
	dependencies {
	        compileOnly'net.william278:HuskTowns:Tag'
	}
```

### Maven
Add the JitPack repository to your pom.xml
```xml
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```
Add the dependency, replacing `Tag` with the latest version of HuskTowns
```xml
	<dependency>
	    <groupId>net.william278</groupId>
	    <artifactId>HuskTowns</artifactId>
	    <version>Tag</version>
        <scope>provided</scope>
	</dependency>
```

### HuskTownsAPI.getInstance()
Once you have added the API dependency, you can get an instance of it using `HuskTownsAPI.getInstance()`. This is the entrypoint for utilising the various methods, which you can look at on the [Javadoc](https://javadoc.jitpack.io/com/github/WiIIiam278/HuskTowns/latest/javadoc/).

## Using the API
### Check if a location or block is in the wilderness

#### Method
```java
/**
* Check if the specified {@link Block} is in the wilderness (outside of a claim).
* @param block {@link Block} to check.
* @return true if the {@link Block} is in the wilderness; otherwise return false.
*/
boolean isWilderness = HuskTownsAPI.getInstance().isWilderness(Block block);
```
or
```java
/**
* Check if the specified {@link Location} is in the wilderness (outside of a claim).
* @param location {@link Location} to check.
* @return true if the {@link Location} is in the wilderness; otherwise return false.
*/
boolean isWilderness = HuskTownsAPI.getInstance().isWilderness(Location location);
```

#### Example
```java
Location location = player.getLocation();
if (isWilderness(location)) {
  player.sendMessage("In wilderness");
} else {
  player.sendMessage("In a claim");
}
```

### Get the name of a town at a location

#### Method
```java
/**
* Returns the name of the town at the specified {@link Location}.
* @param location {@link Location} to check.
* @return the name of the town who has a claim at the specified {@link Location}; null if there is no claim there.
*/
String town = HuskTownsAPI.getInstance().getTownAt(Location location);
```

#### Example
```java
String townName = HuskTownsAPI.getInstance().getTownAt(player.getLocation());
if (townName == null) {
  player.sendMessage("In wilderness")
} else {
  player.sendMessage("You're standing in " + townName)
}
```

### Get whether a player is in a town

#### Method
```java
/**
* Returns true if the {@link Player} is in a town; false if not.
* @param player {@link Player} to check.
* @return true if the {@link Player} is in a town; false otherwise.
*/
boolean inTown = HuskTownsAPI.getInstance().isInTown(Player player);
```

#### Example
```java
boolean inTown = HuskTownsAPI.getInstance().isInTown(player);
if (inTown) {
  player.sendMessage("You're a member of a town")
} else {
  player.sendMessage("You're not a member of a town")
}
```

### Get the name of a town a player is in

#### Method
```java
/**
* Returns the name of the town the {@link Player} is currently in; null if they are not in a town
* @param player {@link Player} to check.
* @return the name of the town the {@link Player} is currently in; null if they are not in a town.
*/
String town = HuskTownsAPI.getInstance().getPlayerTown(Player player);
```

#### Example
```java
String townName = HuskTownsAPI.getInstance().getPlayerTown(player);
if (townName == null) {
  player.sendMessage("You're not in a town")
} else {
  player.sendMessage("You're a member of " + townName)
}
```

### Get whether the player can build at a location. There are also methods for checking if a player can open containers / interact with the environment.

#### Method
```java
/**
* Returns whether or not the specified {@link Player} can build at the specified {@link Location}.
* @param player {@link Player} to check.
* @param location {@link Location} to check.
* @return true if the player can build at the specified {@link Location}; false otherwise.
*/
boolean canBuild = HuskTownsAPI.getInstance().canBuild(Player player, Location location);
```

#### Example
```java
boolean canBuild = HuskTownsAPI.getInstance().canBuild(player, player.getLocation());
if (canBuild) {
  player.sendMessage("You can build here!")
} else {
  player.sendMessage("You don't have access to build here.")
}
```

### Get a list of all the town names
#### Method
```java
/**
* Get a list of the names of all towns
* @return A HashSet of all town names
*/
HashSet<String>  towns = HuskTownsAPI.getInstance().getTowns();
```

#### Example
```java
HashSet<String>  towns = HuskTownsAPI.getInstance().getTowns();
StringJoiner joiner = new StringJoiner(", ");
for (String townName : towns) {
  joiner.add(townName);
}
player.sendMessage("Towns on the server: " + joiner.toString());
```

### Get a list of all the town names who have a public spawn
#### Method
```java
/**
* Get a list of the names of all towns who have their town spawn set to public
* @return A HashSet of the names of all towns with their spawn set to public
*/
HashSet<String>  publicSpawnTowns = HuskTownsAPI.getInstance().getTownsWithPublicSpawn();
```

#### Example
```java
HashSet<String>  publicSpawnTowns = HuskTownsAPI.getInstance().getTownsWithPublicSpawn();
StringJoiner joiner = new StringJoiner(", ");
for (String townName : publicSpawnTowns ) {
  joiner.add(townName);
}
player.sendMessage("Towns you can build in: " + joiner.toString());
```

### Get town bio / greeting / farewell message
#### Methods
```java
/**
* Returns the message sent to players when they enter a town's claim
* @param townName The name of the town
* @return The town's greeting message.
*/
String  welcomeMessage = HuskTownsAPI.getInstance().getTownGreetingMessage(String townName);

/**
* Returns the message sent to players when they leave a town's claim
* @param townName The name of the town
* @return The town's farewell message.
*/
String  farewellMessage = HuskTownsAPI.getInstance().getTownFarewellMessage(String townName);

/**
* Returns the bio of a town
* @param townName The name of the town
* @return The town's bio.
*/
String  bio = HuskTownsAPI.getInstance().getTownBio(String townName);
```

#### Example
```java
HuskTownsAPI huskTownsAPI = HuskTownsAPI.getInstance();
Player player = e.getPlayer();

if (huskTownsAPI.isInTown(player) {
  final String townName = huskTownsAPI.getPlayerTown(player)
  player.sendMessage("You are in the town, " + townName);
  player.sendMessage(huskTownsAPI.getBio("Bio: " + townName));
  player.sendMessage(huskTownsAPI.getWelcomeMessage("Greeting message: " + townName));
  player.sendMessage(huskTownsAPI.getFarewellMessage("Farewell message: " + townName));
} else {
  player.sendMessage("You are not in a town!");
}
```