# Preprocessing mcpp into mcfunction
mcpp provides two ways of preprocessing (compiling) mcp into mcfunction:

## Command line:
```
mcpp i <input> [output]
```

## JavaScript File
```
const mcpp = require (`mcpp`);
mcpp(input, output);
```

`input` is the location of the file to be preprocessed. This option is required

`output` is the location where mcpp should place the preprocessed file. This option is optional.

On success, it doesn't result anything.

# Datapack creation
mcpp does the work of creating datapacks for your function files when the export property is set to **pack**. However, compiling a mcpp file with `@export pack` is different from compiling a `@export single` (where you select the input as the mcpp file).

When trying to export as pack, create a folder and put all your mcpp file which as export set to pack. Inside that folder, create a new file named `mcpdata.json`, The `mcpdata.json` should have the following content:
```json
{
    "name": "Name of the datapack",
    "description": "Description of the datapack"
}
```
The name value can be set to the name of your datapack and the description can be the description of your datapack. If any of these values are left blank or missing, it will throw an error. Now, to export files which have export set to pack, simply set the input as the `mcpdata.json` file and the compiler will do the rest for you. Files which has export set to single will be ignored and over here, all the three options of `@type` will work as compared to export type set to single where only `@type normal` would work.

Congrats! You have learnt everything about mcpp, now go ahead and start programming in mcpp. If you encounter any bugs, report them [here](https://www.github.com/thelennylord/mcpp/issues).

If you do not understand about mcpp and need help in understanding, you can contact me on Discord by joining the [server](https://discord.gg/EK576QQ).

