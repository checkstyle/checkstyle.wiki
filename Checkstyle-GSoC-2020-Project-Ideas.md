* [ANTLR grammar for Java 14 features](#project-name-antlr-grammar-for-java-14-features)
* [Patch Suppression](#project-name-patch-suppression)
* [Auto-fix Module](#project-name-auto-fix-module)
* [Generation and publishing regression diff report based on configs in Pull Request description](#project-name-generation-and-publishing-regression-diff-report-based-on-configs-in-pull-request-description)
* [Upgrade Java Grammar from ANTLR2 to ANTLR4](#project-name-upgrade-java-grammar-from-antlr2-to-antlr4)
* [Optimization of distance between methods in single Java class](#project-name-optimization-of-distance-between-methods-in-single-java-class)
* [Reconcile formatters of Eclipse , NetBeans and IntelijIdea IDEs by Checkstyle config](#project-name-reconcile-formatters-of-eclipse--netbeans-and-intellij-idea-ides-by-checkstyle-config)
* [Coverage of Documentation Comments Style Guide](#project-name-coverage-of-documentation-comments-style-guide)
* [Open JDK Code convention coverage](#project-name-open-jdk-code-convention-coverage)
* [Spellcheck of Identifiers by English dictionary](#project-name-spellcheck-of-identifiers-by-english-dictionary)
* [Metadata files for all modules](#project-name-metadata-files-for-all-modules)


***

### Project Name: Patch Suppression

**Skills required**: basic Java 

**Project type**: new feature implementation.

**Project goal**: implement new filter/suppression module 

**Mentors**: Roman Ivanov, Richard Veach, Pavel Bludov

**Description**:
It is known that project can NOT start checkstyle easily, for example [Guava is not following google style](https://github.com/google/guava/issues/1891), and it is easy to say how code should look like but hard to assign somebody to fix ALL problems from previous contributors. It is very boring activity that all try to avoid. [Good practice from openjdk](http://cr.openjdk.java.net/~alundblad/styleguide/index-v6.html#toc-when-to-reformat-code) actually discourage code changes without good reason.

Checkstyle already have wide list of filters/suppressions that could suppress certain violation if user classify violation as “won’t fix”. It is still a big effort to review all violations and setup suppression of them, or organize team on special code cleanup process.

Checkstyle need new approach for filtering violations - based on diff details of last commit. Users need to fix all violations only in new created code or in code they changed (it should be configurable to skip changed lines to keep violations only on new code).

So users can ignore all violations from legacy code and start doing clean code writing right in the middle of active development. Checkstyle will continue to validate whole code base, but with such filter/suppressor only changed lines of code or new files will have to follow all rules. As additional benefit users can grow their set of Checks and do not bother at all about fixing all existing violations. All violations will be eventually fixed.

Patch text content do not have information about what columns in line are actually changed. It is required to find the exact set of columns to make suppression more precise. Some Checks report violation on the line only now, we need to update them to report violation on line and column.

As prove of success we need to onboard some open source project to use checkstyle. We should try to collaborate one more time with Guava project or we can ask our friends in Spring or Hbase project.

More details: https://github.com/checkstyle/checkstyle/issues/6689

***

### Project Name: Auto-fix Module

**Skills required**: basic Java 

**Project type**: new feature implementation.

**Project goal**: implement new module, test it on real projects

**Mentors**: Roman Ivanov, Richard Veach, Pavel Bludov

**Description**:
Checkstyle is known as tool that raises numerous minor issues and there are so much of them and they are so minor that it is hard to find time to fix them. Most of them are so easy to fix but navigation to certain part of the code and making a fix takes time, engineers can spend this time doing something more valuable.

Big part of checkstyle violations are targeting formatting of code. Not all IDEs are so sophisticated to control all parts of code. But IDEs can fix code themself as part of auto-formatting, the same should do checkstyle. Each Check that is targeting formatting part of code should have Fix functionality to convert code with violation to compliant/correct code.

Such functionality is in huge demand by users, some IDE plugins already support such feature for some Checks, there are tools that do auto-format of code, … .

In scope of this project it is required to review all existing functionality of auto-fix of code in plugins and tools, make implementation of auto-fix for formatting Checks as part of special big Module that takes xml report and fix all violations that supports auto-fix. If result functionality proved to be easy to maintain, and will be reused by checkstyle plugins propose API changes to let core library keep all that logic and all plugins simply reuse it. Implementation of auto-fix significantly simplify introduction of checkstyle to project as it will do most complicated and tedious work.

More details at https://github.com/checkstyle/checkstyle/issues/7427

***

### Project Name: Generation and publishing regression diff report based on configs in Pull Request description

**Skills required**: intermediate Java 

**Project type**: new feature implementation.

**Project goal**: implement tool for Checkstyle CI pipeline

**Mentors**: Roman Ivanov, Richard Veach, Pavel Bludov

**Description**:
Right now checkstyle project has rule that any functional contributions should be supported by special differenef of behavior report, [example](https://romani.github.io/h3-small/diff/guava/index.html) . Creation of such report is almost completely [automated](https://github.com/checkstyle/contribution/tree/master/checkstyle-tester), but contributor still need to figure out how to configure it and how to run it and publish it into web, and keep regenerating it after each change in code during Pull Request review. This is error prone approach especially when contributions are done in limited free time. We need to do the last leap forward and automate all such steps. To let contributor be focused on code and design and all chore activity be done automatically.

Pull Request can have in description following markers for Dif report generator:

Diff Regression projects: {{URI to file like [projects-to-test-on.properties](https://github.com/checkstyle/contribution/blob/master/checkstyle-tester/projects-to-test-on.properties)}}

Diff Regression config: {{URI to file like [my_checks.xml](https://raw.githubusercontent.com/checkstyle/contribution/master/checkstyle-tester/my_check.xml)}}

As Proof of concept we should move all step executions to Wercker CI. Wercker should take Pull Request description, parse it and get from it “Diff Regression config” and use https://github.com/checkstyle/contribution/blob/master/checkstyle-tester/projects-for-wercker.properties . Wercker build items will be predefined uncommenting of some project in property file and execution with “Diff Regression config”. Ones report is generated we should be able to deploy it to report storage (S3 for example). Ones deployment is done, Wercker script should make a comment in Pull Request about where to read for reports. 

When proof of concept (implementation on Wercker CI) start working we should generalize idea to standalone web service to be hosted in “clouds”.

More details: https://github.com/checkstyle/checkstyle/issues/7498 

***

### Project Name: ANTLR grammar for Java 14 features

**Skills required**: intermediate Java 

**Project type**: update for existing implementation.

**Project goal**: update Java ANTLR grammar in Checkstyle to support Java 14 syntax changes

**Mentors**: Roman Ivanov, Richard Veach, Pavel Bludov

**Description**:
Checkstyle is a project that helps software developers to conform with the predefined style in Java code formatting and some best practices. Validation process in Checkstyle relies on correct parsing of Java source file which helps to build an accurate [parse tree](http://en.wikipedia.org/wiki/Parse_tree).

[Java14](https://openjdk.java.net/projects/jdk/14/) introduces a few features that cause the Java language syntax changes: [Pattern Matching for instanceof](https://openjdk.java.net/jeps/305), [Text Blocks](https://openjdk.java.net/jeps/355), [Switch Expressions](https://openjdk.java.net/jeps/361), [Records](https://openjdk.java.net/jeps/359).

The goal of this project is to add support of Java 14 syntax changes to Checkstyle and allow developers to keep on using checkstyle when switching to modern Java, as right now Checkstyle does not work on java files that use features introduced in Java12 and Java14.

Updated grammar will be available for all other projects that are interested in parsing of Java files, as ANTLR grammar is common for all implementations and is not specific to Checkstyle.

If students finish this task before the deadline, the rest of the time will be spent on fixing known problems in our parser on rare used syntax  https://github.com/checkstyle/checkstyle/labels/antlr 

***

### Project Name: Upgrade Java Grammar from ANTLR2 to ANTLR4


**Skills required**: basic Java and experience with syntax analysis.

**Project type**: new feature implementation.

**Project goal**: to update core library to the latest version in order to simplify Java grammar support.

**Mentors**: Roman Ivanov, Richard Veach, Andrei Paikin, Pavel Bludov

**Description**:
Checkstyle needs to have new Java grammar that is based on  [ANTLR4](http://www.antlr.org/) version.
This task is very difficult but it is critical for Checkstyle as [ANTLR2 library](http://www.antlr2.org/)  is not supported (from 2006) and is far less efficient. Old version has a bunch of syntax analysis limitations that have already been resolved in ANTLR4.
Our team is already experiencing difficulties with support of current grammar as it is too complicated due to limited parsing abilities of ANTLR2.

New features of ANTLR4 that we need:
- Antlr4 got support of [direct left recursion](https://theantlrguy.atlassian.net/wiki/pages/viewpage.action?pageId=1900596) that will simplify grammar significantly. We already have a lot of warnings of non-deterministic behaviour that is not possible to resolve in ANTLR2, [example](https://travis-ci.org/checkstyle/checkstyle/jobs/48954009#L617).
- Antlr4 has a bunch of UI tools that helps user to debug grammar and see how parser will work: [IDE plugins](http://www.antlr.org/tools.html), Parse Tree Inspector UI application from ANTLR distribution package.



**Prove of necessity**:  [results of open survey](https://www.surveymonkey.com/results/SM-8MYVFYL7/) , [Example of annoying warnings during the build](https://travis-ci.org/checkstyle/checkstyle/jobs/106983812#L152)


***





### Project Name: Optimization of distance between methods in single Java class

**Skills required**: basic Java , good analytical abilities, good background in mathematics.

**Project type**: new feature implementation.

**Project goal**: to make quality practices automated and publicly available.

**Mentors**: Roman Ivanov, Ruslan Diachenko, Timur Tibeyev

**Description**:

This task is ambitious attempt to improve code read-ability by minimizing user jump/scrolls in source file to look at details of method implementation when user looks at method first usage.

It is required to analyse a lot of code and find a model to minimize distance between methods first usage and method declaration in the same file and respect users preferences to keep grouped overloaded and overridden methods together. Some other preferences may appear during investigation of open-source projects.

First step is already done by our team, we created a web service that already calculate distances between methods and make [DSM](https://en.wikipedia.org/wiki/Design_structure_matrix) matrix to ease analysis - [methods-distance](https://github.com/sevntu-checkstyle/methods-distance). We already practice it in our project.

As a second step it is required to use a matrix of distances between methods and optimize it by some empiric algorithm to allow user define expected model of class by arguments. This will allow to use this algorithm as a Check to enforce code structure automatically during build time.

Results of the project:
- article with all details of analysis and algorithm details;
- new Checkstyle's Check with optimization algorithm to share the algorithm with whole java community.

**Prove of necessity**: we have a number of PRs where contributors put new methods at any possible place in a class but better place is close to first usage. [Example #1](https://github.com/checkstyle/checkstyle/pull/2845#issuecomment-176775813), [Example #2](https://github.com/checkstyle/checkstyle/pull/1518#issuecomment-137070056), [Example #3](https://github.com/checkstyle/checkstyle/pull/1228#issuecomment-113699926), ....


***


### Project Name: Reconcile formatters of Eclipse , NetBeans and IntelliJ IDEA IDEs by Checkstyle config.

**Skills required**: basic Java.

**Project type**: new feature implementation, analysis of existing IDE features.

**Project goal**: to make well-known quality practices publicly available.

**Mentors**: Roman Ivanov, Andrei Paikin, Pavel Bludov

**Description**:

Usage of different IDEs in the same team is already a serious problem, as different IDEs format code base on their own rules and configurations. Unwanted formatting changes happen to code which complicate code-review process. Problem become more acute when project use static analysis tool like Checkstyle that has a wide range of code formatting Checks.
 
It is required to make it possible to use the same Checkstyle config to work in IDEs without conflicts with IDEs internal formatters.
This will help team members be independent on IDE choice but at the same time keep the same format and code style throughout the team.

Main focus of this project is the analysis of formatting abilities of IDEs (indentation, imports order, declaration order, separator/operator wrap, .....) . Update existing Checkstyle Rules to be able to work in the similar and non-conflicting way.

Results of the project:
- create configuration for IDEs for Checkstyle project to let Checkstyle team use it and auto-format code to conform with checkstyle_check.xml file that is used by Continuous Integration.
- create Checkstyle config that follows default Eclipse formatting + inspection rules
- create Checkstyle config that follows default IntelliJ IDEA formatting + inspection rules
- create Checkstyle config that follows default NetBeans formatting + inspection rules

**Prove of necessity**: [mail-list post #1](https://groups.google.com/forum/#!searchin/sevntu-checkstyle/formatter/sevntu-checkstyle/tl7ZKsk-Lss/UK0IAvb-j7oJ), [mail-list post #2](http://checkstyle.2069334.n4.nabble.com/CheckStyle-to-Eclipse-formatter-td2070054.html), [mail-list post #3](https://groups.google.com/forum/#!searchin/checkstyle/Idea/checkstyle/7zJ4drblSd8/fu1kyJHMGpAJ) , [discussion #1](https://github.com/google/styleguide/issues/27#issuecomment-104002872) 


***


### Project Name: Open JDK Code convention coverage

**Skills required**: basic Java.

**Project type**: new feature implementation.

**Project goal**: to make well-known quality practices publicly available.

**Mentors**: Roman Ivanov, Richard Veach, Timur Tibeyev

**Description**:

[OpenJdk Code Convention](https://openjdk.java.net/guide/codeConventions.html) was one of the first guidelines on how to write Java code. OpenJdk Code Convention is marked as outdated (because of date of last update made in it) but best practices described there do not have an expiration date. [New OpenJDK Java Style Guidelines](http://cr.openjdk.java.net/~alundblad/styleguide/) is close to the final version and most likely will be successor of OpenJdk Code Convention. But there is a number of projects in Apache that still follow OpenJdk rules, so both configurations are in need by community.

OpenJdk Code Convention is already partly covered by Checkstyle, known as Sun Code Convention. A lot of validation Rules were added and changed in Checkstyle from the time when Sun's configuration was created ([2004 year](https://github.com/checkstyle/checkstyle/commits/18f6ebbcad23e88e3ae30fc79be464b8b7772a0d/sun_checks.xml)). 

During the project it is required to review both documents in detail and prove publicly that Checkstyle covers all guideline rules. Missed functionality needs to be created, blocking bugs need to be fixed. Page [OpenJdk Java Style Checkstyle Coverage](http://checkstyle.sourceforge.net/sun_style.html) needs to be updated. New page "New OpenJDK's Java Style Checkstyle Coverage" need to be created. Both pages need to be formatted in the same way as it is done for [Google's Java Style Checkstyle Coverage](http://checkstyle.sourceforge.net/reports/google-style/guava/).


**Prove of necessity**: [javadoc issues on github](https://github.com/checkstyle/checkstyle/issues?labels=javadoc&page=1&state=open); [results of open survey](https://www.surveymonkey.com/results/SM-8MYVFYL7/); [request from users for Openjdk coverage support](https://github.com/checkstyle/checkstyle/issues/6490).



***

### Project Name: Coverage of Documentation Comments Style Guide

**Skills required**: basic Java.

**Project type**: new feature implementation.

**Project goal**: to make well-known quality practices publicly available.

**Mentors**: Roman Ivanov, Andrei Paikin, Andrew Selkin

**Description**:

Project will mainly be focusing on automation of [Documentation Comments (javadoc) guidelines](http://www.oracle.com/technetwork/articles/java/index-137868.html) by Checkstyle Checks. Reliable comments parsing  was a major improvement in Checkstyle during GSoC 2014, archived results need to be reused to reliably implement automation of Javadoc best practices.

Separate configuration file with newly created Checks need to be created. Best practices in documentation make sense not for all projects. Javadoc validation matters only for library projects that need to expose online documentation in web publicly.

The result of this project will be a configuration file with the maximum possible coverage of Comment style guide. Report should look like [Google's Java Style Checkstyle Coverage](http://checkstyle.sourceforge.net/google_style.html).

**Prove of necessity**: [javadoc issues on github](https://github.com/checkstyle/checkstyle/issues?labels=javadoc&page=1&state=open).


***

### Project Name: Spellcheck of Identifiers by English dictionary 

**Skills required**: intermediate Java.

**Project type**: new feature implementation.

**Project goal**: implement spell checking for java code for all identifiers .

**Mentors**: Roman Ivanov, Ruslan Diachenko, Andrei Paikin

**Description**:

The correct spelling of words in code is very important, since a typo in the name of method that is part of API could result in serious problem.
Mistakes in names also make reading of code frustrating and misleading, especially when a typo in one letter makes developer to read javadoc or even implementation of the method.
Two most popular IDEs (Eclipse and IntelliJ IDEA) already have spell-check ability. It will be beneficial for Checkstyle to have the same functionality that could be used in any Continuous Integration system by Command Line Interface or as part of build tool (maven, ant, gradle, ....) with wide range of options to customize to users needs.
Features of existing spell-checkers need to be analyzed -  
[IntelliJ IDEA Spellchecking](https://www.jetbrains.com/help/idea/using-code-editor.html#spellchecking) , 
[Eclipse Spelling](http://help.eclipse.org/mars/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Freference%2Fref-36.htm). 
There are numbers of open-source projects that do spell-check. It is ok to reuse them if license is compatible. Examples: https://code.google.com/archive/p/bspell/ , http://www.softcorporation.com/products/spellcheck/, ...


***


### Project Name: Metadata files for all modules

**Skills required**: intermediate Java 

**Project type**:  creation of new functionality.

**Project goal**: simplify checkstyle plugin maintenance 

**Mentors**: Roman Ivanov, Calixte Bonsart, Daniel Mühlbachler

**Description**:
Usage of checkstyle is done through plugins in IDEs, Quality systems or build tools. IDE and Quality systems plugins usually have some UI to construct and modify validation configuration in user friendly way. Right now such plugins need to maintain their own metadata details([example1](https://github.com/checkstyle/eclipse-cs/blob/master/net.sf.eclipsecs.checkstyle/metadata/com/puppycrawl/tools/checkstyle/checkstyle-metadata.xml), [example2](https://github.com/checkstyle/sonar-checkstyle/blob/master/src/main/resources/org/sonar/plugins/checkstyle/rules.xml)) of each Module of checkstyle. This is very error prone approach and delays release of plugins with new core/validation functionality.

Update of checkstyle core library in plugin should be deal of version bump somewhere in properties without any other files updates.

Projects that do have such metadata are [Eclipse](https://github.com/checkstyle/eclipse-cs) and [SonarQube](https://github.com/checkstyle/sonar-checkstyle) plugins, there might be more plugins outside of checkstyle organization or more plugins would consider to implement config builder in target system.

Module metadata (description of module, all properties, description of them, default values, possible values, ….) required by plugins (eclipse-cs, sonar) already exists in javadoc and xml files for website.

It is required to generate metadata files from javadoc of specific set of classes and place them as resources in result JAR. Additionally provide util functionality to read such files content. During this project, both plugins (eclipse-cs, sonar) should be updated to read metadata from checkstyle jar and do not have any data that core library already have. As final step It would be good to generate site files that contains documentation of modules (just another form of metadata) from such metafiles.

More details:
https://groups.google.com/forum/#!msg/checkstyle-devel/UeboJR0evSU/8nuQ3o-2kM8J

https://github.com/checkstyle/checkstyle/wiki/Checkstyle-GSoC-2017-Project-Ideas#project-name-generation-of-web-site-content-for-all-checkstyle-modules-from-javadoc
