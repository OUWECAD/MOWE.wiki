| Command | Use | Description | Shortcut | Status | 
| ------- | --- | ----------- | -------- | ------ |
| help | `help` | List available commands. | - | Ready |
| info | `info` | List information about this array. | - | Under development |
| status | `status #XXX` | Get module #XXX (ID/alias/me) status. | - | Ready |
| name | `name #XXX CoolName` | Assign the alias name _CoolName_ to module #XXX. | - | Ready |
| ping | `ping #XXX` | Ping module #XXX (ID/alias/me/all). | - | Ready |
| sample | `sample #XXX` | Read one sample from receiver #XXX (ID/alias/me/all). | - | Ready |
| stream | `stream #XXX PortX PortY` | Inter-module streaming in module #XXX (ID/alias/me) from _PortX_ to _PortY_. If _PortY_ is not mentioned, then _PortX_ is streamed in/out the front-end. | - | Ready |
|  | `stream #XXX #YYY` | Intra-module streaming from module #XXX to module #YYY. | - | Ready |
| read | `read #XXX rate port --noled` | Read data from receiver #XXX (ID/alias/me/all) into _port_ using the _rate_ sample rate. The indicator LED is toggled at each sample. Use _--noled_ to turn it off. | - | Ready |
| write | `write #XXX rate port --noled` | Write data to transmitter #XXX (ID/alias/me/all) from _port_ using the _rate_ sample rate. The indicator LED is toggled at each sample. Use _--noled_ to turn it off. | - | Ready |