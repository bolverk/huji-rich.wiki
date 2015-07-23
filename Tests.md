# Overview
In order to verify the code we compiled a test suite. Each test in the suite is a simulation of a problem with an analytic solution. We run the simulation and compare its output to the analytic solution. The tests are located in the "tests" folder.

# Running a Single Test
To run just a single test, use the following command
```bash
TEST_PATH=newtonian/two_dimensional/sedov_taylor_messy_grid; make production/$TEST_PATH/test_passed.res
```
This example runs the Sedov Taylor test. Change the TEST_PATH variable to run other tests

# Running all test
TBA