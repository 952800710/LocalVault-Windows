# LocalVault Windows

**本地加密的个人知识库 · Windows · v2.3.9 · [MIT](LICENSE)**

**[下载 v2.3.9 完整源码包 · ZIP · 565 KB](https://raw.githubusercontent.com/952800710/LocalVault-Windows/f52224b691e8678ee6c46e09da1a9825489511fe/LocalVault-Windows-2.3.9-MIT-source.zip)**　[从源码构建](#从源码构建)　[数据与测试](#数据与测试)

LocalVault keeps notes, screenshots, documents and account details in an encrypted local vault. Search on your PC, review OCR results and choose which memories an AI assistant can read over MCP.

把截图拖进桌面收纳盒，LocalVault 会保存原件，尝试提取文字并生成 Markdown。下次想找某份资料时，可以搜文件名、正文、账号或卡号后四位。需要让 AI 了解一件事时，你可以在记忆中心选择本次允许读取的内容。

## 源码与文档

当前版本以 ZIP 形式发布。下载后解压，进入 `LocalVault-Windows` 目录即可查看全部 110 个文件。要运行 Windows 应用，请使用包内的脚本编译。

| 包内路径 | 内容 |
| --- | --- |
| `source/` | 桌面应用、MCP 服务、构建脚本和第三方依赖 |
| `tests/` 和 `tools/` | 测试、打包与校验工具 |
| `MCP.md` | 接入、授权和调用示例 |
| `DEVELOPMENT.md` | 开发记录、构建与测试方法 |
| `SECURITY.md` | 安全说明与隐私边界 |

可在下载目录用 PowerShell 核对压缩包的 SHA-256。

~~~powershell
Get-FileHash .\LocalVault-Windows-2.3.9-MIT-source.zip -Algorithm SHA256
~~~

预期值为 `37012B010CC42DAC0C208244512CE87968E5142E9ED0C2C863F3FD96D8F8F273`。

## 日常使用

- **收集**　把文件拖进悬浮窗，或新建图文笔记。导入完成后可在详情中核对原件和生成的 Markdown。
- **查找**　按 Ctrl+K 快速查找。识别出的卡号和账号要对照原件复核。
- **记忆**　MCP 默认关闭。启用后，记忆检索仍需要在桌面端确认。配置和操作见包内的 `MCP.md`。
- **锁定**　关闭主窗口仍可使用悬浮窗。离开前请保存输入并按 Ctrl+L。

## 从源码构建

推荐使用 Windows 11 x64、PowerShell 7 和 .NET Framework 4.8，系统需有 WPF、Windows ML 和 Windows OCR 组件。在解压后的 `LocalVault-Windows` 目录中执行以下命令。

~~~powershell
pwsh -NoProfile -File .\source\prepare-ocr.ps1
if ($LASTEXITCODE -ne 0) { throw 'OCR setup failed' }
pwsh -NoProfile -File .\source\build.ps1
if ($LASTEXITCODE -ne 0) { throw 'Build failed' }
~~~

首次构建需下载两份 PP-OCRv5 模型。准备脚本按固定 SHA-256 校验模型，缓存有效时可离线构建。模型来源与许可见 `source/ocrModels/NOTICE.txt`，Excel 依赖及其许可见 `source/excelLib/`。

构建完成后运行 `source\LocalVault.exe`。同目录下的 `LocalVault.Mcp.exe` 由客户端启动。使用根目录的可选 Codex 接入工具时，请将两个程序一起复制到解压后的 `LocalVault-Windows` 目录，并确保 PATH 中有 Python 3.11 或更高版本。运行该工具会尝试添加本机客户端配置。

## 数据与测试

同一 Windows 用户下的不同版本会访问同一份本机资料库。测试请使用独立的 Windows 账户和虚构数据。迁移前创建完整加密备份并保留主密码。复制可执行文件不会迁移资料，单独复制索引文件也不会带走原件。

在已准备好模型且安装 Python mcp 包的交互式 Windows 环境中，可运行以下测试。Office 样例另外需要 openpyxl 和 python-docx。

~~~powershell
pwsh -NoProfile -File .\tests\run-smoke.ps1
~~~

如需打包或核验构建产物，请阅读包内的 `DEVELOPMENT.md`。公开仓库不包含本机发行包或私人资料。

## 参与开发

提交问题时，请写明 Windows 版本、程序版本、复现步骤和预期结果。使用虚构数据，移除真实姓名、账号、凭据、个人截图和备份。涉及安全的问题请先阅读包内的 `SECURITY.md`。

## 许可证

LocalVault 的项目代码使用 [MIT 许可证](LICENSE)。第三方组件保留各自的许可声明。详见源码包中 `source/excelLib/` 和 `source/ocrModels/` 目录下的许可文件。
