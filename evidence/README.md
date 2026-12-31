# CI/CD Assignment – Evidence & Screenshots

This folder contains screenshots documenting the implementation, testing, execution, deployment, and rollback of the **From Code to Deployment** assignment.

The project uses Git, GitHub, GitHub Actions, and GitHub Pages to implement an automated CI/CD pipeline for a static personal portfolio website.

## 1. Successful CI/CD Pipeline

The workflow successfully validates the website and deploys it to GitHub Pages.

The validation job checks:
- Whether `starter-project/index.html` exists.
- Whether the HTML file is not empty.
- Whether the HTML file contains a `<title>` element.

The deployment job runs only after successful validation and only on pushes to the `main` branch.

![Successful Pipeline](successful_pipeline.png)

## 2. CI Validation Failure

To test the pipeline's validation mechanism, the `<title>` element was intentionally removed from `starter-project/index.html`.

The GitHub Actions workflow detected the missing title and failed the validation job. As expected, the deployment job was skipped.

This demonstrates that the pipeline prevents invalid website code from being deployed.

![Failed Pipeline](failed_pipeline.png)

### Failure Logs

The GitHub Actions logs were inspected to identify the cause of the failure.

The checks for file existence and non-empty content passed, but the title validation step failed because the HTML `<title>` element was missing.

The error message confirmed that the validation command completed with exit code 1.

![Failure Logs](failure_logs.png)

## 3. Successful Deployment

After restoring the missing `<title>` element, the validation job passed and the deployment completed successfully.

The website was published using GitHub Pages.

![Successful Deployment](successful_deployment.png)

**Live Website:** https://vaishnavilande123.github.io/CI-CD-Assignment/

## 4. Version Update

The website version was updated from `v1.0.0` to `v1.1.0` and pushed to the `main` branch.

The CI/CD pipeline executed successfully and deployed the updated version.

![Version 1.1.0](version_1.1.0.png)

## 5. Rollback Using Git Revert

To demonstrate rollback, the following Git command was used:

```bash
git revert 9d9b2d3
```

This created a new commit that reversed the changes introduced in the version update commit while preserving the Git commit history.

After pushing the revert commit to `main`, GitHub Actions automatically ran the pipeline again and redeployed the previous website version.

![Rollback Pipeline](rollback_pipeline.png)

![Rollback Website](rollback_website.png)

## 6. Conclusion

The assignment successfully demonstrates:

- Git branching, commits, and version control.
- Automated CI validation using GitHub Actions.
- Deployment to GitHub Pages.
- Prevention of deployment when validation fails.
- Debugging workflow failures using GitHub Actions logs.
- Version rollback using `git revert`.
- Automatic redeployment after rollback.

**Result:** The CI/CD pipeline successfully validates, deploys, and rolls back the static website.