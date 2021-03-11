- [first issue] update AST docs to have examples for all tokens. add `@since` as it is our API. https://checkstyle.org/apidocs/com/puppycrawl/tools/checkstyle/api/TokenTypes.html

- [second issue] update UTs to make each test method have its own Input file with config embedded in code, `violations` as trailing comment.
We should not update Inputs in `it` folder (as google config is single)

- fix docs to put examples for Checks.

- migration to Truth in unit tests.
 