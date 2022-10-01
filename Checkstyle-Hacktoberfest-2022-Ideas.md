To participants, please read over https://github.com/checkstyle/checkstyle/wiki/To-GSoC-participant for a brief intro to our repo.

* [Regression Testing Tool and HTML Report Generator](#project-name-regression-testing-tool-and-html-report-generator-for-pull-request)
* [Pitest Resolution](#project-name-pitest-resolution)
* [Break Away from Maven Plugin](#project-name-break-away-from-maven-plugin)

***

### Project Name: Regression Testing Tool and HTML Report Generator for Pull Request

**Skills required**: basic Java, or Shell, or Groovy, or Scala; basic understanding of testing principles.

**Project type**: creation of testing tools.

**Project goal**: to enforce quality and ease new Rule implementation to project.

**Description**:

Checkstyle needs a tool that will do regression testing based on proposed patch (PullRequest). Tool needs to ensure that after fixing an issue new problems and unexpected behaviours are not introduced. It is required to parse git changes and find changed modules. Based on the list of changed modules, it should generate testing configurations(checkstyle configuration files) and run them with binaries based on code before change and with proposed change. Diff report(differences of violations) need to be generated and ready to be shared in web.

Each module could have set of manually prepared configuration chunks that should be used if that module was changed.
But full automation is highly desirable.

**Base Repo**: https://github.com/checkstyle/regression-tool

**Prove of necessity**: [issues on github as request for new validations ](https://github.com/checkstyle/checkstyle/issues?q=is%3Aissue+is%3Aopen+%22New+Check%22); [mail-list thread that describes reason of temporal moratorium on new Rules in Checkstyle](https://groups.google.com/forum/#!topic/checkstyle-devel/JbhfiiSqKsQ); 
[official sandbox project with about 40 additional Rules](https://github.com/sevntu-checkstyle/sevntu.checkstyle) ; [validation ideas that would be good to borrow from Groovy experience](https://github.com/checkstyle/checkstyle/wiki/CodeNark-vs-Checkstyle-checks); just another custom Rules for Checkstyle: [1](https://github.com/sschaef/checkstyle-teaching), [2](https://github.com/Adobe-Consulting-Services/checkstyle-osgi-checks), [3](https://github.com/sschaef/checkstyle-teaching), [3](https://github.com/jboss-soa-qa/checkstyle-extension), [4](https://github.com/shyiko/checkstyle-nonstandard), [5](https://github.com/uw-loci/loci-checkstyle), [6](https://github.com/hornetq/hornetq-checkstyle-checks), ... ; [results of open survey](https://www.surveymonkey.com/results/SM-8MYVFYL7/), [wiki page with ideas](https://github.com/checkstyle/checkstyle/wiki/Checkstyle-diff-report-genertion-service), [link to issues that are created base on discussions in the team](https://github.com/checkstyle/contribution/issues).

***

### Project Name: Pitest Resolution

**Project type**: Resolving outstanding Pitest Issues

**Project goal**: to enforce quality and reduce backlog of pitest suppressions

**Description**:

Checkstyle recently introduced a new pitest suppression model and mutators to our repo and suppressed currently outstanding pitest issues. PIT is a state of the art mutation testing system, providing gold standard test coverage for Java and the jvm. It ensures the code we have written is up to a high standard of showing functionality of why our code is written as it is. Some of our code base has been around for a while and was likely introduced without full quality testing to show all aspects of it as it is intended.

Checkstyle needs these suppressions reviewed and identify if any new tests, and input files, can be identified to resolve them and show the code is functionally sound as it is.This may require diving into the logic of the modules to either assist in identifying with a test or leading to resolution on what to do with the suppression. Checkstyle has a tool in another repo that helps with some of these pitest in assisting with identifying sources that can be used to assist in finding inputs to be used for tests, which is provided in the helpful links.

**Helpful Links**: [pitest homepage](https://pitest.org/) , [thought process example in working pitest](https://github.com/checkstyle/checkstyle/issues/7797) , [example pitest resolved issue](https://github.com/checkstyle/checkstyle/issues/7922) , [tool assisting with checkstyle pitest](https://github.com/checkstyle/contribution/tree/master/checkstyle-tester#checkstyle-pitest-regression)

***

### Project Name: Break Away from Maven Plugin

**Skills required**: basic Java, Shell, Groovy

**Project goal**: to allow Checkstyle to not be held back on changes because of maven-checkstyle-plugin

**Description**:

Checkstyle is a library used by many other tools. We have become too dependent on another tool, maven-checkstyle-plugin, for use with all our CI testing and custom regression. This reliance continues to prevent Checkstyle to release breaking changes in our repo as this also breaks all the usage in the CI. This has constantly requires us to do work arounds to not disturb our connection and reliance on maven-checkstyle-plugin.

Checkstyle needs to break away and really only rely on tools we maintain. Below is a list of connected issues which detail some of the areas that need to change in order to break away from this plugin.

**Connected Issues**: [Launch/Diff Groovy should remove use of maven-checkstyle-plugin](https://github.com/checkstyle/contribution/issues/273), [Convert sevntu-checkstyle-check to ant run](https://github.com/checkstyle/checkstyle/issues/5385), [Convert regressions that use maven-checkstyle-plugin to CLI based](https://github.com/checkstyle/checkstyle/issues/11602)

**Example of Plugin Issue**: [Upgrade XML logger to XML 1.1](https://github.com/checkstyle/checkstyle/issues/5168)