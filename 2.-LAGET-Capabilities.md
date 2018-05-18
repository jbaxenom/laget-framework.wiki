LAGET was designed to provide tools to test: 
+ Websites in both desktop and mobile browsers,
+ Native and Hybrid mobile apps, and
+ RESTful webservices

And as most frameworks, it aims to make your testing work a lot easier by giving you a head start in many areas we testers always have to cover:

+ It supports **parameterized test runs** through both a configuration file (environment.properties) and/or using environmental variables, which allow for easy integration with CI tools.
+ It supports both **local and remote test runs** via Selenium Grid. When creating GUI tests the framework will automatically generate the right instance of WebDriver/AppiumDriver depending on the parameters set for the test run.
+ As an extension to the previous point, LAGET has out-of-the-box **integration with SauceLabs**, including sending the proper test name and its result. You just need to specify your username and key in the configuration file. 
+ It **supports Chrome, Firefox, IE, Safari and PhantomJS** desktop browsers and provides standard configuration for both **iOS and Android apps** with Appium. It also includes parameters to setup the browser servers (whose last versions are included in the repository)
+ It understands the concept of **"test environments"**: by setting the different environment's URLs in the environment.properties file, LAGET will automatically point to the ones corresponding to the ENVIRONMENT parameter. This means you can run your tests in different environments just by changing one parameter/environmental variable. 
+ It implements the most common **Page Object helpers** for both WebDriver and Appium, which can be used via extending the Abstract pages provided
+ It provides an out-of-the-box solution to **run cucumber-jvm parallel tests** and aggregate the reports into one nice-looking HTML
+ It provides **test data tools** in the form of entities, actors and actions that can process and parse **JSON data** and **SQL queries**
+ It **will (hopefully soon) integrate with JIRA and Zephyr plugin for JIRA** so that your test runs can be fully managed directly from these famous project and test management tools. 