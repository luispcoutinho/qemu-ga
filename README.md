# QEMU Guest Agent Container Image

## Overview

This container is designed to run on a minimal container operating system like CoreOS or
Flatcar Linux, running under QEMU/KVM, Proxmox, or other libvirt based virtual machine.
These operating systems often don't have a package management system to easily install the agent.

## Quick Start

Enable the QEMU Guest Agent Channel in the VM configuration.
| VM Host                        | Enable Guest Agent                                            |
| ------------------------------ | ------------------------------------------------------------- |
| QEMU / Virtual Machine Manager | Add the `Guest Agent Channel` device (org.qemu.guest_agent.0) |
| Proxmox                        | Enable the `QEMU Guest Agent` option                          |
