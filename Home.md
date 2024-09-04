# Radiosonde Hunting with Ra
<a href="images/boxview_front.png"><img src="images/boxview_front.png" width="200" ></a>
<a href="images/top2.png"><img src="images/top2.png" width="400" ></a>

There are numerous ways to build a setup for receiving/decoding radiosondes like the ones from Vaisala or Graw. Most people use either a conventional analog FM receiver or an SDR as the front end to decoder software such as [SondeMonitor](https://www.coaa.co.uk/sondemonitor.htm), the [dxlAPRS](https://github.com/oe5hpm/dxlAPRS) software collection, or the ["Zilog Decoder"](https://github.com/rs1729/RS). 
Such setups can be made as compact and reliable as can be. Nothing is missing for a successful sonde hunt.

Yet if you have a sense of luxury, you may have this on your wishlist:

  * Compact pocket-sized battery powered setup.
  * Sensitive receiver with high dynamic range to handle weak signals while still being able to close in on sondes on the ground with no extra attenuators to the receiver frontend.
  * No cables.
  * Decode all common radiosondes without the need for a possibly bulky laptop or tablet.
  * Visualize results (flight path on a map, receive signal strength, etc) on what most people carry with them anyway: A smartphone.

This is where Ra comes into play. It offers a compact enclosure which contains a receiver with SMA connection, a microcontroller to run the decoder software, a Bluetooth LE link to connect to the smartphone, a battery compartment for two AAA NiMH cells, and a USB port for charger connection.

  * Single-channel FSK receiver for the 400-406 MHz radiosonde band, based on Analog Devices ADF7021-N.
  * LNA with a bypass mode that provides enough attenuation to handle signals up to -34 dBm.
  * TCXO reference oscillator for high frequency stability.
  * NXP LPC54114 Cortex-M4/M0+ dual core microcontroller. It runs the decoder algorithm for the sondes, plus DSP algorithms when connecting to the radio via a PDM port for analog modulation modes (AFSK).
  * Laird BL652-SC Bluetooth module with external dipole antenna for comfortable range.
  * Battery power management, including on-board charger.

The related Android app comes with these features:

  * Track one or more sondes on a map (multiple sondes use time multiplexing).
  * Local map rendering, no network connection required for flight path visualization.
  * Manages automatic download of ephemerides (Rinex data) into the Ra receiver box for Vaisala RS92 GPS position solution (requires network connection).
  * By a single screen touch can show an up-to-date landing prediction on the map (requires network connection).
  * Shows a receive signal strength gauge required for closing in on sondes with a directional antenna.



## Manufacturing Data

### First release on GitHub ("Ra2")
[Schematic of 2<sup>nd</sup> prototype run ("Ra2")](files/ra2_schematic.pdf "Ra2 Schematic PDF")<br>
[Gerber of 2<sup>nd</sup> prototype run ("Ra2")](files/ra2_gerber.zip "Ra2 Gerber Data ZIP")<br>

### Bugfix Version ("Ra2fix")
This new version "Ra2fix" incorporates the modifications that were necessary to fix issues with revision "Ra2". It should also enable an improved battery voltage measurement and an increased battery charging current. (testing still to be done)<br>
[Schematic of 3<sup>rd</sup> prototype run ("Ra2fix")](files/ra2fix_schematic.pdf "Ra2fix Schematic PDF")<br>
[Gerber of 3<sup>rd</sup> prototype run ("Ra2fix")](files/ra2fix_gerber.zip "Ra2fix Gerber Data ZIP")<br>
[Bill of Material](files/ra2fix_bom_github_excel.xlsx "Ra2fix BoM") (updated 2019-08-11:  Three components changed)<br>
[Component Placement (Top)](files/ra2fix_top.pdf "Ra2fix Placement Top")<br>
[Component Placement (Bottom)](files/ra2fix_bot.pdf "Ra2fix Placement Bottom")<br>
<br>
[Assembly Instructions (incomplete)](assembly_instructions)

## Software Installation
[Installation Instructions](app_installation) (incomplete)

## Android App

The app source code and all new APK releases are available from the [ra-app](https://github.com/einergehtnochrein/ra-app) Github repository.

APK download link for version 41.0: [App V41.0](https://github.com/einergehtnochrein/ra-app/releases/download/41.0/ra-41.0.apk) ([Release Notes](https://github.com/einergehtnochrein/ra-app/releases/tag/41.0))

### Old app releases (based on the toxic code base) below

[App V40.1](files/app/ra-40.1.zip "Ra app V40.1")<br>
> Improvement on dashboard view for low resolution screen with big fonts.<br>
> Startup a bit more reliable (BLE connection to Ra).

[App V40.0](files/app/ra-40.0.zip "Ra app V40.0")<br>
> Add support for Windsond S1 sonde.<br>
> RS41: Show firmware version and main PCB name.<br>
> Hide S-meter when spectrum is shown.<br>
> Add control button for audio monitor.<br>
**NOTE: The audio quality of the monitor function is very poor. This is mainly due to the extremely low quality of this  app! It is probably not going to be fixed before there is a new code base for this Android app.**

[App V39.1](files/app/ra-39.1.zip "Ra app V39.1")<br>
> Fix bug on Android version 6

[App V39](files/app/ra-39.zip "Ra app V39")<br>
> Add new sonde iMet-54.

[App V38](files/app/ra-38.zip "Ra app V38")<br>
> Add new sonde Vikram PS-B3.<br>
> URL for "Tawhiri" predictor now configurable in the Settings.<br><br>
  **NOTE**: The previously used predictor on "cusf.co.uk" is shutting down by the end of September 2022.<br>
  *Thanks to you guys for providing this service flawlessly for so many years!*<br>
  **sondehub.org** is kindly providing a 100% compatible replacement. Their server address is set as the default in the *Settings* page.

[App V37](files/app/ra-37.zip "Ra app V37")<br>
> Add new sonde GTH3 (select "Asia1").

[App V36](files/app/ra-36.zip "Ra app V36")<br>
> iMet-4: Improve heard list appearance.<br>
> M20: Add XDATA.<br>
> Add new sonde CF-06-AH (select "Asia1").

[App V35.1](files/app/ra-35.1.zip "Ra app V35.1")<br>
> Fix app crash due to Bluetooth permission issue on Android 12.<br>

[App V35](files/app/ra-35.zip "Ra app V35")<br>
> Jinyang/MRZ: Add missing RX list delete function.<br>
> RS92: Add raw log function.<br>
> DFM: Show EVPE in RX list.<br>
> MRZ: Update RX list layout.<br>
> MRZ: Add raw log function.<br>
> Many build system updates to address deprecated features.<br>
> Update mapsforge libraries to 0.17

[App V34](files/app/ra-34.zip "Ra app V34")<br>
> RS41: Improve XDATA display.<br>
> Fix prediction in case of broken T sensor.<br>
> Preliminary support for MRZ sonde (firmware 45.0).

[App V33](files/app/ra-33.zip "Ra app V33")<br>
> RS41: Improve XDATA display.<br>
> IMET: Log raw data.<br>
> More flexible RINEX download (URL in Settings, local GZIP deflater)

[App V32](files/app/ra-32.zip "Ra app V32")<br>
> RS41: Show number of XDATA instruments

[App V31](files/app/ra-31.zip "Ra app V31")<br>
> RS41: Show new data fields (reference area temperature, dew point, ...).<br>
> RINEX: Fix for changes in RINEX file source (bkg.bund.de)

[App V30](files/app/ra-30.zip "Ra app V30")<br>
> Meteomodem: Add support for M20 sonde.<br>

[App V29](files/app/ra-29.zip "Ra app V29")<br>
> C50: Show firmware version, sensor boom serial number, GPS interference.<br>
> Misc: Change URL for Ephemeris download.<br>
> Misc: Ephemeris/Firmware download: Use in-app progress bar instead of Android notifications.<br>
> Misc: Improve spectrum readability.<br>

[App V28.1](files/app/ra-28.1.zip "Ra app V28.1")<br>
> C50: Show status of sonde state machine<br>
> Jinyang: Add support for RSG-20A sonde.<br>
> Misc: Update for Mapsforge libraries (0.13) appears to fix issues with hillshading on some Android versions.<br>

[App V28](files/app/ra-28.zip "Ra app V28")<br>
> RS92: Warn about outdated ephemeris data when app is started. (requires firmware &ge; 37.0)<br>
> All sondes: (perhaps) improved sink rate estimation.<br>
> Map: Own GPS position: Only off/on(fast, 1s) instead of off/on(slow, 10s)/on(fast, 1s).<br>
> Map: After a (Tawhiri) prediction: Show estimated time left until landing.<br>
> Misc: Show BL652 firmware version in "About" dialog.<br>

[App V27-hotfix](files/app/ra-27-hotfix.zip "Ra app V27-hotfix")<br>
> Misc: Fix flight path prediction an Android 9.

[App V27](files/app/ra-27.zip "Ra app V27")<br>
> Meisei/RS41: Some improvements in heard list display.<br>
> Misc: Fix firmware download progress bar on Android 8 (Oreo).

[App V26](files/app/ra-26.zip "Ra app V26")<br>
> Meisei iMS-100: Show serial number (use firmware &ge; 35.1).<br>
> Misc: Notifications now also work on Android 8 (Firmware and ephemerides download should work there now).

[App V25](files/app/ra-25.zip "Ra app V25")<br>
> RS41: Show kill timer countdown.<br>
> Add support for Meisei sonde (requires firmware &ge; 35.0).<br>
> (Map) Tile size fixed to 1024

[App V24.1](files/app/ra-24.1.zip "Ra app V24.1")<br>
> Add support for multiple languages. Default is now English. Switches to German if this is selected as the Android system language.<br>

[App V24](files/app/ra-24.zip "Ra app V24")<br>
> M10: Suppress invalid GPS positions.<br>
> Spectrum view: Allow zoom-in, and adjust update rate depending on spectrum span.<br>

[App V23.1](files/app/ra-23.1.zip "Ra app V23.1")<br>
> M10: Show more parameters (ground speed, temperature).<br>
> Prediction during ascent now also shows predicted ascent path (dashed line) assuming a burst altitude of 30000m. Above 30000m the assumed burst altitude is increased in steps of 2000m.<br>
> Fix for a bug in descent rate calculation.<br>

[App V22](files/app/ra-22.zip "Ra app V22")<br>
> Add support for Meteomodem PilotSonde. Requires firmware 32.0 or higher.<br>

[App V21](files/app/ra-21.zip "Ra app V21")<br>
> Remove magnetometer test code.<br>
> Select between slow and fast GPS updates.

[App V20](files/app/ra-20.zip "Ra app V20")<br>
[App V19](files/app/ra-19.zip "Ra app V19")

> For unknown reasons my Android Studio would not let me create a signed APK this time. The only way out was to create a new signing key.
> Unfortunately, this makes the new version a different program altogether for Android. So I'm afraid you must deinstall Ra1 before the new version 19 can be installed. Settings will be lost and must be reentered.

[App V18](files/app/ra-18.zip "Ra app V18") (NOTE: Larger than previous versions due to static linking)<br>
[App V17](files/app/ra-17.zip "Ra app V17")<br>
[App V16](files/app/ra-16.zip "Ra app V16")<br>
[App V15.1](files/app/ra-15.1.zip "Ra app V15.1")

