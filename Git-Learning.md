1. Create github issue for devops.
In repo click the issue tab. Click the Create Issue button. Add issue name and description. Commit the issue. 

2. Create private repo. Establish connection with private repo.
Navigate to github.com/new.
Add repo details and select 'Private'.
Add README.md
Once repo is create click the green code button and select SSH to copy address.
In bash terminal, create a new directory for the repo. In that directory, type git clone <pastesshcodehere>
To test the ssh connection in terminal type ssh -T git@github.com

3. Forking and pull request
In repo select the fork button in upper right. Get ssh link. In terminal create a directory for the forked repo. In directory, type git clone <pasteaddresshere> to retrieve fork.
Forking will create a separate repo from the original. 
