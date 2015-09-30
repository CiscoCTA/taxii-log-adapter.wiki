The logback.xml configuration:

<configuration>

    <appender name="SIFT" class="ch.qos.logback.classic.sift.SiftingAppender">
    <discriminator>
      <key>messageId</key>
      <defaultValue>unknown</defaultValue>
    </discriminator>
    <sift>
      <appender name="OUTPUT_FILE_${messageId}" class="ch.qos.logback.core.FileAppender">
        <file>output/stix-${messageId}.xml</file>
        <append>false</append>
        <encoder>
            <pattern>%msg%n</pattern>
        </encoder>
      </appender>
    </sift>
    </appender>

    <appender name="LOG_FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>log/appender.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.FixedWindowRollingPolicy">
            <fileNamePattern>log/appender.%i.log</fileNamePattern>
            <minIndex>1</minIndex>
            <maxIndex>3</maxIndex>
        </rollingPolicy>

        <triggeringPolicy class="ch.qos.logback.core.rolling.SizeBasedTriggeringPolicy">
            <maxFileSize>10MB</maxFileSize>
        </triggeringPolicy>
        <encoder>
            <pattern>%-5level [%logger{0}] [%X] %msg%n%ex</pattern>
        </encoder>
    </appender>

    <logger name="output" level="info" additivity="false">
        <appender-ref ref="SIFT"/>
    </logger>

    <root level="trace">
        <appender-ref ref="LOG_FILE"/>
    </root>

</configuration>

The application.yml snippet:

    ...
    transform:
        stylesheet: config/taxii2stix.xsl
    ...
