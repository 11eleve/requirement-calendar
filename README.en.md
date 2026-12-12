# Requirement Calendar

[简体中文](README.md) · **English**　｜　[Latest download](https://github.com/11eleve/requirement-calendar/releases/latest) · [Release notes](https://github.com/11eleve/requirement-calendar/releases) · [Report an issue](https://github.com/11eleve/requirement-calendar/issues)

Plan development, integration and acceptance testing on a monthly calendar for Windows and Mac. Each feature has its own bar. Open it to find the development and testing schedule, milestones, checklist, links and notes.

**Running two days late?** Drag the bar to move every phase and milestone together. Review the new dates before saving, or ask the optional AI assistant to make the change for you.

The calendar stores your data locally and works without an API key. The app interface is in Simplified Chinese. This guide includes the labels you'll see on screen.

![The assistant moves the login improvement two days later. The calendar shows the updated development and acceptance testing dates.](docs/images/calendar-assistant.png)

## Install

The [v0.6.0 installers](https://github.com/11eleve/requirement-calendar/releases/tag/v0.6.0) include the runtime. You can use the app without installing Node.js or Python.

| Platform | Download | Installation |
| --- | --- | --- |
| Windows x64 | [Installer (.exe)](https://github.com/11eleve/requirement-calendar/releases/download/v0.6.0/RequirementCalendar-0.6.0-x64-Setup.exe) | Run the installer and follow the prompts. |
| Apple silicon · macOS 15 or later | [Disk image (.dmg)](https://github.com/11eleve/requirement-calendar/releases/download/v0.6.0/RequirementCalendar-0.6.0-macOS-arm64.dmg) | Open the disk image and drag 需求日历 to Applications. |
| Apple silicon · macOS 15 or later | [Installer (.pkg)](https://github.com/11eleve/requirement-calendar/releases/download/v0.6.0/RequirementCalendar-0.6.0-macOS-arm64.pkg) | Run the installer and follow the prompts. |

Choose either Mac download. Intel Macs are unsupported. The Mac packages lack Developer ID signing and Apple notarization. If macOS can't verify the developer, check the download source and review [Apple's guidance](https://support.apple.com/en-us/102445).

Quit the app before upgrading. [Check the installer SHA-256 hashes](https://github.com/11eleve/requirement-calendar/releases/download/v0.6.0/SHA256SUMS.txt).

## Schedule your first feature

1. **Pick a date range.** Drag from Monday to Friday and name the feature “Login improvements”. For a single day, click a date.
2. **Add phases.** Plan development for Monday through Wednesday, integration for Thursday and acceptance testing for Friday. Add a Friday sign-off milestone under **时间节点**, link the API spec and click **保存需求** (Save).
3. **Try moving it.** Drag the bar from Monday to Wednesday. The editor previews the new dates. Friday's sign-off moves to Sunday because the shift counts calendar days. Adjust the dates before saving if you want to skip the weekend.
4. **Find the next deadline.** Click the grid icon beside the month to open **需求汇总** (Summary). Select **全部需求** (All requirements) and sort by **按下一节点** (Next milestone) to see what's coming up across months.

## Use the AI assistant

Open **日历助手 → 设置** (Assistant → Settings) in the top right. Enter your DeepSeek API key and click **保存设置** (Save settings). You can also configure a provider that supports the Messages API. Your provider bills you for model usage.

The assistant starts with read access only. Try the first prompt, then enable create, update or delete permissions individually as needed.

| Task | Example prompt | Permissions |
| --- | --- | --- |
| Check for conflicts | Which features have integration and acceptance testing on the same day this week? | Read |
| Schedule a feature | Schedule “SMS login” for Monday through Wednesday next week, with acceptance testing on Wednesday. | Read, create |
| Reschedule | Move “Login improvements” two days later, including all phases and milestones. | Read, update |

Add preferences under **我的工作习惯** (Work habits), such as “Keep Fridays for acceptance testing.” Successful changes save immediately and refresh the calendar. Open the item from the chat result to check it. Unsaved drafts and revision conflicts block writes.

**What goes to the model provider?** Your messages, work preferences and the calendar details you allow the assistant to read. The app stores chat history locally and protects the API key with macOS Keychain or Windows system encryption. The key stays out of requirement backups and chat history.

## Back up and restore

- **Back up all requirements.** Save your edits, then choose **文件 → 导出需求 JSON…** (File → Export requirements). This includes all saved requirements. Assistant settings and conversations are separate.
- **Export a subset.** Search or filter in **需求汇总** (Summary), then click **导出 JSON** (Export JSON). The file contains the full schedule for each listed item and excludes items outside the results.
- **Restore or merge.** Choose **文件 → 导入需求 JSON…** (File → Import requirements). Preview the counts before confirming. You can skip or update matching IDs, add everything as new items, or replace all requirements. The app archives the existing data before a full replacement.

<details>
<summary>Local data locations</summary>

| Platform | Directory |
| --- | --- |
| macOS | `~/Library/Application Support/RequirementCalendar/` |
| Windows | `%APPDATA%\RequirementCalendar\data\` |

`calendar.json` holds the current schedule. `calendar.last-good.json` holds the previous valid copy. Assistant preferences and conversations live in `assistant/`. The browser preview and desktop app use separate stores and do not sync.

</details>

## Connect scripts or other AI tools

**Command line** — Run `reqcal` to get a JSON response. The CLI runs with your local user permissions, independently of the assistant's permission switches. The [CLI guide](docs/CLI.md) (Chinese) covers creating, updating and exporting requirements and checking revisions.

```powershell
# Windows — reopen PowerShell after installation
reqcal list
```

```sh
# macOS
"/Applications/需求日历.app/Contents/MacOS/reqcal" list
```

**Local HTTP API** — The API is off by default. Enable **允许本机 API 调用** in Assistant settings and leave the app running. Set the environment variables `URL` and `TOKEN` to the local address and access token shown there. Run the following command to get the current revision and requirement count.

```sh
curl "$URL/v1/status" -H "Authorization: Bearer $TOKEN"
```

The API listens on `127.0.0.1` and shares the assistant's permissions. Include the latest revision in the `If-Match: REVISION` header when writing. See the [AI and API reference](docs/AI.md) (Chinese).

## Run from source

Use Node.js 24.9 or later. Offline frontend builds also require Python 3. Native Mac builds require Xcode Command Line Tools.

```sh
git clone https://github.com/11eleve/requirement-calendar.git
cd requirement-calendar
npm ci
npm run desktop
```

| Command | Purpose |
| --- | --- |
| `npm run dev` | Preview the calendar UI in a browser |
| `npm test` | Test scheduling rules and storage |
| `npm run test:ai` | Test the assistant against a local server without a paid API key |
| `npm run test:desktop` | Test the desktop bridge with isolated data |
| `npm run dist:win` | Build the x64 installer on Windows |
| `npm run dist:mac` | Build the native app, DMG and PKG on macOS |

Windows uses Electron. macOS uses Swift, AppKit and WKWebView. Both share the calendar UI and scheduling logic. The assistant uses [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness). See the [architecture guide](docs/ARCHITECTURE.md) (Chinese).
