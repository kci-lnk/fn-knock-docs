---
lang: zh-TW
title: "連接埠、入口與 URL 路徑"
sourceLocale: zh-CN
translationStatus: translated
translationSourceHash: 764b25a607006be4fc14b3f2583347904d378c4a60737cb66246a2a0ac26fde0
---

# 連接埠、入口與 URL 路徑

`fn-knock` 有兩個面向使用者的入口：管理入口用於修改設定，閘道入口則承接業務流量。fnOS 原生 FPK 從桌面圖示進入管理頁面；Docker、OpenWrt 與 Linux 的管理面板預設使用 `7991`。Synology DSM 7 SPK 只能從 DSM 桌面的套件入口進入；macOS 與 Windows 的管理頁固定為本機 `127.0.0.1:7991`，不能將其當成區域網路或公網管理入口。閘道通常使用 `7999`。

`7998`、`7997` 與 `7996` 是元件之間使用的內部連接埠，不應直接暴露至公網。

## 預設連接埠

| 連接埠 | 角色 | 預設用途 |
| --- | --- | --- |
| `7991` | 管理面板 | Docker、OpenWrt 與 Linux 的預設管理入口；macOS 與 Windows 僅限本機 Loopback 存取 |
| `7998` | 管理後端 | fnOS 原生 FPK 的桌面 CGI 會 Proxy 至此；Docker 也在內部使用此連接埠 |
| `7997` | 身分驗證服務 | 處理登入、登出、Passkey 與人機驗證 |
| `7996` | 閘道管理連接埠 | 管理後端與 Go 閘道之間的內部通訊 |
| `17999` (FPK Lite: `18999`) | Cloudflare Tunnel 本機回源連接埠 | 僅監聽 127.0.0.1，供同一網路命名空間中的 cloudflared 使用。 |
| `7999` | 閘道入口 | 接收 Web 業務流量，並執行身分驗證與路由 |

連接埠可在安裝時修改。疑難排解時，請以實際部署設定及後台顯示的存取入口為準，不要假設所有安裝都使用預設值。

在完整標準 FPK 中，桌面管理頁與 Web 終端機請求由 `index.cgi` 轉送至 `127.0.0.1` 上的 Rust 管理入口（預設使用 `7998`）。這條路徑不會經過 fnOS 統一閘道，也不經過 Go 閘道、gRPC 或 WebSocket；終端機互動會重複使用管理入口的 HTTP Long Polling。

## 各部署方式的對外連接埠

| 部署方式 | 管理入口 | 閘道入口 | 說明 |
| --- | --- | --- | --- |
| fnOS 原生 FPK | fnOS 桌面圖示 | `7999` | 桌面 CGI 會 Proxy 至本機 `7998`；請勿將 `7991` 當成 FPK 管理入口 |
| Docker Compose | `7991` | `7999` | 預設只發布這兩個連接埠 |
| OpenWrt | `7991` | `7999` | 內部管理後端預設改用 `17998` |
| Linux（systemd / OpenRC） | `7991` | `7999` | 安裝時及 `sudo knock config` 均可修改連接埠；`7998`、`7997`、`7996` 僅監聽本機 |
| macOS 13+ | 本機 `127.0.0.1:7991` | `7999` | Intel / Apple Silicon 原生套件；內部連接埠僅限本機，不修改 macOS 防火牆 |
| Synology DSM 7 SPK | DSM 桌面套件入口 | `7999` | 不開放 `7991`；DSM CGI 會 Proxy 內部管理服務，`7998`、`7997`、`7996` 僅監聽本機 |
| Windows x86_64 | 管理程式開啟 `127.0.0.1:7991` | `7999`，預設監聽 `0.0.0.0` 與 `::` | 管理後台強制限本機存取；安裝程式只會為「網域／私人」Network Profile 加入靜態程式規則 |

Docker 的 Container Port 與主機 Published Port 由部署檔案共同決定。完整設定請參閱 [Docker 部署](/zh-tw/quick-start/docker-deployment)。

## 請求進入閘道後會發生什麼

閘道入口只處理「流量從哪裡進入」；進入後還需要依序決定路由與存取原則：

1. **網路拓撲**：從公網或區域網路直接進入閘道，或透過 FRP、Cloudflared 等 Tunnel 轉入閘道。
2. **路由**：Web 服務優先依請求的 `Host` 分流，例如 `nas.example.com`；路徑映射只用於相容仍依賴 `/alist` 這類舊入口的服務。
3. **存取原則**：目前的 Host 編輯頁面使用 `要求登入`，在公開存取與優先登入之間切換；既有的嚴格允許清單規則仍依來源 IP 執行。

