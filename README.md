E-commerce Production System

Machine Test: Advanced Git Recovery & Production Hotfix Workflow

	
Student Name	Ajosh Varghese
Batch Name	09:15 - 10:15
Machine Test Title	Advanced Git Recovery & Production Hotfix Workflow
Project	ecommerce-production-system
Repository Link	https://github.com/ajoshvarghese94/ecommerce-production-system
Scenario

Production runs on the main branch while developers work on separate branches. In this test I handled an urgent production bug, unfinished local work, a single commit that had to be deployed on its own, an accidentally deleted commit, a deleted branch, and a merge conflict, all using safe Git workflows.

Completed Parts
Part	Description	Key Commands
1	Initial repository setup	git init -b main, git commit -m "Initial production setup"
2	Login feature development	git switch -c feature-login, git commit -m "Added login feature"
3	Dashboard development	git switch -c feature-dashboard, git commit -m "Added dashboard feature"
4	Production emergency (stash)	git stash, git stash list, git stash pop
5	Production hotfix (cherry-pick)	git switch -c hotfix-login feature-login, git cherry-pick <commit-id>
6	Merge conflict resolution	git merge feature-ui, edited style.css, git add, git commit
7	Recover lost commit (reflog)	git reset --hard HEAD~1, git reflog, git reset --hard <commit-id>
8	Recover using cherry-pick	git reset --hard HEAD~1, git cherry-pick <commit-id>
9	Branch recovery challenge	git branch -D feature-payment, git reflog, git checkout -b feature-payment <commit-id>
10	Final Git analysis	git branch, git stash list, git reflog, git log --oneline --graph --all
Part 1 – Initial Repository Setup

Created the repository ecommerce-production-system, initialized Git, created index.html, style.css and README.md, and committed as Initial production setup. index.html contains a small login validation function, which has a bug that is fixed later in Part 5.

Part 1

Part 2 – Login Feature Development

Created feature-login, added login.html, and committed Added login feature.

Part 2

Part 3 – Dashboard Development

Created feature-dashboard from main, added dashboard.html, and committed Added dashboard feature.

Part 3

Part 4 – Real Production Emergency (Git Stash)

While working on the dashboard, I modified dashboard.html without committing. To handle an emergency, I saved the unfinished work with git stash, verified the working directory was clean, switched to main, viewed the stash list, then came back and restored the work with git stash pop.

Stash, clean working directory, and stash list:

Part 4 stash

Restore with git stash pop:

Part 4 pop

Part 5 – Production Hotfix Using Cherry-Pick

Created hotfix-login from feature-login and fixed the login validation bug in index.html (the check wrongly required more than 10 characters). Then I deployed only that one commit into main using git cherry-pick. The unfinished login.html did not go to production.

Cherry-pick:

Part 5 cherry-pick

Verification on main (the fix is there, login.html is not):

Part 5 verify

Part 6 – Merge Conflict Resolution

Created feature-ui and changed the body background line in style.css to black. On main, I changed the same line to light gray. Merging feature-ui into main caused a conflict.

Conflict message:

Auto-merging style.css
CONFLICT (content): Merge conflict in style.css
Automatic merge failed; fix conflicts and then commit the result.

Part 6 conflict

Resolved style.css (both intents kept):

css
/* main: light gray background */
/* feature-ui: black background (dark theme) */
body{ background: lightgray; }
body.dark{ background: black; }

I checked that no markers remained, then ran git add style.css and git commit.

Part 6 resolved

Part 7 – Recover Lost Commit (Reflog)

Created payment.html and committed Added payment feature. Then I deleted the commit by accident with git reset --hard HEAD~1. payment.html disappeared. I found the lost commit in git reflog and recovered it with git reset --hard <commit-id>.

Lost commit (after reset --hard):

Part 7 lost

Reflog showing the lost commit:

Part 7 reflog

Recovered:

Part 7 recovered

Part 8 – Recover Using Cherry-Pick

Deleted the payment commit again with git reset --hard HEAD~1, and this time recovered it only with git cherry-pick <commit-id>, using the ID from the reflog.

Part 8

Part 9 – Branch Recovery Challenge

Created feature-payment, committed payment-gateway.html, and deleted the branch with git branch -D feature-payment. Then I found the last commit of the branch in git reflog and recovered the branch with git checkout -b feature-payment <commit-id>.

Deleted branch:

Part 9 delete

Recovered branch:

Part 9 recover

Part 10 – Final Git Analysis
git branch
git stash list
git reflog
git log --oneline --graph --all

Part 10

Final Git graph:

Final graph

Repository on GitHub:

GitHub repository

Screenshots

