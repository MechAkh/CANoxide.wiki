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

See also [Trace, messages and replay](Trace-messages-and-replay#extended-29-bit-ids).
