# CS283 - Systems Programming

This GitHub organization is used for programming assignments and other code developed as part of CS283.

Course materials, assignment instructions, due dates, grades, and announcements will continue to be provided through Canvas. GitHub is used for managing and submitting source code.

## Your Course Repository

Each student is assigned a private GitHub repository for the course. Only you and the CS283 instructional staff have access to your repository.

You will use the same repository for the entire course.

Organize your work into a separate directory for each assignment, using the directory name specified in the assignment instructions. For example:

```text
your-repository/
├── P1/
├── P2/
├── P3/
└── ...
```

Assignment instructions will specify exactly what files and directory structure are expected.

## Getting Started

When your repository is created, GitHub will send an invitation to your GitHub account. You must accept this invitation before you can access the repository.

After accepting the invitation, clone your repository to your development environment:

```bash
git clone <your-repository-url>
```

You only need to clone the repository once.

## Working With Your Repository

Commit and push your work regularly while working on an assignment. A typical workflow is:

```bash
git status
git add .
git commit -m "Update P1"
git push
```

You can make as many commits and pushes as you want. Your repository is a working repository, so you can continue pushing corrections and improvements until your final submission.

## Submitting Your Work

For each assignment, submit **a single URL in Canvas** that links directly to that assignment's directory in your GitHub repository.

For example:

```text
https://github.com/SP-Class/<your-repository>/tree/main/P1
```

Do not upload a separate copy of your source code to Canvas. Your GitHub repository contains the actual submission; Canvas records the link to it.

Because this is a Git repository, you may continue committing and pushing changes until your final submission. After you have finished your work and submitted the URL to Canvas, **double-check these two things:**

1. **Verify your Canvas link.** Click the URL you submitted to Canvas and make sure it takes you directly to the correct assignment directory in your repository.

2. **Verify your final work on GitHub.** Look at the files on GitHub and make sure they contain the code, solution answers, and other work you actually intend to submit. In particular, make sure you have pushed your latest changes. Work that exists only on your local computer is **not** part of your submission.

Before considering an assignment complete, what you see on GitHub should be exactly what you intend the instructional staff to grade.

## Important

Your GitHub repository is the authoritative copy of the work you submit for this course. It is your responsibility to make sure that:

* Your work is in the correct assignment directory.
* All required files have been committed.
* Your latest commits have been pushed to GitHub.
* Your Canvas submission links to the correct assignment directory.
* The code and solution answers visible on GitHub are the versions you intend to submit.
* Your repository builds and runs as required by the assignment instructions.

Do not create a separate repository for each assignment.

## Getting Help

If you have problems accessing your repository, using Git, or pushing your work to GitHub, ask for help early. These tools are part of the development workflow for the course, and you are not expected to struggle with repository access or Git configuration issues on your own.
