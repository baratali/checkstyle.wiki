### Project Name: Multi-thread Java file processing 


**Skills required**:
- intermediate Java
- Experience with Checkstyle development, knowledge of Checkstyle code base.

**Project type**: changes in Checkstyle's Java files processing.

**Project goal**: propose special multi-threading mode for java file processing.

**Description**:

- validation for big projects could take a long time (example: openjdk - 40min), LINK TO issue that requested MT
- analyse the whole set of rules and find candidates that are stateless
- Use Java threads or use lightweight threads threads (parallel university)
- do masive testing on byunch of opensource projects
- update CI with MT mode option

**Prove of necessity**: [issue on github as request for multi threadiong](https://github.com/checkstyle/checkstyle/issues/--), [results of open survey](http://google.com)

====================================

### Project Name: Testing tool


**Skills required**:
- basic Java or Shell or Groovy
- Experience with ..... .

**Project type**: testing  ....

**Project goal**: quality and ease future extensions.

**Description**:
- due to simple API, and easy way to write validation Rules, checkstyle become more and more popular
- There are already several projects that are extensions to Checkstyle, so a lot of Rules are waiting for 
  being intergated to main project and be used by whole Java community
- we need a tool that help us to test new Rules on seeral big projects to ensure that most of cases are 
  covered and there no crashes
- we need tool that will do regression testing over existing Checks, ensure that after bug fixing new problems 
  are not introduced. That will help us to be sure in quality of Checks that belong to Google and old Sun convension


**Prove of necessity**: [issue on github as request for ..... ](https://github.com/checkstyle/checkstyle/issues/--), [results of open survey](http://google.com)

====================================

### Project Name: Eat Your Own Food


**Skills required**:
- basic Java

**Project type**: code refactoring  ....

**Project goal**: quality and proving idea that following to standards is possible.

**Description**:
- that is the main priciple of quality. 
- resolve all valitation problems that other tools found - Findbug, PMD, Sonar.
- Apply all available cheks over Checkstyle code, enforoce build failure if Rule is present in code and 
  missed in configuration. before intorducing Rule to others Checkstyle need to proove on his own code 
  that such validation make sense and works fine.
- Fail build on any FindBug, PMD, Sonar violation (that will speedup process of patch acceptance as 
  most part of code review will be done by that tools) LINKS to PRs na Mail-list
- On the rest of the time redo all current JavaDoc Rules from RegExp algorith to 
  newly created API created guring GSOC 2014



**Prove of necessity**: [issue on github as request for ..... ](https://github.com/checkstyle/checkstyle/issues/--), [results of open survey](http://google.com)

====================================

### Project Name: Suppression model


**Skills required**:
- basic Java

**Project type**: new feature implementation  ....

**Project goal**: ease user experience with Checkstyle

**Description**:
- start to use CS is a big chalenge for big projects: code cleanup usually is out of general 
  development plan so all fixes have to be applied partly and without blocking releases.
  Fixed code should stay in clean state even development is on going in it, non fixed code shoul wait its time.

**Prove of necessity**: [issue on github as request for ..... ](https://github.com/checkstyle/checkstyle/issues/--), [results of open survey](http://google.com)



====================================

### Project Name: Upgrade Java Grammar from ANTLR2 to ANTLR4


**Skills required**:
- basic Java
- experiece with syntax analysys

**Project type**: new feature implementation  ....

**Project goal**: remove dependency to old version of core library

**Description**:
- Try to switch to ANTLR4 version of grammar for Java (very difficult, but it is kind of 
  critical for us as ANTLR2 is not supported and far less effective)


**Prove of necessity**: [issue on github as request for ..... ](https://github.com/checkstyle/checkstyle/issues/--), [results of open survey](http://google.com)

====================================

### Project Name: Update coverage for Sun code convention

**Skills required**:
- basic Java
- experiece with syntax analysys

**Project type**: new feature implementation  ....

**Project goal**: make quality to be publicly awailable

**Description**:
  Update http://checkstyle.sourceforge.net/sun_style.html to make it looks like http://checkstyle.sourceforge.net/google_style.html


**Prove of necessity**: [issue on github as request for ..... ](https://github.com/checkstyle/checkstyle/issues/--), [results of open survey](http://google.com)
 
