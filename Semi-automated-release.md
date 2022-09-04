Steps:
- Verify CI. Verify that all CI are green, all CI badges should be green - [[https://github.com/checkstyle/checkstyle]]
- Next version. Review all changes in [Drone CI](https://cloud.drone.io/checkstyle/checkstyle/branches) for release notes and if where typos in issue titles - fix them.
- Change version (if required). Run [R: Bump version/Update Milestone](https://github.com/checkstyle/checkstyle/actions/workflows/bump-version-and-update-milestone.yml)
- Put release notes in repo content. Run [R: Push Release Notes](https://github.com/checkstyle/checkstyle/actions/workflows/update_sources.yml)
- Confirm master branch commit for release notes. https://github.com/checkstyle/checkstyle/commits/master 
- Release:Prepare - [R: Maven Release Prepare](https://github.com/checkstyle/checkstyle/actions/workflows/maven_prepare.yml)
- Release:Perform (from local, it does upload of gpg signed artifacts to public maven repo )
- [R: Close/Create Milestone, Upload '-all' jar, Create issues](https://github.com/checkstyle/checkstyle/blob/master/.github/workflows/new-milestone-and-issue-in-other-repo.yml) (in case problems use [only jar upload](https://github.com/checkstyle/checkstyle/actions/workflows/upload-all-jar.yml))
- upload new web site to github.io - [R: Update github.io](https://github.com/checkstyle/checkstyle/blob/master/.github/workflows/update_github_io.yml)
- copy-site-to-sourceforge.sh (manual)
- Publish twit. https://github.com/checkstyle/checkstyle/actions/workflows/publish_releasenotes_for_twitter.yml 

