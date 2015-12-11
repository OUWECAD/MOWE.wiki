| Command | Use | Description | Shortcut | Status | Example |
| ------- | --- | ----------- | -------- | ------ | ------- |
| **help** | `help` | List available commands. | - | Ready | "help" |
| **info** | `info` | List information about this array. | - | Under development | "info" |
| **status** | `status #XXX` | Get module #XXX (ID/alias/me) status. | - | Ready | "status me" |
| **name** | `name #XXX CoolName` | Assign the alias name _CoolName_ to module #XXX. | - | Ready | "name #002 Sooner" | 
| **ping** | `ping #XXX` | Ping module #XXX (ID/alias/me/all). | `p` | Ready | "ping all" |
| **sample** | `sample #XXX` | Read one sample from receiver #XXX (ID/alias/me/all). | `s` | Ready | "sample Sooner" |
| **stream** | `stream #XXX PortX PortY` | Inter-module streaming in module #XXX (ID/alias/me) from _PortX_ to _PortY_. If _PortY_ is not mentioned, then _PortX_ is streamed in/out the front-end. | - | Ready | "stream me p2 p5" |
| | `stream #XXX #YYY` | Intra-module streaming from module #XXX to module #YYY. | - | Ready |
| **read** | `read #XXX rate port --noled` | Read data from receiver #XXX (ID/alias/me/all) into _port_ using the _rate_ sample rate. The indicator LED is toggled at each sample. Use _--noled_ to turn it off. | `r` | Ready |
| **write** | `write #XXX rate port --noled` | Write data to transmitter #XXX (ID/alias/me/all) from _port_ using the _rate_ sample rate. The indicator LED is toggled at each sample. Use _--noled_ to turn it off. | `w` | Ready |
| **on** | `on #XXX` | Turn transmitter #XXX (ID/alias/me/all) on. | - | Ready |
| **off** | `off #XXX` | Turn transmitter #XXX (ID/alias/me/all) off. | - | Ready |
| **toggle** | `toggle #XXX` | Toggle transmitter #XXX (ID/alias/me/all). | `t` | Ready |
| **pulse** | `pulse #XXX width` | Output a single pulse on transmitter #XXX (ID/alias/me/all) with pulse width _width_ in ms. | - | Ready |
| **pwm** | `pwm #XXX period width` | Output a PWM single pulse on transmitter #XXX (ID/alias/me/all) with _period_ and _width_ in micro seconds. | - | Ready |
| **stop** | `stop #XXX (pwm)` | Stop a stream/read/write process to/from module #XXX (ID/alias/me/all). Use _pwm_ to stop a transmitter PWM output. | - | Under development |
| **pause** | `pause #XXX` | Pause a stream/read/write process to/from module #XXX (ID/alias/me/all). | - | Under development |
| **resume** | `resume #XXX` | Resume a stream/read/write process to/from module #XXX (ID/alias/me/all). | - | Under development |
| **zerolevel** | `set zerolevel #XXX level\n\r` | Set the detector threshold for zeros in receiver #XXX (ID/alias/me/all) to the _level_ in ADC units. | - | Ready |
| **onelevel** | `set onelevel #XXX level` | Set the detector threshold for ones in receiver #XXX (ID/alias/me/all) to the _level_ in ADC units. | - | Ready |
| **reset** | `reset #XXX` | Reset module #XXX (ID/alias/me/all). | - | Ready |
| **update** | `update #XXX` | Force module #XXX (ID/alias/me) into bootloader mode for firmware upgrade. | `u` | Ready |
| **route** | `route #XXX #YYY` | Calculate the shortest route between two modules using Dijkstra's algorithm (source, destination). | - | Ready |
| **pdmode** | `set pdmode #XXX analog/digital` | Set the photodiode mode in receiver #XXX (ID/alias/me/all) to _analog_ or _digital_. This applies to sampling and reading commands. Digital values will use the **onelevel** and **zerolevel** parameters. | - | Ready |
| **ledmode** | `set ledmode #XXX analog/digital binary/ascii 8/16` | Set the front-end LED mode in transmitter #XXX (ID/alias/me/all) to output zeros and ones from the incoming stream directly (_digital_) or digitize the incoming stream using the **onelevel** and **zerolevel** parameters (_analog_). The stream is read as _binary_ or _ascii_ data and each sample is _8_ or _16_ bits. | - | Ready |
| **com** | `com long/short` | Setup commands format _long_ or _short_. | - | Ready |