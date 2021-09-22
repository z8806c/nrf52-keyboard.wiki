# 固件更新教程
<ol>

<li>打开烧录工具</li>

[wch_nrf_burner.exe](https://raw.githubusercontent.com/z8806c/nrf52-keyboard/master/tool/wch_nrf_burner_setup_1.2.1.1.exe)
<li>直接通过USB连接键盘。<ul>
<li>选择配置文件，一般为<code>nRF54系列(CH554)</code></li>
<li>刷新当前设备列表，并下拉选择连接的键盘。</li>
<li>选择设备列表中<code>CMSIS-DAP - HTKB Rev.0</code> 选项。</li>
<li>设置选项默认即可。</li>
</ul>

</li>
<li>在“蓝牙固件”栏选择你第2步下载的蓝牙核心固件或蓝牙完整固件</li>
<li>点击烧录按钮，等待烧录完成即可。</li>
<li>如传输出错导致更新失败，重新刷新即可。</li>
</ol>

# 固件下载