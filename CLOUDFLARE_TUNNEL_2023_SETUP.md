# Cloudflare Tunnel（2023 / cloudflared）設定指南（Windows）

這份指南的目標是：
- 外網使用 `https://www.vibelo.live` / `wss://www.vibelo.live`（Cloudflare 邊緣預設走 443）
- 由 Cloudflare Tunnel 轉發到你家裡的本機服務（origin），origin 可以跑在 **8443** 或 **3000**

> 重要限制：Cloudflare Tunnel **不能讓訪客用 `:8443` 直接連線到 Cloudflare**。
> 使用 Tunnel 時，訪客通常只能用 `443/https/wss`（以及 Cloudflare 允許的少數埠）。
> 如果你「一定要」讓訪客用 `https://www.vibelo.live:8443` 這種方式連線，通常要改用「路由器 port-forward + Cloudflare DNS（非 Tunnel）」或 Cloudflare Spectrum（付費）。
>
> Tunnel 的正確心智模型是：**外網 443 → Tunnel → 你家裡 origin:8443（或 3000）**。

---

## 0) 你目前專案已做的必要改動（重點）

- 前端 WebSocket 已改為同源：用 `location.host` 自動在 Tunnel 下走 `wss://<你的網域>`（443）。
- 專案中的提示/文件已不再要求外網走 `:8443`。

---

## 1) 安裝 cloudflared

二選一：

### A. 用 winget（建議）
在系統管理員 PowerShell：

```powershell
winget install --id Cloudflare.cloudflared
```

### B. 用 chocolatey

```powershell
choco install cloudflared
```

安裝後確認：

```powershell
cloudflared --version
```

---

## 2) 登入 Cloudflare 並建立 Tunnel

```powershell
cloudflared tunnel login
```

會開瀏覽器讓你選擇 Cloudflare 帳號與網域。

建立 tunnel（名字可自訂，例如 vibelo）：

```powershell
cloudflared tunnel create vibelo
```

完成後你會得到：
- Tunnel UUID（長得像 `aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee`）
- 一個 credentials 檔案（通常在 `%USERPROFILE%\.cloudflared\<UUID>.json`）

---

## 3) 建立設定檔（config.yml）

cloudflared 預設會讀：
- `%USERPROFILE%\.cloudflared\config.yml`

你可以把下方範例複製過去，並把：
- `tunnel:` 換成你的 UUID
- `credentials-file:` 換成你的 credentials 檔案路徑

### 模式 1（建議）：origin 用 HTTP（例如 Node 跑 3000）

> Windows 常見坑：`localhost` 可能優先解析到 IPv6 的 `::1`，而你的服務若只綁 IPv4，cloudflared 連 origin 會超時，外網就會看到 `522`。
> 因此下面範例用 `127.0.0.1`。

```yaml
tunnel: <YOUR_TUNNEL_UUID>
credentials-file: C:\Users\<YOU>\.cloudflared\<YOUR_TUNNEL_UUID>.json

ingress:
  - hostname: www.vibelo.live
    service: http://127.0.0.1:3000
  - hostname: vibelo.live
    service: http://127.0.0.1:3000
  - service: http_status:404
```

優點：
- 不需要處理本機 SSL 憑證/綁定
- 最少坑、最穩

### 模式 2：origin 用 HTTPS 8443（你想保留 8443 的情境）

```yaml
tunnel: <YOUR_TUNNEL_UUID>
credentials-file: C:\Users\<YOU>\.cloudflared\<YOUR_TUNNEL_UUID>.json

ingress:
  - hostname: www.vibelo.live
    service: https://127.0.0.1:8443
    originRequest:
      noTLSVerify: true
  - hostname: vibelo.live
    service: https://127.0.0.1:8443
    originRequest:
      noTLSVerify: true
  - service: http_status:404
```

注意：
- `noTLSVerify: true` 表示不驗證 origin 憑證（適合自簽或內網憑證）。
- 如果你想要更嚴謹，可改成用正式憑證並設定 `originServerName` 等參數（那會更進階）。

---

## 4) 把網域指到 Tunnel（DNS Route）

把 `www.vibelo.live` 指到 tunnel：

```powershell
cloudflared tunnel route dns vibelo www.vibelo.live
```

如果你也要 `vibelo.live`：

```powershell
cloudflared tunnel route dns vibelo vibelo.live
```

---

## 5) 啟動 Tunnel（前台測試）

```powershell
cloudflared tunnel run vibelo
```

打開瀏覽器測：
- `https://www.vibelo.live/`
- WebSocket：前端會用 `wss://www.vibelo.live`（443）

---

## 6) 安裝成 Windows Service（常駐）

確定 `config.yml` 放在 `%USERPROFILE%\.cloudflared\config.yml` 後：

```powershell
cloudflared service install
```

之後用服務管理員（services.msc）確認 `Cloudflare Tunnel` 服務為 Running。

---

## 7) 你到底要不要「外網走 8443」？（結論）

- **用 Cloudflare Tunnel：外網幾乎一定是 443**（使用者看到的是 `https://www.vibelo.live`）。
- **你仍然可以讓你家裡的 origin 走 8443**（Tunnel 內部去打 `https://localhost:8443`）。

如果你說的「外網走 8443」是指「使用者網址要帶 :8443」，那 Tunnel 不適合；你要改成：
- 路由器做 port-forward 8443 → 你家裡 IIS/Node
- Cloudflare DNS 設為 DNS only（灰雲）或使用 Cloudflare Spectrum

