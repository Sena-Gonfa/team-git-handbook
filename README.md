# Team Git Handbook

A collaborative Markdown handbook explaining **Software Engineering Professional Practice** for beginners, built as a group project for **Introduction to Software Engineering and Computing**. Every team member contributes one documentation page using a full Git and GitHub workflow—including branching, pull requests, peer reviews, merge conflict resolution, and release tagging.

- **Course:** Introduction to Software Engineering and Computing
- **Repository:** [Sena-Gonfa/team-git-handbook](https://github.com/Sena-Gonfa/team-git-handbook)
- **Current Tag:** `v1.0`

## Team Members

<<<<<<< HEAD
**Team Members:** Sena Gonfa (Maintainer), Selome Alebachew (Contributor)
=======
**Team Members:** Sena Gonfa (Maintainer), Selome Alebachew (Contributor)
>>>>>>> 409a6d2ff9d44477aeb621ff30f2e2e606287b67

| #   | Name                     | Student ID | GitHub                                                 | Role        | Assigned Page                                        |
| --- | :----------------------- | :--------- | :----------------------------------------------------- | :---------- | :--------------------------------------------------- |
| 1   | Sena Gonfa               | ETS1530/18 | [@Sena-Gonfa](https://github.com/Sena-Gonfa)           | Maintainer  | [`docs/introduction.md`](docs/introduction.md)       |
| 2   | Selome Alebachew         | ETS1526/18 | [@selomemain0-oss](https://github.com/selomemain0-oss) | Contributor | [`docs/basic-commands.md`](docs/basic-commands.md)   |
| 3   | Sena Tesfaye             | ETS1531/18 | [@josmelabs](https://github.com/josmelabs)             | Contributor | [`docs/branching.md`](docs/branching.md)             |
| 4   | Khalid Khadar            | ETS1874/18 | [@cigrama2-ai](https://github.com/cigrama2-ai)         | Contributor | [`docs/remote-workflow.md`](docs/remote-workflow.md) |
| 5   | Makuach Samuel Mayom Gai | ETS1856/18 | [@Makuach13012] (https://github.com/Makuach13012)      | Contributor | [`docs/pull-requests.md`](docs/pull-requests.md)     |

## Handbook Contents

| Page                                                 | Topic                                                              | Branch                    |
| :--------------------------------------------------- | :----------------------------------------------------------------- | :------------------------ |
| [`docs/introduction.md`](docs/introduction.md)       | Evolution of Software Engineering                                  | `feature/introduction`    |
| [`docs/basic-commands.md`](docs/basic-commands.md)   | Impact of Software on Economic, Societal, and Environmental Safety | `feature/basic-commands`  |
| [`docs/branching.md`](docs/branching.md)             | Software Professionalism and Accreditation                         | `feature/branching`       |
| [`docs/remote-workflow.md`](docs/remote-workflow.md) | Software Certification and Licensing                               | `feature/remote-workflow` |
| [`docs/pull-requests.md`](docs/pull-requests.md)     | Code of Ethics and Professional Conduct in Software Engineering    | `feature/pull-requests`   |

## Repository Structure

```text
team-git-handbook/
├── README.md
└── docs/
    ├── introduction.md
    ├── basic-commands.md
    ├── branching.md
    ├── remote-workflow.md
    └── pull-requests.md
```

## Getting Started

Clone this repository locally to browse or contribute:

```bash
git clone [https://github.com/Sena-Gonfa/team-git-handbook.git](https://github.com/Sena-Gonfa/team-git-handbook.git)
cd team-git-handbook
```

## Team Git Workflow

1. **Setup:** Configure Git locally, accept the repository collaborator invitation, and clone `main`.
2. **Branch & Commit:** Create a feature branch (`feature/<topic>`), add the assigned Markdown page inside `docs/`, and record at least 2 meaningful commits.
3. **Push & Pull Request:** Push the branch to GitHub and open a Pull Request into `main` with the Maintainer as reviewer.
4. **Peer Review:** Review teammates' PRs (2 → 3 → 4 → 5 → 2, with the Maintainer reviewing all), leaving at least one comment or suggestion per PR.
5. **Merge & Sync:** Merge PRs into `main` one by one (`introduction` first), pull the updated `main` locally, and delete merged branches.
6. **Merge Conflict Resolution:** Practice resolving intentional conflicts on the `Team Members` line in `README.md` via `update/readme-<name>` branches.
7. **Release Tag:** Tag the completed handbook as `v1.0`.

## Release

- **`v1.0`** — First release of the Team Git Handbook.
