Test Automation framework 

I have built a scalable and maintainable test automation framework using Serenity BDD with JUnit, without Cucumber. The framework is designed using industry best practices like the Page Object Model (POM) combined with Page Factory and the Singleton design pattern. It is integrated with Gradle for build and dependency management, and Jenkins for continuous integration.

The primary goal of this framework is to ensure modularity, reusability, and easy maintainability. It supports cross-browser execution, generates detailed Serenity HTML reports, and separates test logic from UI interactions to make the codebase clean and organized.



2. Framework Architecture
🧩 Design Patterns & Structure
Page Object Model (POM): Each web page is represented by a Java class to separate test logic from UI structure.

Page Factory: Used to initialize web elements using @FindBy, making element handling more efficient.

Singleton Pattern: Ensures a single WebDriver instance is shared across the test session.



3. Folder Structure

src-main-java -dev usage ( we can keep it in jar files )

src/
├── main/java/utilities/      → Utility classes (WebDriverManager, config readers)
├── test/java/pages/          → Page classes (with PageFactory annotations)
├── test/java/steps/          → Step libraries for Serenity BDD
├── test/java/tests/          → JUnit test cases
├── test/java/runners/        → Serenity test runner classes

resources/
└── serenity.conf             → Configuration file for Serenity

build.gradle                  → Gradle build script



4. Technology Stack

Layer	               Tool/Technology
Test Framework	Serenity BDD + JUnit
Browser Control	Selenium WebDriver
Build Tool	        Gradle
Reporting	        Serenity Reports (HTML)
CI/CD	                Jenkins
Design Pattern	POM + PageFactory + Singleton

5. Browser Handling

Browsers (Chrome, Firefox, etc.) are handled using a WebDriverManager Singleton class.

This ensures consistent and efficient browser sessions.

Browsers can be chosen dynamically through configuration.

6. Build & Dependency Management (Gradle)

Used Gradle to manage dependencies and run test tasks.

Common commands:

gradle clean test aggregate → Runs tests and generates reports

gradle serenity:reports → Generates Serenity HTML reports

7. Continuous Integration with Jenkins

Jenkins job is configured to:

Pull code from Git

Execute tests via Gradle

Publish Serenity reports

Can be scheduled or triggered on code commits (webhook-based)

8. Serenity Reports
Serenity generates:

Step-by-step execution results

Embedded screenshots

Test summaries and duration

Reports are located at:
target/site/serenity/index.html

9. Benefits of This Framework
✅ Modular and scalable structure

✅ Clean separation of concerns (test logic, page logic, config)

✅ Easy maintenance and extensibility

✅ Detailed and professional reports

✅ CI-ready and headless-browser-compatible



"In my test automation framework, I’ve organized the folder structure to separate different responsibilities clearly. Here's a breakdown of each key folder and its purpose:"


1. src/test/java/pages
"This folder contains all the Page Object classes, where each class represents a specific web page. I use Page Factory with @FindBy to locate elements. This helps in maintaining a clean separation between UI locators and test logic."

2. src/test/java/steps
"This folder contains Step Definition classes for Serenity. These classes define reusable actions or business flows like 'login', 'search', etc., which are called from the test classes. It improves code reuse and readability."

3. src/test/java/tests
"This is where all the JUnit test classes are located. Each test method here calls methods from the step classes to perform and verify actions."

4. src/test/java/runners
"Runner classes go here. Each runner is annotated with @RunWith(SerenityRunner.class) and points to specific test classes or packages. These are used to trigger test execution."

5. src/main/java/utilities
"This folder holds utility/helper classes like WebDriverManager (Singleton), config file readers, wait utilities, and browser setup. These are shared across the framework."

6. src/test/resources/serenity.conf
"This is the Serenity configuration file. It contains settings like base URL, report paths, driver info, and environment properties used at runtime."

7. build.gradle
"This is the Gradle build file. It manages project dependencies, test tasks, and Serenity plugin configurations. It’s used to compile and execute tests via Gradle commands."




test data csv 
custom exception folder 

