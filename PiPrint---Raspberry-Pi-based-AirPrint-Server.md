Sources:

[Rohan Kapoor](https://rohankapoor.com/2012/06/configuring-the-raspberry-pi-as-an-airprint-server/)

[Lynsay Shepherd](http://www.lynsayshepherd.com/blog/2013/01/14/wireless-printingairprint-server-via-the-raspberry-pi/)

    sudo apt-get install avahi-daemon avahi-discover libnss-mdns cups cups-pdf python-cups pycups avahi python2

Add your user name to the CUPS server

    sudo usermod -aG lpadmin pi

Start the CUPS server

    sudo /etc/init.d/cups start.

Start the avahi daemon

    sudo /etc/init.d/avahi-daemon start

Edit cups config:

    sudo nano /etc/cups/cupsd.conf

Comment out as below:
    
    #localhost:631

And immediately below enter:

    Port 631

Find <Location /> and make sure the entry above it is as below:

    ServerAlias *
    <Location />

Make sure that the section #Restrict access to the server... looks like below (add Allow @Local):

    # Restrict access to the server...
    ServerAlias *
    <Location />
      Order allow,deny
      Allow @Local
    </Location>

Make sure that the section #Restrict access to the admin pages... looks like below (add Allow @Local):

    # Restrict access to the admin pages...
    <Location /admin>
      Order allow,deny
      Allow @Local
    </Location>

Make sure that the section #Restrict access to configuration files... looks like below (add Allow @Local):

    # Restrict access to configuration files...
    <Location /admin/conf>
      AuthType Default
      Require user @SYSTEM
      Order allow,deny
      Allow @Local
    </Location>

Save and exit.

Restart the cups server:

    sudo /etc/init.d/cups restart

Access the cups server through a new browser window as follows:

    192.168.1.XXX:631

Substitute XXX with the actual server IP address. If you don't know the address, you can find it with:

    ifconfig

Click on the Administration tab.

Check the box that says Share Printers connected to this system and then click the Change Settings button.

If password authentication is asked for, enter the login name and password of your Raspberry Pi.

Reboot:

    sudo reboot

When you now start to set up your printer(s) you may need to get the driver files (.ppd), which you can find here:

    http://www.openprinting.org/printers

When you set up a printer, make sure to click the "Sharing" box, otherwise AirPrint printing will not work.

You now need to set up the AirPrint announcement via the Avahi Daemon. TJFontaine has created a python script that automatically talks to CUPS and sets it up.

    sudo mkdir /opt/airprint
    cd /opt/airprint
    sudo wget -O airprint-generate.py --no-check-certificate https://raw.github.com/tjfontaine/airprint-generate/master/airprint-generate.py
    sudo chmod 755 airprint-generate.py
    sudo ./airprint-generate.py -d /etc/avahi/services
    sudo reboot

After the reboot, AirPrint should be working!


#DRIVERS

ppd file for Brother QL-580N: [Brother QL-580N](https://github.com/illwieckz/debian_copyist_brother/blob/master/material/sources/cupswrapper-ql580n-src-1.1.1-1/ppd/brother_ql580n_printer_en.ppd)

ppd file for Brother HL-4050CDN: [Brother HL-4050CDN](http://www.openprinting.org/printer/Brother/Brother-HL-4050CDN)

For the Brother HL-2270DW printer, use the HL-1250 driver.