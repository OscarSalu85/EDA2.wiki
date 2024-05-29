# Readme: The curse of Saint Papadiamantis

***

<div align="justify">

## Participants: Name - UPF Nº - Github
Oscar Salueña Pujolràs - U232300 - OscarSalu85/patata85

Alex Roig Balsells - U233528 - Roigbal2

Guillermo Sánchez Bordejé - U231911 - Guille22Hola

***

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

***

## Introduction:
When creating our game, The Curse of Saint Papadiamantis, we quickly decided on the concept of a boat having been taken over by various beings from the novels created by H.P lovecraft, specifically the Cthulhu mythos. In this game you would board the ship and instantly notice something was off and, after a series of combats against different creatures, you would eventually have to face off against one of Lovecraft’s most known creations: Cthulhu. 
This project had some problems that we had to deal with along the way like many others. The main issues arose when dealing with memory due to working with pointers on many occasions, especially when trying to manage the json files where we stored our information. The problem was eventually solved by making sure all the memory was allocated correctly and no overflows would appear when playing. As we expanded the json files, we also had to dramatically increase the size of the buffer so that all the information within could be obtained correctly. Another big issue we encountered had to do with asking the user for an input through the console using the scanf function. We didn’t realize until much later that this function would leave input buffers behind which needed to be dealt with before asking for a new input, this made asking for user input at the beginning really messy and overly complicated. Once we found the way to fix it we didn’t have many more issues with that.
Throughout this project we have met the following objectives:
* **Mandatory:**
    * Creation of the main character with the basic attributes mentioned above (Name, abilities, HP, ATT, DEF, and any other attribute defined by the programmers) and the rest of the structs.
    * Each scenario must present a text telling a piece of the story and a decision. Depending on the player's decision, a narrative text and between zero and two battles with enemies should be presented.
    * Creation of a graph (by adjacency matrix or adjacency list) of 4 scenarios.
    * A basic battle system that allows the player to choose one of 4 moves with a simple effect (damage_p2 = attack_p1 - defense_p2) in turns, taking into account multipliers and effects of the abilities.
    * The game must feature several types of enemies (minimum 3 different ones). The enemy selection system for battle is left to the programmers (it can be fixed, random, or designed with an algorithm). Attacks for these enemies should also be pre-configured.
    * There must be a move called "Time Strike," or an equivalent representative name according to the narrative, which allows access to the history of moves executed by the player (which is a stack) and randomly selects the k-th move executed counting from the last one, then executes it again with double power. This move can only be used once during the battle).

* **Desirable:**
    * Implementation of a data reading (loading) system from an external file for the initial configuration of the Character, the Scenarios, the skills, and the Enemies. The base file should be a plain text or a JSON formatted file. 



* **Optional**
    * Implementation of improvements in the presentation (UX/UI) of the game’s interface to enhance the user experience.
    * Implementation of a system for saving and loading the game state based on files. (Current scenario, player state, state of the skills dictionary).


***

## Project Objectives:
### Mandatory objectives met:
#### 1. Creation of the main character and the rest of the structs:
* **Overview:** When it came to creating the main character, we created 3 separate functions that would manage the configuration of all the attributes the main character should have. These attributes being: Name, skills and stats (HP, ATK, DEF).

    1. **Name selection function:** 
Although it was the most simple function to create out of the 3, it still came with its own set of difficulties. The function “configure_name” mainly uses the variables stored inside the “data” data structure, a count variable to keep track of the times a non valid character is found in the user input and a choice variable used to keep track of certain user input. The “data” data structure in this situation has been used to modify itself with the new name created in this function. The algorithm chosen for verifying that the name is valid has been a for loop iterating through the name and checking each character to see if they were all part of the alphabet or a space. Aside from that, this function only had while loops to keep asking for user input until the user provided a valid response. This means that this function would most times have a performance of O(n), with n being the length of the name.
     1. **Stat selection function:**
