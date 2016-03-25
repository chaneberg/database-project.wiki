##Common Actions
Start work when stuff has been done by other people since you last stopped work and your branch is an ancestor of master:

<pre>git fetch
git rebase oigin/master
git push</pre>

Commit changes:

<pre>git add -A
git commit -m "commit message"
git push</pre>

Deal with changes to master made while your branch is different from master:

<pre>git add -A
git commit -m "commit message"
git fetch
git merge origin/master
    (fix conflicts)
    git add -A
    git commit -m "commit message"
git push</pre>

##Inspection Commands

<pre>git status</pre>

<pre>git log --pretty=format:'%w(70,0,10)%Cred%d %Cgreen%an %Creset%s' --graph --all -10 --date-order</pre>

<pre>git branch -a</pre>

##Resetting
Clone:

<pre>git clone https://github.com/owner-name/project-name.git</pre>

Move current branch pointer straight to master (will delete any unmerged changes on current branch):

<pre>git reset --hard origin/master
git push -f</pre>

Undo a commit:

<pre>git reset --hard HEAD^
git push -f</pre>

Delete a branch locally and on origin:

<pre>git branch -d branch-name
git push origin :branch-name</pre>

Create a branch and set up remote tracking:

<pre>git checkout -b branch-name
git push -u origin branch-name</pre>

Set up remote tracking on existing branch:

<pre>git branch -u origin/branch-name branch-name</pre>

Get out of detatched head state after changing a file

<pre>git checkout -f branch-name</pre>

Checkout a branch that exists on origin, but not locally

<pre>git fetch
git checkout origin/branch-name
git checkout -b branch-name
git branch -u origin/branch-name branch-name</pre>

##Recipes
Do something bracketed in a new branch:

<pre>git add -A
git commit -m "some message"
git push
git checkout origin/master
git checkout -b new-branch
git push -u origin new-branch
(do work)
git add -A
git commit -m "some message"
git push
git checkout old-branch</pre>

Undo a commit in another branch:

<pre>git fetch
git checkout branch-to-reset
git rebase origin/branch-to-reset
git reset --hard HEAD^
git push -f
git checkout branch-you-were-on</pre>

##Configuration
Setup username and password storage (for Git Bash; it is already set up in Git Shell):

<pre>git config --global credential.helper wincred
git push</pre>

If git push gives you a long message starting with warning: push.default is unset:

<pre>git config --global push.default simple</pre>