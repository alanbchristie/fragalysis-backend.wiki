The backend is the source of Django application that forms the backend of the stack.
The by-product of a backend build is a container image pushed to Docker hub.
The backend is the `FROM` image used by the stack.

## Building stacks for staging deployments
Whenever the `staging` branch of the backend is built it triggers a build of the stack,
producing a stack image labelled `latest`. These `latest` images are manually
deployed to the designated Kubernetes namespace using a production cluster AWX
Job Template.

Stacks deployed to staging are then tested to determine their suitability for production.


## Building stacks for production deployment
When a stack is considered suitable for production a new build should be instigated
using tagged references to the underlying backend and frontend repositories that
formed the stack that was tested. Ideally, staging stacks destined for production should be
based on backend and frontend repositories using a tag (rather than a branch or latest).

When a staging stack is considered suitable for deployment to production...