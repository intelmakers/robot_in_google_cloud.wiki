# **Intel Edison: Installation of OpenCV (Python)**

Based on [this](http://makezine.com/projects/make-43/photographic-memory/) article.

##**Prerequisites**
1. The Edison card should run the most updated [FW](https://software.intel.com/en-us/iot/hardware/edison/downloads) version (1.7.3).
1. The card has to be connected to the internet via [WiFi](https://software.intel.com/en-us/connecting-your-intel-edison-board-using-wifi).

##**Installation**
1. Create intel-iotdk.conf file for latest package of "IoT Developer Kit Libraries" to be installed at the next step. (Use Ctrl+C to copy the below line and use right mouse click to paste it at PuTTY):
`    echo "src intel-iotdk http://iotdk.intel.com/repos/3.0/intelgalactic/opkg/i586" > /etc/opkg/intel-iotdk.conf`
2. Update the package repository, then upgrade all the packages. This step will use the above file:
    opkg update
    opkg upgrade
3. Add links to unofficial repositories to base-feeds.conf:
    echo "src/gz all http://repo.opkg.net/edison/repo/all" >> /etc/opkg/base-feeds.conf
    echo "src/gz edison http://repo.opkg.net/edison/repo/edison" >> /etc/opkg/base-feeds.conf
    echo "src/gz core2-32 http://repo.opkg.net/edison/repo/core2-32" >> /etc/opkg/base-feeds.conf
   Use 'less /etc/opkg/base-feeds.conf' to make sure the lines were added. Then press 'q' to exit 'less' viewer. 
4. Update packages again:
    opkg update
5. Install NumPy, OpenCV, and OpenCV-Python (this step may take few minutes):
   opkg install python-numpy opencv python-opencv

That’s it! All the necessary packages are installed. 

##**Test**
1. Use "Download Zip" button at  https://github.com/intelmakers/robot_in_google_cloud to get OpenCV folder from git 
2. Copy OpenCV folder directory to your Edison ([https://github.com/intelmakers/GETTING-STARTED/wiki/File-transfer-using-Edison-flash-drive](https://github.com/intelmakers/GETTING-STARTED/wiki/File-transfer-using-Edison-flash-drive))
3. Connect your camera to Edison's OTG uUSB port
4. On Edison (also at following steps), move to OpenCV directory: `cd ~/OpenCV`
5. To test image capturing run the test: `python capture.py`. And check image.jpg created 
6. To check face-detection run 'python test.py' and check facefound.png is created 
