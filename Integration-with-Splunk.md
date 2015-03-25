This page describes a configuration that can be used to transport data from this application
to Splunk.

### Splunk Configuration

Create a new sourcetype in your Splunk.

    [taxii_json]
    INDEXED_EXTRACTIONS = json
    KV_MODE = json
    TIME_PREFIX=\"timestamp\"\:
    TIME_FORMAT = %s%3N
    NO_BINARY_CHECK = 1
    SHOULD_LINEMERGE = false
    pulldown_type = 1
    
See <http://docs.splunk.com/Documentation/Splunk/latest/Data/Createsourcetypes> for more details.
    
Setup a new TCP or UDP data input.
    
    [tcp://9999]
    sourcetype = taxii_json

    [udp://8899]
    sourcetype = taxii_json
    no_appending_timestamp = true

See <http://docs.splunk.com/Documentation/Splunk/latest/Data/Monitornetworkports> for more details.

### TAXII Client Configuration

Add the following TCP or UDP appender to your logback.xml file.

    <appender name="TCP" class="com.cisco.cta.taxii.adapter.NetworkAppender">
        <host>splunk-host</host>
        <port>9999</port>
        <protocol>TCP</protocol>
    </appender>

    <appender name="UDP" class="com.cisco.cta.taxii.adapter.NetworkAppender">
        <host>splunk-host</host>
        <port>8899</port>
        <protocol>UDP</protocol>
    </appender>

Make sure the parameter values match your Splunk configuration.
Add the new appender to the output logger configuration.
The logger configuration may include more than one appender.
    
    <logger name="output" level="info" additivity="false">
        <appender-ref ref="TCP"/>
        <appender-ref ref="UDP"/>
    </logger>
