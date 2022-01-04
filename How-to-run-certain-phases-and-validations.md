### How to run all validations:
```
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

### How to generate Pitest report:
```
.ci/pitest.sh $PROFILE
```
Where $PROFILE should be one of

* pitest-annotation
* pitest-ant
* pitest-api
* pitest-blocks
* pitest-coding
* pitest-common
* pitest-design
* pitest-filters
* pitest-gui
* pitest-header
* pitest-imports
* pitest-indentation
* pitest-javadoc
* pitest-main
* pitest-metrics
* pitest-misc
* pitest-modifier
* pitest-naming
* pitest-packagenamesloader
* pitest-regexp
* pitest-sizes
* pitest-utils
* pitest-whitespace
* pitest-xpath

The report will be generated in the folder `target/pit-reports/$CURRENT_DATE_TIME/index.html` 