If you want to contribute to NuRadioMC, please provide your code addition in a new branch and make a pull request. We work with continuous integration, so you will immediately see, whether your code causes significant problems or changes existing results. This is of course no guarantee that every piece of code is correct.

The core team of developers will review your pull request as soon as possible and provide feedback. Once approved, you can merge your code into the develop branch and delete the feature branch. Allow for at least 24h review time between the last change (commit) and the merge even if the pull request was approved quickly to allow for additional comments or concerns. Before merging the pull request, document the relevant changes in “changelog.txt”. We use this information for our releases.

We loosely follow the git flow model. A detailed tutorial is given here: https://jeffkreeftmeijer.com/git-flow/
A short summary is provided below.

 * The `master` branch is reserved for stable releases. A user can always check out `master` to get the latest stable version of NuRadioMC. 
 * All development happens on the `develop` branch. All feature branches will be merged (after review) into `develop`. Make sure to specify that you want to merge into `develop` when creating a new pull request on github. 
* We allow for hotfixes. These branches will be merged both into `develop` as well as into `master` where also a new tag and release is made. 

### installation of git flow extension
on MacOS do `brew install git-flow-avh`

### Example of a feature workflow

### Example of a hotfix workflow
 * start a hotfix with `git flow hotfix start downsample-sim-channels`
 * bump up the version number by one, e.g. from `1.2.1` to `1.2.2`. (in `NuRadioMC/__init__.py`)
 * commit your fixes as usual
 * create a pull request on github as usual and await approval
 * finish hotfix with `git flow hotfix finish 'downsample-sim-channels'`
 * push all local changes and tags via
```bash
git push
git checkout master
git push
git push origin --tags
```
