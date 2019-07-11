Git Workflow
--------------------
1. Take a task from the issues page [https://github.com/psu-agile-group/FTP-Client/issues], and assigned yourself to prevent duplication
2. `git clone https://github.com/psu-agile-group/FTP-Client.git` to make a fresh pull or `git pull` to update your current local code
3. `git branch [branch-name]` to create a new branch for the task that you want to work on
4. `git checkout [branch-name]` switch to the branch you just created
5. Implementing your solution to solve the issue
6. `git add .` and `git commit -m "[message]"` to save your changes in local repository
7. `git push` to push your saved changes from *local* repository to GitHub *remote* repository
8. Go to Github repo [https://github.com/psu-agile-group/FTP-Client.git], and make a pull request
9. Wait for other people to review your code
10. Merge your code to master
11. Delete your code and close the issue related to your task (don't work on the legacy branch, always create a new branch for a new task)