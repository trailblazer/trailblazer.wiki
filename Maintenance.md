# Releasing

When you're ready to release a new gem version:

1. Commit your work/features in arbitrary commits, when releasing, you should be on a clean working tree
2. Raise a **Releasing PR** with the 1 commit only
* Add change notes to `CHANGES.md`. Usually, using (parts of) the commit messages from major commits is just fine
* Bump up the version in `version.rb`
* Commit with a descriptive message, e.g. `git commit -m "Releasing v1.0.6"`
3. Merge and Release
 * Squash merge the PR
 * release using `rake release`