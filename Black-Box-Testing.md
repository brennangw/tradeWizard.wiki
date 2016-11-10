### We tested our app using Codeceptjs with webdriver and Selenium.
We tested our app for various positive and negative scenarios as mentioned below:
### Scenario 1: Arrive at homepage and get instructions: The user should be able to successfully open the url and see the dashboard
### Scenario 2: Forgot password feature: Incase the user forgets the password, the user should be able to reset the password
### Scenario 3: Forgot password feature-incorrect email id entered: The user should be able to reset password in case the user forgets the password. If the entered email is incorrect, the user should not be allowed to reset password
### Scenario 4: Create new user- user already exists in the system: A user should be allowed to create a new account. If the user already exists, the user should be prompted that the account is not created
### Scenario 5: Cannot login from homepage if incorrect credentials entered: The user should not be allowed to login if incorrect credentials are entered during login
### Scenario 6: Can login from homepage with valid credentials: The user should be allowed to view dashboard and trades done so far if correct credentials are entered
### Scenario 7: Place Trade: After successful login, the user should be allowed to place a trade and successfully view the current trade and the rest of the trades executed so far
### Scenario 8: Create new account: The user should be able to create a new account that doesn't exist
### Scenario 9: Logout from the system: The user should be allowed to successfully logout from the system
Also, the test cases run from a single command when the selenium server is up and running. Runnign the below command from meteor terminal executes all the test cases and shows the final summary with the number of test cases passed and failed with the time elapsed for each test case.
Command: Codeceptjs run --steps

[If you run into any issues runnign the test cases, shoot a mail to ag3749@columbia.edu]

