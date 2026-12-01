# Windows 10 Pro Clean Installation & System Verification SOP

End-to-end Windows 10 Pro clean installation SOP, verification checks, and video walkthrough for Desktop Support portfolio.

## Video Walkthrough

[![Windows 10 Pro Clean Installation for Modern PC](https://img.youtube.com/vi/mQC_sXzN3Dc/0.jpg)](https://youtu.be/mQC_sXzN3Dc)

- **Watch Full Walkthrough:** [Windows 10 Pro Clean Installation for Modern PC](https://youtu.be/mQC_sXzN3Dc)

---

## Tools & Requirements
- Official Windows 10 64-bit ISO / Microsoft Media Creation Tool
- Bootable USB Flash Drive (8 GB+ formatted via Rufus / Media Creation Tool)
- Target Desktop / Laptop System (UEFI / Legacy BIOS access)

---

## Standard Operating Procedure (SOP)

### 1. Pre-Installation & Data Safety Check
- Verified system architecture (64-bit) and boot firmware mode (**UEFI / GPT** vs. **Legacy BIOS / MBR**).
- Confirmed backup of user directories (`Desktop`, `Documents`, `Downloads`) before modifying system partitions.
- Prepared bootable USB media and confirmed network/chipset driver availability.

### 2. BIOS/UEFI Boot & Clean Drive Partitioning
- Entered firmware boot menu and prioritized the bootable USB installation drive.
- Performed a **Custom: Install Windows only (advanced)** setup.
- Removed old OS partitions cleanly and initialized unallocated space so Windows created fresh **EFI**, **MSR**, **Primary (NTFS)**, and **Recovery** partitions.

### 3. Out-of-Box Experience (OOBE) & System Configuration
- Completed regional, keyboard, and local user account setup.
- Configured display resolution, power plan, and Windows Update baseline.

### 4. Driver Installation & Post-Install Verification
- Installed and updated chipset, graphics, audio, and network drivers.
- Verified system health using built-in administrative tools:
  - `winver` — Confirmed installed Windows 10 Pro build and version.
  - `devmgmt.msc` — Verified zero missing drivers or hardware conflicts in Device Manager.
  - `diskmgmt.msc` — Confirmed healthy NTFS partition layout and boot volumes.
  - `sfc /scannow` — Verified operating system file integrity.
