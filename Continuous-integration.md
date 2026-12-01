We now use buildkite to handle `pull_request` and `push` events for our Continuous integration.

All interactions with pull requests or pushes are automated to provide a seamless experience and connection to buildkite builds and jobs. Each buildkite step (Jest, Eslint, Types, Playwright e2e and so on) reports its own check run on the pull request.

> Releases are still published by the [Publish a Release](https://github.com/elastic/elastic-charts/actions/workflows/release.yml) GitHub Action, see [Releasing a new version](Releasing-a-new-version).

# Interactions

All interactions are performed on pull requests. Push events will always trigger on target branches and be cancelled if newer commits are pushed to the same branch.


## Skip a build

We can skip the buildkite build altogether by adding `[skip-ci]` string to the latest commit message (e.g. `docs: update readme [skip-ci]`). The commit can contain any of `[skip-ci]`, `[skip ci]`, `[ci skip]`, `[ci-skip]` to trigger a skip.

This will cancel any previous buildkite builds and apply a `skipped` status to all pull request check runs.

## Trigger build

Like jenkins we can use a special phrase `buildkite test this` as a PR comment and buildkite will start the build if the user has necessary permissions. A :+1: reaction will confirm this interaction was successfully processed.

## Update VRT screenshots

A member of the elastic organization can update the playwright screenshots in the CI by commenting `buildkite update screenshots <sha>` or `buildkite update vrt <sha>` on the pull request. The `<sha>` names the pull request's head commit (at least 7 hex characters, or a GitHub link to that commit) and must already be the head when the comment is written. If the pull request was opened by a member of the elastic organization, the commit can be omitted.

The [Trigger Buildkite update screenshots build](https://github.com/elastic/elastic-charts/actions/workflows/update_screenshots.yml) GitHub Action then starts a buildkite build that runs playwright in update mode and collates all new screenshots across the parallel `Playwright e2e` steps. Once all steps are completed, the new screenshots will be committed directly to the pull request.

> Note: Even running in update mode, the steps may fail due to timeouts or otherwise in such cases the check will still show as failed.

The commit that updates the screenshots is special in that the ci is skipped but since we already know the result of all jobs from the previous build run, we sync the statuses from the original commit to the latest commit. This is only done for this case, all other skipped commits will reported as skipped.
