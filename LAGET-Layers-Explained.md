## Behavior Layer (Cucumber)

Behavior-Driven Development aims to provide a common language to represent business features through different scenarios (or examples) that contain several steps to define the functionality of the application. Scenarios implement user stories from their own perspective, which is at the same time the functional acceptance criteria for that application. Cucumber (in our case [cucumber-jvm](https://github.com/cucumber/cucumber-jvm)) is an implementation of BDD that uses [Gherkin notation](https://github.com/cucumber/cucumber/wiki/Gherkin) (Given, When, Then, And) as the common language framework.

In cucumber, statements implement parameter mapping, for instance:

    “^(.*) sends the \"(.*)\" REST call to (.*)$”

becomes:

    public void sendRESTCall(String sender, String call, String receiver) { }

Which provides a simple way to script the tests to make them more dynamic, as steps are reusable between different scenarios and even feature files.

For more information about how cucumber-jvm works I suggest to use the link above or go to the [Cucumber website](https://cucumber.io/).

## Domain Layer (AAO)

Tests ALWAYS follow the same pattern. Might seem crazy, but if you think about it we always do the same:

    1. We put a System Under Test in a particular state
    2. We do something with that S.U.T. in the same way an actual User would
    3. We compare the result of that action with what we expect

LAGET implements this idea by adapting [Meza's brilliant AAO framework](https://github.com/meza/AAO) to encapsulate REST calls, web and mobile interactions into Action objects which are executed by Actor objects that pre-define whatever data the user would need to interact with the app(s). This allows for framework users with little technical experience to create tests easily, as they can just use whatever actions are available for the actors that are implemented.

### AAO + Cucumber

AAO combines perfectly with Cucumber to provide a systematic and simple approach to implement test steps:

    1. In the "Given" steps we use test data to define the Actor(s) that will interact with the S.U.T.
    2. During the "When" steps, the Actor(s) performs a set of Actions
    3. In the "Then" steps we assert the Outcomes of these actions against their expected behaviour

To put all this together, AAO defines the *Context* of a test as a global object that contains:

+ The Environment where the test is running, 
+ The last Actor used
+ The last Action performed, and 
+ The "Subject" of the current step in the test (which can be anything: a text, a page... Whatever we need to save for other steps)

This is represented as an EnvironmentAwareContext object created as an attribute of the cucumber's Step file class, allowing for global access to any step defined in that class. 

## Interactions Layer

None of the above would be useful if we could not interact with our SUTs (System Under Test), and this framework provides tons of tester candy in this area! LAGET was designed to test websites in both desktop and mobile devices, mobile apps and REST-full webservices, and for that it integrates its behaviour and domain layers with the our big favorites Selenium WebDriver, Selenium Grid and Appium, as well as providing a custom solution for Integration tests. 

### Selenium WebDriver

Selenium WebDriver is an Open Source API that communicates directly with browsers through "drivers". It provides an very simple API to define typical elements and interactions in any website: WebElement, Wait, FirefoxDriver (ChromeDriver, etc.). Selenium can run concurrently and remote through Selenium Grid, it is constantly improved and has a very active community, not to say it's a W3C standard for web testing!

LAGET provides abstract structures that contain the most common helpers you always have to implement from scratch when using Selenium. It also provides examples in how to apply best practices (yes, including Page Factories!).

### Appium

The guys at SauceLabs wanted to make Mobile testing easier, and they thought "why making something from scratch if what we have is already well known and loved?". So they took the Selenium concept and created Appium, which makes interactions with Android and IOS native, hybrid or web apps completely transparent by using their own AndroidDriver and IOSDriver implementations. As it is based in WebDriver it can be seamlessly integrated in web GUI frameworks, which is exactly what LAGET does :)

LAGET provides dedicated Actors and Actions ready to interact with mobile devices in its domain layer, which makes creating tests for them even easier.

### Page Objects

Page Objects are a class representation of a web page that uses the WebDriver API to separate the structure of the website and how users can interact with it from the actual tests. The attributes of these classes are WebDriver’s WebElement objects, which require a unique web element locator and provide all the possible interactions with the element, whilst the methods are typically "interactions", "presence verifications" and "actions/flows".

In addition, by using the Page Object pattern you can:

+ Chain methods so to implement actions or flows in a more readable way. To do so, interactions and actions should always return another page object (which could be itself);
+ Use the advantages of "Lazy Initialization": web elements are not looked up until they are used in the test!

### Integration Testing (REST and SQL tools)

Explanation coming soon!