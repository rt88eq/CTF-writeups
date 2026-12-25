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



# HTB Very Easy: Low Logic 

We are provided with a circuit diagram and a csv file of a sequence of bit combinations for each of the 4 inputs IN0, IN1, IN2, IN3 shown in the diagram. 

![alt text](Images/chip.jpg)

If you know how NPN transistor works, this should be a very simple challenge. I did not, so I had to go find out what it does. Will not go into detail here because i'm still not sure how this works. But specific to this challenge, we have 2 sets of 2 NPN in series: 1 set from IN0 and IN1, and the other from IN2 and IN3. Thus, for each set, it requires that both inputs are HIGH (1) to output a 1. Each set's output is routed individually to another NPN transistor before reaching OUT0. This gives us the following logic for OUT0: (IN0 && IN1) || (IN2 && IN3)

Write a short script to get the binary string for OUT0:
![alt text](Images/image-12.png)

Printing as ASCII give us the flag. 


# HTB Very Easy: Espresso

Honestly, I didn't know how to do, so I referred to another [writeup](https://medium.com/@kmsedition/expresso-ctf-htb-d47a7eadd02a). 
Still, it took me 1 hour to install the software, only to realise I installed the wrong thing. 
Anyway. 

The challenge gives a firmware.bin file. Running strings on it and scrolling through the text, there's a bunch of commands, errors and code, but what stood out is this line: "Buy the real hardware, or perhaps try to emulate it ;)". How to emulate? Here I get stuck, so I searched for writeup for help. All contents below are adapted from that writeup linked above, and all credits go to the author. 

The device we need to emulate is ESP32, which we also know from the contents of firmware.bin. To do this, we need to install a software called QEMU. 
* Install build dependencies on Ubuntu/WSL: sudo apt update && sudo apt install -y build-essential git ninja-build python3-venv pkg-config \ libgcrypt-dev libglib2.0-dev libpixman-1-dev libsdl2-dev libslirp-dev zlib1g-dev

* Clone espressif's QEMU fork: git clone https://github.com/espressif/qemu.git esp32-qemu
    * NOTE: Don't be dumb like me and go install the whole standard upstream QEMU and waste 1h of compute to compile 6093 files

* Configure: ./configure --prefix=/<your_path>/qemu --target-list=xtensa-softmmu --enable-gcrypt --enable-slirp --disable-docs --disable-werror 
(Had to run with --disable-werror due to warnings popping up that became hard errors for some reason)

* Build and install: ninja -C build install

* Export to PATH: export PATH="<your_path>/qemu/bin:$PATH" 


After qemu installation is successful, this is the command the writeup used to emulate the firmware:
qemu-system-xtensa -nographic -machine esp32 -drive file=firmware.bin,if=mtd,format=raw -serial mon:stdio

The flag is displayed around the last few lines of the emulator output. 

 
# HTB Very Easy: Debugging Interface 
Yet another challenge involving the use of Logic 2! 
Standard procedure for solving, this time the signals are from Channel 0. Inspecting the waveform, the bit period can be identified to be 32.04 microsecs (Smallest division between 2 HIGH signals). We can then obtain the baud rate = 1/(32.04 * 10^-6) = 31250. 
(It's not one of the common baud rates this time, so we have to calculate from the wave itself).

Opening up Analyzer to Async Serial, we can observe the flag in plain sight. 

![alt text](Images/image-13.png)



# HTB Easy: Wander

Challenge description: My uncle isn't allowing me to print documents. He's off to vacation and I need a PIN to unlock this printer. All I found is a web server where this printer is managed from. Can you help me with this situation ?

Start the challenge instance and access the web server. Navigating to "Job Controls" tab, we see that we can send input "@PJL INFO ID". Searching, PJL stands for Printer Job Language. You can find a PJL manual [here](https://developers.hp.com/system/files/attachments/PJLReference%282003%29_0.pdf). 

Looking at Appendix B (PJL Command Summary) of the above manual, the first command that we can try is FSDIRLIST (lists directories at a specified location.) 

Running the command @PJL FSDIRLIST NAME="0:" ENTRY=1, the page displays:
![alt text](Images/image-14.png)

We can move up the directories with @PJL FSDIRLIST NAME="0/../..:" ENTRY=1:
![alt text](Images/image-15.png)". 

I was not sure what to do here, so I tried the FSDOWNLOAD command but to no avail. 
Trying the UPLOAD command, it seems to print out job information. 
Run: @PJL FSUPLOAD NAME="0/../../home/default/readyjob SIZE=457"
![alt text](Images/image-16.png)

Obtained the flag. 