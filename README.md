# Running a Mobile RTX 4070M (`AD106M`) Display GPU Alongside 4× A100 80GB PCIe on Gigabyte C621 AORUS XTREME (BIOS + GRUB + Linux Guide)

This document captures the full root-cause analysis, **BIOS-side patching guide** (for Gigabyte C621 AORUS XTREME and similar Intel Skylake-E / Purley / AMI Aptio V boards), **GRUB ECAM 64 MiB BAR1 workaround**, **Linux PCIe ASPM / Mobile Runtime D3 / S0ix fixes**, and **A100 compute-stack isolation** applied and verified on this host.

---




## 1. Hardware & Symptom Summary

| Component | Verified Value |
| --- | --- |
| Motherboard | Gigabyte `C621 AORUS XTREME` (Intel Skylake-E / C621 Purley platform) |
| BIOS | American Megatrends Inc. `F4b` (08/22/2024, modded for POST / MMIO) |
| ECAM (MCFG) Base | `0x80000000` (PCI domain `0000`, buses `00–ff`) |
| Compute GPUs | 4× NVIDIA A100 80GB PCIe (`10de:20b5`, `03:00.0`, `65:00.0`, `66:00.0`, `b3:00.0`), `gpu_unlock` + `170tune` |
| Display GPU | NVIDIA `AD106M` GeForce RTX 4070 Max-Q / Mobile (`10de:2860`, Subsystem Acer `1025:1731`, VBIOS `95.06.34.40.22`) at `17:00.0` (root port `16:02.0`) |
| Kernel / Driver | Linux `7.3.3-070303-generic`, `nvidia-open` `620.70.10`, GNOME Wayland (`gdm3`) |

### What Actually Failed
1. **POST / Resource Allocation (BIOS-level):** Stock C621/Purley BIOSes frequently fail POST or fail to allocate large PCIe prefetchable BARs (`Above 4G` / `MMIOH`) when combining multiple 80 GB compute cards (large BAR1) with a modern ReBAR-capable GPU. Flashing the modded `F4b` BIOS resolved POST.
2. **OS Display Freeze / Bus Drop (`Xid 79`) on Linux:**
   - `nvidia-open` `620.70.10` **does** support `AD106M` (`10de:2860`) alongside the 4× A100s.
   - In 4070M-only boots (`journalctl -b -1/-2/-7`), PCI BAR allocation, `nvidia-open`, `nvidia-modeset`, `nvidia-drm`, `fb0`, and `gnome-shell` all initialized normally.
   - **2–4 seconds after `gnome-shell` started** (~11 s after `nvidia-drm` load), the RTX 4070M dropped off the PCIe bus during an idle/power-state timer (`IdleTimerProc [nvidia_modeset]`):
     ```text
     NVRM: Xid (PCI:0000:17:00): 79, GPU has fallen off the bus.
     NVRM: Xid (PCI:0000:17:00): 154, GPU recovery action changed from 0x0 (None) to 0x1 (PF FLR)
     nvidia-modeset: ERROR: GPU:0: Error while waiting for GPU progress: 0x0000c67e:6
     ```
   - **Why booting with a GT 1030 (`GP108`) masked the issue:** `GP108` is unsupported by `nvidia-open` and ran unaccelerated `simpledrm`, leaving the 4070M headless without active display/modeset transitions.
3. **Root Causes Identified on the Live System:**
   - **Mobile Runtime D3 (`NVreg_DynamicPowerManagement=3`) + Laptop S0ix (`NVreg_EnableS0ixPowerManagement=1`)** were active on the mobile `AD106M` PCI ID inside a desktop/workstation PCIe slot that lacks laptop ACPI `_PR3` / D3cold / EC power rails.
   - **PCIe ASPM L1 + Clock Power Management (`ClockPM+`)** were enabled on both the Skylake-E root port (`16:02.0`) and the RTX 4070M (`17:00.0`).
   - **8 GiB BAR1** on the RTX 4070M competed for MMIOH space alongside the 4× A100s.
   - **`nvidia-power-limit.service`** ran a global `nvidia-smi -pl 300`, which failed with exit code `2` on the 4070M (valid range `20–140 W`) and aborted before configuring A100 GPUs 2–4.

