The backend is the source of Django application that forms the backend of the stack.
The by-product of a backend build is a container image pushed to Docker hub.
The backend is the `FROM` image used by the stack.

## Building stacks for staging deployments
Whenever the `staging` branch of the backend is built it triggers a build of the stack,
producing a stack image labelled `latest`. These `latest` images are manually
deployed to the designated Kubernetes namespace using a production cluster AWX
Job Template.

These "`latest`" stack are convenient for quickly testing the current development code
but a stack that is expected to be promoted to production the developer needs to
make sure the stack is based on a fixed copy of the backend and frontend.
This is accomplished by applying a tag to the backend (or frontend) `staging` branch.

So, if you are testing code for a new release to production: -

- Your feature should have already been merged onto the corresponding `staging` branch
  for the repository that is changing, having passed through the appropriate integration
  branch for unit/functional testing.
- Tag (or create Release from) the correspondign `staging` branch
  - The tag (applied to the `staging` branch) should be a non-production-grade tag,
    e.g. `1.0.0-beta.1` or `1.0.1-rc.2`
  but *NOT* a tag like `1.0.0`

Tagging your repository's `staging` branch will trigger a build of the stack using
your tag and it will be visible through the versioning display of the UI.

It is this tack image (built from tagged references to the `backend` and `frontend`)
that you should be testing if you anticipate creating a production image.

## Building stacks for production deployment
When a stack built as described above is considered suitable for production a new stack
should be built from tags made on the `production` branches of the underlying repositories.

For example, if you have made changes to the backend (using the tag `1.0.0-rc.1` on the
backend `staging` branch: -

- Merge the backend `staging` branch to the backend `production` branch
  (no stack will be built from build activity on production branches)
- When the new build is complete create a **release** or **tag** the `production`
  branch, this time with the corresponding production tag, e.g. `1.0.0`.
  Again, no stack will be built

When the build is complete...

- Edit the stack repository's `.github/workflows/build-main.yaml` workflow file
  and replace the existing tag variable's value with the tag just created.
  There's a variable for the backend tag (`BE_IMAGE_TAG`) and a variable
  for the frontend tag (`FE_BRANCH`)
- Commit the workflow file 
- Create a new **Release** in the stack repository, i.e. `1.0.0`

The corresponding GitHub Action will ensure the new production build
will be automatically deployed to the cluster.

## Why?
All this sounds complicated. Why do we need to go to so much trouble?

For an independent appraisal of the process see Vincent Driessen's
[GitFlow] article.

But, in summary...

1. Prior to this we were building production stacks from frontend branches
   and backend latest images. This is error-prone. Between the time taken
   to decide to create a production image and actually creating one
   a new backend `latests` stack could have been pushed or the frontend's
   branch could have changed.
2. By using tags from backend and frontend...
   1. We create a much more reliable and repeatable build process
   2. We have a clear reference to the underlying code for defect tracking
3. By using a `staging` branch in the backend and frontend we are able
   to safely collect all the changes for the next release separately
   from the existing production branch
   1. This allows us to make hot-fixes directly on or on branches
      created from the current production branch without the risk
      of olluting the production release with lots of other changes
      which are now confined to the `staging` branch
4. By using multiple "integration branches" (i.e. `1.0` and `1.1`),
   created from the staging branch, we are able to work on features
   that are scheduled for different production releases simultaneously

> A little bit of extra work for increased reliability and traceability

---

[gitflow]: https://nvie.com/posts/a-successful-git-branching-model/
