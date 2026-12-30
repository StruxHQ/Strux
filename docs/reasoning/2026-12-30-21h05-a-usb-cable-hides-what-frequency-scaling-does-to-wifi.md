---
id: 2026-12-30-21h05
date: 2026-12-30
time: "21:05"
title: A USB cable hides what frequency scaling does to Wi-Fi
builds-on: 2026-09-09-15h40
supersedes: 2026-09-02-15h53
---

**Before:** frequency scaling was priced at "a few microseconds of extra interrupt
latency" and was on for every fork. The floor was taken to be 80 MHz whenever the radio is
up, because Wi-Fi holds an APB lock.

**What changed it:** two forks measured otherwise. DPS50xx went from 45 % to 0 % ICMP loss
by turning it off, and a C3 SuperMini that never got a DHCP answer had an address in 1.6 s
(#59). A third fork, Unimat, then reported Wi-Fi that works with the USB cable in and fails
on a 5 V supply. That reads as a power problem, and IDF has a reason why it need not be:
while the C3's USB Serial/JTAG sees a host's SOF packets it is registered as a consumer of
the PLL (`usb_serial_jtag_connection_monitor.c`), and `rtc_clk.c` leaves the PLL running
when the CPU drops to the crystal. Without a host, the PLL is switched off on each drop and
has to be started and calibrated again on each rise.

The first half is measured. The USB half is read from the source and fits the report; it
has not been measured in isolation.

**Now:** the CPU runs at full clock, and a build with `CONFIG_PM_ENABLE` is refused rather
than advised against, because a generated `sdkconfig` keeps the old value after the default
is gone. Whoever turns it on for a battery measures packet loss with no USB cable attached:
a bench measurement over USB measures the one case that is protected.
