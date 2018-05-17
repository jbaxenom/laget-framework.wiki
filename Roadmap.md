## LAGET Roadmap

This is a list of new features and ideas I'll be working on to further improve the LAGET framework:
**1. Refactor using better libraries**
+ Since the creation of this project several new test libraries have been released and others that were good have been greatly improved. For example, I believe LAGET can be made more robust and easier to use by:
++ Using the [Selenide](http://selenide.org/) library instead of pure webdriver: Selenide offers an outstanding out-of-the-box robustness to UI tests, taking care of most of the problems related to displaying dinamic content (which is now the most common)
++ Using [RestAssured](http://rest-assured.io/)or [Retrofit](http://square.github.io/retrofit/) for API actors and actions instead of pure httpclient. Either library offers better tools for API testing than the ones built here.
++ Using [Lombok](https://projectlombok.org/) to automatically enhance the dsl while cleaning up a lot of code

**2. Add SQL DB Query Handling/Testing**
+ [DB] Add a SQLActor and SQLActions to handle SQL DB queries to be used in Integration tests and/or to set Test Data for other tests

**3. Add Integration to JIRA**
+ [JIRA] Retrieve data from JIRA task to use it in the test
+ [JIRA] Parse cucumber scenarios defined in JIRA description field to json
+ [JIRA] Add capability to run a test from command line by passing a JIRA task ID
+ [JIRA] Send the test report for a particular test as JIRA comment for a given task

**4. Add Integration to Zephyr's JIRA plugin**
+ [Zephyr] Retrieve test data from Zephyr task in JIRA
+ [Zephyr] Parse cucumber scenarios described in Zephyr steps to json 
+ [Zephyr] Add capability to run a test from command line by passing a Zephyr task ID
+ [Zephyr] Add capability to run tests directly from the Zephyr task (Test WebService)