---

## 2. How to Patch This BIOS-Side (Gigabyte C621 AORUS XTREME & Similar Purley / Skylake-E AMI Aptio V Boards)

On Intel C621 / Skylake-E / Purley boards (AMI Aptio V), both the **MMIOH / ReBAR resource exhaustion** and the **PCIe ASPM L1 / ClockPM pre-enablement** originate in the Intel IIO / Reference Code (RC) firmware configuration, where many critical setup menus are hidden by default.

### 2.1 Why BIOS-Side Patching Matters (Even When Using `pcie_aspm=off` in Linux)
On this board, even with `pcie_aspm=off` on the Linux kernel command line, `sudo lspci -Dvv -s 0000:16:02.0` and `0000:17:00.0` still showed:
```text
0000:16:02.0 ... LnkCtl: ASPM L1 Enabled; RCB 64 bytes, LnkDisable- CommClk+
0000:17:00.0 ... LnkCtl: ASPM L1 Enabled; RCB 64 bytes, LnkDisable- CommClk+
```
That happens because **Linux's `pcie_aspm=off` stops the kernel from changing or engaging OS ASPM policy, but does not clear `ASPM L1` bits that the BIOS already wrote to `LnkCtl` during IIO link training** (whereas Linux *does* avoid engaging `ClockPM` and RTD3). Disabling ASPM and ClockPM **in BIOS** prevents firmware from arming `ASPM L1` on the root port and endpoint in the first place.

### 2.2 Required BIOS Settings (Hidden in AMI Aptio V on Many C621 Boards)

#### A. MMIOH, Above 4G Decoding, and Resizable BAR (Fixes POST & BAR1 Allocation)
Path in AMI Aptio V (`IntelRCSetup` / `Socket Configuration` → `IIO Configuration` / `Common RefCode Configuration` & `PCI Subsystem Settings`):

| Setting | Recommended Value | Why |
| --- | --- | --- |
| **Above 4G Decoding** | `Enabled` | Allows 64-bit prefetchable BARs above 4 GiB. |
| **MMIO High Base** | `56T` or `40T` or `1T` (keep within CPU physical address space; Skylake-E = 46-bit / 64 TiB) | Sets the 64-bit MMIOH ceiling/base for IIO stacks so multi-GPU BARs do not collide with system RAM. |
| **MMIO High Granularity Size** | `256G` or `512G` (or `64G` if all BAR1s are capped to 64 MiB) | Default `1G`/`4G` granularity exhausts per-stack MMIOH windows when 4× 80 GB GPUs + 1× 8 GB GPU are installed. |
| **MMIOH Size / Per-Stack Allocation** | Large enough for all installed BAR1s (or leave headroom for 64 MiB BAR1s) | Prevents BIOS `Out of Resources` POST hang / unassigned `Region 1`. |
| **Re-Size BAR Support** | `Disabled` (if you want 64 MiB/256 MiB small BARs) or cap with `ReBarDxe` / GRUB ECAM | Stops firmware from requesting max 8 GiB / 128 GiB BAR1 across all cards when MMIOH is tight or UEFI GOP misbehaves. |
| **CSM Support** | `Disabled` (Pure UEFI) | Required for reliable Above 4G MMIO allocation and clean UEFI GOP (`BOOTFB`) handoff. |
| **Option ROM Policy (Compute Slots)** | `Do not launch` / `UEFI Only` on compute slots; `UEFI` on display GPU slot | Prevents UEFI OpROM memory exhaustion when 5 GPUs are populated. |

#### B. PCIe ASPM L1, L1 Substates, and ClockPM (Prevents Mobile GPU Bus Drop)
Path in AMI Aptio V (`Socket Configuration` → `IIO Configuration` → `Socket 0 Configuration` → each active `IOU` / `Port`, plus `PCH-IO Configuration` and `ACPI Settings`):

