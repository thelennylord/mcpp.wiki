# Property
When programming in mcpp, you must give the program information on how to preprocess mcpp into mcfunction. This is where property comes in. Property plays an important role in mcpp. Property are defined by the `@` symbol. mcpp does not confuse property with Minecraft's selectors (`@a, @s, @e, @p`).

## Description
Description property adds description to your program. The description is later added as an comment to the mcfunction.
```
@desc String
```
This property is optional

## Export
The export property tells the program how to export the mcpp file into mcfunction.
Export has two subproperties - **single** and **pack**.
```
@export <single|pack>
```
When export is set to single, the program exports it as a single file. However, when set to pack, the program exports it by making a Minecraft datapack and adding the file into it. We will learn more about the pack subproperty later.

This property is required.

## Type
The type property tells the program whether the code should loop (executed on every tick), load on startup or be normal (does not loop or load).
```
@type <normal|loop|load>
```
The subproperty loop and load will only work when `@export` is set to pack. If `@export` is set to single and `@type` is loop or load, the program will throw an error.

This property is required.


Now we have learnt about property, let's learn preprocessing (compiling) mcpp into mcfunction.

[Next](https://github.com/thelennylord/mcpp/wiki/Preprocessing)
