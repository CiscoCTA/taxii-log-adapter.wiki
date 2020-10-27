### Prerequisites

You can start your integration by simply running this software as it is.
This page describes how to install and run it.

Oracle java JRE 1.8.0_40 (or higher) is required to run this application.
Verify the java installation, e.g.

    java -version

    java version "1.8.0_40"
    Java(TM) SE Runtime Environment (build 1.8.0_40-b26)
    Java HotSpot(TM) 64-Bit Server VM (build 25.40-b25, mixed mode)

### Download

Create a new application directory for the application, e.g.

    mkdir /data/taxii-log-adapter
    
Download the latest application file taxii-log-adapter.jar from [releases directory](https://github.com/CiscoCTA/taxii-log-adapter/releases)
and copy it to the application directory.

    cp taxii-log-adapter.jar /data/taxii-log-adapter/

Download the run script for Unix/Linux [adapter.sh](https://raw.githubusercontent.com/CiscoCTA/taxii-log-adapter/master/adapter.sh), place it to the application directory and set the X flag.

    cp adapter.sh /data/taxii-log-adapter/
    chmod +x /data/taxii-log-adapter/adapter.sh

Make sure that the `HOME_DIR` variable is set correctly in the adapter.sh, default is /data/taxii-log-adapter.

### Configuration

Run the script, it creates a new config directory with configuration file templates.

    /data/taxii-log-adapter/adapter.sh

Edit /data/taxii-log-adapter/config/application.yml, follow the instructions in the file.

Edit /data/taxii-log-adapter/config/logback.xml and uncomment/complete lines corresponding to your SIEM.

### Run smoke test

    /data/taxii-log-adapter/adapter.sh smoketest

Check the messages on the console and fix potential errors.
If there are no error messages on the console, check your SIEM for test event (search for 'smoke', 'smoke.test' or 'smoke.bin').

### Get data from TAXII Service just once

    /data/taxii-log-adapter/adapter.sh now

Look into /data/taxii-log-adapter/log/std.out to see the application output and log messages.

### Get data from TAXII Service periodically

Start application, the application will keep running and polling the TAXII service.

    /data/taxii-log-adapter/adapter.sh start

Stop application.

    /data/taxii-log-adapter/adapter.sh stop

### Setup periodical polling as a service

Adapter.sh is capable to work as a service so if you want to run taxi adapter after restart you can copy the file to init.d (or similar directory) and register as a service.

**Example for centos7**

    cp adapter.sh /etc/init.d/

Add "# chkconfig: 35 95 12" to /etc/init.d/adapter.sh on the 3rd line so the file begins with: 

    #!/bin/bash
    #
    # chkconfig: 35 95 12
    # This script runs the example application.
    # Usage: adapter.sh <command>


and then run: 

    chkconfig adapter.sh on