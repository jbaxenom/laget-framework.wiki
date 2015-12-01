## Behavior Layer (Cucumber)

Behavior-Driven Development aims to provide a common language to represent business features through different scenarios that contain several steps. Scenarios implement user stories from their own perspective, which is at the same time the functional acceptance criteria for that application. Cucumber is an implementation of BDD that uses gherkin notation (Given, When, Then, And) as the common language framework.

In cucumber, statements implement parameter mapping, for instance:

    “^(.*) sends the \"(.*)\" REST call to (.*)$”
becomes

    public void sendRESTCall(String sender, String call, String receiver) { }

Which provides a simple way to script the tests to make them more dynamic, as steps are reusable between different scenarios and even feature files.

## Domain Layer (AAO)

Tests ALWAYS follow the same pattern. If you think about it, we always do the same:

    1. We have a System Under Test in a particular state
    2. Someone does something on that SUT
    3. We compare the result with the expectation

LAGET implements this idea by adapting Meza's brilliant AAO library to encapsulate REST calls, web page and mobile interactions into action objects which are executed by actor objects that pre-define whatever data the user would need to interact with the app(s). This allows for Framework users with little technical experience to create tests easily, as they can just use whatever actions are available for the actors that are implemented.

### AAO + Cucumber

AAO combines perfectly with Cucumber to provide a systematic, trivial approach to implement test steps:
    1. In the Given steps we use test data to define the Actor
    2. During the When steps, the Actor performs a set of Actions
    3. Finally in the Then steps we assert the Outcomes of these actions against their expected behaviour

## Interactions Layer

None of the above would be useful if we could not interact with our SUTs (System Under Test), and this framework provides tons of tester candy in this area! LAGET was designed to test websites in both desktop and mobile devices, mobile apps and REST-full webservices, and it makes your work a lot easier by:

+ Supporting parametrized test runs through configuration file (environment.properties) and/or environmental variables (for easy integration with CI tools)
+ Supporting both local test runs (browser or grid in both desktop and mobile) and remote test runs, including out-of-the-box integration with SauceLabs
+ Supporting Chrome, Firefox, IE, Safari and PhantomJS browsers and providing standard configuration for both iOS and Android apps. It also includes parameters to setup the browser servers, which are also included in the repository
+ Implementing seamless setup of different test environments for both web and integration tests. The framework will point to the right environment URL's just by setting them in the environment.properties file
+ Providing the most common Page Object helpers for both WebDriver and Appium (through Abstract pages)
+ Providing out-of-the-box solution to run parallel tests and aggregate the reports into one nice-looking HTML
+ Providing some nice test data tools, specially for writing and reading REST payloads

### Selenium WebDriver

Selenium WebDriver is an Open Source API that communicates directly with browsers through drivers. IT uses OO notation to define typical elements and interactions in any website: WebElement, Wait, FirefoxDriver (ChromeDriver, etc.). Selenium can run concurrently and remote through Selenium Grid, it is constantly improved and has a very active community.

LAGET provides abstract structures that contain the most common helpers you always have to implement from scratch when using Selenium. It also provides examples in how to apply best practices.

### Appium

Appium makes interactions with Android and IOS native, hybrid or web apps completely transparent by using their own AndroidDriver and IOSDriver implementations. As it is based in WebDriver it can be seamlessly integrated in web GUI frameworks.

LAGET provides dedicated Actors and Actions ready to interact with mobile devices, which adds a further abstraction level to make it even easier.

### Page Objects

Page Objects are a OO representation of a web page that uses the WebDriver API to abstract the structure of the website from the user interactions. The attributes of these classes are WebDriver’s WebElement objects, which require a unique web element locator and provide all the possible interactions with the element. The methods are interactions, presence verifications and actions.

Some other good properties of Page Object pattern are:

+ Method chaining allows to implement actions or flows in a more readable way
+ Interactions and actions always return another page object.
+ Lazy Initialization: web elements are not looked up until they are used in the test!

### API Layer (REST tools)

Explanation coming soon!