# MSVC CMake Bug

*Tracked here: https://developercommunity.visualstudio.com/t/Visual-Studio-CMake-misresolves-target_s/11138715*

The custom fork of CMake that is shipped with Visual Studio 2026 can't configure this project.

In `target_sources` it fails to account for paths `BASE_DIR` in relative file paths. Instead it first constructs absolute paths relative to `SOURCE_DIR` and then complains that they can't be found.

The example here:

```cmake
target_sources(mylib
    INTERFACE FILE_SET HEADERS
    BASE_DIRS
        include
    FILES
        mylib.hpp
)
```

Produces the following error:

```
1> [CMake]   File:
1> [CMake] 
1> [CMake]     C:/prj/msvc-cmake-bug/mylib.hpp
1> [CMake] 
1> [CMake]   must be in one of the file set's base directories:
1> [CMake] 
1> [CMake]     C:/prj/msvc-cmake-bug/include
1> [CMake] 
1> [CMake] 
```

And while `mylib.hpp` is in the `include` directory (`C:/prj/msvc-cmake-bug/include/mylib.hpp`), there obviously is no file `C:/prj/msvc-cmake-bug/include/C:/prj/msvc-cmake-bug/mylib.hpp`

This project is successfully configured with multiple versions of Kitware's vanilla CMake on multiple operating systems, including Windows, including the CMake version shipped with Visual Studio 2022. It only fails with the version shipped with Visual Studio 2026.

Failing on CMake versions:

* `4.3.1-msvc1` (latest)
