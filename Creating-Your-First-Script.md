# Terminology #
To begin, we must first familiarize ourselves with some common, and some specific, concepts with both scripting and DirectScript.

### Scripts ###
Scripts are things, lines of code, that do something for you. Each script does something unique.

### Script Files ###
A script file is a file on your desktop/server that contains scripts.

### Causes ###
A cause is an event in Minecraft, such as a player's death or the server starting.

### Triggers ###
A [trigger](https://github.com/pqqqqq/DirectScript/wiki/Triggers) is a list of causes, specific to a script, on which it should be executed. For example, a script's trigger may have the causes for when a player dies, or is respawned, and therefore the script will be executed when these occur.

### Variables ###
A variable is a memory area that holds a value, and can be called on. Basically, it's something that is named, and has any value. For example, there may be a variable named "fred" with the value 1. We will revisit this in detail later.

### Event Variables ###
An event variable is a variable that is specific to the trigger, and can be utilized. Event variables are called on by adding angle brackets: <"fred">

### Statements ###
A [statement](https://github.com/pqqqqq/DirectScript/wiki/Statements) is a hardcoded (worked into DirectScript) "script" (or function) that can be called on. This is similar to a variable, except when called on, the statement performs some task, and can be given some input on what to perform the task on (parameters). For example, the statement abs() takes some number, and returns the absolute value of that number:
`abs(-5)`
Would yield 5.

# Data #
Data has many types, and many different uses. The following are the types of data in DirectScript:

### Strings ###
Strings are collections of characters, or words (however, they may contain numbers, characters, or anything). All strings must be enclosed by quotations, "". An example of a string is: "Hello world."

### Numbers ###
Numbers are numbers; they are not separated further. A number is written how it is: 5, 5.032, -0.43

### Boolean ###
Booleans have only two values - true or false.

### Objects ###
Objects are items from Minecraft or Sponge that may be utilized.

### Arrays ###
Arrays are a collection of any of the above, itself, or maps. They can have any data type. Arrays are created by encapsulating the desired items in curly brackets. Example: {5, "hello", true, 6.8, {2}}

### Maps ###
Maps are a collection of mapped entries. Basically, every key its value pair. You can retrieve the value of a value by its corresponding key. In the example, {"hello" : 5, "world", false}, "hello" is paired with 5, and "world" is paired with false.

### Combining data ###
Data can be combined using [arithmetic operators](https://github.com/pqqqqq/DirectScript/wiki/Operators#arithmetic).

# Getting started #
After placing the DirectScript.jar file into the mods/ directory, start up your server. You'll notice a scripts/ folder will be created at the root of your server. Any [script file](https://github.com/pqqqqq/DirectScript/wiki/Creating-Your-First-Script#script-files) (which may be embedded inside another directory) contained here, that has the extension .ds, will be executed.

## Creating a script ##
After creating a file with the .ds extension, open the file for editing. To begin, we must first open a [script](https://github.com/pqqqqq/DirectScript/wiki/Creating-Your-First-Script#scripts) block.

```
script ("My first script") {
}
```
The title of your script is entirely up to you. Anything after the script line, and before the final ending right curly brace is part of this script.

### Creating a trigger ###
Without a trigger, this script can only be called manually (by the call cause). To create a trigger, we will add a new line to our script with our desired cause(s).

```
script ("My first script") {
    trigger("join")
}
```

If you wish to add more than one cause, create an array:
```
script ("My first script") {
    trigger({"join", "quit"})
}
```

For cleanliness, it is recommended to indent your script for each line in a new brace. It increases readability and your ability to figure out what is going wrong, or right.

### Performing a function ###
Next, we have to do something! To find out who this mysterious player is that's joining, we must use an [event variable](https://github.com/pqqqqq/DirectScript/wiki/Creating-Your-First-Script#event-variables). The main player has the event variable <"Player">. We can use the @send statement, and give the player a friendly message.

```
script ("My first script") {
    trigger("join")

    @send(<"Player">, "Hello player!")
}
```

This script will send the player a nice greeting, however the script knows which player to send this to, since it's the only player around this trigger, and so you may omit the event variable in this case.

```
script ("My first script") {
    trigger("join")

    @send("Hello player!")
}
```

Congratulations, you have created your first script!