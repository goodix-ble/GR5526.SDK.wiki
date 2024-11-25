## [v1.0.3](https://github.com/goodix-ble/GR5526.SDK/releases/tag/v1.0.3)
> GR5526 Official SDK v1.0.3, Released By Goodix

### 1. System

1. Optimized pwr_mgmt_ultra_sleep implementation.
2. Resolved firmware upgrade failures during encryption and signature verification.
3. Resolved exceptions caused by .sct files in encrypted scenarios.
4. Resolved application start failures caused by occupied crystal oscillator pins.
5. Improved the slow clock calibration strategy.
6. Upgraded the version of IAR IDE (V9.40.1 and later versions required).

### 2. Peripheral

1. Fixed bugs for the LVGL example project.
2. Added the LVGL 831 watch demo project.
3. Optimized the I2C and ADC drivers.
4. Disabled unused peripheral clocks to reduce power consumption.
5. Added the X-Flash ID read API.
6. Resolved app_rtc driver time hopping.
7. Resolved the exception that ITM printing did not work.
8. Optimized the timing of Flash instructions used in QSPI memory mapped mode.

### 3. Bluetooth

1. Fixed the disconnection issues in Bluetooth LE multi-connection scenarios in sleep status.
2. Resolved possible memory leak in extended advertising scenarios.
3. Resolved Bluetooth LE TX/RX exceptions in certain scenarios.
4. Optimized the MAC address de-duplication algorithm.


### v1.0.3_patch_1

- change(s) based on v1.0.3:

|  NO. |   Notes  |   Ref   |
| ---- | ---- | ---- |
|   1  |  Feat  |   [Support 4-Bytes Address NorFlash for QSPI Driver](https://github.com/goodix-ble/GR5526.SDK/issues/16)   |
|   2  |   Bug  |   [Lvgl cannot draw 360° ARC if rotating any degree when drawing arc](https://github.com/goodix-ble/GR5526.SDK/issues/17)   |
|   3  |   Feat |   [To support external flash as image cache space for DFU/OTA (for SDK v1.0.3)](https://github.com/goodix-ble/GR5526.SDK/issues/18) |
|   4  |   Bug  |  [the sawtooth issue happen when drawing arc to some angles with gpu-lvgl](https://github.com/goodix-ble/GR5526.SDK/issues/19) |
|   5  |   Bug  |  [When the BLE stack is turned on but ADV is turned off, the system leaks electricity after a period of sleep](https://github.com/goodix-ble/GR5526.SDK/issues/21) |
|   6  |   Bug  |  [Optimize the sdk lib to remove the debug info](https://github.com/goodix-ble/GR5526.SDK/issues/23) |

***


## [v1.0.2](https://github.com/goodix-ble/GR5526.SDK/releases/tag/v1.0.2)

1. GR5526 Official SDK v1.0.2, Released By Goodix


### [v1.0.2_patch_1](https://github.com/goodix-ble/GR5526.SDK/releases/tag/v1.0.2_patch_1)

- change(s) based on v1.0.2:

|  NO.    |  Desc    |   Notes   |   Ref   |
| ---- | ---- | ---- | ---- |
|   1   |   Support external flash as image cache space for DFU/OTA   |  Feat    |   [To support external flash as image cache space for DFU/OTA](https://github.com/goodix-ble/GR5526.SDK/issues/1)   |
|   2   |   Lvgl831 watchdemo can not enter low-power mode  |   Bug   |   [Lvgl831 Watch Demo Project can not enter low-power mode](https://github.com/goodix-ble/GR5526.SDK/issues/2)   |
|   3   |   Clock cannot start oscillation for QFN68 CHIP   |   Bug   |   [When using external crystal to run FreeRTOS template project, Clock cannot start oscillation for QFN68 CHIP](https://github.com/goodix-ble/GR5526.SDK/issues/3)   |
|   4   |   Fix issue that time mutation occurs for app_rtc   |   Bug   |  [when using app_rtc to drive calendar, sometimes time mutation occurs for any chip](https://github.com/goodix-ble/GR5526.SDK/issues/4)    |
