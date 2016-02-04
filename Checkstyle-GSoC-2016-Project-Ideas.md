* [Multi-thread mode for Java files processing ](https://github.com/checkstyle/checkstyle/wiki/Checkstyle-GSoC-2015-Project-Ideas#project-name-multi-thread-mode-for-java-files-processing)
* [Flexible Suppression model](https://github.com/checkstyle/checkstyle/wiki/Checkstyle-GSoC-2015-Project-Ideas#project-name-flexible-suppression-model)
* [Regression Testing Tool and HTML Report Generator](https://github.com/checkstyle/checkstyle/wiki/Checkstyle-GSoC-2015-Project-Ideas#project-name-regression-testing-tool-and-html-report-generator)
* [Practice What You Preach](https://github.com/checkstyle/checkstyle/wiki/Checkstyle-GSoC-2015-Project-Ideas#project-name-practice-what-you-preach)
* [Upgrade Java Grammar from ANTLR2 to ANTLR4](https://github.com/checkstyle/checkstyle/wiki/Checkstyle-GSoC-2015-Project-Ideas#project-name-upgrade-java-grammar-from-antlr2-to-antlr4)
* [Coverage of Documentation Comments Style Guide and performance optimization of Javadoc parser](https://github.com/checkstyle/checkstyle/wiki/Checkstyle-GSoC-2015-Project-Ideas#project-name-sun-code-convention-and-documentation-comments-style-guide)
* Optimization of distance between methods in Java class
* Reconcile Eclipse , NetBeans and IntelijIdea IDEs by Checkstyle config
* Generation of web site content for validation rules from Javadoc
* Sun and Open JDK Code convention coverage
* Validation of Identifiers by English grammar 



***


### Project Name: Multi-thread mode for Java files processing 


**Skills required**: intermediate Java, knowledge of Checkstyle code base.

**Project type**: new feature implementation.

**Project goal**: to improve performance of validation by introducing special multi-threading mode for Java file processing.

**Description**:

The source code validation in big projects can take a long time which can force users to stop using Checkstyle during on-commit builds or stop using it in [IDEs](http://en.wikipedia.org/wiki/Integrated_development_environment) as it can slow down IDE significantly.
Fixing validation issues right before the release or ones in a week is not a good idea as it can result in major refactoring and can take significantly more time than it could during writing a code.
Validation in compliance with [Google Java Style Guide](https://google-styleguide.googlecode.com/svn/trunk/javaguide.html) on whole [Guava project](https://code.google.com/p/guava-libraries) (~1700 files) takes about 3 min, validation on [openjdk](http://openjdk.java.net/projects/jdk9/) (~16400 files) sources takes 2 hours 30 min. Improving performance of validation will make Checkstyle more desirable tool to be used by users in IDEs and in continuous integration systems (validation of each commit). 

Tasks to be done during project:
- analyze the whole set of Rules and find Rules that already comply with multi-thread requirements and mark them by special annotation and run them in multi-thread mode;
- use standard Java threads or use lightweight threads ([Quasar](http://docs.paralleluniverse.co/quasar/), [Akka](http://akka.io/), ... ) to process Java files;
- provide detailed report of performance improvement and recommendations on how to design Rule implementation to be multi-thread compliant;
- provide report on how performance can improve after rewriting Rule to multi-thread compliant algorithm;
- extensive testing on a variety of open-source projects.

**Prove of necessity**: [issue138](https://github.com/checkstyle/checkstyle/issues/138); [issue600](https://sourceforge.net/p/checkstyle/feature-requests/600/); [results of open survey](https://www.surveymonkey.com/results/SM-8MYVFYL7/).

====================================

### Project Name: Flexible Suppression model 

**Skills required**: intermediate Java.

**Project type**: new feature implementation.

**Project goal**: to ease user experience in introducing Checkstyle to a project.

**Description**:

To start using Checkstyle in big projects is a big challenge: 
- code clean-up (that will be a result of Checkstyle validation) is usually out of project development plan; 
- developers are overloaded with functional issues that cause problems to users, so functional problems are always a priority;
- all Checkstyle fixes have to be applied gradually and without postponing releases, but current  [Suppression model](http://checkstyle.sourceforge.net/config.html#SuppressionFilter) is not able to allow to do this easily;

The only thing that prevents users from using Checkstyle is that it requires huge and unavoidable code refactoring at the beginning.

Checkstyle need to provide users the ability to enforce Rules on newly created code lines and suppress violations on old/legacy code till engineers are ready for clean-up.
We need to invent new Suppression model that is flexible to code changes. This will allow user to have legacy code and new code in the same file and not suffer from updating suppression configuration on any code changes. Unlike of suppression based on lines' numbers in file, new model should be based on [Abstract Syntax Tree (AST) ](http://en.wikipedia.org
/wiki/Abstract_syntax_tree) structure.

In scope of the project it is required to create Suppression file generator to ease suppression configuration creation for legacy code.

**Prove of necessity**: [discussion with Google Guava team](https://github.com/google/guava/issues/1891); [discussion with openjdk team](http://mail.openjdk.java.net/pipermail/discuss/2015-January/003626.html); [results of open survey](https://www.surveymonkey.com/results/SM-8MYVFYL7/).



====================================

### Project Name: Regression Testing Tool and HTML Report Generator

NEED TO BE UPDATED!!!!!

**Skills required**: basic Java or Shell or Groovy or Scala, basic understanding of testing principles.

**Project type**: creation of testing tools.

**Project goal**: to enforce quality and ease new Rule acceptance to project.

**Description**:

Regression testing tool:

Checkstyle needs a tool that will do regression testing base on proposed patch (PullRequest). Tool needs to ensure that after fixing an issue new problems are not introduced. That will help us to assure quality of Rules that belong to Google and old Sun convention. Tool should simply generate reports on specified open-source projects and compare them with previously generated report.

Detailed HTML report generator:

Because of simplicity of writing validation Rules, Checkstyle becomes more and more popular. More and more generic and organization specific Rules are appearing. There already are several projects (see links below) that represent extensions to Checkstyle. So a lot of Rules are waiting to be integrated to main project and being used in main distribution package by the whole Java community.

Introduction of new Rule is not an easy process since it requires not only Unit Tests but also extensive testing on several open-source projects.

We need tool that will help us to generate an easy to review validation report to test new Rules on several big projects and ensure that the most of cases are covered and there are no crashes. Report should be easily hosted on web to allow involved engineers review it at any place and at any time, [example of possible view](http://checkstyle.sourceforge.net/reports/google-style/guava/).

**Prove of necessity**: [issues on github as request for new validations ](https://github.com/checkstyle/checkstyle/issues?q=is%3Aissue+is%3Aopen+%22New+Check%22); [mail-list thread that describes reason of temporal moratorium on new Rules in Checkstyle](https://groups.google.com/forum/#!topic/checkstyle-devel/JbhfiiSqKsQ); 
[official sandbox prject with about 40 additional Rules](https://github.com/sevntu-checkstyle/sevntu.checkstyle) ; [validation ideas that would be good to borrow from Groovy experience](https://github.com/checkstyle/checkstyle/wiki/CodeNark-vs-Checkstyle-checks); just another custom Rules for Checkstyle: [1](https://github.com/sschaef/checkstyle-teaching), [2](https://github.com/Adobe-Consulting-Services/checkstyle-osgi-checks), [3](https://github.com/sschaef/checkstyle-teaching), [3](https://github.com/jboss-soa-qa/checkstyle-extension), [4](https://github.com/shyiko/checkstyle-nonstandard), [5](https://github.com/uw-loci/loci-checkstyle), [6](https://github.com/hornetq/hornetq-checkstyle-checks), ... ; [results of open survey](https://www.surveymonkey.com/results/SM-8MYVFYL7/), [wiki page with ideas](https://github.com/checkstyle/checkstyle/wiki/Checkstyle-diff-report-genertion-service), [link to issues that are created base on discussions in the team](https://github.com/checkstyle/contribution/issues).

====================================

### Project Name: Practice What You Preach

NEED TO BE UPDATED!!!!!
apply PMD/findBug/Chekstyle/IntelijIdea to test code
Make sure that all PMD/findBug/Chekstyle/IntelijIdea/Sonarqube rules are active and fixed.

**Skills required**: intermediate Java.

**Project type**: infrastructure update, code refactoring.

**Project goal**: to assure quality and prove the idea that following to standards is possible and beneficial.

**Description**:
The main principle to assure quality is to use your own tool. All Rules that Checkstyle has should be applied to its own code and proved that all best practices that the tool proposes are reasonable and possible to follow. It is also required that the build fails if Rule is present in Checkstyle code repository and missed in configuration that validate the whole Checkstyle code.

Usage of newly introduced Rule in own code helps to understand how many problems/refactoring it will entail. This helps to propose to a user not only the detection of a problem but also a solution for gradual code update or half-automated code update, to make code compliant with the new Rule.

A contributor who introduces a Rule will have in the same time to upgrade the whole Checkstyle code in order to follow that Rule. Contributor also needs to persuade the whole Checkstyle team not only in necessity of Rule but also in necessity of updating the whole Checkstyle code base. Such approach will definitely result in quality of Rules as acceptance will be done by few engineers and first project that completely follow new Rule will be Checkstyle itself.

Additionally in scope of this project we need to resolve all validation problems that other tools found - [Findbug](http://checkstyle.sourceforge.net/findbugs.html), [PMD](http://checkstyle.sourceforge.net/pmd.html), [Sonar](http://nemo.sonarqube.org/dashboard/index/com.puppycrawl.tools:checkstyle), [DSM](http://checkstyle.sourceforge.net/dsm/index.html).
Adjust Checkstyle build to fail on any FindBug, PMD, Sonar violation. That will speedup process of patch acceptance as first part of code review will be done automatically by these tools.


**Prove of necessity**: [example of proposed changes to Rule that were rejected on moment of applying new behavior to Checkstyle code](https://github.com/checkstyle/checkstyle/pull/648#issuecomment-75140522), [issue on github pull request with long code-review](https://github.com/checkstyle/checkstyle/issues/--); [mail-list that show how much code review stages we do before accepting new code, see number of posts](https://groups.google.com/forum/#!forum/sevntu-checkstyle); 
[bugs on SourceForge](https://sourceforge.net/p/checkstyle/bugs/search/?q=!status%3Awont-fix+%26%26+!status%3Aclosed+%26%26+labels%3AJavaDoc); [feature request on SourceForge](https://sourceforge.net/p/checkstyle/feature-requests/search/?q=!status%3Awont-fix+%26%26+!status%3Aclosed+%26%26+labels%3AJavaDoc); [issues on github](https://github.com/checkstyle/checkstyle/issues?labels=javadoc&page=1&state=open); [results of open survey](https://www.surveymonkey.com/results/SM-8MYVFYL7/).

====================================

### Project Name: Upgrade Java Grammar from ANTLR2 to ANTLR4


**Skills required**: basic Java and experience with syntax analysis.

**Project type**: new feature implementation.

**Project goal**: to update core library to the latest version in order to simplify Java grammar support.

**Description**:
Checkstyle needs to have new Java grammar that is based on  [ANTLR4](http://www.antlr.org/) version.
This task is very difficult but it is kind of critical for Checkstyle as [ANTLR2 library](http://www.antlr2.org/)  is not supported (from 2006) and is far less efficient. Old version has a bunch of syntax analysis limitations that have already been resolved in ANTLR4.
Our team is already experiencing difficulties with support of current grammar as it is too complicated due to limited parsing abilities of ANTLR2.

New features of ANTLR4 that we need:
- Antlr4 got support of [direct left recursion](https://theantlrguy.atlassian.net/wiki/pages/viewpage.action?pageId=1900596) that will simplify grammar significantly. We already have a lot warnings of non-deterministic behaviour that is not possible to resolve in ANTLR2, [example](https://travis-ci.org/checkstyle/checkstyle/jobs/48954009#L617).
- Antlr4 have bunch of UI tools that helps user to debug grammar and see how parser will work: [IDE plugins](http://www.antlr.org/tools.html), Parse Tree Inspector UI application from ANTLR distribution package.



**Prove of necessity**:  [results of open survey](https://www.surveymonkey.com/results/SM-8MYVFYL7/).

====================================

### Project Name: Sun Code Convention and Documentation Comments Style Guide

**Skills required**: basic Java.

**Project type**: new feature implementation.

**Project goal**: to make well-known quality practices publicly available.

**Description**:
[Sun Code Convention](http://www.oracle.com/technetwork/java/codeconvtoc-136057.html) and [Documentation Comments Style Guide](http://www.oracle.com/technetwork/java/javase/documentation/index-137868.html) were one of the first guidelines on how to write a Java code. Sun Code Convention is marked as outdated (because of date of last update made in it) but best practices described there do not have an expiration date.

Sun Code Convention is already partly covered by Checkstyle. A lot of validation Rules were added and changed in Checkstyle from the time when Sun's configuration was created ([2004 year](https://github.com/checkstyle/checkstyle/commits/18f6ebbcad23e88e3ae30fc79be464b8b7772a0d/sun_checks.xml)). During project it is required to review both documents in more details and show publicly that we have covered all possible guidelines in the same way as we did it in [Google Style Guide](http://checkstyle.sourceforge.net/reports/google-style/guava/).

Project will mainly be focused on automation of Documentation Comments (javadoc) guidelines as reliable comments parsing was a major improvement in Checkstyle during GSoC 2014.

The result of this project will be an updated configuration with the maximum possible coverage of Sun convention and Comment style guide, coupled with detailed report at [Sun's Style](http://checkstyle.sourceforge.net/sun_style.html) page to make it look like [Google's Style](http://checkstyle.sourceforge.net/google_style.html).


**Prove of necessity**: [javadoc bugs on SourceForge](https://sourceforge.net/p/checkstyle/bugs/search/?q=!status%3Awont-fix+%26%26+!status%3Aclosed+%26%26+labels%3AJavaDoc); [javadoc feature request on SourceForge](https://sourceforge.net/p/checkstyle/feature-requests/search/?q=!status%3Awont-fix+%26%26+!status%3Aclosed+%26%26+labels%3AJavaDoc); [javadoc issues on github](https://github.com/checkstyle/checkstyle/issues?labels=javadoc&page=1&state=open); [results of open survey](https://www.surveymonkey.com/results/SM-8MYVFYL7/).


### Project Name: Optimization of distance between methods in Java class

TODO..........

### Project Name: Reconcile Eclipse , NetBeans and IntelijIdea IDEs by Checkstyle config.

make it possible to use the same Checkstyle config to work in any IDE wihtout conflicts with IDEs internal formatters.

### Project Name: Generation of web site content for validation rules from Javadoc

TODO..........

### Project Name: Sun and Open JDK Code convention coverage

TODO..........


### Project Name: Validation of Identifiers by English grammar 

TODO..........