| Setting | Recommended Value | Why |
| --- | --- | --- |
| **PCIe ASPM Support (Global / IIO)** | `Disabled` | Stops IIO DXE/PEI from enabling L0s/L1 on CPU PCIe root ports (`16:02.0`, `64:00.0`, `64:02.0`, `b2:02.0`). |
| **Per-Port ASPM (`Link ASPM`)** | `Disabled` (do **not** leave on `Auto` or `L1`) | Explicitly keeps `LnkCtl[1:0] = 00` on the display GPU's root port (`16:02.0`) and endpoint (`17:00.0`). |
| **L1 Substates (`L1.1` / `L1.2`)** | `Disabled` | Prevents deep L1.x power states on mobile PCIe endpoints in desktop slots. |
| **PCIe Clock Power Management (`ClockPM` / `CLKREQ#`)** | `Disabled` | Prevents clock gating (`LnkCtl[8]`) when desktop slots lack laptop `CLKREQ#` wiring. |
| **PCH PCIe ASPM / DMI Link ASPM** | `Disabled` | Keeps PCH-attached slots (e.g. `00:1c.4` → `03:00.0`) free of ASPM transitions too. |
| **Native ASPM / PCIe Native Power Management** | `Disabled` | Prevents ACPI `_OSC` from handing ASPM control back to the OS. |

### 2.3 Two Ways to Patch Hidden BIOS Settings on C621 / AMI Aptio V

#### Method 1 — Permanent BIOS Mod (AMIBCP + Flash, Same Workflow as `F4b` Mod)
1. Dump or obtain the vendor ROM (e.g., Gigabyte `F4b`).
2. Open the ROM in **AMIBCP** (v5.x for Aptio V):
   - Navigate to `Setup Configuration` → `Chipset` / `Socket Configuration` → `IIO Configuration`, `Common RefCode Configuration`, `PCH-IO Configuration`, and `PCI Subsystem Settings`.
   - Set **Access/Use** to `USER` (and unhide parent forms/menus) for:
     - `Above 4G Decoding`, `MMIO High Base`, `MMIO High Granularity Size`, `Re-Size BAR Support`
     - `PCIe ASPM Support`, per-port `ASPM`, `L1 Substates`, `Clock Power Management`, `Native ASPM`
   - Optionally change **Optimal** / **Failsafe** defaults directly in AMIBCP so they survive CMOS resets!
3. Save the ROM and flash via Q-Flash / FPT / SPI programmer (`C621AORUSXTREME_MOD - Copy.F4b`).
   - *Tip:* If a board's BIOS lacks a ReBAR cap or stubbornly expands BAR1, you can either keep the GRUB ECAM resize (Section 3) or inject a small DXE driver (`ReBarDxe` / custom PCIe cap DXE) before `BdsDxe`.

#### Method 2 — NVRAM Variable Patch Without Reflashing (`UEFITool` + `ifrextractor` + `modGRUBShell` `setup_var`)
If you do not want to re-flash the SPI chip:
1. Open your BIOS ROM in **UEFITool NE**, search for Unicode text `MMIO High` or `ASPM`, and extract the `Setup` module's `PE32 image section` (`Setup.sct`).
2. Decode its IFR tables:
   ```bash
   ifrextractor Setup.sct verbose
   ```
3. Search the generated `Setup.sct.txt` for the exact `VarStore` name (`Setup` or `IntelSetup` or `SocketIioConfig`) and `VarOffset` (hex) + option values (`0x0` = Disabled, etc.) for:
   - `PCIe ASPM Support` / per-port `ASPM`
   - `Clock Power Management` / `L1 Substates`
   - `MMIO High Base` / `MMIO High Granularity Size` / `Above 4G Decoding`
4. Boot **modGRUBShell** (`BOOTX64.EFI` on a FAT32 USB) and read/write the NVRAM variables directly:
   ```text
   # Always read first to confirm the current value matches what you expect!
   setup_var_cv SocketIioConfig 0x<OFFSET> 0x1
   setup_var_cv SocketIioConfig 0x<OFFSET> 0x1 0x00
   ```
   *(Note: NVRAM edits are instant and reversible, and reset back to firmware defaults on a CMOS clear.)*

