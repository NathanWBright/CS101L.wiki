# The Assignment

The Caesar Cipher is an encryption/decryption method that shifts the alphabet.  For instance, if you have a cipher that shifts by 1, A would become B, B would become C, Z would wrap and become A.  To decrypt that cipher you simply shift by -1.  It is a very simple cipher that is easily broken.

We need you to write a utility that Encodes and Decodes a Cipher. 

# Process

![](https://raw.githubusercontent.com/NathanWBright/CS101L/main/Assignment_6/Screenshots/Lab%206%20Code.PNG)

These are the most complex functions worth talking about in my program and contain the core of its function. Since encode and decode are very similar explaining one mostly explains the other. 

It takes the user's imputed string and iterates through every character excluding spaces, shifting their value by the users desired amount via ord(). In order to allow for wraparound, if statements are put in place to check if the change to the ord() value would cause the character to no longer be a letter, in which case 26 is subtracted (or added) to it in order to simulate wrapping around. Each value that is processed is added to a new cleaned up list to then be returned and printed as the encoded or decoded value.

![](https://raw.githubusercontent.com/NathanWBright/CS101L/main/Assignment_6/Screenshots/Lab%206%20Demonstration.PNG)

The code is a fair bit more complex than the program itself. Demonstrated is what every type of input will do in the menu, and error handling for if a non-numerical value is entered for shifting the letters. Beyond that standard inputs are entered and standard responses are produced!