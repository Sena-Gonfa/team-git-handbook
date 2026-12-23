# Git Branching

## What is Git Branching?

Git branching is a feature that allows developers to create separate lines of development within a project. A branch provides an independent workspace where developers can make changes, add new features, and fix bugs without directly affecting the main project.

The `main` branch is usually the primary branch of a repository. It contains the main version of the project, while other branches are used to develop features or make improvements separately.

Branching is important in software development because it allows multiple developers to work on different tasks at the same time. It also makes teamwork easier, reduces conflicts, and helps keep the main project organized.

## Common Git Branching Commands

### 1. Create a New Branch

To create a new branch and switch to it immediately, use:

```bash
git switch -c feature/login
```

This command creates a branch named `feature/login` and automatically switches to it.

### 2. List Available Branches

To see all local branches in a repository, use:

```bash
git branch
```

The asterisk (*) indicates the branch you are currently working on.

### 3. Switch Between Branches

To switch to an existing branch, use:

```bash
git switch main
```

This command moves you from your current branch to the `main` branch.

### 4. Delete a Branch

After completing and merging a branch, you can delete it using:

```bash
git branch -d feature/login
```

This removes the local branch if its changes have already been merged.

## Conclusion

Git branching is an essential part of collaborative software development. It allows developers to work independently, manage different features, fix problems, and combine their contributions safely. By using branches, software teams can organize their work and maintain a stable main project.
## Benefits of Git Branching

- **Parallel Development:** Multiple developers can work on different tasks simultaneously.
- **Safe Experimentation:** Developers can test new ideas without affecting the main branch.
- **Better Organization:** Each feature or bug fix can have its own branch.
- **Easy Collaboration:** Team members can work independently and combine their changes through pull requests.

---

## Contributor Information

- **Name:** Sena
- **Student ID:** [ETS1531/18]
- **Role:** Contributor 3
- **Topic:** Git Branching