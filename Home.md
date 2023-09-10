```
Author: ianwong1999
Branch: homework5
Commit: e621f3fafddeef438fce33baea11bfd6555a89dd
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
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_failure_reason':
stb_image_data_view_test.cpp:(.text+0x1df40): multiple definition of `stbi_failure_reason'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1d250): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_image_free':
stb_image_data_view_test.cpp:(.text+0x1df50): multiple definition of `stbi_image_free'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1d260): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_set_flip_vertically_on_load':
stb_image_data_view_test.cpp:(.text+0x1df60): multiple definition of `stbi_set_flip_vertically_on_load'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1d270): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_set_flip_vertically_on_load_thread':
stb_image_data_view_test.cpp:(.text+0x1df70): multiple definition of `stbi_set_flip_vertically_on_load_thread'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1d280): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_load':
stb_image_data_view_test.cpp:(.text+0x1df90): multiple definition of `stbi_load'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1d2a0): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_load_from_file':
stb_image_data_view_test.cpp:(.text+0x1e120): multiple definition of `stbi_load_from_file'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1d430): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_load_from_file_16':
stb_image_data_view_test.cpp:(.text+0x1e270): multiple definition of `stbi_load_from_file_16'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1d580): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_load_16':
stb_image_data_view_test.cpp:(.text+0x1e3c0): multiple definition of `stbi_load_16'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1d6d0): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_load_16_from_memory':
stb_image_data_view_test.cpp:(.text+0x1e550): multiple definition of `stbi_load_16_from_memory'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1d860): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_load_16_from_callbacks':
stb_image_data_view_test.cpp:(.text+0x1e5f0): multiple definition of `stbi_load_16_from_callbacks'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1d900): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_load_from_memory':
stb_image_data_view_test.cpp:(.text+0x1e710): multiple definition of `stbi_load_from_memory'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1da20): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_load_from_callbacks':
stb_image_data_view_test.cpp:(.text+0x1e7b0): multiple definition of `stbi_load_from_callbacks'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1dac0): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_load_gif_from_memory':
stb_image_data_view_test.cpp:(.text+0x1e8d0): multiple definition of `stbi_load_gif_from_memory'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1dbe0): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_loadf_from_memory':
stb_image_data_view_test.cpp:(.text+0x1ec10): multiple definition of `stbi_loadf_from_memory'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1df20): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_loadf_from_callbacks':
stb_image_data_view_test.cpp:(.text+0x1ecb0): multiple definition of `stbi_loadf_from_callbacks'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1dfc0): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_loadf':
stb_image_data_view_test.cpp:(.text+0x1edd0): multiple definition of `stbi_loadf'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1e0e0): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_loadf_from_file':
stb_image_data_view_test.cpp:(.text+0x1ef30): multiple definition of `stbi_loadf_from_file'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1e240): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_is_hdr_from_memory':
stb_image_data_view_test.cpp:(.text+0x1f050): multiple definition of `stbi_is_hdr_from_memory'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1e360): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_is_hdr':
stb_image_data_view_test.cpp:(.text+0x1f0e0): multiple definition of `stbi_is_hdr'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1e3f0): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_is_hdr_from_file':
stb_image_data_view_test.cpp:(.text+0x1f220): multiple definition of `stbi_is_hdr_from_file'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1e530): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_is_hdr_from_callbacks':
stb_image_data_view_test.cpp:(.text+0x1f340): multiple definition of `stbi_is_hdr_from_callbacks'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1e650): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_ldr_to_hdr_gamma':
stb_image_data_view_test.cpp:(.text+0x1f430): multiple definition of `stbi_ldr_to_hdr_gamma'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1e740): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_ldr_to_hdr_scale':
stb_image_data_view_test.cpp:(.text+0x1f440): multiple definition of `stbi_ldr_to_hdr_scale'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1e750): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_hdr_to_ldr_gamma':
stb_image_data_view_test.cpp:(.text+0x1f450): multiple definition of `stbi_hdr_to_ldr_gamma'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1e760): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_hdr_to_ldr_scale':
stb_image_data_view_test.cpp:(.text+0x1f470): multiple definition of `stbi_hdr_to_ldr_scale'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1e780): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_zlib_decode_malloc_guesssize':
stb_image_data_view_test.cpp:(.text+0x1f490): multiple definition of `stbi_zlib_decode_malloc_guesssize'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1e7a0): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_zlib_decode_malloc':
stb_image_data_view_test.cpp:(.text+0x1f570): multiple definition of `stbi_zlib_decode_malloc'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1e880): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_zlib_decode_malloc_guesssize_headerflag':
stb_image_data_view_test.cpp:(.text+0x1f590): multiple definition of `stbi_zlib_decode_malloc_guesssize_headerflag'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1e8a0): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_zlib_decode_buffer':
stb_image_data_view_test.cpp:(.text+0x1f670): multiple definition of `stbi_zlib_decode_buffer'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1e980): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_zlib_decode_noheader_malloc':
stb_image_data_view_test.cpp:(.text+0x1f720): multiple definition of `stbi_zlib_decode_noheader_malloc'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1ea30): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_zlib_decode_noheader_buffer':
stb_image_data_view_test.cpp:(.text+0x1f800): multiple definition of `stbi_zlib_decode_noheader_buffer'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1eb10): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_set_unpremultiply_on_load':
stb_image_data_view_test.cpp:(.text+0x1f8b0): multiple definition of `stbi_set_unpremultiply_on_load'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1ebc0): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_convert_iphone_png_to_rgb':
stb_image_data_view_test.cpp:(.text+0x1f8c0): multiple definition of `stbi_convert_iphone_png_to_rgb'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1ebd0): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_set_unpremultiply_on_load_thread':
stb_image_data_view_test.cpp:(.text+0x1f8d0): multiple definition of `stbi_set_unpremultiply_on_load_thread'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1ebe0): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_convert_iphone_png_to_rgb_thread':
stb_image_data_view_test.cpp:(.text+0x1f8f0): multiple definition of `stbi_convert_iphone_png_to_rgb_thread'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1ec00): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_info':
stb_image_data_view_test.cpp:(.text+0x1f910): multiple definition of `stbi_info'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1ec20): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_info_from_file':
stb_image_data_view_test.cpp:(.text+0x1fa90): multiple definition of `stbi_info_from_file'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1eda0): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_is_16_bit':
stb_image_data_view_test.cpp:(.text+0x1fbd0): multiple definition of `stbi_is_16_bit'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1eee0): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_is_16_bit_from_file':
stb_image_data_view_test.cpp:(.text+0x1fd20): multiple definition of `stbi_is_16_bit_from_file'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1f030): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_info_from_memory':
stb_image_data_view_test.cpp:(.text+0x1fe40): multiple definition of `stbi_info_from_memory'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1f150): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_info_from_callbacks':
stb_image_data_view_test.cpp:(.text+0x1fed0): multiple definition of `stbi_info_from_callbacks'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1f1e0): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_is_16_bit_from_memory':
stb_image_data_view_test.cpp:(.text+0x1ffe0): multiple definition of `stbi_is_16_bit_from_memory'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1f2f0): first defined here
/usr/bin/ld: CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o: in function `stbi_is_16_bit_from_callbacks':
stb_image_data_view_test.cpp:(.text+0x202d0): multiple definition of `stbi_is_16_bit_from_callbacks'; CMakeFiles/validation_tests.dir/drawer_test.cpp.o:drawer_test.cpp:(.text+0x1f5e0): first defined here
collect2: error: ld returned 1 exit status
gmake[2]: *** [validation_tests/CMakeFiles/validation_tests.dir/build.make:132: validation_tests/validation_tests] Error 1
gmake[1]: *** [CMakeFiles/Makefile2:1284: validation_tests/CMakeFiles/validation_tests.dir/all] Error 2
gmake: *** [Makefile:166: all] Error 2

```

