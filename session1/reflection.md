# Session 1 Reflection

## Q1: Why is a commit history useful when maintaining software?
A commit history gives maintainers a clear timeline of why and how a codebase changed over time instead of leaving everyone guessing what happened. When something breaks, developers can inspect past commits and messages to pinpoint which change introduced the issue and roll it back safely. For example, if a future lab check finds a mistake or missing detail in 'README.md' or '.gitignore', I can look back at my commits—such as 'Add README for SCM evidence repository', 'Add Hafiy Kamal to README', and 'Add .gitignore' to see the exact step where that content was added[cite: 6, 8, 13]. Having small, clear commits makes debugging and maintenance much less stressful because every change is recorded separately.

## Q2: Difference between Git and GitHub
Git is the version control tool installed on my computer that tracks snapshots and history locally in a '.git' folder, while GitHub is the cloud platform that hosts Git repositories online and adds collaboration features like pull requests and issue tracking[cite: 3, 10]. Both my GitHub Skills exercise repository and 'scm-lab-evidence' use Git to track changes, but they show how Git and GitHub work together in different ways[cite: 1, 4, 7]. In the GitHub Skills exercise, I used GitHub's web interface, branches, and pull requests with an automated bot to practice the GitHub workflow[cite: 4]. In 'scm-lab-evidence', I created and committed changes locally with Git first, then connected it to GitHub so I could back up my work and pull changes made in a simulated teammate clone[cite: 5, 7].

## Q3: Risk reduced by working on a branch and using a pull request
Working on a separate branch and opening a pull request reduces the risk of breaking working code or introducing unreviewed mistakes directly into the main project line ('main')[cite: 4, 8]. Isolating changes on a branch keeps 'main' clean while you experiment, test, or add new files like 'session1/notes.md'[cite: 6, 10]. A pull request also creates a clear checkpoint to review changes and run checks before merging them into 'main'[cite: 4]. In a team or larger project, this prevents accidental overwrites and makes it much easier to keep releases stable.

## Q4: Local commands vs. commands that interact with GitHub
Commands like 'git init', 'git add', 'git commit', 'git switch', 'git merge', and 'git restore' only affected my local computer—modifying my working folder, staging area, local branches, or local '.git' commit history[cite: 6, 7, 10]. Even 'git remote add origin' only registered the remote URL in my local Git configuration rather than uploading anything on its own[cite: 7, 10]. By contrast, 'git push' uploaded my local commits to the 'scm-lab-evidence' repository on GitHub, 'git clone' copied the remote repository from GitHub into a new local folder ('scm-lab-evidence-teammate'), and 'git pull' fetched new commits from GitHub and merged them back into my local 'main' branch[cite: 7, 10].

## Concept Table (Part 1)

| Term | Your definition in one sentence |
| :--- | :--- |
| **Repository** | A project folder together with its hidden '.git' database that stores the entire recorded commit history. |
| **Working tree (working directory)** | The visible files and folders on your computer that you currently view and edit for the checked-out version. |
| **Staging area (index)** | A preparation area where you select and organize specific file changes to be included in your next commit. |
| **Commit** | A permanently recorded snapshot of your staged project files at a specific point in time, saved with a message, author, and timestamp. |
| **Branch** | A lightweight, movable pointer to a line of commits that lets you develop or test changes safely without affecting 'main'. |
| **Merge** | The process of combining the commit history and changes from one branch into another branch. |
| **Remote** | A copy of your Git repository hosted on another server (such as 'origin' on GitHub) used for backup and team collaboration. |
| **Push / Pull / Clone** | **Push** uploads your local commits to a remote, **pull** downloads and integrates new commits from a remote into your local branch, and **clone** creates a full local copy of a remote repository for the first time[cite: 3, 4, 10, 11]. |