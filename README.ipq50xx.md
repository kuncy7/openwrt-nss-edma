# NSS offload on IPQ5018 with the upstream ethernet stack (branch `c3po-tag-8021q`)

This branch runs the **NSS packet-processing core of the IPQ5018** on kernel
**6.18** with OpenWrt main's **upstream `stmmac` / `dwmac-ipq5018` ethernet
driver** - no `qca-nss-dp`, no `qca-ssdk`. It is the IPQ50xx counterpart of the
IPQ807x work this tree is layered on ([README.md](/README.md) says where the
tree comes from): same idea (keep the upstream driver, attach the firmware
through a small glue module), different silicon, different glue.

Validated on the **GL.iNet GL-B3000** (IPQ5018 + QCA8337 + QCN6122):
routed NAT through the firmware at the ceiling of the single 1 GbE CPU port
(~900 Mbit/s measured, ~911 by arithmetic - see *The single CPU port ceiling*) with the CPU
**above 90 % idle** under load. **Wi-Fi runs on the NSS path too** since the
core-clock fix described below: both radios (internal 2.4 GHz + QCN6122),
734/447 Mbit/s through the router over 5 GHz.

> **Branch note.** `c3po-tag-8021q` is the branch, and the repository's
> default since 2026-09-17. It carries everything `ipq50xx-rebase` had (the
> series was rebased onto it on 2026-09-16, and PR #4 merged after) plus the
> `dsa` topology described under *Topology*. `ipq50xx-rebase` set out to
> answer one question - does the NSS core run on the IPQ5018 with the upstream
> ethernet driver - and it does; that branch is frozen at `29f3da694f` and
> takes no further changes or pull requests. `ipq50xx-nss` is the older
> archive. The feed branch keeps its name: use `ipq50xx-rebase` of
> `kuncy7/nss-packages` with this tree.

Discussion and test reports: the
[forum thread](https://forum.openwrt.org/t/ipq5018-nss-offload-on-kernel-6-18-with-the-upstream-ethernet-stack-gl-b3000/253014).

## What is in the branch

The branch sits on Julius's `nss-edma-rework` at its `vendor-nss-archive` tag,
which is OpenWrt main of 9 October 2026 with his series on top. That line is
archived on his side and this branch carries it alone from here on; see
[README.md](/README.md). These are the commits the work started from, in build
order; everything since - the `dsa` topology, the boards, the fixes - builds on
them:

| Commit | What |
|---|---|
| `qualcommax: ipq50xx: keep the CMN PLL bus clocks enabled on 6.18` | Without this, 6.18 does not boot on IPQ5018 at all - the SoC dies within milliseconds of the CMN PLL probe. Merged into openwrt/main as [86b584bd0994](https://github.com/openwrt/openwrt/commit/86b584bd09949f14231d373c46563cc9). Superseded on 2026-09-25 by the upstream root-cause fix, which marks `gpll0_main` critical in the GCC driver ([bbe5cbb665e](https://github.com/openwrt/openwrt/commit/bbe5cbb665ec1db69e9171e35d4aaa6d3ac0f146), patch `0090`); the branch takes that from main and the workaround is gone. |
| `qualcommax: stmmac: add a data-plane claim API for the NSS firmware` | Patch `0956`: lets a module take the data path of a GMAC away from stmmac (TX drained, NAPI off, DMA stopped, `ndo_start_xmit` redirected) and hand it back. phylink, MDIO and the netdev stay with the host. |
| `qualcommax: ipq5018: add the NSS core node and reserved memory` | `ipq5018-nss.dtsi`: the `nss0` node with its clocks and interrupts, plus the reserved-memory region for the firmware. |
| `package: add qca-dwmac-nss, the NSS data-plane glue for IPQ5018` | `kmod-qca-dwmac-nss`: the counterpart of `qca-ppe-nss` for this SoC. Implements the `nss-dp` API `qca-nss-drv` expects on top of the stmmac claim. Arms at runtime through debugfs, never at probe. |
| `package: add qca8337-nss, the switch fabric driver for the NSS trunk` | `kmod-qca8337-nss`: re-arms the QCA8337 as a plain 802.1Q fabric after `qca8k` is unbound, for the trunk topology (see *Why DSA has to go*). |
| `kernel: add rtl8367s-nss, the Realtek counterpart to qca8337-nss` | `kmod-rtl8367s-nss` (gabonpivovich-web, PR #9): the same job on an RTL8367S-VB after `rtl8365mb` is unbound, for the trunk topology - trunk force word, CPU tag off, VLAN table and PVIDs, egress mode, learning limit, front PHYs. Refuses any other chip ID. |
| `package: nss-tools: add the ipq50xx bring-up service` | `nss-tools-dwmac`: the `nss` service, the ordering that makes the arm work, the one-shot network-config migration. |
| `qualcommax: ipq5018: enable the NSS core on the GL-B3000` | One line in the board DTS: `#include "ipq5018-nss.dtsi"`. |
| `mac80211: ath11k: NSS fixes found while porting wifili to IPQ5018` | Six real bugs met on the way (REO register layout, ring topology, init flags, L2 update frame padding, non-cacheable rings, and one that matters with the offload *off*: a QCN6122 radio no longer disappears because `ath11k_nss_setup()` returns `-ENOTSUPP` for it). |
| `mac80211: ath11k: wifili investigation tooling (inert by default)` | Twenty-two module parameters and traces, all off by default. Kept for whoever repeats the Wi-Fi investigation. |
| `qualcommax: ipq50xx: debug aids for NSS bring-up work` | `MAGIC_SYSRQ_SERIAL`, `DEVMEM` with `STRICT_DEVMEM` off. **Revert this commit for a build meant to be deployed** - it is one commit precisely so that is easy. |

The companion feed is **[kuncy7/nss-packages](https://github.com/kuncy7/nss-packages/tree/ipq50xx-rebase)**,
branch `ipq50xx-rebase`: Julius's `nss-packages` at its `vendor-nss-archive`
tag (10 October 2026) with the ipq50xx work on top - the 12.2 firmware line as a selectable
version, the per-target package split that lets the stack build on ipq50xx,
the ECM patches for DSA ports (`0051`), VLAN-aware bridges on them
(`0052`, `0053`) and a guest network behind an access point (`0054` to
`0057`), the 256 MB memory profile for the boards
that need it, and the driver fixes met during bring-up (core boot and clocks,
N2H bounds, offloaded-traffic counters, CPU-load reporting; see the feed
README).

## Releases and the kernel module repository

Ready images are on the [Releases page](https://github.com/kuncy7/openwrt-nss-edma/releases),
one release per build, tagged `ipq50xx-YYYY.MM.DD` (a second build on the same day
gets `-2`). The newest five are kept. Their kernel module repositories stay
longer, for the newest eight builds, see below.

**Sysupgrade images only.** Flash `openwrt-qualcommax-ipq50xx-<device>-squashfs-sysupgrade.bin`
over a running OpenWrt, from LuCI or with `sysupgrade`. There is no factory
image: a board that is not in official OpenWrt needs a plain OpenWrt image
built from this tree first (Quick start below), and a board that is gets the
official one. `sha256sums-<group>.txt` next to the images has the checksums.
The H3C Magic boards (BX54 EU, NX30, NX54, RC3000) are the exception: they are first
installed from the stock web UI with their `factory` image
(`…-squashfs-factory-<model>.bin`), which the release carries next to the
sysupgrade image; the commit that adds each board has the steps.

The TP-Link Archer Air R5 v1 is installed from the stock web UI too: *Advanced ->
System -> Firmware Update* takes
`openwrt-qualcommax-ipq50xx-tplink_archer-air-r5-v1-squashfs-factory.bin` (tested
on stock 1.2.2), which the `256m` group's release carries next to the sysupgrade
image. Back to stock: hold Reset while powering on until the LED is solid red, set
the PC to 192.168.0.10/24, open http://192.168.0.1 and upload the official TP-Link
firmware. That recovery page checks the RSA signature, so it refuses OpenWrt
images.
If an image boots but cannot be reached, press WPS in the failsafe window: the
board switches to the other rootfs slot and reboots. Press and release it, a
button held since power-on is not seen, and stop when the board reboots, or the
next boot takes it as another press. Reset in the same window enters failsafe.

The Xiaomi Mi Router AX3000T v2 is the exception for the first install: from
stock it is installed from a RAM-booted initramfs (steps in the commit that adds
the board; its note that upgrades must also go through the initramfs no longer
applies). The `256m` group's release carries
`openwrt-qualcommax-ipq50xx-xiaomi_mi-router-ax3000t-v2-initramfs-factory.ubi`,
which an installed system can write to boot one without UART; it runs from RAM,
so with Wi-Fi up it can run out of memory. Once installed, the board upgrades in
place like the others. Images built before in-place upgrades were allowed
refuse one: on those, check that `sysupgrade -T` shows only that refusal, then
run `sysupgrade -F` once with this board's sysupgrade image.

The TP-Link Archer AX55 v1 also gets
`openwrt-qualcommax-ipq50xx-tplink_archer-ax55-v1-initramfs-factory.ubi`, in the
`std` group. Units with the RTL8367S-VB switch have no wired network on an image
without its driver, the official one included, and this build has it. The file
is a UBI image with one volume, the kernel, and the root filesystem inside it, so
the boot loader starts it like any installed system and it then runs from RAM:
nothing it changes is kept. Written from a root shell on stock to the rootfs
slot that did not boot, with the boot flag switched to it (the steps are in
https://github.com/kuncy7/openwrt-ax55-v1), it gives a running OpenWrt from which
the sysupgrade image installs this tree for good. Not tried here on a VB unit;
our own AX55 has the older RTL8367S.

Every image is built with the whole plane in: `nss-tools-dwmac`, firmware
12.5-210 in the `std` group and 12.2-156 in the `256m` group (12.2-156 in both
up to `ipq50xx-2026.10.14`, 12.5-210 in both up to `ipq50xx-2026.11.11`), VLAN and PPPoE managers, ath11k with the NSS patches, plus `ip-full`
and `iperf3` for checking it. There is no LuCI in the images:
`apk update && apk add luci` installs it, and `apk add luci-app-nss` then adds
Status -> NSS Offload. Like any package added later, LuCI is gone after a
sysupgrade and has to be installed again. Boards come in two groups, because
the NSS firmware version and the NSS memory profile are a build-time choice for
the whole image (both groups carry the 802.11s mesh offload). ath11k
picks its own memory profile when a radio probes, from the RAM size (see
*Memory profiles* under *256 MB boards*), so the same driver serves both groups:

| group | boards | memory profile |
|---|---|---|
| `std` | 512 MB and 1 GB boards (the release notes list them) | ath11k 512M or 1G by the RAM size (picked at boot), NSS medium |
| `256m` | Cudy P5 (also the U-Boot mod layout), H3C Magic NX30, H3C Magic RC3000 v1, v2 and v3, Mercusys MR80X v2, Ruijie RG-MA3063, TP-Link Archer Air R5 v1, TP-Link Archer AX53 v2, TP-Link Archer AX58 v2, TP-Link EX511 v2, Xiaomi CR8806 (also CR8808, CR8809, Redmi AX3000), Xiaomi CR8816, Xiaomi Redmi AX3000 (single rootfs layout), Xiaomi Mi Router AX3000T v2 | ath11k 256M (picked at boot), NSS low |

The exact configuration of each group is in `.github/ci/ipq50xx/` (`common.config`
+ `<group>.config` + `kmods-extra.config`) and, for a given release, in the
attached `config-<group>.buildinfo`. `feeds-<group>.buildinfo` next to it names
the commit of every feed the build used. `feeds.conf.default` follows the nss
feed by branch, so the tag of this tree alone does not pin the feed; to rebuild
a release, put those lines into `feeds.conf`.

### Kernel modules that are not in the image

Wireguard, tun, USB storage and USB network adapters, extra
filesystems, GRE/VXLAN/L2TP, bonding, nft extras and the like are built as
packages, not into the image. The image already lists the repository they
live in, so on the router it is just:

```sh
apk update
apk add kmod-wireguard wireguard-tools luci-proto-wireguard
```

The kernel modules come from this build's own repository on GitHub Pages
(`https://kuncy7.github.io/openwrt-nss-edma/<tag>/<group>/`), everything else
from the regular OpenWrt snapshot feeds, which the image lists as well. The
full list of modules is `.github/ci/ipq50xx/kmods-extra.config`; if you need
one that is not there, open an issue or a pull request adding it to that
file, and it is in the next build.

Why a repository per build: a kernel module only installs on the kernel it
was built for - `apk` checks `kernel=<version>~<vermagic>` - and the kernel in
these images is not the official one, so the official `kmods` feed cannot
serve them (`apk` says "no such package"). After a sysupgrade to a newer
release, run `apk update` and install the modules again; they come from the
new release's repository, which the new image already lists. A repository
stays online for the newest eight builds, three builds longer than its
release.

## Quick start

```sh
git clone -b c3po-tag-8021q https://github.com/kuncy7/openwrt-nss-edma.git
cd openwrt-nss-edma

./scripts/feeds update -a && ./scripts/feeds install -a
./scripts/feeds list -r nss | grep -q qca-nss-drv && echo "nss feed OK"

make menuconfig
make -j$(nproc)
```

`feeds.conf.default` already names the companion feed (`nss`, branch
`ipq50xx-rebase`). A `feeds.conf` of your own takes precedence over it, so
if you keep one, it needs that same line. Any other NSS feed builds
`qca-nss-ecm` without `0051`, the patch that lets ECM send a flow through a
DSA port: Julius's archived `edma-nss` at the very same package version, the
archived `ipq50xx-nss` branch of ours at an older one. That image boots,
answers ping, and passes LAN<->LAN and Wi-Fi<->Wi-Fi traffic; every TCP flow
between a switch port (LAN or WAN) and anything the firmware carries stalls
the moment ECM accelerates it. The version string does not always tell them
apart; this does, on the router:

```sh
grep -c dsa_port_from_netdev /lib/modules/$(uname -r)/ecm.ko   # 1 = patched, 0 = not
```

**Select `nss-tools-dwmac` in menuconfig, as `<*>` and not `<M>`**
(Network -> nss-tools-dwmac, or `CONFIG_PACKAGE_nss-tools-dwmac=y`). It
pulls in every kmod the plane needs, and it is the package that actually
arms the firmware: without it the glue and the driver load, wait for each
other and nothing happens - `fw_mask` stays `0x0` and the log says
"deferring NSS core probe until a port is armed". `=m` builds the package
but leaves it out of the image, which looks exactly the same. Four people
have been caught by one or the other, so the one check worth doing on a
fresh image is:

```sh
ls /etc/rc.d | grep S19nss     # the arming service is installed
logread -e nss                 # ends with "NSS wired plane + ECM up"
```

Note the service installs as `/etc/init.d/nss`, not `nss-dwmac`.

### Rebuilding on top of an existing build directory

Selecting `nss-tools-dwmac` also switches off the boot-time autoload of
`ath11k`, `ath11k_ahb` and `ath11k_pci`: the `nss` service loads them itself,
after the plane is armed, because `ath11k_base` takes `nss.enabled` from the
module parameter at probe time and never retries. A radio probed before the
core is up stays on the host path for the rest of the boot, or wedges its Q6
outright.

That switch lives in a `make` conditional in `package/kernel/mac80211/ath.mk`,
and **OpenWrt does not rebuild a package because a conditional changed**. On a
tree that has already been built once - including one you only pulled new
commits into - the old package is reused and the change never reaches the
image. Three people have been caught by this. So after changing that symbol,
or after pulling:

```sh
make package/kernel/mac80211/clean
make -j$(nproc)
```

The check on the running board is one line - these files must **not** exist:

```sh
ls /etc/modules.d/ath11k*
```

If they do, the gate is not in your image, and the log will show
`nss state in default init state` / `NSS SOC Initialization Failed :-22`
seconds *before* `nss core 0 booted successfully`.

The `.config` the validated image was built from, reduced to what matters
(everything the packages depend on is pulled in by `nss-tools-dwmac`):

```
CONFIG_TARGET_qualcommax=y
CONFIG_TARGET_qualcommax_ipq50xx=y
CONFIG_TARGET_qualcommax_ipq50xx_DEVICE_glinet_gl-b3000=y

# the runtime; depends on kmod-qca-dwmac-nss, kmod-qca-nss-drv,
# kmod-qca-nss-ecm, kmod-qca-nss-drv-vlan-mgr, kmod-qca8337-nss
CONFIG_PACKAGE_nss-tools-dwmac=y

# firmware: 12.5-210, the one in the release images; 12.2-156 works as
# well - see below, and build for the version you run
CONFIG_PACKAGE_nss-firmware=y
CONFIG_NSS_FIRMWARE_VERSION_12_5=y
CONFIG_NSS_MEM_PROFILE_MEDIUM=y

# qca-nss-drv features the plane uses
CONFIG_NSS_DRV_VLAN_ENABLE=y
CONFIG_NSS_DRV_IPV6_ENABLE=y
CONFIG_NSS_DRV_VIRT_IF_ENABLE=y

# PPPoE: the kernel side builds, but ECM only accelerates PPPoE when this
# connection manager is present - without it flows are tracked and never
# offloaded, with nothing in the log to say so.
CONFIG_PACKAGE_kmod-ppp=y
CONFIG_PACKAGE_kmod-pppoe=y
CONFIG_PACKAGE_kmod-qca-nss-drv-pppoe=y

# ath11k with the NSS patches applied. Needed for the Wi-Fi offload, and
# the validated combination for the wired plane as well.
CONFIG_PACKAGE_MAC80211_NSS_SUPPORT=y
CONFIG_ATH11K_NSS_SUPPORT=y
CONFIG_NSS_DRV_WIFIOFFLOAD_ENABLE=y
CONFIG_NSS_DRV_WIFI_EXT_VDEV_ENABLE=y
```

The two boards here with a USB socket - the TP-Link Archer AX55 v1 and the
Linksys MR5500 - also carry the storage half of USB in their
`DEVICE_PACKAGES` (`kmod-usb-storage`, `-uas`, vfat/exfat/ntfs3 with their
code pages, `block-mount`, `usbutils`). The target's defaults only bring the
host controller, which leaves an image where a stick enumerates and nothing
on it can be read.

Do **not** override the ath11k firmware with files from a stock image. The
package's `WLAN.HK.2.7.0.1` is the one that runs stably here; the stock
`2.9.r4` blob makes the internal 2.4 GHz radio's Q6 assert (`PHY0M3`) about
thirteen minutes after the BSS comes up, on this driver, every time.

Every NSS board here runs that image, `ath11k-firmware-ipq5018-qcn6122`,
including the ones whose second radio is a PCIe QCN9074 and that have no
QCN6122 at all (Xiaomi AX6000, Redmi AX5400, Linksys MR5500, MX5500 and
SPNMX56, Yuncore AX850): they start only user PD 1 of it. On the single-PD
`WLAN.HK.2.6.0.1` image of `ath11k-firmware-ipq5018` the 2.4 GHz radio stops
completing new associations some minutes after boot once Wi-Fi offload is
on - a station that leaves does not get back in, the ones already connected
keep working. The device tree of these boards carries the memory layout of
the multi-PD image, so the two have to match: a full `.config` kept from an
older build still has `CONFIG_PACKAGE_ath11k-firmware-ipq5018=y` and the new
package unset, and gives an image whose 2.4 GHz radio does not come up
(`ath11k c000000.wifi: segment outside memory range`). Start from a fresh
`.config`, or unset the first and set
`CONFIG_PACKAGE_ath11k-firmware-ipq5018-qcn6122=y`.

### Firmware: 12.5-210 and 12.2-156

The `std` release images carry `NSS.FW.12.5-210-MP` since 15 October 2026
(`NSS_FIRMWARE_VERSION_12_5` in `.github/ci/ipq50xx/std.config`). The `256m`
images carried it from 15 October to `ipq50xx-2026.11.11` and are back on
`NSS.FW.12.2-156-MP.R` after it (`NSS_FIRMWARE_VERSION_12_2` in
`.github/ci/ipq50xx/256m.config`): with 12.5-210, some 802.11ac clients (an
MT7612U USB adapter in the report) leave payload buffers in the firmware round
after round, a few hundred per minute of download on 5 GHz, which the small
pool of a 256 MB board cannot afford; 12.2-156 gives them back with the same
client (kuncy7/openwrt-nss-edma#64, measured on an H3C Magic RC3000 v1 with
this group's config; not seen with a Wi-Fi 6 client). Before 15 October every image carried
12.2-156, the newest firmware published for IPQ5018 (May 2025, nine months
after 12.5), which most measurements in this file were taken on. On the
GL-B3000 and the Archer AX55 v1 the two carry the same routed, bridged and
802.11s mesh traffic at the same speed. The feed defaults to 12.5; a `.config`
of your own that already names a version keeps it.

**One image, either firmware.** The two lay out the Wi-Fi peer statistics
differently (196 against 212 bytes per entry). `qca-nss-drv` reads the line
from the version string of the file it loads and hands ath11k each entry in
one layout (feed patches `0151` and `0152`, `nss-extra/ath11k/999-9973`), so
this is not a build-time matter any more; the counters a 12.2 firmware does
not report read 0.

The images carry both files, `/lib/firmware/qca-nss0-retail-12.5.bin` and
`-12.2.bin` (`NSS_FIRMWARE_IPQ50XX_BOTH` of the `nss-firmware` package, on by
default; 0.8 MB each), and `qca-nss0-retail.bin` is a link to the one the
image was built for. `nss.general.firmware` (`auto`, `12.5`, `12.2`) names the
one the core boots. Unset or `auto` is 12.2 on a board with less than 384 MB
of RAM and the build's own everywhere else. The service writes it to the
`firmware` parameter of `qca-nss-drv` before the first port is armed, and the
driver then loads `qca-nss0-retail-<line>.bin` and logs the version it found
in the file (`/sys/module/qca_nss_drv/parameters/firmware_line`: 1205 or
1202); a change takes a reboot:

```
uci set nss.general.firmware='12.2'; uci commit nss; reboot
```

- **12.5-210-MP** runs: on a GL-B3000 it brought both radios up on the
  offload, carried routed and Wi-Fi<->LAN TCP through the firmware and came
  through a cold boot (23 September 2026), and accelerated the bridged traffic
  of an access point with a VLAN-aware bridge (2 October 2026). Two earlier
  notes here did not hold up when they were repeated: that 12.5 refuses VAP
  allocation, and that it ignores the host's TX checksum-generation flags -
  with the glue advertising the firmware's features, TCP from the router
  itself works with `fw_csum` on, on 12.2 and on 12.5 alike, over IPv4 and
  IPv6 and with a VLAN on top of a port. `fw_csum` still defaults to off: it
  only helps traffic the router itself sends (`nss.general.fw_csum`, see the
  `uci` knobs).
- **11.4-6** refuses VAP allocation.

## How the plane comes up

A plain reboot is stock OpenWrt on the host stack. The `nss` service
(`START=19`, before netifd) then does, in this order:

1. **Makes the CPU port speak plain 802.1Q.** On the `dsa` topology (the
   default, see *Topology*) the switch keeps its DSA driver and the service
   switches the conduit's tag protocol to the switch's tag_8021q tagger
   (`qca-8021q`, `rtl8365mb-8021q`, `an8855-8021q`, `yt921x-8021q`). On the trunk topology `qca8k` has done
   the hard bring-up (SerDes, clocks, uniphy) at boot; the service unbinds it
   and loads `qca8337-nss` with the VTU map from `nss.general.vtu`.
2. Loads `qca-dwmac-nss` and `qca-nss-drv`. Both are inert at this point:
   `qca-nss-drv`'s probe defers until a port is armed.
3. With `nss.general.wifi_offload=0`, loads ath11k on the host path. With the
   default `1` it leaves ath11k to `nss-dwmac-up`, which loads it after the arm.
4. Starts `/usr/sbin/nss-dwmac-up` alongside netifd. That script waits until
   the trunk - the DSA conduit on `dsa` - is up and the `lan` interface is up
   *in netifd's own view*, on the trunk topology also until the bridge has set
   the promiscuous flag on the trunk; then it arms the firmware (`fw_mask` in
   debugfs), waits for the port to show `started`, loads `qca-nss-vlan` and,
   on `dsa`, `qca-dsa-nss`, which gives the DSA ports their firmware VLAN
   interfaces; last, ECM with `front_end_selection=1` and
   `accel_delay_pkts=1`.

Three orderings that fail *silently* - each measured, each cost days - are the
reason for the waiting:

- **arming on a down interface**: the firmware starts, TX works, and not one
  ingress frame is ever delivered;
- **arming while netifd is still applying config**: netifd bounces the
  interface mid-takeover, and the promiscuous flag the bridge sets afterwards
  never reaches the hardware (the RX filter only reaches the GMAC while the
  host still owns it);
- **loading `qca-nss-vlan` before the arm**: the VLAN manager resolves the
  trunk's NSS interface number at `NETDEV_REGISTER` time; before the arm that
  number does not exist, registration fails silently (the driver's debug
  macros are compiled out at the default log level), and every tagged frame
  disappears. Loaded *after* the arm, its notifier replays `NETDEV_REGISTER`
  for the existing `eth0.<vid>` netdevs, so ordering against netifd stops
  mattering.

If firmware takeover fails after successful switch setup, the box keeps running
on the host path **with the same topology**. A switch setup failure on the
trunk topology is different:
`qca8337-nss` attempts to block the wired ports to protect VLAN isolation, and the
service loads host Wi-Fi for recovery. Remote access then depends on an already
configured Wi-Fi connection; a freshly flashed device without that fallback may
be unreachable over the network and need local recovery. This blocked state does
not mean the router is bricked. Check `dmesg` for the switch setup error and correct
the board/VLAN settings before retrying.

### Topology

**`nss.general.topology='dsa'`** (C-3PO), the default on this branch, keeps
the switch driver bound and the ports as they are on a stock image -
`lan1`/`lan2`/`wan`, `br-lan` on the lan ports, `wan` (or `wan.35` for a
PPPoE ISP) as the WAN device. The service
switches the conduit's tag protocol to the switch's tag_8021q tagger before
netifd runs - `qca-8021q` for `qca8k` (QCA8337), `rtl8365mb-8021q` for
`rtl8365mb` (RTL8367S), `an8855-8021q` for the Airoha AN8855,
`yt921x-8021q` for `yt921x` (Motorcomm YT9215S) - so the switch
talks to the CPU in plain 802.1Q, which the firmware parses, and after the
arm `qca-dsa-nss` gives every port, bridge, VLAN of a VLAN-aware bridge and
802.1Q upper of a port a firmware VLAN interface so ECM can write rules for
them.

What the VID cannot carry on the AN8855: a frame that a port of a bridge
sends to the CPU, trapped link-local frames included (STP BPDUs, 802.1X,
LLDP), arrives in the bridge's VLAN, so the host knows the bridge it came
from but not the port. Per-port STP state, wired 802.1X and LLDP
neighbours are therefore not reliable on bridged ports of this switch; a
standalone port keeps its own VID and is not affected. Avoid loops through
bridged AN8855 ports: STP still runs, but it cannot tell which port a BPDU
came in on.

On the YT9215S, frames to the link-local addresses take another road: a
rule per port sends them to the CPU in the port's own VLAN, so LACP, 802.1X
and LLDP frames arrive with the port they came in on, bridged or not, and
are not flooded. STP BPDUs arrive the same way. The host sends its own with
the Motorcomm tag, which the switch takes on one CPU port only: STP runs on
the ports of that conduit (`eth1` on the CR8816) and cannot send on a port
of the other one (`wan` on `eth0`), which the kernel log says once. Tried
on the CR8816 against a host that sends BPDUs and with two of its own
ports joined into a loop, which STP then blocks; not against a second
switch.

A bond or team over YT9215S ports is not offloaded in `yt921x-8021q` mode:
the switch would pick the member by its hash also for what the host sends
on one member, LACPDUs included. The members stay standalone ports and the
kernel does the LAG. LACP negotiates and a member can fail and return
(measured on the CR8816, about 0.8 Gbit/s for one flow between the bond and
`lan3`), but what goes through the LAG takes the host CPU and is not
accelerated by the firmware. With the Motorcomm tag the switch offloads the
LAG. The tagger cannot change while a port is in a LAG.

Also on the AN8855 in this mode:

- A bridge-wide `vlan_filtering` change is one switch transaction, undone as
  a whole if a register write fails. Other changes are not transactional
  across callbacks. If a port fails to leave VLAN filtering when it leaves a
  bridge, the driver logs it and shuts the port until the filtering reset
  that follows the leave finishes the job.
- VID 0, which the 8021q layer adds to every port that comes up, is accepted
  without touching the switch. Priority-tagged frames (VID 0 on the wire)
  are untested.
- Unknown unicast, multicast and broadcast floods include the CPU port, so the
  host sees flooded traffic of every port.

On all four switches, an ordinary frame that a port of a bridge sends to the
CPU also arrives in the bridge's VLAN, and the bridge files it under the first
of its ports that forwards. Unicast does not suffer, since the switch forwards
between its own ports by its own FDB, but IGMP/MLD snooping does: a membership
report from one port is registered on another, and the group's traffic then
misses the port that asked for it (measured on the QCA8337, VLAN-aware bridges
included, [#48](https://github.com/kuncy7/openwrt-nss-edma/issues/48)). Leave
`igmp_snooping` off on bridges over switch ports, as OpenWrt does by default;
multicast is then flooded to every port of the bridge.

A board whose switch is driven by `qca8k`, `rtl8365mb`, `an8855` or `yt921x` gets the
`dsa` topology on first boot, and **nothing about the wiring is configured**: the
switch stays with its driver, so ports, CPU port and VLANs are the kernel's,
and the rest is read off the board at every boot - the GMACs from the nodes
their netdevs sit on (`ethernet@39c00000` = GMAC0 = `phys_if 0`,
`ethernet@39d00000` = GMAC1 = `phys_if 1`), the trunk as the conduit DSA hangs
the user ports off, and `fw_mask` from what netifd brought up: every CPU port
DSA gave user ports, plus any GMAC that is not a conduit and is up (a WAN PHY
of its own), never a second CPU port DSA left idle or a GMAC nothing
configured.
`nss-dwmac-probe` prints that view; `trunk`, `trunk_if`, `extra_ports` and
`fw_mask` in uci still override it if a board needs that. First boot changes
nothing about the wiring either: a board table that splits the DSA ports
across both CPU links (the Redmi AX5400, the Cudy P5, the CMCC PZ-L8, the
CR880x and the CR8816 put `lan1`-`lan3` on `eth1` and `wan` on `eth0`) is
kept exactly as `board.d` and netifd made it, and both links carry firmware
traffic - `fw_mask` derives `0x3`, and `tag_8021q` hands a port's VLAN to its
own CPU port alone, so neither link floods into the other. On the CR8816 the
split needs `yt921x-8021q`: the Motorcomm tag (`yt921x`, with the NSS plane
off) works on one CPU port only, so there every port stays on `eth1` and
moving one to `eth0` is refused.

Builds before 10 November 2026 consolidated such a split on first boot: every
port was moved onto the link carrying most of them (`wan` to `eth1` on the
four boards that had the split then), because the plane armed one conduit
only and a port on the other link stayed on the host path. A board first set
up by one of those builds still has that move in `/etc/config/network`, and
first boot does not run again on its own - undo it by hand to get the split
back:

```
uci show network | grep "name='wan'"       # the section the script wrote
uci -q delete network.@device[1].conduit   # board.d's eth0 applies again
uci commit network
reboot
```
The VTU and the `qca8337-nss` parameters have no meaning here. A tagged ISP VLAN or a VLAN
for an SSID is plain netifd (`wan.35`, `lan1.10`, also on a port that sits in
a VLAN-unaware bridge - `wan.99` next to `wan` in `br-lan` for a dumb AP's
guest SSID): the kernel installs it in the switch. To try it on a board that migrated to the trunk on another image:
`uci set nss.general.topology='dsa'`, put the network config back on the DSA
ports, reboot. Measured on the GL-B3000 against the trunk topology:
the same plane (5 GHz → NAT → WAN 597/570/631 up, 650/642/629 down Mbit/s
at 1-6 % CPU), and PPPoE over `wan.35` accelerated (see below). On the
TP-Link Archer AX55 v1 (RTL8367S), with nothing in uci but the defaults and
`wifi_offload`: 5 GHz → NAT → WAN 532/502/457 up, 582/693/597 down Mbit/s at
4-6 % CPU. Wi-Fi offload is on by default here as well, also where the DTS
asks for `qcom,ath11k-fw-memory-mode = <1>` (the AX55, the Xiaomi AX6000 and
others): wifili runs in that mode - measured on the AX55 and on two AX6000s -
and the service only logs a warning; `nss.general.wifi_offload=0` keeps the
radios on the host. Not yet: switches other than these four.

**VLAN-aware bridges** (`bridge-vlan` sections, `vlan_filtering`) work on
all four taggers: the bridge's VLANs go into the switch as they are, PVID and
untagged included, the CPU port is a tagged member of each, and the tagger
hands a frame in one of them to the bridge by its VID (which of the bridge's
ports it came from is not known - the same imprecise receive as for a
VLAN-unaware bridge, and the switch forwards between its own ports by
itself). The one rule that stays: a VID names one thing on the whole switch
- the VLAN of one VLAN-aware bridge, or an 802.1Q upper of one port -
because the VID is all the tagger has. The VLANs of a VLAN-unaware bridge
are not in the switch and do not count: an ordinary `br-lan` with its
default PVID 1 can sit next to a VLAN-aware bridge that uses VID 1. They
go into the switch when the bridge has `vlan_filtering` turned on, which is
refused if one of them is taken by then, and leave it when it is turned off.
On the AN8855, a port of a VLAN-unaware bridge forwards tagged frames
between the bridge's ports as they are, as `mt7530` does.

On the YT9215S (`yt921x-8021q`), a port of a VLAN-unaware bridge drops
tagged frames that are not an 802.1Q upper's, and the ports of one bridge
must share one conduit: on the CR8816 `wan` has to go back to `eth1`
before it can join `br-lan` (as the member of VLAN 2 below, say), or the
join is refused with "the ports of a bridge must share one conduit".

Flows through such a bridge are accelerated like the rest. `qca-dsa-nss`
gives each VLAN of the bridge a firmware VLAN interface on the conduit (the
firmware hands a tagged frame it has no interface for to the host), and ECM
writes the rule on the conduit with the flow's VLAN as its tag (`0052`) -
for a tagged and an untagged member port alike, since the conduit carries
the tag either way. Routing between two VLANs of the one bridge is
accelerated too: a guest VLAN to the LAN, or the WAN port made a member of
VLAN 2 and the WAN on `br-lan.2`. Stock ECM refused every such flow; `0053`
gives each side of a routed flow its own VLAN, the one of its `br-lan.N`.
What stays on the host path: ICMP, GRE, ESP and multicast through a port of
a VLAN-aware bridge (only the TCP/UDP frontends know the flow's VLAN), and
bridged flows to a host that uses one MAC in several VLANs of the bridge -
802.1Q sub-interfaces on one NIC, a managed switch behind a port - where
ECM takes the VLAN from the FDB, which cannot tell them apart, and refuses
the flow rather than guess.
Turn `vlan_filtering` on in the config (uci or LuCI), not with `ip link set
br-lan type bridge vlan_filtering 1` on a running bridge: netifd then rebuilds
the bridge and the switch gets its VLANs, while switched on in place the wired
ports have no VLAN in the switch and stay dead until the next network reload.
A bridge with `vlan_filtering` and no `bridge-vlan` section keeps VLAN 1 as
upstream does (the QSDK bridge patch `0966` used to drop it, and the LAN
with it; it no longer does).

**The trunk (`vlan-trunk`, `lan-trunk`)** stays supported next to it. A board
with no such switch gets it on first boot from the board table (see
*Porting*), and a board that migrated on an earlier image keeps it: `eth0` is
the switch trunk, netifd builds `eth0.1` (lan) and `eth0.2` (wan) on it. That
migration rewrote a DSA-style network config once (`br-lan` ports → `eth0.1`,
`wan`/`wan6` device → `eth0.2`) and left a marker
(`nss.general.topology='vlan-trunk'`) so it never runs again. The VTU and the
`qca8337-nss` parameters belong to this topology alone; see *Why DSA has to
go*.

### `uci` knobs (`/etc/config/nss`, section `general`)

On the `dsa` topology only the first two matter (`fw_logbuf` has its default);
`fw_mask`, `trunk`, `trunk_if` and `extra_ports` are read off the board and
the uci values, if set, override that. The switch rows are for the trunk
topology alone.

| Option | Default | Meaning |
|---|---|---|
| `enabled` | `1` | `0` = stay on the host stack (same topology, no firmware) |
| `wifi_offload` | `1` | load ath11k with `nss_offload=1`, after the arm. Needs ath11k built with NSS support (the service warns if it is not). `0` = Wi-Fi on the host path. |
| `fw_mask` | `0x2` | bitmask of GMACs to hand to the firmware; bit N = GMAC N, and every bit needs a netdev (`trunk` / `extra_ports`). `0x3` arms both; two GMACs have run on the Linksys SPNMX56 and MX6200, the Xunison D50 and the Redmi AX5400 (see *Porting*). |
| `vtu` | *(B3000 wiring on the B3000, empty elsewhere)* | VTU program for `qca8337-nss`; empty = VTU off, the switch stays one untagged LAN. Needed when WAN shares the trunk, and for every further VLAN - an ISP's tagged VLAN, a VLAN per SSID - which the switch drops unless it is listed (examples in *Porting*) |
| `trunk` | `eth0` | the switch trunk netdev. `eth1` on a board whose GMAC0 has a netdev of its own - a WAN PHY (Xunison D50, Zyxel SCR50AXE) or a second link into the switch (Redmi AX5400, CMCC PZ-L8); `lan` on the MX6200, which has no switch. |
| `trunk_if` | `1` | which GMAC the trunk is = its NSS phys_if. `0` where the switch hangs off GMAC0 (SPNMX56, AX6000) or there is no switch (MX6200). |
| `extra_ports` | *(empty)* | other GMACs in use, as `<if>:<netdev>` entries - the D50's ethernet WAN is `0:wan`, the SPNMX56's 2.5G PHY `1:wan`, the Redmi AX5400's second link into the switch `0:eth0` (WAN on `eth0.2`, LAN on `eth1.1`). Named here, armed by `fw_mask`. |
| `fabric` | `qca8337` | which switch the trunk goes through: `qca8337` (unbind `qca8k`, re-arm with `qca8337-nss`), `rtl8367s` (an RTL8367S-VB: unbind `rtl8365mb`, re-arm with `rtl8367s-nss` - the Archer AX55 v1), or `none` on a board with no switch, or one whose DSA driver stays bound (EX511 v2): skips the unbind and the fabric module. |
| `switch_dev` | `90000.mdio-1:11` | the switch's MDIO device, unbound from its DSA driver before the re-arm. `90000.mdio-1:18` on the I-O DATA WN-DAX3000GR and the Elecom WRC-X3000GS2 / GST2; `90000.mdio-1:1d` (address 29) for the RTL8367S on the Archer AX55 v1. |
| `switch_args` | *(empty)* | further fabric module parameters, passed verbatim. `qca8337-nss`: `cpu_port=`, `ports=`, `wake_phys=`, `bus_via=`; `rtl8367s-nss`: `trunk_port=`, `ports=`, `phys=`, `force_val=`, `pvids=` (its defaults are the AX55 wiring). |
| `meminfo` | *(empty; GMAC1's rings in SDRAM on the Redmi AX5400, MR5500, MX5500, AX6000, and H3C Magic NX54)* | where the firmware keeps the GMAC descriptor rings, written to `qca-nss-drv`'s `meminfo_user_config` before the core boots, e.g. `<0, gmac_tx_desc_1, SDRAM>, <0, gmac_rx_desc_1, SDRAM>`. With GMAC1's rings in the default `UTCM_SHARED` the port never starts on those five boards (`rs=0 ts=0`, `rx_fw=0`) - worth trying on any other board with that symptom. `default` keeps the firmware's placement on them. `grep gmac /sys/kernel/debug/qca-nss-drv/meminfo/core0` shows where they ended up. |
| `fw_csum` | *(unset = off)* | `1` lets the firmware compute TX checksums and segment TSO frames for traffic the router itself sends (the glue's `fw_csum` parameter); forwarded traffic never uses either. The service writes it before any port starts, so it applies from boot. Set by hand afterwards (`/sys/module/qca_dwmac_nss/parameters/fw_csum`) it needs the GMAC's netdev taken down and up, and that closes every DSA port on it until each is brought up again. DSA ports keep the offload features they copied from the conduit when they were created, so through a switch port only the checksum is offloaded (seen on an Archer AX55: the conduit shows TSO, its ports do not); TSO needs a GMAC that is a netdev of its own. |
| `fw_logbuf` | `256` | firmware log ring size, read at `/sys/kernel/debug/qca-nss-drv/logs` |
| `udp_denied_ports`, `tcp_denied_ports` | *(empty)* | ports ECM does not accelerate: a connection whose source or destination port is listed stays on the Linux path, IPv4 and IPv6 alike - for traffic that software on the router has to see packet by packet (`tc`, eBPF). Lists, e.g. `uci add_list nss.general.udp_denied_ports='53'`; single ports only, at most 32 per protocol. Applied whenever ECM comes up and by `/etc/init.d/nss reload`, which also drops the existing acceleration rules (not the connections) so the change takes effect at once. |

There is no runtime detach. `/etc/init.d/nss stop` prints how to disable the
plane across reboots; returning to the host path needs a reboot.

### CPU clock

The A53 cores run at 1008 MHz when idle and go up to 1296 MHz under load
(`schedutil`; patches 0973-0975). 1296 MHz is above the rated 1008 MHz, at the
same fixed 1.1 V, since these boards have no CPU regulator. Most chips hold it,
but one IPQ5000 (a Redmi AX3000) corrupted memory and reset under load at
1296 MHz and ran clean at 1008 MHz (kuncy7/openwrt-nss-edma#78). Traffic the
NSS firmware forwards does not need the higher clock; it helps what the host
itself does, such as WireGuard. To keep the cores at 1008 MHz:

```
uci set pbuf.opt.scaling_max_freq='1008000'
uci commit pbuf
reboot
```

`qca-nss-pbuf` writes it to every core at boot (late in the boot, `START=95`),
and `cat /sys/devices/system/cpu/cpufreq/policy0/scaling_max_freq` shows it.

### Checking that it works

```sh
cat /sys/kernel/debug/qca-dwmac-nss/status        # phys_if 1: started dev=eth0 ...
logread -e nss                                    # "NSS wired plane + ECM up (Wi-Fi on the NSS path)"
cat /sys/kernel/debug/ecm/ecm_nss_ipv4/tcp_accelerated_count   # > 0 under traffic
grep -m1 ipv4_rx_pkts /sys/kernel/debug/qca-nss-drv/stats/ipv4  # climbing under traffic
```

Two things that mislead: on the trunk topology the `eth0.1` / `eth0.2`
**counters do not see accelerated traffic** - they show the first packet of
each flow and then stop (on `dsa` the port counters come from the switch's
MIB and do) - and `ipv4_rx_byts` in the firmware stats counts **both directions** of a
flow, so read it as roughly double the useful throughput. `top` is the honest
gauge: idle stays above 90 % under a full-rate flow, softirq stays flat.

A third one comes with a config carried over from another build: **kernel flow
offloading** (`firewall.@defaults[0].flow_offloading`, the usual advice for a
router without a hardware fast path). Its nft flowtable forwards every
established TCP flow from its ingress hook, before the netfilter hooks ECM
classifies from, so ECM never sees the flow and the firmware exceptions every
packet of it to the host - the plane reports armed, `tcp_accelerated_count`
stays put, `ipv4_tcp_no_icme` climbs and a Wi-Fi to WAN flow costs 30-60 %
CPU instead of 3-5 %. The first boot clears the option (`98-nss-offload`) and
`nss-dwmac-up` warns in the log if a flowtable is back; `nft list flowtables`
must print nothing. A pinned IRQ layout in `/etc/rc.local` from the old build
belongs in the same clean-up: `nss-irq-affinity` sets its own.

One more that is not the plane at all but looked like a hung router: after
`/etc/init.d/network restart` on a config with several DHCP-serving
interfaces (a guest and an IoT VLAN next to the LAN), **dnsmasq could stay
dead** - clients lost their leases while the box itself answered on
link-local or on another VLAN. The cause is upstream
([#25409](https://github.com/openwrt/openwrt/issues/25409)): every interface
event runs a reload, a reload with a changed config restarts the jailed
instance and then signals it, and the signal kills the new ujail before it
has its handlers; procd counts each of those as a crash and gives up after
five (`logread` shows `Instance dnsmasq::... in a crash loop`). This branch
carries a fix in `dnsmasq.init`: the reload signals the instance only when
its generated config did not change - a changed one has just been restarted
and reads everything anyway (measured: 5 of 6 reloads killed dnsmasq before,
0 of 8 after). On an image without it, `/etc/init.d/dnsmasq start` brings it
back and a reboot resets the count.

## Why DSA has to go

The port model on this SoC is the reverse of ipq807x: the NSS `phys_if` is the
GMAC, and the netdev is the switch trunk. The firmware parses 802.1Q natively
(dynamic interface type 17) but cannot parse the two-byte Atheros header that
DSA's `tag_qca` puts where the ethertype should be; and DSA user ports never
get an NSS interface number, so ECM would not try to accelerate them anyway.
On IPQ5018, **DSA user ports and ECM acceleration are mutually exclusive** -
with the Atheros header. They are not with the `qca-8021q` tagger, which puts
the source port in a VLAN tag instead; that is the `dsa` topology above, the
default, and this section describes the trunk topology that stays supported
next to it.

If you are seeing `eth_rx_unknown_l3_protocol` counting most of your frames,
with `iface_count=0` and `accelerated_count=0`, on a QCA8337 board: this is
why, and no ECM patch will fix it.

What works instead: let `qca8k` do the bring-up, unbind it, and program the
fabric directly - MACs on, Atheros header off, VLANs in the VTU with the front
ports untagged in their VLAN and the CPU port carrying all of them tagged.
`qca8337-nss` does exactly that over raw paged MDIO (the protocol is copied from
`qca8k-8xxx.c`). It is not a probe-based driver: nothing binds automatically,
it reaches the switch through *named* MDIO devices given as parameters.

| Parameter | Default | Meaning |
|---|---|---|
| `bus_via` | `90000.mdio-1:01` | any MDIO device on the switch's bus, used to find the bus |
| `wake_phys` | `90000.mdio-1:00,…:01,…:02` | front-panel PHYs to power back up (qca8k's teardown leaves them in BMCR power-down) |
| `vlans` | *(empty = off)* | VTU program, `<vid>:<port><t|u>[,…][;…]`; a port listed `u` also gets the vid as PVID |
| `cpu_port` | `0` | the switch port wired to the SoC GMAC (forced 1G full duplex); `255` = none, for boards whose SoC link enters the switch through one of its PHYs and autonegotiates (AX6000, SPNMX56) |
| `ports` | `0x0f` | bitmask of switch ports to enable, CPU port included |
| `switch_fixup` | `1` | the MAC/header/flooding re-arm; `0` = only wake the PHYs |

Load it with `insmod`, not `modprobe`: kmodloader's `modprobe` drops module
parameters. The service does this for you.

## Porting to another IPQ5018 board

The board side is small. The parts, in order of effort:

1. **DTS**: add `#include "ipq5018-nss.dtsi"` to the board file. That is the
   entire diff between the B3000 DTS and a plain board, and without it there
   is no `nss@40000000` node, so `qca-nss-drv` never probes and nothing in
   this branch works - quietly (reported by @Pe3ucTop on an AX6000). **Every
   IPQ5018 board DTS in this branch already carries the line**; a board you
   add yourself needs it. It costs no memory: the 16 MB `nss_region`
   reservation sits in `ipq5018.dtsi` for every board either way. (On a
   256 MB board it does cost - 16 MB off `MemTotal` - and stock firmware
   reserves 8 MiB there; see *256 MB boards* below.)
2. **Which GMAC feeds what.** phys_if N is GMAC N. On the B3000 the switch is
   on GMAC1 (`fw_mask=0x2`, `trunk=eth0`, `trunk_if=1`) and GMAC0 is unused.
   The glue takes a map of netdevs per phys_if (`ifmap=1:eth0,0:wan`, or the
   same string into `/sys/kernel/debug/qca-dwmac-nss/ifmap`) and arms
   whichever bits `fw_mask` names, so a board with two GMACs in use - the
   switch on one and a WAN PHY on the other - can hand both to the firmware:
   `trunk_if` for the trunk's GMAC, `extra_ports='<if>:<netdev>'` for the
   other, `fw_mask=0x3`. Two GMACs, and a trunk on GMAC0, have run on the
   Linksys SPNMX56 and MX6200 and the Xunison D50.
   Every IPQ5018 board in `02_network` has an entry in the table
   (`nss-dwmac.defaults`, keyed on `board_name`, started by George
   Moussalem). Run on the board: GL-B3000, Linksys MX2000, SPNMX56 and
   MX6200, Xunison D50, CMCC MR3000D-CI (wired plane and 5 GHz offload on
   the table entry as written), Redmi AX5400 (both CPU links: LAN on
   `eth1.1`, WAN on `eth0.2`, Wi-Fi on the host), TP-Link EX511 v2
   (RTL8367D, both radios, see the switch note below), Xiaomi AX6000,
   Netgear WAX630E (no switch, both GMACs in `br-lan`, all three radios
   offloaded, see its notes below).
   Straight from the DTS, untested on the trunk: Linksys MX5500 and MR5500,
   Zyxel SCR50AXE, CMCC PZ-L8, I-O DATA WN-DAX3000GR, Elecom WRC-X3000GS2 /
   GST2, Yuncore AX830 and AX850, Lite-On WPX8324, AVM FRITZ!Box 4050. On those the settings apply themselves on
   first boot. Anything else logs a line telling you to set them by hand.

   The `dsa` topology needs no table entry. Besides the GL-B3000 it has run
   at testers' on the Linksys MX2000, MR5500 and MX5500, the Xiaomi AX6000,
   the Zyxel SCR50AXE, the Redmi AX5400, the Cudy P5 and the TP-Link Archer
   AX55 v1.

   The table applies once, on a config that has no `nss.general.topology`
   yet; a sysupgrade that keeps settings keeps the old layout. An AX5400
   already on the single-link layout (WAN on `eth1.2`) moves by hand:
   `fw_mask=0x3`, `extra_ports='0:eth0'`, `switch_args` and `vtu` as in
   the table, `network.wan.device` / `wan6.device` = `eth0.2`, reboot.

3. **The switch.** Find your MDIO device names with
   `ls /sys/bus/mdio_bus/devices/` and set `bus_via` / `wake_phys` from them;
   read the port wiring off the `ethernet-switch` node in your DTS and write
   `cpu_port`, `ports` and the `vlans` map from it. All of it goes into uci -
   `nss.general.vtu` for the VTU map, `nss.general.switch_args` for the rest,
   `nss.general.switch_dev` if the switch is not at `90000.mdio-1:11`.

   Two worked examples straight from the DTS files in this tree (untested on
   the boards themselves - the defaults are the only wiring validated here):

   | Board | CPU port | wan | lan | `switch_args` | `vtu` |
   |---|:---:|---|---|---|---|
   | GL-B3000 (default) | 0 | port 1 / PHY 0 | ports 2-3 / PHY 1-2 | *(none)* | `1:0t,2u,3u;2:0t,1u` |
   | Linksys MX2000 | 6 | port 2 / PHY 1 | ports 3-5 / PHY 2-4 | `cpu_port=6 ports=0x7c wake_phys=90000.mdio-1:01,90000.mdio-1:02,90000.mdio-1:03,90000.mdio-1:04` | `1:6t,3u,4u,5u;2:6t,2u` |
   | Linksys MR5500 | 6 | port 5 / PHY 4 | ports 1-4 / PHY 0-3 | `cpu_port=6 ports=0x7e wake_phys=90000.mdio-1:00,90000.mdio-1:01,90000.mdio-1:02,90000.mdio-1:03,90000.mdio-1:04` | `1:6t,1u,2u,3u,4u;2:6t,5u` |

   A board whose CPU port is not 0 was the one thing the fabric re-arm could
   not do until the `cpu_port` / `ports` parameters; with them the module
   carries no board assumption of its own any more.

   **More VLANs than lan and wan.** The switch carries only the VLANs listed
   in `vtu`; a VLAN missing there is dropped inside the switch, with nothing
   on the host. Each VLAN needs the CPU port tagged plus the ports it rides
   on, and the numbers are switch ports, not panel labels. Netifd then uses
   `<trunk>.<vid>` like any 802.1Q device. The module reads the map at boot,
   so reboot after changing it. Two layouts that run:

   | Use | Board | `vtu` | Netifd |
   |---|---|---|---|
   | ISP hands PPPoE over tagged VLAN 35 on the WAN jack | Linksys MX2000 (LS3434) | `1:6t,3u,4u,5u;35:6t,2t` | `eth0.35` as the PPPoE device |
   | Dumb AP: lan3 is a tagged uplink with VLANs 10-13 and 40; lan1, lan2 and the WAN jack are untagged ports in VLAN 10 | CMCC MR3000D-CI (csharper2005) - ports 1-3 = lan3/lan2/lan1, 4 = wan, 6 = CPU | `10:6t,1t,2u,3u,4u;11:6t,1t;12:6t,1t;13:6t,1t;40:6t,1t` | `eth1.10` … `eth1.40` in their bridges |

   **A Realtek switch (RTL8367D/S) takes a different route.** `qca8337-nss`
   does not apply, and on the RTL8367D the unbind trick does not work
   either: its CPU port is a phylink-managed SGMII PCS, so unbinding the
   driver takes the link down and the fabric goes quiet however correctly
   it was programmed. On the TP-Link EX511 v2 the switch stays on its DSA driver
   (`rtl8365mb`, with the RTL8367D family patch in this branch) and the CPU
   tag is turned off instead: `realtek,headerless-cpu-port` in the switch
   node selects `DSA_TAG_PROTO_NONE` and clears `CPU_CTRL_EN`, so `eth0`
   carries plain Ethernet the firmware can parse. The table entry is
   `fabric='none'`, `wan_on_trunk=0`, no VTU, and `keep_ports='wan lan1
   lan2 lan3 lan4'`: without a tagger the DSA user ports cannot receive, so
   they are not bridge members, but they must stay up - `dsa_port_disable()`
   writes `BR_STATE_DISABLED` into the switch, and a down port is dead in
   the fabric, not just a dark PHY - and with address learning enabled on
   them, since the driver only turns learning on at bridge join, which
   these ports never see. The result is one flat untagged domain across
   all five sockets (switched, not a hub): the WAN socket is a fifth LAN
   port - the first-boot script leaves `wan` with no protocol and removes
   `wan6` - and `bridge-vlan` does not work (it moves dead DSA ports into
   `br-lan` and drops `eth0` out of it, which cuts every connection
   including SSH). VLANs on a Realtek switch under this plane are an open
   item on this route. The Archer AX55 v1 (an RTL8367S-VB) takes the other
   one: its SerDes keeps its setup across the unbind, so the service unbinds
   `rtl8365mb` and `rtl8367s-nss` (gabonpivovich-web, PR #9) re-arms the
   fabric the way `qca8337-nss` does - force word on the trunk port, CPU
   tag off, VLAN table and PVIDs from `vtu`, egress mode, learning limit,
   front PHYs - which gives it VLANs like any QCA8337 board; on the EX511
   that route left the fabric quiet. The module only knows family D (chip
   ID `0x6642`); an AX55 v1 with a family C RTL8367S exists too, so the
   service asks the module to identify the chip *before* the unbind and
   leaves `rtl8365mb` bound on a refusal - that board stays on the `dsa`
   topology, which works on both. The table entries: `fabric='none'` for
   the EX511, `fabric='rtl8367s'` with `switch_dev='90000.mdio-1:1d'` and
   `vtu='1:6t,1u,2u,3u,4u;2:6t,0u'` for the AX55.

Also: a board whose WAN is on the internal GE PHY (GMAC0), like the D50, needs
no VTU at all - the switch only carries LANs, `vlans` can stay empty - and the
migration then puts `br-lan` on the untagged trunk and leaves `wan` alone
(`wan_on_trunk=0` in the table). Whether that WAN gets accelerated is
`fw_mask`: `0x2` keeps it on the host, `0x3` arms it as phys_if 0. Keep it at
`0x3`: on the D50 with `0x2`, ECM created no rule for LAN<->WAN at all and the
CPU sat at 90-100 %, against 4 % with both armed. After changing it, read
`status`: both ports should show `started` with `rs=3 ts=6`.

## What is accelerated

Legend: ✅ offloaded & validated ·
🟨 in code, not validated here · ⬜ not carried · ❌ not available.

| Feature | IPQ5018 | Notes |
|---|:---:|---|
| IPv4 NAT / routing | ✅ | ECM; ~900 Mbit/s at the single-CPU-port ceiling, host >90 % idle |
| IPv6 routing | 🟨 | built (`NSS_DRV_IPV6_ENABLE`), not measured |
| 802.1Q VLAN | ✅ | the trunk itself; `qca-nss-vlan` |
| VLAN-aware bridge (`bridge-vlan`) | ✅ | `dsa` topology: TCP/UDP routed and bridged through its ports, routing between its VLANs included (`0052`, `0053`); ICMP/GRE/ESP/multicast on the host |
| L2 between LAN ports | ✅ | in the switch fabric (same VLAN), never reaches the SoC |
| PPPoE | ✅ | Kernel patch `0961` gained the lockless `__ppp_hold_channels()` / `__ppp_is_multilink()` that ECM's deadlock fix needs, `kmod-qca-nss-drv-pppoe` is selected, and `nss-dwmac-up` **loads it** after the arm - without the manager in memory ECM tracks the PPPoE flows, marks every rule invalid and the WAN silently stays on the host path (measured: 0 rules, 22k exceptions in 20 s; the same silent failure AugustoAmaral hit before the package was selected at all, ~950 Mbit/s at 84-95 % idle on an AX6000 once it was in). Measured here on the `dsa` topology with the ISP's VLAN on the WAN port (`wan.35`, PPPoE server on the bench): rules created, 120k-157k firmware hits per 15-20 s, 0-65 exceptions, 2 % CPU, at the 100 Mbit/s ceiling of the bench client. On the trunk topology LS3434 runs it as `eth0.35` with `vtu='...;35:6t,2t'` (#154, #156): 890-950 down / 310 up at 1-5 % CPU. |
| Wi-Fi (wifili) | ✅ | both radios; 734/447 Mbit/s over 5 GHz through the router, host ~90 % idle. Needs the core-clock fix - see below |
| 802.11s mesh | ✅ | Both groups; encap/decap and the path tables in the firmware, open and SAE. See "Mesh" below |
| SQM / NSS qdiscs | ✅ | `dsa` topology: `sqm-scripts-nss` shapes the WAN flows in a lane on the conduit (`eth0`), the other ports' traffic passes unshaped; nsstbl + nssfq_codel in the firmware both ways (IGS for ingress). Measured on the GL-B3000: 91/91 Mbit/s at a 100/100 limit, 18/45 at 20/50, ~3 ms ping under load, host 97 % idle. See "SQM" below |
| Multicast through ECM | ⬜ | built off on ipq50xx until it is measured with the DSA port nodes; the feed reads the bridge MDB now, `qca-mcs` is gone |
| MAP-T / DS-Lite | 🟨 | `kmod-nat46` staging from the base; untested here |

### SQM

The firmware shaper only takes effect on a physical NSS interface. On the `dsa` topology that is the conduit `eth0`
alone: a port like `wan` is a firmware VLAN node and the accelerated flows go past it, so a shaper put there is
accepted and never sees a packet. `sqm-scripts-nss` (`nss-edma.qos`) handles this itself: with `option interface 'wan'`
it builds the tree on `eth0` as the first band of an `nssprio` root, leaves the second band unshaped as the default,
and steers the flows that enter or leave through the WAN port (and the VLAN or PPPoE devices stacked on it) into the
first band with an nftables chain of its own: `meta priority set 10:0` for what leaves through the port and `11:0`
for what comes in. ECM carries the first into the rule, the IGS forward hook the second into the ingress rule, and
each tree has a leaf of that number. They have to differ: the conduit also carries the LAN ports, so with one mark
for both a wired client's download would be shaped by the upload tree and the other way round. Ingress is an IFB
fed by `act_nssmirred` off `eth0`. The shared queue of each tree is sized for 100 ms of the configured rate, at
least 200 and at most 2048 packets, so that several connections over an internet path fill the rate before the
tail is cut; `ilimit` and `elimit` in the queue section override it. The qdisc and IGS modules are loaded by `nss-dwmac-up` once the driver is up, and `qca-nss-drv` on
ipq50xx hands the firmware a 1 MB QoS pool by default (`qos_mem_size`), without which the MP firmware refuses
`nssfq_codel`.

The release images carry all of it and leave it off: the stock `/etc/config/sqm` has one disabled queue on `eth1`.
Point it at the WAN port and enable it:

```
config queue 'wan'
	option enabled '1'
	option interface 'wan'
	option script 'nss-edma.qos'
	option download '100000'
	option upload '20000'
```

With LuCI installed, the stock `luci-app-sqm` does the same from Network -> SQM QoS (`apk add luci-app-sqm`, from the
regular feed): `nss-edma.qos` is in its script list with its description, and saving the form reloads the shaper. The
form has no field for this script's own options (`fastlane`), which stay in uci and survive a save from the form; its
queueing discipline and ECN fields have no effect on this script.

Not available there: `igs_upload` (the firmware refuses a redirect off a switch port). Traffic the router itself
originates is not marked and goes through the unshaped band. Measured on the GL-B3000 and the Archer AX55 v1
(fw 12.2-156); the 256 MB boards have not been tried.

**A WAN on its own GMAC with PPPoE straight on it** (the Xiaomi AX6000, the second GMAC as `wan`, no switch and no
VLAN in between) takes the other branch: the trees go on `wan` itself, without lanes. Upload shaping works there.
Download shaping does not: the ingress redirect shapes, but the firmware's PPPoE node refuses what the IFB hands
back (`short_packet_length` in `stats/pppoe`), so the whole download goes to the host; a redirect from the PPPoE
session instead is not accepted by the firmware. The script therefore shapes only the upload on that layout and
logs an error for the download. To shape the downloads of wired clients there, put a second queue on the LAN
conduit - its egress is what leaves towards the LAN ports - with the download cap as its upload:

```
config queue 'wan'
	option enabled '1'
	option interface 'wan'
	option script 'nss-edma.qos'
	option download '0'
	option upload '240000'

config queue 'lan'
	option enabled '1'
	option interface 'eth0'
	option script 'nss-edma.qos'
	option download '0'
	option upload '880000'
```

It stays on the offload path. It does not cover Wi-Fi clients, whose traffic does not cross the conduit, and it
only makes sense where the WAN is not on that conduit - on a single-GMAC board such as the GL-B3000 `eth0` already
carries the WAN's lanes. The NSS service starts such a queue after the arm (it has no interface of its own whose
hotplug would). Reported and measured by a user on the AX6000 (issue 27); a VLAN on the GMAC (`wan.35` with
PPPoE on it) has not been tried.

### The single CPU port ceiling

Every routed flow crosses the trunk twice - in on one VLAN, out on the other -
and the data of one direction shares the wire with the ACKs of the other. With
1500-byte MTU that is `2×1448 / (2×1542 + 94) ≈ 91 %` of 1 GbE: **~911 Mbit/s**
is the most a single-CPU-port board can route, however idle the CPU is. That
matches the measurements, and it is a property of the board layout, not of the
offload.

### Wi-Fi

Both radios run the firmware's data path, with ath11k on the host doing
management only. It is on by default (`nss.general.wifi_offload=1`, `0` keeps
the radios on the host); the service loads ath11k after the arm, because
`ath11k_nss_setup()` checks the NSS core state at module load and never
retries.

What used to make this impossible was **not** a firmware bug, contrary to what
this file said for weeks. It was `gcc_ubi0_core_clk`: the bootloader leaves the
branch running, Linux has no consumer for it until `qca-nss-drv` probes ~25 s
into boot, so `clk_disable_unused()` gates it at ~2 s and the UBI32 core is
released from reset unclocked. It boots and answers, and the first WPA2 client
then takes the offload down. Kernel patch `0192` flags the branch
`CLK_IGNORE_UNUSED`; measured on cold boots, 11 lives / 0 deaths with the
branch kept against 0 / 3 with it gated. The earlier trap analysis (`0x40004918`,
`PEER_UPDATE_AUTH_FLAG` ordering) was a dead end and is withdrawn.

Two things learned on the way, in case they save someone else the time: results
from warm reboots mean nothing here - one variant lived 5/0 across `reboot` and
died on its first cold boot - and an empty WIFILI section in `nss_stats` was our
own N2H bounds check dropping every SOC statistics message, because those are
larger (2092 B) than the data frame size the host advertises (2048 B).

### Mesh (802.11s)

The images of both groups are built with the ath11k NSS mesh offload
(`ATH11K_NSS_MESH_SUPPORT`, which pulls in `kmod-qca-nss-drv-wifi-meshmgr`):
the firmware encapsulates and decapsulates the mesh frames and keeps the path
and proxy tables, so a mesh backhaul - a second router as a satellite with the
mesh in its LAN bridge, its LAN ports and access points behind it - is
forwarded by the firmware like the rest. It was measured between a GL-B3000
and an Archer AX55 v1 on 5 GHz, one hop, with 12.2 and 12.5: routed and
bridged, open and SAE, a wired client behind the satellite, and a crash of the
radio firmware on either side (the mesh makes its peerings again and carries
traffic within seconds, see the fixes below; measured with `wpad-mesh-mbedtls`
managing the peerings, open and SAE). Not tried: more than one hop, 2.4 GHz,
a peer that is not offloaded, a firmware crash with an open mesh run by the
kernel's own peering (`wpad-basic-mbedtls`). On the `256m` group's boards the support
alone costs no measurable memory and an active mesh with one peer about 1.6 MB
(measured on a GL-B3000 limited to 256 MB, firmware 12.2, 2026-11-23); before
2026-11-23 the `256m` images were built without it, and a mesh interface kept
from a `std` image took its whole radio down there.

An open mesh works with the image as it is. An encrypted mesh (SAE) needs the
full mesh-capable `wpad`, which the image does not carry - it keeps
`wpad-basic-mbedtls` like OpenWrt does. It is in this build's repository:

```sh
apk update
apk del wpad-basic-mbedtls && apk add wpad-mesh-mbedtls
/etc/init.d/wpad restart && wifi
```

The two packages conflict, so `apk add` alone refuses; remove the one, add the
other. The running `hostapd` and `wpa_supplicant` are still the old binary
until the service is restarted (or the board rebooted): `wifi` by itself hands
the old supplicant a mesh it cannot parse and the whole radio stays down.

A sysupgrade puts `wpad-basic-mbedtls` back: do the above again afterwards (on
a satellite without its own WAN, copy the package over and use
`apk add --allow-untrusted --no-network <file>`).

Both nodes use the same channel, and the mesh goes into the LAN bridge
(`/etc/config/wireless`):

```
config wifi-iface 'mesh5'
	option device 'radio1'
	option mode 'mesh'
	option mesh_id 'my-mesh'
	option encryption 'sae'        # or 'none'
	option key 'a long passphrase'
	option network 'lan'
```

On the satellite the LAN has no DHCP server and takes an address in the main
router's subnet; the main router hands out the addresses for both.

What it needed, in this branch:
- the offload allowed on ipq50xx with the 12.x firmware: the ath11k option was
  tied to firmware 11.4, while on IPQ5018 both 12.2 and 12.5 answer the mesh
  capability query and create the mesh objects;
- after a crash of the radio firmware the firmware numbers the protected
  frames from zero again, and the peer that did not restart drops everything
  as a replay: `999-931` (mac80211) and `999-9967` (ath11k) remove the mesh
  peers once the restart is done, and the hostapd patch `990` has
  wpa_supplicant close those links and make them again;
- Adriel Santos's flush of the offloaded path tables on that restart
  (`nss-extra/mesh/999-992`), without which the firmware's empty path table
  never gets the paths back.

## Cudy P5 U-Boot mod layout

The stock layout has two 36 MiB firmware slots. The `cudy_p5-ubootmod`
image uses one 120.25 MiB rootfs and needs the custom U-Boot. Convert the
layout in U-Boot recovery before installing the matching image.
See the [installation guide](https://github.com/MayorBug/ubootP5webui/blob/main/INSTALL.md).

## 256 MB boards

Four IPQ5018 boards on this branch have 256 MB - the TP-Link EX511 v2
(IPQ5018 + QCN6122), the Cudy P5, the Xiaomi Mi Router AX3000T v2 and the
Ruijie RG-MA3063 (IPQ5018 + QCN6122 + QCA8337) - and the rest
512 MB. The defaults
tuned for 512 MB do not fit in 256: on the EX511 the first flashed build
OOM-killed the AP daemon on a single iperf3 run. What it needed, all in the branch and measured on the board
(2026-09-13) - and what the next 256 MB board will need too:

- **`nss_region` 8 MiB** in the board DTS, overriding the 16 MiB in
  `ipq5018.dtsi`. Stock reserves 8 MiB for the same MP firmware family; the
  driver reports whatever is there as `heap_ddr_size` and the core boots
  and runs at full throughput in it. 8 MiB back on `MemTotal`.
- **`qca-nss-pbuf.init` 256MB profile = QSDK's MP_256 values on an
  IPQ5018** (`extra_pbuf_core0=800000 n2h_high_water_core0=16336
  n2h_wifi_pool_buf=0`, gated on `qcom,ipq5018` in the device tree's
  compatible list). The profile shipped before was QSDK's IPQ807x
  `ap-ac02` one with two digits transposed; its 4096-buffer Wi-Fi pool is
  what produced the OOM. `n2h_wifi_pool_buf=0` means the pool is left
  unset: the driver takes 32 to 131072 and refuses a 0 before it reaches
  the firmware, so the script does not write it. The script ships with
  `kmod-ath11k` on every qualcommax target and picks the profile from
  `MemTotal` alone, so a 256 MB IPQ807x or IPQ60xx board keeps those
  earlier values. The counts matter more than they look: every payload the
  firmware holds is `alloc_skb(1984 + 64)` on the host, and on 64-bit that
  is 2368 bytes with `skb_shared_info`, which kmalloc rounds up to 4096 -
  twice what the 32-bit stock kernel pays per buffer. Watch
  `drv_nss_skb_count` in `/sys/kernel/debug/qca-nss-drv/stats/drv` (~3250
  idle, ~4500 after a load run), not `Slab`.
- **`coherent_pool=512K`** in the board DTS instead of the 2M every other
  board passes - only safe together with patch `0828` below. 2M costs
  three pools of 2 MiB, one of which doubles itself: 8 MiB.
- **Memory profiles.** ath11k picks its host memory profile - the data path
  ring sizes and whether the rx descriptor carries the rx header TLV - when
  a radio probes (`nss-extra/ath11k/999-998`), from the RAM the kernel
  manages: below 384 MB the 256M profile, the 512M one with smaller RXDMA
  rings (`DP_RXDMA_BUF_RING_SIZE` 512, 1024 on the QCN6122) and a smaller
  RX descriptor pool for the NSS Wi-Fi datapath; below 768 MB the 512M
  profile; otherwise 1G. The log says which, once per radio (here a
  GL-B3000 with 512 MB):

  ```
  ath11k c000000.wifi: memory profile 512M (from the RAM size, 413 MB), rx descriptor without the rx header TLV
  ```

  The `mem_profile` module parameter overrides the choice (1 1G, 2 512M,
  3 256M; 0, the default, picks from the RAM size). The 512M profile
  leaves the rx header TLV out of the rx descriptor. Until 2026-11-24 it
  was only reached with the parameter, because the PCIe radios had not
  run with it; it has since run on the IPQ5018, QCN6122 and QCN9074
  radios, and a 512 MB board now gets it on its own. `1g` brings the old
  choice back. The Q6 image has to be the one this tree ships
  (`ath11k-firmware-ipq5018-qcn6122`, see *Firmware* above). In uci it is `nss.general.mem_profile`
  (`auto`, `1g`, `512m`, `256m`; unset is `auto`), read at boot: ath11k
  takes the parameter when a radio probes, so the service writes it to
  `/sys/module/ath11k/parameters/mem_profile` between `modprobe ath11k`
  and `modprobe ath11k_ahb` (`nss_ath11k_mem_profile` in
  `/lib/nss/functions.sh`), and a change needs a reboot. Measured on a GL-B3000 (512 MB, NSS medium, both
  radios, 180 s after boot): about 40 MB more free memory with 512M and
  70 MB with 256M than with 1G. `ATH11K_NSS_MEM_PROFILE_256M` is still a
  build option (off in the releases): on top of the 256M profile it
  shrinks the host TX and CE allocations of IPQ5018 and QCN6122 radios
  under the NSS offload.

  `qca-nss-drv` picks its profile at run time as well (feed patch `0153`):
  low when the kernel manages less than 384 MB, the build's profile
  (`NSS_MEM_PROFILE_MEDIUM` in the release groups' `std`, `_LOW` in `256m`)
  otherwise, or what its `mem_profile` parameter says (1 high, 2 medium,
  3 low). Low matters on a 256 MB board: anything else hands the firmware
  an 8192-entry empty-buffer pool, 35 MB of kmalloc-4k before the first
  packet. The driver logs the choice when it boots the core:

  ```
  nss_driver: memory profile medium (the build's default, 413 MB): 2048 connections per IP family, 4096 in all
  ```

  `nss.general.mem_profile` covers both drivers: `256m` is low here,
  `512m` and `1g` medium. An image built medium therefore no longer has to
  be rebuilt for a 256 MB board, and a multi-device image that includes
  one does not make its 512 MB members pay in connection-table size. The
  same holds for the firmware: `nss.general.firmware=auto` boots 12.2-156
  below 384 MB (12.5-210 keeps payload buffers with some 802.11ac clients,
  see *Firmware*). The `256m` release group still exists for its board
  list and for the build defaults (12.2-156, low).
  `qcom,ath11k-fw-memory-mode = <2>` on both radios is in the DTS.

Result: ~850 / ~740 Mbit/s on 5 GHz with 4 streams (stock: 843 / 906),
0 OOM, 20 MB available after the run against 3 MB before. Not done:
`vm.min_free_kbytes` (OpenWrt's init sets 16384 on anything over 64 MB,
stock uses 2048), and ~50 MB of used memory that no `/proc/meminfo` counter
names on this kernel config - attributing it needs `CONFIG_PAGE_OWNER`.

### Ruijie RG-MA3063 notes

The RG-MA3063 ships in several NAND and hardware revisions; only the
Macronix NAND has been tried. Back up ART and both rootfs slots over
serial before flashing, and keep the second slot on stock firmware as a
fallback - the stock `bootipq` loader picks the slot from BOOTCONFIG.
Sysupgrade always rewrites the OpenWrt `rootfs` partition in place.

### Netgear WAX630E notes

An access point: IPQ5018, IPQ5018 2.4 GHz + QCN6122 6 GHz on the Q6, a
QCN9024 for 5 GHz on PCIe, 1 GB RAM, 256 MB SPI-NAND, no switch. `lan1`
is a QCA8081 on GMAC1 (2.5G, PoE in), `lan2` the GE PHY on GMAC0; both
are in `br-lan` with DHCP on `lan`, and the table entry's `keep_bridge`
leaves them there. Both GMACs are armed (`fw_mask=0x3`), and all three
radios register with the firmware, the QCN9024 on PCIe included. Bridged
Wi-Fi <-> `lan1` flows are accelerated by ECM without `bridge-mgr`.
Measured with iperf3 `-P 8` between a phone and a wired host behind a
1 GbE switch: 6 GHz and 5 GHz (both 160 MHz) plateau at 920-960 Mbit/s
each way, the 1 GbE ceiling, with short dips (open) and the CPU
92-98 % idle (6 GHz without NSS: ~250 down, 350-400 up, both cores
saturated). `lan1` also links at 2.5G on the firmware path: with a
wired host behind it, forwarded 5 GHz Wi-Fi <-> `lan1` reached
2.1 Gbit/s down to a 3-stream client and 1.5-1.77 Gbit/s down to a
2-stream phone, the CPU at least 62 % idle and `lan1` 99.7 % / 100 %
offloaded. Unlike the AX6000 with the same QCA8081 on GMAC1, `lan1`
runs with its rings in the default `UTCM_SHARED`; those runs used it.

The stock `bootipq` loader boots the active slot (`rootfs`, chosen by
BOOTCONFIG) and increments `boot_count` before every boot from flash;
once its first digit is above 3 it switches slots, so the board's
`bootcount` script resets the counter on every boot from flash. Install
OpenWrt from the stock web UI with `ui-factory.tar` (Management ->
Maintenance -> Upgrade -> Firmware Upgrade, Local) or over serial (TFTP
the initramfs, then `sysupgrade`). The stock upgrade carries its own
configuration over, so after the web UI install hold the reset button
for about 10 s once OpenWrt has booted. Either way the other slot keeps
stock firmware; `fw_setenv boot_count 4` and a reboot go back to it.

## Fixes worth knowing about

- **`0828` (kernel) - MPD firmware segments allocated with `GFP_KERNEL`.**
  `mdt_load_split_segment_dma()` allocated its per-segment bounce buffers
  with a bare `GFP_DMA`, which carries no reclaim bit, so the DMA layer
  served the 268-374 KB Q6 user-PD segments from the atomic coherent pool -
  from a function that calls `request_firmware()` a few lines later. That
  is why every ipq50xx board carries `coherent_pool=2M` and why the Q6
  fails `-12` without it (`qcom-q6-mpd pd-1: Error in dma alloc ptr:
  268164`). With the fix nothing on the board draws on the pools; 512K is
  plenty and the kernel default would do.

- **`0136` - park the core before copying the firmware over it.** Warm
  reboots used to leave the NSS core dead one time in two: the old firmware
  was still executing while the new one was copied over it. Holding the core
  in reset around the copy fixed it (4/4 warm reboots). ADCDS's AX3000T port
  documents the same symptom as unresolved; this is the fix.
- **`0137` - map the meminfo block table non-cacheable** (`ioremap_wc`). Found
  first by Adriel Santos for the AX3000T port; carried here with credit.
- **`0192` (kernel) - keep `gcc_ubi0_core_clk` enabled**, so the NSS core never
  leaves reset unclocked. See *Wi-Fi*. Same family as the CMN PLL fix that this
  branch also needs.
- **`0138` (feed) - enable the NSS core clock before setting its rate**, and
  configure it before the AXI buses. Removes the `rcg didn't update its
  configuration` warnings and makes the DTS frequency stick; the core runs at
  1 GHz instead of 850 MHz.

## Acknowledgements

- [Julius Bairaktaris](https://github.com/JuliusBairaktaris) - the tree this is
  layered on, and the NSS-on-upstream-drivers idea itself.
- [ADCDS](https://github.com/ADCDS/openwrt-xiaomi-ax3000t-rd03v2) - the first
  NSS on IPQ5018 (AX3000T, `qca-nss-dp`, 6.12), and patch `0137`.
- [George Moussalem](https://github.com/georgemoussalem) - the ipq50xx target
  and the upstream stmmac/uniphy conversion this sits on.
- [qosmio](https://github.com/qosmio/openwrt-ipq) - packaging and the firmware
  tarballs.
- MayorBug (Cudy P5), AugustoAmaral (AX6000), Wallys (DR5018S) - the CMN PLL
  test matrix; LS3434 (Exigo D50) - first external user of `qca8337-nss`.

Much of the investigation behind this branch was done with an AI assistant
(Claude) in the loop; every measurement in it was taken on real hardware.
