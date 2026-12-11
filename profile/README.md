<div align="center">

# 🧰 Fred-Stuff

### Practical software and tooling, built to be documented, checked and reused

![Visibility](https://img.shields.io/badge/repos-private-6e7681?style=for-the-badge)
![Workflow](https://img.shields.io/badge/workflow-issue_→_branch_→_PR-0969da?style=for-the-badge&logo=github&logoColor=white)
![Review](https://img.shields.io/badge/merge-owner_approved-8250df?style=for-the-badge)

</div>

---

## 🌍 About

A small organization that builds practical tools and keeps them in good order: each project has a clear purpose, written documentation, automated checks and a reviewed history.

<br>
<br>

---

## 📦 Projects

| | Project | What it is |
|---|---|---|
| 🛠️ | **HelperScripts** | A collection of 54 small tools - Python desktop and command-line helpers, shell and Windows scripts, setup scripts, SQL and templates - sharing one layout and one set of shared modules | 
| 🧩 | **repo-template** | The starting point of every new repository: its structure (hooks, workflows, issue forms, pull request template), the project board that tracks it, and a tool that creates both in one run | 
<!-- | ➕ | *Your next project here* | New repositories start from repo-template and are added to this table when they are created |  -->

<br>


<details>
<summary><b>🛠️ HelperScripts in more detail</b></summary>

<br>

| | Family | What it is | Count |
|---|---|---|---:|
| 🐍 | **Python Helpers** | Window and command line on the same engine: files, text, spreadsheets, databases, repositories | 21 |
| 💻 | **CLI tools** | Git housekeeping, project folders, environment and system checks for Windows and Linux | 20 |
| ⚙️ | **Setup scripts** | Repeatable workstation setup | 5 |
| 🗄️ | **SQL and PL/SQL** | Reusable queries and procedures for ETL monitoring and database upkeep | 8 |

Every Python Helper offers a dry run before anything is written, journaled undo for changes that rewrite files, report export to text, Markdown, JSON, YAML or CSV, and a built-in self-test.



</details>

<details>
<summary><b>🧩 repo-template in more detail</b></summary>

<br>

| | Part | What it is |
|---|---|---|
| 📁 | **Repository structure** | Commit hooks, issue forms, a pull request template, and workflows that link commits to issues and check every change for leaked secrets |
| 📋 | **Project board** | Status columns, sprints, priority and effort, roadmap and the views a team needs, the same on every project |
| 🚀 | **One-run deploy** | A tool that creates the repository, its labels, settings, board and first commit; it shows a plan first and never overwrites what exists |



</details>

<br>
<br>

---

## 🔄 How we work, in every project

Nothing reaches the main branch without a trail and a check.

```mermaid
flowchart LR
    I["📝 Issue + Branch <br/> checkpoint commits"] --> P["📬 Pull request"]
    P -->|pass| Q{"✅ Checks"}
    Q -->|fail| P
    Q --> M(["🚀 Review & Merge"])
```

## 📏 Principles

| | |
|---|---|
| 🎯 **One purpose** | Every project and every tool does what it says and says what it does |
| 🧱 **Shared foundations** | One structure and shared modules instead of the same code copied around |
| 📖 **Documented** | Each project explains itself: what it is, how to run it, what version it is |
| 🔒 **Safe by default** | Preview before writing, undo where it matters, no secrets in repositories |
| ✅ **Checked** | Automated checks run before a change lands |
| 🙋 **Reviewed** | Changes are merged only with the owner's approval |


<br>
<br> 

---

<div align="center">

[Contributing](https://github.com/Fred-Stuff/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/Fred-Stuff/.github/blob/main/SECURITY.md) · [Code of Conduct](https://github.com/Fred-Stuff/.github/blob/main/CODE_OF_CONDUCT.md)

<sub>**Fred-Stuff** · practical tools, built to last</sub>

</div>
