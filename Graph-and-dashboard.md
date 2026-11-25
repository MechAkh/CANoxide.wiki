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

Since 0.6.0: with **Follow** off, the points older than the time window
stay visible after a drag or a zoom back, as long as they are in the buffer.

### Buffer size

Settings, **Graph**, **Buffer size** sets how many points the Graph keeps
for each signal.

| Setting | Value |
|---|---|
| Choices | 10 000, 50 000, 100 000, 500 000 or 1 000 000 points per signal (the same choices as the Trace buffer, since 0.6.0) |
| Default | 500 000 points per signal (since 0.6.0; before: 20 000) |
| A stored setting | Keeps its value. |

Example: a signal with a new value every 10 ms fills 500 000 points in
5 000 s, about 83 minutes.

A standard and an extended frame with the same number are two signals
(since 0.6.0).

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

You can also add a widget from the bit view of the **Messages** view: the
**Add to Dashboard** button of a signal. See
[Trace, messages and replay](Trace-messages-and-replay).

Place and size of a widget (since 0.5.1):

- **Move:** drag the title row of the widget.
- **Resize:** drag the grip in the bottom-right corner. The smallest size is
  120 x 90 points, the largest is 800 x 600 points.
- Place and size snap to a 10-point grid. The grid shows during the drag.
- The value text, the bar, the dial and the lamp scale with the widget.
- Widgets may overlap. The widget that you moved, resized or added last is
  on top.
- **Arrange** places all widgets in rows that fit the visible width, in
  their order. Each widget keeps its size.
- A new widget goes to the first free place.
- In the edit window, **Size** has the presets Small, Medium and Large. A
  widget that you resized by hand shows **Custom** with its size.

- **Edit** and **Remove** change or delete a widget.
- The Dashboard shares its signals with the Graph, so a signal is polled
  once.
- A value older than 5 poll periods (at least 2 s) is dimmed and shows its
  age.
- The widgets are saved in `dashboard.json` in the data folder. A data
  folder without this file starts with an empty dashboard. A `dashboard.json`
  of 0.5.0 loads in 0.5.1 with its widgets arranged in rows.
