## Github in the terminal

### create new branch

This is easiest done on the github.com webpage [reposotory](https://github.com/jjojo/iprogProject). make sure you have `dev` checked before creating a new branch. Just type the name and hit enter. There is nothing to worry about if you create an extra branch or a faulty one, they are easy to remove.

### Checkout branch

in the terminal use the command `git status` to se which branch you are currently on. To change branch type `git checkout branchName`. You can allways make sure you are in the right branch by typing `git status` again.

### Download code from branch

Before you start working on a branch make sure you have the latest version. Or ensure it by typing `git pull`. This will download all the content in the branch you are in.

### Upload code to branch

Type `git status` to check which changes you have made to the working branch. Then type `git add .` to add changes. Then `git commit -m "my message to explan what coed does brefily"` and at last type `git push` to upload the code.
