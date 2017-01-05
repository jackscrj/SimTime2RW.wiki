#Welcome to the SimTime2RW wiki!

* This tool allows you to set the UTC time in P3D/FSX to whatever you desire or easily set the it to real world time. 
* It also allows you to set times in the simulator such as 'TOD' and it will tell you when they will fall on real world times. This is particularly useful if you aren't flying with real world time. 

I hope you find this useful!

![](https://github.com/jackscrj/SimTime2RW/blob/master/sim2rw.JPG)

#Installation
* To install Simply download the installation zip file from the [Installation Folder](https://github.com/jackscrj/SimTime2RW/tree/master/Installation). Both files 'SimTime2RealTime.exe' and 'SimTime2RealTime.exe.config' need to be in the same folder.  
* You may create a shortcut to the SimTime2RealTime.exe for easy access.  
* Please note, as I don't have the capacity to sign the code Windows 10/8 SmartScreen will trigger on it, simply press more info and run anyway. Code is in the Repo, have a look for yourself. 

#Usage
Hopefully, the application is fairly intuitive. 
* The app automatically gets the current local and UTC time. 
* You can set the time "set sim time" manually to match the sim or press "Get Time from Sim". 
* "Get Time from Sim" will use Microsoft Simconnect to connect to P3d/FSX and get the current time. 
* "Sim Local Time Offset" is used to set the local time zone in Sim. I.E. If you are flying into SF, you would set it to -8. 
* "Track RW Time" checkbox will sync the "Set Sim Time (UTC)" field to current UTC. It DOES NOT sync the time to FSX/P3D. 
* "Send Time to Sim" will use Microsoft Simconnect to connect to P3D/FSX and set the UTC time to the time set in the "Set Sim Time(UTC)" field.  
* The bottom portion, is for "Event Times" you can set times based on the sim utc and it will convert them to rw times. This is useful if you are not flying in sync with real world time. It can also be useful to determine when events such as TOD given by your fmc will occur in real world time. 



