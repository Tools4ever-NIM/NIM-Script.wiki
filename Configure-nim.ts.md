## Import NIM definition file

To support accessing the NIM service environment and the advanced features of auto complete, the NIM typescript definition file must be imported in the nimScript project.
> [!NOTE]
> Note that NIM typescript definition file changes each time a filter of system configuration is changed

To import the file, start the NIM Studio, open the **Scripts** window and click **Download typescript definition file**. 
The file `nimTypeDef.ts` is download to the downloads folder of the computer. Open the file in Visual Studio Code. The file content reflects the systems and filters of the NIM configuration:
 
![image](https://github.com/Tools4ever-NIM/NIM-Script/assets/3084096/d64c1aff-0af6-4ac1-aff0-e890c5044a87)

Note that for large NIM implementations, the file can be very big.

Copy the contents of the complete file to the clipboard (Ctrl+A, Ctrl+C – Selection - Select all, Edit - Copy) and past the clipboard contents into file nim.ts:

![image](https://github.com/Tools4ever-NIM/NIM-Script/assets/3084096/38021e56-281f-4735-82ad-ea3d2015b1f4)

Next step: [Create a NIM script](https://github.com/Tools4ever-NIM/NIM-Script/wiki/Create-NIM-script)
