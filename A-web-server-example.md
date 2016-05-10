[SimpleWebServer](https://github.com/intelmakers/robot_in_google_cloud/tree/master/SimpleWebServer) project is an example how to control Edison based appliance from any web browser.

To run the example:
* Please download SimpleWebServer folder and save it to the home directory on Edison. You can use [WinCSP](https://winscp.net/eng/docs/guide_connect) to accomplish this task.
* Enter to SimpleWebServer directory and run command:`python main.py`. This code will run a WebServer on a default port (80). If the default port is already occupied with the default web server, you have two options:
 * To stop the default server:'systemctl stop    edison_config.service'
 * To change the SimpleWebServer port. To do so edit main.py file and change the value of PORT_NUMBER variable.
* Open a Chrome browser (on PC or phone) and put the address: http://**IP_ADDRESS**:**PORT_NUMBER**
