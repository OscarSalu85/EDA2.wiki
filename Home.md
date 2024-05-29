# Readme: The curse of Saint Papadiamantis

<div align="justify">

## Participants: Name - UPF Nº - Github
Oscar Salueña Pujolràs - U232300 - OscarSalu85/patata85

Alex Roig Balsells - U233528 - Roigbal2

Guillermo Sánchez Bordejé - U231911 - Guille22Hola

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

## Introduction:
This section should describe the context, problem definition, existing solutions you looked at for inspiration, your proposal and objectives met, and the structure of the report.
## Project Objectives:
### Mandatory objectives met:
#### 1. Creation of the main character with the basic attributes mentioned above (Name, abilities, HP, ATT, DEF, and any other attribute defined by the programmers) and the rest of the structs.
* **Overview:** When it came to creating the main character, we created 3 separate functions that would manage the configuration of all the attributes the main character should have. These attributes being: Name, skills and stats (HP, ATK, DEF).

    1. **Name selection function:** 
Although it was the most simple function to create out of the 3, it still came with its own set of difficulties. The function “configure_name” mainly uses the variables stored inside the “data” data structure, a count variable to keep track of the times a non valid character is found in the user input and a choice variable used to keep track of certain user input. The “data” data structure in this situation has been used to modify itself with the new name created in this function. The algorithm chosen for verifying that the name is valid has been a for loop iterating through the name and checking each character to see if they were all part of the alphabet or a space. Aside from that, this function only had while loops to keep asking for user input until the user provided a valid response. This means that this function would most times have a performance of O(n), with n being the length of the name.
     1. **Stat selection function:**
This function allows the user to distribute a certain number of stat points throughout the 3 main stats (atk, def and hp). This function used as variables the stats of the character inside the data structure, an integer variable named current_points to keep track of the stat points that were still available and a few int input variables for user input. This function uses a combination of if statements as checks so the stat points are correctly placed and a few while loops until the player introduces valid inputs at each input location. Since the function does not have any sort of complicated algorithm, its performance will only be affected by the amount of times the player needs to enter a valid input in each segment. 
     1. **Skill selection function:**
This function allows the user to select 4 different skills from a list printed on the screen. The skill selection is made through a for loop with an iteration for each skill slot, so 4 iterations. Inside this for loop the player will have to provide a series of inputs to equip it into his skill set. There is also a for loop iterating yet again through the list of skills after selecting each skill to make sure that the player is not selecting repeated skills. The variables used for this are the character’s skills data structure in order to store the selected skills and a few variables used for input controllers. This function would have a performance of around O(n^2).

    1. **Structures:** For this project, most of the structs that had anything to do with the game’s main information were interconnected through a main struct called “data”. This data struct holds the character, current_scenario and the sceneNode structs. The character struct contains everything related to the main character: Name, stats and skills. The current_scenario struct, as its name indicates, holds all necessary information on the current scenario the player is in at the moment: The scenario name, description, its image text, the following decisions, the enemies, the adjacent scenarios and more.
Finally, the sceneNodes struct was simply a Scenario array containing all the information on all the scenarios. This is where the current_scenario would obtain its information from. Aside from the main data struct a few more were used like the queue data structure used to keep track of the in combat turns or a stack structure used for the time-strike ability. 
* **Time:** 10-15h due to these functions and structures needing to be constantly updated and implemented in almost every part of the code.
* **Location:**
    * Character creation and configuration: game.h file (lines 17-376)
    * Data structs: structures.h file 

#### 2. Each scenario must present a text telling a piece of the story and a decision. Depending on the player's decision, a narrative text and between zero and two battles with enemies should be presented.
* **Overview:**  To implement this feature our approach was to create a json file with all the scenarios. Each one has a decision between two options where each one has its own combat with fixed enemies and a link to the next location (Also fixed).

```javascript
    “Scenarios”:
    [
        {
	    “name”:"",
	    “image”"":
            “description”:"",
            “question”:"",
            “options”:
                [
                    {                     
                    "optName": ""                     
                    "optText": "",
                    "Combat":[
                        {	
                        "enemyName":""
                        },
                        …
                        ]
 		    }
 		]
        },
        …
    ]
```

1. **In each scenario we have:**
* A name that identifies the scenario (string).
* The name of the image file of the scenario (string).
* The description of the scenario (string).
* The question for the decision (string).
* An array of options where each has:
    * An identifier (string).
    * A text shown after choosing the option (string).
    * An array of enemies for the combat where each has the name of the enemy (string).

To use them, we extract the scenarios from the json and put them into an array of Scenarios, we set the current scenario as the first one and to traverse them we just search for the next one in the array and set it to the current scenario. To search them we loop through the array and compare the names with the string of the next one. 

Each scenario is a compound of 3 structures (4 if we include the enemies for each option):
* Scenario
* Decision
* Option

    The structures are defined like this:
```C
     typedef struct Option{
          char r_text[MAX_CHAR_DESC];
          Enemy *enemies[MAX_ENEMIES];
     }Option;

     //Decision
     typedef struct Decisions{
          char question[MAX_CHAR_DESC];
          int n_options;
          Option *options[MAX_OPTIONS];
     }Decisions;

     //Scenario
     typedef struct Scenario{
          char *name;
          char *description;
          char *image;
          Decisions *decision;
          char *next_scenario_name_1;
          char *next_scenario_name_2;
     }Scenario;

```
In terms of time it takes O(N) time to extract all the information of the json and O(N)  in terms of space to store them, considering N the number of scenarios.
* Our implementation has some pros and cons.
    * Pros: 
        * Easy to add scenarios and to work with them.
    * Cons:
        * Takes time and a lot of lines of code to implement the extraction of the json.
        * The traversal of the array is not as efficient as using “real” graphs.

    * **Time:** 8-12h, due to a continuous update of the system during the whole project.
    * **Location:**
        * scenarioData.json → Json with all scenarios.
        * dataR.h (from line 293) → Data read of scenarios.
        * game.h (from line 423) → Memory allocation for scenarios.
        * structures.h (from line 43) → Declaration of structures.
3. Creation of a graph (by adjacency matrix or adjacency list) of 4 scenarios.


</div>
