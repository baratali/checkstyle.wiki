### Project Name: Update Checkstyle ANTLR grammar to correspond Java 8 grammar

**Mentor**: Daniil Yaroslavtsev

**Backup mentor**: Roman Ivanov

**Skills required**:
- Java (good)
- [ANTLR](http://en.wikipedia.org/wiki/ANTLR) library or understanding of [syntactic analysis](http://en.wikipedia.org/wiki/Parsing) (good)

**Project type**: changes in syntax grammar 

**Project goal**: add support syntax changes of upcoming [Java 8](https://jdk8.java.net/).

**Description**:
Checkstyle is a project that enforce enforce software-developers to conform predefined style in Java code formatting and some techniques usage patters, as result it rely on correct parsing of java source file to build correct tree of lexemes that helps validate code.
In Java8 we have [few features](https://www.jcp.org/en/jsr/detail?id=337#3) to syntax like: [Lambda](https://jcp.org/en/jsr/detail?id=335), [Annotations on Java Types](https://jcp.org/en/jsr/detail?id=308) 
If student finish this task quickly rest of the time we could spend to update [ANTLR](http://www.antlr.org/) library to version 4, there small attempts to create Java7 grammar in [ANTLR 4](https://github.com/antlr/grammars-v4/tree/master/java) it could be used as example of [ANTLR3](http://www.antlr3.org/) and [ANTLR4](http://www.antlr.org/download.html) difference.


====================================

Name: ANTLR grammar for JavaDocs (optional: update all Checks to support new Tree elements appearance)
Mentor: ----
Backup mentor: ----
Skills required:

Java (good)
ANTLR library or just understanding of syntax analyse (good)

Project type: add support JavaDocs to static code validation

Project goal:
provide a tool that do validation for "//" and "/* */" and "/* * */" comments

Description:
Where is no tool that check comments and restrict its style, Oracle's tools is deprecated <link!!!>.
Current realizartion base on RegExp will never work fine - we need grammar support for this.

