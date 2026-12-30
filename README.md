# Assignment — From Code to Deployment

## 1. Assignment Overview

| Detail | Information |
| --- | --- |
| **Assignment Title** | From Code to Deployment |
| **Required Tools** | Git, GitHub, GitHub Actions, HTML5, CSS3 |
| **Cloud Account Required** | No |



**Website url:** https://abhishekmaher6699.github.io/CI-CD-Assignment/

**Fork url:** https://github.com/abhishekmaher6699/CI-CD-Assignment

## What i did:
- Created a .github/workflows/deploy.yml file that contains the workflow code.
- The flow runs on push on the main branch.
- It checks whether the file exists, if it is empty and if the `<title>` tag exists using Bash script in the yml file.
- Introduced intentional failures to see pipeline failure by removing the title tag
- Made a new version of the age (v1.1.0). Then reverted it back.
- Configured the github pages to work with github actions
- Deployed the web page!


# Successful Workflow

![Successful Workflow](./images/succesful_workflow.png)

# Failed Workflow

![Failed Workflow](./images/failed_Workflow.png)

# New Version Workflow

![New Version Workflow](./images/update.png)

# Rollback Demo

![Rollback Workflow](./images/revert.png)

![Rollback Flow](./images/rollback_flow.png)

# Live Website

![Live Website](./images/page.png)

### Learning Objectives

1. Git and GitHub.
2. Repository forking.
3. Branching and commits.
4. GitHub Actions.
5. Continuous Integration (CI).
6. Continuous Deployment (CD).
7. Automated validation.
8. Debugging pipeline failures using logs.
9. Deployment using GitHub Pages.
10. Rollback using `git revert`.
11. Pull Requests and code review.

### Repository Structure

```text
CI-CD-Assignment/
├── .github/
│   └── PULL_REQUEST_TEMPLATE.md
├── starter-project/
│   ├── index.html
│   └── style.css
├── .gitignore
└── README.md
```

> There is intentionally no `.github/workflows/deploy.yml` in this repository. You must create it yourself.

---

## 2. Problem Statement

Build a simple static personal introduction website and implement an automated CI/CD pipeline that validates the website and deploys it to GitHub Pages.

Your pipeline must block deployment whenever validation fails, and you must demonstrate both failure debugging and rollback using `git revert`.

---

## 3. Repository Workflow Requirements

- **Upstream repository:** `https://github.com/rohit-bp/CI-CD-Assignment.git`
- Do not push directly to the original repository; work in your own fork.
- Do your development on a feature branch before merging into your fork's `main` branch.
- Verify deployment from your fork's `main` branch.
- Submit your final work via a Pull Request from your fork's `main` branch to `rohit-bp/CI-CD-Assignment`'s `main` branch.

---

## 4. Website Requirements

Customize the files inside `starter-project/` (`index.html` and `style.css`) using pure HTML5 and CSS3 (no frameworks, JavaScript, or build tools).

Your website must include:

1. Your full name (and an HTML `<title>` element).
2. A short introduction.
3. Your skills or technologies.
4. A short personal or professional description.
5. A visible application version (e.g., `v1.0.0`).

Keep the website files inside `starter-project/`.

---

## 5. GitHub Actions & Deployment Requirements

Create your workflow at:

```text
.github/workflows/deploy.yml
```

### CI Validation Requirements

- Trigger automatically on `push`.
- Check that `starter-project/index.html` exists.
- Check that `starter-project/index.html` is not empty.
- Check that `starter-project/index.html` contains an HTML `<title>` element.
- Fail the workflow if any validation fails.


### CD Deployment Requirements

- Deploy to **GitHub Pages** using GitHub's official Pages actions.
- Configure minimal required GitHub Actions permissions.
- Depend on the validation job succeeding.
- Deploy **only** on pushes to the `main` branch.
- Never deploy if any validation fails.
- Configure your fork's repository settings so GitHub Actions and GitHub Pages (with **GitHub Actions** as the source) are enabled.

---

## 6. Failure Debugging Requirement

1. Intentionally introduce one validation failure (for example, removing the `<title>` element from `starter-project/index.html`).
2. Push the change so the pipeline runs and fails.
3. Inspect the GitHub Actions logs to identify the failure and confirm deployment did not run.
4. Capture a screenshot of the failed pipeline and logs.
5. Fix the issue, push the correction, and verify a successful run.

---

## 7. Rollback Requirement

1. Deploy an initial version of your website (e.g., `v1.0.0`).
2. Make a visible change (e.g., update to `v1.1.0`), push to `main`, and verify the new version is live.
3. Roll back that change using `git revert` and push the revert commit to `main`.
4. Verify that GitHub Actions automatically redeploys the previous version.
5. Capture evidence of the rollback.

---

## 8. Expected Deliverables

1. Your GitHub fork repository URL.
2. Your live GitHub Pages website URL.
3. Screenshot of a successful pipeline execution.
4. Screenshot of a failed pipeline execution (showing readable logs).
5. Screenshot of a successful deployment.
6. A short README update in your fork explaining your pipeline.
7. Evidence of rollback.

---

## 9. Submission Instructions

Submit your assignment by opening a Pull Request:

- **Source:** Your fork's `main` branch (`<your-username>/CI-CD-Assignment` → `main`)
- **Destination:** `rohit-bp/CI-CD-Assignment` → `main`

Fill out the Pull Request template completely and attach your screenshots/evidence.

Do **not** submit through Google Drive or email. All source code, workflow files, and documentation must be in your fork.
