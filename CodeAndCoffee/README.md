# Code & Coffee

Code & Coffee is the programming and database learning area of TheClouds. It complements cloud fundamentals by helping learners understand how applications are written, how data is stored, and how projects are managed before deploying them.

## Companion Repository

Visit the [Code and Coffee repository](https://github.com/ZeroScopeIntelligence/code-and-coffee) for the full collection of source-code examples, exercises, and projects.

## Learning Areas

| Area | Topics |
| --- | --- |
| Python | Fundamentals, functions, files, packages, and automation |
| C | Syntax, data types, control flow, functions, and memory fundamentals |
| Java | Classes, objects, methods, collections, and application structure |
| Rust | Ownership, borrowing, data types, and safe systems programming |
| PowerShell | Shell fundamentals, Windows administration, and automation |
| MySQL | Databases, tables, SQL queries, relationships, joins, and database security |
| Cybersecurity projects | Secure coding, input validation, log analysis, and authorized lab exercises |

## Suggested Learning Progression

1. Choose a language and complete its beginner exercises.
2. Practice reading input, processing data, and displaying output.
3. Build a small command-line application.
4. Add persistent storage with MySQL when the project needs a database.
5. Use Git to track changes and GitHub to publish the project.
6. Follow the **DevOps track below** to learn Git, GitHub collaboration, CI/CD, containers, and automated delivery.
7. When appropriate, deploy the application using the AWS, Azure, or Google Cloud learning branches.

## DevOps Learning Track

DevOps is part of the Code & Coffee development workflow: learners write code, manage it with Git, collaborate through GitHub, and gradually automate testing and delivery. The lessons are maintained in the dedicated [DevOps folder](../DevOps/README.md).

| Level | Learning route | What you'll practice |
| --- | --- | --- |
| Beginner (Easy) | [Git + GitHub Desktop](../DevOps/01-Easy-GitHub-Desktop/README.md) | Download Git and GitHub Desktop, clone a repository, edit files, commit changes, and push updates using a graphical interface. |
| Intermediate (Medium) | [Git command line](../DevOps/02-Medium-Git-Commands/README.md) | Use terminal commands for status, add, commit, push, pull, branches, remotes, merges, and resolving conflicts. |
| Advanced (Hard) | [Advanced DevOps workflow](../DevOps/03-Hard-DevOps-Workflow/README.md) | Work with pull requests, GitHub Actions, automated tests, Docker, deployment workflows, and rollback concepts. |

**Recommended progression:** Start with GitHub Desktop to understand the workflow visually. Repeat the same tasks with Git commands, then move to automated testing and delivery. Practice in your own repository or a dedicated branch, and never commit passwords, API keys, or tokens.

For the optional public website deployment project, you can register a custom domain through [Cloudflare Registrar](https://www.cloudflare.com/products/registrar/) or [Namecheap](https://www.namecheap.com/domains/). A domain is **not required** for beginner coding, Git, or local DevOps exercises; it is useful when you want to publish a website under your own domain. Check availability, current registration and renewal prices, DNS features, and account requirements before purchasing. Domain registration is typically a recurring expense, not a one-time purchase. Follow the registrar's age and account rules and involve the account owner or parent/guardian where required.

## MySQL Lab Topics

The MySQL learning track should progress through:

- Beginner: install/connect to MySQL, create databases and tables, and practice INSERT, SELECT, UPDATE, and DELETE.
- Intermediate: primary and foreign keys, relationships, filtering, sorting, joins, and aggregate functions.
- Advanced: views, stored procedures, indexes, and query optimization.
- Database security: least-privilege users, permissions, backups, secure configuration, and SQL injection awareness using intentionally vulnerable local practice examples only.

Use fictional sample data. Never put passwords, connection strings, or other secrets in source code or GitHub.

## Project Ideas

- Student management application
- Personal task tracker with a MySQL database
- Simple inventory manager
- Log parser and report generator
- Secure login demonstration using established password-hashing libraries

All exercises should be performed on systems and data you own or are authorized to use.
