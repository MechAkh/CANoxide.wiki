# Trace, messages and replay

The trace shows every frame on the bus. The **Messages** view shows one row
per COB-ID. User signals decode your own messages. Log replay plays a log
file back as if it were the bus.

## Trace

The live trace decodes NMT, SYNC, EMCY, heartbeat, SDO, PDO and LSS
messages. With an EDS, SDO lines show the object names, and PDOs are split
into their mapped signals.

- **Trace 1..4:** up to four trace tabs on one shared buffer. **New trace
  tab** opens one more. Each tab has its own filter, display mode and pause.
- **Display mode:** hex, decimal or string data.
- **Clear** empties the trace.
- **Autoscroll:** when it is on, the view follows the newest frame. Scroll
  up (wheel, Page Up, Home) and it stops. Scroll back to the end (or press
  End) and it follows again. When Autoscroll is off, the visible rows stay
  in place while new frames arrive.
- **Continuous logging** to a file is CSV.

### Save trace

1. Click **Save trace...**.
2. Choose the format:

| Format | Notes |
|---|---|
| CSV | The CANoxide trace CSV. |
| PEAK `.trc` | Version 1.1. |
| Vector `.asc` | |

(Before 0.5.0 the button was **Save CSV...**.)

## Messages view

One row per COB-ID, with count, cycle time, DLC, the data bytes and the
age.

- A byte that changed is tinted blue (value up) or red (value down), and
  the tint fades out. Set the fade time in **Settings**.
- **Mute noisy bytes** hides the tint of bytes that change on almost every
  frame.
- The statistics reset for one row or for all.

### Bit view

Select a row to see:

- its bits, and how often each bit toggles;
- the mapped PDO signals and their values;
- sparklines of the last 10 s beside each user signal and each mapped PDO
  signal (Settings: Messages: sparkline time);
- the **History** of the COB-ID under the bit grid: newest frame first,
  time, Δt, data and one column per signal. It has a filter (signal,
  = != > <, value) and **Export CSV...** of the filtered rows.

Select bits and click **Add to Graph** to plot them as raw bits.

Since 0.5.1:

- **Position of the bit view:** four buttons after **Close** show the bit
  view at the bottom (as before), left, right or top of the table. The
  choice is saved in the settings.
- **Shift + click** on a bit extends the selection from its first bit to
  that bit. **Shift + click** on a `Byte n` label extends it to whole bytes,
  from the first selected byte to that byte.
- A user signal that has bits in the selection is marked with a bar in the
  value list. So you see which defined signals the selected bytes belong to.
- Each user signal and each mapped PDO signal in the value list has two
  buttons: **Add to Graph** and **Add to Dashboard**. A signal that the
  Graph already shows is not added a second time. A **Find signal**
  candidate that is a defined user signal has the same two buttons.

## User signals

### Define a signal

1. In the bit grid, drag over the bits. You can drag across byte borders.
   Or click the first bit and **Shift + click** the last bit (since 0.5.1).
   **LE** or **BE** sets the byte order of the selection.
2. Click **Define signal...**.
3. Enter the name, start bit, length, byte order, type (unsigned, signed or
   float32), factor, offset, unit and colour.

User signals are kept per COB-ID in `user_signals.json`. They show as
outlines and names in the grid, in the value list beside it (edit, delete),
in the decoded text of the trace, and as the **User signal** source of the
Graph. They may overlap the PDO-mapped signals.

### Import DBC

**Import DBC...** is in the Messages toolbar and in the **File** menu. The
messages and signals of a DBC file become user signals.

1. Click **Import DBC...** and choose the file.
2. The dialog shows what the file gives and what is skipped: multiplexed
   signals, float64 signals, and IDs that are not CAN IDs.
3. Click **Add** to keep the existing signals, or **Replace all signals of
   these IDs** to remove the user signals of the imported IDs first.

- The DBC start bit is used as it is (Intel: the least significant bit;
  Motorola: the most significant bit in the DBC bit numbering).
- The file is read as UTF-8, else as Windows-1252.
- `canoxide-cli dbc info` shows what an import gives.

### Find similar bits

Select one bit (or use a 1-bit user signal). The search ranks every bit of
the trace buffer (or of the loaded log up to the replay cursor) by how often
it equals the reference (match) or its inverse (inverted match). Bits that
never toggled are left out. Click a row to select that bit. The search runs
in the background and can be cancelled.

## Find signal

Open **Find signal** from the **View** menu. It finds an unknown signal
step by step.

1. Choose the field sizes. The default is single bits and byte-aligned 8,
   16 and 32 bit fields. You can limit the search to some COB-IDs.
2. Add a step. A step keeps the fields whose newest value (live, or at the
   replay cursor) passes the test: = != > < between, or increased /
   decreased / changed / unchanged since the last step.
3. Add more steps to keep fewer candidates.
4. Click **Define signal...** for a candidate.

**Undo step** takes back the last step. **Reset** starts again. The start
set is capped at 200 000 fields (a note says so).

## Log replay

1. In the connection bar, set **Adapter** to **Log file (replay)**.
2. In **File**, pick the log.
3. Click **Connect**. CANoxide loads the log. A log with bad lines asks
   first.
4. Use the transport bar: play / pause, step, speed (0.25x to 16x, or as
   fast as possible), loop and a time scrubber.

Every view works on the replayed frames as on a live bus. Nothing is sent.

| Format | Notes |
|---|---|
| CANoxide trace CSV | The continuous log and **Save trace...** files. |
| candump log | For example `(1700000000.123456) can0 181#0102`. |
| PEAK `.trc` | Versions 1.0 to 2.1, with `$COLUMNS`. |
| Vector `.asc` | Hex or decimal base, absolute or relative time. |

- The format is found from the content of the file, not from its name.
- Records that are no classic CAN frame (CAN FD frames, error frames,
  status and event lines) are skipped. The status bar gives their count.
- Command line: `canoxide-cli --adapter replay --file <log>`.
