## `apt-get update` issue with Buster

Issue: When running `sudo apt-get update` with [Raspbian Buster](https://www.raspberrypi.org/downloads/raspbian/), the following error message is returned:

```bash
$ sudo apt-get update

Get:1 http://raspbian.raspberrypi.org/raspbian buster InRelease [15.0 kB]
Get:2 http://archive.raspberrypi.org/debian buster InRelease [25.1 kB]
Get:3 http://archive.raspberrypi.org/debian buster/main armhf Packages [205 kB]
Reading package lists... Done    
E: Repository 'http://raspbian.raspberrypi.org/raspbian buster InRelease' changed its 'Suite' value from 'testing' to 'stable'
N: This must be accepted explicitly before updates for this repository can be applied. See apt-secure(8) manpage for details.
```

Solution: Pass the `--allow-releaseinfo-change` flag.

```bash
sudo apt-get update --allow-releaseinfo-change
```

Reference: [
[SOLVED] Buster 'apt-get update' issue](https://www.raspberrypi.org/forums/viewtopic.php?t=245073)