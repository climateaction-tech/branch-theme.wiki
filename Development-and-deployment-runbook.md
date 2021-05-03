Documentation on the key development and deployment processes for developers making changes to the code.

## Overview of making changes 

1. Make all changes in a separate local branch, do not work directly on master.
1. Branches should be pushed and tested on the staging server prior to merging into master.
1. Use GitHub Pull requests to manage merges.
1. Involve at least one other person in QAing your work and accepting the pull request (where realisitically practical to do so).
1. After successful QA, deploy the master branch to live.
1. If not deploying the latest commit to live, ensure the other developers are aware of this and why eg reverting a broken commit.

## Local development

Key steps (needs filling out)

1. Pull a backup from XX
2. Set-up site locally - recommended approaches are either a Vagrant box like Chassis, or a LAMP stack approach like MAMP
3. Set up git remotes to branch-theme repo - use remote called `origin` eg `git init`, `git remote add origin git@github.com:climateaction-tech/branch-theme.git`, `git fetch`

## Deployment overview

To deploy to either the staging or production servers you will need:

* A local git set-up as above
* To provide your SSH key to Jack who will add it to the server so you can be authenticated
* Git remotes set up for the branch-site repo, deployment happens from this repo, not from the branch-theme repo


## Deploying to staging

The staging site lives at [https://branch-staging.climateaction.tech/](https://branch-staging.climateaction.tech/).

### Deployment setup

To deploy:

1. Ensure you are in the

In your local set-up of the site you'll need to define a remote called `XX`, eg `git remote add staging XX`


## Fixing an accidental deployment

