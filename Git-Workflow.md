We are starting to use GitFlow as a workflow for development. There is good information about GitFlow [[here|http://nvie.com/posts/a-successful-git-branching-model/]]. If you have any questions at all about working with the repository, talk to the xerte-dev list.

The golden rule is that the master branch always contains production quality, tested and released code. No development takes place directly in the master branch.

Development takes place in branches created from the 'develop' branch. Trivial developments (small changes to single files) can be done directly in 'develop', but for more complicated efforts, you should create a branch from 'develop' in which you will make your changes. Once complete, merge the branch you used for development back into 'develop'.