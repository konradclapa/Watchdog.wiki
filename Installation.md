## 1 Prerequisites:

* Ubuntu Linux machine
* Python 2.7 or higher installed
* Service to be monitored is installed
* Internet connection available on the machine


***


## 2 Installation

**2.1 Login to your Ubuntu machine via SSH**

**2.2 install python modules if not present**

`sudo apt-get install python-pip`<br />
`sudo pip install configparser`<br />
`sudo pip install python-daemon`<br />

**2.3 Download the Watchdog**  <br />
`sudo wget https://github.com/konradclapa/Watchdog/archive/master.zip`

**2.4 Install Unzip if not already present**  <br />
`sudo apt-get install unzip`

**2.5 Unzip the Watchdog**  <br />
`sudo unzip master.zip`

**2.5 Browse to watchdog dir**  <br />
`cd Watchdog-master/`

**2.6 Edit the watchdog config**  <br />
`sudo nano config.ini`

`[daemonization]`<br />
`run_as_daemon=yes                        ;[yes|no] keep to yes to run as a daemon` <br />
`[logging]`<br />
`logPath =/opt/enventlog.log               ; logging path e.g /opt/enventlog.log`<br />
`[watchdog]`<br />
`probing:5                                ; how often to probe service status in seconds`<br />
`time:4                                   ; how much time to wait between start attempts in seconds`<br />
`retry:5                                  ; how many times to retry starting the service`<br />
`service=apache2                          ; service name`<br />
`[notification]`<br />
`mail_user=test@gmail.com                 ; mail account to send notifications from`<br />
`mail_password=P@$$word                   ; mail password`<br />
`to=konradclapa@gmail.com                 ; notifications receiver`<br />
`subject=Watchdog Alert                   ; notification mail subject`<br />

**2.7 Set the script to start at machine reboot**  <br />
Edit the rc.local file <br />

`sudo nano /etc/rc.local `<br />

to contain the bellow line to run the Watchdog at startup: <br />

`sudo python /opt/Watchdog-master/watchdog.py` <br />
`exit 0` <br />

Remember to keep `exit 0` in the end of the file <br />


***


## 3 Test functionality
**3.1 Reboot the server and chech if watchdog is running** <br />
`ps ax | grep watchdog.py`

**3.2 Kill the service you monitor e.g apache2**  <br />
`sudo killall -9 apache2`

**3.3 Perfomr checks**  <br />
* Check that service is running

`service apache2 status`

* Check that mail notification has been received  <br />
* Check that log has been updated  <br />


