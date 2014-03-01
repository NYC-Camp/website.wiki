# Introduction

We use [Pantheon](https://www.getpantheon.com/), Github and [hubdrop](http://hubdrop.io) in our workflow. 

In addition to the Dev/Test/Live instances on Pantheon, we also have the added bonus of [multi-dev](https://www.getpantheon.com/multidev), thanks to Pantheon's support of NYC Camp!

Github is used to make our workflow more transparent and allow for more detailed commenting/code review on GitHub.

And thanks to @jonpugh, we also have [hubdrop](http://thinkdrop.net/blog-entry/february-26-2014-902am/introducing-hubdropio-bridging-gap-between-drupalorg-and-github) setup to provide the bridge between  merges on upstream/master on github to pantheon/master.

## Pantheon + Github Workflow

All code for the site comes from the GitHub Repository located at https://github.com/NYC-Camp/website. All work must be done from *Forks of this GitHub* repository. Do not clone the Pantheon repo, or commit and push to the Pantheon repo.

This code is continuously mirrored to Pantheon with http://hubdrop.io, managed by @jonpugh. Changes pushed to the GitHub Repo will be pushed to Pantheon at most 4 minutes later.