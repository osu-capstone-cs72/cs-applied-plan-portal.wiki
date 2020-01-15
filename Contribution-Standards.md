## Formatting

* Indent by two spaces, and never use tab characters.
* Use UNIX-style line breaks (`\n`).
* Remove trailing white space.
* Use semicolons at the ends of lines as appropriate.
* Limit line length to approximately 80 characters (soft limit).
* Prefer template literals (`` `foo` ``) or double quotes for strings. Avoid escapes if possible.
* Place opening curly braces on the same line as the function/condition.
* Use `let` and `const` instead of `var`.
* Declare one variable per `let`/`const` statement.
* Make sure ESLint produces no error before merging to `master`.

## Naming conventions

* Use `lowercase` for directory names. Use dashes wisely to make long directory names more readable.
* Use `camelCase` for file names. File extensions must be lowercase.
* Use `camelCase` for variables, properties and function names.
* Use `PascalCase` for class names.
* Use `camelCase` for most constants.
* Use `UPPERCASE` for constants that represent values with arbitrary meaning. Use underscores wisely to make long constant names more readable.

## Object instantiation

* Use trailing commas and put short declarations on a single line.
* Prefer unquoted, one-word object keys.
* Place constructors at the tops of class declarations.
* Remove spaces between brackets and their contents.

## Conditionals

* Use the strict equality operator (`===` and `!==`) for conditionals.
* For non-trivial conditionals, assign the result to a descriptive variable name before use.

## Functions

* Keep functions reasonably short.
* Break reused logic out into its own function if applicable.
* Eagerly return from functions for invalid conditions, instead of using if-else.
* For chained methods (e.g., for promises), use one method per line.

## Comments

* Use double-slashes (`//`) for every line of a multi-line comment.
* At least one space must follow double-slashes before the comment.

## Miscellaneous

* `require` statements should be at the top.
* Phrase Git commit messages in the present tense.
