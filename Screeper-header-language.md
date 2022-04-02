# Prerequisite

**WIP**

The Screeper header language is a set of commands that are executed by the Screeper compiler's preprocessor before the compilation phase. These commands are useful for automation and for implementation of compile-time logic. The header language's purpose is to extend the Screeper language capabilities outside of the game itself and allow management of datapack files and version control.

# Automation and code generation commands

## _DEFINE_ and _UNDEF_

Used to define constant value shortcuts to be copied into the code.

**Syntax**
```
#define <name> [value]
```

The command defines a new identifier `<name>`. At the preprocessing phase, the preprocessor will replace every occurrence of this identifier in the code with `[value]` if given, or with nothing if `[value]` is left empty. Anything you put in the `[value]` field will be copy-pasted into the identifier occurrences (apart from code comments).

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

## Repeat

The command repeats the contained code for every element in a constant list or given range.

**Syntax**
```
#repeat <identifier> (<constant-list>|__RANGE(start[,end[,jmp]]))
<code>
#endrepeat
```

The command will generate a repetition of `<code>` for every element of `<constant-list>` or specified range, and replace every occurrence of `<identifier>` in this repetition with the current element.

To see useful constant list definitions go to Screeper global definitions.

## Macros

#macro funcname([param, param [...]])
#endmacro

# Conditional commands

#if const (==|!=|<|>|<=|>=) const
#elif const (==|!=|<|>|<=|>=) const
#iftype ident ("REF"|"STR"|"INT"|"FLOAT"|"DOUBLE"|"BOOL") [,(),...]
#ifntype ident ("REF"|"STR"|"INT"|"FLOAT"|"DOUBLE"|"BOOL") [,(),...]
#ifdef ident
#ifndef ident
#else
#endif

# File management commands

#include ("path_to_header"|<path_to_standard_header>)
#writefile "/path_from_data_pack_root/test.txt"
#appendfile "/path_from_data_pack_root/test.txt"
#endfile