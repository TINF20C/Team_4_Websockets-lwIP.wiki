# Welcome to the lwIP Installationguide
The following text describes the installation process of lwIP on Windows. It also describes basic errors that can occur during the installation and how to solve them.

The current version of lwIP no longer supports Windows. Instead, lwIP is supported on Linux. For lwIP under Linux there are also the most resources on the Internet that can help you with errors. Although we discuss the most common errors in this installation guide, there may still be errors that we cannot solve, or for which we do not provide help. Therefore, we advise only experienced users to use lwIP on Windows.
If you still want to install lwIP on Windows, just follow the instructions specified here.

This guide uses a specific directory structure. It is recommended to use the same directory structure to better follow the instructions.

## Setting up the directory structure and the environment variable

### 1. Create directory for the development environment
Create a folder for it under Windows. E.g. with the name lwIP-Project.

### 2. Download and unpack lwIP and contrip
Download the lwip and contrib files (version 2.1.0 from September 26, 2018) from the release repository. Unzip the two files in the folder you created in step 1. Your folder should now look like this:<br />
![Step 2 Overview](https://user-images.githubusercontent.com/72503373/162564977-65dda810-d9ee-4d76-9854-7a9ee748c701.png)

Remove the version name from both the lwip and contrib folders.
Your folder should now look like this:<br />
![Step 2 Overview 2](https://user-images.githubusercontent.com/72503373/162565011-0a1e322f-f09c-4bdd-9f4f-78fcfdcfead7.png)

### 3. Install WinPCap
For lwIP to work under Windows, you need WinPcap (version 4.1.3). Download WinPcap for users.
[WinPcap](https://www.winpcap.org/install/default.htm)
There is an alternative solution called Npcap, but using Npcap requires additional configuration steps.

If you have installed the WinPcap version for users, download the WinPcap Developer's Pack (version 4.1.2). [WinPcap Developer's Pack](https://www.winpcap.org/install/bin/WpdPack_4_1_2.zip)
Unpack the file in a development directory. 
Your folder should look like this:<br />
![Step 3 Overview](https://user-images.githubusercontent.com/72503373/162565263-68c880f6-c864-4502-893b-2b7f17caca72.png)

### 4. Set the environment variable "PCAP_DIR"
In order for lwIP to use WinPcap, you must define an environment variable that points to your development directory, or to the directory where you placed the WinPcap Developer's Pack.

Open the Windows search and enter Environment Variable. A window should open. Click in the window on the Environment Variables... field.

In the window that opens, you can set environment variables for individual users or system-wide.

Create an environment variable for you as a user. To do this, press New. A window opens in which you can specify the system variable PCAP_DIR and the path to your development directory.

Give the environment variable the name PCAP_DIR and specify the path to your WpdPack folder. <br />

![Step 4 Overview](https://user-images.githubusercontent.com/72503373/162566169-e64d5221-99f7-4206-a912-c81aac94a689.png)

## Set up the development environment 

### 5. Download Visual Studio Community
In this tutorial we will use Visual Studio Community Edition. We recommend using Visual Studio if you want to work with lwIP. 
[Visual Studio Community Edition](https://visualstudio.microsoft.com/de/vs/community/) (2015 is officially supported bylwIP, but the 2022 version will also work).

When installing Visual Studio using the installer, there is no need to select "Workload". All required files are downloaded by opening the solutions in step 6.

## 6. Open the Solution
Open the Solution in the contrib/ports/win32/msvc/lwipTest.sln folder.
The solution will then import the following projects into the development environment:
* lwIP
* lwIP pcapif
* lwIP_test
* makefsdata

Visual Studio should warn you that additional files need to be downloaded in order to work with the contrib Solution.
Install the C/C++ runtime. After the installation is finished, the solution should be opened again.

## 7. Retargeting the project
In order for the opened project (lwipTest.sln) to compile successfully, the project must be retargeted. 

To do this, right-click on the solution and select Retarget Projects. <br />
![Step 7 Overview](https://user-images.githubusercontent.com/72503373/162566919-05087a51-d3cc-422f-a8ef-d76c0aa66fa8.png)

Then select the Windows SDK version 10.0. All projects in the solution should then be raised from SDK version 7 to SDK version 10.

## 8. Do not treat warnings as errors
The project will compile successfully only if warnings from compiler are not treated as errors.

Repeat the steps below for all four projects in the solution.

* Go to a project with the mouse and right click.
* Then select Properties. <br />
![Step 8 Overview](https://user-images.githubusercontent.com/72503373/162567449-1bc23b9b-8aad-4a19-bac7-1b841ca4078d.png)
* A window will open. In this window, navigate to the "C/C++" section in the left tree. 
* Then select No for Treat Warnings As Errors. <br />
![Step 8 Overview 2](https://user-images.githubusercontent.com/72503373/162567483-489bfec4-1ffb-45ef-ae8f-33d7fc6cb26c.png)
* The entry Warning Level should be set to /Wall. This helps when debugging.
* Accept the settings with Ok.
![Step 8 Overview 3](https://user-images.githubusercontent.com/72503373/162567498-05aebc52-8cbe-4497-9e09-24acddf8df60.png)

## 9. Rebuild the solution
In order for your changes to take effect, you must rebuild the solution. Right-click on the solution and select Rebuild Solution. <br />
![Setp 9 Overview](https://user-images.githubusercontent.com/72503373/162567625-92c45801-4b14-4e87-bf82-8cba6fcc5bf9.png)

If the Rebuild Solution fails, step 8 must be repeated for all projects of the Unittest Solution "lwIP_unittests". Open the solution in the folder /contrib/ports/win32/msvc/lwIP_unittests.sln and follow the process described in step 8.

# Configuration of the network settings for lwIP