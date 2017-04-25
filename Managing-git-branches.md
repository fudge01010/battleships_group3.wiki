## How to use git branches when bugfixing and adding features ##

  
You should always aim to create a new branch when fixing a bug or adding a new feature. It means that if there are merge issues later, the conflicting code can be isolated to a single feature, rather than bringing down all of the codebase.  Branching and re-merging isn't difficult, as long as care is taken. While the wall of text below looks enormous, it's not all that complicated - I've just tried to explain *what* each command does so you can understand a little better.  
Follow the steps below! =] 

1. Identify your feature/bug. Check the trello board to identify what  bug/feature you are fixing. Be sure to add yourself to it, and move it to _in progress_ so we don't have two people working on the same code.

2. Open git bash in the battleships code folder. Make sure you are on the master branch (`git checkout master`), and make sure that branch is up to date (`git pull`).

3. Now we're up to date, let's create a new branch. If you're working on a bug, use the format `bug_<bug name>`. Similarly, `feature_<feature name>`.  
Some examples might be `bug_highscore-fix`, and `feature_change-bg-music`. For this example, let's fix the high score.  
Do this with: ```git checkout -b bug_highscore-fix master```.

4. Git will create a branch based on the current state of master, with a new name, and automatically check it out (put you inside it).

5. Fix your issue/bug and add your features. If it's a large feature/bug, don't forget to commit regularly so you can roll back if your changes aren't working out.  
`git add <changed-file>` (use `git status` to see what files have changed and what you've worked on if you are not sure).  
`git commit -m "here's a commit message explaining what I did to work on this bug/feature."`.  
`git push origin your-branch-name`. (for our example, this command would be `git push origin bug_highscore-fix`).

6. Make sure you are building your code and running it from inside your branch. If you're happy with your work and are ready to *merge* it back into the master branch:

7. Check the changed files between master and your current branch with `git diff master <your-branch>`. If it's correct, you'll see a red line with `--` at the start, showing what was *deleted*, and a green line with `++` showing what you _added_. Git doesn't change lines, it deletes the old one and replaces it with your new one.

8. If this is all correct, let's merge your changes. Checkout the master branch again with ```git checkout master```.  
Follow it up with a ```git fetch``` to make sure if anyone else has made changes, they are there too.  
Now merge your other branch with master: ```git merge <your-branch-name>```.    
If it was successful, git will *fast-forward* master with the commits you made in your other branch. (essentially, all the commits you made in your other branch, it will apply those same commits one by one over master.)

9. Finally, push your new, updated master! ```git push```