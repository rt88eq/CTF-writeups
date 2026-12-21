# THM Medium: AoC 2026 SQ2 

We are provided with a single .mp4 file which is hiding something. 
Running strings on the file gives us the following output:
![alt text](Images/image-2.png)

Notable clues:
* "First bytes you bend", "strike the head", "sixty-four runes overwrite" all suggest editing the first 64 bytes of the file 
* The string of bytes below is exactly 64 bytes, confirming our suspicions. 

We use hexedit to change the first 64 bytes of the file to the given bytes.
Confirm that edits are correct by running file and readelf, ensuring entry point addresses match:
![alt text](Images/image-3.png)

Run the executable, and an interactive window pops up. It's a game to push the ABCD letter blocks into the slots by moving the '@', such that they are arranged alphabetically. The image below shows the completed game and thus the flag:
![alt text](Images/image-4.png) 

(I think the game was fun, haha)

