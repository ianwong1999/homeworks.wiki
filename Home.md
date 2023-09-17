```
Author: ianwong1999
Branch: homework5
Commit: 92eb08af2fb36b79d688dcd7e1e5e0091383ae6b
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 5 | Pixelator build | Configure CMake | ✅ |
|  |  | Build code | ✅ |
|  |  | Run your tests | ✅ |
|  |  | Inject and build validation tests | ✅ |
|  |  | Run your and validation tests | ❌ |

# Encountered errors

<details><summary><b>Homework 5 | Pixelator build | Run your and validation tests</b></summary>


**`Status code`** 8

**`stderr`**
```css
Errors while running CTest

```

**`stdout`**
```
Internal ctest changing into directory: /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/build
Test project /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/build
      Start  1: DrawerValidationTest.InitializeWithFixedSize
      Start  2: DrawerValidationTest.SetFromImage
 1/11 Test  #1: DrawerValidationTest.InitializeWithFixedSize .....................   Passed    0.00 sec
      Start  3: ImageValidationTest.DefaultConstructorCreatesAnEmptyImage
 2/11 Test  #2: DrawerValidationTest.SetFromImage ................................***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = DrawerValidationTest.SetFromImage
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from DrawerValidationTest
[ RUN      ] DrawerValidationTest.SetFromImage
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/drawer_test.cpp:27: Failure
Expected equality of these values:
  drawer.ToString()
    Which is: "\x1B[39m\x1B[40m  \x1B[39m\x1B[49m"
  std::string{"\x1B[39m\x1B[40m \x1B[39m\x1B[49m"}
    Which is: "\x1B[39m\x1B[40m \x1B[39m\x1B[49m"

[  FAILED  ] DrawerValidationTest.SetFromImage (0 ms)
[----------] 1 test from DrawerValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] DrawerValidationTest.SetFromImage

 1 FAILED TEST

      Start  4: ImageValidationTest.ImageCreatedWithSizeHasCorrectSize
 3/11 Test  #3: ImageValidationTest.DefaultConstructorCreatesAnEmptyImage ........   Passed    0.00 sec
      Start  5: ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor
 4/11 Test  #4: ImageValidationTest.ImageCreatedWithSizeHasCorrectSize ...........   Passed    0.00 sec
      Start  6: ImageTest.AtMethodSetsAndReturnsCorrectColor
 5/11 Test  #5: ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor ...   Passed    0.00 sec
      Start  7: ImageTest.CanBeConstructedByCopyingAnExistingImage
 6/11 Test  #6: ImageTest.AtMethodSetsAndReturnsCorrectColor .....................   Passed    0.00 sec
      Start  8: ImageTest.CanBeConstructedByMovingAnExistingImage
 7/11 Test  #7: ImageTest.CanBeConstructedByCopyingAnExistingImage ...............   Passed    0.00 sec
      Start  9: StbImageDataViewValidationTest.Initialization
 8/11 Test  #8: ImageTest.CanBeConstructedByMovingAnExistingImage ................   Passed    0.00 sec
      Start 10: StbImageDataViewValidationTest.MoveConstructor
 9/11 Test  #9: StbImageDataViewValidationTest.Initialization ....................   Passed    0.00 sec
      Start 11: StbImageDataViewValidationTest.MoveAssignmentOperator
10/11 Test #10: StbImageDataViewValidationTest.MoveConstructor ...................   Passed    0.00 sec
11/11 Test #11: StbImageDataViewValidationTest.MoveAssignmentOperator ............   Passed    0.00 sec

91% tests passed, 1 tests failed out of 11

Total Test time (real) =   0.03 sec

The following tests FAILED:
	  2 - DrawerValidationTest.SetFromImage (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
