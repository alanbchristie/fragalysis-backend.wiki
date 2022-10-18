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
