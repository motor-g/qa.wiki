# QA assignment tasks

## Task 1
Create a set of test cases for each of these two example features.
Take into consideration that as a consumer website we track user interactions with our websites and that a large portion of the traffic comes from mobiles and tablets. 
Tests should include a priority.

### Example 1 - Reduced price data - Feature requirements:
Add reduced price data below the price field on a vehicle detail page.
![](https://github.com/motor-g/qa/blob/master/reduced.png)
Data should appear when the vehicle price of the vehicle has been reduced by no more than 20% of the original price.
Clicking the link should display a table listing all historic price changes made to the vehicle.

### Example 2 - Dealer contact form - Feature requirements:
Add a dealer contact form to the vehicle detail page. The form should link from an “Email dealer” button positioned below the dealer phone number.
![](https://github.com/motor-g/qa/blob/master/email.png)
See mock-up of form above. Form should include a send button, an option to cc customer, a link out to the standard privacy policy page. Name and email field should be mandatory.



## Task 2
Develop automation framework for the following task (task 3).
Framework needs to be compatible with a vanilla Windows 10 test box.
Include full installation instructions.



## Task 3
Automation task as per steps below.
All test results need to be in html format and include date and time of test.
1. go to motors.co.uk
1. perform a search using postcode OX144RY, and make Ford
1. verify url search/car/
1. extract results page count
1. output results page count
1. apply a model filter of Galaxy
1. extract results page count
1. output results page count
1. select to see full details of first result
1. output vehicle title & variant
1. verify if make model of vehicle is as expected
1. output vehicle distance from postcode OX144RY
