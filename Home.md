```
Author: ianwong1999
Branch: homework5
Commit: ec265c32b4fad644039a9f2ef0ca50a8945ee4a8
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
      Start  3: DrawerValidationTest.SetFromImage
      Start  1: DrawerValidationTest.SetFromImage
 1/12 Test  #3: DrawerValidationTest.SetFromImage ................................   Passed    0.00 sec
      Start  2: DrawerValidationTest.InitializeWithFixedSize
 2/12 Test  #1: DrawerValidationTest.SetFromImage ................................   Passed    0.00 sec
      Start  4: ImageValidationTest.DefaultConstructorCreatesAnEmptyImage
 3/12 Test  #2: DrawerValidationTest.InitializeWithFixedSize .....................***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = DrawerValidationTest.InitializeWithFixedSize
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from DrawerValidationTest
[ RUN      ] DrawerValidationTest.InitializeWithFixedSize
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/drawer_test.cpp:16: Failure
Expected equality of these values:
  drawer.size().cols
    Which is: 42
  84

/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/drawer_test.cpp:18: Failure
Expected equality of these values:
  drawer.cols()
    Which is: 42
  84

[  FAILED  ] DrawerValidationTest.InitializeWithFixedSize (0 ms)
[----------] 1 test from DrawerValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] DrawerValidationTest.InitializeWithFixedSize

 1 FAILED TEST

      Start  5: ImageValidationTest.ImageCreatedWithSizeHasCorrectSize
 4/12 Test  #4: ImageValidationTest.DefaultConstructorCreatesAnEmptyImage ........   Passed    0.00 sec
      Start  6: ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor
 5/12 Test  #5: ImageValidationTest.ImageCreatedWithSizeHasCorrectSize ...........   Passed    0.00 sec
      Start  7: ImageTest.AtMethodSetsAndReturnsCorrectColor
 6/12 Test  #6: ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor ...   Passed    0.00 sec
      Start  8: ImageTest.CanBeConstructedByCopyingAnExistingImage
 7/12 Test  #7: ImageTest.AtMethodSetsAndReturnsCorrectColor .....................   Passed    0.00 sec
      Start  9: ImageTest.CanBeConstructedByMovingAnExistingImage
 8/12 Test  #8: ImageTest.CanBeConstructedByCopyingAnExistingImage ...............   Passed    0.00 sec
      Start 10: StbImageDataViewValidationTest.Initialization
 9/12 Test  #9: ImageTest.CanBeConstructedByMovingAnExistingImage ................   Passed    0.00 sec
      Start 11: StbImageDataViewValidationTest.MoveConstructor
10/12 Test #10: StbImageDataViewValidationTest.Initialization ....................   Passed    0.00 sec
      Start 12: StbImageDataViewValidationTest.MoveAssignmentOperator
11/12 Test #11: StbImageDataViewValidationTest.MoveConstructor ...................   Passed    0.00 sec
12/12 Test #12: StbImageDataViewValidationTest.MoveAssignmentOperator ............   Passed    0.00 sec

92% tests passed, 1 tests failed out of 12

Total Test time (real) =   0.02 sec

The following tests FAILED:
	  2 - DrawerValidationTest.InitializeWithFixedSize (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
