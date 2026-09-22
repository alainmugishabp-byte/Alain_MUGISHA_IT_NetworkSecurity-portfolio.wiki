# **SD-LAN Deployment**

## Project Overview

Designed and deployed an SD-LAN environment using FortiGate and FortiSwitch technologies.

---

## Objective

To implement a secure, scalable, and centrally managed network infrastructure with improved visibility, segmentation, and security control.

---

## Architecture

```text
                    INTERNET
                        |
                        |
                  ┌───────────┐
                  │ FortiGate │
                  └─────┬─────┘
                        |
                  ┌─────▼─────┐
                  │ FortiSwitch│
                  └─────┬─────┘
                        |
             ┌──────────┼──────────┐
             |          |          |
          VLAN 10    VLAN 20    VLAN 30
             |          |          |
          Users     Servers    Management