First forked the repository, cloned it and made a branch in the the forked repository. 

Pipline: 
1. index-exists.yml 
    - Events that trigger it - push, pr, workflow_dispatch
    - Checks if index.html exists
    - actions/checkout@v4 helps github's runner see our repository files. In our case runner is ubuntu (by downloading files of the runner)


2. index-checks.yml
    - Events that trigger it - push, pr, workflow_dispatch
    - Checks if index.html is empty
    - Checks if index.html contains <label> tag

3. deploy.yml
    - Events that trigger it - the index-checks.yml workflow
    - Deploys successfully if index-checks.yml is successfull
    - It reads the repository, publishes the pages on github pages and verifies id with it. 
    - Waits for the first deployment to complete and then the second one happens.
    - needs: clause causes deploy to wait for the check: to finish, and if it fails- the deployment is skipped. 
    - If condition is fullfilled, then:
        - actions/checkout@4 - helps runner read files
        - actions/configure-pages@v5 - sets up github pages env
        - actions/upload-pages-artifact@v3 - packages everything inside   started-project/ into a deployable format
        - actions/deploy-pages@v4 - publishes the files live online on our repo link
