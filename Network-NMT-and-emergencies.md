# Network, NMT and emergencies

The **Network** view controls the nodes on the bus: NMT, SYNC, node scan,
heartbeat, the parameters and the network overview. The **Emergencies**
view lists the EMCY messages. The **LSS** view sets the node-ID and the bit
rate of a device.

When you are not connected, or in listen-only mode, the send controls are
disabled. The view then says "Not connected: send controls are disabled."
or "Listen only: every send control is disabled."

## NMT

The **NMT** group has two rows of buttons:

- **Node n**: the command goes to the active node.
- **All nodes**: the command goes to every node (node 0). It can ask first
  (Safety settings).

| Button | NMT command |
|---|---|
| **Start** | Start the node (operational). |
| **Stop** | Stop the node. |
| **Enter pre-operational** | Put the node into pre-operational. |
| **Reset node** | Reset the node. |
| **Reset communication** | Reset the communication of the node. |

> **Warning:** Know what an NMT command does to a running machine. An
> **All nodes** command reaches every node.

**SYNC:** open **More** and click **Send SYNC**.

## Node scan

The scan reads object 0x1000 of each node in a range, one node at a time,
with a time-out (in ms) that you set.

1. Connect.
2. Click **Scan nodes** in the connection bar, or in the **Scan nodes**
   group of the **Network** view.
3. Wait, or click **Cancel** (in the connection bar: **Cancel scan**).
4. Each result shows the node and its device type. Click **Add as device**
   to add the node to the **Devices** view.

## Heartbeat

1. In **Heartbeat of all nodes**, enter the time in ms.
2. Click **Set heartbeat**. It writes the producer heartbeat time 0x1017 on
   every known node. It can ask first (Safety settings).

## Master heartbeat

After 0.7.0: not in release 0.7.0; in the next release.

Some devices need the heartbeat of a master on the bus. Use the master
heartbeat when the documentation of your device asks for one. CANoxide
sends this heartbeat while it is connected. It is off by default.

1. Find the node-ID that the device expects for the master. No device on
   the bus may use this node-ID.
2. In the **Network** view, in the row **Master heartbeat**, set the
   fields:

   | Field | What it sets | Default |
   |---|---|---|
   | **Node-ID** | The node-ID of the master, 1 to 127. The COB-ID is `0x700 + node-ID`. | 1 |
   | **Period** | The time between two heartbeat frames, 10 to 60000 ms. | 500 ms |
   | **State** | The state byte: Operational (0x05), Pre-operational (0x7F) or Stopped (0x04). | Operational |

3. Tick **Produce**. The status line says, for example, "Master heartbeat
   on: 0x701 every 500 ms".
4. Connect, if you are not connected yet.

