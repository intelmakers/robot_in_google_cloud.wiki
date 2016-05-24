#Information for the Event
##Step-by-step
####<u>Connect your computer to WLAN</u>  
(you can connect also your phone, if you would like to control the robot via your phone)  
 <blockquote>
      hotspot name: intel_makers
      <br>password: 23456789 
 </blockquote>
####<u>Install Putty</u>
* Windows version is found [here](https://the.earth.li/~sgtatham/putty/latest/x86/putty.exe)  
* For other Operating Systems check [here](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)

#### <u> Install WinScp </u>
* From [here](https://winscp.net/eng/docs/guide_install)  
  Choose:  
  - Typical Installation
  - Commander Interface
  - Accept the defaults for everything else 
* For copying files between your computer and Edison on other Operating Systems look [here](https://github.com/intelmakers/GETTING-STARTED/wiki/Edison:-Ways-to-Transfer-Files-to-from-Intel-Edison) 

#### <u> Connecting to your robot car </u>
Pickup your Robot - the Edison chip has a sticker on it with the writing **edison"number"** (example: edison17)  
Type in your browser URL   http://**edison"number"**.local/ (for example: http://edison17.local/)

* If you got to a page with Intel Logo and title "Device Information"   
  - **BASE URL** = http://**edison"number"**.local/  
  -  **ROBOT IP** = **edison"number"**.local 
  -  You can skip to stage [Connect to Edisson through WLAN using Putty SSH ](https://github.com/intelmakers/robot_in_google_cloud/wiki#-connect-to-edisson-through-wlan-using-putty-ssh-)

If the above option didn't work:
* Install [Intel Edison Driver](http://downloadmirror.intel.com/24909/eng/IntelEdisonDriverSetup1.2.1.exe) on your computer
* Get a micro USB data cable  
* Connect the cable to the serial port of your Edison board.  
  - For the large breakout board (blue), it is the entry on the right bottom side of the board 
  - For the Sparkfun version (red) you have to disconnect the cable connected to console port and use it
 
* Open Device Manager  (Windows Start -> Device Manager)
* Find the COM number for "USB Serial Port"
* Start Putty and set:
 <blockquote>
    Connection type: Serial  
    Serial Line:  The COM number you found   (e.g. COM7)
    Speed: 115200  
 </blockquote>
* Click Open and in the new window press enter until you get a unix logon prompt (1-3 times)
* Login
 <blockquote>
      username: root
      <br>password: intel_edison 
 </blockquote>
* enter the following command:
 <code>
    ifconfig | grep "inet addr" | tail -1
 </code>
* Take the inet address you got and put it in your browser (example: 192.168.0.104)
  Now you should See a page with Intel Logo and title "Device Information. 
  - **BASE URL** = http://address you got/  
  -  **ROBOT IP** = address you got
* Close Putty
* Disconnect your computer from the Edison and if required connect back  the cable you disconnected. 
  
#### <u> Connect to Edison through WLAN using Putty SSH </u>
* Start Putty and set:
 <blockquote>
    Connection type: SSH  
    Host Name or IP address: **ROBOT IP**
 </blockquote>
* Click Open and in the Putty Security Alert window Click on Yes
* Login as: root, password:  intel_edison
* This should be kept open till the end of the session (you can re-open if it gets disconnected)

#### <u> Connect to Edison with WinSCP </u>
* Create a folder on your computer that you will use for this workshop
* Start WinSCP
* Select New Connection
 <blockquote>
    Protocol: SFTP  
    Host name:  **ROBOT IP**  
    User name: root  
    password: intel_edison  
 </blockquote>
* Save as "Intel Robot"
* Click on Login
* In the pop up window that starts with "Continue Connecting ..." Click Yes. 
* Wait a few seconds and a window with file structure on your computer on the left and root home dir on the Edison will appear.
* On your computer (Left side) Navigate to the folder that you created for workshop
* On Edison side (The Right pane) Right-click on google folder and select download and click OK
   -- If google folder is missing you can download the code [here](https://github.com/intelmakers/robot_in_google_cloud/archive/master.zip) and use the "Main" Folder.
* On your computer (Left side) Right-click on google folder and select rename (and give it some unique name - your name is good)
* Right-click on the renamed folder and click on upload - this will create a folder with the same name on the Edison.
* Now you can work on these files directly from your computer and when you will do upload again the files on the Edison will get updated

##### <u> Power up and test drive your robot </u>
Go to the Putty window opened before and:
* type: "cd <folder>" where folder is the folder you created in previous step
* type: python edison_web_server.py
On your Computer
* Open a browser with BASE URL:8080 to start controlling your robot (example: http://192.168.0.104:8080/)
* Move car using your smartphone/laptop and car's HTTP-server (8080)

#### <u> Setup Google Account </u>
* In a new browser tab goto [Developers Console Credentials page](https://console.developers.google.com/project/_/apis/credentials)
* Click in "SIGNUP FOR FREE TRIAL" on the top right.
* Follow the instructions to create a new account
* When the account is ready go to [Google Application Default Credentials](https://developers.google.com/identity/protocols/application-default-credentials#howtheywork) and follow the instructions  in part #1 from a to f in order to get a .json credentials file

#### <u> Update your robot for the cloud </u>
* Hit Ctrl-C to stop the car
* With WinSCP Copy the json file you downloaded to root's homedir
* In Putty type "export GOOGLE_APPLICATION_CREDENTIALS=/home/root/<your file>"
* In the file "http_response_handler.py" there are 4 lines commented out with **#CLOUD** un-comment them
* type: "python edison_web_server.py" again
* Your application will fail and give you a URL to enable your credentials - enter it in your computer browser and click enable.
* type: "python edison_web_server.py" again now it should work.

#### <u> Combine everything and be creative. </u>
now it is your turn ...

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