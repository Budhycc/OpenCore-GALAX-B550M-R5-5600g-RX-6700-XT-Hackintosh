# OpenCore EFI — AMD Ryzen 5 5600G + Radeon RX 6700 XT (GALAX B550M)

Konfigurasi OpenCore `1.0.8` untuk menjalankan **macOS Sequoia 15.8.5 (`24H350`)** pada sistem desktop berbasis **AMD Ryzen 5 5600G** dan **AMD Radeon RX 6700 XT**.

### Ringkasan Branch Repository

| Branch | Fokus Konfigurasi | Virtualisasi (`Hypervisor.framework`) | Target Penggunaan |
| :--- | :--- | :--- | :--- |
| **`main`** *(aktif)* | Konfigurasi stabil harian | Nonaktif (`kern.hv_support: 0`) | Pemakaian harian paling aman & stabil |
| **`amdvirt`** | Eksperimental (`AMDVirt.kext v0.1.0`) | Aktif otomatis (`liamhnam/AMDVirt`, zero boot-arg) | Uji coba Docker Desktop, Lima (`vz`), UTM (Linux) |
| **`ryzenhv`** | Eksperimental (`RyzenHV.kext v0.7.8`) | Mode native (`rhv_hv=1` + `rhv_info hv sysctl 1`) | Uji coba Docker Desktop `4.97.0`, Parallels `26.5.0`, VirtualBox `7.x`, QEMU `-accel hvf` |

---

## 1. Spesifikasi Hardware & Status Verifikasi

| Komponen | Detail | Status di macOS Sequoia 15.8.5 | Catatan Konfigurasi |
| :--- | :--- | :--- | :--- |
| **CPU** | AMD Ryzen 5 5600G (6-Core / 12-Thread, Family `19h`, `3,9 GHz` base) | Berjalan Normal | `ProvideCurrentCpuInfo = True`, `ProcessorType = 1537`, `acpi-cpu-frequency = 3900000000` (`3,9 GHz`), `revcpuname = AMD Ryzen 5 5600G` |
| **Motherboard** | GALAX B550M (BIOS `5.17`) | Berjalan Normal | `ExposeSensitiveData = 14` (`0x0E`) untuk info board di AMD Power Tool |
| **GPU Diskret** | AMD Radeon RX 6700 XT (12 GB) | Akselerasi Penuh | `NootRX.kext v1.0.0`, `SMCRadeonSensors.kext v2.4.0`, `ResizeAppleGpuBars = 0`, `ResizeGpuBars = -1` (support Above 4G & ReBAR/SAM ON) |
| **iGPU** | AMD Radeon Graphics (Cezanne) | Dinonaktifkan di macOS | Tidak digunakan sebagai display utama |
| **Audio Onboard** | Realtek ALC662 (`AZAL` → `HDEF`) | Berjalan Normal | `AppleALC.kext v1.9.8` + `alcid=11` + ACPI patch `AZAL -> HDEF` (*Built-in Output/Digital Output/Mic/Line Input* + HDMI audio) |
| **Wi-Fi** | Intel Dual Band Wireless-AC 7265 (`8087:0A2A` combo) | Berjalan Normal | `AirportItlwm.kext v2.4.0` (`MinKernel 24.2.0` – `MaxKernel 24.99.99`) + `itlwm_cc=ID` |
| **Bluetooth** | Intel Wireless Bluetooth (`8087:0A2A`) | Berjalan Normal | `BlueToolFixup.kext v2.7.2` + `IntelBluetoothFirmware.kext v2.4.0` + `IntelBTPatcher.kext v2.4.0` + `ExtendBTFeatureFlags = True` (port internal `HS03`) |
| **Ethernet** | Realtek RTL8111 Gigabit LAN | Berjalan Normal | `RealtekRTL8111.kext v3.0.0` |
| **USB Controllers** | `PTXH` (14 port chipset) + `XHC0` & `XHC1` (CPU) | Berjalan Normal | Dipetakan via `UTBMap.kext v1.1` + `USBToolBox.kext v1.2.0` (`XhciPortLimit = False`) |
| **Sensor & Power CPU** | AMD Ryzen CPU Power & Temp / GPU Temp | Berjalan Normal | `AMDRyzenCPUPowerManagement.kext v0.7.2` + `SMCAMDProcessor.kext v1.0.1` + `SMCRadeonSensors.kext v2.4.0` (`TC0*`, `TG0*`) |
| **SSD macOS** | RX7 2.5" SATA 256 GB (`disk1`) | Berjalan Normal + TRIM Aktif | `ThirdPartyDrives = True` + NVRAM `EnableTRIM = <01000000>` (`TRIM Support: Yes`) |
| **Virtualisasi (VM)** | AMD-V / SVM (`Ryzen 5 5600G`) | **Tidak Aktif (`kern.hv_support: 0`)** | Apple `Hypervisor.framework` hanya mendukung Intel VT-x (`VMX`); lihat *Known Issues* atau branch `amdvirt` / `ryzenhv` |
| **Sleep / Wake** | Manajemen Daya Tidur | **Half-Working** | S3 masuk & wake tanpa restart/panic, tapi masih auto-wake ~1–2 dtk (`Wake reason: ?`); lihat *Known Issues* |

