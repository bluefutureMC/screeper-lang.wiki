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

// Print message if using a specific screeper version
#if __VERSION == "0.1"
write `say Made with screeper 0.1!`;
#endif
```

## _IFTYPE_ and _IFNTYPE_
#iftype ident ("REF"|"STR"|"INT"|"FLOAT"|"DOUBLE"|"BOOL") [,(),...]
#ifntype ident ("REF"|"STR"|"INT"|"FLOAT"|"DOUBLE"|"BOOL") [,(),...]

## _IFDEF_ and _IFNDEF_
#ifdef ident
#ifndef ident