# Prerequisite

**WIP**

The Screeper header language is a set of commands that are executed by the Screeper compiler's preprocessor before the compilation phase. These commands are useful for automation and for implementation of compile-time logic. The header language's purpose is to extend the Screeper language capabilities outside of the game itself and allow management of datapack files and version control.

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