The first frame goes at once (at **Connect**, or when you turn the
heartbeat on or change it), then one frame every period. No boot-up frame
is sent. The status bar shows the **Auto TX** item while the heartbeat
runs. See [Safety](Safety#automatic-transmit).

The settings are kept. With **Produce** on, the heartbeat starts again at
each **Connect**. It never runs in listen-only mode or in a log replay, and
it stops at **Disconnect**.

**The error "Master heartbeat stopped: node-ID n is used by a device":**
CANoxide received a heartbeat or a boot-up with the same COB-ID. A device on
the bus uses this node-ID, so the master heartbeat stopped. Choose a free
node-ID, then clear **Produce** and tick it again.

## Auto start

After 0.7.0: not in release 0.7.0; in the next release.

Some devices come back in pre-operational after a reset or a power cycle.
Auto start sends NMT Start to such a node when its boot-up or
pre-operational heartbeat is received. It is off by default.

> **Warning:** Auto start starts a node again that went to
> pre-operational. The node may have gone to pre-operational for a reason.
> Use Auto start on a bench only.

1. In the **Network** view, enter the node-IDs in **Auto start nodes**
   (1 to 127, separated by commas, for example `16, 20`). The list can hold
   nodes that are not seen yet.
2. Or tick the **Auto start** box of a node in the node table.
3. Connect, if you are not connected yet.

Each Start is in the trace and in the status line, for example
"Auto start: NMT Start sent to node 16 (boot-up)".

Limits:

- Auto start sends NMT Start to one node only, never to all nodes.
- At most one Start per node in 2 s.
- After 5 Starts in 60 s without an operational heartbeat of the node, the
  Auto start of that node stops until the next **Connect**. The error text
  is "Auto start of node n stopped: the node does not stay operational".
- It never runs in listen-only mode or in a log replay, and it stops at
  **Disconnect**.

## Node watch

After 0.7.0: not in release 0.7.0; in the next release.

CANoxide watches the heartbeats of every node that sends them. The node
watch sends nothing.

- **Lost:** a node that has sent heartbeats and then sends none for 3
  heartbeat periods (at least 2 s) shows **Lost** in the node table, in the
  warning colour, with the time since its last heartbeat. The next
  heartbeat ends it.
- **Status bar warning:** these changes give a warning in the status bar:
  - Operational to Pre-operational or Stopped;
  - a boot-up;
  - heartbeat lost;
  - heartbeat back.

  The warning reads, for example, `Node 16: pre-operational`. With more
  warnings it adds `+2` (and so on); the hover text lists them. Click the
  warning to acknowledge all of them.
- The first heartbeat of a node after **Connect** is not a change.
- **Connect** and **Disconnect** clear the warnings.

## Network overview

The overview lists the nodes heard on the bus: state, identity and last
emergency. **Refresh node info** reads 0x1000, 0x1001, 0x1018 and 0x1008 of
every known node by SDO.

The connection bar shows the bus state and the bus load.

## Emergencies view

The view lists every EMCY received, newest first:

- time, node and device name;
- the error code with its CiA 301 text;
- the error register with its bits;
- the manufacturer bytes.

| Control | What it does |
|---|---|
| Node filter | Shows the EMCY of one node only. |
| **Clear** | Clears the list. |
| **Export CSV...** | Saves the list as CSV. |
| **Read error history (0x1003)** | Reads the error field of the node. |
| **Clear error history** | Writes 0 to 0x1003:00. It can ask first (Safety settings). |
| **Raise EMCY**, **Reset EMCY** | On the simulator only: the simulated node sends one. |

Command line: `canoxide-cli emcy history` and `emcy clear`.

## Store and restore parameters

The **Parameters** group of the **Network** view works on the active node.

1. Choose the sub-index: all parameters (sub 1), communication (sub 2),
   application (sub 3), or a sub that the node reports.
2. Click one button:

| Button | What it does |
|---|---|
| **Store (0x1010)** | Writes "save" to 0x1010. The node saves its parameters to its non-volatile memory. |
| **Restore defaults (0x1011)** | Writes "load" to 0x1011. It always asks first. |
| **Read supported** | Reads 0x1010 and 0x1011 (sub 0 and each sub) by SDO. |

> **Warning:** **Restore defaults (0x1011)** loses the saved parameters of
> the node. The defaults are active after a reset node or a power cycle.

A node that refuses aborts with 0x08000020. Command line: `canoxide-cli
store` and `restore-defaults` (`--sub n`).

## LSS

The **LSS** view (CiA 305) has: switch state (**Switch all to
configuration**, **Switch all to waiting**, **Switch selective**), inquire
(**Inquire identity**, **Inquire node-ID**), **Fastscan**, **Identify
non-configured**, and configure node-ID and bit timing.

In listen-only mode every LSS service is disabled.

> **Warning:** LSS changes how a device is addressed. A new node-ID or bit
> rate can take a device off the bus. Activating a new bit timing changes
> the bit rate of every node on the bus. Switching all to configuration
> puts **every** LSS slave into configuration state. Use LSS only on a
> bench, with one unconfigured device where you can. Try the sequence on
> the simulator first.

Command line: the `lss` commands, see [Command line](Command-line).

## Transmit list

The **Transmit list** view holds saved raw frames. Each frame is sent once,
periodically, or on reception of a COB-ID. There are no keyboard triggers.
The list is saved in `txlist.json` in the data folder.

Extended (29-bit) entries, since 0.6.0:

- **ID 0x** reads hex. A value above 7FF, 8 digits or a trailing `x`
  (`123x`) makes the entry extended. The **Ext** box makes a small ID
  extended. An ID that the text makes extended ticks **Ext**.
- The list shows a standard ID with 3 hex digits and an extended ID with 8.
- **On receive** (**of COB-ID 0x**) reads the ID in the same way. It waits
  for the typed ID in its own format: a standard and an extended frame with
  the same number do not trigger each other.
- An old `txlist.json` without the extended fields loads as standard
  entries.

**On connect** (after 0.7.0): the list has an **On connect** column. Its
box is there for periodic and on-receive entries.

1. Tick **On connect** for an entry.
2. At each **Connect**, the entry starts as if you had pressed **Start**.
3. **Disconnect** stops it, as before.

**On connect** is off by default and is saved in `txlist.json`. It never
starts an entry in listen-only mode or in a log replay. The status bar
shows the **Auto TX** item while such an entry runs. See
[Safety](Safety#automatic-transmit).

See also [Trace, messages and replay](Trace-messages-and-replay#extended-29-bit-ids).
