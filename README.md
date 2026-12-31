# First Pull Request - Learn by Doing

Welcome! This repository is designed to help you make your very first pull request (PR) in a safe, beginner-friendly environment.

## Table of Contents

- [What You'll Learn](#what-youll-learn)
- [Your Mission](#your-mission)
- [Prerequisites](#prerequisites)
- [No Programming Experience Needed](#no-programming-experience-needed)
- [Step-by-Step Guide](#step-by-step-guide)
- [Need Help?](#need-help)
- [Optional: Add Yourself as a Contributor](#optional-add-yourself-as-a-contributor)
- [About Pull Requests](#about-pull-requests)
- [Best Practices](#best-practices)
- [Code of Conduct](#code-of-conduct)
- [Frequently Asked Questions (FAQ)](#frequently-asked-questions-faq)

## What You'll Learn

- How to fork a repository 
- How to clone your fork locally
- How to create a branch
- How to make changes and commit them
- How to push changes to GitHub
- How to create a pull request
- How to respond to feedback on a pull request

## Your Mission

This README and the other Markdown files in this repository contain intentional typos. Your task is to:

1. Find and fix typos in one or more Markdown files.
2. Review your changes to make sure you did not introduce new mistakes.
3. Submit your fixes through a pull request.

You can also work on an issue if one is available. Don't worry, this is a practice repo designed for learning.

## Prerequisites

- A GitHub account
- Git installed on your computer
- A text editor
- Basic familiarity with using a terminal

No programming experience is required. You will be editing Markdown files, which are plain text files with simple formatting.

## No Programming Experience Needed

You do not need to be a software developer or know a programming language to contribute to this repository.

Many useful open-source contributions involve documentation rather than application code. You can help by:

- Fixing spelling and grammar mistakes.
- Improving confusing instructions.
- Organizing headings, lists, and tables.
- Adding beginner-friendly explanations.
- Finding and sharing useful learning resources.
- Reporting steps that are missing or difficult to follow.

The files in this repository are written in Markdown, a simple way to format plain text. You can make a meaningful contribution by editing a document and submitting a pull request.

You will still be learning real Git and GitHub workflows, but you do not need prior programming experience to get started.

## Step-by-Step Guide

### 1. Fork This Repository

Open this repository on GitHub and click the **Fork** button near the top of the page. This creates your own copy of the repository under your GitHub account.

Make sure you are viewing your fork before continuing.

### 2. Clone Your Fork

On your fork's GitHub page, click the **Code** button and copy the HTTPS URL. Then run the following commands in your terminal, replacing `YOUR-USERNAME` with your GitHub username:

```bash
git clone https://github.com/YOUR-USERNAME/First-PR.git
cd First-PR
```

This downloads your fork to your computer and moves your terminal into the project folder.

### 3. Create a Branch

Create a separate branch for your change. A branch keeps your work separate from the main version of the project.

```bash
git switch -c fix-documentation-typos
```

You can choose a different branch name. Try to use a short name that describes what you are changing.

### 4. Make a Change

Open the project folder in your text editor. Choose a Markdown file, such as `README.md`, `git-basics.md`, or `contributor-guidelines.md`.

Find an intentional typo and correct it. You do not need to fix every typo in the repository. A small, focused contribution is a good first PR.

Save the file when you are finished.

### 5. Review Your Changes

Before committing, check which files you changed:

```bash
git status
```

Review the exact edits:

```bash
git diff
```

Read through the diff carefully. Make sure you only changed what you intended to change.

### 6. Stage and Commit Your Changes

Tell Git which file or files you want included in your commit. Replace `README.md` with the file you edited:

```bash
git add README.md
```

If you changed more than one file, you can stage each file by adding another `git add` command.

Now create a commit with a short message describing your change:

```bash
git commit -m "Fix typos in README"
```

A commit saves a snapshot of your staged changes in your local Git history. Write a clear commit message so other contributors can understand the update.

### 7. Push Your Branch to GitHub

Upload your branch to your fork:

```bash
git push -u origin fix-documentation-typos
```

The `-u` option connects your local branch to the remote branch. After this first push, you can usually use `git push` for later updates to the same branch.

### 8. Open a Pull Request

1. Open your fork on GitHub.
2. Look for the **Compare & pull request** button, or open the **Pull requests** tab and select **New pull request**.
3. Check the repository and branch selections:
   - **Base repository:** `Cima9642/First-PR`
   - **Base branch:** `main`
   - **Head repository:** your fork
   - **Compare branch:** `fix-documentation-typos`
4. Review the **Files changed** tab.
5. Add a clear title and a short description of what you changed.
6. Click **Create pull request**.

Your pull request asks the repository maintainer to review your changes before they are added to the original project. Include a short description of the problem you are solving.

### 9. Respond to Feedback

A maintainer may leave comments or request changes. That is a normal part of contributing. Be patient while the contributor review is in progress.

If you need to make another change:

1. Edit the same file on your computer.
2. Save the file.
3. Review the change with `git diff`.
4. Stage and commit the update.
5. Push to the same branch.

For example:

```bash
git add README.md
git commit -m "Address pull request feedback"
git push
```

Your new commit will appear in the existing pull request automatically. You do not need to open a second pull request.

## Need Help?

If you get stuck, that is part of learning. You can:

- Read the `git-basics.md` file for common Git commands.
- Read `contributor-guidelines.md` before submitting your changes.
- Look at the existing issues for a task to work on.
- Ask a question in your pull request or in an issue.

When asking for help, include the command you ran and the error message you received. Do not share passwords, access tokens, or other private information.

## Optional: Add Yourself as a Contributor

If you would like to be listed as a contributor:

1. Open `Contributors.md`.
2. Follow the format already used in that file.
3. Add your GitHub username and any other requested information.
4. Include that change in your pull request.

This step is optional. Please do not remove or edit another contributor's entry.

## About Pull Requests

A pull request (PR) is a way to propose changes to a repository. It lets other contributors review your work, ask questions, and suggest improvements before the changes are merged.

Opening a pull request does not automatically mean your changes are accepted. A maintainer will review the proposal and decide whether it is ready to merge.

## Best Practices

- Keep each pull request focused on one small task.
- Use a branch instead of making changes directly on `main`.
- Write commit messages that describe the change.
- Review your diff before committing.
- Explain what you changed in the pull request description.
- Be respectful when discussing feedback.
- Ask questions when something is unclear.

## Code of Conduct

Be respectful, patient, and helpful when interacting with other contributors. People have different experience levels, and everyone is here to learn.

Criticism should focus on the work, not the person. Harassment, insults, and discriminatory behavior are not welcome.

## Frequently Asked Questions (FAQ)

### Do I need to know how to code?

No. This project is intended for beginners. You will be editing Markdown documentation, not writing application code.

### What if I make a mistake?

You can make another commit and push it to the same branch. If you are unsure what happened, ask for help before running commands that change or delete work.

### Can I work on more than one file?

Yes. You can correct typos in multiple Markdown files and include them in one pull request, as long as the changes are related and easy to review.

### Why do I need to create a branch?

A branch keeps your changes separate from the main project while you work. It also makes it easier to review your contribution.

### What happens after I open a pull request?

A maintainer can review your changes, leave comments, request updates, or merge the pull request when it is ready.

## Thank You to Our Contributors

This project is made possible by people who take the time to improve it. Thank you to everyone who has submitted a pull request, reported an issue, shared a resource, or helped make the instructions easier for beginners to follow.

You can see the people who have contributed and the pull requests they submitted in the [Contributors list](Contributors.md).

Your contribution matters, whether it is one corrected typo or a larger documentation improvement. We appreciate you being part of the project!

---

Thanks for taking the time to contribute! Your first PR is a small step toward becoming more comfortable with Git and open-source collaboration.

## Helpful Beginner Resources

New to Git, GitHub, Markdown, or open source? Here is a short collection of free, official, and beginner-friendly resources to help you get started.

### Git Basics
- [Official Git Documentation](https://git-scm.com/doc) – The official reference and guides covering Git installation, core concepts, and everyday commands.
- [Git Handbook (GitHub)](https://guides.github.com/introduction/git-handbook/) – A quick, beginner-friendly overview of how version control works and how to track changes.
- [Learn Git Branching](https://learngitbranching.js.org/) – A free, interactive visual tutorial that lets you practice Git commands and branching safely in your browser.

### GitHub Workflow (Forks, Branches, Commits & PRs)
- [About Forks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/about-forks) – Explains how to copy someone else's repository to your own account so you can experiment safely.
- [About Branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches) – Shows how to isolate your changes on a separate branch without affecting the main project.
- [About Commits](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/about-commits) – Explains how to save snapshots of your work with clear commit messages.
- [About Pull Requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) – Walks through how to propose your changes back to a project for review and merging.

### Markdown
- [Basic Writing and Formatting Syntax (GitHub)](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) – Official guide to headings, lists, links, code blocks, and other formatting used in `README.md` files and issues.

### Open-Source & Good First Issues
- [How to Contribute to Open Source](https://opensource.guide/how-to-contribute/) – A welcoming guide explaining why projects use open source, how to find a project, and how to submit your first contribution.
- [Finding Ways to Contribute on GitHub](https://docs.github.com/en/get-started/exploring-projects-on-github/finding-ways-to-contribute-to-open-source-on-github) – Shows how to spot beginner-friendly `good first issue` labels and start working on them.
