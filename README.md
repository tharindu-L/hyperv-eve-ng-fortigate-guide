# hyperv-eve-ng-fortigate-guide
Step-by-step guide: run EVE-NG on Hyper-V in Windows 11 and practice FortiGate firewall labs

# EVE-NG on Hyper-V (Windows 11 Pro) + FortiGate Labs

![Windows 11 Pro](https://img.shields.io/badge/Windows-11%20Pro-0078D6?logo=windows&logoColor=white)
![Hyper-V](https://img.shields.io/badge/Hypervisor-Hyper--V-5E5E5E)
![EVE-NG](https://img.shields.io/badge/EVE--NG-6.2.0--4%20Community-2E7D32)
![Fortinet](https://img.shields.io/badge/Fortinet-FortiGate--VM-EE3124?logo=fortinet&logoColor=white)

A step-by-step guide to run **EVE-NG** inside **Hyper-V** on Windows 11 Pro, then add a **FortiGate-VM** node for firewall practice. It includes the errors I hit and how I fixed them.

> **Disclaimer:** This repo has no Fortinet or EVE-NG images, licenses, or serial numbers. Download everything from the official sources in section 3. This project is not affiliated with EVE-NG or Fortinet.

---

## Table of contents
1. [How it fits together](#1-how-it-fits-together)
2. [Requirements](#2-requirements)
3. [Official downloads](#3-official-downloads)
4. [Enable Hyper-V](#4-enable-hyper-v)
5. [Install EVE-NG](#5-install-eve-ng)
6. [Add the FortiGate image](#6-add-the-fortigate-image)
7. [First lab](#7-first-lab)
8. [Troubleshooting](#8-troubleshooting)
9. [Tested setup](#9-tested-setup)
10. [Legal](#10-legal)

---

## 1. How it fits together

```mermaid
flowchart TB
    subgraph HOST["Windows 11 Pro host"]
        HV["Hyper-V"]
        SW["Default Switch (NAT + DHCP)"]
        subgraph EVE["EVE-NG VM (nested virtualization ON)"]
            WEB["Web UI + HTML5 console"]
            subgraph LAB["Lab"]
                FGT["FortiGate-VM node"]
                PC["VPCS client"]
            end
        end
        BR["Browser"]
    end
    NET(("Internet"))
    HV --> EVE
    EVE --- SW
    SW --- NET
    BR -- "http://EVE-IP" --> WEB
    BR -- "http://FortiGate-IP" --> FGT
    PC --- FGT
```

**Setup flow**

```mermaid
flowchart LR
    A["Enable Hyper-V"] --> B["Create Gen 1 VM"]
    B --> C["Turn on nested virtualization"]
    C --> D["Install EVE-NG ISO"]
    D --> E["Run setup wizard"]
    E --> F["Open web UI"]
    F --> G["Upload FortiGate image"]
    G --> H["Build first lab"]
```

---

## 2. Requirements

| Item | Minimum | Recommended |
|---|---|---|
| OS | Windows 11 Pro | Windows 11 Pro, fully updated |
| CPU | VT-x or AMD-V (SVM) enabled in BIOS | 6+ cores |
| RAM | 16 GB | 32 GB |
| Free disk | 100 GB | SSD |
| EVE-NG VM | 6 GB RAM, 4 vCPU | 8 to 10 GB RAM |

Check virtualization: **Task Manager > Performance > CPU > Virtualization: Enabled**. If it says Disabled, enable **Intel VT-x** or **SVM Mode** in BIOS.

> Do not run VMware Workstation or VirtualBox at the same time as Hyper-V. Use one hypervisor at a time.

> In `systeminfo`, the line "A hypervisor has been detected" is normal here. It means Hyper-V is running.

---

## 3. Official downloads

| Item | Official page | Notes |
|---|---|---|
| EVE-NG downloads | https://www.eve-ng.net/index.php/download/ | Check the page for the current edition |
| EVE-NG Community | https://www.eve-ng.net/index.php/community/ | Check the page for support status |
| FortiGate-VM free trial | https://www.fortinet.com/offers/fortigate-vm-trial | Register with a FortiCloud account |
| Fortinet support portal | https://support.fortinet.com | VM images and trial license after registration |
| Fortinet docs | https://docs.fortinet.com | Search "FortiGate-VM evaluation license" |
| Hyper-V nested virtualization | https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/user-guide/nested-virtualization | Microsoft docs |
| 7-Zip | https://www.7-zip.org | Extract archives |
| WinSCP | https://winscp.net | Upload images to EVE-NG |
| PuTTY | https://www.putty.org | SSH and telnet |

**Which Fortinet file?**
- Pick the **KVM** build for EVE-NG. The official name looks like `FGT_VM64_KVM-vX.X.X-buildXXXX-FORTINET.out.kvm.zip`.
- The firmware download page needs a **support contract**. A free account sees an empty list there. Use the **trial page** above, which gives access to the VM image and an evaluation license.
- Do not use the VMware or Hyper-V builds in EVE-NG.

> **Safety:** Never download Fortinet images from Telegram groups, forums, torrents, or "EVE-NG image pack" sites. Repackaged images can carry malware or pirated licenses, and the EVE-NG VM sits on your PC's network.

---

## 4. Enable Hyper-V

Open **PowerShell as Administrator**:

```powershell
Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All | Select-Object FeatureName, State
```

If the state is `Disabled`, run this and restart Windows:

```powershell
bcdedit /set hypervisorlaunchtype auto
dism.exe /Online /Enable-Feature /FeatureName:Microsoft-Hyper-V-All /All /NoRestart
```

Then open **Hyper-V Manager** from the Start menu.

<p align="center"><img src="docs/img/01-hyperv-manager.png" width="800" alt="Hyper-V Manager"></p>

---

## 5. Install EVE-NG

### 5.1 Create the VM (Hyper-V Manager)

1. In **Hyper-V Manager**, click **New > Virtual Machine...** in the right panel.
2. Follow the wizard:

| Page | Setting |
|---|---|
| Name | `eve-ng` |
| Generation | **Generation 1** |
| Memory | `8192` MB, and **untick** Use Dynamic Memory |
| Network | **Default Switch** |
| Hard Disk | Create a virtual hard disk, `100` GB |
| Installation Options | Install from a bootable image file, then browse to the EVE-NG `.iso` |

3. Click **Finish**. Do not start the VM yet.

<p align="center"><img src="docs/img/01a-new-vm-wizard.png" width="700" alt="New VM wizard"></p>

### 5.2 Change the VM settings

Right-click `eve-ng` > **Settings...**

| Section | Setting |
|---|---|
| Processor | Number of virtual processors: `4` |
| Network Adapter > Advanced Features | Tick **Enable MAC address spoofing** |
| Checkpoints | **Untick** Enable checkpoints |

Click **OK**.

<p align="center"><img src="docs/img/01b-vm-settings.png" width="700" alt="VM settings"></p>

### 5.3 Turn on nested virtualization (PowerShell, required)

Hyper-V Manager has no checkbox for this. With the VM **turned off**, run in PowerShell as Administrator:

```powershell
Set-VMProcessor -VMName "eve-ng" -ExposeVirtualizationExtensions $true
Get-VMProcessor -VMName "eve-ng" | Select-Object ExposeVirtualizationExtensions
```

The second command must print `True`.

| Setting | Why |
|---|---|
| Generation 1 | The installer boots in BIOS mode |
| Nested virtualization ON | Needed to run QEMU nodes |
| MAC spoofing ON | Lets lab traffic leave the VM |
| Checkpoints off | Checkpoints break running nodes |
| Dynamic memory off | Nested nodes need fixed RAM |

### 5.4 Run the installer

1. Right-click `eve-ng` > **Start**, then right-click > **Connect**.
2. Choose the install option at the boot menu and follow the prompts: use the whole disk, DHCP, and leave the proxy blank.
3. The screen **Confirm destructive action** only formats the VM's own virtual disk. Select **Continue** and press **Enter**.
4. If the end shows `Failed unmounting /cdrom`, ignore it. The install is already written.

### 5.5 Remove the ISO and restart

1. Right-click `eve-ng` > **Turn Off...**
2. Right-click `eve-ng` > **Settings...** > **IDE Controller 1** > **DVD Drive** > **None** > **OK**.
3. If the VM boots the installer again, open **Settings > BIOS** and move **IDE** above **CD** in the startup order.
4. Right-click `eve-ng` > **Start**, then **Connect**.

### 5.6 First boot

1. Log in as `root`. Use the password you set in the installer, or the default `eve`.
2. Run the setup wizard:

| Prompt | Value |
|---|---|
| New root password | Your choice |
| Hostname | `eve-ng` |
| DNS domain | `example.com` |
| IP type | DHCP |
| NTP | Blank |
| Proxy | Direct connection |

3. After the reboot, check nested virtualization and KVM:

```bash
egrep -c '(vmx|svm)' /proc/cpuinfo
ls -l /dev/kvm
```

The count must be above 0 and `/dev/kvm` must exist.

4. Find the EVE-NG IP. The Hyper-V **Networking** tab is often empty because the guest does not report its IP. Read it inside the VM:

```bash
ip -4 a show pnet0
```

### 5.7 Open the web UI

Browse to `http://<EVE-IP>`.

| Account | User | Default password | Used for |
|---|---|---|---|
| Web UI | `admin` | `eve` | Building labs in the browser |
| Linux | `root` | Set in the wizard | SSH and the VM console |

> The web UI does **not** accept `root`. Use `admin`.

<p align="center"><img src="docs/img/02-eve-login.png" width="700" alt="EVE-NG login"></p>

Set **Html5 console** in the login dropdown. It opens node consoles in the browser with no extra install.

### 5.8 Paste commands with SSH

The Hyper-V console cannot paste. Use SSH from Windows Terminal or PuTTY:

```powershell
ssh root@<EVE-IP>
```

Paste with **right-click** or **Ctrl + Shift + V**.

---

## 6. Add the FortiGate image

### 6.1 Get the image

1. Register on the trial page (section 3) with a FortiCloud account.
2. Download the **KVM** image from the VM images section of the portal.
3. Check the file name. It must start with `FGT_VM64_KVM`.

### 6.2 Upload and install it

1. Upload the zip to `/root/` with WinSCP (SFTP, user `root`, port 22).
2. Run these in the EVE-NG SSH session, with your own version in the folder name:

```bash
apt-get install -y unzip
mkdir -p /opt/unetlab/addons/qemu/fortinet-FGT-<YOUR_VERSION>
cd /opt/unetlab/addons/qemu/fortinet-FGT-<YOUR_VERSION>
unzip /root/<your-fortinet-kvm-file>.zip
mv fortios.qcow2 virtioa.qcow2
/opt/unetlab/wrappers/unl_wrapper -a fixpermissions
```

Folder rules:
- The name must start with `fortinet-`, in lowercase. Include the version and build so builds stay distinguishable.
- Use no spaces.
- The disk file must be named `virtioa.qcow2`.
- The disk does not need an execute bit. `-rw-r--r--` is normal.

3. Verify the image:

```bash
cd /opt/unetlab/addons/qemu/fortinet-FGT-<YOUR_VERSION>
/opt/qemu-4.1.0/bin/qemu-img info virtioa.qcow2
/opt/qemu-4.1.0/bin/qemu-img check virtioa.qcow2
```

Expect `file format: qcow2` and `No errors were found on the image`.

### 6.3 Evaluation license limits

| Item | Limit |
|---|---|
| CPU | 1 vCPU maximum |
| RAM | 2 GB maximum |
| Admin access | HTTP only, no HTTPS |
| FortiGuard features | Not available |
| Multi-VDOM | Not available |

Check Fortinet's docs for the current terms, because they can change.

> If the prompt says `FortiFirewall-VM64-KVM` instead of `FortiGate`, you have a FortiFirewall image. The CLI is very similar, but some FortiGate features differ.

---

## 7. First lab

```mermaid
flowchart LR
    NET(("Internet")) --- CLOUD["Management Cloud0"]
    CLOUD -- "port1 (DHCP)" --- FGT["FortiGate"]
    FGT -- "port2 192.168.10.1/24" --- PC["VPCS 192.168.10.10/24"]
```

### 7.1 Build the topology

1. In the web UI, log in as `admin`, then **Add new lab** and name it.
2. Right-click the canvas > **Add an object > Node** > **Fortinet FortiGate**. Pick your image.
3. Set the node:

| Field | Value |
|---|---|
| CPU | 1 |
| RAM (MB) | 2048 |
| Ethernets | 4 |
| QEMU version | 4.1.0 |
| QEMU NIC | virtio-net-pci |
| Console | telnet |

<p align="center"><img src="docs/img/03-node-settings.png" width="500" alt="Node settings"></p>

4. Right-click the canvas > **Add an object > Network** > **Management(Cloud0)**. Link it to the FortiGate **port1**.
5. Add a **VPCS** node and link it to the FortiGate **port2**.
6. Right-click the FortiGate > **Start**. Wait **3 to 5 minutes** on the first boot.

### 7.2 First login

Double-click the node. The console opens in a new tab. Click inside it and press **Enter**.

```text
login: admin
Password: (blank, press Enter)
New Password: (set one)
```

<p align="center"><img src="docs/img/04-fortigate-console.png" width="700" alt="FortiGate console"></p>

### 7.3 Base config

Paste a few lines at a time. FortiOS drops characters when input is too fast.

```text
config system interface
edit port1
set mode dhcp
set allowaccess ping http ssh
next
edit port2
set ip 192.168.10.1 255.255.255.0
set allowaccess ping
next
end

config system global
set admin-https-redirect disable
end

config firewall policy
edit 1
set name LAN-to-WAN
set srcintf port2
set dstintf port1
set srcaddr all
set dstaddr all
set action accept
set schedule always
set service ALL
set nat enable
next
end
```

Get the port1 address:

```text
get system interface physical
```

### 7.4 Why EVE-NG and FortiGate have different IPs

Both addresses come from the Hyper-V **Default Switch** DHCP pool, usually a `/20` network such as `172.29.176.0/20`. The EVE-NG VM and the FortiGate `port1` have different MAC addresses, so they receive different leases. Both sit in the same subnet, so Windows reaches both. Default Switch addresses can change after a reboot, so read them again each session.

### 7.5 Open the GUI

Browse to `http://<port1-IP>`. Use **HTTP**. The evaluation license has no HTTPS administration. Log in as `admin` with your password.

<p align="center"><img src="docs/img/05-fortigate-gui.png" width="800" alt="FortiGate GUI"></p>

### 7.6 Test from the client

VPCS console:

```text
ip 192.168.10.10 255.255.255.0 192.168.10.1
ping 192.168.10.1
ping 8.8.8.8
```

A reply from `8.8.8.8` means NAT and the policy work.

---

## 8. Troubleshooting

```mermaid
flowchart TD
    S["Node console is black"] --> Q1{"/dev/kvm exists?"}
    Q1 -- No --> F1["Stop the VM and rerun Set-VMProcessor ExposeVirtualizationExtensions"]
    Q1 -- Yes --> Q2{"qemu process running?"}
    Q2 -- No --> F2["Read the logs and run fixpermissions"]
    Q2 -- Yes --> Q3{"Console shows iPXE?"}
    Q3 -- Yes --> F3["Set CPU 1, RAM 2048, wipe the node, try the CPU option or an older build"]
    Q3 -- No --> F4["Wait 5 minutes and press Enter"]
```

| Symptom | Cause | Fix |
|---|---|---|
| VMware says `AMD-V/RVI is not supported` | Windows hypervisor is running | Use Hyper-V for this lab, or turn Hyper-V and Memory integrity off and use VMware |
| Web UI rejects `root` | Wrong account | Use `admin` / `eve` |
| Double-click on a node does nothing | No `telnet://` handler on Windows | Use the **Html5 console** login option, install the client pack, or connect with PuTTY |
| Fortinet firmware page is empty | No support contract | Use the free trial page for the VM image |
| Black console | Guest not booting | Set RAM 2048 and CPU 1, check KVM, then try the options below |
| iPXE "Connection timed out" | Guest finds no bootable disk | Wipe the node, check the image, then try the options below |
| No IP in the Hyper-V Networking tab | Guest does not report it | Run `ip -4 a show pnet0` inside the VM |
| Cannot paste into the console | Hyper-V console has no clipboard | SSH in with PuTTY or Windows Terminal |
| `Failed unmounting /cdrom` at the end of the install | Harmless | Turn the VM off, remove the ISO, start again |

### Black console or iPXE on a FortiGate node

Change one item at a time. Right-click the node > **Stop**, edit, **Save**, **Wipe**, **Start**, then wait 5 minutes.

1. **RAM** `2048`, **CPU** `1`.
2. **QEMU version** `4.1.0`.
3. Replace **QEMU custom options** with a named CPU model:

```text
-cpu qemu64,+ssse3,+sse4.1,+sse4.2,+popcnt -machine type=pc-1.0,accel=kvm -serial mon:stdio -nographic -no-user-config -nodefaults -display none -vga std -rtc base=utc
```

4. Try `-cpu host` at the start of the line instead.
5. **QEMU NIC** `e1000`.
6. Use an older **7.0.x** or **7.2.x** build. Very new FortiOS builds can need virtual hardware that EVE-NG does not offer.

<details>
<summary><b>Commands for debugging</b></summary>

```bash
free -m
ps aux | grep -i qemu | grep -i fortinet | grep -v grep
ss -ltnp | grep qemu
telnet 127.0.0.1 <node-port>
tail -n 40 /opt/unetlab/data/Logs/unl_wrapper.txt
tail -n 40 /opt/unetlab/data/Logs/express.txt
```

Exit telnet with `Ctrl + ]`, then type `quit`.

</details>

<details>
<summary><b>MAC spoofing and addressing checks</b></summary>

```powershell
Get-VMNetworkAdapter -VMName "eve-ng" | Select-Object MacAddressSpoofing
Set-VMNetworkAdapter -VMName "eve-ng" -MacAddressSpoofing On
```

Run the second command with the VM turned off.

</details>

---

## 9. Tested setup

| Item | Version |
|---|---|
| Windows | 11 Pro `<YOUR_BUILD>` |
| CPU | `<YOUR_CPU_MODEL>` |
| EVE-NG | 6.2.0-4-Community (Ubuntu 22.04.4, kernel 6.7.5-eveng) |
| FortiOS | `<YOUR_VERSION_THAT_BOOTED>` |
| Node settings | CPU 1, RAM 2048, 4 NICs, QEMU 4.1.0, `virtio-net-pci` |
| Result | FortiGate boots, GUI reachable on HTTP |

**Builds that did not work for me**

| FortiOS build | Result |
|---|---|
| `<BUILD_THAT_HUNG>` | Black console, then iPXE |

Your hardware may differ. Report your own results in an issue, without images, license files, or serial numbers.

---

## 10. Legal

- EVE-NG, FortiGate, and Fortinet are trademarks of their owners.
- This repo has no affiliation with either vendor.
- Do not post images, license files, or serial numbers in issues or pull requests.

License: MIT (documentation only).
