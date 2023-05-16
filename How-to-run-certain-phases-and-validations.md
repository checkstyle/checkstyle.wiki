### How to run all validations:
```
mvn clean verify
```

### How to run all validations for not EN locale:
use existing/installed on your local "en" locale, to get all installed locales use `locale -a`
```
export LC_ALL=en_US.utf8
mvn clean verify
```


### How to generate all binaries (and ".......-all.jar"  too):
```
mvn clean package -Passembly
```

### How to generate website only:
```
mvn clean site -Pno-validations
``` 
Report location will be `target/site/index.html`

### How to generate pmd report:
```
mvn clean test-compile pmd:check
``` 
Report will printed in terminal output


### How to generate spotbugs report:
```
mvn clean test-compile spotbugs:check
``` 
Report will printed in terminal output


### How to generate checkstyle report:
```
mvn clean compile antrun:run@ant-phase-verify
```

### How to generate UT coverage report
Generate HTML report (ATTENTION: "clean" is required to avoid strange reports !!! always do it!):
```
mvn -e clean test jacoco:restore-instrumented-classes jacoco:report@default-report
```
Report location will be `target/site/jacoco/index.html`


### How to run Sevntu checks

`mvn clean compile checkstyle:check@sevntu-checkstyle-check`
