# 蓝牙固件更新教程
<ol>

<li>打开烧录工具</ul>

[wch_nrf_burner.exe](https://github.com/z8806c/nrf52-keyboard/releases/download/untagged-2bf4127f3da974243161/wch_nrf_burner_setup_1.2.1.1.exe)
<li>直接通过USB连接键盘。<ul>

<li>选择配置文件，一般为<code>nRF54系列(CH554)</code></li>
<li>刷新当前设备列表，并下拉选择连接的键盘。</li>
<li>当前设备列表中<code>CMSIS-DAP - HTKB Rev.0</code> 选项。</li>


</ul>
</li>

<li>在“蓝牙固件”栏选择蓝牙核心固件，hex文件
<ul>

<li>

[HHKB_V3固件](https://github.com/z8806c/nrf52-keyboard/releases/download/untagged-5b0a87ba98dc27621158/nrf52_kbd_sign_with_sd.hex)</li>

<li>

[HHKB_V4固件(增加多设备切换)](https://github.com/z8806c/nrf52-keyboard/releases/download/untagged-aa9689d787373f7ecf62/nrf52_kbd_sign_with_sd.hex)</li>

</ul>
</li>

<li>点击烧录按钮，等待烧录完成即可。</li>
<li>如传输出错导致更新失败，重新烧录即可。</li>
<li>烧录完成后，在当前设备列表中查看固件版本号，确认是否刷入成功。</li>


![刷入成功](https://github.com/z8806c/nrf52-keyboard/releases/download/untagged-fe3170baf1db0766387a/HHKB_V4.png)

</ol>


# USB固件更新教程
<li>警示: 出厂后一般不需要更新USB固件,非必要请勿更新USB</li>

# 故障排除

<ol>
<li>固件异常可尝试刷入出厂固件</li>

<ul>
<li>参照蓝牙固件更新教程先刷入蓝牙引导文件

[nrf52_bootloader](https://github.com/z8806c/nrf52-keyboard/releases/download/untagged-5b0a87ba98dc27621158/nrf52_bootloader.hex)</code>(勾选擦拭蓝牙固件)</li>

<li>再刷入蓝牙核心文件

[HHKB_V3固件](https://github.com/z8806c/nrf52-keyboard/releases/download/untagged-5b0a87ba98dc27621158/nrf52_kbd_sign_with_sd.hex)</code>(不勾选擦拭蓝牙固件)</li>

</ul>
</li>
<ul>

</ol>
