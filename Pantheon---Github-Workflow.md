# Introduction

We use [Pantheon](https://www.getpantheon.com/), Github and [hubdrop](http://hubdrop.io) in our workflow. 

In addition to the Dev/Test/Live instances on Pantheon, we also have the added bonus of [multi-dev](https://www.getpantheon.com/multidev), thanks to Pantheon's support of NYC Camp!

Github is used to make our workflow more transparent and allow for more detailed commenting/code review on GitHub.

And thanks to @jonpugh, we also have [hubdrop](http://thinkdrop.net/blog-entry/february-26-2014-902am/introducing-hubdropio-bridging-gap-between-drupalorg-and-github) setup to provide the bridge between  merges on upstream/master on github to pantheon/master.

## Pantheon + Github Workflow

All code for the site comes from the GitHub Repository located at https://github.com/NYC-Camp/website. All work must be done from *Forks of this GitHub* repository. Do not clone the Pantheon repo, or commit and push to the Pantheon repo.

This code is continuously mirrored to Pantheon with http://hubdrop.io, managed by @jonpugh. Changes pushed to the GitHub Repo will be pushed to Pantheon at most 4 minutes later.

You must first Fork this repo before continuing forward. Please see: [[Setting up your Local Dev Environment|Setting-up-your-Local-Dev-Environment]] and/or [[Vagrant setup|Vagrant-setup]] to get started.

### Git Workflow: Pull Request (PR) and Code Reviews

**Step 1:** Fetch upstream changes

    git checkout master  
    git fetch origin
    git fetch upstream
    git merge upstream/master

**Step 2:** Create a new branch within your fork off of `master`.

    git checkout -b YOUR_FEATURE_BRANCH_NAME

**Step 3:** Once you’ve completed work on your fork and are ready to contribute it back, add a Pull Request on GitHub in order to have another team member review your code. First push your "feature" branch to your forked repo. Github has recently added a green colored “Compare & pull request” button on your repository's web page, which makes things simpler.

    git push origin YOUR_FEATURE_BRANCH_NAME

1. Go to: https://github.com/YOUR_GITHUB_USERNAME/nyccamp2014
2. You should see your newly pushed branch and the “Compare & pull request” button. Go ahead and click that.
3. Notice on the next screen that the pull request is automatically set up between NYC-Camp:master ... YOUR_GITHUB_USERNAME:master.
4. Tag others in your PR on Github for code review by using ('@' + github handle) and/or email team@nyccamp.org after you click the Send pull request button.
5. Click the Send pull request button

If on the next screen, you see: `This pull request can be automatically merged` and a “Merge pull request” button, **DO NOT** click that button. 

That would defeat the whole purpose of peer review. A team member will merge your pull request after it has been reviewed. You **MUST** have someone other than _yourself_ review your PR/code, and once approved, they will merge your PR into the main NYC-Camp/website repo.

**Step 4:** When you submit a PR, please check in the channel and watch for comment notifications from Github and/or the channel.

**Step 5:** Assuming your work on your fork is both code perfect and user experience perfect, you are done with the fork and can, your time permitting, go on to a new feature and a new feature branch.

**Step 6:** If you receive feedback on your PR, you can update it by simply pushing new commits to your feature branch on your forked repo. Your new commits will be added to your PR.

**Step 7:** Once merged, your branch may be deleted

### Deploy to Test, then Live

After the merge, the code will make its way to the Pantheon dev site automatically via hubdrop. A QA team member will review all of the new changes on Dev, and once approved, will deploy the changes to Test to ensure it works with the latest Live database.

Once test is reviewed and all is well, the QA team member will deploy those commits to live and update the corresponding (if available) issue.
