### Project Name: Multi-thread mode for Java files processing 


**Skills required**:
- intermediate Java
- Experience with Checkstyle development, knowledge of Checkstyle code base.

**Project type**: create alternative (multi-thread) way of Java files processing.

**Project goal**: improve performance of validation by special multi-threading mode for java file processing.

**Description**:

Validation for big projects could take a long time, that could force users to not use Checkstyle during on-commit builds, or stop using in IDEs as it could slow down IDE significantly.
Fixing validations issues just before release is not a good idea as it could result in major refactoring and could take more time then during development.
For example, validation for compliance to [Google Style Guide](https://google-styleguide.googlecode.com/svn/trunk/javaguide.html) over whole [Guava project](https://code.google.com/p/guava-libraries) (1700 files) takes about 3 min, over [openjdk](http://openjdk.java.net/projects/jdk9/) (16400 files) sources takes 2 hours 30 min.
Sub-tasks:
- analyse the whole set of rules and find candidates that are stateless
- Use standard Java threads or use lightweight threads of [parallel universe](http://docs.paralleluniverse.co/quasar/)
- do extensive testing on bunch of open-source projects
- update CI with MT mode option
- update existing Rules that comply multi-thread requirements by special annotation to let Checkstyle run them in multi-thread mode.
- provide detailed report of performance improvement and how to use new mode and how to design Rule implementation to be multi-thread compliant

**Prove of necessity**: [issue138](https://github.com/checkstyle/checkstyle/issues/138), [issue600](https://sourceforge.net/p/checkstyle/feature-requests/600/), [survey results](https://www.surveymonkey.com/results/SM-8MYVFYL7/)

====================================

### Project Name: Suppression model 

**Skills required**:
- intermediate Java

**Project type**: new feature implementation

**Project goal**: ease user experience on introducing Checkstyle to a project.

**Description**:

Start to use Checkstyle at big projects is a big challenge : 
- code clean-up (that will be result of Checkstyle validation) usually is out of general development plan. 
- developers are overloaded with functional issues that cause problems to users, so functional problem are always in priority
- All fixes have to be applied partly and without pausing releases. 

At the same time , mixed code style and using some bad practices are problems only for engineers of project, so priority of such tasks are never be high. Ignoring that two problems affects functional side of project as engineer easily trap into problems with inaccurate code.

All that force engineers to consider using Checkstyle not as easy to start and follow process, but as huge unavoidable code refactoring at the beginning.

To get out of this virtues circle we could provide users ability to enforce Rules on newly created files and suppress violations on old/legacy code for some time. Fixed code should stay in clean state even development is going in it, non fixed code should wait its time.

[Existing Suppression model](http://checkstyle.sourceforge.net/config.html#SuppressionFilter) is not enough, as we see it from practice.
We need to create Suppression file generator to ease suppression configuration creation for legacy code.

We need to invent new Suppression model that is flexible to code changes unlike of suppression base on line number in file, it should be based on [AST](http://en.wikipedia.org/wiki/Abstract_syntax_tree) tree structure.

**Prove of necessity**: [discussion with guava team](https://github.com/google/guava/issues/1891), [discussion with openjdk team](http://mail.openjdk.java.net/pipermail/discuss/2015-January/003626.html), [survey results](https://www.surveymonkey.com/results/SM-8MYVFYL7/)



====================================

### Project Name: Regression Testing tool and Detailed HTML report generator


**Skills required**:
- basic Java or Shell or Groovy or Scala
- basic understanding reason of testing and presenting massive data

**Project type**: testing tool creation

**Project goal**: enforce quality and ease Rule set extension.

**Description**:

Part I:
Introduction of new Rule is not that easy process as it require not only UTs and extensive testing over open-source projects.
- due to simple API, and easy way to write validation Rules, Checkstyle become more and more popular
- There are already several projects that are extensions to Checkstyle, so a lot of Rules are waiting for 
  being integrated to main project and be used by whole Java community in main distribution package
- we need a tool that help us to test new Rules on several big projects to ensure that most of cases are 
  covered and there no crashes

Part II:
- we need tool that will do regression testing over existing Checks, ensure that after bug fixing new problems 
  are not introduced. That will help us to be sure in quality of Checks that belong to Google and old Sun convention


**Prove of necessity**: [issues on github as request for new validations ](https://github.com/checkstyle/checkstyle/issues?q=is%3Aissue+is%3Aopen+%22New+Check%22), [mail-list thread that describe reason of temporal moratorium on new Rules in Checkstyle](https://groups.google.com/forum/#!topic/checkstyle-devel/JbhfiiSqKsQ), [survey results](https://www.surveymonkey.com/results/SM-8MYVFYL7/)

====================================

### Project Name: Eat Your Own Food


**Skills required**:
- intermediate Java

**Project type**: code refactoring  ....

**Project goal**: quality and proving idea that following to standards is possible.

**Description**:
The main principle of quality - use your tool yourself. All Rules that we have should be applied to our code and proved that all bestpractices that our tool detect is possible to follow.

Use newly introduced rule on own code helps understand how much problems/refactoring it will introduce to others code. That helps to propose user solution for gradual code upgrade or half-automated code update to be compliant with new Rule.

Somebody who introduce a Rule should upgrade whole Checkstyle code to follow that Rule, so author of Rule need to persuade the whole team in necessity of that update, that is definitely will result in quality of Rules as acceptance will be done few engineers.

Resolve all valitation problems that other tools found - Findbug, PMD, Sonar.

Apply all available checks over Checkstyle code, enforoce build failure if Rule is present in code and 
  missed in configuration. Before introducing Rule to others Checkstyle need to prove on his own code 
  that such validation make sense and works fine.
- Fail build on any FindBug, PMD, Sonar violation (that will speedup process of patch acceptance as 
  most part of code review will be done by that tools) 



**Prove of necessity**: [issue on github pull request with long codereview ..... ](https://github.com/checkstyle/checkstyle/issues/--) [mail-list that show how much code review stages we do before accept new code, see number of posts](https://groups.google.com/forum/#!forum/sevntu-checkstyle), [survey results](https://www.surveymonkey.com/results/SM-8MYVFYL7/)

====================================

### Project Name: Upgrade Java Grammar from ANTLR2 to ANTLR4


**Skills required**:
- basic Java
- experience with syntax analysis

**Project type**: new feature implementation  ....

**Project goal**: remove dependency to old version of core library

**Description**:
We use [ANTLR2 library](http://www.antlr2.org/) that was stopped to be supported at 2006 year. We are worried that one day we will not be able to update our Java grammar to new syntax changes of Java language.
We need to switch Checkstyle to new grammar that is based on  [ANTLR4](http://www.antlr.org/) version.
That task is very difficult, but it is kind of critical for us as ANTLR2 is not supported and far less efficient, and have bunch of limitations that are already resolved in ANTLR4.
We also have problem to support current grammar as it is too complicated due to limited parsing abilities of ANTLR2.

**Prove of necessity**:  
we already have a lot warnings of non-deterministic behavior that is not possible to resolved in v2, [example](https://travis-ci.org/checkstyle/checkstyle/jobs/48954009#L617), [survey results](https://www.surveymonkey.com/results/SM-8MYVFYL7/).
TODO: find what is main differerence in v2 vs v4.

====================================

### Project Name: Update coverage for Sun code convention

**Skills required**:
- basic Java

**Project type**: new feature implementation  ....

**Project goal**: make well-known quality practices to be publicly awailable

**Description**:
That code convention is almost covered by Checkstyle but we need to recheck that we covered all points, as a lot was added and changed in Checkstyle from time when that config was created. We need to focus on JavaDoc part of practices as it was major improvement in Checkstyle during GSoC 2014, that allow to validate documentation comments in precise way.

Update http://checkstyle.sourceforge.net/sun_style.html to make it looks like http://checkstyle.sourceforge.net/google_style.html


**Prove of necessity**: [survey results](https://www.surveymonkey.com/results/SM-8MYVFYL7/)
