# SSD Firmware Development

在實際的 SATA SSD 開發板上，從韌體到主機端打通完整的資料存取路徑，並在韌體中實作**寫入保護（Write Protection）**功能。

這個專案包含三個部分：
1. **韌體端**：修改 SSD 韌體，提供可以直接操作 NAND Flash 的 UART 除錯介面
2. **主機端**：在 Windows 上開發 SCSI 命令列工具，用標準的 SCSI 指令以 LBA 讀寫 SSD
3. **寫入保護**：整合兩端，讓韌體能依照保護狀態決定是否接受主機的寫入

![C](https://img.shields.io/badge/language-C-blue) ![Platform](https://img.shields.io/badge/platform-Windows-lightgrey) ![SCSI](https://img.shields.io/badge/protocol-SCSI-orange) ![NAND](https://img.shields.io/badge/storage-NAND%20Flash-green)

---

## Features

- 🛠️ **韌體開發與 UART 除錯介面**
  建立韌體的編譯、燒錄與除錯流程。自訂 UART 指令，直接以 block / page 為單位讀寫或抹除 NAND Flash，並擴充讀寫功能，一次可以處理完整的 4 KB page。
- 💻 **SCSI 主機端讀寫工具**
  在 Windows 上透過 SPTI（SCSI Pass-Through Interface）組出 SCSI READ(16) / WRITE(16) 指令，繞過檔案系統，直接以 LBA 讀寫 SSD。
- 🔒 **韌體層級寫入保護**
  在韌體的 DMA 寫入流程中檢查保護狀態，保護開啟時攔截主機的寫入請求，NAND 上的資料不會被改變。可以用 UART 即時開關。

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

系統有兩條存取路徑：

| 路徑 | 存取方式 | 用途 |
|---|---|---|
| **UART** | 直接指定 NAND 的 **block / page**（實體位址） | 韌體開發、除錯、控制寫入保護 |
| **SCSI over USB** | 指定 **LBA**（邏輯位址），由 FTL 轉換成實體位址 | 主機正常讀寫資料，和作業系統存取硬碟的方式相同 |

## Hardware

| 硬體 | 說明 |
|---|---|
| **SATA SSD 開發板** | 2.5 吋 SATA SSD，搭載 2 顆 Toshiba（Kioxia）NAND Flash（TH58TEG7DOJTA20），並引出 UART 除錯接腳 |
| **USB 轉 SATA 轉接板** | 使用 JMicron USB-to-SATA 橋接晶片，負責供電與資料傳輸，在 Windows 上會辨識為 `JMicron Generic SCSI Disk Device` |
| **UART 轉接線** | 連接 SSD 的除錯接腳，用來看韌體 log 和下指令（Baud rate 115200） |

<p align="center">
  <img src="fig/SSD.png" height="260">
  <img src="fig/Bridge.png" height="260">
</p>
<p align="center"><em>左：SATA SSD 開發板　右：USB 轉 SATA 轉接板</em></p>

**NAND 配置**：1 Block = 256 Pages，1 Page = 4 KB = 8 LBA，1 LBA = 512 Bytes

---

## 1. Firmware & UART Debug Interface

### 開發流程

```
修改韌體原始碼 → make 編譯產生韌體映像檔 → 用量產工具（MPTool）燒錄到 SSD → 透過 UART 測試與除錯
```
<p align="center">
  <img src="fig/mptool_2.png" width="380"><br>
  <em>燒錄韌體至SSD中</em>
</p>

### UART 指令

```
info                       顯示韌體資訊
read  [block] [page]       讀出整個 page（4 KB / 8 LBA）
write [block] [pattern]    以指定的資料樣式寫入整個 page
erase [block]              抹除整個 block
protectEnable              開啟寫入保護
protectDisable             關閉寫入保護
```

原始的 `read` / `write` 只能處理 32 bytes。我擴充成一次讀寫完整的 4 KB page，方便直接驗證 NAND 上的資料。

## 2. SCSI Host Tool

以微軟的 SPTI 範例為基礎，開發一個命令列工具，透過 `DeviceIoControl` 送出 `IOCTL_SCSI_PASS_THROUGH_DIRECT`，用標準 SCSI 指令存取 SSD。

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

**寫入流程**：
1. 依照 `sector_cnt × 512` bytes 配置 buffer，填入指定的資料樣式
2. 組出 16-byte 的 WRITE(16) CDB（opcode、64-bit LBA、transfer length）
3. 填入 `SCSI_PASS_THROUGH_DIRECT` 結構，透過 `DeviceIoControl` 送給 SSD
4. SSD 韌體接收指令，經過 FTL 寫入 NAND

> ⚠️ `--disk` 一定要選 SSD 開發板，不要選到自己電腦的硬碟。

<p align="center">
  <img src="fig/wirte_command1.jpg" width="1140"><br>
  <em>Write command sample</em>
</p>


## 3. Write Protection

整合前兩個部分，在韌體裡加上寫入保護：

- 用 UART 下 `protectEnable` / `protectDisable` 切換保護狀態
- 韌體在主迴圈處理 **DMA 寫入**時檢查保護旗標：
  - **保護開啟**：跳過 NAND 寫入，資料維持不變，並透過 UART 印出警告
  - **保護關閉**：正常寫入
- 讀取不受影響，保護開啟時仍然可以讀資料

### Demo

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

---

## Technical Highlights

- **SSD 韌體開發**：編譯、燒錄、UART 除錯的完整流程
- **NAND Flash 結構**：block / page / LBA 的配置，以及抹除後才能寫入的特性
- **FTL**：理解主機的邏輯位址（LBA）如何轉換成 NAND 的實體位址（PBA）
- **SCSI 協定**：依照規範組出 READ(16) / WRITE(16) 的 CDB
- **Windows 儲存 API**：用 SPTI 繞過檔案系統，直接存取儲存裝置
- **韌體層級存取控制**：在 DMA 寫入路徑中攔截請求，實作寫入保護

## Tech Stack

C · NAND Flash · FTL · SCSI · SATA · UART · Windows Driver Kit (SPTI) · MSYS

---

<sub>本專案為成功大學資訊工程學系 CSSLAB SSD 韌體課程的實作。</sub>
