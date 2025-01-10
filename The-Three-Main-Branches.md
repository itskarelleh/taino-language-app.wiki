The three main branches:

Main - Production. Deployed to the main domain.

Testing - Used for receiving PRs and testing changes in development.

Staging - Used when deploying a preview of everything from testing.

The only branches you should make changes to and add PRs(pull requests) to are testing and staging. The testing and staging are clear of bugs, then push those changes to the main. 