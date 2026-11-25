# Drive CiA 402

The **Drive (CiA 402)** view reads the state and the values of a CiA 402
drive, sends the state machine commands, and writes the mode and the
targets.

**Test state:** tested on the simulator only. The simulator has a CiA 402
axis. No test on a real drive is reported.

> **Warning:** The Drive view can make a motor move. The commands that can
> move the drive stay locked until you confirm that it can move safely.
> Check the drive and the machine yourself before you tick the box.

## Open the view

The view is closed by default. Open **Drive (CiA 402)** from the **View**
menu. It works on the active node.

When you are not connected, the commands are disabled. In listen-only mode
every command is disabled.

## Values and states

Tick **Poll** and set the poll period (ms). The view then reads these
objects by SDO in each period:

| Object | Value |
|---|---|
| 0x6041 | Statusword |
| 0x6061 | Mode (display) |
| 0x6064 | Position |
| 0x606C | Velocity |
| 0x6077 | Torque |
| 0x603F | Error code |

An object that the drive does not have shows n/a.

The state chips show the state of the drive: **Not ready to switch on**,
**Switch on disabled**, **Ready to switch on**, **Switched on**,
**Operation enabled**, **Quick stop active**, **Fault reaction active**,
**Fault**. Under the values, the view shows the status bits.

## Commands

| Command | Controlword (0x6040) | Enabled |
|---|---|---|
| **Quick stop** | 0x02 | always, while connected |
| **Disable voltage** | 0x00 | always, while connected |
| **Shutdown** | 0x06 | when the state allows it |
| **Switch on** | 0x07 | when the state allows it |
| **Disable operation** | 0x07 | when the state allows it |
| **Fault reset** | 0x80, then 0x00 | when the state allows it |
| **Enable operation** | 0x0F | only in the **Motion (danger)** group, unlocked |

A command that the state does not allow is disabled ("Not allowed in this
state (poll first)").

**Mode of operation (6060):** choose the mode and click **Write mode**. When
the state is **Operation enabled**, **Write mode** needs the tick of the
motion group first.

## The Motion (danger) group

The group holds the commands that can make the drive move:

- **Enable operation**;
- **Write 0x60FF** (target velocity);
- **Write 0x607A** (target position);
- **Write 0x6071** (target torque).

They are locked until you tick "I have checked that the drive can move
safely".

- The tick is not saved.
- The tick is cleared on disconnect and on a node change.

## Command line

```
canoxide-cli drive status
canoxide-cli drive command shutdown
canoxide-cli drive command enable --yes
```

- `drive status` reads 0x6041, 0x6061, 0x6064, 0x606C, 0x6077 and 0x603F.
  An object that the drive does not have is listed in `na`. `allowed` lists
  the commands that the state machine accepts in the current state.
- `drive command <command>` writes the controlword and reads the state
  after it. The commands: `shutdown`, `switch-on`, `enable`,
  `disable-voltage`, `quick-stop`, `disable-operation`, `fault-reset`.
- `enable` (Enable operation) can make the drive move. Without `--yes` it
  exits with code 2 and sends nothing.
- The command-line tool does not check that a command is allowed; the drive
  decides.
- Each command is a separate session. Use `shell` for a sequence on the
  simulator.
