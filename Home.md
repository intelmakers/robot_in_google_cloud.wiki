#Information for the Event
##Step-by-step
1. Connect yoru computer to WLAN (you can connect also your phone if you would like to control the robot via your phone)
      hotspot name: intel_makers
      <br>password: 23456789 
2. Install Putty:
   - Windows version is found [here](https://the.earth.li/~sgtatham/putty/latest/x86/putty.exe)  
   - For other OS look [here](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)


3. Install WinScp
4. (optional if wired access will be necessary) Install [Intel Edison Driver](http://downloadmirror.intel.com/24909/eng/IntelEdisonDriverSetup1.2.1.exe) 
5. Connect to Edisson through WLAN using Putty SSH
6. Create Google Account: TBD  
7. Move car using your smartphone/laptop and car's HTTP-server (8080)
8. Connect to Google cloud with example
9. Combine everything and be creative.


##Schematics
- Configuration#1: [Edison at Sparkfun base and with static camera](
https://github.com/intelmakers/robot_in_google_cloud/blob/master/schematics/pics_event/ver01_sparcfun.jpg)
- Configuration#2: [Edison at Sparkfun and with moving camera](https://github.com/intelmakers/robot_in_google_cloud/blob/master/schematics/pics_event/ver02_sparkfun_servo.jpg)
- Configuration#3: [Edison at Arduino base and with moving camera](https://github.com/intelmakers/robot_in_google_cloud/blob/master/schematics/pics_event/ver03_edison_arduino.jpg)


##Software
* Robo-car control: TBD 
* [Google Cloud API usage example](https://github.com/intelmakers/robot_in_google_cloud/tree/master/GoogleCloudAPI)

##Additional Information
###Components
https://github.com/intelmakers/robot_in_google_cloud/wiki/Components

###Getting started with Intel HW
[Getting Started](https://github.com/intelmakers/GETTING-STARTED/wiki)

###Installation of Google Cloud Vision API
- Instructions are [here](https://github.com/intelmakers/robot_in_google_cloud/wiki/Integration_with_Google_Cloud_Vision)
- [Google Cloud API usage example](https://github.com/intelmakers/robot_in_google_cloud/tree/master/GoogleCloudAPI)

###Installation of OpenCV
- Instructions are [here](https://github.com/intelmakers/robot_in_google_cloud/wiki/Installation_of_OpenCV)
- [OpenCV usage examples](https://github.com/intelmakers/robot_in_google_cloud/tree/master/OpenCV)

###Transferring files to the Edison card
- File operation from GUI: [WinCSP](https://winscp.net/eng/docs/guide_connect)  
- More about file transfer methods is [here](https://github.com/intelmakers/GETTING-STARTED/wiki/Edison:-Ways-to-Transfer-Files-to-from-Intel-Edison)

###Web Server Example
- Please read the explanations [here](https://github.com/intelmakers/robot_in_google_cloud/wiki/A-web-server-example)
- [Web Server Example code](https://github.com/intelmakers/robot_in_google_cloud/tree/master/SimpleWebServer)