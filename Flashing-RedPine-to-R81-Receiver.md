**Requirements;**

1. Visual Studio Code
2. Redpine Source Code 
3. St-Link
4. Stm32-Link Utility *Depending on the receiver and whether it is locked

**Building Firmware**
Begin by downloading and installing Visual Studio Code (VSC); https://code.visualstudio.com/ 
Once installed, open VSC and under extensions search for "PlatformIO IDE" and install package.
<a href="https://ibb.co/fQzk2jw"><img src="https://i.ibb.co/QX3Pfyw/Platform.png" alt="Platform" border="0"></a>

Navigate to https://github.com/bkleiner/redsky/, download zip of source code. Unzip the archive in the location that you wish. Return to VSC, click” File--->Open folder” and navigate to the folder where the Redpine firmware was previously saved. 
Ensure that the folder containing the platformio.ini file is selected.
<a href="https://ibb.co/MgbyXtw"><img src="https://i.ibb.co/3Tw5Jj6/Folder.png" alt="Folder" border="0"></a>

On the VSC screen, the bottom toolbar of VSC will contain various icons. Click on the tick icon (Build). VSC will now build the firmware. 
<a href="https://ibb.co/z5sfm1x"><img src="https://i.ibb.co/Db4K1NW/build.png" alt="build" border="0"></a>

If an error is unlocking error is encountered head to “Unlocking” otherwise go to the “Uploading” step.

**Unlocking**
You may encounter the error;

"Programming Started 
Error: stm32x device protected
Error: failed erasing sectors 0 to 4
embedded:startup.tcl:521: Error:  Programming Failed "

If so,  the MCU will require unlocking. Begin by downloading STM32-Link Utility https://www.st.com/en/development-tools/stsw-link004.html (you may need to sign-up to do so). Once downloaded and installed, connect the ST-link to the R81 receiver according to the wiring 
pictures here https://github.com/bkleiner/redsky/blob/master/src/target/r81/mcu_side.jpg or in VSC (Explorer tree, >src, >target, >r81, mcu_side.jpg). 
Once connected, open STM-Link Utility, click on “Target--->Connect” (or the grey plug icon). If connected correctly you will prompted with a warning that the MCU cannot be read to due protection write. Go to “Target--->Option Bytes”. Under “Read Out Protection” pull-down menu, 
change the protection level from 1 to 0 and then apply the changes. Disconnect from STM32 Link Utility and head on over to VSC to build the firmware.

**Uploading**
After a few moments, with the build being complete, if you haven't already done so, wire up the R81 receiver to the ST-link according to https://github.com/bkleiner/redsky/blob/master/src/target/r81/mcu_side.jpg or 
in VSC (Explorer tree, >src, >target, >r81, mcu_side.jpg). Returning to the VSC toolbar at the bottom of the screen, click on the arrow (Upload). If all connections are correct, upload should take a matter of seconds.