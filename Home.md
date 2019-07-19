Welcome to the Azure SDK for Java wiki! This wiki contains useful content and links for users of the Azure SDK for Java, as well as contributors to this SDK.

### User Guides

* Getting started
* [Logging](#logging)
* Configuration
* Exceptions
* Tracing
* HTTP pipelines
* Long-running operations

### Logging

Azure SDK uses [slf4j](https://www.slf4j.org/) loggers. So, you can use any logging framework 
like `java.util.logging`, `logback` or `log4j`. More details on logging using slf4j can be found 
[here](https://www.slf4j.org/manual.html). 

#### Configuring log level for Azure SDK
In order for Azure SDK to attempt logging, set the logging level in your environment variable.
`export AZURE_LOG_LEVEL <n>` where `n` can range from 1 to 5. By default, the log level is set to
 5 (disabled). If a log message from Azure SDK has to be logged, first it has to be at a level 
 above the log level set in this environment variable. Next, the underlying logging framework should
 be enabled to log messages at this level.

Azure SDK log levels
```
1 - Verbose
2 - Info
3 - Warning
4 - Error
5 - Disabled
```

#### Configuring logback
[Logback](https://logback.qos.ch/manual/introduction.html) is one of the popular logging frameworks.
 To enable logback logging, create a file called `logback.xml` under `./src/main/resources` directory.
 This file will contain the logging configurations to customize your logging needs. More information 
 on configuring `logback.xml` can be found [here](https://logback.qos.ch/manual/configuration.html). 
 Create another file called `application.properties` under the same directory `./src/main/resources`.
 Spring looks at this file for various configurations including logging. You can configure your application
 to read logback configurations from any file. So, this is where you will link your `logback.xml` to 
 your spring application. Add the following line to do so:
 ```
logging.config=classpath:logback.xml
```

A simple logback configuration to log to console can be configured as follows:

``` 
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <appender name="Console"
    class="ch.qos.logback.core.ConsoleAppender">
    <layout class="ch.qos.logback.classic.PatternLayout">
      <Pattern>
        %black(%d{ISO8601}) %highlight(%-5level) [%blue(%t)] %blue(%logger{100}): %msg%n%throwable
      </Pattern>
    </layout>
  </appender>

  <root level="INFO">
    <appender-ref ref="Console" />
  </root>
</configuration>
```

To configure logging to a file which is rolled over after each hour and archived in gzip format:
```
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <property name="LOGS" value="./logs" />
  <appender name="RollingFile" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <file>${LOGS}/spring-boot-logger.log</file>
    <encoder
      class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
      <Pattern>%d %p %C{1.} [%t] %m%n</Pattern>
    </encoder>

    <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
      <!-- rollover hourly and gzip logs -->
      <fileNamePattern>${LOGS}/archived/spring-boot-logger-%d{yyyy-MM-dd-HH}.log.gz</fileNamePattern>
    </rollingPolicy>
  </appender>

  <!-- LOG everything at INFO level -->
  <root level="info">
    <appender-ref ref="RollingFile" />
  </root>
</configuration>
```
 
### Contributor Guides

* Building
* [[1.x Developer docs|Client---Stable-Developer-Documentation]] 
 