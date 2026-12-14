# Publishing Your Project

This guide is for every trainee publishing a project in the **khibra-trainees-projects** organization.

## 1. The repository

- Your trainer creates the project repository and adds you to it.
- Name it `<program>-<year>-<project-name>`, in lowercase letters with hyphens, for example `ai-web-2026-volunteer-app`.
- In the repository's **About** section, write one line describing the project, and add the link to the live version if there is one.

## 2. The README

It must include:

1. The project name and a one-line description of the idea.
2. One or more screenshots.
3. The technologies used.
4. How to run it locally, step by step.
5. The link to the live version, if there is one.
6. The team members and their GitHub accounts.
7. The program and cohort: "A project from the … program · Khibra 2026".

## 3. Day-to-day work

- Do not push directly to `main`. Work on a separate branch for each task, such as `feature/login-page`.
- Open a pull request for each task and complete its checklist.
- Write short, clear commit messages, such as `Add booking form validation`.
- Never commit passwords, API keys, or a `.env` file. Put placeholder values in `.env.example` instead.
- Do not commit `node_modules` or build output. Use a `.gitignore`.

## 4. Using AI

- AI tools are allowed and welcome, as long as you understand every line you merge and can explain it.
- Mention in the pull request description if the code was written with the help of an AI tool.
- Every merged change must pass the tests or a documented manual check.

## 5. Getting help

If you run into a problem, open an issue in your project repository using the matching template, or contact your trainer.
