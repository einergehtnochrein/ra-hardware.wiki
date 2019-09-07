# Installation
* [Establish a BLE link](#connect_your_android_device_to_ra_via_bluetoothle)
* [Install the app](#app_installation)
* [First app start](#start_app_for_the_first_time)

## Connect Your Android Device to Ra via BluetoothLE
Ensure Bluetooth is turned on, then go to the Bluetooth menu where you can pair with new devices.

Perform a search for nearby devices, and watch for your Ra device to appear. Newer Ra devices can easily be identified by their name and serial number, for instance they show up as ***Ra #42***. Older devices by default show up as ***LAIRD BL652***.

Tap on the Ra device entry in the search results to establish a bond. When successful, The Ra receiver should appear in the list of paired devices.


## App Installation
Download the ***.apk*** file for the app from [here](https://github.com/einergehtnochrein/ra-hardware/wiki#android-app).

Click on the downloaded file to launch the Android PK installer. It may be necessary to explicitely allow installation from APK (i.e. not from GooglePlay) and confirm that you are aware of the implications.

Before you start the Ra app for the first time, make sure the SD card you intend you use is inserted!


## Start App for the First Time
When started for the first time, open the app's settings menu (open the popup menu by pressing the three dots in the upper right corner).

The first entry allows to select the Ra device the app shall use. You will see a list of bonded devices, where you can select the checkbox next to the entry corresponding to your Ra device.

Leave the settings menu, then restart the app. If all went well, the RSSI gauge should now show a needle, and the frequency should show the default value ***405.100*** (MHz).

*NOTE: It may be required to restart the app again until the display shows the correct value. Sometimes it is necessary to disconnect and reconnect the batteries of Ra.*
