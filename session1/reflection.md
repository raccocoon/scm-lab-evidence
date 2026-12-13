# Session 1 Reflection

## Q1. Why is a commit history useful when maintaining software?

A commit history helps developers track changes made to a project over time. For example, if a problem appears after adding a configuration file, I can inspect the "Add .gitignore" commit to identify what changed. I can also compare earlier commits to find when a problem was introduced. This makes troubleshooting and software maintenance easier.

## Q2. What is the difference between Git and GitHub?

Git is a version control tool that manages files, branches and commits on my local computer. GitHub is an online platform that hosts Git repositories and supports collaboration. I used GitHub in my skills-introduction-to-github repository to practise creating a branch, committing a file and merging a pull request. In scm-lab-evidence, I used Git commands locally before pushing my work to GitHub.

## Q3. What risk does using a branch and pull request reduce?

Using a separate branch allows me to make changes without directly affecting the main branch. In the GitHub Skills exercise, I created my-first-branch and added PROFILE.md before opening a pull request. A pull request allows changes to be checked and discussed before they are merged. This reduces the risk of introducing unwanted changes into the main branch.

## Q4. Which commands changed only your computer and which changed GitHub?

Commands such as git init, git add, git commit, git switch, git merge and git restore affected my local repository. Commands such as git status, git diff and git log displayed information without changing repository contents. The git push command uploaded my local commits and updated the repository on GitHub. The git clone and git pull commands downloaded remote changes to my computer without modifying the GitHub repository.

## Concept Table

| Term | Definition |
|---|---|
| Repository | A project and its recorded version history. |
| Working tree | The project files currently available on my computer for editing. |
| Staging area | The area containing changes selected for the next commit. |
| Commit | A recorded snapshot of project changes with a message, author and date. |
| Branch | A movable reference to a line of commits that allows separate development. |
| Merge | The process of combining changes from different branches. |
| Remote | A reference to another repository, such as a repository hosted on GitHub. |
| Push | Uploads local commits to a remote repository. |
| Pull | Downloads and integrates changes from a remote repository. |
| Clone | Creates a local copy of an existing repository. |

## Method

I used the Git command line through the Bash terminal in Visual Studio Code for local repository operations and GitHub through my web browser for the GitHub Skills exercise.
