New tokens: RECORD_PATTERN_DEF, RECORD_PATTERN_COMPONENTS

------

Code:
`if (b instanceof Box<String>(String s))`
AST:
```
|--LITERAL_IF -> if [14:8]
|   |--LPAREN -> ( [14:11]
|   |--EXPR -> EXPR [14:14]
|   |   `--LITERAL_INSTANCEOF -> instanceof [14:14]
|   |       |--IDENT -> b [14:12]
|   |       `--RECORD_PATTERN_DEF -> RECORD_PATTERN_DEF [14:25]
|   |           |--MODIFIERS -> MODIFIERS [14:25]
|   |           |--TYPE -> TYPE [14:25]
|   |           |   |--IDENT -> Box [14:25]
|   |           |   `--TYPE_ARGUMENTS -> TYPE_ARGUMENTS [14:28]
|   |           |       |--GENERIC_START -> < [14:28]
|   |           |       |--TYPE_ARGUMENT -> TYPE_ARGUMENT [14:29]
|   |           |       |   `--IDENT -> String [14:29]
|   |           |       `--GENERIC_END -> > [14:35]
|   |           |--LPAREN -> ( [14:36]
|   |           |--RECORD_PATTERN_COMPONENTS -> RECORD_PATTERN_COMPONENTS [14:37]
|   |           |   `--PATTERN_VARIABLE_DEF -> PATTERN_VARIABLE_DEF [14:37]
|   |           |       |--MODIFIERS -> MODIFIERS [14:37]
|   |           |       |--TYPE -> TYPE [14:37]
|   |           |       |   `--IDENT -> String [14:37]
|   |           |       `--IDENT -> s [14:44]
|   |           `--RPAREN -> ) [14:45]
|   |--RPAREN -> ) [14:46]
```