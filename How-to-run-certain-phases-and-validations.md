### English locale for build

If your locale if not English, before any phase that executes checkstyle junit test, run in terminal: 
`export LC_ALL=en_US.utf8`

### How to run all validations:
```
./mvnw clean verify
```

### How to run all validations for not EN locale:
use existing/installed on your local "en" locale, to get all installed locales use `locale -a`
```
export LC_ALL=en_US.utf8
./mvnw clean verify
```


### How to create commit that skips all CI
apply in terminal and make separate commit in PR to not mix with functional changes:
```
git rm .buildkite/pipeline.yml
git rm .circleci/config.yml
git rm .github/dependabot.yml
git rm .github/workflows/*
git rm .semaphore/semaphore.yml
git rm .travis.yml
git rm appveyor.yml
git rm azure-pipelines.yml
```

to restore some `git checkout HEAD -- .github/workflows/your-file-here`

### How to generate all binaries (and ".......-all.jar"  too):
```
./mvnw clean package -Pno-validations -Passembly
```

### How to generate website only:
```
./mvnw clean site -Pno-validations
``` 
Report location will be `target/site/index.html`

### How to generate pmd report:
```
./mvnw clean test-compile pmd:check
``` 
Report will printed in terminal output


### How to generate spotbugs report:
```
./mvnw clean test-compile spotbugs:check
``` 
Report will printed in terminal output


### How to generate checkstyle report:
```
./mvnw clean compile antrun:run@ant-phase-verify
```

### How to generate forbiddenapis report:
```
./mvnw clean compile test-compile forbiddenapis:testCheck@forbiddenapis-test
```

### How to run one or few tests:
```
./mvnw clean test -Dtest=XdocsPagesTest,XdocsJavaDocsTest
./mvnw clean test -Dtest=CheckerTest#testDestroy
```

### How to generate UT coverage report
Generate HTML report (ATTENTION: "clean" is required to avoid strange reports !!! always do it!):
```
./mvnw -e clean test jacoco:restore-instrumented-classes jacoco:report@default-report
```
Report location will be `target/site/jacoco/index.html`


### How to run Sevntu checks

`./mvnw clean compile checkstyle:check@sevntu-checkstyle-check`


### Setup IDEA for execution of test in English locale

Set `LC_ALL=en_US.utf8` in "Environment variables" of test execution config.
![image](https://github.com/checkstyle/checkstyle/assets/812984/7557b2e0-4a5c-4c2a-9ffb-56a24c2b944b)

