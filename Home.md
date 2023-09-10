```
Author: ianwong1999
Branch: homework5
Commit: 6ce7cf7143316cafbef22172d870f886dc304e4c
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 5 | Pixelator build | Configure CMake | ✅ |
|  |  | Build code | ❌ |

# Encountered errors

<details><summary><b>Homework 5 | Pixelator build | Build code</b></summary>


**`Status code`** 2

**`stderr`**
```css
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/pixelate_image.hpp:7,
                 from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/drawer.hpp:4,
                 from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/examples/pixelate.cpp:1:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/stb_image_data_view.hpp:5:8: error: no macro name given in #ifndef directive
    5 | #ifndef
      |        ^
In file included from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/pixelate_image.hpp:7,
                 from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/drawer.hpp:4,
                 from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/examples/pixelate.cpp:1:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/stb_image_data_view.hpp: In constructor ‘pixelator::StbImageDataView::StbImageDataView(std::filesystem::__cxx11::path)’:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/stb_image_data_view.hpp:24:26: error: ‘stbi_load’ was not declared in this scope
   24 |                 image_ = stbi_load(p.c_str(), &cols_, &rows_, &channels_, kLoadAllChannels);
      |                          ^~~~~~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/stb_image_data_view.hpp: In member function ‘pixelator::StbImageDataView& pixelator::StbImageDataView::operator=(pixelator::StbImageDataView&&)’:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/stb_image_data_view.hpp:40:40: error: ‘stbi_image_free’ was not declared in this scope
   40 |                 if (image_ != nullptr) stbi_image_free(image_);
      |                                        ^~~~~~~~~~~~~~~
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/stb_image_data_view.hpp: In destructor ‘pixelator::StbImageDataView::~StbImageDataView()’:
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/pixelator/stb_image_data_view.hpp:53:17: error: ‘stbi_image_free’ was not declared in this scope
   53 |                 stbi_image_free(image_);
      |                 ^~~~~~~~~~~~~~~
gmake[2]: *** [examples/CMakeFiles/pixelate.dir/build.make:76: examples/CMakeFiles/pixelate.dir/pixelate.cpp.o] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1238: examples/CMakeFiles/pixelate.dir/all] Error 2
gmake[1]: *** Waiting for unfinished jobs....
gmake: *** [Makefile:166: all] Error 2

```

**`stdout`**
```
[  1%] Building CXX object external/googletest/googletest/CMakeFiles/gtest.dir/src/gtest-all.cc.o
[  2%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/box.cpp.o
[  3%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/color.cpp.o
[  4%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/color_info.cpp.o
[  5%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/screen.cpp.o
[  6%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/string.cpp.o
[  8%] Building CXX object external/ftxui/CMakeFiles/screen.dir/src/ftxui/screen/terminal.cpp.o
[  9%] Linking CXX static library libftxui-screen.a
[  9%] Built target screen
[ 10%] Building CXX object examples/CMakeFiles/use_stb_image.dir/use_stb_image.cpp.o
[ 11%] Linking CXX executable use_stb_image
[ 11%] Built target use_stb_image
[ 12%] Building CXX object examples/CMakeFiles/pixelate.dir/pixelate.cpp.o
[ 13%] Linking CXX static library ../../../lib/libgtest.a
[ 13%] Built target gtest

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
