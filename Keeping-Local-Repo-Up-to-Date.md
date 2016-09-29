In order to keep up to date with any  new commits on master and, especially, devel/android, I suggest adding the main BBCT repo as a remote to your local repo. You do this with

    $ git remote add bbct https://github.com/BaseballCardTracker/bbct.git

Now whenever anyone commits to a branch on the main repo you can update your local and GitHub repos. For example

    $ git checkout devel/android
    $ git pull bbct devel/android
    $ git push origin devel/android

You can also merge the changes into your own work

    $ git checkout mybranch
    $ git merge devel/android