Branching 

	1. Go to local repo folder.
	2. Git branch <branch name>
	3. Git status (noticed even if there's a new branch, but you are still checked out to master)
	4. Git checkout <branch name>
	5. Git status (verify you have checked out to your new branch)

Commit
	1. Git status (Show file changes)
	2. Git add <file name>
	3. Git status
	4. Git commit –m "your message"
	5. Git log (History of commits)

Push
	1. Git push –u origin <branch name>
	2. Go to github's pull requests and compare with branch.
	3. Create a Pull Request and fill in the notes.

Merge Push Branch to Master
	1. Go to the Pull Request that was just opened.
	2. Click on Merge Pull Request.
	3. Delete branch.

Update Local
	1. Git checkout master
	2. Git pull
	
Check out specific tag
	1. git checkout tags/<tag_name>
	2. git checkout tags/<tag_name> -b <branch_name>
