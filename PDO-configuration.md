# PDO configuration

The **PDO configuration** view reads the PDOs of a node, lets you edit,
enable or disable them, and writes them back. The **DCF save / restore**
view saves the configuration of a node to a DCF file and restores it.

## Read the PDOs

1. Connect, and make the device active.
2. Open **PDO configuration** from the **View** menu.
3. Click **Read PDOs**.

The view lists the TPDOs and RPDOs of the node with their configuration.
The trace and the Graph then decode the PDOs from the real configuration of
the device.

## Edit a PDO

1. Click **Edit** on a PDO.
2. Change the settings and the mapping. **Add entry** adds a mapped object;
   **Remove** removes one. **valid (bit 31 clear)** enables or disables the
   PDO.
3. Read the **PDO check** under the editor (see below).
4. Click **Apply** to write the PDO to the node, or **Revert** to go back.

A change follows the CiA 301 sequence: PDO invalid, write, valid again.

Other buttons:

- **Enable all** and **Disable all**, once for the TPDOs and once for the
  RPDOs.
- **Save to library** and **Load from library**: keep a PDO configuration
  in the data folder.

> **Warning:** A failed PDO change leaves that PDO disabled until it is
> written again.

## The PDO check

The PDO check lists errors and warnings while you edit. With an error,
**Apply** asks first, and **Write anyway** writes it.

The command-line tool runs the same check in `pdo set` and `pdo map`.
`docs/CLI.md` gives this list.

**Errors:**

- more than 64 bits;
- more than 64 entries (more than 8 when every entry is a whole number of
  bytes);
- an entry of 0 bits;
- an object that is not in the EDS;
- a length that differs from the data type;
- a COB-ID in a restricted range of CiA 301 (0x000-0x07F, 0x101-0x180,
  0x581-0x5FF, 0x601-0x67F, 0x6E0-0x6FF, 0x701-0x7FF);
- transmission type 252 or 253 (RTR only) on an RPDO.

**Warnings:**

- no EDS;
- an object with `PDOMapping=0` (not mappable);
- the wrong access for the PDO direction;
- the default COB-ID of another node;
- a COB-ID that another known PDO uses;
- transmission type 241-251 (reserved).

The COB-ID checks run only for a valid PDO.

On the command line, an error stops `pdo set` and `pdo map` with exit
code 2 (kind `pdo_check`), and nothing is written. `--force` writes anyway,
but `pdo map` never writes a mapping of more than 64 bits.

## DCF save and restore

Open **DCF save / restore** from the **View** menu.

| Button | What it does |
|---|---|
| **Save DCF...** | Saves the node to a DCF file. It needs an EDS. |
| **Choose DCF...** | Chooses the DCF file to compare or restore. |
| **Compare** | Compares the DCF with the node. |
| **Dry run** | Lists what a restore would write. Nothing is sent as a write. |
| **Restore** | Writes the values of the DCF into the node. It can ask first (Safety settings). Objects that differ are written over SDO. |

Restore options: **Use default values**, **Continue on error**, and
**Store (0x1010) at the end**.

> **Warning:** A DCF restore changes a device. A failed PDO change leaves
> that PDO disabled until it is written again. **Dry run** shows what a
> restore would write.

Command line: `canoxide-cli dcf save`, `dcf compare` and
`dcf restore --dry-run`.
