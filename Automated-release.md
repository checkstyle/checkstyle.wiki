Steps:
- Verify CI. Verify that all CI are green, all CI badges should be green - [[https://github.com/checkstyle/checkstyle]]
- Next version. Review all changes in [Release notes](https://github.com/checkstyle/checkstyle/actions/workflows/releasenotes-gen.yml) for release notes and if where typos in issue titles - fix them.
if changed, run manually to double check your updates. If notes generation failed, fix it.

-------  ------
- [R: Release](https://github.com/checkstyle/checkstyle/actions/workflows/release.yml)

-------

In case of any problem in the middle of execution, use triggering of release steps manually one by one - https://github.com/checkstyle/checkstyle/wiki/Semi-automated-release