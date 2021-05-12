### -v
pyTest to run in verbose mode

***
A verbose mode is an option available in many computer operating systems, including Microsoft Windows, macOS, and Linux. It provides additional details as to what the computer is doing and what drivers and software it is loading during startup. This level of detail can be helpful for troubleshooting problems with hardware or software upon startup or after the operating system has loaded. Below is an example of verbose output in a Windows command line screen.
***

### test Discovery
* Pytest will automatically discover tests when you execute based on a standard naming convention.
* Test functions should include "test" at the beginning of the function name.
* Classes with tests in them should have "Test" at the beginning of the class name and not have an "__init__" method
* Filenames of test modules should start or end with "test". (ie. test_example.py or example_test.py)

### XUnit Sytle Setup and Teardown
* XUnit style setup/teardown functions will execute code before and after
    * Test Modules
        * def setup_module():
        * def teardown_module():
    * Test Functions
        * def setup_function():
        * def teardown_function():
    * Test Classes
        * def setup_class():
        * def teardown_class():
    * Test Methods in Test classes
        * def setup_method():
        * def teardown_method():