#### Optional Pre-Boot Fallback — Clearing `LnkCtl` ASPM & ClockPM via GRUB ECAM
If a motherboard locks BIOS flashing and hides NVRAM vars, GRUB `memrw` can also clear `LnkCtl` bits `[1:0]` (ASPM) and bit `8` (ClockPM) directly via ECAM before Linux boots:
- Find the PCIe Express Capability offset (`cap`) from `sudo lspci -Dvv -s <BDF>` (look for `Capabilities: [XX] Express`).
- `LnkCtl` is at `cap + 0x10` (16-bit word).
- Mask to clear ASPM (`0x0003`) + ClockPM (`0x0100`): write `0x0000` with mask `0x0103` using GRUB `write_word <ecam_addr> 0x0000 0x0103` on the endpoint first, then the root port.

---

## 3. GRUB ECAM 64 MiB BAR1 Enforcement (GA100 + Mobile AD106M)

### 3.1 Verified AD106M (`10de:2860`) Physical ReBAR Register Layout
Verified with `sudo lspci -Dvv -d 10de:2860` and `sudo setpci`:

| Offset | Register | Initial Value | Purpose / Write |
| --- | --- | --- | --- |
| `+0x000` | Vendor/Device ID | `0x286010de` | Guard check (`10de:2860`) |
| `+0x004` | PCI Command | `0x0507` | Bit 1 (`0x0002`) = Memory Space Enable |
| `+0xbb0` | Physical ReBAR Cap Header | `0xc1c10015` | Low 16 bits = `0x0015` (`15` in GRUB `read_word`) |
| `+0xbb8` | BAR0 Control | `0x00000460` | 16 MiB |
| `+0xbc0` | **BAR1 Control** | `0x00000d01` | Low 3 bits = `1` (BAR1), bits 12:8 = `0x0d` (8 GiB). Supported: `64MB..8GB`. Write `0x00000600` mask `0x00001f00` → `0x00000601` (**64 MiB**). |
| `+0xbc8` | BAR3 Control | `0x00000503` | 32 MiB |

ECAM formula (base `0x80000000`): `base + (bus << 20) + (dev << 15) + (fn << 12)`:
- `0000:17:00.0` (4070M alone): cfg `0x81700000`, cmd `0x81700004`, rebar `0x81700bb0`, bar1 `0x81700bc0`
- `0000:18:00.0` (4070M with another GPU in slot 1): cfg `0x81800000`, cmd `0x81800004`, rebar `0x81800bb0`, bar1 `0x81800bc0`

### 3.2 Critical UEFI GOP (`BOOTFB`) Safety Rule for a Boot Display GPU
Unlike headless GA100s (where leaving PCI Command bit 1 `Mem Enable` cleared until Linux re-enables it is harmless), when the RTX 4070M is the **primary UEFI GOP display adapter**, GRUB renders `echo` output directly into `BOOTFB` (3 MiB at BAR1 offset `+0x0`).
- **Rule:** Save original PCI Command (`+0x004`), clear bit 1 (`0x0002`), write `0x00000600`/`0x00001f00` to `+0xbc0`, and **immediately restore bit 1 (`0x0002`) before calling any `echo`**. Because the 8 GiB BAR base is automatically 64 MiB-aligned and `BOOTFB` is only 3 MiB at `+0x0`, the framebuffer stays valid through the shrink!

### 3.3 GRUB Files Applied
- **`/boot/grub/custom.cfg`** (backup: `/boot/grub/custom.cfg.bak.20261210184639`):
  - Added guarded `ad106m_set_bar1_64m` (handles both `0000:17:00.0` and `0000:18:00.0`, silently skipping whichever slot does not hold `286010de`).
  - Kept `ga100_set_bar1_64m` on all 4× A100s (`03:00.0`, `65:00.0`, `66:00.0`, `b3:00.0`).
  - Created default menu entry `ga100-ad106m-bar1-64m-7.3.3-070303-generic` with `pcie_aspm=off` and **no `nomodeset`**.
  - Kept the previous working `ga100-bar1-64m-7.3.3-070303-generic` entry as a fallback.
  - *GRUB scripting gotcha:* Always wrap GRUB `regexp` patterns in **single quotes** (`'^[0-9a-f]*[19]$'`), never double quotes (GRUB treats `$` inside double quotes as variable expansion). Always validate with `sudo grub-script-check /boot/grub/custom.cfg`.
