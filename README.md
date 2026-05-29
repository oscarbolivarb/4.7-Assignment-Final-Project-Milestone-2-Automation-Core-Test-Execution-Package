# 4.7-Assignment-Final-Project-Milestone-2-Automation-Core-Test-Execution-Package

In this assignment automated testing was performed using JUnit and Postman in order to validate different parts of the MedSched system. The main goal was to improve the software reliability by creating automated tests that can be reused during future development.

Since MedSched is a healthcare appointment scheduling system, testing becomes a very important aspect because the users could have problems scheduling their appointments or see incorrect data that could affect their appointments and create conflicts.   

The first part of the assignment focused on testing JUnit, which was used to test internal Java classes and methods inside the system. Also, automated unit tests were created for the ShoppingCart and the DiscountEngine class. These tests included positive cases, negative cases and exception handling tests.

For example, one positive test verified that the discount code SAVE10 worked correctly and it reduced the total for the amount. Another test verified that multiple items that were added to the shopping cart produced the correct subtotal value. 

There was also negative testing which included checking invalid conditions such as entering zero as a quantity and using an invalid discount code. Exception handling was tested in order to make sure that the program detected invalid input correctly and at the same time produced an error message when a user entered any type of information that was not allowed.

Here, the @BeforeEach method was also used to create a simple testing environment before every test. This helped to prevent one test from affecting another test which made the test results more reliable. The JUnit execution results showed that all tests passed successfully and that no major logic problem was found during the tests. 

The second part of the assignment focused on API testing using Postman. Postman was used to test the API requests and there were three tests completed successfully including a GET request, a 404 error request and a Post request with incomplete data. 

For example, the GET request returned a 200 OK status, showing that the request was successful and that the API responded correctly. The 404 request was used to see what would happen if an invalid endpoint was entered, here the correct error was returned showing that it handled the error correctly. The POST request sent an empty patientName field to test how the API would answer when incomplete information was submitted.

One difference between JUnit and Postman testing was that JUnit focused on the internal Java code and business logic. Postman focused on how the system responded to the APIs requests. These tests are important because they show how the system can work fine internally but it can still have problems when handling user requests.

Automated testing is also useful for regression testing because the tests can be repeated after future updates are made to the system. So instead of checking manually every feature after every change, the automated test helps confirm quickly that the existing functionality still works correctly.

Regardless of the tests made, there are still tests that need to be made in the future. For example, testing traffic for performance, security testing like authentication and permissions as well as appointment conflicts when multiple users try to schedule the same appointment at the same time. 

Overall, this assignment showed how automated testing can improve software reliability and help support long term assurance quality. JUnit helped test internal code of the program, while Postman helped test how the system communicated through the API. By using both of these tools, it reduced the risk of defects in future development stages.


References	
 
Hellmann, T. D., Sharma, A., Ferreira, J. & Maurer, F. (2012). Agile Testing: Past, Present, and Future -- Charting a Systematic Map of Testing in Agile Software Development. IEEE http://doi.org/10.1109/Agile.2012.8

Baresi, L. & Pezze, M. (2006). An Introduction to Software Testing. Science Direct. https://doi.org/10.1016/j.entcs.2005.12.014

Gurcan, F., Menekse Dalveren, G. G., Cagiltay, N. E., Roman, D. & Soylu, A. (2022). Evolution of Software Testing Strategies and Trends: Semantic Content Analysis of Software Research Corpus of the Last 40 Years. IEEE. http://doi.org/10.1109/ACCESS.2022.3211949

