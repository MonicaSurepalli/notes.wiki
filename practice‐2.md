# Use Java Stream API
a. Write a new class called "Student" with name, age and grade as fields.
b. Initialise below 5 students, keep those students in a List
c. Create a new list where only the students having Grade > 7.0 are there and print the student details

   Name: John,  Age: 18, Grade: 7.5
   Name: Steve, Age: 19, Grade: 6.5
   Name: Brian, Age: 19, Grade: 8.5
   Name: Brian, Age: 17, Grade: 7.5
   Name: Steve, Age: 18, Grade: 7.5
============================================

Keep the below person details in a Java Map (Person Name as key, Age as value) and then calculate the average age of the persons

Amit	24
Sumit	16
Ram	  18
     
     
Write a method which will locate and return a WebElement ("td" with product code) based on the product name supplied as an argument
e.g., If user supplies "Google Pixel 4" to the method, it will return the WebElement for <td>PROD_002</td>

<table id="productsTable">
    <tbody>
        <tr>
            <td>PROD_001</td>
            <td>Apple MacBook Pro</td>
            <td>$2399</td>
        </tr>
        <tr>
            <td>PROD_002</td>
            <td>Google Pixel 4</td>
            <td>$499</td>
        </tr>
        .......
        ........
    </tbody>
</table>

xpath ="*//td[text,'Google pixel 4']/preceding-sibling::td"
  
  public WebElement getProductName(String productName){

  WebElement element= findbyElement(By.xpath("*//td[text,'Google pixel 4']/preceding-sibling::td");
                                    String actualresult= assertThat(productName,element);
                                    
                                    
Write code snippet to wait max 30 sec for the div with id=newDiv to be clickable
..............
.............
    <div>Welcome to EPAM</div>
    <span>
	   <div id="newDiv"></div>
    </span>
</span> 
                                    public void getidName(){
   WebElement element= findElement(By.xpath("*//*[@id='newDiv']"));
  
  WebdriverWait wait = new WebdriverWait(driver,30);
  wait.until(ExpectedConditions(elementToBeClickable(element)).clickable;
  
}

Create a new Maven project, add RestAssured and TestNG dependencies to the project
Write a test class with one test method for below scenario:

Scenario:
Create a new user submitting a POST request to below endpoint
Base URI: https://reqres.in/
Path: api/users
Payload:
{
    "name": "morpheus",
    "job": "leader"
}

Response Validation:
- Validate response contains the fields from request payload ("name" & "job")
- Validate resonse has additional field "id"

Points to consider:
- Use POJO class to handle payload and response object
- Use RequestSpecification and ResponseSpecification
- Structure your tests properly (e.g., @BeforeTest, @Test++, @AfterTest)
                                    


                                
                                    
}






