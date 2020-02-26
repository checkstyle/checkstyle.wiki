### How To validate:
```
mvn clean verify
```

### How To generate all binaries (and ".......-all.jar"  too):
```
mvn clean package -Passembly
```

### How to generate website only:
```
mvn clean site -Pno-validations
firefox target/site/index.html
``` 


### To generate pmd report:
```
mvn pmd:check
``` 
Report will printed in terminal output


### To generate findbugs report:
```
mvn clean compile findbugs:check
``` 
Report will printed in terminal output


### To run checkstyle:
```
mvn compile antrun:run@ant-phase-verify
```

### To generate UT coverage report
Generate HTML report (ATTENTION: "clean" is required to avoid strange reports !!! always do it!):
```
mvn -e clean test jacoco:restore-instrumented-classes jacoco:report@default-report
firefox target/site/jacoco/index.html 
```
