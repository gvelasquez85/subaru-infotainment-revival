# Subaru Infotainment Revival

A community research project to extend the useful life of the original Harman infotainment system in older Subaru vehicles, without replacing the head unit or relying on CarPlay or Android Auto. This is an independent feasibility study, not an installable product or a Subaru-affiliated project.

## Vision

- Vehicle Monitor: read-only engine and vehicle information.
- Trip Analytics: local trip history and efficiency statistics.
- Off-Road Monitor: useful informational displays, if supported signals are available.
- Navigation Plus: modern navigation integration, subject to documented interfaces and licensing.
- Media and AI Assistant: optional modern services through supported interfaces.
- EyeSight Monitor: only manufacturer-supported, read-only informational data; no interaction with driver assistance controls, and no replacement for factory warnings.

The first milestone is much smaller: display a harmless custom screen through a supported application interface while parked. No such interface has yet been verified.

## Visual evidence and project status

This README is intentionally text-only. No screenshots, mockups, or photographs are included or referenced as evidence. The proposed applications are concepts, not screenshots of working software. No custom application has yet been displayed on the factory head unit. Future images will be added only when the corresponding sanitized files are available in this repository, and will be labeled as either observed factory screens or conceptual designs.

## Reference hardware

2019 Subaru XV / Crosstrek, original 8-inch navigation-equipped Harman head unit. Software: Rel_UA.20.38.70. The Gen3.1 service literature lists the same software version, but regional hardware and binary compatibility remain unverified. Prior research on related units describes QNX and Qt; neither their exact versions nor binary compatibility have been independently established on this unit.

## Research results

| Investigation | Observed result | Limit |
|---|---|---|
| Standard OBD-II | Bluetooth adapter responded to standard read-only Mode 01 requests; engine RPM, speed, coolant temperature, airflow, fuel level and voltage were observed. | Separate adapter, not an infotainment API. ECU identities and proprietary signals remain unverified. |
| Wi-Fi | Head unit joined an owner-controlled access point, received a network lease and reached internet services. | No application deployment interface established. |
| USB | A single-partition FAT32 drive played MP3 files; a previous GPT layout was not usable for media. | Media playback is not application execution. |
| Built-in diagnostics | Factory information screens displayed component versions and vehicle signals, including steering angle and speed. | Internal API contracts are unknown. |

## Architecture and open questions

The factory component inventory suggests separate responsibilities for navigation, vehicle information, connectivity and platform management. Names alone do not establish callable interfaces. We seek documentation for supported extension interfaces, application lifecycle, graphics integration and read-only data access. An external telemetry companion is feasible in principle but is not a substitute for the original-screen milestone.

## Roadmap and decision gates

1. Obtain documentation or an authorized reference software package for offline compatibility research. A package from another Gen3/Gen3.1 variant may help identify shared architecture, but must never be assumed flash-compatible.
2. Establish a documented application deployment mechanism and a validated recovery procedure. Stop if these cannot be established with available resources.
3. Build a minimal harmless graphical demo and validate only in an appropriate environment.
4. Evaluate supported read-only data integration and user-interface constraints.
5. Develop useful applications only after the previous gates are met.

## How to contribute

See the [contribution guide](CONTRIBUTING.md) and [research roadmap](ROADMAP.md).

We welcome owners, embedded developers, and automotive HMI specialists who can identify official developer documentation, authorized firmware sources, historical application integration documentation, or existing lawful projects. Please share public links, general model/year and software version, and non-sensitive findings. We are not seeking exploits, access credentials, security bypasses, or modified update packages. No proprietary binaries are redistributed here.

## Safety and privacy

No firmware has been flashed or downgraded by this project. No safety-critical ECU, EyeSight, steering, braking, or powertrain control is modified. Tests are parked and informational. Do not bypass signature checks, certificate validation, vehicle safeguards, or access controls. Do not post VINs, serial numbers, device IDs, MAC/IP addresses, Wi-Fi names, GPS locations, phone data, raw packet captures, diagnostic archives or account information. Public results are summarized rather than copied from raw logs. This document is a reconstructed research record, not an independently audited transcript or a complete source-code release.

## References

- Subaru of America lists the exact firmware string in its Harman Gen 3.1 release history. The listing documents the software family, with regional applicability still open. [Service bulletin 15-256-19R, Appendix A](https://static.nhtsa.gov/odi/tsbs/2025/MC-11021257-0001.pdf#page=18).
- Subaru official technical information: https://techinfo.subaru.com/
- Subaru map service: https://subaru-maps.com/
- QNX developer documentation: https://www.qnx.com/developers/docs/

## Status

Research only. Native application execution is not demonstrated. No release, installation guide, or verified recovery image exists. Community feedback will determine whether this project has a practical path forward.
