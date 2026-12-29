# Reference observations and limitations

[Home](../README.md)

This is the anonymized record of a single reference build. It is not a continuous telemetry log, an electrical certification, or proof that the newly adapted public instructions run on every tulip. No personal addresses, serial numbers, exact timestamps or device-specific boot images are included.

| Test | Result |
| --- | --- |
| Temporary Linux on microSD | Root and boot observed on the card; SSH over USB and then Wi-Fi |
| Internal Nura installation | Native eMMC root and Docker/HA; ext4 grew to about 49.3 GiB |
| Ordinary charger + host, no Sonoff | ~0.90 A USB input, ~0.73 A battery charge at 98%, ~29.8°C |
| Sink-only host, external power off | Multimeter indicated 0 V; not evidence of no brief transient |
| Initial Y experiment with SR240, Samsung adapter | ~4.61 V meter under phone load, ~0.20 A phone input; near-zero charge |
| Initial Y experiment with SR240, Xiaomi adapter | 5.19 V open, ~4.62 V loaded at meter, ~4.53 V at phone; ~0.295 A phone input |
| HA + Sonoff, stabilized | Six samples, average ~+86 mA into battery; charge indicator 96 to 97%, ~28.8°C |
| Later addition of two lights | Both tested; battery indicated 100%, +62.5 mA, 29.8°C; USB input snapshot ~1.26 W (not wall power) |
| Next day | Up to ~20.5 h continuous phone uptime; 100% indication, ~30–30.5°C; small negative current while Full |
| Restart with delayed external power | Guarded host service and HA start worked without manual USB/container start; ZHA present |
| Short external source interruption | Adapter re-enumerated; two lamps' brightness commands worked again |
| Interruption of source and two lamps | Lamps recovered previous power-on state and later actual HA control |
| Source and Wi-Fi interruption | USB reappeared, Wi-Fi rejoined automatically and two lamps responded; no manual restart/pairing |

Measured intervals from USB disconnect to CP210x attach were 21, 31 and 41 s respectively, **including** the intentional power-off interval; exact time from power restoration to first successful HA command was not recorded. Wi-Fi interruption in the last test lasted about 2 min 32 s. HTTP 200 was verified later. A brightness action, rather than a lamp lighting at restored power, established control. The original boot startup was one-shot, not a continuously running watchdog.

## Follow-up observation: 2026-12-28–29

The owner removed the added SR240 diode from the reference cable; the sink-only Linux kernel remained unchanged. Before removal, the battery had fallen from 97% to 69% while charging input was restricted to about 150 mA. After removal, the Y output measured 5.10 V unloaded and 4.84 V with the phone. Phone telemetry with Sonoff and HA running reported about 4.67 V input, 483 mA input current, 500 mA limit, +329 mA battery current, 88% and 28°C. The battery reached 100% and later Full; near-zero battery current was reported after charge termination. HA remained reachable and Sonoff was detected.

On the following day, a short charger interruption resulted in the phone operating from its battery, Sonoff disappearing and later being detected again, while HA stayed reachable. This confirms software-visible detection and recovery of power/USB presence; it does not by itself establish lamp control, physical reverse-current isolation or charging resumption after a natural drop below Full. See [the updated power notes](kernel-and-power.md#2026-12-28-update-reference-cable-without-sr240).

## Not established

- Cold restart after complete phone battery exhaustion; very long outages; crash-loop/USB edge cases.
- Unattended battery/electrical safety, actual battery health, long-term heat or wall power consumption under real loads; firmware/bootloader VBUS behavior and reverse-current isolation with the SR240 removed; natural resumption of charging after extended Full status.
- Support on other phones, other boot versions, different device-tree layouts or incompatible modules.
- Fresh rebuild/repack/boot from this public draft on a different device. Parameterized public startup files are not the exact deployed wiring/container configuration; the original host guard is retained and other settings require verification.
- Complete off-device HA+ZHA restore of the current production setup. Backups and keys are intentionally not included.
- A public automated install that can safely determine another device's storage layout, recovery images and boot header.

A proper acceptance report includes the actual observed device identifiers privately, a verified backup, SHA-256 of your generated artifacts, live DT/role checks, real device response and reproducible time measurements. For the public report, redact private network and device details.

## Power telemetry note

When the PM660 driver shows Full, input voltage and current can be returned as zero without hardware sampling. See [the tested driver code](https://github.com/sdm660-mainline/linux/blob/v7.2.15-sdm660/drivers/power/supply/qcom_smbx.c#L586-L602). Treat this as unavailable in a dashboard. A battery current sample alone cannot indicate lifetime energy balance. Maintain the charger protections and measure separately.
