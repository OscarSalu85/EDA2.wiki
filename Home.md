# Readme: The curse of Saint Papadiamantis

<div align="justify">

## Table of contents:
1. Introduction
2. Project Objectives
    1. Mandatory Objectives
    1. Desirable Objectives
    1. Optional Objectives
3. Solution
    1. System Architecture
    1. Error Handling
    1. Data model design.
    1. Dataset description and processing
4. Ethical Considerations
5. References


## Participants: Name - UPF Nº - Github
Oscar Salueña Pujolràs - U232300 - OscarSalu85/patata85

Alex Roig Balsells - U233528 - Roigbal2

Guillermo Sánchez Bordejé - U231911 - Guille22Hola

## Introduction:
This section should describe the context, problem definition, existing solutions you looked at for inspiration, your proposal and objectives met, and the structure of the report.
## Project Objectives:
### Mandatory objectives met:
1. Creation of the main character with the basic attributes mentioned above (Name, abilities, HP, ATT, DEF, and any other attribute defined by the programmers) and the rest of the structs.
    * **Overview:** When it came to creating the main character, we created 3 separate functions that would manage the configuration of all the attributes the main character should have. These attributes being: Name, skills and stats (HP, ATK, DEF).

    1. **Name selection function:** 
Although it was the most simple function to create out of the 3, it still came with its own set of difficulties. The function “configure_name” mainly uses the variables stored inside the “data” data structure, a count variable to keep track of the times a non valid character is found in the user input and a choice variable used to keep track of certain user input. The “data” data structure in this situation has been used to modify itself with the new name created in this function. The algorithm chosen for verifying that the name is valid has been a for loop iterating through the name and checking each character to see if they were all part of the alphabet or a space. Aside from that, this function only had while loops to keep asking for user input until the user provided a valid response. This means that this function would most times have a performance of O(n), with n being the length of the name.
    2. **Stat selection function:**
This function allows the user to distribute a certain number of stat points throughout the 3 main stats (atk, def and hp). This function used as variables the stats of the character inside the data structure, an integer variable named current_points to keep track of the stat points that were still available and a few int input variables for user input. This function uses a combination of if statements as checks so the stat points are correctly placed and a few while loops until the player introduces valid inputs at each input location. Since the function does not have any sort of complicated algorithm, its performance will only be affected by the amount of times the player needs to enter a valid input in each segment. 
    3. **Skill selection function:**
This function allows the user to select 4 different skills from a list printed on the screen. The skill selection is made through a for loop with an iteration for each skill slot, so 4 iterations. Inside this for loop the player will have to provide a series of inputs to equip it into his skill set. There is also a for loop iterating yet again through the list of skills after selecting each skill to make sure that the player is not selecting repeated skills. The variables used for this are the character’s skills data structure in order to store the selected skills and a few variables used for input controllers. This function would have a performance of around O(n^2).

    3. **Structures:** For this project, most of the structs that had anything to do with the game’s main information were interconnected through a main struct called “data”. This data struct holds the character, current_scenario and the sceneNode structs. The character struct contains everything related to the main character: Name, stats and skills. The current_scenario struct, as its name indicates, holds all necessary information on the current scenario the player is in at the moment: The scenario name, description, its image text, the following decisions, the enemies, the adjacent scenarios and more.
Finally, the sceneNodes struct was simply a Scenario array containing all the information on all the scenarios. This is where the current_scenario would obtain its information from. Aside from the main data struct a few more were used like the queue data structure used to keep track of the in combat turns or a stack structure used for the time-strike ability. 
    * **Time:** 10-15h due to these functions and structures needing to be constantly updated and implemented in almost every part of the code.
    * **Location:**
        * Character creation and configuration: game.h file (lines 17-376)
        * Data structs: structures.h file 
</div>
