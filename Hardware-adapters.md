_All sorts of devices and adapters we would like to support. Add information under each section._

### Sonoff (ESP8266 based IOT devices)
[Homepage/store](http://sonoff.itead.cc/en/)

[Flashing own firmware(disable Internet access)](http://blog.nanl.de/2017/05/sonota-flashing-itead-sonoff-devices-via-original-ota-mechanism/)

[Custom Sonoff firmware](https://github.com/arendst/Sonoff-Tasmota)

[Sonoff OTA flasher](https://github.com/mirko/SonOTA)

[SSLsplit used for man-in-the-middleattachs and sniffing SSL traffic](https://www.roe.ch/SSLsplit)

### Voice control
http://www.makeuseof.com/tag/control-android-device-entirely-voice/

[Mycroft](https://mycroft.ai/get-mycroft/)

[Google Voice Kit](https://github.com/google/aiyprojects-raspbian)

[Jarvis](https://github.com/alexylem/jarvis)

### Sonos
[Speak phrases using Sonos](https://github.com/jishi/node-sonos-http-api/blob/master/lib/actions/say.js#L215)

### Voice control
[Jasper.io](http://jasperproject.github.io/)

### MySensors
[MySensors - Arduino based meshnetwork of sensors](https://www.mysensors.org/about/)
[Example videos](https://www.mysensors.org/about/videos)

## NodeMCU
[NodeMCU - Onchip computer with Node.js support and Wifi](http://www.nodemcu.com/index_en.html)
[Buy one](https://www.m.nu/wemos-mini-nodemcu-esp8266-development-board-p-2698.html)

### Dlinkhome
[DSP-W215](https://www.kjell.com/se/sortiment/el-verktyg/smarta-hem/mydlink-home/d-link-wifi-fjarrstrombrytare-for-mydlink-home-p50470)

### Fronius inverters
[Fronius inverters API](http://www.fronius.com/cps/rde/xbcr/SID-0267033C-31942008/fronius_international/42_0410_2012_318486_snapshot.pdf)

[Fronius inverters - push service](http://www.fronius.com/cps/rde/xbcr/SID-0267033C-31942008/fronius_international/42_0410_2152_402156_snapshot.pdf)

### Thread
[Thread homepage](http://threadgroup.org/)

### JenNet-IP
[JenNet-IP](https://www.youtube.com/watch?v=aAovHxG8ui0&feature=player_embedded)

### KNX
[Wikipedia](http://en.wikipedia.org/wiki/KNX_(standard))

[Calimero - Java KNX API](http://calimero.sourceforge.net/)

[KNX@Home 2 - software](http://knxathome.fh-deggendorf.de/wiki-knxathome2/index.php/Main_Page)

[Smartahus.se - Swedish reseller](http://www.smartahus.se/c_122/knx-smartahus/hager.aspx)

***

### Z-Wave
[Kompatibilitetsguide Z-Wave](http://wiki.m.nu/index.php/Kompatibilitetsguide_Z-Wave)

[Z-wave över IP, med hjälp av UZB Bridge controller](https://github.com/zwaveiot/zwaveip-java)

***

### Telldus
[Kom igång guide för API](http://sharepoint.larssiden.se/smart-and-telldus/)

***

### EnOcean
[Wikipedia](http://en.wikipedia.org/wiki/EnOcean)

[EnOcean - Java API](http://www.slideshare.net/pptofpiyu/en-ocean-java-api-istochnikov-chand-1?src=related_normal&rel=7480812)


***

### PLC-bus
[Wikipedia](http://en.wikipedia.org/wiki/PLCBUS)


***

### 1-Wire

[Wikipedia](http://en.wikipedia.org/wiki/1-Wire)

https://github.com/orgua/OneWireHub

[1-wire CAT5 cable example](http://www.dreamgreenhouse.com/designs/automation/1wire/index.php)

[Maxim 1-wire API for Java](http://www.maximintegrated.com/products/ibutton/software/1wire/1wire_api.cfm)

[1-wire lamp control](http://www.edaboard.com/group248-discussion1009.html)

[1-wire examples(swedish)](http://blogg.sundhult.com/1-wirenatverk/)

[1-wire examples #2(swedish)](http://blogg.sundhult.com/1-wirenatverk/1-wirereferens/)

[Guidelines for Reliable Long Line 1-Wire Networks](http://www.maximintegrated.com/en/app-notes/index.mvp/id/148)

[1-wire homeautomation using Raspberry](http://www.astounding.org.uk/ian/raspi-1wire/index.html)

[1-wire compatible chips](http://brain4home.eu/node/1)
 
[UniPi - 1-Wire products](http://unipi.technology/shop/)

Installing owfs on Raspbian:
'
BY THE WAY, why are you compiling yourself? Raspbian packages
of owfs-3.1p1 are available.

Edit (or create) your /etc/apt/preferences to contain:
--------------------------------------------------------------------------
Package: *
Pin: release o=Raspbian,a=stable
Pin-Priority: 500

Package: *
Pin: release o=Raspbian,a=testing
Pin-Priority: 300
--------------------------------------------------------------------------
This is important so you keep stable (Jessie) for all packages but the ones
explicitly taken from testing (Stretch).


Then, add a line
--------------------------------------------------------------------------
deb http://mirrordirector.raspbian.org/raspbian/ testing main contrib non-free rpi
--------------------------------------------------------------------------
to your /etc/apt/sources.list to get access to the Raspbian testing
repository.

Do an

$ sudo apt-get update

to read the package metadata, then check

$ sudo apt-cache policy

whether the testing repo is there with priority 300. Then

$ sudo apt-get update -t testing owserver ow-shell
'
***

### Smart locks

[Lockitron API](https://api.lockitron.com/)

[Dana lock, Z-wave and Bluetooth](http://www.danalock.com/)
***

### Other Homeautomation

[Garden automation](http://myplantlink.com/)


***
### Various stuff

[http://futurlec.com/SMD_Adapters.shtml](SMD-Adapters)

[fritzing - model Arduino projects, schematics and PCB](http://fritzing.org/download/)

[RXTX - Java library for communicating with serialports](https://github.com/rxtx/rxtx)

[Java Simple Serial Connector](https://github.com/scream3r/java-simple-serial-connector)

[USB to serial IC](http://www.ftdichip.com/Products/ICs/FT232R.htm)

[HopeRF RFM12B - wireless transceiver](http://openenergymonitor.org/emon/node/271)

[5v dc/dc converter, nice LM7805 replacer](http://www.tracopower.com/fileadmin/medien/dokumente/pdf/datasheets/tsr1.pdf)

[Easy EDA - Online electric CAD and PCB order](https://easyeda.com/)

[JLC PCB](https://jlcpcb.com/quote)

[TinkerCAD - Online 3D printer CAD](https://www.tinkercad.com/)

[Eagle PCB CAD](http://www.cadsoftusa.com/download-eagle/?language=en)

[KiCAD](http://www.kicad-pcb.org/display/KICAD/KiCad+EDA+Software+Suite)

[PCB-cart - PCB manufacturer](http://www.pcbcart.com/cart.php)

[OSH Park - PCB manufacturer](https://www.oshpark.com/)

[Tayda Electronics-shop components](http://www.taydaelectronics.com/)

[Good advices on the road, when ordering hardware components on the net](http://www.startupbros.com/how-to-avoid-scams-middle-men-and-fraud-on-alibaba/)

[Mailbox sensor](http://borngeek.net/Projects/attiny85-mailbox-sensor)