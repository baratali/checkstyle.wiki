**Building all binaries and web site:**
```
mvn clean -Pdistro package
```

**To make the site only:**
```
mvn clean compile site [-Dlinkcheck.skip=true]
``` 
It will located is in the directory "target/site/index.html"



**To quickly generate all binaries:**
```
mvn clean -Pdistro package -Dmaven.site.skip=true
```