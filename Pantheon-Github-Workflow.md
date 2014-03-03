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

**Step 1:** Fork the `NYC-camp/website` repository.

 - Visit [https://github.com/NYC-Camp/website](https://github.com/NYC-Camp/website).
 - Click the "Fork" button at the top right of the page.
 - If you belong to any GitHub organizations, you will be asked which one to fork it to. Choose your own account.

**Step 2:** Clone your fork to your local machine, and create a new branch from `master`.

  This assumes you have Git installed. A branch will keep your changes grouped together and allow you to work on multiple pull requests at once.  Pick a short and descriptive name like `your-initial-my-feature`.  Push this branch now and set the upstream so that subsequent `git push` calls know where to go.

  ````sh
  $ git clone github@github.com:YOURUSERNAME/website.git
  $ git checkout -b your-initial-my-feature
  # Switched to a new branch 'your-initial-my-feature'
  $ git push --set-upstream origin your-initial-my-feature
  ````

**Step 3:** Edit, commit, and push code. 
  
  Edit code in small chunks and commit changes often.

  ````sh
  $ vim README.md
  $ git commit -am "Changes to README"
  $ git push
  ````

**Step 4:**
  Once you've completed work on a certain feature or change, and are ready to contribute it back, add a Pull Request on GitHub. 

You can do this from your own Fork's repo page or from the main github repo: [https://github.com/NYC-Camp/website](https://github.com/NYC-Camp/website). It is less clicks from your Fork's page.

Here is how to do it from your fork:

1. Go to: [https://github.com/YOURUSERNAME/website](https://github.com/YOURUSERNAME/website)
2. Use the branch selector to choose your `your-initial-my-feature` branch.
3. Click the green "Compare, Review, & Create Pull Request" button on the top right of the page: ![Compare and Create Pull Request](http://i.imgur.com/SnFoA0c.png).
4. Quickly review your changes on the next page, and click the big green "Create Pull Request" button. Any future commits will go into the Pull Request module so you don't have to have perfect code yet.
5. Tag others in your PR on Github for code review by using ('@' + github handle) and/or email team@nyccamp.org after you click the Send pull request button.

If on the next screen, you see: `This pull request can be automatically merged` and a “Merge pull request” button, **DO NOT** click that button. 

That would defeat the whole purpose of peer review. A team member will merge your pull request after it has been reviewed. You **MUST** have someone other than _yourself_ review your PR/code, and once approved, they will merge your PR into the main `NYC-Camp/website` repo.

**Step 6:** Receive and respond to feedback.

If you receive feedback on your PR, you can update it by simply pushing new commits to your feature branch on your forked repo. Your new commits will be added to your PR.

**Step 7:** Peer review and merge.

Another developer will review your code and click "Merge Pull Request". Once merged, you can delete your `your-initial-my-feature` branch.

### Deploy to Test, then Live

After the merge, the code will make its way to the Pantheon dev site automatically via hubdrop. A QA team member will review all of the new changes on Dev, and once approved, will deploy the changes to Test to ensure it works with the latest Live database.

Once test is reviewed and all is well, the QA team member will deploy those commits to live and update the corresponding (if available) issue.
