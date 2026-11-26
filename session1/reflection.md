1.	Why is a commit history useful when maintaining software?

A commit history is useful because it allows developers to track changes made to a software project over time. By examining earlier commits, it assists developers in determining when a bug was created. For instance, I made an initial commit to my repository and then used my simulated teammate's commit to add a new file. I can comprehend the modifications performed and determine which version might have caused an issue by looking over these commits.

2.	Explain the difference between Git and Github, using your two repositories as examples.
 
Git is a version control system for managing several project versions on a computer, tracking changes, and creating commits. GitHub is an online platform that facilitates collaboration and work sharing among developers by hosting Git repositories. For instance, I used GitHub to store the scm-lab-evidence repository online so I could view it remotely, and I used Git to manage changes in that repository. In a comparable way, I was able to practice version control and teamwork with GitHub through the GitHub Skills exercise repository.

3.	In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing main directly. What risk does this reduce?

It is less likely that incomplete or inaccurate modifications will be introduced directly into the main branch when working on a separate branch. Before the changes are merged, they can be reviewed by other developers using a pull request. This helps in locating any mistakes or defects before they have an impact on the software's primary version. Additionally, it contributes to the project's continued stability and dependability.

4.	State which of your commands changed only your computer and which changed GitHub

Commands such as git add, git commit, git status and git log were used locally on my computer. The git remote add and got remote set-url commands also changed only my local Git configuration. The git push command uploaded my committed changes from my computer to GitHub, while git pull downloaded and merged changes from GitHub into my local repository. The git clone command downloaded a copy of the repository from GitHub to my computer.