```
Author: ianwong1999
Branch: homework5
Commit: c733fd76cc5e0ff8be1aa1a04604234d02cf568e
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 5 | Pixelator build | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ❌ |

# Encountered errors

<details><summary><b>Homework 5 | Pixelator build | Inject and build validation tests</b></summary>


**`Status code`** 2

**`stderr`**
```css
CMake Warning (dev) in CMakeLists.txt:
  No project() command is present.  The top-level CMakeLists.txt file must
  contain a literal, direct call to the project() command.  Add a line of
  code such as

    project(ProjectName)

  near the top of the file, but after cmake_minimum_required().

  CMake is pretending there is a "project(Project)" command on the first
  line.
This warning is for project developers.  Use -Wno-dev to suppress it.

CMake Warning (dev) in CMakeLists.txt:
  cmake_minimum_required() should be called prior to this top-level project()
  call.  Please see the cmake-commands(7) manual for usage documentation of
  both commands.
This warning is for project developers.  Use -Wno-dev to suppress it.

CMake Error at validation_tests/CMakeLists.txt:2 (add_subdirectory):
  add_subdirectory given source
  "/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest"
  which is not an existing directory.


CMake Warning (dev) in CMakeLists.txt:
  No cmake_minimum_required command is present.  A line of code such as

    cmake_minimum_required(VERSION 3.27)

  should be added at the top of the file.  The version specified may be lower
  if you wish to support older CMake versions for this project.  For more
  information run "cmake --help-policy CMP0000".
This warning is for project developers.  Use -Wno-dev to suppress it.

gmake: *** [Makefile:194: cmake_check_build_system] Error 1

```

**`stdout`**
```
-- Configuring incomplete, errors occurred!

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
