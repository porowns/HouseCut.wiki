## Getting started and pushing commits

- Install Git
- Add your SSH key to your account

Google helps for these

1. Create a folder for your project
2. Clone the Github repository (folder)
     
~~~~
git clone (clone link goes here)
~~~~

3. Open up housecut folder in Android Studio, do some stuff, make some changes, save

4. Add your changes

~~~~
git add * (or choose files)
~~~~

5. Commit your changes

~~~~
git commit -m "What you changed or added"
~~~~

6. Push your changes

~~~~
git push origin master
~~~~

## Branching

If you want to work on a branch separate from master (which you **should** do):

1. Create the branch

~~~~
git branch branchname
~~~~

2. Switch to the branch

~~~~
git checkout branchname
~~~~

3. Make your changes, add and commit files like usual.

~~~~
git add filenames
git commit -m "Commit message"
~~~~

4. Push to the branch you made

~~~~
git push origin branchname
~~~~

If at any point you forget which branch you're on, you can check with:

~~~~
git status
~~~~

## Merging

Say you've finished what you were working on in the branch, so you want to merge it with master.

1. Switch back to master branch

~~~~
git checkout master
~~~~

2. Merge the branch you made. If something goes wrong, there were merge conflicts that you need to fix. This means you didn't do 'git pull' often enough during your development in your branch.

~~~~
git merge branchname
~~~~

3. Delete the local and remote branches.

~~~~
git branch -d branchname   
git push origin --delete branchname
~~~~
