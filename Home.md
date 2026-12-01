# CANoxide

CANoxide is a small, free tool for Windows and Linux to test, configure and
debug CANopen devices on a bench. It has a GUI (`CANoxide.exe`, on Linux
`CANoxide`) and a command-line tool (`canoxide-cli.exe`, on Linux
`canoxide-cli`) with the same functions and JSON output for scripts
and AI agents. It works with a CAN adapter, or with no hardware at all
through a built-in simulated node. It is an independent open-source project
under the MIT licence, and it is not affiliated with any commercial CANopen
tool.

This wiki describes version 0.7.0. It runs on Windows 10/11, 64 bit, and
since 0.7.0 on Linux x86-64 (SocketCAN); the pages mark what is for
Linux.

## What it works with

| Adapter | Name in the adapter list | Test state |
|---|---|---|
| Built-in simulated node | **Simulator** | No hardware needed. |
| PEAK PCAN-USB | **PEAK PCAN** | Only light use on real hardware. |
| ifm CANfox | **CANfox** | Tested on one unit only. |
| Kvaser interface | **Kvaser** | Not tested on hardware. |
| SLCAN device on a COM port (CANable, CANUSB, USBtin) | **SLCAN (serial)** | Not tested on hardware. |
| SLCAN gateway over TCP | **SLCAN (TCP)** | Not tested on hardware. |
| Linux only: a CAN interface with a kernel driver (`can0`), or `vcan0` | **SocketCAN** | Tested on hardware with one PEAK PCAN-USB. |
| A log file, played back as if it were the bus | **Log file (replay)** | No hardware needed. Nothing is sent. |

The PEAK, CANfox, Kvaser and SLCAN (serial) adapters are Windows only.
Details are on the page [Adapters](Adapters).

> **Warning:** Try listen-only mode on a bench bus before you rely on the
> tool on a live system. See [Safety](Safety).

## Pages

| Page | What it tells you |
|---|---|
| [Getting started](Getting-started) | Download, check, install, and the first start with the simulator and with a real adapter. |
| [Adapters](Adapters) | The driver, the channel, listen only, the limits and the test state of each adapter. |
| [Devices and object dictionary](Devices-and-object-dictionary) | Devices, the EDS library, SDO read and write, file upload and download, the EDS check. |
| [Network, NMT and emergencies](Network-NMT-and-emergencies) | NMT, node scan, heartbeat, the network overview, emergencies, store and restore parameters, LSS. |
| [Trace, messages and replay](Trace-messages-and-replay) | The trace, the Messages view, user signals, DBC import, Find signal, log replay. |
| [J1939](J1939) | Read J1939 traffic (receive only): the decoder, the Trace filters, the J1939 tab, signals by PGN. |
| [PDO configuration](PDO-configuration) | Read and edit PDOs, the PDO check, DCF save and restore. |
| [Graph and dashboard](Graph-and-dashboard) | Plot signals over time and show them as large values, bars, dials and lamps. |
| [Program download](Program-download) | Download a program to a node by CiA 302-3. |
| [Drive CiA 402](Drive-CiA-402) | Read and command a CiA 402 drive. |
| [Command line](Command-line) | `canoxide-cli`: options, command groups and examples. |
| [Safety](Safety) | What the program sends and when, and what is not tested on hardware. |
| [FAQ](FAQ) | Short answers to common questions. |

## Links

- Download: the releases page,
  <https://github.com/MechAkh/CANoxide/releases>
- Report a problem or a test result: the issue tracker,
  <https://github.com/MechAkh/CANoxide/issues>
- Report a security problem: a private security advisory,
  <https://github.com/MechAkh/CANoxide/security/advisories/new>
  (not a public issue).
