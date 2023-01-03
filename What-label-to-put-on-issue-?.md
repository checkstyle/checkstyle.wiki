### After issue is created
by somebody from internet, maintainers should review it and place **approved** label is all is clear and all maintainers agreed on expected behavior.

some other labels can be set to easy grouping and categorization of issues, like **CI**, **indentation**, **antlr**, **antlr-javadoc**

### After fix is merged
issue has to be marked by one of following labels that drive placing issue in release notes groups:
- **breaking compatibility**
- **new feature**
- **bug**
- **miscellaneous** 

**breaking compatibility** - should be placed if fix affect configuration in such a way that end user has to change configuration.

**new feature** - new module or new property introduced. Applications/Services need to be aware about this to render/configure it properly. 

**bug** - defect is fixed

**miscellaneous** - all other issues, if any release notes labels are not applicable, this label should be placed on issue.