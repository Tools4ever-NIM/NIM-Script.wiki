# Installation

To use the NIM script project, the system must run node.js, npm and Visual Studio code. Next, the NIM service must be accessible. This environment will run on any current MS Windows platform.

## Install node.js
To start, install node.js. Always use the same major version of node.js as the NIM service. The current version (December 2023) is 18.16.1. The major version number is 18. On the node.js web-site, go to Previous Releases and select the correct version:

![image](https://github.com/Tools4ever-NIM/NIM-Script/assets/3084096/b737c89e-ad1a-4d77-b99f-b2fbedb817f4)

Click Releases and select the msi for the appropriate platform:
![image](https://github.com/Tools4ever-NIM/NIM-Script/assets/3084096/a4f372e2-5c3d-4902-a105-37968a7a2231)

Run the msi and select all default options. When asked for Tools for Native Modules, do not (!) select the Chocolately option:
![image](https://github.com/Tools4ever-NIM/NIM-Script/assets/3084096/b64569d1-5090-4569-aafa-2c7a4d9c9c06)
 
Together with node.js, npm will be installed. When ready, start a node.js command prompt and confirm the version:
![image](https://github.com/Tools4ever-NIM/NIM-Script/assets/3084096/18c74850-4d3b-4a30-8587-e65a83c5fc76)

## Install Visual Studio Code
To install Visual Studio Code, always use the latest version. As of this writing, the current version is 1.85. Select the Windows platform, run the installer and use all default options or as desired. When ready, launch Visual Studio Code:
![image](https://github.com/Tools4ever-NIM/NIM-Script/assets/3084096/c5273084-6043-426d-91ad-ea1ade0de8b5)
 
## Install nimScript project
Download the nimScript project as zip-file from [https://github.com/Tools4ever-NIM/NIM-Script](https://github.com/Tools4ever-NIM/NIM-Script). Extract the contents of the zip file to a root folder, e.g. `c:\`. When completed, the directory is ready for use:
![image](https://github.com/Tools4ever-NIM/NIM-Script/assets/3084096/e41964cd-b596-4f24-aa96-ffde3789c09d)

Open **Visual Studio Code** and selection option **Open Folder**. Select the NIM-Script-main folder to open the project.

![image](https://github.com/Tools4ever-NIM/NIM-Script/assets/3084096/7a199ab8-33f2-45d1-9afc-b5239e4ae950)

The project is now opened, but not yet initialized. To do so, open a new terminal window with **Terminal, New Terminal**. From the terminal window, enter the command 

````terminal
npm i
````
The command will take some time to complete. When ready, a node_modules directory is added to the project:

![image](https://github.com/Tools4ever-NIM/NIM-Script/assets/3084096/b7aeb755-aa44-4362-ad55-d32edbe91e4e)

 
