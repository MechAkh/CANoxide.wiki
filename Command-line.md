# Command line

`canoxide-cli.exe` (`canoxide-cli` on Linux) is a command-line CANopen master for scripts and AI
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
  `kvaser` or `slcan` (on Linux: `socketcan` or `slcan`), every command
  runs against the built-in simulated node.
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
| `--bitrate 10k..1M` | The bit rate. With `socketcan` this program never changes the interface: without `--bitrate` it uses the bit rate of the interface; a `--bitrate` that differs from the bit rate of a `can` interface is a usage error (exit code 2). No effect with `vcan`. |
| `--node 1..127` | The node. |
| `--eds file` | The EDS of the node. |
| `--listen-only` | Refuse every command that transmits. |
| `--timeout ms` | The SDO time-out. |
| `--file log`, `--speed max\|factor` | The log file and the speed of a replay. |
| `--data-dir dir` | The GUI data folder. |
| `--device name` | Node-ID, EDS and bit rate from this device of the library (with `--data-dir`). |
| `--text` | Tables and `key: value` lines instead of JSON. |

On Linux, `--adapter` is `sim|socketcan|slcan|replay`. `--channel` is the
interface name (`can0`, `vcan0`) for `socketcan`, or `host:port` for
`slcan`; neither has a default. `--adapter pcan`, `canfox` or `kvaser` and a
COM port give a usage error. See [Adapters](Adapters#socketcan-linux).

## Command groups

| Group | Commands |
|---|---|
| info | `help [--json]`, `version`, `adapters` |
| EDS files | `eds info`, `eds objects`, `eds pdos` |
| DBC files | `dbc info` |
| J1939 | `j1939 decode-id <id>`: splits a 29-bit ID, no bus (since 0.6.0) |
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

## Extended IDs and J1939

Since 0.6.0. A standard (11-bit) and an extended (29-bit) frame with the
same number are two different messages.

| Item | What it does |
|---|---|
| ID of `send` and `monitor --id` | Hex, `0x` optional. A value above `7FF`, 8 digits (`00000123`) or a trailing `x` (`123x`) is extended. More than 29 bits is a usage error. `send 0x800` sends an extended frame (before 0.6.0: an error). `send --ext` still works. |
| `monitor --id lo-hi` | Keeps the two formats apart: every standard ID sorts before every extended ID. `--id 180-1FF` holds standard frames only, `--id 18FEF100-18FEF1FF` extended frames only, `--id 0-1FFFFFFF` every frame. |
| ID in the output | `0x` and 3 hex digits for a standard ID, 8 for an extended ID, with the flag `ext`. |
| `j1939` object of `monitor` | Each J1939 frame gets the field `j1939` with `pgn`, `name`, `priority`, `sa` and `da`, and the class `j1939`. |
| `monitor --ext-raw` | Decodes the 29-bit frames as raw frames (type `Ext`) instead of J1939. |
| `j1939 decode-id <id>` | Splits a 29-bit ID into PGN, name, priority, source and destination address. No bus. |

```
> canoxide-cli send 18FEF100 "01 02"
{"command":"send","data":"01 02","dlc":2,"ext":true,"id":"0x18FEF100","ok":true,"period_ms":null,"rtr":false,"sent":1}
```

The J1939 decoder only receives. See [J1939](J1939).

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

On Linux, with SocketCAN:

```
canoxide-cli --adapter socketcan adapters
canoxide-cli --adapter socketcan --channel can0 --listen-only monitor --duration 10
```

`adapters` also shows the kind, the bit rate and the listen-only mode of
each interface (`null` when unknown, and for `vcan`). This program never
changes an interface and never asks for a password. With `--listen-only`
it sends nothing, but the controller still acknowledges frames unless the
interface itself is in listen-only mode (see
[Adapters](Adapters#socketcan-linux)).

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
`canfox`, `kvaser`, `slcan`; on Linux `socketcan` or `slcan`) and `--channel`, `--bitrate`, `--node` only
when the script is right.
