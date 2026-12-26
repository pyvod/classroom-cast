# 班级投屏 v3.9.2 · 科大讯飞 86 英寸教学一体机使用指南

[下载一体机安装包](https://github.com/pyvod/classroom-cast/releases/download/v3.9.2/classroom-cast_3.9.2-1_amd64.deb)　[查看发布说明](https://github.com/pyvod/classroom-cast/releases/tag/v3.9.2)

## 硬件兼容性

同样是 86 英寸的科大讯飞一体机，不同批次可能使用不同的显卡和无线网卡。请先核对系统架构，再按需要的投屏方式检查显卡与无线网卡。

| 项目 | 已适配的配置 | 使用说明 |
| --- | --- | --- |
| 教学大屏 | 科大讯飞 86 英寸国产教学一体机 | 以 1920 × 1080 桌面、触控操作为主要场景。其他型号需现场验证 |
| 操作系统 | 统信 UOS 20 桌面版，X11，amd64，glibc ≥ 2.28 | 支持 Debian 格式安装包。ARM64、龙芯 LoongArch 等架构需单独构建 |
| 处理器 | 兆芯开先 KX-U6780A，x86-64 | amd64 是软件包架构名，适用于该款兆芯处理器 |
| 显卡 A | 兆芯 ZX-E C960，PCI `1d17:3a04` | 自动选择 `zx`，H.264 优先通过 VAAPI 硬解 |
| 显卡 B | 风华二号 Fantasy II-M，PCI `1ec8:9810` | 自动选择 `fh2m` 和 BGRA 输出，VP8 使用软解 |
| 显卡驱动 | 原厂 UOS 显卡驱动，支持 VAAPI 和 DRM 渲染节点 | 硬解不可用时尝试软件解码。不同处理器的流畅度会有差异 |
| 无线网卡 | Realtek RTL8822CE，PCI `10ec:c822` | 随包并发驱动可以让教室热点与安卓 Wi-Fi Direct 共用一块网卡 |
| 并发驱动内核 | `4.19.0-amd64-desktop` | 自动换驱动还需原厂模块、匹配的内核头文件和 ABI 校验通过。其他内核或网卡优先检测已有并发接口 |
| 网络与声音 | NetworkManager、Avahi、PulseAudio、可用扬声器 | AirPlay 发现需要组播可达。热点模式请打开一体机 Wi-Fi，校园网络可使用有线上联 |

在一体机终端查看本机信息，`lspci` 由 `pciutils` 提供。

```bash
dpkg --print-architecture
uname -r
lscpu | grep -Ei 'model name|型号名称'
lspci -nn | grep -Ei 'VGA|Display|3D|Network|Wireless'
iw dev
```

**安卓有两种连接方式。** 系统自带的「无线投屏」需要手机支持 Miracast，大屏需要支持 AP 和 P2P 并发。安卓客户端使用 WebRTC，手机和一体机网络互通即可，不依赖上述并发驱动。

## 安装或升级

1. 选择空闲时间，先退出已打开的班级投屏。保留原安装包和重要课件备份。需要自动换驱动时，请使用有线网络，并断开一体机正在使用的 Wi-Fi 和热点。
2. 将 [DEB 安装包](https://github.com/pyvod/classroom-cast/releases/download/v3.9.2/classroom-cast_3.9.2-1_amd64.deb) 和 [SHA256SUMS](https://github.com/pyvod/classroom-cast/releases/download/v3.9.2/SHA256SUMS) 保存到同一目录，在该目录打开终端。
3. 运行校验命令，看到 `OK` 后执行安装。确认 APT 的依赖清单，并按提示完成安装。

```bash
sha256sum -c SHA256SUMS
sudo apt install ./classroom-cast_3.9.2-1_amd64.deb
```

包内提供 Python 3.11、Python 离线依赖、定制投屏引擎、FFmpeg、GStreamer GI 描述文件及安卓接收组件。**缺少的系统库需要通过 UOS 软件源、本地镜像或已有缓存补齐。** 安装器会在一体机上编译 Python 字节码，检查 Qt 和音视频插件，并配置桌面用户的设备权限、热点和接收器。

4. 安装完成后，注销并重新登录桌面。使用普通桌面账号从应用菜单打开 **班级投屏**，避免用 sudo 启动图形界面。
5. 新装设备默认使用本地投屏。升级沿用已有设备配置。若曾配置专用中继，请核对该地址是否仍适合当前网络。

## 课堂使用

| 设备 | 操作 |
| --- | --- |
| iPhone、iPad | 连接一体机热点或同一可互访网络，确认大屏苹果投屏已开启，在控制中心打开「屏幕镜像」，选择对应大屏 |
| 支持 Miracast 的安卓手机 | 在大屏点「安卓投屏」，等待出现设备名，再打开手机的「无线投屏」或「多屏互动」 |
| 其他安卓手机 | 扫大屏二维码，展开「连接帮助与客户端下载」，下载内置的安卓客户端 1.2.8 |
| Windows 电脑 | 用 Edge 或 Chrome 打开大屏显示的投屏地址，点「屏幕共享」→「开始投屏」，选择窗口或整个屏幕。共享声音取决于浏览器和共享对象 |
| 照片、课件和实物展台 | 扫码打开投屏网页，按页面提示上传文件、开启摄像头或遥控课件。WPS 翻页需一体机已安装 WPS 并打开相应课件 |

浏览器共享屏幕和摄像头需要相应权限及可信 HTTPS 环境。遇到本地证书提示时，先向学校管理员核实证书来源。部分手机浏览器缺少屏幕共享接口，可使用上表对应的手机镜像方式。

投屏时点右下角「工具」展开批注或返回桌面。「收起」会保留画面和笔迹。下课时在发送端停止投屏，再退出大屏程序。

## 安卓检测和故障处理

安装器先检测主网卡和独立接口 `zzp2p0`。已有可用接口时复用当前驱动。需要切换时，仅对匹配的 RTL8822CE 进行模块与内核校验，确认无线网络空闲后再备份、加载、复检。检测会临时启动接收器，等待就绪并检查退出后的资源清理。

```bash
cat /opt/classroom-cast/miracast-install.log
```

| 结果 | 含义与处理 |
| --- | --- |
| `ANDROID_READY` | 接收器已通过就绪及退出检查。请用实际手机继续验证发现、画面、声音、停止和重连 |
| `ANDROID_PENDING` | 根据日志检查无线开关、连接占用、网卡型号及内核头文件。硬件不匹配时可改用安卓客户端 |
| `ANDROID_ROLLED_BACK` | 本次切换失败，脚本已恢复备份。请检查日志后再试 |
| `ANDROID_ROLLBACK_FAILED` | 请交由设备管理员按日志里的备份路径检查网卡和系统配置 |

排除原因后，退出投屏并断开无线连接，在一体机本地执行以下命令重新检测。它会按上述条件尝试安装驱动，结果显示在终端。

```bash
sudo /opt/classroom-cast/miracast/setup.sh
```

- **依赖安装失败**　检查 UOS 软件源是否对应当前系统版本，查看 `/opt/classroom-cast/install.log`，补齐缺项后再运行安装命令。
- **苹果设备搜不到大屏**　确认热点或同网段互访正常，检查 AP 隔离、mDNS 组播及 Avahi 服务。网页通常使用 TCP 8080 和 8443，AirPlay 发现使用 UDP 5353，接收服务使用 TCP 7000 等端口。
- **安卓能搜索但连接失败**　确认手机支持 Miracast，检查热点是否正被其他应用占用。仅支持 Google Cast 的手机可用安卓客户端。
- **反馈兼容性问题**　请提供系统版本、内核、显卡和网卡 PCI ID、手机型号、投屏方式及复现步骤。提交前请移除日志中的班级名称、地址和凭据。[提交问题](https://github.com/pyvod/classroom-cast/issues)

## 验证范围与组件

本版复用已在两类显卡设备上部署的接收组件。发布前已核对安装包、定制引擎、安卓播放器和工具条文件，完成本地功能测试及模拟换驱动回滚。全新 UOS 镜像安装、现场声画和不同手机的互联效果仍需按实际设备验收。

本项目由社区维护。科大讯飞及其他厂商名称用于标明适配设备。第三方组件按各自许可分发。定制 UxPlay 1.73.7 的源码随包安装在 `/opt/classroom-cast/uxplay-libs/uxplay-src.tar.gz`。[MiracleCast 与 RTL8822CE 相关源码及补丁](https://github.com/pyvod/classroom-cast/releases/download/v3.9.2/miracast-rtl8822ce-sources.tar.gz)
