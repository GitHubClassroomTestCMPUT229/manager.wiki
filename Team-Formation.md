# Call
classroom_manager.py -o <org_name> -r <repo_name> -t  
classroom_manager.py -t  

# Requirements  
### File structure:  
* class/
    * class.txt
    * teams.txt

### class.txt: 
This file contains a list of the github IDs of all the organization members.  

#### Example:  
  * \<ID1>  
  * \<ID2>  
  * ...
  * \<IDn>  

### teams.txt: 
This file contains a list of the members belonging to teams. Teams are started with the line "team:"  

#### Example:  
  * team:
  * \<IDk>
  * ...
  * \<IDk+x>
  * team:  
  * \<IDm>
  * ...  
  * \<IDm+y>

# Outcome
* The manager first parses the teams and class files to determine which students are on which teams.
* The team definitions are stored locally as "team-defs.json" in the class/ directory.
* Then it iterates over the teams, assigning them unique IDs within the organization and creates teams on GitHub.
* Finally, it creates "team-defs.csv" which stores a team,team-member pair on each line.  

### Notes:
* Teams may be of variable length.  
* Teams may contain members of other teams.  
* Team members are listed in no particular order within the team file.  
* Students not members of teams default to individual teams.  

