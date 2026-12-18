---
publish: true
---
### Connectivity to Workstations & Servers

|System|Context|Hostname|LAN IP|WAN IP|Connection|Username|Password|
|---|---|---|---|---|---|---|---|
|AD Domain|DNS|DOAZLAB.com|192.168.2.4|||||
||NBNS|DOAZLAB||||||
||Domain Admin|||||doazlab\DOAdmin|<REDACTED>|
|Domain Controller|Server 2019|DC01|192.168.2.4|See Azure Portal|RDP via WS01|.\DOAdmin|<REDACTED>|
|Member Workstation|Windows 10|WS01|192.168.2.5|See Azure Portal|RDP via Internet|||
|Attack System|Linux|Nux01|10.0.0.8|See Azure Portal|SSH|doadmin|<REDACTED>|

#### RDP Access
##### Member Server
- Use RDP client to connect to the member server

|Context|Information|
|---|---|
|MSRDP|203.0.113.10|
|Username|doazlab\DOAdmin|
|Password|<REDACTED>|
##### Domain Controller Server
- Use a remote desktop client to access the following system via RDP:

| Context  | Information     |
| -------- | --------------- |
| MSRDP    | 203.0.113.11  |
| Username | doazlab\DOAdmin |
| Password | <REDACTED>    |

##### C2 Server
| Context  | Information     |
| -------- | --------------- |
| MSRDP    | 203.0.113.12  |
| Username | doadmin|
| Password | <REDACTED>    |

ssh doadmin@203.0.113.12