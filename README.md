# System monitor

A bar widget for Omarchy Quattro. The bar shows the processor temperature. Click
it and a panel drops down with processor load, a bar per thread, memory, graphics
use, video memory, the five busiest processes and the temperature readings.

![The system monitor panel open below the bar](preview.png)

## Install

```
omarchy plugin add https://github.com/dotnetemmanuel/omarchy-sysmon --enable
```

The widget appears on the right of the bar. To place it yourself, run
`omarchy plugin enable io.github.dotnetemmanuel.sysmon` with a placement instead.

## Remove

```
omarchy plugin remove io.github.dotnetemmanuel.sysmon
```

That deletes the plugin folder. Nothing else is left behind: the only files it
ever writes are its own sample counters under the runtime directory, and those
are gone on the next reboot.

## Using it

Left-click the bar entry to open or close the panel. Right-click it to open
btop instead, which focuses an already running btop rather than starting a
second one. With the panel open, `r` refreshes immediately, the arrow keys
scroll, `Tab` moves to the next bar panel and `Esc` closes it.

Hovering a thread bar names that thread and its load. Process percentages use
the same convention as top and btop, where 100% means one thread fully used, so
a program spread over four threads can read 400%.

Anything the machine cannot report is drawn as `--` rather than as a zero.

## What it can read

Load, the per-thread bars, memory and the busiest processes come from `/proc`
and work on any machine.

The temperature and fan readings are found by sensor name, so they only appear
on hardware that presents those names:

| Reading | Comes from | Covers |
| --- | --- | --- |
| Processor temperature | `k10temp` | AMD Ryzen |
| Graphics temperature, load, video memory | `amdgpu` | AMD graphics |
| Disk temperature | `nvme` | NVMe drives |
| Fan speed | `thinkpad` | ThinkPads |

On other hardware, an Intel processor or an Nvidia card for instance, those
readings stay at `--`. **The bar entry itself is the processor temperature, so
on a machine without `k10temp` the bar shows `--` until you open the panel.** If
you want your own hardware covered, open an issue saying what `sensors` prints
and I will add it.

## Requirements

Omarchy Quattro, and btop if you want the right-click shortcut. Everything else
is bash and awk, already on any Omarchy install. The plugin reads only sysfs and
`/proc`, needs no privileges, and makes no network connections.

## License

MIT. See [LICENSE](LICENSE).
