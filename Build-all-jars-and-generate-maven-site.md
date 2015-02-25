**Building all maven binaries (not a "-all" jar) and web site:**
```
mvn clean site
```

**To make the site only:**
```
mvn clean site [-Dlinkcheck.skip=true]
``` 
It will located is in the directory "target/site/index.html"



**To quickly generate all binaries:**
```
mvn clean -Passembly package
```