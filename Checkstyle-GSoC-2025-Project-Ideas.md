* [AI-Powered XPath Generator for Checkstyle Suppressions](#project-name-ai-powered-xpath-generator-for-checkstyle-suppressions)
* [Improve Modules used in Google Style](#project-name-improve-modules-used-in-google-style)
* [Auto-fix Module](#project-name-auto-fix-module)
* [Markdown Javadoc Support](#project-name-markdown-javadoc-support)
* [Improve Performance of Html-formatted Javadoc parser and create new Markdown Javadocs parser](#project-name-improve-performance-of-html-formatted-javadoc-parser-and-create-new-markdown-javadocs-parser)
* [Optimization of distance between methods in single Java class](#project-name-optimization-of-distance-between-methods-in-single-java-class)
* [Reconcile formatters of Eclipse , NetBeans and IntelijIdea IDEs by Checkstyle config](#project-name-reconcile-formatters-of-eclipse--netbeans-and-intellij-idea-ides-by-checkstyle-config)
* [Coverage of Documentation Comments Style Guide and performance improvement](#project-name-coverage-of-documentation-comments-style-guide-and-performance-improvement)
* [Open JDK Code convention coverage](#project-name-open-jdk-code-convention-coverage)
* [Spellcheck of Identifiers by English dictionary](#project-name-spellcheck-of-identifiers-by-english-dictionary)
* [Patch Suppression improvement](#project-name-patch-suppression-improvement)
* [Extend Checker Framework Integration](#project-name-extend-checker-framework-integration)
* [New ANTLR Grammar for Javadoc Comments](#project-name-new-antlr-grammar-for-javadoc-comments)


* [Upgrade dependencies to use latest version of libraries and use their features](#project-name-upgrade-dependencies-to-use-latest-version-of-libraries-and-use-their-features)
* [Enhance Mutation Testing Coverage](#project-name-enhance-mutation-testing-coverage)
* [Eliminate Maven Plugin Usage](#project-name-eliminate-maven-plugin-usage)
* [Automated Website Generation](#project-name-automated-website-generation)

***

### Project Name: AI-Powered XPath Generator for Checkstyle Suppressions

**Skills required**:
- Java (advanced)
- Knowledge of XPath
- Experience with machine learning frameworks
- Basic understanding of Abstract Syntax Trees (AST)
- Familiarity with Docker

**Project goal**:
Develop a local LLM-based solution that generates optimal XPath queries to suppress specific Checkstyle violations based on user prompts, violation details, and code context.

**Project size**: large (350 hours)

**Complexity Rating**: hard

**Mentors**: Ruslan Diachenko, Roman Ivanov, Andrei Paikin, Timur Tibeyev

**Description**:
Creating XPath expressions to suppress Checkstyle violations is a complex task requiring deep understanding of both XPath syntax and AST structure. This leads to either overly broad suppressions hiding important issues or overly specific rules needing frequent updates. This project aims to create an AI-powered system to convert Checkstyle violations and user instructions into precise XPath expressions for violation suppression. The core focus is on developing a containerized LLM-based solution that can understand both the violation context and user intent to generate accurate XPath queries.

A preliminary [proof of concept (PoC)](https://github.com/rdiachenko/checkstyle-xpath-llm-poc) demonstrates the basic feasibility of using LLMs for XPath generation. While this PoC serves as an experimental starting point, the GSoC project will require a complete redesign and implementation to create a production-ready solution.

**Deliverables**:
- Containerized LLM-based solution for XPath generation
- Command-line interface for basic interaction
- Basic documentation for setup and usage
- Fix for all issues with "xpath" label in the Checkstyle repository


**QnA**: https://discord.com/channels/845645228467159061/1338507765207007242 ([invite](https://discord.gg/FWBzr9kZZE))


***

### Project Name: Upgrade dependencies to use latest version of libraries and use their features 

**Skills required**: Java, Groovy, BASH, continuous integration, basic understanding of testing principles

**Project goal**: upgrade our jdk to 17 and 21, bump all other dependencies

**Project size**: medium (175 hours)

**Complexity Rating**: intermediate

**Mentors**: Roman Ivanov, 

**Description**:

we use jdk11, whole world already use jdk21 , we need to bump minimal jdk usage to jdk17 and than to jdk21.
Bump version of apache doxia, and other dependencies. 

**Deliverables**:

- bump jdk dependency
- bump for doxia dependencies
- bump for intelij idea inspection
- check if we can use BOMs for dependency management 
- activate Checks UnusedLambdaParameterShouldBeUnnamed, UnusedCatchParameterShouldBeUnnamed, SealedShouldHavePermitsList, WhenShouldBeUsed, MissingNullCaseInSwitch 
- [use maven wrapper](https://maven.apache.org/wrapper/)
- migrate our code base to new nio jdk api - https://github.com/checkstyle/checkstyle/issues/16155
- create module-info.java, see initial activity https://github.com/checkstyle/checkstyle/pull/14139

**QnA**: https://discord.com/channels/845645228467159061/1338509064669495377 ([invite](https://discord.gg/BgSrwjRmtj))


***

### Project Name: Markdown Javadoc Support

**Skills required:** Java, basic understanding of testing principles, basic understanding of static analysis

**Project type:** new feature implementation.

**Project goal:** Integrate support for Markdown Javadoc comments in Checkstyle.

**Project size:** large (350 hours)

**Complexity Rating:** hard

**Mentors**: Roman Ivanov, Nick Mancuso

**Description:**

 With the introduction of [JEP 467](https://openjdk.org/jeps/467), Java supports Markdown-style documentation comments. 
 This feature modernise Java's documentation capabilities but is not currently supported in Checkstyle.
 The current Javadoc parsing in Checkstyle is tightly coupled to the traditional `/** ... */` syntax and HTML-based formatting,
 presenting challenges in extending support for Markdown's structure. 
 This project aims to enhance Checkstyle by introducing new grammar and update exisiting checks to support Markdown Javadoc comments.
 
**Deliverables**

- New implementation of grammar for Markdown Javadoc Comments
- New tokens to identify and validate elements specific to Markdown Javadoc syntax.
- New Checkstyle Checks for new format of javadoc, ideas on what should be validated should be taken from existing Checks.
- Creation of new checks (if necessary): Create new checks to enforce Markdown-specific best practices.

**QnA**: https://discord.com/channels/845645228467159061/1338509670255562772 ([invite](https://discord.gg/8Pwv8RPKqs))



***

### Project Name: Improve Performance of Html-formatted Javadoc parser and create new Markdown Javadocs parser

**Skills required:** strong Java, deep understanding of testing principles, understanding of how language grammar works 

**Project type:** improvement and new feature implementation.

**Project goal:** improve Performance of Html formatted Javadoc Check and parsing support of Markdown Javadocs.

**Project size:** large (350 hours)

**Complexity Rating:** hard

**Mentors**: Roman Ivanov

**Description:**

 Performance improvement of existing javadoc parser are expected, see details at https://github.com/checkstyle/checkstyle/issues/11193 .

 With the introduction of [JEP 467](https://openjdk.org/jeps/467), Java supports Markdown-style documentation comments. 
 This feature modernise Java's documentation capabilities but is not currently supported in Checkstyle.
 This project aims to enhance Checkstyle by introducing new grammar, implementation of few basic validations just as prove of concept and example of new parser posibilities.
 
**Deliverables**

- Improved implementation of html based javadoc Checks, possible breaking changes is fine.
- Update for all AST based existing Checks to use new html based parser (we can update some Checks only if there will be time constraints).
- New implementation of grammar for Markdown Javadoc Comments
- New tokens to identify and validate elements specific to Markdown Javadoc syntax.
- Few Checkstyle Checks for new format of javadoc, ideas on what should be validated should be taken from existing Checks.
- New documentation html page to explain how to write Check for markdown javadoc validation.

**QnA**: https://discord.com/channels/845645228467159061/1338849908211580969 ([invite](https://discord.gg/FN5mUX2YmH))


***

## Project Name: Improve Modules used in Google Style

**Skills required**: Java, basic understanding of testing principles, basic understanding of static analysis

**Project goal**: improve quality of google style guide implementation

**Project size**: large (350 hours)

**Complexity Rating**: hard

**Mentors**: Roman Ivanov, Mauryan Kansara, Daniel Mühlbachler,

**Description:**

During [GSoC'24](https://summerofcode.withgoogle.com/archive/2024/projects/PXCAPK07), we successfully updated our implementation of google style guide to the latest version ( [03 Feb 20222](https://github.com/google/styleguide/commit/49488412b2f59843fce2433bd834a3fd9700604e) ).
[google_checks.xml](https://github.com/checkstyle/checkstyle/blob/master/src/main/resources/google_checks.xml) is the configuration file where our google java style guide is implemented.
Though we have covered almost all rules of the google style guide, users have reported bunch of issues pointing out flaws in our implementation, these issues are labeled as [google style](https://github.com/checkstyle/checkstyle/labels/google%20style) issues, we need to solve them.
On top of this, we have few rules which we are not able to completely follow/implement, they are marked with "Blue Tick" in our [coverage page](https://checkstyle.org/google_style.html#Coverage_table),
we need to find a way to reduce such blue ticks rules and improve our coverage.

**Deliverables:**

- Resolve all issues labeled as [google style](https://github.com/checkstyle/checkstyle/labels/google%20style)
- Reduce "Blue Tick" rules by analyzing the rule and our coverage for that rule and provide solutions for them.
- Investigate the issues related to Modules/Checks in issue tracker of Checkstyle repository which are used in [google_checks.xml](https://github.com/checkstyle/checkstyle/blob/master/src/main/resources/google_checks.xml),
if the Module/Check configuration found in the issue is same as present in [google_checks.xml](https://github.com/checkstyle/checkstyle/blob/master/src/main/resources/google_checks.xml) then that issue is qualified for the project,
it should be reported to us and marked by [google style](https://github.com/checkstyle/checkstyle/labels/google%20style) label.
- We already have started process of triaging issues which affects user experience, they're listed at: https://github.com/orgs/checkstyle/projects/10, this work should be continued and finished.

**QnA**: https://discord.com/channels/845645228467159061/1338510140277522442 ([invite](https://discord.gg/EqbuAmZA3q))


***

### Project Name: Auto-fix Module

**Skills required**: intermediate Java 

**Project type**: new feature implementation.

**Project goal**: implement new module, test it on real projects

**Project size**: large (350 hours)

**Complexity Rating**: hard

**Mentors**: Roman Ivanov, Baratali Izmailov

**Description**:
Checkstyle is known as tool that raises numerous minor issues. There are so many of these and they are so minor that it is hard to find time and engineer to fix them. Most of the issues are so easy to fix but navigation to certain part of the code and making the fix takes time. Engineers could spend this time doing something more valuable. Implementation of an auto-fix functionality could significantly simplify introduction of checkstyle to project as it will do most tedious work automatically.

The major part of checkstyle violations are specifically targeting the formatting of the code. It is often that IDE formatting settings are not in sync with the checkstyle configuration. The IDE can fix the code itself as part of it’s auto-formatting. The same should be done by Checkstyle. Each Check that is targeting the formatting part of the code should have “Fix” functionality built-in. This functionality will convert the code with the violation to compliant code without any user interaction. Such functionality is in huge demand by users.

In scope of this project, it is required to review all existing functionality of auto-fix of code in plugins and tools to learn challenges they have and see the whole list of requirements to resolve such a task. Make implementation of auto-fix for formatting Checks as part of a special Module that takes all reported violations and fix them that will support auto-fix. If the resulting functionality proves to be easy to maintain, and might be reused by checkstyle plugins, then propose API changes can be brought to the core library and allow any plugins to reuse it. 

More details at https://github.com/checkstyle/checkstyle/issues/7427

Links to similar tools: https://docs.openrewrite.org/tutorials/automatically-fix-checkstyle-violations, https://github.com/solven-eu/cleanthat

Ai autofix for checkstyle: https://link.springer.com/article/10.1007/s10664-021-10107-0

Auto fix in Eclipse https://github.com/checkstyle/eclipse-cs/pull/566/files#diff-13e277cb135ea2a474dad0b4ac46b5cb020f9c03a2eb6676b15de010f8aec369R549

OpenRewrite project - example of enabling at eclipse-cs https://github.com/checkstyle/eclipse-cs/pull/805

**Deliverables**:
- selection of existing library that will do code modification or making our own implementation
- defining api for triggering code changes
- selection of Checks that can produce violations that are auto fixable
- implementation of auto fix for selected Checks
- find a model to avoid conflicts of auto fixes

**QnA**: https://discord.com/channels/845645228467159061/1214569225247793282 ([invite](https://discord.gg/F6MkcwvZT8))

***





### Project Name: Optimization of distance between methods in single Java class

**Skills required**: basic Java , good analytical abilities, good background in mathematics.

**Project type**: new feature implementation.

**Project goal**: to make quality practices automated and publicly available.

**Project size**: large (350 hours)

**Complexity Rating**: hard

**Mentors**: Roman Ivanov, Baratali Izmailov, Ruslan Diachenko

**Description**:

This task is ambitious attempt to improve code read-ability by minimizing user jump/scrolls in source file to look at details of method implementation when user looks at method first usage.

It is required to analyse a lot of code and find a model to minimize distance between methods first usage and method declaration in the same file and respect users preferences to keep grouped overloaded and overridden methods together. Some other preferences may appear during investigation of open-source projects.

First step is already done by our team, we created a web service that already calculate distances between methods and make [DSM](https://en.wikipedia.org/wiki/Design_structure_matrix) matrix to ease analysis - [methods-distance](https://github.com/sevntu-checkstyle/methods-distance). We already practice it in our project.

As a second step it is required to use a matrix of distances between methods and optimize it by some empiric algorithm to allow user define expected model of class by arguments. This will allow to use this algorithm as a Check to enforce code structure automatically during build time.

**Prove of necessity**: we have a number of PRs where contributors put new methods at any possible place in a class but better place is close to first usage. [Example #1](https://github.com/checkstyle/checkstyle/pull/2845#issuecomment-176775813), [Example #2](https://github.com/checkstyle/checkstyle/pull/1518#issuecomment-137070056), [Example #3](https://github.com/checkstyle/checkstyle/pull/1228#issuecomment-113699926), ....

**Deliverables**:
- new Checkstyle's Check with optimization algorithm to share the algorithm with whole java community.
- analytical report that proves reason why default values for Check parameters are selected  
- article with all details of analysis and algorithm details;

**QnA**: https://discord.com/channels/845645228467159061/1214569693336182864 ([invite](https://discord.gg/F6MkcwvZT8))

***


### Project Name: Reconcile formatters of Eclipse , NetBeans and IntelliJ IDEA IDEs by Checkstyle config.

**Skills required**: basic Java.

**Project type**: new feature implementation, analysis of existing IDE features.

**Project goal**: to make well-known quality practices publicly available.

**Project size**: large (350 hours)

**Complexity Rating**: hard

**Mentors**: Roman Ivanov, Andrei Paikin, Mauryan Kansara

**Description**:

Usage of different IDEs in the same team is already a serious problem, as different IDEs format code base on their own rules and configurations. Unwanted formatting changes happen to code which complicate code-review process. Problem become more acute when project use static analysis tool like Checkstyle that has a wide range of code formatting Checks.
 
It is required to make it possible to use the same Checkstyle config to work in IDEs without conflicts with IDEs internal formatters.
This will help team members be independent on IDE choice but at the same time keep the same format and code style throughout the team.

Main focus of this project is the analysis of formatting abilities of IDEs (indentation, imports order, declaration order, separator/operator wrap, .....) . Update existing Checkstyle Rules to be able to work in the similar and non-conflicting way.

**Deliverables**:
- create configuration for IDEs for Checkstyle project to let Checkstyle team use it and auto-format code to conform with checkstyle_check.xml file that is used by Continuous Integration.
- create Checkstyle config that follows default Eclipse formatting + inspection rules
- create Checkstyle config that follows default IntelliJ IDEA formatting + inspection rules
- create Checkstyle config that follows default NetBeans formatting + inspection rules
- Deep refactoring of Indentation Check to fix its numerous problems. 


**Prove of necessity**: [mail-list post #1](https://groups.google.com/forum/#!searchin/sevntu-checkstyle/formatter/sevntu-checkstyle/tl7ZKsk-Lss/UK0IAvb-j7oJ), [mail-list post #2](http://checkstyle.2069334.n4.nabble.com/CheckStyle-to-Eclipse-formatter-td2070054.html), [mail-list post #3](https://groups.google.com/forum/#!searchin/checkstyle/Idea/checkstyle/7zJ4drblSd8/fu1kyJHMGpAJ) , [discussion #1](https://github.com/google/styleguide/issues/27#issuecomment-104002872) 

**QnA**: https://discord.com/channels/845645228467159061/1214571037451100180 ([invite](https://discord.gg/F6MkcwvZT8))

***


### Project Name: Open JDK Code convention coverage

**Skills required**: basic Java.

**Project type**: new feature implementation.

**Project goal**: to make well-known quality practices publicly available.

**Project size**: large (350 hours)

**Complexity Rating**: hard

**Mentors**: Roman Ivanov, Baratali Izmailov, Daniel Mühlbachler, Mauryan Kansara

**Description**:

[OpenJdk Code Convention](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html) was one of the first guidelines on how to write Java code. OpenJdk Code Convention is marked as outdated (because of date of last update made in it) but best practices described there do not have an expiration date. [New OpenJDK Java Style Guidelines](http://cr.openjdk.java.net/~alundblad/styleguide/) is close to the final version and most likely will be successor of OpenJdk Code Convention. But there is a number of projects in Apache that still follow OpenJdk rules, so both configurations are in need by community.

OpenJdk Code Convention is already partly covered by Checkstyle, known as Sun Code Convention. A lot of validation Rules were added and changed in Checkstyle from the time when Sun's configuration was created ([2004 year](https://github.com/checkstyle/checkstyle/commits/18f6ebbcad23e88e3ae30fc79be464b8b7772a0d/sun_checks.xml)). 

During the project it is required to review both documents in detail and prove publicly that Checkstyle covers all guideline rules. Missed functionality needs to be created, blocking bugs need to be fixed. Page [OpenJdk Java Style Checkstyle Coverage](http://checkstyle.sourceforge.net/sun_style.html) needs to be updated. New page "New OpenJDK's Java Style Checkstyle Coverage" need to be created. Both pages need to be formatted in the same way as it is done for [Google's Java Style Checkstyle Coverage](http://checkstyle.sourceforge.net/reports/google-style/guava/).


**Prove of necessity**: [javadoc issues on github](https://github.com/checkstyle/checkstyle/issues?labels=javadoc&page=1&state=open); [results of open survey](https://www.surveymonkey.com/results/SM-8MYVFYL7/); [request from users for Openjdk coverage support](https://github.com/checkstyle/checkstyle/issues/6490).

**Deliverables**:
- embedded config file with all modules that are required for coverage
- html page that explains how each paragraph in style guide is covered by Checkstyle 

**QnA**: https://discord.com/channels/845645228467159061/1214571550783840307 ([invite](https://discord.gg/F6MkcwvZT8))

***

### Project Name: Coverage of Documentation Comments Style Guide and performance improvement

**Skills required**: basic Java.

**Project type**: new feature implementation.

**Project goal**: to make well-known quality practices publicly available.

**Project size**: large (350 hours)

**Complexity Rating**: hard

**Mentors**: Roman Ivanov, Baratali Izmailov, Mauryan Kansara

**Description**:

Project will mainly be focusing on automation of [Documentation Comments (javadoc) guidelines](http://www.oracle.com/technetwork/articles/java/index-137868.html) by Checkstyle Checks. Reliable comments parsing  was a major improvement in Checkstyle during GSoC 2014, archived results need to be reused to reliably implement automation of Javadoc best practices.

Separate configuration file with newly created Checks need to be created. Best practices in documentation make sense not for all projects. Javadoc validation matters only for library projects that need to expose online documentation in web publicly.

Performance improvement of existing javadoc parser are expected, see details at https://github.com/checkstyle/checkstyle/issues/11193 .

**Deliverables**:
The result of this project will be a configuration file with the maximum possible coverage of Comment style guide. Report should look like [Google's Java Style Checkstyle Coverage](http://checkstyle.sourceforge.net/google_style.html).
Performance improvements of javadoc parsing.
If there will be time left we can focus on coverage of guidelines from https://blog.joda.org/2012/11/javadoc-coding-standards.html

**Prove of necessity**: [javadoc issues on github](https://github.com/checkstyle/checkstyle/issues?labels=javadoc&page=1&state=open).

**QnA**: https://discord.com/channels/845645228467159061/1214571282776064130 ([invite](https://discord.gg/F6MkcwvZT8))

***

### Project Name: Spellcheck of Identifiers by English dictionary 

**Skills required**: intermediate Java.

**Project type**: new feature implementation.

**Project goal**: implement spell checking for java code for all identifiers .

**Project size**: large (350 hours)

**Complexity Rating**: hard

**Mentors**: Roman Ivanov, Andrei Paikin

**Description**:

The correct spelling of words in code is very important, since a typo in the name of method that is part of API could result in serious problem.
Mistakes in names also make reading of code frustrating and misleading, especially when a typo in one letter makes developer to read javadoc or even implementation of the method.
Two most popular IDEs (Eclipse and IntelliJ IDEA) already have spell-check ability. It will be beneficial for Checkstyle to have the same functionality that could be used in any Continuous Integration system by Command Line Interface or as part of build tool (maven, ant, gradle, ....) with wide range of options to customize to users needs.
Features of existing spell-checkers need to be analyzed -  
[IntelliJ IDEA Spellchecking](https://www.jetbrains.com/help/idea/using-code-editor.html#spellchecking) , 
[Eclipse Spelling](http://help.eclipse.org/mars/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Freference%2Fref-36.htm). 
There are numbers of open-source projects that do spell-check. It is ok to reuse them if license is compatible. Examples: https://code.google.com/archive/p/bspell/ , http://www.softcorporation.com/products/spellcheck/, ...
https://github.com/giraciopide/shellcheck-maven-plugin, https://github.com/codespell-project/codespell

**Deliverables**:
- regular Checkstyle module that does validation
- such module should be applied to all sources of our Code
- disablement of shell based implemnetation of spellcheck in our project for java sources.
- documentation on how to use module

**QnA**: https://discord.com/channels/845645228467159061/1214572273038786631 ([invite](https://discord.gg/F6MkcwvZT8))

***


### Project Name: Automated Website Generation

**Skills required**: Java, basic understanding of testing principles, technical writing, continuous integration

**Project goal**: organize documentation and automate its maintenance

**Project size**: large (350 hours)

**Complexity Rating**: intermediate

**Mentors**: Roman Ivanov, Daniel Mühlbachler,Mauryan Kansara

**Description**:

This project is designed to tackle the persistent challenge of
maintaining accurate and current documentation in our dynamic development environment. Acknowledging the limitations of
manual documentation processes, this initiative introduces automation to streamline content creation, with a focus on
ensuring consistent formats and robust verification checks. The project's goal is to provide users with reliable,
standardized, and regularly updated information while equipping contributors with templates and automated tools to
simplify the incorporation of details for new modules. By elevating documentation practices, this project aligns with
industry best practices, fostering clarity for both users and contributors within the Checkstyle project.

**Deliverables**:

- migration to latest maven site plugin and doxia library.
- Reusage of xdoc templates model that we already have.
- Introduction of description macros that would take content from javadoc of module   
- Resolution of edge cases in documentation generation
- Extend and make consistent all check usage examples
- Reduce/eliminate manual documentation updates for examples
- Introduce checks to ensure that all configuration options are covered in examples
- Moving website generation logic to separate project to avoid extra classes and dependencies in checkstyle jar artifact.
- HTML Enhancements for our website to ease navigation and user experience by [search toolbar](https://github.com/checkstyle/checkstyle/discussions/16214) 

**QnA**: https://discord.com/channels/845645228467159061/1214574452021530686 ([invite](https://discord.gg/F6MkcwvZT8))



***

### Project Name: Enhance Mutation Testing Coverage

**Project goal**: reduce technical debt and improve code quality

**Skills required**: Java, basic understanding of testing principles

**Project size**: large (350 hours)

**Complexity Rating**: intermediate

**Mentors**: Roman Ivanov, Daniel Mühlbachler, Mauryan Kansara

**Description**:

Checkstyle has recently enriched its mutation testing suite with a set of
new [mutators](https://pitest.org/quickstart/mutators/) powered by [pitest](https://pitest.org/), a state-of-the-art
mutation testing system renowned for providing gold standard test coverage in Java and the JVM. This project focuses on
a meticulous review of suppressions employed within Checkstyle to manage pitest violations, aiming to identify
opportunities for new tests or adjustments to existing ones that can effectively resolve these suppressions. The
objective is to ensure the continued functional soundness of the code, potentially involving a deep dive into module
logic to facilitate test identification and contribute to the resolution of suppression-related issues.

**Deliverables**:

- Review of existing suppressions of pitest survivals
- New tests or improvements to existing tests
- Resolution of 100% of existing suppressions
- usage of new mutators https://docs.arcmutate.com/docs/extended-operators.html
- Documentation, including examples

**QnA**: https://discord.com/channels/845645228467159061/1214573720056762468 ([invite](https://discord.gg/F6MkcwvZT8))

***

### Project Name: Eliminate Maven Plugin Usage

**Skills required**: Java, Groovy, Maven

**Project goal**: remove all usages of maven-checkstyle-plugin in our tools

**Project size**: medium (175 hours)

**Complexity Rating**: intermediate

**Mentors**: Roman Ivanov, Daniel Mühlbachler,

**Description**:

Checkstyle serves as a widely used library across various tools, with a notable dependency on
the [maven-checkstyle-plugin](https://maven.apache.org/plugins/maven-checkstyle-plugin/) for continuous integration and
regression testing. However, this reliance on an external tool has restricted our ability to introduce breaking changes
to the Checkstyle project, given the potential disruptions it causes in testing. Consequently, we've had to implement
workarounds to maintain the connection and dependence on the maven-checkstyle-plugin. To foster autonomy and minimize
dependencies, Checkstyle is undertaking efforts to break away from this plugin and shift towards relying solely on tools
under our maintenance. The list of connected issues below outlines specific areas that require modification to
facilitate this transition.

**Deliverables**:

 - Remove all usages of maven-checkstyle-plugin in our tools
 - Update documentation to reflect changes
 - Update build, CI, and regression testing to use internal tools exclusively

**Connected Issues**:
 - [Launch/Diff Groovy should remove use of maven-checkstyle-plugin](https://github.com/checkstyle/contribution/issues/273)
 - [Convert sevntu-checkstyle-check to ant run](https://github.com/checkstyle/checkstyle/issues/5385)
 - [Convert regressions that use maven-checkstyle-plugin to CLI based](https://github.com/checkstyle/checkstyle/issues/11602)

**Example of Plugin Issue**: [Upgrade XML logger to XML 1.1](https://github.com/checkstyle/checkstyle/issues/5168)

**QnA**: https://discord.com/channels/845645228467159061/1214574180591214592 ([invite](https://discord.gg/F6MkcwvZT8))


***

### Project Name: Patch Suppression improvement

**Skills required**: basic Java 

**Project type**: extension of existing feature implementation.

**Project goal**: implement new strategies for existing filter/suppression module or improve existing 

**Project size**: large (350 hours)

**Complexity Rating**: hard

**Mentors**: Roman Ivanov, Ruslan Diachenko

**Description**:
Introducing Checkstyle to a project can be a challenging and NOT an easy job, especially when a project has massive amount of code, very active in development, and there are no resources to start a new process of code cleanup. It may require an extensive effort, especially when there is legacy code from previous contributors that becomes a monotonous job, that everyone tries to avoid. It is easy to say how code should look like, but may be hard to actually enforce rules in existing codebase.

For example [Guava is not following google style](https://github.com/google/guava/issues/1891), and it is easy to say how code should look like but hard to assign somebody to fix ALL problems from previous contributors. It is very boring activity that all will try to avoid. [Good practice from openjdk](http://cr.openjdk.java.net/~alundblad/styleguide/index-v6.html#toc-when-to-reformat-code) actually discourage code changes without good reason. 

Better approach is to let existing code be as is and validate only new code. Checkstyle already has a wide array of filter functionality that could suppress certain violations if user classify a violation as “won’t fix”. Just getting started with setting up the initial suppressions still requires a huge effort to review all the violations, or organize a team on special cleanup process.

This project was originally done at [GSOC 2020](https://github.com/checkstyle/checkstyle/wiki/Checkstyle-GSoC-2020-Project-Ideas#project-name-patch-suppression), but during usage of this [project](https://github.com/checkstyle/patch-filters) we found problems that 
checkstyle violations are still going beyond changed code that creates avalanche of change so it complicate usage of it in real project. 

We need to invest focus on parsing of patch files to get more precise location of changes and be able skip violation if fix for it goes outside of changed lines. For example: user changing line wrapping of long signature of method and we should not demand decreasing of amount of parameters or fixing names, as this will trigger changes in other part of code.

As proof of success for this project, it is required to get some open source project onboard to use checkstyle and this new feature. It would be good to try collaborate one more time with Guava project or we can ask our friends in Eclipse-CS or Spring or Hbase project.

**Deliverables**:
- new Filter in Chekstyle that is applied to our code base.
- documentation on how to use new filter.
- apply filer to eclpse-cs project to work on each update (address feedback from usage). 

**QnA**: https://discord.com/channels/845645228467159061/1214572538043043890 ([invite](https://discord.gg/F6MkcwvZT8))

***

### Project Name: Extend Checker Framework Integration

**Skills required**: Java, basic understanding of testing principles, basic understanding of Java type system

**Project goal**: Further usage of Checker Framework and increase internal knowledge base

**Project size**: large (350 hours)

**Complexity Rating**: hard

**Mentors**: Roman Ivanov

**Description**:

The goal of this project is to advance the integration of the [Checker Framework](https://checkerframework.org/) into our existing codebase, enhancing
code quality, correctness, and maintainability. In addition to refining the setup already present in our build, the
project will focus on incorporating the Checker Framework's type system into key components of our code and creating
comprehensive documentation and best practices to guide developers in utilizing the framework effectively.

**Deliverables**:

- Integrate Checker type system with codebase
- Refine existing build
- Develop internal documentation about our usage of Checker
- Provides examples, guidelines and best practices for developers to follow

**QnA**: https://discord.com/channels/845645228467159061/1214572824736571472 ([invite](https://discord.gg/F6MkcwvZT8))


***

### Project Name: New ANTLR Grammar for Javadoc Comments

**Skills Required**: Java, understanding of testing principles, static analysis, and language grammar.

**Project Type**: New feature implementation.

**Project Goal**: Develop a new ANTLR-based parser for Javadoc comments to improve performance and maintainability.

**Project Size**: Large (350 hours)

**Complexity Rating**: Hard

**Mentors**: Roman Ivanov, Nick Mancuso

**Description**:

The need for a new parser has been discussed multiple times due to growing issues with the old implementation(e.g., [Performance Issue 1](https://github.com/checkstyle/checkstyle/issues/11193), [Performance Issue 2](https://github.com/checkstyle/checkstyle/issues/1064)).
This project introduces a new ANTLR-based grammar for parsing Javadoc comments in Checkstyle. 
The existing Javadoc parser becomes inefficient and hard to maintain.
making Javadoc validation a bottleneck. By replacing it, we aim to improve performance, accuracy, and maintainability while ensuring compatibility with existing Javadoc checks.
The existing AST-based Javadoc checks will be incrementally migrated to the new parser, ensuring a seamless transition. Additionally, the old parser will be deprecated, allowing Checkstyle in the future to fully rely on the new parser for better maintainability. 

Speeding up Javadoc parsing will enable users to run Checkstyle more frequently without performance concerns, making Javadoc checks easier to integrate into code reviews and build cycles. Currently, enabling any Javadoc check significantly increases validation time, making it frustrating to use. The new parser aims to resolve this issue.


**Deliverables**:

- A maintainable and effiecent ANTLR grammar for Javadoc comments.
- Update for all AST-based existing Checks to use the new parser (we can update some Checks only if there will be time constraints), possible breaking changes is fine.
- Update for all non-AST checks to use the new paresr (we can update some Checks only if there will be time constraints).
- Deprecation Plan: Transition strategy for phasing out the old parser.
- New documentation to help the community understand new parser and contribute to the migration process.

**QnA**: https://discord.com/channels/845645228467159061/1338849908211580969 ([invite](https://discord.gg/FN5mUX2YmH))
