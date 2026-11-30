1\. 

1.
a) A commit history acts as an auditable record of every change, show what have changed, who, when and why changed. As this help in software maintenance, if a bug exist, I can trace back using git log and git diff to find which commit is the culprit and exactly which line have changed. Example, scm-lab-evidence, git log --oneline shows that. gitignore was added in commit 3d5d455 and Session 1 notes in commit 091530b, so if a file was tracked by mistake I could check exactly when the ignore rules were added. I can trace who added teammate.md as commit 79c168b instead of rebuilding the file from memory.
b) git is a local version control engine installed in our own computer or machine which allow offline commits and file change. On the contrary, the GitHub serve as a server-based hosting service built in distributed architecture allow collaboration online. I build scm-lab-evidence repo in my local machine but I host the introduction to GitHub exercise and manage pull request using GitHub in browser.

c) When working in branch keep changes isolated so that the main stay stable while working in progress. The pull request adds a checkpoint before merging. The changes can be review by peers or Change Control Board and check automatically. This reduces risk of broken or unreviewed code going straight into main and affecting everyone who use it. In the end it records of what was changed and why which maintain traceability.

d) Local machine consists of git init, git add, git commit; while GitHub is git push, git pull and git clone. As git init creates a brand-new empty Git repository in my local project folder. Git add move the modified files into temporary staging area prepare for saving and git commit take a permanent snapshot of my staged files and save into my local history. On the contrary, git clone is downloading entire repository into local machine from GitHub for the first time. Git push uploads my local commits up to GitHub so other can see my changes and then Git pull downloads new commits from GitHub and merges them into my local files to keep it up to date.




2\.

Term 	Description

Repository	A full project folder with its change history

Working tree	Local current set of files to be edit

Staging Area	The list of changes chose to commit

Commit	A snapshot of files with message, author and date.

Branch	A pointer to a alternate line of commits to parallel working from main

Merge	Merging other feature branch with main branch.

Remote	A server-side copy of repository

Push/Pull/Clone	Upload commit / download and integrate new commits / to copy a remote repository to computer.