This function allows the user to distribute a certain number of stat points throughout the 3 main stats (atk, def and hp). This function used as variables the stats of the character inside the data structure, an integer variable named current_points to keep track of the stat points that were still available and a few int input variables for user input. This function uses a combination of if statements as checks so the stat points are correctly placed and a few while loops until the player introduces valid inputs at each input location. Since the function does not have any sort of complicated algorithm, its performance will only be affected by the amount of times the player needs to enter a valid input in each segment. 
     1. **Skill selection function:**
This function allows the user to select 4 different skills from a list printed on the screen. The skill selection is made through a for loop with an iteration for each skill slot, so 4 iterations. Inside this for loop the player will have to provide a series of inputs to equip it into his skill set. There is also a for loop iterating yet again through the list of skills after selecting each skill to make sure that the player is not selecting repeated skills. The variables used for this are the character’s skills data structure in order to store the selected skills and a few variables used for input controllers. This function would have a performance of around O(n^2).

    1. **Structures:** For this project, most of the structs that had anything to do with the game’s main information were interconnected through a main struct called “data”. This data struct holds the character, current_scenario and the sceneNode structs. The character struct contains everything related to the main character: Name, stats and skills. The current_scenario struct, as its name indicates, holds all necessary information on the current scenario the player is in at the moment: The scenario name, description, its image text, the following decisions, the enemies, the adjacent scenarios and more.
Finally, the sceneNodes struct was simply a Scenario array containing all the information on all the scenarios. This is where the current_scenario would obtain its information from. Aside from the main data struct a few more were used like the queue data structure used to keep track of the in combat turns or a stack structure used for the time-strike ability. 

**Structures.h:**
```C
    //Skills
    typedef struct Skills{
        char *name;
        char *description;
        int duration;
        int damage;
        int modifiers[MOD_NUMBER];
    }Skills;

    //Character
    typedef struct Character{
        char *name;
        int hp;
        int current_hp;
        int atk;
        int def;
        Skills *skill[MAX_SKILLS];
    }Character;

    //Enemy
    typedef struct Enemy{
        char *name;
        int hp;
        int atk;
        int def;
        int num_skills;
        Skills skill[ENEMY_SKILL_AMM];
    }Enemy;

    //Option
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

    //DATA
    typedef struct Data{
        Character *character;
        Scenario *current_scenario;
        Scenario *sceneNodes;
    }Data;

    typedef struct Time_Strike{
        Skills *array;
        int used;
        int num_skills;
    }Time_Strike;


```
**Queue.h:**
```C
    typedef struct Turn{
        char *name;
        int mod[3];
        int type;
        Enemy *enemy;
        struct Turn *next;
    }Turn;

    typedef struct Queue{
        Turn *first;
        Turn *last;
    }Queue;
```


* **Time:** 10-15h due to these functions and structures needing to be constantly updated and implemented in almost every part of the code.
* **Location:**
    * Character creation and configuration: game.h file (lines 17-376)
    * Data structs: structures.h file,  queue.h file (lines 8-20)

#### 2. Scenarios:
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

* In each scenario we have:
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
#### 3. Creation of a graph of scenarios:
* **Overview:** When creating the graph for the scenarios, we decided to implement a rather different approach. Inside of the main data struct the current_scenario structure is contained. This scenario would count as the root of a tree-like structure. Inside each scenario structure there’s 2 string variables containing the name of the adjacent scenarios. When the player wants to move to the next scenario, the name of the adjacent scenarios are printed on screen. After selecting one of them, the program will obtain the information of that scenario through the scenario_list structure also found in the main data struct and move the root to this new scenario. This allows the program to not need to create a fully connected graph from the get go. It will rather create the graph step by step until the final scenario. Each node has 2 possible adjacent scenarios to go through indicated in the ScenarioData.json file. Additionally, all the information from the scenarios is pulled from the mentioned json file.
* **Time**: 
    * 2-3 hours to complete the graph traversal system.
    * 5-6 hours to create and complete the ScenarioData.json file
    * 2 hours to create the function that extracts the information from the json file
* **Location:**
Scenario traversal is located inside the Decision function in game.h (lines 538-651)
Functions to extract scenario data from json files: dataR.h (lines 293-399)

