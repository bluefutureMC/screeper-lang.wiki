#include ("path_to_header"|<path_to_standard_header>)

#file <write|append> "/path_from_pack_root/test.txt"
<content>
#endfile

#file json "/path_from_pack_root/test.json" key1.key2[0] <merge|append|prepend|set|remove>
<json-content>
#endfile
