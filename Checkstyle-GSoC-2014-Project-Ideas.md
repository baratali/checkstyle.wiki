====================================

### Project Name: ANTLR grammar for Java 8 features

**Mentor**: [Ivan Sopov](https://github.com/isopov)

**Backup mentor**: [Roman Ivanov](https://github.com/romani)

**Skills required**:
- Java (good)
- [ANTLR](http://en.wikipedia.org/wiki/ANTLR) library or understanding of [syntactic analysis](http://en.wikipedia.org/wiki/Parsing) (good)

**Project type**: changes in Checkstyle's Java syntax grammar, update existing functionality to support changes

**Project goal**: add support of [Java 8](https://jdk8.java.net/) syntax changes.

**Description**:

Checkstyle is a project that enforce software-developers to conform predefined style in Java code formatting and some techniques usage patters, so whole validation process rely on correct parsing of Java source file and build of correct [parse tree](http://en.wikipedia.org/wiki/Parse_tree).

Java8 introduce [few features](https://www.jcp.org/en/jsr/detail?id=337#3)(paragraph "Section 3: Contributions") that caused Java language syntax changes: [Lambda](https://jcp.org/en/jsr/detail?id=335), [Annotations on Java Types](https://jcp.org/en/jsr/detail?id=308).

This project goal is to add support of [Java 8](https://jdk8.java.net/) syntax changes, to let developers continue to use Checkstyle after switching their sources to Java 8. Right now Checkstyle is crashing on java files that use featurs introduced in Java8. 

Created grammar will be available for all other projects that could be interested in Java files parsing, as that grammar is general for all usages and does not specific to Checkstyle only.

If student finish this task quickly rest of the time we could spend to update [ANTLR](http://www.antlr.org/) library to version 4, there are some attempts to create Java 7 grammar in [ANTLR 4](https://github.com/antlr/grammars-v4/tree/master/java). That work could be used as example of [ANTLR3](http://www.antlr3.org/) and [ANTLR4](http://www.antlr.org/download.html) difference.

**Prove of necessity**: [issue on github](https://github.com/checkstyle/checkstyle/issues/10), [mail-list thread](), [results of open survey](https://www.surveymonkey.com/s_thankyou.aspx?sm=4tWGSNdh9b3q374X2%252f40nTpjFwikUIyM%252beE%252f6ngLYSY%253d)

====================================

###Project Name: ANTLR grammar for comments and Documentation comments (JavaDocs)

**Mentor**: [Daniil Yaroslavtsev](https://github.com/daniilyar)

**Backup mentor**: [Roman Ivanov](https://github.com/romani)

**Skills required**:
- Java (good)
- [ANTLR](http://en.wikipedia.org/wiki/ANTLR) library or understanding of [syntactic analysis](http://en.wikipedia.org/wiki/Parsing) (good)

**Project type**: changes in Checkstyle's Java syntax grammar, update existing functionality to support changes  

**Project goal**: add reliable parsing support of comments and documentation comments(special format of comments that is used by tool [JavaDoc](http://en.wikipedia.org/wiki/Javadoc)) to Checkstyle's Java grammar, to let Checkstyle validate comments usage in code and let other developers write their custom validation rules base on ready to use [parse tree](http://en.wikipedia.org/wiki/Parse_tree), as it is done with java code now.

**Description**:

There is [official recommendation](http://www.oracle.com/technetwork/java/javase/documentation/index-137868.html) from Oracle how to write JavaDoc comments. There is no tool that check comments usage and restrict/enforce their style/format, There was [Oracle's tools](http://www.oracle.com/technetwork/java/javase/documentation/index-137868.html#doccommentcheckingtool) but it is deprecated now.

Checkstyle has [few validation rules](http://checkstyle.sourceforge.net/config_javadoc.html) for JavaDoc comments but implementation was done base on separate java file parsing with usage of [Regular expressions](http://en.wikipedia.org/wiki/Regular_expression) that is not reliable and error prone approach.
Absence of comments and JavaDoc comments grammar in Checkstyle have pure historical [reasons](https://groups.google.com/forum/#!topic/checkstyle-devel/vwaV8dc4pYw). But JavaDoc comments is must have documentation technique for most libraries and frameworks. That fact put Javadoc format to position very close Java language itself. 

To implement reliable parsing we need add support of comments to grammar level, that would build parse tree. Moreover this would let other developers ensure best practices of comments usage and customize JavaDoc validation easily according to team requirements. Right now there a lot of written on paper recommendation in additon to Oracle's
([Google C++ Style Guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml#Comments), [Doxygen documentation tool recommendations](http://www.doxygen.nl/docblocks.html), [Code Complete Second Edition, Steve McConnell, chapter #32](http://www.slideshare.net/pdforigin/code-complete-second-edition-pdf), [Javadoc coding standards, Stephen Colebourne](http://blog.joda.org/2012/11/javadoc-coding-standards.html)) but there are no tools that ensure compliance to these recommendations.

If parse tree structure is changed we need to update [all existing Checks](http://checkstyle.sourceforge.net/availablechecks.html) to support new tree elements appearance.

Created grammar will be available for all other projects that could be interested in Java files parsing, as that grammar is general for all usages and does not specific to Checkstyle only.

**Prove of necessity**: [bugs on SourceForge](https://sourceforge.net/p/checkstyle/bugs/search/?q=!status%3Awont-fix+%26%26+!status%3Aclosed+%26%26+labels%3AJavaDoc),[feature request on SourceForge](https://sourceforge.net/p/checkstyle/feature-requests/search/?q=!status%3Awont-fix+%26%26+!status%3Aclosed+%26%26+labels%3AJavaDoc),[issues on github](https://github.com/checkstyle/checkstyle/issues?labels=javadoc&page=1&state=open), [results of open survey](https://www.surveymonkey.com/s_thankyou.aspx?sm=4tWGSNdh9b3q374X2%252f40nTpjFwikUIyM%252beE%252f6ngLYSY%253d).