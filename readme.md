1️⃣ git init
git init
✔️ Creates a hidden .git folder
✔️ Starts version control in the current project directory


2️⃣ git branch
➤ List all branches
git branch


✔️ Shows all local branches
✔️ Current branch is marked with *

➤ Create a new branch
git branch development


✔️ Creates a branch named development
✔️ Does not switch to it

3️⃣ git checkout
➤ Switch to another branch
git checkout development


✔️ Switches to development branch
✔️ Output:

Switched to branch 'development'
➤ Create and switch branch in one command
git checkout -b development

4️⃣ git add

Purpose: Stage files before commit

➤ Add all files
git add .


✔️ Stages all modified and new files
 5️⃣ git commit

Purpose: Save changes to repository history

git commit -m "your message"


✔️ Records changes with a meaningful message
✔️ Example:

git commit -m "Added login feature"

6️⃣ git push
➤ Push code to remote repository
git push origin main


✔️ Pushes all committed code to the main branch on GitHub
✔️ Requires:

Remote repository added

You are on main branchgit

