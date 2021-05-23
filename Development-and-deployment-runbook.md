Documentation on the key development and deployment processes for developers making changes to the code.

## Overview of making changes 

1. Make all changes in a separate local branch, do not work directly on master.
1. Branches should be pushed and tested on the staging server prior to merging into master.
1. Use GitHub pull requests to manage merges and approval.
1. Involve at least one other person in QAing your work and accepting the pull request (where realisitically practical to do so).
1. After successful QA, complete merge and deploy [branch-site](https://github.com/climateaction-tech/branch-site) master branch to live.
1. If not deploying the latest commit to live, ensure the other developers are aware of this and why eg reverting a broken commit.


Contents
* [Local development](#local-development)
* [Deployment overview](#deployment-overview)
* [Deploying to staging](#deploying-to-staging)
* [Deploying to live](#deploying-to-live)



***


## Local development

Key steps (needs filling out)

1. Pull a backup from XX
2. Set-up site locally - recommended approaches are either a Vagrant box like Chassis, or a LAMP stack approach like MAMP
3. Set up a git remote for [branch-theme](https://github.com/climateaction-tech/branch-site) - use remote called `origin` eg `git init`, `git remote add origin git@github.com:climateaction-tech/branch-theme.git`, `git fetch`
4. Do work in feature branches and push those to the repo using `git push origin branch-name` for the first push, and subsequently `git push`

There are no task managers to setup (like gulp or grunt). File minification is handled by the server.

There are further instructions on the theme set-up inside the [theme's readme file](https://github.com/climateaction-tech/branch-site)

***


## Deployment overview

Deployment works through pushing a branch in [branch-site](https://github.com/climateaction-tech/branch-site) to either the staging or production servers.

[Branch-site](https://github.com/climateaction-tech/branch-site) contains [branch-theme](https://github.com/climateaction-tech/branch-site) as a submodule. This means you only need deploy via [branch-site](https://github.com/climateaction-tech/branch-site). This is helpful as it prevents accidental deployment when developing in [branch-theme](https://github.com/climateaction-tech/branch-site) (we've all been there!). We will deliberately not set-up deployment from [branch-theme](https://github.com/climateaction-tech/branch-site) to ensure this safeguard.

To deploy to either the staging or production servers you will need:

* A local git set-up as above
* To provide your SSH key to Jack who will add it to the server so you can be authenticated - all non-admin users use the `branch-dev` user to SSH in
* [Git remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes) set up for [branch-site](https://github.com/climateaction-tech/branch-site) to connect to either the production or staging server eg
   * origin
   * staging
   * production





***



## Deploying to staging

The staging site is at [https://branch-staging.climateaction.tech/](https://branch-staging.climateaction.tech/).


### Deployment setup

1. Ensure you have your local development site already set up
1. Ensure Jack has added your public SSH key to the server
1. Clone [branch-site](https://github.com/climateaction-tech/branch-site) repo on your local machine `git clone git@github.com:climateaction-tech/branch-site.git`
1. `cd` into your new repo
1. Create a remote for the staging site using `git remote add staging ssh://branch-dev@branch.climateaction.tech/var/repo/branch-site-staging.git`

### Deploy to staging
1. Push branches from the terminal using `git push staging branch-name` or `git push staging master` - take care to push the right branch.



***


## Deploying to live

The live site is at [https://branch.climateaction.tech/](https://branch.climateaction.tech/).

### Deployment set-up

1. Ensure you have your local development site already setup.
1. If you haven't already done this for staging deployment, initalise [branch-site](https://github.com/climateaction-tech/branch-site) connection
1. Create a remote for the live site using `git remote add production ssh://branch-dev@branch.climateaction.tech/var/repo/branch-site.git`

### Deploy to live
1. Push branches from the terminal using `git push production master` - take care to push the right branch, 99% of the time this will only the master branch.


## SSH access

If you SSH public key has been added to the server, you can also use the `branch-dev` user account to SSH into the box. It doesn't have sudo privileges but allows you to see how things are configured.

`ssh branch-dev@branch.climateaction.tech `

