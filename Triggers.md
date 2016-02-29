# Attack #
This trigger fires when an entity or a player attacks another entity or player.

    script("Your Attack Script Name Here") {  
        trigger("attack")  
    }

# Block Break #
This trigger fires when a block is broken by any means other than a player.

    script("Your Block Break Script Name Here") {  
	    trigger("blockbreak")  
    }

# Block Interact #
This trigger fires when a player interacts with a block. This can occur by either left clicking or right clicking on a block.

    script("Your Block Interact Script Name Here") {
	    trigger("interactBlock")
    }

# Block Place #
This trigger fires when a block is placed by any means other than a player. This does not include natural growth of flora.

    script("Your Block Place Script Name Here") {  
	    trigger("blockplace")  
    }

# Command #
This trigger fires when a player executes a command.  

    script("Your Command Script Name Here") {  
	    trigger("command")  
    }  

<details> 
  <summary>You can also specify a command or list of commands that will trigger.</summary>
    script("Your Command Script Name Here") {  
        trigger("command")  
        command("CommandName")  
    }   
</details>
You can also specify a command or list of commands that will trigger.  

    script("Your Command Script Name Here") {  
        trigger("command")  
        command("CommandName")  
    }  

Custom commands are easily created by specifying a command that does not current exist and then cancelling the event to disable the warning about the command not existing.  

    script("Your Command Script Name Here") {  
        trigger("command")  
        command("CustomCommandName")
        @cancel()  
    }  

# Entity Spawn #
This trigger fires when an entity spawns in the world.

    script("Your Entity Spawn Script Name Here") {  
	    trigger("entityspawn")  
    }

# Explosion #
This trigger fires when an explosion occurs.

    script("Your Explosion Script Name Here") {  
	    trigger("explosion")  
    }

# Interact Entity #
This trigger fires when a player interacts with an entity. This can occur by either left clicking or right clicking on an entity.

    script("Your Interact Entity Script Name Here") {  
	    trigger("interactEntity")  
    }

# Move #

This trigger fires when a player changes location.  

    script("Your Move Script Name Here") {  
	    trigger("move")  
    }

# Player Block Break #
This trigger fires when a block is broken by a player. This blocks broken indirectly but still caused by a player; such as a block of tnt detonating and breaking blocks.

    script("Your Player Block Break Script Name Here") {  
	    trigger("playerblockbreak")  
    }

# Player Block Place #
This trigger fires when a block is placed by a player.

    script("Your Player Block Place Script Name Here") {  
	    trigger("playerblockplace")  
    }

# Player Respawn #
This trigger fires when a player respawns.

    script("Your Player Respawn Script Name Here") {  
	    trigger("playerRespawn")  
    }

# Timer #
This trigger fires at a variable interval. This interval is in miliseconds so keep this in mind when deciding how often you want the trigger to fire.

    script("Your Timer Script Name Here") {  
	    trigger("timer")  
	    timer(1000)
    }