- **`/etc/default/grub`** (backup: `/etc/default/grub.bak.20261210184639`):
  ```text
  GRUB_DEFAULT=saved
  GRUB_CMDLINE_LINUX_DEFAULT="quiet splash pcie_aspm=off intel_iommu=on iommu=pt iomem=relaxed gpu_unlock.targets=all"
  ```
- Ran `sudo update-grub` and `sudo grub-set-default ga100-ad106m-bar1-64m-7.3.3-070303-generic`.
- Verified `nomodeset` appears **only** in Ubuntu's auto-generated `(recovery mode)` entries.

---

## 4. Linux Kernel & `nvidia-open` Fixes (ASPM + ClockPM + Mobile RTD3 + S0ix)

### 4.1 Disable Kernel PCIe ASPM & ClockPM Management
Added `pcie_aspm=off` to the kernel command line in `/etc/default/grub` and `/boot/grub/custom.cfg`.
- Prevents the Linux PCIe subsystem from engaging ASPM transitions or ClockPM (`ClockPM-` verified on `17:00.0` after reboot).

### 4.2 Disable Mobile Runtime D3 (`RTD3`) & Laptop `S0ix` in `nvidia-open`
**Why this was the decisive fix for `Xid 79`:**
On mobile Ada (`AD106M`), `nvidia-open` defaults to:
- `NVreg_DynamicPowerManagement=3` (fine-grained Runtime D3 power gating)
- `NVreg_EnableS0ixPowerManagement=1` (from `/usr/lib/modprobe.d/nvidia-graphics-drivers.conf`)

In a desktop/server C621 slot without laptop ACPI `_PR3` / D3cold power sequencing, triggering RTD3/S0ix when display idle timers fire causes the GPU to fall off the PCIe bus (`Xid 79`).

#### Critical `kmod` Precedence Pitfall (Do NOT Use a Separate `99-*.conf` Name!)
- Placing `options nvidia NVreg_EnableS0ixPowerManagement=0` in `/etc/modprobe.d/99-rtx4070m-stability.conf` **fails silently** because `kmod` reads non-shadowed `/usr/lib/modprobe.d/nvidia-graphics-drivers.conf` *after* `/etc/modprobe.d/99-*.conf`, so the package's `NVreg_EnableS0ixPowerManagement=1` wins!
- **Correct solution:** Shadow the exact filename at **`/etc/modprobe.d/nvidia-graphics-drivers.conf`**:
  ```conf
  # Shadows /usr/lib/modprobe.d/nvidia-graphics-drivers.conf to disable mobile
  # RTD3 / S0ix power management (prevents RTX 4070M AD106M Xid 79 fall-off-bus
  # in desktop PCIe slots lacking laptop ACPI _PR3/D3cold power rails).

  blacklist nouveau
  blacklist lbm-nouveau
  blacklist nova-core
  alias nouveau off
  alias lbm-nouveau off
  alias nova-core off

  options nvidia NVreg_UseKernelSuspendNotifiers=1
  options nvidia NVreg_TemporaryFilePath=/var/tmp
  options nvidia NVreg_EnableS0ixPowerManagement=0
  options nvidia NVreg_DynamicPowerManagement=0x00
  options nvidia NVreg_PreserveVideoMemoryAllocations=1
  ```
- **Verify effective options before rebooting:**
  ```bash
  modprobe -c | grep -E '^options nvidia'
  ```
  Confirm `NVreg_EnableS0ixPowerManagement=0` and `NVreg_DynamicPowerManagement=0x00` are present, `EnableS0ixPowerManagement=1` does **not** appear anywhere, and `gpu_unlock`'s `NVreg_RegistryBinaryFilePerDevice` from `/run/modprobe.d/gpu-unlock-ecc.conf` is untouched.
- **Rebuild initramfs (mandatory!):** Because `nvidia.ko.zst` loads inside the initramfs before rootfs mounts:
  ```bash
  sudo update-initramfs -u -k 7.3.3-070303-generic
  sudo lsinitramfs /boot/initrd.img-7.3.3-070303-generic | grep nvidia-graphics-drivers
  ```
- **Verify live after reboot:**
  ```bash
  grep -E 'DynamicPowerManagement|S0ix' /proc/driver/nvidia/params
  # Expected:
  #   EnableS0ixPowerManagement: 0
  #   DynamicPowerManagement: 0
  ```

