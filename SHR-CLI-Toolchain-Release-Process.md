This document briefly outlines the procedure for creating a new release of the SHR-CLI toolchain (which may involve multiple shr-* modules).

# 1: Review and approve all PRs related to the release

Don't start the release process until you're sure that all of the necessary code is ready.  Once you start the release process it may be difficult to stop without leaving things in an unstable state.

# 2: Setup the repos and branches

We want to start from a known state with no yarn links.  This ensures that as we progress, we are using the modules the way a normal consumer would.

Start by removing any yarn links:
```
$ ./yarn-unlink-all
```

Then switch all branches to `master` and pull:
```
$ ./switch-all-branches -p master
```

Then switch all branches to the feature branch(es) and pull:
```
$ ./switch-all-branches -p my-cool-branch
```

And rebuild them all:
```
$ ./rebuild-all
```

# Update, Version, Merge, and Release Cycle

The following steps need to be followed for each Javascript shr-* repo that has changes to be released.  You must process the modules such that module dependencies are processed before the module the depends on them. For example, if you need to release `shr-models` and `shr-text-import`, you must release `shr-models` first because `shr-text-import` depends on it (so `shr-models` needs to be published to NPM first to satisfy the dependency).

For each module with changes:

1. **Update shr-\* dependencies (if applicable)**
   ```
   $ yarn upgrade shr-some-module@^x.y.z
   ```
   NOTE: If the `package.json` also lists the module in its `peerDependencies`, you must manually update the version in `peerDependencies`.
2. **Run tests to ensure that it is working as expected**
   ```
   $ yarn test
   ```
3. **Stage changes to `package.json` and `yarn.lock`**
   ```
   $ git add package.json yarn.lock
   ```
   NOTE: Do not commit.  The next command will automatically commit for you.
4. **Bump the module's version number**
   ```
   $ yarn version
   ```
   NOTE: You generally should never bump the MAJOR version number, but it's up to you to determine if a change should result in a MINOR or PATCH version increment. Also note that yarn's `version` command will automatically stage and commit the `package.json` file (and any other files already staged).
5. **Push to GitHub**
   ```
   $ git push origin my-cool-branch
   ```
6. **Merge on GitHub**
   
   Merge the feature branch on GitHub so it is in master.
7. **Checkout master, pull, yarn install, and test one more time**
   ```
   $ git checkout master
   $ git pull
   $ yarn
   $ yarn test
   ```
8. **Create New Release on GitHub**
   
   Use the GitHub Releases page to tag a new release on the master branch.  The tag should start with `v` followed by the version number (e.g., `v6.4.0`).  The title of the release should be just the version number (e.g. 6.4.0).
9. **Publish to NPM**
   ```
   $ npm publish
   ```
10. **Repeat steps 1-9 for the next module**
    ```
    $ cd ../shr-next-module
    ```

NOTE: This should finally culminate with the `shr-cli` module, which *should NOT* be published to NPM.