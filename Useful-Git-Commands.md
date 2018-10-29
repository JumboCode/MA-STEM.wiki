(Full disclosure I'm stealing this from Dan Katz)

git add <path to file> // adds file to staging area

git add . // adds all files in current directory to staging area

git add -u // adds all already tracked files to staging area

git commit -m <commit message> // commits staged changes with given commit message

git push // pushes committed changes to remote repository

git pull // gets changes from remote repository

git status // shows changed files and whether or not they have been staged

git branch // shows all branches (there will be a * next to the current branch)

git checkout <branch name> // switches to pre-existing branch with name <branch_name>

git checkout -b <branch_name> // creates a new branch with name <branch_name> and switches to it

git diff HEAD // show changes you've made since the last commit to your feature branch