---

## 2. Peta Perangkat & USB Mapping

### Jalur ACPI & PCIe Utama
- **Audio Onboard (`HDEF`):** `PciRoot(0x0)/Pci(0x8,0x1)/Pci(0x0,0x6)` (semula `AZAL`, di-rename lewat `ACPI -> Patch`).
- **Embedded Controller, RTC/IRQ, & Sleep:** Menggunakan `SSDT-EC.aml`, patch IRQ HPET/PIC/TMR/RTC0 (`SSDT-HPET.aml`), `SSDT-CPUR.aml`, `SSDT-USBX.aml`, serta `SSDT-SLEEP.aml` + 14 patch ACPI (`GPRW`/`_PRW`, `_GPE._Lxx`, `_PTS→ZPTS`) dan `ResetHwSig = True`.

### USB Mapping (`UTBMap.kext v1.1`)
- **`PTXH` (Chipset USB 14-port):** Semua port aktif dipetakan; **Bluetooth Intel (`8087:0A2A`)** (`HS03`) dan **ARGB LED Controller** (`HS09`) diset ke `UsbConnector = 255` (Internal).
- **`XHC0` & `XHC1` (Controller CPU):** Susunan HS/SS yang tertukar sudah diperbaiki (`HS01=1`, `HS02=2`, `SS01=5`, `SS02=6`) sehingga port USB 3 belakang/depan terbaca penuh baik di kecepatan USB 2.0 maupun USB 3.x.

---

## 3. Layout Penyimpanan (`diskutil`)

| Disk | Perangkat | Skema & Partisi | Keterangan |
| :--- | :--- | :--- | :--- |
| **`disk0`** | PNY CS1031 500GB NVMe SSD | Windows (`disk0s1` 104.9 MB ESP) | Partisi EFI Windows dibiarkan utuh / tidak disentuh |
| **`disk1`** | RX7 2.5 256GB SATA SSD | `disk1s1` (255.7 GB APFS Container `disk2`) + `disk1s2` (358.6 MB FAT32 `EFI`) | Partisi boot macOS Sequoia `15.8.5 (24H350)` mandiri |
| **`disk3` – `disk5`** | HDD Sekunder (`OOS1500G128M`, `ST250DM000-1BD141`, `TOSHIBA MK2555GSX H`) | MBR / GPT | Drive data sekunder |

> [!TIP]
> **Auto-Mount EFI Dinonaktifkan di macOS (`disk1s2`)**
> Partisi EFI SSD SATA (`UUID=DF7D453F-0A86-3E83-A33D-D6159E6072A4`) tidak di-mount otomatis saat startup berkat entri `/etc/fstab`:
> `UUID=DF7D453F-0A86-3E83-A33D-D6159E6072A4 none msdos rw,noauto`

