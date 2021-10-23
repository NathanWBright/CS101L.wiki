# The Assignment

Write a program to read through a file containing information about fuel economy and output the results to a file above a threshold that the user gives.  If the user wants to see all vehicles with a combined mpg greater than 50, then your program will output that information to the file of their choosing. 

# Process

![](https://github.com/NathanWBright/CS101L/blob/main/Assignment_7/Screenshots/Lab%207%20Demonstration.PNG?raw=true)

This is simply a demonstration of the program in action and interacting with its various error handling methods. 

![](https://github.com/NathanWBright/CS101L/blob/main/Assignment_7/Screenshots/Lab%207%20Demonstration%202.PNG?raw=true)

Example of an outputted file

![](https://github.com/NathanWBright/CS101L/blob/main/Assignment_7/Screenshots/Lab%207%20Demonstration%203.PNG?raw=true)

This particular function is where much of the magic happens. In order to get the original file to actually be workable, it was first necessary to split it into a list separated by the newlines, which was further separated by tabs. We make a new list to append only the model, make, year, and mpg to since those are the only values we are concerned with, and nest that list into a list of every car. With our much more workable organized list, we are then able to compare every mpg value to the users desired mpg and append only the cars with an mpg above or equal to what the user asked for to the list of cars we want to write to a file. If a mpg value is invalid, the list is thrown out.

The rest of the program is fairly simple and just has basic error handling for inputs.