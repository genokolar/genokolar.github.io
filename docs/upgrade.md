
固件更新教程
=====================

概述
---------------

您可能需要升级固件来获得新功能或者修复已有的BUG，请通过访问 [相关下载](down/download.md) 下载固件。

此系列键盘的固件分为 键盘主控固件 和 USB固件。

- 键盘主控固件 是无线SoC(nRF52810/nRF52811/nRF52832)的固件，主要实现键盘主体功能与蓝牙、2.4G无线通讯。
- USB固件 是刷入USB MCU(CH552/CH554)的固件，主要实现USB通讯、USB调试刷机。
- USB 固件自 **2024-11-11** 版本起支持免工具 USB WebHID 改键；**2026.12.29** 版本进一步重构了 USB 通讯机制、修复写配置超时与数据错乱。一般情况下非必要不随意刷 USB 固件，但若使用 2026.12.31 及之后的主控新功能或遇到 USB 在线改键超时/异常，建议配套升级到 2026.12.29 及之后 USB 固件（升级方法见本页「更新USB固件」）。

键盘固件分为 键盘主控核心固件 和 键盘主控完整固件

- 键盘主控核心固件 指Application核心程序，这部分是程序的主体，只需要更新核心固件即可升级键盘功能。
- 键盘主控完整固件包括：键盘主控核心固件、Bootloader、SD协议栈。
- Bootloader 可实现DFU功能，现在已经不是必备功能。
- SD协议栈 指Nordic提供的nRF52系列芯片的协议栈，以实现蓝牙通讯。不同SDK版本固件的协议栈版本是不同的。

如何选择升级方式？

