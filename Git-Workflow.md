We are starting to use GitFlow as a workflow for development.

The golden rule is that the master branch always contains production quality, tested and released code. No development takes place directly in the master branch.

Development takes place in branches created from the 'develop' branch. Trivial developments (small changes to single files) can be done directly in 'develop', but for more complicated efforts, you should create a branch from 'develop' in which you will make your changes. Once complete, merge the branch you used for development back into 'develop'.