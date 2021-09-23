# The Assignment

The Great and Powerful Flarsheim. 

You’ll need to use many types of loops for this assignment.  Some may be nested in others, for instance you may have an outer loop in a game that keeps playing, and an inner loop performing another iterative task.  You’ll want to think and experiment with the best ways to implement.  In this lab, the great prognosticator “Flarsheim”, will let the user choose a number in their head from 1 to 100.  It will then ask the remainder of this number when divided by 3, 5 and 7.  Your program must validate proper input on each.  The remainder when divided by 3 can only be 0, 1 or 2.  The remainders for 5 and 7 are different.  To find what number the user is thinking of just find the number from 1 to 100 that has the same remainder for 3, 5, and 7 and astound them with the result.

They are then asked if they want to play again.  The player may enter Y or N only.You can work on this bottom up or top down.  Bottom up means working on individual low level details first.  For instance, possibly write the code to get input for the remainder of 3.  Remember it has to validate that, so the loop should continue to run while the user gives bad input.  Top down means you work on the overall flow first without any details filled in.  Possibly create the outer loop to continue playing, then with successive iterations keep applying more detail.

# Process

The biggest challenge of the process was grammatical, in that I had trouble with proper use of return and if statements. I eventually overcame those hurdles and came to this final product. The image linked below demonstrates a variety of inputs and examples of invalid input handling. 

The first two examples tell the user they cannot enter numbers below 0 or above the number they divided their number by. The third shows that if the number isn't between 1 and 100, the program will catch it and tell the user to enter a valid number. After that a valid input and result is shown, repeated after the user enters the correct response to the "Would you like to play again" prompt.

Once the user says they no longer want to play, the program halts.

![](https://raw.githubusercontent.com/NathanWBright/CS101L/main/Assignment_3/Screenshots/Lab%203%20Demonstration.PNG)
