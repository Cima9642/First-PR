# Git Basics: Learning by Doing

Welcome! This document introduces some basic Git concepts to help you understand how developers manage and collaborate on code.

The goal of this exercise is to become more comfortable with Git by making small changes and submitting a pull request.

## 1. What is Git?

Git is a version control system that helps developers track changes in their code.

Think of it as a history of your project. You can see what changed, when it changed, and who made the changes.

Git is especially useful when multiple developers are working on the same project.

## 2. What is a Repository?

A repository, often called a repo, is where your project and its history are stored.

A repository contains:

* Your project files.
* The history of changes.
* Branches.
* Commit information.

You can create a repository locally on your computer or host one online using platforms like GitHub.

## 3. What is a Commit?

A commit is a snapshot of your changes.

Whenever you make a change to your project, you can create a commit to save that change in your Git history.

A good commit message should explain what you changed.

For example:

```bash
git add .
git commit -m "Fix spelling mistakes in documentation"
```

Try to keep your commits small and focused on one specific change.

## 4. What is a Branch?

A branch allows you to work on changes without directly modifying the main branch.

This is usefull when you want to experiment, fix a bug, or add a new feature.

To create a new branch:

```bash
git checkout -b fix-documentation
```

You can now make changes without affecting the main branch.

## 5. What is a Pull Request?

A pull request, commonly called a PR, is a way to propose changes to a repository.

Once you have finished your changes, you can push your branch to GitHub and open a pull request.

The repository owner or other contributors can review your changes before they are merged.

## 6. Your Challenge

Now it is your turn!

1. Fork this repository.
2. Clone your fork to your computer.
3. Create a new branch.
4. Find and correct the spelling mistakes in this document.
5. Commit your changes with a descriptive message.
6. Push your branch to GitHub.
7. Open a pull request.

Remember, the goal is to practice the Git workflow. You do not need to be an expert to contribute!

## 7. Helpful Git Commands

Here are some commands you may find helpful during this exercise:

 Command and Description 

 `git clone` - Downloads a repository |
 `git status` - Shows the current state of your working directory |
 `git add` - Stages changes for a commit |
 `git commit` - Saves staged changes |
 `git branch` - Lists or manages branches |
 `git checkout` - Switches branches |
 `git push` - Uploads your commits to a remote repository |
 `git pull` - Downloads and integrates remote changes |


