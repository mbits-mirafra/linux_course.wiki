# GIT COMMAND LIST

git   command | Description
-- | --
git clone | To copy   the Repository to the remote/server
git add   file_name | Used to   add the files to staged area
git add . | Add the   all files in the project/repository to staged area (.) is a wildcard
git add   fil* | Add all   the files to the staged area the file starting with fil*. (*) is a asterisk
git status | get the   status of current repository whether it is in modified (untracked   files),staged and commit status
git commit | It will   open the text editor in the terminal we want to write the summary of commit   as  whether in the file we added some   changes in the file,empyted the file
git commit   –m “add commit summary” | It is not display   the text editor we can write the Summary of the commit changes in the   terminal only within the double quotation
git log | Display   the commit history (ID’s) on the terminal
git log -p | Display   the commit history along with the File line changes  in the each commit
git log   --stat | Display   the commit ID’s, Display the file changes and number of lines   inserted/deleted to the file
git mv   <old file> <new file> | Used to   move the content in the old file to new file
git   checkout branch | Used to   shifting between the branches
git branch   <branch name> | It create   a new branch in the Repository
git   checkout –b <branch name> | It also   used to create the new branch but it will point (*) to the newly created   branch
git branch | Display   the branches along with it mark the asterisk (*)shows that we are in which   branch
git branch   –d <branch_name> | It will   delete the branch from local
git merge   --abort | It is used   to get-out from the merging
git merge | It will   merge the branch to the current branch
git push | After the   commit changes we can push the content to github.
git pull | We can get   the updated details of Repository to the server/local
git fetch | Fetches a   specific branch, from the repository Leave off to fetch all remote reference.
git branch   -all | To git all   branches of repository
git push   origin --delete <branch name> | It will   remove branch from server.



<!--EndFragment-->
</body>

</html>
