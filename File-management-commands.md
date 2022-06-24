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

At the preprocessing phase, the preprocessor will create/edit the file at `<file-path>` and write the given content into it. If the file doesn't already exist, this command will create it.

This command has 3 modes: 
### write
Will override the file at `<file-path>` with `<content>`.

### append
Will write `<content>` at the end of the file at `<file-path>`. If the file doesn't already exist, it will be created and `<content>` will be written into it.

### json
Will parse the json content in the file at `<file-path>`, modify the json component at `<json-path>`, and rewrite it into the file. If the file doesn't already exist, this command will create it and the components needed to access `<json-path>`. If the file at `<file-path>` does not contain valid json, it will be overwritten as if it hadn't existed. 

The way this mode targets the portion of the json component to edit is with `<json-path>`. This path is structured as a chain of keys/indices that indicate the place in the component to edit, where `.` symbolizes access to a child component, and `[<index>]` symbolizes the element at `<index>` in a list.

This mode also has 4 modification modes: _set_ - simply sets the value at the `<json-path>` to `<json-content>`, _merge_ - combines the component at `<json-path>` with the component given in `<json-content>`, _append_ - adds `<json-content>` to the end of the list at `<json-path>`, and _prepend_ - adds `<json-content>` to the start of the list at `<json-path>`. If _merge_ is used and `<json-path>` is not a component, or _append_/_prepend_ is used and `<json-path>` is not a list, a compilation error will occour.