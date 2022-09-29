Once you [built libPEConv library](https://github.com/hasherezade/libpeconv/wiki/Building-the-library), adding it to your existing Visual Studio project is easy.


##  1. Add libPEConv library to your project

###  1.1. First you need to add paths for the headers and for the lib.

+ In `Project`->`Properties`->`VC++ Directories`: set two things: 
  + Include Directories (to [LibPEConv headers](https://github.com/hasherezade/libpeconv/tree/master/libpeconv/include)) 

![](img/project_include.png)

+ Library Directories (to the directory where the `libpeconv.lib` is)

![](img/project_lib_path.png)

###  1.2. Then you need to add `libpeconv.lib` to the dependencies

+ In `Project`->`Properties`->`Linker`->`Input`: Additional Dependencies add `libpeconv.lib`

![](img/project_lib_dependency.png)

##  2. Make sure that your project uses compatibile settings

###  2.1 Build as Multihreaded (`/MT`)

+ libPeConv was built as Multithreaded, so application that use it needs to be built in the same mode

![](img/project_set_mt.png)

###  2.2 Use the same character set as libPeConv:

+ If libPeConv was built in the Multibyte mode (default), the  same mode has to be set in the project that uses it:

![](img/project_set_charset.png)

+ If libPeConv was built in the Unicode mode (CMake option `PECONV_UNICODE` was set), the current project should also have Unicode characterset enabled.

##  3. Include LibPEConv to your project

Once everything is added, you can include libpeconv header to your source code:

```cpp
#include <peconv.h>

using namespace peconv;
```

