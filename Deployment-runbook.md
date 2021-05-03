Documentation on the key deployment processes and commands for making changes live on the site.

## Overview of making changes 

1. Make all changes in a separate branch, do not work directly on master.
1. Branches should be pushed and tested on the staging server prior to merging into master.
1. Pull requests through GitHub should be used to manage merges.
1. Involve at least one other person in QAing your work and accepting the pull request (where realisitically practical to do so).
1. Deploy the master branch to live.
1. If not deploying the latest commit to live, ensure the other developers are aware of this and why eg reverting a broken commit.


## Authentication

Jack will need to add your SSH key to the server so you can deploy to production and staging.

## Deploying to staging

The staging site lives at [https://branch-staging.climateaction.tech/](https://branch-staging.climateaction.tech/)