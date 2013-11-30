**This page is out of date. Needs to be updated with instructions for using GitHub to make a submission.**

To submit changes to BBCT, you first need to clone the git repository. You can find instructions at [Getting Started]. When you have cloned the repository, be sure to pull the `devel` branch and create a new branch for your own work. Make small, cohesive commits for the changes you want to submit. (See [Git Commit Message Guidelines].) When you are ready to submit your changes, you need to make a patch and submit it to the mailing list. (The following instructions use `$BBCT_HOME` to refer to the base directory where you cloned the git repository.)

1. Create a patch with Git:

    1. In `$BBCT_HOME`, create a subdirectory named `patch`.

    * Pull the most recent version of the `devel` branch (e.g. with '`git pull devel`' from the command-line).

    * Checkout the branch containing your work (e.g. with '`git checkout`').

    * Rebase your work onto `devel` (e.g. with '`git rebase devel`').

    * Create the patch series for your work. From a command prompt, run '`cd $BBCT_HOME`' and '`git format-patch -o patch devel..HEAD`'.

* Email the patch files to [bbct-list][1].

    1. If you have not yet, [join the BBCT mailing list][2].

    * Log into your email account.

    * Create a new email to [bbct-list@lists.sourceforge.net][3] and start the Subject field with "Code Review:" followed by a short description of the changes made in the patch which you are submitting.

    * Copy and paste the contents of  a single `.patch` file in the body of the email in order to facilitate inline comments to the proposed changes.

    * Attach the `.patch` file from `$BBCT_HOME/patch`.

    * Repeate steps 3 through 5 as needed for each `.patch` file. (There should be one `.patch` file per commit in the change set.)

[1]:https://sourceforge.net/p/bbct/bbct-list/
[2]:https://lists.sourceforge.net/lists/listinfo/bbct-list
[3]:mailto://bbct-list@lists.sourceforge.net