---

## 4. Struktur Folder EFI & Daftar Modul (`EFI/OC/`)

```text
EFI/
├── BOOT/
│   └── BOOTx64.efi
└── OC/
    ├── config.plist
    ├── ACPI/
    │   ├── SSDT-CPUR.aml
    │   ├── SSDT-EC.aml
    │   ├── SSDT-HPET.aml
    │   ├── SSDT-SLEEP.aml
    │   └── SSDT-USBX.aml
    ├── Drivers/
    │   ├── AudioDxe.efi          # (Disabled di repo; aktif di SSD harian)
    │   ├── HfsPlus.efi
    │   ├── OpenCanopy.efi
    │   ├── OpenRuntime.efi
    │   └── ResetNvramEntry.efi
    ├── Kexts/
    │   ├── AMDRyzenCPUPowerManagement.kext (0.7.2)
    │   ├── AirportItlwm.kext (2.4.0)
    │   ├── AppleALC.kext (1.9.8)
    │   ├── AppleMCEReporterDisabler.kext (1.2)
    │   ├── BlueToolFixup.kext (2.7.2)
    │   ├── IntelBTPatcher.kext (2.4.0)
    │   ├── IntelBluetoothFirmware.kext (2.4.0)
    │   ├── Lilu.kext (1.7.2)
    │   ├── NVMeFix.kext (1.1.3)
    │   ├── NootRX.kext (1.0.0)
    │   ├── RealtekRTL8111.kext (3.0.0)
    │   ├── RestrictEvents.kext (1.1.6)
    │   ├── SMCAMDProcessor.kext (1.0.1)
    │   ├── SMCRadeonSensors.kext (2.4.0)
    │   ├── USBToolBox.kext (1.2.0)
    │   ├── UTBDefault.kext       # (Ada di folder, TIDAK diaktifkan di config.plist)
    │   ├── UTBMap.kext (1.1)
    │   ├── VirtualSMC.kext (1.3.8)
    │   └── itlwm.kext (2.3.0)    # (Ada di folder, TIDAK diaktifkan di config.plist)
    └── Tools/
        └── OpenShell.efi
```

---

## 5. Konfigurasi Repo vs Boot Harian SSD SATA (`disk1s2`)

Untuk menjaga repository tetap aman, mudah di-debug, dan bersih dari serial SMBIOS pribadi, [EFI/OC/config.plist](EFI/OC/config.plist) di repository menyimpan konfigurasi dasar/troubleshooting, sedangkan EFI pada SSD SATA (`disk1s2`) memiliki beberapa penyesuaian harian:

| Pengaturan | Konfigurasi Repo (`EFI/OC/config.plist`) | Konfigurasi Harian SSD SATA (`disk1s2`) |
| :--- | :--- | :--- |
| **SMBIOS (`PlatformInfo -> Generic`)** | `MacPro7,1` dengan placeholder netral (`W00000000001`, `M0000000000000001`, UUID nol, `ROM = ESIzRFVm`) | `MacPro7,1` dengan serial & UUID aktif mesin |
| **Verbose & Debug Log** | Aktif (`-v`, `Misc -> Debug -> Target = 3`) | Nonaktif / quiet boot (`Target = 0`) |
| **OpenCore Picker** | `ShowPicker = True`, `ScanPolicy = 0`, `Timeout = 5` | `ShowPicker = False`, `PollAppleHotKeys = True`, `ScanPolicy = 983299` (`0x0F0103`), `EFI/BOOT/.contentVisibility = Disabled` |
| **RestrictEvents (`revpatch`)** | `revpatch=cpuname,pci,sbvmm` | `revpatch=cpuname,pci` (tanpa `sbvmm` untuk menyembunyikan update OTA Tahoe) |
| **Boot Chime (`UEFI -> Audio`)** | `AudioDxe.efi = False`, `AudioSupport = False`, `PlayChime = Disabled` | `AudioDxe.efi = True`, `AudioSupport = True`, `PlayChime = Enabled` *(belum diuji reboot)* |
| **`DmgLoading`** | `Signed` | `Any` |

