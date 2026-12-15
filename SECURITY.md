# Security Policy

## Status of this project

**This is a proof-of-concept.** It modifies the firmware of a RØDECaster Duo
and flashes the result over USB. By design it:

- replaces the running firmware with a repacked, unsigned image,
- adds an SSH public key to `root` on the device,
- opens network access on a unit that was not designed to be reachable that way.

The project exists to document the flashing protocol and to let Linux users
work with the device. It is not hardened and not audited for production use.

## Risks

Flashing the device with any image produced by this tool can:

- void your warranty and conflict with future official RØDE firmware updates,
- leave the unit in a half-flashed state (the A/B layout makes a hard-brick
  unlikely but not impossible),
- expose a root shell on your local network if the device is reachable from
  untrusted hosts.

Use it only on hardware you own, on a network you control, and only if you are
prepared to recover the unit yourself.

## Reporting a vulnerability

If you find a security issue in the tooling in this repository (not in the
RØDECaster firmware itself — report those to RØDE):

- Email: security@guid.pl
- Please do not open a public issue for anything that could be used to brick a
  device or escalate on a flashed unit before a fix is available.

A response typically arrives within a few working days. There is no bug bounty.

## Scope

In scope:

- `build_cfw.py`, `flash_cfw.py`, `rode_hid.py`, the udev rule, and any helper
  script added later to this repository.

Out of scope:

- Vulnerabilities in the stock RØDECaster firmware.
- Vulnerabilities in the operating system of the host that runs the tool.
- Social-engineering, denial-of-service against build infrastructure, anything
  that needs physical access to someone else's device.
