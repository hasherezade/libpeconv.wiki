Once you [built libPEConv library](https://github.com/hasherezade/libpeconv/wiki/Building-the-library), adding it to your existing Visual Studio project is easy.

1. First you need to add paths for the headers and for the lib.

+ In `Project`->`Properties`->`VC++ Directories`: set two things: 
  + Include Directories (to [LibPEConv headers](https://github.com/hasherezade/libpeconv/tree/master/libpeconv/include)) 

![](img/project_include.png)

  + Library Directories (to the directory where the `libpeconv.lib` is)

![](img/project_lib_path.png)

2. Then you need to add `libpeconv.lib` to the dependencies

+ In `Project`->`Properties`->`Linker`->`Input`: Additional Dependencies
  + add `libpeconv.lib`

![](img/project_lib_dependency.png)


3. Once everything is added, you can include LibPEConv to your project using:

```cpp
#include <peconv.h>

using namespace peconv;
```
