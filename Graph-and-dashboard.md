# Graph and dashboard

The **Graph** plots values over time. The **Dashboard** shows the same
signals as large values, bars, dials and lamps.

## Signal sources

| Source | Where the value comes from |
|---|---|
| PDO signal | The TPDOs and RPDOs of the device. |
| SDO-polled object | CANoxide reads the object by SDO, again and again. |
| Raw frame bits | Bits of a frame, from the bit view of the **Messages** view (**Add to Graph**). |
| **User signal** | A signal that you defined, or imported from a DBC file. See [Trace, messages and replay](Trace-messages-and-replay). |

SDO polling runs only while you start it: **Start polling** and **Stop
polling**. Polling sends SDO requests on the bus.

## Graph

1. Open **Graph** from the **View** menu.
2. Click **Add signal** and choose the signal. The **Add signal** window can
   be moved, so that the plot stays visible.
3. For an SDO-polled object, click **Start polling**.

Controls:

- **Zoom in** and **Zoom out**.
- Follow goes off when you click, drag or scroll in the plot.
- **Clear** empties the plot.
- **Export CSV...** saves the data as CSV.
- **Export range...** saves a CSV of a time range: from / to, default the
  visible range (**Visible range**). The file has a `time_s` column and one
  column per signal. A cell is empty when that signal has no sample at that
  time.

The graph signals are saved in `signals.json` in the data folder.

## Dashboard

The **Dashboard** view is closed by default. Open it from the **View** menu.

1. Click **Add signal...**.
2. Choose the signal and the widget.
3. Set the title, min / max, decimals, the warning and alarm thresholds,
   and the size.
4. Click **Save**.

| Widget | Shows |
|---|---|
| Value | The value as a large number. |
| Bar | The value as a bar. |
| Dial | The value on a dial. |
| Lamp | A lamp. |

- **Edit** and **Remove** change or delete a widget.
- The Dashboard shares its signals with the Graph, so a signal is polled
  once.
- A value older than 5 poll periods (at least 2 s) is dimmed and shows its
  age.
- The widgets are saved in `dashboard.json` in the data folder. A data
  folder without this file starts with an empty dashboard.
