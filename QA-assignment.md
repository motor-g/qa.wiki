# QA assignment tasks

## Task 1
Create a set of test cases for each of these two example features.
Take into consideration that as a consumer website we track user interactions with our websites and that a large portion of the traffic comes from mobiles and tablets. 
Tests should include a priority.

### Example 1 - Reduced price data - Feature requirements:
Add reduced price data below the price field on a vehicle detail page.
image 1
Data should appear when the vehicle price of the vehicle has been reduced by no more than 20% of the original price.
Clicking the link should display a table listing all historic price changes made to the vehicle.

### Example 2 - Dealer contact form - Feature requirements:
Add a dealer contact form to the vehicle detail page. The form should link from an “Email dealer” button positioned below the dealer phone number.
image 2
See mock-up of form above. Form should include a send button, an option to cc customer, a link out to the standard privacy policy page. Name and email field should be mandatory.



## Task 2
Develop automation framework for the following task (task 3).
Framework needs to be compatible with a vanilla Windows 10 test box.
Include full installation instructions in html format.



## Task 3
Automation task as per steps below.
All test results need to be in html format and include date and time of test.
	go to motors.co.uk
	perform a search using postcode OX144RY, and make Ford
	verify url search/car/
	extract results page count
	output results page count
	apply a model filter of Galaxy
	extract results page count
	output results page count
	select to see full details of first result
	output vehicle title & variant
	verify if make model of vehicle is as expected
	output vehicle distance from postcode OX144RY
