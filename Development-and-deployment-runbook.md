Documentation on the key development and deployment processes for developers making changes to the code.

## Overview of making changes 

1. Make all changes in a separate local branch, do not work directly on `production`.
1. Branches should be tested on the staging server prior to deployment. Merging a branch into `staging` will auto-deploy to the STAGING enviroment.
1. Use GitHub pull requests to manage merges and approval.
1. Involve at least one other person in QAing your work and accepting the pull request (where realisitically practical to do so).
1. After successful QA, author of work completes merge into `production` which wil auto-deploy to LIVE environment.



## Contents
* [Repo overview](#repo-overview)
* [Deployment overview](#deployment-overview)
* [Local development](#local-development)
* [Deploying to staging](#deploying-to-staging)
* [Deploying to live](#deploying-to-live)
* [SSH access](#ssh-access)



***

## Repo overview

[branch-theme](https://github.com/climateaction-tech/branch-theme) is set-up like a standard WordPress theme repo. (Prior to May 2023, we had a more complex arrangement that involved a separate repo called `branch-site`, which held this repo as a submodule. That was overly complex for our needs so we've done away with it).



## Deployment overview

Deployment works through merging a branch in [branch-theme](https://github.com/climateaction-tech/branch-theme) to either the `staging` or `production` branch which triggers an auto-deployment process. As you might expect, the `staging` branch deploys to the STAGING environment, and `production` to the LIVE environment.


***


## Local development

Key steps (needs filling out)

1. Pull a backup from XX
1. Set-up site locally - recommended approaches are either a Vagrant box like Chassis, or a LAMP stack approach like MAMP, or [Flywheel](https://localwp.com/)
1. Initialise the [branch theme repo](https://github.com/climateaction-tech/branch-theme) in your `themes` directory using `git clone git@github.com:climateaction-tech/branch-theme.git`
1. When working on the theme, do work in feature branches and push those to the repo using `git push origin branch-name` for the first push, and subsequently `git push`

There are no task managers to setup (like gulp or grunt). File minification is handled by the server.

***

## Deploying to staging

The staging site is at [https://branch-staging.climateaction.tech/](https://branch-staging.climateaction.tech/).

### Deploy to staging

1. Complete work in a feature branch and push the work to remote.
1. Merge your branch to go into `staging`. When merging into `staging` it's not necessary for code review from someone else, but code review when merging into `production` is. More on deploying to live below. 
1. Merge the new work into the `staging` branch of the theme repo. This will trigger a github action which will deploy to the STAGING environment for you, just like magic.

Ocassionally we'll probably want to clean up the `staging` branch so it's an accurate reflection of what's on `production`. If doing this check with other devs on the team first to make sure you're not going to overwrite anything important.

You can refresh the `staging` branch using these git commands:

```
git checkout staging
git reset --hard production
git push --force origin staging
```

***


## Deploying to live

The live site is at [https://branch.climateaction.tech/](https://branch.climateaction.tech/).

There are two branches to be aware of: `main` and `production`.

`main` is the default branch, and the single source of truth about the code base. `production` is the deployed version of the code on LIVE.

The primary benefit of having a separate production branch is that multiple things can be merged to `main` before actually deploying them. If, for example, we had a series of updates in separate PRs that we wanted to merge for a new issue of the magazine, we can ensure these aren't deployed piecemeal. This approach also makes it easier to test such changes together in a local environment.

### Deploy to live

1. Complete work in a feature branch in the `branch-theme` repo and push the work.
1. Create a merge request for `main` and ask for code review from someone else. Code review is generally best practice, but for really tiny or super urgent fixes you can bypass this. Use your judgement.
1. Wait for feedback/comments and subsequent code review approval. The code reviewer is not usually the one to merge the changes in, this is usually best to be done by the author of the branch.
1. Complete merge into the `main` branch of the theme repo, and delete the feature branch.
1. Then merge `main` into the `production` branch. This merge will trigger a github action and auto-deploy to LIVE.


## SSH access

If you SSH public key has been added to the server, you can also use the `branch-dev` user account to SSH into the box. It doesn't have sudo privileges but allows you to see how things are configured.

`ssh branch-dev@branch.climateaction.tech `

