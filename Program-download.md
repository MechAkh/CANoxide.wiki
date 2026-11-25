# Program download

CANoxide downloads a program to a node by CiA 302-3, with the objects
0x1F50, 0x1F51, 0x1F56 and 0x1F57. The wizard stops the program, can clear
it, downloads the file, waits for the flash, starts the program and waits
for the boot-up. Each step is optional and reported.

**Test state:** tested on the simulator only. The simulator has the program
objects. No test on a real device is reported.

> **Warning:** A program download stops the program of the node, and a
> wrong file can leave it without a working program. Never download to a
> machine in operation.

## The wizard

1. Connect, and choose the node.
2. Open the wizard: **File** menu, or **Program download...** in the
   **Network** view. Opening the wizard sends nothing.
3. Check the node and the program number.
4. Click **Browse...** and choose the file. The wizard shows its size and
   its SHA-256.
5. Choose the steps to run.
6. Click **Download program**. It asks first; click **Download** to start.
7. Watch the step list. It shows the progress in bytes. **Cancel** stops
   the download.
8. Click **Close** when it is done.

A failed step stops the sequence. Nothing is tried again.

## The steps

| Step | What it does | Optional |
|---|---|---|
| 1 | Read 0x1F56 (the old program identification). | |
| 2 | Stop: write 0x1F51 = 0. A node that refuses a download while its program runs aborts the download. | yes |
| 3 | Clear: write 0x1F51 = 3. | yes, off by default on the command line |
| 4 | Download the file to 0x1F50. | |
| 5 | Poll 0x1F57 until bit 0 is 0 (time-out 30 s). Skipped when the node has no 0x1F57. | |
| 6 | Check the error code of 0x1F57. | |
| 7 | Start: write 0x1F51 = 1. | yes |
| 8 | Wait for the boot-up message (time-out 10 s). | skipped with step 7 |
| 9 | Read 0x1F56 again. | |

Each step reports the state `ok`, `skipped`, `failed`, `cancelled` or
`not_run`.

0x1F57 is the flash status: bit 0 = in progress, bits 1..7 = error code.

## Command line

`program info` reads 0x1F56 (program identification), 0x1F57 (flash
status) and 0x1F51 (program control) at sub `--program` (default 1).

`program download` sends nothing without `--yes`. Without it, the command
exits with code 2 and gives the plan, the size and the SHA-256 of the file.

```
canoxide-cli program info
canoxide-cli program download --file app.bin
canoxide-cli program download --file app.bin --yes
```

| Option | Meaning |
|---|---|
| `--file f` | The program file. |
| `--program p` | The program number (sub), default 1. |
| `--no-stop` | Skip step 2. |
| `--clear` | Run step 3. |
| `--no-start` | Skip steps 7 and 8. |
| `--mode auto\|segmented\|block` | The SDO transfer of step 4. |
| `--yes` | Run the download. |

A failed step gives exit code 1 (kind `abort` with the abort code, or
`device`), and the report is in `detail`. `crc32` is the CRC-32 of the file;
the simulator reports it as its new program identification.

See [Command line](Command-line) and
[docs/CLI.md](https://github.com/MechAkh/CANoxide/blob/main/docs/CLI.md).