### Pengaturan Inti yang Disamakan di Keduanya
- **ACPI Patches (`Enabled = True`, total 20):** 6 patch dasar (`HPET _STA/XSTA`, `HPET _CRS/XCRS`, `PIC IRQ 2`, `TMR IRQ 0`, `RTC0 IRQ 8`, `AZAL -> HDEF`) + 14 patch sleep/wake (`Method(GPRW,2) -> XPRW`, `PTXH/PT20/PT24/PT26/PT27/PT28/PT29._PRW -> XPRW`, `SWUS/SWDS._PRW -> XPRW` pada `ArticDGP`, `_GPE._L02/_L08/_L0D/_L14 -> XLxx`, dan `_PTS(1) -> ZPTS`).
- **ACPI Quirks:** `ResetHwSig = True`, `ResetLogoStatus = True`.
- **Booter Quirks:** `EnableWriteUnprotector = True`, `DevirtualiseMmio = False`, `RebuildAppleMemoryMap = False`, `SetupVirtualMap = False`, `SyncRuntimePermissions = False`, **`ResizeAppleGpuBars = 0`** *(support Above 4G Decoding + ReBAR/SAM ON di BIOS; `UEFI -> Quirks -> ResizeGpuBars = -1`)* .
- **Kernel Quirks:** `DummyPowerManagement = True`, `ExtendBTFeatureFlags = True`, `PanicNoKextDump = True`, `PowerTimeoutKernelPanic = True`, `ProvideCurrentCpuInfo = True`, `ThirdPartyDrives = True`, `XhciPortLimit = False`.
- **Security:** `AllowSetDefault = True`, `ExposeSensitiveData = 14` (`0x0E`), `SecureBootModel = Disabled`, `Vault = Optional`.
- **NVRAM (`4D1FDA02-...` & `7C436110-...`):** `acpi-cpu-frequency = 3900000000` (tidak masuk `NVRAM -> Delete` agar tersimpan persisten), `revcpuname = AMD Ryzen 5 5600G`, `EnableTRIM = <01000000>`, `swd_panic=1`, `alcid=11`, `revcpu=1`, `itlwm_cc=ID`, `csr-active-config = <00000000>`, `prev-lang:kbd = en-US:0` *(`npci=0x3000` dihapus agar tidak bentrok dengan `Above 4G Decoding = Enabled`)* .

---

## 6. Known Issues & Workaround

### 1. Virtualisasi Hardware AMD-V / SVM (`kern.hv_support: 0`)
- **Penyebab:** `Apple Hypervisor.framework` dan `Virtualization.framework` di macOS x86 hanya mendukung instruksi **Intel VT-x (`VMX`)**, sedangkan CPU AMD Ryzen 5 5600G memakai **AMD-V (`SVM`)** sehingga `sysctl kern.hv_support` bernilai `0` (bahkan jika *SVM Mode* sudah aktif di BIOS).
- **Dampak:** Aplikasi yang bergantung pada `Hypervisor.framework` (Docker Desktop, OrbStack, Lima `vz`, UTM mode *Apple Virtualization*, VMware Fusion, Parallels Desktop, Android Emulator) tidak mendapatkan akselerasi hardware secara bawaan di branch `main`.
- **Workaround:**
  - **Opsi aman (tanpa kext eksperimental):** Gunakan **Colima / Lima + QEMU (`TCG`)** atau **UTM** mode emulasi software, atau jalankan VM/Docker/WSL2 di **Windows** dual-boot agar memakai AMD-V native.
  - **Opsi akselerasi hardware eksperimental (branch terpisah):**
    - **`branch amdvirt`:** Menyertakan `AMDVirt.kext v0.1.0` (`liamhnam/AMDVirt`, alpha) tanpa boot-arg tambahan untuk Docker Desktop, Lima (`vz`), dan UTM/QEMU (Linux).
    - **`branch ryzenhv`:** Menyertakan `RyzenHV.kext v0.7.8` (`OverlordDev/ryzen-hypervisor.framework`, eksperimental mode native `rhv_hv=1`) untuk Docker Desktop `4.97.0`, Parallels Desktop `26.5.0`, VirtualBox `7.x`, dan QEMU `-accel hvf`.
    - Wajib uji kedua branch eksperimental lewat **USB EFI cadangan** terlebih dahulu sebelum dipakai di SSD harian.

