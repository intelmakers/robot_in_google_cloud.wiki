#Intel Edison: Integration with Google Cloud Vision API (Python)

## Prerequisites
1. The Edison card should run the most updated [FW](https://software.intel.com/en-us/iot/hardware/edison/downloads) version (1.7.3).
1. The card has to be connected to the internet via [WiFi](https://software.intel.com/en-us/connecting-your-intel-edison-board-using-wifi).

## Installation
1. Update the pip:
`pip install --upgrade pip`
2. Install API Client Library for Python:
`pip install --upgrade google-api-python-client`
3. Follow the [link](https://developers.google.com/identity/protocols/application-default-credentials#whentouse) to create Google Application Default Credentials. The result of this process is creation and downloading of a credentials file (.json).
4. Create a folder for your project
5. Copy files from GoogleCloudAPI demo project to this newly created directory
6. Copy the created credentials file (.json) to this folder
7. Create environment variable GOOGLE_APPLICATION_CREDENTIALS. It should point to the credentials file (.json)
`export GOOGLE_APPLICATION_CREDENTIALS=<ABSOLUTE_PATH_TO_JSON_FILE>`
8. That's all. You can test the project: `python test.ty demo-image.jpg`
 