# Hardware

[Hi-Link](http://www.hlktech.com/) HLK-SW16 16-channel relay with Ethernet and WiFi interface

# Protocol
Relays are controlled via proprietary UDP protocol on port 8080. There is no authentication at all.

# Prerequisites

Can be run on most Linux installations. Was tested on Raspberry Pi running Raspbian
* MySQL (or MariaDB, Percona)
* Webserver (tested with Apache 2.4)
* PHP
* Cron
* Python >2.7

#Installation

make git clone to the web root directory of the webserver, or a subdirectory (not tested)
