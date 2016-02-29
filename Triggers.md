# Triggers #

# Attack #
This trigger fires when an entity or a player attacks another entity or player.

    script("Your Attack Script Name Here") {  
        trigger("attack")  
    }

# Block Break #
This trigger fires when a player breaks a block. This includes when a player indirectly breaks a block such as tnt ignited by a player.

    script("Your Block Break Script Here") {  
	    trigger("blockbreak")  
    }

# Block Interact #
This trigger fires when a player interacts with a block. This can occur by either left clicking or right clicking on a block.

    script("Your Block Interact Script Name Here") {
	    trigger("interactBlock")
    }

# Entity Interact #
This trigger fires when a player interacts with an entity. This can occur by either left clicking or right clicking on an entity.

    script("Your Entity Interact Script Name Here") {  
	    trigger("interactEntity")  
    }

# Timer #
This trigger fires at a variable interval. This interval is in miliseconds so keep this in mind when deciding how often you want the trigger to fire.

    script("Your Timer Script Name Here") {  
	    trigger("timer")  
	    timer(1000)
    }