---

## 5. Coexistence with 4× A100 Compute Stack (Zero Recipe Changes Required)

Because NVML enumerates strictly by ascending PCI Bus-ID (`03:00.0` = A100, `17:00.0` = RTX 4070M, `65:00.0` = A100, `66:00.0` = A100, `b3:00.0` = A100), leaving the 4070M visible at index `1` breaks power limits and multi-GPU Docker/vLLM recipes (`ds41-flash-3x80gb`, `glm53-flash-cmp170hx-recipe`, `qwen38-flash-next`).

### 5.1 A100-Only Power Limit Service
- Created `/usr/local/sbin/set-a100-power-limits.sh` and updated `/etc/systemd/system/nvidia-power-limit.service`.
- Calls `/usr/bin/nvidia-smi -pm ENABLED` and applies `-pl 300` **only** to GPUs matching `*A100*`, leaving the RTX 4070M power ceiling (`80 W` default) untouched.

### 5.2 Docker Engine 29+ CDI Isolation (A100s = `0..3`, 4070M Hidden)
- Docker `29.9.3` reads `/var/run/cdi/nvidia.yaml` directly (generated at boot by `nvidia-cdi-refresh.service`).
- Created `/usr/local/sbin/filter-cdi-a100-only.py` and systemd drop-in `/etc/systemd/system/nvidia-cdi-refresh.service.d/10-a100-only.conf`:
  - Remaps CDI devices `"0"`, `"1"`, `"2"`, `"3"` and `"all"` strictly to the 4× A100s (`GPU-6a2bfbe1-...`, `GPU-0bdc3705-...`, `GPU-3ab629ba-...`, `GPU-c9abe912-...`).
  - Preserves explicit `GPU-<uuid>` entries so the 4070M can still be passed explicitly by UUID if ever needed.
  - Archived stale 3-GPU `/etc/cdi/nvidia.yaml` to `/etc/cdi/nvidia.yaml.bak.20261210`.
- Also configured legacy fallback `/usr/local/sbin/nvidia-container-cli-a100` in `/etc/nvidia-container-runtime/config.toml` (backup: `config.toml.bak.20261210`).
- Result: both `docker run --gpus all` (`glm53`) and `docker run --gpus '"device=0,1,2"'` (`ds41`, `qwen38`) expose **only** A100s inside containers.

### 5.3 Host CUDA / PyTorch / vLLM Environment
Set in `/etc/environment`, `/etc/profile.d/cuda-a100-only.sh`, and `/home/example/.bashrc`:
```bash
export CUDA_DEVICE_ORDER="PCI_BUS_ID"
export CUDA_VISIBLE_DEVICES="EXAMPLE"
```
- Native PyTorch/vLLM sees `torch.cuda.device_count() == 4` (strictly the 4× A100s) and zero mixed-device warnings.

### 5.4 Wide `nvidia-smi` Wrapper (`/usr/local/bin/nvidia-smi`)
- Bare `nvidia-smi`: renders the full table with an expanded `Name` column (`NVIDIA GeForce RTX 4070 Laptop GPU`, no `...` truncation) with A100s at `0–3` and RTX 4070M at `4`.
- Remaps `-i 0,1,2` → first 3× A100s (so `ds41-flash-3x80gb/serve.sh` never trips on desktop VRAM) and filters bare `--query-gpu=...` to the 4× A100s (so `glm53-flash-cmp170hx-recipe/start.sh` never aborts on 8 GiB VRAM).
- Automatically bypasses untouched to `/usr/bin/nvidia-smi` for `170tune`, `170hx-*`, `set-a100-power-limits.sh`, `nvidia-cdi-refresh`, or whenever `NVIDIA_SMI_RAW=1` is set.

---

## 6. Post-Boot Verification & Backups

