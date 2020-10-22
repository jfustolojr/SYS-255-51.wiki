## Steps Taken to Make Group Policy
### Create New Policy
In Group Policy and Management, I created and linked a new group policy under the SYS-255 directory.
### Map Drive
Under "Edit" for the new policy, I selected "Map Drive." I created a new shared drive and edited its properties. 
### General Tab
I chose Create as an action, provided \\fs01-joseph\Sales as the location of the share, allowed reconnect, specified S as a drive letter, and selected "Show this drive."
### Common Tab
The only two options I selected were "Run in logged on user’s security context" and "Item-level Targeting." For the target, I specified that the user must be a part of the Sales-Users group.
### Workstation
I tried both gpupdate /force and restarting, the drive did not show up.
### Troubleshooting
After collaborating with a classmate and researching online, doing all three of the following worked:

* Allowing File Sharing Support through Windows Features on the workstation
* Deleting and re-creating the group policy
* Creating a new entry in the registry. Specifically, adding "EnableLinkedConnections = 1"

The network drive appeared after this last step.