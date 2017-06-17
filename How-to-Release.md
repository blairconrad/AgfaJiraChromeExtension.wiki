This guide assumes the canonical repository is represented by a remote called `upstream` and the local repository is up to date.

1. Make sure [the docs](../blob/master/README.md) are up to date, just in case anything was missed when other changes were made.
1. Figure out what the next version number will be. The Agfa Jira Chrome Extension uses [semantic versioning](http://semver.org/). Things are pretty loose before the 1.0.0 release, but generally this means that
    * the major version number gets bumped for breaking changes,
    * the minor version number gets bumped when new features are added, and
    * the patch number gets bumped when bugs are fixed
2. Create a branch, typically called "release-_version_" (e.g. `release-0.5.1`), update the `version` property at the top of the `Extension/manifest.json` file, merge to master and push upstream:
    ```powershell
    git checkout -b release-0.5.1 master
    [edit the Extension/manifest.json with emacs or something]
    git commit -m "Set version to 0.5.1" Extension/manifest.json
    git checkout master
    git merge --no-ff release-0.5.1
    git push upstream HEAD
    ```
3. Tag the resulting commit with the version number and push upstream
    ```powershell
    git tag 0.5.1
    git push --tags upstream
4. (The [AppVeyor continuous integration server](https://ci.appveyor.com/project/blairconrad/agfajirachromeextension) will see the new tag, package the extension, and publish it [to the Chrome Store](https://chrome.google.com/webstore/detail/agfa-jira/hmamndklhelndfigmpglijjgifibaoijf).)
5. Publish the GitHub Release:
    1. Edit the draft GitHub "vNext" [release](../releases), renaming it to match the version number.
    2. Update the release content, if there's any deficiency. There should be links to each issue (or PR, if no issue) that's in this release. Make sure to thank external contributors, if any).
    3. Publish the release, picking the newly-created tag for the "Tag version".
    4. Create a new "vNext" release.
6. Close the milestone:
    1. All the issues linked to the "vNext" [milestone](../milestones) should already be closed, but if not, take care of them.
    2. Rename the "vNext" milestone to match the version number.
    3. Close the milestone.
    4. Make a new "vNext" milestone.