## [v1.0.3](https://github.com/goodix-ble/GR5526.SDK/releases/tag/v1.0.3)
> GR5526 Official SDK v1.0.3, Released By Goodix

-   系统相关
    -   解决加密验签情况下固件升级失败的异常
    -   优化sct文件导致加密场景下的异常
    -   优化晶振引脚被占用导致的应用不能启动的异常
    -   优化慢速时钟校准策略

-   外设相关
    -   优化Lvgl 示例工程的系列Bug
    -   增加 Lvgl 831 Watch Demo工程
    -   优化I2C、ADC外设驱动
    -   关闭未使用的外设时钟, 降低功耗
    -   增加x-flash ID读取接口
    -   修复 app_rtc 驱动时间跳变的异常
    -   解决ITM打印无效的问题
    -   优化QSPI 内存映射模式下使用的Flash指令时序

-   蓝牙相关
    -   优化休眠情况下BLE多连接易断连的问题
    -   优化扩展广播下可能的内存泄露
    -   优化BLE Tx Rx某些情况下的异常
    -   MAC地址算法优化


### [v1.0.3_patch]

- change(s) based on v1.0.3:

|  NO.    |  Desc    |   Notes   |   Ref   |
| ---- | ---- | ---- | ---- |
|   1   |   增加外部Flash支持4字节指令访问的驱动   |  Feat    |   [Support 4-Bytes Address NorFlash for QSPI Driver](https://github.com/goodix-ble/GR5526.SDK/issues/16)   |
|   2   |   解决旋转任意角度后Lvgl无法绘制360度圆弧异常  |   Bug   |   [Lvgl cannot draw 360° ARC if rotating any degree when drawing arc](https://github.com/goodix-ble/GR5526.SDK/issues/17)   |
|   3   |   支持外部Flash空间作为DFU/OTA缓存空间   |   Feat    |   [To support external flash as image cache space for DFU/OTA (for SDK v1.0.3)](https://github.com/goodix-ble/GR5526.SDK/issues/18)    |


***


## [v1.0.2](https://github.com/goodix-ble/GR5526.SDK/releases/tag/v1.0.2)

1. GR5526 Official SDK v1.0.2, Released By Goodix


### [v1.0.2_patch_1](https://github.com/goodix-ble/GR5526.SDK/releases/tag/v1.0.2_patch_1)

- change(s) based on v1.0.2:

|  NO.    |  Desc    |   Notes   |   Ref   |
| ---- | ---- | ---- | ---- |
|   1   |   支持外部Flash空间作为DFU/OTA缓存空间   |  Feat    |   [To support external flash as image cache space for DFU/OTA](https://github.com/goodix-ble/GR5526.SDK/issues/1)   |
|   2   |   Lvgl831 watchdemo 工程不能进入低功耗模式   |   Bug   |   [Lvgl831 Watch Demo Project can not enter low-power mode](https://github.com/goodix-ble/GR5526.SDK/issues/2)   |
|   3   |   QFN68封装使用外部晶振运行FreeRTOS模板工程时,晶振无法成功起振   |   Bug   |   [When using external crystal to run FreeRTOS template project, Clock cannot start oscillation for QFN68 CHIP](https://github.com/goodix-ble/GR5526.SDK/issues/3)   |
|   4   |   当使用app_rtc作为日历驱动时, 偶发时间突变   |   Bug   |  [when using app_rtc to drive calendar, sometimes time mutation occurs for any chip](https://github.com/goodix-ble/GR5526.SDK/issues/4)    |
