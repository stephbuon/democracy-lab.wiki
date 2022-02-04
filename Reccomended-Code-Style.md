"Good coding style is like correct punctuation: you can manage without it, butitsuremakesthingseasiertoread." -Hadly Wickham 

Democracy Lab encourages research assistants to practice clean and consistent coding style for the purpose of ensuring that our code is efficient, easy to read, and easy to share with lab members (including future lab members). 

### Programming in R
When practical, research assistants are asked to use [tidyverse](https://www.tidyverse.org/) functions and follow Hadley Wickham's [tidyverse style guide](https://style.tidyverse.org/), which has since been forked by Google (with some minor tweaks by the R community). In the event that a tidyverse solution is not readily evident, or is not practical, research assistants may use base R. 

TL;DR? Here are some important take-aways: 
- File names should be meaningful and end in `.R`
- Variable and function names should use only lowercase letters, numbers, and _. Use underscores (_) -- so called snake case-- to separate words within a name -- not the so called camel case. (Yes: `variable_name` No: `variableName`)
- Always put a space after a comma, never before (Yes: `[, 2]` No: `x[,1]`, `x[ ,1]`)
- Do not put spaces inside or outside parentheses for regular function calls. (Yes: `print("hello world")` No: `print ( "hello world" )`
- Place a space after () used for function arguments (Yes: `function(x) {}` No: `function(x){}`)
- Avoid position-based `switch()` statements (i.e. prefer names).
- If a function call is too long to fit on a single line, use one line each for the function name, each argument, and the closing `)`
- Don’t put `;` at the end of a line, and don’t use `;` to put multiple commands on one line.
- `%>%` should always have a space before it, and should usually be followed by a new line.

> Edits to the style guide: Wickham says: `Only use return() for early returns. Otherwise, rely on R to return the result of the last evaluated expression.` To be express intent, I always like `return()` at the end of a function. Wickham says: "Comments should be in sentence case" -- for our purposes, they can use whatever case. 

### Programming in Python
Research assistant are encouraged to follow [Google's style guide](https://google.github.io/styleguide/pyguide.html) for Python.

TL;DR? Here are some important take-aways: 
- Python filenames must have a `.py` extension and must not contain dashes (-).
- Prefer small and focused functions.
- Use the `pylintrc` linter.
- Use import statements for packages and modules only, not for individual classes or functions.
- Avoid global variables--assignment to global variables are done when the module is first imported so they have the ability to change module behavior. 
- Use the "implicit" false if possible (i.e., `if foo:` not `if foo != []:`)
- Do not terminate your lines with semicolons, and do not use semicolons to put two statements on the same line.
- Use parentheses only where they are required (i.e. to prioritize something or to assign tuples). 
- Indent your code blocks with 4 spaces.
- No whitespace before the open paren/bracket that starts an argument list, indexing or slicing (yes: `print(variable)` no: `print (variable)`)
- Surround binary operators with a single space on either side for assignment, comparisons, and Booleans (yes: `x == 1` no: `x<1`)
- Imports should be on separate lines (No: `import os, csv`)
- Classes should have a docstring below the class definition describing the class. 

```
class SampleClass:
    """Summary of class here.

    Longer class information....
    Longer class information....

    Attributes:
        likes_spam: A boolean indicating if we like SPAM or not.
        eggs: An integer count of the eggs we have laid.
    """

    def __init__(self, likes_spam: bool = False):
        """Inits SampleClass with blah."""
        self.likes_spam = likes_spam
        self.eggs = 0

    def public_method(self):
        """Performs operation blah."""
```

### Programming in Other Languages 
Use Google's style guides for: 
- [JavaScript](https://google.github.io/styleguide/jsguide.html)
- [C++](https://google.github.io/styleguide/cppguide.html)
- [C#](https://google.github.io/styleguide/csharp-style.html)

