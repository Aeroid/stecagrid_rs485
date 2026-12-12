# CLAUDE.md — stecagrid_rs485

Tools to read out, control and integrate StecaGrid 3600 solar inverters via RS485
(firmware from 2013). Fork of `klaute/stecagrid_rs485`, actively developed here. See `README.md`
for user-facing documentation.

> **Maintenance:** This file is the shared, public project context (architecture, commands,
> conventions). Personal environment notes, open TODOs and operational gotchas belong in
> `CLAUDE.local.md`, session history in `LOG.md`; both are gitignored and must never be committed.

---

## Components

- `steca_mqtt.py`: MQTT bridge service. Polls one or more inverters on the RS485 bus, publishes
  live metrics, Home Assistant MQTT autodiscovery, per-inverter power-limit setpoints via MQTT.
- `StecaRS485protocol.py`, `steca_crc.py`: protocol implementation with CRC1 + CRC2.
- `steca_setpoint.py`: power-limit setpoint control.
- `steca_sniffer.py`: passive RS485 sniffer for bus analysis.
- `steca_fake_inverter.py`: experimental inverter emulator (answers SEM requests with recorded
  frames); hard-coded port and ID, early 2024 code, not maintained.
- `StecaGridController.py`: CLI to read/write data; `--discover` / `--full-scan` to find inverters, then query by `--id`.
- `Steca3600_dsmr.py`: legacy read-out script, not actively maintained; use `steca_mqtt.py` instead.
- `config.yaml`: broker settings and one `inverters:` section per RS485 address.

## Conventions

- Python 3, no build step. Keep `README.md` in sync with behaviour changes (setpoints, config keys).
- `config.yaml` in the repo is an example with **placeholder credentials**. Never commit real
  passwords or tokens.
- Changes that write setpoints to an inverter have real-world effect: document defaults and
  safety behaviour in the README.
- GitHub workflow `.github/workflows/claude.yml` runs Claude Code on issues and PRs; it reads this file.
