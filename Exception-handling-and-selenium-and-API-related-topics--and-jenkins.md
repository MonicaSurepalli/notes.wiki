What Is a Flaky Test?

A test that gives inconsistent results (passes sometimes, fails sometimes) even though:

Application code hasn’t changed

Test script hasn’t changed

Top Causes of Flaky Tests (Real Selenium Examples)
1. Element Not Found / Element Not Interactable

Reason:

Page loads slowly

Element appears late

DOM changes dynamically

👉 Example error:
ElementClickInterceptedException
StaleElementReferenceException
NoSuchElementException

Timing Issues (Sync Problems)

Using Thread.sleep() instead of proper waits

AJAX loads

Animations, loaders

3. Wrong Locator

Dynamic IDs

Changing attributes

Unstable XPaths like //*[@id='12345']

4. Page Refresh / DOM Reload

Table reloads

SPA (React / Angular) updates nodes

Causing stale elements


5. Test Dependency

One test depends on another test’s data → inconsistent.

6. Environment Slowness

Slow network

Slow servers

CI/CD execution delay

7. Parallel Execution Issues

Same data used by parallel tests

Race conditions

Shared resources

⭐ Best & Easiest Solutions for Flaky Tests
✅ 1. Use Explicit Waits Instead of Thread.sleep()
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
wait.until(ExpectedConditions.visibilityOf(element));


Why?

Smart waiting

Waits only until element is ready

Reduces sync issues


✅ 2. Use Stable Locators

❌ Avoid:

//*[@id='login123']


✔ Use meaningful locators:

//button[text()='Login']
//input[@name='username']

✅ 3. Handle StaleElementReferenceException

When DOM reloads → element becomes stale.

✔ Solution:

public WebElement retryElement(By locator) {
    for (int i = 0; i < 3; i++) {
        try {
            return driver.findElement(locator);
        } catch (StaleElementReferenceException e) {
            try { Thread.sleep(500); } catch (Exception ex) {}
        }
    }
    throw new RuntimeException("Element still stale");
}

✅ 4. Use Fluent Wait

Handles unpredictable delays.

Wait<WebDriver> wait = new FluentWait<>(driver)
        .withTimeout(Duration.ofSeconds(20))
        .pollingEvery(Duration.ofSeconds(2))
        .ignoring(NoSuchElementException.class);

✅ 5. Avoid Hard-Coded Test Data

Instead of:

Assert.assertEquals(totalCases, "50000000");


Use dynamic verifications or API validation.

✅ 6. Make Tests Independent

No test should depend on another

Use fresh data

Clean up after test

✅ 7. Add Retry Logic (TestNG RetryAnalyzer)

Retries test only when it fails, avoids CI flaky behavior.

public class RetryAnalyzer implements IRetryAnalyzer {
    private int retryCount = 0;
    public boolean retry(ITestResult result) {
        if (retryCount < 2) {
            retryCount++;
            return true;
        }
        return false;
    }
}

❤️ Easiest Explanation for Interview (Use This Verbally)
What is a flaky test?

A flaky test is a test that passes sometimes and fails sometimes without any code changes.

Why does it happen?

Mostly because of synchronization issues, slow loading elements, dynamic web pages, unstable locators, or parallel execution problems.

How do you fix it?

Use explicit waits, stable locators, retry logic, avoid hard-coded sleeps, add synchronization, and make tests independent.

💡 If You Want, I Can Also Provide:

✔ A full TestNG project handling flaky tests
✔ A retry logic framework
✔ A PageObject example of stable table handling
✔ How to fix flaky tests in Cypress / Playwright


-------------------------------------------------------------------------------

Singleton WebDriver works ONLY for single-thread execution.
When you switch to parallel execution, Singleton becomes your enemy because it shares one single WebDriver instance across multiple threads → causing:

Session clashes

“element belongs to a different session” errors

Tests overwriting each other's data

Massive flaky failures

So let's fix it properly.

❌ Why Singleton Fails in Parallel Execution

Your current Singleton looks like:

public class Driver {
    private static WebDriver driver;

    public static WebDriver getDriver() {
        if (driver == null) {
            driver = new ChromeDriver();
        }
        return driver;
    }
}

🔥 When executing in parallel:

Thread-1 gets driver

Thread-2 gets THE SAME driver

Tests run on the SAME browser session
➡️ Parallel execution becomes impossible

✅ SOLUTION: Use ThreadLocal Singleton

This is the correct pattern for Selenium parallel execution.

⭐ ThreadLocal = separate WebDriver per thread

But still behaves like Singleton inside each thread.

✅ Correct Parallel-Safe Singleton Driver
public class DriverManager {

    private DriverManager() {}

    private static ThreadLocal<WebDriver> driver = new ThreadLocal<>();

    public static WebDriver getDriver() {
        if (driver.get() == null) {
            driver.set(new ChromeDriver());
        }
        return driver.get();
    }

    public static void quitDriver() {
        if (driver.get() != null) {
            driver.get().quit();
            driver.remove();
        }
    }
}

✔ Every Thread gets its own isolated WebDriver
✔ No conflict between tests
✔ Fully works with TestNG parallel execution
🔥 How to Enable Parallel Execution in TestNG

Add this to testng.xml:

<suite name="Parallel Tests" parallel="tests" thread-count="3">
    <test name="Test1">
        <classes>
            <class name="tests.MyTest"/>
        </classes>
    </test>
</suite>


Or per class:

<suite name="Parallel Tests" parallel="classes" thread-count="3">
Simple POM Test Using ThreadLocal Driver
BaseTest:
public class BaseTest {