### 2. Sleep Mode — Half-Working (`SSDT-SLEEP.aml`)
- **Status Saat Ini (*Half-Working*):** PC berhasil masuk state S3 (`ACPI SLEEP`) dan bangun kembali ke macOS **tanpa restart maupun panic**, dan `PMRD` sudah tidak mencatat wake event dari `PTXH` (`0xe00002e9` / `save state failed` juga hilang). Namun PC masih **auto-wake dalam ~1–2 detik** setelah masuk S3 (`Wake reason: ?`), sehingga belum bisa tidur lama.
- **Perbaikan yang Sudah Diterapkan:**
  - `ACPI -> Quirks -> ResetHwSig = True` (mengatasi restart saat transisi S3).
  - `SSDT-SLEEP.aml` + 14 patch ACPI (`GPRW`/`_PRW` → `XPRW`, `_GPE._L02/_L08/_L0D/_L14` → `XLxx`, dan `_PTS` → `ZPTS` untuk membersihkan `PME_En`/`PME_Status` pada `PTXH` saat Darwin S3; Windows/Linux tetap memakai metode asli).
  - `UTBMap.kext`: `PTXH -> HS09` (ARGB LED Controller) diset ke `UsbConnector = 255` (Internal), bersama `HS03` (Intel Bluetooth `255`).
- **Workaround / Uji Lanjutan:**
  - Untuk harian sementara agar tidak loop sleep-wake, set `sudo pmset -a powernap 0 womp 0 hibernatemode 0 sleep 0` dan gunakan *Shut Down* bila tidak dipakai.
  - Untuk troubleshooting lanjutan hardware/BIOS: cabut sementara dongle USB eksternal/kabel LAN lalu uji Sleep, dan cek BIOS (`ErP Ready = Enabled`, `Wake on USB/LAN/PCIe = Disabled`, `AMD fTPM = Disabled`).

### 3. RX 6700 XT (Navi 22 / `NootRX`) & Akselerasi Media/GPU
- **VDA vs VideoToolbox:** API lawas `VDADecoder` (`-12473`) tidak aktif, tetapi **VideoToolbox** H.264 dan HEVC (decode & hardware encode) berjalan penuh; **VP9** dan **AV1** selalu memakai decode CPU karena driver `AMDRadeonX6000` macOS tidak mengekspos keduanya.
- **FairPlay DRM & MoltenVK:** Konten FairPlay di Safari umumnya *black screen*/crash di Navi 22 (gunakan Chrome/Chromium untuk streaming software DRM; perhatikan kemungkinan artefak hijau/pink saat DRM berjalan di background), dan beban shader berat Vulkan → Metal (MoltenVK, misalnya di emulator `rpcs3`) dapat memicu `GPU Reset`.

### 4. Wi-Fi `AirportItlwm` & Monitor Eksternal HDMI
- **Wi-Fi lambat muncul / susah konek awal:** Gunakan `itlwm_cc=ID` (sudah aktif di `boot-args`) dan atur **Private Wi-Fi Address → Off** di *System Settings → Wi-Fi → Details...* pada jaringan yang bermasalah saat handshake DHCP/asosiasi awal.
- **Kontrol Brightness & Volume Monitor HDMI LG:** macOS tidak menyediakan slider brightness/volume bawaan untuk monitor eksternal HDMI standar; aktifkan **DDC/CI** di OSD monitor LG lalu gunakan aplikasi seperti **MonitorControl** atau **BetterDisplay**.