- **网页在线烧录（跨平台推荐）**：在电脑版 Chrome / Edge 中打开 [Glab 键盘配置中心「烧录固件」页](https://wiki.glab.online/config/#flash)，通过 USB 数据线直连键盘并授权板载烧录接口（CMSIS-DAP），即可选择自动匹配的在线固件点「下载并载入」（或切到「本地 .hex 文件」载入自己下载的 `.hex`），核对芯片型号后点击「开始烧录」。页面会在烧录前自动核对目标芯片，型号不一致时阻止烧录。
    - 配置中心网页烧录通过板载 SWD / CMSIS-DAP 直接写入 Flash，只支持 USB 连接（蓝牙与 2.4G 无线不能烧录）。
    - 刷写「键盘主控核心固件」时**不要勾选**「整片擦除后再烧录（含芯片配置区）」，否则可能清掉 Bootloader 与协议栈导致键盘无法启动；整片擦除仅按固件发布说明要求或救砖时使用。
    - 烧录期间不要关闭浏览器、刷新页面或拔插 USB 线。若意外中断，重新用 USB 连接后再次进入烧录页烧录即可。
- 如果只需要更新功能，也可使用 Windows 烧录工具线刷更新键盘主控核心固件（见下方「线刷方式」）。
- 跨 SDK 版本更新（如 SDK15.3 升到 SDK17.1），只能通过更新键盘主控完整固件的方式来完成（务必按发布说明处理是否整片擦除，不要混刷 SDK15.3 与 SDK17.1 的核心固件）。
- 不支持线刷的老版本 PCB，只能采用 DFU 方式更新固件 或 使用 Jlink 等调试工具进行更新（此方式自行学习）。
- 无浏览器烧录条件时，升级完整固件也可使用 Windows `wch_nrf_burner` 烧录工具或 CMSIS-DAP 刷机包来完成。

<span id="更新键盘主控固件">更新键盘主控固件</span>
---------------

#### 线刷方式

!!! tip "仅新的硬件支持`线刷`，部分PCB可能需要你更新USB固件以启用此功能。 [如何确认PCB支持线刷？](faq.md#如何确认PCB支持线刷)"

    
=== "文字说明"

    1. 下载LotKB专属 [烧录工具](down/download.md#_3)，并安装。
    2. 下载键盘对应的 `键盘主控核心固件` 或 `键盘主控完整固件` [🌍蓝牙固件下载地址](https://down.glab.online:5550/Glab3.2/)
    3. 打开烧录工具`wch_nrf_burner.exe`。
    4. 直接通过USB连接键盘。
        - 选择配置文件，一般为`nRF52系列(CH552)`
        - 刷新当前设备列表，并下拉选择连接的键盘。
        - 选择设备列表中`Lotlab Configurator` 或 `CMSIS-DAP` 选项。
    5. 在“蓝牙固件”栏选择你第2步下载的键盘主控核心固件或键盘主控完整固件
    6. 点击烧录按钮，等待烧录完成即可。
    7. 如传输出错导致更新失败，重新刷新即可。
    8. 刷写时只能接入一个USB设备，多余的键盘或2.4G接收器请先拔出。

=== "在线更新固件"

    1. 烧录前插好目标设备：键盘用 USB 数据线直连电脑；2.4G 接收器通过自身的 USB-A 接口直接插入电脑 USB 口（无需数据线）。给 2.4G 接收器刷固件需先在「接收器」页点「开启调试接口」，进入「烧录固件」页后顶部显示「烧录目标：2.4G 接收器」，在线固件目录会自动切换为接收器官方固件（最新版自动匹配，也可选择历史版本），下载载入后即可烧录；也可切到「本地 .hex 文件」选择本地固件。
    2. 在线固件会按当前设备自动匹配：键盘按型号 / 硬件版本 / 芯片匹配；接收器（含桥接模式）固定匹配接收器官方固件，点「下载并载入」；本地固件切到「本地 .hex 文件」选择或拖入。
    3. 进入烧录页会自动通过 DAP 识别芯片型号并显示在右侧；未识别成功时点「识别芯片型号」。
    4. 核对右侧芯片型号和容量，提示目标不匹配或芯片型号不一致时不要烧录，按提示切换键盘或改选匹配的固件。
    5. 校验通过后点「开始烧录」，确认弹窗会以文字列出键盘名称、硬件版本、芯片型号，以及当前与待烧固件的版本和编译日期，核对后确定烧录。

    <video id="video" width="360px" height="auto" controls="controls" preload="none" poster="https://wiki.glab.online/img/videoicon.png">
      <source id="mp4" src="https://down.glab.online:5550/Glab-Key-Studio-Fireware.mp4" type="video/mp4">
      您的浏览器不支持播放此视频
    </video>
    
=== "演示视频（旧）"

    <video id="video" width="360px" height="auto" controls="controls" preload="none" poster="https://wiki.glab.online/img/videoicon.png">
      <source id="mp4" src="https://down.glab.online:5550/wch_nrf_burner.mp4" type="video/mp4">
      您的浏览器不支持播放此视频
    </video>

    !!! tip
        由于烧录工具已经更新，此视频只做为烧录演示。

    !!! warning "警告"     
        刷写`键盘主控核心固件`时，请勿勾选"擦除蓝牙芯片"，勾选会导致Bootloader、SD协议栈丢失，键盘不可用
    
        刷写`键盘主控完整固件`时, 可勾选"擦除蓝牙芯片"
    
        当前键盘主控固件在逐步更新到SDK17.1，请勿将nRF SDK15.3的固件与nRF SDK17.1的固件混刷
    
        跨SDK版本升级(如从SDK15版本升级到SDK17版本)，一定先刷完整固件，刷的时候建议勾选“擦除蓝牙芯片”

#### CMSIS-DAP烧录 （即将丢弃）


!!! tip "硬件损坏的可能性极小，99%的问题都可以通过刷写完整固件修复"

CMSIS-DAP烧录工具包自带键盘主控完整固件，适合快速刷写完整固件 或 用于修复键盘。

=== "文字说明"
    （仅Windows）

    1. 下载CMSIS-DAP烧录工具 [🌍官方地址下载](https://down.glab.online:5550/Glab3.2)

    2. 下载后解压，双击运行其中的`#开始烧录.bat`文件

    3. 将键盘接入电脑，输入`L`选择`显示烧录器列表`功能，如果正常显示烧录器可进行下一步

    4. 输入对应的数字，选择烧录对应的键盘固件功能，等待完成即可

    如果第3步中无法正常显示烧录器，那么可能是您接入电脑不正确，USB未更新到新版本或者键盘并不支持板载调试器功能。

    5. 刷写时只能接入一个USB设备，多余的键盘或2.4G接收器请先拔出。

=== "视频演示"

    <video id="video" width="360px" height="auto" controls="controls" preload="none" poster="https://wiki.glab.online/img/videoicon.png">
    <source id="mp4" src="https://down.glab.online:5550/CMSIS-DAP.mp4" type="video/mp4">
    您的浏览器不支持播放此视频
    </video>

#### DFU升级方式 （即将丢弃）

!!! tip "提示"
    - 老版PCB仅支持DFU升级方式。新版PCB`线刷`和DFU方式均支持
    - DFU升级，请下载ZIP格式的蓝牙DFU升级包，且不要解压
    - DFU升级方式预计会逐步淘汰

=== "文字说明"

    1. 使用手机安装并打开 nRF Connect 程序
        - 可以到[🌍官方下载页面](https://www.nordicsemi.com/Software-and-tools/Development-Tools/nRF-Connect-for-mobile)或者应用商店搜索下载。
        - [🌍本站下载：4.26版本](https://down.glab.online:5550/nRF.Connect.4.26.0.apk)
    2. 使键盘进入DFU模式（参见 [如何进入DFU模式](faq.md#如何进入DFU模式)）
    3. 点击nRF Connect右上角的Scan扫描蓝牙设备，找到`DFUTarg`标识的蓝牙设备
    4. 点击蓝牙设备旁CONNECT按钮，等待连接成功
    5. 点击右上角的DFU按钮，选择第一个Distribution packet(ZIP)，然后选择下载的蓝牙DFU升级包（ZIP格式）
    6. 等待升级进度100%即可

    如果您刷入了错误的程序而无法进入DFU模式，请 [强制进入DFU](faq.md#如何进入DFU模式) 然后更新。

=== "图文PDF" 

    1. [怎么升级键盘主控固件(android)](pdf/怎么升级蓝牙主控固件-android–GT系列蓝牙双模键盘官网.pdf)  
    2. [怎么升级蓝牙主控固件(iOS)](pdf/怎么升级蓝牙主控固件-iOS–GT系列蓝牙双模键盘官网.pdf)

=== "演示视频"

    <video id="video" width="360px" height="auto" controls="controls" preload="none" poster="https://wiki.glab.online/img/videoicon.png">
       <source id="mp4" src="https://down.glab.online:5550//DFU升级演示.mp4" type="video/mp4">
       您的浏览器不支持播放此视频
    </video>


<span id="更新USB固件">更新USB固件</span>
-----------

!!! danger "警示: 出厂后一般不需要更新USB固件,非必要请勿更新USB；刷写过程中请勿拔插数据线"
!!! tip "USB固件版本说明：2024-11-11 版本支持免工具 USB WebHID 改键；2026.12.29 版本重构 USB 通讯机制，提升在线写配置稳定性（建议配合 2026.12.31 及之后键盘主控固件）。"


=== "文字说明"

    1. 下载 LotKB 专属烧录工具 `wch_nrf_burner`（1.2.3.0 版，见 [相关下载 - 烧录工具](down/download.md#_3)），并安装。
    2. 下载最新的USB固件 [🌍USB固件下载地址](https://down.glab.online:5550/ch554/)
    3. 打开烧录工具`wch_nrf_burner.exe`。
    4. 如已经刷入2020年8月16日后的USB固件：
        - 直接通过USB连接键盘。刷新当前设备列表，并下拉选择连接的键盘。
        - 选择设备列表中`Lotlab Configurator`选项。
    5. 如USB固件较老，无法自动进入USB ISP刷写模式：
        - 需要参考 [如何进入USB刷写模式](faq.md#如何进入USB刷写模式) 手动使键盘进入USB ISP刷写模式
        - 刷新当前设备列表，并下拉选择连接的键盘。
        - 选择设备列表中`USB ISP 设备`选项。
    6. 在“USB固件”栏选择你下载的USB新版固件。
    7. 点击烧录按钮，等待烧录完成即可。
    8. 刷写时只能接入一个USB设备，多余的键盘或2.4G接收器请先拔出。

    上述方法只支持Windows,若你在使用Linux，则可以使用三方的[🌍WCHISP](https://github.com/rgwan/librech551)来更新。

=== "升级演示视频"

    <video id="video" width="360px" height="auto" controls="controls" preload="none" poster="https://wiki.glab.online/img/videoicon.png">
      <source id="mp4" src="https://down.glab.online:5550/wch_nrf_burner.mp4" type="video/mp4">
      您的浏览器不支持播放此视频
    </video>

    !!! tip
        由于烧录工具已经更新，此视频只做为烧录演示。

<span id="更新2.4G接收器固件">更新2.4G接收器固件</span>
-----------

接收器长期插在电脑USB口上，为避免为键盘刷机时误刷入接收器，接收器默认是不能刷写USB固件和主控固件的。

=== "文字说明"

    接收器刷写功能已整合到 **[Glab 键盘配置中心](https://wiki.glab.online/config/)** 的「接收器」页与「烧录固件」页。原独立「接收器控制面板」（`/2.4G/`）已停止维护，不建议继续使用。刷写时只能接入一个目标 USB 设备，多余的键盘或其他接收器请先拔出。

    **升级接收器主控（nRF52810）固件：**

    1. 将接收器单独插入电脑 USB 口，用支持 WebHID 的浏览器（如电脑版 Chrome / Edge）打开 [Glab 键盘配置中心](https://wiki.glab.online/config/)，点「连接键盘」在弹窗中选择并授权接收器。
    2. 进入左侧「接收器」页，点击 <kbd>开启调试接口</kbd>（若提示确认请点击确认），接收器会重新连接并在系统中开启 CMSIS-DAP 接口，页面顶部出现「调试刷机接口已开启」提示。
    3. 如连接状态未自动恢复，重新在配置中心连接该接收器，然后进入「烧录固件」页。
    4. 「烧录固件」页会自动切换到**接收器官方固件目录**（页面顶部显示「烧录目标：2.4G 接收器」）：首项自动匹配最新版，展开下拉可选择 History 历史版本，点击 <kbd>下载并载入</kbd> 获取；如需离线烧录，也可切到 <kbd>本地 .hex 文件</kbd> 选择或拖入已下载好的**接收器固件**（`.hex` 或 `.txt`）。
    5. 核对页面识别的目标芯片为 nRF52810、校验通过后，点击 <kbd>开始烧录</kbd> 并确认。烧录期间不要拔插 USB 或刷新页面。
    6. 烧录完成后，回到「接收器」页点击 <kbd>关闭调试接口</kbd>（或直接重新拔插接收器），恢复默认禁止刷写状态，以免日后给键盘刷机时误刷接收器。

!!! info "桥接模式与在线固件目录"

    - 接收器正通过 2.4G 连接键盘时（桥接模式），「烧录固件」页仍固定提供**接收器官方固件**，并在页面顶部显示橙色横幅「桥接模式：本次烧录的是 2.4G 接收器固件，不是键盘固件」；烧录确认弹窗也会再次提示。

    - 桥接只转发键盘配置命令，无法通过桥接烧录键盘主控。要给键盘刷固件，请用 USB 数据线直连键盘。

    **升级接收器 USB（CH552）固件：**

    在「接收器」页点击 <kbd>进入 USB 升级模式</kbd>，让 CH552 进入 USB ISP 模式；随后使用 Windows 专用烧录工具，参照上方「更新USB固件」的方法刷入接收器对应的 USB 固件并恢复。注意：配置中心网页烧录功能只刷写 nRF52 主控固件，不能直接完成 CH552 USB 固件写入。

=== "视频演示"

    <video id="video" width="640px" height="auto" controls="controls" preload="none" poster="../img/videoicon_640.png">
    <source id="mp4" src="https://down.glab.online:5550/Glab-Key-Studio-Receiver.mp4" type="video/mp4">
    您的浏览器不支持播放此视频
    </video>
