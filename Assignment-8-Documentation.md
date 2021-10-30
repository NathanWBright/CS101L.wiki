# The Assignment

We’re going to work on something that is important to all students, grade weighting.  Our program will allow the user to enter 2 types of grades; Tests and Programs.  Each of our scores is assumed to be out of 100, so we only need the users score.  The tests are 60% of a student’s grade, while the assignments are 40%.  In order to calculate the final score, we multiply the mean score of the tests by 0.6 and add it to the mean of assignments multiplied by 0.4.When we display scores we will also show them the low, high, mean, and standard deviation of their tests and assignments.

# Process
![](https://github.com/NathanWBright/CS101L/blob/main/Assignment_8/Screenshots/Lab%208%20Demonstration.PNG?raw=true)
This shows a typical output, since the program isn't super interesting to look at and doesn't say much about the underlying code, most of the process will refer to the actual code.

![](https://github.com/NathanWBright/CS101L/blob/main/Assignment_8/Screenshots/Lab%208%20Demonstration%202.PNG?raw=true)
Shows the code used to add, remove, or clear the list of tests (same for assignments). score_validity() and can_remove_score() handle the inputs and ensure they are float values. Exceptions are in place for when the user tries to remove a value from an empty list.

![](https://github.com/NathanWBright/CS101L/blob/main/Assignment_8/Screenshots/Lab%208%20Demonstration%203.PNG?raw=true)
This code is relevant for actually showing the user the score. A lot of it is just formatting but the more notable portion is inside the bottom print statement. The utilization of nested functions saved what otherwise would have been a lot of variables to deal with, while still letting the code be readable.

![](https://github.com/NathanWBright/CS101L/blob/main/Assignment_8/Screenshots/Lab%208%20Demonstration%204.PNG?raw=true)
Calculations for the mean and standard deviation of the lists. There is a check for when the length of the list is 0 to prevent divide by zero errors and return the 0 that a user would expect to see in this situation. I originally almost tried to come up with if statements which relied on checking if the list was empty, but this was a more sane way of handling it.

