Steps:
- Verify CI. Verify that all CI are green, all CI badges should be green - [[https://github.com/checkstyle/checkstyle]]
- Next version. Review all changes in [Release notes](https://github.com/checkstyle/checkstyle/actions/workflows/releasenotes-gen.yml) for release notes and if where typos in issue titles - fix them.
- Change version (if required). Run [R: Bump version/Update Milestone - WORKS](https://github.com/checkstyle/checkstyle/actions/workflows/bump-version-and-update-milestone.yml)

------- All below is not working ------

- [R: Push Release Notes to sources](https://github.com/checkstyle/checkstyle/actions/workflows/update_sources.yml)
- Confirm [master branch commit](https://github.com/checkstyle/checkstyle/commits/master) for release notes.  
- [R: Maven Release Prepare](https://github.com/checkstyle/checkstyle/actions/workflows/maven_prepare.yml)
- Release:Perform (from local, it does upload of gpg signed artifacts to public maven repo )
- [R: Close/Create Milestone, Upload '-all' jar, Create issues](https://github.com/checkstyle/checkstyle/blob/master/.github/workflows/new-milestone-and-issue-in-other-repo.yml) (in case problems use [only jar upload](https://github.com/checkstyle/checkstyle/actions/workflows/upload-all-jar.yml))
- [R: Publish Github release notes - WORKS](https://github.com/checkstyle/checkstyle/actions/workflows/publish_releasenotes_outside.yml)
- [R: Update github.io with new website](https://github.com/checkstyle/checkstyle/blob/master/.github/workflows/update_github_io.yml)
- [R: Copy Site to SourceForge](https://github.com/checkstyle/checkstyle/actions/workflows/copy_site_to_sourceforge.yml)
- [R: Publish Tweet - WORKS](https://github.com/checkstyle/checkstyle/actions/workflows/publish_releasenotes_for_twitter.yml)

