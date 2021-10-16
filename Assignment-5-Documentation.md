# The Assignment

The Linda Hall library wants to come up with a new library card numbering system for students.  The card number’s first 5 characters are A-Z, which will normally be the first five characters of the student’s name.  The next character at index 5is a string value either 1, 2, or 3 which represents the different schools; SCE, School of Law, or College of arts and Sciences.  The character at index 6 is either 1, 2, 3, or 4.  These are the grade levels; Freshman, Sophomore, Junior, and Senior. The next 2 characters are 0-9, and the last character at index 9 is the check digit to verify the previous values.  The last character is also 0-9.

# Process

![](https://raw.githubusercontent.com/NathanWBright/CS101L/main/Assignment_6/Screenshots/Lab%206%20Code.PNG)

These are the most complex functions worth talking about in my program and contain the core of its function. Since encode and decode are very similar explaining one mostly explains the other. 

It takes the user's imputed string and iterates through every character excluding spaces, shifting their value by the users desired amount via ord(). In order to allow for wraparound, if statements are put in place to check if the change to the ord() value would cause the character to no longer be a letter, in which case 26 is subtracted (or added) to it in order to simulate wrapping around. Each value that is processed is added to a new cleaned up list to then be returned and printed as the encoded or decoded value.

![](https://raw.githubusercontent.com/NathanWBright/CS101L/main/Assignment_5/Screenshots/Lab%205%20Demonstration.PNG)

The previous image demonstrates every error handling message, and at the end a correctly entered ID which displays the ID holders school and grade. At the very end, a blank input was entered and the program ends.