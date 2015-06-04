Generate HTML report ( by generating whole web site):
```
mvn cobertura:cobertura
```

review report in browser:
```
firefox target/site/cobertura/index.html
```

Please verify that your sources conform with minimal coverage level:
```
mvn verify
```