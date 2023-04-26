Steps:
- Verify CI. Verify that all CI are green, all CI badges should be green - [[https://github.com/checkstyle/checkstyle]]
- Next version. Review all changes in [Release notes](https://github.com/checkstyle/checkstyle/actions/workflows/releasenotes-gen.yml) for release notes and if where typos in issue titles - fix them.
if changed, run manually to double check your updates.

-------  ------
- notify maintainers that release is starting, brief code freeze starting.
- [R: Update xdoc with Release Notes](https://github.com/checkstyle/checkstyle/actions/workflows/release-update-xdoc-with-releasenotes.yml)
- Confirm [master branch commit](https://github.com/checkstyle/checkstyle/commits/master) for embedded release notes.  
- [R: Maven Release Prepare](https://github.com/checkstyle/checkstyle/actions/workflows/release-maven-prepare.yml)
- Confirm [master branch commits](https://github.com/checkstyle/checkstyle/commits/master)  for version bump.  
- [R: Release Perform](https://github.com/checkstyle/checkstyle/actions/workflows/release-maven-perform.yml)
- code freeze is removed, we notify maintainers if there is urgency to merge something, if no urgency, better to finish up to the end. In case of problems with below steps, better to unblock merges in master branch and resolve problems without rush.
- [R: Update GitHub Page](https://github.com/checkstyle/checkstyle/actions/workflows/release-update-github-page.yml)
- Confirm new release at [Github](https://github.com/checkstyle/checkstyle/releases)
- [R: New Milestone, Create issues](https://github.com/checkstyle/checkstyle/actions/workflows/release-new-milestone-and-issues-in-other-repos.yml)
- Confirm [milestone](https://github.com/checkstyle/checkstyle/milestones)
- [R: Upload '-all' Jar](https://github.com/checkstyle/checkstyle/actions/workflows/release-upload-all-jar.yml)
- Confirm jar in [Assets of latest release](https://github.com/checkstyle/checkstyle/releases) 
- [R: Update GitHub.io](https://github.com/checkstyle/checkstyle/actions/workflows/release-update-github-io.yml)
- Confirm that [commit to git repo happened](https://github.com/checkstyle/checkstyle.github.io)
- [R: Copy github.io to sourceforge.org](https://github.com/checkstyle/checkstyle/actions/workflows/release-copy-github-io-to-sourceforge.yml)
- Confirm at [checkstyle.sourceforge.io](https://checkstyle.sourceforge.io/)
- [R: Publish Release Notes on Twitter](https://github.com/checkstyle/checkstyle/actions/workflows/release-publish-releasenotes-twitter.yml)
- Confirm at [Twitter](https://twitter.com/checkstyle_java)
