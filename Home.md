Welcome to the ce-dev wiki!

This documentation is for the 2.x version, if you are still using 1.x you can see the documentation [here](https://codeenigma.github.io/ce-dev-docs/1.x/home/) 

To find out more about Code Enigma and our other tools, see [our main GitHub page](https://github.com/codeenigma).

# What is ce-dev?
This is a wrapper for [Docker Compose](https://docs.docker.com/compose/) that allows you to quickly run up local development environments with [Docker](https://www.docker.com/). It provides some template projects and layouts but also allows for total customisation and for you to create and push your own container layouts for your projects. It relies on [ce-provision](https://github.com/codeenigma/ce-provision) and [ce-deploy](https://github.com/codeenigma/ce-deploy) to setup your projects.
This is not a replacement for products like ddev, because it simply wraps Docker to make starting and deploying a set of containers much easier. Consequently it's less opinionated and far more customisable.