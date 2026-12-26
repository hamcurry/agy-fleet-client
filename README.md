# AGY 车队额度面板 · 成员客户端

装进 Antigravity 侧边栏的额度面板：随时查看自己的额度、整辆车的剩余和重置时间。

这里只放已签名的安装包。需要车主发给你的一次性配对码（形如 `AGYCAR-...`）才能使用。

## 下载

到 [最新版本](https://github.com/hamcurry/agy-fleet-client/releases/latest) 下载对应系统的安装包：

| 系统 | 文件 |
| --- | --- |
| Windows 10 / 11 | [AGY-Fleet-Hub-Windows.zip](https://github.com/hamcurry/agy-fleet-client/releases/latest/download/AGY-Fleet-Hub-Windows.zip) |
| macOS | [AGY-Fleet-Hub-macOS.zip](https://github.com/hamcurry/agy-fleet-client/releases/latest/download/AGY-Fleet-Hub-macOS.zip) |
| Linux / WSL / 远程服务器 | [AGY-Fleet-Hub-Linux.tar.gz](https://github.com/hamcurry/agy-fleet-client/releases/latest/download/AGY-Fleet-Hub-Linux.tar.gz) |

`SHA256SUMS.txt` 里是三个文件的 SHA-256，可以用来核对下载是否完整。

## 三步接入

1. 下载后**完整解压**，运行入口脚本，选 `[1] 安装`（会先自动校验文件签名），装完**重启一次 Antigravity**。
   - Windows：双击 `AGY Fleet Hub (Windows).cmd`
   - macOS：双击 `AGY Fleet Hub (macOS).command`
   - Linux：`bash agy-setup.sh`
2. 在 Antigravity 左侧栏点 `Plugins`，打开「AGY 家庭用量面板」。
3. 粘贴车主发给你的配对码，点「立即配对加入」。
   只用命令行的话，在对话框输入 `/family pair AGYCAR-...` 也能绑定。

装一次即可，配对后会自动更新，不用再回这里下载。

## 隐私

- 每张配对码只能激活一台电脑，激活后立即作废；第二台电脑请找车主再要一张。
- 插件会上传用量数字、电脑名、系统类型和加密处理过的账号指纹和电脑标识（只用来发现换了 Google 账号或换了电脑，还原不出原始信息），不上传对话、代码、文件路径或账号凭据。
- 统计范围包括 Antigravity 桌面端、IDE、命令行，以及 Orca、T3 Code 和 ACP 客户端。
- 切到你自己的非家庭组账号或自费 API Key 时自动不计入；同车成员之间看不到彼此的邮箱和设备。
