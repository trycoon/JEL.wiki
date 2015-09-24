### Installing Java 8
[Installing Java 8 on Raspberry Pi](http://www.adafruit.com/blog/2014/03/28/how-to-install-oracle-jdk-8-on-raspberry-pi-piday-raspberrypi-raspberry_pi/)

### Reset lost password
1. Insert the card in your Mac SD card reader (must work on Window too);

2. Edit the file “cmdline.txt” and append “init=/bin/sh” (thanks Joe Schmoe). The Rpi will boot in single user mode;

3. Insert the card in the RPi again and boot up;

4. When prompt available, enter “su” to log as root (with no password);

5. Type “passwd pi” and enter a new password;

6. Remember the new password;

7. Remove the appended string in the “cmdfile.txt” file. Voila!

### Get NTP running
1. apt-get install ntpdate

2. edit /etc/rc.local, insert:

( /etc/init.d/ntp stop
until ping -nq -c3 8.8.8.8; do
   echo "Waiting for network..."
done
ntpdate -s time.nist.gov
/etc/init.d/ntp start )&