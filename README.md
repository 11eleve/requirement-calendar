# 需求日历

**简体中文** · [English](README.en.md)　｜　[下载最新版](https://github.com/11eleve/requirement-calendar/releases/latest) · [更新记录](https://github.com/11eleve/requirement-calendar/releases) · [反馈问题](https://github.com/11eleve/requirement-calendar/issues)

需求日历是一款适用于 Windows 和 Mac 的桌面排期工具。每条色带代表一个需求，点开就能看到阶段、时间节点、待办、文档链接和备注。

**排期推迟两天？** 拖动需求条，开发、联调和验收日期会一起移动。核对后再保存。也可以让日历助手用一句话完成调整。

日历数据保存在本机。手动排期无需 API Key，AI 助手按需开启。

![日历助手将「登录优化」整体推迟两天，左侧月历同步显示调整后的开发和验收阶段](docs/images/calendar-assistant.png)

## 下载安装

以下是 [v0.6.0](https://github.com/11eleve/requirement-calendar/releases/tag/v0.6.0) 的安装包，已包含运行环境，无需另装 Node.js 或 Python。

| 系统 | 下载 | 安装方式 |
| --- | --- | --- |
| Windows x64 | [安装程序 (.exe)](https://github.com/11eleve/requirement-calendar/releases/download/v0.6.0/RequirementCalendar-0.6.0-x64-Setup.exe) | 双击运行，按提示安装 |
| Apple Silicon Mac · macOS 15 及以上 | [磁盘映像 (.dmg)](https://github.com/11eleve/requirement-calendar/releases/download/v0.6.0/RequirementCalendar-0.6.0-macOS-arm64.dmg) | 打开后将「需求日历」拖入「应用程序」 |
| Apple Silicon Mac · macOS 15 及以上 | [安装包 (.pkg)](https://github.com/11eleve/requirement-calendar/releases/download/v0.6.0/RequirementCalendar-0.6.0-macOS-arm64.pkg) | 双击运行安装向导 |

Mac 两种安装方式任选一种，暂不支持 Intel Mac。此版本尚未经过 Developer ID 签名和 Apple 公证。若系统提示无法验证开发者，请先核实下载来源并阅读 [Apple 的说明](https://support.apple.com/zh-cn/102445)。

升级前请退出旧版。安装包校验值见 [SHA256SUMS.txt](https://github.com/11eleve/requirement-calendar/releases/download/v0.6.0/SHA256SUMS.txt)。

## 试着排一次「登录优化」

1. **划出时间。** 在月历上从周一拖到周五，输入「登录优化」。只安排一天时，单击日期即可。
2. **拆分阶段。** 周一至周三开发，周四联调，周五验收。把周五的「验收确认」加为时间节点，附上接口文档，点击「保存需求」。
3. **调整排期。** 把需求条从周一拖到周三。编辑面板会预览新日期，原定周五的验收也会移到周日。这里按自然日移动，若要避开周末，可在保存前调整。
4. **查看下一件事。** 点击年月旁的四格图标打开「需求汇总」，选择「全部需求」，按「下一节点」排序。跨月的需求也能在这里找到。

## 用对话管理排期

打开右上角 **日历助手 → 设置**，填入自己的 DeepSeek API Key，点击「保存设置」。也可以配置兼容 Messages 接口的服务。模型费用由你使用的服务商收取。

默认只允许读取。先试第一句，再按需要开启创建、修改或删除权限。

| 想做什么 | 可以这样说 | 需要的权限 |
| --- | --- | --- |
| 检查排期 | 本周哪些需求的联调和验收排在同一天？ | 读取 |
| 创建需求 | 下周一到周三安排「短信登录」，周三验收。 | 读取、创建 |
| 整体改期 | 把「登录优化」往后移两天，阶段和节点一起移动。 | 读取、修改 |

在「我的工作习惯」里写下偏好，例如「周五只做验收」。助手成功修改后会立即保存并刷新月历，可从对话结果打开需求核对。未保存的草稿或版本冲突会阻止写入。

**使用 AI 时会发送哪些信息？** 消息、工作习惯和获准读取的需求内容会发给你配置的模型服务。对话历史保存在本机。API Key 由 macOS 钥匙串或 Windows 系统加密机制保管，不写入需求备份或聊天记录。

## 备份与恢复

- **备份全部需求**　先保存编辑，再选「文件 → 导出需求 JSON…」。备份包含所有已保存的需求，不含助手设置和对话。
- **仅导出部分需求**　在「需求汇总」里搜索或筛选，再点「导出 JSON」。文件只包含列表中的需求，每项保留完整排期。
- **恢复或合并**　选择「文件 → 导入需求 JSON…」，先预览新增、更新和跳过的数量。可以跳过或更新重复 ID、全部作为新需求添加，或恢复整份备份。替换全部需求前，应用会归档原数据。

<details>
<summary>查看本机数据目录</summary>

| 系统 | 目录 |
| --- | --- |
| macOS | `~/Library/Application Support/RequirementCalendar/` |
| Windows | `%APPDATA%\RequirementCalendar\data\` |

`calendar.json` 保存当前需求，`calendar.last-good.json` 保存上一份有效记录。助手偏好和会话位于 `assistant/`。浏览器预览与桌面版的数据不会自动同步。

</details>

## 接入脚本或其他 AI

**命令行**　安装后即可使用 `reqcal` 查询需求，结果为 JSON。它以当前系统用户的权限运行，独立于助手的权限开关。创建、更新、导出和版本检查示例见 [CLI 文档](docs/CLI.md)。

```powershell
# Windows 安装后请重新打开 PowerShell
reqcal list
```

```sh
# macOS
"/Applications/需求日历.app/Contents/MacOS/reqcal" list
```

**本机 HTTP API**　默认关闭。在助手设置中开启「允许本机 API 调用」，保持应用运行。将设置中的本机地址和访问令牌分别放入环境变量 `URL` 和 `TOKEN`，即可查看当前数据版本与需求数量。

```sh
curl "$URL/v1/status" -H "Authorization: Bearer $TOKEN"
```

API 只监听 `127.0.0.1`，与助手共用操作权限。写入时需带上最新的 `If-Match: REVISION`。详见 [AI 与 API 文档](docs/AI.md)。

## 从源码运行

需要 Node.js 24.9 或更高版本。前端离线构建还需要 Python 3，构建原生 Mac 应用需要 Xcode Command Line Tools。

```sh
git clone https://github.com/11eleve/requirement-calendar.git
cd requirement-calendar
npm ci
npm run desktop
```

| 命令 | 用途 |
| --- | --- |
| `npm run dev` | 在浏览器预览日历界面 |
| `npm test` | 测试日历规则与存储 |
| `npm run test:ai` | 通过本机测试服务验证助手，无需付费密钥 |
| `npm run test:desktop` | 使用独立数据测试桌面桥接 |
| `npm run dist:win` | 在 Windows 上构建 x64 安装程序 |
| `npm run dist:mac` | 在 Mac 上构建原生应用、DMG 和 PKG |

Windows 使用 Electron，macOS 使用 Swift、AppKit 和 WKWebView。两端共用日历界面和排期逻辑。助手基于 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)。详见 [项目架构](docs/ARCHITECTURE.md)。
