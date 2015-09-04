The application is highly configurable to ensure maximum flexibility.
This page describes all configuration parameters.

### Main Configuration File

The main configuration file is config/application.yml,
it contains the following parameters.

    taxiiService         Connection parameters
      pollEndpoint       URL of the polling service
      username           Account username
      password           Account secret password
      feeds              List of TAXII feed names
      feedNamesFile      Externalized list of TAXII feed names
      statusFile         File to persist state of reading the feeds

    schedule             Scheduling parameters
      cron               Cron expression triggering the poll requests.

    transform            XML transformation parameters
      stylesheet         XSL stylesheet file

    logging              Logging parameters
      config             Logback configuration file

    proxy                Proxy configuration
      url                Proxy URL
      authenticationType Proxy authentication type (none, basic, ntlm)
      username           Proxy username
      password           Proxy password
      domain             Domain (ntlm only)
      workstation        Workstation name (ntlm only)  

#### TAXII Feed

Typically you want to consume a single TAXII feed.

    feeds:
        - collection_name

Adding more feeds is simple.

    feeds:
        - collection_name
        - another_collection_name
        - yet_another_collection_name

It is also possible to externalize the list of the feeds into a separate text file.
The file must contain one TAXII feed name per line with no extra spaces and EOLs.

    feedNamesFile: config/feed-names.txt

#### Scheduling

A cron-like expression is used to configure scheduling. The pattern is a list of six single space-separated fields: representing second, minute, hour, day, month, weekday. Month and weekday names can be given as the first three letters of the English names. This expression also supports triggering on the second - as an extension to usual UN*X definition.

E.g.: 

    “0 0/20 * * * ?” 

Will trigger polling every 20 minutes any hour, any day of the week.

_Note: CTA TAXII Service only allows polling once in 10 minutes._

### XSL Stylesheet File

This file configures how to transform the TAXII poll response (XML) to the target format.
The target format can be almost any text format including JSON, CSV, CEF, etc.
After you install the application JSON conversion is pre-configured, see config/stix2json.xsl.
The application supports XSLT version 2.0 <http://www.w3.org/TR/xslt20/>.
Please customize the JSON format or write conversion to the format that best suits your needs.

### Logback Configuration File    

This file configures the following functions:

#### Storing the Transformed Data

The application uses Logback <http://logback.qos.ch/> to store or send the transformed data
to virtually any destination, it includes file system, syslog, SQL databases and more.
The configuration file must specify the output logger.

    <logger name="output" level="info" additivity="false">
        ... specify what to do with the transformed data here ...
    </logger>
    
After you install the application the console output is pre-configured.

    <appender name="SIMPLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%msg%n</pattern>
        </encoder>
    </appender>

    <logger name="output" level="info" additivity="false">
        <appender-ref ref="SIMPLE"/>
    </logger>

You may want to store the transformed data on the local file system.
    
    <appender name="OUTPUT_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>output/output.json</file>
        <append>true</append>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
          <fileNamePattern>output/output.%d{yyyy-MM-dd_HH}.json</fileNamePattern>
          <maxHistory>100</maxHistory>
        </rollingPolicy>
        <encoder>
            <pattern>%msg%n</pattern>
        </encoder>
    </appender>

    <logger name="output" level="info" additivity="false">
        <appender-ref ref="OUTPUT_FILE"/>
    </logger>

For full reference on the appenders, see <http://logback.qos.ch/manual/appenders.html>.

#### Application Logging

The application uses the same configuration file to configure also its own logging.
After you install the application the console logging is pre-configured.
You will probably want to store the application log to a separate file.
    
    <appender name="LOG_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>log/taxii-log-adapter.log</file>
        <append>true</append>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
          <fileNamePattern>log/taxii-log-adapter-%d{yyyy-MM-dd}.%i.log</fileNamePattern>
          <timeBasedFileNamingAndTriggeringPolicy
                class="ch.qos.logback.core.rolling.SizeAndTimeBasedFNATP">
            <maxFileSize>10MB</maxFileSize>
          </timeBasedFileNamingAndTriggeringPolicy>
        </rollingPolicy>
        <encoder>
            <pattern>%date{YYYY-MM-dd HH:mm:ss} %-5level [%logger{0}] [%X] %msg%n%ex</pattern>
        </encoder>
    </appender>

    <root level="trace">
        <appender-ref ref="LOG_FILE"/>
    </root>

#### HTTP Proxy

Taxii-log-adapter can be configured to use a HTTP proxy when communicating with TAXII servers. Currently the following three authentication types are supported, each requires a different set of configuration parameters:

* none - no authentication 
     * url - proxy URL

* basic - basic http authentication
     * url - proxy URL
     * username - username
     * password - password

* ntlm - NTLM authentication protocol
     * url - proxy URL
     * username - username
     * password - password
     * domain - domain
     * workstation - workstation name (optional)