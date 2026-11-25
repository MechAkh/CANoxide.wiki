# Command line

`canoxide-cli.exe` is a command-line CANopen master for scripts and AI
agents. It uses the same library as the GUI: the same SDO client, PDO
planner, DCF and LSS code, and the same simulator. Every result is one JSON
object, every error has a kind and an exit code, and the full command table
is machine-readable.

The full reference is
[docs/CLI.md](https://github.com/MechAkh/CANoxide/blob/main/docs/CLI.md) in
the repository. This page gives an overview.

```
canoxide-cli [global options] <command> [arguments] [options]
```

Start here:

```
canoxide-cli help            # usage text
canoxide-cli help --json     # the full schema: commands, options, "sends", outputs, exit codes
canoxide-cli help sdo write  # one command
```

Options may stand anywhere on the line, as `--name value` or
`--name=value`. Indexes and CAN identifiers are hex (the `0x` prefix is
optional); sub-indexes and other numbers are decimal or `0x` hex.

## Safety in short

- **The simulator is the default.** Without `--adapter pcan`, `canfox`,
  `kvaser` or `slcan`, every command runs against the built-in simulated
  node.
- **`--listen-only` refuses every sending command** with exit code 2 and
  kind `listen_only`, before the adapter is opened. Even an SDO read sends
  a request frame.
- **`--yes`** is needed for `program download` and `drive command enable`.
  Without it they send nothing and say what they would do.
- `pdo set` and `pdo map` run the PDO check first and stop on an error
  unless `--force` is given.
- `monitor` and `watch` need `--duration` or `--count` (a replay ends with
  its log file).
- No state between commands unless you give `--data-dir`. Use `shell` for
  several steps.

## Global options

| Option | Meaning |
|---|---|
| `--adapter sim\|pcan\|canfox\|kvaser\|slcan\|replay` | The adapter. Default: `sim`. |
| `--channel` | `usb1`..`usb8` (PCAN), a net number (CANfox, default 105), a channel number (Kvaser, default 0), or `COM<n>` / `host:port` (SLCAN, no default). |
| `--bitrate 10k..1M` | The bit rate. |
| `--node 1..127` | The node. |
| `--eds file` | The EDS of the node. |
| `--listen-only` | Refuse every command that transmits. |
| `--timeout ms` | The SDO time-out. |
| `--file log`, `--speed max\|factor` | The log file and the speed of a replay. |
| `--data-dir dir` | The GUI data folder. |
| `--device name` | Node-ID, EDS and bit rate from this device of the library (with `--data-dir`). |
| `--text` | Tables and `key: value` lines instead of JSON. |

## Command groups

| Group | Commands |
|---|---|
| info | `help [--json]`, `version`, `adapters` |
| EDS files | `eds info`, `eds objects`, `eds pdos` |
| DBC files | `dbc info` |
| network | `scan`, `info`, `nmt`, `sync`, `send`, `monitor`, `heartbeat set` |
| objects | `sdo read`, `sdo write`, `od dump`, `watch` |
| PDOs | `pdo read`, `pdo enable`, `pdo disable`, `pdo set`, `pdo map` |
| LSS | the `lss` commands (switch, inquire, set node-ID, bit timing, store, fastscan, identify) |
| DCF | `dcf save`, `dcf restore`, `dcf compare` |
| EDS check | `check` (JUnit XML for CI) |
| emergencies | `emcy history`, `emcy clear` |
| parameters | `store`, `restore-defaults` |
| program download (CiA 302-3) | `program info`, `program download` |
| drive (CiA 402) | `drive status`, `drive command` |
| scripting | `shell [--script file]` |

## Output and exit codes

Output is JSON: one line per result. `monitor`, `watch` and `shell` write
JSON Lines.

| Code | Meaning |
|---|---|
| 0 | ok |
| 1 | device or protocol error |
| 2 | usage error (also `listen_only` and `pdo_check`) |
| 3 | adapter or driver error |

## Examples

All output on this page comes from the simulator.

### Find the nodes

```
> canoxide-cli scan --to 5
{"command":"scan","errors":[],"found":1,"from":1,"nodes":[{"device_type":"0x00000191","node":1}],"ok":true,"to":5}
```

### Read an object

```
canoxide-cli sdo read 0x1018:1
```

The result has `value` (typed), the display forms `hex`, `decimal` and
`string`, and `raw` (the bytes).

### Watch a live bus without sending

```
canoxide-cli adapters --adapter pcan
canoxide-cli --adapter pcan --listen-only monitor --duration 10
```

The first line lists the channels and opens none. The second line watches
the bus for 10 s and sends nothing.

### A multi-step script in one session

`steps.txt`:

```
# set a value, start the node and watch the value in TPDO2
sdo write 0x2002 33
nmt start
watch pdo:0x2002:0 --count 2
nmt stop
exit
```

```
canoxide-cli shell --script steps.txt
```

The shell keeps one adapter open, and the simulator keeps its state.

## Develop against the simulator first

Develop every script against the simulator. Add `--adapter pcan` (or
`canfox`, `kvaser`, `slcan`) and `--channel`, `--bitrate`, `--node` only
when the script is right.
