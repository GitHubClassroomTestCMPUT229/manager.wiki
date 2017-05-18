# Call
classroom_manager.py -o <org_name> -r <repo_name> -t -s  
classroom_manager.py -t -s  
classroom_manager.py -s  

# Requirements  
## If teams are already created
* A repo on GitHub that the organization has permission to distribute to the teams
* No local requirements

## If teams are being formed at this step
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
* Each team within the organization is assigned a repo containing the starter code held within either the default repo or the repo identified by -r <repo_name>  
* The team repos are named <team_name>_<base_repo_name>, eg: team0_lab0  

### Notes:
* Teams may be of variable length.  
* Teams may contain members of other teams.  
* Team members are listed in no particular order within the team file.  
* Students not members of teams default to individual teams.  

