<div class="sag">
    <th><img alt="GitHub License" src="https://img.shields.io/github/license/suleymangunel/F16-Cockpit-PSC?style=plastic&label=License"></th>
    <th><img alt="Static Badge" src="https://img.shields.io/badge/Language-C-red?style=plastic"></th>
    <th><img alt="Static Badge" src="https://img.shields.io/badge/Platform-UEI&TDK-blue?style=plastic"></th>
    <th><img alt="Static Badge" src="https://img.shields.io/badge/OS-Linux-black?style=plastic"></th>
</div>

# PSC — Power Supply Control

A small command-line tool for the **F-16 FMS cockpit simulator**. It diagnoses the cockpit's IO chassis / power-supply line and resets the **TDK-Lambda power supplies** connected to a **UEI PowerDNA chassis**. It also greatly shortens the preparation time of the simulator's initial "federation" creation.

![PSC showing channels 0, 2 and 5 switched on](docs/images/psc-en-open-channels.png)

> **About the screenshots.** They are real output of `psc_en.c` (the English-text version of `psc.c`), built against a stand-in for the UEI SDK, with no hardware connected. They show the terminal interface only. On a real chassis the same screen is driven by the actual PSU responses.

## How it works

- Talks to a UEI PowerDNA chassis ("cube") over the network. The address is set by `IOM_IPADDR0` in `psc.c` (default `192.168.0.42`).
- Uses the serial layer of the chassis (`DEVN`, default layer 3) with **six channels, CH0 to CH5**, each wired to one power supply. Channels are set up as **RS-232, 9600 baud, 8 data bits, 1 stop bit, no parity**. The code also contains RS-485 configurations.
- Sends each PSU the TDK-Lambda serial commands `ADR 6` (select the unit at address 6) and `OUT 1` / `OUT 0` (output on / off).
- Draws a live status table in the terminal: a filled block under a channel means its output is on.

## Usage

```text
./psc_en /o 0 2 5   # switch outputs ON for channels 0, 2 and 5
./psc_en /c 0 2 5   # switch outputs OFF for channels 0, 2 and 5
./psc_en /r 1 3     # reset channels 1 and 3 (output on, then off)
./psc_en /a         # all channels: output on, then off
./psc_en /h         # help
```

| Option | Meaning |
|---|---|
| `/o <channels>` | Switch the listed channels on |
| `/c <channels>` | Switch the listed channels off |
| `/r <channels>` | Reset the listed channels: on, then off |
| `/a` | Reset all six channels |
| `/h` | Show the built-in help |

Notes:

- Channel numbers start at **0** and are separated by **spaces**.
- Run it as `./psc_en` (or `./psc`) from the folder you built it in.
- Two versions of the same program are included: **`psc_en.c`** has English on-screen messages and help, **`psc.c`** is the original with Turkish text. The logic is the same.

![The built-in help screen](docs/images/psc-en-help.png)

## Requirements

- Linux
- A UEI PowerDNA chassis with a serial layer, reachable on the network
- The **UEI PowerDNA / DAQLib SDK** for Linux. `PDNA.h` only gathers the SDK headers, so the SDK itself has to be installed and linked at build time. See UEI's documentation for the include and library flags that match your SDK version.

## Build

```text
gcc psc_en.c -o psc_en   # English text; use psc.c for the Turkish version. Add the include and library flags from the UEI PowerDNA SDK
```

## Files

| File | Purpose |
|---|---|
| `psc_en.c` | The tool with English on-screen text: argument parsing, chassis connection, PSU commands, terminal UI |
| `psc.c` | The original version with Turkish on-screen text |
| `PDNA.h` | Includes the UEI PowerDNA SDK headers |
| `docs/images/` | Screenshots used in this README |

## License

MIT, see [LICENSE](LICENSE). The UEI SDK is separate software with its own terms.
