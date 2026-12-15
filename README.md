# SSD Firmware Development

在實際的 SATA SSD 開發板上進行**韌體開發**，並在 Windows 上寫一個**主機端 SCSI 讀寫工具**，打通從主機到 NAND Flash 的完整讀寫路徑。最後在這個基礎上，於韌體中實作**寫入保護（Write Protection）**功能。

![C](https://img.shields.io/badge/language-C-blue) ![Platform](https://img.shields.io/badge/platform-Windows-lightgrey) ![SCSI](https://img.shields.io/badge/protocol-SCSI-orange)

---

## Features

- 🛠️ **SSD 韌體開發與 UART 指令介面**：建立韌體編譯與燒錄流程，自訂 UART 指令，直接讀寫或抹除 NAND 的 block 和 page
- 💻 **SCSI 主機端讀寫工具**：在 Windows 上透過 SPTI 送出 SCSI READ(16) / WRITE(16)，繞過檔案系統直接以 LBA 讀寫 SSD
- 🔒 **韌體層級寫入保護**：在韌體的 DMA 寫入流程中攔截主機寫入，可以用 UART 即時開關

## Architecture

```
   Windows Host                                    SSD
┌───────────────────┐    USB ─ SATA     ┌────────────────────────────┐
│  SCSI CLI Tool    │ ── READ(16)  ───▶ │  Firmware                  │
│  (spti.exe)       │ ── WRITE(16) ───▶ │  ├ Command Handler         │
└───────────────────┘                   │  ├ Write Protection Check  │
┌───────────────────┐       UART        │  ├ FTL (LBA → PBA)         │
│  Serial Terminal  │ ◀───────────────▶ │  └ UART Command Channel    │
│  (Tera Term)      │                   │              │             │
└───────────────────┘                   │              ▼             │
                                        │         NAND Flash         │
                                        └────────────────────────────┘
```

| 元件 | 說明 |
|---|---|
| **SCSI CLI Tool** | 主機端工具，組出 SCSI CDB，透過 `DeviceIoControl` 傳給 SSD |
| **Firmware** | 接收 SCSI 命令，經過 FTL 轉換成 NAND 的實體位址再讀寫 |
| **Write Protection** | 在韌體寫入路徑中檢查保護狀態，開啟時攔截寫入並回報警告 |
| **UART Command Channel** | 開發與除錯用的指令介面 |

## Usage

### 1. UART Commands — 韌體指令

```
info                       顯示韌體資訊
read  [block] [page]       讀出整個 page（4 KB）
write [block] [pattern]    寫入整個 page
erase [block]              抹除 block
protectEnable              開啟寫入保護
protectDisable             關閉寫入保護
```

### 2. Host Tool — 從主機讀寫 SSD

```bash
spti.exe --disk <n> --read  --lba <start> --sector_cnt <count>
spti.exe --disk <n> --write --lba <start> --sector_cnt <count> --data <hex>
```

| 參數 | 說明 |
|---|---|
| `--disk` | 目標磁碟編號（用 `wmic diskdrive list brief` 查詢） |
| `--read` / `--write` | 讀取或寫入 |
| `--lba` | 起始 LBA |
| `--sector_cnt` | sector 數量（1 sector = 512 Bytes） |
| `--data` | 寫入的資料樣式，例如 `aa` |

> ⚠️ `--disk` 一定要選 SSD 開發板，不要選到自己電腦的硬碟。

## Demo：Write Protection

```
> spti.exe --disk 2 --read --lba 10 --sector_cnt 1
00 00 00 00 00 00 00 00 ...                  ← 原始資料

[UART] protectEnable

> spti.exe --disk 2 --write --lba 10 --sector_cnt 1 --data aa
[UART] Write failed, please turn off write protection

> spti.exe --disk 2 --read --lba 10 --sector_cnt 1
00 00 00 00 00 00 00 00 ...                  ← 資料沒有被改變 ✅

[UART] protectDisable

> spti.exe --disk 2 --write --lba 10 --sector_cnt 1 --data aa
Done
> spti.exe --disk 2 --read --lba 10 --sector_cnt 1
AA AA AA AA AA AA AA AA ...                  ← 寫入成功 ✅
```

## Technical Highlights

- **NAND 配置**：1 Block = 256 Pages，1 Page = 4 KB = 8 LBA，1 LBA = 512 Bytes
- **韌體開發流程**：交叉編譯 → 用量產工具燒錄韌體 → UART log 除錯
- **SCSI CDB 組裝**：依照 SCSI 規範組出 READ(16) / WRITE(16) 的 16-byte CDB（opcode、64-bit LBA、transfer length）
- **Windows SPTI**：使用 `IOCTL_SCSI_PASS_THROUGH_DIRECT`，繞過檔案系統直接存取儲存裝置
- **寫入保護**：在韌體主迴圈的 DMA 寫入流程中檢查保護旗標，開啟時跳過 NAND 寫入並回報警告

## Hardware

| 硬體 | 說明 |
|---|---|
| **SATA SSD 開發板** | 2.5 吋 SATA SSD，搭載 2 顆 Toshiba（Kioxia）NAND Flash（TH58TEG7DOJTA20），並引出 UART 除錯接腳 |
| **USB 轉 SATA 轉接板** | 使用 JMicron USB-to-SATA 橋接晶片，負責供電與資料傳輸，在 Windows 上會辨識為 `JMicron Generic SCSI Disk Device` |
| **UART 轉接線** | 連接 SSD 的除錯接腳，用來看韌體 log 和下指令（Baud rate 115200） |

<p align="center">
  <img src="images/ssd_board.png" height="260">
  <img src="images/adapter_board.png" height="260">
</p>
<p align="center"><em>左：SATA SSD 開發板　右：USB 轉 SATA 轉接板</em></p>

## Tech Stack

C · NAND Flash · FTL · SCSI · Windows Driver Kit (SPTI) · UART · MSYS

---

<sub>本專案為成功大學資訊工程學系 CSSLAB SSD 韌體課程的實作。</sub>
