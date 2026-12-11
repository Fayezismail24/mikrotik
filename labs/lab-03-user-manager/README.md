# Lab 3: User Manager

> **Cert:** MTCRE / MTCUME (RADIUS, User Manager) · **Status:** 📝 Not yet tested (topology built, config steps added as the lab goes)

[Labs index](../README.md) · [Back to the main index](../../README.md)

---

## Goal

R1 runs **User Manager**, MikroTik's built-in RADIUS server, and holds the user accounts in one place. R2 and R3 are separate routers, each with a client PC behind it. They don't keep their own user lists: they ask R1 whether a login is allowed.

## Topology

![Lab 3 topology](topology.svg)

<details><summary>Text version</summary>

```
            Home router (192.168.1.1)
                     │
            Net (Cloud0 / pnet0)  home LAN 192.168.1.0/24
                     │
                  ether1 (DHCP, 192.168.1.116)
                 ┌────────┐
                 │   R1   │  User Manager (RADIUS server)
                 └────────┘
            ether2 │    │ ether3          (ether4 unused)
                   │    │
            ether1 │    │ ether1
            ┌────────┐  ┌────────┐
            │   R2   │  │   R3   │   RADIUS clients
            └────────┘  └────────┘
            ether2 │    │ ether2
              eth0 │    │ eth0
                VPC4    VPC5
```

</details>

## EVE-NG setup

A new lab file with fresh routers. Labs 1 and 2 are not touched.

| Item | Value |
|---|---|
| R1 | MikroTik CHR 7.25, 4 ethernets |
| R2 | MikroTik CHR 7.25 |
| R3 | MikroTik CHR 7.25 |
| Upstream | `Net` = Management (Cloud0), home LAN `192.168.1.0/24` |
| Clients | 2 × VPCS (VPC4 behind R2, VPC5 behind R3) |

### Port map

| Device | Port | Connected to | Role |
|---|---|---|---|
| R1 | ether1 | Net | Uplink, DHCP client (`192.168.1.116/24`, gw `192.168.1.1`) |
| R1 | ether2 | R2 ether1 | Link to R2 |
| R1 | ether3 | R3 ether1 | Link to R3 |
| R1 | ether4 | — | Unused |
| R2 | ether1 | R1 ether2 | Uplink to R1 |
| R2 | ether2 | VPC4 eth0 | R2 LAN |
| R3 | ether1 | R1 ether3 | Uplink to R1 |
| R3 | ether2 | VPC5 eth0 | R3 LAN |

EVE MAC check: R1 ether1 = `50:00:00:01:00:00`, ether2 = `…:01:00:01`, and so on.

### Addressing plan

Added in the first config part.

## Starting point (R1)

What R1 already had when the lab was built (from `/export`):

```
/ip dhcp-client add interface=ether1 name=client1
/radius add address=192.168.1.116 service=login
/radius incoming set accept=yes
/system identity set name=R1
/user-manager set enabled=yes
/user-manager router add address=192.168.1.116 name=Local
/user-manager user add name=155
```

## Config steps

Added part by part as the lab is done (🖱️ WinBox + ⌨️ CLI for each step).

## Verify

To be added.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `syntax error (line 1 column 2)` in the R1 console | A Linux shell command (for the EVE host) was pasted into RouterOS | Run Linux commands on `root@eve-ng` over SSH, RouterOS commands in the router console |

## Quick check

To be added.
