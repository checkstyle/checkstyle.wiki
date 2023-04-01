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

-------

Code: `if (p instanceof @MyAnno2 final Pair<I>(D t1, D t2)) {`

AST:
```
`--LITERAL_IF -> if [70:13]
    |--LPAREN -> ( [70:16]
    |--EXPR -> EXPR [70:19]
    |   `--LITERAL_INSTANCEOF -> instanceof [70:19]
    |       |--IDENT -> p [70:17]
    |       `--RECORD_PATTERN_DEF -> RECORD_PATTERN_DEF [70:30]
    |           |--MODIFIERS -> MODIFIERS [70:30]
    |           |   |--ANNOTATION -> ANNOTATION [70:30]
    |           |   |   |--AT -> @ [70:30]
    |           |   |   `--IDENT -> MyAnno2 [70:31]
    |           |   `--FINAL -> final [70:39]
    |           |--TYPE -> TYPE [70:45]
    |           |   |--IDENT -> Pair [70:45]
    |           |   `--TYPE_ARGUMENTS -> TYPE_ARGUMENTS [70:49]
    |           |       |--GENERIC_START -> < [70:49]
    |           |       |--TYPE_ARGUMENT -> TYPE_ARGUMENT [70:50]
    |           |       |   `--IDENT -> I [70:50]
    |           |       `--GENERIC_END -> > [70:51]
    |           |--LPAREN -> ( [70:52]
    |           |--RECORD_PATTERN_COMPONENTS -> RECORD_PATTERN_COMPONENTS [70:53]
    |           |   |--PATTERN_VARIABLE_DEF -> PATTERN_VARIABLE_DEF [70:53]
    |           |   |   |--MODIFIERS -> MODIFIERS [70:53]
    |           |   |   |--TYPE -> TYPE [70:53]
    |           |   |   |   `--IDENT -> D [70:53]
    |           |   |   `--IDENT -> t1 [70:55]
    |           |   |--COMMA -> , [70:57]
    |           |   `--PATTERN_VARIABLE_DEF -> PATTERN_VARIABLE_DEF [70:59]
    |           |       |--MODIFIERS -> MODIFIERS [70:59]
    |           |       |--TYPE -> TYPE [70:59]
    |           |       |   `--IDENT -> D [70:59]
    |           |       `--IDENT -> t2 [70:61]
    |           `--RPAREN -> ) [70:63]
    |--RPAREN -> ) [70:64]
```