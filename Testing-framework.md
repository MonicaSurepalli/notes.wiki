JUnit: The Foundation of Java Unit Testing

What it is: JUnit is a widely used open-source testing framework for Java. It's designed primarily for writing and running unit tests. Unit tests focus on verifying the functionality of individual units of code (like methods or classes).   

Simple Example:

Java

import org.junit.Test;
import static org.junit.Assert.*;

public class CalculatorTest {

    @Test
    public void testAddition() {
        Calculator calculator = new Calculator();
        int result = calculator.add(2, 3);
        assertEquals(5, result);
    }
}

class Calculator{
    public int add(int a, int b){
        return a+b;
    }
}
@Test: An annotation that marks a method as a test case.
assertEquals(): An assertion method that checks if two values are equal. If they're not, the test fails.
TestNG: JUnit's More Feature-Rich Cousin

What it is: TestNG (Testing Next Generation) is a testing framework inspired by JUnit, but it offers more advanced features and flexibility. It's suitable for various testing types, including unit, integration, and end-to-end testing.   

Key Advantages Over JUnit:

Annotations: TestNG provides a richer set of annotations for controlling test execution flow (e.g., @BeforeSuite, @AfterClass, @DataProvider).
Test Groups: TestNG allows you to group tests together, making it easier to run specific sets of tests.   
Parameterized Testing: TestNG's @DataProvider makes it easier to run the same test with different input values.
Dependency Testing: You can define dependencies between tests, so one test won't run unless another succeeds.   
Parallel Execution: TestNG supports running tests in parallel, speeding up test execution.   
Reporting: TestNG generates detailed HTML reports.   
Simple TestNG Example:

Java

import org.testng.annotations.Test;
import static org.testng.Assert.assertEquals;

public class CalculatorTestNG {

    @Test
    public void testAddition() {
        Calculator calculator = new Calculator();
        int result = calculator.add(2, 3);
        assertEquals(5, result);
    }
}
class Calculator{
    public int add(int a, int b){
        return a+b;
    }
}
Notice the import of org.testng.annotations.Test and org.testng.Assert.assertEquals
Key Differences Between JUnit and TestNG

Here's a table summarizing the main differences:

Feature	JUnit	TestNG
Annotations	@Test, @Before, @After, @BeforeClass, @AfterClass	More extensive: @Test, @BeforeSuite, @AfterSuite, @BeforeTest, @AfterTest, @DataProvider, @Parameters, etc.
Test Groups	Not natively supported	Built-in support for grouping tests
Parameterized Tests	Requires external libraries or workarounds	Built-in support with @DataProvider
Dependency Testing	Not natively supported	Built-in support for test dependencies
Parallel Execution	Limited support, requires external plugins.	Excellent built-in support
Reporting	Basic text-based reports	Detailed HTML reports
Execution Order	Alphabetical execution of test methods	Configurable execution order
Suitability	Primarily for unit testing	Suitable for unit, integration, and end-to-end testing

Export to Sheets
In Simple Terms:

JUnit is like a basic toolset for building a shed.
TestNG is like a more advanced toolset with specialized tools and features, allowing you to build more complex structures.
When to Use Which:

JUnit: If you need a simple, straightforward unit testing framework, and you don't need advanced features like test groups or dependency testing, JUnit is a great choice.
TestNG: If you need more advanced testing capabilities, such as parameterized tests, test groups, dependency testing, or parallel execution, TestNG is the better option. It's also well-suited for larger, more complex projects.   

Sources and related content
