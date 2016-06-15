## OpenAPS Project Log

### June 14
#### configured and installed watchdog
```
pi@openaps-lp:~ $ sudo modprobe bcm2708_wdog
pi@openaps-lp:~ $ sudo bash -c 'echo "bcm2708_wdog" >> /etc/modules'
pi@openaps-lp:~ $ cat /etc/modules
# /etc/modules: kernel modules to load at boot time.
#
# This file contains the names of kernel modules that should be loaded
# at boot time, one per line. Lines beginning with "#" are ignored.

i2c-dev
bcm2708_wdog
pi@openaps-lp:~ $ sudo apt-get install watchdog
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following NEW packages will be installed:
  watchdog
0 upgraded, 1 newly installed, 0 to remove and 117 not upgraded.
Need to get 78.1 kB of archives.
After this operation, 179 kB of additional disk space will be used.
Get:1 http://mirrordirector.raspbian.org/raspbian/ jessie/main watchdog armhf 5.14-3 [78.1 kB]
Fetched 78.1 kB in 1s (57.5 kB/s)
Preconfiguring packages ...
Selecting previously unselected package watchdog.
(Reading database ... 130005 files and directories currently installed.)
Preparing to unpack .../watchdog_5.14-3_armhf.deb ...
Unpacking watchdog (5.14-3) ...
Processing triggers for systemd (215-17+deb8u3) ...
Processing triggers for man-db (2.7.0.2-5) ...
Setting up watchdog (5.14-3) ...
/run/udev or .udevdb or .udev presence implies active udev.  Aborting MAKEDEV invocation.
update-rc.d: warning: start and stop actions are no longer supported; falling back to defaults
Processing triggers for systemd (215-17+deb8u3) ...
pi@openaps-lp:~ $ sudo update-rc.d watchdog defaults
pi@openaps-lp:~ $ sudo nano /etc/watchdog.conf
pi@openaps-lp:~ $ sudo service watchdog start
```

* updated RPi password for user pi
* RPi device hostname: openaps-lp
* Raspbian Jessie 8.0
* Need to pull data from nightscout
https://github.com/openaps/docs/blob/master/docs/docs/walkthrough/phase-2/using-openaps-tools.md#pulling-blood-glucose-levels-from-nightscout

* Received pump and carelink
* Created project log (this page)

### June 13 and before
Implemented:
* NightScout on Heroku
* IfThisThenThat SMS messages
* Uptimerobot nightscout ping
* Project goals doc and planning site