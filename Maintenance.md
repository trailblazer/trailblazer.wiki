# Releasing

When you're ready to release a new gem version:

1. Commit your work/features in arbitrary commits, when releasing, you should be on a clean working tree.
1. Add change notes to `CHANGES.md`. Usually, using (parts of) the commit messages from major commits is just fine.
2. Bump up the version in `version.rb`.
3. Commit with a descriptive message, e.g. `git commit -m "Releasing v1.0.6"`
4. Tag that commit `git tag v1.0.6`
5. Push to GH `git push origin master --tags`
6. Build the gem `gem build mygem.gemspec`
7. If you're not an owner, ask @apotonick to add you: `gem owner mygem --add me@home.eu`
8. Push the gem `gem push mygem-1.0.6.gem`
