## Installing and Setting Up Negotiator

[Negotiator](https://negotiator.readthedocs.io/en/latest/) is a scriptable QEMU guest agent that can use for communication between QEMU host and guest. HTRC Data Capsules uses **Negotiator** during VM mode switching to automatically mount external drives used to persist work performed while in secure mode and results for review.

## Prerequisites

Make sure you have Python 2.7 and [PIP](https://pip.pypa.io/en/stable/) installed in both host and guest.

## Setting Up Guests

Install [negotiator-guest](https://pypi.python.org/pypi/negotiator-guest) package in guest.

```shell
$ sudo pip install negotiator-guest
```

Then you need to configure **negotiator-guest** to start as a daemon during VM startup. Assuming a system with **systemd**,

Install following systemd script to ```/etc/systemd/system```.

```
[Unit]
Description=QEMU Negotiator Guest

[Service]
ExecStart=/usr/local/bin/negotiator-guest --daemon
Type=simple

[Install]
WantedBy=multi-user.target
Alias=negotiator-guest.service
```

Then enable **negotiator-guest.service** by running following command:

```shell
$ sudo systemctl enable negotiator-guest.service
```

After that, you need to install ```fix-securevol-permissions``` script shown below to ```/usr/lib/negotiator/commands```.

```shell
#!/bin/bash -e

# fix-securevol-permissions:
# Make EXT4 formatted secure volume writable for dcuser
udisksctl mount -b /dev/vda
chown -R dcuser:dcuser /media/secure_volume

# fix-release_spool permissions:
# Make EXT4 formatted release_spool writable for dcuser
udisksctl mount -b /dev/vdb
chown -R dcuser:dcuser /media/release_spool
```

After above step, you need to make sure you save the VM image to use for creating Data Capsules following DC VM image save procedure.

## Setting Up Hosts

Install [negotiator-host](https://pypi.python.org/pypi/negotiator-host) package in host.

```
$ sudo pip install negotiator-host
```

Then you can use [negotiator-cli](https://github.com/milinda/negotiator-cli) to communicate with guest VMs.

## TODO

Improve **negotiator-cli** to create a executable during module installation so that Data Capsules scripts doesn't need to refer to negotiator-cli's full path.
 