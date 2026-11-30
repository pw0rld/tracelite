# TraceLite 隐私政策 / Privacy Policy

- 最后更新 / Last updated: **2026-11-30**
- 适用产品 / Product: **TraceLite**（Chrome / Brave 浏览器扩展 / browser extension）
- Chrome 应用商店产品 ID / Chrome Web Store item ID: `cjmmfmcblgbkdecfhoeidpgjdkglikgc`
- 维护者 / Maintainer: **pw0rld**
- 联系 / Contact: [TraceLite GitHub Issues](https://github.com/pw0rld/tracelite/issues)

本政策说明 TraceLite 如何访问、使用、存储和披露数据，覆盖当前 v0.9.6 的功能。TraceLite 的用途是让用户管理浏览器隐私设置、可选的追踪请求规则、手动站点清理，以及网页语言与时区偏好。

TraceLite 没有开发者运营的数据收集服务器，不将配置或浏览活动上传给开发者；不包含遥测、广告分析 SDK 或远程托管的扩展代码。**这不表示扩展不处理数据：它会在本机处理下述设置、网址、标签页信息与功能状态，并保留一个由用户主动触发的第三方语言诊断请求。**

## 1. 在本机处理的数据及用途

| 数据 | 用途与处理方式 |
| --- | --- |
| 隐私设置、功能开关、暂停状态及控制权读数 | 应用用户选择，显示设置是否生效，暂停时释放本扩展的覆盖，恢复时重新应用。 |
| 用户保存的 JavaScript 禁止来源、追踪保护域名例外、地区预设和自定义组合 | 按用户设置管理站点规则及网页语言、格式和时区。配置保存在浏览器的本地扩展存储中，不使用 `storage.sync`。 |
| 当前及相关标签页的网址、来源、域名、标题和浏览器分配的标签页／文档标识 | 确认站点规则和清理目标，检查地区覆盖状态，显示和刷新受影响页面。请求规则由浏览器在本地匹配域名和导航 URL，不上传浏览记录供开发者分析。 |
| 语言顺序、区域格式、时区、日期偏移、User-Agent、是否支持 Client Hints、文档时间标识及一致性读数 | 核对当前页面的地区设置是否生效，生成本地状态和诊断结果。相关页面读数不会发送给开发者。 |
| 受支持的字符串 Blob 内容、对应 Blob URL，以及部分经典 Worker 的脚本内容 | 在地区覆盖生效时，为同步网页及受支持 Worker 的地区设置，在页面内存中暂时检查或处理；并非只有最终作为 Worker 使用的 Blob 才可能被检查。这些内容不写入扩展存储，也不上传给开发者。 |
| 规则安装／清理状态、错误信息、清理任务的目标来源、操作类型、时间与结果 | 避免重复执行删除，显示任务进度、失败或未知状态，支持暂停、恢复和权限撤销后的清理。 |

为维护待刷新页面列表，扩展可能在 HTTP(S) 页面加载或地址变化时，将可读取的标签页标题及标签页标识保存在会话存储中，**包括地区覆盖已关闭或总开关已暂停的情况**。这些记录用于扩展的页面状态管理，不作为开发者的浏览历史数据库或用户画像。

## 2. 站点清理与权限

- 基础隐私设置通过浏览器提供的设置接口管理。
- 追踪拦截、链接清理和地区覆盖默认关闭。用户启用时，扩展按需请求可选的 HTTP(S) 网站访问权限；该授权范围可以覆盖所有 HTTP(S) 网站。地区工具还会申请可选的标签页权限。
- 地区工具仅支持手动预设和自定义，不向 IP 定位服务查询出口地区，也不自动选择地区。启用语言覆盖后，网站可能收到用户所选的 `Accept-Language` 请求头。
- 用户点击清理时才请求可选的 `browsingData` 权限。授权后仍显示清理目标和确认提示，再调用浏览器删除接口。清理功能不读取删除目标中的 Cookie 值或站点存储内容，也不访问密码或表单字段。
- “清本站缓存”与“清本站数据”分开处理。缓存及大部分站点存储按目标来源过滤；Cookie 删除可能连带同一可注册主域及其子域。清站点数据可能退出登录或删除离线网页数据。

## 3. 用户主动触发的第三方语言诊断

当用户在 **`https://who.1ms.dog`** 检测页主动点击“核对本站语言请求头”，且地区语言覆盖已启用时，扩展会从该检测页向同站的 **`/api/me`** 接口发送一次 HTTPS 请求，以比较服务器实际收到的语言与页面语言。没有点击该按钮时，扩展不会自动发起这一诊断请求，也不会在失败后自动重试。

请求带有本次诊断随机生成的标识，不携带 Cookie、要求禁用缓存并拒绝重定向。第三方检测站仍会看到网络连接的出口 IP、User-Agent、语言等普通请求头，并可能收到该检测页的 Referer。**TraceLite 无法控制该第三方是否记录这些请求或其日志保留期限。**

该接口可能在响应中包含 IP、位置等信息。响应会在检测页内短暂解析，以提取语言、有限的缓存／Service Worker 状态和页面标识供本地诊断；扩展不持久化 IP、坐标或完整响应，也不将它们转发给开发者。诊断结果只用于本次检查，关闭弹窗后不作为历史记录保存。

用户访问项目、隐私政策或提交问题时，会连接到 GitHub。GitHub 对相关网页访问、账号和提交内容的处理适用其自身的[隐私声明](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)。上述网页访问不同于扩展后台自动上传数据。

## 4. 数据披露与使用限制

TraceLite 不出售或出租用户数据，不将用户数据提供给广告平台、数据经纪商或信用评估机构，也不用于个性化广告或与已披露功能无关的用户画像。开发者不会通过扩展获取本地配置、浏览活动或页面读数。

本政策第 3 节所述的主动诊断，会向用户当前打开的第三方检测站发送必要的网络请求。正常浏览的网站也会收到浏览器实际发出的请求，以及用户选择启用的语言头设置。

如果用户主动提交 GitHub Issue，用户自行附上的内容会发送至 GitHub，且可能公开可见。维护者仅将这些自愿提供的信息用于处理该问题。请不要在公开 Issue 中提供密码、Cookie、登录令牌或未经脱敏的完整检测报告。

TraceLite 对通过 Chrome 扩展 API 获得的信息的使用遵守 **Chrome Web Store User Data Policy，包括 Limited Use 要求**；数据仅用于本政策披露的、与用户可见功能直接相关的用途。

## 5. 存储位置与保留期限

- **本地持久存储（`storage.local`）：** 保存配置、站点规则、预设、运行和错误状态，没有自动到期时间。用户可通过相应功能修改或删除规则和自定义组合；卸载扩展会由浏览器清除该扩展的本地存储。
- **会话存储（`storage.session`）：** 保存相关页面的覆盖／刷新状态及最近清理任务。关闭标签页会清理其对应页面记录；后续清理任务会替换最近任务记录。浏览器重启，或扩展被禁用、重新加载、更新或卸载时，由浏览器清除会话存储；后台 Service Worker 单独休眠不会清除它。
- **页面读数及语言诊断结果：** 在本次功能执行和界面显示期间处理，不建立持久的检测历史。
- **第三方服务的服务器记录：** 由相关服务自行管理，不在 TraceLite 的存储或删除控制范围内。

暂停功能会保留已选配置；“恢复基础推荐”或“清本站数据”不会删除扩展自身的全部存储。站点数据清理也无法删除网站服务器已经保存的信息。

## 6. 用户控制与安全措施

用户可以在弹窗中调整设置、停止地区模式、删除自定义组合和域名例外，或使用总开关暂停扩展。在浏览器的扩展管理页，可以撤销可选权限、禁用或卸载 TraceLite。撤销权限后，相关功能会停止并尝试清理本扩展的规则；已有页面可能需要刷新才能移除先前的页面覆盖。

配置由浏览器的扩展存储机制保管；TraceLite 没有额外为其提供独立加密。用于处理站点数据的删除操作需要用户确认；诊断请求使用 HTTPS。扩展功能代码和规则随安装包提供，不从网络下载并执行远程扩展代码。

## 7. 政策变更与联系

当功能或数据处理方式改变时，维护者会更新本页面和上方日期，并相应更新商店披露；需要新增授权的功能按浏览器权限机制取得授权。

隐私相关问题可通过 [TraceLite GitHub Issues](https://github.com/pw0rld/tracelite/issues) 联系维护者 pw0rld。请仅提交适合公开的信息。

---

## English

This policy describes data access, use, storage, and disclosure for **TraceLite**, maintained by **pw0rld**. It covers the current v0.9.6 browser extension. Contact: [TraceLite GitHub Issues](https://github.com/pw0rld/tracelite/issues). Last updated: **November 30, 2026**.

### Data processed locally

TraceLite manages browser privacy settings, optional tracking-request rules, manual site cleanup, and webpage language/timezone preferences. It has no developer-operated data collection server and does not upload settings or browsing activity to the developer. It contains no telemetry, advertising analytics SDK, or remotely hosted extension code. This does not mean that the extension handles no user data.

Locally processed data includes:

- Privacy-setting selections, pause state, setting-control readings, saved JavaScript-blocked origins, tracking-rule domain exceptions, region presets, and custom profiles.
- URLs, origins, domains, readable tab titles, and browser-assigned tab/document identifiers needed to identify the target site, manage page coverage, and identify pages requiring a refresh. HTTP(S) tab titles and identifiers may be recorded in session storage on navigation even while region overrides are off or the master switch is paused. These records are not uploaded as a developer browsing-history database.
- Page language preferences, locale, timezone, date offsets, User-Agent, Client Hints availability, document timing identifiers, and consistency readings used to check region settings locally.
- Supported string Blob contents, corresponding Blob URLs, and some classic Worker script contents, temporarily inspected or processed in page memory while region overrides are active to propagate region settings. Inspection is not restricted to Blobs eventually used as Workers. This content is neither written to extension storage nor uploaded to the developer.
- Rule/cleanup states, errors, and the latest cleanup task's origin, action, timestamps, and result, used to display progress and prevent repeated deletion.

Configurations and necessary persistent runtime state use browser-local extension storage, not `storage.sync`. Browser request rules match domains and navigation URLs locally; they do not forward browsing records for developer analytics.

### Permissions and deletion

Optional tracking protection, link cleanup, and region overrides are off by default. Enabling them requests optional access that can cover all HTTP(S) websites; the region tool also requests optional tab access. Region selection is manual: TraceLite does not query an IP-location service or automatically select a region. Websites may receive the selected `Accept-Language` header when language overrides are enabled.

Manual cleanup requests optional `browsingData` access and requires confirmation. The cleanup operation invokes browser deletion APIs without inspecting the data being deleted; it does not read cookie values or site-storage contents or access password/form fields. Cache and site data are separate operations. Most deletion is restricted to the target origin, but cookie deletion may also affect the same registrable domain and its subdomains, sign the user out, or remove offline site data.

### Explicit third-party diagnostic

Only when the user clicks **“核对本站语言请求头”** on an open **`https://who.1ms.dog`** page with region-language overrides enabled does TraceLite initiate a diagnostic HTTPS request from that page to the same site's **`/api/me`** endpoint. It does not automatically run or retry this check.

The request uses a random identifier for that check, omits cookies, requests no caching, and rejects redirects. The diagnostic service can still see the connection's exit IP address, ordinary headers such as User-Agent and language, and potentially the diagnostic page's Referer. TraceLite cannot control that service's logging or retention.

The response may contain IP/location fields. It is briefly parsed in the page to extract language, limited cache/Service Worker status, and page-identity information for the local diagnostic. TraceLite does not persist IP addresses, coordinates, or the full response, or forward them to the developer. The displayed result is not stored as diagnostic history after the popup closes.

Visiting the project, policy, or issue pages connects to GitHub and is subject to [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). These visits are distinct from background data uploads by the extension.

### Disclosure and limited use

TraceLite does not sell or rent user data or provide it to advertising platforms, data brokers, or credit-assessment services. It does not use it for personalized advertising or unrelated profiling. The developer does not receive local settings, browsing activity, or page readings through the extension.

The explicit diagnostic sends the necessary request to the third-party service described above. Websites visited during normal browsing also receive the browser's actual requests and any language-header setting chosen by the user. If a user voluntarily submits a GitHub Issue, its contents are sent to GitHub and may be public; the maintainer uses that information to address the issue. Do not include passwords, cookies, login tokens, or unredacted diagnostic reports in public issues.

**TraceLite's use of information received through Chrome extension APIs adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements.** Data is used only for disclosed, directly related user-facing functionality.

### Retention, controls, and security

- `storage.local` retains configurations, rules, presets, and necessary runtime/error state without automatic expiry. Users can change or remove the corresponding rules and custom profiles. Uninstalling the extension clears its local extension storage through the browser.
- `storage.session` holds page coverage/refresh records and the latest cleanup task. Closing a tab removes its corresponding page records; later cleanup tasks replace the latest task record. The browser clears session storage on browser restart or when the extension is disabled, reloaded, updated, or uninstalled. Service-worker sleep alone does not clear it.
- Page readings and diagnostic results are processed for the operation and UI display without a persistent diagnostic history. Third-party server logs are controlled by the respective provider.

Pausing preserves configuration. Restoring recommended settings or clearing a site's data does not erase all extension storage. Site cleanup does not delete information already retained by a website's server.

Users can adjust settings, stop region overrides, remove custom profiles or domain exceptions, pause the extension, revoke optional permissions, disable it, or uninstall it. Permission revocation stops dependent features and attempts to remove extension rules; existing pages may still need refreshing. Browser extension storage provides storage isolation; TraceLite adds no separate encryption. Deletion requires user confirmation, diagnostics use HTTPS, and all executable extension code and rules ship in the package.

This page and its date will be updated when functionality or data practices change, together with relevant store disclosures and required permission requests. Privacy questions can be sent to **pw0rld** through [GitHub Issues](https://github.com/pw0rld/tracelite/issues); share only information suitable for public posting.
