# HTB Very Easy: CTF Try Out FlagCasino

We open up and inspect the binary file in Binary Ninja:
Our main function, after some cleaning up:
![alt text](Images/image-8.png)

The program takes in user input, one character at a time, applies the srand() function using the input as the seed, then compares the output of rand() to a fixed array 'check'. If the 2 match, the program prints 'Correct!'. It continues for a total of 29 iterations, so our flag is likely 29 chars long.

To test our hypothesis, we run the binary and input 'H', 'T', 'B', '{', which all return 'Correct!'. 
![alt text](Images/image-9.png)


Note: What does srand() and rand() do?
* _void_ srand(_unsigned int_ seed) initialises the (pseudo) random number generator with the provided seed. Different seeds produce a different RNG sequence, and the same seed always produce the same sequence. 
* rand() is the function that generates the (pseudo) random integer between 0 and RAND_MAX (inclusive). RAND_MAX value is not fixed but guaranteed at least 32767. 

Thus, on every iteration, we must input a char that, when converted to uint32_t, will generate the random number corresponding to check[i] on it's first roll. 

We can change the data type of check to uint32_t to get the array: (Oops should be array of size 29, not 28)
![alt text](Images/image-10.png) 

I had no idea how to reverse the rand() here (how to get the seed back from the first output value of rand()), so brute forcing was the only way:

![alt text](Images/image-11.png)

(Again, I made the same mistake of using 28 iterations instead of 29.)

Running the script, we obtain the flag. 

(I have yet to find out how to directly reverse the rand()'s output to get the seed. Hmm.)



# idktheCTF 2026 Very Easy: optimization0

The solve is a straightforward XOR. Just a note to self about sprintf:
![alt text](Images/image-17.png)

"sprintf() function allows you to create strings with specified formats, similar to printf(), but instead of printing to the standard output, it stores the resulting string in a character array provided by the user." [Sprintf function](https://www.tutorialspoint.com/c_standard_library/c_function_sprintf.htm)

Example, this following usage converts each XOR result into 2 hex chars. 
![alt text](Images/image-18.png)

Thus, the solve script need to convert back to bytes first. 


# 0xV01D Final Exploit CTF 2026 Easy: The Maze

This challenge could be solved without having to understand all the underlying code. 
From the challenge title itself, we are likely required to navigate and escape a maze to obtain the flag. 

Opening in Binary Ninja:

This is our maze:
![alt text](Images/image-19.png)

We are required to enter our moves: 
![alt text](Images/image-20.png)

We need to reach the 'E' in the maze to get the flag:
![alt text](Images/image-21.png)

However, we need to know the exact dimensions of the maze to know the sequence of moves. 
This initialisation loop tells us that:
![alt text](Images/image-22.png) 

For every iteration i of the do/while loop, rcx pointer jumps by 17, while the inner for loop runs 17 times. This suggests a 17x17 maze, with i representing row number and j representing column number. 

We can see that 'S' is index 18 in the string, which would be represented as (1,1) in the maze. True enough, the final (row, col) values at the end of the loop is indeed (1,1). 

Now that we know the maze dimensions, we can proceed to print it out nicely and solve:
![alt text](Images/image-23.png)

Running the binary and inputting our moves, we get the flag:
![alt text](Images/image-24.png)



# 0xV01D Final Exploit CTF 2026 Easy: Keypad

This is another more straightforward challenge. As seen in Binary Ninja. 
![alt text](Images/image-26.png)

The flag has 3 parts, represented by flag_p1, flag_p2 and the last part being the strncpy() function. 

We just need to combine the 3 parts and XOR it by 66 to obtain the flag. (Oh oops my bad, these parts are not called 'flags' then, but well.)

In my solve script below, I made a mistake by concatenating flag_p3 after flag_p2, hence resulting in duplicated 'e' in the 'r3vers1ble'. The actual flag should only have 1 'e' there. 
The reason being strncpy() directly overwrites index 7 of flag_p2 (byte 15 of the flag), instead of concatenating behind. 
![alt text](Images/image-25.png)

*A note on strncpy():
- char *strncpy(char *dest, const char *src, size_t n)
- copies n chars from the source string to the destination string 



# 0xV01D Final Exploit CTF 2026 Easy: Scoop Shift

This one gives a HTML webpage, which requires user to input the correct sequence of ice cream scoops for 3 ice creams, out of 4 different flavours. Inspect the HTML in VSCode.

A lot of code, but the relevant functions are here:
![alt text](Images/image-27.png)

We can take the ice cream flavours as a 3 * 4 grid. In printTray, the _cycle_ function essentially rotates all values in the provided array by 1 to the right, with the last element wrapping around to the 0th index. 

The for loop takes the values ('instructions') in _spool_ and computes p = value % 16 and i = 4 * p. Thus, i can be said to represent the row number in the grid. Each instruction divided by 16 gives a quotient between 1 and 4, thus falling into 1 of the 4 cases in _switch_. Looking at the _correct()_ check, we just need to ensure that our input evaluated to _slip_ after undergoing the sequence of transformations in _switch_ according to the corresponding instruction in spool. Essentially, reverse _slip_. 

For each case in _switch_, the comment in the image states what it does. 

To get back our sequence, we write a script to reverse the operations of each case. 

Calculated p and i for each iterations first. (But remember to reverse it.) 
(You can also do it all in a single loop.)
![alt text](Images/image-28.png)

The solve script and final sequence:
![alt text](Images/image-29.png)

The graphics are very nice:
![alt text](Images/image-30.png)