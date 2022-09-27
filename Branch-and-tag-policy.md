# Branches, tags and builds
There are two permanent (protected) branches in the backend repository. A **staging** branch and a **production** branch.
You will also find one or more **integration** branches, used to *integrate* the features for an active major/minor release.
If code for 1.0 and 1.1 is being actively developed you can expect to find a `1.0` and `1.1` **integration** branches.
Developers implement features (or fix bugs) on **feature** branches.

Actions result in new container images for all branches: -

- For every commit to a **feature**/**integration** branch (tagged using the branch name slug, i.e. `1-0`)
- For every commit to the `staging` branch (tagged using `latest`)
- For every non-production tag/release on the `staging` branch
- For every production tag/release on the `production` branch

Summarised in the diagram below: -

![fragalysus-branch-topology 001](https://user-images.githubusercontent.com/29806285/192547405-b2ababcc-fcfd-4631-a816-f0320209fb1a.png)

# Automated stack builds
For every change to either the `staging` or `production` branch on the backend (or frontend),
a GitHub workflow Action triggers a build of the stack image (in its repository) using the
image just built in the backend.

Stack images built this way are launched by a user running a suitable AWX Ansible Job Template.

As illustrated in the diagram below: -

![fragalysus-branch-topology 004](https://user-images.githubusercontent.com/29806285/192547344-735a4adc-a2e1-4217-8f7d-4ce4b8cc2d9a.png)

# Control variables
For all this to work the backend repository needs access to a number of control
variables defined either as a GitHub Repository (or Organisational) **Secret** or
as part of a GitHub **Environment**.

> Refer to the `build staging` workflow for details of the expected variables and their
  expected origin (**Secret** or **Environment**).

To trigger a downstream build of the stack for example you will need to define the following
**Secrets**: -

- `TRIGGER_DOWNSTREAM` (set to "yes")
- `STACK_USER` (A GitHub user account that build the stack)
- `STACK_USER_TOKEN` (A suitable "personal access token" for thew stack user account)
