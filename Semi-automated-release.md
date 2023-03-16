Steps:
- Verify CI. Verify that all CI are green, all CI badges should be green - [[https://github.com/checkstyle/checkstyle]]
- Next version. Review all changes in [Release notes](https://github.com/checkstyle/checkstyle/actions/workflows/releasenotes-gen.yml) for release notes and if where typos in issue titles - fix them.
if changed, run manually to double check your updates.

-------  ------
- notify maintainers that release is starting, brief code freeze starting.
- [R: Update xdoc with Release Notes](https://github.com/checkstyle/checkstyle/actions/workflows/release-update-xdoc-with-releasenotes.yml)
- Confirm [master branch commit](https://github.com/checkstyle/checkstyle/commits/master) for release notes.  
- [R: Maven Release Prepare](https://github.com/checkstyle/checkstyle/actions/workflows/release-maven-prepare.yml)
- [R: Release Perform](https://github.com/checkstyle/checkstyle/actions/workflows/maven-release-perform.yml)
- code freeze is removed, we notify maintainers if there is urgency to merge something, if no urgency, better to finish up to the end. In case of problems with below steps, better to unblock merges in master branch and resolve problems without rush.
- [R: Publish Github release notes](https://github.com/checkstyle/checkstyle/actions/workflows/publish-releasenotes-outside.yml)
- [R: Close/Create Milestone, Create issues](https://github.com/checkstyle/checkstyle/actions/workflows/new-milestone-and-issue-in-other-repo.yml)
- [R: upload uber('-all') jar to Github](https://github.com/checkstyle/checkstyle/actions/workflows/upload-all-jar.yml)
- [R: Update github.io with new website](https://github.com/checkstyle/checkstyle/actions/workflows/update-github-io.yml)
- [R: Copy Site to SourceForge](https://github.com/checkstyle/checkstyle/actions/workflows/copy-site-to-sourceforge.yml)
- [R: Publish Tweet](https://github.com/checkstyle/checkstyle/actions/workflows/publish-releasenotes-for-twitter.yml)