**`stdout`**
```
-- CMAKE_BUILD_TYPE: Release
-- PROJECT_SOURCE_DIR="/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61"
-- ┌─ FTXUI options ─────────────────────
-- │ FTXUI_ENABLE_INSTALL     : ON
-- │ FTXUI_BUILD_EXAMPLES     : OFF
-- │ FTXUI_QUIET              : OFF
-- │ FTXUI_BUILD_DOCS         : OFF
-- │ FTXUI_BUILD_TESTS        : OFF
-- │ FTXUI_BUILD_TESTS_FUZZER : OFF
-- │ FTXUI_ENABLE_COVERAGE    : OFF
-- │ FTXUI_DEV_WARNINGS       : OFF
-- │ FTXUI_CLANG_TIDY         : OFF
-- └─────────────────────────────────────
-- Configuring done (0.2s)
-- Generating done (0.0s)
-- Build files have been written to: /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/build
[  2%] Built target gtest
[ 10%] Built target screen
[ 12%] Built target use_stb_image
[ 14%] Built target gmock
[ 16%] Built target gtest_main
[ 18%] Built target use_ftxui
[ 21%] Built target pixelate
[ 22%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/drawer_test.cpp.o
[ 66%] Built target dom
[ 68%] Built target gmock_main
[ 96%] Built target component
[ 97%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/image_test.cpp.o
[ 98%] Building CXX object validation_tests/CMakeFiles/validation_tests.dir/stb_image_data_view_test.cpp.o
[100%] Linking CXX executable validation_tests

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
