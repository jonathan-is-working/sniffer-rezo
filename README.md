<div align="center">

# 📡 sniffer_rezo

**See what goes through your network, straight from a tiny C daemon.**

[![Platform: Linux](https://img.shields.io/badge/platform-Linux-informational)](#build)

`sniffer_rezo` is a network packet sniffer that runs in the background on Linux and writes each captured packet to a log file.

![Log file open in an editor, listing timestamps, source and destination IP, protocol and packet size](assets/screenshots/banner_1.png)

</div>

This project was created as a small exercise to learn how to use `fork()`, raw sockets, and how to daemonize a process in C.

It needs root to open its raw socket; use it only on networks you are allowed to inspect.

## Features

- **Start it and walk away.** It forks twice, detaches from the terminal and logs to `/var/log/sniffer_rezo.log`.
- **Read each packet at a glance.** Timestamp, source and destination IP, TCP or UDP ports, protocol (TCP, UDP, ICMP) and size.
- **Run it as a service.** A systemd unit, `sniffer_rezo.service`, is included.

## Build

You need Git and GCC.

```sh
git clone https://github.com/jonathan-is-working/sniffer-rezo.git
cd sniffer-rezo
gcc -o sniffer_rezo sniffer_rezo.c
```

## Run

```sh
sudo ./sniffer_rezo
```

The command returns right away. Follow the log, then stop the daemon:

```sh
sudo tail -f /var/log/sniffer_rezo.log
```

```sh
sudo pkill -TERM -x sniffer_rezo
```

The log is buffered, so lines arrive in blocks.

## Run as a systemd service

```sh
sudo install -m 755 sniffer_rezo /usr/local/sbin/sniffer_rezo
sudo install -m 644 sniffer_rezo.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl start sniffer_rezo
```

Stop it with `sudo systemctl stop sniffer_rezo`.

## Limits

- Every captured frame is read as IPv4, so other traffic such as ARP or IPv6 shows up with meaningless addresses.
- Only `SIGTERM` stops it cleanly. `SIGUSR1` and `SIGUSR2` have handler code but it is not registered, so they just kill the process.
- The log grows without rotation. If the program creates it, any local user can read and write it: restrict it with `sudo chmod 600 /var/log/sniffer_rezo.log`.