### Quick Health Check
```bash
# 1. Confirm 64 MiB BAR1 on all 5 GPUs
sudo lspci -Dvv -d 10de: | grep -E '^[0-9a-f]{4}:|Region 1:|LnkCtl:'

# 2. Confirm mobile RTD3 & S0ix are disabled
grep -E 'DynamicPowerManagement|S0ix' /proc/driver/nvidia/params

# 3. Confirm kernel cmdline (pcie_aspm=off, no nomodeset)
cat /proc/cmdline

# 4. Confirm wide nvidia-smi table (A100s 0-3, RTX 4070M 4) & raw NVML view
nvidia-smi
NVIDIA_SMI_RAW=1 nvidia-smi -L

# 5. Confirm Docker sees ONLY A100s
docker run --rm --gpus all nvidia/cuda:13.3.1-base-ubuntu24.04 nvidia-smi -L
docker run --rm --gpus '"device=0,1,2"' nvidia/cuda:13.3.1-base-ubuntu24.04 nvidia-smi -L

# 6. Confirm power-limit service & 170tune
systemctl status nvidia-power-limit.service --no-pager
170tune -i 0 status
```



For systems with rebar issues:
# Set NVIDIA GA100 BAR1 to 64 MiB at boot with GRUB

Use this workaround when Linux detects an A100 80GB PCIe GPU but cannot allocate its large BAR1, often when several GPUs share a host with limited PCIe MMIO space. Typical signs are a kernel message about insufficient space for BAR 1, a disabled or unassigned `Region 1` in `lspci`, or an NVIDIA message reporting BAR1 as 0 MB. GRUB sets the card's requested BAR1 size before Linux allocates PCI resources. BAR1 is the PCIe window into framebuffer memory. Check the window size and onboard memory separately after boot.

The commands below use standard PCIe ECAM and the physical Resizable BAR layout verified on GA100 cards enumerating as `10de:20b5`. Verify the layout and 64 MiB support on each card before writing. Have a local or remote console that can reach the GRUB menu, and keep your normal boot entry available.

## 1. Identify the GPU, ReBAR registers, and ECAM base

Run the following commands from Linux.

```bash
lspci -Dnn -d 10de:20b5
sudo lspci -Dvv -d 10de:20b5
sudo dmesg | grep -Ei 'MMCONFIG|ECAM|MCFG|BAR 1:'
```

Record the following values for each GPU.

| Value | Where to find it |
| --- | --- |
| PCI address | The full `domain:bus:device.function` at the start of the `lspci` line |
| ECAM base | The firmware MCFG base for that PCI segment and bus range. On x86 it is often printed as `(base 0x…)` in the MMCONFIG boot log. If the log is unclear, decode the ACPI MCFG table and use its Base Address field. |
| Physical ReBAR offset | The offset in brackets on the `Physical Resizable BAR` or `Resizable BAR` capability line. Use the physical function's BAR entries. |
| 64 MiB support | The `supported:` list for **BAR 1** must include `64MB`. |

For the verified layout, the capability starts at `0xbb0`, and the BAR0, BAR1, and BAR3 control registers are at `0xbb8`, `0xbc0`, and `0xbc8`. If the capability is at a different offset, its first control register is at capability start + `0x08`, and subsequent controls are spaced `0x08` apart. The first control's bits 7:5 give the number of entries. Find the entry whose low three bits equal `1` and verify that Linux lists 64 MiB support for BAR1. The resized field in the verified layout is bits 12:8. As a Linux-side read-only check, `sudo setpci -s YOUR_BDF bc0.L` reads the control when its confirmed offset is `0xbc0`.

## 2. Calculate the GRUB addresses

With a raw MCFG base, standard ECAM uses `base + (bus << 20) + (device << 15) + (function << 12)`. The firmware base is relative to bus 0, including when the advertised bus range begins later. Use the MCFG entry covering the GPU's segment and bus. The domain selects the MCFG entry.

This Bash example uses a hypothetical `0000:41:02.0` GPU. Replace all input values with the ones you verified.

```bash
mcfg_base=0xd0000000
pci_bus=0x41
pci_device=0x02
pci_function=0x0
rebar_offset=0xbb0
bar1_control=0xbc0

gpu_cfg=$((mcfg_base + (pci_bus << 20) + (pci_device << 15) + (pci_function << 12)))
printf 'PCI ID:     0x%x\nPCI Command: 0x%x\nReBAR header: 0x%x\nBAR1 control: 0x%x\n' \
  "$gpu_cfg" "$((gpu_cfg + 4))" "$((gpu_cfg + rebar_offset))" "$((gpu_cfg + bar1_control))"
```

