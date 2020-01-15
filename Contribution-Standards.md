### Formatting
* Indent by two spaces, and never use tab characters.
* Use UNIX-style line breaks.
* Remove trailing white space.
* Use semicolons at the ends of lines as appropriate.
* Limit line length to approximately 80-characters (soft limit).
* Prefer template literals or double quotes for strings.
* Place opening curly braces on the same line as the function/condition.
* Use let and const instead of var.
* Declare one variable per let/const statement.

### Naming conventions
* Use camelCase for variables, properties and function names.
* Use PascalCase for class names.
* Use UPPERCASE for constants.

### Object instantiation
* Use trailing commas and put short declarations on a single line. 
* Prefer unquoted, one-word object keys.
* Place constructors at the tops of class declarations.
* Remove spaces between brackets and their contents.

### Conditionals
* Use the strict equality operator for conditionals.
* For non-trivial conditionals, assign the result to a descriptive variable name before use.

### Functions
* Keep functions reasonably short.
* Break reused logic out into its own function if applicable.
* Eagerly return from functions for invalid conditions, instead of using if-else.
* For chained methods (e.g., for promises), use one method per line.

### Comments
* Use double-slashes for every line of a multi-line comment.

### Miscellaneous
* Require statements should be at the top.
* Phrase Git commit messages in present tense.