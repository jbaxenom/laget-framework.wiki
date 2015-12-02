There are 3 ways of running tests: using **ant**, using **maven** or using your preferred **programming IDE**.

## Running Tests with Ant
The `ant` build contains a predefined parallel cross-browser test run meant to be run in the `SAUCE` grid environment only. It is configured by the `build.xml` file in the root folder. You can set a couple of parameters for the run: `ENVIRONMENT` and `SUITE`. `ENVIRONMENT` is the variable explained above, whereas `SUITE` lets you set the cucumber tag for the tests to run.

To run the ant build, simply type `ant` in the root folder of the test framework. Everything else is automatic!

The framework will also build a nice HTML test report with the aggregated results from all the parallel runs. It can be located in `LAGET/reports` and the time and date with format "MM.dd_HH.mm.ss". Just open the file `cucumber/feature-overview.html` to get a complete and beautiful status of your tests.

## Running Tests with Maven
This is the default way of running tests. The standard phases of the maven project will run all the test suites, which is often not very convenient, but luckily the cucumber test runner provides some options to select the suite to run or change the output format.

Examples:

`mvn clean install -Dcucumber.options="--tags @pure_webdriver"`

Will run all the tests with tag `@pure_webdriver` in a local Firefox in the "test" environment. Please note that you can tag both features or single scenarios!

`ENVIRONMENT=DEV GRID=LOCAL BROWSER=CHROME mvn clean test -Dcucumber.options="--tags @pure_webdriver"`

Will run the same test in the local Dev environment, using an already running local Selenium Grid and Chrome browser.

`mvn clean install -Dcucumber.options="'src/test/resources/com/jbaxenom/laget/Direct webdriver in cucumber example.feature:7'"`

Will run only the scenario on line 7 of the feature "Direct webdriver in cucumber example", which corresponds to the first scenario, in your local Firefox and pointing to the "test" environment.

If you want to know more about how to run maven you can check the [maven website](https://maven.apache.org/run-maven/index.html). Options for the cucumber command line can be found here or by running 

`mvn clean install -Dcucumber.options="--help"`.

## Running Tests in your IDE
Most of the more common IDE's have a cucumber plugin that can be use to run tests in the same way you run normal JUnit tests. IntelliJ for instance allows running tests by:

+ Right-clicking on a feature file and clicking `Run 'Feature: <feature name>'`
+ Opening a feature file, right-clicking on a `Feature` tag and clicking `Run 'Feature: <feature name>'`
+ Opening a feature file, right-clicking on a `Scenario` tag and clicking `Run 'Scenario: <scenario name>'`
+ Right-clicking on the `RunCucumberTest.java` file in `test/java/com.jbaxenom.laget` and clicking `Run RunCucumberTest`
+ Right-clicking on the project root and selecting `Run` -> `All Features in: LAGET`