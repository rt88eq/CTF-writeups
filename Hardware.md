# HTB Very Easy: CTF Try Out "Critical Flight"

Challenge description: Your team has assigned you to a mission to investigate the production files of Printed Circuit Boards for irregularities. This is in response to the deployment of nonfunctional DIY drones that keep falling out of the sky. The team had used a slightly modified version of an open-source flight controller in order to save time, but it appears that someone had sabotaged the design before production. Can you help identify any suspicious alterations made to the boards?

A bunch of .gbr files. (Basically, ASCII file that stores PCB designs.)

And I found out about [online Gerber viewers](https://www.pcbway.com/project/OnlineGerberViewer.html) that you can upload the files to, and they render the PCB for you! How cool! Can even view all the different layers separately!
![alt text](Images/image-5.png)



# HTB Easy: CTF Try Out "Debug"

Challenge description: Your team has recovered a satellite dish that was used for transmitting the location of the relic, but it seems to be malfunctioning. There seems to be some interference affecting its connection to the satellite system, but there are no indications of what it could be. Perhaps the debugging interface could provide some insight, but they are unable to decode the serial signal captured during the device's booting sequence. Can you help to decode the signal and find the source of the interference?

We are provided with a .sal file. (Saleae logic capture from a Saleae logic device. Kind of like  AD3, but purely for receiving signals only.)

Install Logic 2 software and upload the provided file. We see our captured signal in 'RX'. Select 'Analysers' (The hexagon icon with '1F' on it) and "Async Serial". Using the default bit rate of 9600 produces gibberish text, so a good guess would be 115200. Sure enough, we get readable text. 
![alt text](Images/image-7.png)

Opening up the terminal under the 'Data' panel, the flag is revealed here (together with a nice ASCII art of a satellite dish!)
![alt text](Images/image-6.png)