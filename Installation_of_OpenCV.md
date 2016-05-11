#Intel Edison: Installation of OpenCV (Python)

Based on [this](http://makezine.com/projects/make-43/photographic-memory/) article.

## Prerequisites
1. The Edison card should run the most updated [FW](https://software.intel.com/en-us/iot/hardware/edison/downloads) version (1.7.3).
1. The card has to be connected to the internet via [WiFi](https://software.intel.com/en-us/connecting-your-intel-edison-board-using-wifi).

## Installation
1. Create intel-iotdk.conf file for latest package of "IoT Developer Kit Libraries" to be installed at the next step:
    'echo "src intel-iotdk http://iotdk.intel.com/repos/3.0/intelgalactic/opkg/i586" > /etc/opkg/intel-iotdk.conf'
2. Update the package repository, then upgrade all the packages. This step will use the above file:
    `opkg update`
    `opkg upgrade`
3. Add links to unofficial repositories to base-feeds.conf:
    `echo "src/gz all http://repo.opkg.net/edison/repo/all" >> /etc/opkg/base-feeds.conf`
    `echo "src/gz edison http://repo.opkg.net/edison/repo/edison" >> /etc/opkg/base-feeds.conf`
    `echo "src/gz core2-32 http://repo.opkg.net/edison/repo/core2-32" >> /etc/opkg/base-feeds.conf`
4. Update packages again:
    `opkg update`
5. Install NumPy, OpenCV, and OpenCV-Python:
    `opkg install python-numpy opencv python-opencv`

That’s it! All the necessary packages are installed. To run a demo application:
 1. Copy OpenCV git directory to the Edison
 2. Enter OpenCV directory: `cd ~/OpenCV`
 3. Run the test: `python test.py`
 4. Check the results file (in_facefound.png) in the same directory.