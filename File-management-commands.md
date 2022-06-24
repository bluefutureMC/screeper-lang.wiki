## _INCLUDE_

Used to include pieces of code from other files into the current file. Usually used to include _.sch_ files, but can be used on any other type of file as well.

**Syntax**
```
#include ("path_to_header"|<path_to_standard_header>)
```

At the preprocessing phase, the preprocessor will copy the contents of the file at `"path_to_header"` into the current file at the place this command was written. The path to the file to include is surrounded by quotes and is relative to the file this command is run from. Optionally, it is possible to surround the file path with the `<>` signs to signal that the path is relative to the _standard library folder_ defined in the compiler's config.

**Examples of the INCLUDE command**
```
// Includes the a file from the current file's directory
#include "foobar.sch"
// Includes the a file from the current file's parent directory
#include "./../boop.sch"
// Includes the a file from the standard library folder
#include <memory.sch>
```

## _FILE_

Used to create/edit text files at compilation destination folder.

**Syntax**
```
#file <write|append> <file-path>
<content>
#endfile

#file json <file-path> <json-path> <set|merge|append|prepend>
<json-content>
#endfile
```

At the preprocessing phase, the preprocessor will create/edit the file at `<file-path>` and write the given content into it. If the file doesn't already exist, this command will create it. The `<file-path>` is relative to the compilation destination folder root and is not allowed to move outside of it. To signal the end of the content, use the `#endfile` command.

This command has 3 modes: 
### write
Will override the file at `<file-path>` with `<content>`.

**Examples of the FILE WRITE command**
```
#file write "credits.txt"
This pack was created by ME!
#endfile
```
At compilation, the file at `<compilation-folder>/credits.txt` will contain:
```
This pack was created by ME!
```

Another example:
```
#file write "credits.txt"
This pack was created by ME!
#endfile
...
#file write "credits.txt"
This pack was created by 0RPH4N!
#endfile
```
At compilation, the file at `<compilation-folder>/credits.txt` will contain:
```
This pack was created by 0RPH4N!
```

### append
Will write `<content>` at the end of the file at `<file-path>`. If the file doesn't already exist, it will be created and `<content>` will be written into it.

**Examples of the FILE APPEND command**
```
#file write "credits.txt"
This pack was created by ME!
#endfile
```
At compilation, the file at `<compilation-folder>/credits.txt` will contain:
```
This pack was created by ME!
```

Another example:
```
#file write "credits.txt"
This pack was created by ME!
#endfile
...
#file write "credits.txt"

and 0RPH4N!
#endfile
```
At compilation, the file at `<compilation-folder>/credits.txt` will contain:
```
This pack was created by ME!
and 0RPH4N!
```

### json
Will parse the json content in the file at `<file-path>`, modify the json component at `<json-path>`, and rewrite it into the file. If the file doesn't already exist, this command will create it and the components needed to access `<json-path>`. If the file at `<file-path>` does not contain valid json, it will be overwritten as if it hadn't existed. 

The way this mode targets the portion of the json component to edit is with `<json-path>`. This path is structured as a chain of keys/indices that indicate the place in the component to edit, where `.` symbolizes access to a child component, and `[<index>]` symbolizes the element at `<index>` in a list.

This mode also has 4 modification modes: _set_ - simply sets the value at the `<json-path>` to `<json-content>`, _merge_ - combines the component at `<json-path>` with the component given in `<json-content>`, _append_ - adds `<json-content>` to the end of the list at `<json-path>`, and _prepend_ - adds `<json-content>` to the start of the list at `<json-path>`. If _merge_ is used and `<json-path>` is not a component/empty, or _append_/_prepend_ is used and `<json-path>` is not a list/empty, a compilation error will occour.

**Examples of the FILE JSON command**
```
#file json "data/minecraft/tags/functions/load.json" "values" set
["cool_pack:load"]
#endfile
```
At compilation, the file at `<compilation-folder>/data/minecraft/tags/functions/load.json` will contain:
```
{"values":["cool_pack:load"]}
```

Lets assume this command runs after the last example:
```
#file json "data/minecraft/tags/functions/load.json" "values" append
"cool_pack:load2"
#endfile
```
At compilation, the file will now contain:
```
{"values":["cool_pack:load","cool_pack:load2"]}
```

Lets now assume this command runs:
```
#file json "data/minecraft/tags/functions/load.json" "" merge
{"replace":false}
#endfile
```
At compilation, the file will now contain:
```
{"replace":false,"values":["cool_pack:load","cool_pack:load2"]}
```