Documentation on the key development and deployment processes for developers making changes to the code.

## Overview of making changes 

1. Make all changes in a separate local branch, do not work directly on master.
1. Branches should be pushed and tested on the staging server prior to merging into master.
1. Use GitHub pull requests to manage merges and approval.
1. Involve at least one other person in QAing your work and accepting the pull request (where realisitically practical to do so).
1. After successful QA, complete merge and deploy [branch-site](https://github.com/climateaction-tech/branch-site) master branch to live - there are a few xtra steps here as we're working with git submodules.
1. If not deploying the latest commit to live, ensure the other developers are aware of this and why eg reverting a broken commit.


## Contents
* [Repo overview](#repo-overview)
* [Deployment overview](#deployment-overview)
* [Local development](#local-development)
* [Deploying to staging](#deploying-to-staging)
* [Deploying to live](#deploying-to-live)
* [SSH access](#ssh-access)



***

## Repo overview

[Branch-site](https://github.com/climateaction-tech/branch-site) contains [branch-theme](https://github.com/climateaction-tech/branch-site) as a submodule. The repo has been set-up in this way to allow for additional external code to be integrated in the future.

Typically we will deploy via [branch-site](https://github.com/climateaction-tech/branch-site). This is helpful as it prevents accidental deployment when developing in [branch-theme](https://github.com/climateaction-tech/branch-site) (we've all been there!). We will deliberately not set-up deployment from [branch-theme](https://github.com/climateaction-tech/branch-site) to ensure this safeguard.

There is some additional set-up to get the submodule working initially and a few extra steps when deploying. Once submodules are properly initialized and updated within a parent repository they can be utilized exactly like stand-alone repositories. This means that submodules have their own branches and history. [Atlassian guide to submodules](https://www.atlassian.com/git/tutorials/git-submodule) for a brief intro.





## Deployment overview

Deployment works through pushing a branch in [branch-site](https://github.com/climateaction-tech/branch-site) to either the staging or production servers.

To deploy to either the staging or production servers you will need:

* A local git set-up as above
* To provide your SSH key to Jack who will add it to the server so you can be authenticated - all non-admin users use the `branch-dev` user to SSH in
* [Git remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes) set up for [branch-site](https://github.com/climateaction-tech/branch-site) to connect to either the production or staging server eg
   * origin
   * staging
   * production


***


## Local development

Key steps (needs filling out)

1. Pull a backup from XX
1. Set-up site locally - recommended approaches are either a Vagrant box like Chassis, or a LAMP stack approach like MAMP, or [Flywheel](https://localwp.com/)
1. Initialise the [branch site repo](https://github.com/climateaction-tech/branch-site) in your `wp-content` folder using `git clone git@github.com:climateaction-tech/branch-site.git`
1. To pull down the files inside the submodule, in this case the theme files, from the branch-site root directory, run `git submodule init` then `git submodule update`
1. Now you wil have two separate git repos inside of each other, branch-theme (the submodule) is inside branch-site. Once submodules are properly initialized and updated within a parent repository they can be utilized exactly like stand-alone repositories.
1. When working on the theme, do work in feature branches and push those to the repo using `git push origin branch-name` for the first push, and subsequently `git push`

There are no task managers to setup (like gulp or grunt). File minification is handled by the server.

There are further instructions on the theme set-up inside the [theme's readme file](https://github.com/climateaction-tech/branch-site)

***

## Deploying to staging

The staging site is at [https://branch-staging.climateaction.tech/](https://branch-staging.climateaction.tech/).


### Deployment setup

1. Ensure you have your local development site already set up as per the [Local development instructions](#local-development)
1. Ensure Jack has added your public SSH key to the server
1. `cd` into the root directory of the branch-site directory
1. Create a remote for the staging site using `git remote add staging ssh://branch-dev@branch.climateaction.tech/var/repo/branch-site-staging.git`


### Deploy to staging

1. Complete work in a feature branch in the `branch-theme` repo and push the work.
1. Create a merge request if code review is required.
1. Merge the new work into the `master` branch of the theme repo, and delete the feature branch.
1. Now you need to let the `branch-site` repo know of the changes in the `branch-theme` submodule.
1. `cd` into the root directory of the branch-site directory.
1. Run `git status` and you will see that the submodule has been modified.
1. Run `git add .` to stage the changes, and commit `git commit -m "Modified theme files" (please use a more description commit message though!).
1. Run `git push origin master` to push your changes to the central repo.
1. Now deploy to the staging server `git push staging master` - take care to push the right branch, although it is very unlikely we'll be puhing anything other than the mater branch to staging.



***


## Deploying to live

The live site is at [https://branch.climateaction.tech/](https://branch.climateaction.tech/).

### Deployment set-up

1. Ensure you have your local development site already set up as per the [Local development instructions](#local-development)
1. Ensure Jack has added your public SSH key to the server
1. `cd` into the root directory of the branch-site directory
1. Create a remote for the staging site using `git remote add production ssh://branch-dev@branch.climateaction.tech/var/repo/branch-site.git`


### Deploy to live

1. Complete work in a feature branch in the `branch-theme` repo and push the work.
1. Create a merge request if code review is required.
1. Merge the new work into the `master` branch of the theme repo, and delete the feature branch.
1. Pull down your changes to the master branch using `git pull`.
1. Now you need to let the `branch-site` repo know of the changes in the `branch-theme` submodule.
1. `cd` into the root directory of the branch-site directory.
1. Run `git status` and you will see that the submodule has been modified. If you don't see changes, make sure you have run `git pull` on the theme's master branch.
1. Run `git add .` to stage the changes, and commit `git commit -m "Modified theme files"` (please use a more description commit message though!).
1. Run `git push origin master` to push your changes to the central repo.
1. Now deploy to the staging server `git push production master` - take care to push the right branch, although it is very unlikely we'll be pushing anything other than the master branch.


## SSH access

If you SSH public key has been added to the server, you can also use the `branch-dev` user account to SSH into the box. It doesn't have sudo privileges but allows you to see how things are configured.

`ssh branch-dev@branch.climateaction.tech `

