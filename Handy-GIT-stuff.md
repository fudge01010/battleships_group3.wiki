## List of git commands used while fixing things. ##

#### Rename a branch: ####
* Rename local branch (on current branch)  
```git branch -m new-name```
* Alternatively, rename branch while on a different branch:  
```git branch -m old-name new-name```
* Delete the old-name remote branch and push the new-name local branch:  
```git push origin :old-name new-name```
* Reset the upstream branch for the new-name local branch  
```git push origin -u new-name```
* Unset your saved upstream, if set (optional)  
```git branch --unset-upstream```
* Set new branch as upstream (still optional)  
```git push --set-upstream origin new-name```
  

#### Un-add a file to the 'staging' area: ####

```git reset HEAD <file>```
