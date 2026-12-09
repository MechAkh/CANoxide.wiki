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
- **Do not ask again** (after 0.7.0): the question of an SDO write
  ("Write object") has this box. Tick it and confirm: this turns off
  **Settings > Safety > Confirm before SDO write**. To be asked again, tick
  that setting. The questions of the danger buttons never have this box.

With an EDS, the trace shows the object names in SDO lines.

### Live values from PDOs

After 0.7.0: not in release 0.7.0; in the next release.

The **Value** column shows the newest value of an object that a PDO of the
active device carries. The PDO mapping comes from the EDS or from
**Read PDOs** (see [PDO configuration](PDO-configuration)). Such a value has a small **PDO** tag. The hover text names the
PDO, its COB-ID and the age of the value.

An SDO read or write replaces the PDO value until a newer PDO frame comes.

### Read all objects

After 0.7.0: not in release 0.7.0; in the next release.

**Read all objects** in the toolbar reads every readable object of the
device once by SDO, one after the other. It never writes. It needs a
device with an EDS file.

1. Connect, and make the device active.
2. Click **Read all objects**. The question "Read N objects from node X?"
   comes first.
3. Confirm. A progress line shows the count. **Cancel** stops the reads.
4. The values fill the **Value** column.

Write-only objects and DOMAIN objects are left out.

### Manual SDO

The **Manual SDO** box works without an EDS.

1. Enter the index in **Index 0x** (hex) and the sub-index in **Sub**.
2. Check the **Type**: **raw bytes** or a data type. After 0.7.0, a new
   **Index** or **Sub** of an object of the EDS sets the **Type** to the
   type of that object, and the object name shows beside the fields (a long
   name is cut; the full name is on the hover text). A type that you pick
   by hand stays until the next change of **Index** or **Sub**. (In 0.7.0
   the button **Type from EDS** took the type of that entry.)
3. To write, enter the **Value** (decimal, `0x` hex, or text).
4. Click **Read** or **Write**. After 0.7.0, you can also press Enter:
   Enter in **Value** writes (with the same checks and question as
   **Write**); Enter in **Index 0x** or **Sub** reads.

**Recent** (after 0.7.0): this menu lists the last 10 different writes of
the box in this run, newest first, for example
`0x2001:00 = 12000 (UNSIGNED16)`. The list is not saved. A write that the
device aborted is listed too.

- Click the text of a write: it fills the fields and sends nothing.
- Click the send icon beside it: it fills the fields and writes (with the
  question, when the question is on).

### Upload and download of a file

For large objects, the view has **Upload to file...** (read the object from
the node into a file) and **Download from file...** (write a file to the
object).

> **Warning:** A download writes to the node. Write only to objects whose
> function you know.

## Scaling, units and bit names

After 0.7.0: not in release 0.7.0; in the next release.

You can give an object a factor, an offset, a unit and a name for each bit.
CANoxide then shows the value as text. It needs a device with an EDS file
of the EDS library.

1. In the **Object dictionary**, select the object and click
   **Scaling and bits...** in the toolbar. Or right-click the name of the
   object and click **Scaling and bits...**.
2. The dialog shows the object, its type and the notes file. For an object
   with sub-indexes, choose the sub in the box beside the name.
3. For a scaled value, enter **Factor**, **Offset** and **Unit**. The value
   is raw x factor + offset.
4. For bit names, enter a name beside each **Bit n** that you need. The
   dialog has 8, 16, 24 or 32 bit rows, by the type of the object. Bit
   names are for integer types of up to 32 bits only.
5. Click **Save**. **Clear** removes the notes of this object. **Cancel**
   closes the dialog.

Bit names win over the scaling.

Example, with a made-up device:

| Object | Notes | Raw value | Shown as |
|---|---|---|---|
| Status byte 0x2100 | Bit 1 "ready", bit 7 "fault" | `0x82` | `0x82 = ready \| fault` |
| Status byte 0x2100 | Bit 1 "ready" only | `0x0A` | `0x0A = ready \| bit 3` |
| Voltage 0x2101 in mV | Factor 0.001, unit V | 12029 | `12.029 V` |

- Bit names: the text lists the names of the set bits. A set bit without a
  name shows as `bit n`.
- Scaling: the value has the number of digits of the factor.
- The raw value is on the hover text, in the **Hex** or **Decimal** mode.

Where the text shows: in the **Object dictionary**, in the decoded PDO texts
of the **Trace** and **Messages** views, and in the mapped values of the
**Messages** bit view.

**The notes file:** CANoxide saves the notes in a file beside the EDS file
in the library (the `eds\` folder of the data folder). The name comes from
the EDS file: `MyDevice.eds` gives `MyDevice.notes.json`.

- A notes file that cannot be read gives one warning and is ignored.
  **Save** in the dialog replaces it and keeps the old file as
  `.notes.json.bad`.
- When you remove an EDS file from the library, its notes file goes too.

**Error register 0x1001:** CANoxide shows its bits by name, also without a
notes file, for example `0x03 = generic | current`.

**Signals:** a new PDO or SDO-polled signal of the Graph without its own
scale, offset and unit takes them from the notes. Saved signals do not
change.

**A bit to the Graph:** a named bit of an object in a known PDO can go to
the Graph.

1. Open **Scaling and bits...** for the object.
2. Name the bit.
3. Click **Add to graph** beside the bit. It adds a 1-bit raw signal of the
   PDO frame.

For an object in no PDO, the button is disabled and its hover text says
"not in a PDO".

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
