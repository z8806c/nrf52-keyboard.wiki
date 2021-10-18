# 蓝牙固件更新教程（[全部工具下载](https://github.com/z8806c/nrf52-keyboard/tree/master/tool)）
1. 打开烧录工具。
[wch_nrf_burner.exe](https://raw.githubusercontent.com/z8806c/nrf52-keyboard/master/tool/wch_nrf_burner_setup_1.2.1.1.exe)

2. 直接通过USB连接键盘。

> * 选择配置文件，一般为<code>nRF54系列(CH554)。</code>

> * 刷新当前设备列表，并下拉选择连接的键盘。

> * 当前设备列表中<code>CMSIS-DAP - HTKB Rev.0</code> 选项。

3. 在“蓝牙固件”栏选择蓝牙核心固件，hex文件(刷入其中一个)。

> * [HHKB_V3固件](https://raw.githubusercontent.com/z8806c/nrf52-keyboard/master/tool/HHKB_V3/nrf52_kbd_sign_with_sd.hex)

> * [HHKB_V4固件(增加多设备切换)](https://raw.githubusercontent.com/z8806c/nrf52-keyboard/master/tool/HHKB_V4/nrf52_kbd_sign_with_sd.hex)

4. 点击烧录按钮，等待烧录完成即可。

5. 如传输出错导致更新失败，重新烧录即可。

6. 烧录完成后，在当前设备列表中查看固件版本号，确认是否刷入成功。


![刷入成功](https://github.com/z8806c/nrf52-keyboard/releases/download/untagged-fe3170baf1db0766387a/HHKB_V4.png)



# USB固件更新教程

> 警示: 出厂后一般不需要更新USB固件,非必要请勿更新USB。

> [WCHISPTool_Setup工具](https://raw.githubusercontent.com/z8806c/nrf52-keyboard/master/tool/WCHISPTool_Setup.exe)

> [USB固件](https://raw.githubusercontent.com/z8806c/nrf52-keyboard/master/tool/HHKB_V4/ch554.bin)

# 故障排除

#### 键盘不明原因异常。
> 尝试关闭打开开关一次。

#### 固件异常可烧录完整固件。

> 参照蓝牙固件更新教程先刷入蓝牙引导文件
> [nrf52_bootloader](https://raw.githubusercontent.com/z8806c/nrf52-keyboard/master/tool/HHKB_V3/nrf52_bootloader.hex)  </code>(勾选擦拭蓝牙固件)。

> 再刷入蓝牙核心文件
> [HHKB_V3固件](https://raw.githubusercontent.com/z8806c/nrf52-keyboard/master/tool/HHKB_V3/nrf52_kbd_sign_with_sd.hex)   </code>(不勾选擦拭蓝牙固件)

#### 配置工具无法识别键盘
> 必须开启客户端：[lkb-configurator-server](https://eyun.baidu.com/s/3c3X2Zmw)

#### 更新按键配置后所有按键失效
> 尝试将按键配置还原为默认按键配置。

#### 指示灯忽然亮起变为白色，然后迅速变成蓝色
> 这是蓝牙信号不好的原因

#### 按下CapsLock后，指示灯也会亮起
> 这是正常现象。按下CapsLock后，灯的状态改变了，所有的灯都会亮起5秒，这也就包括了指示灯。

#### Windows 下出现“驱动程序错误”
* 在Windows的设备管理器中删除这个设备，或取消这个设备的绑定
* 重启你的电脑
* 清空键盘绑定信息
* 在电脑上尝试重新连接

#### 如何改善蓝牙连接稳定性
* 蓝牙的信号可能受到多方面因素的影响。你可以尝试以下方法来改善蓝牙信号：
* 将键盘和主机尽可能的靠近
* 降低2.4GHZ的WiFi的发射功率
* 减少空间内其他WiFi和蓝牙设备的存在
* 不要触摸蓝牙模块的天线位置
* 将蓝牙接收器的天线从桌子下方移动到桌子上方
* 更换蓝牙接收器





