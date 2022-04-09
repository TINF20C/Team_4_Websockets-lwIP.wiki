# Welcome to the lwIP Installationguide
The following text describes the installation process of lwIP on Windows. It also describes basic errors that can occur during the installation and how to solve them.

The current version of lwIP no longer supports Windows. Instead, lwIP is supported on Linux. For lwIP under Linux there are also the most resources on the Internet that can help you with errors. Although we discuss the most common errors in this installation guide, there may still be errors that we cannot solve, or for which we do not provide help. Therefore, we advise only experienced users to use lwIP on Windows.
If you still want to install lwIP on Windows, just follow the instructions specified here.

This guide uses a specific directory structure. It is recommended to use the same directory structure to better follow the instructions.

### 1. create directory for the development environment
Create a folder for it under Windows. E.g. with the name lwIP-Project.

### 2. download and unpack lwIP and contrip
Download the lwip and contrip files (version 2.1.0 from September 26, 2018) from the release repository. Unzip the two files in the folder you created in step 1. Your folder should now look like this:
![Step 2 Overview](https://user-images.githubusercontent.com/72503373/162564977-65dda810-d9ee-4d76-9854-7a9ee748c701.png)

Remove the version name from both the lwip and contrip folders.
Your folder should now look like this:
![Step 2 Overview 2](https://user-images.githubusercontent.com/72503373/162565011-0a1e322f-f09c-4bdd-9f4f-78fcfdcfead7.png)

### 3. install WnPCap
For lwIP to work under Windows, you need WinPcap (version 4.1.3). Download WinPcap for users.
[WinPcap](https://www.winpcap.org/install/default.htm)
There is an alternative solution called Npcap, but using Npcap requires additional configuration steps.

If you have installed the WinPcap version for users, download the WinPcap Developer's Pack (version 4.1.2). [WinPcap Developer's Pack](https://www.winpcap.org/install/bin/WpdPack_4_1_2.zip)
Unpack the file in a development directory. 
Your folder should look like this:
![Step 3 Overview](https://user-images.githubusercontent.com/72503373/162565263-68c880f6-c864-4502-893b-2b7f17caca72.png)

