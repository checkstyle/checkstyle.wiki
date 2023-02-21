Steps:
- Verify CI. Verify that all CI are green, all CI badges should be green - [[https://github.com/checkstyle/checkstyle]]
- Next version. Review all changes in [Release notes](https://github.com/checkstyle/checkstyle/actions/workflows/releasenotes-gen.yml) for release notes and if where typos in issue titles - fix them.
- Change version (if required). Run [R: Bump version/Update Milestone](https://github.com/checkstyle/checkstyle/actions/workflows/bump-version-and-update-milestone.yml) if bumped, run manually [Release notes](https://github.com/checkstyle/checkstyle/actions/workflows/releasenotes-gen.yml)

-------  ------

- [R: Push Release Notes to sources](https://github.com/checkstyle/checkstyle/actions/workflows/update-sources.yml)
- Confirm [master branch commit](https://github.com/checkstyle/checkstyle/commits/master) for release notes.  
- [R: Maven Release Prepare](https://github.com/checkstyle/checkstyle/actions/workflows/maven-prepare.yml)
- [R: Release Perform](https://github.com/checkstyle/checkstyle/actions/workflows/maven-release-perform.yml)
if not working: from local, it does upload of gpg signed artifacts to public maven repo
```
git fetch --tags
git checkout checkstyle-10.6.0


SKIP_TEST="-DskipTests -DskipITs"
SKIP_CHECKSTYLE="-Dcheckstyle.ant.skip=true -Dcheckstyle.skip=true"
SKIP_OTHERS="-Dpmd.skip=true -Dspotbugs.skip=true -Djacoco.skip=true -Dxml.skip=true"


echo "Deployment of jars to maven central (release:perform) ..."
mvn -e --no-transfer-progress -Pgpg release:perform \
  -DconnectionUrl=scm:git:git@github.com:checkstyle/checkstyle.git -Dtag=checkstyle-10.6.0 \
  -Darguments="$SKIP_TEST $SKIP_CHECKSTYLE $SKIP_OTHERS"

```
- [R: Close/Create Milestone, Upload '-all' jar, Create issues - recheck that 'all' jar is uploaded](https://github.com/checkstyle/checkstyle/actions/workflows/new-milestone-and-issue-in-other-repo.yml) (in case problems use [only jar upload](https://github.com/checkstyle/checkstyle/actions/workflows/upload-all-jar.yml))
- [R: Publish Github release notes](https://github.com/checkstyle/checkstyle/actions/workflows/publish-releasenotes-outside.yml)
- [R: Update github.io with new website](https://github.com/checkstyle/checkstyle/actions/workflows/update-github-io.yml)
- [R: Copy Site to SourceForge](https://github.com/checkstyle/checkstyle/actions/workflows/copy-site-to-sourceforge.yml)
- [R: Publish Tweet](https://github.com/checkstyle/checkstyle/actions/workflows/publish-releasenotes-for-twitter.yml)

