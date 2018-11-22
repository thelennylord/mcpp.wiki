# Setting up mcpp
In order to use mcpp, you must install mcp using npm
```
npm i -g mcpp
```
**Every new command to be executed must be on a new line as mcpp doesn't support multiple commands on the same line.**

# If/else statements
mcpp converts the if statements to be compatible with Minecraft functions.

If statements executes only when the given condition is true

## Example
```
if (block ~ ~-1 ~ grass_block as @a at @s) {
    say I am on a grass block
}
```
The else statement executes when the given condition is false.

## Example
```
if (entity @e[type=cow]) {
    say There are cows!
} else {
    say There are no cows!
}
```
The elseif statement executes a new condition if the first condition is false

## Example
```
if (entity @e[type=cow]) {
    say There are cows!
} elseif (entity @e[type=pig]) {
    say Atleast there are pigs!
}
```

## Syntax
The **if** should be lowercased and should have spacing between `if (` and `) }`
To end the if statement, place the `}` bracket on a new line. The **else** should be lowered case and be written as `} else {` and ending the else statement is same as the if statement. For **elseif**, its `} elseif ([selector] condition) {` and ending the statement is same as the others. 

The `if` statement adds the ability to add selectors to the condition for testing conditions against specific users. To call a selector in the condition, it has to be contained in square brackets `[ ]` which should be located before the condition. (Refer to the syntax for examples). Use of selectors is optional.

### Syntax for if statement
```
if ([selector] condition) {
    code to be executed if condition is true
}
```

### Syntax for if and else statement
```
if ([selector] condition) {
    code to be executed if condition is true
} else {
    code to be executed if condition is false
}
```

### Syntax for if , elseif and else statement
```
if ([selector1] condition) {
    code to be executed if condition1 is true
} elseif ([selector2] condition2) {
    code to be executed if condition1 is false and condition2 is true
} else {
    code to be executed if condition1 and condition2 are false
}
```

When writing the condition in if statements, the conditions follow the pattern of `execute if..` in Minecraft. The same rule applies for the `else` statement but instead uses `execute unless..`.

# Functions
mcpp functions (not to be confused with Minecraft functions) is a block of code which is designed to perform a particular task. mcpp function is executed when something calls it. **Functions at the moment, do not support parameters and return statement** and these features will be added soon.

## Example
```
function lavaTrap() {
    execute at @a run setblock ~ ~-1 ~ lava
    execute at @a run setblock ~1 ~-1 ~ lava
    execute at @a run setblock ~ ~-1 ~1 lava
    execute at @a run setblock ~-1 ~-1 ~1 lava
    execute at @a run setblock ~-1 ~-1 ~-1 lava
    execute at @a run setblock ~ ~-1 ~-1 lava
    execute at @a run setblock ~-1 ~-1 ~ lava
    execute at @a run setblock ~-1 ~-1 ~-1 lava
}

lavaTrap()
```

## Syntax
Functions are defined with the `function` keyword, followed by a name and followed by parentheses `()`.

Function names can contain letters, digits, underscore and dash (`-`).

Functions do not support paremeters at the moment and will be added in future updates.

The code to be executed by the function is placed inside the curly brackets (`{}`)
```
function name() {
    code to be executed
}
```
Functions can be executed (or called) by writing it's name followed by parentheses `()`
```
name()
```

# Comments
mcpp supports the usage of comments. Any line beginning with `#` will be ignored by mcpp. mcpp comments are not multi-line.
```
# This command kills everyone
kill @a
# This one teleports everyone to Y axis 255!
execute as @a at @s run tp ~ 255 ~
```
However, commenting in the same line where a command is located will result in an error

Correct:
```
# This is a comment
give @a dirt
```

Wrong:
```
give @a dirt # This is a comment
```

# Variables
Variables in mcpp store numbers and strings for you and can be called to return its given value.
Currently, variables are of one type - `local`

## Syntax
In the below example, you are setting the variable `name` to the value `value`
```
local name = value
```

To call a variable's value, you have to do
```
$name
```

In the compiler, the `$name` will be replaced by the value of the variable `name` you set before.

**You cannot change the value of a variable once it has been declared.**

#

Now you have basic understanding of some features of mcpp, let's learn about **property**, which is defined by `@`

[Next](https://github.com/thelennylord/mcpp/wiki/Property)


