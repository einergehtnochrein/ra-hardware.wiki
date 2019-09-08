# Installation
* [Establish a BLE link](#connect-your-android-device-to-ra-via-bluetoothle)
* [Install the app](#app-installation)
* [First app start](#start-app-for-the-first-time)
* [Directory Structure](#directory-structure-on-sd-card)

## Connect Your Android Device to Ra via BluetoothLE
Ensure Bluetooth is turned on, then go to the Bluetooth menu where you can pair with new devices.

Perform a search for nearby devices, and watch for your Ra device to appear. Newer Ra devices can easily be identified by their name and serial number, for instance they show up as `Ra #42`. Older devices by default show up as `LAIRD BL652`.

Tap on the Ra device entry in the search results to establish a bond. When successful, The Ra receiver should appear in the list of paired devices.


## App Installation
Download the `.apk` file for the app from [here](https://github.com/einergehtnochrein/ra-hardware/wiki#android-app).

Click on the downloaded file to launch the Android PK installer. It may be necessary to explicitely allow installation from APK (i.e. not from GooglePlay) and confirm that you are aware of the implications.

Before you start the Ra app for the first time, make sure the SD card you intend you use is inserted!


## Start App for the First Time
When started for the first time, open the app's settings menu (open the popup menu by pressing the three dots in the upper right corner).

The first entry allows to select the Ra device the app shall use. You will see a list of bonded devices, where you can select the checkbox next to the entry corresponding to your Ra device.

Leave the settings menu, then restart the app. If all went well, the RSSI gauge should now show a needle, and the frequency should show the default value `405.100` (MHz).

*NOTE: It may be required to restart the app again until the display shows the correct value. Sometimes it is necessary to disconnect and reconnect the batteries of Ra.*


## Directory structure on SD Card
You must manually create the following directory structure on the SD card:

<a href="images/ra_directories.png"><img src="images/ra_directories.png" width="200" ></a>


## Minimum set of files
### Firmware
The `firmware` folder is the place where the app looks for files when updating the firmware of the Ra receiver. It's always a good idea to keep the last (couple of) firmware files here, just in case you accidentally delete the firmware in the receiver...

Download firmware `.hex` files from [here](https://github.com/einergehtnochrein/ra-firmware/wiki/FirmwareReleases#firmware-releases). Your `firmware`directory should now look like this:

<a href="images/ra_directory_firmware.png"><img src="images/ra_directory_firmware.png" width="350" ></a>


### Maps
Most important of all is to have the file(s) for offline map rendering. `Ra` uses the Mapsforge map V5 format, and maps can be downloaded from here:

[https://ftp-stud.hs-esslingen.de/pub/Mirrors/download.mapsforge.org/maps/v5/](https://ftp-stud.hs-esslingen.de/pub/Mirrors/download.mapsforge.org/maps/v5/)

For the time being (App version < V28) you **MUST** have a map called `germany.map` in the `map` folder. Future app versions will lift that requirement. You can have multiple map files to cover multiple regions or countries. `Ra` will seamlessly overlap multiple maps.

Files can get pretty big. The current `germany.map` is beyond 2 GiB!

See the following example where maps for Germany, Austria, Switzerland and Liechtenstein are used:

<a href="images/ra_directory_map.png"><img src="images/ra_directory_map.png" width="300" ></a>


