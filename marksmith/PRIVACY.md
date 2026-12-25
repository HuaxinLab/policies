# Privacy Policy / 隐私政策

Last updated: 2026-12-25

## English

Marksmith is a local-first browser extension for bookmark management, tab sessions, and new tab navigation.

### 1. Data Storage
- All bookmarks, tags, visit statistics, tab sessions, settings, and API keys are stored locally in your browser (`chrome.storage.local` / `chrome.storage.sync` if you enable sync).
- Marksmith does **not** operate any developer-owned backend server, does **not** collect analytics or telemetry, and does **not** sell or share your personal data.

### 2. Third-Party Requests (User-Initiated Only)
External network requests are only made when you explicitly enable or trigger a feature:
- **AI Features (BYOK)**: When you configure your own API key and send a chat or tagging request, the selected bookmark titles/URLs and your prompt are sent directly from your browser to the LLM provider you chose (e.g., OpenAI, DeepSeek, Kimi, Zhipu, MiniMax, Gemini, or your custom endpoint).
- **Dead-Link Detection**: Requests optional host permission on demand and sends HTTP HEAD/GET requests directly from your browser to the bookmarked URLs you choose to check.
- **New Tab Optional Widgets**: If enabled, fetches remote wallpaper (`bing.img.run` / `picsum.photos`), daily quote (`v1.hitokoto.cn`), or local weather (`api.open-meteo.com`, using browser geolocation only when permitted).

### 3. Permissions
- `bookmarks`: Read, organize, search, and manage your browser bookmarks.
- `storage` / `unlimitedStorage`: Save local settings, caches, visit counts, and tab session snapshots.
- `tabs` / `history` / `favicon`: Save/restore tab sessions, display recent history in New Tab, and render site icons.
- `sidePanel` / `contextMenus`: Provide the side panel interface and right-click quick actions.
- `optional_host_permissions`: Requested only when running dead-link checks or connecting to custom LLM endpoints.

### 4. Contact
If you have questions about this policy, please contact HuaxinLab via https://github.com/HuaxinLab/policies/issues.

---

## 中文

Marksmith 是一款本地优先的浏览器书签管理、标签页会话与新标签页导航扩展。

### 1. 数据存储
- 您的所有书签、标签、访问统计、标签页会话、配置与 API Key 均仅保存在本地浏览器（`chrome.storage.local`，如开启同步则使用浏览器自带的 `chrome.storage.sync`）。
- Marksmith **不设任何开发者后端服务器**，**不收集**任何埋点或遥测数据，也不会出售或向第三方共享您的数据。

### 2. 第三方网络请求（仅在用户主动启用或触发时发生）
- **AI 功能（自带 Key）**：仅在您配置了 API Key 并主动发起对话或批量标签建议时，将所选范围的书签标题/URL 与提示词直接从浏览器发送至您指定的模型服务商（OpenAI、DeepSeek、Kimi、智谱、MiniMax、Gemini 或自定义接口）。
- **死链检测**：按需申请网页访问权限后，由浏览器直接向待检测书签发起 HTTP HEAD/GET 请求。
- **新标签页可选组件**：仅在对应开关开启时，拉取壁纸（`bing.img.run` / `picsum.photos`）、一言语录（`v1.hitokoto.cn`）或天气信息（`api.open-meteo.com`，仅在您授权地理位置后使用）。

### 3. 权限说明
- `bookmarks`：读取、搜索、整理与管理浏览器书签。
- `storage` / `unlimitedStorage`：在本地保存配置、缓存、访问计数与标签页会话快照。
- `tabs` / `history` / `favicon`：用于标签页会话保存/恢复、新标签页历史分组与网站图标显示。
- `sidePanel` / `contextMenus`：提供侧边栏界面与右键快捷菜单。
- `optional_host_permissions`：仅在运行死链检测或访问自定义 LLM 服务商时按需申请。

### 4. 联系方式
如有隐私相关问题，请在 https://github.com/HuaxinLab/policies/issues 提交反馈。
