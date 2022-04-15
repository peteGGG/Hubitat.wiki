There are 3 key steps to get the MyAir Driver up and running:
1. Install the MyAir User Drivers
2. Create a New Virtual Device
3. Perform initial preference configuration

**Prior to commencing setup** you will require the IP address of the My Air System.  This is available within the Advantage Air My Place App under Setup -> Advanced Info and will be listed as TSP IP.

The process for installing custom User Drivers is relatively simple, does not require any coding skills (this heavy lifting has already been performed) and similar instructions are also available within the [Hubitat Docs - How to install Custom Drivers](https://docs.hubitat.com/index.php?title=How_to_Install_Custom_Drivers)

## Installing the custom MyAir User drivers
An overview of the steps involved:
1. From the Hubitat Web Interface, expand out Developer Menu
2. Select the **Driver Code** Menu item
3. Press **New Driver**
4. Either Copy Text within the .groovy files within Driver Folder within this repository or use **Import** from URL using the RAW URL address of the file.
5. Press **Save**
6. Repeat steps 3-5 for Each of the .groovy files from the Driver Folder within this repository.

## Create a new Virtual Device
An overview of the steps involved:
1. from the Hubitat Web interface, select **Devices** Menu Item
2. Press **Add Device**
3. Under "Add device manually:", press Virtual (older software releases of Hubitat may have an add virtual device as outlined within the official docs in step 2.)
4. Provide a Device Name such as MyAir or AC Controller
5. Under Device type, select the "MyAir Controller" (this will towards the bottom of the list under User).  If it not visible, make sure you have performed steps in Installing the custom MyAir User drivers
6. Press Save Device

## Perform initial preference configuration
1. Configure the Device Preferences
<ul>
<li>My Air IP Address - this is what you obtained at the start of this process.  This will be managed in future releases by a User Application</li>
<li>Optional: My Air TCP Port - changing this setting will break the driver unless the MyAir Controller is on a different TCP port.  This will be managed in future releases by a User Application</li>
<li>Optional: Refresh interval in minutes - how often Hubitat updates details from the My Air System (This is not real time like the MyPlace App)</li>
<li>Optional: Default Fan setting - sets what the default fan speed is when using the Commands Auto and Fan circulate.</li>
<li>Optional: Enable Debug Logging - can fill up the local log quickly and is used in troubleshooting of the Device Driver</li>
</ul>
2. Press Save Preferences

Upon the first save, assuming that the IP address has been entered and the MyAir System responds to the Hubitat Hub, you will be able to control it.