Those are [script macros from CBA](https://github.com/CBATeam/CBA_A3/blob/master/addons/main/script_macros_common.hpp). They make it easier to code modules for the addon since it automatically tags all variables with the addon name followed by the module name. To use them in a file you must first include the script component for the module you are working on.

```#include "script_component.hpp"```

The module name is defined in the file `script_component.hpp` in the root of the module folder. The addon name is defined in the `main` module's folder in the file `script_mod.hpp`.