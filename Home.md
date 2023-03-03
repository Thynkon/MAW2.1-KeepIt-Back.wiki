# Naming conventions
As this project is written in Ruby, the naming convention is defined [here](https://namingconvention.org/ruby/).

# Branch management
This project uses the [Git Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) approach to handle collaboration.

The `main` branch is protected from commits and merges. This branch only contains code that is being run in production. The `develop` branch is where the development of this project happens Each time someone wants to add a new feature, a new branch (feature) has to be created. Once the feature is finished, the code is then merged to `develop`.

Note that the code in `develop` is meant to be deployed in production at anytime.

# Technologies