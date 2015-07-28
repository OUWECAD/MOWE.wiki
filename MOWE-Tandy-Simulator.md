####Table of Contents
**[Introduction](#introduction)**  
**[Windows Setup](#windows-setup)**  
**[Loading Project Files Into Netbeans](#loading-project-files-into-netbeans)**  
**[Linux Setup](#linux-setup)**  
**[Coding](#coding)**  
**[Modifying topology.h](#modifying-topologyh)**  
**[Compiling](#compiling)**  
**[Uploading to Tandy](#uploading-to-tandy)**  
**[Running Code on Tandy](#running-code-on-tandy)**  
**[Debugging Code on Tandy](#debugging-code-on-tandy)**  
**[Further Documentation](#further-documentation)**  

----
###Introduction
This documentation will guide you through developing, compiling, and running the simulator code for the MOWE hardware modules.  I used Netbeans as an IDE for code development and compilation, then used the Tandy supercomputer for compilation, running, and debugging, but if you don’t need an IDE and are more confortable coding directly within a text editor you can develop entirely on Tandy as well.  This document assumes that you have a valid account on the Tandy community supercomputer.  

----  
###Windows Setup
1. To setup access to the Tandy supercomputer via Windows, download and install [PuTTY](http://www.putty.org/)  
  1.  Configure PuTTY with the following settings: (after configuration, type a name into Sessions->saved sessions and click save to save this PuTTY connection for later use).  
    * Host name: tcs.tandysupercomputing.org
    * Port: 22
    * Connection Type: SSH
    * Under Connection->SSH->X11 check ‘Enable X11 Forwarding’
    * Under Window->Selection there is an option to allow righclicking to bring up a Windows-style menu rather than pasting your clipboard into the terminal, which you may want to enable if you primarily use Windows applications.
<img src="https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/Putty1.gif" width="500"> <img src="https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/Putty2.gif" width="500"> <img src="https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/Putty3.gif" width="500"> 

2. To setup file transfer to the Tandy supercomputer via Windows, download and install [WinSCP](https://winscp.net/eng/download.php)  
  1.  Configure WinSCP with the following settings:  
    * File Protocol: SFTP
    * Host name: transfer.tcs.tandysupercomputing.org
    * Port Number: 22
    * Username: the Tandy supercomputer username given to you’
    * Password: leave blank!  For security reasons, you should not save your password here.  Instead, type it when prompted while logging on.  Once logged on, you can save it for the current session if prompted, so you don't have to enter it for each file transferred for the current session.
    * Click save, and give your session a name to save these settings for later.  
<img src="https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/WinSCP.gif" width="700">  

3. To setup local a local IDE to code and compile, download and install [NetBeans](https://netbeans.org/).  (Optional; You can use your favored IDE instead, or simply code directly on Tandy if you feel comfortable using a basic text editor to write code)  
    * NetBeans is a platform-independent IDE, available for Windows, Mac, and Linux, which is why I chose it for this example
    * If using NetBeans, make sure to install the C/C++ module when prompted
4. To provide a c compiler for Netbeans to use via gcc, download and install [Cygwin](https://cygwin.com/install.html).
 1. Required packages to add during install are: gcc-core, g++, make, gdb, openmpi - Cygwin should take of all required dependencies when these are selected.  (Note: the screenshot below shows search and selection of openmpi packages only, make sure to search for and select all required packages; only these 5 should be required, but feel free to add any additional packages from the Cygwin repository you may find useful)
 2. Add C:\cygwin(64)\bin (or wherever you installed Cygwin) to your Windows path:
    * For Windows 8 go to ‘Edit the System Environment Variables’ in the start menu search box, then System Properties->advanced->environment variables->and add ;C:\cygwin(64)\bin to the end of the value of Path under ‘System Variables’  Make sure to edit the Path entry under 'System variables' and not the one under 'User Variables'
    * For Windows 7 right-click My Computer and go to Properties -> Advanced System Settings link -> Environment Variables button-> and add ;C:\cygwin(64)\bin to the end of the value of Path under ‘System Variables’  Make sure to edit the Path entry under 'System variables' and not the one under 'User Variables'
 3. Restart your computer to apply path changes; this should enable Windows to access Cygwin via commandline from any directory.  You can check that this worked by typing “cygcheck –c Cygwin” from a Windows command prompt.  To check for module installation, type "gcc --version" "g++ --version" "make --version" and "gdb --version" from the command prompt.

<img src="https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/CygwinOpenMPI.gif" width="800">
<img src="https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/Path.gif" width="800">
<img src="https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/Cygcheck.gif" width="600">

----
###Loading Project Files Into Netbeans
1. Unzip the files from hexboard-simulator-setup.zip into your desired loccal working directory.
2. In Netbeans, go to file -> new project -> C/C++ -> C/C++ project with existing sources.  Select your working directory, then click finish to add the project to Netbeans.  Netbeans should automatically recognize and import the code and makefile, and run 'make clean' and 'make' to compile the project.  If Cygwin and Netbeans are set up correctly, the code should successfully compile.
3. The only two files within the initial code that you should need to edit are comm_state_test.c and topology.h  comm_state_test.c is the simulation file itself, and topology.h describes the physical hardware setup and connections of the network you want to simulate.  Other files within hexboard-simulator-setup are primarily concerned with the simulation back-end, allowing comm_state_test hardware modules to interface properly with each other, and allowing the simulation to properly multithread itself and run on Tandy.  These should not need to be edited, but are required for the simulation to compile and run.

<img src="https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/Netbeans1.gif" width="600">
<img src="https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/Netbeans2.gif" width="600">
<img src="https://github.com/OUWECAD/MOWE/blob/master/Documentation/Images/Netbeans3.gif" width="800">  

----
###Linux Setup


----
###Coding
test  


----
###Modifying topology.h
test  


----
###Compiling
test  


----
###Uploading to Tandy
test  


----
###Running Code on Tandy
test  


----
###Debugging Code on Tandy 
test  


----
###Further Documentation
test  
