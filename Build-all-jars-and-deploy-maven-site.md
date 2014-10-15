Building all binaries:
```
mvn clean -Pdistro package
```

To make the site deployment, I did the following:
- Run "mvn clean site" to generate the site. It is in the directory "target/site"
- SFTP to "oburn,checkstyle@web.sourceforge.net".
- Update the new site to "htdocs-new"
- Rename "htdocs" to "htdocs-5.6" to keep the old site
- Rename "htdocs-new" to "htdocs" to make the new site active

