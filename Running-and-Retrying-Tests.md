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

## Automatic Retries after Test Failures

Retrying tests is a known best practice to:

1. Increase stability and reliability of tests running in unreliable test environments,
2. Identify *flaky tests* (tests that fail apparently randomly) for further investigation and fixing.

It is important to understand that using test retrying techniques should never be considered a 
normal approach to testing, not only because it is slower, but most importantly because not 
investigating the reason for tests to be flaky can potentially hide actual bugs in the system.

### Supported Retry Types

This library provides 3 different approaches for automated retries:

* **Retry all failing tests**: Retry any failing TestNG test marked with TestNG's `@Test` annotation. 
* **Retry specific failing tests**: Retry specific failing TestNG tests, annotated with the `@Retry` 
                                    annotation.

#### Retrying All Failing Tests 

By using the `TestAnnotationTransformer` listener, every test method or class using TestNG's default
`@Test` annotation will be automatically retried on failure a defined set of times. 

To define maximum number of runs use the `maxRunCount` parameter in the `environment.properties` file.

For example, a value of `3` will set maximum number of runs to 3 (1 original run and 2 retries).

#### Retrying Specific Failing Tests

By using the `RetryAnnotationTransformer` listener, you can specify the test methods or classes that 
will retry on error by simply adding a `@Retry` annotation either at method or class level.

To define the total amount of times that the test should run you can use the `count` parameter inside
the annotation (ex: `@Retry(count = 5)`)


### Adding TestNG listeners

To use either of the TestNG retry mechanisms, you just need to add 
the desired listener to your TestNNG run. There are several ways to do it, as explained in the 
[TestNG's documentation](http://testng.org/doc/documentation-main.html#testng-listeners). 

In order to enable it in your IntelliJ runs we recommend to add the listener as a command line 
argument. The way to do it is to edit the TestNG executor that runs the test. You can define the 
executors in the upper right selector in IntelliJ UI, where the name of the last test run appears: 
just click in the small arrow in the right, choose "Edit Configurations" and, under "JDK Settings", 
add the following in "Test runner params":

    -listener com.akamai.testing.testng.listeners.TestAnnotationTransformer.class

or
    
    -listener com.akamai.testing.testng.listeners.RetryAnnotationTransformer.class

Now every time you run a test from IntelliJ it should retry as you defined.
