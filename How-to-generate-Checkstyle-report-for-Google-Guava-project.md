1) get sources:
```
git clone https://github.com/google/guava.git
```

2) change pom.xml to add Checkstyle plugin config with overridden version of checkstyle library
```
    <pluginManagement>
      <plugins>
.......
        <plugin>
          <groupId>org.apache.maven.plugins</groupId>
          <artifactId>maven-checkstyle-plugin</artifactId>
          <version>RELEASE</version>
          <dependencies>
            <dependency>
              <groupId>com.puppycrawl.tools</groupId>
              <artifactId>checkstyle</artifactId>
              <version>RELEASE</version>
            </dependency>
          </dependencies>
		  <configuration>
		    <configLocation>/google_checks.xml</configLocation>
		    <enableFilesSummary>false</enableFilesSummary>
		  </configuration>
        </plugin>
    ........
    </pluginManagement>
   </plugins>

```

3)
Run:
```
mvn clean jxr:aggregate checkstyle:checkstyle-aggregate
```

4) To make report looks good, use css : 
```
mkdir target/site/css
wget http://checkstyle.sourceforge.net/reports/google-style/guava/css/maven-base.css -O target/site/css/maven-base.css
wget http://checkstyle.sourceforge.net/reports/google-style/guava/css/maven-theme.css  -O target/site/css/maven-theme.css
```


5) Deploy to http://checkstyle.sourceforge.net/reports/google-style/guava/
```
CS_VERSION="6.9"
tar cvfz guava-report-$CS_VERSION.tar.gz target/site/
ssh -t romanivanov,checkstyle@shell.sourceforge.net create
exit
scp guava-report-$CS_VERSION.tar.gz romanivanov,checkstyle@shell.sourceforge.net:/home/project-web/checkstyle
ssh romanivanov,checkstyle@shell.sourceforge.net
cd /home/project-web/checkstyle
CS_VERSION="6.9"
tar -xvf guava-report-$CS_VERSION.tar.gz 
rm -rf reports/google-style/guava/*
mv target/site/* reports/google-style/guava/
cd reports/google-style/guava/
ln -s checkstyle-aggregate.html index.html
cd ../../../
rm -rf target/
exit
```
6) Recheck that content is updated http://checkstyle.sourceforge.net/reports/google-style/guava/