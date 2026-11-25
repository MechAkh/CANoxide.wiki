# Getting started

This page takes you from the download to the first SDO read: first with the
built-in **Simulator**, then with a real adapter.

## 1. Download

Open the latest release on the releases page,
<https://github.com/MechAkh/CANoxide/releases>. The files are for
Windows 10/11, 64 bit.

| File | Use |
|---|---|
| `CANoxide-x.y.z-setup.exe` | Installer with the usual setup wizard (Start menu entry, uninstaller, optional desktop shortcut and PATH entry for the command-line tool). |
| `CANoxide.exe` | Portable GUI: copy it anywhere and run it. |
| `canoxide-cli.exe` | Portable command-line tool. |

## 2. Check the download

The files are not code signed. Each release page lists the SHA-256 checksum
of its files.

1. Open PowerShell in the folder with the downloaded file.
2. Run this command (use the name of your file):

   ```
   Get-FileHash .\CANoxide.exe -Algorithm SHA256
   ```

3. Compare the result with the checksum on the release page.
4. Use the file only when the two values are the same.

## 3. Install, or use the portable exe

### Installer

1. Start `CANoxide-x.y.z-setup.exe`.
2. If Windows SmartScreen warns ("Windows protected your PC"), click
   **More info**, then **Run anyway**.
3. Choose the install mode:
   - **Just me** (default, no admin rights): the program goes to
     `%LOCALAPPDATA%\Programs\CANoxide`.
   - **All users** (asks for admin rights): the program goes to
     `C:\Program Files\CANoxide`.
4. Choose the tasks. The desktop shortcut and the PATH entry for
   `canoxide-cli` are off by default.
5. Finish the wizard. You can start CANoxide from the last page
   ("Launch CANoxide").

A later version installs over the earlier one in place. A running CANoxide
is closed before its files are replaced.

The installer README in the repository describes the silent install and
its options.

### Portable exe

1. Copy `CANoxide.exe` to any folder.
2. Start it. If SmartScreen warns, click **More info**, then
   **Run anyway**.

### Update check

Since 0.6.0, the GUI asks GitHub whether a newer release exists. CANoxide
never downloads or installs anything.

**When:** at start, at most once a day, and when you click **Help > Check
for updates...**.

**What is sent:** one HTTPS GET of
`https://api.github.com/repos/MechAkh/CANoxide/releases/latest`, with the
headers `User-Agent: CANoxide/<version>` and
`Accept: application/vnd.github+json`, through the system proxy settings.
Nothing else is sent: no ID, no settings, no machine or user name, no
cookie, no logon. No redirect is followed. This is the only network traffic
of the program.

**When a newer release exists:**

1. An **Update x.y.z** button shows at the right end of the menu bar.
2. Click it. The window **Update available** shows the two versions
   (**Available**, **You have**), the release name and its date.
3. Click one button:

| Button | What it does |
|---|---|
| **Open the release page** | Opens the release page in your browser. |
| **Skip this version** | No notice until a newer version. |
| **Close** | Closes the window. |

Nothing is downloaded or run.

**Check by hand:** click **Help > Check for updates...**. A check at start
that fails says nothing.

**Turn it off:** in **Settings**, section **Updates**, clear **Check for
updates at start**, then click **Save**.

The command-line tool `canoxide-cli` never checks and makes no network
request.

## 4. First start with the Simulator

The simulated node answers SDO, sends heartbeat and PDOs, and reacts to NMT
and LSS. You need no hardware.

1. Start CANoxide.
2. In the connection bar, set **Adapter** to **Simulator**.
3. Click **Connect**. Connect only opens the channel; nothing is sent.
4. Click **Scan nodes**. The **Network** view opens. The scan reads object
   0x1000 of each node, one node at a time. While the scan runs, the bar
   shows its progress and a **Cancel scan** button.
5. In the scan results, click **Add as device** beside the node. The
   **Add device** dialog opens with this node.
6. Enter a **Name**. In **EDS file**, choose an EDS file, or keep
   **(none)**. Click **Save**.
7. Open the **Devices** view. Click the device to make it the active
   device.
8. Open the **Object dictionary** view.
9. In the **Manual SDO** box, enter `1018` in **Index 0x** and `1` in
   **Sub**.
10. Click **Read**. The result is the vendor ID of the simulated node.

With an EDS file, the object tree of the **Object dictionary** view lists
the objects of the device. Click **Read** in the row of an object to read
it from the node.

To have an EDS file in the **EDS file** list, add it first: in the
**EDS library** view, click **Add...**, or drop `.eds` / `.dcf` files onto
the window.

## 5. The same with a real adapter

1. Install the driver of your adapter. See [Adapters](Adapters).
2. Connect the adapter to the PC and to the bench bus.
3. Start CANoxide.
4. In the connection bar, choose the **Adapter**.
5. Choose the **Channel** (for an SLCAN adapter: the **Port** or the
   **Address**).
6. Choose the bitrate of your bus.
7. Tick **Listen only**.
8. Click **Connect**. Open **Trace 1** from the **View** menu and check
   that the frames of the bus arrive.
9. When you are sure that the tool may send on this bus, click
   **Disconnect**, clear **Listen only** and click **Connect** again.
10. Do steps 4 to 10 of the simulator procedure above.

> **Warning:** The PEAK adapter has had only light use on real hardware;
> the CANfox adapter was tested on one unit only; the Kvaser and SLCAN
> adapters are not tested on hardware at all. Try listen-only mode on a
> bench bus before you rely on the tool on a live system.

## 6. The data folder

All state of the GUI lives in one data folder.

| Use | Data folder |
|---|---|
| Portable exe | `CANoxide_data\` next to the exe |
| Installed | `%APPDATA%\CANoxide` |

The installer puts a file `CANoxide.installed` next to the exe. This file
selects `%APPDATA%\CANoxide`.

The folder holds `settings.json`, `devices.json`, `eds\` (copies of the
added EDS/DCF files), the saved PDO configurations, `layout.json` (the dock
layout), `signals.json` (the graph signals), `user_signals.json` (the user
signals of the Messages view), `txlist.json` (the transmit list) and
`dashboard.json` (the dashboard widgets).

- The **Data folder** page of **Settings** shows where the data is kept.
- If the folder is not writable, the app shows the error and saves nothing.
- A broken `devices.json` is kept as `devices.json.bad`.
- The uninstaller does not delete `%APPDATA%\CANoxide` on its own. An
  interactive uninstall asks "Also delete your settings and device
  library?" (default No). A silent uninstall always keeps the data.
- The command-line tool uses a data folder only when it gets `--data-dir`.

## Next

- [Devices and object dictionary](Devices-and-object-dictionary)
- [Trace, messages and replay](Trace-messages-and-replay)
- [Safety](Safety)
