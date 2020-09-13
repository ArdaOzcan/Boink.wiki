# Table of Contents
- [Functions](#functions)
  * [Definition](#definition)
  * [Giving](#giving)
    + [About](#about)
    + [Usage](#usage)
    
# Functions
## Definition
You can declare and define a function using the `fn` 
keyword, then the name of the function and then a list of
argument declarations inside parenthesis. After the
declaration, you must define a body for the function.
Every statement is separated by a new line and the 
body ends with a semi colon. (see [Syntax Rules](https://github.com/ArdaOzcan/Boink/wiki/Syntax-Rules))
```
import io

fn printInfo(string msg)
    io.writeLine("INFO: " + msg)
;
```
## Giving
### About
__*giving*__ in Boink is what is called __*returning*__ in other 
languages. It was named giving instead of returning 
because in Boink, every function __*returns*__ but only some functions __*give*__. Also the idea of a function returning an object to the caller doesn't make sense if the function didn't take anything from the caller
(such as arguments). That's why a function giving an object makes more sense.
### Usage
You can declare a give type using the arrow operator (`->`), if no give type
was declared, the function doesn't have a give type (much like a void function in C).

There are 2 rules:
* If a function has a give type, it must give at some point.
* If a function doesn't have a give type, it can't return.
```
import io

fn input(string prompt) -> string
    io.write(prompt)
    give io.readLine()
;
```