Generate HTML report (ATTENTION: "clean" is required to avoid strange reports !!! always do it!):
```
 mvn -e clean test jacoco:restore-instrumented-classes jacoco:report@default-report
```

review report in browser:
```
firefox target/site/jacoco/index.html 
```

Please verify that your sources conform with minimal coverage level:
```
mvn verify
```

-------------------------------------

Jacoco way:
we never used it in build system , config was removed at [commit](https://github.com/checkstyle/checkstyle/commit/dda0b9e3ca5dfaf6345016344157d38ec0ed91c3) . It never worked better than cobertura for us.
