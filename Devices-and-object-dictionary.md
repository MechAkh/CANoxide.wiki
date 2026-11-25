# Devices and object dictionary

A **device** is a name, a node ID and an EDS file. The **Devices** view
holds your devices, and the **EDS library** view holds your EDS and DCF
files. The **Object dictionary** view reads and writes the objects of the
active device by SDO.

Open and close these views from the **View** menu.

## Devices

| Button | What it does |
|---|---|
| **Add** | Opens the **Add device** dialog. |
| **Edit** | Opens the **Edit device** dialog of the active device. |
| **Remove** | Removes the active device (asks first). |

The dialog has these fields: **Name**, **Node ID** (1 to 127), **EDS file**
(a file of the EDS library, or **(none)**), **Bitrate** and **Notes**.
Click **Save** to keep the device, or **Cancel**.

- Click a device in the list to make it the active device. Click it again
  to clear the choice.
- With no active device, the **Node ID** field of the view sets the node
  for SDO and NMT.
- A scan result of the **Network** view has **Add as device**. It opens
  **Add device** with that node.
- The devices are saved in `devices.json` in the data folder.

## EDS library

1. Open the **EDS library** view.
2. Click **Add...** and choose an `.eds` or `.dcf` file. You can also drop
   `.eds` / `.dcf` files onto the window.
3. Click a file in the list. The view shows the file and device information,
   the number of objects and entries, and the parse warnings.

**Remove** removes the selected file. CANoxide keeps a copy of each added
file in the `eds\` folder of the data folder.

## Object dictionary

The view shows the object tree of the active device, from its EDS or DCF.

- **Read** in a row reads that entry from the node.
- **Write** in a row writes the new value to the node. It is disabled for a
  read-only or constant object.
- **Read all** in the row of an object reads all its readable sub-objects.
- SDO transfers: expedited, segmented and block transfer.
- A write can ask for confirmation first (Safety settings).

With an EDS, the trace shows the object names in SDO lines.

### Manual SDO

The **Manual SDO** box works without an EDS.

1. Enter the index in **Index 0x** (hex) and the sub-index in **Sub**.
2. Choose the **Type**: **raw bytes** or a data type. With an EDS,
   **Type from EDS** takes the type of that entry.
3. To write, enter the **Value** (decimal, `0x` hex, or text).
4. Click **Read** or **Write**.

### Upload and download of a file

For large objects, the view has **Upload to file...** (read the object from
the node into a file) and **Download from file...** (write a file to the
object).

> **Warning:** A download writes to the node. Write only to objects whose
> function you know.

## EDS check

The **EDS check** view checks a device against its EDS. It reads each entry
of the active device's EDS from the node and compares it. On the simulator
without a device, it uses the built-in EDS of the simulator.

**Nothing is written.** The check only reads.

1. Connect, and make the device active.
2. Open **EDS check** from the **View** menu.
3. Set the options if you need them: **Skip DOMAIN entries**, the index
   range, stop after time-outs.
4. Click **Start**. A progress bar with **Cancel** shows the progress.
5. Read the summary line and the result table. Tick **show ok entries** to
   see every entry.
6. To keep the result, click **Export CSV...** or **Export JUnit XML...**.

| Result | Meaning |
|---|---|
| ok | The entry matches. |
| missing | The node does not have the object. |
| write-only ok | A write-only entry; counted as ok. |
| access | The access differs from the EDS. |
| size | The size differs from the EDS. |
| value | A constant value differs from the EDS. |
| abort | The node answered with an SDO abort. |
| time-out | The node did not answer in time. |

The command `canoxide-cli check` does the same and gives JSON or JUnit XML.
There, missing, access, size and time-out results fail; a value result
fails for 0x1000 and 0x1018, else it is a warning; another abort is a
warning. The exit code is 1 when at least one entry failed, so a CI job can
use it. See [Command line](Command-line).
