# Adapters

Choose the adapter in the connection bar: **Adapter**, then **Channel**
(for SLCAN: **Port** or **Address**; for a log file: **File**), the
bitrate, and **Listen only** if you want it. Then click **Connect**.

Connect only opens the channel. Nothing is sent unless you press a button
or give a command. **Listen only** opens the channel in listen-only mode
and disables every send control.

| Adapter | Name in the adapter list | Driver | Test state |
|---|---|---|---|
| Simulator | **Simulator** | none | built in |
| PEAK PCAN-USB | **PEAK PCAN** | PEAK driver with `PCANBasic.dll` (64 bit) | only light use on real hardware |
| ifm CANfox | **CANfox** | Sontheim / ifm CANfox driver (`SIECA164.DLL`, 64 bit) | tested on one unit only |
| Kvaser | **Kvaser** | Kvaser drivers with CANlib (`canlib32.dll`) | not tested on hardware |
| SLCAN serial | **SLCAN (serial)** | none | not tested on hardware |
| SLCAN TCP | **SLCAN (TCP)** | none | not tested on hardware |
| Log file replay | **Log file (replay)** | none | nothing is sent |

No driver file of PEAK, Sontheim or Kvaser is part of CANoxide. Without a
driver the app still works (EDS browser, library, simulator).

## Simulator

- **Needs:** nothing.
- **What it does:** the simulated node answers SDO, sends heartbeat and
  PDOs, and reacts to NMT and LSS. It has the program objects of
  [Program download](Program-download) and a CiA 402 axis for the
  [Drive CiA 402](Drive-CiA-402) view.
- **Emergencies:** in the **Emergencies** view, **Raise EMCY** and
  **Reset EMCY** make the simulated node send one.
- **Command line:** the simulator is the default adapter of
  `canoxide-cli`. There the node-ID is `--node` (default 1); the node boots
  pre-operational, sends a heartbeat every 1000 ms and sends TPDOs only when
  it is operational. `--eds file.eds` runs the simulator with the dictionary
  of your device. Each command starts the simulator again; use `shell` for
  several steps.
- **Extended-ID demo frames (since 0.6.0):** in **Settings**, section
  **Connection**, tick **Simulator: extended-ID demo frames**. It is off by
  default and is used on the next Connect. The simulator then also acts as
  a small J1939 node and sends extended (29-bit) frames with changing data:
  `0CF00400` (EEC1) every 50 ms, `18FEF100` (CCVS) every 100 ms and
  `18FEEE00` (ET1) every second from address 0, ET1 every second from
  address 33, an address claim at the start and a DM1 with two faults by
  BAM every second. See [J1939](J1939#try-it-without-a-device).
- **Limits:** one simple node.

## PEAK PCAN

- **Needs:** the PEAK driver with `PCANBasic.dll` (64 bit). CANoxide loads it
  at run time from `System32` or from the exe folder. Without it, the PEAK
  channel list shows "driver not found".
- **Channel:** PCAN-USB 1..8. The list shows the available channels, and a
  manual choice. Command line: `--channel usb1` to `usb8`.
- **Listen only:** opens the PCAN channel in listen-only mode.
- **Test state:** the PEAK adapter has had only light use on real hardware.

## CANfox

- **Needs:** the Sontheim / ifm CANfox driver: the 64-bit `SIECA164.DLL` of
  the Sontheim MT-API. CANoxide looks for it in this order:
  1. the path in the environment variable `CANOXIDE_SIECA_DLL`;
  2. by name (the Windows search);
  3. in `Sontheim\MT_Api` under Program Files (x86) and Program Files.

  Without it, the CANfox net list shows the error.
- **Channel:** a channel is a net number. A CANfox is net 105 (also the
  default of the command line).
- **Listen only:** opens the CANfox net with the silent flag of the
  Sontheim driver.
- **Known limits:**
  - The adapter never forces the bitrate of a net that another program (for
    example CoDeSys) owns.
  - When the driver does not answer, the adapter stops after about 3 s and
    asks you to close CoDeSys and restart the PC.
  - It is not known whether a CANfox in listen-only mode still acknowledges
    frames.
- **Test state:** tested on one CANfox at 500 kbit/s: the net list,
  reception and one SDO read.

## Kvaser

**Not tested on hardware: please report results** (an issue on GitHub).

- **Needs:** the Kvaser drivers with CANlib (`canlib32.dll`; the 64-bit DLL
  has the same name). CANoxide loads it at run time from `System32` or from
  the exe folder. Without it, the channel list shows "Kvaser driver not
  found: install the Kvaser drivers".
- **Channel:** the CANlib channel number (0, 1, ...). The Kvaser virtual
  channels work too. A channel is opened shared (not exclusive). Command
  line default: 0.
- **Listen only:** uses the silent driver mode.
- **Known limits:**
  - Every driver call has a time-out of about 3 s.
  - The bus state comes from `canReadStatus`.
  - 20 and 800 kbit/s have no predefined CANlib setting. They are set from
    bit timing values (16 and 10 time quanta per bit).

## SLCAN (serial)

**Not tested on hardware: please report results** (an issue on GitHub).

- **Needs:** no driver DLL. The adapter talks the Lawicel ASCII protocol on
  a COM port: CANable or candleLight with slcan firmware, Lawicel CANUSB,
  USBtin. The port runs at 115200 8N1, which a USB device ignores.
- **Channel:** choose the COM port in **Port** (the COM port list). Command
  line: `--channel COM5` (there is no default).
- **Opening:** sends `C`, `V`, `S<n>` and `O` (or `L` for listen only),
  never a CAN frame. A device that does not answer `V` is refused.
- **Listen only:** opens the channel with `L`.
- **Known limits:**
  - Received time stamps are ignored; the PC time is used.
  - A lost connection or a removed device is reported once, and the bus
    shows "Connection lost". Connect again after you fix it.
- **Not known without hardware:**
  - whether each device answers `V`;
  - what a device that does not know `L` does (the CANable firmware has no
    listen-only command: it is expected to ignore `L`, so the channel stays
    closed and nothing is received; it is never opened with `O` instead);
  - the 800 kbit/s code `S7` (the CANable firmware uses `S7` for
    750 kbit/s);
  - the COM port settings and time-outs on a real port, the COM port list,
    and how a removed USB device is seen;
  - the error flags of `F` on a real bus.

## SLCAN (TCP)

**Not tested on hardware: please report results** (an issue on GitHub).

- **Needs:** no driver DLL. The adapter talks the same Lawicel ASCII protocol
  to a network gateway, for example a VSCOM NET-CAN in ASCII mode.
- **Channel:** enter `host:port` in **Address**. Command line:
  `--channel 192.168.1.10:2001` (a channel with a colon and a port number is
  TCP).
- **Opening and listen only:** the same as SLCAN (serial).
- **Not known without hardware:**
  - the time-outs of a real TCP gateway;
  - whether a gateway closes the connection when the CAN side has a fault.

## Log file (replay)

- **Needs:** a log file. No hardware.
- **File:** pick a CANoxide trace CSV, a candump log, a PEAK `.trc` file or
  a Vector `.asc` file. The format is found from the content of the file,
  not from its name.
- **Sending:** nothing is sent.
- **More:** see [Trace, messages and replay](Trace-messages-and-replay).

## Not supported

CAN FD, and adapters other than PEAK, the CANfox, Kvaser, SLCAN and the
simulator.
