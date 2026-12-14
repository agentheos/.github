# Contributing to Agentheos

Thank you for wanting to help. Here is what we can take today.

## Issues and Discussions: yes

- **Found a bug?** Open an issue with the bug report form. Include `agtos --version`, your OS, Node version and harness.
- **Have an idea or a question?** Start a Discussion where the repository has them, otherwise open an issue. Open a feature request if you already know the change you want.
- **Something else?** Write to <hello@agentheos.dev>.

Every issue and Discussion is read and triaged. We work on the code in a private development repository, so you will see the outcome on your post: a label or a reply saying it is planned, fixed in a named release, or not something we will do.

## Pull requests: not yet

The public repositories are published from that private repository, so a pull request opened here cannot be merged as it is. Please do not spend time on one yet. If you have a fix in mind, describe it in an issue: that is the fastest way to get it in. We will say here when we start taking pull requests.

## Releases

The owner squash-merges the release pull request from `develop` to `main`. Its title is `Release vYYYY.MM.DD`, with an `-N` suffix for a second release the same day.

The release workflow then runs on its own, with no manual step. It tags the commit, publishes the release notes, and merges `main` back into `develop` so the next release pull request lists only new work.

GitHub keeps only one release run waiting. If a third push to `main` arrives while one run is active and one is waiting, the waiting run is dropped. The next run therefore tags every untagged release commit on `main` since the last tag, oldest first. The release step also makes a release for any earlier tag that has none, so a release that failed is made on the next run.

A push to `main` that is not titled `Release` gets the merge back into `develop` but no tag and no release.

The workflow needs one secret, `RELEASE_DEPLOY_KEY`: a deploy key with write access, listed as a bypass actor on the `develop` ruleset. It is stored as a secret of the `release` environment, which the owner limits to the `main` branch. The owner sets it up.

If a run fails, the workflow opens an issue titled "Release workflow failed". It lists the likely causes: the deploy key is missing or not allowed to push to `develop`, `main` and `develop` conflict, or the tag or release step failed. Nothing is forced. Fix the cause by hand, for example by merging `main` into `develop`.

## Security

Never report a security issue in public. Use the private form described in [SECURITY.md](SECURITY.md).

## Conduct

Everyone taking part follows the [code of conduct](CODE_OF_CONDUCT.md).
