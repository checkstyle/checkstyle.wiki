Steps:
- Verify CI. Verify that all CI are green, all CI badges should be green - [[https://github.com/checkstyle/checkstyle]]
- Next version. Review all changes in [Drone CI](https://cloud.drone.io/checkstyle/checkstyle/branches) for release notes and if where typos in issue titles - fix them.
- Change version (if required). Run https://github.com/checkstyle/checkstyle/actions/workflows/bump-version-and-update-milestone.yml
- Put release notes in repo content. Run https://github.com/checkstyle/checkstyle/actions/workflows/update_sources.yml
- Confirm master branch commit for release notes. https://github.com/checkstyle/checkstyle/commits/master 
- Release:Prepare - https://github.com/checkstyle/checkstyle/actions/workflows/maven_prepare.yml
- Release:Perform (from local, it does upload of gpg signed artifacts to public maven repo )
- Update Github Release page with '-all' jar and release notes. https://github.com/checkstyle/checkstyle/actions/workflows/update_github.yml
- Create new Milestone (we need github action !!! to take version from pom and make new milestone)
- copy-site-to-sourceforge.sh (manual)
- Publish twit. https://github.com/checkstyle/checkstyle/actions/workflows/publish_releasenotes_for_twitter.yml 

