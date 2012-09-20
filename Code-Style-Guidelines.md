### Spacing

* indentation: one tab stop
* alignment of tab stops at 8 characters
* one space before opening parenthesis
* no space after opening parenthesis
* one space after comma: foo (x, y) not foo(x,y)
* one space around operators (x == y, x && y, x != y, x = y)
* no spaces around . and -> (variable->member, variable.member)

### Bracing

* opening brace on the same line as if, else for, switch, case and while else on the same line as if closing brace
* braces in case statements allowed (if new scope needed) but not required
* open and close braces for functions on own separate lines
* opening and closing braces required even for single line if, for, while statements

### Naming

* use lower case except in SAF libraries which should follow the SAF coding style guidelines
* use descriptive names
* words separated with underscore
* functions preferably named object_verb

### Misc

* Maximum 3 levels of indentation recommended
* Maximum line length 80 chars or less
* Functions should be short and do one thing
* Pointer comparisons with NULL not 0
* Comments should consume 3 lines - see example at end
* C++ comments not allowed
* No multiple statements on a single line
* The goto primitive recommended for centralized exit from a function
* When in doubt, check K&R C book
* Try to use parallel style as much as possible

```C
/*
 * Comment example
 */
```