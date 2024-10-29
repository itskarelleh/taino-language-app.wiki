The three main branches:

Main - Production. Deployed to the main domain.

Testing - Used for receiving PRs and testing changes in development.

Staging - Used when deploying a preview of everything from testing.

The only branches you should make making changes are testing and staging. You want to avoid adding major changes to the main branch to avoid pushing potential bugs to production as this branch is used for CI/CD with Netlify.