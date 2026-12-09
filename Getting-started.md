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

### Linux

CANoxide also runs on Linux x86-64. It is developed and tested on Ubuntu
26.04 (Wayland session); other distributions are not tested. There is no
macOS version.

Since 0.7.0, the release file
`CANoxide-<version>-linux-x86_64.tar.gz` holds both programs (`CANoxide`
and `canoxide-cli`), the licence, the third-party notices and the font
licences, and `SHA256SUMS-linux.txt` holds its checksum. Unpack it
and run the programs. There is no installer, no `.deb`, no AppImage and no
Flatpak. To build from source, see "Build" in the
[README](https://github.com/MechAkh/CANoxide#build).

The file dialogs use the XDG desktop portal: the desktop needs
`xdg-desktop-portal`, which Ubuntu, Fedora and other current desktops
install by default. **Open folder** uses `xdg-open`.

## 2. Check the download

The files are not code signed. Each release page lists the SHA-256 checksum
of its files.

On Windows:

1. Open PowerShell in the folder with the downloaded file.
2. Run this command (use the name of your file):

   ```
   Get-FileHash .\CANoxide.exe -Algorithm SHA256
   ```

3. Compare the result with the checksum on the release page.
4. Use the file only when the two values are the same.

On Linux, run this command in the folder with the downloaded `tar.gz` and
`SHA256SUMS-linux.txt`:

```
sha256sum -c SHA256SUMS-linux.txt
```

Use the file only when the result is `OK`.

## 3. Install, or use the portable exe

This section is for Windows. On Linux, unpack the file and start
`CANoxide` (see [Linux](#linux) above).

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
never downloads or installs anything. The update check is Windows only in
this version; on Linux nothing is asked.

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
3. Click **Connect**. Connect only opens the channel; with the default
   settings nothing is sent (see [Safety](Safety#automatic-transmit)).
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

1. Install the driver of your adapter. See [Adapters](Adapters). On Linux
   the adapter needs a kernel driver and is used through **SocketCAN**.
2. Connect the adapter to the PC and to the bench bus. On Linux, CANoxide
   can set the bit rate and bring the interface up when you click
   **Connect** (it asks for your password). You can also do it yourself
   before you start (this needs root):

   ```
   sudo ip link set can0 up type can bitrate 250000
   ```

3. Start CANoxide.
4. In the connection bar, choose the **Adapter**.
5. Choose the **Channel** (for an SLCAN adapter: the **Port** or the
   **Address**; for SocketCAN: the **Interface**).
6. Choose the bitrate of your bus. For a SocketCAN interface that is up,
   the box shows the bit rate that the interface runs at. For `vcan0` the
   box is disabled and shows "set by the system".
7. Tick **Listen only**.
8. Click **Connect**. With SocketCAN, if the interface is down or its bit
   rate or listen-only mode differs from the connection bar, the desktop
   shows its password dialog: CANoxide takes the interface down, sets it
   and brings it up. This affects every program that uses the interface.
   Open **Trace 1** from the **View** menu and check that the frames of
   the bus arrive.
9. When you are sure that the tool may send on this bus, click
   **Disconnect**, clear **Listen only** and click **Connect** again.
10. Do steps 4 to 10 of the simulator procedure above.

> **Warning:** The PEAK adapter has had only light use on real hardware;
> the CANfox adapter was tested on one unit only; the Kvaser and SLCAN
> adapters are not tested on hardware at all. On Linux, SocketCAN is tested
> on one PEAK PCAN-USB at 500 kbit/s, with the command-line tool and with
> **Connect** in the GUI (the password dialog, listen-only on and off). A
> change of the bit rate by CANoxide is not tested. With SocketCAN,
> **Listen only** sets the listen-only mode of the controller; with
> `canoxide-cli --listen-only` the controller still acknowledges frames
> (see [Adapters](Adapters#socketcan-linux)). Try listen-only mode on a bench
> bus before you rely on the tool on a live system.

## 6. The data folder

All state of the GUI lives in one data folder.

| Use | Data folder |
|---|---|
| Portable exe | `CANoxide_data\` next to the exe |
| Installed | `%APPDATA%\CANoxide` |
| Linux | `$XDG_DATA_HOME/canoxide`, else `~/.local/share/canoxide` |

The installer puts a file `CANoxide.installed` next to the exe. This file
selects `%APPDATA%\CANoxide`. There is no portable mode on Linux.

The folder holds `settings.json`, `devices.json`, `eds\` (copies of the
added EDS/DCF files), the saved PDO configurations, `layout.json` (the dock
layout), `signals.json` (the graph signals), `user_signals.json` (the user
signals of the Messages view), `txlist.json` (the transmit list) and
`dashboard.json` (the dashboard widgets).

- The **Data folder** page of **Settings** shows where the data is kept.
- If the folder is not writable, the app shows the error and saves nothing.
- A broken `devices.json` is kept as `devices.json.bad`.
- A settings file from the other system loads. An adapter that this system
  does not have falls back to the **Simulator**; the other settings are
  kept.
- The uninstaller does not delete `%APPDATA%\CANoxide` on its own. An
  interactive uninstall asks "Also delete your settings and device
  library?" (default No). A silent uninstall always keeps the data.
- The command-line tool uses a data folder only when it gets `--data-dir`.

### One window per data folder

After 0.7.0: not in release 0.7.0; in the next release.

CANoxide opens one window per data folder. A second start with the same
data folder does not open a second window:

- On Windows, it brings the open window to the front and exits. If it
  cannot find that window, it shows "CANoxide is already running".
- On Linux, it shows "CANoxide is already running" and exits.

For two adapters in two windows:

- In **Settings**, page **Data folder**, tick **Allow more than one
  window** (off by default). It is used at the next start.
- Or start CANoxide with the switch `--new-instance`. It allows a second
  window for this one start, for example `CANoxide.exe --new-instance`.

The command-line tool does not use this check.

## Next

- [Devices and object dictionary](Devices-and-object-dictionary)
- [Trace, messages and replay](Trace-messages-and-replay)
- [Safety](Safety)
