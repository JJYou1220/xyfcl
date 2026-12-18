<div align="center">
  <img src="./icon.png" alt="JJY" width="96" />
  <h1>JJY</h1>
  <p>Windows 桌面代理客户端与 Codex 本地账号管理</p>
  <p><a href="https://github.com/JJYou1220/xyfcl/releases/latest"><b>下载最新正式版</b></a> · <a href="https://github.com/JJYou1220/xyfcl/releases">版本记录与源码</a></p>
</div>

## 安装

在 [Releases](https://github.com/JJYou1220/xyfcl/releases/latest) 的 Assets 中下载文件名以 `-windows-x64-setup.exe` 结尾的安装包。支持 Windows 10 和 11 的 x64 系统。安装后可从桌面或开始菜单打开 JJY。

- 在「配置」中添加自己的订阅。使用其他代理客户端时，请避免同时开启系统代理或虚拟网卡。
- 在「Codex」中添加本机账号、查看额度或切换账号。切换前请保存工作。
- 在「关于」中手动检查更新或开启启动检查。新版下载后会校验文件大小和 SHA-256，由用户确认安装。

## 源码与许可

每个正式版的完整对应源码均随安装包在 Releases 中提供，请下载 **JJY-v版本号-source.zip**。其中包含核心、UI 依赖、修改说明和 `xuanyuan/BUILD.md`。GitHub 自动生成的 Source code 仅包含本仓库的发布说明和资源。

JJY 基于 [FlClash](https://github.com/concord-net/FlClash)、[Concord](https://github.com/concord-net/concord) 和 [Prism UI](https://github.com/chen08209/prism_ui) 修改，保留上游版权和许可。详见 [LICENSE](./LICENSE) 和源码包中的第三方声明。随附的 Codex CLI 许可和声明位于安装目录的 `official` 文件夹中。
