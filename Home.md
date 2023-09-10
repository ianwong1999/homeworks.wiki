```
Author: ianwong1999
Branch: homework5
Commit: 89486e7f6a1c3fc59f83465a484b2811138385ba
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
 1/11 Test  #1: DrawerValidationTest.InitializeWithFixedSize .....................***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = DrawerValidationTest.InitializeWithFixedSize
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from DrawerValidationTest
[ RUN      ] DrawerValidationTest.InitializeWithFixedSize
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/drawer_test.cpp:15: Failure
Expected equality of these values:
  drawer.size().rows
    Which is: 24
  42

/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/drawer_test.cpp:16: Failure
Expected equality of these values:
  drawer.size().cols
    Which is: 80
  84

/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/drawer_test.cpp:17: Failure
Expected equality of these values:
  drawer.rows()
    Which is: 24
  42

/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/drawer_test.cpp:18: Failure
Expected equality of these values:
  drawer.cols()
    Which is: 80
  84

[  FAILED  ] DrawerValidationTest.InitializeWithFixedSize (0 ms)
[----------] 1 test from DrawerValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] DrawerValidationTest.InitializeWithFixedSize

 1 FAILED TEST

      Start  3: ImageValidationTest.DefaultConstructorCreatesAnEmptyImage
 2/11 Test  #3: ImageValidationTest.DefaultConstructorCreatesAnEmptyImage ........   Passed    0.00 sec
      Start  4: ImageValidationTest.ImageCreatedWithSizeHasCorrectSize
 3/11 Test  #2: DrawerValidationTest.SetFromImage ................................***Failed    0.01 sec
Running main() from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = DrawerValidationTest.SetFromImage
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from DrawerValidationTest
[ RUN      ] DrawerValidationTest.SetFromImage
unknown file: Failure
C++ exception with description "basic_string::substr: __pos (which is 458) > this->size() (which is 2)" thrown in the test body.

[  FAILED  ] DrawerValidationTest.SetFromImage (1 ms)
[----------] 1 test from DrawerValidationTest (1 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (1 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] DrawerValidationTest.SetFromImage

 1 FAILED TEST

      Start  5: ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor
 4/11 Test  #4: ImageValidationTest.ImageCreatedWithSizeHasCorrectSize ...........   Passed    0.00 sec
      Start  6: ImageTest.AtMethodSetsAndReturnsCorrectColor
 5/11 Test  #5: ImageValidationTest.ImageCreatedWithSizeHasCorrectDefaultColor ...   Passed    0.01 sec
      Start  7: ImageTest.CanBeConstructedByCopyingAnExistingImage
 6/11 Test  #6: ImageTest.AtMethodSetsAndReturnsCorrectColor .....................   Passed    0.01 sec
      Start  8: ImageTest.CanBeConstructedByMovingAnExistingImage
 7/11 Test  #7: ImageTest.CanBeConstructedByCopyingAnExistingImage ...............   Passed    0.00 sec
      Start  9: StbImageDataViewValidationTest.Initialization
 8/11 Test  #8: ImageTest.CanBeConstructedByMovingAnExistingImage ................   Passed    0.00 sec
      Start 10: StbImageDataViewValidationTest.MoveConstructor
 9/11 Test  #9: StbImageDataViewValidationTest.Initialization ....................   Passed    0.00 sec
      Start 11: StbImageDataViewValidationTest.MoveAssignmentOperator
10/11 Test #10: StbImageDataViewValidationTest.MoveConstructor ...................***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = StbImageDataViewValidationTest.MoveConstructor
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from StbImageDataViewValidationTest
[ RUN      ] StbImageDataViewValidationTest.MoveConstructor
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/stb_image_data_view_test.cpp:36: Failure
Value of: image.empty()
  Actual: false
Expected: true

[  FAILED  ] StbImageDataViewValidationTest.MoveConstructor (0 ms)
[----------] 1 test from StbImageDataViewValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] StbImageDataViewValidationTest.MoveConstructor

 1 FAILED TEST

11/11 Test #11: StbImageDataViewValidationTest.MoveAssignmentOperator ............***Failed    0.00 sec
Running main() from /tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/external/googletest/googletest/src/gtest_main.cc
Note: Google Test filter = StbImageDataViewValidationTest.MoveAssignmentOperator
[==========] Running 1 test from 1 test suite.
[----------] Global test environment set-up.
[----------] 1 test from StbImageDataViewValidationTest
[ RUN      ] StbImageDataViewValidationTest.MoveAssignmentOperator
/tmp/homework_checker/pixelator_27bf2274c98672c35010775fb1249d61/validation_tests/stb_image_data_view_test.cpp:55: Failure
Value of: image.empty()
  Actual: false
Expected: true

[  FAILED  ] StbImageDataViewValidationTest.MoveAssignmentOperator (0 ms)
[----------] 1 test from StbImageDataViewValidationTest (0 ms total)

[----------] Global test environment tear-down
[==========] 1 test from 1 test suite ran. (0 ms total)
[  PASSED  ] 0 tests.
[  FAILED  ] 1 test, listed below:
[  FAILED  ] StbImageDataViewValidationTest.MoveAssignmentOperator

 1 FAILED TEST


64% tests passed, 4 tests failed out of 11

Total Test time (real) =   0.03 sec

The following tests FAILED:
	  1 - DrawerValidationTest.InitializeWithFixedSize (Failed)
	  2 - DrawerValidationTest.SetFromImage (Failed)
	 10 - StbImageDataViewValidationTest.MoveConstructor (Failed)
	 11 - StbImageDataViewValidationTest.MoveAssignmentOperator (Failed)

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
