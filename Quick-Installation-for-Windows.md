**Please note that not every TAXII LOG ADAPTER release is tested on Windows, the following instructions SHOULD work for all releases. TAXII LOG ADAPTER is primarily developed for Unix/Linux environments.**

You can start your integration with the CTA TAXII service by simply running this software as it is.
This page describes how to install and run it.

Oracle java JRE 1.8.0_40 (or higher) is required to run this application.
Verify the java installation, e.g.

    java -version

    java version "1.8.0_40"
    Java(TM) SE Runtime Environment (build 1.7.0_51-b13)
    Java HotSpot(TM) 64-Bit Server VM (build 24.51-b03, mixed mode)

Example is for installation to directory C:\taxii\taxii-log-adapter

Create a new home and log directories for the application

    C:
    mkdir \taxii\taxii-log-adapter\log

Download the latest application file [taxii-log-adapter.jar](https://github.com/CiscoCTA/taxii-log-adapter/releases)
and copy it to the home directory.

    copy taxii-log-adapter.jar \taxii\taxii-log-adapter

Download the [latest sources](https://github.com/CiscoCTA/taxii-log-adapter/archive/master.zip) and unzip.

    unzip taxii-log-adapter-master.zip

Copy the config directory from sources to the home directory.

    xcopy taxii-log-adapter-master\config \taxii\taxii-log-adapter\config

Edit \taxii\taxii-log-adapter\config\application.yml

    taxiiService:
        pollEndpoint: https://taxii.cloudsec.sco.cisco.com/skym-taxii-ws/PollService/
        username: <username>
        password: <password>
        feeds:
            - <the collection name you have received with the credentials>
            - <additional collection name if applicable>
        statusFile: taxii-status.xml

    schedule:
        cron: "0 0 * * * *"

    transform:
        stylesheet: config/stix2json.xsl

    logging:
        config: config/logback.xml

* The "-" symbol is required (by the yaml format) and has to be present together with the collection name.
* _Please make sure logback.xml contains correct logging/output configuration. For more information on configuring logback see: Logback Configuration File section of [Configuration] (https://github.com/CiscoCTA/taxii-log-adapter/wiki/Configuration) wiki page_

Copy the shell script.

    copy adapter.cmd \taxii\taxii-log-adapter

Test application.

    \taxii\taxii-log-adapter\adapter.cmd now

Look into \taxii\taxii-log-adapter\log\std.out to see the application output and log messages.

Start application.

    \taxii\taxii-log-adapter\adapter.cmd start

Stop application (in another terminal).

    \taxii\taxii-log-adapter\adapter.cmd stop

Alternatively you can register the application as a Windows service to start it automatically.
You can use http://nssm.cc to do so, see [usage] (http://nssm.cc/usage).

Run the NSSM user interface.

    nssm install

Enter the following fields into the Application tab.

    Path:               C:\taxii\taxii-log-adapter\adapter.sh
    Startup directory:  C:\taxii\taxii-log-adapter
    Arguments:          start
    Service name:       taxii-log-adapter

Press the Install service button.