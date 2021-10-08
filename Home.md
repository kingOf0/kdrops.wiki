First of all, you have to know theese two words: [B]Actions and Requirements[/B].

Actions[/B]
These are things that executed when all requirements is met.
 
[B]Command Action |[/B]Executes a command. | type:**COMMAND**
Required entry: [B]command' | String[/B]

[B]DropAction |[/B]Drops an item at entity's location. | type:**DROP**
Required entry: [B]'item' | XItemStack[/B]

[B]GiveAction |[/B]Gives item to killer. | [/B]type:**GIVE**
Required entry: [B]'item' | XItemStack[/B]

Requirements**
These are required scenarios to run actions.

**ChanceRequirement |**Chance. | type: CHANCE
Supports any double between 0.0 and 100.0
Required entry: **'chance' | Double 

TypeRequirement**| Entity's type should equal to this. | type: TYPE
[URL='https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html']Click here for list of all entity types.[/URL]
Required entry: **'entityType' | EntityType**

**NameRequirement** | Entity's name should equal to this. | type: NAME
Supports any double between 0.0 and 100.0
Required entry: **'name' | String 


Examples**

```java
requirements:
    typeCheck:
      type: TYPE
      entityType: ZOMBIE
    nameCheck:
      type: NAME
      name: "hombie"
```


1. It will check is entity's type equal to ZOMBIE.
2. Then it will check is entity's name to "hombie".



If above requirements are met, below actions will be executed.

```java
actions:
    dropStick:
      type: DROP
      item:
        material: STICK
    giveDiamond:
      type: GIVE
      item:
        material: DIAMOND
        amount: 3
        name: "§bSpecial Diamond!!"
```


1. It will drop a STICK
2. It will give the special diamond to killer.



**Note: You can use "§" instead of "&" for colorizing.**