![Task](README.md) 
![Task](Task1.png) 
![Task](Task2.png) 
![Task](Task3.png) 
![Task](Task4.png) 
![Task](Task5.png) 
![Task](Task6.png) 
![Task](Task7.png) 
![Task](Task8.png) 
![Task](Task9.png) 
![Task](Task10.png) 
![Task](Task11.png) 
![Task](Task12.png) 
![Task](Task13.png)

Interview Questions and Answers
1. What is Git Stash?

Git stash temporarily saves our unfinished changes and gives us a clean working directory. We can bring the changes back later.

Simple example: Imagine you are writing a letter on your desk, and your boss suddenly asks you for an urgent file. You put the half-written letter in a drawer, deal with the urgent file, and then take the letter out and continue. The drawer is the stash.

git stash        # put the unfinished work in the drawer
git stash pop    # take it out again
2. Why is Git Stash useful in production support?

When an urgent production bug appears, we may be in the middle of unfinished work. We cannot commit half-done code, and we cannot switch branches easily with changes in the way. Stash lets us save the work in one command, fix the emergency, and then continue where we stopped.

Simple example: I am editing dashboard.html on feature-dashboard when a bug is reported on production.

git stash                 # save my work, folder is clean
git switch main           # go fix the bug
... fix and deploy ...
git switch feature-dashboard
git stash pop             # my work is back
3. Difference between git stash apply and git stash pop?
git stash pop restores the changes and removes the stash from the list.
git stash apply restores the changes but keeps the stash in the list.

Simple example: Pop is like taking the letter out of the drawer and leaving the drawer empty. Apply is like taking a photocopy of the letter and leaving the original in the drawer.

git stash list     # stash@{0} is there
git stash apply    # changes are back, stash@{0} is still in the list
git stash pop      # changes are back, stash@{0} is removed
4. What is Git Cherry-Pick?

Cherry-pick copies one specific commit from one branch onto the current branch. Git creates a new commit with the same changes but a new commit ID.

Simple example: Like picking one cherry from a tree and leaving the rest. In this test, hotfix-login had the commit "Fixed login validation bug", and I copied only that one into main.

git switch main
git cherry-pick <commit-id>
5. When should Cherry-Pick be preferred over Merge?

When we need only one commit, and not the whole branch.

Simple example: The branch feature-login has two commits: the unfinished login.html and the bug fix. If I merge the branch, the unfinished login.html goes to production too. If I cherry-pick only the bug fix, production gets the fix and nothing else.

Other cases: backporting a fix to an older release branch, or taking one approved commit from a big branch.

6. What is Git Reflog?

Reflog is a local diary that records everywhere HEAD has been: every commit, reset, checkout, merge, and rebase. It remembers even the commits that are no longer on any branch.

Simple example: Like the "recently deleted" folder on a phone. Even when a photo disappears from the gallery, it can still be found there for a while.

git reflog
88f42de HEAD@{0}: reset: moving to HEAD~1
2c4e70b HEAD@{1}: commit: Added payment feature     <- the lost commit is here
7. Can Reflog recover deleted branches?

Yes. A deleted branch is only a deleted label. The commits still exist for a while, and the reflog remembers them.

Simple example: I deleted feature-payment by mistake.

git branch -D feature-payment      # prints: Deleted branch feature-payment (was a56a0bc)
git reflog                         # find "commit: Added payment gateway" and its ID
git checkout -b feature-payment a56a0bc

The branch is back with its commit.

Limit: reflog is local to our own computer, and the entries expire after some weeks (about 30 to 90 days).

8. What happens after git reset --hard?

It moves the branch back to the chosen commit and also resets the staging area and files to match it. Uncommitted changes are lost permanently. The removed commits are no longer on the branch, but they usually remain in the reflog.

Simple example: The branch has commits A, B, C. I run git reset --hard HEAD~1:

Before:  A --- B --- C   (main)
After:   A --- B         (main)     C is gone from the branch, and its files are gone from the folder

C is not deleted from Git yet. It is hidden, and git reflog can find it.

9. How do you recover a lost commit?
Run git reflog and find the lost commit by its message.
Copy its commit ID.
Bring it back.

Simple example:

git reflog
# 2c4e70b HEAD@{1}: commit: Added payment feature
git reset --hard 2c4e70b       # move the branch back to it

Other ways: git cherry-pick 2c4e70b (copy just that commit) or git branch rescue 2c4e70b (keep it safely on a new branch).

10. What causes merge conflicts?

When two branches change the same line of the same file in different ways, Git cannot decide which version is correct.

Simple example: In this test, style.css had one line: body{ background: white; }.

On main, I changed it to lightgray.
On feature-ui, I changed it to black.

