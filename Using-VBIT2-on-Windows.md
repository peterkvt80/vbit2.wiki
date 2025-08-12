VBIT2 was primarily intended for use on a Raspberry Pi to generate a t42 packet stream for [raspi-teletext](https://github.com/ali1234/raspi-teletext), however it can be used in any application where a live packet stream is required.

VBIT2 can be compiled for Microsoft Windows using [msys2](https://www.msys2.org/), and binary releases [are provided](https://github.com/peterkvt80/vbit2/releases).

Running the `vbit2.exe` binary on its own will simply print an error to the console and exit. You must provide a directory of _.tti_ [[page files]] such as [Teefax](http://teastop.plus.com/svn/teletext/) and tell VBIT2 where to find it using the `--dir` command line argument. If no directory argument is given VBIT2 will attempt to look for a directory named `pages` in the current working directory.

VBIT2 will look in the pages directory for a file named `vbit.conf`. This enables the setting of various configuration options for the generated teletext service. (see [[Manual configuration]])

Once invoked with a valid page directory VBIT2 will begin outputting teletext packets to the console. This output can be piped into some other program that consumes t42 packets. It should attempt to read `42×n×50` bytes per second, where `n` is the number of lines per field set in the `vbit.conf` file (default 16).

Alternatively console output can be disabled with `--format none` and the integrated tcp packet server enabled with `--packetserver 19761` (or other port as desired) for use with appropriate client software.