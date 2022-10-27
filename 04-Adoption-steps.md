A prototype system has been prepared in forks for the Backend, Frontend and Stack repositories. Once approved the following steps wil be required to allow the policy to be followed in the original XChem repositories, which will be disruptive until complete (i.e. once started, don't stop): -

The following steps should probably take 1 to 2 hours.

> **NOTE:** We will need the help of someone with ownership of the XChem repos to accomplish the steps. Creating branches, secrets and protection will be limited to someone with privilege

## xchem/fragalysis-backend
1. Create a new `production` branch from `master` **[TODO]**
2. Issue a PR from `alanbchristie/fragalysis-backend/<something>` to the new `production` **[TODO]**
3. Create a `staging` branch from `production` **[TODO]**
4. Issue a PR from `alanbchristie/fragalysis-backend/staging` to the new `staging` **[TODO]**
5. Set new production branch to `protected` **[TODO]**
6. Set new `staging` branch to `default` and `protected` **[TODO]**
7. Delete the old `master` **[TODO]**

## xchem/fragalysis-frontend
1. Create a new `production` branch from **[DONE]**
2. Issue a PR from `alanbchristie/fragalysis-frontend/production` to the new `production` **[DONE]**
3. Create a `staging` branch from `production` **[TODO]**
4. Set new production branch to `protected`
5. Set new `staging` branch to `default` and `protected`
6. Delete the old `master`

## xchem/fragalysis-stack
1. It's not clear the **stack** repo branches need to change. There is one `master` branch but the stack repo contains nothing of significance other than the Dockerfile that is used to compile the image from a suitable backend tag and frontend branch. All we need here is pull the changes from `alanbchristie/fragalysis-stack` **[TODO]**

## informaticsmatters/dls-fragalysis-stack-kubernetes
1. Document the process by moving the wiki content to the kubernetes repo **[TODO]**

# Testing
We should test the end-to-end deployment process: -

1. Ensure automated deployment to staging works **[TODO]**
2. Ensure automated deployment to production works (using a tagged backend and frontend) **[TODO]**

# Clean-up
Someone really needs to clean up the branches in the repos, there are a lot! **[TODO]**

- BE has **95** (!) branches
- FE has **18** branches
- Stack has **13** branches