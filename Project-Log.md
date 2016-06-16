## OpenAPS Project Log

### June 15

* Paradigm pump info
```
pi@openaps-lp:~/openaps-lp-01 $ openaps use paradigm settings
{
  "low_reservoir_warn_point": 30, 
  "keypad_lock_status": 0, 
  "maxBasal": 1.5, 
  "temp_basal": {
    "percent": 100, 
    "type": "Percent"
  }, 
  "low_reservoir_warn_type": 0, 
  "insulinConcentration": 50, 
  "audio_bolus_enable": true, 
  "variable_bolus_enable": true, 
  "alarm": {
    "volume": -1, 
    "mode": 1
  }, 
  "rf_enable": false, 
  "auto_off_duration_hrs": 24, 
  "block_enable": false, 
  "timeformat": 60, 
  "insulin_action_curve": 4, 
  "audio_bolus_size": 0.1, 
  "selected_pattern": 0, 
  "patterns_enabled": false, 
  "maxBolus": 8.0, 
  "paradigm_enabled": 1
}
```

* CareLink info
```
pi@openaps-lp:~/openaps-lp-01 $ mm-stick udev-info
P: /devices/platform/soc/3f980000.usb/usb1/1-1/1-1.2/1-1.2:1.0/ttyUSB0/tty/ttyUSB0
N: ttyUSB0
S: serial/by-id/usb-0a21_8001-if00-port0
S: serial/by-path/platform-3f980000.usb-usb-0:1.2:1.0-port0
S: ttyUSB.Carelink0
E: DEVLINKS=/dev/serial/by-id/usb-0a21_8001-if00-port0 /dev/serial/by-path/platform-3f980000.usb-usb-0:1.2:1.0-port0 /dev/ttyUSB.Carelink0
E: DEVNAME=/dev/ttyUSB0
E: DEVPATH=/devices/platform/soc/3f980000.usb/usb1/1-1/1-1.2/1-1.2:1.0/ttyUSB0/tty/ttyUSB0
E: ID_BUS=usb
E: ID_MM_DEVICE_IGNORE=1
E: ID_MODEL=8001
E: ID_MODEL_ENC=8001
E: ID_MODEL_FROM_DATABASE=MMT-7305WW [Medtronic Minimed CareLink]
E: ID_MODEL_ID=8001
E: ID_MTP_DEVICE_IGNORE=1
E: ID_PATH=platform-3f980000.usb-usb-0:1.2:1.0
E: ID_PATH_TAG=platform-3f980000_usb-usb-0_1_2_1_0
E: ID_REVISION=0110
E: ID_SERIAL=0a21_8001
E: ID_TYPE=generic
E: ID_USB_DRIVER=usbserial_generic
E: ID_USB_INTERFACES=:ffffff:
E: ID_USB_INTERFACE_NUM=00
E: ID_VENDOR=0a21
E: ID_VENDOR_ENC=0a21
E: ID_VENDOR_FROM_DATABASE=Medtronic Physio Control Corp.
E: ID_VENDOR_ID=0a21
E: MAJOR=188
E: MINOR=0
E: SUBSYSTEM=tty
E: TAGS=:systemd:
E: USEC_INITIALIZED=25783
```
* Need to document system so other family members can operate it.

* Discuss with LP: Open Loop Testing Phase: Tips & Lessons Learned
https://github.com/openaps/docs/blob/master/docs/docs/walkthrough/phase-3/Open%20Loop%20Testing%20Phase:%20Tips%20&%20Lessons%20Learned



* System date was incorrect
```
pi@openaps-lp:~/openaps-lp-01 $ sudo apt-get install ntpdate
... reboot ...
pi@openaps-lp:~/openaps-lp-01 $ sudo apt-get remove ntpdate
pi@openaps-lp:~/openaps-lp-01 $ sudo apt-get autoremove
pi@openaps-lp:~/openaps-lp-01 $ sudo dpkg-reconfigure ntp
update-rc.d: warning: start and stop actions are no longer supported; falling back to defaults
... reboot ...
pi@openaps-lp:~ $ date
Wed 15 Jun 12:26:53 PDT 2016
```

* add report
```
pi@openaps-lp:~/openaps-lp-01 $ openaps report add last_four_pump_hours.json JSON paradigm iter_pump_hours 4
added paradigm://JSON/iter_pump_hours/last_four_pump_hours.json
```
### June 14

