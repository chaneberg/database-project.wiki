##Common Actions
Start work when stuff has been done by other people since you last stopped work and your branch is an ancestor of dev:

<pre>git fetch
git rebase oigin/dev
git push</pre>

Commit changes:

<pre>git add -A
git commit -m "commit message"
git push</pre>

Deal with changes to dev made while your branch is different from dev:

<pre>git add -A
git commit -m "commit message"
git fetch
git merge origin/dev
<font color="gray">(fix conflicts)
git add -A
git commit -m "commit message"</font>
git push</pre>

##Inspection Commands

`git status`

<pre>git log --pretty=format:'%w(70,0,10)%Cred%d %Cgreen%an %Creset%s' --graph --all -10 --date-order</pre>

`git branch -a`

##Resetting
Clone:

`git clone https://github.com/owner-name/project-name.git`

Move current branch pointer straight to dev (will delete any unmerged changes on current branch):

<pre>git reset --hard origin/dev
git push -f</pre>

Delete a branch locally and on origin:

`git branch -d branch-name
git push origin :branch-name`

Create a branch and set up remote tracking:

git checkout -b branch-name
git push -u origin branch-name

Set up remote tracking on existing branch:

git branch -u origin/branch-name branch-name

Get out of detatched head state after changing a file

git checkout -f branch-name

Checkout a branch that exists on origin, but not locally

git fetch
git checkout origin/branch-name
git checkout -b branch-name
git branch -u origin/branch-name branch-name

Recipes
Do something bracketed in a new branch:

git add -A
git commit -m "some message"
git push
git checkout origin/dev
git checkout -b new-branch
git push -u origin new-branch
(do work)
git add -A
git commit -m "some message"
git push
git checkout old-branch

Configuration
Setup username and password storage (for Git Bash; it is already set up in Git Shell):

git config --global credential.helper wincred
git push

If git push gives you a long message starting with warning: push.default is unset:

git config --global push.default simple