# 蓝牙固件更新教程
1. 打开烧录工具。
[wch_nrf_burner.exe](https://game-1253585056.cos.ap-guangzhou.myqcloud.com/HHKB_V4/wch_nrf_burner_setup_1.2.1.1.exe) 

2. 直接通过USB连接键盘。

> * 选择配置文件，一般为<code>nRF54系列(CH554)。</code>

> * 刷新当前设备列表，并下拉选择连接的键盘。

> * 当前设备列表中<code>CMSIS-DAP - HTKB Rev.0</code> 选项。

3. 在“蓝牙固件”栏选择蓝牙核心固件，hex文件(刷入其中一个)。

> * [HHKB_V3固件](https://game-1253585056.cos.ap-guangzhou.myqcloud.com/HHKB_V3/nrf52_kbd_sign_with_sd.hex)

> * [HHKB_V4固件(增加多设备切换)](https://game-1253585056.cos.ap-guangzhou.myqcloud.com/HHKB_V4/nrf52_kbd_sign_with_sd.hex)

4. 点击烧录按钮，等待烧录完成即可。

5. 如传输出错导致更新失败，重新烧录即可。

6. 烧录完成后，在当前设备列表中查看固件版本号，确认是否刷入成功。


![刷入成功](https://github.com/z8806c/nrf52-keyboard/releases/download/untagged-fe3170baf1db0766387a/HHKB_V4.png)



# USB固件更新教程

> 警示: 出厂后一般不需要更新USB固件,非必要请勿更新USB。[USB固件](https://game-1253585056.cos.ap-guangzhou.myqcloud.com/HHKB_V3/ch554.bin)


# 故障排除



### 固件异常重置蓝牙固件。

> 参照蓝牙固件更新教程先刷入蓝牙引导文件
> [nrf52_bootloader](https://game-1253585056.cos.ap-guangzhou.myqcloud.com/HHKB_V3/nrf52_bootloader.hex)</code>(勾选擦拭蓝牙固件)。
> 再刷入蓝牙核心文件
> [HHKB_V3固件](https://game-1253585056.cos.ap-guangzhou.myqcloud.com/HHKB_V3/nrf52_kbd_sign_with_sd.hex)</code>(不勾选擦拭蓝牙固件)

### 配置工具无法识别键盘
> 必须开启客户端：[lkb-configurator-server](https://eyun.baidu.com/s/3c3X2Zmw)

### 如何判断我的设备是否支持蓝牙4.0
> 若您在使用手机。如果您的手机使用的是Android5.0及以上系统，或 iOS 7 及以上系统，或 Windows Mobile 10系统，则应当支持蓝牙4.0。

> 若您在您的计算机上使用Windows。请查看您的设备管理器，寻找“蓝牙 LE”相关字样的设备。建议使用最新版Windows以增加蓝牙使用体验。

> MacOS应该支持，但没有实体设备测试。有报告称MacOS蓝牙电量无法正常显示。