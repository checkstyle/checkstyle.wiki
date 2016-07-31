* Hot-fix release for old version

- checkout to tag 
- make a hotfix branch, cherry pick changes from master (bugfix and releasenotes)
- bump version in 3rd number, just follow all release procedure except for (copy from "new-site" to htdocs, Update for test project)
- copy releasenotes section to active site

* Old steps to do deploy of the site (not used right now)

- Check nothing is modified
  : git status
- Update the work space is on the freshly created tag (use
  appropriate tag).
  : git checkout checkstyle-6.4
- Build the site from scratch
  : mvn clean install site


- Deploy the site to the main Checkstyle site. The =release= profile
  overrides the =<site>= property.
  : mvn site:deploy -Prelease

* Build from a tag
``` 
       mvn release:perform -Dtag=checkstyle-6.4 \
          -DconnectionUrl=scm:git:git@github.com:checkstyle/checkstyle.git
```
- Following could be used to share web site at http://checkstyle.sourceforge.net/new-site/
  : mvn site:deploy

* Check your credentials for FTP access.
password for FTP could be setup at [[https://sourceforge.net/p/checkstyle/admin/ext/smtp/][here]], if still a problem please contact Sourceforge support.
Success of FTP login should looks like:
```
22:20 ~ $ sftp romanivanov,checkstyle@frs.sourceforge.net
Password: 
Connected to frs.sourceforge.net.
sftp> ls -la
drwxr-x--x    9 dummy    apache       4096 Feb  3 11:34 .
drwxr-xr-x    2 root     root         4096 Oct 25  2012 ..
drwxr-xr-x    2 dummy    apache       4096 Aug 11  2008 cgi-bin
drwxr-x--x    5 oburn    apache       4096 Feb  3 11:33 htdocs
drwxr-xr-x    6 oburn    apache       4096 Mar 22  2009 htdocs-4.4
drwxr-x--x    5 oburn    apache       4096 Nov  5  2011 htdocs-5.5
drwxr-xr-x    5 oburn    apache       4096 Sep 18  2012 htdocs-5.6
```

* Old steps to generate releasenotes (not used right now)
- Admin need to prepare Release notes at [[https://github.com/checkstyle/checkstyle/blob/master/src/xdocs/releasenotes.xml][web site template]]. Following command helps to collect changes:
```
git log --pretty=format:"%s . Author: %an" checkstyle-6.4..HEAD \
     | grep -Ev "(\[maven-release-plugin\])" 
```
Output should be copied to https://github.com/checkstyle/contribution/blob/master/releasenotes-builder/input.txt , launch 
https://github.com/checkstyle/contribution/blob/master/releasenotes-builder/launcher.sh , output copy to releasenotes, group fixes by Braking compatibility , Bugs, New, Notes.
- release:perform java7 
  : MAVEN_OPTS="-XX:MaxPermSize=1024m" && mvn release:perform -Darguments='-DskipTests -DskipITs -Dcobertura.skip=true -Djdepend.skip=true -Dcheckstyle.ant.skip=true -Dgpg.passphrase=thephrase'