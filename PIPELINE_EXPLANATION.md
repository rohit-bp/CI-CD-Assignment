# Pipeline Explanation

The pipeline executes in 2 steps.

## 1. Push to Branch

Checks if all 3 validations return True.

- index.html exists
- index.html isn't empty
- title tag exists in index.html

Once all 3 validations are completed and successful, the pipeline goes to the second step.

## 2. Deploy to GitHub Pages

The pipeline here checks if the previous step is completely validated or not. Then, it checks if the branch that was pushed to was 'main' or not.

- If the branch is not main, skip the deployment stage.
- If the branch is main, proceed with deploying the project to GitHub Pages

Once the pipeline enters the deployment phase, it does the following:

- Gives GitHub permission to deploy
- Downloads repository files
- Configures GitHub Pages
- Uploads website files
- Finally, deploy to GitHub Pages
