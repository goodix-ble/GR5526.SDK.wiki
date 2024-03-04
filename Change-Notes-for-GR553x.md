## [v1.0.2](https://github.com/goodix-ble/GR5526.SDK/releases/tag/v1.0.2)

1. GR5526 Official SDK v1.0.2, Released By Goodix


### [v1.0.2_patch_1](https://github.com/goodix-ble/GR5526.SDK/releases/tag/v1.0.2_patch_1)

- add feature(s) based on v1.0.2:
1. 支持外部Flash空间作为DFU/OTA缓存空间, ref: [To support external flash as image cache space for DFU/OTA](https://github.com/goodix-ble/GR5526.SDK/issues/1)

- fix bug(s) based on v1.0.2:
1. Lvgl831 watchdemo 工程不能进入低功耗模式, ref: [Lvgl831 Watch Demo Project can not enter low-power mode](https://github.com/goodix-ble/GR5526.SDK/issues/2)
2. QFN68封装使用外部晶振运行FreeRTOS模板工程时,晶振无法成功起振, ref: [When using external crystal to run FreeRTOS template project, Clock cannot start oscillation for QFN68 CHIP](https://github.com/goodix-ble/GR5526.SDK/issues/3)
3. 当使用app_rtc作为日历驱动时, 偶发时间突变, ref: [when using app_rtc to drive calendar, sometimes time mutation occurs for any chip]((https://github.com/goodix-ble/GR5526.SDK/issues/4) 