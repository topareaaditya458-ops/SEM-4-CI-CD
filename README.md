<div align="center">

# 🎓 SEMESTER 4 — AI & DS

### Academic Resources | 2025 Pattern

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=rect&color=0:111827,100:312e81&height=160&section=header&text=SEMESTER%204&fontSize=48&fontColor=ffffff&animation=fadeIn">
  <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=rect&color=0:eff6ff,100:c7d2fe&height=160&section=header&text=SEMESTER%204&fontSize=48&fontColor=1e1b4b&animation=fadeIn">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:eff6ff,100:c7d2fe&height=160&section=header&text=SEMESTER%204&fontSize=48&fontColor=1e1b4b" width="100%">
</picture>

<br>

![Repository](https://img.shields.io/badge/Repository-SEM--4--CI--CD-blue?style=for-the-badge&logo=github)
![Pattern](https://img.shields.io/badge/Pattern-2025-purple?style=for-the-badge)
![CI](https://github.com/topareaaditya458-ops/SEM-4-CI-CD/actions/workflows/ci.yml/badge.svg)

<br>

**A centralized collection of academic resources for Second Year AI & DS students.**

[📚 Resources](#-available-resources) •
[⚙️ CI/CD](#-ci-cd-pipeline) •
[🤝 Contribute](#-contributing)

</div>

---

## 📌 About

Welcome to the Semester 4 Academic Resources Repository!

This repository is designed to organize and provide easy access to academic materials, university syllabus documents, and other useful resources for Artificial Intelligence and Data Science students.

### 🎯 Objectives

- Centralize semester-wise academic resources.
- Make syllabus documents easily accessible.
- Maintain organized and updated study materials.
- Practice GitHub collaboration and CI/CD automation.

---

## 📚 Available Resources

| Resource | Description | Access |
|:---|:---|:---:|
| AI & DS Syllabus | 2025 Pattern 77–78 | [📄 View PDF](./2nd_Year_AIandDS_SYllabus_2025_Pattern-77-78.pdf) |
| AI & DS Syllabus | 2025 Pattern 79–80 | [📄 View PDF](./2nd_Year_AIandDS_SYllabus_2025_Pattern-79-80.pdf) |

---

## ✨ Features

- 📖 Organized academic resources.
- 📂 Easy access to syllabus PDFs.
- 🔄 Automated repository validation.
- ⚙️ GitHub Actions integration.
- 🌙 Automatic Dark and Light theme support.
- 🤝 Community contributions.

---

## 🛠️ Technologies Used

<div align="center">

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)

</div>

---

## 📂 Repository Structure

```text
SEM-4-CI-CD/
│
├── 2nd_Year_AIandDS_SYllabus_2025_Pattern-77-78.pdf
├── 2nd_Year_AIandDS_SYllabus_2025_Pattern-79-80.pdf
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
└── README.md
```

---

## ⚙️ CI/CD Pipeline

This repository uses **GitHub Actions** to automatically validate repository contents whenever changes are pushed or a pull request is created.

### 🔄 Workflow Architecture

```mermaid
flowchart TD
    A[Developer Push / Pull Request] --> B[GitHub Actions Trigger]
    B --> C[Checkout Repository]
    C --> D[Validate README]
    D --> E[Check PDF Resources]
    E --> F{Validation Passed?}
    F -->|Yes| G[CI Pipeline Successful]
    F -->|No| H[CI Pipeline Failed]
```

### 🚀 CI Status

![CI Pipeline](https://github.com/topareaaditya458-ops/SEM-4-CI-CD/actions/workflows/ci.yml/badge.svg)

[View GitHub Actions Workflows](https://github.com/topareaaditya458-ops/SEM-4-CI-CD/actions)

---

## 🧪 Automated Checks

The CI workflow performs the following checks:

1. Checks out the latest repository version.
2. Verifies that README.md exists.
3. Checks whether both syllabus PDFs are present.
4. Reports successful validation.

---

## 🤝 Contributing

Want to contribute useful academic resources?

1. Fork this repository.
2. Create a new branch.
3. Add your resource or improvement.
4. Commit your changes.
5. Submit a Pull Request.

Please ensure that all uploaded resources are relevant and properly named.

---

## 👨‍💻 Maintainer

<div align="center">

### Aaditya Topare

AI & Data Science Student

[![GitHub](https://img.shields.io/badge/GitHub-topareaaditya458--ops-black?style=for-the-badge&logo=github)](https://github.com/topareaaditya458-ops)

</div>

---

<div align="center">

### ⭐ If you find this repository useful, consider giving it a star!

**Built with ❤️ for the AI & DS community.**

</div>
