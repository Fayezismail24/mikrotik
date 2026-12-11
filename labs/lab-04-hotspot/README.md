# Lab 4: Hotspot

> **Cert:** MTCNA (Hotspot) · MTCUME · **Status:** 📝 Not yet tested (topology built, config steps added as the lab goes)

[Labs index](../README.md) · [Back to the main index](../../README.md)

---

## Goal

R1 (the `Mikrotik` node) runs a **Hotspot** on ether2. A client plugged into ether2 gets an IP but can't reach anything until it logs in through a web page that R1 shows in its browser. The client is **Slax**, a small Linux desktop with a browser, because VPCS can't open web pages.

## Topology

![Lab 4 topology](topology.svg)

<details><summary>Text version</summary>

```
            Home router (192.168.1.1)
                     │
            Net (Cloud0 / pnet0)  home LAN 192.168.1.0/24
                     │
                  ether1 (DHCP client, internet)
                 ┌──────────┐
                 │ Mikrotik │  CHR, Hotspot server (R1)
                 └──────────┘
                  ether2  (hotspot LAN)
                     │
                    e0
                 ┌──────────┐
                 │  Linux   │  Slax 12.2, browser client
                 └──────────┘
```

</details>

## Parts

1. What a hotspot is
2. Hotspot setup on a LAN port
3. Login page and local hotspot users
4. User profiles (speed limit, shared users, timeouts)
5. Walled garden and IP bindings
6. Hotspot users from User Manager (RADIUS)

## EVE-NG setup

A new lab file, **`Lab 4 - Hotspot`**, with fresh nodes. Earlier labs are not touched.

| Item | Value |
|---|---|
| Mikrotik (R1) | MikroTik CHR |
| Linux | `linux-slax-12.2` (Slax 12.2, Debian based), 1 GB RAM, 1 CPU, console VNC |
| Upstream | `Net` = Management (Cloud0), home LAN `192.168.1.0/24` |

### Port map

| Device | Port | Connected to | Role |
|---|---|---|---|
| Mikrotik | ether1 | Net | Uplink, DHCP client |
| Mikrotik | ether2 | Linux e0 | Hotspot LAN |
| Linux | e0 | Mikrotik ether2 | Hotspot client (browser) |

### Adding the Slax image to EVE-NG

Slax runs live from its ISO, so nothing is installed and every boot starts fresh, like a new guest joining the Wi-Fi. Download the 64-bit Debian version from [slax.org](https://www.slax.org/), then from Windows CMD:

```
ssh root@192.168.1.136 "mkdir -p /opt/unetlab/addons/qemu/linux-slax-12.2"
scp "C:\Users\fayez\Desktop\slax-64bit-debian-12.2.0.iso" root@192.168.1.136:/opt/unetlab/addons/qemu/linux-slax-12.2/cdrom.iso
ssh root@192.168.1.136 "/opt/unetlab/wrappers/unl_wrapper -a fixpermissions; ls -lh /opt/unetlab/addons/qemu/linux-slax-12.2/"
```

- The folder name must start with `linux-` for EVE-NG to list it under the **Linux** template.
- EVE boots the ISO only if it's named `cdrom.iso`.
- SSH and `scp` use the EVE **Linux** account `root`. The web UI account `admin` doesn't work there.

### Addressing plan

Added in Part 2.

## Config steps

Added part by part as the lab is done (🖱️ WinBox + ⌨️ CLI for each step).

## Verify

To be added.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `scp`/`ssh` to EVE rejects the password for `admin` | `admin`/`eve` is the EVE **web** login, not a Linux account | Use `root@<eve-ip>` with the root password |

## Quick check

To be added.
