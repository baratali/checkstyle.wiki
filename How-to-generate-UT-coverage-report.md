Generate HTML report (it takes about 2 min to generate):
```
mvn clean cobertura:cobertura
```

review report in browser:
```
firefox target/site/cobertura/index.html
```

Please verify that your sources conform with minimal coverage level:
```
mvn verify
```