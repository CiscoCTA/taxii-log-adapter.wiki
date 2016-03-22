**Please note that not every TAXII LOG ADAPTER release is tested on Windows, the following instructions SHOULD work for all releases. TAXII LOG ADAPTER is primarily developed for Unix/Linux environments.**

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

Create a new home directory for the application, e.g.

    C:
    mkdir \taxii\taxii-log-adapter

Download the latest application file taxii-log-adapter.jar from [releases directory](https://github.com/CiscoCTA/taxii-log-adapter/releases)
and copy it to the application directory.

    copy taxii-log-adapter.jar \taxii\taxii-log-adapter

Download the run script for Windows [adapter.cmd](https://raw.githubusercontent.com/CiscoCTA/taxii-log-adapter/master/adapter.cmd), place it to the application directory.

    copy adapter.cmd \taxii\taxii-log-adapter

Make sure that the HOME_DIR variable is set correctly in the adapter.cmd, default is C:\taxii\taxii-log-adapter


### Configuration

Run the script, it creates a new config directory with configuration file templates.

    \taxii\taxii-log-adapter\adapter.cmd

Edit \taxii\taxii-log-adapter\config\application.yml, follow the instructions in the file.

Edit \taxii\taxii-log-adapter\config\logback.xml and uncomment/complete lines corresponding to your SIEM.


### Run smoke test

    \taxii\taxii-log-adapter\adapter.cmd smoketest

Check the messages on the console and fix potential errors.
If there are no error messages on the console, check your SIEM for test event (search for 'smoke', 'smoke.test' or 'smoke.bin').


### Get data from TAXII Service just once

    \taxii\taxii-log-adapter\adapter.cmd now

Look into \taxii\taxii-log-adapter\log\std.out to see the application output and log messages.


### Get data from TAXII Service periodically

Start application, the application will keep running and polling the TAXII service.

    \taxii\taxii-log-adapter\adapter.cmd start

Stop application (in another terminal).

    \taxii\taxii-log-adapter\adapter.cmd stop


### Setup periodical polling as a service

You can register the application as a Windows service to start it automatically.
You can use http://nssm.cc, see [NSSM Usage] (http://nssm.cc/usage).

Run the NSSM user interface.

    nssm install

Enter the following fields into the Application tab.

    Path:               C:\taxii\taxii-log-adapter\adapter.sh
    Startup directory:  C:\taxii\taxii-log-adapter
    Arguments:          start
    Service name:       taxii-log-adapter

Press the Install service button.