#### 4. Battle System:
* **Overview:**
To implement the battle system into our game, we had to take into account multiple things such as the player’s stats, the stats of the enemies, the data of the skills used and the turn order. Each combat consists of 1 versus 3 battles where the player must face off against multiple opponents at the same time. In order to balance this, the creation of the turn order goes as follows: Each turn there’s a 50% chance of it being a player turn and 50% chance of it being the turn of a singular enemy decided later through another random function. This makes it so the player is not quickly overwhelmed by the many enemies on screen. The player and each enemy also counted with a variety of skills. While each enemy only has access to 2 skills, the player can choose 4 skills from a list of 15 different abilities, each one with their own modifiers affecting attack, defense and hit point and a damage stat. One of the limitations of these skills, though, is that the modifiers only affect the player, limiting the versatility of some options in combat. For calculating the damage of each attack, we use the following formula: damage = (attack_p1 * skill_dmg) - defense_p2.
Aside from that, we implemented the necessary function to be able to select an enemy target before selecting a skill so that the player is able to have more control over the battles. We also implemented an input option for the player to see more detailed information on their skills for better user experience. As an added reward after each combat, the player is also rewarded with 20 new stat points to invest after victory. In terms of efficiency, our combat system has a time complexity of roughly O(n).
* **Time:** 8-9 hours for all the combat functionalities and bug fixes
* **Location:** combat.h (lines 12-353)

#### 5. Enemies:
* **Overview:** 
To implement this feature our approach was to create a json file with all the enemies. 
The format of the json is:
```javascript
    “Enemies”:
    {
	“name”:""
        {
		"hp":,
		"atk":,
		"def":,
		"num_skills":,
		"skills":[
                            {
	                        "name":""
                            },
			    ...
                    ]
        },
	...
    }

```


* In each enemy we have:
    * The health of the enemy (int).
    * The attack of the enemy (int).
    * The defense of the enemy (int).
    * The number of skills of the enemy (int).
    * The array of skills of the enemy where each has its name (string).


    To use them we extract them from the json, put them in structures and set them inside the options of the scenarios. The skills are extracted from another json just for the skills of the enemies similar to the one used for the skills of the player.

    This is the structure for the enemies:

```C
    typedef struct Enemy{
        char *name;
        int hp;
        int atk;
        int def;
        int num_skills;
        Skills skill[ENEMY_SKILL_AMM];
    }Enemy;

```
In terms of time it takes O(N) time to extract all the information of the json and O(N)  in terms of space to store them, considering N the number of enemies.

Our implementation has some pros and cons.
* Pros: 
    * Easy to add enemies and to work with them.
* Cons:
    * Takes time and a lot of lines of code to implement the extraction of the json.

* **Time:** 6-10h, due to a continuous update of the system during the whole project.
* **Location:**
    * enemyData.json → Json with all enemies.
    * enemySkill.json → Json with all enemy skills.
    * dataR.h (from line 208) → Data read of enemies.
    * game.h (from line 463) → Memory allocation for enemies.
    * structures.h (from line 43) → Declaration of structures.




#### 6. Time Strike:
* **Overview:** To implement the Time Strike Ability we created a new structure called Time_Strike with 3 components:
    * An array of Skills.
    * An int value called “used”, to keep track if we have used it during the battle.
    * An int value called “num_skills” , to keep track of how many skills are inside the array.

    Then each time we use a Skill it is added to the array of skills and we increment num_skills by 1. If the array is not empty and it has not been used in this battle we can select this ability, then with rand()%num_skills we can get a random index inside the array. Finally we duplicate the skills, double all of its values and return it to continue the battle. We duplicate it to not change the original values of the skill. After using it, “used” becomes 1, and because of that we can’t use it again.
* **Time:** 1-3h
* **Location:**
    * structures.h (from line 72) → Declaration of structure.
    * combat.h (from line 322) → Time strike allocation.
    * combat.h (from line 48) → Implementation of Time strike.

