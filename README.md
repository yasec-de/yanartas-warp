Yanartas "warp" Pillowbox Payload
=================================

This repository contains *warp*, a payload for a [Yanartas Pillowbox](https://ashen.yasec.de/yanartas-pillowbox) mesh
that integrates a [Raspberry Pi Compute Module
5](https://pip-assets.raspberrypi.com/categories/944-raspberry-pi-compute-module-5/documents/RP-008180-DS-7-cm5-datasheet.pdf)
with an advanced mesh monitoring circuit based on [Time-Domain
Reflectometry](https://en.wikipedia.org/wiki/Time-domain_reflectometer). The assembly consists of two boards, named
`power` and `sensing`. The `power` board, which can be found in the `power` directory, contains the DC/DC power supply,
power line filtering, and carries the payload Raspberry Pi CM5. The `sensing` board contains the full TDR-based mesh
monitoring frontend including a chonky microcontroller that runs `ashen-firmware`.

> [!IMPORTANT]
> This hardware is work in progress. As of late November, boards are on the way, and firmware does not exist yet.

License
-------

© 2026 Dr.-Ing. Jan Sebastian 'jaseg' Götte

This project is licensed [CERN-OHL-S v2`](https://ohwr.org/cern_ohl_s_v2.txt).

LLM/AI Policy
-------------

LLMs use is only accepted in this project for research, formatting or review tasks. See
[`llm-policy.md`](./llm-policy.md) for details.
