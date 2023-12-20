## Create a NIM script

The nimScript project is now ready to create a first NIM script. By convention, the script functions are stored in `script.ts`. Start with the signature of the function:

````typescript
	export async function functionName(arg1,arg2,…)
	export async function userCreate(commonName:string)
````

> [!NOTE]
> Each script function signature must start with `export async`.

When entering typescript code for the function, the autocomplete features of Visual Studio Code show the names of filters, filter parameters, filter return values, systems etc.

![image](https://github.com/Tools4ever-NIM/NIM-Script/assets/3084096/054b01f4-4f72-4549-8be2-9edcf0a52004)

When ready creating the script function, make a call to execute the function in the nimScript project in file main.ts:

![image](https://github.com/Tools4ever-NIM/NIM-Script/assets/3084096/7e2cb406-86c3-47e3-9390-5d88add990a4)

In this example, an account with common name **Sophie_xxx** is created, where xxx is a random number. Compile the script with menu option **Terminal**, **Run Build Task…**. Set a breakpoint with **F9**. With **Start Debugging, (F5)**, run the script:

![image](https://github.com/Tools4ever-NIM/NIM-Script/assets/3084096/6533343d-f637-462a-9e2c-1f281e0b6bb0)

When the breakpoint is hit, hover over a variable of interest. All relevant information is shown.