#### 7. Game turns:
* **Overview:** To implement this feature we first need to define two structures: 
    * Turn → name, modifiers, type, enemies and next turn.
    * Queue → first and last turns.

    Also we define a function that adds a turn into the queue called AddElement and the function to create the queue called createQueue. This function allocates N turns where N is defined as the macro NUM_TURNS, randomly selects if the turn is a player or enemy turn (indicated by type integer), sets the name and if it is an enemy turn it randomly selects which enemy is attacking that turn. Finally it uses AddElement to add it to the queue.
* **Time:** 4-6h
* **Location:**
    * queue.h → All of the creation of the Queue.



### Desirable objectives met:
#### 1. Data reading(Loading) system:
* **Overview:** We have created 5 different json files to keep track of all the information the game will need. These files contain the data of the scenarios, enemies, skills and even the saved player data. There are 1 or 2 functions designed to extract data specifically from each file, allowing us to extract just the information we want at each moment. Most of these files were originally compacted into a single file. However, as we added more information to these json files, it was made increasingly difficult to manage the data from a single file, so we decided to split it into smaller files. Each function iterates through the specific file and grabs only the information required at the moment. Because these functions use a for loop to iterate through the arrays of data, so the time complexity of them is O(n), being n the number of elements in these arrays. 
* **Time:** Around 15 hours since there have been many changes and additions to the json files and the functions to extract information.
* **Location:** dataR.h (all lines), all json files

### Optional objectives met:
#### 1. UX/UI improvements:
* **Overview:** We have added some features to improve the presentation of the game in order to enhance the user’s experience. The most noticeable improvement is the graphic representation of the scenarios on screen. We have drawn each scenario in pixel art, converted them into txt files containing the rgb data of each pixel in the art. This data is later converted into its respective color and printed using the printImage() and printColor() functions. We have designed 9 of these unique images for the player to feel more immersed in each scenario. 