    @BeforeMethod
    public void setup() {
        DriverManager.getDriver().get("https://google.com");
    }

    @AfterMethod
    public void tearDown() {
        DriverManager.quitDriver();
    }
}

Test Class:
public class DemoTest extends BaseTest {

    @Test
    public void test1() {
        System.out.println(DriverManager.getDriver());
    }

    @Test
    public void test2() {
        System.out.println(DriverManager.getDriver());
    }
}

Output:

You will see DIFFERENT driver instances:

ChromeDriver: 1234123
ChromeDriver: 9921484


➡️ Parallel-safe ✔
➡️ No shared driver ✔
➡️ No flaky failures ✔

⭐ When Interviewer Asks:
❓“You are using Singleton pattern, how will you run tests in parallel?”
✔ Give this answer:

Singleton stores a single WebDriver instance which cannot be shared safely across threads.
For parallel execution, we replace the traditional Singleton with a ThreadLocal-based Singleton, where each thread gets its own WebDriver instance while still following a Singleton-like pattern inside the thread.
ThreadLocal ensures thread safety and enables true parallel execution without session conflicts.

This answer is PERFECT for interviews.

<html>
<body>
<!--StartFragment--><h1 data-start="210" data-end="247">HTTP Methods (with clear meaning)</h1>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Method | Meaning | Example
-- | -- | --
GET | Retrieve data | GET /users/1
POST | Create new resource | POST /users
PUT | Update entire resource | PUT /users/1
PATCH | Update partially | PATCH /users/1
DELETE | Delete resource | DELETE /users/1
HEAD | Same as GET but no body | Used for checking resource existence
OPTIONS | Get allowed methods | CORS preflight
TRACE | Debug request path | Rarely used
CONNECT | Create tunnel (HTTPS)
==========================================================================

Jenkins 

Interview Answer: “How do you use Jenkins Pipeline in your framework?”
✅ **1. I have a fully automated CI/CD pipeline for my Selenium automation framework in Jenkins.

I follow a pipeline-as-code approach using a Jenkinsfile.**

⭐ 2. How My Jenkins Pipeline Works (High-Level Explanation)

“Whenever a new commit is pushed to GitHub/GitLab, Jenkins automatically triggers a pipeline.
The pipeline pulls the latest automation code, installs dependencies, executes TestNG tests in parallel, collects reports (Allure/Extent), and publishes them on the Jenkins dashboard.”

This shows CI/CD understanding.

⭐ 3. Jenkins Pipeline Stages I Use
✔ Stage 1: Checkout Code

I use the checkout scm command to pull the latest code from Git.

✔ Stage 2: Install Dependencies

For Maven project:

mvn clean install -DskipTests


This installs libraries listed in pom.xml.

✔ Stage 3: Execute Tests

I run my TestNG suite XML through Maven.

mvn test -DsuiteXmlFile=testng.xml


This triggers:

Browser setup (ThreadLocal driver)

Parallel test execution

Page Object Model

Data providers

Retry mechanism
✔ Stage 4: Generate & Publish Reports

I generate:

Allure Report, or

Extent Report

Then publish using Jenkins plugins.

✔ Stage 5: Email/Slack Notifications (Optional)

On test failures, Jenkins notifies via email or Slack.

⭐ 4. My Jenkinsfile (Explain it simply in interview)

You can say:

“I use a declarative Jenkins Pipeline defined in Jenkinsfile.”

Here is the sample:

pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean install -DskipTests'
            }
        }

        stage('Run Tests') {
            steps {
                sh 'mvn test -DsuiteXmlFile=testng.xml'
            }
        }

        stage('Generate Allure Report') {
            steps {
                sh 'mvn allure:report'
            }
        }

        stage('Publish Allure Report') {
            steps {
                allure includeProperties: false, jdk: '', results: [[path: 'allure-results']]
            }
        }
    }
}

⭐ 5. Parallel Execution (Strong point for interviews)

You can say:

“My framework supports parallel execution using ThreadLocal WebDriver, and Jenkins executes them on multiple nodes or multiple agents.”

Or even:

“I have a matrix pipeline for running tests on Chrome, Firefox, Edge in parallel.”

Example:

matrix {
    axes {
        axis {
            name 'BROWSER'
            values 'chrome', 'firefox', 'edge'
        }
    }
    stages {
        stage('Run Tests') {
            steps {
                sh "mvn test -Dbrowser=${BROWSER}"
            }
        }
    }
}

⭐ 6. Parameterized Jenkins Job (Interview Bonus Point)

You can say:

“Our Jenkins job is parameterized so we can select environment (QA/UAT/PROD) and browser before running the test.”

parameters {
    choice(name: 'ENV', choices: ['QA', 'UAT', 'PROD'], description: 'Select environment')
    choice(name: 'BROWSER', choices: ['chrome', 'firefox'], description: 'Select browser')
}

⭐ 7. Error Handling in Pipeline

I also use:

post {
    always {
        archiveArtifacts 'target/screenshots/**/*'
    }
    failure {
        mail to: 'team@company.com', subject: 'Build Failed', body: 'Build logs attached'
    }
}

⭐ 8. Final One-Liner Summary for Interview

“In short, my Jenkins pipeline automatically takes code from Git, builds the project, runs TestNG Selenium tests in parallel, generates Allure/Extent reports, publishes the results, and sends notifications. Everything is handled through a Jenkinsfile using a pipeline-as-code model.”

⭐ Want me to build your Jenkinsfile based on your exact framework?

Just say Yes and share:

Your build tool (Maven/Gradle)

Your test command

Your report type (Allure/Extent)

Whether you want parallel execution or browser selection









