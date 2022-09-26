There are two permanent (protected) branches. A **staging** branch and a **production** branch.
You will also find one or more **integration** branches, used to *integrate* the features for an active major/minor release.
If code for 1.0 and 1.1 is being actively developed you can expect to find a `1.0` and `1.1` **integration** branches.
Developers implement features (or fix bugs) on **feature** branches.

Actions result in new container images for all branches: -

- For every commit to a **feature**/**integration** branch (tagged using the branch name slug, i.e. `1-0`)
- For every commit to the `staging` branch (tagged using `latest`)
- For every non-production tag/release on the `staging` branch
- For every production tag/release on the `production` branch

Summarised in the diagram below: -

![fragalysus-branch-topology 001](https://user-images.githubusercontent.com/29806285/192340003-332deffb-e521-4b7c-9e01-74df4647eeb5.png)

