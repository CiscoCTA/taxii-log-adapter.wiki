You can start your integration by simply running this software as it is.
This page describes how to install and run it.

Oracle java JRE 1.8.0_40 (or higher) is required to run this application.
Verify the java installation, e.g.

    java -version

    java version "1.8.0_40"
    Java(TM) SE Runtime Environment (build 1.8.0_40-b26)
    Java HotSpot(TM) 64-Bit Server VM (build 25.40-b25, mixed mode)

Create a new home and log directories for the application, e.g.

    mkdir /data/taxii-log-adapter
    
Download the latest application file [taxii-log-adapter.jar](https://github.com/CiscoCTA/taxii-log-adapter/releases)
and copy it to the home directory.

    cp taxii-log-adapter.jar /data/taxii-log-adapter/

Download the run script for [Unix/Linux](https://raw.githubusercontent.com/CiscoCTA/taxii-log-adapter/master/adapter.sh), place it to the home directory and set the X flag.

    cp adapter.sh /data/taxii-log-adapter/
    chmod +x /data/taxii-log-adapter/adapter.sh

Run adapter and if config files templates apeear in config directory

    /data/taxii-log-adapter/adapter.sh

Edit /data/taxii-log-adapter/config/application.yml

    taxiiService:
        pollEndpoint: https://taxii.cloudsec.sco.cisco.com/skym-taxii-ws/PollService/
        username: <username>
        password: <password>
        feeds:
            - <the collection name you have received with the credentials>
            - <additional collection name if applicable>

    schedule:
        cron: "0 0 * * * *"
    
    transform:
        stylesheet: config/stix2json.xsl
    
    logging:
        config: config/logback.xml

* _The .yml format does not support tabs, please use spaces instead._
* _The "-" symbol is required (by the yaml format) and has to be present together with the collection name._
* _Please make sure logback.xml contains correct logging/output configuration. For more information on configuring logback see: Logback Configuration File section of [Configuration] (https://github.com/CiscoCTA/taxii-log-adapter/wiki/Configuration) wiki page_

Edit /data/taxii-log-adapter/config/logback.xml and uncomment/fix lines corresponding with your SIEM

Test application.

    /data/taxii-log-adapter/adapter.sh smoketest

check output and fix potential errors
if no error appears check your SIEM for test message (search for smoke, smoke.test or smoke.bin)

Test application with real data.

    /data/taxii-log-adapter/adapter.sh now

Look into /data/taxii-log-adapter/log/std.out to see the application output and log messages.

Start application, the application will keep running and polling the TAXII service.

    /data/taxii-log-adapter/adapter.sh start

Stop application.

    /data/taxii-log-adapter/adapter.sh stop

### Run after reboot

Adapter.sh is capable work as service so if you want to run taxi adapter after restart you can copy the file to init.d (or similar directory) and register as service.

**Example for centos7**

    cp adapter.sh /etc/init.d/

Add third line to /etc/init.d/adapter.sh "# chkconfig: 35 95 12" so beginning of file looks like: 

    #!/bin/bash
    #
    # chkconfig: 35 95 12
    # This script runs the example application.
    # Usage: adapter.sh <command>


and then run: 

    chkconfig adapter.sh on