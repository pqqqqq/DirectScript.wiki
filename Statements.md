Statements are actions, they do something, and may also return something. Statements are categorized into [generic (language-based) statements](https://github.com/pqqqqq/DirectScript/wiki/Statements#generic-statements), [Sponge statements](https://github.com/pqqqqq/DirectScript/wiki/Statements#sponge-statements) and internal statements.

# Generic Statements #
Below is a full list of current generic statements, what they do, and an example of each.  
Any _\*argument\*_ that is italicized and is surrounded by asterisks is optional.

### Absolute ###
**Usage:** abs(number)  
**Returns:** The absolute number.  
**Example:** abs(-1) returns 1  
**Description:** Gets the absolute value for a number.  

### Boolean ###
**Usage:** bool(arg)  
**Returns:** The boolean value.  
**Example:** bool("true") returns true  
**Description:** Gets the boolean value of a literal.  

### Ceil ###
**Usage:** ceil(number)  
**Returns:** The rounded number.  
**Example:** ceil(0.25) returns 1  
**Description:** Rounds a number up to the nearest unit (one).

### Character ###
**Usage:** chr(number)  
**Returns:** The corresponding character.  
**Example:** chr(65) returns A  
**Description:** Gets the character corresponding to its ordinal in the ASCII chart.  

### Contains ###
**Usage:** contains(container [string, array or map], item)  
**Returns:** True if the item is in the container.  
**Example:** contains("hello", "l") returns true, contains({1, 2, 3}, 4) returns false, contains({"key" : "value"}, "otherkey") returns false  
**Description:** Checks if an item is present in a container (which can be a string, array or map).

### Date ###
**Usage:** date(format, _\*unixMillis\*_)  
**Returns:** The formatted date.  
**Example:** date("h:mm a") returns the current 12-hour time.  
**Description:** Gets the absolute value for a number. For more details on formats, see: https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html  

### Decrement ###
**Usage:** --number or number--  
**Returns:**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--number: The number after its decreased by 1.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;number--: The number before its decreased by 1.  
**Example:** For a variable **number** with the value 2:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;--number returns 1  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;number-- returns 2  
**Description:** Subtracts one from a variable, and returns the value either before, or after the decrement.  

### Ends With ###
**Usage:** endswith(string, sequence)  
**Returns:** True if the string ends with the given sequence.  
**Example:** endswith("hello", "llo") returns true  
**Description:** Checks if a string ends with the given sequence.  

### Find/Index of ###
**Usage:** find(string, sequence)  
**Returns:** The location of the sequence, or -1 if it is not within the string.  
**Example:** find("hello", "he") returns 0  
**Description:** Gets the index of which a given sequence appears in a string.  

### Floor ###
**Usage:** floor(number)  
**Returns:** The rounded number.  
**Example:** floor(0.75) returns 0  
**Description:** Rounds a number down to the nearest unit (one).

### Increment ###
**Usage:** ++number or number++  
**Returns:**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;++number: The number after its increased by 1.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;number++: The number before its increased by 1.  
**Example:** For a variable **number** with the value 2:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;++number returns 3  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;number++ returns 2  
**Description:** Adds one to a variable, and returns the value either before, or after the increment.

### Join ###
**Usage:** join(string, glue, _\*startIndex\*_, _\*endIndex\*_)  
**Returns:** A string containing the contents of an array, glued together by another string.  
**Example:** join({"hello", 5, 2}, ", ") returns "hello, 5, 2"  
**Description:** Joins the contents of an array together by a glue string.  

### Lowercase ###
**Usage:** lowercase(string)  
**Returns:** The string with all its letters in lowercase.  
**Example:** lowercase("HeLlO") returns hello  
**Description:** Converts any uppercase letters into their lowercase counterparts.  

### Millis ###
**Usage:** millis()  
**Returns:** The unix milliseconds (from epoch).  
**Example:** millis() returns the current unix time  
**Description:** Gets the current unix time. For more details, see: https://docs.oracle.com/javase/7/docs/api/java/lang/System.html#currentTimeMillis()

### Number ###
**Usage:** number(arg)  
**Returns:** The number value.  
**Example:** number(5) returns tr5e  
**Description:** Gets the number value of a literal.  

### Ordinal ###
**Usage:** ord(character)  
**Returns:** The ordinal of a character.  
**Example:** ord("A") returns 65  
**Description:** Gets the ordinal of a character, according to the ASCII chart. This is the opposite of character (chr).  

### Random Double ###
**Usage:** randomdouble(_\*Minimum\*_, _\*Maximum\*_)  
**Returns:** A random double (decimal number) from the minimum to the maximum.  
**Example:** randomdouble(5, 10) may return 7.65378  
**Description:** Gets a random decimal number between the two bounds.  

### Random Integer ###
**Usage:** randomint(_\*Minimum\*_, _\*Maximum\*_)  
**Returns:** A random integer (non-decimal number) from the minimum to the maximum.  
**Example:** randomint(5, 10) may return 7  
**Description:** Gets a random non-decimal number between the two bounds.  

### Read File ###
**Usage:** readfile(filepath)  
**Returns:** The contents of the file.  
**Example:** readfile("C:/file.txt") will return the contents of the file file.txt in the C drive  
**Description:** Gets the contents of a file, and returns it in a string.  

### Repeat ###
**Usage:** repeat(something, times)  
**Returns:** Repeats something x number of times.  
**Example:** repeat("b", 5) returns {"b", "b", "b", "b", "b"}  
**Description:** Repeats a string, number, or any data type for as many times as specified and stores it in an array.  

### Replace ###
**Usage:** replace(string, sequence, _\*replacement\*_)  
**Returns:** The string with its replaced sequence.  
**Example:** replace("hello", "l", "p") returns heppo, replace("hello", "l") returns heo  
**Description:** Replaces a sequence in a string with something else, or deletes it entirely if no replacement is specified.  

### Round ###
**Usage:** round(number)  
**Returns:** The rounded number.  
**Example:** round(0.25) returns 0, round(0.75) returns 1
**Description:** Rounds a number 0.5 up to the nearest unit (one).

### Script (not declaration) ###
**Usage:** script(getter)  
**Getters:** line, scriptLine
**Returns:** Something based on the getter.  
**Example:** script("line") will return the line in the script file, script("scriptLine") will return the line of the script.  
**Description:** A statement pertaining to script functionality.

### String ###
**Usage:** string(arg)  
**Returns:** The string value.  
**Example:** string(true) returns "true", string(1) returns "1".  
**Description:** Gets the string value of a literal.  

### Sublist ###
**Usage:** sublist(array, start, _\*end\*_)  
**Returns:** The sub-list.  
**Example:** sublist({1, 2, 3, 4}, 2) returns {2, 3, 4}, sublist({1, 2, 3, 4}, 2, 3) returns {2, 3}  
**Description:** Creates a sub-list from the given bounds of a larger list.  

### Substring ###
**Usage:** substring(string, start, _\*end\*_)  
**Returns:** The sub-string.  
**Example:** substring("1234", 2) returns "234", substring("1234", 2, 3) returns "23"  
**Description:** Creates a sub-string from the given bounds of a larger string.

### Trim ###
**Usage:** trim(string)  
**Returns:** The trimmed string.  
**Example:** trim("    blah blah      ") returns "blah blah"    
**Description:** Removes any leading or trailing whitespace (spaces, tabs or new lines) from a string.     

### Uppercase ###
**Usage:** uppercase(string)  
**Returns:** The string with all its letters in uppercase.  
**Example:** uppercase("HeLlO") returns HELLO  
**Description:** Converts any lowercase letters into their uppercase counterparts.  
  
  
**Statements that do not return anything:**  
### Break ###
**Usage:** break  
**Description:** To be used within a loop (for, while, etc) to exit the loop fully.  
**Example:** 
```
while (true) {
   break
   print("hello")
}
```
Would not return anything.

### Call ###
Documentation needed.

### Continue ###
**Usage:** continue  
**Description:** To be used within a loop (for, while, etc) to move on to the next iteration.  
**Example:** 
```
for (i = 1,5) {
  if (i == 2) {
    continue
  }
  
  print (i)
}
```
Would only return 1 3 4 5 (on separate lines).

### If, Else if, and Else ###
**Usage:**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if (condition) {  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;} else if (condition) {  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;} else {  
**Description**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If: Executes anything within its block only if the condition inside is true (the condition is only checked once)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Else if: To be used after an if statement, if the first if statement (or any else if statements after it) are all false, and the condition inside is true, the code inside will be executed.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Else: If the stream of if and else if statements above it are all false, this will be executed. There can only be one else statement per stream.  
**Examples:**  
```
if (1 == 1) {
  print("First")
} else if (2 == 3) {
  print("Second")
} else if (2 == 2) {
  print("Third")
} else {
  print("Fourth")
}
```

This sequence will ONLY print First.  

```
if (1 == 5) {
  print("First")
} else if (2 == 3) {
  print("Second")
} else if (2 == 2) {
  print("Third")
} else {
  print("Fourth")
}
```

This sequence will ONLY print Third.

### For ###
**Usage:** for (var = min, max, _\*increment\*_) {  
**Description:** Creates a counting loop, in which the code block is executed as long as the variable is within the bounds. The current state of the count is also saved in the variable specified.  
**Example:**
```
for (i=1,10,2) {
   print(i)
}
```

This would print 1 3 5 7 9 on separate lines.  

### For each ###
**Usage:** foreach (variable in array) {  
**Description:** Creates a loop in where the code block will go through all items in an array, setting the value of a variable to each one through each loop.  
**Example:**
```
foreach (item in {"hello", 1, 6}) {
  print (item)
}
```

This would print hello 1 6 on separate lines.

### For K,V (key value) ###
**Usage:** forkv(key, value in map) {  
**Description:** Similar to foreach, except it is used for maps, and both the key and value of the map entry are set to separate variables.  
**Example:**
```
forkv(key, value in {"hello" : 5, "key" : "value"}) {
  print (key + ", " + value)
}
```

This would print hello, 5 key, value on separate lines.  

### Print ###
**Usage:** print(something)  
**Description:** Prints something out to the console.  
**Example:** print("Hello World!") would print Hello World! to the console.  

### Remove Index ###
**Usage:** removeindex(variable, index)  
**Description:** Removes the value at the index of a variable whose value is a array.  
**Example:**  
```
variable = {"hello", "goodbye"}
removeindex(variable, 1)
print(variable)
```

This would print {"goodbye")

### Remove ###
**Usage:** remove(variable, key)  
**Description:** Removes the key-value pair of a map in variable.  
**Example:**  
```
variable = {"hello" : 1, "goodbye" : 2}
remove(variable, "hello")
print(variable)
```

This would print {"goodbye" : 2)

### Return ###
Documentation needed

### Schedule ###
**Usage:** schedule(_\*delay\*_, _\*\interval*_)  
**Description:** Schedules a delayed, or repeated task. If no delay is specified (or is 0), the task will execute on the next tick. If no tick is specified (or is 0), the task will only execute once. The times are all formattable (9s would be 9 seconds).  
**Example:**  
```
schedule("10s500ms") {
    print("hello")
}
```

This would print hello after 10 and a half seconds.

## Sets ##
"Sets" are ways to modify a variable. There are many types, and some we have already mentioned.

### Add ###
**Usage:** variable += amount  
**Description:** Adds a given number to another, appends one string to another, or combines two arrays. If the return type is requested, it will be given after the addition.  
**Example:**  
```
variable = 5
print(variable += 2.65)

variable = "Hello"
print(variable += " World!")

variable = {1, 2}
print(variable += {3, 4})
```

The first will set print and set the value to 7.65  
The second will set and print "Hello World!"  
The third will set and print {1, 2, 3, 4}  

### Divide ###
**Usage:** variable /= amount  
**Description:** Divides a given number by another.
**Example:**  
```
variable = 5
print(variable /= 2)
```

This will print and set the variable to 2.5  

### Multiply ###
**Usage:** variable *= amount  
**Description:** Multiplies a given number by another.
**Example:**  
```
variable = 5
print(variable *= 2)
```

This will print and set the variable to 10  

### Power ###
**Usage:** variable ^= amount  
**Description:** Raises a given number to another.
**Example:**  
```
variable = 5
print(variable ^= 2)
```

This will print and set the variable to 25  

### Root ###
**Usage:** variable `= nthroot  
**Description:** Roots the number nth times.  
**Example:**  
```
variable = 125
print(variable `= 3)
```

This will print and set the variable to 3  

### Subtract ###
**Usage:** variable -= amount  
**Description:** Subtracts a given number from another.
**Example:**  
```
variable = 5
print(variable -= 4)
```

This will print and set the variable to 1  

### Set ###
**Usage:** variable = amount  
**Description:** Sets a given variable to another.
**Example:**  
```
variable = 5
print(variable)
```

This will print 5.  

### Set explicit ###
**Usage:** set("variable", value)  
**Description:** An explicit set statement. This is useful for reflection, as the variable name is parsed (and therefore must be surrounded in quotes).
**Example:**  
```
set("variable", 5)
print(variable)
```

This will print 5, however a more practical example of this is:  

```
variable1 = "variable2"
set(variable1, "hello")
print($variable1)
print(variable2)
```

Both of these prints would print hello, and both reference the same variable.  

### While ###
**Usage:** while (condition) {  
**Description:** Creates a loop in where the code block will be executed as long as the condition is true (the condition will be re-checked after each loop).  
**Example:**
```
variable = 1
while (variable++ < 5) {
    print (variable)  
}
```

This would print 1 2 3 4 5 on separate lines.  

### Write File ###
Documentation needed.

# Sponge Statements #
Below is a full list of current Sponge statements, what they do, and an example of each.  
 
Most sponge statements have several components, therefore this will be further subdivided into those components. The argument "object" will appear everywhere, these are argument that are optional if you'd like to specify which thing you'd like to check for. If you don't specify, DS will attempt to read your mind.  
  
Note: although health, for example, is a property of living entities, you can either use @living("health") which will guess the living entity you are talking about, or you can use @player("health") since players are living entities.    
  
All sponge statements are separated from others by beginning with @.  
Any _\*argument\*_ that is italicized and is surrounded by asterisks is optional.

## Blocks ##
These are sponge statements for blocks, or locations within the world.

### ID ###
**Usage:** @block("id") or @block(_\*object\*_, "id")  
**Description:** Gets the ID of the block's type (e.g. minecraft:stone).  

### Name ###
**Usage:** @block("name") or @block(_\*object\*_, "name")  
**Description:** Gets the name of the block's type.  

### Variant ###
**Usage:** @block("variant") or @block(_\*object\*_, "variant")  
**Description:** Gets the variant. This is very undocumented within Sponge, so you'll have to platy around with it.  

### Set ###
**Usage:** @block("set", type) or @block(_\*object\*_, "set", type)  
**Description:** Sets the block type at the location.  
**Example:** @block({"world", 0, 0, 0}, "minecraft:stone")  

## Entity ##
These are entities within the world.  

### Location ###
**Usage:** @entity("location") or @entity(_\*object\*_, "location")  
**Description:** Gets the current location/block of the entity.  

### World ###
**Usage:** @entity("world") or @entity(_\*object\*_, "world")  
**Description:** Gets the current world of the entity.  

### ID ###
**Usage:** @entity("type") or @entity(_\*object\*_, "type")  
**Description:** Gets the entity's type.  

### Uuid ###
**Usage:** @entity("uuid") or @entity(_\*object\*_, "uuid")  
**Description:** Gets the UUID (unique identifier) for the entity.  

### Kill ###
**Usage:** @entity("kill") or @entity(_\*object\*_, "kill")  
**Description:** Kills the entity. DO NOT try this on players.  

### Rotation ###
**Usage:** @entity("rotation") or @entity(_\*object\*_, "rotation")  
**Description:** Gets the rotation of the entity, as a 3D vector (array with 3 things)  

### Direction ###
**Usage:** @entity("direction") or @entity(_\*object\*_, "direction")  
**Description:** Gets the direction of the entity, useful for projections.  

### Transform ###
**Usage:** @entity("transform") or @entity(_\*object\*_, "transform")  
**Description:** Gets the transform of an entity, it's position rotation and scale.  

### Velocity ###
**Usage:** @entity("velocity") or @entity(_\*object\*_, "velocity")  
**Description:** Gets the velocity of the entity, as a 3D vector (array with 3 things)   

### Owner ###
**Usage:** @entity("owner") or @entity(_\*object\*_, "owner")  
**Description:** Gets the owner of the tameable entity, if available.  

### Teleport ###
**Usage:** @entity("teleport", location, _\*safely?\*_) or @entity(_\*object\*_, "teleport", location, _\*safely?\*_)  
**Description:** Teleports the entity to the location.  
**Example:**  @entity("teleport", {"world", 0, 80, 0}, true)

### Set Rotation ###
**Usage:** @entity("setrotation", rotation) or @entity(_\*object\*_, "setrotation", rotation)  
**Description:** Sets the rotation of the entity, given a 3D array.  

### Set Transform ###
**Usage:** @entity("settransform", transform) or @entity(_\*object\*_, "settransform", transform)  
**Description:** Sets the transform of an entity.  

### Set Velocity ###
**Usage:** @entity("setvelocity") or @entity(_\*object\*_, "setvelocity", velocity)  
**Description:** Sets the velocity of the entity.  

### Entities Nearby ###
**Usage:** @entity("near", distance, _\*includeself?\*_) or @entity(_\*object\*_, "near", distance, _\*includeself?\*_)  
**Description:** Gets an array of all entities that are within a given distance from this entity. If specified (includeself is true), this will also include the entity itself.  
**Example:** @entity("near", 10) - This will get all entities within a 10 block radius.  

### Set Owner ###
**Usage:** @entity("setowner", owner) or @entity(_\*object\*_, "setowner", owner)  
**Description:** Sets the owner of this tameable entity.  

## Event ##
Documentation needed.

## Explosion ##
These are sponge statements for an explosion; this will only be able to receive information about the explosion.  

### Origin ###
**Usage:** @explosion("origin") or @explosion(_\*object\*_, "origin")  
**Description:** Gets the origin (location) of the blast.  

### Radius ###
**Usage:** @explosion("radius") or @explosion(_\*object\*_, "radius")  
**Description:** Gets the radius of the blast.  

### Fire ###
**Usage:** @explosion("fire") or @explosion(_\*object\*_, "fire")  
**Description:** Gets if the environment will be inflamed due to the blast.  

### Break Blocks ###
**Usage:** @explosion("breakblocks") or @explosion(_\*object\*_, "breakblocks")  
**Description:** Gets if the environment will destroyed due to the blast.  

### Smoke ###
**Usage:** @explosion("smoke") or @explosion(_\*object\*_, "smoke")  
**Description:** Gets if smoke will be present due to the blast.  

## Item ##
These are sponge statements for items within an inventory (stacks).  

### ID ###
**Usage:** @item("id") or @item(_\*object\*_, "id")  
**Description:** Gets the id of the item's type (e.g. minecraft:diamond_pickaxe)  

### Name ###
**Usage:** @item("name") or @item(_\*object\*_, "name")  
**Description:** Gets the name of the item's type.  

### Amount ###
**Usage:** @item("amount") or @item(_\*object\*_, "amount")  
**Description:** Gets the amount of the item in the stack.  

### Damage ###
**Usage:** @item("damage") or @item(_\*object\*_, "damage")  
**Description:** Gets the damage (variant) of the stack, as a 16-bit short (integer). By default, this is 0.  

### Display Name ###
**Usage:** @item("display name") or @item(_\*object\*_, "display name")  
**Description:** Gets the display name of the item.  

### Lore ###
**Usage:** @item("lore") or @item(_\*object\*_, "lore")  
**Description:** Gets the lore of the item.  

### Set Display Name ###
**Usage:** @item("set display name", displayname) or @item(_\*object\*_, "set display name", displayname)  
**Description:** Sets the display name for an item.  

### Set Lore ###
**Usage:** @item("set lore", lore) or @item(_\*object\*_, "set lore", lore)  
**Description:** Sets the lore for an item. The lore given is just an array of the lines.  

### Set Damage ###
**Usage:** @item("set damage", damage) or @item(_\*object\*_, "set damage", damage)  
**Description:** Sets the damage (variant) for the item.  

## Living ##
These are sponge statements for living entities.  

### Health ###
**Usage:** @living("health") or @item(_\*object\*_, "health")  
**Description:** Gets the health of the living entity.  

### Max Health ###
**Usage:** @living("max health") or @item(_\*object\*_, "max health")  
**Description:** Gets the maximum health of the living entity.  

### Last Attacker ###
**Usage:** @living("last attacker") or @item(_\*object\*_, "last attacker")  
**Description:** Gets the last attacker of the living entity.  

### Last Damage ###
**Usage:** @living("last damage") or @item(_\*object\*_, "last damage")  
**Description:** Gets the last damage points the living entity received. 

### Set Health ###
**Usage:** @living("set health", health) or @item(_\*object\*_, "set health", health)  
**Description:** Sets the health of the living entity.   

### Set Maximum Health ###
**Usage:** @living("set max health", maxhealth) or @item(_\*object\*_, "set max health", maxhealth)  
**Description:** Sets the maximum health of the living entity.   

## Location ##
These are sponge statements for locations.

## Player ##
These are sponge statements for players. Note: you can still do @player("health") or @player(_\*player\*_, "health") and other properties similar that aren't distinct to players only.  

### Name ###
**Usage:** @player("name") or @player(_\*object\*_, "name")  
**Description:** Gets the name of the player.   

### Uuid ###
**Usage:** @player("uuid") or @player(_\*object\*_, "uuid")  
**Description:** Gets the uuid (unique identifier) of the player.  

### Ip ###
**Usage:** @player("ip") or @player(_\*object\*_, "ip")  
**Description:** Gets the IP address of the player.  

### Hand ###
**Usage:** @player("hand") or @player(_\*object\*_, "hand")  
**Description:** Gets the item (stack) in the player's hand.  

### Helmet ###
**Usage:** @player("helmet") or @player(_\*object\*_, "helmet")  
**Description:** Gets the item (stack) present on the player's head.  

### Chest ###
**Usage:** @player("chest") or @player(_\*object\*_, "chest")  
**Description:** Gets the item (stack) present on the player's chest.  

### Pants ###
**Usage:** @player("pants") or @player(_\*object\*_, "pants")  
**Description:** Gets the item (stack) present on the player's legs.  

### Boots ###
**Usage:** @player("boots") or @player(_\*object\*_, "boots")  
**Description:** Gets the item (stack) present on the player's feet.  

### Hunger ###
**Usage:** @player("hunger") or @player(_\*object\*_, "hunger")  
**Description:** Gets the hunger (food level) of the player.  

### Saturation ###
**Usage:** @player("saturation") or @player(_\*object\*_, "saturation")  
**Description:** Gets the saturation (related to hunger) of the player.  

### Exhaustion ###
**Usage:** @player("exhaustion") or @player(_\*object\*_, "exhaustion")  
**Description:** Gets the exhaustion (related to hunger) of the player.  

### Level ###
**Usage:** @player("level") or @player(_\*object\*_, "level")  
**Description:** Gets the experience level of the player.  

### Total Experience ###
**Usage:** @player("totalexp") or @player(_\*object\*_, "totalexp")  
**Description:** Gets the total experience of the player.  

### Experience Since Level ###
**Usage:** @player("exp since level") or @player(_\*object\*_, "exp since level")  
**Description:** Gets the experience gained by the player since they leveled.  

### Permission ###
**Usage:** @player("permission", permission) or @player(_\*object\*_, "permission", permission)  
**Description:** Checks if the player has the permission.  

### Set Hunger ###
**Usage:** @player("set hunger", hunger) or @player(_\*object\*_, "set hunger", hunger)  
**Description:** Sets the hunger (food level) of the player.   

### Set Saturation ###
**Usage:** @player("set saturation", saturation) or @player(_\*object\*_, "set saturation", saturation)  
**Description:** Sets the saturation (related to hunger) of the player.   

### Set Exhaustion ###
**Usage:** @player("set exhaustion", exhaustion) or @player(_\*object\*_, "set exhaustion", exhaustion)  
**Description:** Sets the exhaustion (related to hunger) of the player.   

### Kick ###
**Usage:** @player("kick", _\*message\*_) or @player(_\*object\*_, "kick", _\*message\*_)  
**Description:** Kicks the player from the server with a message (if specified).  

### Command ###
**Usage:** @player("command", command) or @player(_\*object\*_, "command", command)  
**Description:** Forces the player to run a command. Note: Do not add the beginning slash.    

### Give ###
**Usage:** @player("give", item) or @player(_\*object\*_, "give", item)  
**Description:** Gives the player the item.   
**Example:** @player("give", {"type" : "minecraft:stone", "amount" : 5})  

### Take ###
**Usage:** @player("take", item) or @player(_\*object\*_, "take", item)  
**Description:** Takes an item from the player.   
**Example:** @player("take", {"type" : "minecraft:stone", "amount" : 5})  

### Set Level ###
**Usage:** @player("set level", level) or @player(_\*object\*_, "set level", level)  
**Description:** Sets the experience level of the player.  

### Set Total Experience ###
**Usage:** @player("settotalexp") or @player(_\*object\*_, "settotalexp")  
**Description:** Sets the total experience of the player.  

### Set Experience Since Level ###
**Usage:** @player("set exp since level", expsincelevel) or @player(_\*object\*_, "set exp since level", expsincelevel)  
**Description:** Sets the experience gained by the player since they leveled.  

### Set Hand ###
**Usage:** @player("set hand") or @player(_\*object\*_, "set hand")  
**Description:** Sets the item (stack) in the player's hand.  

## Server ##
Documentation needed.

## Source ##
Documentation needed.

## Transaction ##
Documentation needed.

## Vector ##
Documentation needed.

## World ##
Documentation needed.

## Misc. (not components) ##
Most, if not all of these standalone statements are within a statement above, but these have been added for convenience.  

### Broadcast ###
Documentation needed.

### Cancel ###
Documentation needed.

### Console ###
Documentation needed.

### Equip ###
Documentation needed.

### Send ###
Documentation needed.