#### To Do
* The reports required to generate upload-status.json should look familiar.
* [script](https://github.com/openaps/oref0/commit/d9951683cef1fd6aefc38d2c76ce9e5a177b9aa2) to setup infrastructure for upload to nightscout 

#### add pump device and pull model number, battery info, etc
```
openaps device add paradigm medtronic 123456

pi@openaps-lp:~/openaps-lp-01 $ openaps use paradigm model
"523"

pi@openaps-lp:~/openaps-lp-01 $ openaps use paradigm read_battery_status
{
  "status": "normal", 
  "voltage": 1.42
}

pi@openaps-lp:~/openaps-lp-01 $ openaps use paradigm scan
"/dev/serial/by-id/usb-0a21_8001-if00-port0"
```

#### add nightscout device
```
pi@openaps-lp:~/openaps-lp-01 $ openaps device add ns-status process --require "clock iob suggested enacted battery reservoir status" ns-status
added process://ns-status/ns-status/

pi@openaps-lp:~/openaps-lp-01 $ openaps report add monitor/upload-status.json JSON ns-status shell monitor/clock-zoned.json monitor/iob.json enact/suggested.json enact/enacted.json monitor/battery.json monitor/reservoir.json monitor/status.json
added ns-status://JSON/shell/monitor/upload-status.json
```

#### initialize openaps
```
pi@openaps-lp:~$ openaps init openaps-lp-01
Initialized empty Git repository in /home/pi/openaps-lp-01/.git/
[master (root-commit) a1de3ec] initializing openaps 0.1.5
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 openaps.ini

pi@openaps-lp:~$ openaps --help
usage: openaps [-h] [-c C C] [-C CONFIG] [--version] [command] ...

  openaps - openaps: a toolkit for DIY artificial pancreas system

positional arguments:
  command
  args

optional arguments:
  -h, --help            show this help message and exit
  -c C C
  -C CONFIG, --config CONFIG
  --version             show program's version number and exit

  Utilities for developing an artificial pancreas system.
  openaps helps you manage and structure reports for various devices.

       .-. .,-.  .-. .--. .-.  .,-. .--.
      (   )|   )(.-' |  |(   ) |   )`--.
       `-' |`-'  `--''  `-`-'`-|`-' `--'
           |                   |        
           '                   '        
Common workflows:

Getting started:

openaps init <name>    - create a new instance of openaps
openaps init myopenaps - this creates an instance of openaps in a new
                         directory, called myopenaps

cd myopenaps - change directory to root of new repo

A valid instance of openaps is a git repo with a file called
openaps.ini present.

openaps will track configuration and some status information inside of
openaps.ini.  If you already have a git repo which you would like to
become a valid openaps environent, in the root of your repo, run:

    touch openaps.ini
    git add openaps.ini
    git commit -avm 'init openaps'

Now, wth a valid openaps environment, you can register devices for
use.  A device is implemented by a vendor.  openaps [will] provide a
modular, language and process independent environment for creating
vendors and devices, but for now the only two are dexcom and
medtronic.

To register devices for use, see:
  openaps device -h
  openaps device add <name> <vendor> [opts...]
  eg:
  # register a medtronic device named pump
  openaps device add pump medtronic 665455
  # register a dexcom device named cgm
  openaps device add cgm dexcom

Now that devices are known, and we have a variety of commands
available.  We can explore how to produce reports by using devices
with the openaps use command:

    openaps use <device-name> <use-name> [opts]

openaps use commands can only be used after devices have been added to
the openaps.ini config using openaps device add.
Eg:
    openaps use pump -h        - show available commands for the
                                 device known as "pump"
    openaps use pump iter_pump - get last 100 pump history records
                                 from the device called pump
    openaps use cgm -h         - show available commands for the
                                 device known as "cgm"
    openaps use cgm glucose

After experimenting with openaps use commands, users can save reports
using the openaps report commands.
openaps report commands map openaps use commands to filenames:

    openaps report add <report-name> <report-formatter> <device> <use> [opts]

    # add a report, saved in a file called pump-history.json, which is
    # JSON format, from device pump using use iter_pump.
    openaps report add pump-history.json JSON pump iter_pump

    # add a report, saved in a file called glucose.json, which is
    # JSON format, from device cgm using use glucose.
    openaps report add glucose.json JSON cgm glucose

    # invoke the report to create glucose.json
    openaps report invoke glucose.json

    # invoke the report to create pump-history.json
    openaps report invoke pump-history.json

  All commands support tab completion, and -h help options to help
  explore the live help system.
```

#### added nightscout env
ENABLE ++ openaps pump
DEVICESTATUS_ADVANCED
PUMP_FIELDS
NIGHTSCOUT_HOST=https://nightscout-lp.herokuapp.com; export NIGHTSCOUT_HOST
API_SECRET=<...>; export API_SECRET

#### openaps !!!
```
curl -s https://raw.githubusercontent.com/openaps/docs/master/scripts/quick-packages.sh | bash -
...
openaps installed
openaps 0.1.5
```

#### update raspbian
```
sudo apt-get update && sudo apt-get -y upgrade
...
E: Unable to fetch some archives, maybe run apt-get update or try with --fix-missing?
```
second attempt did not return any errors.
```
sudo apt-get update && sudo apt-get -y upgrade
```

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

#### device configuration
* updated RPi password for user pi
* RPi device hostname: openaps-lp
* Raspbian Jessie 8.0
* `ssh pi@openaps-lp.local`
* wifi ssids configured: home, coworking, & nexus 5
* bluetooth low energy. Connection attempted with nexus 5. Need to test again.
```
pi@openaps-lp:~ $ sudo bluetoothctl
[bluetooth]# power on
No default controller available
[bluetooth]# discoverable on
No default controller available
[bluetooth]# agent on
Agent registered
[bluetooth]# default-agent
Default agent request successful
[bluetooth]# 
[bluetooth]# exit
Agent unregistered
```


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