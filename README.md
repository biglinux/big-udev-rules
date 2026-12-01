# big-udev-rules

udev rules that let the person logged in at the computer use devices whose
programs talk to them directly over USB, hidraw or a serial port, and that
systemd's own hardware database does not list:

| File | Devices |
|---|---|
| `70-mooltipass.rules` | Mooltipass Mini and Mini BLE |
| `70-avr-programmers.rules` | USBasp, USBtinyISP, AVRISP mkII |
| `70-bitcraze.rules` | Crazyflie 2, Crazyradio |
| `70-adafruit-boards.rules` | Adafruit boards and CircuitPython |
| `70-usb-serial.rules` | Serial ports of USB devices: Arduino, ESP32, 3D printers |

Each rule adds the `uaccess` tag, so systemd-logind grants access to the user of
the active session and takes it back when the session ends. No group or
world-writable mode is involved. The files are numbered below 73 because
`73-seat-late.rules` turns the tag into an ACL, and every rule holds on every
event except `remove`, as systemd 258 and later require.

The package replaces the AUR packages `trezor-udev`, `keepkey-udev`,
`mooltipass-udev`, `usbasp-udev`, `usbtinyisp-udev`, `avrisp-udev`,
`crazyflie-udev`, `crazyradio-udev` and `adafruit-boards-udev`. Trezor and
KeepKey need no rule here: systemd's `70-hardware-wallets.hwdb` already gives
them, Ledger and BitBox to the logged-in user. The AUR's standalone trezord
daemon, which Trezor Suite does not need, runs as its own account and cannot
reach the devices without trezor-udev's group.

## Check

```bash
udevadm verify big-udev-rules/usr/lib/udev/rules.d/*.rules
```

## License

GPL-3.0-or-later.
