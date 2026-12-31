# Assignment: From Code to Deployment

## 1. Introduction

The main objective of this assignment was to understand how software developers use Git, GitHub, GitHub Actions, and GitHub Pages to manage code and deploy websites.

As part of this assignment, I created a personal introduction website and implemented a CI/CD pipeline to validate and deploy it automatically.

## 2. Repository Setup

First, I visited the original assignment repository:

https://github.com/rohit-bp/CI-CD-Assignment

I created my own fork of the repository so that I could work independently without making changes directly to the original repository.

My fork:
https://github.com/harshadaa994/CI-CD-Assignment

I cloned my fork to my local system and opened the project using Terminal.

```bash
git clone https://github.com/harshadaa994/CI-CD-Assignment.git
cd CI-CD-Assignment
```

## 3. Understanding Git and Branching

I learned how Git helps developers track changes and manage different versions of a project.

I created a separate branch for developing my personal website:

```bash
git switch -c feature-personal-website
```

I made my changes on this branch instead of directly working on `main`.

After completing the website, I added and committed my changes:

```bash
git add .
git commit -m "Customized personal introduction website"
```

I pushed the branch to GitHub:

```bash
git push -u origin feature-personal-website
```

I then created a Pull Request from my feature branch to my fork's `main` branch. After reviewing the changes, I merged the Pull Request.

## 4. Creating the Personal Website

I customized the files inside the `starter-project` folder:

- `index.html`
- `style.css`

The website contains:
- My name and introduction.
- Educational background.
- Technical skills.
- Professional interests.
- A short description about myself.
- Application version information.

I used HTML5 to structure the website and CSS3 to style it.

## 5. Creating the GitHub Actions Workflow

The assignment required creating a workflow because the original repository did not contain one.

I created the following file:

`.github/workflows/deploy.yml`

This workflow automates the validation and deployment process.

### Validations implemented

I added three checks:

**1. Check whether the HTML file exists**

```bash
test -f starter-project/index.html
```

**2. Check whether the HTML file is empty**

```bash
test -s starter-project/index.html
```

**3. Check whether the HTML title exists**

```bash
grep -Eiq '<title[^>]*>.*</title>' starter-project/index.html
```

If any of these checks fail, the validation job fails.

### Deployment configuration

After successful validation, the workflow uses the official GitHub Pages actions:

- `actions/checkout`
- `actions/configure-pages`
- `actions/upload-pages-artifact`
- `actions/deploy-pages`

The deployment job depends on the validation job. It runs only when the changes are pushed to the `main` branch and validation succeeds.

## 6. Testing the Workflow

After completing the workflow, I pushed my changes to GitHub and checked the Actions tab.

I verified that the workflow executed successfully.

I also performed a failure test to understand how GitHub Actions handles errors.

### Failure testing steps

1. Created a separate branch named `failure-test`.
2. Temporarily removed the HTML title from `index.html`.
3. Pushed the changes to GitHub.
4. Opened the Actions tab and checked the failed workflow.
5. Opened the validation logs to identify the error.
6. Restored the HTML title.
7. Pushed the corrected changes.
8. Verified that the validation passed again.

The deployment job was skipped during the failure test because it was configured to deploy only from `main`.

I also captured screenshots of the successful and failed workflow runs.

## 7. Deploying the Website

I enabled GitHub Pages in my repository settings and selected GitHub Actions as the deployment source.

After merging the feature branch into `main`, GitHub Actions automatically executed the workflow.

The validation job passed, followed by the deployment job.

My website became available at:

https://harshadaa994.github.io/CI-CD-Assignment/

I checked the live website to make sure it displayed the correct information.

## 8. Version Update

To understand how software releases work, I updated the application version from `v1.0.0` to `v1.1.0`.

I created a separate branch:

```bash
git switch -c version-1.1.0
```

I changed the version in the website's version badge and footer.

Then I committed and pushed the changes:

```bash
git add starter-project/index.html
git commit -m "Updated website version to v1.1.0"
git push -u origin version-1.1.0
```

I created a Pull Request to merge the changes into `main`.

After merging, GitHub Actions successfully deployed the v1.1.0 version.

I verified the updated version on my live website.

## 9. Rollback Using Git Revert

The next task was to understand how to restore an earlier version of a website.

For this, I used the `git revert` command.

First, I updated my local `main` branch:

```bash
git switch main
git pull --ff-only origin main
```

Then I created a rollback branch:

```bash
git switch -c rollback-v1.1.0
```

I identified the v1.1.0 release commit and reverted it:

```bash
git revert 6efbb4a
```

Git created a new commit that reversed the version changes and restored the website to v1.0.0.

I verified the version and pushed the rollback branch:

```bash
git push -u origin rollback-v1.1.0
```

I created a Pull Request from the rollback branch to `main` and merged it.

This triggered GitHub Actions again, allowing the previous version to be deployed.

## 10. Screenshots and Evidence

The following screenshots were captured during the assignment:

1. Successful GitHub Actions pipeline.
2. Failed validation pipeline.
3. Validation error logs.
4. Successful GitHub Pages deployment.
5. Rollback commit and deployment.

## 11. Final Project Links

**Original Repository:**

https://github.com/rohit-bp/CI-CD-Assignment

**My Forked Repository:**

https://github.com/harshadaa994/CI-CD-Assignment

**Live Website:**

https://harshadaa994.github.io/CI-CD-Assignment/

**GitHub Actions:**

https://github.com/harshadaa994/CI-CD-Assignment/actions

## 12. What I Learned

While completing this assignment, I learned how to:

- Fork and clone a GitHub repository.
- Create branches and manage commits.
- Work with Pull Requests and merge changes.
- Create a GitHub Actions workflow using YAML.
- Perform automated HTML validations.
- Understand Continuous Integration and Continuous Deployment.
- Deploy a website using GitHub Pages.
- Identify and fix workflow failures using logs.
- Update application versions.
- Roll back changes using `git revert`.

## 13. Conclusion

This assignment gave me practical experience with Git, GitHub, and CI/CD.

I understood how developers work on separate branches, review code using Pull Requests, validate changes automatically, and deploy applications.

I also learned the importance of testing, debugging, and rollback in maintaining a stable application.

Overall, this assignment helped me understand how code moves from development to deployment in a real-world software development process.