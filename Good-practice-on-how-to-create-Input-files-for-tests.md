Required:
Each test method should have unique Input file
Input file should have config be printed in comment above a class name of Input file
related line with violations should be marked by trailing comment "// violation".
it is ok if Input files are same by java content and differentiate by comments only.

Example of good Input file - https://github.com/checkstyle/checkstyle/blob/7190c47ca5515ad8cb827bc4065ae7664d2766c1/src/test/resources-noncompilable/com/puppycrawl/tools/checkstyle/checks/naming/recordcomponentname/InputRecordComponentNameLowercase.java

Test class - https://github.com/checkstyle/checkstyle/blob/7190c47ca5515ad8cb827bc4065ae7664d2766c1/src/test/java/com/puppycrawl/tools/checkstyle/checks/naming/RecordComponentNameCheckTest.java#L81

more reasons on why it matter are at: https://github.com/checkstyle/checkstyle/wiki/Checkstyle-GSoC-2021-Project-Ideas#project-name-adaptation-of-behavior-driven-development-ideas-for-testing-of-source-code-validation-algorithms