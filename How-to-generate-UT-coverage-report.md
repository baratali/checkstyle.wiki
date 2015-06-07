Generate HTML report (ATTENTION: "clean" is required to avoid strange reports !!! always do it!):
```
mvn clean compile cobertura:cobertura
```

review report in browser:
```
firefox target/site/cobertura/index.html
```

Please verify that your sources conform with minimal coverage level:
```
mvn verify
```