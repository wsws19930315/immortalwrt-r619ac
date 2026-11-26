# ImmortalWrt for P&W R619AC 128M（竞斗云 2.0）

用 GitHub Actions + **官方 ImageBuilder** 生成 R619AC 128M NAND 的 ImmortalWrt 固件，插件在编译前自己勾选。

- 机型：P&W R619AC 128M NAND（官方 profile `p2w_r619ac-128m`）
- 默认版本：ImmortalWrt **25.12.2**（官方最新稳定版，包管理器是 apk）
- 用的是官方编好的内核和软件包，所以以后在路由器上用「软件包」页面在线装官方插件也能直接装上
- 一次编译大约 10 分钟

## 怎么编译 / 选插件

1. 打开本仓库 **Actions** → 左侧「编译 R619AC 128M ImmortalWrt」→ 右侧 **Run workflow**
2. 在弹出的表单里：
   - 填版本号（默认 25.12.2）和默认 LAN 地址（默认 192.168.2.1）
   - 勾选想要的插件
   - 「额外包」里可以写任何官方源里的包名，空格分隔，例如 `luci-app-frpc luci-app-nlbwmon`；包名前加 `-` 表示去掉，例如 `-luci-app-cpufreq`
3. 点绿色 **Run workflow**，等跑完，到 **Releases** 下载固件

每个 `luci-app-xxx` 的中文语言包会自动加上，不用手写。

### 长期默认包

想每次都带上的包写在 [`packages.txt`](packages.txt) 里（一行一个，`#` 是注释）。表单勾选的会在它基础上追加。

### 可勾选的插件

| 选项 | 包 |
| --- | --- |
| PassWall | luci-app-passwall |
| OpenClash | luci-app-openclash |
| HomeProxy | luci-app-homeproxy |
| AdGuard Home | luci-app-adguardhome |
| SmartDNS | luci-app-smartdns |
| DDNS | luci-app-ddns + 腾讯 DNSPod（含 v3 接口）+ Cloudflare 脚本 |
| Samba4 | luci-app-samba4 |
| UPnP | luci-app-upnp |
| WOL | luci-app-wol |
| ttyd | luci-app-ttyd |
| ZeroTier | luci-app-zerotier |
| Tailscale | luci-app-tailscale-community |
| DiskMan | luci-app-diskman |
| Argon 主题 | luci-theme-argon + luci-app-argon-config |

想找其他包名：<https://downloads.immortalwrt.org/releases/25.12.2/packages/arm_cortex-a7_neon-vfpv4/luci/>

> PassWall、OpenClash、HomeProxy 都是代理插件，建议只选一个。同时装会互相抢 DNS / 防火墙规则，内存也吃紧。

## 刷机（务必先看）

**Release 里有两个文件：**

- `*-squashfs-factory.ubi`：在引导（OpBoot / Breed）的网页里刷
- `*-squashfs-sysupgrade.bin`：路由器**已经是官方 OpenWrt / ImmortalWrt** 时，在 LuCI「系统 → 备份/升级」里升级

**从 Lean / 第三方 OpenWrt 切过来时，不要直接用 sysupgrade.bin 在旧系统里升级。** 老的 Lean 固件分区和官方不一样，直接升级很可能变砖。推荐流程（128M 机型，已刷 OpBoot）：

1. 在旧系统里 **备份配置**（系统 → 备份/升级 → 生成备份），另外把 PPPoE 账号、DDNS、PassWall 节点等抄下来。新固件**不会保留旧配置**，备份只用来参考，不要直接恢复到新系统。
2. 电脑网线接路由器 LAN 口，电脑设置静态 IP `192.168.1.2/24`
3. 断电，按住 Reset 再通电，几秒后松开，进入 OpBoot（浏览器打开 `http://192.168.1.1`）
4. 在 OpBoot 里上传本仓库的 `*-squashfs-factory.ubi`，等待写入完成自动重启，**中途不要断电**
5. 电脑改回自动获取 IP，浏览器打开你设置的 LAN 地址（默认 `http://192.168.2.1`），用户名 `root`，默认没有密码，进去后马上设置密码
6. 以后升级：直接在 LuCI 里上传新的 `sysupgrade.bin` 即可，可以保留配置

不确定路由器里是不是 OpBoot、或者是 64M 版本的，先别刷，64M 和 128M 镜像不能混用。

参考：OpenWrt 官方设备支持提交 [openwrt/openwrt#3691](https://github.com/openwrt/openwrt/pull/3691)；社区 OpBoot 刷 factory.ubi 流程 [seiyatao/R619AC-OPENWRT](https://github.com/seiyatao/R619AC-OPENWRT)。

## 文件说明

- `.github/workflows/build.yml`：编译表单和流程
- `scripts/build.sh`：下载 ImageBuilder、组合包列表、生成固件
- `packages.txt`：每次都带的默认包
- `files/`（可选）：放进去的文件会原样打包进固件根目录，比如自定义配置。**不要放密码**，仓库是公开的
