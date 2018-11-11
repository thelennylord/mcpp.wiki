# Setting up mcpp
In order to use mcpp, you must install mcp using npm
```
npm i -g mcpp
```
**Every new command to be executed must be on a new line as mcpp doesn't support multiple commands on the same line.**

# If statements
If statements executes only when the given condition is true
mcpp converts it's if statements to be compatible with Minecraft functions.

## Example
```
if (block ~ ~-1 ~ grass_block as @a at @s) {
    say I am on a grass block
}
```

## Syntax
The **if** should be lowercased and should have spacing between `if (` and `) }`
To end the if statement, place the `}` bracket on a new line
```
if (condition) {
    code to be executed if condition is true
}
```
When writing the condition in if statements, the conditions follow the pattern of `execute if..` in Minecraft. So, if you want to see if a player is under a block, add the `as @a at @s` at the last of the condition or else the code will break.

Currently, if statements do not support `else` and it is an upcoming feature.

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

Now you have basic understanding of some features of mcpp, let's learn about **property**, which is defined by `@`

[Next](https://github.com/thelennylord/mcpp/wiki/Property)


