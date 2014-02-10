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

This project goal is to add support of [Java 8](https://jdk8.java.net/) syntax changes, to let developers continue to use Checkstyle after switching their sources to Java 8. Right now Checkstyle is crashing on java files that use featured introduced in Java8. 

If student finish this task quickly rest of the time we could spend to update [ANTLR](http://www.antlr.org/) library to version 4, there are small attempts to create Java 7 grammar in [ANTLR 4](https://github.com/antlr/grammars-v4/tree/master/java) it could be used as example of [ANTLR3](http://www.antlr3.org/) and [ANTLR4](http://www.antlr.org/download.html) difference.

**Prove of necessity**: [issue on github](https://github.com/checkstyle/checkstyle/issues/10), [mail-list thread](), [results of open survey](https://www.surveymonkey.com/s_thankyou.aspx?sm=4tWGSNdh9b3q374X2%252f40nTpjFwikUIyM%252beE%252f6ngLYSY%253d)

====================================

###Project Name: ANTLR grammar for JavaDocs

**Mentor**: [Daniil Yaroslavtsev](https://github.com/daniilyar)

**Backup mentor**: [Roman Ivanov](https://github.com/romani)

**Skills required**:
- Java (good)
- [ANTLR](http://en.wikipedia.org/wiki/ANTLR) library or understanding of [syntactic analysis](http://en.wikipedia.org/wiki/Parsing) (good)

**Project type**: changes in Checkstyle's Java syntax grammar, update existing functionality to support changes  

**Project goal**: add reliable parsing support of JavaDocs to Checkstyle, let other developers write their custom validation base ready to use [parse tree](http://en.wikipedia.org/wiki/Parse_tree).

**Description**:

Absence JavaDoc grammar in checkstyle have pure historical [reasons](https://groups.google.com/forum/#!topic/checkstyle-devel/vwaV8dc4pYw).

There is [official recommendation](http://www.oracle.com/technetwork/java/javase/documentation/index-137868.html) from Oracle how to write JavaDoc. There is no tool that check comments and restrict/enforce its style, [Oracle's tools](http://www.oracle.com/technetwork/java/javase/documentation/index-137868.html#doccommentcheckingtool) that is deprecated.

Current implementation base on RegExp will never work fine, we need grammar support for this, to implement stable support for official recommendations. This will let other developers customize JavaDoc validation easily according to team requirements, and not be stick to official Java recommendations.

As parse tree structure will be changed we need to update all Checks to support new Tree elements appearance
Implementing of this feature will force to update [all 134 Checks](http://checkstyle.sourceforge.net/availablechecks.html) to work fine with new elements in tree.


**Prove that this project is in demand**: right now it is done by [Regular expressions](http://en.wikipedia.org/wiki/Regular_expression) and that approach was quick in development but buggy by design: [bugs on SourceForge](https://sourceforge.net/p/checkstyle/bugs/search/?q=!status%3Awont-fix+%26%26+!status%3Aclosed+%26%26+labels%3AJavaDoc),[feature request on SourceForge](https://sourceforge.net/p/checkstyle/feature-requests/search/?q=!status%3Awont-fix+%26%26+!status%3Aclosed+%26%26+labels%3AJavaDoc),[issues on github](https://github.com/checkstyle/checkstyle/issues?labels=javadoc&page=1&state=open), [results of open survey](https://www.surveymonkey.com/s_thankyou.aspx?sm=4tWGSNdh9b3q374X2%252f40nTpjFwikUIyM%252beE%252f6ngLYSY%253d).