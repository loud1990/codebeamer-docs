# Send Log Files to SYSLOG Server

_Source HTML: 10339773.html_

Send Log Files to SYSLOG Server

Codebeamer uses log4j API for logging.

Here is an example how it can be configured to use additionally syslog for logging:

``` Preformatted
# configure the root logger

log4j.rootLogger=INFO, SYSLOG





# configure Syslog facility LOCAL1 appender

log4j.appender.SYSLOG=org.apache.log4j.net.SyslogAppender

log4j.appender.SYSLOG.threshold=WARN

log4j.appender.SYSLOG.syslogHost=localhost

log4j.appender.SYSLOG.facility=LOCAL4

log4j.appender.SYSLOG.layout=org.apache.log4j.PatternLayout

log4j.appender.SYSLOG.layout.conversionPattern=[%p] %c:%L - %m%n
```

Was this helpful?
