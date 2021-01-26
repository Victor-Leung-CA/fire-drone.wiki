## Helpful commands:
### Create a new branch
* > git checkout -b <branch name>
* Switch branches
* > git checkout <branch name>
* Add all changes to git tracking
* > git add .
* Commit changes
* > git commit -m "<message>"
* Push changes
* > git push

## Procedures
### Create a new branch
* git checkout -b <branch name>
* Edit code while working in the branch
* git commit -m "<message>"
* git push set-upstream origin <branch name>

### Merge a branch from <your branch> into develop
* git checkout <your branch>
* Edit code while working in your branch
* git commit -m "<message>"
* git checkout develop
* git pull
* git checkout <your branch>
* git merge develop
* git push
