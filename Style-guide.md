# Webserv organisation and code style guide

## Repo structure
- src/
- inc/

## Variable names
`lowerCamelCase`

## Function names
`lowerCamelCase`

## Class names
`PascalCase` (a.k.a. UpperCamelCase)

## Clang-format
```clang-format
IndentWidth: 4
ColumnLimit: 120
UseTab: Never
AlignConsecutiveDeclarations: true
AlignConsecutiveAssignments: true
PointerAlignment: Left
DerivePointerAlignment: false
AllowShortFunctionsOnASingleLine: false
AlignTrailingComments: true
IndentAccessModifiers: false
```

## Headers in files
- `// HeaderName.hpp` or `// FileName.cpp` at the top

## Pragma once instead of ifndef

## Includes
see [Include-strategy](Include-strategy.md)

## Variables names in headers
No variable names, only variable types:
- don't do this: `std::string  function(std::string& path, std::string& target);`
- do this instead: `std::string  function(std::string&, std::string&);`
