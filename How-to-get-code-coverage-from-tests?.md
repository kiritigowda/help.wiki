Testing is an integral part of any project. But how efficient are the tests? How much of the code has been tested? This is where the role of code coverage tool comes into play.

This wiki will elaborate on how to use code coverage tool LCOV.  

## Dependencies

* lcov
````
sudo apt-get install lcov
````
# Steps to generate test coverage results

* Step 1: build your project with the following cmake option
    * if .cpp files use CXX_FLAGS, else if C files use C_FLAGS
````
        -DCMAKE_CXX_FLAGS="-Wall -fprofile-arcs -ftest-coverage"
        -DCMAKE_C_FLAGS="-Wall -fprofile-arcs -ftest-coverage"
````

* Step 2: Run all your tests and generate test data with following command 
> Step A: Run test on the project which was built with cmake cxx flags
>> Step B: Once the test run is complete and validate your results. 
>>> Step C: Run the below command
````
lcov --capture --directory ../FOLDER-WHERE-YOUR-PROJECT-OBJ-FILES-ARE-LOCATED/ --output-file OUTPUT_FILE_NAME.info
````

* Step 3: Generate the HTML test coverage report with the following command
````
genhtml OUTPUT_FILE_NAME.info --output-directory OUTPUT_DIRECTORY
````