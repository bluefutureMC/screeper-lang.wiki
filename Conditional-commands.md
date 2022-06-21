## _IF_, _ELIF_ and _ELSE_

Used to signal parts of the code that should only be compiled under certain conditions. The IF command is used as the initial condition, ELIF states an alternative condition in the case where the initial one doesn't pass, and ELSE is used when no condition is passed.

**Syntax**
```
#if <const-value> (==|!=|<|>|<=|>=) <const-value>
<code1>
#elif <const-value> (==|!=|<|>|<=|>=) <const-value>
<code2>
#else
<code3>
#endif
```

At the preprocessing phase, the preprocessor will evaluate the condition at the IF command. If the condition passes, `<code1>` will be written. if not, the preprocessor will evaluate the ELIF condition. If it passes, `<code2>` will be written. If non of the conditions pass, then `<code3>` will be written. To end the if command block use the `#endif` command.

The ELIF and ELSE commands are not required for use of the IF command, and multiple ELIF commands can be executed inside of one IF command.

**Examples of the IF, ELIF and ELSE commands**
```
// Print a message according to the game version
#if __MC_VERSION == "1.18"
write `say Caves and Clifs!`;
#elif __MC_VERSION == "1.19"
write `say WILD!`;
#else
write `say Is this new?`;
#endif

// Print the given expression only if it's a string
#macro PRINT_STRINGS(var)
#if __TYPE(var) == "STR"
write `say STR: `, var;
#endif
```

## _IFDEF_ and _IFNDEF_

Used to signal parts of the code that should only be compiled if a given identifier is defined. The IFDEF command is used for checking if the identifier is defined, and the IFNDEF command is used for checking if an identifier is **not** defined.

**Syntax**
```
#ifdef <identifier>
<code>
#endif

#ifndef <identifier>
<code>
#endif
```

At the preprocessing phase, the preprocessor will check if the `<identifier>` is defined (or not defined for ifndef). If the condition passes, `<code>` will be written. If not, nothing will be written. To end the ifdef/ifndef command block use the `#endif` command.

**Examples of the IF, ELIF and ELSE commands**
```
#ifdef _DEBUG
write "# Line 54";
#endif

#ifndef NO_CATS_ALLOWED
write "summon minecraft:cat ~ ~ ~";
#endif
```