Same line, two different answers, so Git stopped the merge and asked me to choose.

11. How do you resolve merge conflicts?
Run git status to see the conflicted file.
Open the file and fix the part between the markers, then remove the markers.
Check that no markers remain.
Run git add, then git commit.

Simple example: The file looked like this:

<<<<<<< HEAD
body{ background: lightgray; }
=======
body{ background: black; }
>>>>>>> feature-ui

I replaced it with the final version that keeps both ideas:

body{ background: lightgray; }
body.dark{ background: black; }
git diff --check      # prints nothing, so no markers are left
git add style.css
git commit -m "Merge feature-ui and resolve style.css conflict"

To cancel the merge instead: git merge --abort.

12. Why is Reflog considered a lifesaver in DevOps?

Mistakes like a wrong reset --hard, a deleted branch, or a bad rebase can make commits seem lost, possibly right before a deployment. Reflog lets us find them and bring them back in minutes.

Simple example: A teammate runs git reset --hard HEAD~3 and three commits vanish. Without reflog, the team would have to rewrite three commits from memory. With reflog, it takes two commands:

git reflog
git reset --hard HEAD@{1}
13. How would you deploy a hotfix without merging unfinished features?

Put the fix in one clean commit and cherry-pick only that commit onto main.

Simple example (what I did in Part 5):

git switch -c hotfix-login feature-login   # branch with the unfinished login.html
# fix the bug in index.html
git commit -am "Fixed login validation bug"
git switch main
git cherry-pick <fix-commit-id>            # only the fix goes to main
ls                                          # login.html is NOT in main
14. How can Cherry-Pick help during release management?
Backport a fix: copy an important bug fix to an older release branch.
Pick approved commits only: include only the approved changes in a release.
Urgent fixes: deliver a fix without waiting for the full feature to finish.

Simple example: Version 1.0 is in production, and main is already working on version 2.0. A security bug is fixed on main. To fix version 1.0 as well:

git switch release-1.0
git cherry-pick <security-fix-id>

Caution: the copy gets a new ID, so the same change appears twice in the history. That can cause confusion during later merges.

15. Explain a real production incident where Reflog can save a deployment.

Simple example: A team prepares a release on main with three important fixes (commits 1, 2, 3). Before deployment, a developer wants to undo their own test commit and by mistake runs:

git reset --hard HEAD~3

Three fixes disappear from main. If the pipeline deploys now, production goes live without the fixes, and the old bugs come back.

The team stops the deployment and runs:

git reflog                   # find the commit from before the reset
git reset --hard HEAD@{1}    # move main back to it
git log --oneline            # the three fixes are back

After checking and testing, they redeploy the correct version.

Bonus Scenario (Senior DevOps)

A developer accidentally executes git reset --hard HEAD~3 and three production commits disappear. Explain the complete recovery process using Git Reflog and how you would verify the recovered code before deployment.

Simple picture:

Before the mistake:  A --- B --- C --- D   (main)
After reset --hard:  A                      (main)     B, C, D look gone

B, C and D are not deleted, only hidden. The reflog still remembers D.

Step 1: Stop and tell the team. Don't commit, pull, or push anything, and don't run cleanup commands, so nothing makes the problem worse.

Step 2: Find the lost commits.

git reflog
a1b2c3d HEAD@{0}: reset: moving to HEAD~3
9f8e7d6 HEAD@{1}: commit: Fix payment bug        <- D, the last commit before the reset

The entry just before the reset line is where the branch used to be.

Step 3: Save them safely first.

git branch rescue 9f8e7d6

Now the commits have a branch name, so they cannot be lost even if something else goes wrong.

Step 4: Restore the branch.

git reset --hard 9f8e7d6

(or git reset --hard HEAD@{1})

Step 5: Verify before deployment.

Check	Command	What to expect
Commits are back	git log --oneline -5	The three commits with the right messages
Clean working tree	git status	nothing to commit, working tree clean
Same as the rescue branch	git diff rescue main	No output (no difference)
Same as the remote	git fetch then git diff origin/main	No unexpected difference
Files are right	ls, git show 9f8e7d6	The expected files and changes
Code works	Run the build and automated tests	They pass
Pipeline	Let CI/CD run on the branch	Green, and a teammate reviews it

Only after all checks pass, deploy to production.

Step 6: Prevent it next time. Use branch protection on main, avoid reset --hard on production branches, create a backup branch (git branch backup) before risky commands, and push important commits to the remote often.

Summary

In this test I used Git stash to save unfinished work during an emergency, cherry-picked a single hotfix commit into main, resolved a merge conflict, and recovered a lost commit and a deleted branch using git reflog. These are the workflows used to handle real production incidents safely.