When you're done making changes to a library, you can commit your changes as usual.

Once that's done, make check for packages that lerna will publish by checking for changed packages:

    $ yarn run lerna changed

This command will show all the packages that have changed since the last release.

Once you've confirmed the changed, you can use the `version` command to amend the last commit that you made with the version bump.

    $ yarn run lerna version --amend

This command will ask you how to change the version of affected packages, and then it'll update the last commit, changing versions as per your instruction and also tagging the commit.

Once the commit is ready, you can use it to publish updated packages to npmjs.com.

    $ yarn run lerna publish from-git

This command will read the version info from the repo, and publish packages.

Don't forget to push the commit to Github as well!