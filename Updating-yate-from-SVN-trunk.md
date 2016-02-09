Updating from SVN trunk will take several steps:

1. Point git to the SVN location

    Execute:

        git svn init https://yate.null.ro/svn/yate/trunk

1. Find out the latest commit from svn


    This could be done by searching through commiters/commit messages e.g. all flamesgroup commiters will have emails in flamesgroup.com domain.


3. Recreate the git-svn ref:

    git-svn should point to correct location, which we have found in step 2

        git update-ref refs/remotes/git-svn <COMMIT_FROM_STEP_2_HASH>

4. Fetch the latest from svn since the current commit

        git checkout <COMMIT_FROM_STEP_2_HASH>
        git svn fetch --parent
        git svn rebase

Actions from above should be executed once after cloning repo from github. In the future 

    git svn rebase

will be enough.