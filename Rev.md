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



# idktheCTF Very Easy: optimization0

The solve is a straightforward XOR. Just a note to self about sprintf:
![alt text](Images/image-17.png)

"sprintf() function allows you to create strings with specified formats, similar to printf(), but instead of printing to the standard output, it stores the resulting string in a character array provided by the user." [Sprintf function](https://www.tutorialspoint.com/c_standard_library/c_function_sprintf.htm)

Example, this following usage converts each XOR result into 2 hex chars. 
![alt text](Images/image-18.png)

Thus, the solve script need to convert back to bytes first. 