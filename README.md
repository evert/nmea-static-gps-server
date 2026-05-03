# NMEA static GPS coordinates emitter

[NMEA][1] is a standard for marine electronics. It can also be used to transmit
GPS coodinates on a local network.

This project's only purpose is to emit static GPS coordinates on the local network,
so that applications that support this standard can get highly accurate coorindates
if they are in the same network. You could for instance run this on your homelab
server.

## Requirements

* Python 3
* zeroconf module


## Supported software

Geoclue is a D-Bus geoinformation service for Linux that provides location
data to applications.

On fedora you can see what it emits with:

```bash
dnf install geoclue2-demos
/usr/libexec/geoclue-2.0/demos/where-am-i 
```

After that you may need to edit `/etc/geoclue/geoclue.conf` and turn on nmea
support:

```ini
[network-nmea]
enabled=true
```




[1]: https://en.wikipedia.org/wiki/NMEA_0183
