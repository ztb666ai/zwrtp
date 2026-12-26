# ZWRT-Build

基于 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的 **ZX279133 / **ZX279132 光猫编译仓库**。

这里不含任何上游源码，只放「怎么编」和「编哪些插件」。构建时实时拉取上游，打上本仓库的配置，产出可直接刷机的 ImmortalWrt 固件。

---

## 这是什么

一个给特定机型（暂时 F7005MV3）旁路由的构建仓库：

- ip地址为自动获得DHCP包含IPV6
- docker插件
- 需要ext4格式化u盘来跑docker的数据 挂载在/opt


## 致谢

- 源码与补丁：[fxfall/ZWRT](https://github.com/fxfall/ZWRT)
- 上游基线：[ImmortalWrt](https://github.com/immortalwrt/immortalwrt) / [OpenWrt](https://github.com/openwrt/openwrt)
- 主题：[luci-theme-vantage](https://github.com/anothaDev/luci-theme-vantage)
- 主题：[luci-theme-maofan](https://github.com/huladabang/luci-theme-maofan)

各组件版权归原作者所有，遵循各自的许可证。

---

<sub>本仓库仅存放构建配置。固件按「原样」提供，不对任何设备损坏、数据丢失或法律风险负责。</sub>
