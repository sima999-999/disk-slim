# 磁盘瘦身助手 · DiskSlim

一个 Windows 上找重复文件、清理大文件的绿色小工具。单个 exe 约 11 MB，**免安装、不联网、不写注册表、不上传任何文件**。

适用于 Windows 10 / 11（64 位）。

![重复文件扫描结果](https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/QV6Nbd5ZhobGPAx2y8jci3CAnyg)

![大文件列表](https://media.doubao.com/space/api/box/stream/download/all_by_mount_point/BnDebb3CBon6WVxy2S1cElvynUe)

## 它能做什么

- **重复文件查重**：不靠文件名，三级比对 —— 先比大小 → 再比首 64 KB 指纹 → 最后逐字节比完整内容。同名但内容不同的文件不会被误判。
- **智能勾选**：每组至少保留一份，可指定保留最早 / 最新 / 路径最短 / 文件名最短的那份。
- **默认走回收站**：删错可以还原；永久删除必须二次确认，确认框默认按钮是"否"。
- **大文件页**：一键列出 ≥ 50 MB 的前 300 个大文件，专治"空间去哪了"。
- **按类型筛选**：图片 / 视频 / 音频 / 文档 / 压缩包，或全部类型。
- **扫描报告**：结果可导出 CSV，删之前先留个清单。
- **系统目录不碰**：默认跳过 Windows、Program Files、回收站、System Volume Information。

## 安全设计（v1.0.3 起）

这一版专门为"防手滑"加了三道闸：

1. **同组不许全删**：一组副本全部被勾选时，程序自动取消该组勾选并提示，避免把该内容的最后一份也删掉。
2. **不碰盘根和系统目录**：`C:\`、`D:\`、Windows、Program Files 不能作为扫描起点，选择时直接拦截；扫描列表里混进来的也会自动跳过。
3. **不跟随符号链接 / 目录联接**：同一个文件不会因为别名被算成两份，也不会顺着联接跳进别的盘。

## 下载

两种方式，内容一样，任选其一。

**方式一 · 国内直接打开（推荐）**

下载页：<https://4mpgbv73chumy.doubao.link/app/app_17kk4z0fb16>

**方式二 · GitHub Releases**

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| [DiskSlim-portable.zip](https://github.com/sima999-999/disk-slim/releases/latest/download/DiskSlim-portable.zip) | 11.6 MB | **推荐**。绿色版，解压到任意目录，双击 `磁盘瘦身助手.exe` 即可 |
| [DiskSlim-single.exe](https://github.com/sima999-999/disk-slim/releases/latest/download/DiskSlim-single.exe) | 11.3 MB | 单文件版，方便发微信 / 放 U 盘；首次启动要自解压，会比绿色版慢几秒 |

历史版本见 [Releases](https://github.com/sima999-999/disk-slim/releases)。

### 校验文件完整性

先看是不是原版，再运行：

```powershell
Get-FileHash .\DiskSlim-portable.zip -Algorithm SHA256
```

与 [SHA256SUMS.txt](https://github.com/sima999-999/disk-slim/releases/latest/download/SHA256SUMS.txt) 对照，一致即为原版。

## 使用方法

1. **选目录**：点"添加文件夹"，一般选桌面、下载、文档、图片，或某个数据盘里的文件夹。可以加多个。
2. **开始扫描**：设定最小文件大小（默认 1 MB）、文件类型，点"开始扫描"。
3. **勾选删除**：点表格里的 ☐ 勾选，或直接点"智能勾选"让它每组自动保留一份；再点"删除（回收站）"。

确认没问题后清空回收站，空间才算真正释放。

## 常见问题

**运行时提示"未知发布者"？**
exe 已用个人自签名证书签名（签名者：司马萧强，带 DigiCert 时间戳）。因为不是 CA 签发的商业证书，没装过这张证书的电脑仍会提示。点"更多信息 → 仍要运行"即可；想彻底消除提示只能购买商业代码签名证书。

**杀毒软件报毒？**
PyInstaller 打的单文件包带自解压壳，个别安全软件会误报。添加信任即可，也可以优先用绿色版压缩包。

**会不会把文件删错？**
默认走回收站；永久删除有二次确认；同组文件不允许全删；系统目录不进入扫描。删之前建议先导出 CSV 核对路径。

**会联网或上传文件吗？**
不会。程序没有任何网络代码，也不写注册表，删掉文件夹即为卸载。

## 系统要求

- Windows 10 / 11，64 位
- 无需安装 Python 或任何运行库

## 从源码构建

源码在 `源码/` 目录，只有一个 `磁盘瘦身助手.py`（Python 3.13 + tkinter）。

```powershell
pip install pyinstaller
cd 源码
pyinstaller --noconfirm --onefile --windowed --name "磁盘瘦身助手" `
  --icon app.ico --manifest app.manifest --version-file version.txt `
  磁盘瘦身助手.py
```

## 许可与免责

个人开发者的免费工具，可自由下载、个人及单位内部使用，**请勿去除署名后二次分发或售卖**。

软件按"现状"提供，删除操作请自行确认文件重要性；建议首次使用先在回收站模式下试用，确认无误后再清空回收站。

作者：**司马萧强**