TCP / UDP 通訊協定映射會額外監聽各自的對外連接埠，不經過 `7999` 的 HTTP Host 路由。直連模式則以閘道作為登入入口，登入後再依來源 IP 放行原始連接埠。

## `local_exempt`：區域網路測試不代表公網已受保護

身分驗證服務會將閘道辨識到的 Loopback、私有網路、Link-local 等來源歸類為 `local_exempt`。這類請求會被視為本機網路存取，略過一般登入與允許清單檢查；嚴格允許清單也不會將其當成公網來源阻擋。

因此：

- 在同一個區域網路內開啟服務，無法驗證公網登入原則是否生效。
- 透過反向代理或 Tunnel 接入時，應在請求記錄中確認閘道辨識到的是真實公網 Client IP，而不是 Proxy 節點的私有 IP。
- 公網驗證應使用行動網路等真正的外部連線。

`local_exempt` 是來源網路的例外規則，不是瀏覽器登入工作階段。登出不會改變該網路的本機例外屬性。

## 平台功能限制

- Docker 可執行 Host／路徑閘道，但不會代替主機寫入防火牆規則，也不支援直連模式與智慧連線。
- fnOS 原生 FPK 可管理主機防火牆，並提供直連模式與智慧連線。
- OpenWrt 可執行 Host／路徑閘道、通訊協定映射及內建 Tunnel，但 fn-knock 不管理 OpenWrt 防火牆，也不提供直連模式或智慧連線；連接埠放行與區域網路 DNS 分流應在 OpenWrt 中自行設定。它同樣不提供 SSH 安全性或應用程式內 FPK 更新。
- Synology DSM 7 SPK 會將 `7999` 以公開閘道連接埠註冊至 DSM 防火牆介面，但套件無法自行修改主機防火牆；不支援直連模式、智慧連線或 SSH 安全性。
- macOS 管理面板強制使用本機回環，`7999` 可作為服務入口；它不呼叫 `iptables`、不管理 macOS 防火牆，也不支援直連、智慧連線或 SSH 安全性。協定映射連接埠需手動放行。
- Windows 的 `7999` 預設監聽所有介面；安裝程式建立的 `FnKnock Gateway` 靜態程式規則只套用於「網域／私人」Network Profile。此版本仍不支援直連模式、應用程式內主機防火牆管理、智慧連線、內建 Tunnel 或 SSH 安全性。開放公網存取前，務必檢查路由器／NAT、IPv6、ISP 與第三方安全軟體。

各發行平台都可使用遠端 SSH Web 終端機。完整標準 FPK、Linux、macOS 與 OpenWrt 還支援預設關閉的本機 PTY；Lite、Docker、Synology、Windows 與開發環境僅提供遠端 SSH。本機 PTY 不會新增對外連接埠，也不透過 `localhost` SSH，而是由 Rust 管理服務以 fn-knock 服務的有效 UID / GID 直接啟動；啟用前應核對執行身分、Shell 與初始目錄並完成風險確認。工作階段生命週期與權限邊界請參閱 [Web 終端機](/zh-tw/guide/web-terminal)。

對 Host 或路徑路由而言，`fn-knock` 只能保護確實通過閘道的請求。若上游服務仍監聽公網或區域網路可達的位址，使用者依然可能繞過閘道直接連線。直連授權是例外：它仰賴受支援的主機防火牆，只有登入後的來源 IP 取得授權時，才暫時放行原始連接埠；請勿另外加入過度寬鬆的公網放行規則。

## 依鏈路疑難排解

fnOS 原生 FPK 的管理頁面無法開啟時，請先檢查桌面圖示、應用程式 Process 與 `7998` 後端；Docker 或 OpenWrt 則檢查 `7991`、Bind Address 與 Port Publishing；macOS 請執行 `sudo knock status` 與 `sudo knock logs`，並從本機透過 `127.0.0.1` 存取。業務網域名稱無法開啟時，請依以下順序檢查：

1. 外部流量是否抵達實際的閘道連接埠（通常為 `7999`）。
2. 請求的 `Host` 或相容路徑是否命中映射。
3. 映射目標能否從 `fn-knock` 所在環境存取。
4. 請求記錄中的 Client IP、授權類型與上游目標是否符合預期。

路徑相容規則請參閱[路徑映射](/zh-tw/guide/reverse-proxy)，整體方案選擇請參閱[執行模式](/zh-tw/quick-start/run-modes)。
