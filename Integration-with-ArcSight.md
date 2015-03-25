This page describes a configuration that can be used to transport data from this application
to ArcSight. The method suggested on this page uses syslog (UDP) to send data in the Common
Event Format (CEF) format.

### ArcSight Configuration

Detailed instructions on how to configure the ArcSight are outside of the scope of this documentation,
please consult the official ArcSight documentation.  

### TAXII Client Configuration

Modify the transform section in your application.yml file.

    transform:
      stylesheet: config/stix2cef.xsl

Add the following SYSLOG appender to your logback.xml file.

    <appender name="SYSLOG" class="ch.qos.logback.classic.net.SyslogAppender">
        <syslogHost>arcsight-host</syslogHost>
        <port>55056</port>
        <facility>LOCAL0</facility>
        <suffixPattern>%msg</suffixPattern>
    </appender>

Make sure the parameter values match your ArcSight configuration.
Add the new appender to the output logger configuration.
The logger configuration may include more than one appender.

    <logger name="output" level="info" additivity="false">
        <appender-ref ref="SYSLOG"/>
    </logger>
