# Adapters

Choose the adapter in the connection bar: **Adapter**, then **Channel**
(for SLCAN: **Port** or **Address**; for SocketCAN: **Interface**; for a
log file: **File**), the
bitrate, and **Listen only** if you want it. Then click **Connect**.

Connect only opens the channel. On Linux, Connect can also set up a
SocketCAN interface, after the password dialog (see
[SocketCAN](#socketcan-linux)). By default, nothing is sent unless you
press a button or give a command. Since 0.8.0, three options can send
after each Connect (all off by default): see
[Safety](Safety#automatic-transmit). **Listen only** opens the channel in listen-only mode
and disables every send control.

| Adapter | Name in the adapter list | System | Driver | Test state |
|---|---|---|---|---|
| Simulator | **Simulator** | Windows, Linux | none | built in |
| PEAK PCAN-USB | **PEAK PCAN** | Windows | PEAK driver with `PCANBasic.dll` (64 bit) | only light use on real hardware |
| ifm CANfox | **CANfox** | Windows | Sontheim / ifm CANfox driver (`SIECA164.DLL`, 64 bit) | tested on one unit only |
| Kvaser | **Kvaser** | Windows | Kvaser drivers with CANlib (`canlib32.dll`) | not tested on hardware |
| SLCAN serial | **SLCAN (serial)** | Windows | none | not tested on hardware |
| SLCAN TCP | **SLCAN (TCP)** | Windows, Linux | none | not tested on hardware |
| SocketCAN | **SocketCAN** | Linux | the kernel driver of the adapter, or `vcan` | tested on hardware with one PEAK PCAN-USB |
| Log file replay | **Log file (replay)** | Windows, Linux | none | nothing is sent |

On Linux the adapter list has **Simulator**, **SocketCAN**, **SLCAN (TCP)**
and **Log file (replay)**. A PEAK, Kvaser or other adapter with a Linux
kernel driver is used through **SocketCAN**. Windows has no SocketCAN.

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
- **Channel in use (since 0.8.0):** a channel that another program has
  open (for example a first CANoxide window) is listed as "in use by
  another program" and is not available. When every listed channel is in
  use, the hint under the channel box says so, instead of "no available
  channel". A channel that is open in PCAN-View is listed as "open in
  PCAN-View" and stays available.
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

## SocketCAN (Linux)

**Tested on one adapter only: please report results** (an issue on
GitHub).

- **Needs:** Linux, and a CAN interface with a kernel driver (`can0`; PEAK,
  Kvaser and others) or the virtual interface `vcan0`. One backend serves
  them all.
- **Interface:** the list shows the CAN interfaces of the system. An
  interface that is down shows as "(down, not available)". **Connect**
  brings it up (see **Bit rate**). When CANoxide may not set up the
  interface, and in the command line, opening it gives an error with the
  command that brings it up. Command line: `--channel can0` (there is no
  default).
- **Bit rate:** for a CAN interface (`can0`) the bit rate box is enabled.
  When the interface is up, the box shows the bit rate that it runs at.
  **Connect** reads the state of the interface (no root needed). If the
  interface is down, or its bit rate or its listen-only mode differs from
  the connection bar, CANoxide changes it: it takes the interface down,
  sets the bit rate and listen-only, and brings it up. This needs
  administrator rights, so the desktop shows its password dialog
  (`pkexec`, polkit). The status line shows "Waiting for the password
  dialog: ..." until you answer. If the interface already matches,
  Connect asks for nothing.
  - Changing the bit rate takes the interface down for a moment. This
    affects every program that uses it (`candump` and others).
  - Cancel or a wrong password: "not authorised: the interface was not
    changed", with the manual command. Nothing is opened. The same manual
    command is shown when `pkexec` is not installed.
  - A bit rate that is not in the list (for example 83.333 kbit/s) is
    shown beside the box. Connect leaves it as it is unless you pick a bit
    rate.
  - The status and the bus load figure use the real bit rate when it is
    known.
  - **Settings > Connection > Let CANoxide set up the SocketCAN
    interface** (Linux only, on by default). Off: CANoxide never asks for
    the password, and an interface that does not match the connection bar
    gives an error with the manual command.
  - Needs `ip` (iproute2) and, for a change, `pkexec` with a polkit agent
    (standard on Ubuntu, Fedora and other desktops).
  - You can still set the bit rate yourself (this needs root):

    ```
    sudo ip link set can0 up type can bitrate 250000
    ```

  - Command line: `canoxide-cli` never changes an interface and never asks
    for a password. Without `--bitrate` it uses the interface as it is. A
    `--bitrate` that differs from the bit rate of a `can` interface is a
    usage error (exit code 2) that names both bit rates and the manual
    command.
- **Try it without hardware:** make a virtual interface. It is gone after
  a reboot.

  ```
  sudo modprobe vcan && sudo ip link add dev vcan0 type vcan && sudo ip link set up vcan0
  ```

  A virtual interface has no bit rate and no mode: the bit rate box is
  disabled and shows "set by the system", and `--bitrate` has no effect.
  If `vcan0` is down, Connect only brings it up (with the password
  dialog). Making `vcan0` is still your command above.
- **Listen only:** with a CAN interface, **Listen only** sets the real
  listen-only mode of the controller: it does not acknowledge frames.
  CANoxide also refuses to send. The command line does not change the
  mode: with `--listen-only` it sends nothing, but the controller still
  acknowledges frames unless the interface itself is in listen-only mode.
  To set the mode by hand:

  ```
  sudo ip link set can0 down && sudo ip link set can0 type can bitrate 250000 listen-only on && sudo ip link set can0 up
  ```

- **Status:** OK, Error warning, Error passive, Bus off, from the error
  frames of the kernel driver.
- **Known limits:**
  - Classic CAN only (11 and 29 bit, data and RTR). No CAN FD.
  - Other programs on the same PC (`candump`) see the frames that CANoxide
    sends.
- **Test state on hardware:** tested with one adapter: a PEAK PCAN-USB
  (kernel driver `peak_usb`, interface `can0`) at 500 kbit/s on Ubuntu
  26.04, with `canoxide-cli` and the bit rate set by hand. The receive of
  a live bus worked with no errors. Single frames were sent and
  acknowledged by the bus, with error counters 0. The read of the
  interface state was tested on this `can0`.
- **Test state of the GUI on hardware:** on the same `can0`, on a live
  bus at 500 kbit/s:
  - **Connect** with the password dialog of the desktop (`pkexec`);
  - a real change of the interface by CANoxide: listen-only on and off at
    500 kbit/s (the interface goes down, is set, and comes up);
  - Cancel of the dialog leaves the interface unchanged;
  - Connect on an interface that already matches asks for nothing.
- **Test state on `vcan0`:** send, receive, time-out, listen only, an SDO
  upload from the built-in simulator, and `candump` / `cansend` as an
  independent check. Also the read of the interface state, and the GUI
  (connect, send, trace).
- **Automatic tests:** the decision logic of **Connect** and its texts.
- **Not tested:**
  - a change of the bit rate itself by CANoxide (only 500 kbit/s was
    used);
  - the `--bitrate` mismatch error of the command line on a real
    interface.
- **Not tested on hardware:**
  - the error states and bus off;
  - an interface that goes down while it is open;
  - an SDO exchange with a real node over SocketCAN;
  - any other adapter (Kvaser and others);
  - other bit rates;
  - SLCAN over TCP on Linux with a real gateway.

## Log file (replay)

- **Needs:** a log file. No hardware.
- **File:** pick a CANoxide trace CSV, a candump log, a PEAK `.trc` file or
  a Vector `.asc` file. The format is found from the content of the file,
  not from its name.
- **Sending:** nothing is sent.
- **More:** see [Trace, messages and replay](Trace-messages-and-replay).

## Not supported

CAN FD, and adapters other than PEAK, the CANfox, Kvaser, SLCAN, SocketCAN
and the simulator. On Linux: the PEAK, CANfox and Kvaser adapters of the
Windows list (they need Windows driver DLLs) and SLCAN on a serial port.
There is no macOS version.
