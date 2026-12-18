# Advanced AV Tools

A Windows toolkit for AV integrators and technicians. It finds the audio-visual and control
equipment on a network, identifies it, keeps it organized by project and room, and gives you
the tools to talk to it: TCP/UDP commands, HTTP/REST requests, SSH and Telnet, ping and a
local PowerShell.

**[Download the latest version](https://github.com/ThiagoBeckerAV/Advanced-AV-Tools/releases/latest)**:
under **Assets**, get `AdvancedAvTools-<version>-win-x64.zip`.

> The app is in beta and free to use. The "Source code" files GitHub lists on each release
> are not the app: this repository only hosts the releases.

## What it does

- **Scanner**: finds devices by ping, ARP, SSDP, mDNS, Dante, ONVIF, BACnet, SNMP, Q-SYS
  and vendor protocols, with manufacturer, model, serial and MAC address. Continuous scan
  keeps listening for devices that announce themselves.
- **Projects**: client, project, buildings, floors, rooms and VLANs, with each device's tags,
  credentials, switch port and status. Export to Excel and PDF, including a network map by
  switch port, or as a package to open on another PC.
- **Command Control**: TCP client, TCP server and UDP sessions with text, hex and escape
  sequences, plus a command library with starter commands for Samsung, LG, Philips and Sony
  displays, Epson and PJLink projectors, VISCA cameras and Extron switchers.
- **REST Client**: send HTTP requests to a device with Basic, Digest or Bearer authentication,
  and get the same request as code for Crestron SIMPL# Pro and SIMPL, Q-SYS Lua, AMX NetLinx,
  cURL or a raw TCP socket.
- **REST Inspector**: a test HTTP server that shows exactly what a control processor sends,
  raw bytes included, and points out what a strict server would reject.
- **Device control**: ONVIF cameras with live video, LG webOS remote, Wake on LAN, and
  Samsung and PJLink controls.
- **Network adapters**: change IP, mask, gateway and DNS, switch between DHCP and static, and
  add secondary IP addresses to reach other subnets.

## Requirements

- Windows 10 or 11, 64-bit. Nothing else to install: .NET is included.
- Administrator rights. Windows asks each time the app starts, because it changes network
  adapter settings and listens on network ports.
- Microsoft Edge for PDF reports, and the WebView2 Runtime for the built-in help. Both come
  with Windows 11; on Windows 10, install WebView2 from Microsoft if the help does not open.

## Install and update

1. Download the zip and extract it to a folder of your choice.
2. Run `AdvancedAvTools.exe`. If Windows SmartScreen warns about an unrecognized app, click
   **More info**, then **Run anyway**.

The app tells you when a new version is out (Settings › Check for updates). To update, extract
the new zip over the old folder; your projects and settings are kept.

The built-in help (Settings › Help manual) covers every page, and the release notes for each version
are on the [Releases](https://github.com/ThiagoBeckerAV/Advanced-AV-Tools/releases) page.

## Support

To report a bug or suggest an idea, use Settings › Report a bug or Request a feature inside
the app. A bug report includes the diagnostics for you.

© Becker AV. All rights reserved.
