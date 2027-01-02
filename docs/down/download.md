---
hide:
  - toc # Hide toc
---

相关下载
==========

!!! info "下载固件之前，建议先查看[更新日志](../changelog.md)"

### 固件下载




=== "键盘主控固件"

    - 2026.12.31更新:

        - 新增组合键功能，支持多键同时按下触发自定义动作
        - 重构 USB 通讯机制，修复写配置超时与数据错乱
        - 其他各种已知故障及稳定性调整优化
        - 建议配合 2026.12.31 及之后的 USB 固件使用

      [如何更新键盘主控固件?](../upgrade.md#更新键盘主控固件) 

      <a href="https://down.glab.online:5550/Glab3.2/" class="button2">🌍官网下载</a>
      <a href="https://down6.glab.online:5550/Glab3.2/" class="button2">🌏官方下载（IPv6）</a>
      <a href="https://github.com/genokolar/nrf52-keyboard/releases" class="button2">🧱Github发布页</a>

=== "USB固件" 

    - 2026.12.29更新：
        - 重构 USB 通讯机制，修复写配置超时与数据错乱
        - 提升在线改键稳定性，优化固件体积
        - 建议配合 2026.12.29 及之后键盘主控固件使用

      [如何更新USB固件?](../upgrade.md#更新USB固件)

      <a href="https://down.glab.online:5550/ch554" class="button2">🌍官方下载</a>
      <a href="https://down6.glab.online:5550/ch554" class="button2">🌏官方下载（IPv6）</a>
      <a href="https://github.com/genokolar/nrf52-keyboard/releases/" class="button2">🧱Github发布页</a>

=== "2.4G接收器固件"

    - 2025.01.22更新（需同步更新键盘固件）：
        - 2.4G接收器跳频优化
        - 修正2.4G无线配置键盘时，HID下发配置出错问题
        - 当无键盘连接时，由接收器响应HID命令
        - 优化多键盘同时连接的通讯能力

      [怎么升级2.4G无线功能](../keyboard/receiver.md#_2)

      !!! tip "配置中心可在线刷写接收器"
          也可用 Chrome / Edge 打开 [Glab 键盘配置中心](https://wiki.glab.online/config/)，连接接收器并在「接收器」页开启调试接口后，直接在「烧录固件」页的在线固件目录获取官方最新版 / 历史版接收器固件并烧录。

      <a href="https://down.glab.online:5550/receiver" class="button2">🌍官方下载</a>
      <a href="https://down6.glab.online:5550/receiver" class="button2">🌏官方下载（IPv6）</a>

###  烧录&配置工具

=== "烧录工具"

    - USB固件及键盘主控固件烧录工具1.2.3.0版。
    - 操作系统仅限Winodws，且需高于Windows 7 SP1。

      <a href="https://down.glab.online:5550/wch_nrf_burner_setup_1.2.3.0_x86.exe" class="button2">🌍32位官网下载</a>
      <a href="https://down.glab.online:5550/wch_nrf_burner_setup_1.2.3.0_x64.exe" class="button2">🌍64位官网下载</a>
      <a href="https://down6.glab.online:5550/wch_nrf_burner_setup_1.2.3.0_x86.exe" class="button2">🌏32位官网下载（IPv6）</a>
      <a href="https://down6.glab.online:5550/wch_nrf_burner_setup_1.2.3.0_x64.exe" class="button2">🌏64位官网下载（IPv6）</a><br>

=== "配置工具"

    - 新版推荐使用 **[Glab 键盘配置中心](https://wiki.glab.online/config/)**（网页版，支持 WebHID 的浏览器打开即用，无需下载本地服务端）
    - 支持 8 层键位、组合键、宏录制、系统设置、键盘控制、2.4G 接收器管理、USB 在线烧录与[键盘测试](https://wiki.glab.online/config/#keytest)
    - **2024年11月11日及之后**固件支持 USB / 蓝牙免服务端 WebHID 配置，**2025年1月11日及之后**固件支持 2.4G 桥接配置

      <a href="https://wiki.glab.online/config/" class="button2">🌍打开 Glab 键盘配置中心</a>
      <a href="https://wiki.glab.online/config/#keytest" class="button2">⌨️在线键盘测试</a>

    - 以下为旧版本地服务端 1.0.7.0（仅供不支持 WebHID 的老固件或离线 USB 基础配置备用；支持 Windows/Linux/macOS）：

      <a href="https://down.glab.online:5550/lkb-configurator" class="button2">🌍旧服务端下载</a>
      <a href="https://down6.glab.online:5550/lkb-configurator" class="button2">🌏旧服务端（IPv6）</a>
      <a href="https://github.com/Lotlab/lkb-configurator/releases" class="button2">🧱旧版Github发布页</a>

### 开源文件

=== "定位板文件"

    - 各个键盘的定位板图纸，可用于自己定制定位板或外壳

      <a href="https://down.glab.online:5550/dxf" class="button2">🌍官方下载</a>
      <a href="https://down6.glab.online:5550/dxf" class="button2">🌍官方下载（IPv6）</a>
      <a href="https://pan.quark.cn/s/1d8c704f258b" class="button2">🗂️夸克网盘下载</a>

=== "键盘外壳图纸"

    - 部分键盘的3D外壳图纸，可用于3D打印外壳或CNC铝合金外壳

      <a href="https://down.glab.online:5550/3d" class="button2">🌍官方下载</a>
      <a href="https://down6.glab.online:5550/3d" class="button2">🌍官方下载（IPv6）</a>
      <a href="https://pan.quark.cn/s/681369b5421e" class="button2">🗂️夸克网盘下载</a>

=== "GT PAD 开源文件" 

    - 定位板制造文件、外壳3D图纸等硬件开源文件
    - 定位板与外壳 Rev.A与Rev.B通用 


      <a href="https://pan.quark.cn/s/06f954c7961b" class="button2">🗂️夸克网盘下载</a>

=== "GT Volta9 开源文件" 

    - 定位板制造文件、外壳3D图纸等硬件开源文件

      <a href="https://pan.quark.cn/s/1083e26f2c6f" class="button2">🗂️夸克网盘下载</a>

