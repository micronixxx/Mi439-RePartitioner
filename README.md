# Mi439 RePartitioner

**A flashable tool for Mi439 Devices to resize system partition while preserving vendor space**

---
## Downloads
[![Latest Release](https://img.shields.io/badge/download-latest-blue)](https://github.com/Micronixxx/Mi439-RePartitioner/releases/latest)
- `Mi439_RePartitioner.zip` - Main tool
- `Mi439_restore_original_partition_table.zip` - Stock layout restore

---

## Features
- **Dynamic System Resizing** - Choose 1 GB to 20 GB from an on-screen list with the volume keys
- **Safety First** - Maintains original partition alignment
- **Restore Support** - Return to the exact stock partition table
- **TWRP Compatible** - Works with custom recoveries
- **Auto-Formatting** - Creates fresh EXT4 filesystems

---

## Quick Start

### Prerequisites
- Unlocked bootloader
- Custom recovery
- **Backup important data!**

### Installation

> **Backup important data first** - both ZIPs format partitions.

1. **Repartition (choose system size)**
   - Boot into recovery.
   - `Install → Mi439_repartition.zip`
   - The script shows a list from 1 GB to 20 GB:
     - **Volume Up** - move up (towards 1 GB)
     - **Volume Down** - move down (towards 20 GB)
     - **Power** - select and start
   - System, vendor and userdata are recreated, then formatted.

2. **Restore stock layout**
   - Boot into recovery.
   - `Install → Mi439_restore_original_partition_table.zip`
   - Restores the real stock layout: system 4.5 GiB, vendor 1.5 GiB, cust 832 MiB, userdata to the end of the disk. Partitions are formatted and recovery is rebooted.

---

## Critical Warnings
- **BREAKS DYNAMIC PARTITION SUPPORT**
  - After flashing repartition ZIP:
    - **Can't install** dynamic ROMs
    - **Must flash restore ZIP** first

- **Repartitioning Rules**:
  - **Always restore** before changing sizes again
  - **Never skip** format/verification steps

---

## Support
**Found a bug?** Open an [issue](https://github.com/Micronixxx/Mi439-RePartitioner/issues)

---

## Credits
- Developed by **[Nima Fanniasl](https://smartnima.com)**
- Forked by **[Micronix](https://t.me/micr0nix)**
