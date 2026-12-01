# Safety

This page collects the safety rules of CANoxide in one place.

## What the program sends, and when

- Nothing is sent unless you press a button or give a command.
- **Connect** only opens the channel. On Linux, Connect can also set the
  bit rate and the listen-only mode of a SocketCAN interface and bring it
  up, after the password dialog of the desktop. This takes the interface
  down for a moment and affects every program that uses it. It sends no
  CAN frame. Without **Listen only** the controller acknowledges the
  frames of other nodes, and at a wrong bit rate it sends error frames
  that disturb the bus: check the bit rate before you connect to a live
  bus. See [Adapters](Adapters#socketcan-linux).
- The node scan sends one SDO request at a time.
- A read also sends: an SDO read sends a request frame. SDO polling of the
  Graph and the Dashboard runs only while you start it.
- The SLCAN adapters send `C`, `V`, `S<n>` and `O` (or `L`) when they open,
  never a CAN frame.
- A log replay sends nothing.
- In the command-line tool, the simulator is the default adapter. Nothing
  touches hardware without `--adapter pcan`, `canfox`, `kvaser` or `slcan`.

## Network traffic

Since 0.6.0, the only network traffic of the program is the update check of
the GUI: one HTTPS GET to GitHub for the latest release, at start (at most
once a day) and on **Help > Check for updates...**. Nothing else is sent,
and nothing is downloaded or run. Turn the check at start off in
**Settings**, section **Updates**: **Check for updates at start**. The
command-line tool never makes this request. See
[Getting started](Getting-started#update-check).

## Listen only

Tick **Listen only** in the connection bar before **Connect**. It opens the
channel in listen-only mode and disables every send control.

| Adapter | How listen-only mode works |
|---|---|
| PEAK PCAN | The PCAN channel in listen-only mode. |
| CANfox | The CANfox net with the silent flag of the Sontheim driver. It is not known whether a CANfox in listen-only mode still acknowledges frames. |
| Kvaser | The Kvaser channel in the silent driver mode. |
| SocketCAN (Linux) | A `can` interface in the listen-only mode of the controller: it does not acknowledge frames. CANoxide sets the mode at **Connect** (password dialog). Tested on a PEAK PCAN-USB (listen-only on and off at 500 kbit/s). |
| SLCAN | The SLCAN channel opened with `L`. What a device that does not know `L` does is not known (the CANable firmware is expected to ignore `L`, so the channel stays closed and nothing is received). |

Command line: `--listen-only` refuses every command that transmits, before
the adapter is opened. With `--adapter socketcan` the command line does
not change the mode of the interface: the controller still acknowledges
frames unless the interface itself is in listen-only mode.

**Settings** has **Listen-only on start** ("Connect without sending
anything").

## Actions that change a device

The tool asks before these actions (see the Safety settings).

> **Warning:** LSS and DCF restore change a device. A new node-ID or bit
> rate can take a device off the bus. A failed PDO change leaves that PDO
> disabled until it is written again.

> **Warning:** A program download stops the program of the node, and a
> wrong file can leave it without a working program. Never download to a
> machine in operation.

> **Warning:** The Drive view can make a motor move.

> **Warning:** **Restore defaults (0x1011)** always asks first. The saved
> parameters of the node are lost. The defaults are active after a reset
> node or a power cycle.

> **Warning:** Know what an NMT command does to a running machine. An NMT
> command to **All nodes** reaches every node.

## The danger buttons

| Where | Control | Protection |
|---|---|---|
| Drive (CiA 402) | **Enable operation**, **Write 0x60FF**, **Write 0x607A**, **Write 0x6071** | Locked in the **Motion (danger)** group until "I have checked that the drive can move safely" is ticked. The tick is not saved and is cleared on disconnect and on a node change. |
| Drive (CiA 402) | **Quick stop**, **Disable voltage** | Always enabled while connected. |
| Program download | **Download program** | Asks first. |
| Network | **Restore defaults (0x1011)** | Always asks first. |
| Emergencies | **Clear error history** | Can ask first (Safety settings). |
| PDO configuration | **Apply** with an error in the PDO check | Asks first; **Write anyway** writes it. |
| DCF save / restore | **Restore** | Can ask first (Safety settings). **Dry run** shows what a restore would write. |
| Command line | `program download`, `drive command enable` | Send nothing without `--yes`. |
| Command line | `pdo set`, `pdo map` | Stop on a PDO check error unless `--force` is given. |

## What is not tested on hardware

- The PEAK adapter has had only light use on real hardware.
- The CANfox adapter was tested on one unit only (at 500 kbit/s: the net
  list, reception and one SDO read).
- The Kvaser and SLCAN adapters are not tested on hardware at all.
- SocketCAN (Linux) is tested on one adapter only: a PEAK PCAN-USB (kernel
  driver `peak_usb`) at 500 kbit/s, with the command-line tool: the
  receive of a live bus, and the send of single frames, with the bit rate
  set by hand. With the GUI: **Connect** with the password dialog, and a
  real change of the interface by CANoxide (listen-only on and off at
  500 kbit/s); Cancel of the dialog leaves the interface unchanged.
  Not tested: a change of the bit rate itself by CANoxide (only
  500 kbit/s was used), and the `--bitrate` mismatch error of the
  command line on a real interface. Not tested on hardware: the error
  states and bus off, an
  interface that goes down while it is open, an SDO exchange with a real
  node, any other adapter (Kvaser and others), other bit rates, and SLCAN
  over TCP on Linux with a real gateway. See
  [Adapters](Adapters#socketcan-linux).
- Program download and the Drive view are tested on the simulator only.

Try listen-only mode on a bench bus before you rely on the tool on a live
system.

## LSS

LSS can make a device or the whole network unreachable until it is
configured again. Activating a new bit timing changes the bit rate of every
node on the bus. Use LSS only on a bench, with one unconfigured device where
you can. Try the sequence on the simulator first.
