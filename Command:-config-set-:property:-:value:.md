This page contains a list configuration-properties that can be set with the `config set :property: :value:` command.

|Propertyname|Valuetype|Description|
|-|-|-|
|`cmstatedir`, `cmsd`, `statedir`|string|Physical absolute path of the CMState-File|
|`comport`, `port`, `serialport`|string|Hardware name of the serial port connected to the Arduino|
|`baud`, `baudrate`, `br`|Int32|Baudrate at which the data will be transfered through the serial port|
|`debug`, `debugmode`|Int32|Either 0 or 1: if set to 1, Exception details will be printed to the console|