![Alt text](https://i.imgur.com/h6bYXBn.png "Image")

Another functionality we added was for the printed text to be printed character by character and not suddenly like the usual print function would do. This was done by using the printText and printFormattedText (in the case of prints with variables) functions. This helps the player keep track of what is currently happening without getting lost in walls of text that suddenly appear. Finally, we added a function to clear the terminal screen after each separate section of the game or between menus. We created this functionality to keep the terminal clean and only showing what the player should see at the moment and not have to constantly look up information on the messy terminal.
* **Time:** 5-6 hours implementing the functions, 6-7 hours to design and draw each image.
* **Location:** printPlus.h(all lines), all .txt files are images

#### 2. Saving/Loading game:
* **Overview:** In order to save and load the data of the player we implemented the load_data() and save_data() functions that make use of the cJSON library. These 2 functions access the json file named SaveData.json and use it to accomplish their respective tasks. The SaveData.json file has the following structure:
```javascript
    {
	"Character":	{
		"name":	"",
		"stats":	{
			"HP":	0,
			"ATK":	0,
			"DEF":	0
		},
		"skills":	[{
				"skill_name":	""
			}, {
				"skill_name":	""
			}, {
				"skill_name":	""
			}, {
				"skill_name":	""
			}]
	},
	"Current_Scenario":	{
		"name":	""
	}
    }

```
The save_data() function stores the name of the character, its stats, the name of the chosen skills and the name of the scenario the player is located in when the game is saved. The load_data() function, on the other hand, retrieves these values and stores them on the “data” data structure. From there, the game obtains the additional information on the skills and scenarios using the skill and scenario lists from the load_skill() and get_scenario_node() functions. The save_data() and load_data() functions have a time complexity of save_data is O(n+m) being n the size of the json file and m the size of the skill array and the load_data function has a time complexity of also O(n+m). 

* **Time:** 4-5 hours
* **Location:** dataR.h (lines 13-130) , SaveData.json 

***

## Solution:
### System Architecture:
![Alt text](https://i.imgur.com/uQpYR9u.png "System Architecture")

When you start the game you are presented with 2 main options (Plus the configure option to change character data), these are to start a new game and to continue. Of course you can’t continue if there is no data in the SaveData.json. 

If you choose continue it will read the data from the SaveData.json, put it in their corresponding structures and also extract all the additional data from the other json files like the information of the skills, scenarios and enemies. After everything is where it has to be it will proceed to the main loop.

If you choose to start a new game the game will present a menu to you where you can input your name, stats and skills. After finishing to configure your character it will go to the continue block  and proceed to the main loop.

In the main loop it follows this order of events:
* It prints the current scenario.
* It shows the decision for the player and lets the player choose with a menu.
* After choosing the option it plays the combat. If you lose you repeat the scenario and if you win you go to the next one.
* After defeating the final combat it proceeds to the last block, the End.

In the end block it congratulates the player for the victory and makes the player select if they want to exit the game or create a new game with a menu.


### Error Handling:
Our approach was to reduce the probability of error by making sure the data imputed by the player or the content in files  is correct and making the system work based on the fact that the data is correct.

An example would be inputting the index of an array, if we check that the input is a valid index for that array then we won’t have to worry about using that index. 

Another example, this one less general and more related to our game would be reading from the files, if we are sure that the files have the correct format and content we don’t have to worry about some content not being there or having an incorrect format, with this we make our code simpler and easier to modify.


### Data model design:
![Alt text](https://i.imgur.com/AvJcG3V.png "Data model")

We can divide the data in two big sections, the data (in RAM) and the Files.
Inside the data we have the character, the current scenario and the sceneNode (list of scenarios).

The character is extracted from the save data Json and once modified is saved in the save data Json. The skills are extracted from the skill data Json.

The current scenario is extracted from the Save Data Json and once we change the scenario it is updated in the Save Data Json.

The scenes in sceneNodes are extracted from the Scenario Data Json, the enemies inside the scenarios are extracted from the Enemy data Json, the skills from the enemies are extracted from the Enemy Skill data Json and finally the images of the scenarios are extracted from the images text files.

### Dataset description and processing:
As stated in the previous section we divide our dataset in two types of files, json files and text files.

The text files are reserved for the images, the purpose of these files is to be read, processed and printed as images inside the terminal. Instead of using raw RGB text files (all red, green and blue colors for the pixels separated by commas) we designed a format more human readable which also incorporates more info like the dimensions of the image and divides the pixels into groups of pixels of the same color to optimize the reading of the file.

An example of the format for the group of pixels is this:

* N 5 173;176;214 NSL

The N represents that this should print a null character, the 5 the number of pixels, the numbers separated by semicolons is the color of background and NSL means that the line is still not finished and because of that it should not jump to the next line.
To read them we just go line by line and print each individual pixel, when the last parameter is SL we jump to the next line.

The rest of the data is found in Json files due to how it is structured. In these files we save the data, the skills, scenarios and enemies.

***

## Ethical considerations:

We ensure that every line of our code has been created by ourselves and we haven’t copied or searched on any web page or used any AI tool such as ChatGPT, Perplexity… in order to create and develop our code. Since our first moment we have created our code without the necessity of copying anything, but what we have done is search in some web pages some information on how some aspects of the code (Json, structures…) works. This research was done solely to enhance our understanding and improve the quality of our code, ensuring it is both efficient and clear. Our goal has always been to make our code as clear and understandable as possible. We believe that clarity is essential for effective teamwork and collaboration.We are committed to ethical development practices. This includes acknowledging our sources of information when we research coding techniques. We promote a culture of transparency and collaboration within our team. Every member is encouraged to the principles of originality and ethical coding practices. We strive for continuous improvement in our coding practices. This involves ongoing learning and staying updated with the latest developments in coding standards and always maintaining the originality and integrity of our work.

***

## References:
https://www.geeksforgeeks.org/cjson-json-file-write-read-modify-in-c/

https://en.wikipedia.org/wiki/ANSI_escape_code#SGR_(Select_Graphic_Rendition)_parameters

https://stackoverflow.com/questions/3219393/stdlib-and-colored-output-in-c

https://www.geeksforgeeks.org/clearing-the-input-buffer-in-cc/

</div>
