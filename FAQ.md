# FAQ

## Which adapters does CANoxide work with?

On Windows: a PEAK PCAN-USB adapter, an ifm CANfox, a Kvaser interface, an
SLCAN device (CANable, CANUSB, USBtin, or a gateway over TCP), and the
built-in simulator. On Linux: SocketCAN (any CAN interface with a kernel
driver, and `vcan0`), an SLCAN gateway over TCP, and the simulator. On
both, a log file can also be played back as if it were the bus. The Kvaser
and SLCAN adapters are not tested on hardware yet. SocketCAN is tested on
hardware with one PEAK PCAN-USB, with the command-line tool and the GUI. See
[Adapters](Adapters).

## Does CANoxide run on Linux?

Yes, on Linux x86-64, with the GUI and the command-line tool. It is
developed and tested on Ubuntu 26.04 (Wayland session); other distributions
are not tested. No Linux release file exists yet: it comes with the next
release (`CANoxide-<version>-linux-x86_64.tar.gz`, unpack and run). Until
then, build from source. A real CAN adapter is used through SocketCAN.
One adapter is tested on Linux: a PEAK PCAN-USB at 500 kbit/s, with the
command-line tool (receive, and single frames sent), and with **Connect** in
the GUI (the password dialog, listen-only on and off). A change of the bit
rate by CANoxide is not tested. See [Adapters](Adapters#socketcan-linux).

## Does CANoxide run on macOS?

No.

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
- Linux: `$XDG_DATA_HOME/canoxide`, else `~/.local/share/canoxide`.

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
- On Linux, SocketCAN uses the kernel driver of the adapter. The list
  shows the CAN interfaces of the system; an interface that is down shows
  as "(down, not available)". **Connect** brings it up and sets the bit
  rate, after the password dialog of the desktop (see
  [Adapters](Adapters#socketcan-linux)). You can also bring it up yourself
  with `sudo ip link set can0 up type can bitrate 250000`.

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

On Linux, in the folder with the downloaded `tar.gz`:

```
sha256sum -c SHA256SUMS-linux.txt
```

## Does CANoxide send anything when I connect?

Not by default. Connect only opens the channel. By default, nothing is sent
unless you press a button or give a command. After 0.7.0, three options can
send after each Connect: the master heartbeat, Auto start and the
**On connect** entries of the transmit list. All three are off by default,
and the status bar shows an **Auto TX** item while one of them sends. See
[Safety](Safety#automatic-transmit). On Linux, Connect can change a SocketCAN
interface (bit rate, listen-only mode, up) after the password dialog, but
it sends no CAN frame. Tick **Listen only** to disable every send
control. See [Safety](Safety).

## My device needs a master heartbeat. How do I send one?

After 0.7.0. In the **Network** view, set the row **Master heartbeat**:
**Node-ID** (a node-ID that no device uses), **Period** and **State**, then
tick **Produce**. CANoxide sends the heartbeat while it is connected, not
in listen-only mode. See
[Network, NMT and emergencies](Network-NMT-and-emergencies#master-heartbeat).

## My device comes back in Pre-operational after a reboot. Can CANoxide start it again?

Yes, after 0.7.0, with **Auto start**. In the **Network** view, enter the
node in **Auto start nodes**, or tick its **Auto start** box in the node
table. CANoxide then sends NMT Start to that node after its boot-up or
pre-operational heartbeat. Use it on a bench only: the node may have gone
to pre-operational for a reason. See
[Network, NMT and emergencies](Network-NMT-and-emergencies#auto-start).

## How do I see a status byte as text?

After 0.7.0. In the **Object dictionary**, select the object and click
**Scaling and bits...**. Give the bits names and click **Save**. The value
then shows as, for example, `0x82 = ready | fault`. See
[Devices and object dictionary](Devices-and-object-dictionary#scaling-units-and-bit-names).

## Why does a second start not open a second window?

After 0.7.0, CANoxide opens one window per data folder. A second start
brings the open window to the front (Windows) or says "CANoxide is already
running" (Linux). For two adapters in two windows, tick **Allow more than
one window** in **Settings**, page **Data folder**, or start CANoxide with
`--new-instance`. See
[Getting started](Getting-started#one-window-per-data-folder).

## Why is a row in Messages grey?

After 0.7.0, a row is dimmed when it is stale: its newest frame is older
than 5 cycle times (at least 2 s). Its age is then in the warning colour.
See [Trace, messages and replay](Trace-messages-and-replay#messages-view).

## Does CANoxide use the internet?

Only for the update check of the GUI on Windows (since 0.6.0; on Linux
nothing is asked in this version). At start, at most once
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

Yes. Use `canoxide-cli.exe` (on Linux `canoxide-cli`). Its output is JSON. See
[Command line](Command-line).

## How do I report a problem or a test result?

Open an issue on GitHub: <https://github.com/MechAkh/CANoxide/issues>.
Results with a Kvaser or SLCAN adapter, or with a CAN adapter on Linux
(SocketCAN), are welcome, because these are not tested on hardware or
tested with one adapter only.

## How do I report a security problem?

Use a private security advisory:
<https://github.com/MechAkh/CANoxide/security/advisories/new>. Do not use a
public issue. Only the latest release gets fixes.

## Which licence does CANoxide have?

MIT. The embedded fonts (Inter, JetBrains Mono) are under the SIL Open Font
License. The icons are Phosphor icons (MIT). The licences of the Rust crates
and fonts in the exes are in `THIRD-PARTY-NOTICES.txt` (for the Linux
programs, the `THIRD-PARTY-NOTICES.txt` in the `tar.gz`). No driver file of
PEAK, Sontheim or Kvaser is part of CANoxide.
