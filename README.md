# Elastic-implementation

## Objective
Deploy and configure Logstash on Ubuntu to build a complete log ingestion
pipeline — from installation to forwarding parsed auth logs into Elasticsearch.

### Skills Learned
- Logstash installation via .deb package (dpkg, sudo su)
- Service management with systemctl (start, status, restart)
- Pipeline architecture: input → filter → output
- TCP input configuration (port 5456)
- File input: /var/log/auth.log (start_position, sincedb_path)
- JSON filter for structured message parsing
- Grok filter for syslog pattern parsing with named capture groups
- Date filter for @timestamp normalisation (ISO8601)
- Elasticsearch output with SSL, authentication, dynamic index naming
- Permission fix: usermod -aG adm logstash

### Tools Used
- Logstash 1:9.2.4
- Elasticsearch (localhost:9200, SSL)
- nano, systemctl, dpkg, usermod
- Linux CLI

## Steps
Installed Logstash via `dpkg -i logstash.deb` as root. Service confirmed
active via `systemctl status`. Created `configname.conf` — TCP input port
5456, JSON filter, Elasticsearch output. Created `auth.conf` — file input
on `/var/log/auth.log`, Grok syslog parser, Date filter normalising
`@timestamp`, Elasticsearch output with SSL and daily index pattern
`auth-logs-%{+YYYY.MM.dd}`. Added logstash to `adm` group for log read
access. Service restarted — PID 7148 confirmed running with bundled JDK.

*Ref 1: Logstash .deb install and systemctl status confirming active service*
*Ref 2: auth.conf — file input, grok filter, and SSL Elasticsearch output*
