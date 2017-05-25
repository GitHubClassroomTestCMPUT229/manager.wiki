## Run

* Navigate to the directory that contains the manager.
* Activate the virutal environment with the command "source venv/bin/activate"
* Run the manager with the command "classroom_manager.py [flags]"

## Flags

* -o \<organziation>: set [o]rganization name
* -r \<repo>: set [r]epo name
* -t: set [t]eams locally
* -a \<team> \<member1> ... \<memberN>: add members 1 to N to team
* -d \<team> \<member1> ... \<memberN>: delete members 1 to N from team
* -s: [s]et repos for each team
* -n: [n]otify organization members that repos have been assigned. *TODO*
* -g: [g]et repos from each team
* -x: clear local repos from specified repo
* -X: clear teams & repos on GitHub  