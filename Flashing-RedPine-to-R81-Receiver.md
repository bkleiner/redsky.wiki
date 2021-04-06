### **Requirements;**

1. Visual Studio Code - Windows/Linux/Mac
2. Redpine Source Code 
3. St-Link
4. Stm32-Link Utility *Depending on the receiver and whether it is locked
***

### **Building Firmware**
Begin by downloading and installing Visual Studio Code (VSC); https://code.visualstudio.com/ 
Once installed, open VSC and under extensions search for "PlatformIO IDE" and install package.
![Platform](https://user-images.githubusercontent.com/24621278/113493216-5a5e3380-94d5-11eb-9158-14c44b6a2265.png)

Navigate to https://github.com/bkleiner/redsky/, download zip of source code. Unzip the archive in the location that you wish. Return to VSC, click” File--->Open folder” and navigate to the folder where the Redpine firmware was previously saved. 
Ensure that the folder containing the platformio.ini file is selected.
![Folder](https://user-images.githubusercontent.com/24621278/113493215-59c59d00-94d5-11eb-919d-b7f0460afc93.png)

On the VSC screen, the bottom toolbar of VSC will contain various icons. Click on the tick icon (Build). VSC will now build the firmware. 
![build](https://user-images.githubusercontent.com/24621278/113493214-59c59d00-94d5-11eb-94b6-eddc2c0e88f3.png)


***
### **Uploading**
After a few moments, with the build being complete, if you haven't already done so, wire up the R81 receiver to the ST-link according to https://github.com/bkleiner/redsky/blob/master/src/target/r81/mcu_side.jpg or 
in VSC (Explorer tree, >src, >target, >r81, mcu_side.jpg). Returning to the VSC toolbar at the bottom of the screen, click on the arrow (Upload). 
![upload](https://user-images.githubusercontent.com/24621278/113493213-592d0680-94d5-11eb-9ab7-fb9d6bcac14a.png)

If all connections are correct, upload should take a matter of seconds. If an unlocking error is encountered head to “Unlocking” step.


***
### **Unlocking**

You may encounter the error;

`"Programming StartedError: stm32x device protected`

`Error: failed erasing sectors 0 to 4`

`embedded:startup.tcl:521: Error:  Programming Failed "`

To unlock the MCU begin by downloading STM32-Link Utility https://www.st.com/en/development-tools/stsw-link004.html (you may need to sign-up with an email address to do so). Once downloaded and installed, connect the ST-link to the R81 receiver according to the wiring 
pictures here https://github.com/bkleiner/redsky/blob/master/src/target/r81/mcu_side.jpg or in VSC (Explorer tree, >src, >target, >r81, mcu_side.jpg). 
Once connected, open STM-Link Utility, click on “Target--->Connect” (or the grey plug icon). 
![connect](https://user-images.githubusercontent.com/24621278/113493474-6519c800-94d7-11eb-82b3-21d9df897271.png)
![connect2](https://user-images.githubusercontent.com/24621278/113493473-6519c800-94d7-11eb-95ef-1bba24d158de.png)

If wired correctly, upon connection a warning prompt will state that the MCU cannot be read to due protection write. In the main toolbar select “Target--->Option Bytes”. 
![option](https://user-images.githubusercontent.com/24621278/113493472-64813180-94d7-11eb-949a-66bf8bda6d28.png)

Under “Read Out Protection” pull-down menu, change the protection level from 1 to 0 and then apply the changes. 
![protection](https://user-images.githubusercontent.com/24621278/113493471-63e89b00-94d7-11eb-86de-b8362f636bb6.png)

Disconnect from STM32 Link Utility and head on over to VSC to upload the firmware.
