We passed to gsoc 2014. 3 projects participated.

====================================

### Project Name: ANTLR grammar for Java 8 features

**Accepted student**: [Ilja Dubinin](https://github.com/sabaka)

**Mentor**: [Ivan Sopov](https://github.com/isopov)

**Backup mentor**: [Roman Ivanov](https://github.com/romani)

**Skills required**:
- Java (good)
- [ANTLR](http://en.wikipedia.org/wiki/ANTLR) library or understanding of [syntactic analysis](http://en.wikipedia.org/wiki/Parsing) (good)

**Project type**: changes in Checkstyle's Java syntax grammar and update of existing functionality in order to support introduced changes.

**Project goal**: update Java ANTLR grammar in Checkstyle to support [Java 8](https://jdk8.java.net/) syntax changes.

**Description**:

Checkstyle is a project that helps software developers to conform with the predefined style in Java code formatting and some best practices. Validation process in Checkstyle relies on correct parsing of Java source file which helps to build an accurate [parse tree](http://en.wikipedia.org/wiki/Parse_tree).

Java8 introduces a [few features](https://www.jcp.org/en/jsr/detail?id=337#3) (paragraph "Section 3: Contributions") that cause Java language syntax changes: [Lambda](https://jcp.org/en/jsr/detail?id=335), [Annotations on Java Types](https://jcp.org/en/jsr/detail?id=308).

The goal of this project is to add support of [Java 8](https://jdk8.java.net/) syntax changes to Checkstyle and allow developers to keep on using it when switching to Java 8, as right now Checkstyle does not work on java files that use features introduced in Java8. 

Updated grammar will be available for all other projects that are interested in parsing of Java files, as ANTLR grammar is common for all implementations and is not specific to Checkstyle.

If students finish this task before the dead line, the rest of the time will be spent on updating [ANTLR](http://www.antlr.org/) library to version 4. There are already some attempts to create Java 7 grammar in [ANTLR 4](https://github.com/antlr/grammars-v4/tree/master/java).

**Prove of necessity**: [issue on github](https://github.com/checkstyle/checkstyle/issues/10), [results of open survey](https://www.surveymonkey.com/s_thankyou.aspx?sm=4tWGSNdh9b3q374X2%252f40nTpjFwikUIyM%252beE%252f6ngLYSY%253d)

====================================

###Project Name: ANTLR grammar for comments and Documentation comments (JavaDocs)

**Accepted student**: [Baratali Izmailov](https://github.com/baratali)

**Mentor**: [Daniil Yaroslavtsev](https://github.com/daniilyar)

**Backup mentor**: [Terence Parr](https://github.com/parrt) (author of ANTLR)

**Skills required**:
- Java (good)
- [ANTLR](http://en.wikipedia.org/wiki/ANTLR) library or understanding of [syntactic analysis](http://en.wikipedia.org/wiki/Parsing) (good)

**Project type**: changes in Checkstyle's Java syntax grammar and update of existing functionality in order to support introduced changes. 

**Project goal**: add reliable parsing support of comments and Documentation comments (special format of comments that is used by [JavaDoc](http://en.wikipedia.org/wiki/Javadoc) tool) to Checkstyle's Java grammar. Which will allow Checkstyle to validate comments usage in code and let other developers write their custom validation rules based on ready-to-use [parse tree](http://en.wikipedia.org/wiki/Parse_tree) (as it is done with java code now).

**Description**:

There is an [official recommendation](http://www.oracle.com/technetwork/java/javase/documentation/index-137868.html) from Oracle on how to write JavaDoc comments, but there is no tool that checks comments usage and restricts/enforces comments style/format. [Oracle's tool DocCheck](http://www.oracle.com/technetwork/java/javase/documentation/index-137868.html#doccommentcheckingtool), that was used before is deprecated now.

Checkstyle has [few validation rules](http://checkstyle.sourceforge.net/config_javadoc.html) for JavaDoc comments those implementation were done based on separate java file parsing with usage of [Regular expressions](http://en.wikipedia.org/wiki/Regular_expression), that is not reliable and error prone approach.
Absence of comments and JavaDoc comments grammar in Checkstyle have purely [issue](https://groups.google.com/forum/#!topic/checkstyle-devel/vwaV8dc4pYw) of time. Today JavaDoc comments is must have documentation technique for most libraries and frameworks. This fact puts JavaDoc format to position which is very close Java language specification. 

To implement reliable parsing we need add support of comments to grammar level, that will build accurate parse tree. This would let developers to implement validation rules to ensure best practices of comments usage and easily customize validation in accordance with specific to team requirements. Right now there a lot of recommendation written on paper in additon to Oracle's
([Google C++ Style Guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml#Comments), [Doxygen documentation tool recommendations](http://www.doxygen.nl/docblocks.html), [Code Complete Second Edition, Steve McConnell, chapter #32](http://www.slideshare.net/pdforigin/code-complete-second-edition-pdf), [Javadoc coding standards, Stephen Colebourne](http://blog.joda.org/2012/11/javadoc-coding-standards.html)), but there are no tools that ensure compliance with these recommendations.

If parse tree structure is changed we need to update [all existing Checks](http://checkstyle.sourceforge.net/availablechecks.html) to support new tree elements appearance.

Updated grammar will be available for all other projects that are interested in Java files parsing, as ANTRL grammar is common for all usages and is not specific to Checkstyle.

**Prove of necessity**: [bugs on SourceForge](https://sourceforge.net/p/checkstyle/bugs/search/?q=!status%3Awont-fix+%26%26+!status%3Aclosed+%26%26+labels%3AJavaDoc),[feature request on SourceForge](https://sourceforge.net/p/checkstyle/feature-requests/search/?q=!status%3Awont-fix+%26%26+!status%3Aclosed+%26%26+labels%3AJavaDoc),[issues on github](https://github.com/checkstyle/checkstyle/issues?labels=javadoc&page=1&state=open), [results of open survey](https://www.surveymonkey.com/s_thankyou.aspx?sm=4tWGSNdh9b3q374X2%252f40nTpjFwikUIyM%252beE%252f6ngLYSY%253d).

====================================

### Project Name: Checkstyle configuration for Google's Java Style guide 

**Accepted student**: [Max Vetrenko](https://github.com/maxvetrenko)

**Mentor**: [Ruslan Diachenko](https://github.com/rdiachenko)

**Backup mentor**: [Roman Ivanov](https://github.com/romani)

**Skills required**:
- Java (good)
- Experience in writing validation rules (Checks) for Checkstyle, awareness of existing Checkstyle functionality (good)

**Project type**: analysis of existing Checkstyle functionality, development of new validation rules (Checks). 

**Project goal**: review requirements for Java Code Style from Google, create Checkstyle configuration for it, extend existing Checks or create new Checks to cover Google's requirements. 

**Description**:

[Google's style guide for Java](http://google-styleguide.googlecode.com/svn/trunk/javaguide.html) is second most popular guide that is open for all in internet. Checkstyle already cover [Sun/Oracle notation](http://www.oracle.com/technetwork/java/javase/documentation/codeconvtoc-136057.html) that is present as [config file](https://github.com/checkstyle/checkstyle/blob/master/sun_checks.xml).

Checkstyle project could easily automatically check almost all rules of Google's Java Style guide - http://google-styleguide.googlecode.com/svn/trunk/javaguide.html. 

During this project we need to create a wiki page that show:
- what rules are covered already;
- what rules could be covered by new Checks;
- what rules could be covered by extending existing Checks;
- what rules could not be covered due to limitations of Checkstyle design.

After completion of GSoC 2014 proposal for JavaDoc support for our project (see above), Checkstyle could cover requirements from chapters "4.8.6 Comments" and "7 Javadoc".

Additionally we need to create wiki page that show coverage of Oracle style guide, that will help user evaluate Checkstyle coverage in transparent view, to let them decide on using Checkstyle for their needs.

After completion of wiki pages it is required to create configuration that could be used by Java community, existing Checks have to be extended and new Checks have to be created to cover Google Style Guide requirements to the maximum. 

**Prove of necessity**: [github issue](https://github.com/checkstyle/checkstyle/issues/14), [mail-list](https://groups.google.com/d/msg/checkstyle/lezIJl-jqGg/DFZ-U_xPTHkJ), [just another issue](https://bitbucket.org/adoptopenjdk/betterrev/issue/58/consider-googles-code-style-as-a-default).