### 5. Jam Windows Dual-Boot Selisih 8 Jam
- macOS menyimpan jam BIOS sebagai UTC sedangkan Windows default membaca sebagai Local Time (`Asia/Makassar` / `+08:00`). Jalankan [fix-windows-utc-time.bat](fix-windows-utc-time.bat) sebagai Administrator di Windows untuk menyetel `RealTimeIsUniversal = 1`.

---

## 7. Catatan Kesiapan macOS Tahoe (`macOS 26` / `Darwin 25.x`)

- **Komponen yang sudah mendukung Darwin 25.x:** OpenCore `1.0.8`, `Lilu.kext v1.7.2`, dan patch kernel AMD Vanilla di `config.plist` (`MaxKernel = 25.99.99`).
- **Keterbatasan di Tahoe:**
  1. `AirportItlwm.kext v2.4.0` saat ini dibatasi hingga `MaxKernel = 24.99.99` (macOS Sequoia); di Tahoe perlu beralih ke `itlwm.kext` + aplikasi HeliPort.
  2. macOS Tahoe menghapus `AppleHDA.kext` bawaan, sehingga audio analog via `AppleALC.kext` memerlukan *workaround* tambahan (seperti `VoodooHDA` atau injeksi ulang `AppleHDA`) apabila ingin upgrade ke Tahoe.

---

## 8. Checklist Sebelum Memakai Config Repo
1. Generate SMBIOS `MacPro7,1` baru (`SystemSerialNumber`, `MLB`, `SystemUUID`, dan `ROM`) menggunakan GenSMBIOS sebelum boot atau sebelum login layanan Apple.
2. Validasi perubahan `config.plist` dengan `ocvalidate`.
3. Jika hendak melakukan instalasi bersih atau debugging awal, biarkan `ShowPicker = True` dan flag `-v` tetap aktif hingga sistem stabil.

---

## 9. Credits
- **[Acidanthera](https://github.com/acidanthera)** — OpenCore, `Lilu`, `VirtualSMC`, `AppleALC`, `RestrictEvents`, `NVMeFix`, `BrcmPatchRAM` (`BlueToolFixup`), `AppleMCEReporterDisabler`, `OcBinaryData`
- **[Dortania](https://dortania.github.io/)** — Panduan OpenCore Desktop & `SSDT-CPUR`
- **[AMD-OSX](https://github.com/AMD-OSX/AMD_Vanilla)** — Patch kernel `AMD_Vanilla` untuk prosesor AMD Ryzen
- **[ChefKissInc](https://chefkiss.dev/)** — `NootRX` (dukungan Navi 22 / RX 6700 XT) & `SMCRadeonSensors`
- **[OpenIntelWireless](https://github.com/OpenIntelWireless)** & **[laobamac](https://github.com/laobamac/itlwm)** — `AirportItlwm` (target macOS Sequoia), `itlwm`, `IntelBluetoothFirmware`, `IntelBTPatcher`, & `HeliPort`
- **[trulyspinach](https://github.com/trulyspinach/SMCAMDProcessor)** — `AMDRyzenCPUPowerManagement`, `SMCAMDProcessor`, & AMD Power Gadget/Tool
- **[USBToolBox](https://github.com/USBToolBox/kext)** — `USBToolBox` & pemetaan port USB (`UTBMap`)
- **[CorpNewt](https://github.com/corpnewt/SSDTTime)** — `SSDTTime` (`SSDT-EC`, `SSDT-HPET`, `SSDT-USBX`, dan IRQ patches)
- **[Mieze](https://github.com/Mieze/RTL8111_driver_for_OS_X)** — `RealtekRTL8111` Ethernet driver
- **[liamhnam](https://github.com/liamhnam/AMDVirt)** & **[OverlordDev](https://github.com/OverlordDev/ryzen-hypervisor.framework)** — `AMDVirt` (branch `amdvirt`) & `RyzenHV` (`ryzen-hypervisor.framework`, branch `ryzenhv`)
