Create an output directory where the data should be downloaded.

    mkdir /data/output

Replace the output section in your logback.xml with:

    <appender name="SIFT" class="ch.qos.logback.classic.sift.SiftingAppender">
      <discriminator>
        <key>messageId</key>
        <defaultValue>unknown</defaultValue>
      </discriminator>
      <sift>
        <appender name="OUTPUT_FILE_${messageId}" class="ch.qos.logback.core.FileAppender">
          <file>/data/output/stix-${messageId}.xml</file>
          <append>false</append>
          <encoder>
            <pattern>%msg%n</pattern>
          </encoder>
        </appender>
      </sift>
    </appender>

    <logger name="output" level="info" additivity="false">
      <appender-ref ref="SIFT"/>
    </logger>

The application.yml snippet:

    ...
    transform:
        stylesheet: config/taxii2stix.xsl
    ...
