## _DEFINE_ and _UNDEF_

Used to define constant value shortcuts to be copied into the code.

**Syntax**
```
#define <name> [value]
```

The command defines a new identifier `<name>`. At the preprocessing phase, the preprocessor will replace every occurrence of this identifier in the code with `[value]` if given, or with nothing if `[value]` is left empty. Anything you put in the `[value]` field will be copy-pasted into the identifier occurrences (apart from code comments). The naming convention of `<name>` is UPPER_CASE.

This command can be used in conjunction with the **IFDEF** and **IFNDEF** commands to invoke a specific compiler behavior:

```
// Choose debug mode or not
#define DEBUG

function say_hi()
{
#ifdef DEBUG
    write `say debug: hi`;
#else
    write `say hi`;
#endif
}
```

**Examples of the DEFINE command**
```
#define PI 3.141
#define NAME "Thomas"
#define EASY_MATH (1 + 3)
#define SAY_HI write `say hi`
#define SAY_HI_TWICE SAY_HI; SAY_HI;
#define LOOP_ARGS for (var arg in __ARGS)
```

**UNDEF** is used to remove the definition of an identifier from the preprocessor memory and stop replacing it in code.

**Syntax**
```
#undef <identifier>
```

**Example of the UNDEF command**
```
#define DEBUG

#ifdef DEBUG // This condition will pass
write `say hi`;
#endif

#undef DEBUG

#ifdef DEBUG // This condition will not pass
write `say hi 2`;
#endif
```

## _REPEAT_

The command repeats the contained code for every element in a constant list or given range.

**Syntax**
```
#repeat <identifier> (<constant-list>|__RANGE(start[,end[,jmp]]))
<code>
#endrepeat
```

The command will generate a repetition of `<code>` for every element of `<constant-list>` or specified range, and replace every occurrence of `<identifier>` in this repetition with the current element. To close a repeat command, use the `#endrepeat` command.

To see useful constant list definitions go to Screeper global definitions.

**Examples of the REPEAT command**
```
#repeat NUM __RANGE(4)
write `say `, NUM;
#endrepeat

// Output
write `say `, 0;
write `say `, 1;
write `say `, 2;
write `say `, 3;
```
```
#macro SAY_THINGS(...)

#repeat ARG __ARGS // Add a say command for every argument of the macro
write `say `, ARG;
#endrepeat

#endmacro
```

## _MACRO_

Used to define code snippet shortcuts using a template and a set of arguments.

**Syntax**
```
#macro <name>([param, param, .. [[,] ...]])
<code>
#endmacro
```

The command defines a new identifier `<name>` that represents a macro that optionally accepts parameters. At the preprocessing phase, the preprocessor will search for occurrences of the identifier with given parameters in the code and will replace them with the macro's `<code>`. The preprocessor will replace all argument occurrences in the copy-pasted `<code>` with the according to the given parameter. The naming convention of `<name>` is UPPER_CASE. To close a macro command, use the `#endmacro` command.

**Example of the MACRO command**
```
#macro TELL_VAL(variable)
write `tellraw @s {"storage":"`, __STORAGE(variable), `","nbt":"`, variable, `"}`;
#endmacro
```

It is also possible to define a macro with a variable amount of arguments by writing `...` in the argument list. You can then loop through the arguments using the global __ARGS definition and the REPEAT command:
```
#macro SAY_THINGS(...)

#repeat ARG __ARGS // Add a say command for every argument of the macro
write `say `, ARG;
#endrepeat

#endmacro
```