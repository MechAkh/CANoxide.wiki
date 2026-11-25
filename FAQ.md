# FAQ

## Which adapters does CANoxide work with?

A PEAK PCAN-USB adapter, an ifm CANfox, a Kvaser interface, an SLCAN device
(CANable, CANUSB, USBtin, or a gateway over TCP), and the built-in
simulator. A log file can also be played back as if it were the bus. The
Kvaser and SLCAN adapters are not tested on hardware yet. See
[Adapters](Adapters).

## I have no device at hand. Can I still try it?

Yes. Choose **Simulator** as the adapter. The simulated node answers SDO,
sends heartbeat and PDOs, and reacts to NMT and LSS. It also has the program
objects and a CiA 402 axis. See [Getting started](Getting-started).

## Does CANoxide support CAN FD?

No. CAN FD, error frame display and application profiles such as CiA 447
are not built.

## Where is my data stored?

- Portable exe: `CANoxide_data\` next to the exe.
- Installed: `%APPDATA%\CANoxide`.

The **Data folder** page of **Settings** shows the folder. See
[Getting started](Getting-started#6-the-data-folder).

## Does the uninstaller delete my settings and devices?

Not on its own. An interactive uninstall asks "Also delete your settings and
device library?" (default No). A silent uninstall always keeps the data.

## Why does the channel list say "driver not found"?

The driver of the adapter is not installed, or CANoxide cannot find its DLL.

- PEAK: install the PEAK driver with `PCANBasic.dll` (64 bit). CANoxide
  loads it from `System32` or from the exe folder.
- CANfox: install the Sontheim / ifm CANfox driver (`SIECA164.DLL`, 64 bit).
  CANoxide looks in `CANOXIDE_SIECA_DLL`, then by the Windows search, then
  in `Sontheim\MT_Api` under Program Files (x86) and Program Files.
- Kvaser: install the Kvaser drivers with CANlib (`canlib32.dll`).
- SLCAN needs no driver DLL.

Without a driver, the app still works (EDS browser, library, simulator).

## The CANfox does not answer. What can I do?

When the driver does not answer, the adapter stops after about 3 s. Close
CoDeSys and restart the PC. The adapter never forces the bitrate of a net
that another program (for example CoDeSys) owns.

## Windows SmartScreen warns when I start the file. Why?

The files are not code signed. Click **More info**, then **Run anyway**.
Check the SHA-256 checksum of the file first.

## How do I check a download?

Each release page lists the SHA-256 checksum of its files. In PowerShell:

```
Get-FileHash .\CANoxide.exe -Algorithm SHA256
```

Compare the result with the value on the release page.

## Does CANoxide send anything when I connect?

No. Connect only opens the channel. Nothing is sent unless you press a
button or give a command. Tick **Listen only** to disable every send
control. See [Safety](Safety).

## Does CANoxide use the internet?

Only for the update check of the GUI (since 0.6.0). At start, at most once
a day, and on **Help > Check for updates...**, it sends one HTTPS GET to
GitHub for the latest release. Nothing else is sent, and nothing is
downloaded or installed. Turn the check at start off in **Settings**,
section **Updates**: **Check for updates at start**. `canoxide-cli` makes no
network request. See [Getting started](Getting-started#update-check).

## Does CANoxide work with J1939?

Yes, receive only. Since 0.6.0, CANoxide decodes 29-bit frames as J1939:
PGN, source address, transport protocol, address claim and DM1 faults, in
the Trace and in a **J1939** tab. It sends no J1939 frame. See
[J1939](J1939).

## Can I use 29-bit IDs?

Yes, since 0.6.0, everywhere a raw ID is shown or typed: Trace, Messages,
Graph, user signals, Find signal, the transmit list, the files and the
command line. Type the ID in hex: a value above 7FF, 8 digits or a trailing
`x` (`123x`) is extended. A standard and an extended frame with the same
number are two different messages. See
[Trace, messages and replay](Trace-messages-and-replay#extended-29-bit-ids).

## Which log files can I play back?

CANoxide trace CSV, candump logs, PEAK `.trc` (versions 1.0 to 2.1) and
Vector `.asc`. See [Trace, messages and replay](Trace-messages-and-replay).

## Can I use CANoxide from a script?

Yes. Use `canoxide-cli.exe`. Its output is JSON. See
[Command line](Command-line).

## How do I report a problem or a test result?

Open an issue on GitHub: <https://github.com/MechAkh/CANoxide/issues>.
Results with a Kvaser or SLCAN adapter are welcome, because these adapters
are not tested on hardware.

## How do I report a security problem?

Use a private security advisory:
<https://github.com/MechAkh/CANoxide/security/advisories/new>. Do not use a
public issue. Only the latest release gets fixes.

## Which licence does CANoxide have?

MIT. The embedded fonts (Inter, JetBrains Mono) are under the SIL Open Font
License. The icons are Phosphor icons (MIT). The licences of the Rust crates
and fonts in the exes are in `THIRD-PARTY-NOTICES.txt`. No driver file of
PEAK, Sontheim or Kvaser is part of CANoxide.
