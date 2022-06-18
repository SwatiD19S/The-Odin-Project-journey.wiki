 ## 17th June, 2022

1. Created an SSH key for Github. 
An SSH key helps us in committing our projects without having to enter our username and password every time.   This key is specific to our particular machine. The relevant commands can be found at: [https://www.theodinproject.com/lessons/foundations-setting-up-git](https://www.theodinproject.com/lessons/foundations-setting-up-git).

2. Why version control? 
It provides a system where we can keep the snapshot of our files at each save(commit) command, with the added benefit of knowing who did what and when during collaborative projects. Having such information certainly helps to get out of accidental mess ups.

3. Git
Files in Git VCS can be in modified, staged or committed state. When we pull out a version of our project from a git directory, we are in the working tree section. Our files in this section are said to be in the modified stage. When we mark certain changes here for commit, we send those changes in the staging area. ON giving the commit command, these staged changes are saved in the git directory or repository.

4. Git Basic Workflow
* git clone <SSH key>
* git status
* git add <file name or . for all the changes in the current directory>
* git commit "A message specifying the changes that make this snapshot different"
// Now we need to push these newly made changes to the project to our remote connection on Github.
* git push origin main, 
or if we know that the only changes we have made are to the main  branch, we can simply enter
* git push
* To view the history of commits to the project, "git log".

5. Best practices: **Atomic commits**
