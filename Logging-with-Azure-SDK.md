Azure SDK uses [slf4j](https://www.slf4j.org/) loggers, which is an abstract layer. So, you can use any logging framework 
like `java.util.logging`, `logback` or `log4j`. More details on logging using slf4j can be found 
[here](https://www.slf4j.org/manual.html). 

### Configuring log level for Azure SDK
For the azure-core above 1.2.0, there are two different settings for Azure SDK to attempt logging.
1. If SLF4J is binding with any logging framework, then you can follow the usage of logging framework.
1. If no SLF4J binding, then you can setup environment variable to use Azure SDK default logging framework.
 
**To set the logging level in your environment variable.**

`export AZURE_LOG_LEVEL <log_level>`, check the following table for allowed values of `log_level` environment variables (Refer as "ENV" below).

| LogLevel in Azure SDK  | Allowed values for ENV  |
|---|---|
| VERBOSE  | "1", "verboes", "debug"  | 
| INFOMATIONAL  | "2", "info", "information", "informational"  |  
| WARNING  | "3", "warn", "warning"  |  
| ERROR  | "4", "err", "error"  |

### Configuring log4j/log4j2 in a config file
For more information related to log4j/log4j2, please refer [here](https://logging.apache.org/log4j/2.x/manual/configuration.html)

**Using property file**

Usually, to enable log4j/log4j2 in property file, you can create `log4j.properties`/`log4j2.properies` under `./src/main/resource` directory of your project.

Log4j example:
```
log4j.rootLogger=INFO, A1
log4j.appender.A1=org.apache.log4j.ConsoleAppender
log4j.appender.A1.layout=org.apache.log4j.PatternLayout
log4j.appender.A1.layout.ConversionPattern=%m%n
log4j.logger.com.azure.core=ERROR
```
Log4j2 example:
```
appender.console.type = Console
appender.console.name = LogToConsole
appender.console.layout.type = PatternLayout
appender.console.layout.pattern = %msg%n
logger.app.name=com.azire.core
logger.app.level=ERROR
```

**Using xml**

Usually, to enable log4j/log4j2 in property file, you can create `log4j.xml`/`log4j2.xml` under `./src/main/resource` directory of your project.

log4j example:
```
<!DOCTYPE log4j:configuration SYSTEM "log4j.dtd">
<log4j:configuration debug="true" xmlns:log4j='http://jakarta.apache.org/log4j/'>
 
  <appender name="console" class="org.apache.log4j.ConsoleAppender">
    <param name="Target" value="System.out"/>
    <layout class="org.apache.log4j.PatternLayout">
    <param name="ConversionPattern" value="%d{yyyy-MM-dd HH:mm:ss} %-5p %c{1}:%L - %m%n" />
    </layout>
  </appender>
  <logger name="com.azure.core" additivity="true">
	<level value="ERROR" />
	<appender-ref ref="console" />
  </logger>

  <root>
    <priority value ="info"></priority>
    <appender-ref ref="console"></appender>
  </root>
 
</log4j:configuration>
```
log4j2 example:
```
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="INFO">
    <Appenders>
        <Console name="console" target="SYSTEM_OUT">
            <PatternLayout
                pattern="%msg%n" />
        </Console>
    </Appenders>
    <Loggers>
        <Logger name="com.azure.core" level="error" additivity="true">
            <appender-ref ref="console" />
        </Logger>
        <Root level="info" additivity="false">
            <appender-ref ref="console" />
        </Root>
     </Loggers>
</Configuration>
```
### Configuring logback in a config file
To enable logback logging in config file, create a file called `logback.xml` under `./src/main/resources` directory of your project.
For more information relate to logback, please refer [here](http://logback.qos.ch/manual/configuration.html)
```
<!-- The default logback configuration that Play uses in dev mode if no other configuration is provided -->
<configuration>

  <conversionRule conversionWord="coloredLevel" converterClass="play.api.libs.logback.ColoredLevel" />

  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
      <pattern>%coloredLevel %logger{15} - %message%n%xException{10}</pattern>
    </encoder>
  </appender>

  <logger name="play" level="INFO" />

  <logger name="com.gargoylesoftware.htmlunit.javascript" level="OFF" />

  <root level="WARN">
    <appender-ref ref="STDOUT" />
  </root>

</configuration>
```
### Configuring logback in a Spring Boot application
[Logback](https://logback.qos.ch/manual/introduction.html) is one of the popular logging frameworks.
 To enable logback logging, create a file called `logback.xml` under `./src/main/resources` directory of your project.
 This file will contain the logging configurations to customize your logging needs. More information 
 on configuring `logback.xml` can be found [here](https://logback.qos.ch/manual/configuration.html). 
 Create another file called `application.properties` under the same directory `./src/main/resources`.
 Spring looks at this file for various configurations including logging. You can configure your application to read logback configurations from any file. So, this is where you will link your `logback.xml` to 
 your spring application. Add the following line to do so:
 ```
logging.config=classpath:logback.xml
```

A simple logback configuration to log to console can be configured as follows:

```xml 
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
```xml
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