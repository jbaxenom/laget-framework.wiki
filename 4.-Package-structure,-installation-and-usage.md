## Package Structure
The structure of the framework is the following:

     e2e_test
        |_src
        |   |_main
        |   |   |_java
        |   |       |_com.jbaxenom.laget
        |   |           |
        |   |           |_aao                               # AAO Layer
        |   |           |   |_actions                       # Example actions
        |   |           |   |_actors                        # Example actors
        |   |           |   |_core                          # LAGET core actions and actors 
        |   |           |       |_actions
        |   |           |       |_actors                               
        |   |           |
        |   |           |_api                               # API Layer
        |   |           |   |_entities                  
        |   |           |   |_json_serializers
        |   |           |   |_message_calls                 # REST messages classes
        |   |           |   |_payloads                      # JSON Payload class
        |   |           |   |_test_data                     # Tools for managing test data in JSON format
        |   |           |       |_string_handling       
        |   |           |                                  
        |   |           |_configuration                     # Core framework static classes for interpreting the
        |   |           |                                   #   environment.properties configuration file
        |   |           |_cucumber                          # Cucumber extensions for better AAO integration and 
        |   |           |                                   #   reporting
        |   |           |_webdriver                         # WebDriver Layer
        |   |               |_pages                         # Page Objects (representation of the GUI interfaces)
        |   |               |   |_AbstractMobilePage.java   # Tools common to all mobile pages
        |   |               |   |_AbstractWebPage.java      # Tools common to all web pages
        |   |               |_WebDriverBuilder.java         # WebDriver initialization based on test run setup     
        |   |_test
        |       |_java
        |       |   |_com.jbaxenom.laget
        |       |       |_PureWebDriverSteps.java           # Cucumber step files for abstracting WebDriver layer
        |       |       |_RunCucumberTest.java              # Cucumber test runner setup
        |       |_resources
        |           |_com.jbaxenom.laget                    # Cucumber features for the different apps
        |           |_environment.properties                # Configuration file for setting the test run properties
        |
        |_build.xml                                         # Ant build to launch concurrent test runs with Selenium Grid 
        |_pom.xml                                           # Maven project setup
        |_README.md                                         # This file
        

## Installation

+ The project requires `maven` and/or `ant` to run, depending if you want to run parallel tests using 
Selenium Grid or not.
+ If you want to run your tests locally using a specific web browser, you need to have it installed 
before (hehe)
+ Since Selenium 3.X, all browsers require to use their specific webdriver servers. If you use 
  Windows or Mac, the latest versions of these servers are already included in their respective `lib` 
  folder. You will need to set the path to the servers/binaries in the respective parameter of the 
  `environment.properties` file. You can get the latest binaries here:
  + [Chromedriver](https://sites.google.com/a/chromium.org/chromedriver/downloads)
  + [Geckodriver]() (Firefox)
  + [PhantomJS](http://phantomjs.org/download.html)
  + [IEDriverServer](http://www.seleniumhq.org/download/) (Selenium's official website)
+ The default values of `environment.properties` will run the tests sequentially and individually 
  in your local Firefox browser, in the "test" environment for the respective application.
  

## Usage

The `environment.properties` file in the `test/resources` package is used to set up the test run. 
The file explains the different options available for the different parameters. Additionally you can 
use environmental variables to set the most important attributes: `ENVIRONMENT`, `GRID`, `BROWSER`, 
`BROWSER_VERSION` (only if `GRID=SAUCE`) and `OS` (also only if `GRID=SAUCE`).

Here's a short explanation of what these variables do:

### ENVIRONMENT

Sets the test environment where the tests will run. The endpoints need to be set in 
`environment.properties`. Options:

    DEV             # Local dev environment
    INTEGRATION     # Environment used for verifying the integration of different components of the 
                      system
    STAGING         # The Staging environment, normally used for regression tests
    TESTDRIVE       # Testdrives are usually production test environments
    PRODUCTION      # The live environment

### GRID

Selenium GRID allows concurrent, cross-browser testing by creating a farm of cloud clients where to 
run tests. Options supported:

    NO_GRID (or empty) # Runs the test in your local WebDriver browser instead of Selenium Grid 
                         (default value)
    LOCAL_GRID         # Use the default "http://localhost:4444/wd/hub" local Grid (which needs to 
                         be previously 
                       # started in your local machine)
    LOCAL_APPIUM       # Uses the default Appium local server at "http://localhost:4273/wd/hub"
    SAUCE              # Use the SAUCE LABS cloud (with the settings in `environment.properties`)
    <URL>              # Point to a remote Selenium Grid HUB hosted in that URL

Example:

    GRID=NO_GRID mvn clean test
    GRID=http://www.mycloudgrid.com:4444/wd/hub mvn clean test
    
### BROWSER

The browser where the test will be run. List of browsers supported:

    FIREFOX     # Mozilla's baby (default value)
    CHROME      # Google's RAM-eating monster that works too well
    SAFARI      # Apple's option for your hipster browsing needs
    IE          # Microsoft's browser allegedly only used in China
    PHANTOMJS   # Headless browser that runs pure HTML/JS without rendering in a GUI. Usually much 
                  faster but less compatible with your super cool JS scripts so use with care