## 3. Test one boot from the GRUB console

At the GRUB menu, press **c**. Use the addresses you calculated. The commands below use the example addresses. Read the registers first.

```text
insmod memrw
read_dword 0xd4110000
read_word  0xd4110004
read_dword 0xd4110bb0
read_dword 0xd4110bc0
```

The PCI ID must read `0x20b510de` for `10de:20b5`. The ReBAR header's low 16 bits must be `0x0015`, and the BAR1 control's low three bits must be `1`. Compare its value with your Linux read and the layout you verified. If an address or register does not match, stop before writing. If GRUB blocks the memory commands under lockdown, this method requires a boot environment that permits them.

Once those checks pass, clear the PCI Command Memory Space Enable bit and use a masked write to set the BAR1 size field to `6`, the encoding for 64 MiB.

```text
write_word  0xd4110004 0x0000 0x0002
read_word   0xd4110004
write_dword 0xd4110bc0 0x00000600 0x00001f00
read_dword  0xd4110bc0
```

After the first write, check that bit 1 of PCI Command is clear before proceeding. The BAR1 readback should have `value & 0x1f00` equal to `0x0600`, with the other bits matching the original value. For example, `0x1101` became `0x0601` on the verified cards. For several GPUs, repeat the reads and writes per card using its own addresses. Leave allocation and device initialization to Linux.

Press **Esc** to return to the menu and boot your regular entry. If the kernel still reports insufficient bridge resources, try adding `pci=realloc=on` to the kernel line for that boot with **e**, then press **Ctrl+X**. On x86 hosts where the ACPI bridge windows are the problem, `pci=realloc=on,nocrs` is another test. The original HiveOS installation used that combination. `nocrs` ignores ACPI PCI host bridge windows, so treat it as a host-specific workaround.

## 4. Verify after Linux starts

```bash
sudo lspci -Dvv -d 10de:20b5 | grep -E '^[0-9a-f]{4}:|Region 1:'
nvidia-smi --query-gpu=pci.bus_id,memory.total --format=csv
```

Each target GPU should have a real address on its `Region 1` line with `[size=64M]`. Match each device by PCI address in `nvidia-smi` and confirm it still reports the expected onboard memory. The original system reported `81920 MiB` per card. Run your usual workload before making the entry the default, especially if it relies on GPU peer-to-peer access.

## 5. Make it persistent

On Ubuntu and HiveOS installations whose generated `grub.cfg` loads `custom.cfg`, add a separate test entry in `/boot/grub/custom.cfg`. Copy your existing working `menuentry`, give the copy a new title and ID, and retain the original kernel, initrd, root and boot arguments. Put `insmod memrw` and the per-card writes before the kernel-loading command. For an unattended entry, guard each write with the same PCI ID, ReBAR header and BAR1 index checks and check the readback before booting. Recheck addresses after moving cards, changing firmware settings, or making other changes that can renumber PCI devices.

On systems that provide it, run `sudo grub-script-check /boot/grub/custom.cfg` before rebooting. Boot the new entry manually and repeat the Linux checks. If your installation uses `GRUB_DEFAULT=saved`, run `sudo grub-set-default YOUR_NEW_ENTRY_ID` after a successful test. If the test fails, power-cycle and select the original entry. When a kernel update changes the installed paths, refresh any custom entry that names the old kernel explicitly.

The reference boot notes confirm two cards with assigned 64 MiB BAR1 windows and full HBM. A separate three-card boot confirmed detection and full HBM. The example above uses different PCI addresses and has not been run on a second host.

## References

- [GNU GRUB manual — memory read and write commands](https://www.gnu.org/software/grub/manual/grub/grub.html)
- [Linux kernel documentation — ACPI host bridges and ECAM](https://kernel.org/doc/html/v5.12/PCI/acpi-info.html)
- [Linux kernel documentation — PCI boot parameters](https://docs.kernel.org/admin-guide/kernel-parameters.html)
- [NVIDIA System Management Interface — BAR1 memory usage](https://docs.nvidia.com/deploy/nvidia-smi/index.html)




