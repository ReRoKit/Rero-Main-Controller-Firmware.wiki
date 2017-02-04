This is the open source firmware for the rero main controller. For advance user who prefers to program the rero in C language, API in this open source firmware can be used.

This firmware is written in C language and must be compiled with XC32 Compiler from Microchip Technology. It's also recommended to develop the firmware in MPLAB X IDE. This firmware is tested and compiled with MPLAB X IDE v3.05 and XC32 v1.34. Newer version might have some problems.

To upload the firmware to the rero main controller, please use the rero Firmware Updater comes together with rero Software and [follow these instructions](https://docs.google.com/document/d/1T93rtP9iE-PwQWT9Ujg8BUMwxZQiM7c19K269k45rQw/edit?usp=sharing).

Please contact support@rero.io if there is any issue.

Software needed:
* MPLAB X IDE - http://www.microchip.com/pagehandler/en-us/family/mplabx/
* XC32 C Compiler v1.34 - http://ww1.microchip.com/downloads/en/DeviceDoc/xc32-v1.34-full-install-windows-installer.exe
* rero Software - http://rero.io/download

### API for Main Controller:

* [LED Control](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/2.-API:-Main-Controller#led-control)
* [vTaskDelay](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/2.-API:-Main-Controller#function-vtaskdelay)

### Common API for G15 and Sensor:

* [eEMPing](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/4.-API:-External-Module-Common-Function#function-eemping)
* [eEMGetModel](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/4.-API:-External-Module-Common-Function#function-eemgetmodel)
* [eEMSetId](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/4.-API:-External-Module-Common-Function#function-eemsetid)
* [eEMSetAction](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/4.-API:-External-Module-Common-Function#function-eemsetaction)
* [eEMFactoryReset](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/4.-API:-External-Module-Common-Function#function-eemfactoryreset)

### API for G15 Servo Motor:

* [eG15GetPosition](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/5.-API:-G15-Function#function-eg15getposition)
* [eG15SetPosition](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/5.-API:-G15-Function#function-eg15setposition)
* [eG15SetSpeed](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/5.-API:-G15-Function#function-eg15setspeed)
* [eG15SetPositionSpeed](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/5.-API:-G15-Function#function-eg15setpositionspeed)
* [eG15SetLed](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/5.-API:-G15-Function#function-eg15setled)
* [eG15SetTorque](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/5.-API:-G15-Function#function-eg15settorque)
* [eG15SetTorqueLed](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/5.-API:-G15-Function#function-eg15settorqueled)
* [eG15GetAngleLimit](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/5.-API:-G15-Function#function-eg15getanglelimit)
* [eG15SetAngleLimit](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/5.-API:-G15-Function#function-eg15setanglelimit)
* [eG15SetTorqueLimit](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/5.-API:-G15-Function#function-eg15settorquelimit)
* [eG15ResetRegister](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/5.-API:-G15-Function#function-eg15resetregister)

### API for Sensor:

* [eSensorSetLed](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-esensorsetled)
* [eHeadSetLed](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-eheadsetled)
* [eHeadSetRed](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-eheadsetred)
* [eHeadSetGreen](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-eheadsetgreen)
* [eHeadSetBlue](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-eheadsetblue)
* [eHeadGetIrValue](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-eheadgetirvalue)
* [eHeadGetMicValue](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-eheadgetmicvalue)
* [eInfraredSensorGetValue](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-einfraredsensorgetvalue)
* [eUltrasonicSensorGetValue](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-eultrasonicsensorgetvalue)
* [eTactileSensorGetValue](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-etactilesensorgetvalue)
* [eLineSensorGetAnalog](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-elinesensorgetanalog)
* [eLineSensorGetDigital](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-elinesensorgetdigital)
* [eLineSensorGetDarkLight](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-elinesensorgetdarklight)
* [eLineSensorSetDarkLight](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-elinesensorsetdarklight)
* [eLineSensorSetAutoCal](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-elinesensorsetautocal)
* [eColourSensorGetRgb](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-ecoloursensorgetrgb)
* [eColourSensorGetBrightness](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-ecoloursensorgetbrightness)
* [eColourSensorGetAmbient](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-ecoloursensorgetambient)
* [eColourSensorGetColour](https://github.com/ReRoKit/Rero-Main-Controller-Firmware/wiki/6.-API:-Sensor-Function#function-ecoloursensorgetcolour)

